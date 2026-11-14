# Wi-Fi CSI Human Activity Recognition (interactive demo)

A single-page, browser-based demo of how a Wi-Fi sensing system could recognise activities (walking, sitting, standing, falling) from Channel State Information (CSI) captured by ESP32 boards, without cameras or wearables.

**Live page:** https://mihirruwala.github.io/Wi-Fi-CSI-HAR/

## What the page does

- **Camera tracking:** uses MediaPipe Pose in your browser to show live body keypoints. This stands in for what a CSI system would infer from Wi-Fi reflections; no Wi-Fi data is used here.
- **CSI upload:** accepts a CSV of subcarrier amplitudes (30 columns, one row per time frame) or a built-in sample, and shows class confidences.
- **Pipeline and results:** walks through the intended pipeline (ESP32 capture, MQTT, a 1D-CNN or Transformer classifier, edge inference).

## Status

This is a concept demo, not a trained system. The camera view is a simulation, and the predictions on the page are not from a model trained on real CSI captures. The next step would be collecting CSI with ESP32 boards and training and evaluating a classifier on it.

## Run it

Open `index.html` in a modern browser. Camera tracking needs camera permission; nothing leaves your device.
