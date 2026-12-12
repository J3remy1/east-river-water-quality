# East River Water Quality

Two studies built on the same water-quality data: the readings my class and the rest of the Achievers cluster took at East River mile 6 on October 6, 2026, and Lamont-Doherty Earth Observatory's *A Day in the Life of the Hudson & Harbor* data for 2020–2025.

1. [How does water temperature affect salinity?](#1-how-does-water-temperature-affect-salinity) My science PBAT lab report, December 2026.
2. [Dissolved oxygen and the saturation chart](#2-dissolved-oxygen-and-the-saturation-chart). November 2026.

## 1. How does water temperature affect salinity?

**Questions.** How does the temperature affect salinity? How strong is their correlation? Can we describe their relationship with a linear regression equation?

**Hypothesis.** If the water temperature goes up, the salinity will increase, because high temperature contributes to saturation and water evaporation. If the water temperature goes down, the salinity will decrease, because low temperature allows fewer ions to exist in the water.

**Result.** The data do not support the hypothesis. Water temperature explains almost none of the differences in salinity; location in the estuary explains most of them.

The calculations, tables and figures in this section come from [notebook 06](notebooks/06_temperature_salinity.ipynb), which redraws the five figures of the report exactly.

### Data
- **Class data**, `data/achievers_cluster_2026-10-06.csv`: the Achievers Cluster Data sheet, East River mile 6, October 6, 2026. Table 1 of the report lists the 42 readings taken from 10:20 to 12:10, because the table had room for 42. The sheet has 54; see [All 54 readings](#all-54-readings).
- **A Day in the Life, 2020–2025**, `data/estuary_2020_2025.csv`: readings at the same river mile in the same year are combined into one median point, which leaves 253 points with both a water temperature and a salinity (Lamont-Doherty Earth Observatory, n.d.-a).
- **East River mile 6, 2020–2026**, `data/er6_yearly_2020_2026.csv`: one value per year, from Table 2 of the report.

For each data set I calculated the correlation coefficient r, its p-value, a least-squares regression line, and R², the share of the variation in salinity that the line explains.

### Step 1: Do our class data show that warmer water is saltier?

![Figure 1: Salinity vs. water temperature, class data, East River mile 6, October 6, 2026](figures/ts_fig1_class.png)

At first glance, yes: r = 0.37, p = 0.02, and salinity = 0.59 × temperature + 15.9. But R² is only 0.13, and three problems make the result unreliable. First, the temperature barely changed: 31 of the 42 readings were exactly 19 °C, and at that one temperature salinity still ranged from 24 to 29 ppt, about twice the 2.4 ppt change the line predicts from 16 to 20 °C. Second, eight rows repeat the time, temperature, pH and salinity of another row, which suggests that partners recorded the same readings; without them the trend is weaker and not significant (r = 0.33, p = 0.06). Third, salinity rose through the morning (r = 0.61 with the time of the reading), possibly because of the tide, so time explains more of the salinity (R² = 0.38) than temperature does. The class data alone cannot answer the question. The 36 ppt reading, saltier than the open ocean, is an outlier and is left out.

### Step 2: Does a relationship appear over a wider range of temperatures?

![Figure 2: Salinity vs. water temperature at all Day in the Life sites, 2020–2025](figures/ts_fig2_estuary.png)

Across 253 Day in the Life points, from 6 to 24 °C and from 0 to 32 ppt, the line is almost flat: salinity = 0.50 × temperature + 1.7, r = 0.13, p = 0.047. With R² = 0.016, temperature explains about 1.6% of the differences in salinity. At about 18 °C alone, 54 points ranged from 0 to 30 ppt. A linear equation can be written, but it cannot predict salinity from temperature.

### Step 3: If not temperature, what controls salinity?

![Figure 3: Salinity vs. river mile along the Hudson River, 2020–2025](figures/ts_fig3_rivermile.png)

Location does. Along the Hudson, salinity is 10 to 32 ppt near New York Harbor and below 1 ppt above river mile 70, and river mile alone explains 59% of the variation (r = −0.77, p < 0.001). For the same 207 points, temperature explains less than 1% (r = 0.06, p = 0.38). Salinity depends on how much seawater from the harbor mixes with fresh water from the river, so it is highest near the mouth and lowest upstream (National Ocean Service, n.d.-b). Average water temperatures differ by only a few degrees from place to place:

| Location | Points | Water temperature (°C): mean (range) | Salinity (ppt): mean (range) |
|---|---:|---|---|
| Hudson River and harbor, river mile 5 or less | 46 | 18.4 (10.0–24.0) | 23.0 (10.2–32.0) |
| Hudson River, river miles 5–30 | 53 | 18.6 (6.0–23.0) | 10.4 (1.1–26.0) |
| Hudson River, river miles 30–70 | 47 | 19.0 (14.0–23.5) | 3.3 (0.1–12.0) |
| Hudson River, above river mile 70 | 61 | 16.5 (10.5–22.5) | 0.1 (0.0–0.5) |
| East River | 33 | 18.9 (14.3–23.6) | 24.3 (17.5–27.0) |
| Harlem River, Bronx River, and Arthur Kill | 10 | 19.1 (16.8–23.0) | 16.1 (4.2–25.5) |
| Mohawk and Hoosick Rivers (upstate tributaries) | 3 | 14.1 (11.3–17.0) | 0.1 (0.1–0.1) |
| All sites | 253 | 18.2 (6.0–24.0) | 10.8 (0.0–32.0) |

River miles are measured up the Hudson from the Battery (river mile 0); negative river miles are harbor and bay sites south of the Battery.

### Step 4: At one location, does warmer water mean saltier water?

![Figure 4: Salinity vs. water temperature at East River mile 6, 2020–2026](figures/ts_fig4_er6_years.png)

Comparing years at our own site keeps the location the same. From 2020 to 2026, the water temperature at East River mile 6 on the sampling day ranged from 16.9 to 24.7 °C, while salinity stayed between 25.0 and 27.9 ppt. The warmest year, 2021, was not the saltiest, and the coldest year, 2022, was the saltiest. The correlation is negative and not significant (r = −0.38, p = 0.40, n = 7); seven points are too few to show a trend, and each year was sampled at a different point in the tide.

### Step 5: Why doesn't temperature change salinity?

![Figure 5: Solubility of sodium chloride vs. water temperature, compared with the salt in our water](figures/ts_fig5_solubility.png)

**Saturation.** 100 g of water can dissolve 35.65 g of sodium chloride at 0 °C and 35.96 g at 25 °C, less than 1% more (Ren et al., 2024). Water at our mean salinity of 27.2 ppt holds about 2.8 g of salt per 100 g of water, less than one-twelfth of that. There is no undissolved salt for warmer water to dissolve, and cooling does not force any out.

**Evaporation.** Raising salinity from 27 to 28 ppt would take about 3.6% of the water (1 − 27/28), a layer about 36 cm thick for every 10 m of depth, with no new water flowing in. The tides move water in and out once or twice a day (National Ocean Service, n.d.-a), so the water is replaced long before that.

### Summary

| Data set | n | r | p | Regression equation | R² |
|---|---:|---:|---:|---|---:|
| Class data, ER 6, October 6, 2026 (36 ppt outlier removed) | 41 | 0.37 | 0.02 | salinity = 0.59 × temperature + 15.9 | 0.13 |
| Class data without repeated rows | 33 | 0.33 | 0.06 | salinity = 0.50 × temperature + 17.4 | 0.11 |
| All Day in the Life sites, 2020–2025 | 253 | 0.13 | 0.047 | salinity = 0.50 × temperature + 1.7 | 0.016 |
| ER 6 across years, 2020–2026 | 7 | −0.38 | 0.40 | salinity = −0.15 × temperature + 29.7 | 0.14 |
| For comparison: salinity vs. river mile, Hudson sites | 207 | −0.77 | < 0.001 | salinity = −0.15 × river mile + 15.8 | 0.59 |

### All 54 readings

The Achievers Cluster Data sheet has 54 readings; readings 1–18 are my class, Achievers C. Repeating Step 1 with all 54 gives almost the same result: r = 0.36, p = 0.01, salinity = 0.61 × temperature + 15.7, R² = 0.13. One detail changes. Without the repeated rows, the 42 readings in the report give p = 0.06, while all 54 give p = 0.03 (r = 0.33). Twelve readings repeat the pH, salinity and turbidity of an earlier reading, so they were most likely shared between groups rather than measured separately; without them, r = 0.32 and p = 0.04. Either way, temperature explains little of the salinity.

### Limitations
- Temperature and salinity in the same row were not measured on the same water sample: each group measured them at different stations, about 10 minutes to an hour apart, while salinity was rising.
- Repeated rows count shared readings more than once and make the evidence look stronger than it is.
- Most water temperatures were recorded to the nearest whole degree, so small real differences were missed.
- The swing-arm hydrometers are marked every 2 ppt and calibrated for water between 20 and 30 °C (Chewy, n.d.), but 40 of the 42 readings were taken in colder water.
- The Day in the Life data come from many groups at different times and points in the tide. Removing one doubtful point (6 °C at Alpine Boat Basin in October 2025) changes r from 0.13 to 0.14 and p from 0.047 to 0.03, but R² stays below 0.02.

### Next steps
- How does salinity at East River mile 6 change over a full tidal cycle, from high tide to low tide?
- How far does the Hudson River's salt front move after heavy rain, when more fresh water flows into the estuary?
- Over a full year, does salinity at our site follow the seasons, and does it change more with river flow than with water temperature?
- Is the water at the bottom of the East River saltier than the water at the surface?

### In the field

<table>
<tr>
<td width="33%"><img src="figures/photos/hydrometer.jpg" alt="Swing-arm hydrometer held over the East River"><br><sub>Coralife Deep Six swing-arm hydrometer; the needle is at about 28 ppt</sub></td>
<td width="33%"><img src="figures/photos/oyster_cage.jpg" alt="Oyster cage on the pier"><br><sub>Oyster cage used to collect bioindicators</sub></td>
<td width="33%"><img src="figures/photos/cage_growth.jpg" alt="Oyster cage covered with growth"><br><sub>The oyster cage was covered with pink-brown filamentous growth</sub></td>
</tr>
<tr>
<td width="33%"><img src="figures/photos/cage_algae.jpg" alt="Algae on a paper towel"><br><sub>Algae and other growth removed from the oyster cage</sub></td>
<td width="33%"><img src="figures/photos/mussels_oyster.jpg" alt="Mussels and an oyster held in a hand"><br><sub>Blue mussels and an oyster from the cage</sub></td>
<td width="33%"><img src="figures/photos/shrimp.jpg" alt="A shrimp in the palm of a hand"><br><sub>A shrimp from the cage</sub></td>
</tr>
</table>

Bioindicators our class recorded from the oyster cage (report Table 4):

| Organism | Number |
|---|---:|
| Atlantic silverside (fish) | 1 |
| Oyster toadfish (fish) | 1 |
| Skilletfish (fish) | 1 |
| Blue mussels | 15 |
| Shellfish (unidentified) | 3 |
| Sludgeworms | 2 |
| Mud crab | 1 |
| Shrimp | 1 |
| Mud tube worm | 1 |
| Oyster | 1 |

The cage was dominated by filter feeders, especially blue mussels; because they stay in one place, they live with whatever salinity the tides bring to the site.

## 2. Dissolved oxygen and the saturation chart

Student-collected water-quality data from the Hudson River estuary are often reported as percent oxygen saturation using a freshwater chart. Across six years of *A Day in the Life of the Hudson & Harbor* data (2020–2025), that chart puts readings from salty sites 8 to 14 points below their salinity-corrected value every year, while freshwater sites match. The program's own guide notes that the chart ignores salinity; this repository measures how much that matters.

![Reported minus recomputed oxygen saturation, 2020-2025](figures/saturation_gap_2020_2025.png)

### Why this project
On October 6, I waited for the precipitate in my sample bottle to settle before adding the third reagent to measure dissolved oxygen. The saturation chart assumes warmer water holds less oxygen, but the sun that warms the river also feeds algae that produce more. Which push moves the reading? Then the salinity meters disagreed: same spot, minutes apart. Before asking what drives dissolved oxygen, I had to know which readings to trust. This repository starts there.

### Questions
1. How much do salinity readings taken at the same site disagree, and why?
2. Relative to saturation, how much dissolved oxygen did the water hold once salinity is taken into account?
3. Does the same saturation issue appear across the whole program, and in every year?
4. How does dissolved oxygen depend on temperature and salinity, and does that match what oxygen solubility predicts?

### Data
`data/ditl_2026-10-06_east_river.csv`: 18 measurements (6 groups × 3 trials) of salinity, water temperature, pH, turbidity, and dissolved oxygen, taken at one East River site on October 6, 2026, between 10:34 and 12:30. Group names are replaced with letters A–F. Values are transcribed as recorded; only formats were standardized (units removed, times written as HH:MM).

`data/estuary_2020_2025.csv`: Lamont-Doherty Earth Observatory's compiled Day in the Life data for 2020–2025, combined by `notebooks/04_estuary_2020_2025.ipynb` from the public spreadsheets (486 site records). Salinity is matched to each site by river and river mile.

### Findings
**Salinity** ([notebook](notebooks/01_salinity_by_group.ipynb)): Readings within a group mostly agree, but groups fall into two levels, about 26 ppt and 28–29 ppt. Groups B and F measured back to back yet differ by 2–3 ppt, which points to the meters or how they were read rather than the water itself. One reading (36 ppt) is saltier than the open ocean and was treated as an outlier.

**Dissolved oxygen, my class** ([notebook](notebooks/02_dissolved_oxygen.ipynb)): The saturation values the groups reported match a freshwater saturation table. Correcting for salinity raises saturation by about 15 percentage points, to roughly 100–117%; given the test kit's whole-number resolution, the water was approximately saturated.

**Estuary-wide, 2020–2025** ([2025 notebook](notebooks/03_estuary_2025.ipynb), [six-year notebook](notebooks/04_estuary_2020_2025.ipynb)): At salty sites (above 10 ppt), 73 of 100 reported values fall within 5 points of a freshwater calculation. Against the salinity-corrected value, they run low every year, by a median of 7.8 to 13.6 points. At freshwater sites (below 1 ppt, 65 readings), the median gap is 0.2 to 2.8 points.

**What drives dissolved oxygen** ([notebook](notebooks/05_oxygen_regression.ipynb)): Holding temperature fixed, dissolved oxygen falls 0.055 ppm per ppt of salinity (95% CI −0.080 to −0.031), close to the 0.053 that oxygen solubility predicts. On average the water was about 93% saturated. With the freshwater chart, saturation appears to fall with salinity, as if salty water were more oxygen-starved; with the salinity-corrected calculation, that trend disappears (−0.02 points per ppt, 95% CI −0.30 to +0.25).

### Limitations
- My class's data: one site on one day; some values appear to be shared across groups, so the 18 readings are not all independent. With this data alone, measurement error cannot be separated from tidal change.
- Estuary-wide data: collected by many student groups with different equipment; salinity is matched by river mile rather than measured alongside each oxygen reading; three river miles are parsed incorrectly (none at a salty site).
- The regression explains about 10% of the variation (R² = 0.098). The temperature effect is weaker than solubility predicts, likely because each sampling day covers a narrow temperature range. Year-by-year coefficients vary widely, and salty sites cluster near the harbor, so salinity may stand in for other site differences.
- Most salinity meters and DO kits read only whole numbers.

### Next steps
- Share the salinity correction with my teacher and the program organizers.
- Add year-round NYC DEP Harbor Water Quality data to test the temperature effect over a wider range.

## Author Contributions & Workflow

- **Fieldwork & Original Research Design:** I conducted the October 6 field sampling at East River Mile 6, formulated the research questions, collected the class dataset, and took the site photographs. I also personally wrote all the code in this repository.
- **Analytical Framework:** The five-step analytical framework—including dataset selection and statistical methods—was designed on December 3 when restructuring the report (which corresponds to Part 1 of the project website). The Jupyter notebooks were recomputed following this structure.
- **Repository & Documentation Update (PR #1, Dec 11):** As recorded in the commit history, Claude assisted with consolidating my paper, new data, and site photos onto GitHub, as well as reviewing and explaining my code during development.

## References
- Chewy. (n.d.). *Coralife Deep Six aquarium hydrometer*. https://www.chewy.com/coralife-deep-six-aquarium-hydrometer/dp/228988
- Lamont-Doherty Earth Observatory. (n.d.-a). *A Day in the Life of the Hudson & Harbor: Cumulative data, 2020–2025* [Data set]. Columbia University. https://www.ldeo.columbia.edu/edu/k12/snapshotday/
- Lamont-Doherty Earth Observatory. (n.d.-b). [*Interpreting your data* (answer key)](https://www.ldeo.columbia.edu/edu/k12/snapshotday/activities/InterpretingYourDataANS.pdf). Columbia University.
- National Ocean Service. (n.d.-a). *Classifying estuaries: By water circulation*. NOAA. https://oceanservice.noaa.gov/education/tutorial_estuaries/est05_circulation.html
- National Ocean Service. (n.d.-b). *Monitoring estuaries*. NOAA. https://oceanservice.noaa.gov/education/tutorial_estuaries/est10_monitor.html
- Ren, Z., Li, J., Yuan, H., Ai, C., He, H., & Qin, K. (2024). Study on the phase behavior simulation method of high-salinity reservoirs. *ACS Omega, 9*(18), 20176–20184. https://doi.org/10.1021/acsomega.4c00223
- Weiss, R. F. (1970). The solubility of nitrogen, oxygen and argon in water and seawater. *Deep-Sea Research*, 17, 721–735.
