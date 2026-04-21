# Assignment 13

![Hierarchical clustering banner](https://media.giphy.com/media/xT9IgzoKnwFNmISR8I/giphy.gif)


## What is implemented

This notebook performs customer segmentation with hierarchical clustering on the mall customers dataset. It preprocesses the data, scales the features, builds a dendrogram, applies agglomerative clustering, and visualizes the resulting customer groups for interpretation.

## How to run in Google Colab

1. Open the `.ipynb` file in Google Colab by uploading it or using the notebook's Colab badge.
2. Upload `Mall_Customers (1).csv` to the Colab session if the file is not already available.
3. Run the cells from top to bottom.
4. Inspect the dendrogram and cluster scatter plots.
5. Save the notebook when the segmentation analysis is complete.

## Implementation notes

- The notebook focuses on hierarchical clustering rather than supervised learning.
- Scaling is used so the income and spending features are comparable.
- The dendrogram helps choose how the hierarchy should be split.
- The resulting clusters are described as customer segments for marketing use.
