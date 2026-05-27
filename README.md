<div align="center">
<h1> Spiking Mamba-UNet </h1>

</div>

<p>
I am developing <b>Spiking Mamba-UNet</b> model for <b>low-power</b> systems.
</p>

<br>
<p align="center">
  <img src="assets/banner.png" width="80%" />
</p>

# Research-Thesis

Experiments, paper replications, and SNN prototypes for my thesis on neuromorphic medical segmentation. 


```text
research-thesis/
├── README.md                     # Overview, goals, how to navigate
├── LICENSE
├── .gitignore
├── requirements.txt              # Python dependencies (pip)
├── environment.yml               # Conda environment (optional)
├── papers/                       # PDFs and notes of papers you read/replicate
│   ├── README.md                 # List of papers with citations and replication status
│   ├── SAKD_2024/
│   │   ├── paper.pdf
│   │   ├── notes.md
│   │   └── replication_status.md
│   ├── LMSAUnet_2025/
│   └── ...                       # one folder per paper
├── implementations/              # Code for replicated papers (each as a submodule or copy)
│   ├── README.md                 # Index of implementations and their status
│   ├── sakd_unet/
│   │   ├── README.md             # How to run this replication
│   │   ├── config.yaml
│   │   ├── train.py
│   │   ├── model.py
│   │   └── results/              # Logs, checkpoints, figures
│   ├── lmsa_unet/
│   └── spiking_centernet/
├── experiments/                  # Your own experiments, ablations, novelties
│   ├── README.md                 # Experiment logbook (what, why, results)
│   ├── exp_001_baseline_unet/
│   │   ├── config.yaml
│   │   ├── train.py
│   │   ├── logs/
│   │   └── outputs/
│   ├── exp_002_lightweight_student/
│   └── exp_003_temporal_inception/   # Your novel module
├── notebooks/                    # Jupyter for exploration, visualization, prototyping
│   ├── 01_data_exploration.ipynb
│   ├── 02_snn_basics_tutorial.ipynb
│   ├── 03_lava_simulation.ipynb
│   └── README.md
├── data/                         # Symlinks or small sample data (use .gitignore for large files)
│   ├── README.md
│   ├── raw/                      # Raw datasets (gitignored)
│   ├── processed/                # Preprocessed versions (gitignored)
│   └── sample/                   # Small sample for CI/testing
├── utils/                        # Shared helper functions (data loading, metrics, plotting)
│   ├── __init__.py
│   ├── data_utils.py
│   ├── metrics.py
│   ├── snn_utils.py
│   └── visualization.py
├── configs/                      # Shared configuration templates
│   ├── base_config.yaml
│   ├── teacher_unet.yaml
│   └── student_lightweight.yaml
├── scripts/                      # Utility scripts (download data, convert models, etc.)
│   ├── download_datasets.py
│   ├── convert_to_nir.py
│   └── run_ablation.sh
├── docs/                         # Extended documentation, thesis draft, figures
│   ├── literature_review.md
│   ├── methodology_notes.md
│   ├── figures/
│   └── thesis_draft/
├── results/                      # Aggregated results, tables, final plots
│   ├── README.md
│   ├── final_comparison.csv
│   └── figures/
└── .github/                      # Optional: GitHub Actions for CI
    └── workflows/
        └── run_tests.yml
```