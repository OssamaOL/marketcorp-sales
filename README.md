# MarketCorp Sales Pipeline

## What is this project

This project is a data science pipeline built on a retail sales dataset called MarketCorp. The goal is to predict how much a product will sell in a store based on information like its price, weight, and how visible it is on the shelf.

---

## Files in this project

- notebook.ipynb - the main notebook with all the code
- marketcorp_sales.csv - the training data (2000 rows)
- marketcorp_unseen_data.csv - new data used for the bonus predictions (500 rows)

---

## Libraries used

- pandas for working with the data
- numpy for calculations like mean and median
- matplotlib for the graphs
- scikit-learn for the machine learning part

---

## What each phase does

### Phase 1 - Loading the data

I imported the libraries and loaded the dataset. After checking it I found that the data had 2000 rows and 12 columns and that two columns had missing values. **Item Weight** had 300 missing and **Outlet Size** had 509 missing.

### Phase 2 - Cleaning the data

I fixed the three main problems in the dataset.

For **Item Weight** I replaced the missing values with the average weight of all products using np.where and np.isnan like the module showed us.

For **Outlet Size** I replaced the empty cells with the word Inconnu since it is a text column and you cannot use an average for text.

For **Item Visibility** some values were exactly 0.0 which is not possible in a real store so I replaced them with the median of all the other visibility values.

After all this there were no more missing values in the dataset.

### Phase 3 - Fixing the labels

The **Item Fat Content** column had 5 different labels but they all meant the same two things. I used the replace method with a dictionary to keep only Low Fat and Regular.

### Phase 4 - Visualizing the data

I made a dashboard with 3 graphs using matplotlib. The first one is a histogram showing how **Item Outlet Sales** are distributed. The second is a bar chart showing how many products are in each **Outlet Size**. The third is a scatter plot showing the relationship between **Item MRP** and **Item Outlet Sales**.

### Phase 5 - Machine learning

I encoded **Item Fat Content** to numbers because the model only works with numbers so Low Fat became 0 and Regular became 1.

I kept 4 features for the model which are **Item Weight**, **Item Visibility**, **Item MRP** and **Item Fat Content**. The target was **Item Outlet Sales**.

I split the data 80/20 for training and testing then trained a Linear Regression model and got these results:

- MAE: 677.90 euros
- RMSE: 922.68 euros

### Bonus

I applied the same cleaning steps to the unseen data and used the model to predict sales for 500 new products.

---

## How to run it

Open the notebook in Google Colab, upload both CSV files and run all the cells from top to bottom.
