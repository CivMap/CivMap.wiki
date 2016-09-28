- zoom/center on a nation, city, ..., [like this](https://clhenrick.github.io/React-Leaflet-demo/)

### Claims
- users can add, update, delete claims directly on the web page
- claim changes are pushed to fork and proposed via pull request
- how to handle old/inactive claims? - expect users to submit a pull request removing the claim
- overlapping claims? - just shown as overlapping, resolution done by users

### Show/hide claims/markers per zoom level
- zoomed out, you're interested in topography/borders, not single blocks
- zoomed in, you want to see plots/roads

### Time slider
- view old versions of the map, both blocks and claims
- add multiple layers for different snapshots and change transparency

### Upload voxelmap data
- upload data, server converts to tiles, pushes to github as pull request
- github has a nice image diff viewer, good for manual review of the tiles
