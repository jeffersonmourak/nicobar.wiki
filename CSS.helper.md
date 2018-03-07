<a name="CSS"></a>

## CSS
Nicobar

**Kind**: global class  

* [CSS](#CSS)
    * [.getClassHash()()](#CSS+getClassHash_new) ⇒ <code>String</code>
    * [.hasNicobar(element)](#CSS+hasNicobar(element)) ⇒ <code>Boolean</code>
    * [.intelligentSelector(element)](#CSS+intelligentSelector(element)) ⇒ <code>String</code>
    * [.fromObjToCss(object)](#CSS+fromObjToCss(object)) ⇒ <code>String</code>

<a name="CSS+getClassHash_new"></a>

### csS.getClassHash()() ⇒ <code>String</code>
Creates a random class name.

**Kind**: instance method of [<code>CSS</code>](#CSS)  
<a name="CSS+hasNicobar(element)"></a>

### csS.hasNicobar(element) ⇒ <code>Boolean</code>
Checks if the element has or not the Nicobar class name set

**Kind**: instance method of [<code>CSS</code>](#CSS)  
**Returns**: <code>Boolean</code> - Status if the element has or not the nicobar class name  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | Element that can already have added the Nicobar class |

<a name="CSS+intelligentSelector(element)"></a>

### csS.intelligentSelector(element) ⇒ <code>String</code>
Get's the name of the selector for the component

**Kind**: instance method of [<code>CSS</code>](#CSS)  
**Returns**: <code>String</code> - selector string.  

| Param | Type |
| --- | --- |
| element | <code>HTMLElement</code> | 

<a name="CSS+fromObjToCss(object)"></a>

### csS.fromObjToCss(object) ⇒ <code>String</code>
Conversts the Custom Properties object to CSS

**Kind**: instance method of [<code>CSS</code>](#CSS)  
**Returns**: <code>String</code> - the CSS code with custom properties.  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | Custom properties names collection |

