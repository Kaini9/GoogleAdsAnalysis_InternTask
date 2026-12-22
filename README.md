# Google Ads Marketing Campaign Analysis

<a href="https://colab.research.google.com/github/Kaini9/GoogleAdsAnalysis_InternTask/blob/main/GoogleNotebook%20/MarketingCampaignAnalysis.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"/></a>

A data analytics internship project that explores, cleans, visualizes, and compares the performance of Google Ads and broader digital marketing campaigns. The analysis uses Python to prepare a 200,000-row campaign dataset and identify patterns across campaign types, marketing channels, audiences, customer segments, duration, budget efficiency, and return on investment.

## Project Objectives

- Clean and transform raw marketing campaign data.
- Analyze campaign performance using ROI, conversion rate, CTR, engagement, and acquisition cost.
- Compare campaign types, channels, companies, audiences, and customer segments.
- Identify potential high-performing campaign combinations.
- Create visualizations that communicate data-driven business insights.
- Practice exploratory data analysis and feature engineering in Google Colab.

## Key Analysis

The notebook includes:

- Data loading and inspection
- Duplicate and missing-value checks
- Acquisition cost and duration normalization
- Date conversion and time-based feature creation
- Categorical data encoding
- Outlier detection and skewness analysis
- Click-through rate (CTR) calculation
- Campaign, channel, company, audience, and segment comparisons
- Audience-channel and campaign-segment heatmaps
- Campaign duration and ROI analysis
- Marketing budget efficiency analysis
- Cost-efficient and high-ROI strategy profiling

## Key Findings

- Influencer campaigns had the highest average ROI and conversion rate; Email campaigns had the lowest average acquisition cost.
- Facebook generated the highest average ROI, while Email achieved the highest average conversion rate.
- Website campaigns showed strong engagement and CTR, while YouTube had the lowest average acquisition cost.
- Social Media campaigns targeting Foodies achieved the highest observed average conversion rate among the analyzed segment-campaign combinations.
- Google Ads showed the most consistent monthly conversion performance in the timing analysis.
- Search and Website was the highest-ranked campaign-channel combination in the budget-efficiency analysis.

Performance differences were generally modest. These findings should be treated as hypotheses for further testing rather than proof of causal effects.

## Repository Structure

```text
GoogleAdsAnalysis_InternTask/
├── Dataset/
│   ├── Raw Dataset/
│   │   └── marketing_campaign_dataset_-compressed.zip
│   └── Cleaned_Dataset/
│       └── cleaned_marketing_campaign_dataset.csv.gz
├── GoogleNotebook /
│   └── MarketingCampaignAnalysis.ipynb
└── README.md
```

## Dataset

The cleaned dataset contains 200,000 records and 19 columns:

- `Campaign_ID`, `Company`, and `Campaign_Type`
- `Target_Audience`, `Customer_Segment`, and `Location`
- `Duration`, `Channel_Used`, and `Language`
- `Conversion_Rate`, `Acquisition_Cost`, and `ROI`
- `Clicks`, `Impressions`, `Engagement_Score`, and `CTR`
- `Date`, `Month`, `Quarter`, and `Day_of_Week`

The original compressed data is stored in `Dataset/Raw Dataset/`. The cleaned, feature-engineered dataset is stored in `Dataset/Cleaned_Dataset/`.

## Technologies Used

- Python
- Google Colab
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Run the Notebook in Google Colab

1. Click the **Open in Colab** badge above.
2. Run the notebook cells in order.
3. Upload the raw CSV extracted from `marketing_campaign_dataset_-compressed.zip` when prompted.
4. View the analysis and visualizations directly in Colab.

To run locally:

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Open `GoogleNotebook /MarketingCampaignAnalysis.ipynb` and run all cells.

## Limitations

- The dataset contains one year of observations, so monthly patterns may reflect limited temporal coverage.
- Aggregate comparisons may hide interactions and confounding variables.
- The analysis is descriptive; it does not establish causation.
- Campaign-channel combinations should be validated with controlled experiments before business decisions are made.

## Author

**Saval Kaini**  
Mindrisers Internship Task
