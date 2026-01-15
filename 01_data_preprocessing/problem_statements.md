# 0. Problem Framing and Target Definition
## Dataset: Telco Customer Churn
## Task:
1. Write a prediction contract
2. Identify:
    - the prediction moment
    - the target window
3. List:
    - 2 identifiers
    - 2 legal features
    - 2 illegal or suspicious features
4. Create a small data dictionary table.

## Keywords:
1. Prediction moment
2. Identifiers
3. Illegal features
4. Prediction contract (single line statement)
5. Data dictionary

# 1. The Dataset & the Data Dictionary
## Task:
1. Identify:
    - 1 proxy
    - 1 leaky or suspicious column

## Keywords:
1. Target
2. Feature
3. Identifier
4. Proxy (tightly engtangled with target)
5. Leak (directly encode the target, drop it)

"Any feature that aggregates over time must be re-derived explicitly with respect to the prediction moment never trusted as is."
E.g. Totals, Averages, Counts, "Lifetime metrics", Rolling statistics

# 2. Data Exploration (EDA)
Identify ways the data can break your modeling assumptions, training procedures.
1. Coverage: What data do i actually have?
2. Cardinality: How many unique values exists and why?
3. Distribution shape: What assumptions are violated?
4. Dominance: What values dominate the loss?
5. Conditional weirdness: Does behavior change under conditioning?
6. Process artifacts: What smell like a logging or business-process artifact?

## Task:
1. Pick 5 features
2. For each, answer one EDA question from the six above
3. Identify:
    - one feature that might be a process artifact
    - one feature that risks memorization
    - one feature whose distribution shape will break a linear model
4. Do not compute correlations.
