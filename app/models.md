<a name="module_app/models"></a>

# app/models

* [app/models](#module_app/models)
    * _static_
        * [.Person](#module_app/models.Person)
            * [~addressSchema](#module_app/models.Person..addressSchema)
        * [.Employee](#module_app/models.Employee) ⇐ <code>[Person](#module_app/models.Person)</code>
        * [.Researcher](#module_app/models.Researcher) ⇐ <code>[Person](#module_app/models.Person)</code>
            * [.projects](#module_app/models.Researcher+projects) : <code>[Array.&lt;ResearchProject&gt;](#module_app/models.ResearchProject)</code>
            * [.partnerProjects](#module_app/models.Researcher+partnerProjects) : <code>[Array.&lt;ResearchProject&gt;](#module_app/models.ResearchProject)</code>
        * [.ResearchProject](#module_app/models.ResearchProject)
            * [.lead](#module_app/models.ResearchProject+lead) : <code>[Researcher](#module_app/models.Researcher)</code>
            * [.partners](#module_app/models.ResearchProject+partners) : <code>[Researcher](#module_app/models.Researcher)</code>
            * [.memberCount()](#module_app/models.ResearchProject+memberCount) ⇒ <code>number</code>
        * [.Chemical](#module_app/models.Chemical)
            * [.usage](#module_app/models.Chemical+usage) : <code>[Array.&lt;ChemicalTask&gt;](#module_app/models.ChemicalTask)</code>
        * [.Item](#module_app/models.Item)
            * [.supplier](#module_app/models.Item+supplier) : <code>[Person](#module_app/models.Person)</code>
            * [.equipment](#module_app/models.Item+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.Location](#module_app/models.Location)
            * [.coord](#module_app/models.Location+coord) : <code>[Position](#module_lib/geojson.Position)</code>
        * [.Plant](#module_app/models.Plant) ⇐ <code>[Item](#module_app/models.Item)</code>
            * [.supplier](#module_app/models.Item+supplier) : <code>[Person](#module_app/models.Person)</code>
            * [.equipment](#module_app/models.Item+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.Program](#module_app/models.Program)
            * [.link](#module_app/models.Program+link)
            * [.tasks](#module_app/models.Program+tasks) : <code>[Array.&lt;Task&gt;](#module_app/models.Task)</code>
        * [.Equipment](#module_app/models.Equipment)
            * [.sales](#module_app/models.Equipment+sales) : <code>[Array.&lt;Sale&gt;](#module_app/models.Sale)</code>
            * [.tasks](#module_app/models.Equipment+tasks) : <code>[Array.&lt;Task&gt;](#module_app/models.Task)</code>
            * [.loc](#module_app/models.Equipment+loc) : <code>[Location](#module_app/models.Location)</code>
            * [.item](#module_app/models.Equipment+item) : <code>[Item](#module_app/models.Item)</code>
        * [.Task](#module_app/models.Task)
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.ChemicalTask](#module_app/models.ChemicalTask) ⇐ <code>[Task](#module_app/models.Task)</code>
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.Fertilizing](#module_app/models.Fertilizing) ⇐ <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.PestControl](#module_app/models.PestControl) ⇐ <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.Irrigate](#module_app/models.Irrigate) ⇐ <code>[Task](#module_app/models.Task)</code>
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.Scouting](#module_app/models.Scouting) ⇐ <code>Task</code>
            * [.crop](#module_app/models.Scouting+crop) : <code>[Crop](#module_app/models.Crop)</code>
        * [.ScoutHarvest](#module_app/models.ScoutHarvest) ⇐ <code>[Scouting](#module_app/models.Scouting)</code>
            * [.crop](#module_app/models.Scouting+crop) : <code>[Crop](#module_app/models.Crop)</code>
        * [.ScoutPest](#module_app/models.ScoutPest) ⇐ <code>[Scouting](#module_app/models.Scouting)</code>
            * [.crop](#module_app/models.Scouting+crop) : <code>[Crop](#module_app/models.Crop)</code>
        * [.Seeding](#module_app/models.Seeding) ⇐ <code>[Task](#module_app/models.Task)</code>
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.SoilSample](#module_app/models.SoilSample) ⇐ <code>[Task](#module_app/models.Task)</code>
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.Event](#module_app/models.Event) ⇐ <code>Task</code>
            * [.ticket](#module_app/models.Event+ticket) : <code>[Sale](#module_app/models.Sale)</code>
            * [.contact](#module_app/models.Event+contact) : <code>[Person](#module_app/models.Person)</code>
        * [.Task](#module_app/models.Task)
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
            * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
            * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
            * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
            * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
        * [.Field](#module_app/models.Field)
            * [.polygon](#module_app/models.Field+polygon) : <code>[Polygon](#module_lib/geojson.Polygon)</code>
            * [.crops](#module_app/models.Field+crops) : <code>[Crop](#module_app/models.Crop)</code>
            * [.parentField](#module_app/models.Field+parentField) : <code>[Field](#module_app/models.Field)</code>
            * [.childFields](#module_app/models.Field+childFields) : <code>[Array.&lt;Field&gt;](#module_app/models.Field)</code>
        * [.Crop](#module_app/models.Crop)
            * [.variety](#module_app/models.Crop+variety) : <code>[Plant](#module_app/models.Plant)</code>
            * [.field](#module_app/models.Crop+field)
            * [.scouting](#module_app/models.Crop+scouting)
        * [.Sale](#module_app/models.Sale)
            * [.customer](#module_app/models.Sale+customer) : <code>[Person](#module_app/models.Person)</code>
            * [.deliveryLoc](#module_app/models.Sale+deliveryLoc) : <code>[Location](#module_app/models.Location)</code>
    * _inner_
        * [~Assignment](#module_app/models..Assignment)
        * [~ResearchPartner](#module_app/models..ResearchPartner)
        * [~Mix](#module_app/models..Mix)
        * [~ProgramUsage](#module_app/models..ProgramUsage)
        * [~EquipmentUsage](#module_app/models..EquipmentUsage)
        * [~Grant](#module_app/models..Grant) ⇐ <code>[Sale](#module_app/models.Sale)</code>
            * [.customer](#module_app/models.Sale+customer) : <code>[Person](#module_app/models.Person)</code>
            * [.deliveryLoc](#module_app/models.Sale+deliveryLoc) : <code>[Location](#module_app/models.Location)</code>

<a name="module_app/models.Person"></a>

## app/models.Person
Used to represent a person or company, such as employees and customers. Canbe linked to a user account.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| role | <code>string</code> | of the person |
| email | <code>string</code> | email address |
| phoneNumber | <code>string</code> |  |
| addressMailing | <code>Object</code> | following addressSchema |
| addressPhysical | <code>Object</code> | following addressSchema |

<a name="module_app/models.Person..addressSchema"></a>

### Person~addressSchema
Schema for objects used to represent an address.

**Kind**: inner constant of <code>[Person](#module_app/models.Person)</code>  
<a name="module_app/models.Employee"></a>

## app/models.Employee ⇐ <code>[Person](#module_app/models.Person)</code>
Extends Person with timetable information. Task assignments are alsojoined to employees

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Person](#module_app/models.Person)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| workingDays | <code>Array.&lt;boolean&gt;</code> |  | where the index corresponds to a day |
| hourlyPay | <code>number</code> |  |  |
| fullOrPartTime | <code>boolean</code> |  | true if full time, false if part time |
| holidayDays | <code>Array.&lt;Date&gt;</code> | <code>[]</code> |  |
| sickDays | <code>Array.&lt;Date&gt;</code> | <code>[]</code> |  |
| paidLeaveDays | <code>Array.&lt;Date&gt;</code> | <code>[]</code> |  |
| inLieuHours | <code>Object</code> |  | an interval object |
| medicalLeaveTime | <code>Array.&lt;Array.&lt;Date&gt;&gt;</code> |  | an array of tsrange values |
| emergencyContactName | <code>string</code> |  |  |
| emergencyContactNumber | <code>string</code> |  |  |

<a name="module_app/models.Researcher"></a>

## app/models.Researcher ⇐ <code>[Person](#module_app/models.Person)</code>
Represents a researcher working at the farm. Extends person with extrafaculty data, and links to ResearchProjects.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Person](#module_app/models.Person)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| position | <code>string</code> |  |
| faculty | <code>string</code> | such as 'Land and Food Systems' or 'Science' |
| department | <code>string</code> | such as 'Applied Biology' or 'Mathematics' |
| labWebsite | <code>string</code> |  |
| expertise | <code>string</code> |  |
| coursesTaught | <code>Array.&lt;string&gt;</code> |  |
| projects | <code>string</code> |  |


* [.Researcher](#module_app/models.Researcher) ⇐ <code>[Person](#module_app/models.Person)</code>
    * [.projects](#module_app/models.Researcher+projects) : <code>[Array.&lt;ResearchProject&gt;](#module_app/models.ResearchProject)</code>
    * [.partnerProjects](#module_app/models.Researcher+partnerProjects) : <code>[Array.&lt;ResearchProject&gt;](#module_app/models.ResearchProject)</code>

<a name="module_app/models.Researcher+projects"></a>

### researcher.projects : <code>[Array.&lt;ResearchProject&gt;](#module_app/models.ResearchProject)</code>
Projects where this researcher is a lead

**Kind**: instance property of <code>[Researcher](#module_app/models.Researcher)</code>  
<a name="module_app/models.Researcher+partnerProjects"></a>

### researcher.partnerProjects : <code>[Array.&lt;ResearchProject&gt;](#module_app/models.ResearchProject)</code>
Projects where this researcher is a partner

**Kind**: instance property of <code>[Researcher](#module_app/models.Researcher)</code>  
<a name="module_app/models.ResearchProject"></a>

## app/models.ResearchProject
Represents a research project at the farm, with a lead researcher and possible partner researchers and members.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| researcher | <code>string</code> |  | id of the lead researcher |
| title | <code>string</code> |  | of the project |
| date | <code>Array.&lt;Date&gt;</code> |  | range indicating start and end date of project |
| postDocs | <code>number</code> | <code>0</code> | number of |
| phds | <code>number</code> | <code>0</code> | number of |
| masters | <code>number</code> | <code>0</code> | number of |
| bachelors | <code>number</code> | <code>0</code> | number of |
| others | <code>number</code> | <code>0</code> | number of other people working on the project |
| grantValue | <code>number</code> |  |  |
| grantSource | <code>string</code> |  |  |
| publications | <code>Array.&lt;string&gt;</code> | <code>[]</code> |  |


* [.ResearchProject](#module_app/models.ResearchProject)
    * [.lead](#module_app/models.ResearchProject+lead) : <code>[Researcher](#module_app/models.Researcher)</code>
    * [.partners](#module_app/models.ResearchProject+partners) : <code>[Researcher](#module_app/models.Researcher)</code>
    * [.memberCount()](#module_app/models.ResearchProject+memberCount) ⇒ <code>number</code>

<a name="module_app/models.ResearchProject+lead"></a>

### researchProject.lead : <code>[Researcher](#module_app/models.Researcher)</code>
Link to the lead researcher

**Kind**: instance property of <code>[ResearchProject](#module_app/models.ResearchProject)</code>  
<a name="module_app/models.ResearchProject+partners"></a>

### researchProject.partners : <code>[Researcher](#module_app/models.Researcher)</code>
Links to the partner researchers

**Kind**: instance property of <code>[ResearchProject](#module_app/models.ResearchProject)</code>  
<a name="module_app/models.ResearchProject+memberCount"></a>

### researchProject.memberCount() ⇒ <code>number</code>
**Kind**: instance method of <code>[ResearchProject](#module_app/models.ResearchProject)</code>  
**Returns**: <code>number</code> - the total number of members working on the project  
<a name="module_app/models.Chemical"></a>

## app/models.Chemical
A chemical product, such as fertilizer or herbicide.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> | 
| productName | <code>string</code> | 
| composition | <code>Object</code> | 

<a name="module_app/models.Chemical+usage"></a>

### chemical.usage : <code>[Array.&lt;ChemicalTask&gt;](#module_app/models.ChemicalTask)</code>
Tasks where the chemical is used

**Kind**: instance property of <code>[Chemical](#module_app/models.Chemical)</code>  
<a name="module_app/models.Item"></a>

## app/models.Item
Stores data about a type of item, such as its worth. More specific data,like the quantity and storage location, is found in the Equipment table.Items are meant to be reference information about any type of item ratherthan a specific tractor or single apple.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| sku | <code>string</code> |  |
| barcode | <code>string</code> |  |
| supplierId | <code>string</code> | id of the supplier of this item |
| lifespan | <code>Object</code> | interval representing lifespan |
| value | <code>number</code> | monentary value |
| salvageValue | <code>number</code> |  |


* [.Item](#module_app/models.Item)
    * [.supplier](#module_app/models.Item+supplier) : <code>[Person](#module_app/models.Person)</code>
    * [.equipment](#module_app/models.Item+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Item+supplier"></a>

### item.supplier : <code>[Person](#module_app/models.Person)</code>
Info about the supplier

**Kind**: instance property of <code>[Item](#module_app/models.Item)</code>  
<a name="module_app/models.Item+equipment"></a>

### item.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment instances of this Item

**Kind**: instance property of <code>[Item](#module_app/models.Item)</code>  
<a name="module_app/models.Location"></a>

## app/models.Location
Represents a location. If field is specified, this location represents thatfield.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| position | <code>Array.&lt;float&gt;</code> | a coordinate expressed as [x, y] |
| fieldId | <code>string</code> |  |

<a name="module_app/models.Location+coord"></a>

### location.coord : <code>[Position](#module_lib/geojson.Position)</code>
**Kind**: instance property of <code>[Location](#module_app/models.Location)</code>  
<a name="module_app/models.Plant"></a>

## app/models.Plant ⇐ <code>[Item](#module_app/models.Item)</code>
Extends Item with Plant specific information for crops

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Item](#module_app/models.Item)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| latin | <code>string</code> | name of the plant |


* [.Plant](#module_app/models.Plant) ⇐ <code>[Item](#module_app/models.Item)</code>
    * [.supplier](#module_app/models.Item+supplier) : <code>[Person](#module_app/models.Person)</code>
    * [.equipment](#module_app/models.Item+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Item+supplier"></a>

### plant.supplier : <code>[Person](#module_app/models.Person)</code>
Info about the supplier

**Kind**: instance property of <code>[Plant](#module_app/models.Plant)</code>  
<a name="module_app/models.Item+equipment"></a>

### plant.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment instances of this Item

**Kind**: instance property of <code>[Plant](#module_app/models.Plant)</code>  
<a name="module_app/models.Program"></a>

## app/models.Program
Represents a program at the farm

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| color | <code>Object</code> | used to represent this program in the interface |
| darkText | <code>boolean</code> | true if black text should be used instead  of white text. Should be auto-calculated based on the color. |
| linkedAccount | <code>string</code> |  |


* [.Program](#module_app/models.Program)
    * [.link](#module_app/models.Program+link)
    * [.tasks](#module_app/models.Program+tasks) : <code>[Array.&lt;Task&gt;](#module_app/models.Task)</code>

<a name="module_app/models.Program+link"></a>

### program.link
An Account linked to this program

**Kind**: instance property of <code>[Program](#module_app/models.Program)</code>  
<a name="module_app/models.Program+tasks"></a>

### program.tasks : <code>[Array.&lt;Task&gt;](#module_app/models.Task)</code>
Tasks and events classified under this program

**Kind**: instance property of <code>[Program](#module_app/models.Program)</code>  
<a name="module_app/models.Equipment"></a>

## app/models.Equipment
Represents an item in the inventory, with fields like the amount stored and its location. While the table is named Equipment, this can also representother stored items like harvested crops or seeds.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| product | <code>string</code> | the type of item this equipment is |
| location | <code>string</code> | where this equipment is stored |
| quantity | <code>number</code> |  |
| purchaseDate | <code>Date</code> | may be populated by purchase (Sale) info |
| description | <code>string</code> |  |


* [.Equipment](#module_app/models.Equipment)
    * [.sales](#module_app/models.Equipment+sales) : <code>[Array.&lt;Sale&gt;](#module_app/models.Sale)</code>
    * [.tasks](#module_app/models.Equipment+tasks) : <code>[Array.&lt;Task&gt;](#module_app/models.Task)</code>
    * [.loc](#module_app/models.Equipment+loc) : <code>[Location](#module_app/models.Location)</code>
    * [.item](#module_app/models.Equipment+item) : <code>[Item](#module_app/models.Item)</code>

<a name="module_app/models.Equipment+sales"></a>

### equipment.sales : <code>[Array.&lt;Sale&gt;](#module_app/models.Sale)</code>
Sale data related to this equipment

**Kind**: instance property of <code>[Equipment](#module_app/models.Equipment)</code>  
<a name="module_app/models.Equipment+tasks"></a>

### equipment.tasks : <code>[Array.&lt;Task&gt;](#module_app/models.Task)</code>
Tasks this equipment is being used for

**Kind**: instance property of <code>[Equipment](#module_app/models.Equipment)</code>  
<a name="module_app/models.Equipment+loc"></a>

### equipment.loc : <code>[Location](#module_app/models.Location)</code>
The location where this equipment is stored

**Kind**: instance property of <code>[Equipment](#module_app/models.Equipment)</code>  
<a name="module_app/models.Equipment+item"></a>

### equipment.item : <code>[Item](#module_app/models.Item)</code>
The type of item this equipment is

**Kind**: instance property of <code>[Equipment](#module_app/models.Equipment)</code>  
<a name="module_app/models.Task"></a>

## app/models.Task
Common attributes for tasks that other tables inherit.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| time | <code>Array.&lt;Date&gt;</code> | tsrange representing the task time |
| hoursTaken | <code>Object</code> | interval showing how long the  task actually took. |
| locationId | <code>string</code> |  |


* [.Task](#module_app/models.Task)
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Task+location"></a>

### task.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+program"></a>

### task.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+labour"></a>

### task.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+equipment"></a>

### task.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+location"></a>

### task.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+program"></a>

### task.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+labour"></a>

### task.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+equipment"></a>

### task.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.ChemicalTask"></a>

## app/models.ChemicalTask ⇐ <code>[Task](#module_app/models.Task)</code>
Shared properties for chemical tasks

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Task](#module_app/models.Task)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| product | <code>string</code> | used for this task |
| applicationRate | <code>number</code> | of the product |


* [.ChemicalTask](#module_app/models.ChemicalTask) ⇐ <code>[Task](#module_app/models.Task)</code>
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Task+location"></a>

### chemicalTask.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>  
**Overrides:** <code>[location](#module_app/models.Task+location)</code>  
<a name="module_app/models.Task+program"></a>

### chemicalTask.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>  
**Overrides:** <code>[program](#module_app/models.Task+program)</code>  
<a name="module_app/models.Task+labour"></a>

### chemicalTask.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>  
**Overrides:** <code>[labour](#module_app/models.Task+labour)</code>  
<a name="module_app/models.Task+equipment"></a>

### chemicalTask.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>  
**Overrides:** <code>[equipment](#module_app/models.Task+equipment)</code>  
<a name="module_app/models.Fertilizing"></a>

## app/models.Fertilizing ⇐ <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>
Task for fertilizing a field

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| plantLocation | <code>string</code> | i.e.: spot, broadcast |


* [.Fertilizing](#module_app/models.Fertilizing) ⇐ <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Task+location"></a>

### fertilizing.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[Fertilizing](#module_app/models.Fertilizing)</code>  
<a name="module_app/models.Task+program"></a>

### fertilizing.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[Fertilizing](#module_app/models.Fertilizing)</code>  
<a name="module_app/models.Task+labour"></a>

### fertilizing.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[Fertilizing](#module_app/models.Fertilizing)</code>  
<a name="module_app/models.Task+equipment"></a>

### fertilizing.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[Fertilizing](#module_app/models.Fertilizing)</code>  
<a name="module_app/models.PestControl"></a>

## app/models.PestControl ⇐ <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>
Task for pest control for a field

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| waterToMixRatio | <code>Array.&lt;float&gt;</code> | where water:mix maps to [water, mix] |
| plantLocation | <code>string</code> | i.e.: foliar, root |
| entryInterval | <code>Object</code> |  |
| harvestInterval | <code>Object</code> |  |


* [.PestControl](#module_app/models.PestControl) ⇐ <code>[ChemicalTask](#module_app/models.ChemicalTask)</code>
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Task+location"></a>

### pestControl.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[PestControl](#module_app/models.PestControl)</code>  
<a name="module_app/models.Task+program"></a>

### pestControl.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[PestControl](#module_app/models.PestControl)</code>  
<a name="module_app/models.Task+labour"></a>

### pestControl.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[PestControl](#module_app/models.PestControl)</code>  
<a name="module_app/models.Task+equipment"></a>

### pestControl.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[PestControl](#module_app/models.PestControl)</code>  
<a name="module_app/models.Irrigate"></a>

## app/models.Irrigate ⇐ <code>[Task](#module_app/models.Task)</code>
An irrigation task

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Task](#module_app/models.Task)</code>  
**Properties**

| Name | Type |
| --- | --- |
| flowRate | <code>number</code> | 
| type | <code>string</code> | 


* [.Irrigate](#module_app/models.Irrigate) ⇐ <code>[Task](#module_app/models.Task)</code>
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Task+location"></a>

### irrigate.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[Irrigate](#module_app/models.Irrigate)</code>  
**Overrides:** <code>[location](#module_app/models.Task+location)</code>  
<a name="module_app/models.Task+program"></a>

### irrigate.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[Irrigate](#module_app/models.Irrigate)</code>  
**Overrides:** <code>[program](#module_app/models.Task+program)</code>  
<a name="module_app/models.Task+labour"></a>

### irrigate.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[Irrigate](#module_app/models.Irrigate)</code>  
**Overrides:** <code>[labour](#module_app/models.Task+labour)</code>  
<a name="module_app/models.Task+equipment"></a>

### irrigate.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[Irrigate](#module_app/models.Irrigate)</code>  
**Overrides:** <code>[equipment](#module_app/models.Task+equipment)</code>  
<a name="module_app/models.Scouting"></a>

## app/models.Scouting ⇐ <code>Task</code>
Shared properties for scouting tasks, mainly used for historical data

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Task</code>  
**Properties**

| Name | Type |
| --- | --- |
| cropId | <code>string</code> | 

<a name="module_app/models.Scouting+crop"></a>

### scouting.crop : <code>[Crop](#module_app/models.Crop)</code>
The crop that the scouting is related to

**Kind**: instance property of <code>[Scouting](#module_app/models.Scouting)</code>  
<a name="module_app/models.ScoutHarvest"></a>

## app/models.ScoutHarvest ⇐ <code>[Scouting](#module_app/models.Scouting)</code>
Data for scouting a harvest

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Scouting](#module_app/models.Scouting)</code>  
**Properties**

| Name | Type |
| --- | --- |
| newExpectedHarvest | <code>Date</code> | 
| newPredictedYield | <code>number</code> | 

<a name="module_app/models.Scouting+crop"></a>

### scoutHarvest.crop : <code>[Crop](#module_app/models.Crop)</code>
The crop that the scouting is related to

**Kind**: instance property of <code>[ScoutHarvest](#module_app/models.ScoutHarvest)</code>  
<a name="module_app/models.ScoutPest"></a>

## app/models.ScoutPest ⇐ <code>[Scouting](#module_app/models.Scouting)</code>
Data for scouting pests in the crop

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Scouting](#module_app/models.Scouting)</code>  
**Properties**

| Name | Type |
| --- | --- |
| pestType | <code>string</code> | 
| affectedSpot | <code>string</code> | 
| pestName | <code>string</code> | 
| pestNameLatin | <code>string</code> | 
| percentAreaAffected | <code>number</code> | 
| percentPlantsAffected | <code>number</code> | 
| economicThreshold | <code>number</code> | 

<a name="module_app/models.Scouting+crop"></a>

### scoutPest.crop : <code>[Crop](#module_app/models.Crop)</code>
The crop that the scouting is related to

**Kind**: instance property of <code>[ScoutPest](#module_app/models.ScoutPest)</code>  
<a name="module_app/models.Seeding"></a>

## app/models.Seeding ⇐ <code>[Task](#module_app/models.Task)</code>
Task for seeding and transplating

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Task](#module_app/models.Task)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| crop | <code>string</code> | affected/created by this task |
| variety | <code>string</code> | of plant |
| product | <code>string</code> |  |
| methodUsed | <code>string</code> |  |
| spacingBetweenHoles | <code>Array.&lt;float&gt;</code> | expressed as [width, height] |
| depthOfHoles | <code>float</code> |  |
| seedsPerHole | <code>float</code> |  |
| seedsPerGram | <code>float</code> |  |
| predictedYield | <code>float</code> |  |
| daysToMaturity | <code>Object</code> | an interval |
| npkReq | <code>Object</code> | Required N, P, and K amounts |


* [.Seeding](#module_app/models.Seeding) ⇐ <code>[Task](#module_app/models.Task)</code>
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Task+location"></a>

### seeding.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[Seeding](#module_app/models.Seeding)</code>  
**Overrides:** <code>[location](#module_app/models.Task+location)</code>  
<a name="module_app/models.Task+program"></a>

### seeding.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[Seeding](#module_app/models.Seeding)</code>  
**Overrides:** <code>[program](#module_app/models.Task+program)</code>  
<a name="module_app/models.Task+labour"></a>

### seeding.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[Seeding](#module_app/models.Seeding)</code>  
**Overrides:** <code>[labour](#module_app/models.Task+labour)</code>  
<a name="module_app/models.Task+equipment"></a>

### seeding.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[Seeding](#module_app/models.Seeding)</code>  
**Overrides:** <code>[equipment](#module_app/models.Task+equipment)</code>  
<a name="module_app/models.SoilSample"></a>

## app/models.SoilSample ⇐ <code>[Task](#module_app/models.Task)</code>
A soil sampling task

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Task](#module_app/models.Task)</code>  
**Properties**

| Name | Type |
| --- | --- |
| depth | <code>number</code> | 
| methodUsed | <code>string</code> | 
| variable | <code>string</code> | 
| result | <code>string</code> | 
| company | <code>string</code> | 


* [.SoilSample](#module_app/models.SoilSample) ⇐ <code>[Task](#module_app/models.Task)</code>
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Task+location"></a>

### soilSample.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[SoilSample](#module_app/models.SoilSample)</code>  
**Overrides:** <code>[location](#module_app/models.Task+location)</code>  
<a name="module_app/models.Task+program"></a>

### soilSample.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[SoilSample](#module_app/models.SoilSample)</code>  
**Overrides:** <code>[program](#module_app/models.Task+program)</code>  
<a name="module_app/models.Task+labour"></a>

### soilSample.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[SoilSample](#module_app/models.SoilSample)</code>  
**Overrides:** <code>[labour](#module_app/models.Task+labour)</code>  
<a name="module_app/models.Task+equipment"></a>

### soilSample.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[SoilSample](#module_app/models.SoilSample)</code>  
**Overrides:** <code>[equipment](#module_app/models.Task+equipment)</code>  
<a name="module_app/models.Event"></a>

## app/models.Event ⇐ <code>Task</code>
Represents an event held at the farm

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Task</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| type | <code>string</code> |  |
| name | <code>string</code> | of the event |
| estimatedAttendeeAmount | <code>number</code> |  |
| targetAgeGroup | <code>Array.&lt;number&gt;</code> | int4range |
| ticketId | <code>string</code> | id for sale data for tickets to this event |
| contactId | <code>string</code> | id for the person to contact for this event |


* [.Event](#module_app/models.Event) ⇐ <code>Task</code>
    * [.ticket](#module_app/models.Event+ticket) : <code>[Sale](#module_app/models.Sale)</code>
    * [.contact](#module_app/models.Event+contact) : <code>[Person](#module_app/models.Person)</code>

<a name="module_app/models.Event+ticket"></a>

### event.ticket : <code>[Sale](#module_app/models.Sale)</code>
Contains ticket sale data for this event

**Kind**: instance property of <code>[Event](#module_app/models.Event)</code>  
<a name="module_app/models.Event+contact"></a>

### event.contact : <code>[Person](#module_app/models.Person)</code>
Represents a person to contact about this event

**Kind**: instance property of <code>[Event](#module_app/models.Event)</code>  
<a name="module_app/models.Task"></a>

## app/models.Task
Common attributes for tasks that other tables inherit.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| time | <code>Array.&lt;Date&gt;</code> | tsrange representing the task time |
| hoursTaken | <code>Object</code> | interval showing how long the  task actually took. |
| locationId | <code>string</code> |  |


* [.Task](#module_app/models.Task)
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
    * [.location](#module_app/models.Task+location) : <code>[Location](#module_app/models.Location)</code>
    * [.program](#module_app/models.Task+program) : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
    * [.labour](#module_app/models.Task+labour) : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
    * [.equipment](#module_app/models.Task+equipment) : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>

<a name="module_app/models.Task+location"></a>

### task.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+program"></a>

### task.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+labour"></a>

### task.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+equipment"></a>

### task.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+location"></a>

### task.location : <code>[Location](#module_app/models.Location)</code>
Location for this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+program"></a>

### task.program : <code>[Array.&lt;Program&gt;](#module_app/models.Program)</code>
Programs that this task is linked to

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+labour"></a>

### task.labour : <code>[Array.&lt;Employee&gt;](#module_app/models.Employee)</code>
Employees assigned to this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Task+equipment"></a>

### task.equipment : <code>[Array.&lt;Equipment&gt;](#module_app/models.Equipment)</code>
Equipment used by this task

**Kind**: instance property of <code>[Task](#module_app/models.Task)</code>  
<a name="module_app/models.Field"></a>

## app/models.Field
Represents a field or sub-field in the farm with crops. If parentField is specified, the field is a sub-field.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| path | <code>Array.&lt;Array.&lt;float&gt;&gt;</code> | [x,y] coordinates of the field's path |
| gridWidths | <code>Array.&lt;float&gt;</code> |  |
| gridHeights | <code>Array.&lt;float&gt;</code> |  |
| parent | <code>string</code> | field id |


* [.Field](#module_app/models.Field)
    * [.polygon](#module_app/models.Field+polygon) : <code>[Polygon](#module_lib/geojson.Polygon)</code>
    * [.crops](#module_app/models.Field+crops) : <code>[Crop](#module_app/models.Crop)</code>
    * [.parentField](#module_app/models.Field+parentField) : <code>[Field](#module_app/models.Field)</code>
    * [.childFields](#module_app/models.Field+childFields) : <code>[Array.&lt;Field&gt;](#module_app/models.Field)</code>

<a name="module_app/models.Field+polygon"></a>

### field.polygon : <code>[Polygon](#module_lib/geojson.Polygon)</code>
**Kind**: instance property of <code>[Field](#module_app/models.Field)</code>  
<a name="module_app/models.Field+crops"></a>

### field.crops : <code>[Crop](#module_app/models.Crop)</code>
Crops growing in this field

**Kind**: instance property of <code>[Field](#module_app/models.Field)</code>  
<a name="module_app/models.Field+parentField"></a>

### field.parentField : <code>[Field](#module_app/models.Field)</code>
The containing field, if applicable

**Kind**: instance property of <code>[Field](#module_app/models.Field)</code>  
<a name="module_app/models.Field+childFields"></a>

### field.childFields : <code>[Array.&lt;Field&gt;](#module_app/models.Field)</code>
Fields within this one, if applicable

**Kind**: instance property of <code>[Field](#module_app/models.Field)</code>  
<a name="module_app/models.Crop"></a>

## app/models.Crop
Data for a crop growing in a field, including the type of plant it it andhistorical data like scouting.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Proeprty**: <code>Date</code> [expectedHarvest]  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | of plant growing in this field. |
| fieldId | <code>string</code> | of the field this crop grows in |
| quantity | <code>number</code> | of this crop growing in the field |
| predictedNutrientReq | <code>string</code> | predicted nutrient requirements |


* [.Crop](#module_app/models.Crop)
    * [.variety](#module_app/models.Crop+variety) : <code>[Plant](#module_app/models.Plant)</code>
    * [.field](#module_app/models.Crop+field)
    * [.scouting](#module_app/models.Crop+scouting)

<a name="module_app/models.Crop+variety"></a>

### crop.variety : <code>[Plant](#module_app/models.Plant)</code>
The type of plant

**Kind**: instance property of <code>[Crop](#module_app/models.Crop)</code>  
<a name="module_app/models.Crop+field"></a>

### crop.field
The field this crop grows in

**Kind**: instance property of <code>[Crop](#module_app/models.Crop)</code>  
<a name="module_app/models.Crop+scouting"></a>

### crop.scouting
Scouting logs

**Kind**: instance property of <code>[Crop](#module_app/models.Crop)</code>  
<a name="module_app/models.Sale"></a>

## app/models.Sale
A common format for sale information. This can be used for tickets,things we sell, or logs of things we purchased.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| orderDate | <code>Date</code> |  |  |
| deliveryDate | <code>Date</code> |  | when the product was delivered/arrived |
| customerId | <code>string</code> |  | the buyer (can be ourselves) |
| deliveryLocation | <code>string</code> |  | reference to the delivery location |
| quantity | <code>number</code> | <code>1</code> |  |
| price | <code>number</code> |  |  |
| discount | <code>number</code> |  | as set value (not a percentage) |
| tax | <code>number</code> |  | as set value (not a percentage) |
| notes | <code>string</code> |  |  |
| budgetLineNumber | <code>number</code> |  |  |


* [.Sale](#module_app/models.Sale)
    * [.customer](#module_app/models.Sale+customer) : <code>[Person](#module_app/models.Person)</code>
    * [.deliveryLoc](#module_app/models.Sale+deliveryLoc) : <code>[Location](#module_app/models.Location)</code>

<a name="module_app/models.Sale+customer"></a>

### sale.customer : <code>[Person](#module_app/models.Person)</code>
Refers to the customer who purchased an item in this sale. A possible buyer is ourself, in which case this sale is a purchaserather than a sale to someone else.

**Kind**: instance property of <code>[Sale](#module_app/models.Sale)</code>  
<a name="module_app/models.Sale+deliveryLoc"></a>

### sale.deliveryLoc : <code>[Location](#module_app/models.Location)</code>
Represents the location this item was delivered to.

**Kind**: instance property of <code>[Sale](#module_app/models.Sale)</code>  
**Todo**

- [ ] find a way to allow for custom locations

<a name="module_app/models..Assignment"></a>

## app/models~Assignment
Helper table to join Employees with their assigned Tasks

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..ResearchPartner"></a>

## app/models~ResearchPartner
Helper table to join ResearchProjects with their partner Researchers

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..Mix"></a>

## app/models~Mix
Helper table for mix of seeds

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..ProgramUsage"></a>

## app/models~ProgramUsage
Helper table to join Programs with Tasks

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..EquipmentUsage"></a>

## app/models~EquipmentUsage
A helper table for joining equipment to some usage

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..Grant"></a>

## app/models~Grant ⇐ <code>[Sale](#module_app/models.Sale)</code>
A Grant uses sale data to represent the monentary values.

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>[Sale](#module_app/models.Sale)</code>  
**Properties**

| Name | Type |
| --- | --- |
| grantName | <code>string</code> | 


* [~Grant](#module_app/models..Grant) ⇐ <code>[Sale](#module_app/models.Sale)</code>
    * [.customer](#module_app/models.Sale+customer) : <code>[Person](#module_app/models.Person)</code>
    * [.deliveryLoc](#module_app/models.Sale+deliveryLoc) : <code>[Location](#module_app/models.Location)</code>

<a name="module_app/models.Sale+customer"></a>

### grant.customer : <code>[Person](#module_app/models.Person)</code>
Refers to the customer who purchased an item in this sale. A possible buyer is ourself, in which case this sale is a purchaserather than a sale to someone else.

**Kind**: instance property of <code>[Grant](#module_app/models..Grant)</code>  
<a name="module_app/models.Sale+deliveryLoc"></a>

### grant.deliveryLoc : <code>[Location](#module_app/models.Location)</code>
Represents the location this item was delivered to.

**Kind**: instance property of <code>[Grant](#module_app/models..Grant)</code>  
**Todo**

- [ ] find a way to allow for custom locations

