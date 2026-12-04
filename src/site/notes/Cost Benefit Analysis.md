---
{"dg-publish":true,"permalink":"/cost-benefit-analysis/","dg-note-properties":{"aliases":["CBA"],"Tipo":"Metodo","Stato":null,"Parents":null,"Children":null,"Siblings":["[[Cost Effectiveness Analysis]]"],"Cover":null,"tags":null}}
---

# [[Cost Benefit Analysis\|Cost Benefit Analysis]]

❗❗❗❗❗❗❗❗❗❗❗❗
❗❗❗ COMPLETARE ❗❗❗ the method
❗❗❗❗❗❗❗❗❗❗❗❗


## Discount rate

The current value of a unit of money for a consumption feasible t years later, equal to the amount that society is willing to pay today to have that amount t years later, is called discount factor

## CBA indicators



### Net Present Value (NPV)


<div class="transclusion internal-embed is-loaded"><div class="markdown-embed">




# [[Net Present Value\|Net Present Value]]

[[Università/Magistrale/1° Anno/1° Semestre/Decision Making & Economy in Urban Mobility/Notes/02 - Appraisal and Cost-Benefit Analysis - DME#Net Present Value (NPV)\|02 - Appraisal and Cost-Benefit Analysis - DME#Net Present Value (NPV)]]

$$
NPV = \sum\limits_{t=0}^{T} Vt) \cdot \rho(t) - V(0)
$$
where:
- $\rho(t)$ is the discount function
- $V(0):$ implementation cost

Including a simple [[Cost Benefit Analysis#Discount function\|#Discount function]], we get:
$$
NPV = \sum\limits_{t=0}^{T} \frac{V(t)}{(1+i)^{t}}- V(0)
$$


### Discount function

It's linked to the [[Cost Benefit Analysis#Discount rate\|discount rate]]

### Choosing alternatives

If $NVP_{i}>0$, then the benefits are higher than the costs

If we compare different alternatives ($i$ and $j$), then we keep the one with the best NPV:


</div></div>


### Benefit-Cost Ratio (BCR)

$$
BCR = \frac{\text{Discounted benefits total value}}{\text{Discounted costs total value}}
$$

If $NPV > 0$ then $BCR>1$


### Internal Rate of Return (IRR)

It's the discount rate such that $NPV = 0$.

![Screenshot 2026-04-23 at 13.40.22.png](/img/user/allegati/Screenshot%202026-04-23%20at%2013.40.22.png)

The higher the IRR, the more preferable is that alternative
```ad-example


![[Screenshot 2026-04-23 at 13.47.33.png]]

In the example above, we have two alternatives in which benefits are distributed differently over the years. In the first one, they are omogeneous, while in the second, they are concentrated after four years.

The best NVP changes based on the chosen discount rate. According to the IRR, alternative A is the best.

```

## CBA steps


<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="/universita/magistrale/1-anno/1-semestre/decision-making-and-economy-in-urban-mobility/notes/02-appraisal-and-cost-benefit-analysis-dme/#cba-stages" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">



### CBA stages

- There should always be at least one alternative. It can be: "do nothing"
- Identify costs and benefits
- Quantify costs and benefits
- Add all costs and benefits
- Interprete the results obtained and decision criteria
- Carry out a sensitivity analysis
- Compare the project to significant alternatives (including alternative "do nothing)

#### Costs in CBA

Costs, in [[Cost Benefit Analysis#Cost-benefit analysis\|#Cost-benefit analysis]], are all the resources used by society to launch and manage the new project.
- Initial investment
- Maintenance
- Operation costs

#### Benefits in CBA

The **benefits** in [[Cost Benefit Analysis#Cost-benefit analysis\|#Cost-benefit analysis]], are all the consequences of launching the action. They can be both positive and negative. Common beneftis are
- Reduction of emission
- Increase/decrease in noise pollution
- Reduction in traffic
- ...


</div></div>


1. Define proper unit of measure of the intervention
2. Determine parameters like: useful life of the interventions, discount rate
3. Estimate the expected reduction of the number of crashes
4. Estimate further effects (like noise, emissions, times)
5. Estimate costs of implementation and maintenance of the measures
6. Estimate the monetary values of all the effects identified
7. Estimate global benefits
8. Discount values
9. Calculate performance indicators
10. Conduct sensitivity analysis

#### Sources of uncertainty

Examples:
- How many passengers will use a proposed PT system is uncertain

#### Sensitivity Analysis

Systematic method for examining how the outcome of benefit-cost analysis changes with variations in inputs, assumptions, or the manner in which the analysis is set up

Typical parameters:
- Investment costs
- Operating costs
- Energy costs



```ad-example

![[Screenshot 2026-04-23 at 14.18.48.png]]

How the [[#Benefit-Cost Ratio (BCR)]] changes based on changing some inputs
```

