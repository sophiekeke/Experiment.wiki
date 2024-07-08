### Marketing Attribution and Mix Modeling
- **LinkedIn Learning Course**:
  [Marketing Attribution and Mix Modeling](https://www.linkedin.com/learning/marketing-attribution-and-mix-modeling/bandit-testing-optimizing-for-results-over-accuracy?autoSkip=true&resume=false&u=95232193)

# Last-Click Attribution: The Default Model

## Introduction

- Last click attribution is the default model for digital marketing, but that doesn't make it perfect. It's a good enough solution that's easy to understand, which is why it's popular. However, it's important to know the flaws in the last click model.

## Examples

### Simple User Journey
- **Example**: If we take a simple example where a user clicks on an ad and then immediately purchases, that's simple. We know that that ad deserves 100% of the credit.

### Complex User Journey
- **Example**: If the user has a slightly more complex user journey, and more realistic user journey, where they click on an ad and then visit a blog, under the last click model, the blog would get 100% of the credit for the purchase because it was the last thing that happened or the last click before the purchase.

### Reversed Roles
- **Example**: In this third example, we could see the roles reversed. If the blog came first, and then we retargeted the user with an ad, then the ad would get 100% of the credit, even though it was potentially the blog that got them interested in purchasing in the first place.

## When to Use Last Click

- **Getting Started**: If you're just getting started with ads and you don't really have any strong opinions on attribution model, then last click actually is a pretty good default.
- **Paid Ads to New Customers**: If you're mostly relying on paid ads to new customers, last click tends to be the model that those paid ad platforms default to.
- **Short Purchase Cycle**: If your product has a short purchase cycle, then last click can be a valid choice for your business.

## When Not to Use Last Click

- **High Ad Spend**: When you're starting to spend more than 50k a month on ads. That's when your attribution needs start to get a little bit more complex and you tend to be advertising on more than one channel.
- **Established Brand with Organic Traffic**: If you have an established brand with lots of organic traffic, last click can also give too much credit to the ads.
- **Long Purchase Cycle**: If your product has a long purchase cycle, then your user journey is going to be a little bit more complex. The user's going to experience lots of different marketing channels before they finally purchase, so last click can be left a little bit wanting here.

## Conclusion

- **Popularity and Issues**: You can't ignore the popularity of last click attribution, but now you know how to explain the issues you can run into when using this model.

# Time Decay and Conversion Lags

## Introduction

- **[Male Instructor]** An ad clicked the same day of a purchase is potentially worth more than an ad clicked a month ago. Time-decay models account for that by giving less credit for touches that happened longer ago. Compared to last click, it shares the credit much more evenly.

## Example Scenario

- **User Journey**: Take this simple example. If the user is reading a blog post 30 days ago, and then signed up for the email, they got an email seven days ago and then clicked through to the email to the website, and then today they saw an ad and then finally decided to purchase. Under the last click model, the ad would get 100% of the credit for that purchase, even though the user had been through the email and the blog, and that potentially weighed in on their decision to purchase.
- **Time Decay Model**: With a time decay model, that credit would be shared much more evenly. So even though the ad drove the last purchase, it doesn't get 100% of the credit. It gets maybe 50% or 60%. And then that credit decays backwards, so the email gets less credit and the blog gets less credit again, because it was further back in time.

## How Time Decay Works

- **Half-Life Model**: The way you assign the credit based on the amount of time that has passed since the touch is using a half-life model or an exponential decay. The way this works is that you set the half-life, so if the half-life is six days, then every six days, the next touch will get half of the credit that the previous touch did six days ago.
- **Exponential Decay Curve**: If you draw that on a curve, it shows this exponential decay.

## When to Use Time Decay

- **Increasing Ad Spend**: If you're currently using last click and you're finding that as your ad spend increases, you need something a little bit more complex, then time decay is a good place to start.
- **Multiple Marketing Channels**: If using multiple marketing channels, time decay can also have a huge advantage over last click because it's sharing that credit more evenly across those multiple touches.
- **Long Purchase Cycle**: If your product has a longer purchase cycle, then time decay can be a great way to factor that in.

## When Not to Use Time Decay

- **Low Ad Spend**: If you're spending less than 50K a month in ads, it's probably not worth setting all this up. Your results are probably going to look very similar to last click.
- **Tracking Limitations**: If you can't easily track user behavior over time, for example, if the user browses across multiple websites like Amazon, and you can't track the user when they're over on Amazon, it's going to be really hard for you to tie those user journeys together. In this case, your time decay model will have huge gaps.
- **Short Purchase Cycle**: If your product has a purchase cycle that's quite short, then time decay probably wouldn't make much of a difference and it's not worth the additional maintenance and overhead to use this model.

## Conclusion

- **Complexity and Accuracy**: Time decay is slightly more complex than the default last click model. So you have to think carefully as to whether it makes sense to use this. But it can drive a huge increase in accuracy by giving credit to the right channels.


# Linear Attribution: Treating All Touches Equally

## Introduction

- **Sharing the Credit Equally**: That concept feels almost too simplistic, but it can be surprisingly useful. Unlike other models, with linear attribution, you're making no value judgment about how each touch contributed. Credit is always shared equally across all touches, so this model can serve niche channels that otherwise would be buried for lack of data.

## Example Scenario

### User Journey

- **Example**: If the user is reading through a blog post and then leaves the website, later is re-targeted with an ad, clicks on the ad, comes back to the website, doesn't purchase, but they do sign up for the email. Then, when they get an email a few days later, they click on that email, and then finally purchase. 
- **Last Click Model**: Under the last click model, which is default, the email would get 100% of the credit, even though they wouldn't be on the email list in the first place without the ad, and they wouldn't have considered clicking on the ad without the blog post. 
- **Linear Attribution**: Under linear attribution, that credit would be divided equally. So each one of these channels would get 33.3% of the credit.

## When to Use Linear Attribution

- **Smaller Channels**: When you have lots of smaller channels that individually don't get that much data, this can be a real boon.
- **Complex Purchase Cycle**: If your product has a complex purchase cycle with multiple touches, then it's also useful to use linear attribution.
- **Reducing Human Bias**: If you don't have a strong opinion on the relative value of each channel, it's actually a good thing to reduce human bias and just spread the credit equally using linear attribution.

## When Not to Use Linear Attribution

- **Dominant Channels**: When you have one to two channels that are dominant over others or give too much credit to the smaller channels when actually the main channels are the ones driving most of the success.
- **Limited Budget Optimization**: If you have a limited ability to optimize budgets between these multiple channels, then it's probably not worth using a linear model because you won't be able to make use of the recommendations.
- **Tracking Limitations**: If you can't easily track user behavior over time, say for example, if you use a third-party checkout system where you can't add your tracking code, then you can cause a lot of issues with your attribution model and there can be big gaps.

## Conclusion

- **Practical Usefulness**: Even though linear models might sound a little bit too simplistic, in practice, they can be quite useful. Now you understand how linear models work and what their benefits are, you can relate that back to your team and decide when or when not it might be useful to adopt a linear model.
