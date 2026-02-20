# Real-Time Vehicle Perception System
A GPU-accelerated deep learning pipeline integrating U-Net semantic segmentation and Faster R-CNN object detection for simultaneous lane and vehicle detection in autonomous driving scenarios.

## Overview
This system demonstrates a production-ready approach to vehicle perception by combining two complementary deep learning models into a unified pipeline. The U-Net architecture handles pixel-level lane segmentation while Faster R-CNN provides robust vehicle detection, enabling comprehensive scene understanding for autonomous navigation.

## Key Features
- **Dual-Model Architecture**: Integrates semantic segmentation (U-Net) with object detection (Faster R-CNN)
- **GPU Acceleration**: Optimized for CUDA-enabled hardware with low-latency inference
- **Real-Time Performance**: Suitable for deployment in autonomous vehicle systems
- **Multi-Object Tracking**: Detects and tracks multiple vehicles simultaneously
- **Robust Lane Detection**: Handles diverse driving conditions including lighting variations and road types

## Technical Implementation
**Language**: Python  
**Deep Learning Framework**: PyTorch, TorchVision  
**Computer Vision**: OpenCV, PIL  
**Visualization**: Matplotlib  
**Environment**: Jupyter Notebook

### Architecture Components
#### 1. Lane Detection (U-Net)
- **Architecture**: Custom U-Net implementation with encoder-decoder structure
- **Training**: Binary cross-entropy loss on TuSimple dataset
- **Features**:
  - 4 downsampling blocks with max pooling
  - 4 upsampling blocks with transposed convolutions
  - Skip connections preserving spatial information
  - Output: Binary lane mask (pixel-level segmentation)

#### 2. Vehicle Detection (Faster R-CNN)
- **Model**: Pre-trained Faster R-CNN from PyTorch Model Zoo
- **Training Data**: COCO dataset (Common Objects in Context)
- **Features**:
  - Region Proposal Network (RPN) for candidate generation
  - ROI pooling for feature extraction
  - Classification and bounding box regression
  - Output: Bounding boxes with confidence scores and class labels


## Datasets
### TuSimple Dataset
- **Purpose**: Lane detection model training
- **Content**: Highway driving scenes with lane annotations
- **Size**: Thousands of high-resolution images
- **Source**: Kaggle
- **Format**: Images with coordinate-based lane labels

### COCO Dataset
- **Purpose**: Pre-trained vehicle detection weights
- **Content**: Common objects including cars, trucks, buses
- **Integration**: Built into PyTorch torchvision.models

## Performance Characteristics
- **Inference Speed**: Optimized for low-latency real-time processing
- **GPU Utilization**: Efficient CUDA kernel execution
- **Lane Detection**: Accurate pixel-level segmentation across diverse conditions
- **Vehicle Detection**: Robust multi-object tracking with confidence scoring
- **Scalability**: Modular design allows easy integration of additional perception modules

## Training Details
### U-Net Lane Detection
- **Loss Function**: Binary Cross-Entropy
- **Optimizer**: Adam (details in notebook)
- **Data Augmentation**: Applied during training for robustness
- **Validation**: Evaluated on held-out TuSimple test set
### Faster R-CNN Vehicle Detection
- **Approach**: Transfer learning from COCO pre-trained weights
- **Fine-tuning**: Not required for general vehicle detection
- **Confidence Threshold**: Adjustable for precision/recall trade-off

## Results
The system successfully demonstrates:
- Accurate lane boundary detection across various road conditions
- Reliable vehicle identification with bounding boxes
- Real-time capable performance on GPU hardware
- Clean integration of multiple deep learning models
- Production-ready visualization for interpretation

## Applications
- Autonomous vehicle perception systems
- Advanced Driver Assistance Systems (ADAS)
- Fleet safety monitoring
- Traffic analysis and smart city infrastructure
- Research platform for perception algorithm development

## Tech Stack
- **Python 3.x**: Core language
- **PyTorch**: Deep learning framework
- **TorchVision**: Pre-trained models and computer vision utilities
- **OpenCV (cv2)**: Image processing operations
- **Matplotlib**: Visualization and plotting
- **PIL/Pillow**: Image file handling
- **CUDA**: GPU acceleration
- **Jupyter**: Interactive development environment
