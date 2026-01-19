# SmartSort AI ♻️
### CNN vs ResNet-18 for Waste Classification

SmartSort AI is a deep learning project that compares a **custom Convolutional Neural Network (CNN)** and a **ResNet-18 transfer learning model** for **real-world waste classification**.  
The system classifies waste into **12 categories** to support automated recycling and reduce contamination in waste sorting pipelines.

---

## 📌 Project Objectives
- Build a scalable waste classification system
- Compare performance of CNN (from scratch) vs ResNet-18
- Handle real-world image variability (lighting, orientation, background)
- Analyze results using accuracy, F1-score, and confusion matrices

---

## 🧠 Models Used
- **Custom CNN (Scratch)**
  - Lightweight architecture
  - Suitable for edge devices (smart bins)
- **ResNet-18 (Transfer Learning)**
  - Pretrained on ImageNet
  - Better generalization on complex visual patterns

---

## 📊 Results Summary

| Model | Accuracy |
|------|----------|
| Custom CNN | 72.95% |
| ResNet-18 | **74.07%** |

ResNet-18 achieved better overall and more balanced performance, highlighting the advantage of transfer learning on visually complex datasets.

---

## 🎥 Demo Video
A short demo of the SmartSort AI system is available in this repository:

📁 **SmartSort_AI_Demo.mp4**

---

## 📂 Code
- **SmartSort_AI.ipynb**
  - Data loading & preprocessing
  - Data augmentation
  - CNN and ResNet-18 model training
  - Evaluation & visualization

---

## 🗂️ Dataset
This project uses the **Garbage Classification Dataset** from Kaggle:

🔗 https://www.kaggle.com/datasets/mostafaabla/garbage-classification

**Classes (12):**  
battery, biological, brown-glass, cardboard, clothes, green-glass, metal, paper, plastic, shoes, trash, white-glass

> The dataset is not included in this repository due to size constraints.

---

## 🛠️ Technologies
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Scikit-learn

---

## 👤 Author
**Sneh Hitendrakumar Patel**
