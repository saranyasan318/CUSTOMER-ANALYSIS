📊 Customer Analysis Project
-----------------------------

📌 Project Overview
--------------------

This project focuses on Customer Analysis and Segmentation using customer demographic and spending behavior data.
The main objective is to analyze customer purchasing patterns and group similar customers using Machine Learning clustering techniques.

By studying factors such as Age, Annual Income, and Spending Score, the project helps businesses understand customer behavior and improve marketing strategies.

🎯 Objectives
----------------

Analyze customer demographic data
Understand customer spending behavior
Perform customer segmentation
Visualize customer patterns and trends
Apply clustering algorithms for grouping customers
Identify high-value customers

📂 Dataset Information
----------------------

The dataset contains:

200 rows
5 columns

Dataset Features

Column	Description
CustomerID	Unique customer identifier
Gender	Male / Female
Age	Customer age
Annual Income (k$)	Annual income in thousand dollars
Spending Score (1-100)	Customer spending score assigned by the mall

🛠 Technologies & Libraries Used
-------------------------------
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

📚 Libraries Imported
----------------------
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.preprocessing import LabelEncoder
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.cluster import KMeans

🔍 Project Workflow
-------------------

1️⃣ Data Loading

Imported customer dataset using Pandas.

2️⃣ Data Cleaning

Checked missing values
Removed duplicates
Verified dataset consistency

3️⃣ Data Preprocessing

Encoded categorical features
Applied feature scaling

4️⃣ Exploratory Data Analysis (EDA)

Analyzed customer demographics
Visualized income and spending distributions
Identified customer behavior patterns

5️⃣ Data Visualization

Created visualizations using:

Bar plots
Histograms
Scatter plots
Heatmaps

6️⃣ Dimensionality Reduction

Applied PCA (Principal Component Analysis) for feature reduction and visualization.

7️⃣ Clustering

Used clustering techniques to segment customers:

K-Means Clustering

8️⃣ Customer Segmentation

Grouped customers into different categories such as:

High Income & High Spending
High Income & Low Spending
Low Income & High Spending
Average Customers

📊 Key Insights
-----------------

Customers with high income do not always spend more.
Spending behavior varies significantly across age groups.
Customer segmentation helps businesses target the right audience effectively.

🚀 Future Improvements
-----------------------

Deploy the project using Streamlit or Flask
Add interactive dashboards
Use advanced clustering techniques
Integrate real-time customer data

📌 Conclusion
--------------

This project demonstrates how Machine Learning and Data Analysis techniques can be used to understand customer behavior and create meaningful customer segments. These insights can help businesses improve customer experience, marketing strategies, and overall sales performance.

👩‍💻 Author
Saranya Santhosh
