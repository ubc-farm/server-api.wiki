# Field
Represents a farm field or sub-field with crops

Type | Column | Description
---- | ------ | -----------
`serial` | **field_id** | invisible ID of field
[`Field`](Field.md) | \[parent] | parent field (for sub fields)
`path` | area | geocoded path of field's area, either by itself or inside another
`numeric` | \[grid_widths] | width of each grid row
`numeric` | \[grid_heights] | height of each grid column