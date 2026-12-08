# Egyptian Used Cars: What Drives Asking Price?

Analysis of 14,277 used car listings scraped from [Hatla2ee](https://www.hatla2ee.com), Egypt's car marketplace, using Python and pandas.

![Median asking price by mileage band](mileage_band.png)

## Question

How do asking prices for used cars in Egypt vary with the make, the mileage, and the model year?

## Data

- Source: [Egyptian Used Cars: Prices, Specs and Mileage](https://www.kaggle.com/datasets/amrreffat7/egyptian-used-cars-prices-specs-and-mileage), scraped from Hatla2ee
- 14,277 listings, 19 columns, asking prices in EGP
- Removed 905 rows with placeholder or implausible prices (111,111,111 EGP and similar, or outside 50,000-5,000,000 EGP)
- Removed 2,099 rows with no mileage recorded and 93 rows claiming over 500,000 km
- Final sample: 11,180 listings, 99.8% of them listed in calendar year 2026

## Findings

1. **Median asking price varies sharply by make.** From 150,000 EGP for Fiat to 2,650,000 EGP for Mercedes in the filtered sample, a 17x difference between the two medians.
2. **Median price falls steadily with mileage.** 1,400,000 EGP for listings under 50,000 km, 875,000 EGP at 50,000-100,000 km, and 345,000 EGP above 300,000 km. The highest-mileage group's median is about 75% lower than the lowest group's, and most of that drop happens in the first 50,000 km.
3. **The model-year trend is largely explained by composition.** Luxury makes are 13% of 2022 model-year listings, 32% of 2023 and 31% of 2024, then 12% by 2026. Within Mercedes alone the median rises smoothly at about 10% per model year, so the jump in the overall median around 2023 looks like a change in what is being listed rather than faster depreciation.

![Median asking price by model year](price_by_year.png)

## Limitations

- These are asking prices, not transaction prices. A seller can ask anything, and nothing here shows what a car actually sold for.
- Every finding is a comparison of medians across groups in one snapshot. No model was fitted, so these are associations, not measured effects.
- The 5,000,000 EGP ceiling clips the luxury tail, so the Mercedes median is probably understated.
- 99.8% of listings are dated 2026, so prices sit at roughly one price level and no inflation adjustment was needed.

## Skills demonstrated

pandas (filtering, `groupby`, `agg`, `pd.cut`, missing-data handling), matplotlib, data cleaning, outlier detection, and composition analysis.

## Repository contents

- `egyptian_used_cars.ipynb` - full analysis with charts
- `mileage_band.png`, `price_by_year.png` - exported charts
- `README.md`
