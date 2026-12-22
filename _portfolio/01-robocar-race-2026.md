---
title: "Autonomous robot car guided by traffic signs and traffic lights"
lang: en
permalink: /portfolio/robocar-race-2026/
collection: portfolio
order: 1
excerpt: "Scale robot car that drives through a mini city on its own, following traffic signs and traffic lights. I was responsible for the computer vision."
header:
  teaser: projects/robocar-exemplo.jpg
teaser_example: true
video_example: true
tags_list: ["YOLO", "Python", "Raspberry Pi 5", "Hailo-8L", "RealSense"]
featured: true
video_file: /files/videos/robocar.mp4
kicker: "Computer vision · autonomous driving"
points:
  - "Detects traffic signs and traffic lights with two YOLO models"
  - "Runs on a Raspberry Pi 5 with a Hailo-8L accelerator"
  - "1st place in the Master category of the RoboCar Race 2026"
---

{% if site.show_examples %}
<video class="project-video" autoplay muted loop playsinline><source src="{{ "/files/videos/robocar.mp4" | relative_url }}" type="video/mp4"></video>
<p class="placeholder-note">{{ site.data.home[site.active_lang].example_note }}</p>
{% endif %}

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

A scale robot car that drives on its own through a mini city, following traffic signs and traffic lights. Two of us built it for the RoboCar Race, an autonomous car competition, and won 1st place in the Master category at Fatec Santo Amaro in December 2026.

**What I did:** the car's computer vision, with two YOLO detection models, one for traffic lights and one for traffic signs. I also worked on keeping the car centered in its lane, the hardest problem of the project.

**Hardware:** Raspberry Pi 5 with a Hailo-8L accelerator and an Intel RealSense D435i camera.

*YOLO · Python · Raspberry Pi 5 · Hailo-8L · RealSense*
