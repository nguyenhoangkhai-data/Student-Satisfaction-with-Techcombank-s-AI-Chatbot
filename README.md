# Student Satisfaction with Techcombank's AI Chatbot

> A survey of 238 Vietnamese university students on their satisfaction with Techcombank's AI chatbot, based on Uses and Gratifications (U&G) theory and analyzed with EFA and multiple regression.

---

## Table of Contents
1. [Summary](#-summary)
2. [Research Question & Hypotheses](#-research-question--hypotheses)
3. [Data & Sample](#-data--sample)
4. [Methodology](#-methodology)
5. [Key Results](#-key-results)
6. [Recommendations](#-recommendations)
7. [Limitations](#-limitations)
8. [Tools](#-tools)
9. [Team](#-team)
10. [References](#-references)

---

## 📌 Summary

Banks increasingly use AI chatbots for customer support, but evidence on user satisfaction in Vietnam is still limited. This is especially true for students, who expect fast, convenient and clear service.

This study surveyed **238 students** who had used Techcombank's AI chatbot and tested how four factors relate to their satisfaction.

**Main findings**

| Factor | β | p-value | Result |
|---|:---:|:---:|---|
| ⚡ **Media appeal** (speed, convenience, time saved) | **0.527** | < 0.001 | Strongest positive association |
| 📖 **Information** | **0.271** | < 0.001 | Positive association |
| 🔒 **Privacy risk** | **−0.217** | < 0.001 | Negative association |
| 💬 **Social presence** | 0.095 | 0.0501 | Not significant at the 5% level |

The model explains **49.6%** of the variation in satisfaction.

---

## 🎯 Research Question & Hypotheses

**Research question:** Which U&G factors affect students' satisfaction with Techcombank's AI chatbot, and how strongly?

| Code | Factor | Description | Hypothesis |
|---|---|---|---|
| INFO | Information | The chatbot gives useful, clear, relevant information | H1: (+) |
| MEDIA | Media appeal | The chatbot is fast, convenient and saves time compared with other channels | H2: (+) |
| SOCIAL | Social presence | Talking to the chatbot feels natural and responsive | H3: (+) |
| PRIVACY | Privacy risk | Worry about sharing personal data with the chatbot | H4: (−) |
| SAT | Satisfaction | Dependent variable | — |

**Research model**

<p align="center">
  <img src="Figures/research_model.png" alt="Figure 1. Proposed research model" width="700"><br>
  <em>Figure 1. Proposed research model (from the paper, in Vietnamese)</em>
</p>

$$SAT = \beta_0 + \beta_1 INFO + \beta_2 MEDIA + \beta_3 SOCIAL + \beta_4 PRIVACY + \varepsilon$$

---

## 📋 Data & Sample

| Item | Detail |
|---|---|
| Population | University students who have used Techcombank's AI chatbot |
| Collection | Online questionnaire (Google Forms), shared via email, Facebook class groups, Messenger and friends |
| Sampling | Convenience + snowball sampling |
| Responses | 260 collected → **238 valid (91.5%)** |
| Cleaning | Removed 20 "straight-line" responses (same answer for all 18 items) and 2 responses missing > 20% of items |
| Questionnaire | 18 items, 5-point Likert scale (1 = strongly disagree, 5 = strongly agree), adapted from Cheng & Jiang (2020) |
| Items per scale | INFO 3 · MEDIA 3 · SOCIAL 4 · PRIVACY 3 · SAT 5 |
| Sample adequacy | 13.2 respondents per item; above Green's (1991) thresholds (n ≥ 82 for the model, n ≥ 108 for each coefficient) |

**Sample profile (n = 238)**

| Group | Share |
|---|---|
| Female / Male / Other | 59.2% / 39.1% / 1.7% |
| Year 1 / 2 / 3 / 4+ | 20.6% / 27.7% / 29.4% / 22.3% |
| Top usage purpose | Looking up fees, interest rates, products (35.3%) |
| Usage frequency | Most students use it only occasionally; 13.9% use it weekly |

> 🔒 **Data privacy:** Participants agreed to the use of their responses for study and research only, so the raw survey data is not published here. Only aggregated results are shown.

---

## 🔬 Methodology

The analysis was carried out in the following order:

> Data cleaning → Descriptive statistics → Reliability test (Cronbach's α) → EFA → Pearson correlation → Multiple linear regression (OLS)

| Step | Purpose | Threshold used |
|---|---|---|
| Cronbach's α | Check that items in the same scale measure the same thing | α ≥ 0.70, corrected item-total correlation ≥ 0.30 |
| EFA (minimum residual, Promax rotation, parallel analysis) | Check that the 18 items group into the 5 expected factors | KMO > 0.6, Bartlett p < 0.05, loading ≥ 0.50, low cross-loadings |
| Pearson correlation | Examine pairwise relationships between variables | p < 0.05 |
| OLS regression | Test H1–H4 while controlling for the other factors | p < 0.05, VIF < 2 for multicollinearity |

Scale scores were computed as the mean of each scale's items before correlation and regression.

---

## 📊 Key Results

### 1. Reliability

| Scale | Items | Cronbach's α | Mean | SD |
|---|---|---|---|---|
| INFO | 3 | 0.791 | 3.66 | 0.97 |
| MEDIA | 3 | 0.791 | 3.71 | 0.93 |
| SOCIAL | 4 | 0.811 | 3.29 | 0.89 |
| PRIVACY | 3 | 0.805 | 3.17 | 0.98 |
| SAT | 5 | 0.912 | 3.64 | 0.95 |

### 2. EFA

| Indicator | Result |
|---|---|
| KMO | 0.863 |
| Bartlett's test | χ² = 2015.17, df = 153, p < 0.001 |
| Factors extracted | 5 |
| Total variance explained | 59.62% |
| Factor loadings | 0.631 – 0.926 (all items loaded on their expected factor, none removed) |

### 3. Regression

**Model fit:** R² = 0.496 · Adjusted R² = 0.488 · F(4, 233) = 57.376 · p < 0.001

| Variable | B | β (standardized) | t | p-value | VIF | Hypothesis |
|---|---|---|---|---|---|---|
| (Constant) | 0.996 | — | 3.719 | < 0.001 | — | |
| MEDIA | 0.538 | **0.527** | 10.418 | < 0.001 | 1.185 | H2 ✅ Supported |
| INFO | 0.268 | **0.271** | 5.464 | < 0.001 | 1.135 | H1 ✅ Supported |
| PRIVACY | −0.211 | **−0.217** | −4.584 | < 0.001 | 1.034 | H4 ✅ Supported |
| SOCIAL | 0.102 | 0.095 | 1.969 | 0.0501 | 1.088 | H3 ❌ Not supported |

**Regression equation**

```
SAT = 0.996 + 0.268·INFO + 0.538·MEDIA + 0.102·SOCIAL − 0.211·PRIVACY
```

> With the other factors held constant, a one standard deviation increase in media appeal is associated with an increase of about 0.53 standard deviations in satisfaction. Its standardized coefficient is nearly twice that of information.

---

## 💡 Recommendations

Listed in order of priority:

1. ⚡ **Media appeal.** Simplify conversation flows, cut the number of steps, add shortcuts for common requests, keep conversation context, and hand off to a human agent when the chatbot cannot solve the problem.
2. 📖 **Information.** Keep one official, frequently updated knowledge base for products, fees and interest rates. Give short, clear answers and show the last-updated date and source when useful.
3. 🔒 **Privacy risk.** Ask only for necessary information and explain why. Warn users never to share passwords, PINs or OTPs in the chat, and redirect account-related requests to the bank's official authenticated channel.
4. 💬 **Social presence.** Although this factor was not significant, the chatbot should still communicate politely, confirm what the user needs and show the progress of the request.

> These recommendations are based on statistical associations in the sample, not proof of cause and effect.

---

## 🚧 Limitations

- **Sampling:** The study used a convenience sample of students using one bank's chatbot, so the results may not generalize to all customers.
- **Data:** The data were self-reported and collected at a single point in time, so causal relationships cannot be established.
- **Error variance:** Heteroscedasticity was detected in the residuals, so the OLS t-values, p-values and F-statistic should be interpreted with caution, especially for SOCIAL (p = 0.0501).
- **Scope:** Only four factors were tested. Future research could add ease of use, accuracy, trust, response speed and problem-solving ability, plus qualitative interviews.

---

## 🧰 Tools

| Tool | Used for |
|---|---|
| Google Forms | Survey design and data collection |
| Microsoft Excel | Data cleaning (removing invalid responses) |
| IBM SPSS | Descriptive statistics, Cronbach's α, EFA, Pearson correlation, OLS regression |
| Microsoft Word | Writing the paper |

---

## 👥 Team

**Supervisor:** Dr. Tran Thi Phi Phung

**Authors:**

- Nguyen Hoang Khai
- Nguyen Ba Khanh
- Tran Duc Tung
- Nguyen Duc Thanh

---

## 📚 References

- Cheng, Y., & Jiang, H. (2020). How do AI-driven chatbots impact user experience? Examining gratifications, perceived privacy risk, satisfaction, loyalty, and continued use. *Journal of Broadcasting & Electronic Media, 64*(4), 592–614. https://doi.org/10.1080/08838151.2020.1834296
- Green, S. B. (1991). How many subjects does it take to do a regression analysis? *Multivariate Behavioral Research, 26*(3), 499–510. https://doi.org/10.1207/s15327906mbr2603_7
- Hair, J. F., Black, W. C., Babin, B. J., & Anderson, R. E. (2019). *Multivariate data analysis* (8th ed.). Cengage.
- Nguyen, T. H., Trivedi, R. H., Fukukawa, K., & Adomako, S. (2025). Investigating drivers of customer experience with virtual conversational agents. *Information Systems Frontiers, 27*(5), 1871–1897. https://doi.org/10.1007/s10796-024-10572-0
- Xie, C., Wang, Y., & Cheng, Y. (2024). Does artificial intelligence satisfy you? A meta-analysis of user gratification and user satisfaction with AI-powered chatbots. *International Journal of Human-Computer Interaction, 40*(3), 613–623. https://doi.org/10.1080/10447318.2022.2121458
