# Multimodal Property Price Prediction using Satellite Imagery

## 📌 Project Overview

This project builds a **multimodal regression system** to predict residential property prices by combining:

- **Tabular property attributes** (location, size, condition, etc.)
- **Satellite imagery** around each property (environmental & spatial context)

We use **CNN-based visual feature extraction** from satellite images and fuse these embeddings with tabular features to analyze whether environmental context provides additional predictive signal beyond structured data.

---

## 🧱 Project Structure

```
.
├── data/
│   ├── train_raw.xlsx           # Raw training tabular data
│   ├── predictions.csv
│   └── test.xlsx                # Raw test tabular data
│
├── src/ data_fetcher.py              # Python Script for fetching the Satellite Images of the Properties
├── notebooks/
│   ├── Preprocessing.ipynb           # Python Notebook for preprocessing the train and test data
│   └── model_training.ipynb          # Python Notebook for training the model
├── .env                              # Stores the Sentinel-Hub client id and secret
├── requirements.txt                  # Stores the libraries used
└── README.md
```

---

## ⚙️ Environment Setup

### 1️⃣ Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # Linux / Mac
venv\Scripts\activate     # Windows
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

**Main libraries used:**

- PyTorch
- torchvision
- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- OpenCV
- Sentinel Hub API

---

## 🛰️ Satellite Image Acquisition

Satellite images are fetched from **Sentinel-2 (L2A)** using latitude & longitude coordinates.

### Run image downloader:

```bash
cd Price_Prediction
python src/data_fetcher.py
```

This will:

- Authenticate with Sentinel Hub
- Download 768×768 RGB satellite images
- Store them in `data/images/`
- Create metadata CSV files linking each house to its image

⚠️ **Note:** You must provide valid Sentinel Hub credentials in a `.env`.

```
SENTINEL_CLIENT_ID=your_client_id_here
SENTINEL_CLIENT_SECRET=your_client_secret_here
```

---

## 🧹 Data Preprocessing

Open and run:

```bash
jupyter notebook notebooks/Preprocessing.ipynb
```

This notebook:

- Cleans tabular features
- Handles missing values
- One-hot encodes categorical variables
- Normalizes numerical features
- Aligns train/test feature spaces

---

## 🧠 Model Training

Open and run:

```bash
jupyter notebook notebooks/model_training.ipynb
```

### Models Trained:

- **Tabular-only regression model**
- **Multimodal model (CNN + tabular fusion)**

### CNN Details:

- Pretrained backbone (ResNet-style)
- Extracts high-dimensional visual embeddings
- Visual features fused with tabular features using late fusion
- CNN trained using fixed epochs

---

## 🔍 Model Explainability (Grad-CAM)

While no explicit explainability method (e.g., Grad-CAM) is implemented, qualitative analysis of satellite imagery and CNN-learned representations suggests sensitivity to:

- Proximity to water bodies
- Green cover and vegetation
- Road connectivity and urban density

These observations help contextualize model behavior and support environmental insights, even when predictive gains are limited.

---

## 📊 Results Summary

| Model            | RMSE ↓ | R² ↑   |
| ---------------- | ------ | ------ |
| Tabular Only     | 0.2124 | 0.8388 |
| Tabular + Images | 0.2747 | 0.7303 |

- Key Insights: The tabular-only model outperforms the multimodal model, indicating that structured features dominate predictive performance. Satellite imagery contributes contextual understanding rather than improved accuracy.

---

## 📌 Future Improvements

- Temporal satellite data (multi-year)
- Explicit visual explainability methods (e.g., Grad-CAM)
- Attention-based fusion
- Higher-resolution imagery
- Graph-based spatial modeling

---
