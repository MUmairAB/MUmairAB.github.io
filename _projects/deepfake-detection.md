---
order: 6
title: "Deepfake detection on videos that were changed in a new way"
short_title: "Deepfake detection"
area: Computer vision
when: "Sep 2026"
home: true
summary: "Compares five deep learning models that detect fake faces in videos. The best reached an AUC of 0.998 on known types of deepfakes, but none got above 0.76 on a new type."
lead: "Five deep learning models that decide if the face in a video is real or fake, tested on known types of deepfakes and on one type that they had never seen."
facts:
  Data: "FaceForensics++, compressed videos"
  Input: "24 face crops per video"
  Models: "Xception, EfficientNet-B3, CNN+BiLSTM, ViT, hybrid CNN-Transformer"
  Type: "Individual project, built with PyTorch"
links:
  Code: https://github.com/MUmairAB/Spatiotemporal-Deepfake-Detection
  Trained models: https://huggingface.co/MUmairAB/deepfake-detection-ff-cn-transformer
figure:
  src: /images/projects/deepfake-auc.webp
  width: 1309
  height: 647
  alt: "AUC of five models on known deepfakes and on FaceShifter. Every model is worse on FaceShifter."
  caption: "AUC on known types of deepfakes (blue) and on FaceShifter, which was not in the training data (red)."
---

## Problem

A detector can look almost perfect on the types of deepfakes that it was trained on. In practice, new types keep appearing. This project measures how much of the performance is left on a new type, and if it helps to look at the order of the frames.

## Method

- Faces are cropped from 24 frames of each video, and the same training, validation and test split is used for all models.
- Xception, EfficientNet-B3 and ViT-Base look at one frame at a time, and their scores are averaged. The CNN+BiLSTM and the hybrid model also use the order of the frames.
- FaceShifter videos are kept out of the training and used only for the final test.

## Results

<div class="scroll"><table class="nums">
<thead><tr><th>Model</th><th>AUC, known types</th><th>AUC, new type</th></tr></thead>
<tbody><tr><td>EfficientNet-B3</td><td>0.998</td><td>0.734</td></tr>
<tr><td>Xception</td><td>0.994</td><td>0.702</td></tr>
<tr><td>CNN+BiLSTM</td><td>0.980</td><td>0.759</td></tr>
<tr><td>Hybrid CNN-Transformer</td><td>0.946</td><td>0.627</td></tr>
<tr><td>ViT-Base</td><td>0.707</td><td>0.688</td></tr></tbody></table></div>

The CNN+BiLSTM, which uses the order of the frames, was the best on the new type. The hybrid model, which also uses it, was the worst.

## Limits

The FaceShifter videos are made from the same source videos as the training data. So, the test shows how the models handle a new type of deepfake, but not new people or new scenes.
