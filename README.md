<p align="center"><img src="assets/banner.svg" width="100%" alt="Business: 14,895 API endpoints for AI agents. agentpopulation.com."></p>

# Business API endpoints

**14,895 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,791 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Business_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 14,895.

Selection rule: rows whose title contains one of these words: `business, businesses, commercial, retail`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Business_API_Endpoints_AgentPopulation_part01.csv.gz` | 14,895 |
| `data/Business_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Business_API_Services_AgentPopulation.csv` | 2,791 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| cpuc2016.westus.cloudapp.azure.com | cpuc2016.westus.cloudapp.azure.com | 493 |
| data.ssb.no | data.ssb.no | 339 |
| www.censtatd.gov.hk | www.censtatd.gov.hk | 307 |
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 302 |
| data.ny.gov | data.ny.gov | 188 |
| data.oregon.gov | data.oregon.gov | 181 |
| api.scb.se | api.scb.se | 180 |
| www.stat-search.boj.or.jp | www.stat-search.boj.or.jp | 139 |
| maps2.dcgis.dc.gov | maps2.dcgis.dc.gov | 135 |
| api.uis.unesco.org | api.uis.unesco.org | 128 |

## Examples

- [Residential, Commercial and Site Road Permits (May 2023 to Present)](https://data.princegeorgescountymd.gov/resource/245r-4wz8.json?$limit=5) · data.princegeorgescountymd.gov · 2026-12-16
- [Aire Valley Leeds AAP - Retail Frontages](https://mapservices.leeds.gov.uk/arcgis/rest/services/Public/Strategic_Planning/MapServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · mapservices.leeds.gov.uk · 2026-12-17
- [Central Business District](https://services7.arcgis.com/FMMKUgitF67uKfgb/arcgis/rest/services/planning_p/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of San Angelo (ArcGIS Online) · 2026-12-19
- [Commercial point](https://services2.arcgis.com/CqeHAxo0ujDIfHnl/arcgis/rest/services/Commercial_point/FeatureServer/17/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City Of Grand Prairie, Texas (ArcGIS Online) · 2026-12-20
- [Planning/Retail\_Cannabis\_Dispensaries\_Planning\_Resource / Qualified Building Foo](https://maps.cityofpetaluma.net/mapping/rest/services/Planning/Retail_Cannabis_Dispensaries_Planning_Resource/MapServer/58/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.cityofpetaluma.net · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 13,940, xml 434, csv 326, geojson 195.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
