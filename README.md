# Cardiac Autonomic Assessment via PPG-Derived HRV During Personalized Sound Stimulation

**Project Report — BMSP | Team: Mixed Signals | Fall 2025**

**Authors:** Sofia Acosta, Mohsin Imam, Gourab Roy  
**Institution:** Faculty of Information Technology and Bionics, Pázmány Péter Catholic University  
**Contact:** `{acosta.pena.sofia.isabel, imam.mohsin, roy.gourab}@hallgato.ppke.hu`  
**Date:** December 9, 2025

---

## Abstract

This study investigated the cardiac autonomic modulation induced by self-selected music to address a critical methodological gap: the tendency of group-level statistical analyses to obscure significant but heterogeneous individual physiological responses. Employing a within-subjects design, Photoplethysmography (PPG) signals were recorded from ten participants across three conditions — Baseline, Favorite Song, and Least Favorite Song — and rigorously processed using fourth-order Butterworth filtering and dynamic amplitude thresholding to derive key Heart Rate Variability (HRV) metrics, including SDNN, RMSSD, and the LF/HF ratio. A non-parametric Friedman test revealed no statistically significant differences in group means for any metric. In contrast, a novel individual responsiveness analysis demonstrated that 100% of evaluable subjects exhibited significant autonomic shifts, with SDNN and RMSSD proving to be the most sensitive indicators.

**Keywords:** Heart Rate Variability (HRV), Music-Induced Modulation, Individual Physiological Responsiveness

---

## Overview

A modular Python pipeline for analyzing **Photoplethysmography (PPG)** signals and computing **Heart Rate Variability (HRV)** metrics. The pipeline processes raw PPG signals from CSV files, extracts physiological features, and performs statistical analysis to identify how music affects cardiovascular response.

**Version:** 1.0.0  
**License:** MIT

---

## Key Features

- **Modular Architecture** — Clean separation of concerns with organized packages
- **Complete HRV Pipeline** — From raw data to statistical analysis
- **5 Core Metrics** — Heart Rate, SDNN, RMSSD, LF/HF Ratio, Pulse Amplitude
- **Statistical Testing** — Friedman test, Wilcoxon post-hoc tests, individual responsiveness classification
- **Rich Visualizations** — Peak detection plots, metric comparisons, classification results
- **Multi-format Export** — CSV export in detailed, wide, and summary formats
- **Subject Classification** — HIGHLY_RESPONSIVE, RESPONSIVE, NON_RESPONSIVE categories

---

## Project Structure

```
ppg-hrv-mixed-signals/
├── main.py                          # Main entry point
├── README.md                        # This file
├── requirements.txt                 # Python dependencies
├── cardiac_autonomic_ppg_hrv_analysis.ipynb   # Jupyter notebook
├── cardiac_autonomic_ppg_hrv_colab.py         # Google Colab script
│
└── src/                            # Source code package
    ├── __init__.py
    │
    ├── data/                       # Data loading and parsing
    │   ├── __init__.py
    │   └── loader.py              # CSV parsing, hex conversion, data organization
    │
    ├── signal_processing/         # Signal filtering and preprocessing
    │   ├── __init__.py
    │   └── processor.py           # Bandpass filter, normalization, segmentation
    │
    ├── analysis/                  # HRV analysis and statistics
    │   ├── __init__.py
    │   ├── hrv_analyzer.py        # Peak detection, IBI calculation, HRV metrics
    │   └── statistics.py          # Friedman test, Wilcoxon tests, classification
    │
    ├── visualization/             # Plotting and visualization
    │   ├── __init__.py
    │   └── visualizer.py          # All plotting functions
    │
    └── utils/                     # Utilities and configuration
        ├── __init__.py
        ├── constants.py           # Global constants and parameters
        └── exporters.py           # CSV export functions
```

---

## Quick Start

### 1. Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/ppg-hrv-mixed-signals.git
cd ppg-hrv-mixed-signals

# Install dependencies
pip install -r requirements.txt
```

### 2. Configure Data Path

Edit `src/utils/constants.py` and set `DEFAULT_FILEPATH` to your CSV file:

```python
DEFAULT_FILEPATH = "path/to/your/data.csv"
```

### 3. Basic Usage

```python
from main import run_complete_analysis

all_hrv_data, anova_results, classifications = run_complete_analysis(
    filepath="path/to/your/data.csv"
)
```

### 4. Command Line

```bash
python main.py
```

---

## Analysis Pipeline

### Stage 1: Data Loading and Preprocessing
```
CSV File → Parse Messy CSV (extract hex data) → Clean Hexadecimal
→ Convert to Signal Array (bytes → floats) → Smooth Artifacts
→ Organize by Subject (baseline, favorite_song, least_favorite_song)
```
**Module:** `src/data/loader.py`

### Stage 2: Signal Processing
```
Raw PPG Signal → Extract Segment (120 seconds, middle section)
→ Bandpass Filter (0.5–8.0 Hz, 4th order Butterworth)
→ Z-score Normalization → Processed Signal
```
**Module:** `src/signal_processing/processor.py`

### Stage 3: HRV Analysis
```
Processed Signal → Detect Peaks (systolic peaks in PPG)
→ Extract IBI (inter-beat intervals, ms)
→ Clean IBI (remove physiological outliers: 400–1500 ms)
→ Calculate Metrics:
    Time Domain: HR, SDNN, RMSSD
    Frequency Domain: LF/HF Ratio (FFT-based)
    Amplitude: Pulse Amplitude
```
**Module:** `src/analysis/hrv_analyzer.py`

### Stage 4: Statistical Analysis
```
HRV Metrics × 3 Conditions × 10 Subjects
→ Group Statistics (mean, std, SEM)
→ Friedman Test (non-parametric repeated measures)
→ Post-hoc Wilcoxon Pairwise Tests
→ Individual Responsiveness Classification
```
**Module:** `src/analysis/statistics.py`

---

## HRV Metrics

| Metric | Unit | Description |
|---|---|---|
| Heart Rate (HR) | bpm | Mean rate from inter-beat intervals |
| SDNN | ms | Standard deviation of NN intervals — overall HRV magnitude |
| RMSSD | ms | Root mean square of successive differences — vagal tone |
| LF/HF Ratio | — | Sympathovagal balance (low = parasympathetic, high = sympathetic) |
| Pulse Amplitude | normalized | Mean systolic peak height — peripheral perfusion indicator |

---

## Configuration

All parameters are centralized in `src/utils/constants.py`:

```python
FS = 100                    # Sampling frequency (Hz)
SEGMENT_DURATION = 120      # Analysis segment duration (seconds)
LOWCUT = 0.5                # Low cutoff frequency (Hz)
HIGHCUT = 8.0               # High cutoff frequency (Hz)
FILTER_ORDER = 4            # Butterworth filter order
MIN_PEAK_DISTANCE = 0.4     # Minimum peak distance (seconds)
MIN_IBI = 400               # Minimum IBI (ms) → 150 bpm
MAX_IBI = 1500              # Maximum IBI (ms) → 40 bpm
MAX_IBI_CHANGE = 0.2        # Max beat-to-beat change (20%)
ALPHA_SIGNIFICANCE = 0.05   # p-value threshold
```

---

## Output Files

| File | Description |
|---|---|
| `hrv_results_5metrics_detailed.csv` | All 5 metrics, one row per subject-condition |
| `hrv_results_5metrics_wide.csv` | One row per subject, conditions as columns |
| `hrv_results_5metrics_group_summary.csv` | Group means, SDs, and SEMs |
| `anova_results_5metrics.csv` | Statistical test results |
| `subject_classifications.csv` | Individual subject responsiveness classifications |

---

## Subject Classification

Subjects are classified based on the magnitude of their physiological response (mean absolute percentage change from baseline, averaged across all pairwise comparisons):

| Classification | Criteria | Interpretation |
|---|---|---|
| HIGHLY_RESPONSIVE | ≥ 3 metrics with > 10% change | Strong autonomic response to musical stimuli |
| RESPONSIVE | 2 metrics with > 10% change | Moderate physiological response |
| NON_RESPONSIVE | < 2 metrics with > 10% change | Minimal response — stable HRV across conditions |

---

## Dependencies

```
numpy>=1.21.0
scipy>=1.7.0
pandas>=1.3.0
matplotlib>=3.4.0
```

```bash
pip install -r requirements.txt
```

---

## Scientific Background

**Photoplethysmography (PPG)** is a non-invasive optical technique measuring blood volume changes in peripheral micro-vasculature. Each heartbeat produces a characteristic pulse waveform; the timing between pulses yields Inter-Beat Intervals (IBI) from which HRV is computed.

**Heart Rate Variability (HRV)** reflects the balance between the sympathetic ("fight or flight") and parasympathetic ("rest and digest") branches of the Autonomic Nervous System. Music is a potent affective stimulus that reliably modulates this balance, though the *direction* of the response is highly personalized — making individual-level analysis essential.

---

## Citation

```
Sofia Acosta, Mohsin Imam, Gourab Roy (2025).
Cardiac Autonomic Assessment via PPG-Derived HRV During Personalized Sound Stimulation.
Project Report, BMSP — Team: Mixed Signals.
Faculty of Information Technology and Bionics, Pázmány Péter Catholic University.
```

---

## License

This project is licensed under the MIT License.
