# GET fields/geojson/:id

Returns an item in the Fields table as a [`Feature`](https://tools.ietf.org/html/rfc7946#section-3.2).
Each field is represented as a [`Polygon`](https://tools.ietf.org/html/rfc7946#section-3.1.6).
The property `parent` will contain the ID of the parent field, if there is one.

If the ID is omitted from the URL, all the fields will be returned as a [`FeatureCollection`](https://tools.ietf.org/html/rfc7946#section-3.3).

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
GET https://__host__/api/fields/geojson?shallow=off
```

## Example Result
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              -123.23735475540161,
              49.25061102669344
            ],
            [
              -123.23674857616425,
              49.250474462823554
            ],
            [
              -123.23718309402466,
              49.249973725402015
            ],
            [
              -123.23769807815552,
              49.25016631731904
            ],
            [
              -123.23735475540161,
              49.25061102669344
            ]
          ]
        ]
      },
      "properties": {
        "parent": null
      },
      "id": 13
    }
  ]
}
```



