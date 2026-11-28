---
{"dg-publish":true,"permalink":"/universita/triennale/3-anno/1-semestre/veicoli-e-impianti-di-trasporto/lezioni/03-architettura-dei-veicoli-ferroviari-vit/","dg-note-properties":{"aliases":["3. Architettura dei veicoli ferroviari","Architettura dei veicoli ferroviari"],"Materia":"VIT","Tipo":"T","Stato":"🟢 Fatto","PDF":["[[3. Architettura Veicoli Ferroviari - VIT.pdf.pdf]]"],"Slide":["[[3. Architettura Veicoli Ferroviari - Slide - VIT.pdf]]"]}}
---


# [[Università/Triennale/3° Anno/1° Semestre/Veicoli e Impianti di Trasporto/Lezioni/03 - Architettura dei veicoli ferroviari - VIT\|03 - Architettura dei veicoli ferroviari - VIT]]

## Tipologia dei veicoli ferroviari
### Caratteristiche costruttive

I veicoli ferroviari sono caratterizzati dall'avere le ruote di uno stesso asse collegate rigidamente tra loro da un'**assile** e sono quindi solidali alla rotazione.

Possono essere a 2 assi con un vincolo di parallelismo tra loro oppure più tipicamente a 4 assi montati a coppie su **carrelli**.
Tipicamente i **carri** merci sono a 2 assi mentre le **carrozze** per il trasporto di persone sono a carrelli.

Ci sono:
- **Locomotive**: Veicoli solamente con funzione di traino
- **Carrozze** o **carri**: Veicoli per trasporto passeggeri o merci
- **Motrici**: Veicoli con duplice funzione di traino e di trasporto

![03. Architettura dei veicoli ferroviari 2023-11-01 12.47.03.excalidraw.png](/img/user/Excalidraw/03.%20Architettura%20dei%20veicoli%20ferroviari%202023-11-01%2012.47.03.excalidraw.png)

[[_Giornaliera/2023-10-18\|2023-10-18]] - [[Personale/Contatti/Luca Rizzetto\|Luca Rizzetto]]
![[Recording 20231018172837.webm\|Recording 20231018172837.webm]]
[[Excalidraw/03. Architettura dei veicoli ferroviari 2023-11-01 16.07.33.excalidraw\|🖋 Edit in Excalidraw]], and the [[03. Architettura dei veicoli ferroviari 2023-11-01 16.07.33.excalidraw.dark.png\|dark exported image]][[Excalidraw/03. Architettura dei veicoli ferroviari 2023-11-01 16.36.30.excalidraw\|🖋 Edit in Excalidraw]], and the [[03. Architettura dei veicoli ferroviari 2023-11-01 16.36.30.excalidraw.dark.png\|dark exported image]]
- [[_Giornaliera/2023-10-19\|2023-10-19]]
- [[Personale/Contatti/Luca Rizzetto\|Luca Rizzetto]]
![[Recording 20231019183806.webm\|Recording 20231019183806.webm]]
[[Excalidraw/03 - Architettura dei veicoli ferroviari - VIT 2024-02-06 15.18.37.excalidraw\|🖋 Edit in Excalidraw]]%%

Lo scostamento esterno è dovuto all'effetto dello sbalzo, di lunghezza $m$, rispetto all'interperno.
Si sfrutta il triangolo rettangolo $OED$ per ricavare la relazione:
$$
(R+E_{a})^{2} - \left( \frac{a}{2}+m \right)^{2} = (R-E_{i})^{2}
$$
dove ricordo da [[Università/Triennale/3° Anno/1° Semestre/Veicoli e Impianti di Trasporto/Lezioni/03 - Architettura dei veicoli ferroviari - VIT#Scostamento geometrico interno\|#Scostamento geometrico interno]] essere $E_{i} = \dfrac{a^{2}}{8R}$
Isolando $E_{a}$, si trova che lo scostamento esterno è
$$
E_{a} = \frac{am+m^{2}}{2R}
$$
Si ricorda però che lo scostamento dei carrelli sposta l'asse del veicolo verso l'interno di una quantità $\frac{p^{2}}{8R}$ che può essere sottratta allo scostamento appena individuato, trovando in definitiva:
$$
E_{a} = \frac{am+m^{2}}{2R} - \frac{p^{2}}{8R}
$$

#### Altri scostamenti esterni

- Annullamento dei giochi verso l'esterno della curva
	- Bordino-rotaia
- Spostamento delle sospensioni
- Inclinazione del veicolo in curva

#### Scostamenti complessivi

$$
\begin{align}
E_{i} &= \frac{a^{2}+p^{2}}{8R} + \frac{2s-d}{2} + q + w \\
E_{a} &= \frac{m(a+m)}{2R}- \frac{p^{2}}{8R} + \left(  \frac{2s-d}{2}+q+w  \right) \cdot \frac{a+2m}{a}
\end{align} 
$$

## Sagoma limite

```ad-definizione
title: Sagoma limite

La **Sagoma limite** (o **gabarit** (FR) o **loading gauge** (EN)) è la dimensione massima di larghezza e altezza sul piano del ferro che deve essere rispettata da qualunque tipo di rotabile ferroviario affinché possa liberamente circolare su una data linea.

```

La sagoma limite costituisce un **profilo di sicurezza** che deve sempre essere libero da ostacoli in linea, e che il veicolo non deve mai superare in condizioni di marcia.

Chiaramente, il veicolo non può raggiungere le dimensioni della sagoma limite, visto che in curva l'ingombro aumenta rispetto alla sezione del veicolo stesso. Veicoli molto lunghi dovranno per forza di cose essere più stretti.

![Schermata 2024-02-06 alle 12.35.17.png](/img/user/Universit%C3%A0/Triennale/3%C2%B0%20Anno/1%C2%B0%20Semestre/Veicoli%20e%20Impianti%20di%20Trasporto/Lezioni/allegati/Schermata%202024-02-06%20alle%2012.35.17.png)












