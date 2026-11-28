---
{"dg-publish":true,"permalink":"/condensatore/","tags":["UNI"],"dg-note-properties":{"aliases":null,"Tipo":"T","Parents":["[[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/🔌 Elettrotecnica]]","[[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/09 - Fenomeni dielettrici e condensatore - ET]]"],"Children":null,"Siblings":null,"tags":["UNI"]}}
---

# [[Condensatore\|Condensatore]]

![Condensatore 2024-06-18 16.47.59.excalidraw.png](/img/user/Excalidraw/Condensatore%202024-06-18%2016.47.59.excalidraw.png)
[[Excalidraw/Condensatore sinusoidale.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/Condensatore 2024-06-20 14.29.31.excalidraw\|🖋 Edit in Excalidraw]]%%

Si osservi che la tensione e la corrente sono legate dal prodotto
$$
X_{C} =- \frac{1}{\omega C}
$$
che viene definito [[Condensatore#Reattanza capacitiva\|#Reattanza capacitiva]]

La [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/14 - Reti in regime sinusoidale - ET#Potenza istantanea\|potenza istantanea]] assorbita è sinusoidale di ampiezza $VI$. In un quarto di periodo è positiva e da luogo a lavoro assorbito immagazzinato in forma di energia capacitiva: $w_{C}(t) = C \frac{v^{2}}{2}$ che viene poi restituita nel quarto di periodo successivo.

Il [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/14 - Reti in regime sinusoidale - ET#Fattore di potenza\|fattore di potenza]] $\cos(\varphi) = 0$ è nullo e quindi [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/14 - Reti in regime sinusoidale - ET#Potenza attiva - reale\|potenza attiva]] assorbita $P=0$
$$
P= 0 \qquad Q=-A = -VI = X_{C}I^{2}
$$

___

Il condensatore in regime sinusoidale può essere descritto anche facendo riferimento alle grandezze [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/13 - Funzioni sinusoidali e fasori - ET#Fasore\|fasoriali]].
$$
\begin{align}
i(t) &\Longrightarrow \overline{I} = Ie^{j\beta} \\
v(t) &\Longrightarrow \overline{V} = Ve^{j\alpha}
\end{align}
$$
Il rapporto tra i fasori vale:
$$
\frac{\overline{V}}{\overline{I}} = \frac{V}{I}e^{j\varphi} = \frac{V}{I}e^{-j \frac{\pi}{2}} = -j \frac{1}{\omega C} = j X_{C}
$$

Pertanto, in termini fasoriali, è vera la relazione:
$$
\overline{V} = jX_{C}\overline{I}
$$
immaginario puro

### Reattanza capacitiva

```ad-definizione
title: Reattanza capacitiva ($X_{C}$)

La reattanza induttiva è definita come il prodotto
$$
X_{C} = - \frac{1}{\omega C} \qquad \rm [F^{-1}s] = [\Omega]
$$
e ha unità di misura omogenee con quella della [[04 - Fenomeni di conduzione e resistori - ET#Resistenza elettrica|resistenza]].

```


