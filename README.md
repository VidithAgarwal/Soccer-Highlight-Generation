# ⚽ Soccer Highlight Generation

## 📖 Overview

This project automates the creation of soccer match highlights by:

- Downloading match videos from SoccerNet.
- Identifying key moments (goals, shots on target, corners, fouls, cards, kick-offs).
- Compiling highlight reels from the most important moments.

It uses a pre-trained **ResNet-50** for frame-level feature extraction and a custom **GRU model with an attention mechanism** for event classification. The repo also includes an end-to-end **ResNet-34 + GRU** variant (see `resnet34_and_gru_simultaneous.py`).

This work is described in the paper [**"Automated Highlight Generation using Deep Learning in Soccer Matches"**](https://doi.org/10.1109/ICAD69378.2026.11608430) (J. Kothari, Y. Phalle, V. Agarwal, M. Katrodiya, 2026 IEEE International Conference on AI and Data Analytics, ICAD).

The paper compares three architectures for classifying 10-second clips into 9 event types:

| Model | Validation accuracy |
|---|---|
| ResNet2D + GRU | 53.0% |
| ResNet2D + LSTM | 59.0% |
| **ResNet-3D (r3d18)** | **91.1%** best configuration (≈78.6% average across configurations) |

> **Note:** this repository contains the earlier course-project code (ResNet feature extraction + GRU variants and a ranking-based highlight script). The ResNet-3D model and the priority-tier highlight stitching algorithm described in the paper are not yet included here.

> This repository is a fork of [aatmaj28/Soccer-Highlight-Generation](https://github.com/aatmaj28/Soccer-Highlight-Generation).

---

## ✨ Features

### 1. Data Preparation

- **Dataset Source**: Leverages the SoccerNet dataset, which includes match videos and JSON files with detailed annotations.
- **Clip Extraction**: Extracts 10-second clips around key moments (5 seconds before and after the event). For example:
  - If a goal occurs at 20 minutes, a clip from 19:55 to 20:05 is saved in the **Goal** folder.
- **Organized Training Data**: Creates labeled folders (e.g., `Goal`, `Foul`, `Corner`) for each action type, with overlapping events de-duplicated by a predefined ranking. Each label folder is capped at 100 clips.

---

### 2. Model Training

- **Feature Extraction**: Converts 10-second clips into feature tensors using a pre-trained **ResNet-50** model.
- **Training Process**:
  - Pairs feature tensors with labels (folder names).
  - Feeds them into a custom **GRU model with attention** (3 GRU layers, dropout 0.3) for classification.
- **Output**: Produces a trained model that can identify soccer actions from video clips.

---

### 3. Action Detection

- **Video Segmentation**: Divides full match videos into fixed-length clips (20 seconds by default).
- **Action Classification**: Passes each clip through the trained model to classify actions (e.g., Goal, Shots on target, Corner, Foul, Kick-off, Yellow card, Red card).
- **Action Ranking**: Assigns importance scores to actions based on predefined rankings, with goals ranked first.

---

### 4. Highlight Generation

- **Key Moment Selection**: Ranks the classified clips by event importance, with goals first.
- **Highlight Compilation**: Stitches the selected clips into a highlight reel (`highlight_reel.mp4`).
- **Automated Workflow**: Generates highlight videos from full match footage.

---

## 📂 File Overview

| File | Description |
|------|-------------|
| `Video_Download.py` | Downloads match videos and label files from the SoccerNet server. |
| `label_extraction.py` | Extracts key timestamps and creates 10-second video clips per event. |
| `resnet50_feature_extraction.py` | Extracts feature vectors using ResNet-50 and saves features/labels to a `.pt` file. |
| `model_training.py` | Trains the GRU model with attention on the extracted features. |
| `resnet34_and_gru_simultaneous.py` | End-to-end ResNet-34 + GRU training and evaluation variant (includes a classification report and confusion matrix). |
| `inference_on_all_videos.py` | Runs the trained model over labeled clips and saves predictions to `inference_results.csv`. |
| `test_video_to_clips.py` | Segments full match videos into fixed-length clips (20 seconds by default). |
| `highlight_generation.py` | Classifies clips, ranks events, and compiles the highlight reel. |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- Python 3.8+
- PyTorch
- torchvision
- OpenCV
- NumPy
- tqdm
- pandas
- scikit-learn
- matplotlib and seaborn (for the ResNet-34 variant's evaluation plots)
- SoccerNet (for downloading match videos)

A GPU is recommended; the scripts use CUDA when available and fall back to CPU otherwise.

---

### Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/VidithAgarwal/Soccer-Highlight-Generation.git
cd Soccer-Highlight-Generation
```

### Step 2: Install Dependencies

Install the required Python packages:

```bash
pip install torch torchvision opencv-python numpy tqdm pandas scikit-learn matplotlib seaborn SoccerNet
```

### Step 3: Download Videos

Run the video download script:

```bash
python Video_Download.py
```

### Step 4: Extract Key Moments from videos into clips

```bash
python label_extraction.py
```

### Step 5: Extract Features into feature vectors

```bash
python resnet50_feature_extraction.py
```

### Step 6: Train the Model

Train the GRU model using the prepared dataset:

```bash
python model_training.py
```

### Step 7: Evaluate the Model

Run `inference_on_all_videos.py` to test model performance:

```bash
python inference_on_all_videos.py
```

### Step 8: Generate Highlights

Use the trained model to create a highlight reel:

```bash
python test_video_to_clips.py
python highlight_generation.py
```

> **Note:** Several scripts use hardcoded local paths (for the video folders, the saved model checkpoint, and the output directories). Update those paths at the top of each script to match your own setup before running them.

## 🤝 Contributing

Contributions are welcome! If you would like to contribute to this project, please fork the repository and submit a pull request.

---

## 🙏 Acknowledgments

This project utilizes the following resources and libraries:

- [PyTorch](https://pytorch.org/) for deep learning models.
- [OpenCV](https://opencv.org/) for video processing.
- [SoccerNet](https://www.soccer-net.org/) for providing video data and annotations.
- Pre-trained **ResNet-50** for feature extraction.

---

## 📚 Resources

The models were trained using and combining the following resources:

- [SoccerNet datasets](https://www.soccer-net.org/) for annotated match videos.
- Custom-built datasets with enhanced event annotations.
