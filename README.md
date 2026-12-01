# Speech Emotion in Parliaments: Valence & Arousal Prediction

Predicting the **valence** (negative → positive) and **arousal** (calm → highly activated) of 372,812 parliamentary speeches from four parliaments.

We were given a dataset of 1.2 million speeches. Our team ranked **12th out of 80 teams** on the final leaderboard.

## The hackathon

**Hi! PARIS Hi!ckathon #7, AI & Democracy**, organized by **IP Paris** together with **HEC Paris**.

| | |
|---|---|
| **Date** | 28-29 november |
| **Task** | Predict arousal and valence (both in [0, 1]) for each speech. Arousal: 0 = calm, 1 = highly activated. Valence: 0 = negative, 1 = positive. |
| **Data** | Speeches from four parliaments: the French *Assemblée nationale* and *Sénat* (French), the UK *House of Commons* and the US *Congress* (English). |
| **Metric** | Lin's Concordance Correlation Coefficient (CCC), computed separately for valence and arousal. |
| **Main constraint** | Unsupervised setting: we were given the input features (X) for each speech, but no target values (y), so no model could be trained directly on valence or arousal. |

## Deliverables

All three are in the root of this repository:

- **Scientific paper**: [`scientific_paper.pdf`](scientific_paper.pdf)
- **White book**: [`whitebook.pdf`](whitebook.pdf)
- **Website**: [`website.html`](website.html) (open it in a browser)

## Repository structure

```
.
├── notebooks/            # Explanations of our strategies, step by step
├── scripts/              # Python code of our pipeline
├── scientific_paper.pdf  # Scientific paper
├── whitebook.pdf         # White book
├── website.html          # Project website
└── README.md
```

## Team
Group 41 — Amine Chaghal, Aude Labat, Maël Moreau, Youssef Sellami, Hugo Szlaski
