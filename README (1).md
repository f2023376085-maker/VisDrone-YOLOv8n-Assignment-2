# Small Object Detection on VisDrone with YOLOv8n

AI 375 Computer Vision, Assignment 2.

[Completed Colab notebook](VisDrone_YOLOv8n_Compleeted.ipynb)

The notebook compares the original COCO checkpoint, a VisDrone-fine-tuned
YOLOv8n and the fine-tuned checkpoint with overlapping-tile inference.

| Same test-dev images | Original COCO | Fine-tuned | Fine-tuned + tiling |
| --- | ---: | ---: | ---: |
| mAP@0.50 | 7.37% | 34.37% | 43.84% |
| mAP@0.50:0.95 | 4.02% | 19.66% | 24.68% |
| Small-object mAP@0.50:0.95 | 3.61% | 18.23% | 23.72% |

The common comparison covers six classes on 1,610 test-dev images.
Fine-tuning uses all ten VisDrone classes. Run the notebook on a Colab
GPU and follow the Drive prompt to reproduce the 768-pixel experiment.
