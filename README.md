# Video Anomaly Detection for Deep Space Robotics

Robots working far from Earth cannot wait for a human to review every frame of video. This project looks at how a robot can flag unusual behaviour in its own video feed, on board, using reconstruction error.

## What I built

A ConvLSTM autoencoder trained on normal video. At run time the model tries to reconstruct each incoming sequence. Normal motion reconstructs well. Anomalous motion does not, and the reconstruction error becomes the anomaly score.

The image subproject does the same job on single frames, comparing a U-Net against a smaller autoencoder.

## Contents

- `LSTM_Autoencoder_for_Video_Anomaly_Detection.ipynb` — the main video model, training and scoring
- `Image Anomaly Detection Subproject/` — U-Net and small autoencoder on still images
- `Report.pdf` — full write-up, method and results
- `Presentation Powerpoint.pptx` — slides

## Running it

Open the notebook in Jupyter and run the cells in order. It expects a GPU for training in reasonable time.

## Background

Graduate research work at the University of Toronto, motivated by Canadarm3 and lunar surface operations, where bandwidth and delay rule out streaming everything home for review.

Demo video stays in the original repository: https://github.com/rohaan-ahmed/Master-Repository
