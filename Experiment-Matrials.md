Book Recommendation:
Trustworthy Online Controlled Experiments



https://alexdeng.github.io/causal/randomintro.html

https://exp-platform.com/rules-of-thumb/
355*skewness**2


https://medium.com/@deepti.agl16/guide-to-a-b-testing-summary-of-trustworthy-online-controlled-experiments-end-to-end-example-cb4c6402eaae
https://brandahuang.medium.com/book-notes-1-trustworthy-online-controlled-experiments-22bf60f9fbd4

** Other Topic
linkedin Marketing Attribution and Mix Modeling
https://www.linkedin.com/learning/marketing-attribution-and-mix-modeling/bandit-testing-optimizing-for-results-over-accuracy?autoSkip=true&resume=false&u=95232193

Bandit Test


# Bandit Testing: Optimizing for Results Over Accuracy

## Introduction
Bandit testing is an optimization method used to make faster decisions compared to traditional A/B testing. While A/B testing aims for accuracy by equally dividing traffic between variations, bandit testing allocates more traffic to better-performing variations earlier in the test. This approach offers speed but at the cost of potentially higher rates of false positives and false negatives.

## A/B Testing vs. Bandit Testing

### A/B Testing
- **Accuracy**: A/B testing is considered the most accurate way to determine which variation works best.
- **Time-Consuming**: It requires a lot of time as it splits traffic evenly, even to the losing variation.
- **Example**: If version A and version B are tested equally, and version B is the loser, it means a lot of users were exposed to the less effective variation.

### Bandit Testing
- **Speed**: Bandit testing decides quicker by giving more traffic to the early leading variation.
- **Efficiency**: In the same scenario, if version A takes an early lead, version B is shown to fewer users over time.
- **Trade-Off**: The increased speed comes with decreased accuracy, leading to more false positives and false negatives.

## False Positives and False Negatives

### False Positive
- Occurs when the test concludes that the control (e.g., version A) is the winner, but in reality, the variation (e.g., version B) would have performed better if given more time.

### False Negative
- Happens when the test concludes that the variation (e.g., version B) is better than the control, but actually, it is not.

## Practical Applications and Considerations

### Use Case: Marketing Channel Performance
- **Challenge**: Testing the performance of a new marketing channel with a long funnel can take a long time.
- **Observation**: Few conversions (e.g., purchases) but many signups and visits.
- **Strategy**: Optimize tests based on quicker metrics like signups or website visits, which allows faster conclusions.

### Cascading Significance
- **Process**:
  1. Start with early data (e.g., click-through rate).
  2. If statistical significance is met, increase spending on the experiment.
  3. Move to the next level of metrics (e.g., signups, then purchases).

## Advantages of Bandit Testing
- **Speed**: Faster decision-making allows running more iterations and experiments.
- **Performance**: Reduces the exposure to the worst-performing variations, leading to better average performance.
- **Automation**: Automatically adjusts the traffic allocation without manual intervention.

## Disadvantages of Bandit Testing
- **Accuracy**: Quicker decisions can result in more false positives and false negatives.
- **Scientific Validity**: Less scientific and strategic compared to traditional A/B testing.
- **Strategic Focus**: Faster testing might lead to less strategic thinking and focus.

## Conclusion
Bandit testing helps avoid wasting resources on poor-performing variations by making faster decisions. However, the trade-off between speed and accuracy is crucial. For strategically important tests, traditional A/B testing may be more suitable despite its slower pace. Understanding this trade-off is essential for building an effective testing strategy.

---

_Selecting transcript lines in this section will navigate to timestamp in the video._

