# Brain MRI Segmentation

This project implements the pipeline from `Brain magnetic resonance image (MRI) segmentation using multimodal optimization` in a clean Python structure.

## Pipeline

1. Gaussian-smooth the RGB MRI image with sigma `0.5` and a `3x3` window.
2. Build a 3D RGB histogram from the image.
3. Smooth the 3D histogram to remove noisy, non-dominant peaks.
4. Use multimodal PSO to find histogram peaks, where peaks become cluster centers.
5. Remove weaker peaks that are too close to stronger peaks.
6. Assign each pixel to its nearest peak using the non-Euclidean distance from the paper.
7. Save the MRI with the tumour area marked, plus masks and cluster maps.

## Folder Structure

```text
brain/
  main.py
  requirements.txt
  data/
    raw/
      no/
      yes/
    outputs/
      segmented/    # MRI images with tumour mark, e.g. no1_segmented.png
      masks/        # binary tumour masks
      clusters/     # raw M3DHP cluster-colour segmentation
      brain_masks/  # detected brain area masks
      metadata.csv
  src/
    brain_segmentation/
      config.py
      preprocessing.py
      histogram.py
      pso.py
      segmentation.py
      postprocessing.py
      visualization.py
      pipeline.py
```

## Run

From the `brain` folder:

```bash
python main.py
```

For a quick test on a few images:

```bash
python main.py --limit 5
```

For the full paper-style settings:

```bash
python main.py --preset paper
```

The default `balanced` preset follows the same methodology with a smaller 3D histogram so the complete dataset is practical to process on a desktop.
