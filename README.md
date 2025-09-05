# Brain_Tumor_Detection

Brain Tumor Detection project using CNN for feature extraction and LSTM for sequential learning. Includes data preprocessing, class balancing, and a web interface for real-time MRI scan classification with performance analytics.

## Dataset

You can download the dataset from Kaggle:

[Brain Tumor Detection Dataset](https://www.kaggle.com/datasets/pkdarabi/brain-tumor-detection-by-cnn-pytorch)

Or using Kaggle API:

```bash
# Install Kaggle API if you haven't
pip install kaggle

# Download the dataset
kaggle datasets download -d pkdarabi/brain-tumor-detection-by-cnn-pytorch -p ./data
