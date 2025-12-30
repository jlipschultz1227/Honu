# Summary Analysis of Hawaiian Green Turtle (*Chelonia mydas*) Dataset

## Dataset Overview
**Dataset file:** `combined_database2.xlsx` (primary resighting database from the MTBAP program, supplemented with recent 2021–2022 records)  
**Time range:** Observations span from the early 1970s (Lalo nesting data from 1973) through 2022. Abundance surveys for the Northwestern Hawaiian Islands (NWHI) cover 1983–2022, with some islands having shorter intervals (e.g., Midway 1992–2020).  
**Total unique tagged turtles with sex information:** 9,246 (7,473 female, 1,773 male).  
**Total records (rows)** in the combined dataset is not explicitly reported; however, the file size (~5.8 MB) suggests several thousand individual sighting events.

## Key Patterns and Findings

### 1. Population Demographics
- **Sex ratio** among tagged turtles is heavily skewed toward females (≈80.8 % female, 19.2 % male). This bias likely reflects greater tagging effort on nesting beaches.
- **Movement between islands** is relatively rare: only **140 turtles** (≈1.5 % of tagged individuals) have been recorded at more than one island.
- Of those moving turtles, **139** used exactly two islands; a single individual (turtle ID 5579) was observed on three islands (Lalo, Manawai, and Kapou).

### 2. Temporal and Spatial Movement
- **15 turtles** were sighted on two different islands within the same calendar year, indicating rapid inter‑island movement, often between nesting (Lalo) and foraging habitats.
- **Lalo (French Frigate Shoals)** is the primary nesting site. Among the 116 moving females with known sex, **94** were confirmed Lalo nesters.
- The most frequent connections from Lalo are to **Manawai (Pearl & Hermes Reef)** and **Midway**, consistent with post‑nesting dispersal patterns.

### 3. Island‑Level Connectivity (based on resightings of moving turtles)
| Island (code) | Most frequent paired islands |
|---------------|------------------------------|
| LISI (Lisianski) | FFS, PEAR, MIDW, LAYS, KURE, NECK |
| MIDW (Midway)    | FFS, PEAR, LISI, LAYS, KURE, NECK |
| PEAR (Pearl & Hermes) | FFS, MIDW, LISI, LAYS, KURE, NECK |
| LAYS (Laysan)   | FFS, PEAR, LISI, MIDW, KURE, NECK |
| NECK (Necker)   | FFS, PEAR, LISI, MIDW, KURE, LAYS |
| KURE (Kure)     | FFS, PEAR, LISI, MIDW, NECK, LAYS |

(Counts for each pairing are available in the `Resights.Rmd` analysis.)

### 4. Abundance Trends (from `AbundanceData.xlsx`)
- Maximum daily basking counts vary considerably among islands and years.
- Laysan, Lisianski, Pearl & Hermes, and Midway show generally increasing or stable basking numbers over the last four decades.
- Kure and Necker have lower abundances, with fewer than 10 turtles recorded in peak years.

## Data Limitations and Open Questions
- **Sex unknown:** A portion of records have sex recorded as “U” (unknown) and are excluded from sex‑based summaries.
- **Tagging bias:** Because tagging is concentrated on nesting females, the observed sex ratio and movement patterns may not represent the true population structure.
- **Temporal gaps:** Survey effort is not uniform across years or islands; some islands have multi‑year gaps in monitoring.
- **Recent data:** The dataset includes records through 2022, but newer surveys may not yet be incorporated.

## Suggestions for Further Analysis
1. **Seasonal movement modeling:** Use date and island fields to infer seasonal migration routes and residence times.
2. **Size‑class trends:** Examine `SizeData.xlsx` to explore growth rates and size‑structure changes over time.
3. **Climate linkages:** Correlate abundance and movement patterns with oceanographic indices (e.g., ONI data provided in `ONI_Data.xlsx`).
4. **Population viability:** Integrate resighting and abundance data into a demographic model to assess population trajectory under different conservation scenarios.

---

*This summary is based on an initial review of the Excel files and the accompanying R Markdown scripts in the Honu repository. It is intended to help other researchers quickly grasp the scope and main features of the dataset.*