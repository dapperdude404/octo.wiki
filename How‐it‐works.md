# 🧠 How it works

Octo does **not** use a hidden AI model to judge your text. It looks for patterns that AI writing often shows:

| Signal | Why it matters | Max points |
|---|---|---|
| Stock AI phrases ("delve", "tapestry", "it is important to note") | Overused in AI text | 45 |
| Even sentence lengths | Humans vary more | 25 |
| No contractions in long text | Reads stiff | 10 |
| Em dashes | Common in AI output | 10 |
| Formal openers ("Moreover", "Furthermore") | Repeated transitions | 10 |

The total is your score from 0 to 100.

| Score | Meaning |
|---|---|
| 0 to 29 | Likely human |
| 30 to 59 | Mixed signals |
| 60 to 100 | Likely AI-written |

## ✍️ The AI remover
It swaps stock wording for plain words, adds contractions, replaces em dashes with commas, drops "In conclusion," and splits very long sentences. It then shows your score before and after.

## ⚠️ Important
Scores are **estimates, not proof**. Human writing can score high and edited AI text can score low. Do not use Octo alone to accuse anyone of using AI.