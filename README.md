# PepsiCo: Production Downtime and Line Productivity

![Dashboard cover](screenshots/00-dashboard-cover.jpg)

A Power BI dashboard built as the graduation project of the DEPI data analysis track, December 2026.

The question: a soft-drinks plant runs every day, and every time a machine stops or an operator needs extra time to set it up, the plant loses output, delivers late and carries extra cost. Management could not see where that time actually goes. This project turns two years of production records into a dashboard that shows how much downtime there is, what causes it, which products and plants are hit, and what the lost minutes cost in money.

**Headline:** 35.9% of run time lost to downtime against a 24.3% goal, 45,511 downtime minutes out of 126,729, and EGP 3.05M of margin lost.

## The data

Two tables, one row per batch and one row per batch and cause:

| Table | Grain | Rows |
| --- | --- | --- |
| Line productivity | one row per batch | 1,239 |
| Line downtime | one row per batch and downtime cause | 2,015 |

Coverage: 158 production days, 4 plants, 6 products, 4 operators, 12 downtime causes.

**An honesty note about the data.** Only 38 batches are real: the plant export from 29 August to 3 September 2024, six days of production. The other 1,201 batches (97%) are synthetic, generated to give the model and the dashboard enough volume to be tested on. Every number on this page is computed on the combined set, and the deck says the same thing on its limitations slide. What the project demonstrates is the method, end to end, and the method is built to run unchanged on real data.

## What I did (Magdy Ahmed)

My part was the data: cleaning and preparation in Power Query, the data model, and the report layout design together with the team lead.

**Cleaning and preparation in Power Query**

1. **Unpivoted the downtime table.** It arrived wide, with 12 columns, one per downtime reason, so downtime could not be summed by reason. It became one row per batch and reason: Batch, Factor, Downtime Minutes.
2. **Fixed durations for batches that cross midnight.** A batch that ends after 00:00, like batch 422148, came out with a negative or wrong duration. `Duration (min)` is calculated at source so the night shift is right, and the runtime measure applies the same rule when it sums minutes.
3. **Blank reason = 0.** Documented as an assumption rather than left silent.
4. **Merged products and plants onto the batch table on a single key.**
5. **Added a `Data Source` column, Original or Synthetic**, so every row can be filtered by where it came from, and the dashboard can be read on the 38 real batches alone.
6. **Checked for duplicates after the merge.** No batch duplicated, none lost.

**The data model.** Two fact tables with the dimensions around them, a fact constellation rather than a single star:

- Facts: `Line productivity` (one row per batch) and `Line downtime` (one row per batch and cause).
- Dimensions: `Products`, `Plants`, `Operator`, `Calendar`, `Downtime factors`, `Cost assumptions`.

See `screenshots/06-data-model.jpg` for the model view.

**Checking the work.** On the 38-batch original sample, standard time 2,470 minutes plus downtime 1,388 minutes equals 3,858 minutes elapsed, so no time goes missing between the two fact tables.

## The team

Six people, and the work was split by skill:

| Name | Role |
| --- | --- |
| Magdy Ahmed | Data cleaning and modelling; designed the dashboard's look |
| Ahmed Hesham | Measures |
| Mostafa Ramadan | Measures |
| Bassem Mamdouh | Team leader, dashboard |
| Abdelrhman Emad | Build, DAX and the story |
| Amin Mohsen | Insights |

## The dashboard

Five report pages, plus a cover and a hidden measures page used as a backup during the build.

**1. Executive Summary.** KPIs, the plant map, the Pareto of downtime causes, downtime by product and a daily trend.
![Executive summary](screenshots/01-executive-summary.jpg)

**2. Production.** How far each batch sits from the ideal time, by product and plant.
![Production](screenshots/02-production.jpg)

**3. Downtime.** Why the line stops: causes ranked, by plant and by month.
![Downtime](screenshots/03-downtime.jpg)

**4. Operators.** Downtime and repeated errors per operator, as training targets rather than blame.
![Operators](screenshots/04-operators.jpg)

**5. Cost Impact.** The lost margin by cause, and what a reduction would save.
![Cost impact](screenshots/05-cost-impact.jpg)

## Headline numbers

| Measure | Value |
| --- | --- |
| Total batches | 1,239 |
| Runtime | 126,729 minutes |
| Downtime | 45,511 minutes (35.9% of runtime) |
| Downtime goal | 24.3%, so the gap is 11.6 points |
| Average batch time | 102 minutes against an ideal of 66 (+37 overrun) |
| Downtime per batch | 36.7 minutes |
| Operator error | 53.8% of downtime minutes |
| Top cause | Machine adjustment, 10,629 minutes |
| Concentration | Three causes explain 59% of downtime |
| Cost of downtime | EGP 3.05M of margin, EGP 66.9 per minute, of which EGP 1.64M is avoidable |
| By plant | All four between 35.2% and 36.5%, so the loss is in the process, not one site |
| By product | Every product above the 24.3% goal; Root Berry highest at 40.4% |

## Recommendations

Closing the 11.6-point gap means removing about 14,700 of the 45,511 downtime minutes. The four actions below come with a reduction share each:

1. **A machine-setup checklist and training.** Machine adjustment is 10,629 minutes; the plan assumes half of it goes, about 5,300 minutes.
2. **Preventive maintenance instead of repair after failure.** Machine failure is 8,614 minutes; half assumed, about 4,300 minutes.
3. **Stage material before the shift.** Inventory shortage is 7,602 minutes; half assumed, about 3,800 minutes.
4. **A changeover protocol.** Batch change is 5,200 minutes; a quarter assumed, about 1,300 minutes.

Every share is an assumption, not a measured result, and the four are treated as non-overlapping. The arithmetic was done in a Python notebook outside the dashboard, so the estimate is a plan, not a page in the report.

One finding worth stating: adding operators would not move the number. All four sit within 4.7 minutes per batch of each other and repeat the same errors, so the fix is the procedure.

## What is in this repository

| Path | What it is |
| --- | --- |
| `Pepsico.pbix` | The Power BI report and data model |
| `presentation/PepsiCo_Motion.pptx` | The team presentation, 42 slides |
| `presentation/PepsiCo_Motion.pdf` | The same deck as PDF, for reading without PowerPoint |
| `video/pepsico-downtime-walkthrough.mp4` | A 2.5-minute recorded walkthrough of the team deck |
| `video/dashboard-walkthrough.mp4` | A 1:52 screen recording of the dashboard itself, page by page, in Power BI Desktop |
| `screenshots/` | The five report pages, the dashboard cover and the model view |

**Opening the report:** the `.pbix` needs Power BI Desktop, which is free. Open the file and the report pages, the model and the Power Query steps are all there. The animated page backgrounds are stored inside the file, so it is about 31 MB.

## Limitations

- 97% of the batches are synthetic. The method works on real data; the figures describe the combined set.
- The savings estimate lives in a Python notebook, not in the report.
- Deployment is a plan: publish, scheduled refresh and sharing were never tried.
- The cost uses price and margin assumptions held in a `Cost assumptions` table, and the 24.3% goal is fixed in the model.

## Tools

Power BI Desktop (Power Query, DAX, report design), Python for the estimate, PowerPoint for the deck.
