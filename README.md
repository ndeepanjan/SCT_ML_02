# 🛍️ Customer Segmentation Using K-Means Clustering

## 📌 Project Overview

This project applies the K-Means Clustering algorithm to segment customers of a retail store into distinct groups based on their annual income and spending behavior.

Customer segmentation helps businesses understand different customer categories and develop targeted marketing strategies to improve customer satisfaction and sales performance.

---

## 🎯 Problem Statement

Create a K-Means Clustering algorithm to group customers of a retail store based on their purchasing behavior and identify meaningful customer segments.

---

## 📊 Dataset Information

Dataset: Mall Customers Dataset

* Total Records: 200
* Total Features: 5

### Features

| Feature                | Description                      |
| ---------------------- | -------------------------------- |
| CustomerID             | Unique Customer Identifier       |
| Gender                 | Customer Gender                  |
| Age                    | Customer Age                     |
| Annual Income (k$)     | Customer Annual Income           |
| Spending Score (1-100) | Customer Spending Behavior Score |

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Google Colab
* GitHub

---

## ⚙️ Project Workflow

1. Data Loading and Inspection
2. Dataset Overview
3. Missing Value Analysis
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Elbow Method
7. K-Means Clustering
8. Customer Segmentation Visualization
9. Cluster Assignment
10. Customer Segment Prediction

---

## 📈 Exploratory Data Analysis

The dataset was analyzed using:

* Gender Distribution
* Age Distribution
* Annual Income Distribution
* Spending Score Distribution
* Annual Income vs Spending Score Analysis

These visualizations helped identify patterns and customer behavior before applying clustering.

---

## 🤖 Machine Learning Model

### Algorithm Used

**K-Means Clustering**

K-Means is an unsupervised machine learning algorithm that groups similar data points into clusters based on feature similarity.

In this project, customers were segmented using:

* Annual Income (k$)
* Spending Score (1-100)

---

## 🧠 How the Model Works

The K-Means algorithm groups customers based on similarities in their annual income and spending behavior.

First, the optimal number of clusters is determined using the Elbow Method. The algorithm then assigns each customer to the nearest cluster centroid and continuously updates the centroids until stable customer groups are formed.

As a result, customers with similar purchasing behavior are placed in the same segment.

---

## 📊 Results

Using the Elbow Method, the optimal number of clusters was determined to be:

**K = 5**

The algorithm successfully segmented customers into five distinct groups.

### Customer Segments

* High Income, High Spending Customers
* High Income, Low Spending Customers
* Low Income, High Spending Customers
* Low Income, Low Spending Customers
* Average Income, Average Spending Customers

---

## 🔮 Sample Prediction

### Input

* Annual Income: 85k
* Spending Score: 78

### Output

Customer belongs to a specific cluster based on spending behavior and income characteristics.

---

## 📚 Skills Demonstrated

* Data Analysis
* Data Visualization
* Customer Segmentation
* K-Means Clustering
* Unsupervised Machine Learning
* Feature Selection
* Business Insights Generation
* Python Programming

---

## 👨‍💻 Author

**NALANGULA DEEPANJAN**
