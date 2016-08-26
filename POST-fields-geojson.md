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

{ 
  "type": "Feature", 
  "id": 15, 
  "properties": {}, 
  "geometry": {
    "type": "Polygon",
    "coordinates": [[
      [-123.23735475540161, 49.25061102669344],
      [-123.23674857616425, 49.250474462823554],
      [-123.23718309402466, 49.249973725402015],
      [-123.23735475540161, 49.25061102669344],
    ]]
  } 
}
```

## Example Result
```json
{
  "id": 15
}
```



