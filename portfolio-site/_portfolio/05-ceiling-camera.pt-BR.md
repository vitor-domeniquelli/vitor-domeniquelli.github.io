---
title: "Câmera zenital para rastrear robôs"
lang: pt-BR
permalink: /portfolio/ceiling-camera/
collection: portfolio
order: 5
excerpt: "Câmera com Raspberry Pi no teto do laboratório que transmite vídeo por Wi-Fi, usada para rastrear robôs com marcadores ArUco."
header:
  teaser: projects/ceiling-camera.jpg
tags_list: ["Raspberry Pi", "OpenCV", "ArUco", "ROS 2"]
---

<img src="{{ "/images/projects/ceiling-camera.jpg" | relative_url }}" alt="">

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

Para validar a odometria de um robô, é preciso saber onde ele realmente está.

**O que eu fiz:** uma câmera no teto do laboratório IARA++, com uma Raspberry Pi Zero 2 W que transmite vídeo MJPEG pelo Wi-Fi do laboratório e liga sozinha. Qualquer projeto do laboratório pode usar o vídeo, por exemplo para rastrear robôs com marcadores ArUco em ROS 2.

*Raspberry Pi · OpenCV · ArUco · ROS 2*

[Repositório](https://github.com/vitor-domeniquelli/ceiling-camera-lab){: .btn .btn--primary}
