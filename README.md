# Analytics-in-Managerial-Economics

NUS MSc Business Analytics · DBA5101 Analytics in Managerial Economics

Three group projects that apply economic and statistical methods to real business decisions: **how to price**, **whether an intervention worked**, and **how to run an experiment that learns while it earns**.

| # | Project | Business question | Core methods |
|---|---|---|---|
| 1 | [Price Elasticity of Train Demand](#1-price-elasticity-of-train-demand) | How strongly does ticket demand respond to price? | Log–log OLS, fixed effects, instrumental variables (2SLS) |
| 2 | [Recycling Behaviour at NUS](#2-recycling-behaviour-at-nus) | Did reshaped bin openings or banners reduce recycling contamination? | Difference-in-differences, parallel-trends checks, robustness tests |
| 3 | [Multi-Armed Bandit Website Optimisation](#3-multi-armed-bandit-website-optimisation) | Which sign-up page version maximises sign-ups within a fixed budget? | Thompson sampling, discounted Thompson sampling, simulation |

---

## 1. Price Elasticity of Train Demand
📄 [`01-Price-Elasticity-Train-Demand/`](01-Price-Elasticity-Train-Demand/)

### Problem statement
A rail operator needs to know how sensitive passengers are to fares before it can make pricing decisions. Using 209,697 ticket-sales records from a single station, the team estimated how seats sold change with the average fare paid, after accounting for cabin mix, trip type, booking timing, and differences between trains and between departure dates.

### Learning goals
- Translate a pricing question into a **log–log demand model**, where the price coefficient reads directly as elasticity
- Build a clean analysis dataset: aggregate tickets into 4,244 train × departure-date markets and apply a consistent 90-day booking window
- Use **controls and fixed effects** (train, month, weekday) to remove confounding
- Choose a specification on evidence, using AIC and adjusted R²
- Assess **price endogeneity** and test candidate **instrumental variables** with first-stage F, Hausman and Sargan tests

### Key findings
- A naive price-only model suggests strong sensitivity (elasticity −1.23). Once confounders are controlled for, the preferred model gives an **inelastic −0.35**: a 1% higher fare is associated with about 0.35% fewer seats sold.
- No credible instrument was found, so the estimate is reported as a **conditional association, not a causal effect**, and should not be used on its own to set fares.

---

## 2. Recycling Behaviour at NUS
📄 [`02-Recycling-Behaviour-DiD/`](02-Recycling-Behaviour-DiD/)

### Problem statement
Contaminated recycling bins raise sorting costs and can send whole loads to general waste. In 2020, NUS tested two low-cost fixes at University Town (UTOWN): **reshaped bin openings** matched to each material, followed by **banners** showing common mistakes. Bins in the engineering area (ENGINE) were left unchanged as a comparison. The question was whether either fix reduced contamination in paper, plastic and can bins.

### Learning goals
- Evaluate a real-world intervention with **difference-in-differences (DiD)**, which compares the change in the treated area with the change in an untreated area over the same days
- Examine the **parallel-trends assumption** by checking whether the two areas were already diverging before any change
- Run **robustness checks** (unusual days removed, weekdays only, later baseline) to see whether conclusions hold
- Turn statistical results into a practical recommendation, stating clearly how far the evidence goes

### Key findings
- Reshaped openings worked on **can bins**: contamination fell from 35% to 18%, about **15 percentage points more than the comparison area (p = 0.007)**, and about 10 points with a later baseline.
- There was **no clear effect on plastic or paper**, and the banners did not clearly help any material.
- **Recommendation:** keep the reshaped openings on can bins and test them at more sites, drop the banners, and run a longer trial on plastic, the most contaminated bin type.

---

## 3. Multi-Armed Bandit Website Optimisation
📄 [`03-Multi-Armed-Bandit-Website/`](03-Multi-Armed-Bandit-Website/)

### Problem statement
An online campaign can show each visitor one of **24 versions of its sign-up page** (four buttons × six media options), modelled on the 2008 Obama campaign experiment. With a budget of 1,000,000 pulls (100 million visitors) and no prior knowledge of which version converts best, the goal was to **maximise total sign-ups** while learning which page is best.

### Learning goals
- Manage the **exploration–exploitation trade-off** and measure performance by **regret** (sign-ups lost against always showing the best version)
- **Compare methods in simulation** before spending the live budget: explore-first, ε-greedy, UCB variants, successive elimination and Thompson sampling, across eight scenarios, with settings tuned on separate seeds
- Run a **live adaptive experiment**: an equal pilot, then Thompson sampling, then **discounted Thompson sampling** as insurance against changes in visitor behaviour
- Quantify confidence in the final recommendation with **Bayesian credible intervals**

### Key findings
- The live run collected **24,414,635 sign-ups** and gave up only an estimated **0.16%** against always showing the best version.
- **Version 23** converted at **24.45%**, about 59% better than the average version in the pilot. It ranked first in all 200,000 posterior draws.
- **Recommendation:** make version 23 the default page while sending a small share of traffic to the runners-up, then run a follow-up test to find which design feature drives the gain.

---

## Skills demonstrated
Econometrics (OLS, fixed effects, IV/2SLS) · Causal inference (difference-in-differences) · Experimentation and A/B testing (multi-armed bandits, Bayesian inference) · Simulation · Model selection · Communicating uncertainty to decision-makers

## Team (Group 24)
Aman Raj Mohta · Ananya Vikas Gupta · Timothy Low · Yang Yi · Samuel Chan
