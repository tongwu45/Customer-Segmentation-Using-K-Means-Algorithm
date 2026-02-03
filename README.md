# Customer-Segmentation-Using-K-Means-Algorithm
# Introduction
## 1.1 Customer segmentation
In this tutorial, we’ll use k-means clustering algorithm. K-means clustering is one of the most commonly used unsupervised machine learning algorithms for partitioning a given data set into a set of k groups (i.e., k clusters) where k is pre-specified by us. It classifies objects into k clusters, such that objects within the same cluster are as similar as possible (i.e., high intra-class similarity), whereas objects from different clusters are as dissimilar as possible (i.e., low inter-class similarity). In k-means clustering, each cluster is represented by its center (i.e., centroid) which corresponds to the mean of points assigned to the cluster. In this R file, we adopt the Elbow Method and the Average Silhouette Method.

## 1.2 Price sensitivity analysis by customer segment
Once we group our customers into segments, we proceed by studying the price sensitivity (price elasticity) of each customer segment by estimating a linear regression model with the help of the clustering results. Results from this section can further assist marketers and managers in understanding customers and deciding the specific marketing strategies to use for each segment. Note: There are several other methods like the Gap Statistics method. These methods differ in terms of the criteria used to determine the optimal number of clusters. You may explore further via this link if you are intrigued: https://uc-r.github.io/kmeans_clustering#gap

# Objectives
To summarize, there are two key learning objectives:

  1. Apply k-means clustering algorithm to define clusters of customers
  2. Determine price sensitivity of each customer segment
Before we roll out our analyses, let us make sure that all your files are organzied and your R environment is set up.

# Preparation and Set Up
Plase follow the follwing steps: * Create a folder and set working directory to that folder on your device, * Download datasets needed for this tutorial onto your working directory, and * Load datasets for analysis later as we proceed The dataset of this tutorial is made available to you. The file is named kmeans and is stored in an xlsx format. To save this dataset and for convenience of analysis for this tutorial, let us create a folder in your computer and name the folder kmeans. And then let us download the two files to the folder (kmeans) that you just created. In order to load the datasets to R, we need to run only part of the following chunk of codes, depending on the operating system of your device. To avoid running the codes that are not applicable and receiving error messages, please add “#” before each line of non-applicable codes in the chunk below. For example, if you are using a Mac, you need to put “#” before code setwd(“H:/downloads/kmeans”).

```r
# Please run the following codes depending on the operating system on your laptop/PC. 

# if you are using iOS, and your *kmeans* folder is created under "Downloads" on your Mac: you will need to first set your working directory to *kmeans* folder:

setwd("~/Downloads/kmeans")

# if you are using Windows, and your *kmeans* folder is created in your H drive: you will need to first set your working directory to *kmeans* folder:

#setwd("H:/downloads/kmeans")

# load the datasets
data <- read_excel("Online_Retail.xlsx")
```
# 1. Data
We obtain a dataset containing details of 884 unique consumers purchasing through a UK-based luxurious online bakery over a 12-month period of time. The bakery has operated for more than one year, yet the manager has only recently realized the importance of collecting and analyzing customer data to further boost the revenues. Specifically, during the initial year of operation (Year 1), the backery was only rougly recording a very limited set of customer level data, including only the location, total revenues, total order cancellations, and the rough purchase time (i.e., weekday vs. weekend) of each customer. In the current year (Year 2, which is ongoing), the management of the backery are keeping much more detailed customer transaction-level data, including total number of orders placed (to date), total number of products bought (to date), and price of each product bought. The backery has decided to initiate several marketing programs to further boost the popularity and revenues of the store. In particular, inspired by the notion of data-enabled decision making and the concept of customer heterogeneity, the bakery is willing to explore more into the characteristics of its customers and to design more targeted marketing communication strategies. Further the managers are indecisive between price promotions (i.e., discounts) and other types of advertising strategies (e.g., online campaigns). Hence they are also eager to learn the price sensitivity of its customers.

# 2.1 Data Summaries and Visualisations
## 2.1.1 Variable Explanations
In the dataset, we have 9 variables. The table below summarizes their descriptions and the year during which each of them is collected.
<img width="1117" height="390" alt="截屏2026-02-03 下午12 06 39" src="https://github.com/user-attachments/assets/b678103c-119d-445b-8bc0-3e8a1aeba0b2" />


Note that “orders” and “sales” are different, with the former counting the number of trasactions, while the later quantity of products. For example, a customer may have placed 100 orders during the year, while some of these orders include multiple products (hence, quantity of products), some include only one product. The value of “sales” is at least equal to, and in most of the cases, much larger than the value of “orders”. Our data analytics will be organized in two stages. In stage one, the objective is to use customer level data collected from Year 1 to do segmentation. In stage two, the objective is to evaluate customer price sensitivity by segment using Year 2 information on average sales and average price of each customer, together with the segment information obtained from Stage one.

## 2.1.2 Data Preview
Here is a brief pre-view of the first few rows of our dataset:

<img width="1119" height="250" alt="截屏2026-02-03 下午12 07 15" src="https://github.com/user-attachments/assets/39d35212-875b-4613-b235-792d02337015" />

## 2.1.3 Data Visualisations
We can further visualize the dataset and understand variable distributions across properties by first plotting histograms for each variable and then examining the correlation between each pair of variables.

<img width="622" height="596" alt="截屏2026-02-03 下午12 07 37" src="https://github.com/user-attachments/assets/abc4a1f7-5ff9-4116-af13-faf68ab347c4" />


Plotting histograms of variables can help us get a better grasp of data distribution. For example, the distributions of all three variables are quite skewed, with the majority of customers spending 0-1000, placing 0-50 orders without cancellations a year.

# 3. Clustering Analysis (Stage One)
Informed by the correlation analysis, we will use customer location, total revenues, total order cancellations, and weekend purchase for clustering analysis.

```r 
# Create a dataset for clustering analysis--only relevant demographic and aggregate level transactional data are included

Clusterdata <- data[,c(3:6)]
```
To determine the optimal number of clusters in the data, we introduce two methods as follows:

## Two Methods for Clustering Analysis
When perform any k-means clustering algorithms, as a first step, we are supposed to standardize all variables to make their scale comparable. Luckily, the packages that we use in this tutorial will do this for us.

## 3.1 The Elbow Method
The basic idea behind k-means clustering is to define clusters such that the total intra-cluster variation (known as total within-cluster variation or total within-cluster sum of square) is minimized:

<img width="203" height="78" alt="截屏2026-02-03 下午12 08 39" src="https://github.com/user-attachments/assets/1b0f931d-b73f-4d5a-9066-2bac892c27b7" />

where 𝐶𝑘 is the 𝑘𝑡ℎ cluster and 𝑊(𝐶𝑘) is the within-cluster variation.

The total within-cluster sum of squares (WSS) measures the compactness of the clustering and we want it to be as small as possible.

  1. Compute clustering algorithm (e.g., k-means clustering) for different values of k. For instance, by varying k from 1 to 15 clusters.
  2. For each k, calculate the total within-cluster sum of squares (WSS).
  3. Plot the curve of WSS according to the number of clusters k.
  4. The location of a bend (knee) in the plot, meaning the point at which the marginal gain in adding another cluster to the dataset drops significantly is generally considered as an indicator of the optimal number of clusters.

## 3.2 Average Silhouette Method
The average silhouette approach determines the average distance between/inter clusters, or average silhouette width. The method computes the average silhouette for different numbers of clusters (i.e., different values of k). A high average silhouette width indicates a good clustering.

We can use the fviz_nbclust function in the cluster package to compute the average silhouette width. The following code computes this approach for 1-10 clusters (you may change the maximum number of clusters by changing the option k.max).

## 3.3 Optimal Number of Clusters
```r 
# The Elbow Method--determining the optimal number of clusters

tot.withinss <- vector("numeric", length = 10)
for (i in 1:10){
  kDet <- kmeans(Clusterdata, i)
  tot.withinss[i] <- kDet$tot.withinss
}

# Plot within-cluster sum of squares against number of clusters 

ggplot(as.data.frame(tot.withinss), aes(x = seq(1,10), y = tot.withinss)) + 
  geom_point(col = "#F8766D") +    
  geom_line(col = "#F8766D") + 
  theme(axis.title.x.bottom = element_blank()) +
  ylab("Within-Cluster Sum of Squares") +
  xlab("Number of Clusters") +
  ggtitle("Optimal Number of Clusters - Elbow Method")
```

<img width="711" height="489" alt="截屏2026-02-03 下午12 10 11" src="https://github.com/user-attachments/assets/9c555edf-8cfd-417b-a3e3-674b9217faf6" />

```r 
# Average Silhouette Method--determining the optimal number of clusters 

silhouette <- fviz_nbclust(Clusterdata, kmeans, method = "silhouette", k.max=10)

silhouette
```
<img width="706" height="497" alt="截屏2026-02-03 下午12 10 41" src="https://github.com/user-attachments/assets/00d5624f-41fe-404e-9d17-2233c931d20f" />


It seems that the Elbow method indicates an optimal k of 4, while the Average Silhouette Method informs us 2-3 should be optimal. In this tutorial, we take k=4 (i.e., the most detailed clustering scheme) for illustration and analysis. You are welcome to try k=2 and k=3 on your own and compare results.

```r 
# Generate 4 clusters 

CustomerClusters <- kmeans(Clusterdata, 4)

# Listing the size (number of customers) of each cluster, and the average level of clustering variables by cluster

CustomerClusters$size
```
```text
## [1] 125 731   9  19
```
```r 
CustomerClusters$centers
```
```text
##          UK total_revenue total_cancel total_weekend_percent
## 1 0.8000000     299.77280   0.40000000            0.08330476
## 2 0.8891929      42.06546   0.09302326            0.11780883
## 3 0.5555556    3695.04997   3.33333333            0.12955182
## 4 0.7894737    1361.71576   1.68421053            0.04494570
```
```r 
# The codes below accomplish the same task by using functions in the Average Silhouette Method

#cluster_silhouette <- kmeans(Clusterdata, centers = 4, nstart = 1)
#cluster_silhouette$centers
#cluster_silhouette$size
```
We can see that the sizes of the four segments are 9, 19, 125, and 731 for Cluster 1-4, respectively. To visualize clusters, we can pick two of the segmenting variables and plot customers along those dimensions. (Note: You may plot the clusters by other combinations of variables)

```r 
# Clustering plot

plot1 <- fviz_cluster(CustomerClusters, data = Clusterdata, choose.vars = c("total_cancel", "total_revenue"), geom=c("point"),  main = "Figure Cluster Plot 1")

plot1
```
<img width="692" height="493" alt="截屏2026-02-03 下午12 11 58" src="https://github.com/user-attachments/assets/2b8e184f-ab9d-4c37-9bf1-c069ef5ca36a" />


Judging from the plot above, we immediately notice that the 4 clusters are clearly distinct in terms of total revenues, with cluster 1 being the highest, followed by clusters 2, 3, and 4. Comparing the summary statistics (the mean level) of clustering variables per segment, we conclude that:
<img width="1047" height="211" alt="截屏2026-02-03 下午12 12 47" src="https://github.com/user-attachments/assets/fd9a39a3-3d3e-4508-b77c-67378201ddfa" />

## 4. Price Sensitivity per Customer Segment (Stage Two)
Now that we have obtained our customer segments, it is time to exploit them further. A very critical metric that all marketers and retailers would like to understand is customer price sensitivity. Customer price sensitivity is supposed to have a substantial impact on the specific marketing strategies, especially price discount and promotion campaigns designed for each customer segment.

Now we proceed with our analysis by the following steps:

  1. We add segment information (i.e., the cluster index we obtained from clustering analysis)
  2. We estimate a linear model with average sales per customer on the left-hand side and average price level per customer, cluster index per customer, and the interaction term of the two at the right-hand side.
  3. We log-transform sales and price variables so that the coefficient of logged price is the elasticity.
     
# 4.1 Numeric Analysis: Multiple Linear Regression
## 4.1.1 Model Estimation
As introduced at the beginning of this tutorial, to analyze customer price sensitivity, we estimate a linear regression model of average sales per customer on (1) average price and (2) cluster index per customer. Further, to evaluate the difference in price sensitivity across clusters, we add an interaction term between price and cluster variables price * cluster).

```r 
# Adding cluster index to the data and making them categorical

data$cluster<-CustomerClusters$cluster  
data$cluster <- to_factor(data$cluster)

# Log-transform sales and price variables to reduce skewness and making it convenient to evaluate elasticity

data$log_average_sales = log(data$average_sales+1)
data$log_average_price = log(data$average_price+1)

# Estimate a linear model and summarize results

mlr <- lm(log_average_sales~ cluster*log_average_price, data=data)

summary(mlr)
```
```text
## 
## Call:
## lm(formula = log_average_sales ~ cluster * log_average_price, 
##     data = data)
## 
## Residuals:
##      Min       1Q   Median       3Q      Max 
## -2.02637 -0.37531  0.03015  0.30189  1.53208 
## 
## Coefficients:
##                            Estimate Std. Error t value Pr(>|t|)    
## (Intercept)                  9.8511     0.7545  13.056   <2e-16 ***
## cluster2                    -0.3543     3.6712  -0.097   0.9231    
## cluster3                    17.6568     9.3645   1.885   0.0597 .  
## cluster4                     7.9405     5.7053   1.392   0.1643    
## log_average_price           -2.9589     0.2961  -9.994   <2e-16 ***
## cluster2:log_average_price  -0.2568     1.4028  -0.183   0.8548    
## cluster3:log_average_price  -6.7498     3.7314  -1.809   0.0708 .  
## cluster4:log_average_price  -3.0174     2.2803  -1.323   0.1861    
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 0.3884 on 876 degrees of freedom
## Multiple R-squared:  0.6647, Adjusted R-squared:  0.662 
## F-statistic: 248.1 on 7 and 876 DF,  p-value: < 2.2e-16
```
## 4.1.2 Model Results
Focusing on the price variable and the three interaction terms (i.e., the last four rows of the regression result table), we are informed that:

  1. a 1% increase in average price leads to a 9.97% decrease in average sales for Cluster 1 customers (i.e., the base case).
  2. a 1% increase in average price leads to a 6.02% (i.e., -9.97% + 3.95%) decrease in average sales for Cluster 2 customers.
  3. a 1% increase in average price leads to a 2.99% (i.e., -9.97% + 6.98%) decrease in average sales for Cluster 3 customers.
  4. a 1% increase in average price leads to a 3.25% (i.e., -9.97% + 6.72%) decrease in average sales for Cluster 4 customers.
To conclude, customers in Cluster 1 are the most price-sensitive, followed by Cluster 2, 4, and finally 3. The above results indicate that while Cluster 1 customers spend the largest amount of money on purchasing, they may easily switch away if the price gets increased. In contrast, Cluster 3 and 4, though less profitable, are less price-sensitive and may become regular (yet infrequent) buyers.

We can plot the interaction effects (i.e., price sensitivity by cluster) as follows:

```r 
plot_model(mlr, type = "pred", terms = c("log_average_price", "cluster"))
```
<img width="761" height="541" alt="截屏2026-02-03 下午12 14 47" src="https://github.com/user-attachments/assets/f6f61da6-dff1-46e1-877f-1a489ee9053e" />


The slope of each line reflects the level of price elasticity for each segment; the steeper the line, the more sensitive the customers are. Consistent with our regression results, we can see that the line representing Cluster 1 is the steepest, while Cluster 3 the flattest.

## 4.2 Marketing Implications
How do these results guide the marketing strategies of the bakery? (1) Judging from the results of the clustering analysis, one might conclude that we should further boost the profitability of Cluster 1 by increasing the price level since customers seem to purchase in high volume with high expenditures. However, our numeric analysis warns us that this handful of customers actually are quite price-sensitive and that we might deter them away by raising the price, ending up losing the most profitable yet the smallest group of customers. On the other hand, price discounts are likely to be very effective on these customers. (2) Cluster 4 is likely the mass of everyday buyers who are not as price-sensitive as Cluster 1 (who might be business buyers). Hence instead of offering discounts, we might consider launching more advertising campaigns to induce more impulse purchases and even enlarge the customer base.

# 5. Feature Importance 
With the recent development in machine learning, one can now better make sense of your results, despite most of the machine learning methods being blackboxes. Having got our 4 clusters, do you know which of the segmentation criteria is comparatively more important? one way to answer the question above is to evaluate the mean missclassification rate over all iterations is interpreted as variable importance. For each feature in the data, you answers the following question: Using the current clustering results as a baseline (i.e., assuming that the clustering results are the ultimate truth), what is the missclassification rate if this given feature is permuted? Missclassification rate, or classification error, refers to the fraction (%) of predictions that were incorrect, i.e., wrong predictions/total number of predictions. If the average missclassification rate is high for a particular feature, it means that that feature is important to our clustering algorithm. Without it, we will have a high error rate.

```r 
# Use FeatureImpCluster function to evaluate the importance of each feature that we used as clustering criteria in this exercise.

# Re-do k-means clustering using another function called "kcca", just to comply with the FeatureImpCluster package (i.e., it only recognizes clustering results generated using kcca function).
results <- kcca(Clusterdata,k=4)
# Evaluate feature importance
Clusterdata <-data.table(Clusterdata)
feature_importance <- FeatureImpCluster(results,Clusterdata)

# Plot feature importance out
plot(feature_importance)
```
<img width="978" height="550" alt="截屏2026-02-03 下午12 15 47" src="https://github.com/user-attachments/assets/ee31237a-90ed-4a9f-b094-7af3657ffad8" />

 From the plot above, we can see that total_revenue is way more important than the other three (in fact, the cluster importance of the other three criteria are is almost negligible). Although this might be relevant to the number of iterations, still, to improve our cluster performance, we could consider collecting more data and use them as new segmenting criteria. You might want to try to evaluate feature importance using other datasets in your future tasks.

Well done! 


