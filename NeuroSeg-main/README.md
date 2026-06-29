# 🧠 Brain Tumor Detection and Segmentation

A comprehensive project for brain tumor detection and segmentation from MRI scans using deep learning. This repository includes a trained hybrid U-Net + RBF neural network model, an interactive Streamlit web application for real-time segmentation, and a Jupyter notebook for model training and experimentation.

## 🚀 Features

- **Interactive Web Interface**: Professional Streamlit-based UI for easy tumor segmentation
- **Real-time Segmentation**: Upload MRI scans and receive instant segmentation results
- **Advanced Visualization**: Multiple visualization modes including raw predictions, smoothed outputs, and overlays
- **Adjustable Parameters**: Fine-tune segmentation threshold and smoothing iterations
- **Statistical Analysis**: Comprehensive metrics on tumor area, confidence, and performance
- **Download Results**: Export segmentation masks and overlay images
- **Training Notebook**: Complete Jupyter notebook for model training and evaluation

## 🏗️ Model Architecture

The project utilizes a sophisticated hybrid deep learning approach:

- **U-Net Architecture**: Encoder-decoder structure with skip connections for precise segmentation
- **RBF Layer**: Radial Basis Function layer integrated for enhanced boundary detection
- **Hebbian Learning**: Post-processing smoothing algorithm inspired by neuroplasticity principles

### Performance Metrics
- **Dice Coefficient**: ~0.83
- **IoU (Jaccard)**: ~0.71
- **Sensitivity**: ~0.83
- **Specificity**: ~0.99

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Setup Steps

1. **Navigate to the project directory**
   ```bash
   cd Brain-tumour-detection
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Verify model file**
   Ensure `brain_tumor_segmentation_model.keras` is present in the project directory

## 🎯 Usage

### Running the Web Application

1. **Start the Streamlit server**
   ```bash
   streamlit run app.py
   ```

2. **Access the application**
   - The app will open automatically in your browser at `http://localhost:8501`
   - Alternatively, navigate to the URL manually

### Using the Interface

1. **Upload MRI Scan**
   - Use the file uploader to select a brain MRI image (supports JPG, PNG, TIF formats)

2. **Adjust Parameters** (Optional)
   - **Segmentation Threshold**: Controls detection sensitivity (range: 0.1-0.5)
   - **Hebbian Iterations**: Controls boundary smoothness (range: 5-30)

3. **Analyze Results**
   - View original MRI, probability maps, smoothed outputs, and final segmentation
   - Examine tumor overlay and contour detection
   - Review statistical metrics and confidence scores

4. **Download Outputs**
   - Save segmentation masks as PNG files
   - Export overlay images for further analysis

### Training the Model

The included Jupyter notebook (`psc.ipynb`) provides the complete training pipeline:

1. **Install additional dependencies for training**
   ```bash
   pip install kagglehub
   ```

2. **Open the notebook**
   ```bash
   jupyter notebook psc.ipynb
   ```

3. **Run the cells sequentially** to:
   - Download the LGG MRI Segmentation dataset from Kaggle
   - Preprocess the data
   - Train the hybrid U-Net + RBF model
   - Evaluate performance metrics
   - Save the trained model

## 📁 Project Structure

```
Brain-tumour-detection/
├── app.py                              # Streamlit web application
├── brain_tumor_segmentation_model.keras # Pre-trained model file
├── requirements.txt                    # Python dependencies
├── README.md                          # Project documentation
├── psc.ipynb                          # Training and evaluation notebook
└── psc.html                           # HTML export of the notebook
```

## 🔧 Technical Details

### Image Processing Pipeline

1. **Preprocessing**
   - Resize images to 128x128 pixels
   - Normalize pixel values to [0,1] range
   - Convert to RGB format if necessary

2. **Model Prediction**
   - Forward pass through the hybrid U-Net + RBF network
   - Generate probability maps for tumor regions

3. **Post-processing**
   - Apply Hebbian smoothing for boundary refinement
   - Threshold probability maps to create binary masks
   - Extract tumor contours and calculate statistics

### Customization Options

- **Threshold Adjustment**: Lower values increase sensitivity but may include false positives
- **Hebbian Iterations**: Higher values produce smoother boundaries but may lose fine details

## 🐛 Troubleshooting

### Common Issues

**Model Loading Error**
- Verify `brain_tumor_segmentation_model.keras` exists in the correct directory
- Check file permissions and ensure it's not corrupted

**Import Errors**
- Reinstall dependencies: `pip install -r requirements.txt`
- Confirm Python version compatibility (3.8+)

**Performance Issues**
- Use smaller image resolutions
- Reduce Hebbian iterations for faster processing
- Close other resource-intensive applications

**Notebook Execution**
- Ensure Kaggle API credentials are configured for dataset download
- Install Jupyter if not already available: `pip install jupyter`

## 📋 Requirements

- streamlit == 1.31.0
- tensorflow == 2.13.0
- opencv-python-headless == 4.9.0.80
- pillow == 10.2.0
- numpy == 1.24.3
- matplotlib == 3.8.2
- scikit-learn == 1.4.0
- kagglehub (for training notebook)

## 📄 License

This project is intended for educational and research purposes. Please cite appropriately if used in academic work.

# NeuroSeg
