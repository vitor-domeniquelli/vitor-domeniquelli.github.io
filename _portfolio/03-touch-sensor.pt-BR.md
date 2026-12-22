---
title: "Sensor de toque de baixo custo com papel e fita condutiva"
lang: pt-BR
permalink: /portfolio/touch-sensor/
collection: portfolio
order: 3
excerpt: "Sensor de toque feito de papel e fita condutiva que funciona como cursor de computador, com detecção de cliques."
header:
  teaser: projects/touch-sensor-exemplo.jpg
teaser_example: true
video_example: true
tags_list: ["C", "Python", "OpenCV", "IHC"]
featured: true
video_file: /files/videos/touch-sensor.mp4
kicker: "Interação humano-computador · Shibaura Institute of Technology, Tóquio"
points:
  - "Papel e fita condutiva funcionando como cursor de computador"
  - "Detecção de cliques, com sinais adquiridos e processados em C"
  - "Resposta do sensor validada em tempo real com OpenCV"
---

{% if site.show_examples %}
<video class="project-video" autoplay muted loop playsinline><source src="{{ "/files/videos/touch-sensor.mp4" | relative_url }}" type="video/mp4"></video>
<p class="placeholder-note">{{ site.data.home[site.active_lang].example_note }}</p>
{% endif %}

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

Feito durante o intercâmbio no Physically Augmented Interaction Laboratory do Shibaura Institute of Technology (Tóquio), com orientação do Prof. Dr. Hiroyuki Manabe.

**O que eu fiz:** um sensor de toque de baixo custo, de papel e fita condutiva, que funciona como cursor de computador com detecção de cliques. Aquisição e processamento dos sinais em C, e validação da resposta do sensor em tempo real com visão computacional (Python/OpenCV).

*C · Python · OpenCV · IHC*
