# Speech Emotion in Parliaments: Valence & Arousal Prediction

Predicting the **valence** (negative → positive) and **arousal** (calm → highly activated) of 372,812 parliamentary speeches from four parliaments.

We were given a dataset of 1.2 million speeches. Our team ranked **5th out of 80 teams** on the final leaderboard.

## The hackathon

**Hi! PARIS Hi!ckathon #7, AI & Democracy**, organized by **IP Paris** together with **HEC Paris**. It took place on 28-29 November 2026.

The goal was to predict the arousal and the valence of 372,812 speeches, both scored between 0 and 1. For arousal, 0 means calm and 1 means very activated. For valence, 0 means negative and 1 means positive.

The speeches come from four parliaments: the Assemblée nationale and the Sénat in France (in French), and the House of Commons in the UK and the US Congress (in English). We were given a dataset of 1.2 million speeches. Predictions were scored with Lin's Concordance Correlation Coefficient (CCC), computed separately for valence and arousal.

The tricky part is that the task was unsupervised. We had the input features (X) for every speech, but no target values (y), so we could not train a model directly on valence or arousal.

## Deliverables

All three are in the root of this repository:

- **Scientific paper**: [`scientific_paper.pdf`](scientific_paper.pdf)
- **White book**: [`whitebook.pdf`](whitebook.pdf)
- **Website**: [`mmael-m.github.io/speech-emotion-parliaments`](https://mmael-m.github.io/speech-emotion-parliaments/)

## Repository structure

```
.
├── notebooks/            # Our strategies explained step by step, with code
├── scripts/              # Python code of our pipeline
├── scientific_paper.pdf  # Scientific paper
├── whitebook.pdf         # White book
├── website.html          # Project website
└── README.md
```

## Team
Group 41 — Amine Chaghal, Aude Labat, Maël Moreau, Youssef Sellami, Hugo Szlaski
