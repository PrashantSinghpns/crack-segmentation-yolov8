# Crack segmentation with YOLOv8n-seg

[Open the training notebook in Google Colab](https://colab.research.google.com/github/PrashantSinghpns/crack-segmentation-yolov8/blob/main/crack_segmentation.ipynb)

Fine-tune pretrained segmentation weights on [Ultralytics Crack-Seg](https://docs.ultralytics.com/datasets/segment/crack-seg/). The goal is to identify pixels along narrow surface cracks. This experiment does not assess structural safety.

1. In Colab select Runtime → Change runtime type → GPU, then Run all.
2. The notebook requests 25 epochs at 640 pixels, batch 8 and seed 42. If GPU memory runs out, lower the batch size and record that change.
3. Save the downloaded crack-results.zip before the runtime disconnects. It includes best.pt, training settings, learning curves, mask metrics, a Markdown report and annotated validation images.

## Recover a run without retraining

If training finished and the original Colab runtime still has its files, run the installation and import cells, skip **Train a new model**, then run from **Validate the best checkpoint** onward. The notebook looks for a single `/content/cracks-*/train/weights/best.pt` and asks you to select a path if several exist. Check the printed path and epoch count before reporting results.

After validation, the notebook creates a ZIP with weights, scores, plots and settings. It replaces that ZIP only after all six previews have been saved and the new archive passes an integrity check. If previews fail, run the last download cell to retrieve the earlier ZIP. Download the file before the runtime is deleted. A fresh runtime cannot recover files from a deleted one.

## Validation results

The Colab run used an NVIDIA T4. The last verified validation pass before epoch 23 covered 200 images with 249 annotated instances.

| Checkpoint | Mask mAP50 | Mask mAP50–95 |
| --- | ---: | ---: |
| Epoch 22 of 25 | 0.618 | 0.204 |

These are intermediate mask metrics. The best-checkpoint evaluation and sample image export remain unverified. The lower score at stricter overlap thresholds makes fine boundary errors worth inspecting. The validation split also guides checkpoint selection, so an independent test set is needed to assess generalization.
