---
title: "Odometria e gêmeo digital de um robô de esteira"
lang: pt-BR
permalink: /portfolio/digital-twin-tracked-robot/
collection: portfolio
order: 2
excerpt: "Gêmeo digital de um robô de esteira de baixo custo em ROS 2, com odometria por encoders e IMU validada por câmera zenital com ArUco."
header:
  teaser: projects/digital-twin.jpg
video_example: true
tags_list: ["ROS 2", "Python", "ESP32", "IMU", "ArUco"]
featured: true
video_file: /files/videos/digital-twin.mp4
kicker: "Pesquisa de mestrado · laboratório IARA++, UFABC"
points:
  - "Gêmeo digital de um robô de esteira em ROS 2"
  - "Odometria com encoders e IMU, lidos por um ESP32"
  - "Referência de posição com câmera zenital e marcadores ArUco"
---

{% if site.show_examples %}
<video class="project-video" autoplay muted loop playsinline><source src="{{ "/files/videos/digital-twin.mp4" | relative_url }}" type="video/mp4"></video>
<p class="placeholder-note">{{ site.data.home[site.active_lang].example_note }}</p>
{% else %}
<img src="{{ "/images/projects/digital-twin.jpg" | relative_url }}" alt="">
{% endif %}

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

Robôs de baixo custo têm odometria ruim, o que dificulta confiar no gêmeo digital deles. Esta é a minha pesquisa de mestrado no laboratório IARA++ (UFABC).

**O que eu fiz:** um gêmeo digital de um robô de esteira em ROS 2, com aquisição de dados por ESP32 e fusão de sensores (encoders e IMU) para estimar a odometria. Uma câmera zenital com marcadores ArUco dá a referência de posição para a validação.

*ROS 2 · Python · ESP32 · IMU · ArUco*
