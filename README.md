# Airbnb Causal Inference: Impact of Instant Book on Listing Performance

## Central Research Question

**How to help hosts in San Francisco operate and improve their listings value (occupancy rate / price per night / total booking value)?**

This repository contains the analysis for **Subquestion 1**: *Does the Instant Book feature causally impact Airbnb listing prices and occupancy rates? If yes, how?*

## Hypothesis

Instant Book helps by increasing occupancy rates as it accommodates last-minute travellers. It may not help increase price per night.

## Methodology

- OLS Regression
- Propensity Score Matching (PSM)
- Double Machine Learning (DML)
- Placebo Tests

## Key Findings

Surprisingly, enabling **Instant Book allows hosts to command a true price premium of 7-10% on average while maintaining relatively stable occupancy rates**, but effects vary dramatically by listing price tier.

- **On price premium**: Q1 economy listings see the biggest price boost. Q2 and Q3 mid-tier properties show no significant effect. Q4 luxury listings show the opposite — a 9% price drop.
- **On occupancy**: Q4 luxury listings gain 5 percentage points in occupancy despite the price drop. Q3 high-mid also see a 4pp boost. Q1 and Q2 show no significant occupancy change.

### Managerial Insights

- **Single-listing hosts** (variable costs dominant): Follow the price signal. Enable Instant Book for Q1 economy listings. Optional for mid-priced. Avoid for Q4 luxury offerings.
- **Multi-listing hosts** (significant fixed costs): Follow the occupancy signal. Enable for Q4 and Q3 listings. Optional for Q2. For Q1 economy listings, the price gain still makes it worth enabling.

### Limitations

- Cross-sectional data from a single time point; cannot observe before/after changes. Selection bias may persist despite PSM and DML controls.
- Occupancy rate is an estimated value over the past 365 days, which cannot distinguish seasonal fluctuations.

## Data

| Variable | Source | Description |
|---|---|---|
| id | listings | Unique identifier for each listing |
| host_is_superhost | listings | Indicates host quality (Superhost status) |
| neighbourhood_cleansed | listings | Location control, primary driver of price and demand |
| room_type | listings | Type of listing (entire home, private room, etc.) |
| price | listings | Target variable for price premium analysis |
| minimum_nights | listings | Booking restriction influencing occupancy |
| review_scores_rating | listings | Key indicator of listing quality and guest satisfaction |
| estimated_occupancy_l365d | listings | Direct measure of occupancy over the last year |
| instant_bookable | listings | Treatment variable — whether instant booking is enabled |
| host_since | listings | Host tenure, indicating experience and reliability |
| amenities | listings | Features offered by the listing |
| accommodates | listings | Capacity of the listing |
| number_of_reviews | listings | Indicates listing popularity and reliability |
| comments | reviews | Review text per guest |

**Data Source:** [Inside Airbnb](https://insideairbnb.com) — San Francisco

- **listings.csv**: 7,780 rows (unique listings), 78 columns
- **reviews.csv**: 410,017 rows (unique reviews), 6 columns

## Contributors

This project is a group assignment for Data Analytics with Python at Santa Clara University.

| Contributor | Responsibilities |
|---|---|
| **Rachel He** | Q1 research and corresponding analysis (this repository) |
| Jason Geng | Q3 research, coding, slide design, and presentation; global code policy |
| Yi Zhang | Q2 research analysis; review text mining, NLP sentiment analysis |
| Xinyi Liu | Q2 data analysis; price map visualization; notebook formatting |
| Ferdinan Tuazon | Q3 research, coding, visualizations, and data cleaning |
