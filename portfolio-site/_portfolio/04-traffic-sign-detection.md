---
title: "Brazilian traffic sign detection on a low-cost robot"
lang: en
permalink: /portfolio/traffic-sign-detection/
collection: portfolio
order: 4
excerpt: "A four-wheel ESP32-CAM robot streams video over Wi-Fi to a host that runs YOLO and sends motion commands back. Paper under review."
header:
  teaser: projects/traffic-signs.jpg
tags_list: ["YOLO", "Python", "OpenCV", "ESP32-CAM", "Roboflow"]
---

<img src="{{ "/images/projects/traffic-signs.jpg" | relative_url }}" alt="">

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

A four-wheel robot with an ESP32-CAM streams video over Wi-Fi to an external host. The host runs a YOLO detector on each frame and sends motion commands back to the robot.

**What I did:** built a dataset of 1,232 images captured by the robot itself in five different environments, trained and compared YOLO models against a classical baseline (Hough transform + neural network), tested the detector on images from other cameras and environments, and measured latency and inference cost in 60 runs of the robot.

**Result:** a paper under review at *IEEE Latin America Transactions*. The code, data and weights are public.

*YOLO · Python · OpenCV · ESP32-CAM · Roboflow*

[Code and data](https://github.com/vitor-domeniquelli/brazilian-traffic-sign-detection){: .btn .btn--primary}
