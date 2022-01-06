# Household modelling of Non-Pharmaceutical Intervention

COVID-19 responses have involved heavy use of non-pharmaceutical interventions
(NPIs), at high social and economic costs. The goal of this project is to
develop a modelling approach which can project the impact of NPIs.

## Modelling approach

We model households composed of children (0-19 years) and adults (20+ years)
with a Susceptible-Exposed-Prodromal-Infectious- Recovered (SEPIR)
compartmental structure. Main model features:

* Infection enters the household through external imports and the household
  experiences a local continuous time stochastic epidemic
* Import rates are determined by class-stratified population prevalence and
  class-stratified contact behaviour (POLYMOD)
* Large population assumption: the evolution of the entire population of
  households can be captured by a set of “self- consistent” ODEs (
  [Ross et al. 2010](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0009666)).

This ODE formulation has the advantage of mathematical tractability over
networks and agent-based models. Dynamics can be calculated through numerical
integration, as well as quantities like the early exponential growth rate.

The high degree of population heterogeneity leads to a large number of ODEs (on
the order of 10000 or more), and so efficient computation is crucial.

Our model is implemented in Python, with parallel processing used to simulate
large number of policies and scenarios at once.

[[images/diagram.png|Diagram of household transmission]]

## Impact of within- and between-household measures

NPIs have mostly focused on social contacts outside of the household. What are
the expected impacts of within-household measures focusing on ventilation and
personal hygiene?

We estimated the expected number of  secondary cases generated per household in
the first three months of an epidemic with a starting prevalence of  0.001% and
a doubling time of 3 days, similar to the early phase of the UK epidemic, given
NPI packages which are able to achieve a 25% reduction in transmission rates at
either the within- or between-household level, as well as under NPI’s targeting
both levels and the baseline no-intervention scenario.

We also considered the impact of "support bubble" exemptions to
between-household NPI’s by simulating the epidemic when a given proportion of
single-parent or size one households are merged with a randomly chosen
household over a period of 100 days. We predict that these exemptions will have
a limited impact on the overall effectiveness

## Reference

Please cite this work as

```
article{hilton2021,
  author = {Hilton, Joe and Riley, Heather and Pellis, Lorenzo and Aziza, Rabia
    and Brand, Sam and Kombe, Ivy K. and Ojal, John and Parisi, Andrea and
    Keeling, Matt and D. Nokes, James and Manson-Sawko, Robert and House,
    Thomas},
  title = {A computational framework for modelling infectiousdisease policy
    based on age and household structurewith applications to the COVID-19
    pandemic},
  archivePrefix={arXiv},
  month = {January},
  year = {2022}
} 


