[![Inline docs](http://inch-ci.org/github/One-Nexus/sQuery.svg?branch=master)](http://inch-ci.org/github/One-Nexus/sQuery)
[![Build Status](https://travis-ci.com/One-Nexus/sQuery.svg?branch=master)](https://travis-ci.com/One-Nexus/sQuery)
[![codecov](https://codecov.io/gh/One-Nexus/sQuery/branch/master/graph/badge.svg)](https://codecov.io/gh/One-Nexus/sQuery)

> Interact with DOM elements that follow the Synergy naming convention

<img height="56px" src="http://www.onenexus.io/squery/images/squery-logo.png?v=2" />

* [Overview](#overview)
* [Installation & Setup](#installation--setup)
* [sQuery()](#synergy-query)
* [API](#api)

## Overview

The `sQuery()` function and its methods are used for interacting with DOM elements that follow the [Synergy naming convention](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#3-naming-convention).

> [Learn how to integrate with React Synergy modules](#TODO)

###### Example

```html
<div class="foo">
    <div class="foo_bar"><div>
</div>
```

```js
sQuery('foo').getComponent('bar').addModifier('fizz');
```

###### Result

```html
<div class="foo">
    <div class="foo_bar-fizz"><div>
</div>
```

## Installation & Setup

```
npm install --save @onenexus/squery
```

```jsx
import 'sQuery' from '@onenexus/squery';

// Optionally attach sQuery methods to Element + NodeList prototypes
sQuery.init(); 
```

> See the [`sQuery.init()`](#init-method) method for advanced setup

## sQuery()

```jsx
sQuery(query, callback, defaults, custom, parser);
```

<table class="table">
    <thead>
        <tr>
            <th>Param</th>
            <th>Type</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="#query"><code>query</code></a></td>
            <td><code>*</code></td>
            <td>The query to retrieve/pass DOM elements - this is the only required parameter</td>
        </tr>
        <tr>
            <td><a href="#callback"><code>[callback]</code></a></td>
            <td><code>Function</code></td>
            <td>Function to call on each element returned from <code>query</code></td>
        </tr>
        <tr>
            <td><a href="#defaults"><code>[defaults]</code></a></td>
            <td><code>Object</code></td>
            <td>Default configuration (will be merged with <code>custom</code> and passed to <code>callback</code>)</td>
        </tr>
        <tr>
            <td><a href="#custom"><code>[custom]</code></a></td>
            <td><code>Object</code></td>
            <td>Custom configuration (will be merged with <code>custom</code> and passed to <code>callback</code>)</td>
        </tr>
        <tr>
            <td><a href="#parser"><code>[parser]</code></a></td>
            <td><code>Function</code></td>
            <td>Function to call on the merged <code>default</code> + <code>custom</code> object</td>
        </tr>
    </tbody>
</table>

### Query

This parameter should be used to determine which HTML Element(s) from the DOM you are interested in. Throughout the Wiki, what you enter as the value for this parameter will be referred to as a _Synergy Selector_.

A Synergy Selector can be one of the following:

* A string matching the name of a module - all elements that match the module name will be returned ([learn how an element's module name is determined](#TODO))
* A string representing a selector that will be passed to a `document.querySelectorAll` call
* An HTML Element - only this element will be returned
* A NodeList - all element nodes in the list will be returned
* An array where the first value will be the `query`
* An object which contains a `name` key to be treated as the module name - all elements that match the module name will be returned ([learn how an element's module name is determined](#TODO))

###### Examples

```html
<div class="foo" id="bar">...</div>
```

The below queries would all return the above HTML Element ([learn more about the `query` method](#TODO)):

```jsx
sQuery('foo').query;
sQuery('.foo').query;
sQuery(document.getElementById('bar')).query;
sQuery(document.querySelectorAll('.foo')).query;
sQuery(['foo']).query;
sQuery({name: 'foo'}).query;
```

###### Overriding Module Name

In the above example, the module name is `foo`. This means that `foo` will be used as the namespace for sQuery operations:

```jsx
sQuery('foo', function(element) {
    sQuery(element).addModifier('buzz');
});
```

Resulting in:

```html
<div class="foo foo-buzz" id="bar">...</div>
```

If you wanted to achieve the following result:

```html
<div class="foo fizz-buzz" id="bar">...</div>
```

...you can override the module name like so:

* target the element by passing an array with the first value as the [Synergy Selector query](#query)
* choose a new module name by passing it as the second value in the array

```jsx
sQuery(['foo', 'fizz'], function(element) {
    sQuery(element).addModifier('buzz');
});
```

### Callback

This parameter should be used to pass a reference to a function that will be called upon each HTML element matched by the [`query` parameter](#query).

```jsx
callback(element, options)
```

<table class="table">
    <thead>
        <tr>
            <th>Param</th>
            <th>Type</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>element</code></td>
            <td><code>HTMLElement</code></td>
            <td>Each HTML Element returned from the <a href="#query"><code>query</code> parameter</a></td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td><code>Object</code></td>
            <td>Object containing deeply merged <a href="#defaults"><code>defaults</code></a> + <a href="#custom"><code>custom</code></a> objects</td>
        </tr>
    </tbody>
</table>

###### High-Level Example

```html
<div id="myModule">...</div>
```

```jsx
window.someOtherConfigObject = {
    someProperty: true;
}
```

```jsx
var defaults = {
    someProperty: false;
}

sQuery(document.getElementById('myModule'), function(element, options) {
    if (options.someProperty) {
        element.style.color = red;
    }
}, defaults, someOtherConfigObject);
```

###### Result

```html
<div id="myModule" style="color: red;">...</div>
```

### Defaults

This parameter should be used to pass any default configuration for your module - it will be merged with any custom values passed via the optional [`custom` parameter](#custom) and passed to the [`callback` parameter](#callback).

###### High-Level Example

```html
<div class="myModule">...</div>
<div class="myModule">...</div>
```

```jsx
var defaults = {
    someProperty = false;
}

function myModule(custom) {
    sQuery('myModule', function(element, options) {
        if (options.someProperty) {
            element.style.color = red;
        }
    }, defaults, custom); 
}
```

### Custom

This parameter should be used to pass any custom configuration for your module - it will be merged with any default values passed via the [`defaults` parameter](#defaults) and passed to the [`callback` parameter](#callback).

###### High-Level Example

```html
<div class="myModule">...</div>
<div class="myModule">...</div>
```

```jsx
var defaults = {
    someProperty = false;
}

function myModule(custom) {
    sQuery('myModule', function(element, options) {
        if (options.someProperty) {
            element.style.color = red;
        }
    }, defaults, custom); 
}
```

```jsx
myModule({
    someProperty: true
});
```

###### Result

```html
<div class="myModule" style="color: red;">...</div>
<div class="myModule" style="color: red;">...</div>
```

### Parser

This parameter should be used to pass a reference to a function that will be called upon the `options` object to create a new object that will be sent to the `callback` function.

###### High-Level Example

```jsx
// Make all strings in `options` uppercase
function parser(options) {
    for (var option in options) {
        if (typeof option === 'String') {
            options[option] = option.toUpperCase();
        }
    }

    return options;
}
```

```jsx
var options = {
    fizz: 'buzz';
}

sQuery('myModule', function(element, options) {
    console.log(options.fizz); // 'BUZZ'
}, options, someOtherConfigObject, parser); 
```

## API

* [Init Method](#init-method)
* [DOM Methods](#dom-methods)

### Init Method

The One-Nexus tools that work with DOM elements that follow the Synergy naming convention all attempt to share the same configuration by looking for a `window.Synergy` object. This object and the configuration values can be set manually, or by calling the `sQuery.init()` method (if you use other One-Nexus tools, this object may already exist).

```
sQuery.init(options)
```

<table class="table">
    <thead>
        <tr>
            <th>Param</th>
            <th>Type</th>
            <th>Default</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>options.elementProto</code></td>
            <td><code>Boolean</code></td>
            <td><code>true</code></td>
            <td>Attach sQuery methods to the Element prototype <a href="#init-footnote1"><sup>[1]</sup></a></td>
        </tr>
        <tr>
            <td><code>options.nodeListProto</code></td>
            <td><code>Boolean</code></td>
            <td><code>true</code></td>
            <td>Attach sQuery methods to the NodeList prototype <a href="#init-footnote1"><sup>[1]</sup></a></td>
        </tr>
        <tr>
            <td><code>options.preset</code></td>
            <td><code>('Synergy'|'BEM')</code></td>
            <td><code>'Synergy'</code></td>
            <td>Choose a naming convention preset</td>
        </tr>
        <tr>
            <td><code>options.attachToWindow</code></td>
            <td><code>Boolean</code></td>
            <td><code>true</code></td>
            <td>Attach <code>sQuery</code> to <code>window</code> object, and update/create <code>window.Synergy</code> object</td>
        </tr>
        <tr>
            <td><a href="#optionsaltermethodname"><code>options.alterMethodName</code></a></td>
            <td><code>Array</code></td>
            <td><code>['sQuery']</code></td>
            <td>Set to alter method names when using a preset different to <code>'Synergy'</code></td>
        </tr>
        <tr>
            <td><code>options.modifierGlue</code></td>
            <td><code>String</code></td>
            <td><code>undefined</code></td>
            <td>Overwrite the <code>modifierGule</code> defined by <code>options.preset</code></td>
        </tr>
        <tr>
            <td><code>options.componentGlue</code></td>
            <td><code>String</code></td>
            <td><code>undefined</code></td>
            <td>Overwrite the <code>componentGlue</code> defined by <code>options.preset</code></td>
        </tr>
    </tbody>
</table>

<sup><a name="init-footnote1">[1]</a>: sQuery will only attach a method to the Element/NodeList prototype if it doesn't already exist - this is never the case using the default `Synergy` preset</sup>

###### Example to Work With BEM Syntax

```js
sQuery.init({ componentGlue: '__', modifierGlue: '--' });
```

###### Or

```js
sQuery.init({ preset: 'BEM' });
```

###### Equivalent To

> Assuming `window.Synergy` did not previously exist

```js
window.Synergy = { componentGlue: '__', modifierGlue: '--' };
```

#### options.alterMethodName

Certain method names potentially contain the terms `module` or `component`, so if using a different preset like `BEM`, you would still have to work with method names like `getComponent`, even though you refer to `components` as `elements`. This property can alter the method names to match that of your preset.

##### window.sQuery

* Add `sQuery` to `options.alterMethodName` array (added by default)

```js
sQuery.init({ alterMethodName: ['sQuery']});
```

The safest way to use method names that follow the naming convention defined by `options.preset` (if set to something other than `Synergy`, e.g. `BEM`) is for you to access the renamed method from the global `sQuery` object, passing the [Synergy selector](#query) as the first parameter, and the rest of the normal method's parameters afterwards.

> This requires `option.attachToWindow` to be `true`

```jsx
sQuery('#fizz').getComponent('buzz');
```

when using the `BEM` preset this method would become:

```jsx
sQuery.getElement('#fizz', 'buzz');
```

##### elementProto/nodeListProto

* Add `elementProto` and/or `nodeListProto` to `options.alterMethodName` array

```js
sQuery.init({ alterMethodName: ['elementProto', 'nodeListProto']});
```

With `elementProto` and/or `nodeListProto` set to `true`, you can alter the method names before they are attached to the respective prototypes, meaning you could now do `getElement` instead of `getComponent`.

```jsx
document.getElementById('fizz').getComponent('buzz');
```

when using the `BEM` preset this method would become:

```jsx
document.getElementById('fizz').getElement('buzz');
```

> Doing this is dangerous because `Element` already exists in web APIs, meaning properties that should now be things like [`parentElement`](https://developer.mozilla.org/en-US/docs/Web/API/Node/parentElement) won't be updated by sQuery

### DOM Methods

* [.add()](#TODO)
* [.addModifier()](#TODO)
* [.component()](#TODO)
* [.find()](#TODO)
* [.getChildComponent()](#TODO)
* [.getChildComponents()](#TODO)
* [.getModifiers()](#TODO)
* [.has()](#TODO)
* [.hasModifier()](#TODO)
* [.is()](#TODO)
* [.isComponent()](#TODO)
* [.modifier()](#TODO)
* [.parent()](#TODO)
* [.parentComponent()](#TODO)
* [.remove()](#TODO)
* [.removeModifier()](#TODO)
* [.set()](#TODO)
* [.setComponent()](#TODO)
* [.unset()](#TODO)
* [.unsetComponent()](#TODO)
* [.query()](#TODO)