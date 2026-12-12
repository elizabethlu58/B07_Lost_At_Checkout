# B07_Lost_At_Checkout
Business Analytics Toolbox Final Team Project
# Lost at Checkout

### Where Google Merchandise Store Shoppers Drop Off and Which Channels Bring Real Buyers

**Boston University | Questrom School of Business**  
BA777 – Business Analytics Toolbox  
Final Team Project | Team B07, Cohort B

## Project Overview

This project investigates customer purchasing behavior at the Google Merchandise Store to identify where shoppers abandon their purchasing journey, which marketing channels attract actual buyers, and how promotional timing, product categories, and customer characteristics influence conversion rates.

Our analysis covers approximately 4.3 million e-commerce events recorded between November 1, 2020, and January 31, 2021. Through 15 exploratory business questions, we translate customer behavior into actionable recommendations for e-commerce, marketing, and merchandising teams.

## Interactive Dashboard

- [Project Website](https://ba777-team-dashboard.vercel.app/)
- [Tableau Public Dashboard](https://public.tableau.com/app/profile/sanjaykumar24/viz/BA777FinalProject-LostatCheckout/LostatCheckout)

## Data Sources

| Dataset | Description |
|---|---|
| Google Analytics 4 | 4.3 million e-commerce events across 92 daily tables |
| World Bank – World Development Indicators | Country income classifications, GDP per capita, and internet usage indicators |

Both datasets are publicly available through Google BigQuery.

## Methodology

- Data extraction and integration from multiple public datasets.
- Data cleaning, transformation, and validation.
- Purchase record deduplication and product categorization.
- Checkout funnel and customer conversion analysis.
- Marketing channel and device performance comparisons.
- Holiday shopping and promotional performance analysis.
- Geographic and socioeconomic analysis.
- Interactive data visualization and business recommendations.

## Key Findings

| Metric | Result |
|---|---:|
| Total shoppers | 270,154 |
| Unique buyers | 4,419 |
| Overall buyer rate | 1.64% |
| Recorded revenue | $340,647 |
| Payment-stage drop-off | 38.6% |
| Median time from first product view to purchase | 38 minutes |
| Buyers purchasing within seven days | 84.0% |
| Cyber Monday week buyer rate | 2.36% |

Additional findings include:

- Approximately 77% of shoppers never recorded a product page view.
- Organic Search generated the highest number of buyers, with 1,557 unique buyers.
- Mobile checkout completion was slightly higher than desktop completion.
- Campus Collection achieved a purchase-to-view ratio approximately four times higher than Apparel.
- Daily buyer rates remained below 1.1% from December 24 through the end of December.

## Business Recommendations

**1. Improve checkout and payment performance**

Simplify the payment process, test checkout improvements across devices, and introduce timely abandoned-checkout reminders.

**2. Optimize merchandising and product discovery**

Prioritize high-converting product categories, investigate products with low cart-to-purchase conversion, and improve site search and promotional effectiveness.

**3. Refine marketing strategy and promotional timing**

Concentrate major promotions between Black Friday and December 23, prioritize high-volume acquisition channels, and test opportunities in smaller markets.

## Tools and Technologies

- Google BigQuery
- SQL
- Google Colab
- Google Analytics 4
- Tableau
- Vercel
- GitHub

## Repository Contents

- [B07_Lost_At_Checkout.ipynb](./B07_Lost_At_Checkout.ipynb) – Complete project report, data cleaning, exploratory analysis, results, conclusions, and generative AI disclosure.
- README.md – Project overview and documentation.

## Reproducing the Analysis

Open the project notebook in Google Colab, complete the authentication and setup section, and run all cells. Access to the team's Google Cloud project or adaptation to an alternative BigQuery project is required.

## Limitations

The analysis uses obfuscated Google Analytics data covering three months and one holiday season. Missing values, inconsistent product identifiers, and limitations in marketing attribution may affect certain results. The findings represent observed associations rather than established causal relationships.

## Acknowledgments

Developed as part of the MS in Business Analytics program at Boston University's Questrom School of Business.
