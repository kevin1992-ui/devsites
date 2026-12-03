# DevTrack — development opportunities map

A map of development / redevelopment opportunities. Separate from CompTrack (sale comps).

- `properties.csv` — **the property data.** Add or edit properties here; the map reads it on every page load.
- `index.html` — the map app. No data inside; only change it for features or design.
- `scripts/geocode.py` + `.github/workflows/geocode.yml` — whenever `properties.csv` changes, GitHub fills in any blank `lat`/`lng` from the address (Census, then Nominatim) and commits the result.
- `geocode_failures.csv` — properties the geocoder couldn't place. Fix by giving a full street address, or paste coordinates from Google Maps (right-click the spot → click the numbers to copy).

Columns in `properties.csv`:
`id, name, note, type, address, state, lot_size, lot_owned, building_sf, building_owned, occupancy, noi_2025, zoning, highlights, link_label, link_url, details_url, gmaps_url, lat, lng`

- `type` is one of: `Mall`, `Retail center`, `Land / outparcel`, `Office` (sets the pin color and the Asset type filter).
- `highlights` holds one bullet per line inside the cell (Alt+Enter in Excel).
- `link_label` / `link_url` is the optional plan / parcel link shown in the popup.
