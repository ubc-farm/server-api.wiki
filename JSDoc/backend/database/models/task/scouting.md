<a name="module_backend/database/models/task/scouting"></a>

## backend/database/models/task/scouting ⇐ <code>Task</code>
Shared properties for scouting tasks, mainly used for historical data

**Extends:** <code>Task</code>  
**Properties**

| Name | Type |
| --- | --- |
| cropId | <code>string</code> | 


* [backend/database/models/task/scouting](#module_backend/database/models/task/scouting) ⇐ <code>Task</code>
    * [exports.](#exp_module_backend/database/models/task/scouting--exports.) ⇐ <code>Scouting</code> ⏏
    * [exports.](#exp_module_backend/database/models/task/scouting--exports.) ⇐ <code>Scouting</code> ⏏

<a name="exp_module_backend/database/models/task/scouting--exports."></a>

### exports. ⇐ <code>Scouting</code> ⏏
Data for scouting a harvest

**Kind**: Exported class  
**Extends:** <code>Scouting</code>  
**Properties**

| Name | Type |
| --- | --- |
| newExpectedHarvest | <code>Date</code> | 
| newPredictedYield | <code>number</code> | 

<a name="exp_module_backend/database/models/task/scouting--exports."></a>

### exports. ⇐ <code>Scouting</code> ⏏
Data for scouting pests in the crop

**Kind**: Exported class  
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

