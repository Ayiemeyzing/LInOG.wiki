# 🌍 LInOG InSAR Processing Guide

> **Welcome!** This wiki walks you through the complete InSAR (Interferometric Synthetic Aperture Radar) processing pipeline for the **LInOG** (Luzon Island Geodetic) project using **ALOS-1 PALSAR** satellite data and the **ISCE2** software.

---

## Table of Contents

- [What is InSAR?](#-what-is-insar)
- [Pipeline Overview](#️-pipeline-overview)
- [Estimated Time](#-estimated-time)
- [Quick Start Checklist](#-quick-start-checklist)
- [How to Use This Guide](#-how-to-use-this-guide)
- [1. Prerequisites & Setup](#1-prerequisites--setup)
  - [1.1 What You Need Before Starting](#11-what-you-need-before-starting)
  - [1.2 Bash / Unix Survival Guide](#12-bash--unix-survival-guide)
  - [1.3 Vim Survival Guide](#13-vim-survival-guide)
  - [1.4 Set Up Your ~/bin Directory](#14-set-up-your-bin-directory)
  - [1.5 Configure Your PATH Variable](#15-configure-your-path-variable)
  - [1.6 Set Up Bash Aliases](#16-set-up-bash-aliases-optional-but-recommended)
  - [1.7 Monitor System Resources with htop](#17-monitor-system-resources-with-htop)
- [2. Directory Organization](#2-directory-organization)
  - [2.1 Server Directory Map](#21-server-directory-map)
  - [2.2 Setting Up Your Working Directory](#22-setting-up-your-working-directory)
- [3. Pre-Stack Processing](#3-pre-stack-processing)
  - [3.1 Overview](#31-overview)
  - [3.2 Find and Link Source Data](#32-step-1-find-and-link-source-data)
  - [3.3 Unzip the Data](#33-step-2-unzip-the-data)
  - [3.4 Unpack All Data into SLC Directory](#34-step-3-unpack-all-data-into-slc-directory)
- [4. DEM Preparation](#4-dem-preparation)
  - [4.1 Create Your NASA EarthData .netrc File](#41-step-1-create-your-nasa-earthdata-netrc-file)
  - [4.2 Copy the Pre-Made LInOG DEM](#42-step-2a-copy-the-pre-made-linog-dem-recommended)
  - [4.3 Download Your Own SRTM DEM](#43-step-2b-download-your-own-srtm-dem)
  - [4.4 IfSAR DEM](#44-ifsar-dem)
- [5. Stack Configuration & Baselines](#5-stack-configuration--baselines)
  - [5.1 Key Concepts](#51-key-concepts)
  - [5.2 Generate the Baseline Plot](#52-step-1-generate-the-baseline-plot)
  - [5.3 Review the Baseline Plot](#53-step-2-review-the-baseline-plot)
  - [5.4 Re-run with Your Chosen Reference Date](#54-step-3-re-run-with-your-chosen-reference-date)
- [6. ISCE2 Processing — Running the Pipeline](#6-isce2-processing--running-the-pipeline)
  - [6.1 Understanding Run Files](#61-understanding-run-files)
  - [6.2 Running the Pipeline](#62-running-the-pipeline)
  - [6.3 Quick-Reference Command Summary](#63-quick-reference-command-summary)
  - [6.4 Monitoring Progress](#64-monitoring-progress)
- [7. Post-Processing & Quality Control](#7-post-processing--quality-control)
  - [7.1 What to Check After Processing](#71-what-to-check-after-processing)
  - [7.2 Key Output Files](#72-key-output-files)
  - [7.3 Known Issue: FBS vs FBD Multilooking](#73--known-issue-fbs-vs-fbd-multilooking)
- [8. Troubleshooting & FAQ](#8-troubleshooting--faq)
- [9. References & Resources](#9-references--resources)
  - [Glossary](#-glossary)

---

## 🤔 What is InSAR?

**InSAR** stands for **Interferometric Synthetic Aperture Radar**. It's a remote sensing technique that uses radar satellite images taken at different times to measure ground surface deformation (movement) with millimeter-to-centimeter precision. Think of it like comparing two photos of the same landscape taken months or years apart — except using radar waves instead of visible light.

**Why it matters:** InSAR helps scientists detect earthquakes, volcanic activity, landslides, land subsidence, and tectonic plate movements.

---

## 🗺️ Pipeline Overview

Here is the big picture of what you'll be doing, from raw data to results:

```
┌─────────────────────────────────────────────────────────────────┐
│                    LInOG InSAR Pipeline                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📥 STEP 1: Find & link source data        (find_alos.sh)      │
│       │                                                         │
│       ▼                                                         │
│  📦 STEP 2: Unzip raw ALOS data            (unzip_ALOS-SLC.py) │
│       │                                                         │
│       ▼                                                         │
│  🔄 STEP 3: Unpack into SLC directory      (run_unpack_all.py)  │
│       │                                                         │
│       ▼                                                         │
│  🔑 STEP 4: Set up .netrc credentials      (vim ~/.netrc)       │
│       │                                                         │
│       ▼                                                         │
│  🏔️ STEP 5: Prepare DEM (elevation model)  (dem.py / copy)     │
│       │                                                         │
│       ▼                                                         │
│  📊 STEP 6: Configure stack & baselines    (stackStripMap.py)   │
│       │                                                         │
│       ▼                                                         │
│  ⚙️ STEP 7: Run ISCE2 processing steps     (run_01 → run_08)   │
│       │                                                         │
│       ▼                                                         │
│  🧹 STEP 8: Post-processing & cleanup                          │
│       │                                                         │
│       ▼                                                         │
│  📈 STEP 9: Results & quality control                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## ⏱️ Estimated Time

| Phase | Estimated Time |
|-------|---------------|
| Setup & Prerequisites | 1–2 hours (one-time) |
| Pre-stack processing (Steps 1–3) | 1–3 hours |
| DEM preparation (Steps 4–5) | 15–45 minutes |
| Stack configuration (Step 6) | 30 minutes |
| ISCE processing (Step 7) | 6–24+ hours (depending on data volume) |
| Post-processing (Steps 8–9) | 1–2 hours |

---

## 📋 Quick Start Checklist

- [ ] I have SSH access to the server (e.g., `felix`)
- [ ] I have a NASA EarthData account ([register here](https://urs.earthdata.nasa.gov) — free)
- [ ] My `~/.netrc` file is configured with EarthData credentials
- [ ] My `~/.bash_aliases` are set up
- [ ] I have copied scripts to `~/bin`
- [ ] I know which ALOS track/frame I'm processing (e.g., track `448`, frame `0290`)

---

## 📖 How to Use This Guide

1. **Read sections in order** — they follow the pipeline sequence
2. **Copy-paste commands** — every command is ready to use (just replace placeholders in `[brackets]`)
3. **Look for these icons:**
   - 💡 = Tip or explanation
   - ⚠️ = Warning — pay attention!
   - 📋 = Checklist item
   - ���� = Where to look for more info
   - ✅ = Verification step — how to check it worked

> **Started:** 18 December 2025 by jdbd
> **Last updated:** 06 March 2026

---

---

# 1. Prerequisites & Setup

Before touching any InSAR data, you need to set up your environment. This is a **one-time** setup.

---

## 1.1 What You Need Before Starting

| Requirement | Description | How to Get It |
|------------|-------------|---------------|
| **Server access** | SSH login to the processing server (e.g., `felix`) | Ask your supervisor or system admin |
| **NASA EarthData account** | Free account for downloading elevation data (DEMs) | Register at [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov) |
| **Your track & frame numbers** | Identifies which satellite data strip to process | Ask your supervisor (e.g., track `448`, frame `0290`) |
| **Basic terminal knowledge** | Navigating directories, running commands | See [Section 1.2](#12-bash--unix-survival-guide) below |

---

## 1.2 Bash / Unix Survival Guide

> 💡 **New to the command line?** Here are the essential commands you'll use throughout this guide.

### Navigating

| Command | What It Does | Example |
|---------|-------------|---------|
| `cd [path]` | **C**hange **d**irectory (go to a folder) | `cd ~/projects/linog` |
| `cd ..` | Go up one directory level | `cd ..` |
| `cd ~` | Go to your home directory | `cd ~` |
| `pwd` | **P**rint **w**orking **d**irectory (show where you are) | `pwd` → `/home/arieln` |
| `ls` | **L**i**s**t files in current directory | `ls` |
| `ls -la` | List ALL files (including hidden) with details | `ls -la` |

### File Operations

| Command | What It Does | Example |
|---------|-------------|---------|
| `cp [source] [destination]` | **C**o**p**y a file | `cp file.txt backup.txt` |
| `cp -r [dir] [destination]` | Copy a directory (and everything inside it) | `cp -r DEM/ ~/backup/` |
| `mv [source] [destination]` | **M**o**v**e or rename a file | `mv old.txt new.txt` |
| `rm [file]` | **R**e**m**ove (delete) a file ⚠️ **permanent!** | `rm junk.txt` |
| `mkdir [name]` | **M**a**k**e a new **dir**ectory | `mkdir DEM` |
| `cat [file]` | Display file contents | `cat .netrc` |
| `vim [file]` | Open the Vim text editor | `vim .netrc` |

### Useful Shortcuts

| Shortcut | What It Does |
|----------|-------------|
| `Tab` key | Auto-complete file/directory names |
| `↑` arrow | Scroll through previous commands |
| `Ctrl + C` | Cancel/stop a running command |
| `Ctrl + D` | Log out of terminal session |

---

## 1.3 Vim Survival Guide

> 💡 **What is Vim?** Vim is a powerful terminal-based text editor found on virtually every Unix/Linux system. It has two main modes: **Normal mode** (for navigation and commands) and **Insert mode** (for typing text). This confuses beginners at first, but the basics are simple.

### The Two Modes You Need to Know

```
┌──────────────────────────────────────────────────┐
│                                                  │
│   NORMAL MODE  ──── press i ────►  INSERT MODE   │
│   (commands)   ◄─── press Esc ───  (typing)      │
│                                                  │
└──────────────────────────────────────────────────┘
```

- When you first open Vim, you are in **Normal mode** — keypresses are interpreted as commands, not text.
- Press **`i`** to enter **Insert mode** — now you can type text normally.
- Press **`Esc`** to return to **Normal mode**.

### Essential Vim Commands

> ⚠️ All commands below are typed in **Normal mode** (press `Esc` first if you're unsure).

| Action | Keys | Description |
|--------|------|-------------|
| **Open a file** | `vim filename` | Run this in your terminal |
| **Enter Insert mode** | `i` | Start typing text at cursor position |
| **Return to Normal mode** | `Esc` | Stop typing, go back to command mode |
| **Save the file** | `:w` then `Enter` | **W**rite (save) the file |
| **Quit Vim** | `:q` then `Enter` | **Q**uit (only works if no unsaved changes) |
| **Save and quit** | `:wq` then `Enter` | **W**rite and **q**uit — the one you'll use most! |
| **Quit without saving** | `:q!` then `Enter` | Force quit, discard all changes |
| **Undo** | `u` | Undo the last change |
| **Redo** | `Ctrl + r` | Redo (undo the undo) |
| **Delete a line** | `dd` | Deletes the entire line the cursor is on |
| **Go to end of file** | `G` (capital) | Jump to the last line |
| **Go to beginning of file** | `gg` | Jump to the first line |
| **Open new line below** | `o` | Creates a new line below cursor and enters Insert mode |
| **Search for text** | `/searchterm` then `Enter` | Press `n` for next match, `N` for previous |

### Vim Cheat Sheet — The Only Workflow You Need

```bash
# 1. Open a file
vim myfile.txt

# 2. Press i to start typing
# 3. Type or edit your text
# 4. Press Esc when done typing
# 5. Type :wq and press Enter to save and exit
```

> 💡 **Stuck in Vim?** Press `Esc` a few times, then type `:q!` and press `Enter`. This will force-quit without saving. You can always start over.

---

## 1.4 Set Up Your `~/bin` Directory

> 💡 **What is `~/bin`?** It's a personal folder for scripts and tools. When it's in your PATH (see below), you can run any script inside it from anywhere, just by typing its name.

```bash
# Create your personal bin directory (if it doesn't exist)
mkdir -p ~/bin

# Copy all LInOG processing scripts from the shared repository
cp /eggraid/sbin/*.py ~/bin/
cp /eggraid/sbin/*.sh ~/bin/

# Make all scripts executable
chmod +x ~/bin/*
```

### ✅ Verify:
```bash
ls ~/bin/
# You should see scripts like: find_alos.sh, unzip_ALOS-SLC.py,
# unzip_ALOS-SLC-pol.py, run_unpack_all_cli.py, poststep04_cleanup.py, etc.
```

---

## 1.5 Configure Your PATH Variable

> 💡 **What is PATH?** It's an environment variable that tells the system where to look for programs. By adding `~/bin` to your PATH, you can type `find_alos.sh` instead of `/home/yourusername/bin/find_alos.sh`.

```bash
# Open your bash profile in Vim
vim ~/.bashrc
```

### Add these lines at the bottom:

1. Press `G` to jump to the end of the file
2. Press `o` to open a new line below and enter Insert mode
3. Type:

```bash
# === LInOG InSAR Processing ===
export PATH="$HOME/bin:$PATH"
```

4. Press `Esc`, then type `:wq` and press `Enter`

### Reload so changes take effect:
```bash
source ~/.bashrc
```

### ✅ Verify:
```bash
echo $PATH
# You should see /home/yourusername/bin at the beginning

which find_alos.sh
# Should print: /home/yourusername/bin/find_alos.sh
```

---

## 1.6 Set Up Bash Aliases (Optional but Recommended)

> 💡 **What are aliases?** Shortcuts for long commands you type frequently.

```bash
vim ~/.bash_aliases
```

### Add useful shortcuts:

1. Press `i` to enter Insert mode
2. Type:

```bash
# Quick navigation
alias cdlinog='cd ~/projects/linog/insar'
alias cdwork='cd /eggraid/home/$USER/projects'

# Quick process monitoring
alias htop='htop -u $USER'

# Useful listing
alias ll='ls -lah'
alias la='ls -A'
```

3. Press `Esc`, then type `:wq` and press `Enter`

### Reload:
```bash
source ~/.bashrc
```

---

## 1.7 Monitor System Resources with `htop`

> 💡 **What is `htop`?** A visual tool that shows you how much CPU and memory your processing jobs are using — like "Task Manager" on Windows.

```bash
# Launch htop
htop
```

**Key things to look for:**
- **CPU bars** at the top → shows how busy each processor core is
- **Mem bar** → shows total memory usage
- **Your processes** → listed below with CPU% and MEM% columns

**Useful htop shortcuts:**

| Key | Action |
|-----|--------|
| `F5` | Tree view (see parent/child processes) |
| `u` | Filter by user (type your username) |
| `F9` | Kill a stuck process |
| `q` | Quit htop |

> ⚠️ **Important:** Always check `htop` before running heavy processing (like `parallel` jobs) to make sure the server isn't overloaded by other users.

---

---

# 2. Directory Organization

Understanding where files live is critical. Here's the directory structure used for LInOG processing.

---

## 2.1 Server Directory Map

```
/eggraid/                            ← Shared network storage drive
├── sbin/                            ← 📦 Shared scripts (DO NOT modify — copy to ~/bin)
│   ├── find_alos.sh
│   ├── unzip_ALOS-SLC.py
│   ├── unzip_ALOS-SLC-pol.py
│   ├── run_unpack_all_cli.py
│   └── poststep04_cleanup.py
│
├── data/                            ← 📂 Shared datasets
│   ├── dems/
│   │   └── srtm/linog/DEM/         ← Pre-stitched SRTM DEM for LInOG
│   └── alos/                        ← Raw ALOS PALSAR data archive
│
└── home/                            ← 👤 User home directories
    └── [your_username]/
        └── projects/
            └── linog/
                └── insar/
                    └── [track]/     ← e.g., 448
                        └��─ [frame]/ ← e.g., 0290
                            ├── raw/         ← Symlinks to source data
                            ├── unzipped/    ← Unzipped ALOS files
                            ├── SLC/         ← Unpacked SLC images
                            ├── DEM/         ← Digital Elevation Model
                            ├── run_files/   ← ISCE2 processing scripts
                            ├── pairs.pdf    ← Baseline plot
                            └── ...          ← Other ISCE outputs
```

---

## 2.2 Setting Up Your Working Directory

```bash
# Create your project directory structure
# Replace [track] and [frame] with your actual values (e.g., 448 and 0290)

mkdir -p ~/projects/linog/insar/[track]/[frame]
cd ~/projects/linog/insar/[track]/[frame]

# Example for track 448, frame 0290:
mkdir -p ~/projects/linog/insar/448/0290
cd ~/projects/linog/insar/448/0290
```

### ✅ Verify:
```bash
pwd
# Should show: /eggraid/home/yourusername/projects/linog/insar/448/0290
# (or /home/yourusername/projects/linog/insar/448/0290 depending on setup)
```

> 💡 **What are track and frame?** Satellites follow fixed orbits called "tracks" (or paths). Each track is divided into "frames" — rectangular sections of the Earth's surface. Together, track + frame identify the specific area on the ground that the satellite imaged. For LInOG, we use ALOS track **448**, frame **0290**.

---

---

# 3. Pre-Stack Processing

This section covers turning raw ALOS satellite data into organized SLC (Single Look Complex) images ready for interferometric processing.

---

## 3.1 Overview

```
Raw ALOS archive → Symlinked → Unzipped → Unpacked to SLC
```

| Step | Script | Input | Output |
|------|--------|-------|--------|
| Find & link data | `find_alos.sh [path] [frame]` | Path + frame numbers | Symlinks in `raw/` |
| Unzip data | `unzip_ALOS-SLC.py` | Zipped files | Unzipped folders |
| Unpack to SLC | `run_unpack_all_cli.py` | Unzipped folders | SLC directory |

---

## 3.2 Step 1: Find and Link Source Data

> 💡 **What is a symlink?** A symbolic link (symlink) is like a shortcut. Instead of copying huge radar data files (which can be many gigabytes), we create "pointers" to where the original files live. This saves disk space.

### Command Syntax

```
find_alos.sh [path] [frame]
```

| Argument | Description | Format | Example |
|----------|-------------|--------|---------|
| `[path]` | The satellite orbit path (track) number | **3 characters** (zero-padded) | `448` |
| `[frame]` | The frame number within that path | **4 characters** (zero-padded) | `0290` |

> 💡 **Why these specific formats?**
> - **Path (3 characters):** ALOS orbit paths are numbered with up to 3 digits. If your path number is shorter, pad with leading zeros (e.g., path 45 → `045`).
> - **Frame (4 characters):** Frames are numbered with up to 4 digits. If shorter, pad with leading zeros (e.g., frame 290 → `0290`).
>
> These formats match the naming conventions used in the ALOS data archive on the server.

### Running the command:

```bash
# Make sure you're in your working directory
cd ~/projects/linog/insar/448/0290

# Run find_alos.sh with your path and frame numbers
find_alos.sh 448 0290
```

### More examples for other tracks/frames:

```bash
# Path 447, Frame 0290
find_alos.sh 447 0290

# Path 448, Frame 0300
find_alos.sh 448 0300

# A shorter path number — pad with leading zero
# Path 45, Frame 0620
find_alos.sh 045 0620
```

> ⚠️ **Common mistakes:**
> - ❌ `find_alos.sh 448 290` — frame must be **4 characters** → use `0290`
> - ❌ `find_alos.sh 48 0290` — path must be **3 characters** → use `048`
> - ❌ `find_alos.sh` (with no arguments) — will not work; you must supply both path and frame
> - ✅ `find_alos.sh 448 0290` — correct!

### ✅ Verify:
```bash
ls -la raw/
# You should see symlinks (shown with -> arrows) pointing to /eggraid/data/alos/...
# Example output:
# lrwxrwxrwx 1 user group  72 Mar  6 10:15 ALPSRP073530290-L1.0.zip -> /eggraid/data/alos/...
# lrwxrwxrwx 1 user group  72 Mar  6 10:15 ALPSRP080240290-L1.0.zip -> /eggraid/data/alos/...

# Count how many data files were found:
ls raw/ | wc -l
# This tells you how many ALOS scenes are available for your path/frame
```

> ⚠️ **Troubleshooting:** If `ls raw/` shows nothing or the directory doesn't exist:
> - Double-check your path and frame numbers with your supervisor
> - Make sure you used the correct character padding (3 for path, 4 for frame)
> - Verify the raw data exists on the server: `ls /eggraid/data/alos/`

---

## 3.3 Step 2: Unzip the Data

> 💡 **What's happening?** The raw ALOS data comes in compressed (zipped) archives. This step extracts them.

### Option A: Unzip ALL data (FBS + FBD)

```bash
python ~/bin/unzip_ALOS-SLC.py
```

### Option B: Unzip only a specific polarization mode

> 💡 **FBS vs FBD:** ALOS PALSAR has two main modes:
> - **FBS** (Fine Beam Single) — single polarization, higher range resolution
> - **FBD** (Fine Beam Dual) — dual polarization, lower range resolution
>
> The mode affects pixel size and how we process the data later.

```bash
# Unzip only FBS data
unzip_ALOS-SLC-pol.py --pol FBS

# Unzip only FBD data
unzip_ALOS-SLC-pol.py --pol FBD

# See all available options
unzip_ALOS-SLC-pol.py --help
```

> 💡 **Tip:** You can also copy this script from `/eggraid/sbin/unzip_ALOS-SLC-pol.py` to your personal `~/bin` if it's not there already.

### ✅ Verify:
```bash
ls unzipped/
# You should see folders with ALOS scene IDs (dates)
# Each folder should contain .LED, .IMG, and other files
```

---

## 3.4 Step 3: Unpack All Data into SLC Directory

> 💡 **What is SLC?** SLC stands for **Single Look Complex**. It's a processed radar image format where each pixel contains both amplitude (brightness) and phase (wave timing) information. The phase is what makes interferometry possible.

```bash
# This reads the unzipped data and creates properly formatted SLC files
run_unpack_all_cli.py
```

### ✅ Verify:
```bash
ls SLC/
# You should see directories named by date (e.g., 20070125, 20070612, 20090626)
# Each should contain .slc and .xml files

# Count how many dates you have:
ls SLC/ | wc -l
# This tells you how many SAR acquisitions are available
```

> ⚠️ **Troubleshooting:** If `run_unpack_all_cli.py` fails:
> - Check that `unzipped/` directory has data: `ls unzipped/`
> - Check for error messages — they usually indicate missing files or permission issues
> - Make sure ISCE2 is loaded in your environment: `which stripmapApp.py`

---

---

# 4. DEM Preparation

> 💡 **What is a DEM?** A **Digital Elevation Model** is a 3D representation of the Earth's surface (a grid of elevation values). InSAR processing needs a DEM to:
> 1. Remove the topographic phase (the radar signal change caused by terrain, not ground movement)
> 2. Geocode results (place them on a map)

> ⚠️ **Important:** You **must** set up your `.netrc` credentials file **before** downloading a DEM. Even if you plan to copy the pre-made DEM, set up `.netrc` now — you'll need it for other downloads later.

---

## 4.1 Step 1: Create Your NASA EarthData `.netrc` File

> 💡 **What is `.netrc`?** It's a hidden file that stores your login credentials so that scripts (like `dem.py`) can automatically authenticate when downloading data from NASA servers. The `.` at the beginning means it's hidden — you won't see it with a normal `ls`, but `ls -la` will show it.

> 📋 **Prerequisite:** You must have a NASA EarthData account. Register for free at [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov) if you haven't already.

### Steps:

```bash
# 1. Go to your home directory
cd ~

# 2. Open (or create) the .netrc file in Vim
vim .netrc
```

### Inside Vim, type exactly these 3 lines (replacing with YOUR credentials):

1. Press `i` to enter Insert mode
2. Type the following (replace the placeholder values with your real login):

```text
machine urs.earthdata.nasa.gov
login your_earthdata_login_name
password your_earthdata_password
```

3. Press `Esc` to return to Normal mode
4. Type `:wq` and press `Enter` to save and exit

```bash
# 3. Secure the file so only you can read it
chmod 600 ~/.netrc
```

### ✅ Verify it worked:
```bash
# Check the file exists and has correct permissions
ls -la ~/.netrc
# Should show: -rw-------  (only you can read/write)

# Check the contents
cat ~/.netrc
# You should see your 3 lines displayed
```

> ⚠️ **Security:** Never share your `.netrc` file or commit it to Git. The `chmod 600` command ensures only you can read it.

---

## 4.2 Step 2a: Copy the Pre-Made LInOG DEM (Recommended)

A stitched SRTM DEM already exists for the LInOG study area. This is the fastest option and **does not require downloading anything**.

```bash
# Make sure you're in your frame working directory
cd ~/projects/linog/insar/448/0290

# Copy the DEM directory
cp -r /eggraid/data/dems/srtm/linog/DEM .
```

### ✅ Verify:
```bash
ls DEM/
# You should see files like:
# demLat_N14_N18_Lon_E120_E123.dem.wgs84
# demLat_N14_N18_Lon_E120_E123.dem.wgs84.xml
# demLat_N14_N18_Lon_E120_E123.dem.wgs84.vrt
```

> 💡 If you copied the pre-made DEM, you can **skip** Section 4.3 and go straight to [Section 5: Stack Configuration](#5-stack-configuration--baselines).

---

## 4.3 Step 2b: Download Your Own SRTM DEM

> Use this **only if** you are processing a different area outside the LInOG AOI, or need a custom DEM.

> ⚠️ **Prerequisites:**
> - Your `~/.netrc` file **must** be configured (see [Section 4.1](#41-step-1-create-your-nasa-earthdata-netrc-file))
> - ISCE2 must be loaded in your environment (`conda activate isce2` or equivalent)

### Step-by-step:

```bash
# 1. Make sure you're in your frame working directory
cd ~/projects/linog/insar/448/0290

# 2. Create and enter the DEM directory
mkdir DEM
cd DEM
```

```bash
# 3. Download and stitch SRTM tiles using ISCE2's dem.py
#    Replace [min_lat] [max_lat] [min_lon] [max_lon] with your bounding box
dem.py -a stitch -b [min_lat] [max_lat] [min_lon] [max_lon] -r -s 1 -c -u http://step.esa.int/auxdata/dem/SRTMGL1/
```

### For LInOG specifically:
```bash
dem.py -a stitch -b 14 18 120 123 -r -s 1 -c -u http://step.esa.int/auxdata/dem/SRTMGL1/
```

> 💡 **What do these flags mean?**
>
> | Flag | Meaning |
> |------|---------|
> | `-a stitch` | Action: download individual tiles and stitch (mosaic) them together |
> | `-b 14 18 120 123` | Bounding box: latitudes 14°N to 18°N, longitudes 120°E to 123°E |
> | `-r` | Create a reference (WGS84) version of the DEM |
> | `-s 1` | 1 arc-second resolution (~30 m pixel size) |
> | `-c` | Correct for Earth's curvature |
> | `-u http://...` | URL of the DEM data server (ESA STEP mirror) |

```bash
# 4. Clean up temporary tile files (we only need the final stitched result)
rm demLat*.dem demLat*.dem.xml demLat*.dem.vrt
```

> 💡 **Why do we delete these files?** The `dem.py` script first downloads individual 1°×1° tiles (named like `demLat_N14_Lon_E120.dem`), then stitches them into one big file. We only need the final stitched output, so we delete the individual tiles to save disk space. The stitched file will have a name like `demLat_N14_N18_Lon_E120_E123.dem.wgs84`.

```bash
# 5. Go back to your working directory
cd ..
```

### ✅ Verify:
```bash
ls DEM/
# Should have the stitched .dem.wgs84 file and its .xml and .vrt companions
# Example: demLat_N14_N18_Lon_E120_E123.dem.wgs84

# Check the file is not empty
ls -lh DEM/
# The .dem.wgs84 file should be several hundred MB in size
```

> ⚠️ **If `dem.py` fails with a 401 error:**
> 1. Check your `.netrc` file: `cat ~/.netrc`
> 2. Check file permissions: `ls -la ~/.netrc` (must show `-rw-------`)
> 3. Make sure all 3 lines are correct — no extra spaces or missing lines
> 4. Test your credentials by logging in at [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov)
> 5. Try again — sometimes the server is temporarily down

---

## 4.4 IfSAR DEM

> 🚧 **Status: Pending / TO DO**
>
> IfSAR (Interferometric SAR) DEM integration for the LInOG project is under development. This section will be updated when available.

---

---

# 5. Stack Configuration & Baselines

This is where you tell ISCE2 how to pair your SAR images and set key processing parameters.

---

## 5.1 Key Concepts

> 💡 **Important terms for beginners:**
>
> | Term | Meaning |
> |------|---------|
> | **Stack** | The collection of all your SAR images for one area |
> | **Reference (master) date** | One image chosen as the "anchor" that all others are compared to |
> | **Baseline** | The distance between satellite positions for two acquisitions |
> | **Perpendicular baseline** | Component of baseline perpendicular to the radar look direction (affects InSAR quality) |
> | **Temporal baseline** | Time gap between two acquisitions |
> | **Interferogram** | The result of comparing two SAR images — encodes ground deformation |
> | **Multilooking** | Averaging neighboring pixels to reduce noise (at the cost of resolution) |

---

## 5.2 Step 1: Generate the Baseline Plot

The baseline plot helps you visualize all your SAR acquisitions in time vs. perpendicular baseline space, so you can pick the best reference date.

```bash
# Make sure you're in your frame working directory
cd ~/projects/linog/insar/448/0290

# Generate baseline plot (this does NOT process data yet — it plans the stack)
stackStripMap.py -W interferogram --nofocus \
  -s SLC \
  -d DEM/demLat_N14_N18_Lon_E120_E123.dem.wgs84 \
  -t 730 \
  -b 1500 \
  -a 28 \
  -r 12 \
  -u snaphu
```

> 💡 **What do these parameters mean?**
>
> | Parameter | Value | Meaning |
> |-----------|-------|---------|
> | `-W interferogram` | — | Workflow type: generate interferograms |
> | `--nofocus` | — | Skip focusing (data is already SLC) |
> | `-s SLC` | SLC | Path to the SLC directory |
> | `-d DEM/...` | DEM file | Path to the DEM file |
> | `-t 730` | 730 days | Maximum temporal baseline (time gap between pairs) |
> | `-b 1500` | 1500 m | Maximum perpendicular baseline |
> | `-a 28` | 28 | Number of looks in **azimuth** direction (along-track averaging) |
> | `-r 12` | 12 | Number of looks in **range** direction (across-track averaging) |
> | `-u snaphu` | snaphu | Phase unwrapping method |

---

## 5.3 Step 2: Review the Baseline Plot

The command above generates a file called `pairs.pdf`. You need to look at it to choose the best reference date.

```bash
# Copy the PDF to your local computer for viewing
# Run this on YOUR LOCAL machine (not the server):
scp [your_username]@felix:/eggraid/home/[your_username]/projects/linog/insar/448/0290/pairs.pdf .

# Example:
scp arieln@felix:/eggraid/home/arieln/projects/linog/insar/448/0290/pairs.pdf .
```

> 💡 **How to read the baseline plot:**
>
> ```
>       ↑ Perpendicular
>       │ Baseline (m)
>       │
>       │        ●              ← Each dot = one SAR acquisition
>       │       / \
>       │      /   ●
>       │  ●──/     \──●
>       │     \     /
>       │      ●───●
>       │       \
>       │        ●
>       ├────────────────────→  Time
>       2007    2009    2011
>
>   IDEAL REFERENCE = near the CENTER of both axes
> ```
>
> **The ideal reference date should be:**
> - Near the **middle** of the time span
> - Near the **middle** of the perpendicular baseline range
> - This minimizes the maximum baseline to any other acquisition

---

## 5.4 Step 3: Re-run with Your Chosen Reference Date

After inspecting the baseline plot, set the reference date with the `-m` flag.

```bash
# For LInOG, the date 20090626 is near the center of the baseline plot
stackStripMap.py -W interferogram --nofocus \
  -s SLC \
  -d DEM/demLat_N14_N18_Lon_E120_E123.dem.wgs84 \
  -t 730 \
  -b 1500 \
  -a 28 \
  -r 12 \
  -u snaphu \
  -m 20090626
```

> 💡 **Date format:** Always use `YYYYMMDD` (year-month-day with no dashes). Example: June 26, 2009 → `20090626`

### ✅ Verify:
```bash
# Check that run_files were created
ls run_files/
# Should see: run_01_reference, run_02_focus_split, run_03_geo2rdr_coarseResamp, etc.

# Check the content of one run file
cat run_files/run_01_reference
# Should show ISCE2 processing commands
```

---

---

# 6. ISCE2 Processing — Running the Pipeline

Now we run the actual InSAR processing. ISCE2 organizes this into numbered "run files" that must be executed **in order**.

---

## 6.1 Understanding Run Files

> 💡 **What are run files?** Each `run_XX_*` file is a shell script containing one or more commands. Some contain a single command (run sequentially with `sh`), while others contain many independent commands that can be run simultaneously using `parallel`.

| Run File | What It Does | Run Method | Est. Time |
|----------|-------------|------------|-----------|
| `run_01_reference` | Processes the reference (master) SLC image | `sh` (sequential) | ~10 min |
| `run_02_focus_split` | Focuses and splits SLC data | `sh` (sequential) | ~10 min |
| `run_03_geo2rdr_coarseResamp` | Geocoding and coarse coregistration | `parallel` | ~30 min |
| `run_04_refineSecondaryTiming` | Refines alignment of secondary images | `parallel` | ~30 min |
| *(cleanup step)* | Removes intermediate files to save space | Python script | ~2 min |
| `run_05_invertMisreg` | Inverts misregistration estimates | `sh` (sequential) | ~5 min |
| `run_06_fineResamp` | Fine resampling of secondaries | `parallel` | ~20 min |
| `run_07_grid_baseline` | Computes baseline grids | `sh` (sequential) | ~5 min |
| `run_08_igram` | Generates interferograms! 🎉 | `parallel` | ~1–4 hours |

---

## 6.2 Running the Pipeline

### Step 1: Reference Image Processing
```bash
sh run_files/run_01_reference
```
> 💡 **`sh`** means "run this script in the shell, one command at a time."

---

### Step 2: Focus and Split
```bash
sh run_files/run_02_focus_split
```

---

### Step 3: Geocoding & Coarse Resampling (Parallel)
```bash
parallel -j 4 < run_files/run_03_geo2rdr_coarseResamp
```

> 💡 **What is `parallel`?**
> `parallel` is a tool that runs multiple commands simultaneously, using multiple CPU cores. This dramatically speeds up processing.
>
> | Part of Command | Meaning |
> |----------------|---------|
> | `parallel` | The GNU Parallel program |
> | `-j 4` | Run **4 jobs** at the same time (adjust based on server load!) |
> | `< run_files/...` | Read commands from this file |
>
> ⚠️ **Before using `parallel`:** Check server load with `htop` first! If other users are running heavy jobs, reduce `-j 4` to `-j 2` or even `-j 1` to be courteous.

---

### Step 4: Refine Secondary Timing (Parallel)
```bash
parallel -j 4 < run_files/run_04_refineSecondaryTiming
```

---

### Step 4.5: Cleanup (Important!)
```bash
poststep04_cleanup.py
```
> 💡 This removes large intermediate files that are no longer needed, freeing up disk space before the next steps.

---

### Step 5: Invert Misregistration
```bash
sh run_files/run_05_invertMisreg
```

---

### Step 6: Fine Resampling (Parallel)
```bash
parallel -j 4 < run_files/run_06_fineResamp
```

---

### Step 7: Grid Baseline
```bash
sh run_files/run_07_grid_baseline
```

---

### Step 8: Generate Interferograms (Parallel) 🎉
```bash
parallel -j 4 < run_files/run_08_igram
```

> ⚠️ **This is the longest step!** It may take hours. Consider running it inside a `screen` or `tmux` session so it continues even if you disconnect:
>
> ```bash
> # Start a persistent session
> screen -S insar_processing
>
> # Run the command
> parallel -j 4 < run_files/run_08_igram
>
> # Detach from session (it keeps running): press Ctrl+A, then D
> # Reconnect later:
> screen -r insar_processing
> ```

---

## 6.3 Quick-Reference Command Summary

For easy copy-pasting, here's the complete sequence:

```bash
# ═══════════════════════════════════════════════════════
# ISCE2 PROCESSING PIPELINE — RUN IN ORDER
# ═══════════════════════════════════════════════════════

sh run_files/run_01_reference
sh run_files/run_02_focus_split
parallel -j 4 < run_files/run_03_geo2rdr_coarseResamp
parallel -j 4 < run_files/run_04_refineSecondaryTiming
poststep04_cleanup.py
sh run_files/run_05_invertMisreg
parallel -j 4 < run_files/run_06_fineResamp
sh run_files/run_07_grid_baseline
parallel -j 4 < run_files/run_08_igram
```

---

## 6.4 Monitoring Progress

While processing is running, here's how to check on it:

```bash
# Check if processes are running
htop

# Check the most recently modified files in your working directory
ls -lt | head -20

# Check disk usage of your directory
du -sh .
du -sh */
```

---

---

# 7. Post-Processing & Quality Control

---

## 7.1 What to Check After Processing

After all run files complete, verify your results:

```bash
# Check that interferograms were created
ls interferograms/
# Should see directories named like: 20070125_20090626, 20070612_20090626, etc.

# Check inside one interferogram directory
ls interferograms/20070125_20090626/
# Should contain: .int, .cor, .unw files (interferogram, coherence, unwrapped phase)
```

---

## 7.2 Key Output Files

| File Extension | Name | What It Shows |
|---------------|------|---------------|
| `.int` | Interferogram | Fringe pattern — raw phase difference between two dates |
| `.cor` | Coherence | Quality map (0 = noise, 1 = perfect signal) |
| `.unw` | Unwrapped phase | Phase converted to continuous values (needed for displacement calculation) |

> 💡 **What are "fringes"?** In the interferogram (`.int`), you'll see colorful rainbow-like bands called fringes. Each complete color cycle (e.g., blue → green → red → blue) represents a specific amount of ground displacement (about 11.8 cm for ALOS L-band). More fringes = more displacement.

---

## 7.3 ⚠️ Known Issue: FBS vs FBD Multilooking

> **Status: Under Investigation**
>
> Currently, the `stackStripMap.py` command applies the same multilooking factors (`-a 28 -r 12`) to both FBS and FBD data. This produces ~90 × 90 m pixels for FBS data but is **not optimal for FBD data**, which should use `-r 6` (6 range looks) instead of `-r 12`.
>
> | Mode | Azimuth Looks (`-a`) | Range Looks (`-r`) | Resulting Pixel Size |
> |------|---------------------|--------------------|---------------------|
> | FBS | 28 | 12 | ~90 × 90 m ✅ |
> | FBD | 28 | **6** (should be) | ~90 × 90 m ✅ |
> | FBD | 28 | 12 (current) | ~90 × 180 m ❌ |
>
> **For now:** The pipeline uses `-r 12` for everything. A fix to handle mixed FBS/FBD stacks is planned.
>
> 🔍 **References for this issue:**
> - Page 20 of Francisco Delgado's ISCE2 Tutorial (see [References](#9-references--resources))
> - Sandwell et al. (2008)
> - Werner et al. (2007)

---

---

# 8. Troubleshooting & FAQ

---

## ❓ Frequently Asked Questions

### Q: How do I know which track and frame to process?
**A:** Your supervisor will assign you a track/frame pair. For LInOG, the primary track is **448** and frame is **0290**. You can find ALOS track/frame information at the [ASF Data Search](https://search.asf.alaska.edu/).

### Q: `find_alos.sh` returned no results — what's wrong?
**A:** Check these things:
1. **Character padding:** Path must be **3 characters**, frame must be **4 characters**
   - ❌ `find_alos.sh 448 290` → ✅ `find_alos.sh 448 0290`
2. **Data availability:** Not all path/frame combinations have ALOS data — check with your supervisor
3. **Correct directory:** You should be in your frame working directory when running the script

### Q: What if my SSH connection drops during processing?
**A:** Use `screen` or `tmux` to keep processes running in the background:
```bash
# Start a session
screen -S myprocess

# Run your command
parallel -j 4 < run_files/run_08_igram

# Detach: press Ctrl+A, then D
# Reconnect later:
screen -r myprocess
```

### Q: How do I know if a step completed successfully?
**A:** Check for error messages in the terminal output. You can also:
```bash
# Check if processes are still running
ps aux | grep python

# Look at the last lines of a log file
tail -50 isce.log
```

### Q: The DEM download fails — what do I do?
**A:**
1. Check your `.netrc` file exists: `cat ~/.netrc`
2. Check file permissions: `ls -la ~/.netrc` (should show `-rw-------`)
3. Make sure all 3 lines are correct — no extra spaces or missing lines
4. Test your credentials by logging in at [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov)
5. **Easiest fix:** Just copy the pre-made DEM (see [Section 4.2](#42-step-2a-copy-the-pre-made-linog-dem-recommended))

### Q: My `parallel` jobs are too slow or the server is unresponsive
**A:** Reduce the number of parallel jobs:
```bash
# Instead of 4 simultaneous jobs:
parallel -j 4 < run_files/run_03_geo2rdr_coarseResamp

# Try 2:
parallel -j 2 < run_files/run_03_geo2rdr_coarseResamp

# Or run one at a time:
parallel -j 1 < run_files/run_03_geo2rdr_coarseResamp
```

### Q: How do I rerun a single failed step?
**A:** You can edit the run file to include only the failed commands, or run the specific command manually:
```bash
# View the run file to find the failed command
cat run_files/run_03_geo2rdr_coarseResamp

# Copy the specific line that failed and run it directly in the terminal
```

### Q: I'm stuck in Vim and can't get out!
**A:** Press `Esc` a few times, then type `:q!` and press `Enter`. This force-quits without saving. You can always reopen the file and start over.

---

## 🐛 Common Errors

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| `command not found: stackStripMap.py` | ISCE2 not loaded | Activate conda env: `conda activate isce2` |
| `command not found: find_alos.sh` | `~/bin` not in PATH | Run `source ~/.bashrc` or add to PATH |
| `find_alos.sh` returns nothing | Wrong path/frame format | Path = 3 chars, frame = 4 chars: `find_alos.sh 448 0290` |
| `Permission denied` | File not executable | Run `chmod +x ~/bin/scriptname.sh` |
| `No such file or directory: SLC/` | Haven't unpacked data yet | Complete [Pre-Stack Processing](#3-pre-stack-processing) first |
| `DEM file not found` | DEM not in expected location | Check `ls DEM/` and verify filename in your command |
| `urllib.error.HTTPError: 401` | Bad NASA credentials in `.netrc` | Check `cat ~/.netrc` — fix login/password lines |
| `Killed` or `MemoryError` | Server ran out of RAM | Reduce `parallel -j` count or wait for other users |
| `E212: Can't open file for writing` | No write permission (Vim) | Check `ls -la filename` — use `chmod` if needed |
| `.netrc: No such file or directory` | Missing `.netrc` file | Create it following [Section 4.1](#41-step-1-create-your-nasa-earthdata-netrc-file) |

---

---

# 9. References & Resources

---

## 📚 Primary References

### Tutorials & Manuals

| Resource | Author | Link |
|----------|--------|------|
| **ISCE2 Tutorial for Geology/Geophysics** (Aug 2025) | Francisco Delgado, Universidad de Chile | [Google Drive PDF](https://drive.google.com/file/d/1NP5WWYWWy6d_O2iIM6Ln1fZCcuVeNwig/view) |
| **ISCE2 Installation via Conda** | lijun99 | [GitHub Guide](https://github.com/lijun99/isce2-install?tab=readme-ov-file#install-from-conda-forge) |
| **ALOS-1 PALSAR Technical FAQ** | ESA | [ESA Document](https://earth.esa.int/eogateway/documents/20142/37627/alos-palsar-faq-001-3.pdf) |

### Scientific Papers

| Paper | Authors | Link |
|-------|---------|------|
| Accuracy and Resolution of ALOS Interferometry: Vector Deformation Maps of the Father's Day Intrusion at Kilauea | Sandwell et al. (2008) | [PDF](https://topex.ucsd.edu/sandwell/publications/117.pdf) |
| PALSAR Multi-mode Interferometric Processing | Werner et al. (2007) | [PDF](https://www.gamma-rs.ch/uploads/media/2007-1_ALOS_FBS_FBD_Interferometry.pdf) |

---

## 🔗 Useful External Resources

| Resource | Description |
|----------|-------------|
| [ASF Data Search](https://search.asf.alaska.edu/) | Search and download SAR data (including ALOS) |
| [ISCE2 GitHub Repository](https://github.com/isce-framework/isce2) | Official ISCE2 source code and documentation |
| [NASA EarthData](https://urs.earthdata.nasa.gov) | Account registration for DEM downloads |
| [GNU Parallel Tutorial](https://www.gnu.org/software/parallel/parallel_tutorial.html) | Learn more about the `parallel` command |
| [Vim Interactive Tutorial](https://www.openvim.com/) | Practice Vim commands in your browser |
| [Vim Cheat Sheet](https://vim.rtorr.com/) | Printable quick-reference for Vim |

---

## 📝 Glossary

| Term | Definition |
|------|-----------|
| **ALOS** | Advanced Land Observing Satellite (Japanese satellite, also called "Daichi") |
| **PALSAR** | Phased Array type L-band Synthetic Aperture Radar (the radar instrument on ALOS) |
| **InSAR** | Interferometric Synthetic Aperture Radar — technique to measure ground deformation |
| **SLC** | Single Look Complex — radar image with amplitude and phase information |
| **DEM** | Digital Elevation Model — grid of ground surface heights |
| **SRTM** | Shuttle Radar Topography Mission — source of a widely-used global DEM |
| **IfSAR** | Interferometric SAR — another method of generating DEMs from radar |
| **FBS** | Fine Beam Single polarization mode (ALOS PALSAR) |
| **FBD** | Fine Beam Dual polarization mode (ALOS PALSAR) |
| **Path (Track)** | The satellite's orbit number — identifies which strip of the Earth was imaged (3-digit format) |
| **Frame** | A subdivision of a path — identifies which section along the strip (4-digit format) |
| **Baseline** | Distance between satellite positions for two acquisitions |
| **Interferogram** | Map of phase differences between two radar images |
| **Coherence** | Measure of signal quality (0 = pure noise, 1 = perfect) |
| **Phase unwrapping** | Converting wrapped (cyclic) phase to continuous displacement values |
| **Geocoding** | Mapping radar coordinates to geographic (lat/lon) coordinates |
| **Multilooking** | Spatial averaging to reduce noise at the cost of resolution |
| **SNAPHU** | Statistical-Cost, Network-Flow Algorithm for Phase Unwrapping |
| **ISCE2** | InSAR Scientific Computing Environment version 2 (NASA JPL software) |
| **WGS84** | World Geodetic System 1984 — the coordinate reference system used by GPS |
| **Symlink** | Symbolic link — a file that points to another file (like a shortcut) |
| **SSH** | Secure Shell — protocol for securely connecting to remote servers |
| **SCP** | Secure Copy Protocol — transfer files between local and remote machines over SSH |
| **PATH** | Environment variable listing directories where the system looks for programs |
| **`.netrc`** | A hidden credentials file used for automatic authentication with remote servers |
| **Vim** | A powerful terminal-based text editor available on all Unix/Linux systems |

---

> 📅 **Guide started:** 18 December 2025 by jdbd & ajnj
> **Last updated:** 06 March 2026