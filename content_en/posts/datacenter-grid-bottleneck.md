---
title: "Data center grid bottleneck: Korea, PJM queues and transformers (2026)"
date: 2026-09-03T12:30:00+09:00
lastmod: 2026-12-16T15:00:00+09:00
dataAsOf: "2026-12-16"
categories: ["Nuclear & Energy"]
tags: ["data centers", "transmission", "HVDC", "transformers", "interconnection queue", "PJM", "Oklo"]
description: "Only 1.9% of Seoul-area data center requests cleared (Mar 2026); Hanam's HVDC converter vote failed Dec 8. PJM's queue and Oklo's 750 MW case, as of Dec 2026."
---

1.9 percent. That is the share of Seoul-area data center power applications that had cleared final approval through March 2026, out of 522 filings asking for a combined 33,592 MW, according to a July 2026 tally by CBRE Korea, the real estate services firm. Ten projects made it through.

Not a shortage of power plants. In the first seven months of 2025, the provinces of Gyeongbuk and Jeonnam generated more than 200 percent of the electricity they consumed, while Seoul generated just 7.5 percent of its own, according to data submitted to the National Assembly's Environment and Labor Committee.

Korea has electricity to spare in the east and south. **What it lacks is a way to bring that power to where the data centers want to be.** That is this post's subject, and, as the second half shows, the United States tells the same story in the language of the "interconnection queue."

> **Key takeaways**
> - Seoul-area data center power applications have a 1.9 percent approval rate (as of March 2026). The constraint is transmission lines, substations and transformers, not generation.
> - Korea's flagship East Coast–capital region HVDC line now runs to December 2027 for stage 1, and on December 8, 2026 the government said a resident vote in Hanam had effectively rejected a deal on the converter station at its Seoul end. Transformer lead times worldwide are two to three years.
> - The US PJM grid's average interconnection wait is 40 months. Oklo's 750 MW Virginia project was withdrawn from PJM's study cycle on August 3, 2026 over paperwork, not reactor technology, and FERC declined to put it back on September 24.

## 1. Korea's map problem: power in the east and south, demand in Seoul

IDC Korea, the market research firm, forecast in June 2025 that power demand from Korean data centers would grow from **4,461 MW in 2025 to 6,175 MW in 2028**, about 11 percent a year. The location of that demand is the problem.

Of 290 data center electricity-supply applications received between August 2024 and June 2025, **195 (67 percent) were for the capital region** around Seoul, and together they asked for roughly 20 GW, the output of twenty 1 GW reactors (ministry and utility data disclosed to the National Assembly in July 2025). Of the 19 Seoul-area projects that had completed review by then, four passed.

Three institutions run this process, and international readers will meet them again below.

- **KEPCO** (Korea Electric Power Corporation) is the state-controlled utility that owns the entire transmission and distribution grid and sells nearly all of Korea's electricity. Every data center's power application lands on its desk.
- **MOTIE**, the Ministry of Trade, Industry and Energy, held the energy portfolio until October 1, 2025, when electricity, grid and energy-transition policy (and KEPCO, among 21 agencies) moved to the new **Ministry of Climate, Energy and Environment**; MOTIE, since renamed the Ministry of Trade, Industry and Resources, kept resources and overseas nuclear projects. The 2025 figures above came through MOTIE; the 2026 HVDC notice below came from the new ministry.
- The **grid impact assessment** is a review, created by the Distributed Energy Act (in force since June 14, 2024), that any new load of 10 MW or more anywhere in the country must pass before KEPCO will sign a supply contract. Its scoring favors sites outside the capital region, which is where it bites hardest. It is the gate that produces the 1.9 percent.

The policy intent is to push data centers out of Seoul: distributed-energy special zones and tax incentives are on offer for projects that move to the provinces. But relocated projects join a queue of their own.

As of the end of March 2026, about **9.6 GW of data center applications nationwide were still waiting for approval** (Seoul Economic Daily, citing KEPCO data, August 2026). Wherever a developer builds, it runs into the same wall.

Korean data center power applications, as of the dates shown:

| Measure | Figure | Source |
|---|---|---|
| Seoul-area filings | 522 projects, 33,592 MW (cumulative to Mar 2026) | CBRE Korea, July 2026 |
| Approved | 10 projects ("supply available"), 1.9% | CBRE Korea, July 2026 |
| Filings, Aug 2024–Jun 2025 | 290 nationwide; 195 (67%) Seoul area, about 20 GW | MOTIE/KEPCO data to the National Assembly, July 2025 |
| Backlog | About 9.6 GW nationwide, end of March 2026 | Seoul Economic Daily / KEPCO, August 2026 |

## 2. What takes longer than a power plant: the line and the transformer

### The East Coast–capital region HVDC line

The case that explains Korea's numbers is the **East Coast–capital region HVDC** (high-voltage direct current) transmission line: 280 km built to carry 8 GW from the Shin-Hanul reactors at Uljin and the east coast coal plants to the Seoul area. It was first planned in 2009.

Local opposition changed the route and the technology, and both the stage 1 target (June 2025) and the stage 2 target (June 2026) came and went. In July 2026 the Ministry of Climate, Energy and Environment issued a notice extending the stage 1 (East Coast–Shin-Gapyeong) project period to **December 2027**.

The gateway on the Seoul end is the **Dongseoul converter station** in Hanam, just east of the city. KEPCO won an administrative appeal in December 2024 against the local government's refusal to permit it, but the last local permit was still outstanding and, as of late July 2026, construction had not begun (Korean daily Hankook Ilbo, July 29, 2026). It still had not by mid-December; section 5 covers the failed deal.

KEPCO estimates the delay costs it about **KRW 300 billion (about $220 million) a year**, and some east coast plants have been held below 20 percent utilization for lack of transmission capacity (Hankook Ilbo, July 2026). The country's cheapest electricity is sitting at the far end of a line that does not exist yet.

### Transformers: a global two-to-three-year wait

The second bottleneck is the **transformer**. According to Wood Mackenzie, the average lead time for a power transformer in the United States rose from about 50 weeks in 2021 to **128 weeks in the second quarter of 2025**, and substation-class units passed 160 weeks in 2026. Prices are up 77 percent on 2019.

The shortage runs through the whole supply chain: electrical steel, copper, and the skilled workers who wind the coils. It is not a US problem or a Korean problem; it is the same queue everywhere. A permitted power plant whose transformer arrives in two or three years delivers nothing in the meantime.

![Diagram of the power flow from power plants through the transmission grid to data centers, with the grid marked as the bottleneck, alongside IDC Korea's forecast of Korean data center power demand rising from 4,461 MW in 2025 to 6,175 MW in 2028](/images/datacenter-grid-bottleneck-en.svg)

## 3. The US version: the interconnection queue

In the United States this problem has a name: the **interconnection queue**, the line a generator (or a large load) waits in while the grid operator studies whether it can be connected. At the end of 2025 the projects waiting in US queues totaled about **2,060 GW**, more than the country's entire installed generating capacity (Lawrence Berkeley National Laboratory, "Queued Up 2026").

In PJM, the grid operator for the mid-Atlantic region that includes northern Virginia's data center corridor, the average wait is **40 months** (Carbon Direct analysis, May 2026). The time from application to operation across the region has stretched from under two years in 2008 to more than eight years in 2025 (RMI).

### Oklo's 750 MW Virginia project

Oklo, one of the small modular reactor developers ranked in [our 2026 SMR licensing map](/en/posts/smr-global-status-2026/), ran into this wall in August 2026. In April it applied to PJM for a **750 MW project in Virginia** (in Dominion Energy's zone) combining 150 MW of nuclear, 300 MW of fuel cells and 300 MW of gas.

PJM issued a deficiency notice on May 15 listing six categories. Oklo says it cured them; PJM then posted further comments on its portal on June 24 without notifying the company, among them a request for data on **ride-through**, the ability to keep running through a sudden voltage dip, and on **August 3 withdrew the project from its Cycle 1 study process**, the first full interconnection cycle under PJM's reformed rules.

On August 28 Oklo filed an emergency complaint with the Federal Energy Regulatory Commission (FERC), arguing the withdrawal means a delay of at least 14 months. On September 24 FERC rejected the complaint, finding Oklo had not shown PJM violated its tariff.

That left Oklo two routes back: fix its application and enter PJM's next cycle, or use the Expedited Interconnection Track. Utility Dive reported that missing the current cycle means a delay of at least 18 months. As of mid-December 2026 I could find no public report that Oklo had taken either route.

Nothing in the dispute is about the reactor. **More than a year of schedule is riding on connection paperwork**. That is what a queue weighs.

## 4. So should we build plants closer to the demand?

Here the argument splits, in Korea as in the US. One side says: put generation (gas plants, and eventually SMRs) close to Seoul and bypass the long lines. The other says: the country already has surplus generation, so grid investment and moving demand out of the capital should come first.

Each side has a fair point against the other. The "build near demand" camp points to the reality that a single transmission line can take more than a decade. The "grid first" camp answers that a plant built next to Seoul still needs the same substations and transformers, so it changes the length of the wire but not the queue for the equipment.

US tech companies have found a third way around the queue: buy the output of reactors that are already connected. That is why the near-term hyperscaler deals favor running plants, restarts and uprates, as our post on [why big tech buys power from existing nuclear plants](/en/posts/big-tech-existing-nuclear-plants/) explains. Existing reactors already have their grid connection.

Environmental groups take a third position. Green Korea and the Green Transition Institute argued in August 2026 that the AI data center demand in the draft 12th Basic Plan rests on uncertain corporate investment plans and should be re-examined before it justifies new plants (Kyunghyang Shinmun, August 20, 2026).

With Korea's 12th Basic Plan for Electricity Supply and Demand, the government's rolling 15-year power plan, still unfinished and the new-reactor question still open (see [our post on the new-reactor debate](/en/posts/new-reactor-public-debate/)), the two camps agree on one thing: **the cost of the grid ends up in the electricity bill**, whichever way it is built. That includes SMRs. Where those fit into Korea's plans, our [i-SMR status report](/en/posts/korean-smr-ismr-status/) follows on its own. My own worry is simpler than either camp's case: the hotter the argument over which kind of power plant to build, the further the slowest item on the list, the wire, slips down the agenda.

## 5. What changed between October and December 2026

The short version: the rules moved, the wires did not.

### Korea

- **Tighter gate for Seoul**. On November 15, 2026 the Ministry of Climate, Energy and Environment announced that the grid impact assessment, run as a pilot since August 2024, now has a formal regulation, effective November 16. The pass mark for capital-region data centers rose from 70 to 75 points, a new "power-use density" item deducts 5 points in crowded areas, and approval notices can no longer be transferred and expire after one year (one extension allowed). The ministry promised a detailed manual by the end of 2026 and an online filing system in early 2027.
- **A deal, then a no vote**. A consultative body of the ministry, KEPCO, residents of Hanam's Gamil district and the local lawmaker's office, set up on August 26, met 17 times and reached a draft agreement on the Dongseoul converter station, announced November 25 (Korean daily Segye Ilbo). Residents of 18 apartment complexes then voted on it. On December 8, with 17 of the 18 complexes counted, the ministry reported 57.3 percent against and 42.7 percent for, on turnout of about 60.7 percent, and called the deal effectively rejected (ministry press release, December 8, 2026).
- **The legal route**. On December 10 KEPCO said it would start procedures under the National Grid Expansion Special Act within the year. If the plan is approved under that act, building permits and other local consents are deemed granted. On December 14 Hanam's mayor urged KEPCO to stop pushing the project through unilaterally and restated the city's position that it would not grant a building permit without residents' acceptance (Kukinews, December 14, 2026).
- **What it means for the line**. Each stage of the HVDC line carries 4 GW. Stage 1 runs 230 km from Uljin to the Shin-Gapyeong converter, and its completion date has slipped to December 2027. Stage 2 is the 50 km leg into Dongseoul. A KEPCO bid notice puts that line work at 44 months, so it would finish in the second half of 2030 at the earliest even with an immediate start (Seoul Economic Daily, December 8, 2026).
- **The demand number is in dispute**. The August 2026 re-forecast for the 12th Basic Plan raised the 2040 net increase in data center peak demand to 11.9 GW, from about 4 GW in April. At the October 6 parliamentary audit, Climate Minister Kim Sung-hwan conceded the figure may be partly overestimated (SBS and YTN reports, October 6, 2026). The government draft, first due in October, had been pushed to December. As of December 16 it had not appeared, and the opposition People Power Party's policy chief, Im Yi-ja, hosted a National Assembly forum that day asking why it was late.

### United States

- **PJM's first reformed cycle is in study**. Phase I of Cycle 1 started September 28, 2026 with 617 projects totaling about 169 GW, down from 811 applications; gas leads with 81 GW and nuclear accounts for 17.6 GW. PJM describes the study as a one-to-two-year process (PJM Inside Lines, September 30, 2026).
- **The fast lane has its first users**. PJM accepted its first three Expedited Interconnection Track projects in October 2026 and a fourth on November 10: three battery projects of 500 to 860 MW and a 455 MW upgrade at an existing gas plant, all expected online in mid-2029. The track takes up to 10 projects a year of at least 250 MW that can run within three years, and it closes at the end of 2027. None of the four is nuclear.
- **Capacity prices**. PJM's July 2026 auction for 2028/29 cleared at its $325/MW-day cap and came in 6,831 MW short of the reliability requirement, with data center load named as a driver. Bidding for the 2029/30 auction ran December 9 to 15, against a forecast peak of 171,916 MW, 3.6 percent above the previous auction. Results are due December 22, 2026.

Nothing newer than the figures in section 2 has come from Wood Mackenzie on transformers, or from Berkeley Lab on queue totals, as of this update.

## Where this goes next

The next six months are mostly paperwork, which is the point of this post. In Korea, watch whether the ministry approves the Dongseoul plan under the special act and whether Hanam takes it to court, and whether the Shin-Gapyeong section is finished by its December 2027 deadline. The 12th Basic Plan draft will show whether the 11.9 GW data center figure survives.

In the US, PJM's 2029/30 auction results on December 22 will show whether data center load keeps prices pinned at the cap. Oklo still has the next cycle or the expedited track open to it. Which one it uses, and when, will say a lot about how much room PJM's rules leave for nuclear-linked projects. Speaking as someone trained in nuclear engineering, I find it telling that a year of reactor schedule can hinge on a ride-through model. The physics was never the question.

## Industry note

The value chain here sits one step downstream of the power plant: transformers, switchgear, cables and transmission construction. In Korea, HD Hyundai Electric (KRX: 267260) and Hyosung Heavy Industries (KRX: 298040) make ultra-high-voltage transformers with large North American export shares, LS ELECTRIC (KRX: 010120) and Jeryong Electric (KOSDAQ: 033100) cover substation and distribution equipment, and LS Corp (KRX: 006260, parent of unlisted LS Cable & System) and Taihan Cable & Solution (KRX: 001440) supply HVDC cable. In the US, GE Vernova (NYSE: GEV), Quanta Services (NYSE: PWR) and Eaton (NYSE: ETN) cover grid equipment, transmission construction and data center power distribution. A two-to-three-year lead time means a full order book, but capacity additions and permitting delays change when that revenue arrives; our [Korean guide to nuclear-sector stocks](/posts/nuclear-stocks-guide/) (in Korean) covers the reactor side.

> This section is provided to help understand the industry and is not a recommendation to buy or sell any security. Investment decisions and their consequences are the reader's own.

---

*Sources: IDC Korea, Korean data center power demand forecast (June 2025); MOTIE and KEPCO, data center electricity-supply application status submitted to the National Assembly (July 2025); CBRE Korea, data center grid impact assessment status (July 2026); Ministry of Climate, Energy and Environment Notice No. 2026-168 on the East Coast–Shin-Gapyeong HVDC project period (July 2026); Hankook Ilbo and Kyeongin Ilbo reports on the Dongseoul converter station (2026); Seoul Economic Daily, KEPCO nationwide data center grid impact assessment status (August 2026); Kyunghyang Shinmun report on civic groups' response to the 12th Basic Plan demand forecast (August 2026); Wood Mackenzie transformer lead-time surveys (2025–2026, as reported by POWER and Data Center Knowledge); PJM interconnection reform materials (2026); Carbon Direct, PJM and ERCOT queue analysis (May 2026); RMI, "PJM's Speed to Power Problem" (2025); Lawrence Berkeley National Laboratory, "Queued Up 2026"; Utility Dive reporting on Oklo's FERC complaint EL26-101 (2026); Utility Dive, "FERC rejects Oklo complaint" (September 25, 2026); Shin & Kim client note on the Ministry of Climate, Energy and Environment (September 2025); Kim & Chang note on the Distributed Energy Act enforcement decree (2024); Ministry of Climate, Energy and Environment press release on the grid impact assessment regulation (November 15, 2026); Segye Ilbo on the Dongseoul consultative agreement (November 25, 2026); Ministry of Climate, Energy and Environment press release on the Dongseoul resident vote (December 8, 2026); Kukinews on Hanam's response (December 14, 2026); Seoul Economic Daily on HVDC stage 1 and 2 schedules (December 8, 2026); Korean press reports on KEPCO's special-act plan (December 10, 2026); SBS and YTN on the October 6 parliamentary audit (2026); Asia Time on the December 16 National Assembly forum (December 16, 2026); PJM Inside Lines on Cycle 1 Phase I (September 30, 2026), Expedited Interconnection Track acceptances (November 10, 2026), the 2028/2029 capacity auction (July 14, 2026) and the 2029/2030 auction opening (December 9, 2026); PJM, 2029/2030 Base Residual Auction planning parameters (2026); company investor relations materials*
