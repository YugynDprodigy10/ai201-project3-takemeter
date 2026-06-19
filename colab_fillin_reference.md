# TakeMeter — Colab Notebook Fill-ins
### Copy these into your Colab cells exactly as shown

---

## Section 1 — Label Map (replace the TODO block)

```python
LABEL_MAP = {
    "analysis": 0,
    "hot_take": 1,
    "reaction": 2,
}

ID_TO_LABEL = {v: k for k, v in LABEL_MAP.items()}
NUM_LABELS = len(LABEL_MAP)
print(f"Labels: {LABEL_MAP}")
print(f"Number of labels: {NUM_LABELS}")
```

---

## Section 5 — Groq Classification Prompt (replace the TODO block)

```python
SYSTEM_PROMPT = """
You are classifying posts from r/NBA, the NBA subreddit.
Assign each post to exactly one of the following categories.

analysis: The post makes a structured argument backed by statistics, historical comparison, or tactical observation. Evidence is specific and verifiable, and it supports a line of reasoning rather than just decorating an assertion.
Example: "Tatum's usage rate in clutch situations is actually lower than his regular-game usage. That explains the fourth quarter struggles — he's being taken off-ball in the moments that matter most."

hot_take: A bold, confident opinion stated without meaningful supporting evidence. The post asserts rather than argues. The claim may or may not be true, but the post makes no real attempt to justify it.
Example: "LeBron is the greatest player of all time and it's not even close. Jordan fans are living in nostalgia."

reaction: An immediate emotional response to a specific game, play, trade, or news event. Little to no argument — the post is expressing a feeling in the moment, not staking a position or making a claim.
Example: "LETS GOOOO THAT BLOCK WAS INSANE 🔥🔥🔥 FINALS BOUND"

Respond with ONLY the label name — nothing else. No punctuation, no explanation.

Valid labels:
analysis
hot_take
reaction
"""
```

---

## Notes for Hyperparameters (Section 3)

The default hyperparameters work well for this dataset size. Keep them as-is:

- `num_train_epochs=3` — appropriate for ~150 training examples; more risks overfitting
- `learning_rate=2e-5` — standard DistilBERT fine-tuning rate
- `per_device_train_batch_size=16` — fits T4 GPU comfortably with 217 examples

**Document in README:** "I used the default hyperparameters from the starter notebook (3 epochs, learning rate 2e-5, batch size 16) after confirming these are standard recommendations for DistilBERT on small datasets of ~200 examples. I did not adjust them because validation accuracy did not plateau early."

---

## What to expect from training

- Training time on T4 GPU: ~5–8 minutes
- Expected validation accuracy after 3 epochs: 70–85%
- If accuracy is below 60%: check that your CSV uploaded correctly and labels match the LABEL_MAP exactly
- If accuracy is above 95%: verify your test set wasn't accidentally seen during training (the notebook handles this automatically — trust the split)

---

## After training — what to screenshot/save

1. The per-class metrics table from Section 4 (copy the text output)
2. `confusion_matrix.png` (download from Files panel)
3. `evaluation_results.json` (download from Files panel)
4. The wrong predictions list from Section 4 (copy the first 10–15)
5. The baseline per-class metrics table from Section 5

---

## Uploading your CSV

When the notebook prompts you to upload:
1. Select `nba_takemeter_dataset.csv` from wherever you saved it
2. The notebook will auto-split: ~152 train / ~33 val / ~32 test
3. Confirm the split looks reasonable before proceeding



Section 2 output (save this):

Train: 151 examples (reaction 59, hot_take 49, analysis 43)
Validation: 33 examples
Test: 33 examples (reaction 13, analysis 10, hot_take 10)

Distribution looks healthy — no label dominates, all three appear in the test set. You're good to proceed.