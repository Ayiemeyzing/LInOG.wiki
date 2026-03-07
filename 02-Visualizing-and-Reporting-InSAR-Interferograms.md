# Visualizing and Reporting InSAR Interferograms

This Wiki documents the workflow for transferring ISCE interferograms from a server to your local machine, visualizing them interactively using `mdx.py`, and generating high-resolution report grids with custom Python scripts.

---

## 1. Transferring Files from Server

Transfer the filtered interferogram files (`.int`) and their metadata (`.xml`) from your remote server to your local machine.

**Command:**

```bash
rsync -avh --progress "arieln@felix:/eggraid/home/arieln/projects/linog/insar/448/0290/Igrams/*/filt*.int*" .
```

**Command Explanation:**

- **`rsync`**: For file transfer/synchronization.
- **`-a` (archive)**: Preserves file attributes.
- **`-v` (verbose)**: Prints progress.
- **`-h` (human-readable)**: Better output formatting.
- **`--progress`**: Shows transfer progress.
- **Source**: `"arieln@felix:..."` (wildcard grabs both `.int` and `.int.xml` files).
- **Destination**: `.` (current directory).

---

## 2. Interactive Visualization (`mdx.py`)

`mdx.py` is the ISCE visualizer. It's useful for quickly inspecting interferogram data quality before report generation.

### Viewing a Single Interferogram

```bash
mdx.py filt_20070621_20080206.int
```

### Viewing Multiple Interferograms (One by One)

Opening all files at once (`mdx.py *.int`) can crash the system. Use a loop instead:

```bash
for file in filt*.int; do 
  echo "Viewing $file"
  mdx.py "$file"
done
```

- Inspects images one at a time: close (`q`) to move to the next.
- `Ctrl+C` stops the loop.

---

## 3. Generating High-Resolution Images (`save_insar_images.py`)

This script converts `.int` files into two high-resolution JPEG images:
  1. **Phase:** Raw color fringes (deformation).
  2. **Combined:** Fused image (phase + magnitude), similar to `mdx.py`.

### Save the following as `save_insar_images.py`:

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.colors as mcolors
import isceobj
import sys
import os

# --- USER SETTINGS (EDIT THESE) ---
DOWNSAMPLE = 1       # 1 = Full Resolution, 10 = Quick Preview
OUTPUT_DPI = 600     # Output JPEG DPI
# ----------------------------------

def stretch_magnitude(mag, low_pct=1, high_pct=99):
    valid_mag = mag[mag > 1e-6]
    if valid_mag.size == 0: return np.zeros_like(mag)
    p_low, p_high = np.percentile(valid_mag, [low_pct, high_pct])
    return (np.clip(mag, p_low, p_high) - p_low) / (p_high - p_low)

def save_images(filename):
    if not filename.endswith('.int'): return
    print(f"Processing {filename}...")
    try:
        img = isceobj.createImage()
        img.load(filename + '.xml')
        data = np.memmap(filename, dtype=np.complex64, mode='r', shape=(img.length, img.width))
        data = np.flipud(data[::DOWNSAMPLE, ::DOWNSAMPLE])
        phase = np.angle(data)
        mag = stretch_magnitude(np.abs(data))
        phase_norm = (phase + np.pi) / (2 * np.pi)
        rgb_combined = mcolors.hsv_to_rgb(np.dstack((phase_norm, np.ones_like(phase), mag)))
        plt.imsave(filename.replace('.int', '_phase.jpg'), phase, cmap='jet', dpi=OUTPUT_DPI)
        plt.imsave(filename.replace('.int', '_combined.jpg'), rgb_combined, dpi=OUTPUT_DPI)
    except Exception as e:
        print(f"Error on {filename}: {e}")

if __name__ == "__main__":
    files = [f for f in os.listdir('.') if f.startswith('filt') and f.endswith('.int')]
    for f in sorted(files): save_images(f)
```

**Edit as Needed:**
- `DOWNSAMPLE = 1`: Change for quick/low-res previews.
- `OUTPUT_DPI = 600`: Adjust the output quality.

**Key Concepts:**
- `np.memmap`: Loads large files without crashing.
- `np.flipud`: North is up.
- `stretch_magnitude`: Enhances image contrast.
- `mcolors.hsv_to_rgb`: Combines color and magnitude.

---

## 4. Creating the Report Grid (`create_grid.py`)

This script compiles the generated images into a professional US Letter PDF-ready sheet:
- **3 Rows × 4 Pairs:** Each pair = Phase (left) + Combined (right).
- **Spacers:** Visually group image pairs.

### Save the following as `create_grid.py`:

```python
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import math
import glob
import os

# --- USER SETTINGS (EDIT) ---
PATH_NUM = "448"
FRAME_NUM = "0290"
FIG_WIDTH = 11      # US Letter
FIG_HEIGHT = 8.5
# ----------------------------

WIDTH_RATIOS = [1, 1, 0.4, 1, 1, 0.4, 1, 1, 0.4, 1, 1]
COLS_TOTAL = 11

def create_grid(date_list, page_num):
    fig, axes = plt.subplots(3, COLS_TOTAL, figsize=(FIG_WIDTH, FIG_HEIGHT), 
                             gridspec_kw={'width_ratios': WIDTH_RATIOS})
    fig.suptitle(f"Path {PATH_NUM} Frame {FRAME_NUM} - Page {page_num}", fontsize=14, weight='bold', y=0.96)
    for ax in axes.flatten(): ax.axis('off')
    for i, date_string in enumerate(date_list):
        if i >= 12: break 
        row = i // 4
        col_start = (i % 4) * 3 
        try:
            img_p = mpimg.imread(f"filt_{date_string}_phase.jpg")
            img_c = mpimg.imread(f"filt_{date_string}_combined.jpg")
            axes[row, col_start].imshow(img_p)
            axes[row, col_start].set_title(f"{date_string}\n(Phase)", fontsize=5, weight='bold')
            axes[row, col_start + 1].imshow(img_c)
            axes[row, col_start + 1].set_title(f"{date_string}\n(Combined)", fontsize=5, weight='bold')
        except:
            print(f"Missing images for {date_string}")
    plt.subplots_adjust(left=0.05, right=0.95, top=0.90, bottom=0.05, wspace=0.05, hspace=0.25)
    plt.savefig(f"Path{PATH_NUM}_Frame{FRAME_NUM}_Report_Page_{page_num}.jpg", dpi=300)
    plt.close()

if __name__ == "__main__":
    phase_files = sorted(glob.glob("*_phase.jpg"))
    unique_dates = [p.replace("filt_", "").replace("_phase.jpg", "") for p in phase_files]
    for i in range(math.ceil(len(unique_dates)/12)):
        create_grid(unique_dates[i*12 : (i+1)*12], i + 1)
```

**Edit as Needed:**
- `PATH_NUM`, `FRAME_NUM`: Update for your report.
- `FIG_WIDTH/HEIGHT`: For paper size adjustments (e.g., A4).

**Key Concepts:**
- `WIDTH_RATIOS`: Defines grid layout for image pairs and spacers.
- `wspace=0.05`: Ensures Phase and Combined images are visually grouped.

---

## Summary Workflow

1. **Sync:** Use `rsync` to download files.
2. **Inspect:** Loop through `.int` files with `mdx.py` to check quality.
3. **Generate:** Execute `python save_insar_images.py` to create images.
4. **Report:** Run `python create_grid.py` to compile the report.
5. **Clean Up:** Remove `.jpg` files with `rm *.jpg` if you need a fresh start.

---

## Authors & Acknowledgments

- **Processed by:** Ariel
- **Project Lead:** John Dale B. Dianala, DPhil
- **Project:** Leveraging InSAR for Observation and modeling of earthquake Generators (LInOG) 
- **Date:** January 08, 2026

---