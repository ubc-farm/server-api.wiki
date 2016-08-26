# `/api/locations/geojson`

Returns the items in the Locations table as a [`FeatureCollection`](https://tools.ietf.org/html/rfc7946#section-3.3).
Each Feature represents a location row: The `.id` member corresponds to the database ID, and `.properties.name` corresponds to the name of the location. The geometry of the Feature will be a [`Position`](https://tools.ietf.org/html/rfc7946#section-3.1.1) corresponding to the location's stored x and y coordinates.

## Query parameters
| Param | Type | Description |
| ----- | ---- | ----------- |
| [query.shallow] | `boolean` | If true, any non-primitive values in the data are replaced with `true`. |
| [query.print] | `string` | If equal to `'silent'`, a 204 response is sent instead of the data. If equal to `'pretty'`, the JSON response is prettified and indented with 2 spaces. |




