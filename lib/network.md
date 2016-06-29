## Modules

<dl>
<dt><a href="#module_lib/network">lib/network</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#topKey">topKey</a> : <code>number</code></dt>
<dd><p>Gets the first key of the Set</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#dbRequest">dbRequest</a> : <code>Promise.&lt;DB&gt;</code></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#add">add(...items)</a> ⇒ <code>Promise</code></dt>
<dd><p>Inserts all given values into the Queue. Objects are inserted in the order 
provided, so the final value will become the last element of the queue.</p>
</dd>
<dt><a href="#clear">clear()</a> ⇒ <code>Promise</code></dt>
<dd><p>Removes all items in the Queue. Clearing is done on a seperate thread.</p>
</dd>
<dt><a href="#peek">peek([key])</a> ⇒ <code>Promise.&lt;null&gt;</code> | <code>Promise.&lt;any&gt;</code></dt>
<dd><p>Retrives, but does not remove, the head of the queue.</p>
</dd>
<dt><a href="#poll">poll([key])</a> ⇒ <code>Promise.&lt;null&gt;</code> | <code>Promise.&lt;any&gt;</code></dt>
<dd><p>Retrives and removes the head of the queue.</p>
</dd>
<dt><a href="#size">size()</a> ⇒ <code>Promise.&lt;number&gt;</code></dt>
<dd><p>Returns the amount of items in the queue.</p>
</dd>
<dt><a href="#forceKeyUpdate">forceKeyUpdate()</a> ⇒ <code>Set.&lt;number&gt;</code></dt>
<dd><p>Rewrites the Queue.keys Set using the keys from the IndexedDB.</p>
</dd>
<dt><a href="#values">values()</a> ⇒ <code>Generator</code></dt>
<dd><p>Gets the values of the queue as a generator. If null is passed in the
next() method, then the value will be deleted from the queue. If another
value is passed, then the value will be updated in the queue. Both of these
steps will cause the generator to pause at those commands, so you need to
re-run next() later on to move forward. 
IDBCursor isn&#39;t used because of the short transaction lifespan.</p>
</dd>
</dl>

<a name="module_lib/network"></a>

## lib/network
<a name="topKey"></a>

## topKey : <code>number</code>
Gets the first key of the Set

**Kind**: global variable  
<a name="dbRequest"></a>

## dbRequest : <code>Promise.&lt;DB&gt;</code>
**Kind**: global constant  
<a name="add"></a>

## add(...items) ⇒ <code>Promise</code>
Inserts all given values into the Queue. Objects are inserted in the order provided, so the final value will become the last element of the queue.

**Kind**: global function  
**Returns**: <code>Promise</code> - resolves upon success  
**Throws**:

- <code>Promise.&lt;Error&gt;</code> rejects if transaction aborts or errors


| Param | Type |
| --- | --- |
| ...items | <code>any</code> | 

<a name="clear"></a>

## clear() ⇒ <code>Promise</code>
Removes all items in the Queue. Clearing is done on a seperate thread.

**Kind**: global function  
**Returns**: <code>Promise</code> - resolves once clearing is done  
**Throws**:

- <code>Promise.&lt;Error&gt;</code> rejects if transaction aborts or errors

<a name="peek"></a>

## peek([key]) ⇒ <code>Promise.&lt;null&gt;</code> &#124; <code>Promise.&lt;any&gt;</code>
Retrives, but does not remove, the head of the queue.

**Kind**: global function  
**Returns**: <code>Promise.&lt;null&gt;</code> - if queue is empty<code>Promise.&lt;any&gt;</code> - the head item  
**Throws**:

- <code>Promise.&lt;Error&gt;</code> rejects if transaction aborts or errors


| Param | Type | Description |
| --- | --- | --- |
| [key] | <code>number</code> | set the key manually |

<a name="poll"></a>

## poll([key]) ⇒ <code>Promise.&lt;null&gt;</code> &#124; <code>Promise.&lt;any&gt;</code>
Retrives and removes the head of the queue.

**Kind**: global function  
**Returns**: <code>Promise.&lt;null&gt;</code> - if the queue is empty.<code>Promise.&lt;any&gt;</code> - the head item  
**Throws**:

- <code>Promise.&lt;Error&gt;</code> rejects if transaction aborts or errors


| Param | Type | Description |
| --- | --- | --- |
| [key] | <code>number</code> | set the key manually |

<a name="size"></a>

## size() ⇒ <code>Promise.&lt;number&gt;</code>
Returns the amount of items in the queue.

**Kind**: global function  
**Returns**: <code>Promise.&lt;number&gt;</code> - count  
**Throws**:

- <code>Promise.&lt;Error&gt;</code> rejects if transaction aborts or errors

<a name="forceKeyUpdate"></a>

## forceKeyUpdate() ⇒ <code>Set.&lt;number&gt;</code>
Rewrites the Queue.keys Set using the keys from the IndexedDB.

**Kind**: global function  
**Returns**: <code>Set.&lt;number&gt;</code> - the updated set  
<a name="values"></a>

## values() ⇒ <code>Generator</code>
Gets the values of the queue as a generator. If null is passed in thenext() method, then the value will be deleted from the queue. If anothervalue is passed, then the value will be updated in the queue. Both of thesesteps will cause the generator to pause at those commands, so you need tore-run next() later on to move forward. IDBCursor isn't used because of the short transaction lifespan.

**Kind**: global function  
