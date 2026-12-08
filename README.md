# Djibouti — OpenStreetMap places and cities

The named places and the cities of **Djibouti** (DJ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 6,632 places in 1 part(s) of this repository
- 275 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **12 towns** and 262 smaller settlements, 275 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Djibouti جيبوتي | city | 11.5937 | 43.1473 |
| Ali Addé علي عدي | town | 11.1299 | 42.8897 |
| Ali Sabieh علي صبيح | town | 11.1494 | 42.7059 |
| Ali Sabieh علي صبيح | town | 11.1561 | 42.7045 |
| Artà عرتا | town | 11.5220 | 42.8394 |
| Balbala بلبالا | town | 11.5560 | 43.1128 |
| Balho بالهو | town | 12.0598 | 42.1940 |
| Dikhil دخيل | town | 11.1071 | 42.3687 |
| Dorra درة | town | 12.1491 | 42.4765 |
| Holl-Holl هلهول | town | 11.3096 | 42.9278 |
| Obock أبخ | town | 11.9640 | 43.2922 |
| Tadjoura تجرة | town | 11.7857 | 42.8847 |
| Yoboki يوبوكي | town | 11.5081 | 42.1037 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
