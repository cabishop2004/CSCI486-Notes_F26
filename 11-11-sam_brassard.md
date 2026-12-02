# AI Class Notes

## Decision Trees

### Creating a Decision Tree

- Choose an attribute \(A\) that maximizes the information gain.
- Create a new decision tree with the root test \(A\).
- For each value \(V_k\) of attribute \(A\), create a branch.

### Importance of a Feature

- The importance of a feature is measured by its decrease in entropy (information gain).

**Entropy:**

$$
H(X) = \sum_k P(X=k)\log_2\left(\frac{1}{P(X=k)}\right)
$$

### Overfitting

- Overfitting occurs when we fit too closely to the training set.
- If we fit too well to the training data, we may perform poorly at test time.

**Ways to prevent overfitting:**
- Set a lower bound on feature importance before splitting.
- Set a maximum depth limit for the decision tree.

### Example: Predicting the Outcome of a D6

**Given features:**
- Fingers crossed
- Shake dice
- Blow on dice
- Wished hard
- Wake up feeling good
- How much money is riding on the result?

**Task:**
- Predict the outcome of rolling a six-sided die (D6).

## Regression

### Univariable Regression

- Uses one variable to make a prediction.

**Goal:**

Find the optimal weights:

$$
w^* = \arg\min_w \text{Loss}(h_w(x))
$$

Where:

$$
h_w(x) = w_1x + w_0
$$

- The loss measures the distance between the hypothesis's prediction and the actual data.

### Calculus

- Used to find optimal weights when the variables have a known form.
- L2 loss is squared, so its derivative is linear.

### Multivariable Regression

- Uses multiple variables to make predictions.
- Linear algebra is used.

### Nonlinear Data

- If the data is not linear, we can "lift" or transform the data.
- Example: Transforming \(x\) into polynomial features.

$$
x \rightarrow [1, x, x^2]
$$
