# TakeMeter — planning.md
### AI201 · Project 3 · r/NBA Discourse Classifier

---

## 1. Community

**Community chosen:** r/NBA (reddit.com/r/nba)

r/NBA is one of the largest sports communities on the internet (~8M members) and generates thousands of posts and comments daily around games, players, trades, and league news. The discourse is exceptionally varied in quality: the same thread will contain a carefully reasoned statistical argument, a confident take with zero evidence, and a pure emotional reaction to a highlight — often within three comments of each other. This makes it ideal for a classification task because the distinctions are real, the community itself uses language like "that's just a hot take" or "actually let me break this down," and there's no shortage of public data.

---

## 2. Label Taxonomy

### `analysis`
**Definition:** The post makes a structured argument backed by statistics, historical comparison, or tactical observation. Evidence is specific and verifiable, and it is used to *support a line of reasoning* rather than just decorate an assertion.

**Example 1:**
> "Tatum's usage rate in clutch situations (28.4%) is actually lower than his regular-game usage. That's why the 4th quarter struggles keep happening — he's being taken off-ball in the moments that matter most."

**Example 2:**
> "The Warriors' defensive rating has dropped 8 points since Draymond returned. The issue isn't effort — it's that his offensive role is disrupting defensive rotation timing and costing them transition stops."

---

### `hot_take`
**Definition:** A bold, confident opinion stated without meaningful supporting evidence. The post asserts rather than argues; the claim may or may not be true, but the post makes no real attempt to justify it.

**Example 1:**
> "Steph Curry is not a top-5 player all time, full stop. Championships don't count if you needed KD to win them."

**Example 2:**
> "The league is soft. Players in the 90s would never flop like this — this generation couldn't survive one game in that era."

---

### `reaction`
**Definition:** An immediate emotional response to a specific game, play, trade, or news event. Little to no argument — the post is expressing a feeling in the moment, not staking a position or making a claim.

**Example 1:**
> "LETS GOOOO THAT DUNK WAS INSANE I'M CRYING 😭🔥"

**Example 2:**
> "I can't believe they blew that lead. I'm done with this team. Every. Single. Year."

---

## 3. Hard Edge Cases

### Primary edge case: stat-citation as hot take

**Example post:**
> "LeBron only has 4 rings — Jordan had 6. It's not even close."

This could be `hot_take` (confident, dismissive framing) or `analysis` (cites specific statistics).

**Decision rule:** If the statistic *is* the entire argument — with no contextual reasoning explaining why it matters, what it controls for, or how it fits into a broader claim — label it `hot_take`. A real `analysis` post uses data as evidence *within* a line of reasoning. Citing one number to shut down a debate, especially with dismissive framing like "not even close," is asserting, not arguing. → **hot_take**

### Secondary edge case: emotional reaction with a mild claim

**Example post:**
> "That was an incredible game but honestly Ja Morant needs to stop taking those mid-range shots, they're killing the offense."

This sits between `reaction` (emotional, event-triggered) and `hot_take` (opinion without evidence).

**Decision rule:** If the post is anchored to a specific ongoing event and the opinion is incidental to the emotional expression, label it `reaction`. If the opinion is the *main point* of the post and the game reference is just context, label it `hot_take`. The example above has a specific tactical claim as its main thrust. → **hot_take**

### Difficult annotation cases (documented during labeling)

| # | Post (truncated) | Labels considered | Decision |
|---|---|---|---|
| 1 | "LeBron only has 4 rings, Jordan had 6. It's not even close." | hot_take / analysis | hot_take — stat used as conversation-stopper, no reasoning |
| 2 | "That game was insane but Ja really needs to stop shooting mid-range" | reaction / hot_take | hot_take — tactical claim is the main point, event is incidental context |
| 3 | "Teams that go small ball in the playoffs always regret it. Look at the 2022 Warriors." | hot_take / analysis | hot_take — one cherry-picked example doesn't constitute an argument; no opposing cases examined |

---

## 4. Data Collection Plan

**Source:** Reddit — r/NBA posts and top-level comments scraped manually from:
- Top posts of the past month (varied topics: game threads, trade speculation, player debates)
- Game thread comment sections (rich in reactions)
- "Discussion" flair posts (rich in analysis and hot takes)

**Target distribution:** At least 65–70 examples per label (~33% each) across 200+ total examples.

**Collection method:** Manual copy-paste into a CSV with columns: `text`, `label`, `notes`. Staying close to the data during collection helps calibrate labeling intuition before committing to 200 examples.

**If a label is underrepresented after 150 examples:** Specifically seek out that label type. For `analysis`, search posts with data/statistics. For `reaction`, look in game thread comments. For `hot_take`, look in player comparison threads.

**Minimum total:** 200 examples with no single label exceeding 70% of the dataset.

---

## 5. Evaluation Metrics

**Primary metric: per-class F1 score** (reported for all three labels)

Accuracy alone is insufficient here because the classes could be roughly balanced but the model could still be systematically failing on one label. If the model gets `analysis` right 90% of the time but fails completely on `hot_take`, accuracy looks acceptable while the model is actually broken. F1 captures both precision and recall per class and exposes these asymmetric failure modes.

**Secondary metrics:**
- **Overall accuracy** — reported for both fine-tuned and baseline models, needed for the side-by-side comparison
- **Confusion matrix** — essential for identifying which specific label boundaries the model fails to learn (e.g., consistently predicting `hot_take` when the true label is `analysis`)
- **Per-class precision and recall** — to diagnose whether errors are false positives (model over-predicts a label) or false negatives (model misses a label)

**Why not just accuracy:** With 3 roughly balanced classes, a random guesser scores ~33%. A model that predicts `hot_take` for everything scores ~33% too. Only per-class metrics reveal whether the model is actually learning distinctions.

---

## 6. Definition of Success

**Minimum threshold for "useful":**
- Fine-tuned model overall accuracy ≥ 0.70 on the test set
- No single label with F1 < 0.50 (a model that completely fails one class is not usable)
- Fine-tuned model meaningfully outperforms the zero-shot baseline (at minimum +5 percentage points on accuracy)

**"Good enough for deployment" threshold:**
- Overall accuracy ≥ 0.75
- All per-class F1 scores ≥ 0.65
- Confusion matrix shows no single off-diagonal cell with more than 30% of a label's true examples being misclassified

**Rationale:** A community moderation or post-quality tool doesn't need to be perfect, but it needs to be better than random and better than a naive prompt. If a zero-shot LLM already achieves the same accuracy, fine-tuning added no value and the model shouldn't be deployed. The thresholds above represent genuine signal above baseline for a 3-class problem on 200 examples.

---

## 7. AI Tool Plan

### Label stress-testing
Before annotating 200 examples, I will provide Claude with the three label definitions and edge case description and ask it to generate 10 posts that sit at the boundary between `analysis` and `hot_take` (the hardest boundary). If it produces posts I can't classify cleanly with my decision rules, I'll tighten the definitions before annotating.

### Annotation assistance
I will use an LLM to pre-label a batch of ~100 examples by providing my label definitions and unlabeled posts. Every pre-assigned label will be manually reviewed and corrected before being saved to the CSV. Pre-labeling speeds up the workflow but does not replace judgment — all corrections will be tracked in the `notes` column of the CSV, and the use of pre-labeling will be disclosed in the README AI usage section.

### Failure analysis
After generating wrong predictions from the fine-tuned model, I will paste the misclassified examples into Claude and ask it to identify common patterns (post length, sarcasm, label pair confusion, ambiguous framing). I will then verify those patterns by re-reading the examples myself before writing them into the evaluation report. Any patterns the AI identified that I couldn't independently confirm will be discarded.

---

## 8. Stretch Features

None planned for this submission. This section will be updated if stretch features are attempted.

---

*Last updated: Milestone 2 (pre-data-collection)*
