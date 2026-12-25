<div align="center">

# Patch-Level Codebook Parameterization for Dataset Distillation

### ICLR 2027

**[Jae-Young Yim](https://openreview.net/profile?id=~Jae-Young_Yim1)<sup>*</sup>** · **[Hwalmin Lee](https://openreview.net/profile?id=~Hwalmin_Lee1)<sup>*</sup>** · [Minkyung Kim](https://openreview.net/profile?id=~Minkyung_Kim3) · [Jae-Young Sim](https://openreview.net/profile?id=~Jae-Young_Sim2)

Ulsan National Institute of Science and Technology (UNIST)

<sup>*</sup> Equal contribution

[![Paper](https://img.shields.io/badge/Paper-OpenReview-1e4976)](https://openreview.net/forum?id=X5cOmaVRdz)
![Conference](https://img.shields.io/badge/ICLR-2027-6257bd)
![Code](https://img.shields.io/badge/Code-Coming%20soon-orange)

**Learn reusable image patches. Distill more information into less storage.**

<img src="assets/method.jpg" width="100%" alt="Multi-stage patch-level codebook parameterization framework"/>

</div>

## Overview

Dataset distillation aims to synthesize a compact dataset that preserves essential training information from a large original dataset. We introduce a storage-efficient parameterization that represents recurring local image structures using **globally shared learnable patch codebooks** and **compact, discrete per-image patch index maps**.

Rather than repeatedly storing common visual patterns, synthetic images are assembled from reusable patches. Multiple codebooks are combined additively, increasing representational capacity while maintaining a compact storage budget.

<p align="center">
  <img src="assets/motivation.jpg" width="75%" alt="Intra-class and inter-class patch redundancy"/><br/>
  <em>Recurring local patterns are shared both within and across classes (Figure 1).</em>
</p>

## Method

- **Shared patch codebooks:** learn reusable 2D patches parameterized by DCT coefficients and shared across synthetic images.
- **Compact index maps:** a low-rank per-image representation and shared expander produce selection logits; discrete patch assignments are optimized differentiably using Gumbel-Softmax.
- **Multi-stage composition:** select patches independently at each stage and spatial position, then assemble and combine them while normalizing overlapping contributions.
- **Objective-agnostic parameterization:** compatible with gradient matching (GM), distribution matching (DM), trajectory matching (TM), and SRe²L.

## Results

All results below are test classification accuracy (%) reported in the paper. **IPC** denotes the raw-pixel-equivalent storage budget in images per class; **TPC** is the actual number of training images per class.

### Standard benchmarks (Table 1)

| Dataset | IPC = 1 | IPC = 10 | IPC = 50 |
| :--- | ---: | ---: | ---: |
| CIFAR-10 | **71.3 ± 0.2** | **78.2 ± 0.3** | **81.4 ± 0.3** |
| CIFAR-100 | **45.8 ± 0.2** | **51.4 ± 0.3** | **53.4 ± 0.3** |

### ImageNet-1K, 224 × 224 (Table 6)

| Method | IPC = 1 | IPC = 10 |
| :--- | ---: | ---: |
| DDiF | 30.4 | 59.1 |
| **Ours** | **51.5 ± 0.5** | **65.8 ± 0.4** |

### Storage efficiency under matched TPC (Table 5)

| Dataset | TPC | Method | Storage (MB) | Accuracy (%) |
| :--- | ---: | :--- | ---: | ---: |
| CIFAR-10 | 50 | TM | 5.9 | 71.6 |
| CIFAR-10 | 50 | + DDiF | 0.2 | 71.0 |
| CIFAR-10 | 50 | **+ Ours** | **0.1** | **71.3** |
| ImageNet-1K | 10 | SRe²L | 5742.2 | 21.3 |
| ImageNet-1K | 10 | + DDiF | 134.4 | 14.6 |
| ImageNet-1K | 10 | **+ Ours** | **45.6** | **20.8** |

<p align="center">
  <img src="assets/tradeoff.png" width="72%" alt="Accuracy-storage trade-off across codebook sizes and stage counts"/><br/>
  <em>Trade-off between the number of stages and codebook size on CIFAR-10 (Figure 4).</em>
</p>

## Visualization

<p align="center">
  <img src="assets/qualitative.jpg" width="100%" alt="Learned codebook patches and reconstructed synthetic CIFAR-10 images"/><br/>
  <em>Learned patch-level codebooks, per-stage reconstructions, and final synthetic images on CIFAR-10 (IPC = 1; Figure 3).</em>
</p>

The stages learn complementary local visual patterns. Combining their patches produces synthetic images with diverse structures and textures.

## Code Release

The implementation and training/evaluation instructions are not yet available in this repository.

## Citation

If you find our work useful, please cite:

```bibtex
@inproceedings{yim2027patch,
  title     = {Patch-Level Codebook Parameterization for Dataset Distillation},
  author    = {Yim, Jae-Young and Lee, Hwalmin and Kim, Minkyung and Sim, Jae-Young},
  booktitle = {International Conference on Learning Representations},
  year      = {2027},
  url       = {https://openreview.net/forum?id=X5cOmaVRdz}
}
```
