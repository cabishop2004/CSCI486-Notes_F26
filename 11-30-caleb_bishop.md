# CSCI 486 Notes — 11/30/26

> **Source note:** These notes combine the handwritten 11/30 class notes with the class audio.  
> The room recording is distant/noisy, so unclear audio was **not** treated as reliable wording.  
> Small explanatory additions are marked as **Clarification**.

# Language Models: Representing and Generating Text

## 1. From Words to Numbers

Computers and neural networks cannot directly operate on words as meaning.  
Text has to be converted into numerical representations first.

The overall progression discussed in class was:

```text
words
  ↓
tokens
  ↓
numbers / vectors
  ↓
sentence representation
  ↓
predict the next token
```

A useful way to think about this is that language models must solve two related problems:

1. **How do we represent language numerically?**
2. **How do we use those representations to generate more language?**

---

## 2. Hard / One-Hot Representations

One basic way to represent words is with a **one-hot vector**.

Example vocabulary:

```text
cat
dog
mouse
car
```

Possible one-hot representations:

```text
cat   = [1, 0, 0, 0]
dog   = [0, 1, 0, 0]
mouse = [0, 0, 1, 0]
car   = [0, 0, 0, 1]
```

Only one position is `1`; every other position is `0`.

### Advantage

- Gives every word/token a unique numerical identity.

### Problem

A one-hot representation does **not** capture meaning.

For example:

```text
cat ↔ dog
cat ↔ car
```

are equally different mathematically, even though `cat` and `dog` are much more related in meaning.

---

## 3. Tokenization

**Tokenization** is the process of splitting text into units called **tokens**.

Example:

```text
"My cat ate a mouse."
```

might become something like:

```text
["My", "cat", "ate", "a", "mouse", "."]
```

A token does not always have to be a complete word. Depending on the tokenizer, it can also be:

- part of a word
- punctuation
- a common word
- another frequently occurring text unit

After tokenization, each token can be assigned a number/token ID.

### Key idea

```text
text → tokens → token IDs
```

This gets words into a form the model can process, but token IDs alone still do not encode useful semantic relationships.

---

## 4. Word Embeddings

Instead of representing a token only by a hard ID or one-hot vector, models can learn a **word embedding**.

An embedding is a vector of learned numerical values.

Conceptually:

```text
cat   → [ 0.21, -0.17,  0.63, ...]
dog   → [ 0.25, -0.14,  0.59, ...]
car   → [-0.48,  0.32, -0.11, ...]
```

The exact numbers themselves are not directly meaningful to us.  
What matters is the relationships between the vectors.

---

## 5. Semantic Space

Embeddings place words/tokens into a learned **semantic space**.

Tokens used in similar ways or with related meanings can end up closer together in that space.

Conceptually:

```text
cat  ≈ dog
mouse ≈ animal
car  ≈ vehicle
```

while unrelated concepts may be farther apart.

### Why this is useful

The model no longer just knows:

> “This is token #482.”

It can learn relationships such as:

- similarity
- categories
- associations
- common contexts

### Clarification

Similarity is not stored as a human-written definition.  
It emerges from patterns in the model's training data.

---

# 6. Sentences Need More Than Individual Word Meaning

The class notes compared sentence examples such as:

```text
My cat ate a mouse.
```

and:

```text
A mouse ate my cat.
```

The sentences contain many of the same words, but they do **not** mean the same thing.

This shows that:

> Representing the individual words is not enough.

The model must also account for:

- word order
- relationships between words
- sentence context

Another example from the notes:

```text
My cat ate a mouse.
```

versus:

```text
I drove my car to work.
```

The tokens themselves contribute meaning, but their role inside a full sentence matters too.

---

## 7. Order Matters

Changing token order can completely change meaning.

```text
My cat ate a mouse.
```

is very different from:

```text
A mouse ate my cat.
```

Therefore a model needs a way to represent not only **which tokens exist**, but also how they relate within the sequence.

This is one reason modern language models use mechanisms such as **attention**.

---

# 8. Attention

The handwritten notes specifically connect **order** with **attention**.

Attention allows a model to use information from other tokens in the sequence when constructing the representation of a token.

In simple terms:

> A word's meaning in the model can depend on the other words around it.

Example:

```text
My cat ate a mouse.
```

versus:

```text
My cat likes to sit on my mouse.
```

The word `mouse` appears in both sentences, but its likely meaning changes because of context.

- In the first sentence, `mouse` is probably an animal.
- In the second sentence, `mouse` could plausibly be a computer mouse.

### Important point from class

**Context can affect the meaning/representation of an individual word.**

---

## 9. Contextual Representations

A simple embedding gives a token a learned numerical representation.

Modern language models go further: the effective representation of a token is influenced by the surrounding tokens.

So:

```text
mouse
```

does not necessarily have one fixed meaning in every sentence.

The model uses context to produce a representation appropriate to how that token is being used.

### Clarification

This is a major difference between simple static word embeddings and contextual language models such as transformer-based models.

---

# 10. Model Size

The notes contrasted relatively large language models with models such as BERT.

The important class idea is that modern language models may contain extremely large numbers of learned parameters.

More parameters can allow a model to represent more complicated relationships, but size alone does not guarantee intelligence or correctness.

### Clarification

A **parameter** is a learned numerical value adjusted during training.

---

# 11. So Far: Words to Numbers, Sentences to Numbers

At this stage, the model can transform:

```text
individual words/tokens → numerical vectors
```

and then use context to create representations for:

```text
sentences / sequences → contextual numerical information
```

The next question from class was:

> **How do we generate text?**

---

# 12. Text Generation as Next-Token Prediction

Example from the handwritten notes:

```text
The king sits on the _____
```

Possible continuations:

```text
throne
chair
...
```

A language model treats generation as a prediction problem.

Given the previous context, the model produces scores/probabilities for possible next tokens.

Conceptually:

```text
"The king sits on the"
          ↓
possible next tokens
          ↓
throne   → high probability
chair    → possible
banana   → very low probability
```

The handwritten notes describe this as a kind of:

> **target classification**

The model is effectively choosing among a very large set of possible token targets.

---

# 13. How Does the Model Know Which Token Is Most Likely?

The notes ask:

> **How do we know the most likely one? Math.**

The model converts its internal output into a probability-like distribution over possible next tokens.

It can then:

- choose the **most likely token**, or
- choose **one of the most likely tokens**

This is why generated text does not always have to be identical every time.

### Clarification: Softmax

A common final step is a **softmax** function, which turns model scores into a probability distribution.

Conceptually:

```text
token scores
    ↓
softmax
    ↓
probabilities
```

Example:

```text
throne = 0.62
chair  = 0.21
floor  = 0.08
...
```

The exact probabilities depend on the model and context.

---

# 14. Choosing the Next Token

Two simple strategies are:

### Greedy choice

Pick the single most likely token.

```text
next token = argmax P(token | context)
```

### Sampling

Randomly choose from the probability distribution, so high-probability tokens are more likely but not guaranteed.

This corresponds closely to the handwritten note:

> “pick the most likely token or one of the most likely”

---

# 15. Generation Is Repeated Prediction

Once the model selects a next token, that token becomes part of the context.

Example:

```text
The king sits on the
        ↓
      throne
```

Now the context is:

```text
The king sits on the throne
```

The model predicts again:

```text
The king sits on the throne _____
```

This repeats token by token.

```text
context
  ↓
predict next-token distribution
  ↓
choose/sample a token
  ↓
append token to context
  ↓
repeat
```

---

# 16. Where Training Data Comes In

The handwritten notes connect next-token generation with **training data**.

During training, a model is repeatedly shown text and learns to predict tokens from their surrounding context.

Simple conceptual example:

```text
Input:
"The king sits on the"

Target:
"throne"
```

If the model predicts poorly, its learned parameters are adjusted.

Across many examples, it learns patterns involving:

- word usage
- syntax
- common phrases
- semantic relationships
- context
- which tokens tend to follow other tokens

---

# 17. Main Pipeline

```text
Raw text
   ↓
Tokenization
   ↓
Token IDs
   ↓
Embeddings
   ↓
Semantic / contextual representation
   ↓
Attention
   ↓
Next-token scores
   ↓
Probability distribution
   ↓
Choose or sample token
   ↓
Append token
   ↓
Repeat
```

---

# Key Definitions

### Token
A unit of text processed by a language model.

### Tokenization
Breaking text into tokens.

### One-Hot Encoding
A vector containing one `1` and otherwise `0`s, used to uniquely identify an item.

### Embedding
A learned dense numerical vector representing a token.

### Semantic Space
A vector space in which learned representations can encode relationships between meanings.

### Attention
A mechanism that allows a model to use relationships between tokens when building contextual representations.

### Context
The surrounding tokens/information used to interpret a token or predict what comes next.

### Next-Token Prediction
Predicting a probability distribution over the possible next tokens given the current context.

---

# Quick Review

```text
Why isn't one-hot encoding enough?
→ It identifies words but does not encode semantic similarity.

What does tokenization do?
→ Breaks text into tokens the model can represent numerically.

What are embeddings?
→ Learned vectors that represent tokens in semantic space.

Why does order matter?
→ The same words in a different order can have completely different meanings.

Why is attention useful?
→ It lets token representations depend on relevant surrounding tokens.

Can one word have different meanings?
→ Yes; context changes how the model represents/interprets it.

How does an LLM generate text?
→ Predict a next-token distribution, choose/sample a token, append it, repeat.

How does it know likely next tokens?
→ Patterns learned from training data plus mathematical scoring/probabilities.
```

---

# Class Takeaway

The main progression of the 11/30 lecture was:

```text
words are discrete symbols
        ↓
convert them to tokens/numbers
        ↓
learn useful vector representations
        ↓
use context + attention to capture meaning
        ↓
predict probabilities for the next token
        ↓
repeat prediction to generate text
```
