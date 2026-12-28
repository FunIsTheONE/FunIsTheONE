[Marvin Banse](https://github.com/FunIsTheONE) / [Paired Eval](https://github.com/FunIsTheONE/paired-eval)

# Can a system learn to predict its own mistakes?

*Research note · 28 December 2026*

On the second day of a local experiment, my system predicted its performance more accurately even though it solved one fewer case. I train a small German–English language model alongside other components, so I wanted to know which part of the system was improving.

## Predicting a score and solving a task

I compared the first 17 rounds on each day. Each round covered four task types, with four synthetic cases per type. Before seeing the outcome, the system estimated its success rate for each type. I measured the absolute gap between the estimate and the observed percentage, then averaged those gaps across 68 estimates per day.

| Local exercise results | 27 Dec | 28 Dec |
| --- | ---: | ---: |
| Cases solved | 245/272 | 244/272 |
| Accuracy | 90.1% | 89.7% |
| Mean absolute forecast error | 5.31 pp | 3.74 pp |

For example, predicting 80% and solving three of four cases gives a gap of five percentage points (pp). Smaller gaps mean closer forecasts. The examples vary from day to day, several categories are near the maximum score, and each set of four cases is small. Two days of observations cannot establish a lasting improvement.

## Does a strategy transfer to another wording?

Consider two ways to ask the same question about a particular lantern.

> Does the lantern need a battery?  
> Is a battery necessary for the lantern?

The second question puts the battery first. In a separate local exercise, the system used earlier practice results to choose among a few predefined ways to interpret word order. I compared the chosen method with the original one on the same fresh cases in each round.

| Fourteen rounds of synthetic questions | Result |
| --- | ---: |
| Correct with the original method | 56/168 |
| Correct with the selected method | 152/168 |
| Newly correct | 96 |
| Previously correct cases lost | 0 |

These are repeated variations of a small number of sentence patterns. This experiment measures how well the **rule-based component** selects a method within that small vocabulary. The **language model itself** showed no gain in a separate comparison of two successive versions on the same 20 questions. Both solved the same three.

I publish aggregate results from these local experiments. The local runs have not been independently replicated. The public example below lets others check the evaluation method using synthetic data.

## What I want to test next

My longer-term question is whether an AI could develop self-awareness through experience. A program can say “I know my limits” because someone wrote that sentence. I’m more interested in what the program does when its predictions turn out to be wrong.

For the next experiment, I plan to set aside whole families of unseen phrasings before practice. I’ll compare a fixed strategy with a strategy selected from prior experience on the same questions. I’ll count gains and losses, check them again after a delay and report regressions even if the total improves. Better predictions and more consistent answers would be evidence about those specific abilities. They cannot establish consciousness.

## Reproduce the public example

The [grouped test](https://github.com/FunIsTheONE/paired-eval/blob/79d3b9a4a350f256555054163a4f89e33d201cef/test_grouped_eval.py) uses two tasks with two variants each. The two runs have equal totals, yet only the first solves a task in both forms.

| Synthetic task | Run A | Run B |
| --- | ---: | ---: |
| Task A | 2/2 | 1/2 |
| Task B | 0/2 | 1/2 |
| **Correct cases** | **2/4** | **2/4** |
| **Tasks with all variants correct** | **1/2** | **0/2** |

With Git and Python 3.10+ installed, run the following in a fresh directory. The tests run offline once the repository is downloaded.

~~~sh
git clone https://github.com/FunIsTheONE/paired-eval.git
cd paired-eval
git switch --detach 79d3b9a4a350f256555054163a4f89e33d201cef
python -m unittest -v test_grouped_eval.TestGroups.test_equal_totals_hide_inconsistency
python -m unittest -v
~~~

[Source at the tested revision](https://github.com/FunIsTheONE/paired-eval/tree/79d3b9a4a350f256555054163a4f89e33d201cef) · [Passing CI run on Python 3.10, 3.12 and 3.13](https://github.com/FunIsTheONE/paired-eval/actions/runs/51353633726)
