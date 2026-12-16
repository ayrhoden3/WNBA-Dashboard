# WNBA-Dashboard

# WNBA Shot Analytics Dashboard

Interactive Python notebook exploring team performance and shot selection in the 2022 WNBA season. Built as a capstone for the AI in Sports course run with Stats Perform.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ayrhoden3/VSCODE-Projects/blob/main/Colab_Project/Wnba_Assignment.ipynb)

## Questions Explored

- How do the Indiana Fever perform at home versus on the road?
- Where on the court do teams and players make their shots?
- How well does shot distance predict whether a shot goes in?

## Key Findings

- The Fever averaged 79.3 points at home and 76.7 away, but rebounded slightly better on the road (34.2 vs. 32.3).
- Fever offensive rating: 99.0 home, 96.3 away (points per 100 estimated possessions).
- Opponent offensive rating against the Fever: 109.7 at home, 113.6 away (lower is better).

## Model

Logistic regression using shot distance, with an 80/20 split (13,052 training and 3,264 test shots).

| Test metric (lower is better) | Constant-average baseline | Logistic regression |
|---|---