# CSCI 486 11/13 - Supervised Learning

## Recall: Supervised Learning

ex 

- decision trees - classification
  - *(Sketch: house value decision tree with root "sq ft < 300", if yes, house is worth 200k, if no, 800k. A step function graph is next to it.)*
- linear regression - continuous
- overfitting
  - doesn't generalize
  - fits to noise
  - complex
   
*(Sketch: Example of an overfit curve and a smoother best-fit curve)*

---

## Overfitting / Avoiding Overfitting

*(Sketch: a scatter plot with a linear orange line, a smooth green curve, and an overfit, noisy purple curve.)*

lift: 

$$
x \rightarrow [1, x, x^2] \rightarrow [1, x, x^2, x^3, \ldots, x^6]
$$

To avoid keeping track of noise, we can learn weights of low degrees and set other weights to zero.

$$
w_0 + w_1 x + w_2 x^2 + w_3 x^3 + w_4 x^4 + w_5 x^5 + \ldots
$$

- learn weights up until $w_4$
- set weights after $w_4$ to $0$

We want low weights and sparse weights.

**Regularization term: add complexity to the loss**

$$
\text{Cost}(h_w) = \text{Loss}(h_w) + \lambda \, \text{Complexity}(h_w)
$$

- Loss: Distance but with predictions and actual values
- Complexity: $L_q(w)$

*(Sketch: Vector from the origin to (1,1))* $L_2$ norm is $\sqrt{2}$

*(Sketch: vector along x axis to 3)* $L_2$ norm is $3$

*(Sketch: unit circle)* $\sqrt{x_1^2 + x_2^2}$

norm of $\begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ \vdots \\ x_n \end{bmatrix}$ $= \sqrt{x_1^2 + x_2^2 + x^3_2 + \cdots + x_n^2}$

*(Sketch: Diamond shape)*

$L_1$ norm $= \sum_i |x_i|$
