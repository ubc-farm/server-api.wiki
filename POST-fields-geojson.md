# POST fields/geojson

Save a new field to the database, in GeoJSON format. Three types of GeoJSON are accepted: `FeatureCollection` (multiple fields), `Feature` (a single new field), and `Polygon` (a field without metadata).

The ID of the newly added item will be returned as a JSON object. If a FeatureCollection was sent, an array of IDs will be returned instead of a single string.

## Resource URL
`https://__host__/api/fields/geojson`

## Parameters

### shallow
*optional*  
If true, any non-primitive values in the data are replaced with `true`.  
**Example Values:** `true`

### print
*optional*  
Changes the format of the response. 
If equal to `silent`, a blank 204 response is sent instead of the data. 
If equal to `pretty`, the JSON response is prettified and indented with 2 spaces.  
**Example Values:** `pretty`

## Example Request
```http
POST https://__host__/api/fields/geojson
Content-Type: application/json;
```

## Example Result
```json
{
  "id": 15
}
```



