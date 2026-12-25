---
title: "FID: Frame Interpolation and DCT-Based Video Compression"
collection: publications
permalink: /publication/2020-hc
date: 2020-12-02
authors: "Yeganeh Jalalpour, **Li-Yun Wang**, Wu-chi Feng, Feng Liu"
venue: "IEEE International Symposium on Multimedia (ISM)"
pages: "218–221"
pub_type: "Conference"
topic: "Video systems"
excerpt: "A hybrid video codec that predicts frames with learned interpolation and spends traditional DCT residual coding only where interpolation struggles, such as uncovered areas and non-linear motion. It needs less data than traditional coding and gives better quality than interpolation alone."
links:
  - label: "Paper"
    url: "https://ieeexplore.ieee.org/abstract/document/9327967"
---

In this paper, we present a hybrid video compression technique that combines the advantages of residual coding techniques found in 
traditional DCT-based video compression and learning-based video frame interpolation to reduce the amount of residual data that needs to be compressed. 
Learning-based frame interpolation techniques use machine learning algorithms to predict frames but have difficulty with uncovered areas and non-linear motion. 
This approach uses DCT-based residual coding only on areas that are difficult for video interpolation and provides tunable compression for 
such areas through an adaptive selection of data to be encoded. Experimental data for both PSNR and the newer video multi-method assessment fusion (VMAF) metrics 
are provided. Our results show that we can reduce the amount of data required to represent a video stream compared with traditional video coding while 
outperforming video frame interpolation techniques in quality.
