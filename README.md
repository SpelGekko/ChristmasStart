# Does Christmas start earlier every year?

The analysis behind the video [What Starts the Christmas Season?](https://youtu.be/c4q0ubzCl1c)

Everyone says Christmas starts earlier every year. This notebook measures it in people's heads
instead of in the shops: how often people **read** about Christmas on Wikipedia, every day from
**July 2015 to November 2026**, for 43 Christmas topics in 27 language editions. That's 844
pages and about **615 million page views** from people (traffic Wikimedia recognises as bots
is left out), plus Wikimedia's per-country data (2023–2026) to check that a language stands for
a country.

## The yardstick

- **The Christmas meter** (per language, per day) = the mean of 13 core pages (Christmas,
  Advent, Christmas Eve, Christmas tree, Advent calendar, Advent wreath, Christmas market,
  decoration, card, carol, Santa Claus, nativity scene, lights), each as a 7-day average scaled
  to **its own busiest week of that season**. That cancels out Wikipedia's falling traffic and
  the size differences between pages
- **0** = a normal summer day (June–August median), **100** = the season's peak
- **Switch-on dates** = the first day the meter reaches **10** (first stirrings), **25**
  (clearly happening) and **50** (half way)
- **Front-loading** = the share of the season's extra reading that comes before 1 December
  (no threshold involved)
- **Trend** = how far a date moved, in days per decade, 2015–2025, with a 95 % interval

## What it found

| | |
|---|---|
| Typical dates, all 27 languages | first stirrings **7 Nov**, a quarter **22 Nov**, half way **1 Dec** |
| How far they moved in ten years | −2.7 days / **−0.1** / **−0.5** (the first one disappears in the single-country languages: −0.6) |
| Half-way date, every season 2015–2025 | between 28 Nov and 2 Dec |
| Share of the extra reading before December | **26 %**, in 2015 and in 2025 |
| 2020, the lockdown Christmas | first stirrings 2.4 days *later*; the share before December went down in **27 of 27** languages |
| *All I Want for Christmas Is You* (English) | the biggest one-day jump of the autumn is on **1 November, 11 years out of 11**; 1.6× in 2015 → **7.2×** in 2023; its quarter-way date moved **23 days earlier per decade** |
| Christmas overtakes the Halloween page | around **6 November** |
| Most-read Christmas page of the season | 'Christmas' wins in only **12 of 27** languages: *Home Alone* in German, English and Polish, *Dinner for One* in Norwegian and Danish, Lucia in Swedish and Finnish |

More findings in the notebook:

- **A fixed order.** Christmas market and mulled wine first (around 11 Nov), then the Advent
  calendar (19 Nov), Advent and the wreath (24 Nov), the tree (27 Nov), the 'Christmas' page
  itself (4 Dec), Silent Night (7 Dec), and the films last (*Home Alone*, *Love Actually*, 12 Dec).
- **The one that creeps.** Only *All I Want for Christmas Is You* moved: no other song did
  (Last Christmas, Jingle Bells, Silent Night, White Christmas, Feliz Navidad), and *Driving
  Home for Christmas* got later.
- **Who starts first.** Among single-country languages, Italian and Icelandic (a quarter of
  the way by 19 Nov); the latest are in the east. In Greek and Bulgarian the half-way point only
  comes around 11 and 15 December.
- **A language isn't a country.** Only 18 % of Spanish Wikipedia's December Christmas readers
  are in Spain (Portuguese: 83 % Brazil; English: 10 % UK). In the per-country data Spain is in
  the middle of Europe (27 Nov), Mexico earlier (22 Nov), Colombia earliest (14 Nov).
- **The countries that wait.** Sinterklaas peaks on 5 December at 4.3× the Christmas page's best
  day, and Dutch Christmas reading jumps 20 % right after. Lucia (Sweden) peaks at 10.5×, the
  Tió de Nadal (Catalonia) at 5×, and Polish St Nicholas Day beats Christmas on 6 December.
- **Christmas Eve or Christmas Day?** 19 of 27 languages peak on the 24th (Latvia: 2.5× the
  25th); English peaks on the 25th 11 years out of 11.
- **Poland's Christmas Eve film.** The Polish *Home Alone* page peaks on 24 December every year,
  10 out of 10, at about 30× a normal December day.
- **When it ends.** Half of the extra reading is gone within about three days everywhere;
  Denmark is back to normal after ~6 days, Italy, Germany and Poland after ~18. In Italian, La
  Befana (6 January) peaks at 3.5× the Christmas page, Epiphany at almost 5×.
- **The Advent test (a pattern that wasn't).** The half-way date seemed to follow the first
  Sunday of Advent (median r 0.71), until the three Advent pages were taken out (r 0.00).
- **This year so far.** Christmas reading on 10–16 November 2026 is about 7× a summer day,
  against about 11× normally: the lowest since 2015 in 20 of 23 languages.

## Running it

```
pip install -r requirements.txt
```

Open `christmas_creep.ipynb` and run all cells. It has four parts:

1. **Download** the daily views for every page from the Wikimedia Pageviews API (~850 pages,
   **about 20 minutes**: Wikimedia throttles anonymous clients to about one request a second).
   Pages already downloaded are skipped, so re-run the cell if one fails.
   Optional (1b): the per-country data, which streams ~13 GB of daily files and keeps ~11 MB
   (about 40 minutes). Set `DOWNLOAD_COUNTRY = True` to run it.
2. **Prepare** the Christmas meter for every language and season (a minute or so).
3. **Findings**: every number above.
4. **The country check** (only with the per-country data).

Data quirks handled:

- **Titles differ per language**: every topic goes through Wikidata to find its article in
  each language. Two topics (Yule Goat, Yule Lads) have no English article and drop out.
- **Pages that didn't exist yet**: the API counts views per title, so a page created after 2015
  (e.g. the 2018 Grinch film) has no early years. A page–season with a peak under 30 views a day
  is skipped.
- **Wikipedia's falling traffic**: our core pages get about 57 % fewer views on a summer day than
  in 2016. Raw views are never compared between years.
- **Serbian Christmas is on 7 January**: the season peak is searched until 10 January, and
  Serbian is left out of the trend claims.
- **The per-country data** only lists a page in a country on days with roughly 90+ views and
  adds noise, so it's only used for big countries, with a summed series.

## Limits

Wikipedia measures what people look up, not what they buy, and not what shops do: shops may
really be starting earlier. Reading a page isn't the same as putting up a tree. A language isn't
a country, and the per-country data only goes back to 2023. And it all starts in 2015: maybe
Christmas crept earlier in the 1990s and then stopped.

## Data and credits

- Page views: [Wikimedia Foundation Pageviews API](https://wikimedia.org/api/rest_v1/) and the
  [per-country dataset](https://analytics.wikimedia.org/published/datasets/country_project_page/),
  released under **CC0** (no restrictions). Credit: Wikimedia Foundation
- Article titles per language: [Wikidata](https://www.wikidata.org/) (CC0)
- The raw files aren't in this repository: the notebook downloads them
