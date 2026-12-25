# Which deep Tube line should London cool first?

**On temperature alone, the Victoria line.** In 2013 it was only the fifth hottest of the seven deep Tube lines. By 2024 it was the hottest, in every month of the year.

![Yearly average temperature on each deep Tube line, 2013 to 2024. Victoria rises from 21.9 to 28.2 °C.](figures/yearly-temperature-by-line-1.png)

## What the data shows

- **Victoria is 6.3 °C hotter than it was.** Its platforms averaged 21.9 °C in 2013 and 28.2 °C in 2024.
- **No other line is warming this fast.** Victoria gains about 1 °C every two years. Northern may be warming slowly, and the other five lines show no clear change.
- **It has the most very hot months.** From 2022 to 2024, Victoria had 11 months at 30 °C or above. Central had 5 and Bakerloo had 1.

| Line | 2013 | 2024 | Change |
|---|---|---|---|
| **Victoria** | **21.9 °C** | **28.2 °C** | **+6.3 °C** |
| Central | 25.0 °C | 26.8 °C | +1.8 °C |
| Bakerloo | 25.5 °C | 26.4 °C | +0.9 °C |

*The three hottest lines in 2024. All seven are in the [full report](analysis.md#results).*

## What I would do next

I would start with Victoria because it stands out from every other line: it is the hottest now, and the only one with a clear and fast rise. Before spending money, I would do two things:

1. **Check how well the existing cooling works.** TfL's [data page](https://data.london.gov.uk/dataset/london-underground-average-monthly-temperatures-epr8d) lists cooling work already done on Victoria, yet it was still the hottest line in 2024. Find out what that work achieved before paying for more of it.
2. **Compare passenger numbers and cooling costs** for Victoria, Central and Bakerloo. Either could change the order.

## What the data can't tell us

- **The worst days.** Each figure is a monthly average for the evening rush hour, so single days can be hotter.
- **How hot the trains are.** The temperatures are from platforms, not carriages.
- **Why Victoria warmed.** The data shows what happened, not the cause.
- **The full decision.** Cost, passenger numbers and engineering limits matter too, and they aren't in this data.

## How I worked it out

1. **Checked the data** for gaps, repeats and impossible temperatures. There were none.
2. **Averaged each year**, so that summers and winters balance out and one long hot spell doesn't count many times.
3. **Measured how fast each line warmed**, by fitting a straight line through its yearly averages (linear regression), with a likely range for each result (95% confidence interval).
4. **Tested whether Victoria is really different** or whether the gap could be luck (an interaction test). Luck is very unlikely.

Made with R, tidyverse and R Markdown.

## What's in this repository

| File | What it is |
|---|---|
| [`analysis.md`](analysis.md) | The full report, readable here on GitHub |
| [`analysis.Rmd`](analysis.Rmd) | The code that makes the report |
| [`data/`](data/) | TfL's file and a guide to its columns |
| [`figures/`](figures/) | The charts |

To run it yourself, install R with the `tidyverse` and `rmarkdown` packages, then run `rmarkdown::render("analysis.Rmd")`.

## Credits

**Data:** Transport for London, [London Underground average monthly temperatures](https://data.london.gov.uk/dataset/london-underground-average-monthly-temperatures-epr8d), London Datastore. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

**AI:** Claude, an AI assistant, wrote the code and drafted the text under my direction. I reviewed the results and decided the recommendation.

**Licence:** MIT for the code and text. The data keeps its own licence.
