# MundiNeuro: Joint Audiovisual Brain Decoding from Synchronous EEG-fMRI with Open-Domain Naturalistic Stimuli

<p align="center">
  <a href="https://yichangliu1224.github.io/MundiNeuro/">
    <img src="https://img.shields.io/badge/Project%20Page-MundiNeuro-2166a5?style=for-the-badge" alt="Project Page">
  </a>
  <img src="https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b?style=for-the-badge" alt="arXiv Coming Soon">
  <img src="https://img.shields.io/badge/Dataset-Coming%20Soon-148a8a?style=for-the-badge" alt="Dataset Coming Soon">
</p>

Official repository for **MundiNeuro**, **MundiFlow**, and **MundiBench**.

- **Project Page**: https://yichangliu1224.github.io/MundiNeuro/
- **Paper (arXiv)**: *Coming soon*
- **Dataset (MundiNeuro)**: *Coming soon*
- **Code & Checkpoints (MundiFlow & MundiBench)**: *Coming soon*

## Overview

- **MundiNeuro**: A large-scale open-domain audiovisual multimodal brain dataset with **7,200** independent 4-second clips and synchronous 3T fMRI + 64-channel EGI EEG recordings across 6 participants (48 hours total; 43.2K clip-level EEG trials and 216K clip-aligned fMRI volumes).
- **MundiFlow**: A brain-conditioned, pose-aware joint audiovisual diffusion framework integrating modality-specific EEG/fMRI Transformers, ImageBind semantic alignment, and an OVI Twin-DiT decoder with shared 3D RoPE pose guidance.
- **MundiBench**: A unified evaluation benchmark spanning video-level, audio-level, and audiovisual synchronization metrics.

## Release Plan

- [x] Project Page & Interactive Audiovisual Demos (`gh-pages` branch)
- [ ] MundiFlow Training & Inference Code
- [ ] Pretrained Checkpoints
- [ ] MundiNeuro Dataset & Preprocessing Scripts
- [ ] MundiBench Evaluation Suite

## Repository Branch Layout

- `main`: Source code, training/evaluation scripts, and documentation (this branch).
- `gh-pages`: Static project webpage hosted at https://yichangliu1224.github.io/MundiNeuro/.
