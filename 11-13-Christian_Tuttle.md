# Scribe Notes 3

## Hidden Markov Models

- Use sampling to make inference in Hidden Markov Models faster.
- Example: Storm → River.
- Task: Filtering, P(Sₜ | r₁:ₜ).

## Particle Filtering

- Recall likelihood weighting.
- Particle filtering uses samples (particles) to estimate a probability distribution.

Steps:

- Step 0: Create n particles sampled from the initial distribution.
- Step 1: Propagate each particle forward in time using the transition model, P(Xₜ₊₁ | Xₜ).
- Step 2: Weight particles according to the evidence, P(eₜ₊₁ | Xₜ₊₁).
- Step 3: Resample n unweighted particles from the current estimated distribution.

Example:

- Initial particles: S, S, ¬S
- Propagated particles: ¬S, S, ¬S
- Resampled particles: S, S, S
- The evidence gives the storm particle a greater weight, making it more likely to be selected during resampling.

## Exact Inference

- Sum over uninvolved variables.
- Exact inference becomes computationally expensive as the number of variables increases.

Example 1:

- 10 variables with 4 possible values each.
- P(A | B=b, C=c)
- 4^7 terms, approximately 16,000.

Example 2:

- 100 variables with 10 possible values each.
- P(A | B=b, C=c)
- 10^97 terms, an extremely large number.

## Particle Filtering vs. Exact Inference

- Consider 1,000 particles and 10 time steps.
- Step 0: Initialization.
- Step 1: Propagation.
- Step 2: Weighting.
- Step 3: Resampling.
- Particle filtering provides an approximate solution instead of calculating every possible combination of variables.

## Next Topic

- Learning from data.
