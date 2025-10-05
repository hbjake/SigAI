# SigAI
A beginner‑friendly Python AI Agent project that analyzes baseband or audio‑frequency signals

A tool that computes SNR, occupied bandwidth, and a simple modulation guess from audio (.wav) or IQ (.npy, .bin complex64) files.


## Features
- SNR via Welch PSD + robust noise‑floor estimate
- Occupied bandwidth (99% power) and −3 dB bandwidth
- Modulation guess: AM / FM / BPSK / QPSK / 2‑FSK / 16‑QAM / SSB
- Plots: PSD, spectrogram, IQ constellation (if complex)
- CLI and Streamlit UI
- Optional demod previews (AM/FM/SSB)
- JSON export for downstream use


## 🧰 Installing on macOS (Homebrew setup)
If you’re on macOS and don’t already have Homebrew, install it first:


```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
