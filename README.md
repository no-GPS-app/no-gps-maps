# Offline maps

Map packages for offline use. An app reads the list and downloads the files from [Releases](../../releases). There is no code here.

## License
The data is © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). These packages are derived from it and are offered under the same license.

- Roads, routes and street names: extracts by [Geofabrik](https://download.geofabrik.de/).
- The visible map (`.pmtiles`): [Protomaps](https://protomaps.com/) basemap.

## Files
- `regions.json`: the list of regions, with the size and SHA-256 of every file.
- `<region>-<version>.<file>`: the files of one region.
