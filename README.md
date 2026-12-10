# GaMM

## Overview

GaMM is a pavement crack dataset of French road images with pixel-level ground truth, organised into static, dynamic, and difficult sets.

- Task: segmentation
- Images: 37
- Annotations: 360
- Classes: 1 (crack)
- Annotation format: paired binary masks

## Notes

- The release holds 39 ground-truth masks but 37 images: the masks 54vt.pgm and 66vt.pgm in the Statique folder have no image and are left out. The package covers 37 image/mask pairs (15 static, 16 dynamic, 6 difficult).

## Source Dataset

- Download: http://perso.lcpc.fr/sylvie.chambon/FISSURES/Datasets.html
- Homepage: http://perso.lcpc.fr/sylvie.chambon/FISSURES/
- Paper: https://doi.org/10.1155/2011/989354

## Authors

Sylvie Chambon, Jean-Marc Moliard

## License

The dataset page offers the images for direct download without stating a license. Because no redistribution permission is stated, cite the authors and contact them before redistributing.

## Package Contents

- METADATA.json
- stats/
- visualizations/
- ABSTRACT.md
- SUMMARY.md
- CITATION.bib
- CITATION.md
- DOWNLOAD.md
- LICENSE.md
