# PARKCELEB Dataset (Replication Instructions)

## 📚 Resources

| Resource             | Purpose                | Link |
|----------------------|------------------------|------|
| 📂 GitHub Repository | Scripts                | [PARKCELEB on GitHub](https://github.com/njayem/PARKCELEB) |
| 📊 Dataset Metadata  | Zenodo                 | [Zenodo Record 13954768](https://zenodo.org/records/13954768) |
| 📄 Nature Paper      | Methodology & Results  | [Nature Article](https://www.nature.com/articles/s41531-024-00817-9) |
| 💻 Compute Canada Setup      | To Download the Dataset & Run Experiments  | Coming soon! |

## ⚙️ Prerequisites: Get the Code and Data
 ### ⓵ Clone from GitHub
```
git clone git@github.com:njayem/PARKCELEB.git
cd PARKCELEB
```

 ### ⓶ Download dataset metadata from Zenodo and put inside the data folder
 - Go to: https://zenodo.org/records/13954768
 - Download the dataset and rename the folder to "ParkCelebDataset" 
 - Place "ParkCelebDataset" inside the data/ folder of your PARKCELEB project
 
### Your structure should look like:
```text
 PARKCELEB/
   ├── data/
   │   ├── ParkCelebDataset/
   │   │   ├── CN/                    # Control speakers (cn_01, cn_02, etc.)
   │   │   │   └── cn_XX/             # Each speaker folder
   │   │   │       └── YOUTUBE_ID/    # Video ID folders with .csv, .json, speakers_info.csv
   │   │   ├── PD/                    # Parkinson's Disease speakers (pd_01, pd_02, etc.)
   │   │   │   └── pd_XX/             # Each speaker folder  
   │   │   │       └── YOUTUBE_ID/    # Video ID folders with .csv, .json, speakers_info.csv
   │   │   ├── PD_demo.xlsx
   │   │   └── speakers_pairs.xlsx
   │   ├── download/                  # Download scripts
   │   │   ├── download_audios.py
   │   │   └── generate_speakers_folders.py
   │   ├── diarization/               # Audio diarization
   │   ├── experiments/               # Classification experiments
   │   └── preprocessing/             # Data preprocessing
   └── features/                      # Feature extraction
       ├── interpretable_features/    # Pause, speech rate, etc.
       └── non_interpretable_features/ # Raw feature extraction
```

## 1️⃣ Create and activate conda environment 
### Create environment with Python 3.10 (3.9 is deprecated)
```
conda create -n parkceleb-env python=3.10 pip setuptools wheel -y
conda activate parkceleb-env
```

## 2️⃣ Navigate to the project directory
```
cd /Users/njayem/Desktop/PARKCELEB
```

## 3️⃣ Install requirements
### Install system dependencies via conda first
```
conda install -c conda-forge ffmpeg -y
```

### Upgrade pip and core tools
```
pip install --upgrade pip setuptools wheel
```

### Install core packages first
```
pip install numpy scipy pandas matplotlib
```

### Install language detection (replaces broken pycld packages)
```
pip install langdetect
```

### Install with flexible versions
```
pip install -r requirements_flexible.txt --no-cache-dir
```

### Verify setup
```
python -c "
print('🎉 Environment verification...')
import numpy, pandas, requests, langdetect
from selenium import webdriver
print('✅ All critical packages working!')
"
```

## 4️⃣ Navigate to the data directory
```
cd data
```

## 5️⃣ Run the audio download script (WITH TIMING)
### Start timing and run the download
```
echo "Starting download at: $(date)"
time python download/download_audios.py ParkCelebDataset
echo "Download completed at: $(date)"
```

## Path Structure
- **Project Root:**  
  `$HOME/PARKCELEB`

- **Data Directory:**  
  `$HOME/PARKCELEB/data`

- **Download Script:**  
  `$HOME/PARKCELEB/data/download/download_audios.py`

- **Zenodo Dataset:**  
  `$HOME/PARKCELEB/data/ParkCelebDataset`  
  (contains PD and CN folders with metadata files)

## ❗ What the script does
The script reads metadata files from each speaker's folder in the Zenodo dataset and downloads corresponding YouTube videos as audio files in WAV format.

## ☝️ Important Notes
- ✅ The script uses a **positional argument**, not a named parameter
- ✅ Don't use `--root_dir`, just provide the path directly after the script name
- ✅ **Expected execution time:** ~2 hours 12 minutes (2904.30s user 779.11s system 46% cpu 2:12:05.56 total)

ls -la /Users/njayem/Desktop/PARKCELEB/data/ParkCelebDataset
```
