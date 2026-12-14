# NYC Music Map: Park Concerts and "Loud Music/Party" Complaints

**CSCI-UA 381 — Programming Tools for the Data Scientist — Final Project**

Music shows up in New York in two very different ways: as concerts the city lists in its parks, and as "Loud Music/Party" complaints people file through 311. This project puts the two side by side for 2016–2018 to see where and when each one happens, and whether places with more park concerts see more or fewer complaints. A final section looks at how loud-music complaints changed during COVID-19 and what that says about 311 data.

> Data downloading, cleaning, all analyses and both notebooks are done and run from start to finish, and the results below come from the full run. Possible extensions (extra controls) are listed under Next steps.



## Research questions

1. Where do park concerts and loud-music complaints cluster (borough and zip code area)?
2. When do they happen (hour, day of week, month)?
3. Do areas with more park concerts have more or fewer complaints per resident? Do complaints go up near a concert on the day of the concert?
4. Can we group areas into types based on their music activity (k-means clustering)?
5. Can we predict each area's monthly complaint count, and do park concerts help the prediction (count regression)?
6. How did loud-music complaints change during COVID-19 (2016–2021), and was the change the same in every borough?

## Data

All data is from NYC Open Data and is downloaded by `init.ipynb`, so nothing large is stored in this repository.

|File in data|Dataset|ID|Used for|
|-|-|-|-|
|311\_loud\_music\_2016.csv - \_2018.csv|311 Service Requests from 2010 to 2019|76ig-c548|Every "Loud Music/Party" complaint: time, zip code, borough, coordinates|
|parks\_events.csv|NYC Parks Events Listing – Event Listing|fudw-fgrp|Event title, date and start time, 2016–2018|
|parks\_event\_categories.csv|NYC Parks Events Listing – Event Categories|xtsw-fqvh|Identifying concerts|
|parks\_event\_locations.csv|NYC Parks Events Listing – Event Locations|cpcm-i88g|Concert coordinates, zip code, borough|
|zip\_population.csv|Modified Zip Code Tabulation Areas (MODZCTA)|pri4-ifjk|Population of each zip code area|
|311\_loud\_music\_2019\_dates.csv|311 Service Requests from 2010 to 2019|76ig-c548|Date and borough of every 2019 "Loud Music/Party" complaint (COVID section)|
|311\_monthly\_2016\_2019.csv|Built by `init.ipynb` from the four files above|–|Monthly complaint counts by borough (COVID section)|
|311\_monthly\_2020\_2021.csv|311 Service Requests from 2010 to Present|erm2-nwe9|Monthly complaint counts by borough (COVID section)|

### 

### Why 2016–2018?

The Parks Events Listing is published through December 2019, but we found that it effectively stops being updated at the end of 2018. Each of 2016–2018 has about 11,900–13,600 events, including 436–575 concerts per year. 2019 has only 752 events, almost all in the first half of the year, and **none of them are concerts** (we checked both the category tags and the event titles). Using 2019 would leave the regression's test year without any park concerts, so instead we used the last three complete years.



### Identifying and placing concerts

* An event counts as a concert if it has the category "Concerts" or "Free Summer Concerts": 1510 concerts in 2016–2018 (499, 436 and 575 per year), giving about 1,560 concert event locations (as some concerts are held at more than one location).
* About a third of concert locations have no zip code, but they all have coordinates. So, we filled the zip code from nearby 311 complaints.
* Zip codes are mapped to "MODZCTA" areas.



## How to run

Run the two notebooks in this order:

1. **init.ipynb:** Downloads all the data into data and checks that it loads (several minutes the first time, mostly the three 311 files). Files that are already there are skipped.
2. **analysis.ipynb:** Cleans the data and runs the full analysis. If the data hasn't been downloaded yet, it stops with a message telling you to run `init.ipynb` first.

All random steps use a fixed seed (`SEED = 42`), so results are identical on every run.



Repository structure
├── init.ipynb             # downloads and loads the data
├── analysis.ipynb         # cleaning and full analysis
├── requirements.txt       # Python packages
├── README.md
├── .gitignore             # keeps the data/ folder out of the repository
└── data/                  # created by init.ipynb. Storage for extracted files.



What we did

|Notebook and section|Work|
|-|-|
|init.ipynb|Download all datasets through the NYC Open Data API (with retries on server errors) and load them.|
|analysis.ipynb <br />3. Cleaning|Map zip codes to MODZCTA areas and drops areas under 1,000 residents from per-resident analyses.  Keeps only "Loud Music/Party" complaints, removes duplicates, cleans zip codes, and fills missing boroughs|
|4. Where|Scatter map of complaints and concerts; borough and area comparisons as raw counts and per 1,000 residents.|
|5. When|Hour, weekday and month charts for both datasets.|
|6. Panel|One row per area per month (36 months) with complaints, concerts, population and season.|
|7a. Area comparison|One way ANOVA comparing the (log) complaint rate of areas with no concerts, up to 5 a year, and more than 5 a year, with a normality check of each group.|
|7b. Concert days|For each concert location and day, complaints within 500m are compared with the same weekday 1 and 2 weeks before and after at the same location. This is repeated at 1 km and for evening concerts only. Applied a one sample t-test on each location's average difference (H0: concert days are like normal days).|
|8. Clustering|k-means on five standardized area features (complaint rate, park concerts, weekend, night and summer share of complaints). Optimal k is chosen by silhouette score with the elbow plot as a sort of reference check. Each cluster is given a plain-language name from its profile, shown in the table, heatmap and map.|
|9. Regression|Three models predict each area's monthly complaints: two negative binomial regressions and a random forest. Trained on 2016–2017, tested on 2018, compared against a baseline (each area's same-month average). Each model is fitted with and without park concerts, and we compare the test error (MAE and RMSE).|
|10. COVID-19|Citywide monthly complaints for 2016–2021, and each borough's yearly totals with the change from 2019 to 2020. Raw counts, as each borough is compared only with itself.|

### 

### Anushri's Proposal feedback



|TA comment|What we did|
|-|-|
|Complaint counts depend on population and on who calls 311|Complaints are reported per 1,000 residents, and population is an offset in the regression.|
|Most zip codes have few or no park events in a month|We compared each concert day with similar non-concert days at the same location, instead of comparing whole areas.|
|Use a count model, a time-based split and a simple baseline|We used negative binomial models, with a random forest for comparison (all trained on 2016–2017 data and tested on 2018). Each model was compared against a simple same-month baseline (as advised) and fitted both with and without park concerts, to see whether adding concerts lowers the test error.|
|Present findings as associations; be careful with enforcement advice|All findings are worded as associations|

### 

### Checking that the methods work

Before running on the real data, we tested the analysis on data where we knew the right answer:

* **Concert-day comparison:** On complaint data with no link to the concerts, the t-test correctly found no difference (p = 0.53, 0.77 and 0.60 for the three versions). After deliberately planting 1 extra complaint at every concert location on each concert day, it detected the increase clearly (p < 0.001).
* **Regression:** After planting a concert effect in the data, adding concerts lowered the test error of all three models. On the no link data, adding concerts did not help (the change in error was close to zero), as it should be. However, the area + month model's concert coefficient still suggested an effect (incident rate ratio was around 0.92), because concerts are concentrated in summer in particular areas. So we judge concerts by the test error and the concert-day comparison, not by the coefficient. We also found that this model only benefits when the effect has the shape it assumes (concerts multiplying an area's complaints), while the random forest picks up either shape.



## Results

From the full run on 2016–2018 data: 689,519 loud-music complaints (222,003 / 240,002 / 227,514 per year) and 1,557 park concert event-locations. All across 177 zip code areas with at least 1,000 residents.



### 1\. Where

|Borough|Complaints (2016–2018)|Complaints per 1,000 residents per year|Park concerts|
|-|-|-|-|
|Manhattan|193,849|**39.8**|**837**|
|Bronx|151,716|35.1|189|
|Brooklyn|205,504|26.3|207|
|Queens|121,398|17.6|222|
|Staten Island|17,052|12.0|102|

* Brooklyn has the most complaints, but Manhattan has the highest rate per resident, closely followed by the Bronx. We had expected the Bronx to be highest, though the gap between the two is quite small.
* Manhattan has more than half of all park concerts (837 of 1,557).
* Eight areas are in the top 15 both by raw count and per resident: 10031, 10032, 10033, 10034 and 10040 (upper Manhattan), 10468 (Bronx), and 11216 and 11237 (Brooklyn). These are places of interest as complaints are high, but it is not because many people live there.



### 2\. When

* Complaints are a late-night, weekend problem**:** 58% are made between 10 pm and 4 am, 55% on Saturday or Sunday, and 33% in June–August.
* Park concerts are mostly daytime and summer events: 62% start before 6 pm, and 69% take place in June–August.
* So the two overlap in season but mostly not in time of day.



### 3\. Do places with more park concerts have more or fewer complaints?

* Across all areas, more concerts come with higher complaint rates. Areas with no concerts have a median of 14.7 complaints per 1,000 residents per year, compared with 25.5 for areas with up to 5 concerts a year and 30.1 for areas with more than 5 (one way ANOVA on the log rate: F = 11.97, p < 0.0001).
* But on the day of a concert, complaints nearby don't go up. Comparing 1,128 concert days at 328 locations with the same weekday 1 and 2 weeks before and after:

|Comparison|Concert days (avg complaints)|Control days (avg)|Change|t-test p|
|-|-|-|-|-|
|Within 500 m|2.27|2.24|+1.4%|0.19|
|Within 1 km|8.52|8.57|−0.6%|0.23|
|Evening concerts (6 pm+), 500 m|1.68|1.63|+2.9%|0.18|

None of the differences are statistically significant. The area-level link most likely reflects where concerts are held (dense neighborhoods with many parks, which also have many complaints).



### 4\. Clusters

K-means grouped 176 areas into 4 clusters (with the highest silhouette score being 0.238). The scores for k = 2 to 4 were very close (0.23–0.24), so the clusters here are only loosely separated and should be read as vague tendencies.

|Cluster|Name|Areas|Median complaints per 1,000 per year|Concerts per year (avg)|Weekend share|Night share|Summer share|Main borough|
|-|-|-|-|-|-|-|-|-|
|0|**Park-concert hubs**|13|25.9|**18.9**|0.43|0.42|0.26|Manhattan|
|1|**Quiet areas**|45|**8.2**|0.5|0.52|0.59|0.28|Queens|
|2|**Summer-weekend party areas**|50|16.3|1.1|**0.65**|**0.61**|**0.43**|Queens|
|3|**Year-round complaint hotspots**|68|**36.0**|2.9|0.52|0.57|0.32|Manhattan|

* **Park-concert hubs:** far more park concerts than any other group. Complaints are moderate and less tied to nights, weekends and summer, so they are spread more evenly through the week and year.
* **Quiet areas:** the fewest complaints and almost no park concerts, with close-to-average timing.
* **Summer-weekend party areas:** moderate complaints and few concerts, but the highest weekend, night and summer shares. Complaints bunch into warm weekend nights.
* **Year-round complaint hotspots:** the most complaints, with only a few concerts and close-to-average timing, so the noise is steady rather than seasonal.
* The cluster with the most park concerts (Park-concert hubs) is not the one with the most complaints (Year-round complaint hotspots), which fits the finding in section 3 that concerts don't add complaints.

### 

### 5\. Predicting monthly complaints (trained on 2016–2017, tested on 2018)

The counts are strongly over-dispersed (Poisson dispersion ratio 57.6), so negative binomial models were more appropriate to utilize.

|Model|MAE without concerts|MAE with concerts|Change|
|-|-|-|-|
|Baseline: area's same-month average|23.9|–|–|
|Model 1: negative binomial, borough + season|59.9|59.8|−0.11|
|Model 2: negative binomial, area + month|26.7|26.5|−0.14|
|Model 3: random forest|**23.6**|23.8|+0.15|



* The random forest is the best model, but it only just beats the simple baseline. Knowing an area's past level and the time of year explains most of what can be predicted.
* Adding park concerts changes the error by less than 1% in every model, so concerts didn't help predict monthly complaints once place and season were known.
* The two negative binomial models even disagree on the direction of the concert association (incidence rate ratio 1.09 vs 0.93), which shows how easily it is confounded by where and when concerts happen (as warned by Anushri).



### 6\. COVID-19: 2016–2021

|Borough|2019|2020|Change 2019→2020|2021|Change 2019→2021|
|-|-|-|-|-|-|
|Bronx|60,680|185,579|**+206%**|148,047|+144%|
|Manhattan|68,365|121,027|+77%|116,433|+70%|
|Queens|47,695|82,053|+72%|79,527|+67%|
|Staten Island|6,161|10,037|+63%|8,832|+43%|
|Brooklyn|76,757|112,369|+46%|108,789|+42%|
|**Citywide**|**259,658**|**511,065**|**+97%**|**461,628**|**+78%**|

* Before 2020 the same seasonal pattern repeats every year: the low point is always February (about 11,000–12,600 a month) and the peak is June or July (about 26,000–36,000).
* In 2020, complaints rose only slightly in March and April (about 17,300 and 20,300), then jumped in May (48,600) as the weather warmed during the lockdown. They peaked in August 2020 at 77,064, more than twice the busiest earlier month (June 2019, 36,343).
* Complaints nearly doubled citywide from 2019 to 2020, and 2021 stayed far above 2019. The seasonal pattern came back in 2021 but at a much higher level: even its peak (July 2021, 61,549) is well above any pre-2020 month.
* The rise was very uneven. The Bronx tripled and went from 23% of the city's complaints in 2019 to 36% in 2020, overtaking Brooklyn and Manhattan. Brooklyn had the most complaints before the pandemic but the smallest increase.
* This is a reminder that 311 counts measure reporting as well as noise. More people at home, fewer other things to call about, and changes in who chose to call 311 all affect the counts, so the jump should not be read as an exact measure of how much louder the city got.



### Conclusion

Park concerts take place where complaints are already common, but we find no sign that they add complaints: not on the day of the concert, and not in predicting monthly complaints. On the other hand, loud music complaints follow their own late-night, weekend rhythm, mostly unrelated to the city's park concert schedule. The COVID-19 years show how much that rhythm depends on how people live and what they report: complaints nearly doubled in 2020, most of all in the Bronx, without any park concerts behind the change.



## Limitations

* The Parks events listing stops being updated after 2018, so the concert analysis can't cover recent years.
* Concerts are identified by category tags only; untagged music events are missed.
* About a third of concert zip codes are filled from nearby complaints, which can pick a neighboring zip code near a boundary (could be less reliable and wouldn't even know).
* Zip codes and MODZCTA areas don't match exactly
* Complaint locations are reported by callers
* Population estimates are for a single period, not for each year.
* The 2016–2019 and 2020–2021 complaint counts come from two different 311 datasets (the city moved older records to a separate dataset), so small differences in how they were processed are possible.
* The COVID section's monthly counts are not deduplicated or cleaned like the main analysis, so its 2016–2018 totals are slightly higher (223,889 / 241,801 / 229,086 vs. 222,003 / 240,002 / 227,514, under 1% apart).



## Next steps

1. See if feasible to add weather (daily temperature and rain from NOAA) and holidays as controls, since both raise complaints and coincide with concerts.
2. Use a finer time window in the concert-day comparison (complaints in the hours after a concert starts).
3. To reduce confounding, let each area have its own seasonal pattern in the regression.



## Team contributions

|Member|Contributions|
|-|-|
|*Andrew Ma*|*GitHub setup, locating data sources, downloading and loading code (`init.ipynb`), commented amendments to analysis portion, COVID-19 extension (monthly 2016–2021 complaint downloads in `init.ipynb`, section 10 of `analysis.ipynb`, and its README results and limitations), cluster names, and updating the README with the full-run results*|
|*Ryan Lee*|*Wrote up initial Analysis notebook and Readme.MD document*|

Use of AI tools: Used to help debug parts of the analysis code and documentation (helped a lot with choosing more complex analysis such as the negative binomial, as had minimal experience with this and had trouble choosing regressions that worked). Though, we initially wrote, reviewed, ran, and checked all code and results ourselves before pushing.

