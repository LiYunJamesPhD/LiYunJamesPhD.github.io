---
title: "Violence Detection in Movies"
collection: publications
permalink: /publication/2011-8-17-cgiv-violence-detection-in-movies
date: 2011-08-17
authors: "Liang-Hua Chen, Hsi-Wen Hsu, **Li-Yun Wang**, Chih-Wen Su"
venue: "International Conference on Computer Graphics, Imaging and Visualization (CGIV)"
pages: "119–124"
pub_type: "Conference"
topic: "Video analysis"
excerpt: "Finds violent scenes in films by first detecting action scenes from their filmmaking characteristics, then checking them for faces, blood and motion. It works on complete scenes, where earlier methods looked at individual shots."
links:
  - label: "Paper"
    url: "https://ieeexplore.ieee.org/abstract/document/6054099"
---

As violence in movies has harmful influence on children, in this paper, we propose an algorithm to detect violent scene in movies. Under our definition of violence, the task of violent scene detection is decomposed into action scene detection and bloody frame detection. While previous approaches addressed on shot level of video structure only, our approach works on more semantic-complete scene structure of video. The input video (digital movie) is first segmented into several scenes. Based on the filmmaking characteristics of action scene, some features of the scene are extracted to feed into the support vector machine for classification. Finally, the face, blood and motion information are integrated to determine whether the action scene has violent content. Experimental results show that the proposed approach works reasonably well in detecting most of the violent scenes. Compared with related work, our approach is computationally simple yet effective.
