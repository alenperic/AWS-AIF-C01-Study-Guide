# AWS-AIF-C01-Study-Guide
Study guide for the AWS AI Practitioner AIF-C01 study guide.

## Introduction

This guide is designed to help you prepare for the **AWS Certified AI Practitioner (AIF-C01)** exam.  
It provides concise, practical explanations of key **AI and ML concepts**, **AWS AI services**, and **real-world applications** aligned with the exam blueprint.  
The goal is to help you build conceptual mastery — not just memorize facts.

---

## 🔤 Chapter 1: Core AI & ML Term Definitions

Below is a glossary of foundational concepts and mechanisms frequently referenced in both the exam and AWS documentation.

### 🤖 General AI Concepts

| Term | Definition |
|------|-------------|
| **Artificial Intelligence (AI)** | The simulation of human intelligence in machines, enabling reasoning, learning, and decision-making. |
| **Machine Learning (ML)** | A subset of AI that uses data to train algorithms to make predictions or decisions without explicit programming. |
| **Deep Learning (DL)** | A subset of ML that employs multi-layered neural networks to extract complex representations from data. |
| **Supervised Learning** | A learning method where models are trained using labeled data (input-output pairs). |
| **Unsupervised Learning** | A method where models find patterns or clusters in unlabeled data. |
| **Reinforcement Learning** | Training agents to make decisions via rewards and penalties based on actions in an environment. |

---

### 🧩 Model Optimization Concepts

| Term | Definition |
|------|-------------|
| **Knowledge Distillation** | A technique where a small “student” model learns from a larger, pretrained “teacher” model to reduce size and inference cost. |
| **Quantization** | Compressing model weights and activations to lower-precision (e.g., FP16, INT8) to accelerate inference with minimal accuracy loss. |
| **Pruning** | Removing redundant neurons or parameters to make a model more efficient. |
| **Regularization** | Techniques (like dropout or L2 penalty) used to prevent overfitting by penalizing complex models. |
| **Transfer Learning** | Reusing parts of a pre-trained model on new, similar tasks with limited data. |

---

### 🎯 Inference & Sampling Concepts

| Term | Definition |
|------|-------------|
| **Top-K Sampling** | During text generation, limits token selection to the top *K* most probable next tokens, adding controlled randomness. |
| **Top-P (Nucleus) Sampling** | Selects the smallest subset of tokens whose cumulative probability is *P*, for more natural and varied text. |
| **Beam Search** | A decoding algorithm that keeps the top *N* most likely sequences at each step to maximize output quality. |
| **Greedy Decoding** | Always chooses the most probable next token; fast but can lead to repetitive or low-quality text. |

---

### 🧠 Neural Network Components

| Term | Definition |
|------|-------------|
| **Neuron** | The basic computation unit in a neural network that applies weights and activation to inputs. |
| **Activation Function** | Defines how signals are transformed (e.g., ReLU, Sigmoid, Tanh). |
| **Embedding** | Numerical representation of categorical or text data into continuous vector space. |
| **Loss Function** | Measures how far the model’s prediction is from the expected output. |
| **Optimizer** | Algorithm that adjusts model parameters to minimize loss (e.g., SGD, Adam). |
| **Gradient Descent** | A process that iteratively updates parameters to find a minimum loss value. |

---

### ⚙️ Data Concepts

| Term | Definition |
|------|-------------|
| **Feature Engineering** | Creating or selecting the most useful variables for model training. |
| **Normalization** | Scaling input data to a consistent range (e.g., 0–1). |
| **Label** | The target output value in supervised learning. |
| **Inference** | The process of using a trained model to make predictions on unseen data. |

---

## 📘 Next Chapters (To Add)

1. **Chapter 3:** AWS AI/ML Services Overview (SageMaker, Rekognition, Comprehend, etc.)  
2. **Chapter 4:** Responsible AI and Bias Mitigation  
3. **Chapter 5:** Use Cases and Real-World Scenarios  
4. **Chapter 6:** Sample Exam Questions and Practice Scenarios  

---

*Author: Alen Peric*  
*Maintained as part of the AWS AI Certification Study Series.*
