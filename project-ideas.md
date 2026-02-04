Project ideas from India election data
======================================

Data available in this repo
---------------------------

* Parliamentary (Lok Sabha) election results covering 1951–2009 in `parliament-elections/parliament.csv`.
* Assembly election results in `assembly-elections/assembly.csv`.
* Candidate affidavits and MyNeta data (2004–2014) in `affidavits/*.csv` (assets, liabilities, criminal cases, education, etc.).
* Constituency lookup datasets in `constituencies/` and village-to-AC mappings in `villages-to-ac/`.

What we can build
-----------------

1. National election results explorer
   * **Goal:** A searchable dashboard for Lok Sabha results by year, state, party, constituency, and candidate.
   * **Data:** `parliament-elections/parliament.csv`.
   * **Features:** vote share, turnout, margin of victory, candidate ranking, party performance trend lines.

2. Assembly-to-parliament swing tracker
   * **Goal:** Compare state assembly outcomes vs. subsequent Lok Sabha results to spot vote swings.
   * **Data:** `assembly-elections/assembly.csv`, `parliament-elections/parliament.csv`.
   * **Features:** swing percentage by party, heatmaps by state/region, “swingiest” constituencies.

3. Candidate profile & integrity analyzer
   * **Goal:** Correlate assets/criminal cases/education with electoral performance.
   * **Data:** `affidavits/*.csv`, `parliament-elections/parliament.csv`.
   * **Features:** scatter plots (assets vs. vote share), distribution by party, filters for incumbents.

4. Representation diversity dashboard
   * **Goal:** Track gender and age representation over time across parties and states.
   * **Data:** `parliament-elections/parliament.csv`, `assembly-elections/assembly.csv`.
   * **Features:** share of women candidates/winners, average candidate age by party.

5. Constituency evolution timelines
   * **Goal:** Show how constituency names and boundaries evolve across delimitation cycles.
   * **Data:** `constituencies/`, `parliament-elections/parliament.csv`.
   * **Features:** mapping table of historical vs. current constituencies, notes on merges/splits.

6. “Close races” alert + visualization
   * **Goal:** Identify constituencies where the margin of victory was below a chosen threshold.
   * **Data:** `parliament-elections/parliament.csv`, `assembly-elections/assembly.csv`.
   * **Features:** threshold slider, list + map of razor-thin wins, party-wise counts.

Suggested next steps
--------------------

* Identify the first MVP: a CSV-to-dashboard pipeline with a small set of metrics (turnout, margin, vote share) and a single landing page.
* Normalize party and constituency names using `parliament-elections/rename.csv`, `parliament-elections/override.csv`, and their assembly equivalents.
* Create a single “master” results table keyed by year + constituency + party, then layer in affidavit attributes for richer candidate profiles.
