# Who gets more done at home?

Two surveys asked about 3,000 remote workers in New South Wales, Australia, whether they get more done at home or in the office.

[**Open the notebook**](Remote_Work_Productivity.ipynb)

**59%** said they were more productive at home, 25% said about the same, and 16% said less. The share saying "more" rose from 53.5% in 2020 to 63.9% in 2021.

## What goes with it?

| | Feel more productive at home |
|---|---|
| Finds it easy to work with colleagues remotely (strongly agrees) | 68% |
| Finds it hard (somewhat disagrees) | 39% |
| Commutes over 2 hours a day | 67% |
| Commutes 30 minutes or less | 46% |

![The easier it is to work with colleagues, the more productive people feel](collaboration.png)

The long commuters are my favourite. Give someone back two hours a day, and working from home looks great.

## Can a model predict it?

Not very well. On a scale where 0.5 is a coin toss and 1.0 is perfect:

| What the model knows | Score (ROC AUC) |
|---|---|
| Facts about the person and their job | 0.61 |
| Those facts, plus how they feel about remote work | 0.67 |

So your job, age and household say little about whether home suits you. An earlier version of this project ranked the "most important" factors using a model that was right only 32% of the time. That ranking didn't mean much, so it's gone.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

## What to keep in mind

- This is how productive people *feel*. Nobody measured their work.
- Everyone surveyed had already worked remotely, and in an unusual couple of years.
- These are patterns, not causes.

Data: [NSW Remote Working Survey](https://www.kaggle.com/datasets/melodyyiphoiching/remote-working-survey), a New South Wales government survey.
