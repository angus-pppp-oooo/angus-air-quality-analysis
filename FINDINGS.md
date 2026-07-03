# Air Quality Findings: Delhi vs Lahore
**Period analyzed:** 2025-12-28 to 2026-06-28 (131+ days per city)
**Data:** hourly PM2.5/PM10 from the Open-Meteo Air Quality API (Copernicus CAMS reanalysis),
aggregated to daily means. (OpenAQ v1, specified in the brief, was retired Jan 2025 and returns HTTP 410;
OpenAQ v3 requires an API key.)
**Standard:** WHO 2021 Air Quality Guidelines - 24h means of 15 ug/m3 (PM2.5) and 45 ug/m3 (PM10).

## 1. Which city is worse?
**Delhi.** Mean daily PM2.5 was **88 ug/m3 in Delhi vs 70 in Lahore**
- 1.26x higher (18 ug/m3 difference). On days where both cities
have data, Delhi was the more polluted city 68% of the time.
Both cities are far above the guideline: Delhi averaged 5.8x and Lahore
4.6x the WHO 24-hour PM2.5 level.

## 2. Days exceeding WHO safe levels
| City | % days PM2.5 > 15 | % days PM10 > 45 | % days unsafe (either) |
|---|---|---|---|
| Delhi | 100% | 100% | 100% |
| Lahore | 100% | 87% | 100% |

## 3. Most dangerous months
- **Delhi**: 2025-12 (mean PM2.5 175 ug/m3, 100% of days over the guideline)
- **Lahore**: 2025-12 (mean PM2.5 153 ug/m3, 100% of days over the guideline)

Winter months dominate: cooler temperatures and inversion layers trap emissions over the
Indo-Gangetic Plain. Air quality improves toward early summer but generally remains above the guideline.

## 4. Worst single days (daily-mean PM2.5)
- Lahore: 2026-01-16 - 254 ug/m3 PM2.5 (17x the WHO guideline)
- Delhi: 2026-01-17 - 202 ug/m3 PM2.5 (13x the WHO guideline)

## 5. Health risk assessment
- **Delhi: HIGH** | **Lahore: HIGH**
- Both cities' period-mean PM2.5 sits above WHO Interim Target 1 (35 ug/m3), the *least* strict
  tier WHO defines; long-term exposure at this level is associated with materially elevated
  cardiovascular, respiratory and lung-cancer mortality vs guideline-level air.
- Practical implication: on the large majority of days, outdoor air in both cities is unhealthy by
  WHO standards; sensitive groups (children, elderly, cardiopulmonary conditions) face risk on
  effectively all winter days.

## Caveats
- CAMS is a ~11 km gridded reanalysis: it captures city-scale daily means well but smooths
  street-level and single-monitor extremes, so peak values here are conservative.
- Range validation (<500 ug/m3, per the brief) removed 811 hours (9.2% of the
  data) - almost all Delhi pre-monsoon **dust-storm hours** with genuine PM10 up to 1989 ug/m3.
  This clips real dust exposure and makes Delhi's Mar-Jun figures conservative; Delhi is worse than
  Lahore even with this handicap.
- Statistical outliers were flagged but retained: spikes (fireworks, crop burning, dust) are real
  exposure, and removing them would understate risk.
