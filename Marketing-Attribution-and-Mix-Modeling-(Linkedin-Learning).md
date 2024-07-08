### Marketing Attribution and Mix Modeling
- **LinkedIn Learning Course**:
  [Marketing Attribution and Mix Modeling](https://www.linkedin.com/learning/marketing-attribution-and-mix-modeling/bandit-testing-optimizing-for-results-over-accuracy?autoSkip=true&resume=false&u=95232193)

# Last-Click Attribution: The Default Model

## Introduction

- Last click attribution is the default model for digital marketing, but that doesn't make it perfect. It's a good enough solution that's easy to understand, which is why it's popular. However, it's important to know the flaws in the last click model.

## Examples

### Simple User Journey
- **Example**: If we take a simple example where a user clicks on an ad and then immediately purchases, that's simple. We know that that ad deserves 100% of the credit.
![image](https://github.com/sophiekeke/Experiment/assets/44600574/9e41a2af-c799-43d2-9f18-a769e7b3d69d)


### Complex User Journey
- **Example**: If the user has a slightly more complex user journey, and more realistic user journey, where they click on an ad and then visit a blog, under the last click model, the blog would get 100% of the credit for the purchase because it was the last thing that happened or the last click before the purchase.

![image](https://github.com/sophiekeke/Experiment/assets/44600574/6d616b9a-7768-4c34-8162-5384bc60e9ff)

### Reversed Roles
- **Example**: In this third example, we could see the roles reversed. If the blog came first, and then we retargeted the user with an ad, then the ad would get 100% of the credit, even though it was potentially the blog that got them interested in purchasing in the first place.

![image](https://github.com/sophiekeke/Experiment/assets/44600574/5e4cdb4e-3f41-406d-822c-ce0b690d0757)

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
![image](https://github.com/sophiekeke/Experiment/assets/44600574/18d0cd49-f049-4f39-a635-51b30a757268)

![image](https://github.com/sophiekeke/Experiment/assets/44600574/61b09425-12f2-43f0-ac58-508003d4e1e6)
![image](https://github.com/sophiekeke/Experiment/assets/44600574/9d4d508c-0af6-4ec9-9f22-d5a8fbaf82a9)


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
![image](https://github.com/sophiekeke/Experiment/assets/44600574/d3a3d37c-0949-4593-bd08-381bd71802cd)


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

# First-Click Models: From Awareness to Acquisition

## Introduction

- **[Narrator]** First-click attribution can help give credit to the top-of-funnel channels that would otherwise be undervalued with a last-click model. A first-click model has the advantage of being as simple to understand and track as the last-click model, but it's also less likely to be gamed than last-click is.

## Example Scenario
![image](https://github.com/sophiekeke/Experiment/assets/44600574/b2c07d88-df38-4e7e-955c-0d0edb366dea)

### User Journey

- **Example**: If the user goes from reading a blog post to signing up to an email and then they get an email and click through, after a few days they get retargeted with an ad. The ad would get 100% of the credit for that last click, even though it probably didn't drive the actual purchase. The user was ready to purchase after clicking through to the email and potentially got distracted, saw the ad, and that's what reminded them. So maybe it deserves some credit but definitely not 100% of the credit and it's really the blog post that was driving that intent in the first place, that's where all the traffic came from. Otherwise, you'd have no one to send an email to and no one to retarget.
- **First-Click Model**: Under first-click, it's a simple model, it just switches. So, instead of 100% of the credit going to the ad, it goes all to the blog.

## When to Use First-Click Attribution

- **Troubling Last-Click Results**: If you're currently using last-click and seeing some troubling results, then moving to first-click can actually usually solve some of the problems that you see.
- **Top-of-Funnel Channels**: If using a lot of top-of-funnel marketing channels, for example, if you're advertising a lot on social media like Facebook ads, then using first-click can be a good way to give proper credit to those channels because otherwise, you tend to see a lot of the credit goes to bottom-of-funnel channels like Google ads where someone has already decided they're ready to search for the product.
- **Longer Purchase Cycle**: If your product has a longer purchase cycle, then first-click can give proper credit to the channel that first introduced that user to the business.

## When Not to Use First-Click Attribution

- **Activation Campaigns**: When you're running a lot of activation campaigns. Activation campaigns are for people who are already in your funnel, you know, but they haven't actually purchased yet. In this case, first-click attribution gives all the credit to the first touch and it's not going to give any credit to tell you how well you're doing in your activation campaigns.
- **Quick Optimization Feedback**: If you need a quick optimization feedback loop, so if you need to make decisions on a day-to-day basis, then first-click might not be the best way to do it because you're giving credit back to channels that had touches a long time ago.
- **Short Purchase Cycle**: If your product has a short purchase cycle, first-click versus last-click probably isn't going to make a big difference, there's probably only one or two clicks in the entire loop.

## Conclusion

- **Simplicity and Accuracy**: Even though last-click is the default attribution method, a lot of people claim credibly that first-click should be the default instead. It's just as simple and, in many cases, a lot more accurate.


# Position-Based Models and Assigning Credit

## Introduction

- **As soon as an advertiser gets more sophisticated about attribution, they tend to consider a position-based approach.** Last click, first click, and linear models can sometimes be a bit too simple. So by manually assigning weights based on position, it's possible to customize your model to your business's needs.

## Example Scenario
![image](https://github.com/sophiekeke/Experiment/assets/44600574/337abc8d-51cc-44f4-b07e-45089e5bb6ce)


### User Journey

- **Example**: If a customer read your blog a few weeks ago and signed up for the email list, then an email came through and they clicked on that and then came to the website, but decided not to buy straight away. Then they saw an ad a few days later, clicked on the ad, and purchased. 
- **Last Click Model**: Under last click, 100% of the credit would go to the ad. 
- **Position-Based Model**: Under position-based, you can choose how that credit gets assigned. For example, you can give more credit to the first and last touches and then spread the rest of the credit between the intermediate touches. In this case, you're giving most of the credit to the blog and ad, and then giving some credit to the email.

## When to Use a Position-Based Approach

- **Sophisticated Model Need**: If you're in need of a more sophisticated model, then position-based is usually what people move to.
- **Multiple Marketing Channels**: If using multiple marketing channels, or if you have a long customer journey, then position-based can also be quite useful.
- **High Ad Spend**: If you're spending more than 100K a month on ads, that's usually the point where you start to get into this more sophisticated model, and it's worth hiring someone in the data science or analytics team to start looking at this type of problem.

## When Not to Use Position-Based Attribution

- **Dominant Channels**: When you have one to two channels that are dominant over others, because they probably do deserve most of the credit. In this case, using position-based can assign credit to other channels that are less meaningful.
- **Lack of Analytical Resources**: If you don't have a strong opinion of relative value, haven't done the analysis, or don't have the team to do the analysis, then position-based can be a little bit too complex compared to what you would get from a first or last touch model.
- **Low Ad Spend**: If you're spending less than 100K per month on ads, usually all of your attribution models come out roughly the same. So it's not usually worth the additional overhead to migrate to a position-based model.

## Conclusion

- **Complexity and Flexibility**: Position-based models are more complex, but they do give you more flexibility in assigning credit. For the right advertiser, this can make a big difference to performance.


# Data-Driven Attribution and Machine Learning

## Introduction

- **Data-driven models are the most sophisticated, but also the most robust and accurate models available.** Most other attribution models require human intervention to calculate and update. Data-driven models work in the background automatically, and therefore can be less biased.

## Example Scenario
![image](https://github.com/sophiekeke/Experiment/assets/44600574/ad7b456b-e8af-4b97-b904-d791f8147471)


### User Journey

- **Example**: Take the example of a user who read some of your blog posts and then signed up for email lists, got an email and came through to the website, but they didn't want to purchase straight away. A few days later they saw an ad, clicked on the ad, and purchased. 
- **Last Click Model**: On the last click, 100% of the credit would go to the ad, even though the email and the blog also played a big role. 
- **Data-Driven Model**: With data-driven, the credit would be shared based on the uplift that each channel drives, which is determined algorithmically using machine learning. It might find that the ad deserved a decent amount of credit, but also the blog deserved a lot of credit too, and the email deserved a little bit of credit as well.

## When to Use Data-Driven Attribution

- **No Strong Opinion on Channel Value**: If you don't have a strong opinion on the relative value of channels, you can defer this decision to the algorithm.
- **Complex Marketing Channel Mix**: If you have a complex marketing channel mix, data-driven models can help figure out the worth of each channel at a scale that a human couldn't possibly calculate.
- **High Ad Spend**: If you're spending more than 100K a month on ads, then data-driven models start to make more sense to explore.

## When Not to Use Data-Driven Attribution

- **Dominant Channels**: When you have one to two channels that are dominant over others. Mistakes can occur where data-driven models give too much credit to smaller channels that couldn't possibly be driving as many sales as the model suggests.
- **Lack of Analyst Team**: If you don't have an analyst team to test and validate the model, it can be dangerous to use the data-driven model. In such cases, simpler models like first click or last click are recommended.
- **Low Ad Spend**: If you're spending less than 100K a month on ads, it probably doesn't make sense to adopt the additional overhead of using data-driven attribution when simpler models can suffice.

## Conclusion

- **Ultimate Attribution Model**: Data-driven is the ultimate attribution model. Although it takes some time to set up and maintain, once it's running, it will automatically steer you towards more ROI.


# Click Windows and View-Through Conversions

## Introduction

- **[Instructor]** Click-based models are well-trusted because they're less likely to give too much credit. After all, someone clicked on the ad. However, viewing an ad can also convince you to buy, even if you don't click. For example, we all watch TV ads and see billboards, and that shapes our behavior, even though there's no way to click.

## Attribution of View-Throughs

- **Value of Views**: How do we properly attribute value to view-throughs and what window do we count the value of views, and for that matter, clicks?
- **Click-Through Window**: A click-through window is a period in which a user clicks on an ad and then any sales or conversions that happen within that window, typically seven or 30 days after the click, will be credited to that ad.
- **View-Through Window**: A view-through window is the same, but this is only when the user sees an ad but doesn't click. Any sales or conversions that happen within a specified window of time after that view, usually one day, will be credited to that ad.

## Example Scenario
![image](https://github.com/sophiekeke/Experiment/assets/44600574/c6aa6bc2-6dfa-4a99-9503-c83da040d67a)
![image](https://github.com/sophiekeke/Experiment/assets/44600574/54d11eb7-a4d6-44ac-ae26-f650813a07df)


### User Journey

- **Example**: If the user clicked an ad eight days ago, then visited the blog yesterday and then viewed an ad today, then purchased. 
- **30-Day Click Window**: If you have a 30-day click window and no view-through window, then the ad would get 100% of the credit.
- **One-Day View-Through Window**: Even with a one-day view-through window, the ad would still get 100% of the credit because the second ad was only viewed and not clicked.

### Impact of Different Windows

- **Seven-Day Click and One-Day View Window**: If the first click was eight days ago, it wasn't within the click window. Therefore, no click in the seven-day window means 100% of the credit goes to the second ad that was viewed and not clicked.

## Platform Differences and Organic Impact

- **Platform Credit Allocation**: Most ad platforms don't give any credit to other channels, just to the ad platform itself. Visiting the blog, even though impactful, gets zero credit.
- **Analytics Discrepancies**: Different platforms measure things in different ways, causing numbers that don't add up in analytics.

### Organic Channels Ignored

- **Ad Platforms vs. Analytics**: Advertising platforms ignore the impact of organic channels, giving 100% of the credit to the ads. Website analytics (e.g., Google Analytics) doesn't know about ad views from platforms like Facebook or Google Ads, potentially undercounting the value of view-throughs.

## Recommendations

- **Avoid Generous View-Through Windows**: Especially for remarketing campaigns, as those people were probably likely to purchase anyway, and view-through might claim too much credit.
- **Choose Appropriate Click Windows**: Choose click windows that match your product life cycle based on how long it typically takes for a user to purchase.
- **Validate Assumptions**: Run a deprivation test to validate any assumptions on attribution by switching ads off and on again and comparing the difference.

## Conclusion

- **Understanding Measurement Differences**: Click-and-view windows make attribution more complicated but are key to understanding measurement differences across platforms.

