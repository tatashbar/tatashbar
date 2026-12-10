# Repositories

## Tools

- **[Economic Modeling Studio](https://github.com/tatashbar/Economic-Modeling-Studio)**
  Specialist agents and skills for gap, DSGE, CGE, trade, climate and other econometric models, which can also be combined as building blocks.

The repositories below are my experiments with the Studio: I choose the topic, guide the work step by step, and review each result. The results are not yet peer reviewed.

## Matching markets

- **[Pittel's second-moment conjecture for nearly balanced stable matching markets is false](https://github.com/tatashbar/stable-matching-second-moment)**
  In a random market with n firms and n + 1 workers, the second moment of the number of stable matchings is of order n², so its ratio to the squared mean grows like (log n)². The conjectured bound fails at exactly this rate.
  DOI: [10.5281/zenodo.24634627](https://doi.org/10.5281/zenodo.24634627)

- **[Instances of the stable marriage problem with 420 stable matchings at n = 9 and 1854 at n = 11](https://github.com/tatashbar/stable-marriage-many-stable-matchings)**
  Two explicit instances, with three independent counters. They give lower bounds for the largest possible number of stable matchings at these sizes.
  DOI: [10.5281/zenodo.24670370](https://doi.org/10.5281/zenodo.24670370)

- **[An instance of size 7 with no weakly stable matching for three-sided matching with cyclic preferences](https://github.com/tatashbar/cyclic-three-sided-small-instances)**
  Men rank women, women rank dogs, dogs rank men. The note gives an instance with seven agents on each side in which every one of the 25,401,600 matchings has a blocking triple. The smallest size without a weakly stable matching is therefore 6 or 7.
  DOI: [10.5281/zenodo.24654696](https://doi.org/10.5281/zenodo.24654696) · arXiv: [2612.06382](https://arxiv.org/abs/2612.06382)

## Auctions and fair division

- **[Bayesian auctions earn strictly more than dominant-strategy auctions for two bidders and two uniform items: a certified gap](https://github.com/tatashbar/bic-dsic-gap-two-bidders-two-uniform-items)**
  For two additive bidders and two independent uniform items, the optimal Bayesian revenue lies between 0.893600608274 and 0.893926593180, at least 0.009124 above the best dominant-strategy auction. The note cites an earlier certification of the separation by J. Butler and says what it adds.
  DOI: [10.5281/zenodo.24637319](https://doi.org/10.5281/zenodo.24637319)

- **[EFX allocations for three types of goods: exact certificates](https://github.com/tatashbar/efx-three-types-of-goods)**
  Exact certificates for four agents with up to 15 goods, five agents with up to 12 goods and six agents with up to 10 goods, checked by two programs that share no code.
  DOI: [10.5281/zenodo.24639718](https://doi.org/10.5281/zenodo.24639718)

- **[Competitive equilibrium with unequal budgets for two agents with additive values: proved cases, counterexamples and an overlap conjecture](https://github.com/tatashbar/competitive-equilibrium-two-agents-unequal-budgets)**
  Two agents divide indivisible goods with unequal budgets. The existence question is reduced to an overlap conjecture on neighbouring Pareto optimal splits, which is proved in several cases. With at most five goods an equilibrium exists at every budget ratio other than one (computer-assisted, exact certificates). Six natural shortcuts are shown to fail.
  DOI: [10.5281/zenodo.24884592](https://doi.org/10.5281/zenodo.24884592)

## Contract design and holdout

- **[The Invisible Hand's Coordination Trap: Competition, Holdout, and the Economics of Initial Contract Design](https://github.com/tatashbar/invisible-hands-coordination-trap)**
  How much supplier competition is needed before the replacement of old production, which needs the release of many incumbents, can finance itself. The exact limiting adoption frontier, and how a few release clauses in the original contracts restore adoption. Version 1.1 adds a financing section: why the replacement project cannot simply borrow, and how much pledgeable income removes the trap. The square-root financing scale itself is known.
  DOI: [10.5281/zenodo.24856107](https://doi.org/10.5281/zenodo.24856107)

## Computing equilibria

- **[A doubling construction that makes the Lemke–Howson algorithm exponential from every starting label on zero-sum games](https://github.com/tatashbar/lemke-howson-zero-sum-doubling)**
  Zero-sum games can be solved in polynomial time by linear programming. The note builds zero-sum games on which the Lemke–Howson pivoting method needs exponentially many steps from every starting label of either player, whatever rule breaks ties.
  DOI: [10.5281/zenodo.24636373](https://doi.org/10.5281/zenodo.24636373)

## Quitting games

- **[A Finite Certificate for Exact-Equilibrium Nonexistence in Cyclic Quitting Games](https://github.com/tatashbar/quitting-games-nonexistence-certificate)**
  When can one prove, from the payoff table alone, that a quitting game has no exact Nash equilibrium? For three players with a cyclic payoff structure, finitely many inequalities on the table imply that an exact equilibrium in independent strategies exists if and only if no player prefers quitting alone to perpetual continuation; the proof covers all strategies, not only stationary or periodic ones. The inequalities hold, in exact rational arithmetic, on the ball of radius 9/100 in all 24 payoff entries centred at a benchmark from a family of Solan (2001), and on every member of that family with parameter in (0,1); a second test built on a tournament among the players gives sets of tables without exact equilibrium for every number of players from three upward. A separate result gives the exact regret of a given periodic profile against arbitrary deviations by a recursion whose number of arithmetic operations is linear in the period. The tests are sufficient only, the radii are not sharp, correlated strategies and public signals are not covered, and nothing is claimed about approximate equilibria.
  DOI: [10.5281/zenodo.25037246](https://doi.org/10.5281/zenodo.25037246)

- **[Logarithmic-Period Approximation in Tournament Quitting Games](https://github.com/tatashbar/tournament-quitting-games-logarithmic-period)**
  How long must the period of a periodic profile be to bring the regret down to a given size in a quitting game that has no exact equilibrium? For every number of players from three upward, in a ball of games built on a tournament in which three players beat one another cyclically and every other player is beaten by at least two of them, and for every integer N >= 0, an explicit profile in which these three players take turns has period at most 3(N+1) and regret at most (3/10)4^(-N) at every phase, against arbitrary deviations; so a period of order log(1/epsilon) is enough for regret epsilon. The same construction applies to the three-player family of Solan (2001). Among profiles of this form with the balanced block totals, the number of dates must grow logarithmically. The absence of exact equilibria in these games is taken from the entry above and not proved again, neither the existence of approximate equilibria nor turn-taking by three such players is what is new, the lower bound does not cover other profiles, other tournaments are not covered, and the radii are not sharp.
  DOI: [10.5281/zenodo.25039623](https://doi.org/10.5281/zenodo.25039623)

- **[Game 201/2: Exact Nonexistence and the Unattained Zero-Regret Infimum](https://github.com/tatashbar/quitting-game-201-2-exact-nonexistence)**
  What can be proved about a single four-player quitting game that has neither a cyclic nor a tournament structure and is not among the four-player tables treated in earlier notes? For one table of integer payoffs there is no exact Nash equilibrium in independent strategies, by an argument that covers all strategies and not only stationary or periodic ones, while explicit periodic profiles with period at most N + 6 + 1/(10h) have regret at most 4h + 40(2/5)^N at every phase against arbitrary deviations, so the smallest possible regret is zero and is never reached. If the reward of one player when all four quit together is raised by kappa >= 0, an exact equilibrium exists if and only if kappa >= 9. The nonexistence proof is computer-assisted, with finite computations in exact rational and interval arithmetic that cannot be checked by hand, and the regret bound rests on the location of one root of a polynomial of degree 13 and finitely many strict inequalities on an interval around it, checked in exact rational arithmetic; the results concern this one table and one of its entries, the existence of approximate equilibria is not the contribution, the period of the profiles is not claimed to be the smallest possible, and no positive lower bound on regret is claimed.
  DOI: [10.5281/zenodo.25059070](https://doi.org/10.5281/zenodo.25059070)

## Macroeconomics and econometrics

### Series: Policy-Rule Counterfactuals after the Lucas Critique

- **[1. When the policy instrument is also a signal](https://github.com/tatashbar/lucas-critique-paper-1-policy-as-signal)**
  Identification of rule changes when policy also conveys information.
  DOI: [10.5281/zenodo.24672023](https://doi.org/10.5281/zenodo.24672023)

- **[2. What a rule change requires at second order](https://github.com/tatashbar/lucas-critique-paper-2-second-order)**
  Nonlinear economies: what policy-shock experiments identify at second order.
  DOI: [10.5281/zenodo.24672186](https://doi.org/10.5281/zenodo.24672186)

- **[3. Bounds on the speed and cost of acquiring credibility](https://github.com/tatashbar/lucas-critique-paper-3-credibility)**
  How fast a new policy rule is believed, and what slow learning costs.
  DOI: [10.5281/zenodo.24672313](https://doi.org/10.5281/zenodo.24672313)

- **[4. Missing policy shocks, and what structure can and cannot buy](https://github.com/tatashbar/lucas-critique-paper-4-missing-shocks)**
  What a few policy shocks determine about a rule counterfactual outside their span.
  DOI: [10.5281/zenodo.24684401](https://doi.org/10.5281/zenodo.24684401)

- **[5. Weak Identification and the Limits of a Standard Test](https://github.com/tatashbar/lucas-critique-paper-5-weak-identification)**
  The subset Anderson-Rubin test when identification is weak and the covariance is general.
  DOI: [10.5281/zenodo.24702961](https://doi.org/10.5281/zenodo.24702961)

- **[6. The largest reform step that can be evaluated in advance](https://github.com/tatashbar/lucas-critique-paper-6-largest-reform-step)**
  How large a change of the policy rule can be evaluated before it is tried, when the economy reacts to the rule.
  DOI: [10.5281/zenodo.24848460](https://doi.org/10.5281/zenodo.24848460)

### Heterogeneous agents

- **[Wealth dispersion and aggregate saving in two- and three-period Krusell-Smith economies: certified examples](https://github.com/tatashbar/krusell-smith-finite-horizon-certified-examples)**
  A certified companion to the two-period laboratory of Krusell and Smith (2006), with aggregate and unemployment risk in the last period and with a third period. Rigorous bounds on how much the wealth distribution matters beyond its mean in these small economies. The qualitative point is not new.
  DOI: [10.5281/zenodo.24792950](https://doi.org/10.5281/zenodo.24792950)

- **[Too hawkish to exist: an upper bound on the Taylor coefficient in HANK models](https://github.com/tatashbar/taylor-coefficient-upper-bound-hank)**
  In heterogeneous-agent New Keynesian models the Taylor principle is a lower bound on the inflation coefficient of the policy rule. An upper bound can also exist: very aggressive rules behave like strict inflation targeting. If the symbol of strict inflation targeting has opposite signs at frequency zero and at the two-period frequency, no bounded equilibrium exists above a finite coefficient; if the signs are equal, its signs at the frequencies where it is real decide. A standard one-asset model has such a bound; equity revaluation removes it in a two-asset model.
  DOI: [10.5281/zenodo.24870325](https://doi.org/10.5281/zenodo.24870325)

### Sovereign debt

- **[The limits of sovereign debt restructuring and optimal borrowing under repeated shocks](https://github.com/tatashbar/sovereign-debt-restructuring-limits)**
  Creditors who discount the future at different rates share a dated fiscal budget. A voluntary restructuring can be impossible even when each claim, valued alone, fits inside the budget: joint acceptance depends on the timing of the budget, not only on its present values. Exact conditions for two creditor classes, financing ceilings when creditors must accept again after each shock, and a model in which lower borrowing can maximize welfare. Theoretical; all examples are constructed.
  DOI: [10.5281/zenodo.24879988](https://doi.org/10.5281/zenodo.24879988)

- **[When the GDP denominator changes sovereign financing: a causal solvability result in a two-household economy](https://github.com/tatashbar/gdp-denominator-sovereign-financing)**
  A financing rule can fix the amount raised at auction as a share of current output or of last quarter's nominal GDP. In a two-household economy with hand-to-mouth workers and an active interest-rate rule, the first has no bounded equilibrium where the second has a unique one. The weights on the GDP vintages matter, not their average age, and the test differs from active versus passive fiscal policy. With sticky prices the contrast depends on the share of hand-to-mouth households. In a published two-asset model the change of rule alters the responses but not finite-horizon solvability. Theoretical; all examples are constructed.
  DOI: [10.5281/zenodo.24915174](https://doi.org/10.5281/zenodo.24915174)

- **[Ordinary debt offers little insurance against persistent fiscal news: estimated spending responses and an exception for reversals](https://github.com/tatashbar/debt-maturity-fiscal-news-insurance)**
  How much of the insurance of state-indexed debt can a government get from a positive book of ordinary bonds of different maturities? A closed formula gives the loss of the best book for small fiscal news. On the estimated response of United States government purchases to military news, maturities up to 30 years recover 8.58 percent of the loss under bills; a one-year pulse gives 48 percent and permanent news 1 percent. An anticipated spending reversal above a threshold can be hedged exactly with two positive maturities, and with protected payments and bounded public assets no maturity ceiling removes the loss.
  DOI: [10.5281/zenodo.24916923](https://doi.org/10.5281/zenodo.24916923)

### Fiscal theory of the price level

- **[Selecting the Fiscal Theory in a Sticky-Price Game: Re-Anchoring, Off-Path Booms and the Price of Nominal Debt](https://github.com/tatashbar/fiscal-theory-sticky-price-game)**
  Can a government that is a player, with capped taxes and no default, make the fiscal-theory price level the unique outcome of a game with sticky prices? In the nonlinear Calvo model under an interest-rate peg, a strategy that stops taxing after a departure and re-anchors the nominal path after a deep deflation does so exactly when the discount factor times the fastest pace of Calvo inflation is at least one; below that, no strategy that holds the peg does. After a deflation to a fraction d of the target path, every strategy needs a range of marginal utility of order d^(-(1+a)); a zero-rate episode comes within 0.8 percent of that bound in the computations, and with long debt a sustained rate hike followed by such an episode is the cheapest continuation found.
  DOI: [10.5281/zenodo.24960508](https://doi.org/10.5281/zenodo.24960508)

- **[An Invariant Price Range for the Nonlinear Calvo Model](https://github.com/tatashbar/nonlinear-calvo-invariant-price-range)**
  The nonlinear Calvo pricing block under an interest-rate peg, started from an arbitrary price level and an arbitrary price dispersion. A change of variables gives a range of reset prices that the model maps into itself when the Frisch elasticity is at least one; existence of a price path, convergence to the steady state and the limit of deep deflations follow. After a large deflation the computed price path is not unique: the paths share the first-period price level and differ in the date at which the price level falls back. The entry above uses these results.
  DOI: [10.5281/zenodo.24960276](https://doi.org/10.5281/zenodo.24960276)

### Monetary policy, learning and growth

- **[Stagnation Traps under Adaptive Learning: When a Held Rate Hike Costs Growth for Good](https://github.com/tatashbar/stagnation-traps-adaptive-learning)**
  Can a temporary monetary tightening lower growth for good? In the Keynesian growth model of Benigno and Fornaro, households and firms that learn from experience do not stay in the baseline stagnation trap: it is a tipping point between recovery and a collapse of expectations. A trap at the zero lower bound that can be learned needs an elasticity of intertemporal substitution above one and nominal wages that can fall faster than the gap between the real rate and growth; it then costs growth more than employment, and rate cuts do not dislodge expectations that have settled in it. A central bank that holds the rate above neutral, instead of following its rule, makes full employment unstable for as long as it holds. In the computed examples a hike of a few tenths of a point held for 12 to 16 periods sends the economy to such a trap; these examples need a neutral nominal rate of 6 to 8 percent.
  DOI: [10.5281/zenodo.24964315](https://doi.org/10.5281/zenodo.24964315)

### Monetary policy and behavioral expectations

- **[When Does a Rate Hike Backfire? Behavioral Expectation Operators, Interest-Rate Pegs and the Sign of the Inflation Response](https://github.com/tatashbar/neo-fisherian-sign-behavioral-expectations)**
  Does a credible rise in a pegged interest rate raise or lower inflation on impact? Under rational expectations the answer depends on which equilibrium is selected. Here households and firms forecast with a linear behavioral operator that makes the peg equilibrium unique, so the sign is a property of the operator. Time-invariant operators that preserve constants and make the peg determinate give a rise of inflation on impact for every autoregressive rise in the peg, though not for every nonincreasing path of the rate. In the wider class the sign is decided by attention at the announcement date, and for a persistent rise the response on impact can approximate any continuous function of persistence up to a scale factor. For sticky information over a hybrid forecast the response has a closed form, and at a standard calibration it changes sign at most once in persistence, from contractionary to expansionary; this proof is computer-assisted.
  DOI: [10.5281/zenodo.24980640](https://doi.org/10.5281/zenodo.24980640)

### Monetary policy as a signal

- **[When Does a Rate Hike Backfire? Equilibrium Selection in a Sticky-Price Signaling Game with Frozen-Rate Risk](https://github.com/tatashbar/rate-hike-signaling-equilibrium-selection)**
  When a better-informed central bank raises its rate by surprise, the public learns that policy is tighter and also that the bank may have seen stronger demand; can the second effect make a hike raise inflation? In a discretionary New Keynesian model in which the policy rate is a signal, the D1 refinement selects an equilibrium in which a hike lowers inflation in almost every state, and the information effect only weakens it, by a factor tied to the share of fundamental news in policy surprises. A risk that next period's rate is frozen weakens hikes further but, with linear stage play, does not reverse them below a threshold given in closed form; above it the result rests on slope conditions that hold in every computed case (numerical) and are certified in interval arithmetic only for a discretized model, with no proved bound on its distance from the continuous model. A hike can backfire at liftoff from a hard floor and when a slope coefficient exceeds one. A companion text gives the computer-assisted results, and a note states the open problems.
  DOI: [10.5281/zenodo.25051702](https://doi.org/10.5281/zenodo.25051702)

### Monetary policy committees

- **[When a Tougher Hawk Means Fewer Hikes: Veto Fear in a Rate Committee with an Endogenous State](https://github.com/tatashbar/rate-committee-veto-fear)**
  Can a more hawkish member make a rate committee respond less to inflation? A hawk and a dove set a policy rate under unanimity, so last period's rate is the status quo, and the rate moves next period's inflation. In a model with two inflation states the equilibria are classified in closed form: when the dove's weight is below a threshold, a hawk above a second threshold leaves a single equilibrium in which no hike is ever approved from the low rate, and if the dove alone would respond to inflation, both members are worse off from the low rate than under the dove alone. For any finite number of states there is a sharp bound on the hawk's weight beyond which no equilibrium cuts; simple majority with an odd number of members removes the collapse, and with a convex cost gradual moves keep it exactly when the first step has a positive marginal cost. In a Gaussian model every equilibrium consists of finitely many hike and cut intervals, and for one set of parameters the cutoff equilibria are computed in floating-point arithmetic for every hawk weight (one, three, one). That every equilibrium is a cutoff pair is shown only for a nearly homogeneous committee and is a conjecture beyond it.
  DOI: [10.5281/zenodo.24991755](https://doi.org/10.5281/zenodo.24991755)

### Growth and innovation

- **[Radical Catch-Up and the Low-Rate Growth Collapse: Growth Floors, a Boundary Layer and a Conditional Dichotomy](https://github.com/tatashbar/radical-catch-up-low-rate-growth)**
  In the leader-follower model of Liu, Mian and Sufi (2022), growth falls to the diffusion rate as the interest rate goes to zero. What can be proved when a follower's success closes the whole gap with a constant probability p, as in Chikis, Goldberg and López-Salido (2021) and Akcigit and Ates (2023), and the cost of effort is strictly convex? In every symmetric stationary Markov perfect equilibrium, low-rate growth has a floor that is uniform in p on (0, 0.05] and is 3.2 times the diffusion rate in the calibration with cost scale 1; the floor bites only for rates of order p^3. On a branch of equilibria at p = 0 certified by interval arithmetic, growth stays below about a third of that floor for rates between 0.0003 and 0.1, and on certified branches for four positive values of p growth falls as the rate rises up to 64p; both certified results are proved given three tail lemmas that are stated as hypotheses and not proved. On the ray r = theta p a boundary-layer limit, a formal derivation, has a growth rate that decays like 1/theta and matches thirty computed equilibria to within 2.2 percent after a first-order correction for diffusion. Without diffusion, at cost scale 1 and for p up to 10^-5, on explicit parameter boxes, every equilibrium in which the flow value of a tie stays above a bound either has a bounded tie loss or grows at a rate of at least 1.9 to 11 percent of the smallest boundary-layer growth rate on the box; that bound and the exclusion of a bounded tie loss are open problems.
  DOI: [10.5281/zenodo.24991749](https://doi.org/10.5281/zenodo.24991749)

### Monetary and fiscal interaction

- **[Unpleasant Arithmetic as a War of Attrition: When Does a Tighter Mandate Raise Expected Inflation?](https://github.com/tatashbar/unpleasant-arithmetic-war-of-attrition)**
  When a central bank holds the real rate above neutral against a treasury that runs deficits, does a tighter mandate lower expected inflation? The standoff is modeled as a war of attrition with a committed type on each side, stakes that move with the debt, and the fiscal limit as a deadline. The game has a unique equilibrium outcome except at a knife-edge tie, and under a standard support restriction on beliefs the rate cannot serve as a signal. In the benchmark without flow costs or discounting, tightening raises expected inflation and the probability that the central bank yields when the binding constraint is reputational, and lowers both when the treasury's option to wait for the fiscal limit binds, so that expected inflation can be U-shaped in the mandate with a minimizer given by one explicit equation. With discounting the result is proved on explicit debt ranges when each side's flow cost of fighting covers its own gain from delay. Without discounting and without the benchmark channel, when the treasury pays a flow cost and is the side expected to concede, tightening raises the yield probability in every standoff in which the central bank would concede before debt reaches 4 times its initial level, and expected inflation before a constant between 9.66 and 9.6631575 times that level; both constants are sharp, and the proof of the second is computer-assisted.
  DOI: [10.5281/zenodo.25007061](https://doi.org/10.5281/zenodo.25007061)

## Current interests

Stable matching with two and three sides, multi-item auctions, fair division of indivisible goods, heterogeneous-agent macroeconomics, and the identification of policy counterfactuals.

*The views here are mine.*
