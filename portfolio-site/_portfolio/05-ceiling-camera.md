---
title: "Overhead camera for robot tracking"
lang: en
permalink: /portfolio/ceiling-camera/
collection: portfolio
order: 5
excerpt: "Raspberry Pi camera on the lab ceiling that streams video over Wi-Fi, used to track robots with ArUco markers."
header:
  teaser: projects/ceiling-camera.jpg
tags_list: ["Raspberry Pi", "OpenCV", "ArUco", "ROS 2"]
---

<img src="{{ "/images/projects/ceiling-camera.jpg" | relative_url }}" alt="">

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

Measuring where robots really are is needed to validate their odometry.

**What I did:** an overhead camera on the IARA++ lab ceiling, with a Raspberry Pi Zero 2 W that streams MJPEG video over the lab Wi-Fi and starts by itself. Any project in the lab can use the stream, for example to track robots with ArUco markers in ROS 2.

*Raspberry Pi · OpenCV · ArUco · ROS 2*

[Repository](https://github.com/vitor-domeniquelli/ceiling-camera-lab){: .btn .btn--primary}
