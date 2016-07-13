<a name="module_lib/folder"></a>

## lib/folder

* [lib/folder](#module_lib/folder)
    * [~exists(path)](#module_lib/folder..exists) ⇒ <code>Promise.&lt;boolean&gt;</code>
    * [~search(requestPath, ext, searchFolder)](#module_lib/folder..search) ⇒ <code>Promise.&lt;string&gt;</code>

<a name="module_lib/folder..exists"></a>

### lib/folder~exists(path) ⇒ <code>Promise.&lt;boolean&gt;</code>
Function to check if a file exists via fs.stat

**Kind**: inner method of <code>[lib/folder](#module_lib/folder)</code>  
**Returns**: <code>Promise.&lt;boolean&gt;</code> - true if the file exists, false otherwise  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | to check |

<a name="module_lib/folder..search"></a>

### lib/folder~search(requestPath, ext, searchFolder) ⇒ <code>Promise.&lt;string&gt;</code>
Helper function that searches for the correct file to serve beforereplying. Checks if requestPath.ext exists, otherwise usesrequestPath/index.ext

**Kind**: inner method of <code>[lib/folder](#module_lib/folder)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| requestPath | <code>string</code> |  | URL path |
| ext | <code>string</code> | <code>&quot;.html&quot;</code> | extension to test with |
| searchFolder | <code>string</code> |  | folder to search inside |

