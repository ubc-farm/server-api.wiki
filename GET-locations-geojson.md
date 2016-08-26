# GET locations/geojson

Returns the items in the Locations table as a [`FeatureCollection`](https://tools.ietf.org/html/rfc7946#section-3.3).
Location coordinates are represented by [`Point`s](https://tools.ietf.org/html/rfc7946#section-3.1.1).

## Resource URL
`https://__host__/api/locations/geojson`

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
GET https://__host__/api/locations/geojson?print=pretty&shallow=false
```

## Example Result
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [-123.237545, 49.250181] },
      "properties": { "name": "Farm Center Building" },
      "id": 1
    },
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [-123.236109, 49.248920] },
      "properties": { "name": "Storage 1" },
      "id": 3
    }
  ]
}
```



