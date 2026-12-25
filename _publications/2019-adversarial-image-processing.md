---
title: "Leveraging Image Processing Techniques to Thwart Adversarial Attacks in Image Classification"
collection: publications
permalink: /publication/2019-adv-paper
date: 2019-12-09
authors: "Yeganeh Jalalpour\\*, **Li-Yun Wang**\\*, Ryan Feng, Wu-chi Feng"
venue: "IEEE International Symposium on Multimedia (ISM)"
pub_type: "Conference"
topic: "Adversarial robustness"
note: "* Equal contribution"
excerpt: "Proposes three color-quantization steps that clean an image before it reaches the classifier, making deep networks harder to fool. The K-means-based variants give the best top-1 accuracy on an ImageNet subset, and the paper sets out what they cost in computation time."
links:
  - label: "Paper"
    url: "https://ieeexplore.ieee.org/abstract/document/8959028"
---

Deep Convolutional Neural Networks (DCNNs) are vulnerable to images that have been altered with well-engineered and imperceptible perturbations. 
We propose three color quantization pre-processing techniques to make DCNNs more robust to adversarial perturbation including Gaussian smoothing and 
PNM color reduction (GPCR), color quantization using Gaussian smoothing and K-means (GK-means), and fast GK-means. We evaluate the approaches on a 
subset of the ImageNet dataset. Our evaluation reveals that our GK-means-based algorithms have the best top-1 accuracy. We also present the trade-off 
between GK-means-based algorithms and GPCR with respect to computational time.
