---
title: "Carro robô autônomo guiado por placas de trânsito e semáforos"
lang: pt-BR
permalink: /portfolio/robocar-race-2026/
collection: portfolio
order: 1
excerpt: "Carro autônomo em escala que percorre uma minicidade guiado por placas e semáforos. Fui o responsável pela visão computacional."
header:
  teaser: projects/robocar-exemplo.jpg
teaser_example: true
video_example: true
tags_list: ["YOLO", "Python", "Raspberry Pi 5", "Hailo-8L", "RealSense"]
featured: true
video_file: /files/videos/robocar.mp4
kicker: "Visão computacional · direção autônoma"
points:
  - "Detecta placas e semáforos com dois modelos YOLO"
  - "Roda numa Raspberry Pi 5 com acelerador Hailo-8L"
  - "1º lugar na categoria Master da RoboCar Race 2026"
---

{% if site.show_examples %}
<video class="project-video" autoplay muted loop playsinline><source src="{{ "/files/videos/robocar.mp4" | relative_url }}" type="video/mp4"></video>
<p class="placeholder-note">{{ site.data.home[site.active_lang].example_note }}</p>
{% endif %}

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

Um carro robô em escala que anda sozinho por uma minicidade, seguindo placas de trânsito e semáforos. Fizemos o carro em dupla para a RoboCar Race, uma competição de carros autônomos, e ficamos em 1º lugar na categoria Master, na Fatec Santo Amaro, em dezembro de 2026.

**O que eu fiz:** a visão computacional do carro, com dois modelos de detecção YOLO, um para semáforos e outro para placas. Também trabalhei em manter o carro no centro da faixa, o problema mais difícil do projeto.

**Hardware:** Raspberry Pi 5 com acelerador Hailo-8L e câmera Intel RealSense D435i.

*YOLO · Python · Raspberry Pi 5 · Hailo-8L · RealSense*
