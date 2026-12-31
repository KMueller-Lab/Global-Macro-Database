# The Global Macro Database

<sub>Commercial users: see the [World Economic Database](https://www.anansidata.com/products/wed) from our partners at Anansi Data Analytics.</sub>

<a href="https://www.globalmacrodata.com" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Website-Visit-blue?style=flat&logo=google-chrome" alt="Website Badge">
</a>

[Link to paper 📄](https://www.globalmacrodata.com/research-paper.html)

This repository complements our paper, **Müller, Xu, Lehbib, and Chen (2025)**, which introduces a panel dataset of **46 core macroeconomic variables (provided as 77 harmonized series) across 239 countries** from historical records beginning in the year **1086** until **2025**, including projections through the year **2031**.

## Features

- **Coverage**: Combines **167 sources**, from international organizations such as the IMF, World Bank, and OECD to historical datasets.
- **Variables**: National accounts, consumption, investment, trade, prices, government finances, interest rates, employment, and financial crises.
- **Source prioritization**: Country-specific sources take priority over international aggregators, for both historical depth and accuracy.
- **Harmonized data**: All data is cleaned, spliced, and chainlinked for consistent cross-country comparison.
- **Metadata**: Variable definitions follow SNA 2008 and are documented in the [technical appendix](https://gmd-releases.s3.ap-southeast-2.amazonaws.com/data/distribute/GMD_TA.pdf).
- **Quarterly releases**: Each release has a version number and release notes.
- **Access**: Download from the website, or load the data with the Python, R, Stata, MATLAB, or Julia packages.

## Data Access

Download the latest release in CSV, Stata, or Excel format from the [website](https://www.globalmacrodata.com/data.html).

**Stata package:**

```stata
ssc install gmd
gmd rGDP, country(FRA)
```

**Python package:**

```bash
pip install global_macro_data
```

```python
from global_macro_data import gmd
df = gmd(version="2026_09", country=["USA", "CHN"], variables=["rGDP", "CPI"])
```

**R package:**

```R
install.packages("devtools")
devtools::install_github("KMueller-Lab/Global-Macro-Database-R")
library(globalmacrodata)
df <- gmd(version = "2026_09", country = c("USA", "CHN"), variables = c("rGDP", "CPI"))
```

**MATLAB and Julia:** see the [MATLAB](https://github.com/KMueller-Lab/Global-Macro-Database-Matlab) and [Julia](https://github.com/KMueller-Lab/Global-Macro-Database-Julia) packages.

## What this repository holds

- `data/helpers/versions.csv` lists every release. The packages read it to check for new versions.
- `data/helpers/release_notes/` holds the notes for each release.
- `code/`, `data/` (apart from `data/helpers/`), `output/` and `docs/` are from the first release (2025_01). They are kept as a replication archive and are not updated. Later releases are built with a separate pipeline that is not public.

Report data errors and package problems as [issues](https://github.com/KMueller-Lab/Global-Macro-Database/issues).

## Releases

We release a new version every quarter. The release schedule and the notes for all past releases are on the [releases page](https://www.globalmacrodata.com/releases.html) and under [GitHub Releases](https://github.com/KMueller-Lab/Global-Macro-Database/releases).

<!-- GMD:CURRENT_RELEASE:BEGIN -->
## Version 2026_12 – Current

### Overview

The 2026_12 release makes several important changes to the GMD. Apart from adding new historical sources and many improvements to the quality of the data, three are particularly worth emphasizing. 

First, a new set of variables converts local currency values to US dollars based on *conversion rates* instead of the official USD exchange rate. This leads to much more reasonable shares of individual countries in total world GDP or trade. For the 2026_12 release, we have kept the naming such that `nGDP_USD` is still based on the official rate, while `nGDP_USD_conv` uses the conversion factor. We plan to change this in the 2027_03 release, given that the version based on a conversion rate is much more useful for almost all applications. 

Second, we completely overhauled the way government revenues, expenditures, and the budget balance are spliced. Specifically, we are now using sources in a way that makes the spliced values much more internally consistent, and further introduced a balancing algorithm that adjusts the revenue and expenditure numbers such that they precisely add up to deficits or surpluses. 

Third, shares of consumption, investment, or trade in GDP are now directly derived within a given source, rather than constructed by dividing the spliced series on these variables by the spliced nominal GDP we construct. The result is more reliable ratios, and we are working on improving the methods used to calculate long-run individual series and derived values such as ratios.

All of these issues are areas we are currently building further improvements for, which will come up over the next several releases. Overall, the 2026_12 release covers 239 countries and 47 variables from 1086 to 2031.

### New citation

We are excited to release an entirely overhauled version of the original research paper introducing the GMD. As a result, we would like to ask users to please cite the GMD as follows:

- Müller, K., Xu, C., and Lehbib, M. (2026). *The Very Long-Run Costs of Financial Crises*. Working Paper.

This new paper subsumes and replaces "The Global Macro Database: A New International Macroeconomic Dataset" (NBER Working Paper No. 33714).

### New variables in US dollars

- We add eleven variables converted at the rates the United Nations and the World Bank use for GDP: `nGDP_USD_conv`, `rGDP_USD_conv`, `rGDP_pc_USD_conv`, `cons_USD_conv`, `hcons_USD_conv`, `gcons_USD_conv`, `inv_USD_conv`, `finv_USD_conv`, `exports_USD_conv`, `imports_USD_conv` and `CA_USD_conv`, and the rate itself as `USDfx_conv`.
- Before 1970, the rate uses the Penn World Table's estimated exchange rates and, where a country had several official rates, the World Bank's price adjusted rate, for example for Poland and Hungary in the 1950s and 1960s.
- The existing `_USD` variables still use the official rate. From the 2027_03 release onwards, the `_USD` variables will use the conversion rate, and the values at the official rate will move to new variables ending in `_USD_official`. `USDfx` remains the official exchange rate.

### Government finances

- **Consistent budgets:** revenue minus spending now equals the budget balance for central government, general government and the combined series.
- **One source for all three:** where a source reports revenue and spending but no balance, its balance is now revenue minus spending, so revenue, spending and the balance come from the same source wherever possible.
- **Headline series before general government data start:** where only data on the central government exist, the combined series now add the percentage point gap between general and central government ratios relative to GDP in the first year where both overlap. This avoids some implausible values.
- **Smoother splicing between sources:** sources are now spliced using overlapping data two years before and after a change in sources, such that one unusual year no longer shifts a whole series.

### Forecasts marked in the data

We now more clearly indicate which values are forecasts. Each variable's own file has a column `forecast`, and the combined file has a column `forecast_<variable>` beside each variable, where 1 marks a forecast and 0 a reported value. A value counts as a forecast when it comes from a source's projections, such as the IMF World Economic Outlook. For government debt and other series that are reported with a substantial lag, forecasts can start several years before the current year.

### New sources

- **Bank of Canada**: broad money (M2) from 2021.
- **Díaz, Lüders and Wagner** (Chile): unemployment from 1833, the real effective exchange rate from 1810 and consumption for 1940–1950.
- **Statistics Finland**: total, household and government consumption for 1860–1949.
- **INSEE** (France): general government accounts from 1949.
- **Hoffmann** (Germany): household and government consumption from 1850.
- **Koutentakis** (Greece): central government revenue for 1833–1939, excluding loans.
- **Ministry of Finance of Japan**: central government accounts for 1896–1936.
- **Statistics Bureau of Japan**: population from 1872 on today's territory, including Okinawa.
- **New Zealand Official Yearbook**: central government accounts in the two world wars.
- **Official Yearbook of the Commonwealth of Australia**: general government debt for 1901–1988.
- **Central Bank of Nigeria** and **IBGE** (Brazil): central government accounts.
- **Prados de la Escosura** (Spain): revised nominal GDP for 1850–1959.
- **Ministry of Finance of Taiwan**: central government accounts for 1981–1999.
- **Bank of England**: broad money (M2) for 1982–2025.
- **Bureau of Economic Analysis** (United States): general government accounts from 1929.
- **De Corso** (Venezuela): household and government consumption for 1830–1949.
- **IMF Government Finance Statistics**: government spending from the cash accounts.
- **ECLAC**: central government accounts from its table of government operations.

### Data quality

- **Central and general government:** historical IMF data are now assigned to central or general government using the IMF's own classification.
- **Shares of GDP:** the shares of consumption, investment, exports and imports now use each source's own GDP rather than the spliced GMD series, such that changes in the underlying sources do not affect these ratios.
- **Government revenue:** revenue now excludes borrowing, aid and debt relief for a few sources that previously included them.
- **Money:** broad money in about 50 countries now follows the sources' definitions of `M2` and `M3`.
- **Bolivia and Uruguay:** `M2` now covers money in the national currency only. Money including dollar deposits is in `M3`.
- **Exchange rates:** where no source quotes an official rate, small territories and colonial era years now use the anchor currency's rate at the legal parity, for example the Falkland pound at par with sterling. This adds about 3,800 exchange rate years in 97 places, and dollar values for GDP and trade in those years.
- **Territory:** France's population now includes the overseas departments throughout.
- **Improved data quality** (thanks to Joseph Francis and Spilios Dimakopoulos): currency units, exchange rates, crisis indicators, current accounts, government budgets and real GDP in many countries, for example Bulgaria's GDP, Korea's historical series and the war years in Greece and New Zealand.

### Acknowledgements

We thank everyone who sent corrections and suggested improvements.


## Version 2026_09


### Overview

The 2026_09 release focuses on data quality and coverage. It corrects hundreds of errors in exchange rates, currency units, and government deficits, and adds seven sources, including historical estimates that take nominal GDP for Spain, Italy, and Portugal back to 1277, 1310, and 1527.

### New Sources

This release adds seven sources, bringing the total to 167.

- **Prados de la Escosura, Álvarez-Nogal and Santiago-Caballero**: annual estimates for preindustrial Spain, 1277–1850, published by the Fundación Rafael del Pino. Spanish nominal GDP now begins in 1277 instead of 1827. The database keeps its existing real GDP and population for Spain.
- **Malanima**: GDP for central and northern Italy, 1310–1913. Italian nominal GDP now begins in 1310 instead of 1861, real GDP in 1310 instead of 1803, and the consumer price index in 1310 instead of 1549, with no gap between 1592 and 1799.
- **Palma and Reis**: a reconstruction of Portuguese economic growth, 1527–1850. It takes real GDP back from 1801 to 1527, nominal GDP from 1827 to 1527, and population from 1800 to 1527; the database already had population for 1600 and 1700. Consumer prices now begin in 1527 instead of 1549, and the gaps in the series up to 1671 are filled.
- **Sultan Nazrin Shah**: expenditure-based national accounts for Malaya, 1900–1939, published by the Economic History of Malaysia project. They are the database's first estimates of nominal GDP, household and government consumption, fixed investment, and inflation for Malaysia before the Second World War. They also replace the earlier real GDP for these years and add exports and imports for 1900–1911, which the trade sources did not cover.
- **Catão and Solomou**: trade-weighted real effective exchange rates for sixteen countries, 1870–1913. For Argentina, Brazil, Chile, China, India, Japan, Mexico, and the United States, these are the first real effective exchange rates before the First World War. For Greece they add 1870–1876; for the other seven countries the database keeps its existing series.
- **Bank of Canada and Bank of England**: sovereign default data for 174 countries, 1960–2024, from the BoC–BoE Sovereign Default Database. They add 101 sovereign debt crises in 64 countries. Three existing crises move one or two years earlier: Ghana from 1966 to 1965, Peru from 1969 to 1968, and India from 1969 to 1967.
- **Asian Development Bank**: an archived version of the Key Indicators Database, which keeps series that the current version no longer provides.

### Updated Sources

- **Laeven and Valencia**: banking crisis dates now come from the latest edition of the systemic banking crises database. It extends coverage from 2017 to 2025 and adds thirteen crises.

### Use with AI agents

The Global Macro Database can now be used directly from AI agents through the [Anansi MCP server](https://mcp.anansidata.com/), which works with any client that supports the Model Context Protocol. For coding agents such as Claude Code and Codex, the open-source [Anansi Data plugin](https://github.com/AnansiDataAnalytics/anansidata-agent-plugin) sets up the connection. After signing in with an Anansi account, an agent can search the series, retrieve observations with their sources, compare and rank countries, and analyse and plot the data.

### Package updates

The [Python](https://github.com/KMueller-Lab/Global-Macro-Database-Python), [R](https://github.com/KMueller-Lab/Global-Macro-Database-R), and [Stata](https://github.com/KMueller-Lab/Global-Macro-Database-Stata) packages have been updated.

### New packages: MATLAB and Julia

New packages load the GMD directly in [MATLAB](https://github.com/KMueller-Lab/Global-Macro-Database-Matlab) and [Julia](https://github.com/KMueller-Lab/Global-Macro-Database-Julia).

### Acknowledgements

We thank everyone who reported errors and suggested improvements.

<!-- GMD:CURRENT_RELEASE:END -->

## Citation

Please cite the dataset as:

```bibtex
@techreport{GMD2025,
  title = {The Global Macro Database: A New International Macroeconomic Dataset},
  author = {M{\"u}ller, Karsten and Xu, Chenzi and Lehbib, Mohamed and Chen, Ziliang},
  institution = {National Bureau of Economic Research},
  type = {Working Paper},
  series = {Working Paper Series},
  number = {33714},
  year = {2025},
  month = {April},
  doi = {10.3386/w33714},
  URL = {http://www.nber.org/papers/w33714},
}
```

## Acknowledgments

The development of the Global Macro Database would not have been possible without the generous funding provided by the Singapore Ministry of Education (MOE) through the PYP grants (WBS A-0003319-01-00 and A-0003319-02-00), a Tier 1 grant (A-8001749- 00-00), and the NUS Risk Management Institute (A-8002360-00-00). This financial support laid the foundation for the successful completion of this extensive project.

## License

The Global Macro Database (GMD) is released under the **GMD Research Use Terms** (Version 1.1), our own license for public-good data. It follows the spirit of CC BY-NC-SA 4.0. Where the two differ, the Research Use Terms govern. The full terms are in [LICENSE](LICENSE) and at [globalmacrodata.com/license.html](https://www.globalmacrodata.com/license.html).

**The short version** (a plain-English summary; the full Research Use Terms are what actually govern):

- **Free for academic use.** Students, faculty, and researchers at universities and academic research institutes, for research meant for publication, teaching, and theses.
- **Also free** for teachers (for the classroom) and non-profit organizations such as charities, foundations, and NGOs (for their non-commercial work).
- **Everyone else**, including companies, needs our written permission.
- **Not for products.** Do not build any part of it, even in derived form, into a product, service, model, index, or paid report.
- **Cite it.** Always credit the GMD and its authors (see Citation above).
- **Do not re-host or rebadge it.** Do not republish the data on another website, API, platform, product, or under another name without explicit, written approval; point people to [globalmacrodata.com](https://www.globalmacrodata.com) so they get the latest data and cite it. You may include the specific data used in a paper in that paper's replication package, clearly labeled as coming from the GMD.
- **Share alike.** If we allow you to build on it and share, keep these same terms.
- **As-is.** No warranty for correctness; we do our best to provide accurate data.

**Unsure whether your use is non-commercial?** Email kmueller@globalmacrodata.com.
