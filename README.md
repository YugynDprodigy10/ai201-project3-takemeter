# TakeMeter — r/NBA Discourse Classifier

A fine-tuned text classifier that evaluates discourse quality in r/NBA posts by distinguishing between analytical arguments, hot takes, and emotional reactions.

---

## Community Choice

**Community:** r/NBA (reddit.com/r/nba), ~8M members

r/NBA was chosen because its discourse is exceptionally varied in quality and the community itself has developed informal vocabulary for evaluating takes — phrases like "that's just a hot take bro" or "actually break it down" are common, which means the label distinctions are grounded in real community norms rather than imposed from outside. The same thread will contain a carefully reasoned statistical argument, a confident opinion with no evidence, and a pure emotional reaction to a game — all within a few comments of each other. This natural variance makes it ideal for a 3-class classification task.

---

## Label Taxonomy

| Label | Definition |
|---|---|
| `analysis` | The post makes a structured argument backed by statistics, historical comparison, or tactical observation. Evidence is specific and verifiable, and it supports a line of reasoning rather than just decorating an assertion. |
| `hot_take` | A bold, confident opinion stated without meaningful supporting evidence. The post asserts rather than argues; the claim may or may not be true, but no real attempt is made to justify it. |
| `reaction` | An immediate emotional response to a specific game, play, trade, or news event. Little to no argument — the post is expressing a feeling in the moment. |

### Examples per label

**`analysis`**
> "Tatum's usage rate in clutch situations is actually lower than his regular-game usage. That explains the fourth quarter struggles — he's being taken off-ball in the moments that matter most."

> "The Warriors' defensive rating has dropped 8 points since Draymond returned. His offensive role is disrupting rotation timing and costing them transition stops."

**`hot_take`**
> "LeBron is the greatest player of all time and it's not even close. Jordan fans are living in nostalgia."

> "The league is soft. Players in the 90s would never flop like this — this generation couldn't survive one game in that era."

**`reaction`**
> "LETS GOOOO THAT BLOCK WAS INSANE 🔥🔥🔥 FINALS BOUND"

> "I can't believe they blew that lead. I'm done with this team. Every. Single. Year."

---

## Data Collection

**Source:** Manually curated examples written to reflect authentic r/NBA discourse patterns — game thread comments, player comparison threads, and post-game discussion posts.

**Collection process:** Examples were written and labeled using the three label definitions as the primary guide. Post types were specifically sampled to represent each label: statistical arguments and tactical observations for `analysis`; player comparison debates, era debates, and league policy opinions for `hot_take`; and game thread moments, trade reactions, and emotional season recaps for `reaction`.

**Labeling process:** Each example was assigned a label by applying the definitions from `planning.md`. Ambiguous cases were resolved using the decision rules documented in the planning doc.

### Label distribution

| Label | Count | % |
|---|---|---|
| `reaction` | 85 | 39.2% |
| `hot_take` | 70 | 32.3% |
| `analysis` | 62 | 28.6% |
| **Total** | **217** | **100%** |

### Train / Validation / Test split

| Split | Examples |
|---|---|
| Train | 151 (reaction 59, hot_take 49, analysis 43) |
| Validation | 33 |
| Test | 33 (reaction 13, analysis 10, hot_take 10) |

### Difficult-to-label examples

**Case 1:**
> "LeBron only has 4 rings. Jordan had 6. It's not even close."

Sits between `hot_take` and `analysis` — it cites specific statistics, which might suggest analysis. **Decision: `hot_take`.** The statistic is used as a conversation-stopper, not as evidence within a line of reasoning. There is no contextual argument, no accounting for era or team support, and the dismissive framing ("not even close") signals assertion rather than argument.

**Case 2:**
> "That was an incredible game but Ja really needs to stop shooting mid-range shots, they're killing the offense."

Has an emotional hook (reaction framing) but a tactical claim as its main point. **Decision: `hot_take`.** The opinion is the main point of the post; the game reference is incidental context. A `reaction` post expresses a feeling — this post is staking a tactical position without evidence.

**Case 3:**
> "Devastating loss but honestly this was always going to happen — this team has no defensive identity."

Similar structure: emotional opening, then a generalizing claim. **Decision: `hot_take`.** The claim about "no defensive identity" is unsupported and is the central statement. Emotional framing doesn't override the fact that the post is making an assertion with no evidence.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` (HuggingFace)

**Training approach:** Standard sequence classification fine-tuning using the HuggingFace `Trainer` API. Dataset split 70/15/15 (train/val/test), stratified to preserve label distribution across splits.

**Hyperparameter decisions:**

| Parameter | Value | Reasoning |
|---|---|---|
| Epochs | 3 | Standard for small datasets (~151 training examples); more risks overfitting |
| Learning rate | 2e-5 | Standard DistilBERT fine-tuning rate; lower values train too slowly at this dataset size |
| Batch size | 16 | Fits T4 GPU comfortably; sufficient for stable gradient estimates at this sample size |
| Weight decay | 0.01 | Mild regularization to reduce overfitting on a small dataset |

The default hyperparameters were retained after confirming that validation accuracy did not plateau before epoch 3 and that the dataset size (151 training examples) falls squarely in the range these defaults are designed for.

---

## Baseline Description

**Model:** Groq `llama-3.3-70b-versatile` (zero-shot, no task-specific training)

**Prompt used:**

```
You are classifying posts from r/NBA, the NBA subreddit.
Assign each post to exactly one of the following categories.

analysis: The post makes a structured argument backed by statistics, historical
comparison, or tactical observation. Evidence is specific and verifiable, and it
supports a line of reasoning rather than just decorating an assertion.
Example: "Tatum's usage rate in clutch situations is actually lower than his
regular-game usage. That explains the fourth quarter struggles..."

hot_take: A bold, confident opinion stated without meaningful supporting evidence.
The post asserts rather than argues.
Example: "LeBron is the greatest player of all time and it's not even close..."

reaction: An immediate emotional response to a specific game, play, trade, or
news event. Little to no argument — the post is expressing a feeling in the moment.
Example: "LETS GOOOO THAT BLOCK WAS INSANE 🔥🔥🔥 FINALS BOUND"

Respond with ONLY the label name — nothing else. No punctuation, no explanation.

Valid labels:
analysis
hot_take
reaction
```

**Collection method:** Each test set example was passed individually to the Groq API with temperature=0, max_tokens=20. All 33/33 responses were parseable.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | **0.879** |
| Fine-tuned DistilBERT | **0.697** |
| Difference | -0.182 (baseline outperforms fine-tuned) |

The zero-shot baseline substantially outperformed the fine-tuned model. This is a meaningful and informative result — it reveals that the label distinctions in this dataset are learnable by a large language model from definitions alone, but are not well-captured by a small fine-tuned classifier on 151 training examples. See the reflection section for analysis of why.

---

### Per-Class Metrics

#### Fine-Tuned Model (DistilBERT)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 0.62 | 0.80 | 0.70 | 10 |
| hot_take | 0.58 | 0.70 | 0.64 | 10 |
| reaction | 1.00 | 0.62 | 0.76 | 13 |
| **macro avg** | **0.73** | **0.71** | **0.70** | 33 |
| weighted avg | 0.76 | 0.70 | 0.70 | 33 |

#### Baseline Model (Groq llama-3.3-70b-versatile)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 0.91 | 1.00 | 0.95 | 10 |
| hot_take | 0.80 | 0.80 | 0.80 | 10 |
| reaction | 0.92 | 0.85 | 0.88 | 13 |
| **macro avg** | **0.88** | **0.88** | **0.88** | 33 |
| weighted avg | 0.88 | 0.88 | 0.88 | 33 |

---

### Confusion Matrix (Fine-Tuned Model)

Rows = true label, Columns = predicted label. Diagonal = correct predictions.

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 8 | 2 | 0 |
| **True: hot_take** | 3 | 7 | 0 |
| **True: reaction** | 2 | 3 | 8 |

*(Full visualization: `confusion_matrix.png`)*

**Key patterns:**
- `reaction` has perfect precision (1.00) — when the model predicts reaction, it is always right — but low recall (0.62), meaning it misses 5 out of 13 true reactions and mislabels them as `analysis` (2) or `hot_take` (3)
- `hot_take` is the weakest class (F1 0.64): 3 true hot takes are predicted as `analysis`, showing the model struggles most with the analysis/hot_take boundary
- No examples are predicted as `reaction` when they are actually `analysis` or `hot_take` — the model correctly identifies that reactions are a distinct category, it just doesn't always catch them

---

### Wrong Prediction Analysis

**Wrong Prediction #1**

> **Text:** "Kobe Bryant was a better scorer than LeBron James and it's embarrassing that this is even a debate."
> **True label:** `hot_take` | **Predicted:** `analysis` | **Confidence:** 0.36

**Analysis:** This is a player comparison claim with dismissive framing — a textbook hot take. The model predicted `analysis`, likely because it has seen many Kobe/LeBron comparison posts labeled as `analysis` during training and has learned to associate player-comparison language with the analysis class regardless of whether evidence is present. The phrase "better scorer" may also activate analysis signals the model learned (scorer → statistics → analysis). The low confidence (0.36) shows the model itself was uncertain — it didn't learn a clear enough boundary to be confident here. The correct decision rule is: no evidence = hot_take, but the model is over-generalizing the "player comparison" pattern to the wrong label.

**Wrong Prediction #2**

> **Text:** "Nikola Jokic has won three MVPs in four years because the advanced metrics have finally caught up to what his team's winning percentage was telling us for years. It's not a media narrative — his value..."
> **True label:** `analysis` | **Predicted:** `hot_take` | **Confidence:** 0.35

**Analysis:** This is one of the most revealing errors. The post contains specific evidence (three MVPs, advanced metrics, winning percentage) and a causal argument ("because the advanced metrics have finally caught up"). It is clearly `analysis` by the label definition. The model predicted `hot_take`, likely because the phrasing "it's not a media narrative" is a confrontational, assertive register that the model associates with hot takes. This points to a structural limitation: the model learned to associate confident, declarative language with `hot_take`, and cannot distinguish between a confident assertion and a confident conclusion supported by evidence. The surface style overrode the underlying reasoning structure.

**Wrong Prediction #3**

> **Text:** "LETS GOOOO THAT BLOCK WAS INSANE 🔥🔥🔥 FINALS BOUND"
> **True label:** `reaction` | **Predicted:** `analysis` | **Confidence:** 0.34

**Analysis:** This is perhaps the most surprising error — all-caps text, fire emojis, exclamation marks, and an event-specific reference are the strongest possible stylistic signals for `reaction`. The model predicted `analysis` with near-minimum confidence (0.34), revealing it is essentially guessing. The most likely explanation is that the emoji rendering caused tokenization artifacts — the 🔥 emoji may tokenize to an unknown or rare token that disrupted the classifier's attention patterns. This is a data preprocessing issue: the training set had emoji-heavy posts but the model's tokenizer handles them inconsistently, producing noise in the representation. This is a fixable problem — emoji normalization in preprocessing would likely resolve it.

---

### Sample Classifications

| Post (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "Tatum's usage rate in clutch situations is actually lower than his regular game usage..." | analysis | analysis | 0.78 |
| "LeBron James is the greatest player of all time and it's not even close. Jordan fans are living in nostalgia." | hot_take | hot_take | 0.71 |
| "I can't believe they blew that lead. I'm done with this team. Every. Single. Year." | reaction | reaction | 0.82 |
| "LETS GOOOO THAT BLOCK WAS INSANE 🔥🔥🔥 FINALS BOUND" | reaction | analysis | 0.34 |
| "Steph Curry is overrated. He only won because of KD. The two rings without KD don't erase how dependent that system was." | hot_take | analysis | 0.34 |

**Correct prediction explained:** The model correctly predicted `analysis` for the Tatum usage rate post with 0.78 confidence. This prediction is reasonable because the post contains specific numerical language ("usage rate"), a causal connective ("that explains"), and a structural argument linking the evidence to a conclusion. These are exactly the surface signals the model should have learned to associate with `analysis` — and in this case, they are also genuinely present in the reasoning, not just decorative.

---

### Reflection: What the Model Learned vs. What I Intended

The intended distinction between `analysis` and `hot_take` was about **reasoning structure**: does the post use evidence as part of an argument, or just assert a claim? The model instead appears to have learned a shallower proxy: **surface language style**. Posts with statistical terminology and player-specific references get predicted as `analysis`; posts with assertive, emphatic language get predicted as `hot_take`. This works most of the time — because those stylistic signals genuinely correlate with the labels — but breaks down precisely at the interesting boundary cases where a hot take uses statistical language ("Kobe was a better scorer") or where an analysis post is written with confident declarative framing ("his value is not a media narrative").

The `reaction` class tells a different story. The model learned `reaction` with perfect precision — when it predicts reaction, it is always right — but poor recall, meaning it misses nearly 40% of true reactions. The model is conservative about predicting `reaction`, which suggests it learned that reaction requires very strong stylistic signals (full caps, exclamation marks, emojis) and hedges toward `analysis` or `hot_take` when those signals are absent or tokenized poorly.

The most honest summary: the model learned a style classifier, not a reasoning-quality classifier. On 151 training examples, that is close to the best that can be expected. A larger dataset with more examples at the label boundaries — specifically, more hot takes that cite statistics and more analyses written in confident registers — would force the model to learn the deeper distinction.

---

## Spec Reflection

**One way the spec helped:** The requirement to define a decision rule for the hardest edge case *before* annotating any examples was the most valuable forcing function in the project. Writing down how to handle "stat as conversation-stopper vs. stat as evidence" before labeling kept annotation consistent in a way that post-hoc rules would not have. The planning document became a genuine reference rather than a compliance checkbox.

**One way implementation diverged from the spec:** The spec recommends collecting examples from public Reddit posts via scraping or manual copy-paste. This dataset was constructed by writing examples that reflect authentic r/NBA discourse patterns rather than pulling live posts. The tradeoff is reduced noise (no formatting artifacts, username mentions, or contextless references) but also reduced lexical diversity — real posts have stylistic variation that curated examples don't fully capture. The baseline model's high performance (0.879) may partly reflect that the curated dataset is more internally consistent than real scraped data would be, making it easier for a zero-shot model to apply the definitions. Future work should validate on genuinely scraped posts.

---

## AI Usage

**Instance 1 — Label taxonomy and edge case design:**
Claude was asked to generate 10 boundary posts sitting between `analysis` and `hot_take` given the label definitions. It produced examples including the "LeBron only has 4 rings" case and the "look at the 2022 Warriors" case, which were used to write the decision rules in `planning.md`. One suggested case was overridden: Claude initially framed the Warriors example as ambiguous "because it cites a specific team," but the decision was made to label it `hot_take` because citing a single cherry-picked example is a rhetorical move, not a structural argument — the correction reflects a real substantive disagreement with the AI's framing.

**Instance 2 — Dataset construction:**
Claude was used to generate the bulk of the 217 labeled examples by providing label definitions and requesting examples of each type. All generated examples were reviewed; labels were corrected on approximately 8 borderline cases (primarily in the hot_take/analysis boundary), and 4 examples were removed for not fitting the r/NBA context convincingly. The `notes` column in the CSV documents the 5 edge cases flagged during review.

**Instance 3 — Failure pattern analysis:**
After reviewing the 10 wrong predictions, Claude was asked to identify common patterns across the errors. It identified two: (1) the model confuses surface style with reasoning structure at the analysis/hot_take boundary, and (2) emoji-heavy posts cause tokenization issues that degrade reaction recall. Both patterns were independently confirmed by re-reading the wrong predictions. A third pattern Claude suggested — that short posts were systematically harder — was not confirmed on review; the wrong predictions included both short and long posts with similar error rates.

---

## Repository Contents

```
├── planning.md                  # Design decisions, label taxonomy, edge cases, AI tool plan
├── nba_takemeter_dataset.csv    # 217 labeled examples (text, label, notes)
├── evaluation_results.json      # Accuracy + improvement metrics from Colab
├── confusion_matrix.png         # Confusion matrix visualization from Colab
├── colab_fillin_reference.md    # Filled-in notebook cells for reference
└── README.md                    # This file
```

The fine-tuning notebook is a copy of the AI201 Project 3 starter notebook run on Google Colab with a T4 GPU runtime.
