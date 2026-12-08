# El Salvador — OpenStreetMap places and cities

The named places and the cities of **El Salvador** (SV), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 40,050 places in 4 part(s) of this repository
- 5,147 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **16 cities**, **262 towns** and 4,869 smaller settlements, 5,147 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Ahuachapán | city | 13.9234 | -89.8463 |
| Chalatenango | city | 14.0414 | -88.9394 |
| Cojutepeque | city | 13.7217 | -88.9345 |
| La Unión | city | 13.3371 | -87.8431 |
| Lourdes | city | 13.7262 | -89.3686 |
| San Francisco Gotera | city | 13.6952 | -88.1061 |
| San Juan Nonualco | city | 13.5052 | -88.8979 |
| San Miguel | city | 13.4804 | -88.1772 |
| San Salvador | city | 13.6976 | -89.1912 |
| San Vicente | city | 13.6433 | -88.7836 |
| Santa Ana | city | 13.9948 | -89.5566 |
| Santa Tecla | city | 13.6738 | -89.2886 |
| Sensuntepeque | city | 13.8762 | -88.6285 |
| Sonsonate | city | 13.7206 | -89.7275 |
| Usulután | city | 13.3438 | -88.4382 |
| Zacatecoluca | city | 13.5073 | -88.8702 |
| Acajutla | town | 13.5898 | -89.8298 |
| Agua Caliente | town | 14.1853 | -89.2272 |
| Aguilares | town | 13.9584 | -89.1871 |
| Alegría | town | 13.5080 | -88.4894 |
| Anamorós | town | 13.7415 | -87.8715 |
| Antiguo Cuscatlán | town | 13.6733 | -89.2416 |
| Apaneca | town | 13.8589 | -89.8040 |
| Apastepeque | town | 13.6679 | -88.7796 |
| Apopa | town | 13.8013 | -89.1791 |
| Arambala | town | 13.9209 | -88.1337 |
| Arcatao | town | 14.0937 | -88.7491 |
| Armenia | town | 13.7454 | -89.5006 |
| Atiquizaya | town | 13.9743 | -89.7550 |
| Ayutuxtepeque | town | 13.7353 | -89.2001 |
| Azacualpa | town | 13.9897 | -88.9834 |
| Berlín | town | 13.4971 | -88.5303 |
| Bolívar | town | 13.5740 | -87.9530 |
| Cacaopera | town | 13.7722 | -88.0785 |
| California | town | 13.4418 | -88.4633 |
| Caluco | town | 13.7253 | -89.6616 |
| Cancasque | town | 13.9743 | -88.8523 |
| Candelaria | town | 13.6890 | -88.9755 |
| Candelaria de la Frontera | town | 14.1150 | -89.6503 |
| Cantón Guarjila | town | 14.0240 | -88.8830 |
| Cantón San Antonio Silva | town | 13.3925 | -88.0306 |
| Cara Sucia | town | 13.7773 | -90.0324 |
| Carolina | town | 13.8492 | -88.3062 |
| Chalchuapa | town | 13.9853 | -89.6802 |
| Chamoco | town | 13.6020 | -88.6325 |
| Chapeltique | town | 13.6366 | -88.2640 |
| Chilanga | town | 13.7219 | -88.1207 |
| Chiltiupán | town | 13.5914 | -89.4671 |
| Chinameca | town | 13.5122 | -88.3480 |
| Chirilagua | town | 13.2196 | -88.1381 |
| Cinquera | town | 13.8886 | -88.9601 |
| Citalá | town | 14.3749 | -89.2140 |
| Ciudad Arce | town | 13.8403 | -89.4438 |
| Ciudad Barrios | town | 13.7659 | -88.2713 |
| Ciudad Delgado | town | 13.7226 | -89.1705 |
| Coatepeque | town | 13.9254 | -89.5043 |
| Colón | town | 13.7048 | -89.3413 |
| Comacarán | town | 13.5300 | -88.0659 |
| Comalapa | town | 14.1398 | -88.9562 |
| Comasagua | town | 13.6373 | -89.3768 |

The other 218 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
