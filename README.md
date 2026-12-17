# Object and Grasp Detection

This repository contains experimental Python notebooks for detecting objects with OpenCV and assigning one of three grasp types:

- **Pinch** for smaller detected contours
- **Tripod** for medium-sized detected contours
- **Power** for larger detected contours

The default grasp notebooks use a webcam, Canny edge detection, contour detection, bounding boxes, and contour-area thresholds. The grasp classification is rule-based rather than learned by a machine-learning model.

## Detection Pipeline

1. Capture a frame from the default webcam (`cv2.VideoCapture(0)`).
2. Convert the frame to grayscale.
3. Apply Canny edge detection with adjustable thresholds.
4. Dilate the edge image to reduce gaps and noise.
5. Find external contours.
6. Filter contours by their area.
7. Draw a bounding box around the detected contour.
8. Assign a grasp based on contour size and area.

The thresholds are approximately calibrated to the source notebook's frame and camera setup. They may require tuning for different cameras, resolutions, lighting conditions, and objects.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| `test_6_objects.ipynb` | Displays contour area and assigns a Pinch, Tripod, or Power grasp label. |
| `grasp_detection_object_at_centre.ipynb` | Detects objects and only applies grasp labels when the contour overlaps a fixed center point. |
| `grasp_detection_reduced_frame_size.ipynb` | Reduced-resolution variation of the contour and grasp-detection prototype. |
| `capture_image.ipynb` | Captures webcam frames to disk. |
| `capture_image_make_folder.ipynb` | Creates an output directory and captures numbered frames with a USB camera. |
| `capture_image_make_folder_piCamera.ipynb` | Captures numbered frames using a Raspberry Pi camera and OpenCV. |
| `distance_from_camera.ipynb` | Estimates distance for a green object using HSV segmentation and focal-length equations. |
| `distance_detector.ipynb` | Combines frame capture with an experimental face-width-based distance estimate. |
| `image classification.ipynb` | Standalone TensorFlow image-classification experiment using a separate external dataset. |
| `image classification 1.ipynb` | TensorFlow/Keras CIFAR-10 CNN example. |

`test_6_objects.ipynb` is the recommended starting point for trying grasp detection.

## Requirements

The core notebooks require:

- Python 3
- Jupyter Notebook or JupyterLab
- A webcam or supported Raspberry Pi camera
- OpenCV
- NumPy

Install the core dependencies:

```bash
python -m pip install notebook opencv-python numpy
```

The image-classification notebooks also require TensorFlow and additional packages used by the notebooks:

```bash
python -m pip install tensorflow matplotlib pandas seaborn scikit-learn
```

The Pi Camera notebook additionally requires `picamera` and is intended for a Raspberry Pi environment.

## Running

1. Clone the repository:

   ```bash
   git clone https://github.com/Arihant2001/Object_and_Grasp_Detection.git
   cd Object_and_Grasp_Detection
   ```

2. Start Jupyter:

   ```bash
   jupyter notebook
   ```

3. Open `test_6_objects.ipynb` and run the cells in order.

4. Adjust the **Threshold1**, **Threshold2**, and **Area** trackbars as needed. Press **Escape** to close the webcam loop.

An active desktop session is required for the OpenCV GUI windows.

## Camera and Calibration

- The notebook uses camera index `0`. Change `cv2.VideoCapture(0)` if the required camera is exposed under another index.
- The default grasp notebooks use either 960 x 720 or 400 x 300 capture dimensions.
- The rule-based grasp thresholds depend on camera resolution, object distance, lighting, and contour quality.
- No trained grasp model or model weights are included.
- No calibrated distance results or quantitative evaluation are included.

For the center-only notebook, the detector uses fixed center coordinates `(400, 285)` and will only classify a contour when it overlaps that point.
