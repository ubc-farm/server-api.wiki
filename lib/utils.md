## Modules

<dl>
<dt><a href="#module_utils">utils</a></dt>
<dd></dd>
</dl>

## Constants

<dl>
<dt><a href="#domReady">domReady</a> : <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Resolves when the DOM is ready to interact with</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#arrayToMap">arrayToMap(array, idKey)</a> ⇒ <code>Map.&lt;string, Object&gt;</code></dt>
<dd><p>Transforms an array of objects into a keyed map, using the specified
key property as the key used in the Map.</p>
</dd>
<dt><a href="#arrayToObjectMap">arrayToObjectMap(array, idKey)</a> ⇒ <code>Object</code></dt>
<dd><p>Transforms an array of objects into a keyed object, using the specified
key property as the key used in the new object.</p>
</dd>
<dt><a href="#has">has()</a></dt>
<dd><p>Fork of <a href="https://github.com/JedWatson/classnames/blob/master/index.js">https://github.com/JedWatson/classnames/blob/master/index.js</a>
Slight ES6 adjustments</p>
</dd>
</dl>

<a name="module_utils"></a>

## utils
<a name="domReady"></a>

## domReady : <code>Promise.&lt;void&gt;</code>
Resolves when the DOM is ready to interact with

**Kind**: global constant  
**Requires**: <code>module:document</code>  
**See**: [https://github.com/jakearchibald/offline-wikipedia](https://github.com/jakearchibald/offline-wikipedia)  
**Author:** Jake Archibald  
<a name="arrayToMap"></a>

## arrayToMap(array, idKey) ⇒ <code>Map.&lt;string, Object&gt;</code>
Transforms an array of objects into a keyed map, using the specifiedkey property as the key used in the Map.

**Kind**: global function  

| Param | Type |
| --- | --- |
| array | <code>Array.&lt;Object&gt;</code> | 
| idKey | <code>string</code> | 

<a name="arrayToObjectMap"></a>

## arrayToObjectMap(array, idKey) ⇒ <code>Object</code>
Transforms an array of objects into a keyed object, using the specifiedkey property as the key used in the new object.

**Kind**: global function  

| Param | Type |
| --- | --- |
| array | <code>Array.&lt;Object&gt;</code> | 
| idKey | <code>string</code> | 

<a name="has"></a>

## has()
Fork of https://github.com/JedWatson/classnames/blob/master/index.jsSlight ES6 adjustments

**Kind**: global function  
