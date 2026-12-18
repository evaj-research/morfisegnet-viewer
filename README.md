# MorFiSegNet results viewer

Interactive viewer of the test-set predictions of MorFiSegNet (Morphology-Conditioned FiLM Segmentation Network) for nuclei instance segmentation from limited point annotations.

**Open the viewer:** https://evaj-research.github.io/morfisegnet-viewer/

What it shows (seed 42, 5% annotation budget):

- **PanNuke (main study, S1):** 57 Fold 3 test tiles (3 per tissue type, sampled in advance). Score cards give the means over all 2,722 Fold 3 tiles.
- **MoNuSeg (benchmark, S2):** all 14 official test images.

For each image you can switch between D (MorFiSegNet, TypiClust points), A (baseline network, random points) and the helper alone, and view predictions, an error map or the ground truth, with per-image PQ, AJI, Dice and Detection F1. On PanNuke, clicking a nucleus predicted by D shows its eight-value descriptor Q_i, and nuclei that are likely errors can be flagged by mask confidence or by the trained error detector (threshold set on the Fold 2 validation nuclei).

AJI follows the paper: standard HoVer-Net AJI for PanNuke and the BoNuS AJI code for MoNuSeg.

The viewer is one self-contained HTML file (`index.html`) and also works offline when downloaded.

## Data credits

- PanNuke: Gamper et al., 2019/2020, CC BY-NC-SA 4.0.
- MoNuSeg: Kumar et al., 2017/2020.

Research use only; nothing in the viewer is a diagnosis.
