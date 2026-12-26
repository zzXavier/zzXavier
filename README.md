# Zhixiong (Xavier) Zhang

I’m a computer science undergraduate at BNBU. I work with [Wentao Cheng](https://wtchengcv.github.io/) on one-step image editing.

[Homepage](https://zzxavier.github.io/) · [Research notes](https://zzxavier.github.io/notes/) · [CV](https://zzxavier.github.io/cv/)

### One-step image editing

Does an editor preserve the background better simply because it makes a smaller change? I compared updates of equal length in latent space. On both SD-Turbo and SwiftBrush v2, drift correction gave lower background LPIPS, while rescaling alone gave higher PSNR.

[Read the study](https://zzxavier.github.io/research/image-editing/) · [Inspect the Python script](https://github.com/zzXavier/zzxavier.github.io/blob/master/files/analysis/reproduce.py) · [Download the summaries and script](https://zzxavier.github.io/files/analysis/editing.zip)

Unzip the download and run `python reproduce.py` to check the reported averages from the task summaries. No model weights are needed.

### [MFilter](https://zzxavier.github.io/publication/mfilter-accv-2026/) · ACCV 2026

Xinpeng Zhu†, **Zhixiong Zhang†**, Wentao Cheng · † Equal contribution

I implemented an early scoring head and ran the ScanNet and HPatches evaluations. [Paper](https://arxiv.org/abs/2611.37076)
