# UK postcode areas and districts: GeoJSON, SVG, CSV

Borders of 2,683 postcode districts (M1, EH12, SW1) and 121 postcode areas (M, EH, SW), with place names. For choropleth maps, sales territories, delivery zones and store finders. Free for any use, also commercial, with one line of credit.

![Map of UK postcode areas](uk-postcode-area-map-labelled.png)

| File | What it is |
|---|---|
| [`uk-postcode-districts.geojson`](uk-postcode-districts.geojson) | 2,683 districts, real coordinates (WGS 84), 3.5 MB. Properties: `district`, `area`, `area_name`, `places` |
| [`uk-postcode-areas.geojson`](uk-postcode-areas.geojson) | 121 areas, 573 KB. Properties: `area`, `name` |
| [`uk-postcode-districts.csv`](uk-postcode-districts.csv) | `district`, `area`, `area_name`, `places`, `postcodes` (how many are in use), `councils` (every council with at least 5% of the postcodes of the district, largest first; October 2026) |
| [`uk-postcode-area-map.svg`](uk-postcode-area-map.svg) | Blank map of areas, each a shape with an id such as `postcode-SW` |
| [`uk-postcode-area-map-labelled.svg`](uk-postcode-area-map-labelled.svg) | The same with letters |

## Use it

From a full postcode to its district and area:

```js
const district = p => p.replace(/\s/g, "").toUpperCase().slice(0, -3).match(/^[A-Z]+\d+/)[0];
const area = p => p.trim().toUpperCase().match(/^[A-Z]+/)[0];
district("SW1A 1AA");  // "SW1"
district("m11ae");     // "M1"
area("EH12 9DN");      // "EH"
```

Colour the districts in Leaflet:

```js
const url = "https://cdn.jsdelivr.net/gh/geoteamjulius/uk-postcode-geojson@v1.0.3/uk-postcode-districts.geojson";
const sales = { M1: 120, SW1: 80 };
const districts = await (await fetch(url)).json();
L.geoJSON(districts, {
  attribution: districts.attribution,
  style: f => ({ weight: 0.5, color: "#666", fillOpacity: 0.7, fillColor: sales[f.properties.district] ? "#1b64be" : "#eee" })
}).addTo(map);
```

No code: [paste a list of postcodes and get a heat map](https://geoteam.app/uk-postcode-map/) in the browser. The list is not sent anywhere. For sales reps, franchises or delivery zones we also make [a finished territory map for print](https://geoteam.app/postcode-territory-map/) (£49).

## How close are the borders?

There is no free official file of postcode borders. These are drawn from the 1.7 million postcodes in Ordnance Survey's Code-Point Open: every place belongs to the district of the nearest postcode. They are close to the real borders, but not official.

As a check, one postcode in fifty (35,219) was left out of the drawing. Of those, 96.5% fall inside their own district and 98.5% inside their own area in the district file. Some of the misses are on the coast, because the coastline is simplified.

- Central London districts that add a letter are one district here: SW1A and SW1P are both SW1.
- Northern Ireland is one area, BT, in the areas file. It has no districts, because its postcodes are not in the open list.
- Districts of a single company or sorting office, such as BS99 or LS98, are not drawn.
- Jersey, Guernsey and the Isle of Man are not included.
- Outlines follow the GeoJSON standard (RFC 7946: outer rings counterclockwise). `d3.geoPath` with a geographic projection expects the opposite order, so run the file through [`@turf/rewind`](https://www.npmjs.com/package/@turf/rewind) with `{ reverse: true }` first. Leaflet, Mapbox, MapLibre, QGIS and PostGIS need no change.
- Borders are simplified. To look up a single postcode, use Code-Point Open itself, not a point-in-polygon test.

## Licence and credit

The data is under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Keep this line with the map or in your credits:

> Contains OS data © Crown copyright and database right 2026. Contains Royal Mail data © Royal Mail copyright and database right 2026. Contains National Statistics data © Crown copyright and database right 2026.

The coast and Northern Ireland come from [Natural Earth](https://www.naturalearthdata.com/) (public domain).

## More maps

[US 3-digit ZIP code areas](https://github.com/geoteamjulius/us-zip3-geojson) · [SVG maps of 55 countries with ISO codes](https://github.com/geoteamjulius/region-maps-svg) · [Odoo module that colours UK postcode areas from your orders](https://apps.odoo.com/apps/modules/20.0/sales_region_map) (paid)

Made with the help of AI by [MB Geoteam](https://geoteam.app/), Lithuania. Not connected with Ordnance Survey or Royal Mail. Found a mistake? [Open an issue](https://github.com/geoteamjulius/uk-postcode-geojson/issues).
