<a name="module_backend/database/models/person/research"></a>

## backend/database/models/person/research ⇐ <code>Person</code>
Represents a researcher working at the farm. Extends person with extrafaculty data, and links to ResearchProjects.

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


* [backend/database/models/person/research](#module_backend/database/models/person/research) ⇐ <code>Person</code>
    * [exports.](#exp_module_backend/database/models/person/research--exports.) ⏏
    * [exports.](#exp_module_backend/database/models/person/research--exports.) ⏏

<a name="exp_module_backend/database/models/person/research--exports."></a>

### exports. ⏏
Represents a research project at the farm, with a lead researcher and possible partner researchers and members.

**Kind**: Exported class  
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

<a name="exp_module_backend/database/models/person/research--exports."></a>

### exports. ⏏
Helper table to join ResearchProjects with their partner Researchers

**Kind**: Exported class  
