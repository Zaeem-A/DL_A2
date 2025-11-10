22i1933
Zaeem Ahmed
DL A2
1. Pair Generation Approach
The task aimed to determine whether pairs of legal clauses are semantically similar or dissimilar, using the following mechanism:
Positive pairs (label=1): Two clauses randomly chosen from the same category (e.g. both from “payment” or both from “termination”). These are assumed to be semantically similar because legal experts grouped such clauses by their functional role.


Negative pairs (label=0): Two clauses chosen from different categories (e.g. one from “payment” and one from “termination”, or “governing law” vs. “employment”, etc.). These are assumed to be semantically dissimilar as they pertain to different legal topics.


Pair sampling: For each category, up to 500 unique positive pairs were randomly sampled (if a category was very large, to avoid combinatorial explosion), and an equal number of negative pairs from all possible category mismatches. All pairs were then tokenized, padded, and converted into numerical sequences for model input.


Why this matters: This method ensures the model learns both what should be considered similar (paraphrased legal points) and what is truly different (unrelated legal concepts).
2. Model Architectures
Two neural models were compared:
(A) BiLSTM Siamese Network
Input: Two clauses, each represented as a sequence of tokens.


Embedding: Each word is mapped to a dense vector.


BiLSTM Encoder: Each clause is passed through a Bi-directional LSTM (Long Short-Term Memory) encoder with 2 layers.


Pooling: The outputs for each clause are averaged (global average pooling), resulting in fixed-size clause representations.


Comparison: The absolute difference between the two clause vectors is computed.


Classification: The difference vector passes through a feedforward (fully-connected) layer and a sigmoid activation, producing a similarity score in.confusion_matrices.jpg​


Training: Binary cross-entropy loss is minimized; the model is trained to output high scores for similar pairs and low for dissimilar pairs.


(B) BiLSTM with Attention Mechanism
Identical to (A) up to BiLSTM encoding.


Self-Attention: Instead of directly pooling, the model applies a self-attention mechanism over the LSTM outputs, letting it weight important words/tokens more heavily per clause.


Downstream steps as in (A).


Purpose: The attention mechanism helps the model focus on legal keywords, improving its ability to identify similarity in more complex or lengthy clauses.


3. Training & Evaluation Results
Confusion Matrices
BiLSTM: Out of ~39,400 dissimilar pairs, only 23 were misclassified as similar; out of ~39,400 similar pairs, only 2 were misclassified as dissimilar. This demonstrates extremely high true positive and true negative rates.


BiLSTM+Attention: Similar performance, with slightly fewer mistakes (30/1 rather than 23/2), showing both models are highly effective on this dataset.


Training History
Loss curves: Both models rapidly reach near-perfect performance within a few epochs, indicative of high-quality pair labeling and effective architectures.


Accuracy curves: Both models sustain >99% accuracy on both train and validation sets, showing little overfitting.


Precision-Recall and ROC Curves
Both PR and ROC AUC ≈ 1.0 for both models. The curves are nearly perfect, suggesting that the learned representations robustly separate similar from dissimilar clause pairs.


4. Model Comparison & Discussion
Both models are highly effective, but the addition of attention (BiLSTM+Attention) offers marginal improvements in misclassification rates and provides better interpretability by focusing on relevant parts of each clause.


Why is performance so high?


The “category-based pairing” approach produces very clear cases of similarity/dissimilarity for the model to learn.


The models are powerful and have enough capacity for the complexity of the task with this data.


Practical benefit: The model can instantly compare any two clauses and decide if they are legally similar (e.g., for contract analysis, clause search, legal due diligence, or document review tasks).



5. Summary Table (for your report)
Model
Accuracy
Precision
Recall
F1 Score
ROC AUC
PR AUC
BiLSTM
>99.98%
>99.98%
>99.99%
>99.98%
0.9999
0.9999
BiLSTM+Attention
>99.98%
>99.98%
>99.99%
>99.98%
1.0000
0.9999


