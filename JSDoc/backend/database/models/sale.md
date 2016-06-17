<a name="module_backend/database/models/sale"></a>

## backend/database/models/sale
A common format for sale information. This can be used for tickets,things we sell, or logs of things we purchased.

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


* [backend/database/models/sale](#module_backend/database/models/sale)
    * [exports.](#exp_module_backend/database/models/sale--exports.) ⇐ <code>Sale</code> ⏏
        * [~customer](#module_backend/database/models/sale--exports...customer)
        * [~deliveryLoc](#module_backend/database/models/sale--exports...deliveryLoc)

<a name="exp_module_backend/database/models/sale--exports."></a>

### exports. ⇐ <code>Sale</code> ⏏
A Grant uses sale data to represent the monentary values.

**Kind**: Exported class  
**Extends:** <code>Sale</code>  
**Properties**

| Name | Type |
| --- | --- |
| grantName | <code>string</code> | 

<a name="module_backend/database/models/sale--exports...customer"></a>

#### exports.~customer
Refers to the customer who purchased an item in this sale. A possible buyer is ourself, in which case this sale is a purchaserather than a sale to someone else.

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/sale--exports.)</code>  
<a name="module_backend/database/models/sale--exports...deliveryLoc"></a>

#### exports.~deliveryLoc
Represents the location this item was delivered to.

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/sale--exports.)</code>  
**Todo**

- [ ] find a way to allow for custom locations

