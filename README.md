🚗 Driving Decision Strategy (DDS) Using Machine Learning
📌 Overview

This project implements a Driving Decision Strategy (DDS) system for autonomous vehicles using machine learning techniques. It analyzes historical driving trajectory data to predict driving decisions such as lane change, speed control, and steering angle.

The system provides a user-friendly GUI built with Tkinter, allowing users to upload datasets, train models, evaluate performance, and visualize results.

🎯 Objectives
Develop a machine learning-based decision support system for autonomous driving.
Compare multiple algorithms for prediction accuracy.
Optimize feature selection using a genetic algorithm.
Provide an interactive interface for easy experimentation and analysis.
🧠 Algorithms Used
Random Forest Classifier
Multilayer Perceptron (MLP)
DDS with Genetic Algorithm (Feature Selection using GeneticSelectionCV)
⚙️ Features
📂 Upload driving trajectory dataset (CSV format)
🔄 Automatic data preprocessing and label encoding
✂️ Train-test data splitting
🤖 Model training using multiple algorithms
📊 Performance evaluation using:
Accuracy
Precision
Recall
F1-Score
📈 Graphical comparison of model accuracies
🔍 Predict driving decision strategy for new data
🖥️ Interactive GUI using Tkinter
📊 Output Classes

The system predicts the following driving strategies:

Lane Change
Speed Control
Steering Angle
🗂️ Dataset Requirements

The input dataset should include:

Driving trajectory features
A target column labeled labels
Columns removed during preprocessing:
trajectory_id
start_time
end_time
🚀 How It Works
Upload the dataset.
Generate training and testing data.
Train models using selected algorithms.
Compare model performance.
Use the best model to predict driving strategies.
📈 Visualization

The project includes a bar graph comparing:

Random Forest Accuracy
MLP Accuracy
DDS (Genetic Algorithm) Accuracy
🛠️ Technologies Used
Python
Tkinter (GUI)
Pandas & NumPy (Data Processing)
Scikit-learn (Machine Learning)
Matplotlib (Visualization)
GeneticSelectionCV (Feature Selection)
💡 Future Enhancements
Integration with real-time driving data
Deep learning models (LSTM, CNN)
Improved UI/UX design
Model deployment as a web application
📌 Conclusion

This project demonstrates how machine learning can be applied to autonomous driving systems for intelligent decision-making. It highlights the effectiveness of feature selection using genetic algorithms in improving model performance.
