# language-culture-fit

## Scope

This is the reimplementation of the paper [Enculturation Trajectories: Language, Cultural Adaptation, and Individual Outcomes in Organizations](https://pubsonline.informs.org/doi/10.1287/mnsc.2016.2671). In this reimplementation, I use the Enron Email Dataset and Empath to examine the CF (culture fit) and record monthly trajectory. Because of the lack of data, I don't investigate the association with status such as voluntary or involuntary departure.

## Purpose

- Understand one of the novel methods to quantify the organizational culture fit.
- Practice the NLP (Natural Language Processing) in Python.

## Rule

Proceed to the reimplementatin step-by-step

0. Formula Check
1. Email Table
2. Person-month
3. Category distribution
4. Culture fit and trajectories

## Dataset

1. [Enron Email Dataset](https://www.cs.cmu.edu/~enron/)
    It is the email dataset from 150 users  (mostly senior management) of Enron.

2. [Empath](https://github.com/Ejhfast/empath-client)
    It is the tool to analyze text across lexical category. I use this instead of [LIWC](https://www.liwc.app/)

## Directory Tree Structure

```
enculturation-replication/
├── README.md
├── paper/   # The original paper
├── src/
├── notebooks/
├── results/figures/
└── data/
```
