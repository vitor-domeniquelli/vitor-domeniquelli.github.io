---
title: "Odometry and digital twin of a tracked robot"
lang: en
permalink: /portfolio/digital-twin-tracked-robot/
collection: portfolio
order: 2
excerpt: "Digital twin of a low-cost tracked robot in ROS 2, with odometry from encoders and IMU validated by an overhead ArUco camera."
header:
  teaser: projects/digital-twin.jpg
video_example: true
tags_list: ["ROS 2", "Python", "ESP32", "IMU", "ArUco"]
featured: true
video_file: /files/videos/digital-twin.mp4
kicker: "Master's research · IARA++ lab, UFABC"
points:
  - "Digital twin of a tracked robot in ROS 2"
  - "Odometry from wheel encoders and an IMU, read by an ESP32"
  - "Ground truth from an overhead camera with ArUco markers"
---

{% if site.show_examples %}
<video class="project-video" autoplay muted loop playsinline><source src="{{ "/files/videos/digital-twin.mp4" | relative_url }}" type="video/mp4"></video>
<p class="placeholder-note">{{ site.data.home[site.active_lang].example_note }}</p>
{% else %}
<img src="{{ "/images/projects/digital-twin.jpg" | relative_url }}" alt="">
{% endif %}

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

Low-cost robots have poor odometry, which makes it hard to trust a digital twin of them. This is my master's research at the IARA++ lab (UFABC).

**What I did:** a digital twin of a tracked robot in ROS 2, with data acquisition through an ESP32 and sensor fusion of wheel encoders and an IMU to estimate odometry. An overhead camera with ArUco markers gives the ground truth for validation.

*ROS 2 · Python · ESP32 · IMU · ArUco*
