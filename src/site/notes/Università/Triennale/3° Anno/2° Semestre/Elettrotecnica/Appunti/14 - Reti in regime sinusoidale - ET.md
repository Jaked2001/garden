---
{"dg-publish":true,"permalink":"/universita/triennale/3-anno/2-semestre/elettrotecnica/appunti/14-reti-in-regime-sinusoidale-et/","tags":["UNI"],"dg-note-properties":{"aliases":["14 - Reti in regime sinusoidale","Reti in regime sinusoidale"],"Materia":"ET","Tipo":"T","Stato":"🪶🟡 Scrivere","Slide":null,"PDF":null,"Parents":["[[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/🔌 Elettrotecnica]]"],"Children":null,"Siblings":null,"tags":["UNI"]}}
---

# [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/14 - Reti in regime sinusoidale - ET\|14 - Reti in regime sinusoidale - ET]]

## Regime sinusoidale

Una [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/03 - Introduzione allo studio delle reti elettriche - ET#Rete elettrica\|rete elettrica]] si dice che lavora in regime sinusoidale quando *tutte* le tensioni e *tutte* le correnti variano nel tempo come [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/13 - Funzioni sinusoidali e fasori - ET#Funzioni sinusoidali isofrequenziali\|sinusoidi isofrequenziali]].

Possono essere analizzate con metodi molto simili a quelli usati per le reti in regime stazionario. Ammesso che tutte le equazioni descrittive siano equazioni differenziali lineari alle derivate parziali valgono il principio di sovrapposizione degli effetti e i metodi che ne derivano.

## Bipolo in regime sinusoidale e potenza

#UNI/ET/Domanda 

### Tensione, corrente e sfasamento

Si consideri un generico [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/03 - Introduzione allo studio delle reti elettriche - ET#Bipolo\|bipolo]] in [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/14 - Reti in regime sinusoidale - ET#Regime sinusoidale\|#Regime sinusoidale]] applicando una [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/03 - Introduzione allo studio delle reti elettriche - ET#Convenzioni per tensione e corrente su un bipolo\|convenzione a scelta]].

![14 - Reti in regime sinusoidale - ET 2024-06-19 17.53.51.excalidraw.png\|450](/img/user/Excalidraw/14%20-%20Reti%20in%20regime%20sinusoidale%20-%20ET%202024-06-19%2017.53.51.excalidraw.png)
[[Excalidraw/14 - Reti in regime sinusoidale - ET 2024-06-19 17.59.46.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Reti in regime sinusoidale - ET 2024-06-19 18.08.25.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Reti in regime sinusoidale - ET 2024-06-20 15.18.32.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Reti in regime sinusoidale - ET 2024-06-20 15.18.32.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Serie RL - ET 2024-06-26 11.58.35.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Reti in regime sinusoidale - ET 2024-06-26 12.06.53.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Serie RLC.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Reti in regime sinusoidale - ET 2024-06-21 18.40.54.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Serie RLC comportamento Ohmico-Induttivo - ET 2024-06-27 12.05.08.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Serie RLC comportamento Ohmico-Capacitivo - ET 2024-06-27 12.22.03.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Serie RLC Comportamento in risonanza - ET 2024-06-27 12.28.00.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Reti in regime sinusoidale - ET 2024-06-21 18.28.02.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Rifasamento - rete RL - ET 2024-06-27 17.48.52.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Rifasamento - Serie RL - Diagramma fasoriale - ET 2024-06-27 18.01.37.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Rifasamento con condensatore - ET 2024-06-27 18.14.42.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/14 - Rifasamento con condensatore - Diagramma fasoriale - ET 2024-06-27 18.19.51.excalidraw\|🖋 Edit in Excalidraw]][[Excalidraw/Induttore 2024-06-22 11.42.03.excalidraw\|🖋 Edit in Excalidraw]]%%

Gli induttori in figura sono mutualmente accoppiati con [[Università/Triennale/3° Anno/2° Semestre/Elettrotecnica/Appunti/14 - Reti in regime sinusoidale - ET#Coefficiente di mutuo accoppiamento\|#Coefficiente di mutuo accoppiamento]] pari a $M$. Si possono pertanto scrivere le equazioni:
$$
\begin{cases}
\overline{V}_{1} = j\omega L_{1} \overline{I}_{1} + j\omega M \overline{I}_{2} \\
\overline{V}_{2} = j\omega L_{2} \overline{I}_{2} + j\omega M \overline{I}_{1}
\end{cases}
$$
Il segno della caduta di tensione dovuta alla mutua induzione si sceglie a seconda della posizione del pallino rispetto alle correnti:
- Se entrambe le correnti incontrano prima il pallino o prima l'induttore si prende concorde alla caduta di tensione sull'induttore
- Se una delle correnti incontra prima il pallino e l'altra prima l'induttore si prende segno discorde alla caduta di tensione sull'induttore

### Coefficiente di mutuo accoppiamento

```ad-definizione
title: Coefficiente di mutuo accoppiamento ($M$)

Il **coefficiente di mutua induttanza** caratterizza il [[#Mutuo accoppiamento]] tra 2 induttori:
$$
M = \frac{\varphi_{c12}(t)}{i_{2}(t)} = \frac{\varphi_{c21}(t)}{i_{1}(t)} \qquad \rm [H]
$$

```




</div></div>


