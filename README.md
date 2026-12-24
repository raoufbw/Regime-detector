# Volatility Regime Detector

An object-oriented Python tool that uses a **Hidden Markov Model (HMM)** to automatically classify stock market periods into volatility regimes: **Low Vol (Calm)**, **Medium Vol**, and **High Vol (Panic)**.

Instead of looking at each day in isolation, the HMM models temporal persistence—recognizing that calm markets tend to stay calm and turbulent periods cluster together.

## Project Structure

```text
volatility-regime-detector/
├── src/
│   └── regime_detector/
│       ├── __init__.py
│       ├── data_loader.py   # Fetches market data & engineers features
│       ├── model.py         # Gaussian HMM wrapper with state sorting
│       └── visualizer.py    # Matplotlib regime plotting utilities
├── main.py                  # Runs the end-to-end pipeline
├── requirements.txt
└── README.md
