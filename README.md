# Kenya Five-County Rainfall Analysis & Planting Advisory

**Analyst:** Owen Juniour  
**Cohort:** PLP Data Analytics — Week 2  
**Repository:** `plp-da-a2-rainfall-advisory`

## Project Summary

This project cleans noisy weather-station text records for Machakos, combines 12 months of rainfall data across five Kenyan counties (Nairobi, Nakuru, Kisumu, Mombasa, and Machakos) into a 5 × 12 NumPy array, analyzes seasonal totals, dry months, and optimal two-month planting windows, and exports a structured summary to `rainfall_summary.csv`.

## How to Run

Open directly in Google Colab: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/owenjuniour-max/plp-da-a2-rainfall-advisory/blob/main/rainfall_analysis.ipynb)

Or run locally:

```bash
pip install -r req# Kenya Five-County Rainfall Analysis & Planting Advisory

**Analyst:** Owen Juniour  
**Cohort:** PLP Data Analytics — Week 2  
**Repository:** `plp-da-a2-rainfall-advisory`

## Project Summary

This project cleans noisy weather-station text records for Machakos, combines 12 months of rainfall data across five Kenyan counties (Nairobi, Nakuru, Kisumu, Mombasa, and Machakos) into a 5 × 12 NumPy array, analyzes seasonal totals, dry months, and optimal two-month planting windows, and exports a structured summary to `rainfall_summary.csv`.

## How to Run

Open directly in Google Colab: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/owenjuniour-max/plp-da-a2-rainfall-advisory/blob/main/rainfall_analysis.ipynb)

Or run locally:

    pip install -r requirements.txt
    jupyter notebook rainfall_analysis.ipynb

Select **Kernel → Restart & Run All** to regenerate all outputs and `rainfall_summary.csv`.

## Planting Advisory

- **Target April–May for primary planting across four counties:** Nairobi (395 mm), Nakuru (265 mm), Kisumu (420 mm), and Mombasa (390 mm) all record their highest two-month cumulative rainfall in April–May, making late March to early April ideal for land preparation and sowing.
- **Schedule Machakos planting for the November–December short rains and use drought-tolerant varieties:** Machakos records the lowest annual rainfall (811 mm) and 6 dry months below 50 mm, with its recorded peak window falling in November–December (278 mm, led by 182 mm in November).
- **Treat Machakos April and September figures with caution during SMS dispatch:** Both April (`"N/A"`) and September (`""`) were missing in the raw station text and imputed with the rounded valid-month average of 68 mm, so local field officers should confirm April onset rains in Machakos before sending planting alerts.uirements.txt
jupyter notebook rainfall_analysis.ipynb
