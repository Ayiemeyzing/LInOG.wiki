# Project LInOG: Complete MintPy Processing Workflow

**ALOS-1 FBD (L-band) InSAR Time-Series Analysis**  
**Study Area:** Central Luzon, Philippines  
**Processing Stack:** ISCE2 stripmapStack + MintPy  
**Temporal Coverage:** 2007-06-21 to 2010-09-29 (12 acquisitions, 34 interferograms)  
**Last Updated:** February 10, 2026

---

## Table of Contents
- [Prerequisites](#prerequisites)
- [Phase 1: Data Ingestion (Steps 0-2)](#phase-1-data-ingestion-steps-0-2)
- [Phase 2: Network Inversion & Quality (Steps 3-6)](#phase-2-network-inversion--quality-steps-3-6)
- [Phase 3: Atmospheric & Orbital Corrections (Steps 7-9)](#phase-3-atmospheric--orbital-corrections-steps-7-9)
- [Phase 4: Final Products (Steps 10-12)](#phase-4-final-products-steps-10-12)
- [Appendix: Configuration Summary](#appendix-configuration-summary)

---

## Prerequisites

### Software Environment
```bash
# Activate ISCE2/MintPy conda environment
conda activate isce2

# Verify installations
prep_isce.py --version
smallbaselineApp.py --help
```

### Directory Structure
```
linog/insar/448/0290/
├── merged/SLC/20090626/referenceShelve/data.dat  # ISCE metadata
├── baselines/                                     # Baseline directory
├── Igrams/*/filt_*.unw                           # Unwrapped interferograms
├── geom_reference/                               # Geometry files
└── mintpy/                                        # Processing directory (create this)
```

### Key Files Required
- [smallbaselineApp](#smallbaselineApp)
- ISCE stripmapStack outputs (interferograms, coherence, geometry)

---

## Phase 1: Data Ingestion (Steps 0-2)

### **Step 0: Load Data**

#### **Description**
MintPy reads ISCE metadata (baselines, orbital state vectors, geometry) to construct a unified HDF5 stack. For `stripmapStack`, metadata files must be manually prepared using `prep_isce.py` to avoid `KeyError` failures.

#### **The Issue**
```
KeyError: 'STARTING_RANGE'
ValueError: Could not load wrapped interferograms
```
**Cause:** ISCE `stripmapStack` does not auto-generate `.rsc` resource files expected by MintPy. Missing metadata prevents stack construction.

#### **The Solution**
Run `prep_isce.py` **before** loading data to generate missing metadata headers.

#### **Code**
```bash
# Navigate to mintpy directory
cd ~/projects/linog/insar/448/0290/mintpy

# 1. Generate ISCE metadata files
prep_isce.py -m ../merged/SLC/20090626/referenceShelve/data.dat \
             -g ../geom_reference \
             -b ../baselines \
             -f "../Igrams/*/filt_*.unw"

# 2. Configure smallbaselineApp.cfg (automated)
sed -i 's|mintpy.load.metaFile.*=.*|mintpy.load.metaFile = ../merged/SLC/20090626/referenceShelve/data.dat|' smallbaselineApp.cfg
sed -i 's|mintpy.load.baselineDir.*=.*|mintpy.load.baselineDir = ../baselines|' smallbaselineApp.cfg
sed -i 's|mintpy.load.intFile.*=.*|mintpy.load.intFile = no|' smallbaselineApp.cfg
sed -i 's|mintpy.load.demFile.*=.*|mintpy.load.demFile = ../geom_reference/hgt.rdr|' smallbaselineApp.cfg
sed -i 's|mintpy.load.lookupYFile.*=.*|mintpy.load.lookupYFile = ../geom_reference/lat.rdr|' smallbaselineApp.cfg
sed -i 's|mintpy.load.lookupXFile.*=.*|mintpy.load.lookupXFile = ../geom_reference/lon.rdr|' smallbaselineApp.cfg
sed -i 's|mintpy.load.incAngleFile.*=.*|mintpy.load.incAngleFile = ../geom_reference/los.rdr|' smallbaselineApp.cfg
sed -i 's|mintpy.load.shadowMaskFile.*=.*|mintpy.load.shadowMaskFile = ../geom_reference/shadowMask.rdr|' smallbaselineApp.cfg
sed -i 's|mintpy.load.waterMaskFile.*=.*|mintpy.load.waterMaskFile = ../geom_reference/waterMask.rdr|' smallbaselineApp.cfg

# 3. Remove any failed HDF5 attempts
rm -f inputs/ifgramStack.h5

# 4. Load data with logging
smallbaselineApp.py smallbaselineApp.cfg --dostep load_data | tee log_01_load_data.txt

# 5. Sanity check: Generate quick-look images
view.py inputs/ifgramStack.h5 unwrapPhase --nodisplay --save
view.py inputs/ifgramStack.h5 coherence --nodisplay --save

# 6. Transfer to local machine for inspection
# (Run on LOCAL machine)
rsync -avz user@server:/path/to/mintpy/*.png .
```

#### **Config Settings**
```cfg
mintpy.load.processor       = isce
mintpy.load.metaFile        = ../merged/SLC/20090626/referenceShelve/data.dat
mintpy.load.baselineDir     = ../baselines
mintpy.load.unwFile         = ../Igrams/*/filt_*.unw
mintpy.load.corFile         = ../Igrams/*/filt_*.cor
mintpy.load.connCompFile    = ../Igrams/*/filt_*.unw.conncomp
mintpy.load.intFile         = no  # Disabled to bypass ValueError
```

#### **Results**
- **File Created:** `inputs/ifgramStack.h5` (658 × 773 pixels, 34 pairs)
- **Coherence Range:** 0.00 - 1.00 (expected for ALOS-1 FBD over vegetation)
- **Visual Check:** `unwrapPhase.png` shows consistent fringes; `coherence.png` reveals high-quality pairs (e.g., 20080808_20080923)

**[INSERT IMAGE: unwrapPhase.png - Grid of 34 interferograms showing phase gradients]**  
**[INSERT IMAGE: coherence.png - Grid showing decorrelation patterns]**

---

### **Step 1: Network Construction**

#### **Description**
Visualize interferometric network connectivity. High redundancy (multiple connections per date) ensures robust time-series inversion.

#### **The Issue**
```
RuntimeWarning: Mean of empty slice
```
**Cause:** Default `waterMask.h5` failed to download from USGS, leaving an empty mask that zeroed out the entire study area.

#### **The Solution**
Generate a **coherence-based mask** directly from `ifgramStack.h5` instead of relying on external water body files.

#### **Code**
```bash
# 1. Create mask from coherence (threshold = 0.4)
generate_mask.py inputs/ifgramStack.h5 --nonzero -m 0.4 -o waterMask.h5

# 2. Update configuration
sed -i 's|mintpy.network.maskFile.*=.*|mintpy.network.maskFile = waterMask.h5|' smallbaselineApp.cfg

# 3. Clean up failed average file
rm -f coherenceSpatialAvg.txt

# 4. Run network modification
smallbaselineApp.py smallbaselineApp.cfg --dostep modify_network | tee log_02_modify_network.txt

# 5. Generate network plots
plot_network.py inputs/ifgramStack.h5 --save
```

#### **Config Settings**
```cfg
mintpy.network.coherenceBased  = auto  # Disabled (using minCoherence threshold instead)
mintpy.network.minCoherence    = 0.7
mintpy.network.keepMinSpanTree = auto
mintpy.network.maskFile        = waterMask.h5
mintpy.network.aoiYX           = 200:300,200:300  # Area of interest for coherence calculation
```

#### **Results**
- **Network Statistics:**
  - Acquisitions: 12
  - Interferograms kept: 34
  - Average coherence: 0.71 (range: 0.4142 - 0.9918)
  - Max perpendicular baseline: 1492.4 m
  - Max temporal baseline: 1196 days

**[INSERT IMAGE: network.pdf - Baseline-time plot showing fully connected graph]**  
**[INSERT IMAGE: coherenceMatrix.pdf - Grid showing pair-wise coherence values]**  
**[INSERT IMAGE: pbaseHistory.pdf - Perpendicular baseline evolution]**

---

## Phase 2: Network Inversion & Quality (Steps 3-6)

### **Step 3: Reference Point Selection**

#### **Description**
Select a spatially stable pixel (high coherence, minimal deformation) to serve as the "zero displacement" anchor for all interferograms.

#### **The Issue**
No issues encountered—MintPy's automatic selection algorithm worked correctly with the coherence-based mask.

#### **The Solution**
MintPy automatically selected pixel (586, 100) based on highest temporal coherence. Manual verification confirmed suitability.

#### **Code**
```bash
# 1. Select reference point
smallbaselineApp.py smallbaselineApp.cfg --dostep reference_point | tee log_03_reference_point.txt

# 2. Verify reference point attributes
info.py inputs/ifgramStack.h5 | grep REF

# 3. Check coherence value at reference point
python << EOF
import h5py
with h5py.File('avgSpatialCoh.h5', 'r') as f:
    value = f['coherence'][586, 100]
    print(f"Average Coherence at (586, 100): {value:.4f}")
EOF
```

#### **Config Settings**
```cfg
mintpy.reference.yx            = auto   # Auto-selected (586, 100)
mintpy.reference.lalo          = auto   
mintpy.reference.maskFile      = auto   # Uses maskConnComp.h5
mintpy.reference.coherenceFile = auto   # Uses avgSpatialCoh.h5
mintpy.reference.minCoherence  = auto   # 0.85 threshold
```

#### **Results**
- **Selected Pixel:** (586, 100) → Y: 586, X: 100
- **Coherence Value:** 0.8580 (well above 0.85 threshold)
- **Geographic Location:** Bottom-left of study area, on stable land

**[INSERT IMAGE: ref_point_check.png - Coherence map with reference point marked]**

---

### **Step 4: Quick Overview**

#### **Description**
Perform phase closure analysis to identify unwrapping errors. Examines 38 interferogram triplets to detect non-zero integer ambiguities.

#### **The Issue**
No errors—step completed in 0.1 seconds.

#### **The Solution**
Not applicable (step succeeded).

#### **Code**
```bash
# 1. Run quick overview
smallbaselineApp.py smallbaselineApp.cfg --dostep quick_overview | tee log_04_quick_overview.txt

# 2. View phase closure errors
view.py numTriNonzeroIntAmbiguity.h5 --nodisplay --save
```

#### **Results**
- **Triplets Analyzed:** 38
- **File Created:** `numTriNonzeroIntAmbiguity.h5` (phase closure map)

**[INSERT IMAGE: numTriNonzeroIntAmbiguity.png - Map showing unwrapping error distribution]**

---

### **Step 5: Correct Unwrapping Errors**

#### **Description**
Use phase closure to identify and correct 2π integer ambiguities in unwrapped interferograms.

#### **The Issue**
```
Found NO common regions with size >= 2500 pixels
```
**Cause:** Default `connCompMinArea = 2500` too restrictive for fragmented coherence over tropical vegetation.

#### **The Solution**
Lower minimum area threshold to 100 pixels to allow correction on smaller coherent patches.

#### **Code**
```bash
# 1. Enable phase closure correction
sed -i 's/.*mintpy.unwrapError.method.*/mintpy.unwrapError.method = phase_closure/' smallbaselineApp.cfg

# 2. Lower minimum area threshold
sed -i 's/.*mintpy.unwrapError.connCompMinArea.*/mintpy.unwrapError.connCompMinArea = 100/' smallbaselineApp.cfg

# 3. Verify changes
grep -E "unwrapError\.(method|connCompMinArea)" smallbaselineApp.cfg

# 4. Run correction
smallbaselineApp.py smallbaselineApp.cfg --dostep correct_unwrap_error | tee log_05_correct_unwrap_error.txt

# 5. View corrected regions
view.py common_region_sample.png --nodisplay --save
```

#### **Config Settings**
```cfg
mintpy.unwrapError.method          = phase_closure
mintpy.unwrapError.waterMaskFile   = auto
mintpy.unwrapError.connCompMinArea = 100  # Reduced from 2500
mintpy.unwrapError.numSample       = auto
```

#### **Results**
- **Common Regions Found:** 1 (primary coherent landmass)
- **Correction Method:** L1-norm regularized least squares
- **New Dataset:** `unwrapPhase_phaseClosure` created in `ifgramStack.h5`

**[INSERT IMAGE: common_region_sample.png - Highlighted correction region]**

---

### **Step 6: Network Inversion**

#### **Description**
Invert 34 interferograms into a continuous displacement time-series using Weighted Least Squares (WLS). Coherence values weight each pixel's contribution.

#### **The Issue (First Attempt)**
```
Found 863 valid pixels (0.2% of total)
After masking with temporal coherence > 0.7: 584 pixels
```
**Cause:** Overly aggressive masking from `avgSpatialCoh.h5` and high `minTempCoh` threshold.

#### **The Solution**
1. Remove restrictive masks (`avgSpatialCoh.h5`, `maskConnComp.h5`)
2. Lower temporal coherence threshold from 0.7 to 0.5

#### **Code**
```bash
# 1. Remove restrictive masks
rm -f avgSpatialCoh.h5 maskConnComp.h5

# 2. Lower temporal coherence threshold
sed -i 's/.*mintpy.networkInversion.minTempCoh.*/mintpy.networkInversion.minTempCoh = 0.5/' smallbaselineApp.cfg

# 3. Run inversion
smallbaselineApp.py smallbaselineApp.cfg --dostep invert_network | tee log_06_invert_network.txt

# 4. View temporal coherence
view.py temporalCoherence.h5 --mask maskTempCoh.h5 --nodisplay --save -o temporalCoherence_masked.png

# 5. View raw velocity
view.py velocity.h5 --mask maskTempCoh.h5 --nodisplay --save -o velocity_pre_correction.png
```

#### **Config Settings**
```cfg
mintpy.networkInversion.weightFunc      = auto  # Uses variance
mintpy.networkInversion.waterMaskFile   = auto
mintpy.networkInversion.minNormVelocity = auto
mintpy.networkInversion.maskDataset     = no
mintpy.networkInversion.minTempCoh      = 0.5   # Lowered from 0.7
mintpy.networkInversion.minNumPixel     = auto
mintpy.networkInversion.shadowMask      = auto
```

#### **Results**
- **Total Pixels Inverted:** 508,633 (100% of image)
- **Reliable Pixels (TempCoh > 0.5):** 113,518 (22.3%)
- **Reference Pixel TempCoh:** 1.0 (as expected)
- **Processing Time:** 54.8 seconds

**[INSERT IMAGE: temporalCoherence_masked.png - 113k reliable pixels shown in white]**  
**[INSERT IMAGE: velocity_pre_correction.png - Raw velocity showing orbital ramps]**

---

## Phase 3: Atmospheric & Orbital Corrections (Steps 7-9)

### **Step 7: Tropospheric Correction**

#### **Description**
Remove stratified tropospheric delay correlated with topography. Water vapor slows radar waves, creating false deformation signals that mimic terrain.

#### **The Issue**
```
ZeroDivisionError in pyaps module
HTTP Error 500: Internal Server Error (ERA5 server)
```
**Cause:** Copernicus Climate Data Store (CDS) server failure prevented ERA5 model download for 2007-2011 dates.

#### **The Solution**
Switch from `pyaps` (requires external weather models) to `height_correlation` (empirical, uses only existing geometry).

#### **Code**
```bash
# 1. Switch to height_correlation method
sed -i 's/.*mintpy.troposphericDelay.method.*/mintpy.troposphericDelay.method = height_correlation/' smallbaselineApp.cfg

# 2. Run correction
smallbaselineApp.py smallbaselineApp.cfg --dostep correct_troposphere | tee log_07_correct_troposphere.txt

# 3. View corrected time-series
view.py timeseries_tropHgt.h5 --nodisplay --save -o tropo_delay.png
```

#### **Config Settings**
```cfg
mintpy.troposphericDelay.method         = height_correlation
mintpy.troposphericDelay.polyOrder      = auto  # 1st order (linear)
mintpy.troposphericDelay.looks          = auto  # 8x multilooking for estimation
mintpy.troposphericDelay.minCorrelation = auto  # 0.0 threshold
```

#### **Results**
- **Average Correlation:** 0.50 (strong topographic relationship)
- **Best Dates:** 20100629 (R=0.64), 20100814 (R=0.61)
- **Worst Dates:** 20071106 (R=-0.44, inverse moisture pattern)
- **Processing Time:** 0.2 seconds
- **New File:** `timeseries_tropHgt.h5`

**[INSERT IMAGE: tropo_delay.png - Time-series showing reduced topographic correlation]**

---

### **Step 8: Orbital Deramping**

#### **Description**
Remove long-wavelength orbital errors that manifest as linear/quadratic "ramps" across the scene. Critical for ALOS-1 due to poor orbit accuracy.

#### **The Issue (First Attempt)**
```
Massive 80 cm displacement gradient in 2010-09-29 acquisition
Linear deramp insufficient to remove complex warping
```
**Cause:** ALOS-1 orbital state vectors degraded over time; ionospheric noise combined with orbital error created non-linear phase surface.

#### **The Solution**
Upgrade from `linear` to `quadratic` deramp to fit complex 2D curved surface.

#### **Code**
```bash
# 1. Remove all existing deramp settings
sed -i '/mintpy.deramp/d' smallbaselineApp.cfg

# 2. Set quadratic deramp
echo 'mintpy.deramp = quadratic' >> smallbaselineApp.cfg

# 3. Verify configuration
grep "mintpy.deramp" smallbaselineApp.cfg

# 4. Remove old linear output
rm -f timeseries_tropHgt_ramp.h5

# 5. Run quadratic deramp
smallbaselineApp.py smallbaselineApp.cfg --dostep deramp | tee log_08_deramp_quad.txt

# 6. View flattened time-series
view.py timeseries_tropHgt_ramp.h5 --nodisplay --save -o timeseries_deramped_quad.png
```

#### **Config Settings**
```cfg
mintpy.deramp          = quadratic  # Upgraded from 'linear'
mintpy.deramp.maskFile = auto       # Uses maskTempCoh.h5
```

#### **Results**
- **Ramp Model:** 2D quadratic polynomial (6 parameters per date)
- **80 cm Gradient:** Successfully neutralized in 2010-09-29
- **Processing Time:** < 1 second
- **New File:** `timeseries_tropHgt_ramp.h5`

**[INSERT IMAGE: timeseries_deramped_quad.png - Time-series after quadratic deramping]**

---

### **Step 9: Topographic Residual Correction**

#### **Description**
Estimate and remove DEM errors by exploiting correlation between phase and perpendicular baseline. Small DEM inaccuracies create "fake" displacement proportional to baseline.

#### **The Issue**
No errors—step automatically re-ran after quadratic deramp update.

#### **The Solution**
Not applicable (step succeeded after providing clean quadratic input).

#### **Code**
```bash
# 1. Run topographic correction (automatically uses quadratic deramped data)
smallbaselineApp.py smallbaselineApp.cfg --dostep correct_topography | tee log_09_correct_topography.txt

# 2. View final cleaned time-series
view.py timeseries_tropHgt_ramp_demErr.h5 --nodisplay --save -o timeseries_final_cleaned.png
```

#### **Config Settings**
```cfg
mintpy.topographicResidual                   = yes
mintpy.topographicResidual.polyOrder         = auto  # 2nd order temporal model
mintpy.topographicResidual.phaseVelocity     = auto  # Uses phase (not velocity)
mintpy.topographicResidual.stepDate          = auto
mintpy.topographicResidual.excludeDate       = auto
mintpy.topographicResidual.pixelwiseGeometry = auto  # Uses pixel-wise inc/slant range
```

#### **Results**
- **DEM Error Range:** -50 to +50 meters (typical for SRTM over rugged terrain)
- **Processing Time:** 32.1 seconds (508,633 pixels)
- **New File:** `timeseries_tropHgt_ramp_demErr.h5` (final cleaned time-series)

**[INSERT IMAGE: timeseries_final_cleaned.png - Time-series with all corrections applied]**

---

## Phase 4: Final Products (Steps 10-12)

### **Step 10: Reference Date**

#### **Description**
Anchor time-series to a specific date (first acquisition by default). All displacement values become relative to this epoch.

#### **The Issue**
No issues—step completed instantly.

#### **The Solution**
Not applicable (step succeeded).

#### **Code**
```bash
# 1. Set reference date (uses first date: 20070621)
smallbaselineApp.py smallbaselineApp.cfg --dostep reference_date
```

#### **Config Settings**
```cfg
mintpy.reference.date = auto  # Uses first date (20070621)
```

#### **Results**
- **Reference Date:** 2007-06-21
- **All Dates Shifted:** Displacement on 2007-06-21 = 0.0 meters for all pixels

---

### **Step 11: Velocity Estimation**

#### **Description**
Fit linear model to time-series to estimate average deformation rate (m/year). Uses ordinary least squares with optional uncertainty quantification.

#### **The Issue**
No issues—inversion completed in 0.2 seconds.

#### **The Solution**
Not applicable (step succeeded).

#### **Code**
```bash
# 1. Estimate velocity
smallbaselineApp.py smallbaselineApp.cfg --dostep velocity | tee log_11_velocity_final.txt

# 2. View velocity map
view.py velocity.h5 --mask maskTempCoh.h5 --nodisplay --save -o velocity_final.png
```

#### **Config Settings**
```cfg
mintpy.timeFunc.polynomial = 1      # Linear model (velocity only)
mintpy.timeFunc.periodic   = auto   # No seasonal terms
mintpy.timeFunc.stepDate   = auto   # No coseismic steps
```

#### **Results**
- **Velocity Range:** -0.10 to +0.26 m/year (-10 to +26 cm/year)
- **Velocity Std Dev:** < 0.01 m/year (very low uncertainty)
- **Deformation Pattern:** Distinct blue cluster (uplift/movement toward satellite) on western side
- **Files Created:** `velocity.h5`, `velocityStd.h5`, `residue.h5`

**[INSERT IMAGE: velocity_final.png - Four-panel plot showing velocity, uncertainty, intercept, residue]**

---

### **Step 12: Geocoding & Export**

#### **Description**
Transform results from radar coordinates (range/azimuth) to geographic coordinates (lat/lon). Generate visualization products for GIS and Google Earth.

#### **The Issue**
No issues—geocoding completed successfully.

#### **The Solution**
Not applicable (step succeeded).

#### **Code**
```bash
# 1. Geocode all products
smallbaselineApp.py smallbaselineApp.cfg --dostep geocode

# 2. Generate Google Earth KMZ
smallbaselineApp.py smallbaselineApp.cfg --dostep google_earth

# 3. Create hillshade overlay
view.py geo/geo_velocity.h5 velocity \
    --mask geo/geo_maskTempCoh.h5 \
    -d geo/geo_geometryRadar.h5 \
    --shade-exag 0.05 \
    --nodisplay --save \
    -o velocity_on_hillshade.png \
    --dpi 300

# 4. Export Shapefile for QGIS
save_qgis.py geo/geo_timeseries_tropHgt_ramp_demErr.h5 \
    -g geo/geo_geometryRadar.h5 \
    -o velocity_points_shp

# 5. Download products to local machine
# (Run on LOCAL machine)
scp -r user@server:/path/to/mintpy/geo/*.{kmz,h5} .
scp -r user@server:/path/to/mintpy/velocity_on_hillshade.png .
scp -r user@server:/path/to/mintpy/velocity_points_shp .
```

#### **Config Settings**
```cfg
mintpy.geocode              = auto  # Enabled (yes)
mintpy.geocode.SNWE         = auto  # Auto-determined extent
mintpy.geocode.laloStep     = auto  # ~90m resolution (0.0008°)
mintpy.geocode.interpMethod = auto  # Nearest neighbor
mintpy.save.kmz             = yes   # Generate KMZ
```

#### **Results**
- **Geographic Extent:** 15.01°N - 15.65°N, 120.86°E - 121.60°E
- **Resolution:** 0.0008° (~90 meters)
- **Grid Size:** 794 rows × 887 columns
- **Files Created:**
  - `geo/geo_velocity.h5` (geocoded velocity)
  - `geo/geo_velocity.kmz` (Google Earth file, 600 DPI)
  - `geo/geo_geometryRadar.h5` (DEM, incidence angle)
  - `velocity_points_shp/` (Shapefile with 116,786 points)

**[INSERT IMAGE: velocity_geocoded_final.png - Velocity map with lat/lon axes and 20km scale bar]**  
**[INSERT IMAGE: velocity_on_hillshade.png - Velocity draped over terrain hillshade]**

---

## Appendix: Configuration Summary

### Critical Parameters for LInOG Processing
## smallbaselineApp

```cfg
########## Load Data ##########
mintpy.load.processor       = isce
mintpy.load.intFile         = no  # Disable wrapped interferograms
mintpy.multilook.ystep      = 1   # No multilooking
mintpy.multilook.xstep      = 1

########## Network Modification ##########
mintpy.network.minCoherence    = 0.7
mintpy.network.keepMinSpanTree = auto
mintpy.network.maskFile        = waterMask.h5
mintpy.network.aoiYX           = 200:300,200:300

########## Reference Point ##########
mintpy.reference.yx           = auto  # Auto-selected (586, 100)
mintpy.reference.minCoherence = auto  # 0.85 threshold

########## Unwrap Error Correction ##########
mintpy.unwrapError.method          = phase_closure
mintpy.unwrapError.connCompMinArea = 100  # Lowered from default 2500

########## Network Inversion ##########
mintpy.networkInversion.weightFunc      = auto  # Variance weighting
mintpy.networkInversion.minTempCoh      = 0.5   # Lowered from 0.7
mintpy.networkInversion.minNormVelocity = auto

########## Tropospheric Correction ##########
mintpy.troposphericDelay.method = height_correlation  # Changed from pyaps

########## Orbital Deramping ##########
mintpy.deramp          = quadratic  # Upgraded from linear
mintpy.deramp.maskFile = auto

########## Topographic Correction ##########
mintpy.topographicResidual                   = yes
mintpy.topographicResidual.polyOrder         = auto
mintpy.topographicResidual.pixelwiseGeometry = auto

########## Velocity Estimation ##########
mintpy.timeFunc.polynomial = 1  # Linear velocity only

########## Geocoding ##########
mintpy.geocode.laloStep = auto  # ~90m resolution
mintpy.save.kmz         = yes
```

### Processing Timeline

| Step | Description | Time | Output File |
|------|-------------|------|-------------|
| 0 | Load Data | ~5 min | `ifgramStack.h5` |
| 1 | Modify Network | 0.3 s | `network.pdf` |
| 2 | Reference Point | < 1 s | `ref_point_check.png` |
| 3 | Quick Overview | 0.1 s | `numTriNonzeroIntAmbiguity.h5` |
| 4 | Unwrap Error | 2.7 s | `unwrapPhase_phaseClosure` |
| 5 | Invert Network | 54.8 s | `timeseries.h5` |
| 6 | Correct Troposphere | 0.2 s | `timeseries_tropHgt.h5` |
| 7 | Deramp (Quadratic) | < 1 s | `timeseries_tropHgt_ramp.h5` |
| 8 | Correct Topography | 32.1 s | `timeseries_tropHgt_ramp_demErr.h5` |
| 9 | Reference Date | < 1 s | (metadata update) |
| 10 | Velocity | 0.2 s | `velocity.h5` |
| 11 | Geocode | ~10 s | `geo/geo_velocity.h5` |
| 12 | Google Earth | 2.0 s | `geo/geo_velocity.kmz` |

### Key Debugging Commands

```bash
# Check HDF5 file structure
h5ls -r filename.h5

# View metadata
info.py filename.h5

# View specific dataset
view.py filename.h5 dataset_name --mask maskTempCoh.h5 --nodisplay --save

# Extract attribute value
python -c "import h5py; f=h5py.File('file.h5','r'); print(f.attrs['REF_X'])"

# Re-run specific step
smallbaselineApp.py smallbaselineApp.cfg --dostep step_name

# View configuration
grep "parameter_name" smallbaselineApp.cfg
```

---

## Final Deliverables for LInOG Project

1. **Time-Series:** `timeseries_tropHgt_ramp_demErr.h5` (12 dates, 113,518 reliable pixels)
2. **Velocity Map:** `velocity.h5` (range: -10 to +26 cm/year)
3. **Google Earth File:** `geo/geo_velocity.kmz` (3D visualization)
4. **GIS Shapefile:** `velocity_points_shp/` (116,786 points with attributes)
5. **Processing Logs:** `log_*.txt` (full traceability)

**Total Processing Time:** ~2 hours (includes debugging iterations)  
**Pixel Coverage:** 22.3% of study area (113,518 / 508,633 pixels)  
**Temporal Coherence:** 0.5 - 1.0 (average: 0.71)

---

**Document Prepared By:** Ariel Nopre, Jr.
**Processing Environment:** ISCE 2.6.3, MintPy 1.5.1, Python 3.9