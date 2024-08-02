![image](https://github.com/user-attachments/assets/ad4e48c3-08be-4d1e-9ead-af8aa3ec027e)

![image](https://github.com/user-attachments/assets/abeb873c-0a12-489d-83a2-8deb505cc2b4)

![image](https://github.com/user-attachments/assets/23361595-3263-4dd5-befa-8b8b9cb47cc7)

![image](https://github.com/user-attachments/assets/501a6d49-ba4d-4574-9931-81ecb31d71de)




![image](https://github.com/user-attachments/assets/16ca1fcd-3fd8-461d-96a1-5655c65fbd23)


![image](https://github.com/user-attachments/assets/07fe56d3-c103-4e30-972c-79baf4c7ecd0)




![image](https://github.com/user-attachments/assets/6846b1d5-968c-4025-a92d-3fff14a6a6ac)

![image](https://github.com/user-attachments/assets/4bc174cf-fa0b-4ac2-8da3-6d2dfa29ac12)

MDE: Minimal detect effect

![image](https://github.com/user-attachments/assets/2d2d4043-bb88-4def-a759-ab60bf308d54)

![image](https://github.com/user-attachments/assets/5f0fc30d-ae8d-453c-ab12-983f72594dbf)


![image](https://github.com/user-attachments/assets/03114a7b-ee26-4a4a-a6c2-1c35df71071a)


# [1] Defining the Success Metric

## A. Click-Through-Rate (CTR)

A novice AB experimenter will most likely suggest CTR as the success metric for the experiment as the effectiveness of the "Buy Now" button can be measured by the number of clicks per item page visits. For instance, a novice experimenter would assume that there is one-page visit per user as seen in the "Clicks" table below. Given that two users, A + B, clicked out of three users, the experimenter would measure the CTR as \( \frac{2}{3} \approx 0.667 \).

| User | Clicked |
|------|---------|
| A    | 1       |
| B    | 0       |
| C    | 1       |

However, this metric is problematic as a single user can visit multiple item pages over the course of multiple sessions, which means that multiple observations are produced per user as seen in the "Event Log" table below. And, in most statistical tests, including Z-Tests, T-Tests, and non-parametric tests, the underlying assumption of the test is that the observations are independent. Therefore, CTR is not an appropriate metric.

So how does one account for the multiple events per user? **The answer is to normalize multiple events using an aggregate function + a constraint.**
**you also have to think about the constraint because when a user participates in an experiment, how long are you observing this user for? Is it time-based? Do you want to observe how the user behaves over the next 24 hours after enrolling in the experiment, or do you want to observe within perhaps the first user session?**

So I go on amazon.com, I interact, and I accept amazon.com as the thing that matters to the experiment. Those are often the two elements that need consideration.


| User | Session | Item | Clicked |
|------|---------|------|---------|
| A    | 1       | A    | 1       |
| A    | 1       | B    | 0       |
| A    | 1       | C    | 1       |
| A    | 2       | D    | 1       |
| B    | 1       | A    | 1       |
| B    | 1       | B    | 0       |
| B    | 1       | C    | 0       |
| C    | 1       | B    | 1       |
| C    | 2       | C    | 1       |

Instead of using CTR, count the number of clicks per user with a constraint on how long you observe the behavior for the experiment.

For instance, sum the number of clicks within the first session per user. Summing the clicks accounts for multiple item page visits. Constraining within the first session ensures that you account for the items promptly. When you average the number of clicks across users per group, ultimately the success metric of the experiment becomes: **Avg(# of clicks within the first session per user)**

**Note: Due to the user already seeing the green button in the 1st session, it's hard to say the 2nd session and forward have no impact on it. Therefore, those two observations are not independent, so you violate the statistical properties of what you need for a hypothesis test.**



https://medium.com/datainterview/crack-the-data-scientist-case-interview-by-an-ex-google-data-scientist-f44da750cffe
