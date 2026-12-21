## Interpretable AI (XAI)
- XAI *normally* stands for **explainable AI**
- We use the the two terms interchangeably, but we can define what we mean concretely below.
	- **Miller** - Interpretability is the *degree to which an observer can understand the cause of a decision.* It depends on who the observer is, and it is about the **cause** of a particular decision.
	- **Biran and Cotton**: Systems are interpretable if their operations can be understood by a human; this is either through introspection/reasoning (read the model itself), or a produced system explanation. 
- For example, a machine learning system which takes images as input and classifies animals, recognises a cat. 
- Just saying 'cat' does not explain how the AI arrived at this decision. 
- An XAI explanation would return the label, plus its justification: whiskers, fur, claws, tail, body length, etc.
	The system is thus explainable/interpretable in some manner, as there is a produced system explanation.
	![](Pasted%20image%2020261111210451.png)
### XAI - Fuzzy sets and systems
- We're interested in whether fuzzy systems are interpretable. 
- We break this down into components; Fuzzy sets, Rulebase, Operators, Structure(e.g., hierarchical fuzzy sets?).
- Some of these **can be** interpretable i.e., understood by *some* humans, subject to certain criteria e.g., do the FSs reflect a linguistic meaning, is there a reasonable amount of rules, and do they map to real-world concepts.
	- Thus the answer is conditional. 
- The criteria we have matches two standard categories in the fuzzy interpretability literature:
	- **Semantic Interpretability** - do the fuzzy sets reflect a *linguistic meaning*? Typical conditions are that the sets: 
		- Distinguishable from one another
		- Cover the domain 
		- Are consistent with their labels (and this is agreed upon)
	- **Complexity** - how many rules, how many antecedents per rule, and how many sets do describe each linguistic variable, defuzzification method, etc.
#### Our focus
- We focus on a small part of interpretability of fuzzy logic systems
- We focus on the **systematic modelling of input uncertainty**
	- We want to maximise our capacity to explain and communicate **why** and **how** fuzzy systems address and handle *input uncertainty.*
	- We want to tune only the related parts of the system of a non-uncertain input system (singleton) to allow the system to map cleanly to uncertain inputs, and that these design choices are explicit, effective, and overtly use available information, best practices, and insight
	- This allows us to justify our ability to model this input uncertainty, and allows us to explain how outcomes are achieved in the system with respect to these modifications. 

## Non-singleton fuzzy logic systems
- In **non-singleton fuzzy systems** (NSFLs), we do not use a singleton fuzzy set to model our input/domain, but a *non-singleton* fuzzy set.
	- We will explain this below
- The non-singleton fuzzy set captures that we have **some** knowledge about the input $x$.
### Fuzzification
- **Singleton fuzzification**
	- We use a *singleton fuzzy set to model our input*
	- What we mean by this is we have a reading $x'$, and a domain value $x$.
	- The membership function $\mu_I(x) = 1$ if $x = x'$, $0$ otherwise.
	- This is our singleton fuzzy set predicated on $x$ for a given input $x'$; naturally it is a crisp singleton set (which is just a special case of fuzzy set)
- **Non-singleton fuzzification**
	- We use a *non-singleton fuzzy set to model our input*
	- What we mean by this is instead of giving membership only where $x' = x$, the non-singleton input set gives graded membership values around domain values similar to $x'$
	- Say we had the reading $x' = 22$, the membership function for the input fuzzy set may be something like:
		$$\mu_{I}(x) = max (0, 1-\frac{x-22}{2})$$
		Every value between 20 and 24 is a member, with membership falling as you move away from 22, yielding a genuine type-1 fuzzy set.
- The non-singleton fuzzy set captures that we have *some* knowledge about the actual value $x'$ that we read.

![](Pasted%20image%2020261111214909.png)

### Epistemic and Ontic NS Fuzzy sets
- **Epistemic**
	- An epistemic fuzzy set **represents incomplete knowledge** about a single true value.
	- It captures a *disjunctive relation* between elements i.e., one of the elements (values on $x$) is the correct input, but we do not know which one
		- The membership grades naturally denote how plausible each domain element is as being the correct value.
	- It captures that we have some incomplete knowledge of the actual value $x'$
	- We represent all the knowledge we are privy to in this epistemic set and this forms our input NSFS for our NSFLs
	- The example before was an example of an epistemic system:
		- The membership unction expresses that the value is probably near 22, but we have incomplete knowledge e.g., sensor noise. 
- **Ontic**
	- The set itself is the actual value, and does not model uncertainty.
	- It captures a *conjunctive* relationship between its elements, in that they are all belong together and jointly make up the input.
	- Nothing here is unknown; we are not modelling uncertainty and have complete knowledge of the input.
	- For example, a patient's blood pressure ranged from 110-140 over a day. 
		- This interval is the observation itself, and every value in it occurred.
			- (the input can be the interval itself e.g., pass output of an algorithm directly to NSFLS, or pass FS by representing as FS and then destructuring it? i suppose!)
			- the same interval is epistemic if it describes a range of possible readings rather than 'all the values occurred.'
		- Thus all have membership degree of $1$ in an ontic fuzzy set as the knowledge is 'complete'.

### Distribution
- **Data-driven**
	- Is the input set's membership function designed according to observed data e.g., the spread of recent readings?
- **A priori**
	- Is the input set's membership function designed from knowledge known before any data is seen e.g., a sensors specified accuracy of $\pm 0.5^{\circ}$?
	- Can be either a priori or data-driven for epistemic; ontic is not designed a priori as the set is just the datum. 
- **Normal**
	- Does at least one value $x$ have maximal membership (1) in the input fuzzy set?
	- For an epistemic set, this is expected, since the true value lies in the domain. 
	- An ontic set need not be normal e.g., the membership values may be derived according to the mode and mean, which may not yield an $x$ with $\mu_I(x) = 1$ 
- **Convex**
	- Does the membership function have no dips i.e., never decrease then increase again?
	- Possible for both convex and epistemic.
	- Triangles and gaussians are convex, the shape below is not:
		![](Pasted%20image%2020261111221136.png)

### Motivation - Modelling uncertainty where it occurs
- By systematically modelling specific sources of uncertainty within appropriate parts of a fuzzy system we can achieve the following:
	- More faithful real world modelling and performance (not computational perofmance, we mean real-world accuracy)
	- Better system design, maintenance, and adaptability
	- Better interpretability
- There are three places that uncertainty may live in a fuzzy system:
	- The antecedents
	- The consequents
	- The input
- With SFLSs we have the first two via corresponding fuzzy sets (for Mamdani), yet we do not have the first, as the inputs are entirely crisp singletons that must be precisely known.
- We ask then, why use NSFLSs?
	- The only portion of the system we need modify is the fuzzification, as only the input is missing its representation of uncertainty
		- This means we can avoid modifying unrelated parts of the system, which would otherwise harm the design
	- Easy to adapt existing FLSs to use this.
	- We can map this uncertainty directly to the antecedent fuzzy sets via some method to derive the membership of the non-singleton input, and this should map cleanly.
		- If the firing strengths reflect the uncertainty of the input via the above, that uncertainty carries through the rules to the output, which is not the case for singleton input!
### NSFLs Challenges
#### Fuzzification
- How do we systematically create input fuzzy sets which reflect input uncertainty?
- The input set should explicitly be designed according to the information available about the uncertainty e.g., temperature readings are an epistemic crisp set and is convex, as we do not know which value actually occurred. 
	![](Pasted%20image%2020261221012622.png)
- For interval input, with one true value that is unknown, and the measurement of it is noisy, we'd like to know how to design an input fuzzy set around said value to denote the uncertainty of the reading itself.  I.e., the set is epistemic and non-crisp.
- We typically fix the shape as a gaussian distribution on the *measured* value.
- If we do not know the degree of noise, we estimate it from a sliding window of the most recent samples; if we do know the degree of noise, we set that as the standard deviation. 
	- I.e., we estimate it either online, or it is known offline. 
	- Gaussian is beneficial as it has this singular parameter, which is set a priori or offline as just mentioned; we may have other shapes, we can estimate performance offline and alter the derivation of non-singleton inputs given measurements according to system needs. 
	- Though does assume that the noise is distributed normally, which may not always be the case.
#### Composition
- How do we faithfully map the input FS to the antecedent FS to generate firing strength?
- **Sup min**
	- Take the maximal membership (intersection) of the discretisation of the non-singleton input in the antecedent i.e., where they overlap
		![](Pasted%20image%2020261221014529.png)
	- Simple enough to calculate but must check every $x$ in the input and compute the intersection, then take the maximum of those.
	- This gives us our firing strength. 
	- However this is ignorant of the entire range of noise and assumes a 'happy' path of sorts, two inputs with different uncertainity would in fact give the same firing strength due to this.
- **Subsethood**
	- Uses the entirety of the overlap by taking the average of the intersection of each of the discretised points of the non-singleton input set with the antecedent.
- **Similarity based.** and **Centroid based** - does what it says on the tin, not much to say here. 

#### NSFLs - Inference alternatives
- It should be noted that the choice of composition substantially affects how the input fuzzy set and the antecedent fuzzy sets interact.
	![](Pasted%20image%2020261221015230.png)
	If we vary the input uncertainty $X$ denotes via its s.d. and then compute the firing strength using the above methods, you can see how the firing strength changes depending on the method chosen
	![](Pasted%20image%2020261221015411.png)
	Subsethood naturally trends to lower strength as the distribution widens, whereas sup-min remains relatively the same as membership can never be dragged down as you only expand the shape of the set.

##### Impact/Performance of alternative composition methods
- The alternatives handle uncertainty better and often perform better in applications, as we are not discarding all of the noise in the fuzzy input set and just taking the intersecting maximal membership.
	- The alternatives either use the whole overlap (centroid - computed over the set intersection), or the whole set (subsethood, similarity)
	- This is the 'faithful' mapping we wish to achieve. 
- This is regarded as 'free' performance, as we make gains only by merely changing an operator of the NSFLs inference. 

### Adaptive NSFLSs
- Earlier results have assumed the noise level was known a priori and was used to set the standard distribution
- In practice, the noise level often varies from the baseline; we do not know the level of uncertainity offline, and it may vary
- So, we must determine, for an epistemic input fuzzy set, how to represent this degree of uncertainty, adapting to the online changes.
- The idea of an adaptive NSFLS is to adopt noise estimation;
	- We wish to determine the level of noise in the available sample of recent points in a time series
	- We modify the gaussian input membership function to reflect uncertainty levels with respect to a time series, and a number of samples with inherent noise (i.e., s.d. and variance.)
	- For a discrete time series $x_{(t)}$ and a sliding window over $N$ samples with respect to that series, the standard deviation $\sigma_G$ of the Gaussian input NS membership function can be parameterised by: $$\sigma_G = \sqrt{\frac{1}{N}\sum_{t}^{N}\frac{1}{2}\left(x_{(t)} - x_{(t-1)}\right)^{2}}$$
	- With $x_{t} - x_{t-1}$ being the difference between neighbouring samples with respect to the time series; usually these are very close, so any difference is usually noise as the true values cancel out.
	- We are left with noise, which has standard deviation, but we cannot average the raw differences in noise as this will also likely tend to zero.
	- So we then square to get the variance; however this contains $2 \sigma^2$, so we must eliminate $2$ via $\frac{1}{{2}} \cdot 2 \sigma^2$  
	- Then average for $N$ most recent samples to get the noise for that window.
	- Then take the square root at the end to squash the variance into a single s.d. we can use.

#### Online noise estimation's relation to type 2
- At each time step $t$, a sliding window of size $N$ over recent samples gives one noise estimate via the altered membership function where the spread around the center measurement is determined via $\sigma_G$ 
- The estimate above is then the standard deviation parameter of the traditional Gaussian membership function, yielding a type-1 Gaussian input set with respect to $c$ and $\sigma_G$, effectively capturing how noisy the input is with regard to recent measurements.
- However, the estimate itself varies strongly from step to step and over time; a type-1 set squashes this information and gives one average that do not vary, with exact precision
- An interval type-2 set replaces the the single membership function with a band between a lower and upper membership function (the footprint of uncertainity), representing the doubt about the noise estimate
- To construct this:
	- Window over the recent noisy data
	- Estimate and store the noise level as before
	- Build the type-1 Gaussian
	- Take a second window, over the stored estimates, and measure their differences, and use that to construct the upper and lower membership functions
- With this, the online estimations become the input to the IT2 construction. 