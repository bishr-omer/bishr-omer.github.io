---
layout: about
title: About
permalink: /
subtitle: PhD Student · <a href="https://en.ustc.edu.cn/" target="_blank">University of Science and Technology of China</a> · Hefei, China

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Hefei, China</p>

selected_papers: true
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

<style>
.clearfix p { text-align: justify; }
</style>
I am a PhD student at the <a href="https://en.ustc.edu.cn/" target="_blank">University of Science and Technology of China (USTC)</a>, in the School of Information Science and Technology, where I work in BIVLab under <a href="https://en.ustc.edu.cn/" target="_blank">Professor Feng Zhao</a>. My research is on **vision-language models**, **parameter-efficient adaptation**, and **image quality assessment**, and on whether the benchmarks we use to measure progress actually support the conclusions drawn from them.

Before USTC I completed my MSc in Information and Communication Engineering at <a href="https://en.nwpu.edu.cn/" target="_blank">Northwestern Polytechnical University (NPU)</a>, Xi'an, supervised by <a href="https://teacher.nwpu.edu.cn/en/lixu.html" target="_blank">Associate Professor Xu Li</a>. I received my BSc in Electrical and Communication Engineering from <a href="https://www.uobn.edu.sd/" target="_blank">Blue Nile University</a>, Sudan, where I built a foundation in signal processing, digital communications, and embedded systems.

**Research Interests:** Vision-Language Models · Parameter-Efficient Fine-Tuning · Blind Image Quality Assessment · Multimodal Learning · Evaluation Protocols.

My recent work asks whether the way blind image quality assessment is benchmarked supports what is claimed from it. Synthetic databases apply many distortions to a small set of pristine images, so the conventional protocol places distorted versions of the same scene in both the training and test sets. Splitting by reference image instead removes that overlap, and doing so changes *which* method ranks first, not only by how much. A control settles the cause: metrics that are never fitted to a fold show no gap between the protocols, so the inflation comes from training on shared content rather than from harder test sets. On the same folds, adapting $$0.23\%$$ of a frozen SigLIP backbone with LoRA ranks first on all six databases, and full fine-tuning does not improve on it. This work is under revision at *Signal Processing: Image Communication* and available as an <a href="https://arxiv.org/abs/2606.02002" target="_blank">arXiv preprint</a>, with code at <a href="https://bishr-omer.github.io/lora-biqa/" target="_blank">lora-biqa</a>.

My work has also been published in **Sensors** (MDPI, 2026) and recognized with a **Best Paper Award** at ISCTech 2025.

## Research vision

I aim to develop multimodal AI systems that:

- Learn robust visual representations through language supervision.
- Bridge low-level vision and foundation models.
- Are measured under evaluation protocols that report what they claim to report.
- Improve the reliability and interpretability of AI systems.
- Advance multimodal reasoning for real-world applications.

## News

- **2026:** "Parameter-Efficient Adaptation of Vision-Language Backbones for Blind Image Quality Assessment under Content-Disjoint Evaluation" under revision at *Signal Processing: Image Communication*.
- **2026:** Began PhD study at USTC, in BIVLab under Prof. Feng Zhao.
- **2026:** Published "A No-Reference Multivariate Gaussian-Based Spectral Distortion Index for Pansharpened Images" in *Sensors*.
- **2025:** Received the Best Paper Award at ISCTech 2025.
