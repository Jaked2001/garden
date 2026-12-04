---
{"dg-publish":true,"permalink":"/universita/magistrale/sapienza/road-safety/teoria/surrogate-road-safety-indicators/","tags":["UNI"],"dg-note-properties":{"aliases":null,"Materia":"RS","Tipo":"T","Stato":"🪶 Scrivere","Slide":null,"PDF":null,"Parents":["[[Università/Magistrale/_Sapienza/Road Safety/🦺 Road Safety]]"],"Children":null,"Siblings":null,"Cover":null,"tags":["UNI"]}}
---

# [[Università/Magistrale/_Sapienza/Road Safety/Teoria/Surrogate road safety indicators\|Surrogate road safety indicators]]

```table-of-contents
```

## Time-to-collision


<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="/time-to-collision-ttc/" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">




# [[Time-To-Collision (TTC)\|Time-To-Collision (TTC)]]

```ad-definizione
title: Time To Collision (TTC)

The time that remains until a collision between two vehicles would have occured if the collision course and speed difference are maintained ([a time-based analysis of read user behaviour in normal and critical encounters](https://resolver.tudelft.nl/uuid:8fb40be7-fae1-4481-bc37-12a7411b85c7))

**TTC** is the time until a colllision between the vehicles would occur if they kept their present course at their present rates ([[Intersection Safety Assessment Using Video-Based Traffic Conflict Analysis - The Case Study of Thailand]])
```


Source: 
- 

$$
TTC_{i}(t) = \frac{X_{i-1}(t)-X_i(t)-l_{i}}{V_{i}(t)-V_{i-1}(t)}
$$
where:
- $X_{i}(t):$ Position of vehicle $i$
- $X_{i-1}(t)-X_{i}(t):$ Relative distance
- $V_{i}(t):$ Speed of vehicle $i$
- $V_{i}(t)-V_{i-1}(t):$ Relative speed
- $l_{i}:$ Length of vehicle $i$

If I understand correctly, this is defined at any point in space-time (even if the objects are not on collision course, but are tracing conflicting trajectories). The minumum value of $TTC$ calculated is $TTC_{min}$. 
If the vehicles are on a collision course, the last value of $TTC$ calculated before an evasive action is the $TA$ ([[Time To Accident (TA)\|Time To Accident (TA)]]).
- [?] Can TTC decrease and increase in an event before an evasive action is taken?

([[Università/Magistrale/Master Thesis/Literature/Intersection Safety Assessment Using Video-Based Traffic Conflict Analysis - The Case Study of Thailand\|Intersection Safety Assessment Using Video-Based Traffic Conflict Analysis - The Case Study of Thailand]]) defines TTC as:
$$
TTC = \frac{S}{CS}
$$
where:
- $S:$ conflict distance - relative distance from the position of vehicle taking the evasive action to the potential conflict point
- $CS:$ conflict speed - speed of the relevant vehicle while taking the evasive action

TTC = 0 --> the vehicles have collided

```ad-example

Car travelling at 90km/h (25 m/s). Approaching a truck at 36 km/h (10 m/s). Distance is 50 m. 

$\Delta v = 15 \frac{m}{s}$
$$
TTC = \frac{D}{\Delta v} = \frac{50}{15} = 3.3 \rm{s}
$$

```



## Critical TTC values

Generally, TTC lower than the perception and reaction time should be considered unsafe ([[Università/Magistrale/Master Thesis/Literature/Application of proximal surrogate indicators for safety evaluation - A review of recent developments and research needs\|Application of proximal surrogate indicators for safety evaluation - A review of recent developments and research needs]])

![Screenshot 2026-02-11 at 12.25.29.png](/img/user/allegati/Screenshot%202026-02-11%20at%2012.25.29.png)

Thresholds values according to [[Università/Magistrale/Master Thesis/Literature/Intersection Safety Assessment Using Video-Based Traffic Conflict Analysis - The Case Study of Thailand\|Intersection Safety Assessment Using Video-Based Traffic Conflict Analysis - The Case Study of Thailand]]

![Screenshot 2026-02-12 at 11.35.31.png](/img/user/allegati/Screenshot%202026-02-12%20at%2011.35.31.png)



</div></div>



## Time-to-accident (TA)


<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="/time-to-accident-ta/" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">




# [[Time To Accident (TA)\|Time To Accident (TA)]]

```ad-definizione
title: Time To Accident (TA)

**TA** is the time that remains to an accident from the moment that one of the road users starts an evasive action, if they had continued with unchanged speed and directions

```

Source: 
- [[Università/Magistrale/Master Thesis/Literature/The Swedish Traffic Conflict Technique - observer's manual\|The Swedish Traffic Conflict Technique - observer's manual]]

It's used to determine the scale of conflict.

The desired TA is 1.5s in urban areas or serious conflict, and lower than 1.5 for rural areas where speed is higher.

$$
TA = \frac{D_{c}}{V_{c}}
$$
- $D_{c}:$ Distance to collision
- $V_{c}:$ Conflicting speed

</div></div>


## Risk of Conflicts (ROC)


<div class="transclusion internal-embed is-loaded"><div class="markdown-embed">




# [[Risk of Conflict (ROC)\|Risk of Conflict (ROC)]]



```ad-definizione
title: Risk of Conflict (ROC)

The **Risk of Conflict (ROC)** is the conflict rate between the number of conflicts at risk and number of all intersections (of two vehicles) during the same period. 

In other words, it is the risk for an interaction (of two vehicles) to develop into a conflict at risk.

$$
ROC = \frac{N_{H} + N_{M} + N_{L}}{N}
$$

where:
- $N_{H}, N_{M}, N_{L}:$ number of High-risk, Medium-risk, Low-risk conflicts, respectively
- $N:$ Number of all conflicts (both at risk and non-risk)
```

From: [[Università/Magistrale/Master Thesis/Literature/Intersection Safety Assessment Using Video-Based Traffic Conflict Analysis - The Case Study of Thailand\|Intersection Safety Assessment Using Video-Based Traffic Conflict Analysis - The Case Study of Thailand]]

</div></div>


## Severity

