# Human Activity Classification Project Report

**Author:** Student  
**Date:** February 2026

## 1. Introduction
This project involved building a classification system for human physical activities (walking, sitting, standing, etc.) using sensor data from a smartphone. We used a dataset containing 561 pre-processed features extracted from raw accelerometer and gyroscope signals.

## 2. Exploratory Data Analysis
Since visualizing 561 dimensions is impossible, I first applied Principal Component Analysis (PCA) to reduce the data down to 2 dimensions. This helps us see if the different physical activities actually group together naturally.

![PCA Clusters](results/activity_clusters_pca.png)

**Observation:** Dynamic activities (like Walking or Walking Downstairs) form a clear, separate group on the right. Laying down is highly distinct on the far left. However, Sitting and Standing points are heavily overlapped in the center.

## 3. Model Performance
I tested multiple baseline classifiers to find the best approach for this dataset. Here are the main results based on test data:

- **Linear SVM:** 96.40% accuracy
- **Logistic Regression:** 96.06% accuracy
- **XGBoost:** 93.79% accuracy
- **Random Forest:** 92.50% accuracy

Linear SVM was the top performer. In a very high-dimensional space (561 features), the easiest way to separate data points is often a simple linear hyperplane. Complex tree algorithms like Random Forest struggled to outperform the linear models here without serious overfitting.

## 4. Error Analysis
Below is the Confusion Matrix for the Linear SVM. It shows exactly which activities the model is getting wrong.

![SVM Confusion Matrix](results/cm_svm_(linear).png)

The primary sources of error are:
- **Sitting vs. Standing:** Because these are both static positions, the phone's acceleration approaches zero for both. The model only has minor gravitational orientation differences to tell them apart, leading to confusion.
- **Walking vs. Walking Upstairs:** A slight overlap exists among the dynamic gaits due to very similar frequency domain signals.

## 5. Connection to Brain-Computer Interface (BCI) Context
The pipeline I built here maps perfectly to how we process neural signals in BCI:
- **Signals:** 3-axis accelerometer data here is just like multi-channel EEG data.
- **Segmentation:** The 2.5-second windows used to generate these dataset features is the same concept as taking 1-2 second "trials" or "epochs" in BCI.
- **Inference:** Just as I classified a walking gait here using FFT features, BCI pipelines classify cognitive intent (e.g. imagining moving a left hand) using frequency band power.

## 6. Conclusion
The model successfully classifies human activities with over 96% accuracy. Linear SVM works best out-of-the-box for high-dimensional, pre-processed temporal features. The limitations mostly involve confusing near-identical static poses.
