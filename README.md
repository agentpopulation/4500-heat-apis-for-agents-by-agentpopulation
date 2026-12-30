<p align="center"><img src="assets/banner.svg" width="100%" alt="Heat: 4,589 API endpoints for AI agents. agentpopulation.com."></p>

# Heat API endpoints

**4,589 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 798 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Heat_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 4,589.

Selection rule: rows whose title contains one of these words: `heat`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Heat_API_Endpoints_AgentPopulation_part01.csv.gz` | 4,589 |
| `data/Heat_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Heat_API_Services_AgentPopulation.csv` | 798 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization YiULsZbgRKmBtdZN | services1.arcgis.com | 723 |
| ArcGIS organization OUQwbZ6ksl00EH8C | services7.arcgis.com | 163 |
| ArcGIS organization kyLfDqVmzSZv0gaI | services8.arcgis.com | 147 |
| gis.furman.edu | gis.furman.edu | 131 |
| ArcGIS organization b3fMqPOmotX6SV4k | services.arcgis.com | 124 |
| ArcGIS organization ExyJzTcsynkxtIkq | services5.arcgis.com | 79 |
| ArcGIS organization JmSyAMvJJkgxqun6 | services.arcgis.com | 75 |
| ArcGIS organization HO0zfySJshlD6Twu | services3.arcgis.com | 72 |
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 59 |
| ArcGIS organization MIehSlAyyolGiss1 | services.arcgis.com | 49 |

## Examples

- [Medical Examiner-Coroner, Heat-Related dataset](https://data.sccgov.org/resource/63j9-dnyx.json?$limit=5) · data.sccgov.org · 2026-12-16
- [Urban heat island factors CJC](https://services2.arcgis.com/RQcpPaCpMAXzUI5g/arcgis/rest/services/Urban%20heat%20island%20factors%20CJC/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization RQcpPaCpMAXzUI5g · 2026-12-17
- [Urban Heat Islands Factors ranis](https://services1.arcgis.com/YiULsZbgRKmBtdZN/arcgis/rest/services/Urban%20Heat%20Islands%20Factors%20ranis/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization YiULsZbgRKmBtdZN · 2026-12-17
- [Residential areas - Heat (Baseline Scenario)](https://services5.arcgis.com/ExyJzTcsynkxtIkq/arcgis/rest/services/Italy_advanced_map_viewer/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization ExyJzTcsynkxtIkq · 2026-12-19
- [Urban heat island factors enriched Idil](https://services.arcgis.com/JmSyAMvJJkgxqun6/arcgis/rest/services/Urban%20heat%20island%20factors%20enriched%20Idil/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization JmSyAMvJJkgxqun6 · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 4,481, xml 56, geojson 30, csv 22.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
