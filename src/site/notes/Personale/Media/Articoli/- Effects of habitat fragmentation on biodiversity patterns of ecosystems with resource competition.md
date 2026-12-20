---
{"dg-publish":true,"permalink":"/personale/media/articoli/effects-of-habitat-fragmentation-on-biodiversity-patterns-of-ecosystems-with-resource-competition/","dg-note-properties":{"Materia":"SSAT","Progetto":"Es 1 SSAT","Tipo":"Articolo","Stato":"✅"}}
---

PDF:: [Effects of habitat fragmentation on biodiversity patterns of ecosystems with resource competition.pdf](/img/user/Personale/Media/Articoli/allegati/Effects%20of%20habitat%20fragmentation%20on%20biodiversity%20patterns%20of%20ecosystems%20with%20resource%20competition.pdf)
Articolo completo: [[Personale/Media/Articoli/Effects of habitat fragmentation on biodiversity patterns of ecosystems with resource competition\|Effects of habitat fragmentation on biodiversity patterns of ecosystems with resource competition]]

# Effects of habitat fragmentation on biodiversity patterns of ecosystems with resource competition

## Abstract

One very important challenge for human societies is to find the equilibrium between economic growth and environmental sustainability.

We propose a spatial model in which species compete on a lattice that is divided in habitats containing different amount of resources. The landscape here is a fractal structure which changes gradually from highly fragmented to highly clumped.

We found from our simulation results that there is an optimum number of habitats in which the fragmentation level has no effect. As habitat number drift away from optimal value, fragmentation has a growing effect on biodiversity promotion, mostly for small values of the Hurst exponent H. 
We observed two power law regimes describing the species– area relationship, in which the exponent for small areas is always smaller than the one observed for large areas. We also observe for the majority of the cases we studied, that the value of species–area exponent in both regimes grows with the number of habitats and then drops when the number of habitats becomes large.

## 1. Introduction

Some authors have called our attention stating that the losses of species over the coming decades are forecast to parallel those of the past five mass extinction events recorded in geological history [1]. Besides that, the modification of landscapes and loss of habitats are the keys for several interconnected crisis:
- **climate change**
- **major extinctions**
- **water supply** 
in many cities

As a striking example, the Brazilian Atlantic forest is one of the hotspots of biodiversity, i.e., a center of biodiversity that is endangered by human activities. This forest contains thousands of species and shelter diverse array of habitats. This region has been devastated and only 1% of the original covered land is conserved. 
According to Laurence the Brazilian Atlantic forest is an invaluable laboratory for understanding the long-term effects of habitat fragmentation in other tropical regions.

```ad-definizione
title: Habitat Fragmentation

Habitat fragmentation is a process of discontinuity in a large area inhabited by a set of species which causes population fragmentation. This process usually is complex and combine three interrelated components: habitat loss, habitat fragmentation and introduction of new forms of land-use.

```

The fragmentation process affect species mainly due isolation restricting emigration and immigration of species

When populations become small and isolated, they also become vulnerable to stochastic effects increasing the likelihood of extinctions. Further, species with more specialized ecological requirements are those more affected by fragmentation. Some works found evidence of fragmentation threshold leading to a drastic drop in biodiversity [7] supported by recent empirical data from Brazilian Atlantic forest [8,9] and Amazon forest [10].

Many scholars by using this framework [14,15], in particular [16], found that the higher the level of clumping (more correlated landscape) the greater the impact in decreasing of biodiversity

To predict these losses, it is necessary to know the dependence of the number of species with the habitat size. The most popular and old mathematical expression for this dependence is the one proposed by Arrhenius (1921) [21], in which the species richness (S) is a power law function of the area (A), i.e. $S = cA^{2}$, with $c$ being a constant.

## 2. The model

In our model we have used a bidimensional lattice of size A = L × L with periodic boundary conditions. We consider that each site of the lattice holds 10 distinct resources and can be occupied by at most one individual.

We have also introduced fragmentation in the lattice by considering which a proportion p of the sites is made unsuitable.

![](https://ars-els-cdn-com.ezproxy.uniroma1.it/content/image/1-s2.0-S0378437120307950-gr1.jpg)

**Fig. 1.** In the figure we present a lattice with area equal to A = 16 that was divided into h different regions with same area. The sites of the lattice contain 3 resources which are represented by the colorful circles and the area of the circle represents the amount of the resource that is available in the site. In part (a) we show a homogeneous lattice in which the amount of each resource is the same for all sites on the lattice. In part (b) we present a lattice divided into h = 4 different regions, in which the area of each region is equal to 4 and part (c) represents a lattice in which the resource distribution is different for all sites on the lattice (maximum heterogeneity).

![](https://ars-els-cdn-com.ezproxy.uniroma1.it/content/image/1-s2.0-S0378437120307950-gr2.jpg)

**Fig. 2.** Snapshot of the fragmented landscapes for p = 0.35 and H = 0.1 (left panel), 0.5 (middle panel) and 0.9 (right panel). The suitable habitats are denoted in red, while white regions denote the unsuitable habitats. The amount of each resource j (j = 1, . . . , 10) which is available in the site i, $R_{ij}$, is obtained from a uniform distribution in the range $[0,...,1]$. In order to introduce spatial heterogeneity due to resource distribution, we have divided the lattice into h distinct regions with same area, A/h, in such way that sites belonging to the same region have similar resource availability (see Fig. 1).
We have also introduced fragmentation in the lattice by considering which a proportion p of the sites is made unsuitable.

## 3. Results

Our goal is to understand the role developed by spatial heterogeneity due to resource distribution and fragmentation on the species diversity. In our study we have fixed the size of the lattice as A = 512 × 512 and the number of resources as n = 10. We have varied the number of habitats, h, and the proportion of unsuitable sites on the lattice, p.

In order to obtain the average number of species for each area size we subdivided the lattice with area size equal to 262144 into sublattices of areas As = 4,16,64,256,1024,4096,16384 and 65536 and then counted the number of species in each sublattice. The procedure was made for each one of the 50 runs. In Fig. 3 we present the average number of species S versus area for H = 0.1,0.5 and 0.9, and distinct values of p and h.

**In all the scenarios we can notice two power law regimes, i.e. $S \approx A^z$ , in which the value of the exponent z for small areas is always smaller than the one measured for large areas.**

The only exception is the second power law regime (large areas) for H = 0.1 and large p, in which the value of exponent z is approximately constant.

**The only exception is the second power law regime (large areas) for H = 0.1 and large p, in which the value of exponent z is approximately constant. We observed that in the region of large areas the number of species increases with fragmentation when the number of habitats h is small and very large.**

However, fragmentation does not have a significant role when the number of habitats is intermediate. We also noticed a decrease of the number of species with the Hurst exponent for the cases in which heterogeneity is small and very large. This behavior is not observed for intermediate values of heterogeneity.
The functional dependence of the number of species with the number of habitats (h) presents a unimodal shape where the maximum of diversity is located around h∗ = 1024 for several different values of p as we see in Fig. 4.

![](https://ars-els-cdn-com.ezproxy.uniroma1.it/content/image/1-s2.0-S0378437120307950-gr3.jpg)

**Fig. 3.** Species–area relationship for lattices with H = 0.1 (upper panel), H = 0.5 (middle panel) and H = 0.9 (lower panel) containing h = 1, 1024 and 262144 distinct habitats e distinct values of p. We notice that in the region of large areas the number of species increases with fragmentation when the number of habitats h is small and very large. Our results correspond to averages over 50 independent runs.


![IMG_0674.jpeg](/img/user/Personale/Media/Articoli/allegati/IMG_0674.jpeg)

**Fig. 4.** Average number of species S as a function of the number of habitats h for several values of p and (a) H = 0.1 (b) H = 0.5 and (c) H = 0.9. We notice a unimodal relationship with the maximum of diversity located around h∗ = 1024.

## 4. Discussion and conclusion

Traditionally, the species–area relationship is described by a power law function, as well as other ecological processes

We can verify from Figs. 3 and 4 that the increase of the proportion of unsuitable sites p leads to augmentation of the diversity for small and very large values of the number of habitats h, however increasing of Hurst exponent tend to cancel this effect of fragmentation p. Since the spatial pattern of fragmentation becomes more clumped when H is incremented, the refuges for small size species that are present in very fragmented habitats are destroyed and the number of species decreases.

**Fragmented landscape favor biodiversity when Hurst exponent is small. This allow to appear niches in which some species are protected by the spatial distance between habitats occupied by good competitors.** 

