<a name="module_lib/network"></a>

## lib/network

* [lib/network](#module_lib/network)
    * _static_
        * [.ObjectStore](#module_lib/network.ObjectStore)
            * [new ObjectStore(STORE_NAME, [DB_NAME], [upgradeCallback])](#new_module_lib/network.ObjectStore_new)
            * [.dbPromise](#module_lib/network.ObjectStore.ObjectStore+dbPromise) : <code>Promise.&lt;DB&gt;</code>
        * [.NetworkQueue](#module_lib/network.NetworkQueue) ⇐ <code>[ObjectStore](#module_lib/network.ObjectStore)</code>
            * [new NetworkQueue([STORE_NAME], [DB_NAME])](#new_module_lib/network.NetworkQueue_new)
            * [.syncAt(key)](#module_lib/network.NetworkQueue+syncAt) ⇒ <code>Promise.&lt;Response&gt;</code>
            * [.sync()](#module_lib/network.NetworkQueue+sync) ⇒ <code>Promise.&lt;Response&gt;</code>
            * [.add(...items)](#module_lib/network.NetworkQueue+add) ⇒ <code>Promise.&lt;Array&gt;</code>
            * [.push(url, init)](#module_lib/network.NetworkQueue+push)
        * [.background(path, [fetchOptions], [prefix])](#module_lib/network.background) ⇒ <code>Promise.&lt;null&gt;</code>
    * _inner_
        * [~STORE_NAME](#module_lib/network..STORE_NAME) : <code>string</code>
        * [~DB_NAME](#module_lib/network..DB_NAME) : <code>string</code>

<a name="module_lib/network.ObjectStore"></a>

### lib/network.ObjectStore
Convenience class for IndexedDB object store methods.

**Kind**: static class of <code>[lib/network](#module_lib/network)</code>  

* [.ObjectStore](#module_lib/network.ObjectStore)
    * [new ObjectStore(STORE_NAME, [DB_NAME], [upgradeCallback])](#new_module_lib/network.ObjectStore_new)
    * [.dbPromise](#module_lib/network.ObjectStore.ObjectStore+dbPromise) : <code>Promise.&lt;DB&gt;</code>

<a name="new_module_lib/network.ObjectStore_new"></a>

#### new ObjectStore(STORE_NAME, [DB_NAME], [upgradeCallback])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| STORE_NAME | <code>string</code> |  | name of object store |
| [DB_NAME] | <code>string</code> | <code>&quot;ubc-farm&quot;</code> | name of the database |
| [upgradeCallback] | <code>function</code> |  | used to upgrade DB |

<a name="module_lib/network.ObjectStore.ObjectStore+dbPromise"></a>

#### objectStore.dbPromise : <code>Promise.&lt;DB&gt;</code>
**Kind**: instance constant of <code>[ObjectStore](#module_lib/network.ObjectStore)</code>  
<a name="module_lib/network.NetworkQueue"></a>

### lib/network.NetworkQueue ⇐ <code>[ObjectStore](#module_lib/network.ObjectStore)</code>
Used to store planned fetch requests in IndexedDB, then retrive themin order at a later point.

**Kind**: static class of <code>[lib/network](#module_lib/network)</code>  
**Extends:** <code>[ObjectStore](#module_lib/network.ObjectStore)</code>  

* [.NetworkQueue](#module_lib/network.NetworkQueue) ⇐ <code>[ObjectStore](#module_lib/network.ObjectStore)</code>
    * [new NetworkQueue([STORE_NAME], [DB_NAME])](#new_module_lib/network.NetworkQueue_new)
    * [.syncAt(key)](#module_lib/network.NetworkQueue+syncAt) ⇒ <code>Promise.&lt;Response&gt;</code>
    * [.sync()](#module_lib/network.NetworkQueue+sync) ⇒ <code>Promise.&lt;Response&gt;</code>
    * [.add(...items)](#module_lib/network.NetworkQueue+add) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.push(url, init)](#module_lib/network.NetworkQueue+push)

<a name="new_module_lib/network.NetworkQueue_new"></a>

#### new NetworkQueue([STORE_NAME], [DB_NAME])

| Param | Type | Default |
| --- | --- | --- |
| [STORE_NAME] | <code>string</code> | <code>&quot;queue&quot;</code> | 
| [DB_NAME] | <code>string</code> | <code>&quot;ubc-farm&quot;</code> | 

<a name="module_lib/network.NetworkQueue+syncAt"></a>

#### networkQueue.syncAt(key) ⇒ <code>Promise.&lt;Response&gt;</code>
Try sending the network request tied to the given key

**Kind**: instance method of <code>[NetworkQueue](#module_lib/network.NetworkQueue)</code>  

| Param | Type |
| --- | --- |
| key | <code>K</code> | 

<a name="module_lib/network.NetworkQueue+sync"></a>

#### networkQueue.sync() ⇒ <code>Promise.&lt;Response&gt;</code>
Tries to sync all the pending requests. A response is awaited from the previous request before beginning the next one.

**Kind**: instance method of <code>[NetworkQueue](#module_lib/network.NetworkQueue)</code>  
**Returns**: <code>Promise.&lt;Response&gt;</code> - the last response from the queue  
<a name="module_lib/network.NetworkQueue+add"></a>

#### networkQueue.add(...items) ⇒ <code>Promise.&lt;Array&gt;</code>
Add items to the queue

**Kind**: instance method of <code>[NetworkQueue](#module_lib/network.NetworkQueue)</code>  

| Param | Type |
| --- | --- |
| ...items | <code>Object</code> | 

<a name="module_lib/network.NetworkQueue+push"></a>

#### networkQueue.push(url, init)
Add a single fetch to the queue

**Kind**: instance method of <code>[NetworkQueue](#module_lib/network.NetworkQueue)</code>  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> |  |
| init | <code>Object</code> | passed to fetch |

<a name="module_lib/network.background"></a>

### lib/network.background(path, [fetchOptions], [prefix]) ⇒ <code>Promise.&lt;null&gt;</code>
Adds a request to the network queue and syncs it in the background.If Background Sync api is present, then Service Workers will be usedto sync the data in the background.

**Kind**: static method of <code>[lib/network](#module_lib/network)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| path | <code>string</code> |  |  |
| [fetchOptions] | <code>Object</code> |  | passed as fetch init |
| [prefix] | <code>string</code> | <code>&quot;/api&quot;</code> | prefix for the path |

<a name="module_lib/network..STORE_NAME"></a>

### lib/network~STORE_NAME : <code>string</code>
**Kind**: inner constant of <code>[lib/network](#module_lib/network)</code>  
<a name="module_lib/network..DB_NAME"></a>

### lib/network~DB_NAME : <code>string</code>
**Kind**: inner constant of <code>[lib/network](#module_lib/network)</code>  
