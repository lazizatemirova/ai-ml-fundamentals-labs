# 06 - Computer Vision Lab

Label images yourself, then compare your labels with real pretrained models (YOLO11, Ultralytics).

**Part 1: be a data labeler.** An interactive labeling tool (Google Colab only) for four label types: class tags, bounding boxes (saved in YOLO format), polygons (converted to masks) and keypoints. Your labels are scored against a model with IoU (boxes and masks) and pixel distance (keypoints).

**Part 2: computer vision in action.** Classification, object detection, instance segmentation, pose estimation, tracking and counting people in a video (image size 640 vs. 1280), real-time webcam detection, and running all four models on your own photo.

Run it in **Google Colab** (a T4 GPU is optional but faster): [computer_vision_lab.ipynb](computer_vision_lab.ipynb).
The notebook installs `ultralytics` and `lap` itself and downloads its sample images, so no data files are needed.

> Status: this is the lab notebook before running. Run all cells in Colab, do the labeling tasks, then save the notebook with outputs (File > Save a copy in GitHub, or download the `.ipynb`) to add your own results and IoU scores here.
