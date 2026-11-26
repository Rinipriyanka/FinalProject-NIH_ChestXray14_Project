# FinalProject-NIH_ChestXray14_Project
Build a multi-label chest X-ray classifier on NIH ChestX-ray14 (14 findings) using CNN  backbones (e.g., ResNet-18 and VGG-19) and a custom CNN. Then, add a  Retrieval-Augmented Generation (RAG) layer that retrieves domain notes  and an LLM layer that produces a structured,  citation-backed interpretation

## Project Overview

This project focuses on developing a deep learning-based system for **multi-label thoracic disease classification** using chest X-ray images from the **NIH ChestX-ray14 dataset**.
Three CNN architectures — Custom CNN, ResNet-18, and VGG-19 — are implemented and evaluated to classify 14 thoracic disease findings.

The project also integrates:
- **Grad-CAM** for visual explainability.
- **Retrieval-Augmented Generation (RAG)** for retrieving disease-related information.
- **Large Language Model (LLM)** using Google Gemini for generating grounded explanation

---

## Project Objectives

- Develop a multi-label chest X-ray classification system.
- Identify 14 thoracic disease findings.
- Compare Custom CNN, ResNet-18, and VGG-19 architectures.
- Evaluate models using AUROC and PR-AUC.
- Apply Grad-CAM for model explainability.
- Build a RAG pipeline for disease-related information retrieval.
- Integrate an LLM to generate context-grounded explanations.

---

##  Dataset Description

**Dataset:** NIH ChestX-ray14

The dataset contains:

- 112,120 chest X-ray images.
- 14 thoracic disease labels.
- Multiple disease findings may be present in a single image.

###  14 Disease Labels

1. Atelectasis
2. Cardiomegaly
3. Effusion
4. Infiltration
5. Mass
6. Nodule
7. Pneumonia
8. Pneumothorax
9. Consolidation
10. Edema
11. Emphysema
12. Fibrosis
13. Pleural Thickening
14. Hernia

## Project Workflow

### Data Preparation and Preprocessing

- Loaded image metadata and disease labels.
- Prepared multi-label target variables.
- Performed patient-wise dataset splitting.
- Resized images to `224 × 224`.
- Converted images into tensors.
- Applied ImageNet normalization.

### Dataset Splitting

| Dataset | Number of Images |
|:---|---:|
| Training | 89,826 |
| Validation | 11,679 |
| Testing | 10,615 |
| **Total** | **112,120** |

### Model Development

####  Custom CNN
- Developed a CNN architecture from scratch.
- Used convolutional and pooling layers for feature extraction.
- Implemented a multi-label classification output layer.

####  ResNet-18
- Applied transfer learning using a pre-trained ResNet-18 model.
- Modified the final classification layer for 14 disease labels.
- Used sigmoid-based multi-label prediction.

####  VGG-19
- Implemented transfer learning using the VGG-19 architecture.
- Modified the final classification layer for 14 target labels.

### 4️ Model Training

- Framework: PyTorch
- Loss Function: `BCEWithLogitsLoss`
- Used positive class weights to address class imbalance.
- Trained models using training and validation datasets.

### 5️ Model Evaluation

The models were evaluated using mean AUROC and mean PR-AUC.

| Model | Mean AUROC | Mean PR-AUC |
|:---|---:|---:|
| Custom CNN | 0.7024 | 0.1142 |
| ResNet-18 | **0.8071** | **0.2082** |
| VGG-19 | 0.5001 | 0.0512 |

###  Best Performing Model: ResNet-18

ResNet-18 achieved the highest mean AUROC and mean PR-AUC among the three evaluated models.

### 6️ Explainable AI – Grad-CAM

**Gradient-weighted Class Activation Mapping (Grad-CAM)** was implemented to visualize image regions that contribute to model predictions.

It helps provide a visual understanding of which regions influenced the classification output.

### 7️ RAG-Based LLM Interpretation

A Retrieval-Augmented Generation pipeline was developed to provide disease-related explanations using retrieved medical knowledge.

**RAG Workflow:**

1. **Knowledge Base:** Prepared simplified descriptions for 14 disease findings.
2. **Text Embeddings:** Generated embeddings using Sentence Transformers.
3. **Vector Index:** Created a FAISS index.
4. **Information Retrieval:** Retrieved disease-specific information using disease-name lookup.
5. **LLM Integration:** Integrated Google Gemini to generate explanations based on retrieved information.

 The RAG and LLM components explain predicted findings. They do not independently verify or correct CNN predictions.

---

##  Technologies Used

| Category | Technologies |
|:---|:---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Computer Vision | Torchvision |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| CNN Architectures | Custom CNN, ResNet-18, VGG-19 |
| Explainable AI | Grad-CAM |
| Embeddings | Sentence Transformers |
| Vector Search | FAISS |
| LLM | Google Gemini |
| Development Environment | Google Colab |
| Visualization | Matplotlib |

---




