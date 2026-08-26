# Appendix A.20: Valid sample size and filtering

**Q1**

*"Have you read the information and consent form and do you consent to take part in this study?"*

**Responses:** "I consent" | "I do not consent"

**Q2**

*"Are you 18 years of age or older?"*

**Responses:** "Yes" | "No"

**Attention check**

*"To help us ensure that our survey data is high quality, please select 'strongly agree' for this question."*

**Responses:** "Strongly disagree" | "Somewhat disagree" | "Neither agree nor disagree" | "Somewhat agree" | "Strongly agree"

**Encoding/transformation:** Each requirement was converted to a Boolean filter: completed survey, Q1 = "I consent", Q2 = "Yes", and attention check = "Strongly agree".

**Analysis/test:** Sequential filtering summary table reporting the number of respondents remaining after each inclusion criterion, plus a horizontal bar chart of the remaining sample size at each stage.
