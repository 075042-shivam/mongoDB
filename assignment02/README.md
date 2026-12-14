# Assignment 2 · Bank marketing
Shivam Bajpai · 075042 · Individual submission

Run the standalone JS using RUN_IN_COMPASS.txt. It embeds the full source CSV and performs all processing through mongosh and MongoDB. No prior import is required.

## Evidence and scope
S. Moro, P. Rita and P. Cortez, [Bank Marketing](https://doi.org/10.24432/C5K306), UCI, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See also Moro, Laureano and Cortez (2011), Using Data Mining for Bank Direct Marketing, ESM 2011. Source archive bank.zip contains bank-full.csv, included unchanged. The analysis uses the full Portuguese bank sample from May 2008 to November 2010. One document describes a campaign record with the final outcome and number of calls. A row is neither an individual call nor a guaranteed distinct person.

## Model and preparation
One flat campaigns collection keeps counts and outcomes together. There is no customer identifier for a reliable join. Read the semicolon CSV, verify the month/day as a possible calendar combination and project only the following required fields. Row-level year is unavailable. No date trend is inferred.

|Input|Stored field|Definition and valid domain|
|---|---|---|
|File order|_id|Integer 1–45,211, a technical row identifier|
|poutcome|prior|String success, failure, other or unknown for the prior campaign|
|campaign|calls|Positive integer contacts including the final call|
|y|yes|Integer 1 for subscription, 0 for no|

No nulls allowed. All 45,211 rows pass. No blank cells, exact duplicate rows or invalid selected fields. Identical projected combinations can be different clients. Retain 36,959 unknown prior outcomes separately. Keep the maximum of 63 calls as a valid recorded count, grouped into 6+ to avoid ranking rare exact counts. No verified call limit exists in the source.

## B1 · Which previous outcome deserves a follow-up test?
The CRM manager needs a segment for a controlled outreach trial. In all records above, group by prior outcome, count rows, sum yes and calls, retain groups with 500+ records, compute 100 × subscriptions / records, then sort descending. The floor limits a single changed outcome to 0.2 percentage points. It does not guarantee independence.

|Prior outcome|Subscriptions / records|Rate|
|---|---:|---:|
|Success|978 / 1,511|64.73%|
|Other|307 / 1,840|16.68%|
|Failure|618 / 4,901|12.61%|
|Unknown|3,386 / 36,959|9.16%|

Trial tailored follow-up among eligible prior successes with a random holdout. The unknown group contributes the most subscriptions by count. Dropping it would remove much of the portfolio. Customer selection may explain rate differences.

## B2 · When should supervisors review repeated calls?
The contact centre lead needs a review point for workload. Use the same period and population. B2.json groups by call count using $switch before applying the same rate and floor. Bands distinguish first contacts, short retries, extended retries and intensive follow-up. No band is excluded.

|Calls per record|Subscriptions / records|Rate|Calls|
|---|---:|---:|---:|
|1|2,561 / 17,544|14.60%|17,544|
|2–3|2,019 / 18,026|11.20%|41,573|
|4–5|456 / 5,286|8.63%|22,908|
|6+|253 / 4,355|5.81%|42,931|

The 6+ group accounts for 34.4% of 124,956 contacts and 4.8% of subscriptions. Test a supervisor review before call six and measure incremental subscriptions per staff hour. Early successes can end calls, so these figures cannot estimate the effect of an extra call. No per-call outcome or cost is available.

Each pipeline reproduces 5,289 subscriptions from 45,211 records (11.70%). Independent Python checks match every group count, subscription sum and contact total. See Evidence/results.json and audit.json, Data/campaigns_clean.json and Compass/B1.json and B2.json.


## Collection design and execution
campaigns_raw preserves all 17 original CSV fields as strings with a unique source-row _id. campaigns projects and converts the four required analytical fields. No field is imputed. validation_log records blank counts, duplicate checks, retained rows and controls. results stores B1 and B2 outputs. A row ID is technical and cannot support a customer join. Embedded grouped output in results is reporting evidence, not a source entity.

The script checks the 17-field record width, source row count, complete-row uniqueness, blank cells, selected value domains and a valid month/day combination. Dates lack the year at row level, so there is no reliable year/month trend. Unknown prior outcomes remain a valid category. Fields excluded from this analysis are preserved in raw data but are not claimed to have passed every possible business validation. In particular, negative balance values can be meaningful and are not deleted.

Each pipeline groups first, applies a 500-record floor, calculates a pooled percentage then sorts. Every group passes the floor. This is a chosen reporting threshold. The script independently recomputes group membership, numerator, denominator and contact total from the cleaned source. Both questions reconcile to 45,211 records and 5,289 subscriptions. Total contacts = 124,956. All checks run again on a second execution.

## Files and submission
Data/bank-full.csv is the unchanged original file. Data/campaigns_clean.json contains 45,211 prepared documents for the campaigns collection. The main JS embeds the original CSV, so faculty can load the single script without locating another file. Keep the CSV in your submission for source traceability. Do not import raw CSV with inferred types and assume it matches the script's projection.

For a visual Compass demonstration, select campaigns > Aggregations > Text and paste Compass/B1.json, B2.json or Totals.json. These are pipeline arrays, not collection imports. The results collection stores exact outputs in MongoDB. Evidence/ contains benchmark outputs and an execution transcript.

Submit the executable and supporting evidence according to faculty's instructions. Retain source attribution, problem statements, preparation, outputs, inference, limitations and README. No dashboard is required for this individual assignment.

Source attribution — S. Moro, P. Rita and P. Cortez, UCI Bank Marketing, DOI 10.24432/C5K306, CC BY 4.0. The source CSV is unchanged. The four-field projection, aggregations and documentation are adaptations. Include the original study citation recorded above.

AI disclosure — ChatGPT helped write and test MongoDB code, explain outputs and prepare documentation. The student must understand and defend the work.

## Run in Compass
1. Download and extract the repository. Connect Compass to your Atlas cluster with read/write access to `bdma_075042_assignment2`.
2. Open **MongoDB Shell** in Compass. Run the command below, replacing the path with the absolute path on your computer. The script loads the raw data, prepares the clean collection, runs B1 and B2, and reconciles their outputs, in that order.

   ```javascript
   load("C:/DBMS/mongoDB/assignment02/Shivam_075042_Assignment2.js")
   ```
3. Look for **PASS**, refresh Compass and open the database. Use [B1](Compass/B1.json), [B2](Compass/B2.json) and [control totals](Compass/Totals.json) in the Aggregations tab of the **campaigns** collection to inspect the calculations individually.

[Source data](Data/bank-full.csv) · [Cleaning evidence](Evidence/audit.json) · [Numerical results](Evidence/results.json) · [Faculty brief](https://adityadua.com/BDMA/assignments.html#assignment2)
