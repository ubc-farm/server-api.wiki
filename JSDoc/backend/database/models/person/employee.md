<a name="module_backend/database/models/person/employee"></a>

## backend/database/models/person/employee ⇐ <code>Person</code>
Extends Person with timetable information. Task assignments are alsojoined to employees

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

<a name="exp_module_backend/database/models/person/employee--exports."></a>

### exports. ⏏
Helper table to join Employees with their assigned Tasks

**Kind**: Exported class  
