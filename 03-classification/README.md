## Binary classification objective

For binary classification, the model predicts a probability $\hat{p}_i$ that observation $i$ belongs to the positive class. The binary cross-entropy loss is:

$$
\mathcal{L}(\theta) = -\frac{1}{n}\sum_{i=1}^{n}
\left[y_i\log(\hat{p}_i) + (1-y_i)\log(1-\hat{p}_i)\right]
$$

Here, $y_i \in \{0,1\}$ is the true label and $\hat{p}_i \in (0,1)$ is the predicted probability.
