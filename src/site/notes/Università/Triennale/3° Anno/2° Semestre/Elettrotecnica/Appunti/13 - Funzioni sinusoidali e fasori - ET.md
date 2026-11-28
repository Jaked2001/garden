---
{"dg-publish":true,"permalink":"/universita/triennale/3-anno/2-semestre/elettrotecnica/appunti/13-funzioni-sinusoidali-e-fasori-et/","tags":["UNI"],"dg-note-properties":{"aliases":null,"Materia":"ET","Tipo":"T","Stato":"🟢 Fatto","Slide":null,"PDF":null,"Parents":["[[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/🔌 Elettrotecnica]]"],"Children":null,"Siblings":null,"tags":["UNI"]}}
---

# [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/13 - Funzioni sinusoidali e fasori - ET\|13 - Funzioni sinusoidali e fasori - ET]]

## Funzione sinusoidale

```ad-definizione
title: Funzione sinusoidale

![[13 - Funzioni sinusoidali e fasori - ET 2024-06-18 18.05.01.excalidraw.png]]
[[13 - Funzioni sinusoidali e fasori - ET 2024-06-19 11.04.55.excalidraw.md|🖋 Edit in Excalidraw]][[13 - Funzioni sinusoidali e fasori - ET 2024-06-19 11.12.07.excalidraw.md|🖋 Edit in Excalidraw]][[13 - Funzioni sinusoidali e fasori - ET 2024-06-19 12.15.16.excalidraw.md|🖋 Edit in Excalidraw]]%%

##### Prodotto per uno scalare

È data una [[#Funzione sinusoidale]]
$$
a(t) = \sqrt{2}A \sin(\omega t+\alpha)
$$
e si vuole trovare
$$
c(t) = ka(t)
$$
in termini fasoriali:

La sinusoide corrisponde al [[#Fasore]]:
$$
\overline{A} = Ae^{j\alpha} = A\cos(\alpha) + jA\sin(\alpha) = \mathcal{Re}_{A} + i\mathcal{Im}_{A}
$$
Dalla formula di $c(t)$ è evidente che:
$$
\overline{C} = k\overline{A}
$$

##### Rapporto

Sono date due [[#Funzione sinusoidale|sinusoidi]]:
$$
\begin{align}
a(t) &= \sqrt{2}A\sin{(\omega t+\alpha)} \\
b(t) &= \sqrt{2}B\sin{(\omega t+\beta)}
\end{align}
$$
e si vuole trovare la sinusoide
$$
c(t) = \frac{a(t)}{b(t)}
$$
Le due sinusoidi corrispondono rispettivamente ai [[#Fasore|fasori]]
$$
\begin{align}
\overline{A} &= Ae^{j\alpha} = A\cos(\alpha) + jA\sin(\alpha) = \mathcal{Re}_{A} + i\mathcal{Im}_{A} \\
\overline{B} &= Be^{j\beta} = B\cos(\beta) + jB\sin(\beta) = \mathcal{Re}_{B} + i\mathcal{Im}_{B}
\end{align}
$$
Sostituendo nell'equazione di $c(t)$ le rispettive quantità fasoriali
$$
\begin{align}
\overline{C} &= \frac{\overline{A}}{\overline{B}} = \\
&= \frac{Ae^{j\alpha}}{Be^{j\beta}} = \\
&= \frac{A}{B}e^{j(\alpha-\beta)} = \\
&= Ce^{j(\alpha-\beta)}
\end{align}
$$
##### Prodotto

Sono date due [[#Funzione sinusoidale|sinusoidi]]:
$$
\begin{align}
a(t) &= \sqrt{2}A\sin{(\omega t+\alpha)} \\
b(t) &= \sqrt{2}B\sin{(\omega t+\beta)}
\end{align}
$$
e si vuole trovare la sinusoide
$$
c(t) = a(t)b(t)
$$
Le due sinusoidi corrispondono rispettivamente ai [[#Fasore|fasori]]
$$
\begin{align}
\overline{A} &= Ae^{j\alpha} = A\cos(\alpha) + jA\sin(\alpha) = \mathcal{Re}_{A} + i\mathcal{Im}_{A} \\
\overline{B} &= Be^{j\beta} = B\cos(\beta) + jB\sin(\beta) = \mathcal{Re}_{B} + i\mathcal{Im}_{B}
\end{align}
$$
Sostituendo nell'equazione di $c(t)$ le rispettive quantità fasoriali
$$
\begin{align}
\overline{C} &= \overline{A}\cdot\overline{B} = \\
&= Ae^{j\alpha}\cdot Be^{j\beta} = \\
&= ABe^{j(\alpha+\beta)} = \\
&= Ce^{j(\alpha+\beta)}
\end{align}
$$

Il prodotto di 2 fasori è dato da un [[#Fasore]] che ha per [[#Valore efficace]] il prodotto dei valori efficaci dei due fasori iniziali e per fase la somma delle fasi:
$$
\overline{A}\cdot\overline{B} = ABe^{j(\alpha+\beta)}
$$
##### Derivazione

È data una [[#Funzione sinusoidale]]
$$
a(t) = \sqrt{2}A \sin(\omega t+\alpha)
$$
e si vuole trovare
$$
c(t) =  \frac{d}{dt}a(t)
$$
Derivando l'espressione di $a(t)$
$$
\begin{align}
c(t) &= \frac{d}{dt}a(t) = \\
&= \sqrt{2}A\omega \cos(\omega t+\alpha) = \\
&= \sqrt{2}A\omega \sin\left( \omega t+\alpha + \frac{\pi}{2} \right)
\end{align}
$$
che, ricordando l'espressione [[#Fasore|fasoriale]] di $a(t)$:
$$
\overline{A} = Ae^{j\alpha}
$$
si può riscrivere:
$$
\overline{C} = \omega  Ae^{j\left( \alpha+ \frac{\pi}{2} \right)}
$$
che, facendo alcuni semplici passaggi:
$$
\begin{align}
\overline{C} &= \omega  Ae^{j\left( \alpha+ \frac{\pi}{2} \right)} = \\
&= \omega A e^{j\alpha}e^\frac{j\pi}{2}= \\
&= \omega A e^{j\alpha}j= \\
&= j\omega \overline{A}
\end{align}
$$
```ad-teo
title: Derivazione di un fasore

Derivare un [[#Fasore]] corrisponde quindi a moltiplicarlo per la quantità $j\omega$.
$$
\frac{d}{dt}\overline{A} = j\omega\overline{A}
$$


```

##### Integrazione

```ad-teo
title: Ingegrazione di un fasore

Analogamente a quanto visto per la [[#Derivazione]], l'integrazione di un [[#Fasore]] si può ottenere semplicemente dividendolo per la quantità $j\omega$:
$$
\int \overline{A} \, dt  = \frac{\overline{A}}{j\omega}
$$

```
