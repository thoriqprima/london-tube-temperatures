# Data

**File:** `lu-average-monthly-temperatures-2013-2024.csv`

**Source:** Transport for London, [London Underground average monthly temperatures](https://data.london.gov.uk/dataset/london-underground-average-monthly-temperatures-epr8d), London Datastore. Downloaded on 25 December 2026. The file name was shortened; the contents are unchanged (MD5 `fc29963c95c96c88115a5777b9626c98`).

**Licence:** Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). The MIT licence in this repository covers the code and text, not this file.

**What it measures:** the average platform temperature in the evening rush hour, for each month. TfL records it with sensors on the platforms.

## Column guide

One row per month, 144 rows, January 2013 to December 2024.

| Column | Meaning | Unit |
|---|---|---|
| `Year` | Calendar year, 2013 to 2024 | year |
| `Month` | Month name in English | – |
| `Bakerloo`, `Central`, `Jubilee`, `Northern`, `Piccadilly`, `Victoria`, `Waterloo_and_City` | Average evening rush hour temperature on that deep Tube line's platforms | °C |
| `Sub-surface_lines` | One combined figure for the Circle, District, Hammersmith & City and Metropolitan lines. Not used in this analysis | °C |

## Things to know

- The file has three empty columns at the end of every row. The analysis drops them.
- Values for 2013, 2014 and 2024 have one decimal place; 2015 to 2023 have two.
