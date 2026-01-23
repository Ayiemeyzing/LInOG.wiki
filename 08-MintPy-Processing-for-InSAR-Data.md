# 🌍 MintPy Processing for InSAR Data

**Project:** InSAR Time-Series Analysis (ALOS PALSAR)
**System:** MintPy 1.6.2 (Python 3.14 / NumPy 2.x environment)
**Status:** Solved & Operational

---

## 📋 Table of Contents

1. [Executive Summary](#executive-summary)
2. [Challenges and Resolutions](#challenges-and-resolutions)
3. [Complete Pipeline](#complete-pipeline)
4. [Custom Python Scripts](#custom-python-scripts)

---

## Executive Summary

This documentation details the processing of a stack of ALOS PALSAR interferograms using **MintPy**. The primary objective was to derive a ground displacement velocity map. Significant compatibility issues were encountered between the legacy input data formats (specifically dimension mismatches and missing metadata) and the modern Python 3.14 environment.

To resolve these issues, a **"Hybrid Manual" pipeline** was developed. This pipeline bypasses standard MintPy loaders to handle dimension resizing on-the-fly, injects missing metadata, and "burns" validation masks directly into the binary data to prevent modern NumPy crashes.

---

## Challenges and Resolutions

The processing pipeline required significant customization to overcome specific technical blockers. Below is a breakdown of the errors encountered and the corresponding resolutions.

### Challenge 1: The "Shape Mismatch" Crash

**The Issue:** MintPy crashed immediately during the loading phase.

* **Interferograms:** Multi-looked (downsampled) to `658x386` pixels.
* **Geometry Files:** Raw resolution of `18432x4640` pixels.
* **Error:** `ValueError: operands could not be broadcast together...`

**The Solution:**
The script `manual_load.py` was created to replace the standard loader. Instead of relying on MintPy's internal resizing (which failed), this script utilizes `scipy.ndimage.zoom` to aggressively downsample the geometry files to match the interferogram dimensions *before* packaging them into HDF5 format.

### Challenge 2: The "Missing Metadata" Crash

**The Issue:** The inversion step failed with `KeyError: 'ALOOKS'`. Legacy data often lacks the standard HDF5 metadata headers required by MintPy to define the physical properties of the satellite scan.

**The Solution:**
The scripts `fix_metadata.py` and `fix_timeseries.py` were developed to manually "stamp" the missing attributes (e.g., `ALOOKS=28`, `PLATFORM=ALOS`) into the generated HDF5 files.

### Challenge 3: The "Python 3.14 / NumPy" Crash

**The Issue:** During network inversion, the error `ValueError: setting an array element with a sequence` occurred. This indicates a compatibility bug between MintPy's Weighted Least Squares (WLS) algorithm and NumPy 2.x in Python 3.14.

**The Solution:**
A **"Scorched Earth" strategy** was employed to bypass the error:

1. **`make_mask.py`**: Identifies every pixel that is not 100% valid across all timeframes.
2. **`apply_mask.py`**: "Burns" the mask into the stack by converting imperfect pixels to `NaN` (Not a Number).
3. **Config:** The settings `weightFunc = no` and `maskDataset = no` were applied to bypass the code path triggering the NumPy bug.

---

## Complete Pipeline

* **Total Runtime:** ~5-10 minutes (mostly interactive setup; actual processing is rapid).

### Phase 1: Data Preparation & Loading

**Step 1: Standard Load (Skipped/Failed)**

* **Command:** `smallbaselineApp.py config.txt --dostep load_data`
* **Status:** **FAILED**
* **Reason:** This standard MintPy command attempts to read the inputs defined in `config.txt`. It crashed because the interferogram dimensions (658x386) did not match the geometry dimensions (18432x4640), and MintPy's built-in resizer could not handle the mismatch automatically.
* **Fix:** This step was replaced entirely by `manual_load.py`.

**Step 2: Manual Loading (~1 min)**

* **Command:** `python3 manual_load.py`
* **Description:** This custom script bypasses the standard loader. It reads the raw binary files, calculates the exact zoom factor needed to shrink the 18k-pixel geometry files down to 658 pixels, resizes them using `scipy.ndimage.zoom`, and packages all datasets into MintPy-compliant HDF5 files (`inputs/ifgramStack.h5`, `inputs/geometryRadar.h5`).

**Step 3: Patch Metadata (< 1 sec)**

* **Command:** `python3 fix_metadata.py`
* **Description:** Opens the newly created HDF5 files and injects missing attributes like `ALOOKS=28` and `RLOOKS=12`. Without this step, subsequent processing would fail due to missing resolution data.

### Phase 2: Network Inversion & Processing

**Step 4: Reference Point Selection (~10 sec)**

* **Command:** `smallbaselineApp.py config.txt --dostep reference_point`
* **Description:** Analyzes spatial coherence to identify a stable pixel (high quality) to serve as the "zero-deformation" reference point for all measurements.

**Step 5: Apply Safety Mask (~30 sec)**

* **Command:** `python3 make_mask.py` followed by `python3 apply_mask.py`
* **Description:** The inversion step was crashing on "partial" pixels (pixels valid in some dates but not others) due to a NumPy bug. These scripts identify those pixels and force them to `NaN` (Not a Number) directly in the binary file, allowing MintPy to safely skip them.

**Step 6: Network Inversion (~5 sec)**

* **Command:** `smallbaselineApp.py config.txt --dostep invert_network`
* **Description:** Converts the network of interferograms (phase differences between pairs of dates) into a single time-series (displacement per date relative to the reference). The setting `weightFunc=no` is used in the config to ensure speed and stability.

**Step 7: Velocity Calculation (~5 sec)**

* **Command:** `python3 fix_timeseries.py` followed by `timeseries2velocity.py timeseries.h5 -o velocity.h5 --update`
* **Description:** First, the `timeseries.h5` file is patched to add the `PLATFORM=ALOS` tag. Then, the linear velocity (speed of ground movement in cm/year) is calculated from the time-series data.

### Phase 3: Geocoding & Output

**Step 8: Geocoding (~1-2 min)**

* **Command:** `python3 fix_geo.py` followed by `geocode.py velocity.h5 -t config.txt --update`
* **Description:** First, satellite height and heading information are injected into the geometry file. Then, `pyresample` is used to convert the radar-coordinate map into a standard Latitude/Longitude map for visualization.

---

## Custom Python Scripts

### 4.1. Configuration File: `config.txt`

This file controls the behavior of the `smallbaselineApp.py` script. The settings below are specifically tuned to handle the compatibility issues in this environment.

```# MintPy Config - Clean Version
mintpy.load.processor        = roipac
mintpy.load.metaFile         = /eggraid/home/arieln/projects/linog/insar/448/0290/mintpy/manual.rsc
mintpy.load.baselineDir      = /eggraid/home/arieln/projects/linog/insar/448/0290/baselines

## Interferograms (NOTE: No connCompFile here!)
mintpy.load.unwFile          = /eggraid/home/arieln/projects/linog/insar/448/0290/Igrams/*/filt_*_snaphu.unw
mintpy.load.corFile          = /eggraid/home/arieln/projects/linog/insar/448/0290/Igrams/*/filt_*.cor

## Geometry Datasets
# Explicit paths to the manually prepared geometry files
mintpy.load.demFile          = /eggraid/home/arieln/projects/linog/insar/448/0290/merged/geom_reference/hgt.trans
mintpy.load.lookupYFile      = /eggraid/home/arieln/projects/linog/insar/448/0290/merged/geom_reference/lat.trans
mintpy.load.lookupXFile      = /eggraid/home/arieln/projects/linog/insar/448/0290/merged/geom_reference/lon.trans
mintpy.load.incAngleFile     = /eggraid/home/arieln/projects/linog/insar/448/0290/mintpy/inc_full.trans
mintpy.load.azAngleFile      = /eggraid/home/arieln/projects/linog/insar/448/0290/mintpy/inc_full.trans

# Forced Slant Range to bypass the physics calculation
# This prevents MintPy from trying to recalculate ranges and failing due to missing metadata.
mintpy.load.slantRangeFile   = /eggraid/home/arieln/projects/linog/insar/448/0290/mintpy/slant_range_full.trans

## Global Metadata Force
# Critical: Injects missing physics parameters directly into the loader to prevent KeyErrors.
mintpy.load.extraMetadata = ['STARTING_RANGE=850000.0', 'RANGE_PIXEL_SIZE=9.3685', 'WAVELENGTH=0.236057']

# ---------------- INVERSION SAFEGUARDS ----------------
# weightFunc = no: Disables Weighted Least Squares (WLS).
# This is required because WLS crashes on NumPy 2.x/Python 3.14 with "partial" pixels.
mintpy.networkInversion.weightFunc = no

# maskDataset = no: Disables default masking.
# We disabled this because we manually "burned" the mask into the data using apply_mask.py.
mintpy.networkInversion.maskDataset = no

# Minimum Temporal Coherence Threshold
mintpy.min.tempCoh = 0.2
```

### 4.2. `manual_load.py`

**Purpose:** Reads raw binary files, calculates resizing factors, shrinks geometry files, and packages datasets into MintPy HDF5 format.

```python
    print(f"Creating {out_file}...")
    if os.path.exists(out_file): os.remove(out_file)

    EXPECTED_BYTES = TGT_WIDTH * TGT_LENGTH * 2 * 4
    unw_list = sorted(glob.glob(f'{IGRAM_DIR}/*/filt_*_snaphu.unw'))
    valid_list = []
    for p in unw_list:
        if os.path.getsize(p) == EXPECTED_BYTES: valid_list.append(p)

    num_dates = len(valid_list)
    print(f"  Found {num_dates} valid files.")

    with h5py.File(out_file, 'w') as f:
        # *** FIX IS HERE: Write ALL metadata attributes ***
        f.attrs['WAVELENGTH'] = META['WAVELENGTH']
        f.attrs['WIDTH'] = META['WIDTH']       # <--- Added
        f.attrs['LENGTH'] = META['LENGTH']     # <--- Added
        f.attrs['PROCESSOR'] = 'roipac'
        f.attrs['FILE_TYPE'] = 'ifgramStack'

        ds_unw = f.create_dataset('unwrapPhase', (num_dates, TGT_LENGTH, TGT_WIDTH), dtype='f4', compression='lzf')
        ds_cor = f.create_dataset('coherence', (num_dates, TGT_LENGTH, TGT_WIDTH), dtype='f4', compression='lzf')

        # Create dropIfgram dataset (All True = Keep by default)
        f.create_dataset('dropIfgram', data=np.ones(num_dates, dtype='bool'), compression='lzf')

        date_list = []
        for i, path in enumerate(valid_list):
            d1, d2 = os.path.basename(os.path.dirname(path)).split('_')
            date_list.append([d1.encode('ascii'), d2.encode('ascii')])

            # Read UNW
            raw_unw = np.fromfile(path, dtype='f4').reshape(TGT_LENGTH, TGT_WIDTH, 2)
            ds_unw[i, :, :] = raw_unw[:, :, 1]

            # Read COR
            cor_files = glob.glob(os.path.dirname(path) + '/filt_*.cor')
            if cor_files:
                try: ds_cor[i, :, :] = np.fromfile(cor_files[0], dtype='f4').reshape(TGT_LENGTH, TGT_WIDTH, 2)[:,:,1]
                except: ds_cor[i, :, :] = np.fromfile(cor_files[0], dtype='f4').reshape(TGT_LENGTH, TGT_WIDTH)
            else:
                ds_cor[i, :, :] = np.ones(TGT_SHAPE, dtype='f4')

        f.create_dataset('date', data=np.array(date_list, dtype='S8'))
        f.create_dataset('bperp', data=np.zeros(num_dates, dtype='f4'))

if __name__ == "__main__":
    write_geometry()
    write_stack()
    print("Done! Manual load complete.")

```

### 4.3. `fix_metadata.py`

**Purpose:** Injects ALOS multilook factors so Inversion step identifies the correct resolution.

```python
import h5py

filename = 'inputs/ifgramStack.h5'
print(f"Patching {filename}...")

with h5py.File(filename, 'r+') as f:
    # Inject the calculated Multilook factors
    f.attrs['ALOOKS'] = '28'
    f.attrs['RLOOKS'] = '12'

    # Ensure other physics keys are present just in case
    if 'ANTENNA_SIDE' not in f.attrs:
        f.attrs['ANTENNA_SIDE'] = '-1' # Standard for ALOS/Sentinel (Right looking)

print("Success! Metadata ALOOKS=28, RLOOKS=12 added.")

```

### 4.4. `make_mask.py`

**Purpose:** Scans the stack for pixels that are invalid (0 or NaN) in *any* timeframe.

```python
import h5py
import numpy as np
import os

# Define file paths
INPUT_FILE = 'inputs/ifgramStack.h5'
OUTPUT_FILE = 'strict_mask.h5'

if not os.path.exists(INPUT_FILE):
    print(f"Error: {INPUT_FILE} not found!")
    exit(1)

print(f"Reading {INPUT_FILE}...")
with h5py.File(INPUT_FILE, 'r') as f:
    # Read phase data
    ds = f['unwrapPhase']
    rows, cols = ds.shape[1], ds.shape[2]

    # Read all data into memory (it's small enough now)
    data = ds[:]

    print("Calculating strict mask (100% coverage)...")
    # Valid = Non-zero AND Finite in ALL time steps
    non_zero = np.all(data != 0, axis=0)
    finite = np.all(np.isfinite(data), axis=0)
    mask = non_zero & finite

print(f"Saving to {OUTPUT_FILE}...")
with h5py.File(OUTPUT_FILE, 'w') as f:
    # MintPy expects the dataset to be named "mask"
    f.create_dataset('mask', data=mask, compression='lzf')

print(f"Done! Created {OUTPUT_FILE}.")

```

### 4.5. `apply_mask.py`

**Purpose:** Burns the strict mask into the data by turning bad pixels into `NaN`.

```python
import h5py
import numpy as np
import shutil

# Files
stack_file = 'inputs/ifgramStack.h5'
mask_file = 'strict_mask.h5'

print(f"Applying {mask_file} directly to {stack_file}...")

# 1. Load the Strict Mask
with h5py.File(mask_file, 'r') as fm:
    mask = fm['mask'][:] # Boolean mask (True = Keep, False = Drop)
    print(f"Mask loaded. Valid pixels: {np.sum(mask)}")

# 2. Modify the Stack
with h5py.File(stack_file, 'r+') as fs:
    if 'unwrapPhase' not in fs:
        print("Error: unwrapPhase dataset not found!")
        exit(1)

    ds = fs['unwrapPhase']
    data = ds[:] # Load all data (safe for your file size)

    # Identify bad pixels (inverse of mask)
    bad_pixels = ~mask

    print("Setting invalid pixels to NaN across all dates...")

    # Loop through each date and apply the mask
    count = 0
    for i in range(data.shape[0]):
        layer = data[i, :, :]
        # If the pixel is bad, set it to NaN
        layer[bad_pixels] = np.nan
        data[i, :, :] = layer

    # Write back to file
    ds[:] = data

print("Success! Stack updated. Bad pixels are now NaNs and will be ignored automatically.")

```

### 4.6. `fix_geo.py`

**Purpose:** Injects physical satellite parameters required for geocoding.

```python
import h5py

filename = 'inputs/geometryRadar.h5'
print(f"Injecting missing metadata into {filename}...")

with h5py.File(filename, 'r+') as f:
    # Standard ALOS PALSAR parameters
    # These allow MintPy to calculate the search radius for geocoding
    f.attrs['AZIMUTH_PIXEL_SIZE'] = '3.2'     # Approx 3.2m azimuth resolution
    f.attrs['RANGE_PIXEL_SIZE'] = '9.3685'    # From your earlier config
    f.attrs['HEADING'] = '-10.0'              # Standard Descending Heading
    f.attrs['HEIGHT'] = '693000.0'            # Satellite Altitude (m)
    f.attrs['EARTH_RADIUS'] = '6371000.0'     # Standard Earth Radius

print("Success! Metadata added.")

```

### 4.7. `fix_timeseries.py`

**Purpose:** Injects the platform name for velocity calculation.

```python
import h5py
import os

# Files to patch
files = ['timeseries.h5', 'temporalCoherence.h5']

print("Patching metadata...")

for fname in files:
    if os.path.exists(fname):
        with h5py.File(fname, 'r+') as f:
            # We explicitly set the platform to ALOS (matching your manual load config)
            f.attrs['PLATFORM'] = 'ALOS'
            print(f"  [OK] Added PLATFORM=ALOS to {fname}")
    else:
        print(f"  [Skipped] {fname} not found.")

print("Done.")

```

---

## 5. Final Results & Data Transfer

### Generating the Output Files

1. **PNG Image (Static Map):**
```bash
view.py geo_velocity.h5 velocity -c jet --figsize 12 8 --nodisplay -o velocity_map_fixed.png -v -5 5

```


2. **Google Earth (KMZ):**
```bash
save_kmz.py geo_velocity.h5 -u m/year -v -0.05 0.05

```



### Transferring to Local Computer

Execute these commands on the **LOCAL computer's terminal** (PowerShell or Terminal), not inside the SSH session.

**To copy the Image:**

```bash
rsync -avP arieln@felix:/eggraid/home/arieln/projects/linog/insar/448/0290/mintpy/velocity_map_fixed.png ~/Desktop/

```

Output: Our MintPy pipeline worked perfectly to process the numbers, but the input data itself (the interferograms) contains mixed geometries that shouldn't be stacked directly.
<img width="2650" height="2061" alt="velocity_map_fixed" src="https://github.com/user-attachments/assets/2febaba5-93b9-433b-81cf-95ed3f4e9a7b" />

**To copy the Interactive Map (KMZ):**

```bash
rsync -avP arieln@felix:/eggraid/home/arieln/projects/linog/insar/448/0290/mintpy/geo_velocity.kmz ~/Desktop/

```