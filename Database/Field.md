# Field
Represents a farm field or sub-field with crops

Type | Column | Description
---- | ------ | -----------
`serial` | **field_id** | invisible ID of field
[`Field`](Field) | \[parent_field] | parent field (for sub fields)
`path` | field_area | geocoded path of field's area, either by itself or inside another
`boolean` | as_tile_values | process path as list of numbers instead of lat,lng positions
`numeric` | \[grid_widths] | width of each grid row
`numeric` | \[grid_heights] | height of each grid column