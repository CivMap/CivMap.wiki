- zoom/center on a nation, city, ..., [like this](https://clhenrick.github.io/React-Leaflet-demo/)

### Show/hide claims/markers per zoom level
- zoomed out, you're interested in topography/borders, not single blocks
- zoomed in, you want to see plots/roads

### Time slider
- view old versions of the map, both blocks and claims
- add multiple layers for different snapshots and change transparency

### Upload voxelmap data
- upload data, server converts to tiles, pushes to github as pull request
- github has a nice image diff viewer, good for manual review of the tiles

### Claims
- claim changes are pushed to github repo as
  [geojson](https://help.github.com/articles/mapping-geojson-files-on-github/),
  again nice diff viewer
- users can add, update, delete claims directly on the web page
- claims are associated with browser session/mc account (see below)/...
  so users can update them without manual checking from the operators
- how to handle old/inactive claims?
- overlapping claims? - just shown as overlapping, resolution done by users

### Ingame authentication
- correlation web user <-> player/nl group
- use ingame chat bot to issue tokens
- use nl groups to share claims access
- alternative: private message, auth for single user