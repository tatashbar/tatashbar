# Repositories

## Tools

- **[Economic Modeling Studio](https://github.com/tatashbar/Economic-Modeling-Studio)**
  Specialist agents and skills for gap, DSGE, CGE, trade, climate and other econometric models, which can also be combined as building blocks.

> The repositories below contain **experiments** I run in [my AI Studio](https://github.com/tatashbar/Economic-Modeling-Studio) using different AI models. I choose each problem, propose an approach, and guide the work step by step. I follow the main reasoning and decide whether to accept it, reject it, or suggest an alternative. I generally review the text and code at a high level, looking more closely when needed. So if you ask me about a specific detail later, I'll probably need to revisit it to refresh my memory. Any errors are mine. The results have not yet been peer reviewed.

## Matching markets

- **[Pittel's second-moment conjecture for nearly balanced stable matching markets is false](https://github.com/tatashbar/stable-matching-second-moment)**
  In a random market with n firms and n + 1 workers, the second moment of the number of stable matchings is of order n², so its ratio to the squared mean grows like (log n)². The conjectured bound fails at exactly this rate.
  DOI: [10.5281/zenodo.24634627](https://doi.org/10.5281/zenodo.24634627)

- **[Instances of the stable marriage problem with 420 stable matchings at n = 9 and 1854 at n = 11](https://github.com/tatashbar/stable-marriage-many-stable-matchings)**
  Two explicit instances, each counted by three independent programs: one of size 9 with exactly 420 stable matchings and one of size 11 with exactly 1854. They give lower bounds for the largest possible number of stable matchings at these sizes. An instance of size 10 with 1008 stable matchings is included for checking only; that value was first made public by someone else and is not claimed.
  DOI: [10.5281/zenodo.24670370](https://doi.org/10.5281/zenodo.24670370)

- **[An instance of size 7 with no weakly stable matching for three-sided matching with cyclic preferences](https://github.com/tatashbar/cyclic-three-sided-small-instances)**
  Men rank women, women rank dogs, dogs rank men. The note gives an instance with seven agents on each side in which every one of the 25,401,600 matchings has a blocking triple. The smallest size without a weakly stable matching is therefore 6 or 7.
  DOI: [10.5281/zenodo.24654696](https://doi.org/10.5281/zenodo.24654696) · arXiv: [2612.06382](https://arxiv.org/abs/2612.06382)

- **[One Extra Seat Is Not Enough: Capacity Expansion in Matching Markets with Couples](https://github.com/tatashbar/one-extra-seat-matching-with-couples)**
  Can one extra seat per hospital always restore stability in a matching market with couples? No: two hospitals and three couples already fail, and so do four hospitals whose couples have two options on disjoint hospital pairs, at every positive baseline. In the other direction, changing each quota by at most one, up or down, always suffices with at most four hospitals, so two extra seats per hospital are the sharp bound there. Limits: BIS stability; at most four hospitals, by an exact finite census; the general signed-unit question stays open.
  DOI: [10.5281/zenodo.25105015](https://doi.org/10.5281/zenodo.25105015)

- **[Strict Log-Convexity of Normalized Cumulants for Exponential Matchings: Selected Sizes, Long Rectangles, and the Square Assignment Cost](https://github.com/tatashbar/log-convex-cumulants-exponential-matchings)**
  For the cheapest k-edge matching in an m by n matrix of independent exponential costs, Wästlund (arXiv:2602.07563) observed that the cumulants divided by p! appeared log-concave. The opposite strict inequality holds at every order for k = 1, 2, 3, 7, 8 and 9, and for every k of 2 or more when the longer side is long enough. The summary with the limits is under [Random assignment and combinatorial optimization](#random-assignment-and-combinatorial-optimization).
  DOI: [10.5281/zenodo.25248767](https://doi.org/10.5281/zenodo.25248767)

- **[The Cost of a Missing Stable Pair: 248 Stable Matchings at Order Eight, and Fewer than 2.475842407^n in General](https://github.com/tatashbar/cost-of-a-missing-stable-pair)**
  How many stable matchings can a marriage market have if some man and some woman are partners in no stable matching? For eight men and eight women a computer-assisted proof gives exactly 248, against 268 without this restriction. Every market with n men and n women has fewer than 2.475842407^n stable matchings, and at most 445,299 at n = 16 (computer-assisted). Work in progress. Limits: the maximum with a missing pair is a conjecture beyond order eight, and the bounds at order sixteen are far apart.
  DOI: [10.5281/zenodo.25308639](https://doi.org/10.5281/zenodo.25308639)

- **[Stable Partners and the Growth of Stable Matching Counts](https://github.com/tatashbar/stable-partners-growth-stable-matching-counts)**
  How many stable pairs does a marriage market need to keep the maximum exponential growth rate of its stable matchings? A budget of B_n stable pairs suffices exactly when B_n/n tends to infinity. Every fixed cap on stable partners, even on one side only, lowers the growth rate, and each step up in the cap raises it. Limits: the unrestricted growth rate itself is not determined, and exact rates are known for caps one to four only. Companion to The Cost of a Missing Stable Pair.
  DOI: [10.5281/zenodo.25332119](https://doi.org/10.5281/zenodo.25332119)

- **[Rotation Lengths in Random Stable Marriage: A Half-Normal Limit Law](https://github.com/tatashbar/rotation-lengths-random-stable-marriage)**
  A rotation is one step between neighbouring stable matchings; its length is the number of couples it changes. In a random market with n men and n women, how long is a typical rotation? The text proves that the lengths, divided by the square root of n, follow a half-normal law, the curve drawn through the 1997 simulations of Oméro, Dzierzawa, Marsili and Zhang. It gives the count of rotations at each length, their number (about √(πn) log n) and the mean length √(n/π). Earlier bounds of Pittel (1992) and Cowgill (2026) gave the Gaussian factor and the order of the number.
  DOI: [10.5281/zenodo.25728921](https://doi.org/10.5281/zenodo.25728921)

## Auctions and fair division

- **[A General Theory of Optimal Multi-Item Auctions: Virtual Values and Dominant Strategies for Any Number of Additive or Unit-Demand Bidders with General Value Densities](https://github.com/tatashbar/general-theory-optimal-multi-item-auctions)**
  An optimal dominant-strategy auction for any numbers of additive or unit-demand bidders and goods; conditions on a deterministic optimum for two bidders and two uniform goods; and a smooth one-good law for which no program computes an optimal auction at all rational bids. Limits: implicit rule; no atoms or unbounded supports.
  DOI: [10.5281/zenodo.25513089](https://doi.org/10.5281/zenodo.25513089)

- **[A Revenue-Optimal DSIC Auction for Two Bidders and Two Items with Independent Uniform Values: An Exact Limit Construction and Certified Revenue Bounds](https://github.com/tatashbar/revenue-optimal-dsic-auction-two-bidders-two-items)**
  For two bidders and two uniform goods, an optimal dominant-strategy auction exists and is the limit of finite linear programs. A three-price menu earns over 0.876976483; no such auction earns over 0.877918038. Every optimal auction that treats the two bidders alike must use lotteries (computer-assisted proof); whether a deterministic auction that treats them differently can be optimal is open. The best revenue over deterministic auctions is attained. No closed form is known.
  DOI: [10.5281/zenodo.25440374](https://doi.org/10.5281/zenodo.25440374)

- **[Bayesian auctions earn strictly more than dominant-strategy auctions for two bidders and two uniform items: a certified gap](https://github.com/tatashbar/bic-dsic-gap-two-bidders-two-uniform-items)**
  For two additive bidders and two independent uniform items, the optimal Bayesian revenue lies between 0.893600608274 and 0.893926593180, at least 0.009124 above the best dominant-strategy auction. The note cites an earlier certification of the separation by J. Butler and says what it adds.
  DOI: [10.5281/zenodo.24637319](https://doi.org/10.5281/zenodo.24637319)

- **[EFX allocations for three types of goods: exact certificates](https://github.com/tatashbar/efx-three-types-of-goods)**
  An allocation is EFX if no agent envies another's bundle once any single good is removed from it; whether one always exists is open for four or more agents. When the goods are of at most three types, one exists for four agents with up to 15 goods, five agents with up to 12 and six agents with up to 10: exact certificates, checked by two programs that share no code.
  DOI: [10.5281/zenodo.24639718](https://doi.org/10.5281/zenodo.24639718)

- **[Envy-Freeness up to Any Good with Pareto Efficiency: Sharp Thresholds, Capped Demand, and Complexity](https://github.com/tatashbar/efx-four-agents-eleven-goods-one-bounded-ratio)**
  An allocation is EFX if no agent envies another's bundle once any single good is removed from it. When there are at most two goods more than agents and every good adds value, some allocation of all goods is both EFX and Pareto optimal; with three or more extra goods this can fail. Further chapters treat agents who count only their best few goods, approximate forms, incentives, and hardness results; one construction is conditional on a recent preprint. Five agents who value a bundle by its two best goods always have an EFX allocation of all goods. For agents who value a bundle by its best two goods, share a favorite good and each sort the other goods into two classes, a complete allocation that is EFX and gives groupwise maximin shares exists for any number of agents and goods. Three earlier parts treat four agents who count only their two best goods, four agents with additive values and at most eleven goods under conditions on their values, and the completion of partial allocations (partly computer-assisted). Version 1.9.
  DOI: [10.5281/zenodo.25699327](https://doi.org/10.5281/zenodo.25699327)

- **[The Computational Limits of EFX for Goods and Chores: No FPTAS Unless P = NP](https://github.com/tatashbar/computational-limits-of-efx-goods-and-chores)**
  How hard is it for a computer to find out whether goods or chores can be divided so that nobody envies another person once any one item is removed (EFX)? For chores with additive costs the question is strongly NP-complete, even with at most five cost values, so the smallest factor by which the condition must be relaxed has no fully polynomial-time approximation scheme unless P = NP. For goods it is strongly NP-complete to decide whether such a division can be as good for the worst-off person as the best one of all, already with two goods per person on average; counting the divisions is hard even when all have the same values.
  DOI: [10.5281/zenodo.25857801](https://doi.org/10.5281/zenodo.25857801)

- **[Structural Barriers and Bounded-Locality Guarantees for Half-Maximin Share](https://github.com/tatashbar/half-maximin-share-structural-barriers)**
  Can indivisible goods always be divided so that every agent receives half of her maximin share when valuations are subadditive? This is known for at most four agents and, by a formal proof of the AFTD project, for five; beyond that it is open. The text shows what a failure would have to look like, proves that none exists when all but two agents have simple local rules, and, given the five-agent theorem, settles six to eight agents with bounded local rules by exact computation. The general question stays open.
  DOI: [10.5281/zenodo.25707725](https://doi.org/10.5281/zenodo.25707725)

- **[Competitive equilibrium with unequal budgets for two agents with additive values: proved cases, counterexamples and an overlap conjecture](https://github.com/tatashbar/competitive-equilibrium-two-agents-unequal-budgets)**
  Two agents divide indivisible goods with unequal budgets. The existence question is reduced to an overlap conjecture on neighbouring Pareto optimal splits, which is proved in several cases. With at most five goods an equilibrium exists at every budget ratio other than one (computer-assisted, exact certificates). Six natural shortcuts are shown to fail.
  DOI: [10.5281/zenodo.24884592](https://doi.org/10.5281/zenodo.24884592)

- **[How Many Partitions Must We Observe? Estimating Shapley Payments with Externalities](https://github.com/tatashbar/partitions-shapley-payments-externalities)**
  When a coalition's worth depends on how the outsiders are arranged, how many arrangements must be observed to divide a fixed surplus by the value of Macho-Stadler, Pérez-Castrillo and Wettstein? With entry that never lowers a coalition's worth, a deterministic procedure needs exponentially many observations in the number of players for a fixed small error, a randomized one only of order log n. Limits: observations are counted, not computing time; the ranges of the error are sufficient, not shown to be optimal.
  DOI: [10.5281/zenodo.25263835](https://doi.org/10.5281/zenodo.25263835)

- **[The Price of Consistency in Two-Player Bargaining: Proportional Gains, Surviving Agreements and the Choice of Scale](https://github.com/tatashbar/price-of-consistency-bargaining)**
  The Nash solution keeps an agreement that survives when the feasible set shrinks, but it can give the two players very different fractions of their ideal gains. If the difference between these fractions is capped at f, the agreement must sometimes change; measured on the restricted scale the smallest possible worst change is exactly (1-2f)/3. With equal shares the worst change of the Kalai-Smorodinsky solution is computed in closed form for every scale. Limits: two players; between these cases only bounds are given.
  DOI: [10.5281/zenodo.25264183](https://doi.org/10.5281/zenodo.25264183)

## Contract design and holdout

- **[The Invisible Hand's Coordination Trap: Competition, Holdout, and the Economics of Initial Contract Design](https://github.com/tatashbar/invisible-hands-coordination-trap)**
  How much supplier competition is needed before the replacement of old production, which needs the release of many incumbents, can finance itself. The exact limiting adoption frontier, and how a few release clauses in the original contracts restore adoption. Version 1.1 adds a financing section: why the replacement project cannot simply borrow, and how much pledgeable income removes the trap. The square-root financing scale itself is known.
  DOI: [10.5281/zenodo.24856107](https://doi.org/10.5281/zenodo.24856107)

- **[Optimal Taxation with Multidimensional Private Information: Joint Taxation, the Onset of Pooling, and Equilibrium Prices](https://github.com/tatashbar/optimal-taxation-multidimensional-private-information)**
  A certified optimal joint tax on two income sources; all types separate with up to three sources and a positive share pools from four on; a pooling threshold in inequality aversion; endogenous prices. Limits: one uniform benchmark economy; pooled share of unknown size.
  DOI: [10.5281/zenodo.25552600](https://doi.org/10.5281/zenodo.25552600)

## Computing equilibria

- **[A doubling construction that makes the Lemke–Howson algorithm exponential from every starting label on zero-sum games](https://github.com/tatashbar/lemke-howson-zero-sum-doubling)**
  Zero-sum games can be solved in polynomial time by linear programming. The note builds zero-sum games on which the Lemke–Howson pivoting method needs exponentially many steps from every starting label of either player, whatever rule breaks ties.
  DOI: [10.5281/zenodo.24636373](https://doi.org/10.5281/zenodo.24636373)

- **[The Typical Random Game Has Fewer Nash Equilibria Than the Average](https://github.com/tatashbar/typical-random-game-fewer-nash-equilibria)**
  In an n x n game with Gaussian payoffs the mean number of Nash equilibria grows like e^{0.2816n}. A typical game has at most e^{0.2791n} with high probability, as Berg's replica computation indicates; the key is to condition on the row and column sums that all equilibria share. The second-moment exponent exists and is at least 0.5715780, and counts with supports of size n^iota concentrate. Constants are certified by ball arithmetic. Limits: Gaussian payoffs only; no exponential lower bound and no typical rate.
  DOI: [10.5281/zenodo.25111642](https://doi.org/10.5281/zenodo.25111642)

- **[The Second-Moment Exponent of the Number of Nash Equilibria in Random Bimatrix Games Is Attained at a Symmetric Point](https://github.com/tatashbar/second-moment-exponent-random-games)**
  The text above shows that the second moment of the number of Nash equilibria in an n x n game with Gaussian payoffs has an exponent, and conjectures that it equals the value of a symmetric tilt problem. Taking that variational formula as given, this note proves the conjecture: the supremum is attained at a point where the two overlaps are equal. Very close to the known numerical maximiser the stationary point is unique and symmetric. Both proofs are partly computer-assisted. Limits: uniqueness of the global maximiser is not proved. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25253441](https://doi.org/10.5281/zenodo.25253441)

- **[Nash's Early Papers Revisited: Existence, Poker, and What an Equilibrium Forecast Assumes](https://github.com/tatashbar/nash-early-papers-revisited)**
  How much does a Nash equilibrium tell us about what people will choose and what they can guarantee? This note checks Nash's three early existence arguments, which are correct, and recomputes the three-person poker calculations of Nash and Shapley. With an ante of at least four bets, all three players break even in the always-bet equilibrium, yet two of them cannot guarantee that outcome against coordinated opponents (for one of the two the failure was reported earlier). Two sharp bounds are proved, not formalized. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25253437](https://doi.org/10.5281/zenodo.25253437)

- **[The Cost of Private Randomization: Sharp Regret Bounds for Mean-Variance Games](https://github.com/tatashbar/cost-of-private-randomization)**
  When players dislike variance, tossing a coin between two equally good actions has a cost, and an exact equilibrium may not exist. How close can independent play come? For the evaluation E X - λ Var X and payoffs in [0,1], the worst case over all finite games is exactly λ³/64 for 0 ≤ λ ≤ 1, attained by a two-by-two game for each λ. With half the Gini mean difference as the penalty, the worst case is linear in λ, with coefficient 1/16 in the limit. Limits: worst cases on a fixed payoff scale; the Gini bound is not shown to be sharp at a fixed λ.
  DOI: [10.5281/zenodo.25262733](https://doi.org/10.5281/zenodo.25262733)

- **[How far can approximate play depart from backward induction? Depth, player count and full continuation deviations](https://github.com/tatashbar/approximate-play-backward-induction)**
  In a finite game of perfect information where every mover prefers the backward-induction action by a fixed margin, how likely can approximately subgame-perfect play be to leave the backward-induction path? With at least as many players as decisions the worst case is given exactly by a scalar recursion; with a fixed number of players it stays bounded at every depth, and its expansion to second order in the tolerance is given uniformly in the depth. Limits: binary actions and a uniform margin; the expansion is for small tolerances and for games without chance moves.
  DOI: [10.5281/zenodo.25263879](https://doi.org/10.5281/zenodo.25263879)

- **[The Computational Limits of Cooperation: State Complexity and the Folk Theorem](https://github.com/tatashbar/state-complexity-folk-theorem)**
  How many internal states must each player's strategy have to come close to a given payoff vector in a repeated game? For games with a common punishment equilibrium, N players, accuracy ε and a public signal with r values, the worst-case number per player is of order 1 + ln N/(r ε²). The lower bound comes from the need to coordinate and holds without incentives; the upper bound is attained by exact subgame-perfect equilibria. Limits: states are counted, not computing time; each player uses one machine; the lower bound is proved for very many players and growing action sets.
  DOI: [10.5281/zenodo.25264146](https://doi.org/10.5281/zenodo.25264146)

- **[How Fast Can Pricing Algorithms Learn and Still Sustain High Prices? Learning rates, rival experiments and the punishment margin](https://github.com/tatashbar/learning-rates-sustained-prices)**
  Two Q-learning algorithms set prices with one-period memory and sometimes try a random price. For a high price backed by a short sequence of punishment prices there is a sharp threshold for the learning rate: above it the algorithms almost surely do not settle on the price; below it, under a condition on the rival's experiments, they stay on it with an explicit positive probability. For win-stay-lose-shift in the prisoner's dilemma the threshold quantity is due to Liu, Xu and Zhao (2026). Limits: two firms; nothing is shown about which price is reached.
  DOI: [10.5281/zenodo.25294379](https://doi.org/10.5281/zenodo.25294379)

- **[The Typical Number of Nash Equilibria in Gaussian Bimatrix Games](https://github.com/tatashbar/typical-number-nash-equilibria-gaussian-games)**
  How many Nash equilibria does a typical n x n game with independent Gaussian payoffs have? The mean number grows like e^{0.2816n}, but the typical number is smaller: (1/n) log N_n converges to a constant in (0.27724911574, 0.27724911592), as Berg's replica computation predicted, and a uniformly chosen equilibrium uses about 30.35% of the actions. Limits: Gaussian payoffs only; the computer-assisted steps are interval computations, not formal proofs, and the proof is not machine-checked in full; not yet peer reviewed.
  DOI: [10.5281/zenodo.25341317](https://doi.org/10.5281/zenodo.25341317)

- **[Finite-Variance Universality for the Typical Number of Nash Equilibria](https://github.com/tatashbar/finite-variance-universality-nash-equilibria)**
  Does the typical number of Nash equilibria of an n x n game depend on the payoff law beyond its first two moments? For independent payoffs from any absolutely continuous law of mean zero and variance one, (1/n) log N_n is compared on both sides with a smoothed integral, using only a second moment. Given the Gaussian results and a computer-assisted inequality, it converges to the Gaussian constant 0.27724911..., and a uniformly chosen equilibrium uses about 30.35% of the actions. Limits: no rate; not yet peer reviewed.
  DOI: [10.5281/zenodo.25362771](https://doi.org/10.5281/zenodo.25362771)

- **[Payoff Correlation and the Typical Number of Nash Equilibria](https://github.com/tatashbar/payoff-correlation-typical-number-nash-equilibria)**
  How does the number of Nash equilibria of a large random game change when the payoffs are correlated, from zero sum (r = -1) to identical interests? For Gaussian payoffs the mean exponent is proved on [-1,1], and for every r > -1 the typical count grows exponentially but strictly below the mean. Near zero sum, with eps = 1 + r small, the typical exponent is eps/2 - eps^2/4 + (29/48 - pi/4) eps^3 + O(eps^4). At r = -9/20 it lies in (.1981269210, .1981269238), and at identical payoffs it is at most .3608 (both computer assisted). Version 1.4. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25363143](https://doi.org/10.5281/zenodo.25363143)
- **[Concentration of the Number of Nash Equilibria in Gaussian Bimatrix Games Across the Full Correlation Range](https://github.com/tatashbar/concentration-number-nash-equilibria-gaussian-games)**
  How much does the number of Nash equilibria of a random n x n game vary from game to game when the two payoffs in each cell are Gaussian with any correlation r, from zero sum to identical payoffs? The normalized log count concentrates around its mean uniformly on the closed interval [-1,1]: an exponential upper tail, a stretched exponential lower tail, almost sure concentration along every deterministic sequence of correlations, and means that are equicontinuous up to both endpoints. Limits: the means are not shown to converge. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25365353](https://doi.org/10.5281/zenodo.25365353)
- **[The Typical Number of Nash Equilibria in Gaussian Bimatrix Games at Correlation -9/20](https://github.com/tatashbar/typical-number-nash-equilibria-correlation-minus-9-20)**
  How many Nash equilibria does a typical random n x n game have when the two payoffs in each cell are Gaussian with correlation -9/20? A computer-assisted proof shows that the log count per action converges almost surely to a constant in (.1981269210, .1981269238), the value of a stationary solution, and that the support share of a uniformly chosen equilibrium converges in probability to a limit near .3346991. The identification extends to an open interval of correlations about -9/20 whose length is not computed. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25370097](https://doi.org/10.5281/zenodo.25370097)

- **[The Dimension Limit for the Number of Nash Equilibria in Gaussian Bimatrix Games](https://github.com/tatashbar/dimension-limit-nash-equilibria-gaussian-games)**
  Does the log number of Nash equilibria per action of a random n x n game with Gaussian payoffs of correlation r converge for every r? It stays open; this text proves conditions that any failure must satisfy. A failure gives a gap on an open interval of correlations and passes to a fixed block repeated many times. There, at almost every probe of the kinds studied, it forces an interval of critical values, a stationary path with a jump of nonzero area and a unit eigenvalue of a response matrix. No statement is computer assisted. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25400153](https://doi.org/10.5281/zenodo.25400153)

- **[Evolutionarily Stable Strategies in Random Games: Counterexamples to Conjectures of Hart, Rinott and Weiss](https://github.com/tatashbar/evolutionarily-stable-strategies-random-games)**
  How many evolutionarily stable strategies does a large symmetric game with independent random payoffs have? For heavy-tailed payoffs, Hart, Rinott and Weiss (2008) predicted a Poisson limit with one mean for all laws. The text proves a Poisson approximation in which the count of three-point strategies depends on the tail of the payoff law, through the probability that the square roots of three column maxima form a triangle. Pareto payoffs refute four of their five predictions, and a bounded example refutes their conjecture for bounded payoffs. The total count for the whole class stays open.
  DOI: [10.5281/zenodo.25728547](https://doi.org/10.5281/zenodo.25728547)

- **[Beyond 0.19, Toward 0.18: Polynomial-Time Approximation of Bimatrix Nash Equilibria](https://github.com/tatashbar/beyond-019-toward-018-bimatrix-nash-approximation)**
  A deterministic polynomial-time algorithm finds an additive 0.18630-approximate Nash equilibrium of any rational bimatrix game with payoffs in [0,1]. It extends the security test and repair of Cogentic and the tests, nested windows and averaging argument of Wu and Peng. The proof is computer-assisted: a rational certificate of 128 bands, checked by two exact programs. The time bound is theoretical, with astronomically large constants. The 0.18 guarantee stays open. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25448540](https://doi.org/10.5281/zenodo.25448540)

## Information design and coordination

- **[The Limits of Nash Equilibrium: Stable Prediction, Sharp Thresholds, and Public Signals](https://github.com/tatashbar/limits-of-nash-equilibrium)**
  Can one rule forecast Nash play stably as payoffs move? On 2 by k games only if regret above 1/8 is allowed; exact cutoffs for even binary populations. Public draws remove the cost; the text counts the draws needed. With a family of games as input, some questions are undecidable. Open: odd populations. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25531531](https://doi.org/10.5281/zenodo.25531531)

- **[How many private messages does coordination require? Finite Signal Structures, Sharp Alphabet Bounds, and Decidability](https://github.com/tatashbar/how-many-private-messages-coordination)**
  How many private messages per player bring the smallest equilibrium of a finite supermodular game within ε of a target law? With rational data C/ε suffice for every law in the closure, with no dominance state assumed, and an exact error formula for one target shows that this rate is sharp. Polynomial-time tests tell exact, bounded and unbounded cases apart. Brings together two earlier texts, listed below. Limits: binary actions; lower bound for one target in one game. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25579458](https://doi.org/10.5281/zenodo.25579458)

- **[How Many Private Messages Does Coordination Require? A Sharp Rate for Implementation in the Smallest Equilibrium](https://github.com/tatashbar/private-messages-coordination-sharp-rate)**
  How many private messages make the smallest equilibrium of a supermodular game reproduce a target law within eps? With a dominance state, C/eps per player suffice for every target in the closure; an exact frontier in a three-state game shows the rate cannot be improved. Limits: binary actions; lower bound for one game family and the full law.
  DOI: [10.5281/zenodo.25105024](https://doi.org/10.5281/zenodo.25105024)

- **[When Do Finitely Many Private Messages Suffice? Exact Implementation and Bounded Approximation in Coordination Games](https://github.com/tatashbar/finite-private-messages-coordination)**
  Can private messages make the smallest equilibrium of a supermodular game reproduce a target law exactly, approximate it with one fixed number of messages, or only with ever more messages? Tests for all three questions run in time polynomial in the size of the explicit payoff table, with no dominance state assumed; every law in the closure is reached within eps with C/eps messages; and some exact targets of length O(B) need about 2^B messages. Limits: binary actions; the table grows as 2^n in the number of players; checks on small games.
  DOI: [10.5281/zenodo.25105734](https://doi.org/10.5281/zenodo.25105734)

- **[The Value of Private Message Capacity: Algebraic Criteria and a Hierarchy of Rates](https://github.com/tatashbar/private-message-capacity-hierarchy-of-rates)**
  How fast does a designer's best payoff in the smallest equilibrium of a supermodular game improve with K private messages per player? For each d there is a fixed game in which the gap to the supremum is of order K^-d, while every fixed optimal target law still needs order 1/eps messages. Outside an algebraic exceptional set of payoff tables, log(1/eps) messages suffice for every limiting law; with two players the only rates are bounded, logarithmic and 1/eps. Limits: binary actions; one game for each d; some tests in floating point.
  DOI: [10.5281/zenodo.25105799](https://doi.org/10.5281/zenodo.25105799)

- **[Expected Communication in Coordination Games](https://github.com/tatashbar/expected-communication-coordination-games)**
  How many bits must a designer send on average to coordinate players in the least equilibrium? Outcomes reachable at a bounded average cost are exactly those with a countable activation order, which may have no first step, and in generic games one budget suffices for every outcome. In a hierarchy game the least cost for payoff error eps grows like an iterated logarithm of 1/eps, but like log(1/eps) for one fixed optimal outcome; Renyi rates are exact. Limits: binary actions; sharp rates for one game family.
  DOI: [10.5281/zenodo.25105864](https://doi.org/10.5281/zenodo.25105864)

- **[The Cost of Private Correlation in Coordination Games](https://github.com/tatashbar/private-correlation-cost-coordination-games)**
  How dependent must a designer's private messages be to secure adoption in the least equilibrium when good news is rare? Measured by total correlation given the state, the least cost is a sum of log cut prices along a maximum spanning forest, group by group after a principal partition by incentive slack, up to a bounded term; for a target success probability alpha, the cost is alpha times the formula at the odds divided by alpha. Feasibility is the sequential obedience test of Morris, Oyama and Takahashi. Limits: binary actions, two states; constants not computed.
  DOI: [10.5281/zenodo.25107860](https://doi.org/10.5281/zenodo.25107860)

- **[Hidden Randomness in Coordination Games](https://github.com/tatashbar/hidden-randomness-coordination-games)**
  How much hidden shared randomness must a designer use to make adoption survive the least equilibrium when good news is rare? A finite recursive test sorts fixed games into infeasible, bounded and log2(1/p) seed entropy; feasibility is the sequential obedience test of Morris, Oyama and Takahashi. Total correlation has an expansion in iterated logarithms with at most n-1 terms, and for submodular costs seed entropy and message dependence trade off along a sharp frontier. Limits: binary actions, two states; constants not computed.
  DOI: [10.5281/zenodo.25108196](https://doi.org/10.5281/zenodo.25108196)

- **[A Uniform Information Frontier for Coordination Games](https://github.com/tatashbar/uniform-information-frontier-coordination-games)**
  How much hidden randomness and dependence among private messages does a designer need to secure a target law of adopters in the least equilibrium? A finite convex program with one cutoff across states prices both at once, up to an error that depends only on the numbers of players and states, uniformly in the prior and payoffs. For explicit tables the program's budget excess can be evaluated within an additive error in time polynomial in their length; deciding zero dependence with succinct payoffs is strongly NP-hard. Limits: binary actions; constants not optimized.
  DOI: [10.5281/zenodo.25108379](https://doi.org/10.5281/zenodo.25108379)

- **[When Independent Signals Cannot Reach the Limit](https://github.com/tatashbar/independent-signals-cannot-reach-the-limit)**
  Can conditionally independent private messages reach every outcome they approach in the least equilibrium? No: with opposite favorable states, a target needs order eps^(-1/2) labels and is never reached, while correlated messages reach it exactly and one public bit repairs short targets. Exactness at K labels costs dependence of order K^-4. For one designer payoff the values are 7/5 < W_pub < 29/20, none attained. Limits: binary actions, two states; the upper bound 1.40434902 on W_pub rests on an unproved reduction.
  DOI: [10.5281/zenodo.25108505](https://doi.org/10.5281/zenodo.25108505)

- **[When Does a Finite Seed Suffice? Statewise Constraints in Coordination Games](https://github.com/tatashbar/finite-seed-statewise-constraints-coordination-games)**
  As a reserve-state bonus vanishes, can a fixed target be implemented with a bounded number of hidden product components in chosen states? An exact test, polynomial in explicit tables, decides it via path flows on subset graphs; caps that hold for each state alone can fail together, and any nonempty downward-closed family of non-reserve state sets arises. Covers free public signals. Limits: binary actions; scale extensions proved via changes to the main proof.
  DOI: [10.5281/zenodo.25108768](https://doi.org/10.5281/zenodo.25108768)

- **[Private Information and the Limits of Coordination: Exact Implementation, Hidden Correlation, and Computation](https://github.com/tatashbar/private-information-limits-of-coordination)**
  Which least-equilibrium targets can independent or hidden-correlated private messages reach? NP-complete from three players; n hidden scenarios suffice, sharp for n >= 17; disclosure or opposed roles encode square-root sums and log products. The potential part's subset test uses the inequalities of Morris, Oyama and Takahashi. Limits: binary actions outside one family; hardness relative to Sqrt-Sum; equality tied to the four exponentials conjecture.
  DOI: [10.5281/zenodo.25109693](https://doi.org/10.5281/zenodo.25109693)

- **[Finite Recoding of Private Signals: Exact Rationalizability and Uniform Alphabet Bounds](https://github.com/tatashbar/finite-private-signals-rationalizability-alphabet-bounds)**
  Finite local recodings keep each type's terminal ICR set exactly (standard Borel types) but can fail for partially correlated rationalizability. A fixed game needs unboundedly many labels, as in our earlier exact-targets text; here the targets have independent implementations. Two players, two states and a common favorable state: 12 labels suffice; the eps^(-1/2) three-state rate extends our two-state independent-signals result. Limits: binary actions; rings proved for one-sided effects only, general rings sketched.
  DOI: [10.5281/zenodo.25110104](https://doi.org/10.5281/zenodo.25110104)

- **[Finite Private Implementation Is Undecidable: A Fixed-Game Result for Partially Correlated Rationalizability](https://github.com/tatashbar/finite-private-implementation-undecidable)**
  In one fixed two-player game, can an outcome under interim partially correlated rationalizability be implemented exactly with finite conditionally independent signals? Every target in the family has a countable design; a finite one exists exactly when a fixed universal counter program halts, so recognizing them is complete for r.e. sets, given a quoted universality fact. Public disclosure does not help; finite approximations need logarithmically many extra labels. Limits: two players, independent signals, exact targets; a vast game.
  DOI: [10.5281/zenodo.25110340](https://doi.org/10.5281/zenodo.25110340)

- **[The Limits of Revelation: Communication, Approximate Incentives, and Full Implementation](https://github.com/tatashbar/limits-of-revelation-communication-implementation)**
  The revelation principle preserves outcomes, not the communication needed to reach them. How much is lost when a seller and a buyer must report simultaneously and incentives are ex post? With 2^q services, interaction needs q+1 bits and simultaneous reports 2^q+q, an example of Conitzer and Sandholm. New here: the exact frontier with a positive seller rent, the asymptotic frontier under approximate incentives, and NP-hardness of robust design. Limits: one seller, one buyer, finitely many types; some constructions are existence proofs.
  DOI: [10.5281/zenodo.25258722](https://doi.org/10.5281/zenodo.25258722)

- **[How Much Coordination Can Finite Knowledge Guarantee? Sharp Bounds on Welfare under Common Belief](https://github.com/tatashbar/finite-knowledge-coordination)**
  Two players can take a safe payoff or join a project that pays only if both join and the state is favorable. How much can they lose in the best equilibrium when they know the favorable event to depth k and hold it in common p-belief? The exact worst case is given. The known confidence levels that guarantee coordination are sharp at every finite depth; below them the full loss can persist when the safe payoff is at least one half. Limits: one payoff matrix, finite common-prior models, worst cases over information structures that may change with k.
  DOI: [10.5281/zenodo.25263271](https://doi.org/10.5281/zenodo.25263271)

- **[The Limits of Bayesian Agreement: Directed disagreement, heterogeneous priors, and the number of states](https://github.com/tatashbar/limits-of-bayesian-agreement)**
  A public statement can guarantee that some forecast in a panel exceeds another by a given margin without saying which one. How large can the margin be when any two personal priors differ by at most a factor L, and how many states does a model attaining it need? A finite convex test gives the largest margin; for every n ≥ 22 the worst graph on n agents needs exactly 2n states. For the complete graph with a common prior the value is due to Cichomski and Osękowski (2024). Limits: one binary event; whether 4n states always suffice is open.
  DOI: [10.5281/zenodo.25265570](https://doi.org/10.5281/zenodo.25265570)

- **[The Limits of Bayesian Representation: Discovery, prior regularity and the observation of opportunities](https://github.com/tatashbar/limits-of-bayesian-representation)**
  A buyer declines projects because she has never conceived of a diagnostic that would help her. What must a fully aware Bayesian model assume to reproduce her decisions in n experiments with one prior and one signal structure? If every n − 1 experiments have an explanation with prior ratio at most K, all n have one with perceived accuracy reduced by at most (1 − t)(K − 1)/(n + K − 2), and the bound is attained. Limits: one class of Bayesian explanations is tested; unawareness is not identified and the Harsanyi framework is not refuted.
  DOI: [10.5281/zenodo.25265788](https://doi.org/10.5281/zenodo.25265788)

## Quitting games

- **[A Finite Certificate for Exact-Equilibrium Nonexistence in Cyclic Quitting Games](https://github.com/tatashbar/quitting-games-nonexistence-certificate)**
  When can one prove, from the payoff table alone, that a quitting game has no exact Nash equilibrium? For three players with a cyclic payoff structure, finitely many inequalities on the table imply that an exact equilibrium in independent strategies exists if and only if no player prefers quitting alone to perpetual continuation. They hold in exact rational arithmetic on a ball of tables around a benchmark from a family of Solan (2001), and a second test covers every number of players. The tests are sufficient only, and nothing is claimed about approximate equilibria.
  DOI: [10.5281/zenodo.25037246](https://doi.org/10.5281/zenodo.25037246)

- **[Logarithmic-Period Approximation in Tournament Quitting Games](https://github.com/tatashbar/tournament-quitting-games-logarithmic-period)**
  How long must the period of a periodic profile be to bring the regret down to a given size in a quitting game that has no exact equilibrium? For every number of players from three upward, in a ball of games built on a tournament, an explicit profile in which three players take turns has period at most 3(N+1) and regret at most (3/10)4^(-N) against arbitrary deviations, so a period of order log(1/epsilon) is enough for regret epsilon. The absence of exact equilibria is taken from the entry above, and the lower bound on the period covers profiles of this form only.
  DOI: [10.5281/zenodo.25039623](https://doi.org/10.5281/zenodo.25039623)

- **[Game 201/2: Exact Nonexistence and the Unattained Zero-Regret Infimum](https://github.com/tatashbar/quitting-game-201-2-exact-nonexistence)**
  What can be proved about a single four-player quitting game that has neither a cyclic nor a tournament structure? For one table of integer payoffs there is no exact Nash equilibrium in independent strategies, while explicit periodic profiles make the regret as small as wanted, so the smallest possible regret is zero and is never reached. If the reward of one player when all four quit together is raised by kappa >= 0, an exact equilibrium exists if and only if kappa >= 9. The nonexistence proof is computer-assisted, and the results concern this one table.
  DOI: [10.5281/zenodo.25059070](https://doi.org/10.5281/zenodo.25059070)

- **[Robust Nonattainment of Nash Equilibrium in a Four-Player Quitting Game](https://github.com/tatashbar/quitting-game-robust-nonattainment)**
  Does the absence of an exact Nash equilibrium in a four-player quitting game survive small changes of its payoffs? For one table and every table near it, an exact equilibrium in independent strategies exists if and only if no player strictly prefers quitting alone to perpetual continuation. Near the table there are periodic profiles with regret at most epsilon and period of order log(1/epsilon). The proofs are computer-assisted, the first neighbourhood has no computed radius, and earlier notes of Gershuni state results of this kind for other tables.
  DOI: [10.5281/zenodo.25067942](https://doi.org/10.5281/zenodo.25067942)

- **[Exact Nonexistence and Logarithmic Periods in Forked Quitting Games](https://github.com/tatashbar/quitting-games-forked-nonexistence)**
  Can a quitting game have no exact Nash equilibrium when one player harms several others at once, so that the players do not form a tournament? For a class of such games with four or more players, which for four players contains every game within 1/800 of an explicit table, there is no exact equilibrium in independent strategies, and every profile that is periodic from the first date and has initial regret at most a small epsilon has period at least a constant times log(1/epsilon). The constants are not evaluated, and the approximate equilibria themselves come from the tournament paper above.
  DOI: [10.5281/zenodo.25072200](https://doi.org/10.5281/zenodo.25072200)

- **[Public-State Complexity of Targeted Equilibria in Quitting Games](https://github.com/tatashbar/quitting-games-public-state-complexity)**
  How many states must a public Markov signal have to approach a given outcome of a quitting game with small regret? For each number of states the paper gives an exact criterion; in one twelve-player game, with joint quitting required to vanish, no fixed number suffices, and regret and payoff error epsilon need of order log(1/epsilon) states. Limits: one game and target for the lower bounds, initial regret only, constants not evaluated.
  DOI: [10.5281/zenodo.25077892](https://doi.org/10.5281/zenodo.25077892)

- **[Private Memory Tradeoffs in Quitting Games](https://github.com/tatashbar/quitting-games-private-memory)**
  Which players of a quitting game can be restricted to small private clocks while all others stay free? Under stated conditions, two mandatory players with fixed caps keep the regret above a positive floor, not computed; open families of 3k-player games let any one designated player use one state but no two; in a six-player subfamily one cap forces the four pair members to use order log(1/epsilon)/epsilon states, attained for each fixed cap; at one table the regret exceeds 10^-300 when both designated players use constant quit probabilities.
  DOI: [10.5281/zenodo.25078036](https://doi.org/10.5281/zenodo.25078036)

- **[The Rank Boundary for Periodic Equilibrium in Quitting Games](https://github.com/tatashbar/quitting-games-rank-boundary)**
  When can an exact equilibrium of a quitting game be chosen periodic? With positive reciprocal sums of solo-quit payoffs, harm by every solo quit and no gain from pair quits, every sink component has rank at least three, and at rank three or four there is an exact equilibrium periodic from the first date, with period at most 5|S| - 10. A rank-five nine-player game has an exact equilibrium but none periodic, even ultimately; its least period for regret epsilon is of order log(1/epsilon). Limits: one game at rank five; crude constants.
  DOI: [10.5281/zenodo.25080276](https://doi.org/10.5281/zenodo.25080276)

- **[Joint Quitting in Approximate Equilibria of Quitting Games](https://github.com/tatashbar/quitting-games-joint-quitting)**
  When must approximate equilibria of a quitting game let two players quit at once? Payoffs without joint quitting are exactly those of signed singleton paths, with rational certificates for the others given rational data; a six-player family without exact equilibrium needs joint quitting for some payoffs only; on two four-player boxes small regret forces joint quitting (above 0.015 at regret 0.01; above 10^-25 at regret 10^-25); rotating pairs force participation only. The thresholds are not sharp, and several constants are not computed.
  DOI: [10.5281/zenodo.25080673](https://doi.org/10.5281/zenodo.25080673)

- **[When Exact Punishment Takes Infinite Expected Time](https://github.com/tatashbar/exact-punishment-infinite-expected-time)**
  How long must an exact punishment last when the enforcer cannot tell which of four hidden modes a deviation started? In a nine-player game the exact punishment exists, is unique up to events of probability zero and ends with probability one, but has infinite expected duration; with slack eta the least mean is of order sqrt(log(1/eta)), with a sharp constant, and a sure deadline needs order log(1/eta). Limits: one game; Nash equilibrium only.
  DOI: [10.5281/zenodo.25101389](https://doi.org/10.5281/zenodo.25101389)

- **[Exact Equilibrium and Infinite Clocks in Three-Player Quitting Games](https://github.com/tatashbar/quitting-games-infinite-clocks)**
  How complex must an exact equilibrium be when one exists? In a three-player quitting game whose solo quits form a cycle, neutral or slightly negative pair payoffs give no exact equilibrium; a common pair payoff a in (0, 1/4] gives exact equilibria that are all symmetric, with odds falling like 1/n or 1/sqrt(n), none periodic and none generated by a finite time-homogeneous device. A set with nonempty interior has none. Limits: countable public signals; one family of tables.
  DOI: [10.5281/zenodo.25102385](https://doi.org/10.5281/zenodo.25102385)

- **[The Cost of Restricting Who Can Quit Together](https://github.com/tatashbar/quitting-games-restricted-supports)**
  How much regret is lost if prescribed play may let only some groups of players quit together? For fixed player count an algorithm brackets the least regret within any error a, in time polynomial in 1/a, with an allowed calendar attaining the upper end; for n >= 3 there are games with an exact equilibrium in which every profile that never lets all n players quit together has regret at least 1/n (the value for n = 3). Limits: fixed n, impractical constants; does not decide whether the least regret is zero.
  DOI: [10.5281/zenodo.25181579](https://doi.org/10.5281/zenodo.25181579)

- **[When Punishments Need Memory in Controlled Stochastic Games](https://github.com/tatashbar/punishments-memory-controlled-stochastic-games)**
  Where can independently randomizing opponents hold a deviator exactly to the lowest payoff they can enforce? A finite test finds these states; if the tester's control is public, one adaptive punishment attains the cap at all of them; a stationary one also needs slack that pays for leakage at a uniform rate, which holds with finitely many controls. Hidden labels lower a cap from 1 to 1/3. Limits: one deviator at a time; independence given the public record assumed; decidability only.
  DOI: [10.5281/zenodo.25106040](https://doi.org/10.5281/zenodo.25106040)

- **[Finite Memory in Public Recursive Games](https://github.com/tatashbar/finite-memory-public-recursive-games)**
  Can every profile of a recursive game with publicly observed actions be replaced by a finite public controller? Yes: some finite controller preserves the outcome law, the payoffs and every player's unrestricted best-response value, from above and below, within any accuracy, also when play may never settle; strict feasibility problems become semidecidable. Limits: no existence of approximate equilibria; no explicit size bound; initial regret only.
  DOI: [10.5281/zenodo.25106140](https://doi.org/10.5281/zenodo.25106140)

- **[Finite Stopping Calendars in Controlled Stochastic Games](https://github.com/tatashbar/finite-stopping-calendars-controlled-stochastic-games)**
  Can prescribed stopping in a controlled stochastic game be cut to a finite deadline? Under uniform adaptive minorization, every date-state profile has one with deadline at most of order epsilon^-2 whose law and best responses change by O(epsilon). One controlled game needs order epsilon^-1 log(1/epsilon) for date-state profiles; a reset to one state defeats every deadline. Limits: approximate law only; crude constants.
  DOI: [10.5281/zenodo.25106403](https://doi.org/10.5281/zenodo.25106403)

- **[Logarithmic Periods and an Exact Equilibrium Boundary in Cyclic Quitting Games](https://github.com/tatashbar/quitting-games-cyclic-boundary-logarithmic-periods)**
  When does a quitting game with n >= 4 players on a directed cycle have an exact Nash equilibrium? For one family of tables, exactly when all designated pair rewards vanish; then all exact equilibria are described, with block survivals fixed after the first block, periodic or not. Near an explicit table there is none, and the least period for regret epsilon is of order log(1/epsilon). Limits: one family of tables; method and upper construction from the entries above.
  DOI: [10.5281/zenodo.25107858](https://doi.org/10.5281/zenodo.25107858)

- **[Identifying a Deviator in a Coalition: Sharp False-Blame Bounds and an Application to Stochastic Games](https://github.com/tatashbar/identifying-deviator-coalition)**
  Can a public record of play name a deviator when several players coordinate? One likelihood rule, blind to the coalition, names a given honest player with probability at most p^(1/(k+1)) against k deviators; the exponent is sharp, which answers for k = n-1 a question of Alon, Gunby, He, Shmaya and Solan. In stochastic games it shows that limit payoffs of fast-absorbing discounted approximate equilibria are uniform equilibrium payoffs, the discounted counterpart of a finite-horizon result in a public repository. Limits: unilateral deviations; critical timescales open.
  DOI: [10.5281/zenodo.25134285](https://doi.org/10.5281/zenodo.25134285)

- **[Continuation Resets in Recursive Stochastic Games: A Characterization of Limiting Nash Outcomes under Regeneration](https://github.com/tatashbar/continuation-resets-recursive-stochastic-games)**
  Which laws of terminal outcomes, never-ending play included, are limits of ordinary Nash play with vanishing regret in recursive games? Under a common return state, exactly the laws for which a finite measure on a compact graph of excursion summaries satisfies one occupation identity; every solution has bounded mass, and both directions are proved. Payoff versions and most devices are in a public repository and a companion text. Limits: no existence result; without the return state only necessity is proved.
  DOI: [10.5281/zenodo.25139020](https://doi.org/10.5281/zenodo.25139020)

## Stochastic games and verification

- **[Quantitative Verification of Independently Randomised Teams: A Nested Fixed-Point Test for Strict Safety Thresholds without Shared Randomness](https://github.com/tatashbar/independently-randomised-teams-strict-safety)**
  Can a team without shared randomness keep a set unreached with probability strictly above a threshold against every opponent? At the team's value the answer is given by a nested fixed-point test; the problem is complete for the existential theory of the reals, and full quantitative IRATL is P^ER-complete. Question posed by Brice, Henzinger, Montaseri, Shafiee and Thejaswini; one-player case, with observed actions, by Asadi, Brice and Henzinger. Limits: explicit arenas, state-only histories; strict reachability complexity not addressed.
  DOI: [10.5281/zenodo.25139723](https://doi.org/10.5281/zenodo.25139723)

- **[Approximate Nash Equilibrium Without Observable Mixing: An Existence Theorem for Binary Three-Player Games with Two Live States](https://github.com/tatashbar/approximate-equilibrium-three-player-two-live-states)**
  Every three-player recursive stochastic game with two nonabsorbing states, two actions per player and state and nonnegative terminal rewards has a uniform approximate Nash equilibrium when only realized actions and states are observed. The proof builds on the case of one nonabsorbing state (Solan 1999). Limits: binary actions, two states, three players, nonnegative rewards; a long written proof, read twice with AI assistance, awaiting outside verification.
  DOI: [10.5281/zenodo.25175665](https://doi.org/10.5281/zenodo.25175665)

- **[How Long Does Approximate Equilibrium Take? Polynomial Horizons and Sharp Memory Separations in Recursive Stochastic Games](https://github.com/tatashbar/polynomial-horizons-memory-separations-recursive-games)**
  Horizon and memory of uniform approximate equilibria in three-player recursive games: with two live states polynomial in 1/(epsilon kappa); on a fixed game order epsilon^-3 with one bit against order epsilon^-4 for date-and-state play. Version 1.2 adds order epsilon^-2 for any number of live states without a closed set (payoff-independent constant, exponent best possible), a second game needing order epsilon^-3, order epsilon^-(Upsilon+1) under a weighted payoff condition, and certified intervals for the least regret. Revises version 1.3.
  DOI: [10.5281/zenodo.25183884](https://doi.org/10.5281/zenodo.25183884)

- **[Infinite Games with Eventual Perfect Monitoring Have a Value for Every Bounded Borel Payoff](https://github.com/tatashbar/determinacy-eventual-perfect-monitoring)**
  Two-player zero-sum games in which each player learns the whole play only in the limit have a value for every bounded Borel payoff; Shmaya (2011) proved the win-lose case. Two proofs, and results for several players. Limits: finite actions, perfect recall, deterministic monitoring; approximate equilibria need not exist when the game is not zero-sum (separate paper).
  DOI: [10.5281/zenodo.25620804](https://doi.org/10.5281/zenodo.25620804)

- **[Nonexistence of Approximate Nash Equilibria in Two-Player Infinite Games with Eventual Perfect Monitoring](https://github.com/tatashbar/nonexistence-equilibria-eventual-perfect-monitoring)**
  Two players with two actions each, who see each other's actions after a fixed delay of two or more stages, need not have a 10^-4-equilibrium; a second example, with three players, has lower-semicontinuous payoffs. Limits: whether two players suffice with lower-semicontinuous payoffs is not known; the exact smallest regret of the two-player game is not known.
  DOI: [10.5281/zenodo.25633624](https://doi.org/10.5281/zenodo.25633624)

- **[Infinite Games with Stochastic Eventual Perfect Monitoring Need Not Have a Value for Bounded Borel Payoffs](https://github.com/tatashbar/nondeterminacy-stochastic-eventual-perfect-monitoring)**
  A Negative Answer to a Question of Arieli and Levy, with Exact Values and Conditions That Restore Determinacy. Three games with private random signals, all actions disclosed after a bounded or finite delay and payoffs with three values, whose lower and upper values differ; the largest gap given is just above 0.09. The value exists when the players eventually learn all but finitely many signals. Limits: only the second construction is formalized in Coq; the largest possible gap is not known.
  DOI: [10.5281/zenodo.25638592](https://doi.org/10.5281/zenodo.25638592)

## Voting and committee elections

- **[Core-Stable Committees That Are Priceable: The Laminar Case](https://github.com/tatashbar/core-stable-priceable-committees-laminar)**
  A note. Can a committee be both core-stable and priceable? If the supporter sets of the candidates are laminar and at least k candidates are approved, the Method of Equal Shares at its critical price gives a committee that is core-stable and priceable, and for rational weights also stable-priceable and core+; on party lists it is D'Hondt. Known before: the core on these profiles for rational weights (Pierczyński and Skowron), core with priceability on party-approval profiles (Gölz and Yaghoubizade). Limits: the general question stays open; beyond laminar profiles only a conditional result.
  DOI: [10.5281/zenodo.25141184](https://doi.org/10.5281/zenodo.25141184)

## General equilibrium

- **[Curvature Bounds for Unique Equilibrium with Separable Utilities: A Uniform Bound of Two and Sharp Frontiers for Two and Three Goods](https://github.com/tatashbar/curvature-bounds-unique-equilibrium)**
  How much relative risk aversion can each good carry before an exchange economy with separable Inada utilities has several equilibria? RRA at most 2 gives a unique, regular, stable equilibrium for any number of goods; for two goods the exact frontier is 1/R1 + 1/R2 >= 1, for three the same condition pair by pair. Known before: RRA below 4 with collinear endowments, connected equilibria for CES, a common HARA utility with two goods. Limits: with four goods the pairwise condition is no longer sufficient, the critical bound lies at least 0.27 to 0.70 percent inside it; exact frontier open.
  DOI: [10.5281/zenodo.25142996](https://doi.org/10.5281/zenodo.25142996)

- **[Uniqueness of Equilibrium with Many Goods and One Highly Curved Good: An Explicit Curvature Bound from Bregman Divergences](https://github.com/tatashbar/many-goods-curvature-bound)**
  If one good's components have RRA at most p > 2 and all others at most q <= p/(p-1), with (1/q - 1/p)(q - 1)^(p/(p-2)) <= 1/p + 1/q - 1, the equilibrium is unique and regular for any number of goods (q up to 3 - sqrt 3 at p = 4), and no larger q works for all numbers of goods. Known before: the uniform bound 2, the pairwise frontier for two and three goods and its failure with four, and the constant as the symmetry coefficient of a Bregman divergence. Limits: frontier for a fixed number of goods open; four-good brackets only at p = 3 and 6.
  DOI: [10.5281/zenodo.25167256](https://doi.org/10.5281/zenodo.25167256)

- **[Markups and the Uniqueness of Equilibrium in Production Networks](https://github.com/tatashbar/markups-uniqueness-production-networks)**
  When is the equilibrium of a production network with CES technologies and markups unique? If the total variation of the elasticities of substitution along the supply chain is below the elasticity of the most upstream block, it is unique for every factor supply, every markup and every such network. The condition is sharp: beyond it some network has three equilibria, even with individual markups close to one, because markups accumulate along long chains. Limits: theory with given markups; no calibration.
  DOI: [10.5281/zenodo.25306343](https://doi.org/10.5281/zenodo.25306343)

- **[Necessary and Sufficient Conditions for Decentralized Market Convergence: An Infinite Characterization and Exact Counterexamples in CES Exchange Economies](https://github.com/tatashbar/decentralized-market-convergence-ces)**
  Which step sizes make simultaneous price updates converge in every CES exchange economy of a class? An exact but infinite test, and economies with 16 goods whose prices cycle with period four although the clearing price is unique and locally attracting, proved in exact arithmetic. With two goods the local bound is exact. Limits: no terminating procedure; open for most elasticity ranges, for example at b=2.
  DOI: [10.5281/zenodo.25549768](https://doi.org/10.5281/zenodo.25549768)

## Random assignment and combinatorial optimization

- **[Strict Log-Convexity of Normalized Cumulants for Exponential Matchings: Selected Sizes, Long Rectangles, and the Square Assignment Cost](https://github.com/tatashbar/log-convex-cumulants-exponential-matchings)**
  For the cheapest k-edge matching in an m by n matrix of independent exponential costs, Wästlund (arXiv:2602.07563) observed that the cumulants divided by p! appeared log-concave. The opposite strict inequality holds: for k = 1, 2, 3, 7, 8 and 9 for every m and n, and for every k of 2 or more on long rectangles (partly computer-assisted). For the n by n perfect matching the third scaled cumulant tends to the constant 3.5787... that Wästlund predicted. Limits: shorter rectangles for the other k are not treated, and the numbered conjectures of that work are not refuted.
  DOI: [10.5281/zenodo.25248767](https://doi.org/10.5281/zenodo.25248767)

## Series: The Limits of Economic Policy

- **I. [The Limits of Economic Reform: Political Implementability, Private Information, and Credible Compensation](https://github.com/tatashbar/limits-of-economic-reform)**
  If voters know their own losses and can veto, can a government able to compensate all losers pass a reform? With payments capped by what later governments honor: a linear test, exact worst-case shares for binary and continuous losses, equal welfare under hard and average budgets for uniform and common-exponent power costs (not for all densities), for power-law costs, the optimum in every reporting equilibrium with extra messages, coalitions, repeated votes and computability. Earlier work showed agreement can fail. Version 2.1. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25374272](https://doi.org/10.5281/zenodo.25374272)

- **II. [The Limits of Rational Expectations: Belief Misspecification, Equilibrium Robustness, Learning, and Welfare](https://github.com/tatashbar/limits-of-rational-expectations)**
  How far can small belief errors move an economy? For games where agents aim at peer-set targets, the exact worst case over the class (e/(1-γ+γe) for equal stakes and peer response γ < 1), also for constrained choices and shared models, with welfare bounds. When investment in a worthless project buys information, the stock built before learning leaves a worst expected long-run price gap tending to 1-1/e; cost sharing makes it of order e for linear tests. Equilibrium robustness was known; these are class worst cases. Version 2.2. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25374124](https://doi.org/10.5281/zenodo.25374124)

- **III. [The Limits of Policy Counterfactuals: Partial Identification, Strategic Interaction, and Optimal Experimentation](https://github.com/tatashbar/limits-of-policy-counterfactuals)**
  How far can a forecast of an untried policy miss when spillovers are only partly known? For capacity games, and for investment that builds capital and institutional capacity: exact finite tests of the data, a sharp worst-case width attained by one pair of economies (for whole paths under strong conditions), the split between lasting ambiguity and sampling error, and least-cost experiment designs, with an exact example of audits and two reforms on one budget. Finite tests, regret values and several tools are known. Version 2.1. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25372833](https://doi.org/10.5281/zenodo.25372833)

- **IV. [The Limits of Economic Aggregation: Heterogeneous Agents, Policy Switching, and Sharp Approximation Bounds](https://github.com/tatashbar/limits-of-economic-aggregation)**
  How many statistics of a population must be stored to forecast demand and welfare after any reform sequence? In a transfer economy with rank-adjusting reforms and unit Lipschitz budgets, the exact worst-case error of continuous encoders with k statistics is 1/[2(1+sqrt2 k)^2] at every horizon; with two thresholds the rate depends on the arithmetic of the retention rate. General economies: rank tests, finite impossibility certificates, a 2d+1 bound. Builds on exact aggregation (Gorman, Lau, Reiter) and nonlinear widths. Version 1.1. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25400047](https://doi.org/10.5281/zenodo.25400047)

- **V. [The Predictive Limits of Nash Equilibrium: Learning, Information, and Equilibrium Selection](https://github.com/tatashbar/predictive-limits-of-nash-equilibrium)**
  How much early play must an observer see to predict the selected equilibrium? On coordination networks of matched pairs and unanimous projects: exact worst-case losses of unrestricted and single Nash forecasts at every observation budget, and the exact unrestricted loss in the first window of a deadline. Reachability of a strict equilibrium by order alone is NP-complete on odd-degree bipartite majority networks, counting #·NP-complete under metric reductions; programmable learners can make approximation undecidable. Version 1.1. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25400049](https://doi.org/10.5281/zenodo.25400049)

- **VI. [The Limits of Market Stability: General Equilibrium and Optimal Price Adjustment under Information Delays](https://github.com/tatashbar/limits-of-market-stability)**
  When sellers adjust prices to order reports that arrive late and the spending network is unknown, how should a fixed budget of adjustment speed be shared across markets? For the local dynamics of Cobb-Douglas exchange economies: exact delay tests for a fixed economy (known for myopic pricing), the worst case over all spending networks in three goods, and, for myopic pricing, the unique optimal speeds for three or more goods, one fast market and all others equal, computer-assisted from four goods on. Version 1.1. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25400051](https://doi.org/10.5281/zenodo.25400051)

- **VII. [The Limits of Mechanism Design: Communication Constraints, Payment Caps, and Welfare in Multi-Item Auctions](https://github.com/tatashbar/limits-of-mechanism-design)**
  How much surplus can a seller of several goods deliver when buyers send only a few messages and payments are capped? Under stated conditions: an if-and-only-if efficiency threshold for binary values with full support, a joint frontier when each buyer wants one good, the least penalty keeping it credible, the exact value of the first extra ranking message with at least as many goods as buyers, and a finite program for every alphabet with two uniform buyers. Few-bid and budgeted auctions were known. Version 1.1. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25400054](https://doi.org/10.5281/zenodo.25400054)

- **VIII. [The Limits of AI and the Value of Human Judgment in Economic Policy](https://github.com/tatashbar/limits-of-ai-and-the-value-of-human-judgment)**
  An AI system recommends the better policy in 75 of 100 cases; governments follow it in 50. Has welfare improved? The same figures fit both gains and losses. In a synthetic transfer reform with votes and a substitute payment: more political acceptance can lower the value of a pilot, a more accurate public assessment can worsen outcomes, joint AI and human review need not beat the better one, and rewarding approval can lose the welfare optimum. Human judgment can help when field inquiry finds a cause the records miss. Version 1.0. Not yet peer reviewed.
  DOI: [10.5281/zenodo.25435012](https://doi.org/10.5281/zenodo.25435012)

- **IX. [The Unobservable Foundations and Limits of Macroeconomic Policy: Joint Identification of Natural Interest Rates, Potential Output, Fiscal Capacity, and Optimal Stabilization](https://github.com/tatashbar/unobservable-foundations-and-limits-of-macroeconomic-policy)**
  Two economies with the same exact record but opposite rate gaps, output gaps, debt limits and best policies; exact small responses that do not fix the best large policy; a minimax-regret lottery; noisy trials. Limits: constructed economies with chosen numbers, no estimates.
  DOI: [10.5281/zenodo.25574584](https://doi.org/10.5281/zenodo.25574584)

- **X. [The Distributional Foundations and Limits of Macroeconomic Policy: Household Heterogeneity, Wealth–Earnings Dependence, and Optimal Monetary and Fiscal Policy](https://github.com/tatashbar/distributional-foundations-and-limits-of-macroeconomic-policy)**
  Same separate distributions of earnings and claims, opposite best policies when only the owners of the claims change; complete household histories that do not fix the best large policy; equal moments, different spending. Limits: constructed economies with chosen numbers, no estimates.
  DOI: [10.5281/zenodo.25574816](https://doi.org/10.5281/zenodo.25574816)

- **XI. [The Limits of Monetary Diagnosis: When the Gaps Are Unknown but the Policy Is Clear. Natural Interest Rates, Potential Output, and Fiscal Capacity under Debt-Service Feedback](https://github.com/tatashbar/limits-of-monetary-diagnosis)**
  Two constructed economies with the same data but opposite signs of the rate gap and the output gap, and different capacity to finance a debt-funded transfer. The data still sign the welfare effect of a small surprise rate change when price adjustment carries no welfare weight, and in the example the same easing is best for every admitted curvature below a critical weight. Limits: chosen numbers, nearly full pass-through of debt service into taxes, and debt bounds on a declared range.
  DOI: [10.5281/zenodo.25577768](https://doi.org/10.5281/zenodo.25577768)

## Macroeconomics and econometrics

### Series: Policy-Rule Counterfactuals after the Lucas Critique

- **[1. When the policy instrument is also a signal](https://github.com/tatashbar/lucas-critique-paper-1-policy-as-signal)**
  When a policy instrument responds to information the public does not have, a movement of the instrument has a direct effect and an effect through what the public infers, and a new rule changes the second. In a linear-Gaussian model with both channels: the exact set of rule counterfactuals consistent with data from several regimes, and the condition under which it is a point. One regime never suffices.
  DOI: [10.5281/zenodo.24672023](https://doi.org/10.5281/zenodo.24672023)

- **[2. What a rule change requires at second order](https://github.com/tatashbar/lucas-critique-paper-2-second-order)**
  In a linear economy the responses to policy shocks predict the effect of a change of the policy rule (McKay and Wolf 2023). For a smooth nonlinear economy with only some shock experiments available: the second-order term of a rule counterfactual in observable quantities, and the exact condition under which it is identified. Single-shock responses of all sizes leave the second-order effect of a two-shock reform completely open.
  DOI: [10.5281/zenodo.24672186](https://doi.org/10.5281/zenodo.24672186)

- **[3. Bounds on the speed and cost of acquiring credibility](https://github.com/tatashbar/lucas-critique-paper-3-credibility)**
  A policy rule is changed for good, but the public at first gives the new rule a probability below one and learns from the instrument. Expected doubt decays geometrically at an explicit rate, with closed-form bounds on the gap to the path on which the new rule is believed at once; within the class treated the rate cannot be improved. The public chooses between two known rules, and policy noise is Gaussian.
  DOI: [10.5281/zenodo.24672313](https://doi.org/10.5281/zenodo.24672313)

- **[4. Missing policy shocks, and what structure can and cannot buy](https://github.com/tatashbar/lucas-critique-paper-4-missing-shocks)**
  A researcher knows the effects of a few policy shocks and wants the outcome under a new rule that needs an instrument path outside their span. What the evidence does and does not determine under three levels of structure: a norm bound alone, time invariance, and a recurrence of finite order across horizons. The exact results concern identification; the main finding on estimation with noisy data is negative.
  DOI: [10.5281/zenodo.24684401](https://doi.org/10.5281/zenodo.24684401)

- **[5. Weak Identification and the Limits of a Standard Test](https://github.com/tatashbar/lucas-critique-paper-5-weak-identification)**
  The subset Anderson-Rubin test with reduced degrees of freedom over-rejects under a general covariance when the nuisance coefficient is weakly identified, a phenomenon found by simulation in Lee's (2014) thesis. Proved here: the exact null law and a closed-form size in his two-instrument design at the point of no identification, up to 14.65 percent at nominal 5 percent, and cases in which the projection critical value is the smallest valid one.
  DOI: [10.5281/zenodo.24702961](https://doi.org/10.5281/zenodo.24702961)

- **[6. The largest reform step that can be evaluated in advance](https://github.com/tatashbar/lucas-critique-paper-6-largest-reform-step)**
  When the economy reacts to the policy rule in force, how large a reform can be evaluated before it is tried? In a finite Markov decision process whose rewards and transitions change at a bounded rate with the rule: the smallest worst-case error of any evaluation of a new rule at a given distance from the rules already tried, in closed form, and the longest step whose value can be certified in advance within a given tolerance.
  DOI: [10.5281/zenodo.24848460](https://doi.org/10.5281/zenodo.24848460)

### Heterogeneous agents

- **[Same capital, different saving: believed to 0.003%, proved to 0.1%](https://github.com/tatashbar/same-capital-different-saving-krusell-smith)**
  Krusell and Smith report that a forecast of next quarter's capital from current capital and the regime is accurate to about 0.003% in their simulations. What can be proved, for every stationary equilibrium of the benchmark? An equilibrium exists. No log-linear rule with slopes near the reported ones is exact. A reference log-linear rule errs by more than 3.48 and at most 1,424 parts per million, and an explicit rule in capital and the regime by at most 995 (0.1%). Uniqueness is not proved. Computer-assisted; ongoing work.
  DOI: [10.5281/zenodo.25507093](https://doi.org/10.5281/zenodo.25507093)

- **[Wealth dispersion and aggregate saving in two- and three-period Krusell-Smith economies: certified examples](https://github.com/tatashbar/krusell-smith-finite-horizon-certified-examples)**
  A certified companion to the two-period laboratory of Krusell and Smith (2006), with aggregate and unemployment risk in the last period and with a third period. Rigorous bounds on how much the wealth distribution matters beyond its mean in these small economies. The qualitative point is not new.
  DOI: [10.5281/zenodo.24792950](https://doi.org/10.5281/zenodo.24792950)

- **[Too hawkish to exist: an upper bound on the Taylor coefficient in HANK models](https://github.com/tatashbar/taylor-coefficient-upper-bound-hank)**
  In heterogeneous-agent New Keynesian models the Taylor principle is a lower bound on the inflation coefficient of the policy rule. An upper bound can also exist: very aggressive rules behave like strict inflation targeting. If the symbol of strict inflation targeting has opposite signs at frequency zero and at the two-period frequency, no bounded equilibrium exists above a finite coefficient. A standard one-asset model has such a bound; equity revaluation removes it in a two-asset model.
  DOI: [10.5281/zenodo.24870325](https://doi.org/10.5281/zenodo.24870325)

- **[Linearizing Heterogeneous-Agent Models in Aggregate Shocks: Continuous Income, Finite Grids, and a Closed-Form Laboratory](https://github.com/tatashbar/linearizing-heterogeneous-agent-models)**
  When is the first-order (sequence-space) linearization of a borrowing-constrained household block accurate to second order? The block is strictly differentiable exactly when no atom of the stationary law sits on a kink; with finite income grids discount factors with such an atom are dense in an overlap regime that Tauchen-7 calibrations reach, so no locally uniform bound exists there, while continuous i.i.d. income gives one. Known before: countably many atoms on grids; differentiability assumed. Limits: partial equilibrium; computer-assisted parts at one calibration.
  DOI: [10.5281/zenodo.25167769](https://doi.org/10.5281/zenodo.25167769)

- **[Time Since a Wealth Reset from One Cross-Section: Identification and Minimax Rates](https://github.com/tatashbar/wealth-reset-age-cross-section)**
  In models where wealth grows at random and is reset by a death or a bankruptcy, what does one survey of wealth say about the time since the last reset? With known volatility the ages are identified, but when wealth is seen only inside a band the mean age is learned more slowly than at any power of the sample size, and more slowly still when the noise variance is unknown. Limits: one simple model, no data; the rates are about worst cases.
  DOI: [10.5281/zenodo.25305683](https://doi.org/10.5281/zenodo.25305683)

- **[Multiple Stationary Equilibria with Positive Interest Rates in the Aiyagari Model](https://github.com/tatashbar/aiyagari-positive-return-multiplicity)**
  Can the Aiyagari model with production have several stationary equilibria that all have a positive net interest rate? It has been conjectured that multiplicity requires negative net returns. With three or more wage states it does not: there are economies with at least 2n-3 positive-return equilibria and none at a nonpositive rate. Two examples are certified by interval arithmetic. Limits: the examples need extreme parameters (risk aversion 200 and more) and at least three wage states; for two income states, Liu and Tian give a counterexample.
  DOI: [10.5281/zenodo.25306843](https://doi.org/10.5281/zenodo.25306843)

- **[A Unique Steady State Does Not Guarantee Convergence in the Aiyagari Model](https://github.com/tatashbar/aiyagari-unique-steady-state-no-convergence)**
  Can capital fluctuate permanently when the stationary equilibrium is unique? One four-state Aiyagari economy has exactly one stationary equilibrium and at least two cycles, with capital rising by 51.25% and 53.94% (the second is certified in No. 3). In the usual annual range a cycle takes at least seven years, and eleven for a 1% output swing; at Aiyagari's benchmark values, thirteen and eighteen; the proofs are computer-assisted. Limits: the annual results are lower bounds; the examples use extreme parameters and are not calibrations. No. 1 of the series "Uniqueness and Dynamics in the Aiyagari Model", ongoing work.
  DOI: [10.5281/zenodo.25672721](https://doi.org/10.5281/zenodo.25672721)

- **[A Unique Steady State Does Not Determine the Future in the Aiyagari Model](https://github.com/tatashbar/aiyagari-unique-steady-state-dynamic-multiplicity)**
  Can an economy leave its unique steady state without an aggregate shock? In a five-state Aiyagari economy a continuum of paths leaves the stationary distribution and returns to it. In the four-state economy of Nos. 1 and 3 the stationary path is locally unique, but each phase of the first cycle admits a continuum of paths. In a two-state annual benchmark, staying is the only perfect-foresight path at risk aversion one to three; the proofs are computer-assisted. Limits: the examples use extreme parameters; at risk aversion four and five there is only a bound. No. 2 of the series "Uniqueness and Dynamics in the Aiyagari Model", ongoing work.
  DOI: [10.5281/zenodo.25672812](https://doi.org/10.5281/zenodo.25672812)

- **[Stationary Uniqueness, Dynamic Determinacy, and Global Convergence in the Aiyagari Model](https://github.com/tatashbar/aiyagari-uniqueness-determinacy-convergence)**
  Does a unique steady state determine the path or its limit? Five of the six combinations of stationary uniqueness, dynamic determinacy and common convergence occur. One four-state economy with a unique stationary equilibrium has at least two two-period cycles, with capital rising by 51.25% and 53.94%; the proof is computer-assisted. Limits: the examples use extreme parameters, two need transition matrices with zero entries, and whether the two uniqueness properties imply convergence is open. No. 3 of the series "Uniqueness and Dynamics in the Aiyagari Model", ongoing work.
  DOI: [10.5281/zenodo.25672814](https://doi.org/10.5281/zenodo.25672814)

- **[Uniqueness of Transition Paths in the Aiyagari Model](https://github.com/tatashbar/aiyagari-unique-transition-paths)**
  Does a policy reform lead to exactly one transition path? In a two-state annual Aiyagari economy with log utility, exactly one perfect-foresight path follows a permanent productivity change between -15.3% and +11.9%, the repeal of a 10% or 20% capital income tax, or the introduction of a 10% tax. At risk aversion two there is one path, and it converges, for productivity changes of up to 10%; at risk aversion three, up to 1%. The proofs are computer-assisted. An extreme five-state economy has at least two paths. No. 4 of the series "Uniqueness and Dynamics in the Aiyagari Model", ongoing work.
  DOI: [10.5281/zenodo.25695582](https://doi.org/10.5281/zenodo.25695582)

- **[When is the heterogeneous-agent Taylor principle exact? A frequency-domain condition and a counterexample](https://github.com/tatashbar/hank-taylor-principle-exactness)**
  Auclert, Rognlie and Straub proposed that a heterogeneous-agent New Keynesian economy is determinate exactly when its symbol is positive at frequency zero. A condition on the phase of one function of frequency makes this threshold exact. It is exact in a Bewley economy with log utility and bonds in zero net supply whenever the natural-rate block is well posed, and it can fail when the real rate moves interest income between groups with different asset demands. Limits: the analysis is local; for the standard Bewley economy the question stays open.
  DOI: [10.5281/zenodo.25308086](https://doi.org/10.5281/zenodo.25308086)

### Sovereign debt

- **[The limits of sovereign debt restructuring and optimal borrowing under repeated shocks](https://github.com/tatashbar/sovereign-debt-restructuring-limits)**
  Creditors who discount the future at different rates share a dated fiscal budget. A voluntary restructuring can be impossible even when each claim, valued alone, fits inside the budget: joint acceptance depends on the timing of the budget, not only on its present values. Exact conditions for two creditor classes, financing ceilings when creditors must accept again after each shock, and a model in which lower borrowing can maximize welfare. Theoretical; all examples are constructed.
  DOI: [10.5281/zenodo.24879988](https://doi.org/10.5281/zenodo.24879988)

- **[When the GDP denominator changes sovereign financing: a causal solvability result in a two-household economy](https://github.com/tatashbar/gdp-denominator-sovereign-financing)**
  A financing rule can fix the amount raised at auction as a share of current output or of last quarter's nominal GDP. In a two-household economy with hand-to-mouth workers and an active interest-rate rule, the first has no bounded equilibrium where the second has a unique one. The weights on the GDP vintages matter, not their average age. In a published two-asset model the change of rule alters the responses but not finite-horizon solvability. Theoretical; all examples are constructed.
  DOI: [10.5281/zenodo.24915174](https://doi.org/10.5281/zenodo.24915174)

- **[Ordinary debt offers little insurance against persistent fiscal news: estimated spending responses and an exception for reversals](https://github.com/tatashbar/debt-maturity-fiscal-news-insurance)**
  How much of the insurance of state-indexed debt can a government get from a positive book of ordinary bonds of different maturities? A closed formula gives the loss of the best book for small fiscal news. On the estimated response of United States government purchases to military news, maturities up to 30 years recover 8.58 percent of the loss under bills. With protected payments and bounded public assets no maturity ceiling removes the loss.
  DOI: [10.5281/zenodo.24916923](https://doi.org/10.5281/zenodo.24916923)

- **[Safe debt capacity when the pricing law can change](https://github.com/tatashbar/safe-debt-capacity-changing-law)**
  How much debt can a government without taxes roll over for sure when it does not know the probability law with which investors price the debt, and that law may change at most K times? Under log utility, and when the frontier starts where debt builds up, K changes give the same capacity as a law that may change at every date exactly when K is at least L-1, where L counts the blocks of worst laws on one path of slow growth. Limits: the starting condition is checked in the examples, not derived; the examples are constructed and their effects are small.
  DOI: [10.5281/zenodo.25307239](https://doi.org/10.5281/zenodo.25307239)

- **[Sovereign default with persistent income and re-entry: a verified equilibrium and welfare by initial debt](https://github.com/tatashbar/sovereign-default-persistent-income-reentry)**
  Uniqueness results for the Eaton-Gersovitz model of sovereign debt fix the value of default outside the equilibrium, or assume independent income shocks when re-entry is allowed. For an economy outside both cases, with three persistent income states and random re-entry, a computer-assisted proof gives an equilibrium for every parameter pair in a small box; it is the only one of its form. A larger default loss raises all debt limits. Limits: one economy with stylized default losses, not a calibration; equilibria of other forms are not excluded.
  DOI: [10.5281/zenodo.25308427](https://doi.org/10.5281/zenodo.25308427)

### Fiscal theory of the price level

- **[Selecting the Fiscal Theory in a Sticky-Price Game: Re-Anchoring, Off-Path Booms and the Price of Nominal Debt](https://github.com/tatashbar/fiscal-theory-sticky-price-game)**
  Can a government that is a player, with capped taxes and no default, make the fiscal-theory price level the unique outcome of a sticky-price game? In the nonlinear Calvo model under an interest-rate peg, a strategy that stops taxing after a departure and re-anchors the nominal path after a deep deflation does so exactly when the discount factor times the fastest pace of Calvo inflation is at least one; below that, no strategy that holds the peg does. Re-anchoring needs a wide range of marginal utility, with a lower bound that a zero-rate episode nearly reaches in the computations.
  DOI: [10.5281/zenodo.24960508](https://doi.org/10.5281/zenodo.24960508)

- **[An Invariant Price Range for the Nonlinear Calvo Model](https://github.com/tatashbar/nonlinear-calvo-invariant-price-range)**
  The nonlinear Calvo pricing block under an interest-rate peg, started from an arbitrary price level and an arbitrary price dispersion. A change of variables gives a range of reset prices that the model maps into itself when the Frisch elasticity is at least one; existence of a price path and convergence to the steady state follow. After a large deflation the computed price path is not unique: the paths differ in the date at which the price level falls back. The entry above uses these results.
  DOI: [10.5281/zenodo.24960276](https://doi.org/10.5281/zenodo.24960276)

### Monetary policy, learning and growth

- **[Stagnation Traps under Adaptive Learning: When a Held Rate Hike Costs Growth for Good](https://github.com/tatashbar/stagnation-traps-adaptive-learning)**
  Can a temporary monetary tightening lower growth for good? In the Keynesian growth model of Benigno and Fornaro, households and firms that learn do not stay in the baseline stagnation trap: it is a tipping point between recovery and a collapse of expectations. A central bank that holds the rate above neutral makes full employment unstable for as long as it holds. In the computed examples a hike of a few tenths of a point held for 12 to 16 periods sends the economy to a trap at the zero lower bound; these examples need a neutral nominal rate of 6 to 8 percent.
  DOI: [10.5281/zenodo.24964315](https://doi.org/10.5281/zenodo.24964315)

### Monetary policy and behavioral expectations

- **[When Does a Rate Hike Backfire? Behavioral Expectation Operators, Interest-Rate Pegs and the Sign of the Inflation Response](https://github.com/tatashbar/neo-fisherian-sign-behavioral-expectations)**
  Does a credible rise in a pegged interest rate raise or lower inflation on impact? When households and firms forecast with a linear behavioral operator that makes the peg equilibrium unique, the sign is a property of the operator. Time-invariant operators that preserve constants and make the peg determinate give a rise of inflation on impact for every autoregressive rise in the peg; in the wider class the sign is decided by attention at the announcement date. One closed-form case has a computer-assisted proof.
  DOI: [10.5281/zenodo.24980640](https://doi.org/10.5281/zenodo.24980640)

### Monetary policy as a signal

- **[When Does a Rate Hike Backfire? Equilibrium Selection in a Sticky-Price Signaling Game with Frozen-Rate Risk](https://github.com/tatashbar/rate-hike-signaling-equilibrium-selection)**
  Can a surprise rate hike raise inflation because it tells the public that the central bank has seen stronger demand? In a discretionary New Keynesian model in which the policy rate is a signal, the D1 refinement selects an equilibrium in which a hike lowers inflation in almost every state; the information effect only weakens it. With linear stage play, a risk that next period's rate is frozen does not reverse hikes below a closed-form threshold; above it the result rests on computed slope conditions. A hike can backfire at liftoff from a hard floor.
  DOI: [10.5281/zenodo.25051702](https://doi.org/10.5281/zenodo.25051702)

### Monetary policy committees

- **[When a Tougher Hawk Means Fewer Hikes: Veto Fear in a Rate Committee with an Endogenous State](https://github.com/tatashbar/rate-committee-veto-fear)**
  Can a more hawkish member make a rate committee respond less to inflation? A hawk and a dove set a policy rate under unanimity, so last period's rate is the status quo, and the rate moves next period's inflation. With two inflation states the equilibria are classified in closed form: when the dove's weight is below a threshold, a hawk above a second threshold leaves a single equilibrium in which no hike is ever approved from the low rate. In a Gaussian model, that every equilibrium is a cutoff pair is shown only for a nearly homogeneous committee.
  DOI: [10.5281/zenodo.24991755](https://doi.org/10.5281/zenodo.24991755)

### Growth and innovation

- **[Radical Catch-Up and the Low-Rate Growth Collapse: Growth Floors, a Boundary Layer and a Conditional Dichotomy](https://github.com/tatashbar/radical-catch-up-low-rate-growth)**
  In the leader-follower model of Liu, Mian and Sufi (2022), growth falls to the diffusion rate as the interest rate goes to zero. When a follower's success closes the whole gap with a constant probability p and the cost of effort is strictly convex, low-rate growth has a floor in every symmetric stationary Markov perfect equilibrium, uniform in p on (0, 0.05]; the floor bites only for rates of order p^3. On a certified branch of equilibria at p = 0, growth stays below about a third of that floor for rates between 0.0003 and 0.1, given three tail lemmas stated as hypotheses.
  DOI: [10.5281/zenodo.24991749](https://doi.org/10.5281/zenodo.24991749)

- **[What Task Data Reveal about Explosive Growth in Automated Research](https://github.com/tatashbar/task-data-explosive-research-growth)**
  If machines take over research tasks, can knowledge reach infinity in finite time, and can data tell? In a task model in which compute is shared between goods and research, data on prices, output and task assignments identify machine productivity up to the hardest task that machines already perform, and nothing beyond it. Whether finite-time escape is feasible depends on the tail beyond that point, so two economies can agree on all such data and differ in whether escape is possible. Limits: feasibility, not the choice of a planner or a market; the example is constructed.
  DOI: [10.5281/zenodo.25305011](https://doi.org/10.5281/zenodo.25305011)

- **[Research near a knowledge ceiling in a Ramsey model with rival research capital](https://github.com/tatashbar/research-near-knowledge-ceiling-ramsey)**
  Capital can produce goods or be moved into a laboratory. If knowledge can rise only a little above its present level, is it worth paying for the last ideas? The first-order value of a small ceiling is found exactly, for every timing of research. It leads to one cutoff stock of capital: near the ceiling, research has positive value when the path without research passes the cutoff, and poorer economies that will pass it postpone research. Limits: the results hold for small ceilings; the examples are constructed.
  DOI: [10.5281/zenodo.25305675](https://doi.org/10.5281/zenodo.25305675)

### Asset bubbles

- **[Two Equilibria at One Asset Price in an Overlapping-Generations Economy with Capital and a Dividend-Paying Asset](https://github.com/tatashbar/two-equilibria-dividend-asset-olg)**
  In Tirole's economy with capital and an asset that pays dividends, does the initial asset price determine the equilibrium? It does when saving rises with the interest rate. When saving falls with the interest rate, two equilibria can share the same initial capital and the same initial price, with bubbles of different size; a sharp bound on the return to capital rules this out when net investment is not negative. One example is proved with interval arithmetic. Limits: deterministic dividends; the example needs very high returns.
  DOI: [10.5281/zenodo.25305697](https://doi.org/10.5281/zenodo.25305697)

### Labor markets

- **[The Fundamental-Surplus Bound with Stochastic Productivity: When It Holds State by State and When It Fails](https://github.com/tatashbar/fundamental-surplus-bound-stochastic-dmp)**
  Across steady states of the search and matching model, the response of labor market tightness to productivity is limited by the fundamental surplus. When productivity moves at random, the same bound holds in every state under two conditions, on wages and on the process, and examples show that neither can simply be dropped. If productivity can fall below the value of home production the bound can fail, and a sharp replacement holds for the log-autoregression. Limits: exogenous separation and Nash bargaining in every period; no calibration.
  DOI: [10.5281/zenodo.25306373](https://doi.org/10.5281/zenodo.25306373)

- **[Capped Matching Probabilities and Multiple Equilibria in the Search and Matching Model](https://github.com/tatashbar/capped-matching-multiple-equilibria)**
  In discrete time the Cobb-Douglas matching function is often cut off so that its probabilities stay at or below one. The cut-off is not neutral: when vacancies are filled with certainty, one value of a job is consistent with many levels of hiring. The paper gives conditions under which every job-finding probability is an equilibrium outcome, conditions for uniqueness, and cycles in unemployment without shocks. Limits: theory with risk-neutral agents; the example is not a calibration.
  DOI: [10.5281/zenodo.25306559](https://doi.org/10.5281/zenodo.25306559)

- **[How Fast Should Tasks Be Automated? Wages in the Long Run and over Finite Horizons with Optimal Saving](https://github.com/tatashbar/automation-speed-wages-optimal-saving)**
  In the task model of Korinek and Suh (2024), one constant speed of automation gives the highest long-run growth of wages. This ranking survives when households save optimally, and for low risk aversion no path of automation lifts wages above a ceiling that grows at a fixed rate. In two computed examples the best constant speed for a worker is well below the long-run one over ten years and slightly above it over fifty. Limits: the finite-horizon results are computed, not proved, and the examples are not calibrations.
  DOI: [10.5281/zenodo.25310780](https://doi.org/10.5281/zenodo.25310780)

### Monetary and fiscal interaction

- **[Unpleasant Arithmetic as a War of Attrition: When Does a Tighter Mandate Raise Expected Inflation?](https://github.com/tatashbar/unpleasant-arithmetic-war-of-attrition)**
  When a central bank holds the real rate above neutral against a treasury that runs deficits, does a tighter mandate lower expected inflation? The standoff is a war of attrition with a committed type on each side and the fiscal limit as a deadline. In the benchmark without flow costs or discounting, tightening raises expected inflation when the binding constraint is reputational and lowers it when the treasury's option to wait for the fiscal limit binds, so expected inflation can be U-shaped in the mandate. The extensions hold on explicit ranges, and one proof is computer-assisted.
  DOI: [10.5281/zenodo.25007061](https://doi.org/10.5281/zenodo.25007061)

## Finance and risk sharing

- **[Finance and risk sharing in Lean 4](https://github.com/tatashbar/finance-and-risk-sharing-in-lean)**
  A personal project: 200 small models of lending, investment and financial stability, each stated and proved in Lean 4. When can a lender accept repayment at face value while another investment pays a positive return? Each result holds within its own stated model.

## Current interests

Stable matching with two and three sides, multi-item auctions, fair division of indivisible goods, heterogeneous-agent macroeconomics, and the identification of policy counterfactuals.

*The views here are mine.*
