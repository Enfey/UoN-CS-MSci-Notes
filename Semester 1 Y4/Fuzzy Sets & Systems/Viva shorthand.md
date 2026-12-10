## Commands Felix
- python -m fis.case1 38.5 7 21 --plot - walk through memberships (e.g., why trapezoid, defuzzification differences, then the decision and choice of threshhold, and linguistic output)
- python -m fis.case1 38.2 0 0.2 - show that same fever in young infant gives referral immediately, age terms change the advice
- python -m fis.case1 38.5 7 21 --family product_probabilistic - yields 66.54, close to 67.35, all antecedents considered, slower evaluation, and is likely smaller just due to the dampening effect of multiplication on the rules
- python -m fis.case1 40.49 0 30 && python -m fis.case1 40.51 0 30
	MoM = 0 vs 100, bisector jumps, height and centroid stay the same, but we opt for centroid as we didn't want, for per rule, to bias to more dense rules, nor did we want to ignore our output sets and simply choose representative
	values, as we actively forego information by doing so. Jumps due to gap(bisector, picks A/2 to divide area of output set cleanly), and how membership is raised for the output set and how that affects the average(MoM)
- python -m fis.rulebase - no violations, acquire neighbouring rules i.e., those with riskier inputs for a given rule, and ensure that the urgency never decrases as input decreases, guarantee of monotonicity and 
	medical grounding within our rulebase.
- python -m fis.case1 45 11 140 clamp with warning
	- loops over readings, issues warning, treated as most extreme legal value, clipped to 0.0 or 1.0 in membership function

## Additional info/Caveats
- Overview
	- Type 1 both, case 2 = NS intervals as epistemic crisp sets.
- Ling variables
	- Temp domain is extreme hypothermia and hyperpyrexia cut off
	- All terms derived from medical literature e.g., 75 = risk factor for sepsis, adult treated same as teenager, so absorbs that term
	- 3 for output, equal area/shape, no centroid bias, threshold = emergency begins.
- Rules
	- No headache term for young infant/child, cannot report on their own verbally, is set to 1.0 - have les to go off of, but makes correct decisions in most cases.
	- Monotonicity
## Questions
- Why not say height defuzzification which also should move smoothly unlike bisector and MoM?
	Is reductionist, reduces each rule to one point, and reduces to only 3 points with per term, whereas centroid is standard + considers aggregated set
- Why sup-min over subsethood?
	sup-min counts a term the interval touches as fully as a range of values that denote a term strongly within the interval, amplifying weak terms, often skewing below the referral threshold
- Why is threshold 65?
	is where emergency term begins, due to tradeoff, want to refer asap, as missing emergency costs more than unnecessary referral
- Why use min-max/talk through control surface?
	- Standard mamdani choice, aids interpretability/explainability, each rule fired based on one consequent, yet product-probabilistic gives similar results, though has softer boundaries, cs shows
- Rulebase?
	32 rules as combination of possible terms we devised, consequents based on NHS guidance; terms devised from medical literature (waffle), and consequents derived from that e.g., hypothermia always emergency
- How did you validate this design?
	no real patient data. perhaps a misstep on our part: monotonicity, hand-picked comparison, 3000 synthetic patients, operator comparison.
- Why 12 samples for the band?
	samples puts temperature points apart finer than a thermometer reads, so more samples do not benefit, esp in real world, regulations on these things. also computationally satisfiable.
- Why trapezoids?
	Sources give ranges, not ideal values, core = agreement, slope = disagreement, we do not have ideal values for tri, or data to estimate data-driven + issue of always have some membership, more complexity to remove
- Which system would you prefer for real-world deployment?
	Case 2 easily, real readings have noise/uncertainty, unclear flag caught every referral that case 1 had, as real reading is sampled, but realistically, neither, as the rules are devised from guidelines rather than real patient outcomes