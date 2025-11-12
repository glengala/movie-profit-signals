## 🎬From Budget to Box Office: Modelling Movie Profit (IMDB Dataset)

Exploring which factors are most strongly influence a film’s profitability.

## Project Story

The global film industry produces thousands of movies each year, but only a fraction become profitable.
This project analyses data from the IMDB open dataset, calculating

**Profit = Gross − Budget**

to explore how audience engagement and film attributes relate to financial success.

The analysis examines how features such as

- Audience votes and reviews
- IMDb score
- Cast and movie Facebook likes

The study aims to help studios, marketers, or investors understand which early signals are worth tracking when predicting a movie’s potential success.

## Objective

*Question: What drives a movie’s profitability?*

**Goal:** Identify measurable audience and content factors associated with higher box-office profit.

By analysing audience behaviour and media engagement metrics, this project reveals which signals align with financial outcomes — turning curiosity into actionable business insight.

## Data & Methodology
1. Data Preparation: handelling mising values, creating profit variable, retaining relevent variables
2. Data Exploration:
   - Retained real outliers to preserve genuine market extremes (blockbusters vs. box-office flops).
   - Used visual diagnostics and summary statistics to understand variance and skew.
   - Focused analysis on the central 98% of values to prevent distortion from extreme outliers.
4. Correlation Analysis:
   - Used Spearman and Kendall correlation to handle non-normal distributions.
   - Examined relationships between Profit and other variables to identify key signals of success.

## Insights & Business Impact
- **Audience activity predicts financial success.** Votes and reviews serve as reliable signals of box-office performance.
- **Ratings matter — but less than engagement.** IMDb score reflects perceived quality, yet engagement drives visibility and reach.
- **Social media hype ≠ revenue.** Cast and movie Facebook likes show minimal correlation with profit, suggesting marketing teams should focus on deeper audience engagement metrics rather than vanity metrics.
- **For decision-makers:** Early audience traction (votes, reviews) can guide marketing spend allocation and performance forecasts during limited releases or pilot screenings.

## Visual Summary
#### Variables Distribution

![Variables Distribution](Visualisation/variable_distribution.jpg)

#### Profit vs IMDb Score

![Profit vs IMDb Score](Visualisation/profit_vs_score.jpg)

#### Profit vs Votes

![Profit vs Votes](Visualisation/profit_vs_vote.jpg)

#### Profit vs Reviews

![Profit vs Reviews](Visualisation/profit_vs_review.jpgg)

#### Profit vs Cast's Facebook Likes

![Profit vs Cast's Facebook Likes](Visualisation/profit_vs_castlike.jpg)

#### Profit vs Movies's Facebook Likes

![Profit vs Movie's Facebook Likes](Visualisation/profit_vs_movielike.jpg)

#### Correlation Matrix

![Correlation Matrix](Visualisation/correlation_matrix_spm.jpg)

## Reflection

This project demonstrates the value of connecting **data storytelling with business reasoning.**
While correlation doesn’t imply causation, the analysis highlights measurable factors that can inform strategic decisions in film production and marketing.

If extended, future work could include global revenue data, genre segmentation, or release-window effects to refine prediction models.

## Tools & Skills
- R, dplyr, ggplot2, tidyr, ggpubr, naniar, corrplot
- Methods: Data cleaning, feature creation, correlation (Spearman/Kendall), visual analytics
- Analytical Skills: Data storytelling, outlier evaluation, correlation interpretation , business insight generation
