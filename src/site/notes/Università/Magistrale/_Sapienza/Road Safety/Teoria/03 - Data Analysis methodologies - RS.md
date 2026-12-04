---
{"dg-publish":true,"permalink":"/universita/magistrale/sapienza/road-safety/teoria/03-data-analysis-methodologies-rs/","tags":["UNI"],"dg-note-properties":{"aliases":null,"Materia":"RS","Tipo":"T","Stato":"🪶🟡 Scrivere","Slide":["[[03 - Data Analysis Methodologies - Slides - RS.pdf]]"],"PDF":null,"Parents":["[[Università/Magistrale/_Sapienza/Road Safety/🦺 Road Safety|🦺 RS]]"],"Children":null,"Siblings":null,"Cover":null,"tags":["UNI"]}}
---

# [[Università/Magistrale/_Sapienza/Road Safety/Teoria/03 - Data Analysis methodologies - RS\|03 - Data Analysis methodologies - RS]]

```table-of-contents
```

TODO:
- Basic statistical concepts
- Contingency table
- Safety performance functions
- Emirical Bayes
- Efficiency Assessment tools for road safety
- Assessment of results


[[Ezra Hauer\|Ezra Hauer]]

## What is safety

Before defining what safety is, we need to define a unit:

Unit:
- A road intersection
- An intersection
- A road user
- A car
- etc.

For example, we can use the number of reported crashes. But, in one location, this number is not very robust. Crashes are pretty rare and only a small number of crashes happen at the same location. 

One method to smooth this out is to calculate the average with all the data available up to a specific year, every year. This way, we get start approaching a specific number that stabilises and measures the safety level. But, this takes many years and we need a way to estimate this value.

The invisible unknown property is $\mu$, the actual value we are looking for. The estimate of this value is $\hat{\mu}$.

How many years should we consider for this? I I use too few years, I get a lot of fake fluctuation.

In general, the recorded number of crashes is not good in safety planning or policies.

```ad-definizione
title: 

The safety property of a unit is "the number of accidents by type and severity, expected to occur on it in a specific period of time"

(Hauer, 1997)

```

The safety of a unit depends on its traits.


**WHAT IS THE LINK BETWEEN SAFETY AND TRAITS?**

A trait is safety-related (s-r) if when it changes, $\mu$ changes.

### Population

We can group units in **population** that share some traits from a population of units. 

#### Parameters of a population

Let $\mu$ be our statistic of interest and $\hat{\mu}$ its estimate. We have:
- $E\{\mu\}$: [[Mean\|Mean]] of $\mu$
- $\sigma\{\mu\}$: [[Standard Deviation\|Standard Deviation]] of $\mu$

### Variation in crash counts

Variation is explained by two different types of factors:
- **Random variation**: variation around a given expected number of crashes
- **Systematic variation**: variations between different types of people, vehicles, conditions: variation explained by some specific factor

Variation must be considered at two critical points in safety analysis:
1. Identifying the best entities for investment
2. Evaluating effectiveness of the action: we might see variation after a change but it may be caused simply by random variation, meaning what we did was useless

### Using the binomial distribution

[[Binomial Distribution\|Binomial Distribution]]

Let's assume we have $n$ cars and I flip a coin: each car can either experience a crash or not. We use the [[Binomial Distribution\|Binomial Distribution]] for this.

We have probability of crash: $p \in [0,1]$

The probability of observing $k$ crashes is:
$$
\mathcal{P}(X = k) =\binom{n}{k} p^{k}(1-p)^{n-k}
$$
- $n:$ the number of vehicles

If I increase the number of trials, and the probability of having a crash is low, then the binomial distribution can be approximated with a [[Poisson Distribution\|Poisson Distribution]]:
- Each trial has 2 possible outcomes: success or failure
- Probability of success is the same at each trial
- The outcome of each trial is independent of the outcome of other trials
- When the number of trials (exposure) goes toward infinity
- ???
Then the binomial distribution approaches the poisson distribution

In the Poisson probability model, the probability:
$$
p(X = x; \mu ) = e^{-\mu}\frac{\mu^{x}}{x!}
$$
❗❗❗❗❗❗❗❗❗❗❗❗
❗❗❗ COMPLETARE ❗❗❗
❗❗❗❗❗❗❗❗❗❗❗❗


```ad-example

Observe 2 crash per week. ASsume Poisson
- What is the probability that in a given week there will be exactly 3 crashes?
- ???


```



### Regression to the mean

❗❗❗❗❗❗❗❗❗❗❗❗
❗❗❗ COMPLETARE ❗❗❗
❗❗❗❗❗❗❗❗❗❗❗❗

See example on slides about San Francisco safety data


#### Statistical modelling in crashes

- **Pure random variation**: Poisson probability law
- **Systematic variation**: multivariate statistical models used to analyse factors that explain systematic variation of the number of crashes


##### Random Variation



## Empirical Bayes

It's a method to control the RTM phenomenon

- Identify hararous road locations
- Evaluating effects of road safety measures in before-after studies
- ???

```ad-example


```

We want to identify locations where expected number of crashes is higher. We need to first estimate this expected level.

❗❗❗❗❗❗❗❗❗❗❗❗
❗❗❗ COMPLETARE ❗❗❗ See data
❗❗❗❗❗❗❗❗❗❗❗❗

4 categories:
- Correct Positives (CP) - Expected and recorded number of crashes is above critical value
- False Positives (FP)
- Correct Negatives (CN) - Expected and recorded number of crashes is below critical value
- False Negative (FN)

$$
sensitivity = \frac{\text{number of CS}}{CS + ???}
$$

???

How can we improve the reliability of the stimate of the expected number of accidents?

EB: formula
A weighted mean of the recorded number of crashes and the normal number of crashes for similar sites.
$$
E(\mu / K) = \alpha E(\mu ) + (1-\alpha)K
$$
with:
$$
\alpha = \frac{1}{1 + \frac{{\rm Var}(\mu)}{{\rm E}(\mu)}}
$$

How to estimate $E(\mu)$ an d$\rm Var (\mu)$?
It can be showsn that:
$$
\begin{align}
E(\mu ) &= E(K) \\
\rm Var(\mu ) &= Var(K) - E(\mu )
\end{align}
$$

two methods:
- sample moments
- method of multivariate regression

## Contingency tables

They help us identify risk factors.

![IMG_0888.jpeg](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Road%20Safety/Teoria/Allegati/IMG_0888.jpeg)
TOTALS: 164100, 412500

To check if seatbelt have an effect, we compare the fatality with and without seatbelt in the real data to what we would expect if it had no effect on safety.

theoretical frequency:
$$
\overline{n}_{ij} = \frac{n_{i0}n_{0j}}{n}
$$

<iframe src="/img/user/Universit%C3%A0/Magistrale/_Sapienza/Road%20Safety/Teoria/Allegati/03%20-%20Data%20Analysis%20Methodologies%20-%20Slides%20-%20RS.pdf" width="100%" height="900px" title="03 - Data Analysis Methodologies - Slides - RS.pdf" style="border:1px solid #ccc;"></iframe>

