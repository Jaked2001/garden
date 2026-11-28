---
{"dg-publish":true,"permalink":"/universita/magistrale/1-anno/2-semestre/travel-demand-and-behavioural-modeling/notes/00-intro-to-subject-tdbm/","tags":["UNI"],"dg-note-properties":{"aliases":null,"Materia":"TDBM","Tipo":"T","Stato":"🟢 Fatto","Slide":["[[0 - Intro to the subject - TDBM.pdf]]"],"PDF":null,"Parents":["[[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/🧠 Travel Demand & Behavioural Modeling|🧠 TDBM]]"],"Children":null,"Siblings":null,"tags":["UNI"]}}
---

# [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM\|00 - Intro to subject - TDBM]]

```table-of-contents
```

In this course we will study the UTP ([[Urban Transportation Planning\|Urban Transportation Planning]]) 4 stage framework:
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#1 - Data Collection\|#1 - Data Collection]]
1. [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#2 - Modeling\|#2 - Modeling]]
2. [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#3 - Forecasting\|#3 - Forecasting]]
3. [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#4 - Evaluation\|#4 - Evaluation]]

## Classic 4 stage framework

The classic 4 stage framework is also called **trip-based approach**. This is because it relies trip as unit of analysis. This approach is described in the following paragraph but is becoming more and more limited in the ability to model people mobility as it cannot account for [[Intermodality\|Intermodality]] (using more than one mode of transportation for one trip). Therefore, a new approach has been proposed and is gaining popularity: the [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#Activity-based modeling\|#Activity-based modeling]].

As the name suggests, the framework is made of 4 stages:
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#1 - Data Collection\|#1 - Data Collection]]
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#2 - Modeling\|#2 - Modeling]]
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#3 - Forecasting\|#3 - Forecasting]]
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#4 - Evaluation\|#4 - Evaluation]]


### 1 - Data Collection

This is the first stage of the UTP  4 stage framework. 

At this stage we need:
- Socio-economic and land use data
- Define [[Transport Analysis Zones\|Transport Analysis Zones]] (see [[Università/Triennale/3° Anno/1° Semestre/Tecnica ed Economia dei Trasporti/Appunti/08. Studio della domanda di trasporto#Zonizzazione\|zonizzazione]])
- Define transportation infrastructure (network)

All the data that is available needs to be grouped by TAZ

### 2 - Modeling

In the modeling stage, we apply a **4 steps modeling process** (see also: [[Università/Triennale/3° Anno/1° Semestre/Tecnica ed Economia dei Trasporti/Appunti/08. Studio della domanda di trasporto#Modello a 4 stadi\|modello a 4 stadi]]). This is actually the union of 4 models that describe different aspects of transportation:
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#I - Trip generation\|#I - Trip generation]]
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#II - Trip Distribution\|#II - Trip Distribution]]
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#III - Mode choice\|#III - Mode choice]]
- [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#IV - Route choice\|#IV - Route choice]]

```ad-warning
title: Purpose

In the modeling stage we also need to account for the **purpose** of a trip. This is usually done evaluating the 4 steps for each and every purpose.

For example, we will have Generation, Distribution, Mode choice and Route choice for school trips, for work trips, for leisure trips, and so on...

```

The results of this model will go into an OD matrix (see [[Università/Triennale/3° Anno/1° Semestre/Tecnica ed Economia dei Trasporti/Appunti/08. Studio della domanda di trasporto#Matrice origine destinazione\|matrici origine-destinazione]]). To be precise, they will go into a set of OD matrixes, one for each purpose.
$$
\begin{array}{cccc|c}
d_{11} & d_{12}  & \cdots & d_{1n} & \boldsymbol{P_{1}} \\
d_{21} & d_{22}  & \cdots & d_{2n} & \boldsymbol{P_{2}} \\
\vdots & \vdots  & d_{ij} & \vdots & \vdots\\
d_{n1} & d_{n2}  & \cdots & d_{nn} & \boldsymbol{P_{n}} \\
\hline
\boldsymbol{A_{1}} & \boldsymbol{A_{2}} & \cdots & \boldsymbol{A_{n}}
\end{array}
$$
where:
- $d_{ij}:$ number of trips from TAZ $i$ to TAZ $j$
- $P_{i}:$ tot number of trips generated by TAZ $i$
	- It's the sum of the colums
- $A_{i}:$ tot number of trips attracted by TAZ $j$
	- It's the sum of the rows
- $n:$ tot number of TAZs

#### I - Trip generation

In trip distribution, we model the total trip *Production* ($P$) and *Attraction* ($A$) of each [[Transport Analysis Zones\|TAZ]]. These numbers are known as [[Marginal totals\|Marginal totals]].

This is done usually through linear regression models. We will obtain (for origin $i$ or destination $j$):
- $P_{i} = f(\text{pop, land use, job places})$
- $A_{j} = f(\text{pop, land use, job places})$

After this step, we have models for real $P$ and $A$ and for predicted values, $\hat{P}$ and $\hat{A}$. We need to fill the $ij$ entries of the matrix.

Trip generation is addressed in details in [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/03 - Trip generation modeling - TDBM\|03 - Trip generation modeling - TDBM]].

#### II - Trip distribution

In this step we fill in every $ij$ entry of the OD matrix. We are also able, in this process, to predict the demands for future years, once a model has been validated in the present.

In short, with this step we obtain the cumulated values (by mode and route) for $d_{ij}$ in the matrix
$$
\begin{array}{cccc|c}
d_{11} & d_{12}  & \cdots & d_{1n} & \boldsymbol{P_{1}} \\
d_{21} & d_{22}  & \cdots & d_{2n} & \boldsymbol{P_{2}} \\
\vdots & \vdots  & d_{ij} & \vdots & \vdots\\
d_{n1} & d_{n2}  & \cdots & d_{nn} & \boldsymbol{P_{n}} \\
\hline
\boldsymbol{A_{1}} & \boldsymbol{A_{2}} & \cdots & \boldsymbol{A_{n}}
\end{array}
$$

This step is addressed in details in [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/04 - Trip Distribution Modeling - TDBM\|04 - Trip Distribution Modeling - TDBM]].


#### III - Mode choice

In this step we model how many trips from $i$ to $j$ are made made using mode $k$. We get from a unique matrix a set of k matrixes for each and every mode.

![00 - Intro to subject - TDBM 2025-02-19 11.13.51.excalidraw.png](/img/user/Universit%C3%A0/Magistrale/1%C2%B0%20Anno/2%C2%B0%20Semestre/Travel%20Demand%20&%20Behavioural%20Modeling/Notes/Allegati/00%20-%20Intro%20to%20subject%20-%20TDBM%202025-02-19%2011.13.51.excalidraw.png)


#### IV - Route choice

This is the assignment step where we start from a network and matrixes and we assign each trip to a specific route, combining road paths to Public Transportation.

### 3 - Forecasting

The stage 3 includes the forecasting in the future of demand, according to new land use and/or changes in the Transport System

### 4 - Evaluation

The stage 4 includes the evaluation of every scenario and alternatives

## Activity-based modeling

This is an alternative approach from the [[Università/Magistrale/1° Anno/2° Semestre/Travel Demand & Behavioural Modeling/Notes/00 - Intro to subject - TDBM#Classic 4 stage framework\|#Classic 4 stage framework]], where the base unit of analysis is shifted from the trip and the **person** becomes the center of the modeling. In this approach we basically consider the whole day of a person and all the activity they do

![Schermata 2025-02-19 alle 11.23.43.png](/img/user/Universit%C3%A0/Magistrale/1%C2%B0%20Anno/2%C2%B0%20Semestre/Travel%20Demand%20&%20Behavioural%20Modeling/Notes/Allegati/Schermata%202025-02-19%20alle%2011.23.43.png)

The basic approach still remains valid. We still use OD matrices and the zoning system ([[Transport Analysis Zones\|TAZ]]).
