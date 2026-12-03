# Tohid Atashbar

Economist. I work on open problems in economic theory, econometrics and macroeconomics, and I build tools for economic modeling.

ORCID: [0009-0006-9907-2777](https://orcid.org/0009-0006-9907-2777)

## How this work is done

The papers below are my research, carried out under my direction with extensive use of the AI system Claude (Anthropic) and my own tool, [Economic Modeling Studio](https://github.com/tatashbar/Economic-Modeling-Studio). Where a result rests on computation, it was reproduced by separately written programs, and each result was read a second time, separately, before it was kept. These checks used the same AI system and may share blind spots.

**None of these papers has been peer reviewed yet.** Each repository has the paper, the programs and certificates behind it, and a plain list of what was and was not checked. Corrections are welcome.

## Matching markets

- **[Pittel's second-moment conjecture for nearly balanced stable matching markets is false](https://github.com/tatashbar/stable-matching-second-moment)**
  In a random market with n firms and n + 1 workers, the second moment of the number of stable matchings is of order n², so its ratio to the squared mean grows like (log n)². The conjectured bound fails at exactly this rate.
  DOI: [10.5281/zenodo.24634627](https://doi.org/10.5281/zenodo.24634627)

- **[Instances of the stable marriage problem with 420 stable matchings at n = 9 and 1854 at n = 11](https://github.com/tatashbar/stable-marriage-many-stable-matchings)**
  Two explicit instances, with three independent counters. They give lower bounds for the largest possible number of stable matchings at these sizes.
  DOI: [10.5281/zenodo.24670370](https://doi.org/10.5281/zenodo.24670370)

- **[An instance of size 7 with no weakly stable matching for three-sided matching with cyclic preferences](https://github.com/tatashbar/cyclic-three-sided-small-instances)**
  Men rank women, women rank dogs, dogs rank men. The note gives an instance with seven agents on each side in which every one of the 25,401,600 matchings has a blocking triple. The smallest size without a weakly stable matching is therefore 6 or 7.
  DOI: [10.5281/zenodo.24654696](https://doi.org/10.5281/zenodo.24654696)

## Auctions and fair division

- **[Bayesian auctions earn strictly more than dominant-strategy auctions for two bidders and two uniform items: a certified gap](https://github.com/tatashbar/bic-dsic-gap-two-bidders-two-uniform-items)**
  For two additive bidders and two independent uniform items, the optimal Bayesian revenue lies between 0.893600608274 and 0.893926593180, at least 0.009124 above the best dominant-strategy auction. The note cites an earlier certification of the separation by J. Butler and says what it adds.
  DOI: [10.5281/zenodo.24637319](https://doi.org/10.5281/zenodo.24637319)

- **[EFX allocations for three types of goods: exact certificates](https://github.com/tatashbar/efx-three-types-of-goods)**
  Exact certificates for four agents with up to 15 goods, five agents with up to 12 goods and six agents with up to 10 goods, checked by two programs that share no code.
  DOI: [10.5281/zenodo.24639718](https://doi.org/10.5281/zenodo.24639718)

## Computing equilibria

- **[A doubling construction that makes the Lemke–Howson algorithm exponential from every starting label on zero-sum games](https://github.com/tatashbar/lemke-howson-zero-sum-doubling)**
  Zero-sum games can be solved in polynomial time by linear programming. The note builds zero-sum games on which the Lemke–Howson pivoting method needs exponentially many steps from every starting label of either player, whatever rule breaks ties.
  DOI: [10.5281/zenodo.24636373](https://doi.org/10.5281/zenodo.24636373)

## Macroeconomics and econometrics

### Series: Policy-Rule Counterfactuals after the Lucas Critique

- **[Paper 1: When the policy instrument is also a signal](https://github.com/tatashbar/lucas-critique-paper-1-policy-as-signal)**
  Identification of rule changes when policy also conveys information.
  DOI: [10.5281/zenodo.24672023](https://doi.org/10.5281/zenodo.24672023)

- **[Paper 2: What a rule change requires at second order](https://github.com/tatashbar/lucas-critique-paper-2-second-order)**
  Nonlinear economies: what policy-shock experiments identify at second order.
  DOI: [10.5281/zenodo.24672186](https://doi.org/10.5281/zenodo.24672186)

- **[Paper 3: Bounds on the speed and cost of acquiring credibility](https://github.com/tatashbar/lucas-critique-paper-3-credibility)**
  How fast a new policy rule is believed, and what slow learning costs.
  DOI: [10.5281/zenodo.24672313](https://doi.org/10.5281/zenodo.24672313)

- **[Paper 4: Missing policy shocks, and what structure can and cannot buy](https://github.com/tatashbar/lucas-critique-paper-4-missing-shocks)**
  What a few policy shocks determine about a rule counterfactual outside their span.
  DOI: [10.5281/zenodo.24684401](https://doi.org/10.5281/zenodo.24684401)

- **[Paper 5: Weak Identification and the Limits of a Standard Test: The Subset Anderson-Rubin Test under a General Covariance](https://github.com/tatashbar/lucas-critique-paper-5-weak-identification)**
  The subset Anderson-Rubin test when identification is weak and the covariance is general.
  DOI: [10.5281/zenodo.24702961](https://doi.org/10.5281/zenodo.24702961)

### Heterogeneous agents

- **[Wealth dispersion and aggregate saving in two- and three-period Krusell-Smith economies: certified examples](https://github.com/tatashbar/krusell-smith-finite-horizon-certified-examples)**
  A certified companion to the two-period laboratory of Krusell and Smith (2006), with aggregate and unemployment risk in the last period and with a third period. Rigorous bounds on how much the wealth distribution matters beyond its mean in these small economies. The qualitative point is not new.
  DOI: [10.5281/zenodo.24792950](https://doi.org/10.5281/zenodo.24792950)

## Tools

- **[Economic Modeling Studio](https://github.com/tatashbar/Economic-Modeling-Studio)**
  Specialist agents and skills for gap, DSGE, CGE, trade, climate and other econometric models, which can also be combined as building blocks.

## Current interests

Stable matching with two and three sides, multi-item auctions, fair division of indivisible goods, heterogeneous-agent macroeconomics, and the identification of policy counterfactuals.

*The views in these papers are mine.*
