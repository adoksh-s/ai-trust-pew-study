# Adoption isn't trust: what goes with Americans' trust in AI

An independent study on Pew Research Center's public national survey of 5,410 US adults.

**Question:** Do people who use AI chatbots worry less about AI in daily life, and are they more willing to trust AI to make important decisions for them?

📄 [Full write-up on my portfolio](https://adokshsuryawanshi.com/pew) · [One-page summary (PDF)](docs/Adoption_isnt_trust_onepager.pdf) · [Research report (PDF)](docs/Adoption_isnt_trust_research_report.pdf)

## What I found

1. **Chatbot users worry less and trust AI more, even among similar people.** Holding age, education, income, gender and party equal: 39% of users vs 57% of non-users are more concerned than excited about AI; 19% vs 11% would trust AI with important decisions (p < 0.001).
2. **The experience matters more than use itself.** Users who found chatbots very helpful: 15% worried, 37% would trust AI. Users who found them unhelpful: 61% and 9%, about the same as people who never used AI (59% and 9%).
3. **More use alone hasn't lowered worry.** If only usage had grown to Pew's 2026 level (49%), the 2024 pattern predicts about 47% worried. Pew reports 52%.

![Worry and trust by chatbot experience](charts/chart4_experience.png)

## Data

- Pew Research Center, **American Trends Panel Wave 152**, fielded Aug 12-18, 2024. Random, address-based national panel; online and phone; English and Spanish; 91% response rate; margin of error ±1.6 points.
- **The data is not included in this repo** (Pew's terms of use). Download it free from [Pew's dataset page](https://www.pewresearch.org/dataset/american-trends-panel-wave-152/), unzip it next to the notebook so the file sits at `W152_Aug24/ATP W152.csv`, and run the notebook top to bottom.

## Method

1. **SQL (DuckDB):** select 10 of 106 variables, recode answers, set refusals to missing.
2. **Validation:** weighted toplines matched Pew's published figures (50.9% vs 51% more concerned; 33.5% vs 33% chatbot users).
3. **Comparison:** weighted percentages, users vs non-users.
4. **Regression:** weighted logistic regression with controls (HC1 robust errors), translated into percentage points by predicting each person's outcome as a user and as a non-user (n = 4,795).
5. **Experience:** the same approach among users, by how helpful they found chatbots (n = 1,828).
6. **What-if:** 2024 worry rates by group, reweighted to 2026 usage, compared with Pew's 2026 figure.

## Files

| File | What it is |
|---|---|
| `ai_trust_pew_study.ipynb` | The full analysis, SQL to charts |
| `charts/` | The four charts |
| `docs/` | One-page summary and full research report |

## Limits

- One survey at one point in time: these are associations, not causes.
- August 2024 data; the 2026 comparison is an estimate (Pew changed its chatbot question wording in 2026).
- Use and helpfulness are self-reported; helpfulness was asked of chatbot users only.
- About 600 people without income or party answers drop out of the regressions.

## Source

Pew Research Center, American Trends Panel Wave 152 (Aug 2024). Pew Research Center bears no responsibility for the analyses or interpretations of the data presented here.

---
Adoksh Suryawanshi · [adokshsuryawanshi.com](https://adokshsuryawanshi.com)
