---
{"dg-publish":true,"permalink":"/universita/magistrale/sapienza/transport-infrastructure/teoria/03-horizontal-alignment-ti/","tags":["UNI"],"dg-note-properties":{"aliases":["horizontal alignment"],"Materia":"TI","Tipo":"T","Stato":"🟠 Studiare","Slide":["[[03 - Horizontal alignment - Slides - TI.pdf]]"],"PDF":null,"Parents":["[[Università/Magistrale/_Sapienza/Transport Infrastructure/🛣️ Transport Infrastructures|🛣️ TI]]"],"Children":null,"Siblings":null,"Cover":null,"tags":["UNI"]}}
---

# [[Università/Magistrale/_Sapienza/Transport Infrastructure/Teoria/03 - Horizontal Alignment - TI\|03 - Horizontal Alignment - TI]]

```table-of-contents
```

3 types of curves:
- Straight lines
- Clothoids
- Circular arcs


## Road Alignment


Road alignment is a 3d problem

On road design, we usually have several steps:
We start from a map of several elements (rivers, buildings, etc.). We need to consider the elevation. We start from the horizontal alingment. We project the road axis on the x-y plane and study where a road can pass.

![03 - Road Alignment - TI 2026-03-13 14.30.40.excalidraw.png](/img/user/Excalidraw/03%20-%20Road%20Alignment%20-%20TI%202026-03-13%2014.30.40.excalidraw.png)
[[Excalidraw/03 - Road Alignment - TI 2026-03-13 16.23.21.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/03 - Road Alignment - TI 2026-03-13 17.17.19.excalidraw\|🖋 Edit in Excalidraw]]%%

We need to always create transitions between curves and slopes:

![Screenshot 2026-03-13 at 17.18.50.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-03-13%20at%2017.18.50.png)

**Transition curves**:
- Basket curve
- Parabola
- Sine line
- Steering wheel curve
- Clothoids

The clothoid:

![Screenshot 2026-03-13 at 17.20.29.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Screenshot%202026-03-13%20at%2017.20.29.png)

There is also a **shape parameter**, but that's always equal to 1.

For the clothoid, we need the **scale parameter**

Hp:
$A:$ scale parameter
$$
\begin{align}
L_{cl} = \frac{A^{2}}{R} \\
\tau = \frac{A^{2}}{2R^{2}} \\
\Delta R = \frac{A^{4}}{24R^{3}} \\
y_{m} = R + \Delta R \\
x_{m} \sim \frac{L_{cl}}{2} \\
T_{tot} = x_{m} + y_{m} \frac{\tan\gamma}{2}  \\
\gamma = \tau_{1} + \alpha + \tau_{2}
\end{align}
$$

! If a clothoid is in between circular arcs, then the length is:
$$
L_{cl} = \frac{A^{2}}{R_{1}} - \frac{A^{2}}{R_{2}}
$$
 
![Screenshot 2026-03-13 at 17.30.13.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Allegati/Screenshot%202026-03-13%20at%2017.30.13.png)

$\Delta R$ is needed because, if we tried to build a circle arc tangent to the straight, it would not be tangent to the clothoid.

For the scale parameter, we need to ensure that it verifies 3 conditions:

![Screenshot 2026-03-13 at 17.37.59.png](/img/user/Universit%C3%A0/Magistrale/_Sapienza/Transport%20Infrastructure/Assginments/Allegati/Allegati/Screenshot%202026-03-13%20at%2017.37.59.png)

❗❗❗❗❗❗❗❗❗❗❗❗
❗❗❗ COMPLETARE ❗❗❗ see other pictures
❗❗❗❗❗❗❗❗❗❗❗❗








