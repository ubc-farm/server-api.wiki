<a name="module_lib/react-table"></a>

# lib/react-table

* [lib/react-table](#module_lib/react-table)
    * [~computeColumns(data)](#module_lib/react-table..computeColumns) ⇒ <code>Set.&lt;K&gt;</code>
    * [~HeaderRow()](#module_lib/react-table..HeaderRow) ⇒ <code>Generator.&lt;ReactElement&gt;</code>
    * [~THead()](#module_lib/react-table..THead) ⇒ <code>ReactElement</code>
    * [~TableRowCells()](#module_lib/react-table..TableRowCells) ⇒ <code>Generator.&lt;ReactElement&gt;</code>
    * [~TableBodyRows()](#module_lib/react-table..TableBodyRows) ⇒ <code>Generator.&lt;ReactElement&gt;</code>
    * [~TBody()](#module_lib/react-table..TBody) ⇒ <code>ReactElement</code>
    * [~Table()](#module_lib/react-table..Table) ⇒ <code>ReactElement</code>
    * [~filterSet()](#module_lib/react-table..filterSet) ⇒ <code>Set</code>

<a name="module_lib/react-table..computeColumns"></a>

## lib/react-table~computeColumns(data) ⇒ <code>Set.&lt;K&gt;</code>
Computes the columns used by the table data

**Kind**: inner method of <code>[lib/react-table](#module_lib/react-table)</code>  
**Returns**: <code>Set.&lt;K&gt;</code> - the unique columns  

| Param | Type |
| --- | --- |
| data | <code>Set.&lt;Map.&lt;K, any&gt;&gt;</code> | 

<a name="module_lib/react-table..HeaderRow"></a>

## lib/react-table~HeaderRow() ⇒ <code>Generator.&lt;ReactElement&gt;</code>
**Kind**: inner method of <code>[lib/react-table](#module_lib/react-table)</code>  

| Param | Type |
| --- | --- |
| props.columns | <code>Set.&lt;node&gt;</code> | 
| props.onColumnClick | <code>function</code> | 
| props.headerTransformer | <code>function</code> | 
| [props.th] | <code>ReactElement</code> | 

<a name="module_lib/react-table..THead"></a>

## lib/react-table~THead() ⇒ <code>ReactElement</code>
**Kind**: inner method of <code>[lib/react-table](#module_lib/react-table)</code>  
<a name="module_lib/react-table..TableRowCells"></a>

## lib/react-table~TableRowCells() ⇒ <code>Generator.&lt;ReactElement&gt;</code>
**Kind**: inner method of <code>[lib/react-table](#module_lib/react-table)</code>  

| Param | Type |
| --- | --- |
| props.row | <code>Map.&lt;K, ReactElement&gt;</code> | 
| props.columns | <code>Set.&lt;K&gt;</code> | 
| props.transformer | <code>function</code> | 
| [props.td] | <code>ReactElement</code> | 

<a name="module_lib/react-table..TableBodyRows"></a>

## lib/react-table~TableBodyRows() ⇒ <code>Generator.&lt;ReactElement&gt;</code>
**Kind**: inner method of <code>[lib/react-table](#module_lib/react-table)</code>  

| Param | Type |
| --- | --- |
| props.data | <code>Set.&lt;Map.&lt;K, ReactElement&gt;&gt;</code> | 
| props.onRowClick | <code>function</code> | 

<a name="module_lib/react-table..TBody"></a>

## lib/react-table~TBody() ⇒ <code>ReactElement</code>
**Kind**: inner method of <code>[lib/react-table](#module_lib/react-table)</code>  

| Param | Type |
| --- | --- |
| props.data | <code>Set.&lt;Map.&lt;node, node&gt;&gt;</code> | 
| props.columns | <code>Set.&lt;node&gt;</code> | 

<a name="module_lib/react-table..Table"></a>

## lib/react-table~Table() ⇒ <code>ReactElement</code>
Constructs a table from the given data. If a symbol is used as a columnheading, then the transformer function will be called so custom table cellscan be used.

**Kind**: inner method of <code>[lib/react-table](#module_lib/react-table)</code>  

| Param | Type |
| --- | --- |
| props.id | <code>any</code> | 
| props.data | <code>Set.&lt;Map.&lt;K, node&gt;&gt;</code> | 
| [props.columns] | <code>Set.&lt;K&gt;</code> | 

<a name="module_lib/react-table..filterSet"></a>

## lib/react-table~filterSet() ⇒ <code>Set</code>
Filters a set based on the provided indexes

**Kind**: inner method of <code>[lib/react-table](#module_lib/react-table)</code>  

| Param | Type | Description |
| --- | --- | --- |
| tableState.data | <code>Set</code> | table data |
| tableState.startIndex | <code>number</code> | data after and including this index |
| tableState.endIndex | <code>number</code> | data before and excluding this index |

