# MintPy Processing Guide: Manual Ingestion of ALOS PALSAR FBD Data

## Introduction

This Wiki documents the complete workflow for loading and processing **ALOS PALSAR FBD data (Path 448 Frame 0290)** processed with ISCE (`stripmapStack. py`) into MintPy's `smallbaselineApp.py` pipeline.

**Objective:** Enable anyone—even non-specialists—to process ALOS data with MintPy when automated data loaders fail.

**Key Challenge:** The standard `mintpy.load.processor = isce` failed due to: 
- Metadata crashes (`KeyError: HEIGHT`)
- Geometry data type mismatches ("Size Mismatch" errors)
- Missing baseline files for Slave-Slave pairs

**Solution:** "The ROI_PAC Spoof" — Bypass internal ISCE loaders by spoofing data as ROI_PAC format with manual metadata injection.

---

## Table of Contents

1. [Project Setup](#step-1-project-setup)
2. [Directory Structure Verification](#step-2-directory-structure-verification)
3. [Configuration Setup](#step-3-configuration-setup)
4. [Create Generic Metadata](#step-4-create-generic-metadata)
5. [Metadata Injection](#step-5-metadata-injection)
6. [Load Data](#step-6-load-data)
7. [Geometry Construction](#step-7-geometry-construction)
8. [Baseline Reconstruction](#step-8-baseline-reconstruction)
9. [Coordinate Injection](#step-9-coordinate-injection)
10. [Reference Point Selection](#step-10-reference-point-selection)
11. [Quick Overview](#step-11-quick-overview)
12. [Unwrapping Error Correction](#step-12-unwrapping-error-correction)
13. [Network Inversion](#step-13-network-inversion)
14. [Corrections & Velocity Estimation](#step-14-corrections--velocity-estimation)
15. [Geocoding & Export](#step-15-geocoding--export)
16. [Post-Processing (Deramping)](#step-16-post-processing-deramping)
17. [Execution Summary](#execution-summary)
18. [Troubleshooting:  File Mismatch Solutions](#troubleshooting:-file-mismatch-solutions)

---

## Step 1: Project Setup

### Concept
Create a fresh working directory for MintPy processing, separate from your raw ISCE output.

### Command
```bash
mkdir mintpy
cd mintpy
```

### Result
A clean workspace at `/eggraid/home/arieln/projects/linog/insar/448/0290/mintpy`

### Errors Encountered
None at this step.

---

## Step 2: Directory Structure Verification

### Concept
ISCE `stripmapStack` output uses different naming conventions than MintPy tutorials.  You must map your specific file paths correctly.

### Key Differences & Mappings

| Component | Tutorial Default | Your ISCE Output |
|-----------|------------------|------------------|
| Geometry Folder | `geom_master` | `geom_reference` |
| Unwrapped Phase | `filt_*.unw` | `filt_*_snaphu.unw` |
| Coherence | `filt_*.cor` | `filt_*_fixed.cor` |
| Metadata | `masterShelve/data.dat` | `merged/SLC/20070621/referenceShelve/data.dat` |

### Result
Configuration must be customized to match your specific file structure.

### Errors Encountered
Standard MintPy loaders fail due to these path/naming mismatches.

---

## Step 3: Configuration Setup

### Concept
Configure MintPy to use the `roipac` processor instead of `isce`. This bypasses the broken `prep_isce. py` script and allows manual metadata injection.

### Command
Create file `smallbaselineApp.cfg`:

```ini
# =============================================================
# MintPy Configuration for Manual ISCE Ingestion (ROI_PAC Spoof)
# =============================================================

# 1. Load Data - Use ROI_PAC processor to bypass ISCE loader
mintpy.load.processor        = roipac

# Point to our manually created metadata file
mintpy.load.metaFile         = ./manual.rsc

# Point to ISCE file locations (using relative paths)
mintpy.load.unwFile          = ../Igrams/*/filt_*_snaphu. unw
mintpy.load. corFile          = ../Igrams/*/filt_*_fixed.cor
mintpy.load. connCompFile     = ../Igrams/*/filt_*_snaphu.unw.conncomp

# DISABLE Internal Geometry Loading (we will build it manually)
# mintpy.load.demFile          = ... 
# mintpy.load.lookupYFile      = ... 

# 2. Network Settings
mintpy.network.coherenceBased = yes
mintpy.network.minCoherence   = 0.6

# 3. Unwrapping Error Correction
mintpy.unwrapError.method          = bridging
mintpy.unwrapError.connCompMinArea = 200
mintpy.unwrapError.bridgePtsRadius = 50

# 4. Inversion Settings
mintpy.networkInversion.weightFunc      = no
mintpy.networkInversion. minNormVelocity = yes
mintpy.networkInversion. maskDataset     = connectComponent
mintpy.networkInversion.minTempCoh      = 0.4

# 5. Corrections (Disabled due to missing metadata)
mintpy.troposphericDelay.method = no
mintpy.topographicResidual      = no

# 6. Geocoding
mintpy.geocode.laloStep = 0.0012
```

### Result
MintPy is configured to accept manually injected metadata files.

### Errors Encountered
Without this configuration, MintPy crashes with `KeyError: HEIGHT` when trying to parse ISCE shelve/XML files.

---

## Step 4: Create Generic Metadata

### Concept
Create a "master" metadata file containing static satellite parameters.  MintPy needs this to understand the physics of the ALOS sensor.

### Command
Create file `manual.rsc`:

```plaintext
WIDTH             580
FILE_LENGTH       576
WAVELENGTH        0.236057
HEIGHT            691650. 0
EARTH_RADIUS      6371000.0
PLATFORM          ALOS
ORBIT_DIRECTION   DESCENDING
ANTENNA_SIDE      -1
```

> **Note:** Adjust `WIDTH` and `FILE_LENGTH` to match your specific multi-looked image dimensions.

### Result
A reference metadata file that will be copied and extended for each interferogram.

### Errors Encountered
None—this is a manual file creation step.

---

## Step 5: Metadata Injection

### Concept
Since ISCE doesn't create `.rsc` files, we must generate them for every interferogram. This script loops through data folders, extracts dates, and creates the sidecar files MintPy expects.

### Command
Create and run `inject_metadata.sh`:

```bash
#!/bin/bash
# inject_metadata.sh - Generate . rsc metadata for all interferograms

# 1. Define location of your base metadata
BASE_META="manual.rsc"

# 2. Loop through each interferogram folder
for dir in ../Igrams/20*_20*; do
    # Get the folder name (e.g., 20070621_20070921)
    pair_name=$(basename "$dir")
    
    # Extract the full dates (YYYYMMDD)
    date1_long=${pair_name: 0:8}
    date2_long=${pair_name:9:8}
    
    # Convert to ROI_PAC short format (YYMMDD) - stripping the first 2 digits
    date1_short=${date1_long:2:6}
    date2_short=${date2_long:2:6}
    
    # Create the DATE12 line (e.g., DATE12 070621-070921)
    date12_line="DATE12 ${date1_short}-${date2_short}"
    
    # Find the specific files (. unw and .cor) and write their metadata
    find "$dir" -name "filt_*_snaphu.unw" -o -name "filt_*_fixed.cor" | while read filepath; do
        rsc_file="${filepath}. rsc"
        
        # Overwrite with the base physics constants
        cp "$BASE_META" "$rsc_file"
        
        # Append the dynamic date information
        echo "$date12_line" >> "$rsc_file"
        
        echo "Updated:  $rsc_file with $date12_line"
    done
done

echo "Metadata injection complete!"
```

Run it: 
```bash
bash inject_metadata.sh
```

### Result
Every `.unw` and `.cor` file now has a corresponding `.rsc` sidecar file with correct date encoding.

### Errors Encountered
None—the script handles all cases automatically.

---

## Step 6: Load Data

### Concept
Run the MintPy load step to read interferograms and create the HDF5 data stack.

### Command
```bash
# Clean any previous failed attempts
rm -rf inputs

# Run load step
smallbaselineApp.py smallbaselineApp.cfg --dostep load_data
```

### Result
Creates `inputs/ifgramStack.h5` containing all interferogram data.

**Expected Log Output:**
```
create HDF5 file: inputs/ifgramStack.h5 ...  
finished writing to inputs/ifgramStack.h5
```

### Errors Encountered
- May warn about missing baselines (fixed in Step 8)
- Will fail on geometry (fixed in Step 7)

---

## Step 7: Geometry Construction

### Concept
ISCE geometry files (`.rdr`) use mixed data types that the standard loader misidentifies: 
- **Lat/Lon/Height**:  Double Precision (Float64) — loader expects Float32, reads 2x too many numbers
- **Masks**: Byte (UInt8) — loader expects Float32, reads 1/4 the numbers

This script reads files with correct data types and packages them into MintPy's HDF5 format.

### Command
Create and run `build_geometry_v2.py`:

```python
#!/usr/bin/env python3
"""
build_geometry_v2.py - Build geometryRadar.h5 with correct data types
"""
import h5py
import numpy as np
import os

# Configuration (adjust for your dataset)
width = 580
length = 576
output_file = 'inputs/geometryRadar.h5'
geom_dir = '../geom_reference'

print(f"Building {output_file} with corrected data types...")

with h5py.File(output_file, 'w') as f:
    # 1. Write Metadata from manual.rsc
    meta = {}
    with open('manual.rsc', 'r') as rsc: 
        for line in rsc: 
            parts = line.split()
            if len(parts) >= 2:
                meta[parts[0]] = parts[1]
    
    for key, value in meta.items():
        f.attrs[key] = value
    
    # Add dimension attributes
    f.attrs['LENGTH'] = str(length)
    f.attrs['WIDTH'] = str(width)

    # 2. Process each geometry file with correct data type
    
    # --- Height (Float64 input) ---
    if os.path.exists(os.path.join(geom_dir, 'hgt. rdr')):
        print("Processing hgt.rdr (Float64)...")
        data = np.fromfile(os. path.join(geom_dir, 'hgt.rdr'), dtype=np.float64)
        data = data.reshape((length, width))
        f.create_dataset('height', data=data. astype(np.float32), compression='lzf')

    # --- Latitude (Float64 input) ---
    if os.path.exists(os.path.join(geom_dir, 'lat.rdr')):
        print("Processing lat.rdr (Float64)...")
        data = np.fromfile(os.path.join(geom_dir, 'lat.rdr'), dtype=np.float64)
        data = data.reshape((length, width))
        f.create_dataset('latitude', data=data.astype(np.float32), compression='lzf')

    # --- Longitude (Float64 input) ---
    if os.path.exists(os.path.join(geom_dir, 'lon. rdr')):
        print("Processing lon.rdr (Float64)...")
        data = np.fromfile(os.path.join(geom_dir, 'lon.rdr'), dtype=np.float64)
        data = data.reshape((length, width))
        f.create_dataset('longitude', data=data.astype(np.float32), compression='lzf')

    # --- LOS Incidence/Azimuth Angles (Float32 BIL interleaved) ---
    if os.path.exists(os.path. join(geom_dir, 'los. rdr')):
        print("Processing los.rdr (Float32 BIL)...")
        data = np.fromfile(os. path.join(geom_dir, 'los.rdr'), dtype=np.float32)
        if data.size == 2 * width * length:
            data = data.reshape((length, 2, width))
            f.create_dataset('incidenceAngle', data=data[: , 0, :], compression='lzf')
            f.create_dataset('azimuthAngle', data=data[: , 1, :], compression='lzf')

    # --- Shadow Mask (Byte/UInt8 input) ---
    if os.path.exists(os.path.join(geom_dir, 'shadowMask.rdr')):
        print("Processing shadowMask. rdr (Byte)...")
        data = np.fromfile(os.path.join(geom_dir, 'shadowMask.rdr'), dtype=np.uint8)
        data = data.reshape((length, width))
        f.create_dataset('shadowMask', data=data. astype(bool), compression='lzf')

    # --- Water Mask (Byte/UInt8 input) ---
    if os.path.exists(os. path.join(geom_dir, 'waterMask.rdr')):
        print("Processing waterMask.rdr (Byte)...")
        data = np.fromfile(os.path. join(geom_dir, 'waterMask.rdr'), dtype=np.uint8)
        data = data.reshape((length, width))
        f.create_dataset('waterMask', data=data.astype(bool), compression='lzf')

print("Geometry build complete!")
```

Run it:
```bash
python3 build_geometry_v2.py
```

### Result
Creates `inputs/geometryRadar.h5` with correctly typed geometry data.

**Expected Output:**
```
Processing lat.rdr (Float64)...
Processing lon.rdr (Float64)...
Processing hgt.rdr (Float64)...
Processing los.rdr (Float32 BIL)...
Processing shadowMask.rdr (Byte)...
Geometry build complete!
```

### Errors Encountered
**Size Mismatch Error (Before Fix):**
```
Size mismatch for lat.rdr:  Expected 334080, got 668160
```
This indicates Float64 data being read as Float32 (2x size). The script above fixes this. 

---

## Step 8: Baseline Reconstruction

### Concept
ISCE `stripmapStack` outputs baseline files only for Master-Slave connections.  Slave-Slave pair baselines must be calculated algebraically: 

$$B_{perp}(S_1, S_2) = B_{perp}(Master, S_2) - B_{perp}(Master, S_1)$$

### Command
Create and run `reconstruct_baselines.py`:

```python
#!/usr/bin/env python3
"""
reconstruct_baselines.py - Calculate missing Slave-Slave baselines
"""
import h5py
import numpy as np
import os
import glob

# Configuration
h5_file = 'inputs/ifgramStack.h5'
baseline_dir = '../baselines'
master_date = '20070621'  # Your stack master date

print(f"Reconstructing baselines relative to Master: {master_date}...")

# 1. Build Baseline Lookup Table {Date:  Bperp_value}
baseline_lookup = {master_date: 0.0}

# Scan baselines folder for Master_Slave. txt files
files = glob.glob(os.path.join(baseline_dir, f"{master_date}_*. txt"))
files += glob.glob(os.path. join(baseline_dir, f"*_{master_date}. txt"))

print(f"Found {len(files)} baseline files linked to master.")

for filepath in files:
    filename = os.path.basename(filepath)
    parts = filename.replace('. txt', '').split('_')
    
    # Identify slave date
    if parts[0] == master_date: 
        slave_date = parts[1]
    elif parts[1] == master_date:
        slave_date = parts[0]
    else:
        continue
    
    # Parse Bperp value
    try:
        b_top, b_bot = None, None
        with open(filepath, 'r') as f:
            for line in f:
                p = line.split()
                if len(p) >= 2:
                    if p[0] == "PERP_BASELINE_TOP":
                        b_top = float(p[1])
                    elif p[0] == "PERP_BASELINE_BOTTOM":
                        b_bot = float(p[1])
        
        if b_top is not None and b_bot is not None:
            val = (b_top + b_bot) / 2.0
            baseline_lookup[slave_date] = val
    except Exception as e:
        print(f"Error parsing {filename}: {e}")

# 2. Fill in the HDF5 File
with h5py.File(h5_file, 'r+') as f:
    dates = f['date'][:]
    bperp_data = np.zeros(len(dates), dtype=np.float32)
    success_count = 0
    fail_count = 0
    
    for i, date_pair in enumerate(dates):
        d1 = date_pair[0]. decode('utf-8')
        d2 = date_pair[1].decode('utf-8')
        
        # Normalize to 4-digit year
        d1_long = "20" + d1 if len(d1) == 6 else d1
        d2_long = "20" + d2 if len(d2) == 6 else d2
        
        # Calculate:  B(S2) - B(S1)
        if d1_long in baseline_lookup and d2_long in baseline_lookup:
            b1 = baseline_lookup[d1_long]
            b2 = baseline_lookup[d2_long]
            bperp_data[i] = b2 - b1
            success_count += 1
        else:
            print(f"Missing baseline info for {d1_long} or {d2_long}")
            fail_count += 1

    # Write to dataset
    if 'bperp' in f: 
        del f['bperp']
    f.create_dataset('bperp', data=bperp_data)
    
    print(f"\nReconstruction complete.")
    print(f"  Calculated:  {success_count} pairs")
    print(f"  Failed:      {fail_count} pairs")
```

Run it:
```bash
python3 reconstruct_baselines.py
```

### Result
All baseline values are now in `ifgramStack.h5`.

**Expected Output:**
```
Found 11 baseline files linked to master. 
Reconstruction complete.
  Calculated: 34 pairs
  Failed:     0 pairs
```

### Errors Encountered
Warnings for "File not found" on Slave-Slave pairs are expected—the script calculates them algebraically.

---

## Step 9: Coordinate Injection

### Concept
The `quick_overview` step requires `rangeCoord` (Slant Range) and `azimuthCoord` (Time) in the geometry file. Since ISCE doesn't output these explicitly, we inject synthetic grids using standard ALOS parameters.

### Command
Create and run `inject_coords.py`:

```python
#!/usr/bin/env python3
"""
inject_coords.py - Add range and azimuth coordinate grids
"""
import h5py
import numpy as np

# Standard ALOS PALSAR Parameters
STARTING_RANGE = 849000. 0      # meters (approximate)
RANGE_PIXEL_SIZE = 4. 68        # meters (FBD mode)
ORIGINAL_PRF = 2155.2          # Hz
ORIGINAL_HEIGHT = 18432        # Original full-res lines

h5_file = 'inputs/geometryRadar.h5'

print("Injecting Range and Azimuth Coordinates...")

with h5py.File(h5_file, 'r+') as f:
    height_ds = f['height']
    current_length, width = height_ds.shape
    
    # Calculate multi-look factors
    range_looks = 8   # Standard ISCE setting
    az_looks = ORIGINAL_HEIGHT / current_length
    
    print(f"  Dimensions: {current_length} x {width}")
    print(f"  Azimuth Looks: ~{az_looks:.1f}")
    
    # --- Range Coordinate (Slant Range Distance) ---
    range_step = RANGE_PIXEL_SIZE * range_looks
    range_vector = STARTING_RANGE + (np.arange(width, dtype=np.float64) * range_step)
    range_grid = np.tile(range_vector[np.newaxis, :], (current_length, 1)).astype(np.float32)
    
    if 'rangeCoord' in f:
        del f['rangeCoord']
    f.create_dataset('rangeCoord', data=range_grid, compression='lzf')
    
    # --- Azimuth Coordinate (Time) ---
    az_step = (1. 0 / ORIGINAL_PRF) * az_looks
    az_vector = np.arange(current_length, dtype=np.float64) * az_step
    az_grid = np.tile(az_vector[: , np.newaxis], (1, width)).astype(np.float32)
    
    if 'azimuthCoord' in f:
        del f['azimuthCoord']
    f.create_dataset('azimuthCoord', data=az_grid, compression='lzf')
    
    # Update attributes
    f.attrs['STARTING_RANGE'] = str(STARTING_RANGE)
    f.attrs['RANGE_PIXEL_SIZE'] = str(RANGE_PIXEL_SIZE)
    f.attrs['AZIMUTH_PIXEL_SIZE'] = str(az_step)
    f.attrs['PRF'] = str(ORIGINAL_PRF)

print("Success:  Coordinates injected!")
```

Run it:
```bash
python3 inject_coords.py
```

### Result
`geometryRadar.h5` now contains all required coordinate grids. 

### Errors Encountered
Without this step, `quick_overview` crashes with missing coordinate errors.

---

## Step 10: Reference Point Selection

### Concept
Select a stable pixel to anchor the phase measurements. All deformation values are relative to this point.

### Command
```bash
smallbaselineApp.py smallbaselineApp.cfg --dostep reference_point
```

### Result
A reference pixel is automatically selected based on coherence. 

**Expected Output:**
```
random select pixel with coherence > 0.85
y/x: (98, 432)
Add/update ref_x/y attribute to file:  inputs/ifgramStack.h5
```

### Errors Encountered
If no pixel meets the coherence threshold, the step fails.  Lower the threshold in config if needed.

---

## Step 11: Quick Overview

### Concept
Visualize the interferogram network and check for phase closure errors (unwrapping problems).

### Command
```bash
smallbaselineApp.py smallbaselineApp.cfg --dostep quick_overview
```

### Result
Generates `numTriNonzeroIntAmbiguity. png` showing unwrapping error distribution.

**How to Interpret:**
- **Blue Areas (T_int ≈ 0):** High-quality data, consistent unwrapping
- **Red Areas (T_int > 5):** Unwrapping errors, phase jumps need correction
- **Histogram peak near 0:** Clean dataset
- **Histogram peak > 10:** Widespread errors, run `correct_unwrap_error`

### Errors Encountered
Crashes if geometry or reference point is missing (fixed in previous steps).

---

## Step 12: Unwrapping Error Correction

### Concept
Use the "Bridging" method to connect reliable islands of coherence and correct phase jumps.

### Command

**Step 12a: Inject Connected Components**

The bridging method requires Connected Component data from Snaphu.  Create `inject_conncomp.py`:

```python
#!/usr/bin/env python3
"""
inject_conncomp.py - Load connected components into HDF5 stack
"""
import h5py
import numpy as np
import os
import glob

h5_file = 'inputs/ifgramStack.h5'
igram_dir = '../Igrams'

print(f"Injecting Connected Components into {h5_file}...")

with h5py.File(h5_file, 'r+') as f:
    dates = f['date'][:]
    length, width = f['unwrapPhase'].shape[1:]
    num_pairs = len(dates)
    
    print(f"  Target Dimensions: {length} x {width}")
    
    cc_stack = np.zeros((num_pairs, length, width), dtype=np.int32)
    count = 0
    
    for i, date_pair in enumerate(dates):
        d1 = date_pair[0].decode('utf-8')
        d2 = date_pair[1]. decode('utf-8')
        d1 = "20" + d1 if len(d1) == 6 else d1
        d2 = "20" + d2 if len(d2) == 6 else d2
        pair_name = f"{d1}_{d2}"
        
        search_path = os.path.join(igram_dir, pair_name, "filt_*_snaphu.unw. conncomp")
        files = glob.glob(search_path)
        
        if files:
            filepath = files[0]
            file_size = os.path.getsize(filepath)
            expected_pixels = length * width
            
            # Detect data type based on file size
            if file_size == expected_pixels: 
                dtype = np.uint8
            elif file_size == expected_pixels * 4:
                dtype = np.int32
            else:
                print(f"  Warning: {pair_name} size mismatch")
                continue
            
            try:
                data = np.fromfile(filepath, dtype=dtype).reshape(length, width)
                cc_stack[i, :, :] = data. astype(np.int32)
                count += 1
            except Exception as e:
                print(f"  Error reading {pair_name}: {e}")
        else:
            print(f"  Warning: File not found for {pair_name}")
    
    if 'connectComponent' in f:
        del f['connectComponent']
    f. create_dataset('connectComponent', data=cc_stack, compression='lzf')
    
    print(f"\nSuccess!  Injected components for {count} pairs.")
```

Run it:
```bash
python3 inject_conncomp. py
```

**Step 12b: Find Stable Reference Pixel**

If the reference point falls in a masked area, find a new one with `find_stable_pixel.py`:

```python
#!/usr/bin/env python3
"""
find_stable_pixel. py - Find reference pixel valid in ALL interferograms
"""
import h5py
import numpy as np
from skimage import morphology

h5_file = 'inputs/ifgramStack.h5'
min_area = 200  # Must match config

print(f"Scanning for stable reference pixel (min component size: {min_area})...")

with h5py.File(h5_file, 'r+') as f:
    if 'connectComponent' not in f:
        print("Error: connectComponent not found!")
        exit(1)
    
    data = f['connectComponent'][:]
    num_pairs, rows, cols = data.shape
    
    # Start with all pixels as candidates
    common_mask = np.ones((rows, cols), dtype=bool)
    
    for i in range(num_pairs):
        mask_layer = data[i] != 0
        mask_clean = morphology.remove_small_objects(mask_layer, min_size=min_area, connectivity=1)
        common_mask &= mask_clean
        
        if i % 5 == 0:
            print(f"  Processed pair {i+1}/{num_pairs}...")
    
    valid_y, valid_x = np.where(common_mask)
    count = len(valid_y)
    
    print(f"Found {count} valid pixels stable in ALL pairs.")
    
    if count > 0:
        idx = count // 2
        new_y, new_x = valid_y[idx], valid_x[idx]
        
        print(f"Selected Reference Point: y={new_y}, x={new_x}")
        
        f.attrs['REF_Y'] = int(new_y)
        f.attrs['REF_X'] = int(new_x)
        print("Success:  Updated ifgramStack.h5 attributes.")
    else:
        print("FAILURE: No stable pixel found.")
        print("Action: Reduce 'mintpy. unwrapError. connCompMinArea' in config.")
```

Run it:
```bash
python3 find_stable_pixel.py
```

**Step 12c: Run Correction**
```bash
smallbaselineApp.py smallbaselineApp.cfg --dostep correct_unwrap_error
```

### Result
Creates `unwrapPhase_bridging` dataset, ready for inversion.

### Errors Encountered
- **KeyError:  connectComponent** — Fixed by `inject_conncomp.py`
- **ValueError: reference point not included** — Fixed by `find_stable_pixel.py`

---

## Step 13: Network Inversion

### Concept
Invert the network of interferograms into a time-series of deformation for each acquisition date.

### Command

**Step 13a: Inject Look Factors (if missing)**

```python
#!/usr/bin/env python3
"""
inject_looks.py - Add missing look factor attributes
"""
import h5py

h5_file = 'inputs/ifgramStack.h5'
alooks = 32  # Original 18432 lines / Current 576 lines
rlooks = 8   # Standard ISCE setting

print(f"Injecting Look Factors...")

with h5py.File(h5_file, 'r+') as f:
    f.attrs['ALOOKS'] = str(alooks)
    f.attrs['RLOOKS'] = str(rlooks)
    print(f"  Set ALOOKS = {alooks}")
    print(f"  Set RLOOKS = {rlooks}")

print("Success!")
```

Run if you get `KeyError: 'ALOOKS'`:
```bash
python3 inject_looks.py
```

**Step 13b: Run Inversion**
```bash
smallbaselineApp.py smallbaselineApp.cfg --dostep invert_network
```

### Result
Creates: 
- `timeseries. h5` — Raw displacement history
- `temporalCoherence.h5` — Inversion quality metric

### Errors Encountered
- **KeyError: 'ALOOKS'** — Fixed by `inject_looks.py`
- **TypeError (Python 3.14)** — Fixed by strict masking (set all partial pixels to NaN)
- **RuntimeError:  Not enough reliable pixels** — Lower `mintpy.min. tempCoh` threshold

---

## Step 14: Corrections & Velocity Estimation

### Concept
Apply corrections and estimate linear deformation rate (velocity) for each pixel.

### Command
```bash
# Ensure corrections are disabled (missing metadata)
grep -q "troposphericDelay. method = no" smallbaselineApp.cfg || \
    echo "mintpy.troposphericDelay. method = no" >> smallbaselineApp.cfg

grep -q "topographicResidual = no" smallbaselineApp.cfg || \
    echo "mintpy.topographicResidual = no" >> smallbaselineApp. cfg

# Run from RMS analysis through velocity
smallbaselineApp.py smallbaselineApp.cfg --start residual_RMS --end velocity
```

### Result
Creates `velocity. h5` containing:
- `velocity` — Deformation rate (m/year)
- `velocityStd` — Uncertainty
- `intercept` — Value at reference date

### Errors Encountered
- **KeyError: 'CENTER_LINE_UTC'** — Disabled tropospheric correction
- **Missing STARTING_RANGE** — Disabled topographic correction

---

## Step 15: Geocoding & Export

### Concept
Transform results from radar coordinates to geographic coordinates (lat/lon) and export for Google Earth.

### Command
```bash
# Clean previous attempts
rm -rf geo

# Run geocoding
smallbaselineApp. py smallbaselineApp.cfg --dostep geocode

# Export to Google Earth
smallbaselineApp.py smallbaselineApp.cfg --dostep google_earth
```

**Manual KMZ Generation (if automated export fails):**
```bash
# With masking disabled to show all data
save_kmz.py geo/geo_velocity.h5 -o geo/geo_velocity_nomask.kmz --mask no
```

### Result
Creates:
- `geo/geo_velocity.h5` — Geocoded velocity data
- `geo/geo_velocity. kmz` — Google Earth overlay

### Errors Encountered
- **Missing LENGTH/WIDTH attributes** — Inject via Python (see Step 7)
- **TypeError: radius_of_influence** — Set `mintpy.geocode.laloStep = 0.0012` in config

---

## Step 16: Post-Processing (Deramping)

### Concept
Remove large-scale error trends (atmospheric/orbital ramps) to reveal local deformation patterns.

### Command
```bash
# 1. Generate coherence mask (threshold 0.4)
generate_mask.py geo/geo_avgSpatialCoh.h5 -m 0.4 -o geo/mask_04_for_ramp.h5

# 2. Remove linear ramp using the mask
remove_ramp.py geo/geo_velocity.h5 -s linear -m geo/mask_04_for_ramp.h5 \
    -o geo/geo_velocity_deramped_04.h5

# 3. Generate final KMZ (no masking to show all data)
save_kmz.py geo/geo_velocity_deramped_04.h5 \
    -o geo/geo_velocity_deramped_04_nomask.kmz --mask no
```

### Result
Final deramped velocity map with regional trends removed.

### Errors Encountered
- **Coherence threshold too high (0.8)** — Resulted in impossible velocities due to insufficient valid pixels
- **Solution:** Use threshold matching data quality (0.4 for vegetated ALOS data)

---

## Execution Summary

### Quick Reference Checklist

```bash
# 1. Setup
mkdir mintpy && cd mintpy
# Create smallbaselineApp.cfg and manual.rsc

# 2. Metadata Injection
bash inject_metadata.sh

# 3. Load Data
rm -rf inputs
smallbaselineApp.py smallbaselineApp.cfg --dostep load_data

# 4. Build Geometry
python3 build_geometry_v2.py

# 5. Reconstruct Baselines
python3 reconstruct_baselines.py

# 6. Inject Coordinates
python3 inject_coords.py

# 7. Reference Point
smallbaselineApp.py smallbaselineApp.cfg --dostep reference_point

# 8. Quick Overview
smallbaselineApp.py smallbaselineApp.cfg --dostep quick_overview

# 9. Unwrapping Correction
python3 inject_conncomp.py
python3 find_stable_pixel.py
smallbaselineApp.py smallbaselineApp.cfg --dostep correct_unwrap_error

# 10. Inversion
python3 inject_looks.py  # if needed
smallbaselineApp.py smallbaselineApp.cfg --dostep invert_network

# 11. Corrections & Velocity
smallbaselineApp.py smallbaselineApp.cfg --start residual_RMS --end velocity

# 12. Geocoding & Export
rm -rf geo
smallbaselineApp.py smallbaselineApp.cfg --dostep geocode
smallbaselineApp.py smallbaselineApp.cfg --dostep google_earth

# 13. Post-Processing
generate_mask.py geo/geo_avgSpatialCoh.h5 -m 0.4 -o geo/mask_04_for_ramp.h5
remove_ramp.py geo/geo_velocity.h5 -s linear -m geo/mask_04_for_ramp. h5 \
    -o geo/geo_velocity_deramped_04.h5
save_kmz.py geo/geo_velocity_deramped_04.h5 \
    -o geo/geo_velocity_deramped_04_nomask. kmz --mask no
```

---

## Troubleshooting:  File Mismatch Solutions

| Problem | Symptom | Solution |
|---------|---------|----------|
| **Missing . rsc metadata** | `KeyError: HEIGHT` or `KeyError: WIDTH` | Run `inject_metadata.sh` |
| **Geometry Size Mismatch** | `Expected 334080, got 668160` | Use `build_geometry_v2.py` with correct dtypes (Float64 for coords, Byte for masks) |
| **Missing Baselines** | Warnings about Slave-Slave pairs | Run `reconstruct_baselines.py` |
| **Missing ConnectedComponents** | `KeyError: connectComponent` | Run `inject_conncomp.py` |
| **Invalid Reference Point** | `ValueError: reference point not included` | Run `find_stable_pixel.py` |
| **Missing Look Factors** | `KeyError: 'ALOOKS'` | Run `inject_looks.py` |
| **Missing Coordinates** | Crash on `quick_overview` | Run `inject_coords.py` |
| **Empty Velocity Map** | All pixels masked out | Lower coherence threshold, use `--mask no` |
| **Large-scale Gradient** | Red-to-blue ramp across image | Run `remove_ramp.py` with appropriate mask |
| **Geocoding TypeError** | `radius_of_influence must be number` | Set `mintpy.geocode.laloStep = 0.0012` |
| **Tropospheric Error** | `KeyError: 'CENTER_LINE_UTC'` | Set `mintpy.troposphericDelay.method = no` |

---

## Conclusion

This workflow demonstrates that **any ALOS ISCE dataset can be processed with MintPy**, even when: 
- Automated loaders fail
- Metadata is missing or incompatible
- Data types are mismatched
- Python version causes compatibility issues

The key is the **"ROI_PAC Spoof"** approach: bypass broken loaders by manually injecting simple text metadata and rebuilding HDF5 files with correct data types.

**Final Outputs:**
- `velocity.h5` — Linear velocity in radar coordinates
- `geo/geo_velocity.kmz` — Google Earth overlay
- `geo/geo_velocity_deramped_04_nomask.kmz` — Corrected, deramped velocity map

---

*For questions or contributions, please open an issue in this repository.*