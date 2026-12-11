# traffic-trajectory-prediction-and-conflict-analysis
Analysis and visualization of drone-based traffic trajectories using Python, including short-term trajectory prediction and distance-based potential traffic conflict detection.
# Traffic Trajectory Prediction and Conflict Analysis

## Overview

This project focuses on analysing road-user movements using drone-based traffic trajectory data. It explores how recorded trajectories can be visualised, how future movements can be estimated, and how potentially critical interactions between road users can be identified.

The analysis uses the **CrossViewUrbanTrafficDataset**, with a detailed investigation of Scene 3.1 at Greflingerstraße / Weißenburger Straße in Regensburg, Germany.

The project was implemented in Python using Google Colab.

## Objectives

- Analyse vehicle and pedestrian movement using trajectory data.
- Visualise observed trajectories on a georeferenced orthophoto.
- Develop an interactive map to explore individual road-user movements.
- Predict short-term future trajectories using linear regression.
- Identify potential traffic conflicts using minimum separation distance.
- Generate an animation showing predicted road-user movements.

## Dataset

**Dataset:** [CrossViewUrbanTrafficDataset](https://huggingface.co/datasets/prakharbh/CrossViewUrbanTrafficDataset)

The dataset contains drone-based traffic annotations, including:

- Track IDs and video frame numbers.
- Road-user classifications.
- Pixel and world coordinates.
- Object dimensions.
- Movement-related information.

## Adding the Orthophoto

The original orthophoto (`ortho.tif`, approximately 3.23 GB) is stored separately in Google Drive and is not included in this repository.

Follow these steps to use it:

1. Download or obtain the original `ortho.tif` file.
2. Open your Google Drive.
3. Upload `ortho.tif` to your **MyDrive** folder.
4. Open the project notebook in Google Colab.
5. Run the following code to connect Google Drive:

```python
from google.colab import drive
drive.mount('/content/drive')
```

6. Authorise access to your Google Drive when prompted.
7. Set the orthophoto path in the notebook:

```python
ortho_path = '/content/drive/MyDrive/ortho.tif'
```

**Important:** If you upload the orthophoto into a different folder, update the file path accordingly. The orthophoto must retain its georeferencing information for the map visualisation to work correctly.

### Selected Scene

| Property | Details |
|---|---|
| Scene | Scene 3.1 (`scene_03_01`) |
| Location | Regensburg, Germany |
| Trajectory observations | 194,691 |
| Unique road users | 265 |
| Video frame rate | 29 FPS |

## Methodology

### 1. Data Preparation
Trajectory annotations were loaded, combined and processed using Pandas. The data was organised by scene, track ID and frame number. Movement features such as displacement, speed and acceleration were calculated.

### 2. Trajectory Visualisation
Individual road-user trajectories were plotted over an orthophoto using Plotly. The interactive visualisation supports zooming, panning and inspecting individual trajectories.

### 3. Short-Term Trajectory Prediction
A linear regression model was fitted separately to the X and Y coordinates using the most recent 20 observations.

The prediction horizon was set to two seconds (58 frames).

The models are:

\[
X(t)=a_xt+b_x
\]

\[
Y(t)=a_yt+b_y
\]

### 4. Potential Traffic Conflict Detection
Predicted trajectories were compared pairwise at common future video frames. The Euclidean distance between road users was calculated.

The initial screening threshold was set to 3 metres:

\[
D_{\min}\leq 3\text{ m}
\]

Pairs satisfying this condition were flagged for further investigation.

## Results

The detailed analysis of Scene 3.1 produced the following findings:

- 194,691 trajectory observations were analysed.
- 265 unique road users were identified.
- Short-term future trajectories were generated using linear models.
- 17 road-user pairs were flagged using the 3-metre screening threshold.
- The smallest predicted separation was approximately 0.027 metres.
- Several flagged interactions involved pedestrians and bicycles.

These are preliminary distance-based findings, not confirmed collisions or validated accident predictions.

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib
- Plotly
- Scikit-learn
- Rasterio
- FFmpeg

## Project Outputs

The project produces:

1. Processed trajectory data.
2. Interactive trajectory visualisation.
3. Predicted future trajectories.
4. Potential traffic conflict results.
5. MP4 animation of predicted road-user movements.

## Limitations

- The trajectory-to-orthophoto alignment is preliminary and requires validation using multiple corresponding geographic control points.
- Drone orientation and perspective may affect the apparent alignment of trajectories with the road layout.
- Linear prediction assumes that recent movement continues in approximately the same direction.
- Prediction accuracy has not yet been evaluated against observed future trajectories.
- The 3-metre threshold is an initial screening assumption, not a universal safety criterion.
- Minimum distance alone is insufficient to establish whether a collision will occur.

## Future Improvements

- Improve geographic alignment using multiple control points.
- Evaluate prediction accuracy using ADE and FDE.
- Investigate more advanced trajectory prediction methods.
- Include relative velocity, time-to-collision and post-encroachment time in conflict analysis.
- Explore more reliable methods for identifying potentially critical traffic interactions.

## Acknowledgements

The project uses the CrossViewUrbanTrafficDataset available on Hugging Face. Credit goes to the dataset creators and contributors.

---

**Project focus:** Drone-based traffic trajectory analysis, short-term movement prediction and potential traffic conflict detection.
