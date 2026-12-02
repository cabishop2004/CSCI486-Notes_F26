# CSCI 486 Notes — 11/16/26

> **Sources:** 11/16 handwritten class notes + the accompanying ~31-minute class recording.  
> The recording was machine-transcribed offline. Because the room audio is distant/noisy, unclear ASR wording was not treated as authoritative; the handwritten notes were used to resolve terminology and structure. Small explanatory additions are labeled **Clarification**.

# Machine Learning with Features

## Features

A **feature** is a measurable property of an example that a machine-learning model can use to make a prediction.

The class example used fruit classification with features such as:

- **weight**
- **bumpiness**

Conceptually:

```text
             weight
               ↑
      fruit •
            •
         •
   ----------------→ bumpiness
```

The goal is to use these properties to answer a classification question such as:

```text
Is this an orange or an apple?
```

The model is not reasoning from the word “orange” directly. It is using the chosen numerical or categorical features.

---

# Decision Trees

A **decision tree** classifies an example by asking a sequence of questions about features.

Class example:

```text
              Heavy?
             /      \
           yes       no
           /          \
       Bumpy?         Apple
       /   \
     yes    no
     /       \
  Orange    Apple
```

A new example follows branches according to its feature values until it reaches a leaf/prediction.

### Main idea

```text
features
   ↓
feature tests / splits
   ↓
branch
   ↓
predicted class
```

Decision trees are one way to turn input features into a classification rule.

---

# Polynomial Regression and Model Complexity

The notes also connect model choice to **polynomial regression**.

A polynomial model can use different degrees:

```text
degree 1 → straight line
degree 2 → quadratic
degree 3+ → increasingly flexible curve
```

The **degree** is a model choice that controls complexity.

A larger degree can fit more complicated patterns, but excessive flexibility can cause **overfitting**.

---

# Hyperparameters

A **hyperparameter** is a setting that controls the model or training process and is chosen outside the ordinary parameter-fitting step.

Examples relevant to class:

- polynomial degree
- decision-tree complexity settings
- other choices that affect model flexibility

### Parameters vs. hyperparameters

```text
parameter      = learned from training data
hyperparameter = chosen/tuned around training
```

The central problem from this lecture was:

> **How do we choose hyperparameters without fooling ourselves about how good the model is?**

---

# Training and Testing Data

A basic evaluation setup separates data into:

```text
dataset
  ├── training data
  └── test data
```

## Training set

Used to fit the model.

## Test set

Used to estimate how well the trained model performs on unseen data.

A test set is useful only if it remains independent of the decisions used to build the model.

---

# The Bad Approach: Repeatedly Tuning on the Test Set

The handwritten notes show a tempting process:

```text
1. Choose a train/test split
2. Train a model
3. Look at the test score
4. If bad, change something
5. Train/test again
6. Repeat until the score looks good
```

The notes explicitly mark this:

```text
don't do this!
"over-fitting" issue
```

Why?

Even though the model is not directly trained on the test examples, repeatedly changing hyperparameters based on the test score means the test set is influencing model selection.

Eventually, you can **overfit to the test set**.

### Key idea

The test set should answer:

> “How well does my final chosen method generalize?”

It should **not** repeatedly answer:

> “What should I change next?”

---

# Train / Validation / Test

To avoid tuning directly on the test set, divide the data into three roles:

```text
+-----------+------------+--------+
| Training  | Validation | Test   |
+-----------+------------+--------+
```

## Training data

Used to fit model parameters.

## Validation data

Used to compare candidate models and select hyperparameters.

## Test data

Held aside until the end and used for the final score.

### Short memory rule

```text
Train = learn
Validation = choose
Test = judge
```

---

# Hyperparameter Selection

Suppose we try two candidate hyperparameter settings.

```text
Training data → Model 1
                    ↓
Validation data → Score 1

Training data → Model 2
                    ↓
Validation data → Score 2
```

Compare the validation scores:

```text
Score 1
Score 2
   ↓
best hyperparameters
```

The test set is still untouched.

---

# Retraining the Final Model

Once the best hyperparameters have been chosen using validation data, the notes show combining the training and validation portions:

```text
Training + Validation
          ↓
      final model
```

Then evaluate that final model on the test set:

```text
Test → final model → final score
```

This lets the final model use more available data while still preserving an unseen test set for evaluation.

---

# A Problem with a Single Validation Split

The notes point out a tradeoff of train/validation/test:

- it addresses the overfitting issue
- but it leaves **less data for training**
- one particular validation split may also be unusually easy or difficult

This leads to the next method shown in the notes.

---

# Cross-Validation

The lecture notes divide the non-test portion into several pieces:

```text
P1 | P2 | P3 | P4 | Test
```

The test set remains completely separate.

For the other pieces, rotate which partition is used for validation.

Example:

```text
Round 1:
Validation = P1
Training   = P2 + P3 + P4

Round 2:
Validation = P2
Training   = P1 + P3 + P4

Round 3:
Validation = P3
Training   = P1 + P2 + P4

Round 4:
Validation = P4
Training   = P1 + P2 + P3
```

Each round produces a validation score.

The collection/average of those scores is used to compare hyperparameter settings.

---

# K-Fold Cross-Validation

**Clarification:** The rotation drawn in the notes is commonly called **k-fold cross-validation**.

For `k` folds:

1. Hold out one fold as validation.
2. Train on the other `k - 1` folds.
3. Record the validation score.
4. Rotate the held-out fold.
5. Repeat until every fold has served as validation.
6. Average the validation scores.

Conceptually:

```text
CV score = average of validation scores
```

Then choose the hyperparameters with the best cross-validation performance.

---

# Final Evaluation after Cross-Validation

After selecting the best hyperparameters:

```text
all non-test data
       ↓
train final model
       ↓
      Test
       ↓
  final score
```

The test set is used **once**, at the end.

That preserves its role as an unbiased estimate of generalization.

---

# Why Cross-Validation Helps

Cross-validation:

- uses limited training data more efficiently
- reduces dependence on one lucky/unlucky validation split
- produces a more stable estimate of hyperparameter performance
- avoids repeatedly consulting the test set

### Tradeoff

The model must be trained several times, so cross-validation costs more computation.

---

# Overfitting Connection

The major evaluation lesson of the lecture is:

> You can overfit not only by making a model too complicated, but also by repeatedly using evaluation results to make model-selection decisions.

Bad workflow:

```text
train → test → change model → test → change model → test ...
```

Better workflow:

```text
training → fit
validation / cross-validation → choose hyperparameters
test → final evaluation once
```

---

# Quick Definitions

**Feature:** measurable input property used by a model.

**Decision tree:** model that makes predictions by following feature-based splits.

**Hyperparameter:** model/training setting selected outside ordinary parameter fitting.

**Training set:** data used to fit model parameters.

**Validation set:** data used to compare models and choose hyperparameters.

**Test set:** held-out data used for final evaluation.

**Overfitting:** fitting too specifically to the data used to guide model decisions, causing poor generalization.

**Cross-validation:** repeatedly rotate which subset acts as validation while training on the others.

---

# Main Lecture Flow

```text
represent examples with FEATURES
        ↓
learn a model such as a DECISION TREE
        ↓
models have choices / HYPERPARAMETERS
        ↓
do not repeatedly tune using TEST data
        ↓
TRAIN / VALIDATION / TEST
        ↓
use VALIDATION to select hyperparameters
        ↓
use CROSS-VALIDATION for a more stable estimate
        ↓
retrain on all non-test data
        ↓
use TEST once for final score
```

# Core Takeaway

```text
Train = learn
Validation = choose
Test = judge
```

Repeatedly using the test set to guide choices destroys its usefulness as an unbiased final evaluation.
