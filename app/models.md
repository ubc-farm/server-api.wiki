<a name="module_app/models"></a>

# app/models

* [app/models](#module_app/models)
    * _static_
        * [.Person](#module_app/models.Person)
        * [.Employee](#module_app/models.Employee) ⇐ <code>Person</code>
        * [.Researcher](#module_app/models.Researcher) ⇐ <code>Person</code>
        * [.Chemical](#module_app/models.Chemical)
        * [.Item](#module_app/models.Item)
        * [.Location](#module_app/models.Location)
        * [.Plant](#module_app/models.Plant) ⇐ <code>Item</code>
        * [.Program](#module_app/models.Program)
        * [.Equipment](#module_app/models.Equipment)
        * [.Task](#module_app/models.Task)
        * [.Chem](#module_app/models.Chem) ⇐ <code>Task</code>
        * [.Irrigate](#module_app/models.Irrigate) ⇐ <code>Task</code>
        * [.Scouting](#module_app/models.Scouting) ⇐ <code>Task</code>
        * [.Seeding](#module_app/models.Seeding) ⇐ <code>Task</code>
        * [.SoilSample](#module_app/models.SoilSample) ⇐ <code>Task</code>
        * [.Event](#module_app/models.Event) ⇐ <code>Task</code>
        * [.Task](#module_app/models.Task)
        * [.Field](#module_app/models.Field)
        * [.Sale](#module_app/models.Sale)
    * _inner_
        * [~Assignment](#module_app/models..Assignment)
        * [~ResearchProject](#module_app/models..ResearchProject)
            * [.memberCount()](#module_app/models..ResearchProject+memberCount)
        * [~ResearchPartner](#module_app/models..ResearchPartner)
        * [~Mix](#module_app/models..Mix)
        * [~ProgramUsage$1](#module_app/models..ProgramUsage$1)
        * [~EquipmentUsage](#module_app/models..EquipmentUsage)
        * [~Fertilizing](#module_app/models..Fertilizing) ⇐ <code>ChemicalTask</code>
        * [~PestControl](#module_app/models..PestControl) ⇐ <code>ChemicalTask</code>
        * [~ScoutHarvest](#module_app/models..ScoutHarvest) ⇐ <code>Scouting</code>
        * [~ScoutPest](#module_app/models..ScoutPest) ⇐ <code>Scouting</code>
        * [~Crop](#module_app/models..Crop)
        * [~Grant](#module_app/models..Grant) ⇐ <code>Sale</code>
        * [~projects](#module_app/models..projects)
        * [~partnerProjects](#module_app/models..partnerProjects)
        * [~lead](#module_app/models..lead)
        * [~partners](#module_app/models..partners)
        * [~usage](#module_app/models..usage)
        * [~supplier](#module_app/models..supplier)
        * [~equipment](#module_app/models..equipment)
        * [~link](#module_app/models..link)
        * [~tasks](#module_app/models..tasks)
        * [~sales](#module_app/models..sales)
        * [~tasks](#module_app/models..tasks)
        * [~loc](#module_app/models..loc)
        * [~item](#module_app/models..item)
        * [~location](#module_app/models..location)
        * [~program](#module_app/models..program)
        * [~labour](#module_app/models..labour)
        * [~equipment](#module_app/models..equipment)
        * [~crop](#module_app/models..crop)
        * [~ticket](#module_app/models..ticket)
        * [~contact](#module_app/models..contact)
        * [~location](#module_app/models..location)
        * [~program](#module_app/models..program)
        * [~labour](#module_app/models..labour)
        * [~equipment](#module_app/models..equipment)
        * [~crops](#module_app/models..crops)
        * [~parentField](#module_app/models..parentField)
        * [~childFields](#module_app/models..childFields)
        * [~variety](#module_app/models..variety)
        * [~field](#module_app/models..field)
        * [~scouting](#module_app/models..scouting)
        * [~customer](#module_app/models..customer)
        * [~deliveryLoc](#module_app/models..deliveryLoc)
        * [~addressSchema](#module_app/models..addressSchema)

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

<a name="module_app/models.Employee"></a>

## app/models.Employee ⇐ <code>Person</code>
Extends Person with timetable information. Task assignments are alsojoined to employees

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Person</code>  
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

## app/models.Researcher ⇐ <code>Person</code>
Represents a researcher working at the farm. Extends person with extrafaculty data, and links to ResearchProjects.

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Person</code>  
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

<a name="module_app/models.Plant"></a>

## app/models.Plant ⇐ <code>Item</code>
Extends Item with Plant specific information for crops

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Item</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| latin | <code>string</code> | name of the plant |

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

<a name="module_app/models.Chem"></a>

## app/models.Chem ⇐ <code>Task</code>
Shared properties for chemical tasks

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Task</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| product | <code>string</code> | used for this task |
| applicationRate | <code>number</code> | of the product |

<a name="module_app/models.Irrigate"></a>

## app/models.Irrigate ⇐ <code>Task</code>
An irrigation task

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Task</code>  
**Properties**

| Name | Type |
| --- | --- |
| flowRate | <code>number</code> | 
| type | <code>string</code> | 

<a name="module_app/models.Scouting"></a>

## app/models.Scouting ⇐ <code>Task</code>
Shared properties for scouting tasks, mainly used for historical data

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Task</code>  
**Properties**

| Name | Type |
| --- | --- |
| cropId | <code>string</code> | 

<a name="module_app/models.Seeding"></a>

## app/models.Seeding ⇐ <code>Task</code>
Task for seeding and transplating

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Task</code>  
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

<a name="module_app/models.SoilSample"></a>

## app/models.SoilSample ⇐ <code>Task</code>
A soil sampling task

**Kind**: static class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Task</code>  
**Properties**

| Name | Type |
| --- | --- |
| depth | <code>number</code> | 
| methodUsed | <code>string</code> | 
| variable | <code>string</code> | 
| result | <code>string</code> | 
| company | <code>string</code> | 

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

<a name="module_app/models..Assignment"></a>

## app/models~Assignment
Helper table to join Employees with their assigned Tasks

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..ResearchProject"></a>

## app/models~ResearchProject
Represents a research project at the farm, with a lead researcher and possible partner researchers and members.

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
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

<a name="module_app/models..ResearchProject+memberCount"></a>

### researchProject.memberCount()
Returns the total number of members working on the project

**Kind**: instance method of <code>[ResearchProject](#module_app/models..ResearchProject)</code>  
<a name="module_app/models..ResearchPartner"></a>

## app/models~ResearchPartner
Helper table to join ResearchProjects with their partner Researchers

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..Mix"></a>

## app/models~Mix
Helper table for mix of seeds

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..ProgramUsage$1"></a>

## app/models~ProgramUsage$1
Helper table to join Programs with Tasks

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..EquipmentUsage"></a>

## app/models~EquipmentUsage
A helper table for joining equipment to some usage

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..Fertilizing"></a>

## app/models~Fertilizing ⇐ <code>ChemicalTask</code>
Task for fertilizing a field

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>ChemicalTask</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| plantLocation | <code>string</code> | i.e.: spot, broadcast |

<a name="module_app/models..PestControl"></a>

## app/models~PestControl ⇐ <code>ChemicalTask</code>
Task for pest control for a field

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>ChemicalTask</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| waterToMixRatio | <code>Array.&lt;float&gt;</code> | where water:mix maps to [water, mix] |
| plantLocation | <code>string</code> | i.e.: foliar, root |
| entryInterval | <code>Object</code> |  |
| harvestInterval | <code>Object</code> |  |

<a name="module_app/models..ScoutHarvest"></a>

## app/models~ScoutHarvest ⇐ <code>Scouting</code>
Data for scouting a harvest

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Scouting</code>  
**Properties**

| Name | Type |
| --- | --- |
| newExpectedHarvest | <code>Date</code> | 
| newPredictedYield | <code>number</code> | 

<a name="module_app/models..ScoutPest"></a>

## app/models~ScoutPest ⇐ <code>Scouting</code>
Data for scouting pests in the crop

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Scouting</code>  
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

<a name="module_app/models..Crop"></a>

## app/models~Crop
Data for a crop growing in a field, including the type of plant it it andhistorical data like scouting.

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
**Proeprty**: <code>Date</code> [expectedHarvest]  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | of plant growing in this field. |
| fieldId | <code>string</code> | of the field this crop grows in |
| quantity | <code>number</code> | of this crop growing in the field |
| predictedNutrientReq | <code>string</code> | predicted nutrient requirements |

<a name="module_app/models..Grant"></a>

## app/models~Grant ⇐ <code>Sale</code>
A Grant uses sale data to represent the monentary values.

**Kind**: inner class of <code>[app/models](#module_app/models)</code>  
**Extends:** <code>Sale</code>  
**Properties**

| Name | Type |
| --- | --- |
| grantName | <code>string</code> | 

<a name="module_app/models..projects"></a>

## app/models~projects
Projects where this researcher is a lead

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..partnerProjects"></a>

## app/models~partnerProjects
Projects where this researcher is a partner

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..lead"></a>

## app/models~lead
Link to the lead researcher

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..partners"></a>

## app/models~partners
Links to the partner researchers

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..usage"></a>

## app/models~usage
Tasks where the chemical is used

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..supplier"></a>

## app/models~supplier
Info about the supplier

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..equipment"></a>

## app/models~equipment
Equipment instances of this Item

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..link"></a>

## app/models~link
An Account linked to this program

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..tasks"></a>

## app/models~tasks
Tasks and events classified under this program

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..sales"></a>

## app/models~sales
Sale data related to this equipment

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..tasks"></a>

## app/models~tasks
Tasks this equipment is being used for

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..loc"></a>

## app/models~loc
The location where this equipment is stored

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..item"></a>

## app/models~item
The type of item this equipment is

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..location"></a>

## app/models~location
Location for this task

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..program"></a>

## app/models~program
Programs that this task is linked to

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..labour"></a>

## app/models~labour
Employees assigned to this task

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..equipment"></a>

## app/models~equipment
Equipment used by this task

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..crop"></a>

## app/models~crop
The crop that the scouting is related to

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..ticket"></a>

## app/models~ticket
Contains ticket sale data for this event

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..contact"></a>

## app/models~contact
Represents a person to contact about this event

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..location"></a>

## app/models~location
Location for this task

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..program"></a>

## app/models~program
Programs that this task is linked to

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..labour"></a>

## app/models~labour
Employees assigned to this task

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..equipment"></a>

## app/models~equipment
Equipment used by this task

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..crops"></a>

## app/models~crops
Crops growing in this field

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..parentField"></a>

## app/models~parentField
The containing field, if applicable

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..childFields"></a>

## app/models~childFields
Fields within this one, if applicable

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..variety"></a>

## app/models~variety
The type of plant

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..field"></a>

## app/models~field
The field this crop grows in

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..scouting"></a>

## app/models~scouting
Scouting logs

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..customer"></a>

## app/models~customer
Refers to the customer who purchased an item in this sale. A possible buyer is ourself, in which case this sale is a purchaserather than a sale to someone else.

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
<a name="module_app/models..deliveryLoc"></a>

## app/models~deliveryLoc
Represents the location this item was delivered to.

**Kind**: inner property of <code>[app/models](#module_app/models)</code>  
**Todo**

- [ ] find a way to allow for custom locations

<a name="module_app/models..addressSchema"></a>

## app/models~addressSchema
Schema for objects used to represent an address.

**Kind**: inner constant of <code>[app/models](#module_app/models)</code>  
