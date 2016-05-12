# Field
Represents a farm field or sub-field with crops

Type | Column | Description
---- | ------ | -----------
`serial` | **id** | invisible ID of field
[`integer`](Field.md) | \[parent] | parent field (for sub fields)
`path` | area | path of field's area, either by itself or inside another