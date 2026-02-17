# Panorama Stitching Project for Artificial Vision

<table>
  <tr>
    <td width="220" align="center">
      <img src="image.png" alt="University of San Andres logo" width="180"/>
    </td>
    <td>
      <h2>Automatic Panorama Construction with SIFT, ANMS, Matching, DLT, and RANSAC</h2>
      <p><strong>Course:</strong> Artificial Vision<br/>
      <strong>Institution:</strong> University of San Andres, Argentina<br/>
      <strong>Program:</strong> AI Engineering<br/>
      <strong>Academic Year:</strong> 3rd year</p>
    </td>
  </tr>
</table>

## Author

- **Matias Luciano Antezana**

## Overview

This repository contains a complete computer vision pipeline to build panoramas from three input images. The implementation is provided in a Jupyter notebook and includes:

- SIFT feature detection and description.
- Adaptive Non-Maximal Suppression (ANMS) to keep strong and well-distributed keypoints.
- Descriptor matching with Lowe's ratio test and bidirectional consistency.
- Homography estimation with DLT and robust fitting with RANSAC.
- Image warping and weighted blending to generate the final panorama.

## Pipeline at a Glance

The reconstruction process follows three main stages:

1. **Warped inputs (`prev.png`)**: each original image is projected into a shared panorama reference frame using the estimated homographies.
2. **Blending masks (`mask.png`)**: distance-transform weights are applied to each warped image so that overlap regions are combined smoothly.
3. **Final reconstruction (`result.png`)**: weighted color channels are normalized and merged into the final panorama.

### 1) Warped Inputs

![Warped input images before blending](prev.png)

### 2) Blending Masks

![Masks applied after blending stage](mask.png)

### 3) Final Reconstructed Panorama

![Final reconstructed panorama](result.png)

## Repository Structure

- `panorama_stitching_pipeline.ipynb`: Main notebook with the full implementation and visual results.
- `img/`: Input images used for experiments.
- `image.png`: University logo used in this README.
- `Antezana_report.pdf`: Report in English.
- `requirements.txt`: Python dependencies.
- `LICENSE`: Project license.

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
jupyter notebook panorama_stitching_pipeline.ipynb
```

Run the notebook cells in order to reproduce the full pipeline and generate intermediate outputs and the final panorama.

## Notes

- OpenCV must be installed with SIFT support (provided by current `opencv-python` releases).
- Generated figures are saved as `.png` files when the corresponding visualization cells run.

## License

This project is released under the MIT License. See `LICENSE` for details.
