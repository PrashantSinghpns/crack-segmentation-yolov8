# Crack segmentation with YOLOv8n-seg

[Open the training notebook in Google Colab](https://colab.research.google.com/github/PrashantSinghpns/crack-segmentation-yolov8/blob/main/crack_segmentation.ipynb)

Fine-tune pretrained segmentation weights on [Ultralytics Crack-Seg](https://docs.ultralytics.com/datasets/segment/crack-seg/). The goal is to identify pixels along narrow surface cracks. This experiment does not assess structural safety.

1. In Colab select Runtime  Change runtime type  GPU, then Run all.
2. The notebook requests 25 epochs at 640 pixels, batch 8 and seed 42. If GPU memory runs out, lower the batch size and record that change.
3. Save the downloaded crack-results.zip before the runtime disconnects. It includes best.pt, training settings, learning curves, mask metrics, a Markdown report and annotated validation images.

## Results

Training has not been run here. The notebook computes mask mAP50 and mask mAP50-95 from the best checkpoint on the validation split, which also guides model selection. Inspect false positives on seams and missed fine cracks. A separate held-out set would be needed to assess generalization.
