# Project Brief: Tomato Yield Optimization Using LLM & Climate Data

## Executive Summary

This project aims to support Israeli tomato farmers—particularly those with limited scientific backgrounds—by leveraging advanced data analysis and large language models (LLMs) to improve crop yield, reduce resource waste, and increase profits. The tool will act as an intelligent digital agronomist, guiding farmers through conversational interaction to help them make data-driven decisions.

---

## Stage 0: Project Goals and Problem Definition

### Target User

**Audience:** Tomato farmers in Israel, often older and non-technical.
**Pain Points:**

* Unexplained drop in crop yield.
* Uncertainty about whether to replant after a failed season.
* High dependency on intuition, peers, or agronomic consultants.
* Frustration with time-consuming analysis and lack of clear answers.

### Current Behavior

* Manual tracking of historical yield.
* Reliance on anecdotal advice.
* Limited use of scientific or data-driven methods.

### Solution

Create a simple, chat-based interface (similar to WhatsApp) where an LLM will:

* Ask the farmer clear, simple questions.
* Analyze weather and agronomic data behind the scenes.
* Provide actionable recommendations (e.g., optimal planting window, irrigation suggestions).

---

## Research Question

**How have climatic variables impacted tomato yield over time in Israel, and how can we use this data to optimize future planting decisions?**

---

## Statistical Objectives

* Correlate climatic variables (temperature, humidity, radiation, precipitation, etc.) with tomato yield (1981–2023).
* Identify extreme years and analyze conditions during those years.
* Determine predictors of high and low yield.
* Generate region-specific and time-based recommendations.

---

## NLP/LLM Goals

* Enable natural language conversation with farmers.
* Translate unstructured responses into structured data.
* Summarize trends and generate personalized, evidence-based recommendations.
* Alert users to anomalies (e.g., VPD stress periods).

---

## Data Required

**Climate Variables:**

* Average, Min, Max Air Temperature
* Dew Point
* Wet Bulb Temperature (Heat Load)
* Relative and Specific Humidity
* Total Photosynthetic Radiation
* Total Solar Radiation
* Daily and Annual Rainfall
* Soil Moisture (Top layer and Root zone)
* Wind Speed (Avg, Max, Min)
* Vapor Pressure Deficit (VPD)

**Agronomic Variables:**

* Tomato Yield (tons per hectare)
* Soil Salinity, pH, EC
* Organic/Inorganic Matter Concentration
* Fertilizer Type, Cost, Dosage, Schedule
* Irrigation Timing and Quantity
* Disease and Pest History

---

## Business Impact

**How this application increases profitability:**

1. **Data-Driven Decision-Making:**

   * Reduces reliance on guesswork.
   * Converts weather + farm input into optimized actions.

2. **Input Optimization:**

   * Prevents over-irrigation or excessive fertilizer use.
   * Recommends savings on inputs based on real needs.

3. **Early Problem Detection:**

   * Identifies disease risk or drought stress early using VPD or radiation patterns.

4. **Consistent Yield Improvement:**

   * Learns patterns specific to the farm and generates tailored advice.

5. **Effortless Recordkeeping:**

   * Conversational data collection instead of Excel or notebooks.
   * Helps with documentation for regulation, analysis, or sales.

---

## Technological Stack (Back-end)

* **LLM (e.g., GPT)** for language understanding.
* **Python, Pandas, Scikit-learn** for data preprocessing & ML.
* **OpenWeather, NASA POWER** for climate datasets.
* **Custom rule engine** for agronomic calculations (VPD, ET0, stress detection).
* **Telegram Bot / Web Chat** frontend for end-user interaction.

---

## Example Insights Delivered to Users

* "In years where VPD exceeded 1.5 kPa during June–August, yields dropped by 10%. Consider adding misting or early irrigation."
* "Rainfall in March was 40% lower than average; germination may be delayed. Adjust sowing dates accordingly."
* "Soil salinity is high compared to the 5-year average. Consider gypsum treatment before next planting."

---

## Next Steps

1. Finalize data sources and pipeline.
2. Build initial LLM prompt-flow + conversation framework.
3. Create dashboards and visualizations for internal use.
4. Test the tool with pilot users (e.g., 2–3 tomato growers).
5. Iterate based on feedback and deploy MVP.

---

## Summary

This project translates decades of climate and agricultural data into clear, actionable insights for tomato farmers. Through a user-friendly conversation interface powered by LLMs, the tool helps non-technical users make smarter decisions, improving yields, reducing waste, and increasing profits.

The result: **More tomatoes, less guesswork.**
