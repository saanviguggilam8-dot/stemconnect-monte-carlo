# stemconnect-monte-carlo
# STEMConnect Monte Carlo Simulation

## Question
Which strategy is best for turning website visitors into registered STEMConnect users?

## Method
I used a binomial model in Python (NumPy) and ran 10,000 simulations for each strategy, with 100 visitors each. I also tested different conversion rates (sensitivity analysis).

## Assumptions

| Strategy | Conversion rate | Cost |
|---|---|---|
| Social media | 4% | ₹20,000 |
| Institutional partnerships | 10% | ₹10,000 |
| Online STEM events | 15% | ₹15,000 |

## Results

| Measure | Social media | Partnerships | Online events |
|---|---|---|---|
| Average users | 4 | 10 | 15 |
| 5th to 95th percentile | 1 to 7 | 5 to 15 | 9 to 21 |
| Chance of 10 or more users | about 1% | about 55% | about 94% |
| Cost per expected user | ₹5,000 | ₹1,000 | ₹1,000 |

## Conclusion
Online STEM events are the best choice for gaining the most users, provided they convert at around 15%. Partnerships are the better low-budget option. At a 12% conversion rate, events would cost ₹1,250 per user, more than partnerships.

## Limitations
The conversion rates and costs are assumptions, not real data, and each strategy is assumed to bring exactly 100 visitors. The next step is to test them with a small real campaign.
