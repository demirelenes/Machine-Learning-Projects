# House Price Prediction

Use linear regression to predict median house values for California census block groups. Start with median income, then fit all eight features and evaluate the model on a held-out 40% split.

The first run of [fetch_california_housing](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html) requires internet access. Scikit-learn caches the dataset for later runs. The target is measured in units of 100,000 US dollars.
