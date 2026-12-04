---
{"dg-publish":true,"permalink":"/universita/magistrale/sapienza/transport-infrastructure/teoria/02-level-of-service-los-ti/","tags":["UNI"],"dg-note-properties":{"aliases":null,"Materia":"TI","Tipo":"T","Stato":"🟠 Studiare","Slide":["[[02 - Level of Service - Slides - TI.pdf]]"],"PDF":null,"Parents":["[[Università/Magistrale/_Sapienza/Transport Infrastructure/🛣️ Transport Infrastructures|🛣️ TI]]"],"Children":null,"Siblings":null,"Cover":null,"tags":["UNI"]}}
---

# [[Università/Magistrale/_Sapienza/Transport Infrastructure/Teoria/02 - Level Of Service (LOS) - TI\|02 - Level Of Service (LOS) - TI]]

```table-of-contents
```



## Foundations

### Functional Models

```ad-definizione
title: Functional models

**Functional models** are Mathematical and conceptual frameworks used to evaluate the operational performance of transport infrastructure under various conditions

```


#### Applications

- Design
	- Determining appropriate lane configurations, geometries, and intersection designs
- Planning
	- Forecasting future needs and prioritising infrastructure investments
- Operational Assessment
	- Evaluating existing facility performance and identifying bottlenecks
- Infrastructure upgrading
	- Justifying improvement projects and measuring post-implementation benefits

#### Highway Capacity Manual

[[Highway Capacity Manual\|Highway Capacity Manual]]

### Capacity

```ad-definizione
title: Capacity

Capacity is the maximum hourly flow rate expected to pass a point or uniform section under given roadway, traffic, and control conditions

```

![02 - Level Of Service (LOS) - TI 2026-03-06 15.11.45.excalidraw.png](/img/user/Excalidraw/02%20-%20Level%20Of%20Service%20(LOS)%20-%20TI%202026-03-06%2015.11.45.excalidraw.png)
[[Excalidraw/02 - Level Of Service (LOS) - TI 2026-03-06 15.11.45.excalidraw\|🖋 Edit in Excalidraw]]%%

![Screenshot 2026-03-06 at 15.40.01.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Allegati/Screenshot%202026-03-06%20at%2015.40.01.png)


![Screenshot 2026-03-06 at 15.41.03.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Allegati/Screenshot%202026-03-06%20at%2015.41.03.png)

##### Generalised speed-flow curves and model types

We can try to define mathematical models starting from the empirical data.

Empirical data scatter:
Real world traffic data shows significant scatter around average relationships due to driver behaviour variations, weather, incidents, and vehicle mix

Regression curve:
Statistical best-fit line through observed data points. Represents average conditions for a given facility type

To build these models, boundary conditions and parameters are needed:
- $FFS:$ Free flow speed
- $Q_{max}:$ Capacity flow
- $D_{opt}:$ Optimal density
- $D_{jam}:$ Jam density


##### Ideal conditions definition

###### General conditions

- Good weather
- Good pavement
- No incidents
- Familiar Drivers

###### Geometric conditions

- Level terrain
- Lane width > 3.60 m
- Lateral clearance $\ge$ 1.80 m
- No access points
- Design Speed $\ge$ 100 km/h

###### Traffic conditions

Traffic stream consists exclusively of passenger cars - no trucks, buses, RVs, or other heavy vehicles

Heavy vehicles have different acceleration, deceleration, and size characteristics that reduce capacity. PCE factors account for these effects

##### Non-ideal conditions

Non-ideal conditions reduce both free-flow speed and capacity. The speed-flow curve shifts downward, resulting in lower maximum flow rates

![Screenshot 2026-03-06 at 15.52.06.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Allegati/Screenshot%202026-03-06%20at%2015.52.06.png)

![Screenshot 2026-03-06 at 15.53.42.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Allegati/Screenshot%202026-03-06%20at%2015.53.42.png)

#### Passenger Car Equivalents (PCE)

Passenger Car Equivalent (PCE) is the number of passenger cars that would have the same impact on traffic flow as one heavy vehicle under specified conditions.

$$
f_{HV} = \frac{1}{[1 + P_{T}(E_{T}-1) + P_{R}(E_{R}-1)]}
$$
- $f_{HV}:$ heavy veh factor
- $E_{T}:$ PCE for trucks
- $E_{R}:$ PCE for RVs
- $P_{T}:$ proportion of trucks
- $P_{R}:$ proportion of RVs


![Screenshot 2026-03-06 at 15.55.57.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Allegati/Screenshot%202026-03-06%20at%2015.55.57.png)

![Screenshot 2026-03-06 at 16.00.08.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Screenshot%202026-03-06%20at%2016.00.08.png)
#### Practical design implications

Design capacity ≠ theoretical maximum. Engineers must account for real-world conditions through systematic adjustment procedures.

- Apply Correction Coefficients Identify all non-ideal conditions and select appropriate adjustment factors ($f_{HV}, f_{p}, f_{G}$)
- Estimate Adjusted Capacity Calculate $C_{adj} = C_{base} \cdot f_{HV} \cdot f_{p} \cdot f_{G}$
- Determine Expected LOS Calculate Q/C ratio and determine LOS using density thresholds
- Iterate Design Modify geometry, lanes, or alignment to achieve target LOS


## Level of service - Design applications

HCM defines LOS for roads primarily based on density (passenger cars per mile per lane), unlike other facility types that may use speed or delay.

$$
D = \frac{Q}{V}
$$
Why density:
- It reflects veh spacing and proximity
- Indicates interaction intensity
- Measures maneouver freedom
- Better predictor than speed alone

![Screenshot 2026-03-06 at 16.28.32.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Allegati/Screenshot%202026-03-06%20at%2016.28.32.png)

From the graph, density derivation:
$$
\begin{align}
\tan \alpha &= \frac{Q}{V} \\
&= \frac{Q\times T}{V \times t} =  \\
&= ...
\end{align}
$$

![Screenshot 2026-03-06 at 16.32.11.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Screenshot%202026-03-06%20at%2016.32.11.png)


![Screenshot 2026-03-06 at 16.33.01.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Teoria/Allegati/Allegati/Screenshot%202026-03-06%20at%2016.33.01.png)

### Why LOS C-D for design?

A and B are very expensive.

C and D have the best value for money

E and F are bad, operating over capacity



