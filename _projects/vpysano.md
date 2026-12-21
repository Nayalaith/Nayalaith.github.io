---
layout: page
title: Vpysano (Вписано)
description: Bilingual scene-text editing with FLUX.2 Klein for natural Russian and English text replacement in photographs.
importance: 1
category: machine-learning
github: https://github.com/Nayalaith/vpysano
---

Vpysano is an adaptation of FLUX.2 Klein for editing Russian and English text
directly within photographs. It preserves the scene's lighting, perspective,
surface texture, and visual style while replacing the selected text.

The project releases Russian and English LoRA checkpoints, training and inference
code, evaluation tools, and **Vpysano Russian Bench**: 861 real photographs with
1,073 annotated text regions for evaluating Cyrillic scene-text editing.

## Results

- **Russian:** Vpysano leads the Russian benchmark in text accuracy and
  perceptual visual similarity while maintaining competitive overall image
  quality.
- **English:** Vpysano leads the evaluated models on the AnyText benchmark in
  text accuracy and overall image quality while maintaining competitive
  perceptual visual similarity.

## Project resources

- [Project page](https://nayalaith.github.io/vpysano/)
- [Source code](https://github.com/Nayalaith/vpysano)
- [Model checkpoints](https://huggingface.co/Shawerma/vpysano)
- [Vpysano Russian Bench](https://huggingface.co/datasets/Shawerma/vpysano-russian-bench)

## Team

Laith Nayal, Yakov Saparov, Kamil Garifullin, Andrey Kuznetsov, and Aibek Alanov.

The next stage of the project focuses on explicit control over text appearance,
including transferring complex artistic lettering styles from reference images.
