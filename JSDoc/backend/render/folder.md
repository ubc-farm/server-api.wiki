<a name="module_backend/render/folder"></a>

## ~~backend/render/folder~~
***Deprecated***


* ~~[backend/render/folder](#module_backend/render/folder)~~
    * [.contains(dir, filename)](#module_backend/render/folder.contains) ⇒ <code>Promise.&lt;boolean&gt;</code>
    * [.list(dir)](#module_backend/render/folder.list) ⇒ <code>Promise.&lt;Array.&lt;string&gt;&gt;</code>

<a name="module_backend/render/folder.contains"></a>

### backend/render/folder.contains(dir, filename) ⇒ <code>Promise.&lt;boolean&gt;</code>
Checks if directory contains the file

**Kind**: static method of <code>[backend/render/folder](#module_backend/render/folder)</code>  
**Returns**: <code>Promise.&lt;boolean&gt;</code> - wheter or not the file(s) are present  

| Param | Type | Description |
| --- | --- | --- |
| dir | <code>string</code> | path to directory |
| filename | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | name of file, or array of possible files |

<a name="module_backend/render/folder.list"></a>

### backend/render/folder.list(dir) ⇒ <code>Promise.&lt;Array.&lt;string&gt;&gt;</code>
Lists immediate subdirectories of dir

**Kind**: static method of <code>[backend/render/folder](#module_backend/render/folder)</code>  
**Returns**: <code>Promise.&lt;Array.&lt;string&gt;&gt;</code> - names of subdirectories  

| Param | Type | Description |
| --- | --- | --- |
| dir | <code>string</code> | path to directory |

