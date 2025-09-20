# hybrid-tokamak-hts-ai-models
hybrid-tokamak-hts-ai-models/
├── README.md                  # Il draft qui sotto
├── LICENSE                    # MIT License (copia da GitHub template)
├── requirements.txt           # Dipendenze: numpy, matplotlib, scipy, torch
├── scripts/
│   ├── troyon_stability.py    # Codice per Fig. 1 (Troyon plot)
│   ├── west_mhd_sim.py        # Codice per Fig. 2 (WEST response)
│   └── ai_disruption_model.py # Framework CNN-LSTM + RL (preliminare)
├── data/
│   ├── synthetic_plasma_data.csv  # Dati sintetici da JOREK-like (genera con script)
│   └── west_benchmark.json        # Dati WEST 2025 (placeholder, da CEA)
├── notebooks/
│   └── analysis_hybrid_hts.ipynb  # Jupyter per proiezioni Q=15
├── figures/
│   ├── troyon_plot.png
│   ├── west_mhd_sim.png
│   └── ai_roc_curve.png
└── paper/
    └── draft.tex              #  LaTeX (link a Zenodo)
