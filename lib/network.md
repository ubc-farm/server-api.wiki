<a name="module_lib/network"></a>

## lib/network

* [lib/network](#module_lib/network)
    * [~ObjectStore](#module_lib/network..ObjectStore)
        * [new ObjectStore(STORE_NAME, [DB_NAME], [upgradeCallback])](#new_module_lib/network..ObjectStore_new)
        * [.dbPromise](#module_lib/network..ObjectStore.ObjectStore+dbPromise) : <code>Promise.&lt;DB&gt;</code>
    * [~STORE_NAME](#module_lib/network..STORE_NAME) : <code>string</code>
    * [~DB_NAME](#module_lib/network..DB_NAME) : <code>string</code>

<a name="module_lib/network..ObjectStore"></a>

### lib/network~ObjectStore
Convenience class for IndexedDB object store methods.

**Kind**: inner class of <code>[lib/network](#module_lib/network)</code>  

* [~ObjectStore](#module_lib/network..ObjectStore)
    * [new ObjectStore(STORE_NAME, [DB_NAME], [upgradeCallback])](#new_module_lib/network..ObjectStore_new)
    * [.dbPromise](#module_lib/network..ObjectStore.ObjectStore+dbPromise) : <code>Promise.&lt;DB&gt;</code>

<a name="new_module_lib/network..ObjectStore_new"></a>

#### new ObjectStore(STORE_NAME, [DB_NAME], [upgradeCallback])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| STORE_NAME | <code>string</code> |  | name of object store |
| [DB_NAME] | <code>string</code> | <code>&quot;ubc-farm&quot;</code> | name of the database |
| [upgradeCallback] | <code>function</code> |  | used to upgrade DB |

<a name="module_lib/network..ObjectStore.ObjectStore+dbPromise"></a>

#### objectStore.dbPromise : <code>Promise.&lt;DB&gt;</code>
**Kind**: instance constant of <code>[ObjectStore](#module_lib/network..ObjectStore)</code>  
<a name="module_lib/network..STORE_NAME"></a>

### lib/network~STORE_NAME : <code>string</code>
**Kind**: inner constant of <code>[lib/network](#module_lib/network)</code>  
<a name="module_lib/network..DB_NAME"></a>

### lib/network~DB_NAME : <code>string</code>
**Kind**: inner constant of <code>[lib/network](#module_lib/network)</code>  
