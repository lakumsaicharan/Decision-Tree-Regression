# 🌳 Decision Tree Regression

A machine learning implementation of Decision Tree Regression algorithm using Python and scikit-learn. This project demonstrates how decision trees can be used for regression tasks to predict continuous values based on input features.

## 📝 Description

Decision Tree Regression is a non-parametric supervised learning method that predicts the value of a target variable by learning simple decision rules inferred from data features. Unlike linear regression, decision trees can capture non-linear relationships and interactions between features.

## ✨ Key Features

- 🎯 Non-linear regression modeling
- 🌳 Tree-based prediction algorithm
- 📊 Visual representation of decision splits
- 🛠️ No feature scaling required
- 📈 Handles both numerical and categorical data
- 🔍 Easy to interpret and visualize
- ⚡ Fast training and prediction
- 💻 Implemented using scikit-learn

## 🛠️ Technologies Used

- **Python 3.x** - Programming language
- **scikit-learn** - Machine learning library
- **NumPy** - Numerical computing
- **pandas** - Data manipulation
- **Matplotlib** - Data visualization
- **Jupyter Notebook** - Interactive development

## 📁 Project Structure

```
Decision-Tree-Regression/
├── Decision Tree Regression    # Jupyter notebook with implementation
├── LICENSE                      # MIT License
└── README.md                    # Project documentation
```

## 🚀 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/lakumsaicharan/Decision-Tree-Regression.git
   cd Decision-Tree-Regression
   ```

2. **Install required dependencies:**
   ```bash
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

## 💻 Usage

1. Open the `Decision Tree Regression` notebook
2. Run the cells sequentially to:
   - Load and explore the dataset
   - Train the Decision Tree Regression model
   - Make predictions
   - Visualize the results

### Basic Implementation

```python
from sklearn.tree import DecisionTreeRegressor
import numpy as np

# Create and train the model
regressor = DecisionTreeRegressor(random_state=0)
regressor.fit(X_train, y_train)

# Make predictions
y_pred = regressor.predict(X_test)
```

## 🎯 How Decision Trees Work

### Algorithm Steps:

1. **Root Node:** Start with the entire dataset
2. **Split Selection:** Find the best feature and split point
3. **Tree Building:** Recursively split data into subsets
4. **Leaf Nodes:** Create terminal nodes with predictions
5. **Prediction:** Traverse tree based on feature values

### Split Criteria:

- **MSE (Mean Squared Error):** Default criterion
- **MAE (Mean Absolute Error):** Alternative criterion
- **Variance Reduction:** Measures quality of split

## 📊 Model Evaluation Metrics

```python
from sklearn.metrics import r2_score, mean_squared_error, mean_absolute_error

# R-squared score
r2 = r2_score(y_test, y_pred)

# Mean Squared Error
mse = mean_squared_error(y_test, y_pred)

# Mean Absolute Error  
mae = mean_absolute_error(y_test, y_pred)
```

## 🔧 Hyperparameters

### Important Parameters:

- **max_depth:** Maximum depth of the tree
- **min_samples_split:** Minimum samples required to split
- **min_samples_leaf:** Minimum samples required at leaf node
- **max_features:** Number of features to consider for split
- **random_state:** Controls randomness

```python
regressor = DecisionTreeRegressor(
    max_depth=5,
    min_samples_split=10,
    min_samples_leaf=5,
    random_state=42
)
```

## 📈 Advantages

✅ **Simple to understand and interpret**  
✅ **No data preprocessing required** (no scaling/normalization)  
✅ **Handles non-linear relationships**  
✅ **Can model complex interactions**  
✅ **Works with numerical and categorical data**  
✅ **Provides feature importance**  
✅ **Fast training and prediction**

## ⚠️ Limitations

❌ **Prone to overfitting** (especially with deep trees)  
❌ **High variance** (small changes in data cause big changes)  
❌ **Biased towards dominant classes**  
❌ **Not ideal for extrapolation**  
❌ **Unstable** (small data variations affect structure)

## 🔬 Overfitting Prevention

1. **Pruning:** Limit tree depth with `max_depth`
2. **Minimum samples:** Set `min_samples_split` and `min_samples_leaf`
3. **Cross-validation:** Use k-fold cross-validation
4. **Ensemble methods:** Consider Random Forest or Gradient Boosting

## 📚 Learning Objectives

This project demonstrates:

- ✅ Understanding Decision Tree Regression algorithm
- ✅ Training and evaluating tree-based models
- ✅ Hyperparameter tuning for optimal performance
- ✅ Visualizing decision tree structure
- ✅ Comparing with other regression algorithms
- ✅ Handling overfitting in tree models
- ✅ Feature importance analysis
- ✅ Model evaluation metrics

## 🔍 Visualization

### Tree Structure:
```python
from sklearn.tree import plot_tree
import matplotlib.pyplot as plt

plt.figure(figsize=(20,10))
plot_tree(regressor, filled=True, feature_names=features)
plt.show()
```

### Predictions vs Actual:
```python
plt.scatter(y_test, y_pred)
plt.xlabel('Actual Values')
plt.ylabel('Predicted Values')
plt.title('Decision Tree Regression: Predictions vs Actual')
plt.plot([y_test.min(), y_test.max()], [y_test.min(), y_test.max()], 'r--')
plt.show()
```

## 🎨 Common Use Cases

- 🏠 **Real Estate:** House price prediction
- 📊 **Finance:** Stock price forecasting
- 🌡️ **Weather:** Temperature prediction
- 🚗 **Automotive:** Fuel efficiency estimation
- 🏭 **Retail:** Sales forecasting
- ⚖️ **Healthcare:** Patient outcome prediction

## 🔄 Comparison with Other Algorithms

| Algorithm | Linearity | Interpretability | Overfitting Risk |
|-----------|-----------|------------------|------------------|
| Decision Tree | Non-linear | High | High |
| Linear Regression | Linear | High | Low |
| Polynomial Regression | Non-linear | Medium | Medium |
| Support Vector Regression | Non-linear | Low | Medium |
| Random Forest | Non-linear | Medium | Low |

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs or issues
- Suggest new features
- Submit pull requests
- Improve documentation
- Add more examples

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Lakum Sai Charan**
- GitHub: [@lakumsaicharan](https://github.com/lakumsaicharan)

## 🌟 Acknowledgments

- scikit-learn documentation and community
- Machine learning best practices
- #100DaysOfCode community
- Open-source ML resources

## 💡 Next Steps

- 🌲 Try **Random Forest Regression** for better performance
- 🚀 Implement **Gradient Boosting** algorithms
- 📊 Perform **feature engineering** for improved accuracy
- 🔍 Add **hyperparameter tuning** with GridSearchCV
- 📝 Create **ensemble models** combining multiple algorithms

---

*Part of my Machine Learning journey* 🚀
