# Programming assignment 3

2025-11-06

## Questions

**Respond to the following questions:**

**a) Examine the portion of the script you see below. In your own words
what does this section do and why does it work? Demonstrate that you
understand the code…**

vonset = Get starting point: 2, 2 voffset = Get end point: 2, 2
durationV = voffset - vonset per20 = vonset + (durationV \* 0.20) per35
= vonset + (durationV \* 0.35) per50 = vonset + (durationV \* 0.50)
per65 = vonset + (durationV \* 0.65) per80 = vonset + (durationV \*
0.80)

Here, we are asking Praat to get the *vowel duration* at different
times. First, we need to know the total duration (*durationV*), which is
obtained by subtracting the vowel onset to the vowel offset (*voffset -
vonset*). Then, vowel duration is obtained at specific time points: 20%,
35%, 50%, 65%, and 80%. This is done by adding the total duration by the
specific time point (*durationV by 0.20*) to the vowel onset (*vonset*).
For instance, per20 = vonset + (durationV \* 0.20).

\[not sure what do the *2, 2* mean. I’m thinking it has to do with the
tiers in the Praat TextGrid.\]

\[I asked ChatGPT and, after saying my hypothesis above, it told me that
the *2, 2* refer to the following: Get starting point: tierNumber,
intervalNumber. This makes sense, for we would be telling Praat to go to
Tier 2, Interval 2, which was where we wrote the vowel\]

**b) In a few short sentences describe the general outline of the
script, what the purpose is, and how it achieves this purpose (hint:
focus on the section dividers and the comments)**

The goal of the script is to create a .csv file with the information
from our TextGrid and .wav file. For this, the script (1) chooses a path
to where to save the file and decides on the headers, (2) finds the stim
files and understands which ones is each vowel, where each one of them
is, their duration, including onset, offset, and multiple time points
(20%, 35%, 50%, 60%, and 80%), F1_centroid, F2_centroid, and trajectory
length, and (3) prints the results in the new .csv file. At the end, all
objects are removed from Praat menu and the new file is created and
located in the data file.

**c) In a few short sentences describe how the segmenting procedure you
used this week differs from that used in pa_2. What are the advantages
and disadvantages?**

In pa_2, we segmented manually only the word name and its number (ex.,
pinto_2). In pa_3, the part completed manually was more laborious: word,
vowel, language (ex.: meet, i, en).

In terms of the script, pa_2 only gets the absolute vowel duration,
while pa_3 is more detailed and gets the different time points. The
other acoustic measurements are also different, again, more detailed in
pa_3 (F0, intensity vs F1_centr, F2_centr, trajectory length).

I believe both of them are good ways of segmenting the stimuli. The
advantage of pa_3 is that you get more grained information and can find
the answer to more questions. However, a disadvantage is that, the
longer/more complex, the higher chances of it not working. The pa_2 way
is simpler, easier to follow.

## Stats

**Load the necessary packages and read in the vowel_data.csv file into R
(use an R chunk)**

Note: starting here, I use the structure from the template.qmd file

``` r
library(tidyverse)
library(ggplot2)
```

``` r
data <- read.csv("data/vowel_data.csv")
```

### Descriptive statistics

**Manipulate the dataframe as necessary so that you can calculate
average F1/F2 centroids and trajectory length (include SD).**

``` r
# Calculate means and standard deviations of your English/Spanish vowels

## I do it by language and vowel

data |>
  group_by(language) |> 
  summarize(
    f1_avg = mean(f1_cent),
    f1_sd = sd(f1_cent),
    f2_avg = mean(f2_cent),
    f2_sd = sd(f2_cent))
```

    # A tibble: 2 × 5
      language f1_avg f1_sd f2_avg f2_sd
      <chr>     <dbl> <dbl>  <dbl> <dbl>
    1 en         522.  30.8  1808.  580.
    2 sp         565. 138.   1797.  733.

``` r
data |>
  group_by(vowel) |> 
  summarize(
    f1_avg = mean(f1_cent),
    f1_sd = sd(f1_cent),
    f2_avg = mean(f2_cent),
    f2_sd = sd(f2_cent))
```

    # A tibble: 3 × 5
      vowel f1_avg f1_sd f2_avg f2_sd
      <chr>  <dbl> <dbl>  <dbl> <dbl>
    1 a       646. 116.   1450.  142.
    2 i       492.  25.4  2653.  111.
    3 u       492.  31.2  1304.  352.

``` r
## but I can also do it by language and vowel TOGETHER (same results, 1 table instead of 2)

data |>
  group_by(language, vowel) |> 
  summarize(
    f1_avg = mean(f1_cent),
    f1_sd = sd(f1_cent),
    f2_avg = mean(f2_cent),
    f2_sd = sd(f2_cent))
```

    `summarise()` has grouped output by 'language'. You can override using the
    `.groups` argument.

    # A tibble: 6 × 6
    # Groups:   language [2]
      language vowel f1_avg f1_sd f2_avg f2_sd
      <chr>    <chr>  <dbl> <dbl>  <dbl> <dbl>
    1 en       a       548. 31.2   1363. 129. 
    2 en       i       507. 27.0   2579. 109. 
    3 en       u       510. 17.5   1482. 193. 
    4 sp       a       744. 74.5   1538.  95.3
    5 sp       i       476.  9.37  2727.  46.7
    6 sp       u       473. 32.2   1126. 399. 

### Plots

**Create the following plots:**

**Trajectory length as a function of vowel and language**

``` r
# 1. Plot trajectory length as a function of vowel and language 

data |>
  ggplot(aes(x = tl, y = vowel, color = vowel, label = vowel)) +
  facet_wrap(~ language) +
  geom_point(aes(color = vowel)) +
  theme_linedraw() +
  scale_color_viridis_d(guide = "none", begin = 0.2, end = 0.8) +
  labs(
    title = "Trajectory length as a function of vowel and language",
    x = "Trajectory Length (ms)",
    y = "Vowel"
  )
```

<img src="README_files/figure-commonmark/plot1-1.png"
style="width:100.0%" />

**F1 as a function of vowel and language**

``` r
# 2. Plot F1 as a function of vowel and language

data |>
  ggplot(aes(x = f1_cent, y = vowel, color = vowel, label = vowel)) +
  facet_wrap(~ language) +
  geom_point(aes(color = vowel)) +
  theme_linedraw() +
  scale_color_viridis_d(guide = "none", begin = 0.2, end = 0.8) +
  labs(
    title = "F1 as a function of vowel and language",
    x = "F1 (Hz)",
    y = "Vowel"
  )
```

<img src="README_files/figure-commonmark/plot2-1.png"
style="width:100.0%" />

**F2 as a function of vowel and language**

``` r
# 3. Plot F2 as a function of vowel and language

data |>
  ggplot(aes(x = f2_cent, y = vowel, color = vowel, label = vowel)) +
  facet_wrap(~ language) +
  geom_point(aes(color = vowel)) +
  theme_linedraw() +
  scale_color_viridis_d(guide = "none", begin = 0.2, end = 0.8) +
  labs(
    title = "F2 as a function of vowel and language",
    x = "F2 (Hz)",
    y = "Vowel"
  )
```

<img src="README_files/figure-commonmark/plot3-1.png"
style="width:100.0%" />

## Challenge (bonus points)

**Bonus: Plot trajectory length in F1/F2 vowel space**

``` r
# Plot trajectory length in the F1/F2 vowel space

# what I understand: a plot where x = F1 and y = F2 (that would be the vowel space)
# and the data would be the tl; its by vowel so some short of filter will be needed

#
# Hints: 
# You will need to do some intense data manipulations first
# Check the help files for pivot_longer (?pivot_longer)
# You will need a combination of group_by, summarize, and pivot_longer 
# (in that order)

# I tried this for 2 hours!!! nothing good came out of it in terms of the plot
# but I played with R a long time and reviewed my notes for Data Science
# no regrets

# in my mind the plot would be something like the one bellow
# but I can't understand it, I don't think it makes sense

data |>
  filter(vowel == "a") |> 
  ggplot(aes(x = f2_cent, y = f1_cent, color = tl)) +
  facet_wrap(~ language) +
  geom_point() +
  scale_y_reverse() +
  scale_x_reverse() +
  theme_linedraw() +
  labs(
    title = "Trajectory Length in the F1/F2 vowel space of /a/",
    x = "F2 (Hz)",
    y = "F1 (Hz)"
  )
```

<img src="README_files/figure-commonmark/plot4-1.png"
style="width:100.0%" />

``` r
data |>
  filter(vowel == "i") |> 
  ggplot(aes(x = f2_cent, y = f1_cent, color = tl)) +
  facet_wrap(~ language) +
  geom_point() +
  scale_y_reverse() +
  scale_x_reverse() +
  theme_linedraw() +
  labs(
    title = "Trajectory Length in the F1/F2 vowel space of /i/",
    x = "F2 (Hz)",
    y = "F1 (Hz)"
  )
```

<img src="README_files/figure-commonmark/plot4-2.png"
style="width:100.0%" />

``` r
data |>
  filter(vowel == "u") |> 
  ggplot(aes(x = f2_cent, y = f1_cent, color = tl)) +
  facet_wrap(~ language) +
  geom_point() +
  scale_y_reverse() +
  scale_x_reverse() +
  theme_linedraw() +
  labs(
    title = "Trajectory Length in the F1/F2 vowel space of /u/",
    x = "F2 (Hz)",
    y = "F1 (Hz)"
  )
```

<img src="README_files/figure-commonmark/plot4-3.png"
style="width:100.0%" />

**Bonus: Plot spectral centroids in F1/F2 vowel space**

``` r
# Plot spectral centroids in the F1/F2 vowel space

#
# Hints: 
# You will need to do some intense data manipulations first
# Check the help files for pivot_longer (?pivot_longer)
# You will need a combination of group_by, summarize, and pivot_longer 
# (in that order)
#

data |>
  filter(vowel == "a") |> 
  ggplot(aes(x = f2_cent, y = f1_cent)) +
  facet_wrap(~ language) +
  geom_point() +
  scale_y_reverse() +
  scale_x_reverse() +
  theme_linedraw() +
  labs(
    title = "Trajectory Length in the F1/F2 vowel space of /a/",
    x = "F2 (Hz)",
    y = "F1 (Hz)"
  )
```

<img src="README_files/figure-commonmark/plot5-1.png"
style="width:100.0%" />

``` r
data |>
  filter(vowel == "i") |> 
  ggplot(aes(x = f2_cent, y = f1_cent)) +
  facet_wrap(~ language) +
  geom_point() +
  scale_y_reverse() +
  scale_x_reverse() +
  theme_linedraw() +
  labs(
    title = "Trajectory Length in the F1/F2 vowel space of /i/",
    x = "F2 (Hz)",
    y = "F1 (Hz)"
  )
```

<img src="README_files/figure-commonmark/plot5-2.png"
style="width:100.0%" />

``` r
data |>
  filter(vowel == "u") |> 
  ggplot(aes(x = f2_cent, y = f1_cent)) +
  facet_wrap(~ language) +
  geom_point() +
  scale_y_reverse() +
  scale_x_reverse() +
  theme_linedraw() +
  labs(
    title = "Trajectory Length in the F1/F2 vowel space of /u/",
    x = "F2 (Hz)",
    y = "F1 (Hz)"
  )
```

<img src="README_files/figure-commonmark/plot5-3.png"
style="width:100.0%" />

``` r
# the plots from both of the bonus are the same, just not color difference when
# deleting tl in the second ones.

# now I think I might have done something wrong in the actual pa_3 plots 
```

## FREEBIE

``` r
# Plot both vowel spaces together

#
# This assumes your dataframe is called 'vowels'
# Before it will work you need to change 'eval=F' to 'eval=T'
#
# I changed "vowels" for my actual dataframe name, "data"

vowel_means <- data |> 
  group_by(vowel, language) |> 
  summarize(f1_cent = mean(f1_cent), f2_cent = mean(f2_cent)) |> 
  ungroup() |> 
  mutate(order = case_when(vowel == "i" ~ 1, vowel == "a" ~ 2, TRUE ~ 3), 
         vowel = forcats::fct_reorder2(vowel, vowel, order)) |> 
  arrange(order)
```

    `summarise()` has grouped output by 'vowel'. You can override using the
    `.groups` argument.

``` r
data |> 
  mutate(vowel = forcats::fct_relevel(vowel, "u", "a", "i")) |> 
  ggplot() +
  aes(x = f2_cent, y = f1_cent, color = language, label = vowel) + 
  geom_text(size = 3.5, alpha = 0.6, show.legend = F) + 
  geom_path(
    data = vowel_means, 
    aes(group = language, lty = language), 
    color = "grey"
  ) + 
  geom_text(data = vowel_means, show.legend = F, size = 7) + 
  scale_y_reverse() + 
  scale_x_reverse() + 
  scale_color_brewer(palette = "Set1") + 
  labs(
    title = "Vowel space comparison", 
    subtitle = "Spectral centroids of English/Spanish cardinal vowels", 
    y = "F1 (hz)", 
    x = "F2 (hz)"
  ) + 
  theme_minimal(base_size = 16)
```

<img src="README_files/figure-commonmark/plot6-1.png"
style="width:100.0%" />

``` r
# I just realized I can do plot 5 because the data transformation is the same as the one from the FREEBIE

# I understand the data transformation:

vowel_means <- data |> 
  group_by(vowel, language) |> 
  summarize(f1_cent = mean(f1_cent), f2_cent = mean(f2_cent)) |> 
  ungroup() |> 
  mutate(order = case_when(vowel == "i" ~ 1, vowel == "a" ~ 2, TRUE ~ 3), 
         vowel = forcats::fct_reorder2(vowel, vowel, order)) |> 
  arrange(order)
```

    `summarise()` has grouped output by 'vowel'. You can override using the
    `.groups` argument.

``` r
#now, the plot

# Plot 5: spectral centroids in the F1/F2 vowel space

# I wanted to do it vowel by vowel, but I didn't know how
# I understood I had to use filter(), but adding it at the beginning didn't work
# ChatGPT told be to add it every time the dataframe was used
# I also deleted the mutate() part because I didn't understand it, but it seems to be ok
# same with geom_path()
# I also added facet_wrap()

data |> 
  filter(vowel == "u") |>  # Keep only vowel "u"
  ggplot() +
  aes(x = f2_cent, y = f1_cent, color = vowel, label = vowel) + 
  geom_text(size = 3.5, alpha = 0.6, show.legend = F) + 
  geom_text(
    data = vowel_means |> filter(vowel == "u"),  # filter here too
    show.legend = F, size = 7) +
  facet_wrap(~ language) +
  scale_y_reverse() + 
  scale_x_reverse() + 
  scale_color_brewer(palette = "Set1") + 
  labs(
    title = "Vowel space comparison", 
    subtitle = "Spectral centroids of English/Spanish /u/", 
    y = "F1 (Hz)", 
    x = "F2 (Hz)"
  ) + 
  theme_minimal(base_size = 16)
```

<img src="README_files/figure-commonmark/plot5_with_freebie_aid_u-1.png"
style="width:100.0%" />

``` r
# now, I do the same with /a/ and /i/
```

``` r
data |> 
  filter(vowel == "a") |>
  ggplot() +
  aes(x = f2_cent, y = f1_cent, color = vowel, label = vowel) + 
  geom_text(size = 3.5, alpha = 0.6, show.legend = F) + 
  geom_text(
    data = vowel_means |> filter(vowel == "a"),
    show.legend = F, size = 7) +
  facet_wrap(~ language) +
  scale_y_reverse() + 
  scale_x_reverse() + 
  scale_color_brewer(palette = "Set1") + 
  labs(
    title = "Vowel space comparison", 
    subtitle = "Spectral centroids of English/Spanish /a/", 
    y = "F1 (Hz)", 
    x = "F2 (Hz)"
  ) + 
  theme_minimal(base_size = 16)
```

<img src="README_files/figure-commonmark/plot5_with_freebie_aid_a-1.png"
style="width:100.0%" />

``` r
data |> 
  filter(vowel == "i") |>
  ggplot() +
  aes(x = f2_cent, y = f1_cent, color = vowel, label = vowel) + 
  geom_text(size = 3.5, alpha = 0.6, show.legend = F) + 
  geom_text(
    data = vowel_means |> filter(vowel == "i"),
    show.legend = F, size = 7) +
  facet_wrap(~ language) +
  scale_y_reverse() + 
  scale_x_reverse() + 
  scale_color_brewer(palette = "Set1") + 
  labs(
    title = "Vowel space comparison", 
    subtitle = "Spectral centroids of English/Spanish /i/", 
    y = "F1 (Hz)", 
    x = "F2 (Hz)"
  ) + 
  theme_minimal(base_size = 16)
```

<img src="README_files/figure-commonmark/plot5_with_freebie_aid_i-1.png"
style="width:100.0%" />
