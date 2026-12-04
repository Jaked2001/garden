---
{"dg-publish":true,"permalink":"/universita/magistrale/sapienza/transport-infrastructure/teoria/06-cross-section-and-sight-distance-ti/","tags":["UNI"],"dg-note-properties":{"aliases":null,"Materia":"TI","Tipo":"T","Stato":"🟠 Studiare","Slide":["[[06 - Cross section & Sight distances - Slides - TI.pdf]]"],"PDF":null,"Parents":["[[Università/Magistrale/_Sapienza/Transport Infrastructure/🛣️ Transport Infrastructures|🛣️ TI]]"],"Children":null,"Siblings":null,"Cover":null,"tags":["UNI"]}}
---

# [[Università/Magistrale/_Sapienza/Transport Infrastructure/Teoria/06 - Cross section & Sight distance - TI\|06 - Cross section & Sight distance - TI]]

```table-of-contents
```

## Cross section


Cross section is a section on the vertical direction of the road axis. It's composed of the driving area for traffic and ???

The basic elements of a cross section are:

![Screenshot 2026-04-10 at 15.09.33.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Allegati/Screenshot%202026-04-10%20at%2015.09.33.png)

Main elements:
- **Carriageway**: the area where vehicles are allowed to drive
	- In rural roads, shoulder are quite wide and are considered emergency lanes, used for emergency vehicles or emergency stops
- **Median**
- **Shoulder**
- **Road** side
	- Includes **shoulder**
- **Right of way**: the width of the land acquired to build the road


For urban roads:

![Screenshot 2026-04-10 at 15.09.55.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Allegati/Screenshot%202026-04-10%20at%2015.09.55.png)


If a road is raised over the ground level we also have the **embankment**.

Usually, cutting slope is a 1:1 ratio. For embankment it's usually 3:2 (3 horizontal, 2 vertical).

Following are two examples of rural roads. On the left, one using rigid pavement (concrete blocks), while on the right a classic flexible pavement (with asphalt, binder, etc.)

![Screenshot 2026-04-10 at 15.22.10.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Allegati/Screenshot%202026-04-10%20at%2015.22.10.png)

Types of curbs:

![Screenshot 2026-04-10 at 15.38.00.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-04-10%20at%2015.38.00.png)



![Screenshot 2026-04-10 at 15.49.32.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-04-10%20at%2015.49.32.png)



![Screenshot 2026-04-10 at 15.56.47.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-04-10%20at%2015.56.47.png)

For a cutting section we have 3 types of drains

![Screenshot 2026-04-10 at 16.06.59.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-04-10%20at%2016.06.59.png)

- **Roadside drain**: collects water from the road
- **Bench drain**: collects water coming from the slope
- **Intercept drain**: prevents environment water to get into the cutting section


![Screenshot 2026-04-10 at 16.08.07.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-04-10%20at%2016.08.07.png)

For hill road section we apply cut and fill:

![Screenshot 2026-04-10 at 16.10.24.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Allegati/Screenshot%202026-04-10%20at%2016.10.24.png)

## Sight distances

Design speed is the main element in defining the alignment of a road.

### Field of vision

It's the space that seen by a person while driving at different speeds. With incrsasing speeds, the field of vision is reduced.

![Screenshot 2026-04-10 at 16.42.03.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-04-10%20at%2016.42.03.png)

### Available sight distance

The distance from which we can see an object of height $h_{2}$ while driving on a road from a certain height (height of the driver) $h_{1}$. The heights are:
$$
\begin{align}
h_{1} &= 1.10 \,\rm m \\
h_{2} &= 0.10\,\rm m
\end{align}
$$
```ad-definizione
title: Sight distance

The **sight distance** is length of the road that a driver from a height $h_1$ can see an object of height $h_2$. To define the sight distance one must connect the driver with the object with a straight line.

```

Sight distance needs to take into account both the [[Università/Magistrale/_Sapienza/Transport Infrastructure/Teoria/03 - Horizontal Alignment - TI\|horizontal alignment]] and the [[Università/Magistrale/_Sapienza/Transport Infrastructure/Teoria/05 - Vertical Alignment - TI\|vertical alingment]].

### Stopping sight distance

The stopping sight distance is the distance from which a driver can effectivly see an object on the road and stop before hitting it.

![Screenshot 2026-04-10 at 16.50.08.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-04-10%20at%2016.50.08.png)

The stopping sight distance is calculated as:
$$
D_{S} = D_{R} + D_{B}
$$

where:
- $D_{R} = \tau*v:$ Reaction distance - distance travelled in reaction time
- $D_{B}:$ Stopping distance - distance travelled from beginning of braking manoeuvre to the stoped vehicle

$$
\begin{align}
D_{S} &= D_{R} + D_{B} = \\
&= v \tau + \frac{1}{3.6^{2}} \int\limits_{0}^{V} \frac{V}{g\left[ f_{l}(V) \pm \frac{i}{100} \right] + \frac{R_{\alpha}(V)}{m}} \, dV
\end{align}
$$
where:
- $\tau = 2.8-0.01v:$ reaction time
- $f_{l}(V):$ longitudinal coefficient of friction as a function of speed
- the integral is calculating the distance needed for a vehicle to go from speed $V$ to speed $0$.

Since it is hard to apply the integral, the italian guidelines provide some diagrams to calculate these values

![Screenshot 2026-04-10 at 16.59.48.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-04-10%20at%2016.59.48.png)

#### Sight distance on horizontal curves


