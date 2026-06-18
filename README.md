Customer Segmentation using K-Means Clustering and PCA

A machine learning project that segments customers into meaningful groups based on purchasing behavior using K-Means Clustering and Principal Component Analysis (PCA). The project helps businesses understand customer patterns, improve marketing strategies, and drive data-driven decision-making.


---

📌 Project Overview

Customer segmentation is a crucial task for businesses aiming to personalize marketing campaigns and improve customer retention. This project applies unsupervised machine learning techniques to identify distinct customer groups from retail purchasing data.

Using K-Means Clustering, customers are grouped according to similarities in their spending behavior, while PCA reduces dimensionality and provides intuitive visualizations of the resulting clusters.


---

🎯 Objectives

Segment customers based on purchasing behavior.

Identify hidden patterns in customer data.

Determine the optimal number of customer groups.

Visualize clusters using PCA.

Create actionable customer personas for business insights.



---

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-Learn

Jupyter Notebook



---

📊 Dataset

The project uses the Mall Customers Dataset (or a similar retail customer dataset).

Features

Customer ID

Gender

Age

Annual Income

Spending Score

Purchase Frequency

Product Categories Purchased



---

⚙️ Project Workflow

1. Data Collection

Load customer dataset.

Inspect data structure and quality.


2. Exploratory Data Analysis (EDA)

Analyze age distribution.

Examine income and spending patterns.

Generate correlation heatmaps.

Identify trends and relationships.


3. Data Preprocessing

Handle missing values.

Remove duplicates.

Encode categorical variables.

Standardize numerical features.


4. Dimensionality Reduction

Apply Principal Component Analysis (PCA).

Reduce data to two dimensions for visualization.


5. Finding Optimal Clusters

Use the Elbow Method.

Calculate Silhouette Scores.

Select the optimal value of K.


6. K-Means Clustering

Train clustering model.

Assign customers to clusters.


7. Visualization

Plot customer segments using PCA components.

Analyze cluster separation.


8. Customer Persona Development

Example personas:

Cluster	Persona

1	High-Value Customers
2	Budget Shoppers
3	Frequent Buyers
4	Occasional Customers
5	Premium Customers



---

📂 Project Structure

Customer-Segmentation/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebooks/
│   └── Customer_Segmentation.ipynb
│
├── images/
│   ├── elbow_method.png
│   ├── pca_clusters.png
│   └── heatmap.png
│
├── src/
│   └── customer_segmentation.py
│
├── requirements.txt
└── README.md


---

🚀 Installation

Clone the Repository

git clone https://github.com/your-username/customer-segmentation-kmeans-pca.git
cd customer-segmentation-kmeans-pca

Install Dependencies

pip install -r requirements.txt


---

▶️ Usage

Run the Python script:

python customer_segmentation.py

Or open the Jupyter Notebook:

jupyter notebook


---

📈 Expected Outputs

Elbow Method

Determines the optimal number of clusters by analyzing Within-Cluster Sum of Squares (WCSS).

Silhouette Score

Evaluates cluster quality and separation.

Example:

Silhouette Score: 0.55

PCA Cluster Visualization

Displays customer groups in a two-dimensional space.

Customer Personas

Provides business-friendly interpretations of each cluster.


---

📷 Sample Results

Correlation Heatmap

Analyze relationships between customer features.

Elbow Curve

Identify the best value of K.

PCA Scatter Plot

Visualize customer segments.

> Add screenshots of generated plots in the images/ folder and update this section before publishing.




---

💼 Business Applications

Personalized marketing campaigns

Customer retention strategies

Product recommendation systems

Loyalty program optimization

Revenue growth through targeted engagement



---

📌 Key Learnings

Data preprocessing for machine learning

Unsupervised learning with K-Means

Cluster evaluation using Silhouette Score

Dimensionality reduction using PCA

Data visualization and business interpretation



---

🔮 Future Improvements

Implement Hierarchical Clustering.

Compare with DBSCAN and Gaussian Mixture Models.

Deploy as an interactive dashboard using Streamlit.

Integrate real-time customer data.

Automate customer persona generation.



---

📚 References

Scikit-Learn Documentation

Pandas Documentation

PCA and K-Means Research Papers

Mall Customers Dataset



---

👨‍💻 Author

Vethika
