# Astronaut Missions Analysis

How has the number of countries sending people to space changed since 1961?

An analysis in Python (pandas) of every astronaut who reached orbit from 1961 to 2026, combining three data sources into one cleaned dataset of 1,428 astronaut seats.

![Number of countries sending astronauts to orbit each year, 1961–2026](countries_per_year.png)

## Interactive dashboard

[![Who Goes to Space? Tableau dashboard](dashboard.png)](https://public.tableau.com/app/profile/maya.volkov/viz/WhoGoestoSpaceAstronautNationalityOverTime_/Dashboard1)

**[Explore the dashboard on Tableau Public](https://public.tableau.com/app/profile/maya.volkov/viz/WhoGoestoSpaceAstronautNationalityOverTime_/Dashboard1)**

It shows how many countries flew each year, where the astronauts were from, and who launched them. It also highlights the 2012 to 2019 gap in US crewed launches and Russia's record of launching crews in 64 of 66 years.

*The dashboard counts each astronaut once per year, while the analysis below counts seats, so some totals differ.*

## Question

**Main question:** How has the number of countries sending people to space changed since 1961?

**Sub-questions:**
1. How do countries without their own human launch rockets get their astronauts to space?
2. How has participation by countries outside the three launch nations (United States, Russia/USSR, China) changed over time?

## Data

| Source | Years | How it's used |
|---|---|---|
| [Astronaut Database](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-07-14) (Stavnichuk & Corlett, via TidyTuesday) | 1961–2019 | Main historical data |
| Hand-built rows from official mission pages (NASA, SpaceX, etc.) | 2020 | Fills the gap between the two other sources |
| Wikipedia, *List of human spaceflights, 2021–present* | 2021–2026 | Recent missions, saved as a dated snapshot (November 11 2026) in this repo |

The Wikipedia page is saved as a raw HTML snapshot in this repo, so the notebook gives the same results every time anyone runs it, even after the live page changes.

## Findings
- **44 countries** have sent astronauts to orbit. Only the Soviet Union and the United States flew until 1978, when Czechoslovakia, Poland and East Germany sent their first astronauts. Since then, new countries have joined in bursts followed by plateaus, and 2025 was the highest year so far, with **11 countries**.
- Countries without their own crewed rockets reach orbit on another nation's or a company's spacecraft. Russia has been the most consistent ride: after the Space Shuttle retired in 2011, Russia carried **21 of the 23** seats for these countries in the 2010s. China has so far carried only its own astronauts.
- In the 2020s, **US commercial missions** (such as Axiom) became a new route, carrying **16 of 33** seats for these countries so far this decade.
- The 2020s already include **19** of these countries, more than any full decade, even though the decade isn't over.
- These countries hold about **11% of seats** but about **16% of the people** who have flown, because US, Russian and Chinese astronauts fly repeat missions more often.

## Methods & key decisions

- **Orbit only:** counts astronauts who reached orbit. Failed launches (Challenger, Soyuz MS-10) and suborbital flights are excluded, because the question is about arrivals, not attempts.
- **Countries as they existed at flight time:** each astronaut is labeled by the country they flew for in that year. USSR and Russia count as one country, since Russia continued the USSR. Czechoslovakia/Slovakia and East Germany stay separate, since those countries split or existed alongside another.
- **Dual nationality:** labeled by the flag on official mission sources. Michael López-Alegría flew for both the United States and Spain on Axiom-1 and Axiom-3, so he counts for both.
- **Carriers labeled by who ran the mission:** agency-run flights count as that country (including NASA missions on SpaceX spacecraft). Privately run missions such as Axiom and Inspiration4 get a separate "US commercial" label.
- **Data checks:** systematic checks (one launch year per mission, countries per year, first flight per country) found and fixed errors such as wrong mission years, verified against NASA and other official sources.

## Limitations

- 2026 is a partial year, so its counts are not complete.
- The analysis shows *what* happened and *when*, not *why* countries joined when they did.
- Names are written differently across sources, so the people-based share is an estimate. Seats are used as the main measure.

## Next steps

- Connect the bursts in participation to their history, such as Soviet and US guest astronaut programs.
- Add sex back into the newer data to study how women's participation has changed.

## Tools

Python, pandas, matplotlib, Google Colab, Tableau Public

## How to run

Open the notebook in Google Colab and choose **Runtime → Run all**. It loads all data from this repo, so no downloads or setup are needed.
