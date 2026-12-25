Which deep Tube line should London cool first?
================
Thoriq Dewantara
December 2026

- [Introduction](#introduction)
- [Data loading](#data-loading)
- [Data dictionary](#data-dictionary)
- [Data preparation](#data-preparation)
- [Data integrity checks](#data-integrity-checks)
- [Analysis](#analysis)
  - [Setup: one chart design](#setup-one-chart-design)
  - [Question 1: Which line is hottest
    now?](#question-1-which-line-is-hottest-now)
  - [Question 2: How has each line changed since
    2013?](#question-2-how-has-each-line-changed-since-2013)
  - [Question 3: Is Victoria’s rise real, and is it
    different?](#question-3-is-victorias-rise-real-and-is-it-different)
- [Results](#results)
  - [Victoria has overtaken every other
    line](#victoria-has-overtaken-every-other-line)
  - [It is the hottest line all year
    round](#it-is-the-hottest-line-all-year-round)
  - [The rise is real, and no other line matches
    it](#the-rise-is-real-and-no-other-line-matches-it)
- [Recommendation](#recommendation)
- [Limits](#limits)

# Introduction

Some London Underground platforms get very hot. If only one deep Tube
line can be cooled first, which should it be? This report answers that
with 12 years of public temperature records from Transport for London
(TfL).

**The short answer: on temperature alone, the Victoria line.** It was
the fifth hottest of the seven deep lines in 2013 and the hottest in
2024.

The report asks three questions:

1.  Which line is hottest now?
2.  How has each line changed since 2013?
3.  Is Victoria’s rise real, and is it different from the other lines?

If you only want the answers, go straight to [Results](#results). The
sections before it show the code and every check.

**Statistics words used here, in plain English**

| Word | What it means |
|----|----|
| Trend | How much a line warms or cools per year, on average |
| 95% confidence interval (CI) | A range of likely values. If the study could be repeated many times, about 95 in 100 of these ranges would contain the true value |
| *p*-value | How often a result this strong would appear if nothing were really going on. Below .001 means less than once in 1,000 times |
| Model | A simple line or formula that summarises the data |

# Data loading

``` r
# Read TfL's file and check the size and column types.
raw <- read_csv("data/lu-average-monthly-temperatures-2013-2024.csv")
str(raw, give.attr = FALSE)
```

    ## spc_tbl_ [144 × 13] (S3: spec_tbl_df/tbl_df/tbl/data.frame)
    ##  $ Year             : num [1:144] 2013 2013 2013 2013 2013 ...
    ##  $ Month            : chr [1:144] "January" "February" "March" "April" ...
    ##  $ Bakerloo         : num [1:144] 21.7 21.5 21.7 23.4 25.4 27 29.7 29.9 28.9 27.9 ...
    ##  $ Central          : num [1:144] 21 21 20.9 22.8 24.7 26.7 30 30 28.2 27.1 ...
    ##  $ Jubilee          : num [1:144] 16.4 17.9 18.2 20.3 21.9 23.1 26.3 26.1 24.5 23.1 ...
    ##  $ Northern         : num [1:144] 19.5 19.8 20 21.4 22.9 23.7 25.9 26.2 25.1 24.2 ...
    ##  $ Piccadilly       : num [1:144] 19.3 19 18.7 20.3 22.4 24.2 27.5 27.4 26.1 25.1 ...
    ##  $ Victoria         : num [1:144] 18.4 18.3 17.7 19.6 21.5 23.3 26.5 26.6 25.1 24.1 ...
    ##  $ Waterloo_and_City: num [1:144] 16.4 17.1 16.7 18.4 20.3 22.1 24.9 25.1 23.8 23.1 ...
    ##  $ Sub-surface_lines: num [1:144] 11.9 11.3 11.4 15.3 18.3 21.3 26.3 25.3 22.4 20.4 ...
    ##  $ ...11            : logi [1:144] NA NA NA NA NA NA ...
    ##  $ ...12            : logi [1:144] NA NA NA NA NA NA ...
    ##  $ ...13            : logi [1:144] NA NA NA NA NA NA ...

``` r
# The file has 144 rows (one per month) and 13 columns.
# The last three columns are empty, so they are dropped in Data preparation.
```

# Data dictionary

Each row of TfL’s file is one month, from January 2013 to December 2024.

| Variable | Description |
|----|----|
| `Year` | Year of the reading |
| `Month` | Month of the reading |
| `Bakerloo`, `Central`, `Jubilee`, `Northern`, `Piccadilly`, `Victoria`, `Waterloo_and_City` | Average platform temperature on that line in the evening rush hour, in °C |
| `Sub-surface_lines` | One combined figure for the Circle, District, Hammersmith & City and Metropolitan lines, in °C |

Source: Transport for London, [London Underground average monthly
temperatures](https://data.london.gov.uk/dataset/london-underground-average-monthly-temperatures-epr8d),
Open Government Licence v3.0.

# Data preparation

``` r
# Turn the table from one column per line into one row per line and month.
tube <- raw %>%
  select(Year:Waterloo_and_City) %>% # Leaves out the sub-surface column and the three empty ones
  pivot_longer(-c(Year, Month), names_to = "Line", values_to = "Temp") %>%
  mutate(Month = factor(Month, levels = month.name), # Calendar order, not alphabetical
         Line = str_replace(Line, "Waterloo_and_City", "Waterloo & City"))
nrow(tube)
```

    ## [1] 1008

``` r
# Check: 1,008 rows = 7 lines x 144 months, as expected.
# Decision: The sub-surface lines are left out. They run closer to the surface, and TfL gives one figure for all four, so they can't be compared with a single deep line.
```

# Data integrity checks

#### Gaps and repeats

``` r
# Number of months for each line, then any line and month that appears twice.
tube %>% count(Line)
```

    ## # A tibble: 7 × 2
    ##   Line                n
    ##   <chr>           <int>
    ## 1 Bakerloo          144
    ## 2 Central           144
    ## 3 Jubilee           144
    ## 4 Northern          144
    ## 5 Piccadilly        144
    ## 6 Victoria          144
    ## 7 Waterloo & City   144

``` r
tube %>% count(Line, Year, Month) %>%
  filter(n > 1)
```

    ## # A tibble: 0 × 4
    ## # ℹ 4 variables: Line <chr>, Year <dbl>, Month <fct>, n <int>

``` r
# Finding: Every line has all 144 months, and no month appears twice.
```

#### Impossible temperatures

``` r
# Lowest and highest temperature, and how many are missing.
summary(tube$Temp)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##   13.69   21.74   24.24   24.24   26.63   32.41

``` r
# Finding: Temperatures run from 13.7 to 32.4 °C, all possible on a Tube platform. None are missing.
# Decision: All rows are kept, and no temperature is changed.
```

#### Decimal places

``` r
# Does every year record temperatures in the same detail?
tube %>% group_by(Year) %>%
  summarise(two.decimals = any(round(Temp, 1) != Temp)) %>%
  filter(two.decimals == FALSE)
```

    ## # A tibble: 3 × 2
    ##    Year two.decimals
    ##   <dbl> <lgl>       
    ## 1  2013 FALSE       
    ## 2  2014 FALSE       
    ## 3  2024 FALSE

``` r
# Finding: 2013, 2014 and 2024 are recorded to one decimal place. The other nine years have two.
# Decision: No action. Rounding moves a temperature by at most 0.05 °C, far less than the differences in this report.
```

# Analysis

## Setup: one chart design

``` r
# Two of the charts look the same, so the design is written once here and reused.
# The data needs a column called x (the year or the month number).
draw_lines <- function(data) {
  ggplot(data, aes(x = x, y = Temp, group = Line, colour = Line == "Victoria")) +
    geom_line(linewidth = 1) +
    geom_text(data = filter(data, x == max(x)), aes(label = Line), # Line names at the right-hand end
              hjust = 0, nudge_x = 0.2, size = 3.5) +
    scale_colour_manual(values = c("grey55", "#0077B6"), guide = "none") + # Victoria in blue, the rest in grey
    theme_minimal() +
    theme(panel.grid.minor = element_blank())
}
```

## Question 1: Which line is hottest now?

#### Step 1: Compare the lines in 2024

``` r
# 2024 is the latest full year in the file. Average for the year, hottest first.
tube %>% filter(Year == 2024) %>%
  group_by(Line) %>%
  summarise(average = mean(Temp), highest = max(Temp)) %>%
  arrange(desc(average))
```

    ## # A tibble: 7 × 3
    ##   Line            average highest
    ##   <chr>             <dbl>   <dbl>
    ## 1 Victoria           28.2    31.1
    ## 2 Central            26.8    30.6
    ## 3 Bakerloo           26.4    29.9
    ## 4 Northern           25.3    28.8
    ## 5 Piccadilly         23.6    27.4
    ## 6 Jubilee            22.0    26.2
    ## 7 Waterloo & City    20.6    24.1

``` r
# The hottest line in each month of 2024, then a count of how often each line comes first.
tube %>% filter(Year == 2024) %>%
  group_by(Month) %>%
  filter(Temp == max(Temp)) %>%
  ungroup() %>%
  count(Line)
```

    ## # A tibble: 1 × 2
    ##   Line         n
    ##   <chr>    <int>
    ## 1 Victoria    12

``` r
# Finding: Victoria has the highest average in 2024, 28.2 °C. Central is second at 26.8 °C.
# Finding: Victoria was the hottest line in all 12 months.
```

#### Step 2: Count the very hot months

``` r
# An average can hide the hottest months, which matter most to passengers.
# Count the months at 30 °C or above, before 2022 and since.
( hot_months <- tube %>% group_by(Line) %>%
  summarise(before.2022 = sum(Temp >= 30 & Year < 2022),
            since.2022 = sum(Temp >= 30 & Year >= 2022)) %>%
  arrange(desc(since.2022)) )
```

    ## # A tibble: 7 × 3
    ##   Line            before.2022 since.2022
    ##   <chr>                 <int>      <int>
    ## 1 Victoria                  2         11
    ## 2 Central                  12          5
    ## 3 Bakerloo                 12          1
    ## 4 Jubilee                   0          0
    ## 5 Northern                  0          0
    ## 6 Piccadilly                0          0
    ## 7 Waterloo & City           0          0

``` r
# Highest single month since 2022.
tube %>% filter(Year >= 2022) %>%
  arrange(desc(Temp)) %>%
  head(3)
```

    ## # A tibble: 3 × 4
    ##    Year Month     Line      Temp
    ##   <dbl> <fct>     <chr>    <dbl>
    ## 1  2022 August    Central   31.3
    ## 2  2023 September Victoria  31.2
    ## 3  2022 August    Victoria  31.2

``` r
# Finding: Before 2022, Bakerloo and Central had 12 very hot months each, and Victoria had 2.
# Finding: Since 2022, Victoria has had 11, Central 5 and Bakerloo 1.
# Finding: The single hottest month since 2022 was on Central, 31.3 °C, just above Victoria's 31.2 °C.
```

#### Step 3: Prepare the chart

``` r
# Month by month in 2024, for Figure 2 in Results.
figure_2024 <- tube %>%
  filter(Year == 2024) %>%
  mutate(x = as.integer(Month)) %>%
  draw_lines() +
  scale_x_continuous(breaks = 1:12, labels = month.abb, limits = c(1, 14.3)) +
  labs(title = "Victoria was the hottest line in every month of 2024",
       x = NULL, y = "Average evening rush hour temperature (°C)",
       caption = "Source: Transport for London, London Datastore")
```

## Question 2: How has each line changed since 2013?

#### Step 1: Work out yearly averages

``` r
# One average per line per year. Every year has the same 12 months, so summers and winters balance out.
yearly <- tube %>%
  group_by(Line, Year) %>%
  summarise(Temp = mean(Temp), .groups = "drop")
nrow(yearly)
```

    ## [1] 84

``` r
# Check: 84 rows = 7 lines x 12 years, as expected.
```

#### Step 2: Compare the start with the end

``` r
# First year against last year, then the first three years against the last three.
( change <- yearly %>% group_by(Line) %>%
  summarise(in.2013 = Temp[Year == 2013],
            in.2024 = Temp[Year == 2024],
            change = in.2024 - in.2013,
            change.3.years = mean(Temp[Year >= 2022]) - mean(Temp[Year <= 2015])) %>%
  arrange(desc(in.2024)) )
```

    ## # A tibble: 7 × 5
    ##   Line            in.2013 in.2024 change change.3.years
    ##   <chr>             <dbl>   <dbl>  <dbl>          <dbl>
    ## 1 Victoria           21.9    28.2  6.28          5.33  
    ## 2 Central            25      26.8  1.82          0.973 
    ## 3 Bakerloo           25.5    26.4  0.892        -0.0778
    ## 4 Northern           22.7    25.3  2.67          1.48  
    ## 5 Piccadilly         22.8    23.6  0.817         0.608 
    ## 6 Jubilee            21.5    22.0  0.575        -0.119 
    ## 7 Waterloo & City    20.7    20.6 -0.125        -1.24

``` r
# The hottest line in each year.
yearly %>% group_by(Year) %>%
  filter(Temp == max(Temp)) %>%
  ungroup() %>%
  arrange(Year)
```

    ## # A tibble: 12 × 3
    ##    Line      Year  Temp
    ##    <chr>    <dbl> <dbl>
    ##  1 Bakerloo  2013  25.5
    ##  2 Bakerloo  2014  26.6
    ##  3 Bakerloo  2015  26.6
    ##  4 Bakerloo  2016  27.0
    ##  5 Bakerloo  2017  27.3
    ##  6 Bakerloo  2018  27.8
    ##  7 Bakerloo  2019  27.8
    ##  8 Bakerloo  2020  27.2
    ##  9 Victoria  2021  26.4
    ## 10 Victoria  2022  27.7
    ## 11 Victoria  2023  28.3
    ## 12 Victoria  2024  28.2

``` r
# Finding: Bakerloo was the hottest line every year until 2020. Victoria has been the hottest every year since 2021.
# Finding: Victoria rose by 6.3 °C, from 21.9 to 28.2 °C. The next largest rise is Northern, 2.7 °C.
# Finding: One year can be unusual, so the three-year averages are a fairer test. Victoria still rose most, by 5.3 °C.
# Finding: Bakerloo shows why this check matters. It was 0.9 °C warmer in 2024 than in 2013, but its three-year averages are almost the same.
```

#### Step 3: Prepare the chart

``` r
# Year by year, for Figure 1 in Results.
figure_yearly <- yearly %>%
  mutate(x = Year) %>%
  draw_lines() +
  scale_x_continuous(breaks = seq(2014, 2024, 2), limits = c(2013, 2026.3)) +
  labs(title = "Victoria went from fifth hottest to hottest",
       x = NULL, y = "Average evening rush hour temperature (°C)",
       caption = "Source: Transport for London, London Datastore")
```

## Question 3: Is Victoria’s rise real, and is it different?

#### Step 1: Choose between months and years

``` r
# Can each month count as a separate piece of evidence? Look at Victoria.
victoria <- tube %>%
  filter(Line == "Victoria") %>%
  arrange(Year, Month)
# Take away the season and the long-term rise. What is left says if a month was hotter or cooler than normal.
m_normal <- lm(Temp ~ Year + Month, data = victoria)
hotter_than_normal <- resid(m_normal) > 0
# How often are two months in a row on the same side of normal? About 0.5 would mean they are unrelated.
mean(hotter_than_normal[-1] == hotter_than_normal[-144])
```

    ## [1] 0.7202797

``` r
# Finding: 72% of the time. A month that is hot for its season is often followed by another.
# Decision: The tests below use yearly averages. Counting one long hot spell as several separate months would make the results look more certain than they are.
```

#### Step 2: Measure the warming per year

``` r
# Fit a straight line through the 12 yearly averages of each Tube line (linear regression).
# The slope is the average warming per year. low and high are its 95% confidence interval.
( trends <- yearly %>% group_by(Line) %>%
  summarise(per.year = coef(lm(Temp ~ Year))["Year"],
            low = confint(lm(Temp ~ Year))["Year", 1],
            high = confint(lm(Temp ~ Year))["Year", 2]) %>%
  arrange(desc(per.year)) )
```

    ## # A tibble: 7 × 4
    ##   Line            per.year      low   high
    ##   <chr>              <dbl>    <dbl>  <dbl>
    ## 1 Victoria          0.562   0.431   0.693 
    ## 2 Northern          0.139   0.0114  0.267 
    ## 3 Central           0.0818 -0.00890 0.173 
    ## 4 Piccadilly        0.0444 -0.0468  0.136 
    ## 5 Bakerloo         -0.0288 -0.188   0.131 
    ## 6 Jubilee          -0.0536 -0.189   0.0818
    ## 7 Waterloo & City  -0.219  -0.473   0.0345

``` r
# The full test for Victoria.
m_victoria <- lm(Temp ~ Year, data = filter(yearly, Line == "Victoria"))
summary(m_victoria)
```

    ## 
    ## Call:
    ## lm(formula = Temp ~ Year, data = filter(yearly, Line == "Victoria"))
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -0.67710 -0.60412 -0.05462  0.24576  1.12413 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) -1.109e+03  1.183e+02  -9.372 2.87e-06 ***
    ## Year         5.620e-01  5.861e-02   9.589 2.33e-06 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.7009 on 10 degrees of freedom
    ## Multiple R-squared:  0.9019, Adjusted R-squared:  0.8921 
    ## F-statistic: 91.95 on 1 and 10 DF,  p-value: 2.332e-06

``` r
# Finding: Victoria warmed by about 0.56 °C a year, and the whole interval is far above zero.
# Finding: For five lines the interval includes zero, so the data shows no clear trend.
# Finding: Northern's interval starts just above zero. With seven lines tested, one small trend can appear by luck, so it is reported as possible, not proven.
```

#### Step 3: Test whether the lines differ

``` r
# Compare two models: one where all lines warm at the same speed, and one where each line has its own speed (an interaction).
# Victoria comes first in the list, so every other line is compared with it.
yearly <- yearly %>%
  mutate(Line = factor(Line, levels = c("Victoria", "Bakerloo", "Central", "Jubilee", "Northern", "Piccadilly", "Waterloo & City")))
m_same_speed <- lm(Temp ~ Year + Line, data = yearly)
m_own_speed <- lm(Temp ~ Year * Line, data = yearly)
anova(m_same_speed, m_own_speed)
```

    ## Analysis of Variance Table
    ## 
    ## Model 1: Temp ~ Year + Line
    ## Model 2: Temp ~ Year * Line
    ##   Res.Df    RSS Df Sum of Sq      F    Pr(>F)    
    ## 1     76 96.526                                  
    ## 2     70 45.584  6    50.942 13.038 7.689e-10 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

``` r
# How much slower does Northern, the next fastest line, warm than Victoria?
coef(m_own_speed)["Year:LineNorthern"]
```

    ## Year:LineNorthern 
    ##        -0.4226399

``` r
confint(m_own_speed)["Year:LineNorthern", ]
```

    ##      2.5 %     97.5 % 
    ## -0.6129780 -0.2323018

``` r
# Finding: The lines do not all warm at the same speed, F(6, 70) = 13.04, p < .001.
# Finding: Northern warmed 0.42 °C a year more slowly than Victoria, 95% CI [0.23, 0.61].
```

#### Step 4: Prepare the chart

``` r
# Warming per year with its likely range, for Figure 3 in Results.
figure_trends <- ggplot(trends, aes(x = per.year, y = reorder(Line, per.year), colour = Line == "Victoria")) +
  geom_vline(xintercept = 0, linetype = "dashed") + # Dashed line = no change
  geom_linerange(aes(xmin = low, xmax = high), linewidth = 1) +
  geom_point(size = 3) +
  scale_colour_manual(values = c("grey55", "#0077B6"), guide = "none") +
  scale_x_continuous(limits = c(-0.5, 0.8), breaks = seq(-0.4, 0.8, 0.2)) +
  labs(title = "Only Victoria shows a clear, fast rise",
       subtitle = "Dots: warming per year. Bars: likely range (95% confidence interval). Dashed line: no change",
       x = "Warming per year (°C)", y = NULL,
       caption = "Source: Transport for London, London Datastore") +
  theme_minimal() +
  theme(panel.grid.minor = element_blank())
```

# Results

| Line            | Average | Middle | Spread | Lowest | Highest |
|:----------------|--------:|-------:|-------:|-------:|--------:|
| Bakerloo        |    26.6 |   26.5 |    2.7 |   21.5 |    32.4 |
| Central         |    26.2 |   25.8 |    2.9 |   20.9 |    32.0 |
| Victoria        |    25.7 |   25.9 |    3.2 |   17.7 |    31.2 |
| Northern        |    24.7 |   24.6 |    2.5 |   19.5 |    29.5 |
| Piccadilly      |    23.4 |   22.8 |    2.7 |   18.7 |    28.6 |
| Jubilee         |    22.2 |   21.9 |    2.8 |   16.4 |    28.2 |
| Waterloo & City |    21.0 |   21.1 |    2.9 |   13.7 |    26.5 |
| All seven lines |    24.2 |   24.2 |    3.4 |   13.7 |    32.4 |

**Table 1:** Monthly temperature on each line, 2013 to 2024 (°C)

*Middle is the median: half the months were hotter and half were cooler.
Spread is the standard deviation: a bigger number means the temperature
varies more.*

Over all 12 years, Bakerloo is the hottest line on average and Victoria
is only third. But that average hides a big change.

## Victoria has overtaken every other line

In 2013, Victoria averaged 21.9 °C and was the fifth hottest of the
seven lines. By 2024 it averaged 28.2 °C and was the hottest (Figure 1).
It has been the hottest line every year since 2021.

<img src="figures/yearly-temperature-by-line-1.png" alt="Line chart of yearly average temperature on seven deep Tube lines, 2013 to 2024. Victoria rises from 21.9 to 28.2 degrees and is the hottest line from 2021."  />

**Figure 1:** Yearly average temperature on each deep Tube line.

| Line            | 2013 | 2024 | Change | Change, first 3 years to last 3 years |
|:----------------|-----:|-----:|-------:|--------------------------------------:|
| Victoria        | 21.9 | 28.2 |    6.3 |                                   5.3 |
| Central         | 25.0 | 26.8 |    1.8 |                                   1.0 |
| Bakerloo        | 25.5 | 26.4 |    0.9 |                                  -0.1 |
| Northern        | 22.7 | 25.3 |    2.7 |                                   1.5 |
| Piccadilly      | 22.8 | 23.6 |    0.8 |                                   0.6 |
| Jubilee         | 21.5 | 22.0 |    0.6 |                                  -0.1 |
| Waterloo & City | 20.7 | 20.6 |   -0.1 |                                  -1.2 |

**Table 2:** Change in average temperature (°C)

## It is the hottest line all year round

Victoria was the hottest line in every month of 2024, in winter as well
as summer (Figure 2).

<img src="figures/monthly-temperature-2024-1.png" alt="Line chart of monthly temperature in 2024 on seven deep Tube lines. Victoria is the hottest line in all twelve months, peaking at 31.1 degrees in August."  />

**Figure 2:** Temperature on each deep Tube line in 2024.

It also has the most very hot months. From 2022 to 2024, Victoria had 11
months at 30 °C or above. Central had 5, Bakerloo had 1, and the other
lines had none.

## The rise is real, and no other line matches it

Victoria warmed by about half a degree every year, or roughly 1 °C every
two years (Figure 3). No other line comes close. Northern may be warming
slowly, and the other five lines show no clear trend.

<img src="figures/warming-per-year-1.png" alt="Warming per year on each line with its likely range. Victoria is at 0.56 degrees a year. The other six lines sit close to zero."  />

**Figure 3:** Average warming per year on each line, 2013 to 2024.

*For readers who want the statistics:* according to the model, Victoria
warmed by 0.56 °C a year on average, 95% CI \[0.43, 0.69\], *t*(10) =
9.59, *p* \< .001. That is 0.42 °C a year faster than Northern, the next
fastest line, 95% CI \[0.23, 0.61\]. The lines do not all warm at the
same speed, *F*(6, 70) = 13.04, *p* \< .001.

These figures describe 2013 to 2024. They are not a forecast, because
nothing in the data says the rise will continue at the same speed.

# Recommendation

**On temperature alone, start with the Victoria line.** It is noticeably
different from all the other lines: the hottest now, all year round, and
the only one with a clear and fast rise. If only one line can be cooled
first, it makes sense to start where the problem stands out most.

**But first, check how well the existing cooling works.** TfL has
already done cooling work on Victoria. Its [data
page](https://data.london.gov.uk/dataset/london-underground-average-monthly-temperatures-epr8d)
lists more ventilation, trains that turn braking energy back into
electricity, and cooling units at some busy stations. Victoria was still
the hottest line in 2024. So find out what that work achieved and where
the heat remains before paying for more of the same.

**Central is second in line.** It had the second-highest average in 2024
and the second-highest number of very hot months.

# Limits

- **Averages hide the worst days.** Each figure is an average for a
  whole month, so single days can be hotter.
- **Platforms, not trains.** The data doesn’t show how hot it feels
  inside the carriages.
- **What happened, not why.** Nothing here explains why Victoria warmed.
- **Temperature is only one part of the decision.** Cost, passenger
  numbers and engineering limits could change which line comes first.
- **One figure per line.** Some stations on a line may be much hotter
  than others.
- **Only 12 years.** Small changes are hard to spot, so “no clear trend”
  doesn’t mean “no change”.
- **A straight line is a simplification.** Bakerloo rose until 2018–2019
  and then fell, which a straight line can’t show.
- **Hot spells can last from one year into the next.** The likely ranges
  should therefore probably be a little wider than shown.
- **2020 and 2021 were pandemic years.** Several lines were cooler then,
  but the data can’t say whether the two are linked.
