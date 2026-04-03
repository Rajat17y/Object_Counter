# Object Counter - Vehicle & People Counting System

A real-time object counting system that detects and counts vehicles or people crossing a user-defined line in video streams or webcam feeds. Built with YOLOv8 and SORT tracking algorithm.

## Features

- **Dual counting modes**: Count cars (including motorbikes, buses, trucks) or people
- **Multiple video sources**: Support for video files (MP4) and webcam input
- **Interactive line drawing**: Draw the counting line directly on the video
- **Real-time tracking**: Uses SORT algorithm for consistent object tracking across frames
- **GPU acceleration**: CUDA support for faster inference
- **User-friendly GUI**: Tkinter-based interface for easy operation

## Installation

### 1. Clone or download the project

```bash
git clone https://github.com/Rajat17y/Object_Counter.git
cd Object_Counter
```

### 2. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 3. Download YOLO weights

The first time you run the application, it will automatically download the YOLOv8l weights file. Alternatively, you can manually download it from [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) and place it in `Yolo-Weights/yolov8l.pt`.

## Run on GPU (CUDA)

For significantly faster inference speeds, follow these steps to set up GPU acceleration:

### Step 1: Install Visual Studio Community Edition
- Download from [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/)
- During installation, select **"Desktop development with C++"** workload
- This is required for CUDA compilation

### Step 2: Install CUDA Toolkit
- Download the appropriate version from [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)
- **Version compatibility**: PyTorch typically works best with CUDA 11.8 or 12.1
- Check [PyTorch compatibility](https://pytorch.org/get-started/locally/) before downloading
- Run the installer with default settings

### Step 3: Install cuDNN (CUDA Deep Neural Network library)
- Create an NVIDIA Developer account at [developer.nvidia.com](https://developer.nvidia.com)
- Download cuDNN matching your CUDA version from [cuDNN Archive](https://developer.nvidia.com/rdp/cudnn-archive)
- Extract the zip file and copy the contents to your CUDA installation directory (typically `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\vX.X`)
- Add the CUDA `bin` folder to your system PATH

### Step 4: Uninstall existing PyTorch packages

```bash
pip uninstall torch torchvision torchaudio -y
```

### Step 5: Install PyTorch with CUDA support

Visit [PyTorch Installation Guide](https://pytorch.org/get-started/locally/) to get the correct command for your system.


### Verify GPU installation

Run this Python code to confirm GPU is working:

```python
import torch
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"GPU device: {torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'None'}")
```

## Usage

### 1. Launch the application

```bash
python interfaceRUN.py
```

### 2. Configure settings

- **Select Video Source**: Choose between "Webcam" or browse for a video file
- **What to Count**: Select "Car" (includes cars, motorbikes, buses, trucks) or "People"

### 3. Draw counting line

- Click **"Draw Line"** button
- A video window will open
- Click and drag to draw a line across the video
- Press **Enter** to save the line coordinates
- Press **Space** to pause/resume video
- Press **Esc** or **Q** to cancel

### 4. Start counting

- Click **"Start Counting"** button
- The video will play with real-time detection and tracking
- Objects are counted when their center crosses the red line (turns green upon crossing)
- Total count is displayed in the top-left corner
- Press **Q** to exit the counting window

## How It Works

1. **Object Detection**: YOLOv8l detects objects in each frame
2. **Filtering**: Only selected object classes (cars or people) with confidence > 30% are kept
3. **Tracking**: SORT algorithm assigns persistent IDs to detected objects
4. **Line Crossing**: When an object's center point crosses the user-defined line, it's counted once
5. **Display**: Bounding boxes, IDs, and total count are overlaid on the video

## Requirements

- Python 3.8+
- Webcam (for webcam mode)
- NVIDIA GPU (optional, for CUDA acceleration)
