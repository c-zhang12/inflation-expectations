# Inflation Expectations vs. Reality

Expectations rarely matched actual inflation. The biggest gaps were around 1979–80, 2009 and 2022, and experienced inflation is strongly related to what people expect for the year ahead.

## Question
Do Americans' inflation expectations match actual inflation, when did the biggest differences occur, and what are the recent trends in those differences?

## Why it matters
Expectations affect how people budget for groceries, gas and other daily expenses, and they can influence wage demands and savings plans. If the gap between expected and actual inflation is large, it can affect the economy.

## Data
- University of Michigan Surveys of Consumers (via FRED, series `MICH`): expected inflation for the next year
- Consumer Price Index (via FRED / Bureau of Labor Statistics, series `CPIAUCSL`): actual inflation

## Observations
Note: in the first two graphs, expected inflation is shifted 12 months to the year it was predicting, so the dates are when the prediction applied, not when people were surveyed.

Expected inflation:
- There is a peak around 1980. From 1978 to 1983 expected inflation is high compared with other years.
- There is a low around 2002, where expected inflation is about 1%.
- Expected inflation is fairly consistent apart from a few peaks around 1990 and 2008.
- After 2020 it seems to increase, with two spikes at 2022 and 2025.

Actual inflation:
- There is a major peak around 1979, and minor peaks around 1990 and 2022.
- There seems to be a negative trend from 1990 to 1999.
- There is a major dip around 2009.
- Inflation was fairly stable at roughly 1–2% until after 2019, when it spiked to about 9% and later dropped to around 3%.

Both:
- Expected inflation tends to understate changes in actual inflation, so its line is much smoother.
- In general, the overall trends of expected and actual inflation are the same.
- The two lines are furthest apart around 1979–1983 and 2008–2017.
- Around 2021–2023, after COVID-19, inflation was significantly higher than expected. From 2023 to 2025 it was a lot lower than expected.
- Expected and actual inflation have a strong positive relationship, with most points clustered below 5% actual inflation.
- When actual inflation is above 10%, most expected values are higher than the line of best fit.

## Method
I pulled both data series from the FRED API, converted CPI to a year-over-year percent change and merged the two series by month. For the comparison of expected and actual inflation, expectations were shifted 12 months to line up with the year they were predicting. The merged data was stored in a SQLite database. I used pandas to analyze the data and matplotlib for the charts.

To test whether experienced inflation relates to expectations, I did **not** shift the data. Each month's expectation is compared with inflation in that same month. I then fit a line of best fit and ran a slope test with a 95% confidence interval on a random sample of 50 months.

## Findings
- Actual inflation was far above expectations around 1979–80 and again in 2022, and furthest below them around 2009.
- Averaged by decade, actual inflation was above expected in the 1970s, 1980s and 2020s, and below it from the 1990s through the 2010s. The 1990s had the smallest gap.
- The 1970s median gap was about +4.3 and the 2010s about −1.1, while the other decades were near 0. The 2020s had the widest middle 50%.
- The scatterplot shows a strong positive linear relationship, with about 80% of the variation in expectations explained by experienced inflation.
- The slope test rejected "slope = 0" (p ≈ 2.7e-19). The 95% interval of 0.47 to 0.63 means each 1-point rise in experienced inflation goes with expectations about half a point higher.

## Limitations
The Michigan survey starts in 1978, so the 1970s covers only 1979, and the 2020s is incomplete. The decade summaries rest on very different amounts of data. Monthly inflation and expectations are correlated over time, so the slope test and interval, based on 50 random months, probably make the relationship look more precise than it is. The results show association, not causation, because things like gas prices and news coverage could affect both. Explanations for specific periods, such as the oil shock and the pandemic, come from outside this data and weren't tested.

## How to run
1. Get a free FRED API key.
2. Install: `pip install pandas matplotlib scipy fredapi`
3. The notebook is written for Google Colab and reads the key from a Colab secret named `FRED_API_KEY`. To run it elsewhere, replace `userdata.get("FRED_API_KEY")` with your own key.
4. Run the notebook.
