# 🚗 Driving Decision Strategy (DDS) Using Machine Learning

## 📌 Overview
This project implements a **Driving Decision Strategy (DDS)** system for autonomous vehicles using machine learning techniques. It analyzes historical driving trajectory data to predict driving decisions such as **lane change, speed control, and steering angle**.

The application features a **Tkinter-based GUI**, enabling users to upload datasets, train models, evaluate performance, and visualize results interactively.

---

## 🎯 Objectives
- Build a machine learning model for autonomous driving decision-making.
- Compare multiple algorithms based on performance metrics.
- Improve prediction accuracy using genetic algorithm-based feature selection.
- Provide an easy-to-use graphical interface.

---

## 🧠 Algorithms Used
- Random Forest Classifier
- Multilayer Perceptron (MLP)
- DDS with Genetic Algorithm (GeneticSelectionCV)

---

## ⚙️ Features
- 📂 Upload CSV dataset
- 🔄 Data preprocessing and label encoding
- ✂️ Train-test split
- 🤖 Model training with multiple algorithms
- 📊 Performance evaluation:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
- 📈 Accuracy comparison graph
- 🔍 Predict driving decision strategies
- 🖥️ Interactive GUI using Tkinter

---

## 📊 Output Classes
The model predicts:
- Lane Change
- Speed Control
- Steering Angle

---

## 🗂️ Dataset Format
The dataset must include:
- Input features related to driving trajectory
- Target column: `labels`

The following columns are removed during preprocessing:
- `trajectory_id`
- `start_time`
- `end_time`

---


