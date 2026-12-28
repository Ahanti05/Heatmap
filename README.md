# Motion Heatmap

Shows which parts of a surveillance video are the most active.

The notebook separates moving objects from the background with OpenCV's MOG2 background subtractor, adds up the motion across frames, and draws the result as a heatmap.

## Run it

[Open the notebook in Colab](https://colab.research.google.com/github/Ahanti05/Heatmap/blob/main/Minipro_Heatmap_py.ipynb), upload a video when asked, and set its filename in the `VideoCapture` line.

## Tech

Python, OpenCV, NumPy, Matplotlib, Seaborn

This led to my [Crowd Danger Prediction System](https://github.com/Ahanti05/Crowd-Danger-Prediction-System), which adds person detection and tracking.
