# Book Recommendation: Trustworthy Online Controlled Experiments
https://alexdeng.github.io/causal/randomintro.html

## Overview
"Trustworthy Online Controlled Experiments" is a comprehensive guide that provides an in-depth look at the principles and practices of designing, conducting, and analyzing A/B tests and other controlled experiments in an online environment.

## Useful Links

- **Introduction to Randomized Controlled Experiments**:
  [Introduction to Randomized Controlled Experiments](https://alexdeng.github.io/causal/randomintro.html)

- **Rules of Thumb**:
  [Rules of Thumb](https://exp-platform.com/rules-of-thumb/) (Note: 355 * skewness^2 is a useful heuristic mentioned here)

- **Guide to A/B Testing - Summary of Trustworthy Online Controlled Experiments**:
  [Guide to A/B Testing](https://medium.com/@deepti.agl16/guide-to-a-b-testing-summary-of-trustworthy-online-controlled-experiments-end-to-end-example-cb4c6402eaae)

- **Book Notes on Trustworthy Online Controlled Experiments**:
  [Book Notes](https://brandahuang.medium.com/book-notes-1-trustworthy-online-controlled-experiments-22bf60f9fbd4)

## Other Topics

### Marketing Attribution and Mix Modeling
- **LinkedIn Learning Course**:
  [Marketing Attribution and Mix Modeling](https://www.linkedin.com/learning/marketing-attribution-and-mix-modeling/bandit-testing-optimizing-for-results-over-accuracy?autoSkip=true&resume=false&u=95232193)

### Bandit Testing
- **Optimization for Results Over Accuracy**: Bandit testing is an alternative to traditional A/B testing that allocates more traffic to better-performing variations earlier, thus speeding up decision-making at the cost of accuracy.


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
![image](https://github.com/sophiekeke/Experiment/assets/44600574/353978aa-2e1d-4677-a21f-a493aff05751)


## Disadvantages of Bandit Testing
- **Accuracy**: Quicker decisions can result in more false positives and false negatives.
- **Scientific Validity**: Less scientific and strategic compared to traditional A/B testing.
- **Strategic Focus**: Faster testing might lead to less strategic thinking and focus.
![image](https://github.com/sophiekeke/Experiment/assets/44600574/5ffdb7e7-c454-4ac6-abb5-b5cf0cfff06e)


## Conclusion
Bandit testing helps avoid wasting resources on poor-performing variations by making faster decisions. However, the trade-off between speed and accuracy is crucial. For strategically important tests, traditional A/B testing may be more suitable despite its slower pace. Understanding this trade-off is essential for building an effective testing strategy.

---

![image](https://github.com/sophiekeke/Experiment/assets/44600574/fe329ba6-f0ae-4cb8-9126-f5d8a1932da1)
![image](https://github.com/sophiekeke/Experiment/assets/44600574/42591bba-22be-41d1-9674-97d7f07c25ab)
![image](https://github.com/sophiekeke/Experiment/assets/44600574/0c82962b-8b1c-4bfc-950d-b9c7d291add2)



- **A/B test to the most accurate way to tell what's working, but they can take a lot of time. While they're running, you're giving at least 50% of your traffic to the worst performing variation. For example, in this A/B test version A and version B have been sharing equally, even though version B was the eventual loser. So we've shown the worst variation to a lot of our user base and potentially hurt the conversion rate. 
- **A bandit test fixes that. It decides a little bit quicker than an A/B test because it gives more traffic to any variation that has an early lead. In this case version B was shown to a lot less users over the lifetime of the experiment because version A took that early lead. Now it's great to have that extra speed in decision-making, but it does come at the cost of accuracy. You're likely to have a lot more false positives and false negatives. 
- **A false positive would be if we declared that the control was the winner, version A but actually version B did perform better in reality, we just couldn't tell from our experiment 'cause we concluded too soon. It didn't have a chance to shine. This is a common problem that people run into on Facebook advertising, which does use bandit testing for the creative. A false negative is just the opposite of a false positive. So if we conclude that the new version, the version B is better than the control, but actually it's not better that would be a false negative. Bandit testing is an important concept and you can use it to make faster decisions. 
- **For example, if you're trying to test whether a new marketing channel is performing well based on ROI, that can take a long time to conclude if you have a long marketing funnel. In this case, we're spending $10,000 on ads and we're only getting 150 conversions. Now we know that statistical significance is a function of how many observations you have. And 150 observations isn't that many, but we do have a lot of signups we have a thousand signups, so eight to 10 times more signups than we do purchases. ******So if we're running an A/B test and we optimized to signup, we're going to be able to conclude that A/B tests a lot quicker.** Same thing with visits to the website, we have 11,800 visits to the website compared to a thousand signups. So if we're running an A/B test that concluded based on click-through rate or OCBC, then that A/B test would conclude roughly 10 times faster. That said, if you conclude the test based on visits to the website, we know that not all of those visits will be treated equal.****
- **Not all of them will actually go through to purchase. So it can be a trade-off that it's tough to make. The way that I think about this is in terms of cascading significance. If we start running an experiment and we see that the early data on CBC click-through rate is good compared to a benchmark. If we're concluding statistical significance that this version is better based on click-through rate, then it's okay to proceed to the next level. We increase the amount that we're spending on that experiment, and then we conclude based on signups and then when it checks out on signups, we increase the investment again, keep the experiment running longer until we get through to statistical significance for people purchasing the product. Now, if you remember the advantage of bandit testing is speed, the experiments had decided more quickly. That also means we can run more iterations so we can experiment with more things, and that can really move the needle. We're also not sharing the worst performing variations for as long, so we should get better performance on average. Bandit testing also works automatically without manual intervention. So I don't have to go review my experiment and, you know, potentially I might forget about that and leave worst performing variation on for too long. Bandit testing would have automatically dialed down that variation for me. The disadvantages of bandit testing, where the experiment is decided too quickly, we have a false positive or false negative. We also don't know what the real best version was, it's less scientific. So if there is something that you're A/B testing that you strategically find very important to know, then it's important to use traditional A/B testing, instead of bandit testing. The increased speed of bandit testing can also lead to less thinking about what to test or a lack of focus. Sometimes the limitations of A/B testing force you to be more strategic, and that strategy is actually what leads you to the best performing variations. Bandit testing can help you avoid wasting money on poor performing test variations. But as we've seen, the increased performance comes at the expense of missing potential winners. Understanding that trade-off is the key to building an effective testing strategy.


# Geo and Lift Testing to Prove Incrementality

- A/B tests are ideal for proving what's driving performance. However, in some channels, it's not easy and may even be impossible to run a true A/B test. Geo tests and lift studies are often used to work around these limitations to measure what would have happened without your change and calculate the true incremental uplift.

## Geo Testing

A geo test is the same as an A/B test, except you're randomly assigning geographies instead of assigning users. So for example, if you split the United States into two different groups, you have 25 states in each, and these are randomly assigned, then you can go ahead and make your change in test group B and see how it compares to the control test group A.

![image](https://github.com/sophiekeke/Experiment/assets/44600574/b8e89bb6-ab5f-4cdf-a2b3-0afd6e9fa1f4)
### When to Use Geo Testing

- It's good to use geo testing when it's difficult to A/B test.
  - Examples: SEO, TV ads, or new product launches.
  - You might want to split by geo region or by country if there's a further limitation on regions.
- It's only useful to use geo testing when the result is strategically very important because there is a lot of setup, time, and maintenance when you're running an experiment like this.
- If you suspect conversions aren't incremental (if they would have happened anyway) and you need to prove that, then geo testing can be a great tool.

## Example Scenario

Say for example, you're running ads on the last-click attribution model. If you have people who visit the blog and then sign up for the email list, and then they clicked through from the email and then they get re-targeted by an ad before they purchase, potentially that ad didn't have a lot to do with the eventual purchase. If that person was going to purchase anyway and then the ad just re-targeted them at the right time, it could claim 100% of the credit.

## Lift Testing

Lift testing is about splitting the people who would have potentially seen the ad into a baseline and an incremental group. Different channels like Facebook and Google have their own lift testing tools, but you could also run your own.

### How Lift Testing Works

- Split your group into 50% buckets.
- For the control bucket, show an unrelated ad (all targeting and budgeting the same, but the ad is for a charity or businesses not related to yours).
- In the incremental group, show your normal ad.
- Any difference between increments and the baseline is actually a lift, an incremental increase in purchases.
  - The conversions that came through your baseline would have happened anyway, as you showed a completely unrelated ad.

### When to Use Lift Testing

- It's important to use it when you can track which users were in each test group.
- If you have tracking issues or if the channel doesn't let you split at a user level, then you potentially need to use geo testing instead.
- If you're spending more than 100K per month in the channel, then lift testing starts to become really appealing, and it becomes very important to run a lift test to make sure that channel is incremental.
- If you suspect reporting is overinflated, as in the instance of the retargeting example mentioned earlier, then it's also very important to use a lift test.

## Conclusion

We can't always be as scientific as we like due to the nature of how some marketing channels work, but with geo and lift tests, we can make decisions much more confidently.



