---
title: "Detecção de placas de trânsito brasileiras em robô de baixo custo"
lang: pt-BR
permalink: /portfolio/traffic-sign-detection/
collection: portfolio
order: 4
excerpt: "Um robô de quatro rodas com ESP32-CAM transmite vídeo por Wi-Fi para um computador que roda YOLO e devolve os comandos. Artigo em revisão."
header:
  teaser: projects/traffic-signs.jpg
tags_list: ["YOLO", "Python", "OpenCV", "ESP32-CAM", "Roboflow"]
---

<img src="{{ "/images/projects/traffic-signs.jpg" | relative_url }}" alt="">

<!-- PENDENTE: vídeo do projeto funcionando (link do YouTube) -->

Um robô de quatro rodas com ESP32-CAM transmite vídeo por Wi-Fi para um computador externo. O computador roda um detector YOLO em cada quadro e devolve os comandos de movimento ao robô.

**O que eu fiz:** montei um dataset de 1.232 imagens capturadas pelo próprio robô em cinco ambientes diferentes, treinei e comparei modelos YOLO com uma abordagem clássica (transformada de Hough + rede neural), testei o detector com imagens de outras câmeras e ambientes e medi a latência e o custo de inferência em 60 corridas do robô.

**Resultado:** artigo em revisão na *IEEE Latin America Transactions*. Código, dados e pesos são públicos.

*YOLO · Python · OpenCV · ESP32-CAM · Roboflow*

[Código e dados](https://github.com/vitor-domeniquelli/brazilian-traffic-sign-detection){: .btn .btn--primary}
