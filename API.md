## Objects

<dl>
<dt><a href="#area-controller">area-controller</a> ⇒</dt>
<dd><p>Area controller.</p>
</dd>
<dt><a href="#areas-controller">areas-controller</a> ⇒</dt>
<dd><p>Areas controller.</p>
</dd>
<dt><a href="#area-model">area-model</a> ⇒</dt>
<dd><p>Area model builder class.</p>
</dd>
<dt><a href="#modeler">modeler</a> ⇒</dt>
<dd><p>Model assembly function. Assembles all models into one object that has access to everything.
Do this to abuse require() caching, and it give us access to every model in the
application with a single call.</p>
</dd>
<dt><a href="#status-model">status-model</a> ⇒</dt>
<dd><p>Status model builder class.</p>
</dd>
<dt><a href="#area-route">area-route</a> ⇒</dt>
<dd><p>Area routing.
Area has full CRUD support.</p>
</dd>
<dt><a href="#areas-route">areas-route</a> ⇒</dt>
<dd><p>Areas routing.
Areas only has a GET call.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#Constants">Constants()</a> ⇒</dt>
<dd><p>API constants.</p>
</dd>
</dl>

<a name="area-controller"></a>

## area-controller ⇒
Area controller.

**Kind**: global namespace  
**Returns**: An area controller access object.  

* [area-controller](#area-controller) ⇒
    * [.areaGET(req, res)](#area-controller.areaGET)
    * [.areaPOST(req, res)](#area-controller.areaPOST)
    * [.areaPUT(req, res)](#area-controller.areaPUT)

<a name="area-controller.areaGET"></a>

### area-controller.areaGET(req, res)
GET method for area.
Return the area for the given areacode,
or a 404 status and an areaError structure
containing the passed areacode.

**Kind**: static method of <code>[area-controller](#area-controller)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>any</code> | The request object. An areacode param is expected. |
| res | <code>any</code> | The response object. |

<a name="area-controller.areaPOST"></a>

### area-controller.areaPOST(req, res)
POST method for area.
Returns a status object. See [statis-model](statis-model)

**Kind**: static method of <code>[area-controller](#area-controller)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>any</code> | The request object. |
| res | <code>any</code> | The response object. |

<a name="area-controller.areaPUT"></a>

### area-controller.areaPUT(req, res)
PUT method for area.
Returns a status object. See [statis-model](statis-model)

**Kind**: static method of <code>[area-controller](#area-controller)</code>  

| Param | Type |
| --- | --- |
| req | <code>any</code> | 
| res | <code>any</code> | 

<a name="areas-controller"></a>

## areas-controller ⇒
Areas controller.

**Kind**: global namespace  
**Returns**: An areas controller access object.  
<a name="areas-controller.areasGET"></a>

### areas-controller.areasGET(req, res)
**Kind**: static method of <code>[areas-controller](#areas-controller)</code>  

| Param | Type |
| --- | --- |
| req | <code>any</code> | 
| res | <code>any</code> | 

<a name="area-model"></a>

## area-model ⇒
Area model builder class.

**Kind**: global namespace  
**Returns**: An area builder access object.  

* [area-model](#area-model) ⇒
    * [.blank()](#area-model.blank) ⇒
    * [.build(areacode, name, description)](#area-model.build) ⇒

<a name="area-model.blank"></a>

### area-model.blank() ⇒
Build a blank area object.

**Kind**: static method of <code>[area-model](#area-model)</code>  
**Returns**: A blank area.  
<a name="area-model.build"></a>

### area-model.build(areacode, name, description) ⇒
Populate a blank area object with the provided data.
Empty strings should be set to null and not an empty string.

**Kind**: static method of <code>[area-model](#area-model)</code>  
**Returns**: A populated area object.  

| Param | Type |
| --- | --- |
| areacode | <code>string</code> | 
| name | <code>string</code> | 
| description | <code>string</code> | 

<a name="modeler"></a>

## modeler ⇒
Model assembly function. Assembles all models into one object that has access to everything.
Do this to abuse require() caching, and it give us access to every model in the
application with a single call.

**Kind**: global namespace  
**Returns**: A modeler instance.  
<a name="status-model"></a>

## status-model ⇒
Status model builder class.

**Kind**: global namespace  
**Returns**: A status builder access object.  

* [status-model](#status-model) ⇒
    * [.blank()](#status-model.blank) ⇒
    * [.build(status, info, msg)](#status-model.build) ⇒
    * [.ok(info)](#status-model.ok) ⇒

<a name="status-model.blank"></a>

### status-model.blank() ⇒
Build a blank status object.
<pre><code>
{
     status: null,
     info: null,
     msg: null
}
</code></pre>

**Kind**: static method of <code>[status-model](#status-model)</code>  
**Returns**: A blank status object.  
<a name="status-model.build"></a>

### status-model.build(status, info, msg) ⇒
Build a populated status object.
<pre><code>
{
     status: {status},
     info: {info},
     msg: {msg}
}
</code></pre>

**Kind**: static method of <code>[status-model](#status-model)</code>  
**Returns**: A status object.  

| Param | Type | Description |
| --- | --- | --- |
| status | <code>any</code> | The status to set (err|warn|ok) |
| info | <code>any</code> | Relevant status info. |
| msg | <code>any</code> | A short status message. |

<a name="status-model.ok"></a>

### status-model.ok(info) ⇒
Build a default OK status object.

**Kind**: static method of <code>[status-model](#status-model)</code>  
**Returns**: A default OK status object.  

| Param | Type | Description |
| --- | --- | --- |
| info | <code>any</code> | Relevant information (optional). |

<a name="area-route"></a>

## area-route ⇒
Area routing.
Area has full CRUD support.

**Kind**: global namespace  
**Returns**: An area router.  
<a name="areas-route"></a>

## areas-route ⇒
Areas routing.
Areas only has a GET call.

**Kind**: global namespace  
**Returns**: An areas router.  
<a name="Constants"></a>

## Constants() ⇒
API constants.

**Kind**: global function  
**Returns**: An organized constants structure.  
