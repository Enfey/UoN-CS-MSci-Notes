TYPE 1 BOTH
SINGLETON and NON-SINGLETON inputs - only affect fuzzification to make contrasting and comparing straightforward.
MAMADANI INFERENCE for LINGUISTIC CONSEQUENTS

## Overview
- Fuzzy inference systems to determine hospital referral advice
- Both type 1 fuzzy sytems, with case 2 designed as being non-singleton, such that only the fuzzification changes so the two systems are easier to contrast and compare.
- Both of the systems use mamdani inference, as opposed to say takagi sugeno kang systems, as we thought that the linguistic consequents of mamdani systems are vastly more interpretable than local regression models which we do not have the data to fit.

### Linguistic variables
- The inputs to the system, given in the brief, are temperature, headache, and age.
- Obviously, given domain for all, except temperature
- We derived our domain for temperature, and the boundaries of our terms from the medical literature
- For example extreme hypothermia is classed as 24 degrees and below, for a doctors office it is extremely unlikely someone below this would survive let alone make it to a doctors, thus it marks a sensible bound, though any value classed as middling hypothermia would also be valid. This explains the large core of this linguistic term
	- To get the hi
- All other linguistic terms and their bounds are derived from the medical literature, even implicitly, for example age of 75 is marked by a higher likelihood of sepsis and other dangerous infections, as such we end the adult term there, and do similar for the child term, leaving the adult term to be their complement. 
	- I should state the the adult term begins so early, as to our knowledge, no medical literature advises school age children differently, thus aborbs that age group
- The output terms, and their colour, correspond to the three levels of advice issued by NHS england's symptom pages.
	- You may observe that there is a threshold here that we compare agains the centroid of the aggregated output set. 
	- the choice of this threshold is not arbitrary.
	- We divided the domain into those 3 terms evenly, and set the referral threshold to be where the emergency term begins i.e., the patient has an emergency to ANY degree, which we believe to be interpretable, especially for a medical professional.

### Membership functions i.e., why trapezoidal
- Sources describe 'ideal' values of a particular medical category such as hypothermia as a range, rather than a single perfect value.
- Now this more or less rules out the choice of triangular membership functions, as we would actively be ignoring information by say, taking the medium of such an interval. 
- We also ruled out gaussian and other data-driven membership functions:
	- They imply a statistical distribution of said values that we do not have the data to estimate accurately, harming the explainability of each term such a function is used for.
	- Beyond this, with our design principle, based on lecture content, to design the membership functions of adjacent terms to cross at half membership, it means that even with full membership in an adjacent term one would still have some membership in the term that uses the gaussian
		It is a slight issue, as you could just floor it, but how do you know in practice when to distinguish from noise vs something the system is telling you
- On the other hand, trapezoids core satisfies the range, specifically, the core is defined as the range of values that the consulted sources agree upon, with the slope spanning the disagreement, generally. 
- Urgency terms depart from this slightly as there are no numeric parameters that inform their definition; we merely divided their domain into 3 terms with identical shape and area, and extended the outer terms beyond the domain such that the defuzzified output can span the entire domain, which increases explainability. 
	- Otherwise the max you could get for say centroid, at maximal emergency i.e., the output set is just the emergency set would be around 87.5

### Fuzzification
- Case 1 uses singleton fuzzification as we are sure of the readings
- Case 2 models input intervals as epistemic crisp sets, where one of the readings is the true reading. 
	- The membership here for a given term is the average of the membership function for each value in the interval
	- This is known as its subsethood
	- We chose to use this operator as our primary operator for non-singleton fuzzification, as this way we do not actively ignore information. It will do so no matter the size of the interval, but there is a technique to identify potential noise and suggest re-evaluating the patient that we use, that we'll get onto.

### Rulebase
- Much like our linguistic terms, our rulebase is derived and backed by medical literature, and so we link those combinations of the input terms to a respective output term.
	- For example fever is typically managed at home in adults, and thus alone would not constitute an emergency, unlike say, hyperpyrexia which immediatel motivates medical attention.
- We implemented a separate check of monotonicity. Now this check is responsible for verifying that that within our rulebase, an urgency term will never be lesser where the input terms on the lhs of the rule, signify higher risk.
	- This is implemented by instantiating 'neighbouring rules' i.e., rules with the same structure, except with riskier terms, and then ensuring that the implicit urgency rank (just numbers) never gets lower as you have these riskier terms, for all rules.
- We should note that headache term is not present in Young infant nor Young child entirely due to the fact that they cannot verbally describe their headache pain numerically, and that a parent's estimate in the pain literature was found to not be interchangeable with self-description. 
	- Obviously this affects inference as we have less to go off of, you can argue this leads to more extreme decisions as there is less to garner firing strength and such off of, but we have found that the system, according to real-world semantics, makes correct decisions in the majority of cases.
### Inference and defuzzification
- Our systems use min-max operators for inference and aggregation.
- We defuzzify via the centroid method such that each fired term contributes proportionally. 
- Alongside numeric defuzzification, we've implemented jaccard similarity for 2 fuzzy sets, to derive a concrete linguistic term that the aggregated output set is most similar to, alongside the referral threshold we compare the centroid to.

#### Operator family choice
- We can use the control surface and simple reasoning to explain our choice:
	- The visualised referral boundary on our control surface where age is fixed, shows the difference between choice in min max and the product/probabilistic or family
	- The boundary is smoother, transitioning more 'cleanly' as inputs differ, as all antecedent memberships and output memberships are considered, whereas the selective nature of the former depicts stricter boundaries
- You can argue that this is more considerate of all portions of the input, and we acknowledge this, however, you must also consider that this selectivity offers a degree of explainability not afforded by the latter family
	- What we mean is say, for min, we derive the firing strength from exactly one antecedent membership for a given rule; it is easy to track exactly why those inputs yielded that output set, important in a medical context. 

#### Defuzzification choice
- We chose from a number of defuzzification methods, which we can see when we execute case 1
	- We implemented height, bisector defuzzification, and mean of maxima, on top of centroid
- Whilst we did implement these, none of them are used for anything other than comparing against the centroid method; we opted to choose the centroid method and extend the outer terms of the output variable such that the centroid could span the whole domain for a few reasons:
	- It is the standard choice for mamdani systems, and it is notably a 'stable' method of defuzzification, in that slight changes to the firing strengths/output set result in slight changes to the centroid; the same cannot be said for MoM
		- E.g., vary from 40.49 to 40.51, because the emergency portion of the output set has a core with maximal membership, averaging it yields 100 for 40.51, vs 0 for 40.49, showing how sensitive it is
	- In terms of bisector, it jumps also in similar cases on the threshold of being an emergency vs non-urgent, as there is 'space' in the output set, such that the area, when divided, may mandata   massive jump whereas the centroid slides smoothly with such changes.
	- Height (generally) Estimate output by taking weighted average of representative values from individual rule contributions, cheap cause no aggregation required for rule based variant, but this method actively ignores the shape of the output sets, and is indeed an estimation.
		- Note we have an alternative implementation for height gleaned from juzzy that aggregates the firing strengths of ALL the rules that conclude the urgency terms, and then calls height, instead of doing this repeatedly, to avoid bias from the rulebase/density of emergency terms in the rulebase affecting the result.


### Fuzzification choice
- Already discussed choice of trapezoidal membership functions
- Case 2: chose subsethood, over sup-min because we wanted to consider the entire input interval.
- What we mean is that, for case 2, because we system remains the same beyond fuzzification, we need one concrete membership value for each respective input term.
- The obvious standard choices are the aforementioned sup-min and subsethood; sup-min takes the maximal observed membership value for a given interval and uses that as the firing strength for a given term. It is not considerate of all information, and actively ignores noise. 
	- Beyond this, we found that it skewed output sets toward weaker output terms. 
	- This is primarily due to the fact that it gives weight to values that would mostly be ignored by averaging, by taking the max, and so where the decision is already clear, it drags down said clear decisions. This goes in all directions and is not restricted to say, just emergency terms. 
- We wanted something that was considerate of the entire input interval as speaking practically, we are not sure which element of the epistemic crisp set is 'correct', and thus they are all treated equally. This also makes the output set move smoothly as intervals widen and change, leading to a more predictable system.

### Comparison with synthetic patients breakdown
- In the report, we generated 3000 synthetic patients.
- Each patient's case 1 referral decision was the baseline, and we compared case 2 and its different fuzzification methods.
- Note that the age was fixed: headache width was either 2 or 3, and temperature was random each time with an interval +/- 0.5 (ish, because the start point can be -0.5 to x) defined around the random temperature, same as for headache.
	- **Midpoint**
		- Performs similarly to subsethood. Averaging a membership function is equivalent to taking the midpoint membership where said function is linear across the input interval i.e., is just the core and has no slope.
	- **Subsethood**
		- See above
	- **Sup-min**
		- Misses many more referrals than the above 2 methods, with similar number of false alarms
		- The reason being is its amplification of weaker terms, and the density of emergency terms, often pulling urgency below the referral threshold
- **Band**
	- Should be noted that the **band** which executes the permutations of given input intervals i.e., the ones we supply under case 1, thus giving a range of centroid values, where if any centroid value exceeds the referral threshold, we say that the decision is unclear, as that permutation may indeed be the correct reading, and we suggest retaking the reading.
	- This is specific to case 2, naturally.
	- This caught every missed referral, however this would not generalise for extremely wide intervals say 1 degree and 4 for headache width, and unknown age, as we only take 12 x 12 x 12 samples due to computational limits.
- **Unclear**
	- Should note that in the table the flagged unclear portion is always the subsethood decision; we only ever refer based on that decision for the stated reasons prior, and so we show its value in the output, but it is not used for referral.
	- Sup min had 207 missed referrals, with the band catching the 89 that subsethood ALSO missed.