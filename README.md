# 🩺 Pneumonia Detection using Chest X-ray Images

Pneumonia is an inflammatory condition primarily affecting the lungs, characterized by symptoms such as cough, chest pain, fever, and difficulty breathing.  
This project focuses on developing an automated deep learning system for detecting and classifying pneumonia from medical X-ray images.

---

## 🌟 Motivation

The motivation behind this project is to leverage artificial intelligence for accurate and efficient pneumonia detection.  
By automating the diagnosis process, the system can assist healthcare professionals in making faster and more reliable medical decisions, ultimately improving patient outcomes.

---

## 🧠 Approach

This project employs **transfer learning** techniques using **ResNet architectures** to build an intelligent model capable of detecting pneumonia from chest X-rays.

### Key Steps:
1. **Data Preprocessing:**  
   - Image resizing and normalization  
   - Data augmentation (rotation, flipping, scaling) to increase diversity  

2. **Model Development:**  
   - Utilized **ResNet50** and **ResNet101** architectures pre-trained on ImageNet  
   - Fine-tuned the final layers for binary classification (*Normal* vs *Pneumonia*)  

3. **Training and Evaluation:**  
   - Implemented using **Python** and **TensorFlow**  
   - Trained on **Google Colab GPU** for faster convergence  
   - **TensorBoard** used for monitoring loss and accuracy trends  

---

## 🧰 Key Technologies Used

- 🐍 **Python** – Core programming language for model implementation  
- 🔷 **TensorFlow** – Deep learning framework used for building and training the model  
- ⚙️ **Google Colab GPU** – For accelerated model training in the cloud  
- 📊 **TensorBoard** – Visualization of model training metrics  
- 🧩 **ResNet Architectures** – Transfer learning backbone for high-accuracy image classification  

---

## 🗂️ Dataset

The dataset is organized into three folders: `train`, `test`, and `val`, containing chest X-ray images classified into two categories:
- **Pneumonia**
- **Normal**

**Dataset Summary:**
- Total images: **5,863**
- Image type: **JPEG**
- Source: **Chest X-ray images (anterior-posterior)** of pediatric patients aged 1–5 years  
- All images were quality-checked and labeled by expert radiologists.

📦 **Dataset Link:**  
[Chest X-Ray Images (Pneumonia) – Kaggle](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia)

---

## 📈 Results & Achievements

- Successfully classified **Normal** vs **Pneumonia** chest X-rays.  
- Achieved high **accuracy and precision** using ResNet transfer learning.  
- Demonstrated clear **feature visualization** via TensorBoard.  
- Acts as a **prototype** for real-world deployment in medical imaging diagnostics.

---

## ⚙️ Installation & Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/Pneumonia-Detection-XRay.git
   cd Pneumonia-Detection-XRay
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
3. Open and run the notebook:
   ```bash
   jupyter notebook notebooks/Pneumonia_Detection.ipynb


---

## 🚀 Future Improvements

- Integration with **YOLOv8** for lung region detection and infection localization.  
- Addition of **Grad-CAM visualization** for model explainability.  
- Deployment as a **web-based diagnostic tool** for real-time use.
