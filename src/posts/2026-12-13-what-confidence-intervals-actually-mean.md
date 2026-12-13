---
title: "What Confidence Intervals Actually Mean"
date: 2026-12-13
topic: science
excerpt: "Confidence intervals are among the most misread statistics in science — understanding what they do and don't say changes how you evaluate evidence."
buffered: true
---

The confidence interval is everywhere in published science, yet surveys of researchers consistently show that most people — including many who use them — misstate what a confidence interval actually tells you. The misreading is not trivial; it shapes how we evaluate medical evidence, policy research, and scientific claims about the world.

## What a confidence interval is not

The most common misinterpretation goes like this: a 95% confidence interval means there is a 95% probability that the true parameter lies within that interval. This sounds reasonable, but it is wrong, and the reason it is wrong matters.

In classical (frequentist) statistics, the true parameter is not a random variable. It has one fixed value — we just do not know what it is. Probability, in this framework, describes the behaviour of random processes, not fixed but unknown quantities. The true mean difference in blood pressure between two drug treatments is some number; it does not hover probabilistically across a range waiting for us to narrow it down.

What actually has the probabilistic property is the **procedure** that generates the interval, not the interval itself. If you repeated your study an infinite number of times and computed a 95% confidence interval each time, 95% of those intervals would contain the true parameter. Any specific interval you compute either contains the parameter or it does not — there is no 95% chance about it. The confidence lives in the method, not the result.

## Why the distinction is not pedantic

You might think this is a philosopher's quibble with no practical import. It is not. The distinction changes how you reason about a specific result in front of you.

Consider a clinical trial reporting that a new drug reduces systolic blood pressure by 8 mmHg, with a 95% confidence interval of 2 to 14 mmHg. The misreading says: "We're 95% sure the true effect is between 2 and 14." The correct reading is: "This interval was produced by a procedure that, in the long run, captures the true value 95% of the time."

The difference becomes acute the moment you try to combine that result with prior information. If previous trials of similar drugs in similar populations have reliably found effects between 4 and 6 mmHg, the finding of 8 mmHg with a wide interval should update your beliefs cautiously, not cause you to announce a breakthrough. The frequentist confidence interval gives you no formal machinery for incorporating that prior knowledge. For that you need Bayesian credible intervals — which genuinely do express posterior probability that the parameter falls in a range, given the data and your prior. Conflating the two leads researchers to think they are already doing what Bayesian analysis would do, without having done it.

## The width of the interval and what it encodes

A common secondary error is treating a wide confidence interval as nearly as informative as a narrow one, provided both exclude zero. It is true that both are "statistically significant" in the conventional sense. But width carries real information about **precision** — how much your data constrain your estimate.

An odds ratio of 2.5 with a 95% CI of 1.1 to 5.7 is compatible with an effect that barely matters and an effect that is clinically transformative. These are not the same situation. The wide interval tells you that the study had insufficient power to discriminate between them. Declaring such a result "significant" and moving on is exactly the behaviour that the replication crisis exposed: researchers reported the direction of an effect with confidence while the data could not distinguish between small, medium, and large effects of that direction.

Width is determined primarily by sample size and the variance of the outcome. A narrower interval does not mean the study is correct; a wider one does not mean the study is useless. What it means is that the evidential force differs, and decisions downstream should reflect that difference.

## The boundary problem and cliff-edge thinking

The 95% threshold compounds the confusion. By convention, if the interval excludes zero (or one, for ratios), the result is called significant; if it includes zero, it is not. This creates a cliff at the boundary: an interval of −0.1 to 8.4 is "not significant" while one of 0.1 to 8.6 is, despite the difference being negligible.

This is not a problem with confidence intervals as such — it is a problem with treating the confidence interval as a binary significance filter rather than a continuous description of the data's information. The American Statistical Association said as much in its 2016 statement on p-values, and in a 2019 follow-up called for abandoning the language of "statistical significance" altogether in favour of reasoning about effect sizes, interval width, and practical importance.

The cliff-edge problem has real consequences. Studies with intervals just crossing zero are substantially less likely to be published (the **file-drawer problem**), which means the literature systematically over-represents results that just barely clear the threshold. If you read a meta-analysis of published studies, the pooled estimate will be biased upward because null-ish results are absent from the pool. Confidence intervals computed from that biased pool are themselves biased, whatever their width or stated coverage level.

## What the coverage guarantee actually requires

The 95% coverage guarantee holds only when the assumptions of the statistical model are met. Those assumptions include the sampling distribution being correctly specified, the data being drawn independently from the same population, and the sample size being large enough for the approximations involved to hold.

Violations of these assumptions are routine in practice. **Clustered data** — students within schools, patients within hospitals — that are analysed as if observations were independent produce confidence intervals that are too narrow, because the effective sample size is smaller than the nominal one. This means the actual coverage is below 95%, and the interval is more confident than the data warrant. **Selection bias** in who ends up in the sample can shift the interval away from the population parameter entirely, so the coverage guarantee becomes irrelevant: you are estimating the wrong quantity with great precision.

The model-dependence of confidence intervals is worth pausing on. When a pharmacological study reports a confidence interval for a hazard ratio, it is assuming a Cox proportional hazards model. That model assumes the ratio of risks between groups is constant across time. If it is not — if the drug has a strong early effect that fades — the hazard ratio and its interval describe a fiction. The number is real; what it represents is not.

## How to read them better

None of this means confidence intervals should be abandoned. They remain one of the most informative single summaries a study can report, far superior to a bare p-value. But reading them well requires a few habits.

First, look at the **effect size at the point estimate**, not just whether the interval crosses zero. An effect can be real and unimportant. Second, treat the interval as conveying a range of values the data are roughly compatible with, while remembering that values near the centre are more compatible than values near the edges — the compatibility is graded, not uniform across the interval. Third, ask whether the full width of the interval would change a decision. If an interval runs from a clinically negligible effect to a large one, the study has not told you what you need to know, regardless of its significance status. Fourth, consider whether the modelling assumptions that produced the interval are appropriate for the data structure at hand.

For a lay audience evaluating health or policy claims, the most useful question is simpler: what does the lower end of that interval imply, and what does the upper end imply? If both ends lead to the same practical conclusion, the interval is decision-relevant even without being narrow. If they lead to opposite conclusions, the study has flagged uncertainty that should prevent confident claims in either direction.

Confidence intervals were introduced to move science beyond point estimates toward an honest reckoning with uncertainty. They succeed at that goal when read correctly. The irony is that the most widespread misreading — treating them as probability statements about where the truth lies — actually makes them sound more certain than they are, undoing the very purpose they were designed to serve.
