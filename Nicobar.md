<a name="Nicobar"></a>

## Nicobar
Nicobar

**Kind**: global class  

* [Nicobar](#Nicobar)
    * [new Nicobar()](#new_Nicobar_new)
    * [.Nicobar()](#Nicobar+Nicobar) ⇒ <code>React.Component</code>
    * [.component(className, style, [element])](#Nicobar+component) ⇒ <code>React.Component</code>
    * [.set(target, data)](#Nicobar+set)

<a name="new_Nicobar_new"></a>

### new Nicobar()
Initiate the library

<a name="Nicobar+Nicobar"></a>

### nicobar.Nicobar() ⇒ <code>React.Component</code>
Returns the React Wrap component to be used on your component

**Kind**: instance method of [<code>Nicobar</code>](#Nicobar)  
**Returns**: <code>React.Component</code> - Wrapper component  
**Example**  
//usage
```javascript
import { Nicobar } from 'nicobar'

class MyComponent extends React.Component {
 render() {
   return <Nicobar style={obj}>
     ...
   </Nicobar>
 }
}
```
<a name="Nicobar+component"></a>

### nicobar.component(className, style, [element]) ⇒ <code>React.Component</code>
Single Component implementation for Nicobar

**Kind**: instance method of [<code>Nicobar</code>](#Nicobar)  
**Returns**: <code>React.Component</code> - Returns the element wrapped by Nicobar  

| Param | Type | Description |
| --- | --- | --- |
| className | <code>String</code> | Class name used in CSS to handle the custom properties |
| style | <code>Object</code> | Object with name of custom properties that you want change. |
| [element] | <code>React.Component</code> \| <code>Strung</code> | Element that will be rendered in this context. |

**Example**  
//usage with dom element
```javascript
import { component } from 'nicobar'

const MyNicobarComponent = component.div('className', { myStyle });

class MyComponent extends React.Component {
 render() {
   return <div>
     ...
      <MyNicobarComponent />
     ...
   </div>
 }
}
```
**Example**  
//usage with Custom Component
```javascript
import { component } from 'nicobar'
import OtherComponent from 'any_file'

const MyNicobarComponent = component('className', { myStyle }, OtherComponent);

class MyComponent extends React.Component {
 render() {
   return <div>
     ...
      <MyNicobarComponent />
     ...
   </div>
 }
}
```
<a name="Nicobar+set"></a>

### nicobar.set(target, data)
Set the data to the Header and updates the Custom Properties into CSS

**Kind**: instance method of [<code>Nicobar</code>](#Nicobar)  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>HTMLElement</code> \| <code>String</code> | Customization Target |
| data | <code>Object</code> | Custom Properties values |

**Example**  
//Usage
```javascript
 nicobar.set('.some-class', { background: '#0f0' });
```
