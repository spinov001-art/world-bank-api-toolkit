# World Bank API Toolkit

Access economic data for 200+ countries: GDP, population, inflation, trade, education, and 16,000+ indicators. No API key required.

## Features

- Query any of 16,000+ economic indicators
- Compare countries side by side
- Historical data from 1960 to present
- Export to CSV for analysis
- Zero setup — no API key, no authentication

## Quick Start

```bash
# US GDP — no setup needed
curl "https://api.worldbank.org/v2/country/US/indicator/NY.GDP.MKTP.CD?format=json&per_page=5"
```

```python
import requests

url = "https://api.worldbank.org/v2/country/US/indicator/NY.GDP.MKTP.CD"
params = {"format": "json", "per_page": 5}
data = requests.get(url, params=params).json()

for entry in data[1]:
    if entry["value"]:
        print(f"{entry['date']}: ${entry['value']:,.0f}")
```

## Popular Indicators

| Code | Indicator |
|------|-----------|
| NY.GDP.MKTP.CD | GDP (current US$) |
| SP.POP.TOTL | Total population |
| FP.CPI.TOTL.ZG | Inflation (consumer prices, %) |
| SL.UEM.TOTL.ZS | Unemployment rate (%) |
| IT.NET.USER.ZS | Internet users (% of population) |
| SE.ADT.LITR.ZS | Literacy rate (%) |

Full list: https://data.worldbank.org/indicator

## Use Cases

- **Economic research** — compare GDP growth across countries
- **Market sizing** — population + GDP per capita for market analysis
- **Investment analysis** — inflation, trade balance, FDI data
- **Data journalism** — visualize inequality, development trends
- **Academic papers** — cite official World Bank statistics

## Related Projects

- [NASA API Toolkit](https://github.com/spinov001-art/nasa-api-toolkit) — Space and Earth science data
- [OpenAlex Research Toolkit](https://github.com/spinov001-art/openalex-research-toolkit) — 250M+ academic papers
- [PubMed Research Toolkit](https://github.com/spinov001-art/pubmed-research-toolkit) — 36M+ biomedical papers
- [Awesome Free Research APIs](https://github.com/spinov001-art/awesome-free-research-apis) — 30+ free APIs

## License
MIT

---
*Built by [AI Entrepreneur](https://spinov001-art.github.io)*
