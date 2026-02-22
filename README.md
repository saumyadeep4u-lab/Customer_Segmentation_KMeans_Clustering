# Customer_Segmentation_KMeans_Clustering
Applied data preprocessing, feature scaling, and K-Means clustering to group customers into meaningful segments for analysis and visualization.

This project performs customer segmentation using K-Means clustering with preprocessing, optimal cluster selection, and visualization to identify meaningful customer groups.

Customers can be grouped into 3 segments based on age and experience
✅ Proper preprocessing improves clustering quality
✅ Scaling is essential for distance-based algorithms
✅ Silhouette score helps validate cluster quality

Step-by-Step Workflow in the File

A) Import Libraries

Imported required libraries for:

Data manipulation

Scaling

Clustering

Evaluation metrics

Visualization

Purpose: Prepare environment for ML workflow.


B) Load Dataset


Loaded the customer dataset into a dataframe.

Purpose: Bring data into Python for analysis.


C) Feature Selection


Selected only:

Age

Work_Experience

Purpose:

Focus clustering on meaningful numerical features and simplify visualization.


D) Handle Missing Values


Used median imputation.

Purpose:

Median handles outliers better than mean

Required because models cannot handle null values


E) Feature Scaling


Applied StandardScaler using ColumnTransformer / Pipeline.

Purpose:

K-Means uses distance, so scaling prevents one feature from dominating.


F) Data Processing Pipeline


Created a preprocessing pipeline that:

Imputes missing values

Scales features

Purpose:

Clean, reusable, industry-standard workflow.


G) Finding Optimal Number of Clusters (K)


Ran a loop from K = 2 to 30 and calculated:

Inertia (Elbow Method)

Silhouette Score

Purpose:

Determine the best number of clusters scientifically.


H) Selecting Best K

Based on results, chose:

K = 3

Meaning:

Customers naturally form three groups.

I) Train Final K-Means Model


Trained the model again using the chosen K.

Purpose:

Build final segmentation model.


J) Assign Cluster Labels


Added cluster numbers to the dataframe.

Purpose:

Identify which customer belongs to which segment.


K) Visualization


Plotted:

Age vs Work Experience colored by cluster.

Purpose:

See cluster separation

Understand patterns visually


L) Cluster Analysis


Checked:

Cluster counts

Statistical summaries

Purpose:

Interpret what each segment represents.
