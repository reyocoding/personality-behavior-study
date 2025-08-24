# Behavioral Comparison of Extroverts and Introverts: A Data-Driven Study

## Table of Contents

1. [Project Background](#project-background)
2. [Data Structure](#data-structure)
3. [Executive Summary](#executive-summary)
4. [Insights Deep-Dive](#insights-deep-dive)
5. [Hypothesis Validation](#hypothesis-validation)
6. [Recommendations](#recommendations)

## Project Background

This study was conducted for a product team developing a social wellness and networking app aimed at improving users' digital and real-life social experiences.

The study explores personality-driven behavioral differences using survey data from 2,900 individuals. We compared extroverts and introverts across metrics including time spent alone, post frequency, social activities, and emotional responses to socializing. The goal is to extract insights and provide strategic recommendations for the product and marketing teams, guided by the following key questions:

1. Do introverts spend more time alone than extroverts?
2. Is stage fear related to personality type?
3. Do people who post more on social media attend more social events?
4. Is there a correlation between the size of one's friend circle and the number of social events attended for extroverts?

## Data Structure

The dataset contains 8 columns:

- **Personality:** Target variable (Extrovert/Introvert)
- **Time_spent_alone:** Hours spent alone daily (0–11)
- **Stage_fear:** Presence of stage fright (Yes/No)
- **Social_event_attendance:** Frequency of social events (0-10)
- **Drained_after_socializing:** Feeling drained after socializing (Yes/No)
- **Friends_circle_size:** Number of close friends (0-15)
- **Post_frequency:** Social media post frequency (0-10)

![Dataset Overview](visualizations/image.png)

## Executive Summary

**Extroverts** make up 51% of the dataset. On average, they spend around 2 hours alone per day, attend 6 social events, go outside 5 times, have a friend circle of about 9 people, and post on social media 6 times. Only 7% report having stage fear, and just 7% say they feel drained after socializing.

**Introverts** spend around 7 hours alone and attend just 2 social events. They usually go outside only once, have a smaller friend circle of around 3 people, and post on social media about once. 94% report having stage fear and also feel drained after socializing.

### Key Findings

1. Introverts do spend significantly more time alone than extroverts
2. Stage fear is strongly associated with personality type
3. People who post more frequently on social media attend more social events
4. There is a positive correlation between friend circle size and social event attendance for extroverts

![Summary Visualization](visualizations/image_0.png)

## Insights Deep-Dive

### Extrovert Behavior Analysis

- **Time alone:** Extroverts spend on average 2 hours alone, with the distribution showing that 3 hours is the most frequent occurrence (348 observations)
- **Post frequency:** Average of 6 posts with considerable variation (SD = 2.32), meaning the data is spread across the range [3-9]
- **Going out:** Extroverts go out around 5 times on average
- **Stage fear:** Only 7% report having stage fear, and similarly, 7% feel drained after socializing
- **Social events:** Extroverts attend an average of 6 events
- **Friend circle:** Average friend circle size of 9 people, with the highest number of observations at that level (165), but with considerable variation (SD = 3.35)

![Extrovert Analysis](visualizations/image_p.png)

### Introvert Behavior Analysis

- **Time alone:** Introverts spend an average of 7 hours alone
- **Post frequency:** Introverts post on average once, with relatively low variation (SD = 1.55), with most data concentrated in the first quartile
- **Going out:** Introverts go out on average once, with a notable finding that 453 of them do not go outside at all
- **Stage fear:** 94% report having stage fear, and similarly, 94% feel drained after socializing
- **Friend circle:** Average friend circle size of 2 people

![Introvert Analysis](visualizations/image_k.png)

## Hypothesis Validation

### 1. Do introverts spend more time alone than extroverts?

**Answer:** Introverts do spend significantly more time alone than extroverts.

**Technical Approach:**
We used a two-sample t-test with unequal variances to validate this assumption.

**Hypotheses:**

- H₀: Introverts and extroverts spend the same amount of time alone
- H₁: Introverts spend more time alone than extroverts

We first validated the unequal variance assumption using an F-test:
![F-test Results](visualizations/image_u.png)

Then performed the t-test:
![T-test Results](visualizations/image_r.png)

**Result:** We reject the null hypothesis, confirming that introverts spend significantly more time alone than extroverts.

### 2. Is stage fear related to personality type?

**Answer:** Yes, stage fear is strongly associated with personality type.

**Technical Approach:**
We used a Chi-squared test for independence.

**Hypotheses:**

- H₀: Stage fear is independent of personality type
- H₁: Stage fear is associated with personality type

We created a contingency table and performed the test:
![Chi-squared Test](visualizations/image_h.png)

**Result:** We reject the null hypothesis, confirming that stage fear is significantly associated with personality type.

### 3. Do people who post more on social media attend more social events?

**Answer:** People who post more frequently on social media attend more social events.

**Technical Approach:**
We first categorized "Post frequency" into three levels:

- Low level (less than 3)
- Medium level (4-7)
- High level (more than 7)

We then used a one-way ANOVA test.

**Hypotheses:**

- H₀: All group means are equal
- H₁: At least one group mean is different

![ANOVA Results](visualizations/image_s.png)

**Result:** We reject the null hypothesis, confirming that people who post more frequently on social media attend more social events.

### 4. Is there a correlation between friend circle size and social event attendance for extroverts?

**Answer:** There is a positive correlation between friend circle size and social event attendance for extroverts.

**Technical Approach:**
We identified the variables:

- Independent variable (X): Friend circle size
- Dependent variable (Y): Social event attendance

Using a scatter plot to visualize the relationship:
![Correlation Analysis](visualizations/image_z.png)

The correlation coefficient is 0.38, indicating a moderate positive relationship.

**Result:** There is a positive correlation between friend circle size and social event attendance for extroverts.

## Recommendations

Based on these insights, we suggest the following **app features** to enhance user engagement and personalization:

### For All Users

- **Introduce tracking or journaling features** to help users reflect on their social energy and emotional experiences
- **Highlight mutual friends and friend-of-friend connections** to encourage organic interactions and expand social circles

### For Extroverts

- **Offer event and friend suggestions** based on their post frequency and social activity patterns
- **Leverage their higher social media activity** to create community-building features

### For Introverts

- **Design virtual public speaking environments** specifically aimed at helping introverts overcome stage fear
- **Create low-pressure social interaction options** that respect their need for alone time
- **Develop features that facilitate meaningful connections** with smaller friend circles
