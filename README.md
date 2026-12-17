# Double-Phase Hologram Steganography using Keyed Gabor Splatting Representations

[Jin-Hyeong Park](https://jinpark.art/), [Yicheng Zhan](https://albertgary.github.io/), [Kaan Akşit](https://kaanaksit.com/) · *Optics Letters*, 2027

[Paper](https://www.kaanaksit.com/assets/pdf/ParkEtAl_OpticsLetters2027_Double_phase_hologram_steganography_using_keyed_gabor_splatting_representations.pdf) · [Supplement](https://www.kaanaksit.com/assets/pdf/ParkEtAl_OpticsLetters2027_Supplementary_Double_phase_hologram_steganography_using_keyed_gabor_splatting_representations.pdf) · [Project page](https://complightlab.com/publications/holographic_steganography/) · [DOI](https://doi.org/10.1364/OL.619733)

> **Code and data**
>
> We are preparing the code and data for release and will post them here.

## How it works

<a href="assets/overview.png">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/overview.png" width="640">
    <img align="left" src="assets/overview.png" width="360" alt="Figure 1. A lighthouse hologram is split into two phase maps. Only the high-value map carries the message. The saved parameters support both optical reconstruction and bit recovery.">
  </picture>
</a>

**1. Separate the phase maps**

We separate the alternating high and low phase values in a double-phase hologram into two maps.

**2. Fit once and choose a carrier**

We fit each map with Gabor primitives. We choose wave amplitudes to carry the bits because small adjustments barely change the reconstructed image.

**3. Embed and recover the message**

A shared key selects which amplitudes to adjust in the high-value map. The receiver uses the same key to read the bits from the saved parameters.

<br clear="left">

## Citation

```bibtex
@article{park2027hologram,
  author    = {Park, Jin-Hyeong and Zhan, Yicheng and Ak{\c{s}}it, Kaan},
  title     = {{Double-Phase Hologram Steganography using Keyed Gabor Splatting Representations}},
  journal   = {Optics Letters},
  year      = {2027},
  publisher = {Optica Publishing Group},
  doi       = {10.1364/OL.619733}
}
```
