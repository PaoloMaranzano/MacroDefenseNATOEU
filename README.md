# MacroDefenseNATOEU <img src="Logo/MacroDefenseNATOEU_logo.svg" align="right" height="132" alt="MacroDefenseNATOEU logo" />
### A comprehensive dataset on military, social and macroeconomic dynamics in Europe, 1960–2025

This repository hosts the research project on the joint dynamics of military expenditure,
public finances and macroeconomic indicators in European NATO countries. It contains:

* the **DefExp datasets**: harmonised country-year panels on defence expenditure, arms transfers,
  manufacturing and the defence industry, research and development, investment, government
  expenditure, trade, population and labour, built from public data of international sources;
* the **replication packages** of the papers that use them.

**Project leader:** [Prof. Mario Pianta](https://www.sns.it/it/persona/mario-pianta) (Scuola Normale Superiore, Florence, Italy)

**Project members:** [Dr. Paolo Maranzano](https://www.paolomaranzano.net/home) (University of Milano-Bicocca, Milan, Italy), [Dr. Marco Stamegna](https://www.sns.it/it/persona/marco-stamegna) (Scuola Normale Superiore, Florence, Italy) and [Mrs. Sara Mombelli](https://www.linkedin.com/in/sara-mombelli-64053b277/) (Sapienza University of Rome, Rome, Italy)

---

## Repository structure

```
MacroDefenseNATOEU/
├── README.md                                          this file
├── Data/                                              DefExp datasets, release 1960–2025
│   ├── DefExp_CoreEurope_1960_2025 .csv .xlsx .dta    10 countries
│   ├── DefExp_EastEurope_1960_2025 .csv .xlsx .dta    9 countries
│   └── DefExp_NATOEurope_1960_2025 .csv .xlsx .dta    23 countries
├── Documentation/
│   ├── DefExp_1960_2025 - Description .pdf .html      sources, methods and coverage
│   ├── DefExp_1960_2025 - Metadata.xlsx               variables, units, sources, links, coverage
│   └── DefExp_1960_2025 - Extrapolation_log.csv       series extrapolated in the _ext variables
├── Logo/                                              logo of the project (.svg, .png)
├── Previous_releases/
│   └── DefExp_1960_2023/                              release 1960–2023 (xlsx, RData, metadata)
├── StamegnaEtAl2024_PEPSPP/                           replication package, Stamegna et al. (2024)
└── StamegnaEtAl2026_SCED/                             replication package, Stamegna et al. (2026)
```

---

## The DefExp datasets, release 1960–2025

Release of 4 December 2026. The full documentation is in two files:

* the **[description of the datasets](Documentation/DefExp_1960_2025%20-%20Description.pdf)** (PDF): sources,
  treatment of the original data, variables, coverage, known issues and changes with respect to the
  previous release. The same text is in the
  [HTML version](Documentation/DefExp_1960_2025%20-%20Description.html), which must be downloaded and
  opened in a browser;
* the **[metadata workbook](Documentation/DefExp_1960_2025%20-%20Metadata.xlsx)**: one row per variable
  (label, unit, topic, source, original data, definition, aggregation rule, coverage, links to the
  original data, name in the 1960–2023 release) and the sheets `Links`, `Units`, `Countries`,
  `Aggregates`, `Sources`, `Coverage`, `Extrapolations` and `Old names`.

### Datasets and files

There are three datasets. They contain the same 240 variables, with the same names and units, and the
same six country aggregates; they differ only in the countries included.

| Dataset | Countries | Rows | Files |
|---|---|---|---|
| `DefExp_CoreEurope_1960_2025` | 10: Czechia, France, Germany, Hungary, Italy, Netherlands, Poland, Slovak Republic, Spain, United Kingdom | 1,056 | [csv](Data/DefExp_CoreEurope_1960_2025.csv) · [xlsx](Data/DefExp_CoreEurope_1960_2025.xlsx) · [dta](Data/DefExp_CoreEurope_1960_2025.dta) |
| `DefExp_EastEurope_1960_2025` | 9: Bulgaria, Czechia, Estonia, Hungary, Latvia, Lithuania, Poland, Romania, Slovak Republic | 990 | [csv](Data/DefExp_EastEurope_1960_2025.csv) · [xlsx](Data/DefExp_EastEurope_1960_2025.xlsx) · [dta](Data/DefExp_EastEurope_1960_2025.dta) |
| `DefExp_NATOEurope_1960_2025` | 23, the EU members of NATO: Belgium, Bulgaria, Croatia, Czechia, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Italy, Latvia, Lithuania, Luxembourg, Netherlands, Poland, Portugal, Romania, Slovak Republic, Slovenia, Spain, Sweden | 1,914 | [csv](Data/DefExp_NATOEurope_1960_2025.csv) · [xlsx](Data/DefExp_NATOEurope_1960_2025.xlsx) · [dta](Data/DefExp_NATOEurope_1960_2025.dta) |

A fourth dataset, DefExp_NATO (all the NATO allies, in US dollars), is in preparation.

The three formats have the same content:

* `.csv`: comma-separated, missing values as empty cells;
* `.xlsx`: sheet `Data` (the dataset), sheet `Variables` (name, label and unit of each column) and sheet
  `Notes` (countries, aggregates, units and conventions);
* `.dta`: Stata 15 format, with variable labels; missing values are system missing.

### Layout

The datasets are in long format: one row per country (or aggregate) and year, 1960–2025, and one
column per variable. The first four columns identify the row:

| Column | Content |
|---|---|
| `Country` | Country name (World Bank names) or aggregate name |
| `Code` | ISO 3166-1 alpha-3 code of the country, or code of the aggregate |
| `Type` | `Country` or `Aggregate` |
| `Year` | Year, 1960–2025 |

All the years are present for every country and aggregate; the coverage of each series depends on its
source.

### Aggregates

Every dataset contains the same six aggregates:

| Code | Name | Members |
|---|---|---|
| `GIS` | Germany, Italy & Spain | DEU, ITA, ESP |
| `FRUK` | France & United Kingdom | FRA, GBR |
| `CEEU` | Central Eastern EU (Visegrad 4) | CZE, HUN, POL, SVK |
| `CORE10` | Core Europe | the 10 countries of CoreEurope |
| `EAST9` | Eastern Europe | the 9 countries of EastEurope |
| `NATOEU23` | EU members of NATO | the 23 countries of NATOEurope |

Levels are summed over the members, and ratios are ratios of the sums (means of the country ratios
weighted with the denominator). An aggregate has a value in a year only if all its members have data in
that year: partial sums are never reported.

### Variable names and units

Every variable name ends with its unit of measure: `<Concept>_<Unit>`, possibly followed by the suffix
`_ext`.

| Code | Meaning |
|---|---|
| `_MEUR2015` | Million euros, constant 2015 prices and 2015 exchange rates |
| `_MUSDcur` | Million US dollars, current prices and exchange rates |
| `_EUR2015perPers` | Euros per person employed, constant 2015 prices and 2015 exchange rates |
| `_Pers`, `_ThouPers` | Persons, thousand persons |
| `_TIVm` | Million SIPRI trend-indicator values (TIV) |
| `_TIVpct...` | Million TIV per 100 million constant 2015 US dollars of the denominator |
| `_Idx2015` | Index, 2015 = 100 |
| `_LCUperUSD` | National currency units per US dollar, annual average (euro countries: euros, all years) |
| `_Pct<X>` | Percent of X (e.g. `_PctGDP`: percent of GDP) |
| `_ext` (suffix) | Observed values, with the missing years after the last observed year (up to 2025) filled by extrapolation |

For example, `DefExp_MEUR2015` is defence expenditure in millions of euros at constant 2015 prices,
`DefExp_PctGDP` is defence expenditure in percent of GDP, and `GVAmil_PctGVAman` is the value added of
the defence industry in percent of manufacturing value added. The monetary series are values in
national currency deflated with the GDP deflator of the country and converted at the 2015 exchange
rates (the ARDECO series use ARDECO's own deflators; section 4 of the description). The names used in
the 1960–2023 release are listed in the sheet `Old names` of the metadata.

### Sources

| Source | Content | Description |
|---|---|---|
| **NATO**, Defence expenditure of NATO countries | Defence expenditure, total and by category; military personnel | section 5.1 |
| **European Defence Agency**, Defence Data | Defence expenditure by category (including investment, R&D and R&T); personnel | section 5.2 |
| **World Bank**, World Development Indicators | GDP, GDP deflator, exchange rates; government expenditure (total, final consumption, education, health); military expenditure in percent of government expenditure | section 5.3 |
| **SIPRI**, Arms Transfers Database | Arms exports, imports and balance (TIV) | section 5.4 |
| **OECD STAN**, completed with **AMECO** (European Commission) | Value added, employment and investment of manufacturing and of the total economy; value added, employment and investment of the defence industry | section 5.5 |
| **OECD ICIO**, **WIOD** and **Eurostat FIGARO** | Exports and imports of manufacturing and of the total economy, final and intermediate products | section 5.6 |
| **OECD MSTI** | Government budget allocations for R&D (GBARD), civil and defence | section 5.7 |
| **Eurostat**, R&D statistics and national accounts | R&D expenditure by sector, GBARD, investment by asset | section 5.8 |
| **OECD**, national accounts | Investment by asset, including machinery, equipment and weapons systems | section 5.9 |
| **Eurostat**, COFOG | General government expenditure by function | section 5.10 |
| **OECD SOCX** | Public social expenditure | section 5.11 |
| **ARDECO** (European Commission, JRC) | Population and labour force; GDP, value added, employment and investment of industry and of the total economy | section 5.12 |
| **OECD TiVA** (alternative series) | Exports and imports, as in section 5.6 | section 5.13 |
| **Eurostat**, national accounts by industry (alternative series) | Manufacturing and the defence industry, as in section 5.5 | section 5.14 |

The series of the defence industry (`GVAmil`, `EMPmil`, `GFCFmil`) are estimated from six
manufacturing divisions weighted with the shares of the Aerospace and Defence Industrial Ecosystem of
the European Commission. Every variable is linked to the original series it is built from: the page of
the database and the download address of each series are in section 5 of the description and in the
sheets `Variables` and `Links` of the metadata.

### Alternative series

For trade and for manufacturing and the defence industry the datasets contain two versions of the same
variables: the main series (OECD ICIO/WIOD with Eurostat FIGARO; OECD STAN with AMECO) and alternative
series from OECD TiVA (`_TiVA` before the unit, e.g. `EXPman_TiVA_MEUR2015`) and from the Eurostat
national accounts by industry (`_ESTAT` before the unit, e.g. `GVAmil_ESTAT_MEUR2015`). Section 8 of
the description compares the two versions.

### Changes with respect to the 1960–2023 release

* Long format instead of wide tables by year, and variable names with the unit of measure.
* Values in constant 2015 euros instead of constant 2015 US dollars; ratios and growth rates are
  unchanged.
* Three datasets with the same 240 variables, among them the new NATOEurope dataset, and six country
  aggregates in every dataset.
* csv, xlsx and dta formats, with a metadata workbook, a description and links to the original data
  of every variable.
* Data up to 2025, from the latest vintages of all the sources, downloaded through APIs where they
  exist.
* New variables, among them the defence data of the European Defence Agency, defence expenditure in
  current US dollars, employment and investment of the defence industry, the extrapolated `_ext`
  variables and the alternative series.
* Errors of the 1960–2023 release corrected. Logarithms and differences are no longer included: they
  can be computed from the levels.

Section 9 of the description lists all the changes and corrections.

### Previous release (1960–2023)

The files of the 1960–2023 release are kept unchanged in
[`Previous_releases/DefExp_1960_2023`](Previous_releases/DefExp_1960_2023):
`DefExp_CoreEurope_1960_2023` (10 countries, 193 variables) and `DefExp_EastEurope_1960_2023`
(9 countries, 21 variables), in xlsx and RData formats, with the metadata file
`DefExp_Europe_1960_2023 - Metadata.xlsx`. They are in wide format by year (columns `Country`,
`Source`, `Variable`, `1960` … `2023`), with monetary values in constant 2015 US dollars. The release
1960–2025 replaces them.

---

## Replication packages

| Folder | Paper | Content |
|---|---|---|
| [`StamegnaEtAl2024_PEPSPP`](StamegnaEtAl2024_PEPSPP) | Stamegna, Bonaiuti, Maranzano and Pianta (2024), *Peace Economics, Peace Science and Public Policy* | R code and data for the figures of the paper |
| [`StamegnaEtAl2026_SCED`](StamegnaEtAl2026_SCED) | Stamegna, Maranzano, Mombelli and Pianta (2026), *Military deindustrialisation and economic performance in Europe* | Panel dataset (5 countries, 1981–2024), R and Stata code reproducing all tables and figures; see its [README](StamegnaEtAl2026_SCED/README.md) |

Each replication package contains the data used in its paper.

---

## Scientific references and further readings

1. Greenpeace Italia, Spagna e Germania & Sbilanciamoci.info. [Arming Europe: military expenditure and their economic impact in Germany, Italy and Spain](https://www.greenpeace.org/italy/rapporto/19382/leuropa-si-arma/). Nov. 2023
2. Stamegna, M., Bonaiuti, C., Maranzano, P., & Pianta, M. (2024). [The economic impact of arms spending in Germany, Italy, and Spain](https://www.degruyter.com/document/doi/10.1515/peps-2024-0019/html). *Peace Economics, Peace Science and Public Policy*. DOI: 10.1515/peps-2024-0019
3. D'Aprile, F., Koehler, M., Maranzano, P., Pianta, M. & Strazzari, F. (2025). [Europe's military programmes: strategies, costs and trade-offs](https://ideas.repec.org/p/ssa/lemwps/2025-25.html). LEM Working Paper Series No. 2025/25. DOI: 10.57838/sssa/r1fr-jd35
4. Stamegna, M., Maranzano, P., Mombelli, S., & Pianta, M. (2026). The rise and impact of the military economy in Europe. LEM Working Paper Series No. 2026/16.
5. Stamegna, M., Maranzano, P., Mombelli, S., & Pianta, M. (2026). Military deindustrialisation and economic performance in Europe. Working paper.

## How to cite

If you use the database, please cite this repository and the relevant paper above:

> Pianta, M., Maranzano, P., Stamegna, M., & Mombelli, S. *MacroDefenseNATOEU: a comprehensive dataset on military, social and macroeconomic dynamics in Europe, 1960–2025*. Release of 4 December 2026. GitHub repository, https://github.com/PaoloMaranzano/MacroDefenseNATOEU
