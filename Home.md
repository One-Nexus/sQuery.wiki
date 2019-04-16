[![Inline docs](http://inch-ci.org/github/One-Nexus/sQuery.svg?branch=master)](http://inch-ci.org/github/One-Nexus/sQuery)
[![Build Status](https://travis-ci.com/One-Nexus/sQuery.svg?branch=master)](https://travis-ci.com/One-Nexus/sQuery)
[![codecov](https://codecov.io/gh/One-Nexus/sQuery/branch/master/graph/badge.svg)](https://codecov.io/gh/One-Nexus/sQuery)

> Interact with DOM elements that follow the Synergy naming convention

<img height="56px" src="http://www.onenexus.io/squery/images/squery-logo.png?v=2" />

* [Overview](#overview)
* [Installation & Setup](#installation--setup)
* [sQuery()](https://github.com/One-Nexus/sQuery/wiki/sQuery())
* [API](#api)

## Overview

The `sQuery()` function and its methods are used for interacting with DOM elements that follow the [Synergy naming convention](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#3-naming-convention).

> [Learn how to integrate with React components](#TODO)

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

### Why?

In a world where DOM elements are becoming more structured and modular, querying DOM elements via classes becomes WET, affecting things like readability, scalability and maintainability.

Consider attempting something like the above using vanilla JS:

```js
const foos = document.getElementsByClassName('foo');

foos.forEach(foo => {
    const bars = foo.getElementsByClassName('foo_bar');

    bars.forEach(bar => bar.classList.replace('foo_bar', 'foo_bar-fizz');
});
```

...and even then, to account for things like pre-existing [modifiers](#TODO) the above code would need further pieces of logic. These fragments of logic are what make sQuery so useful; by identifying and abstracting these commonly-occurring behaviours into their own API, sQuery allows you to interact with structured DOM elements effortlessly by targeting [modules](#TODO) and [components](#TODO) and adding/removing [modifiers](#TODO) to them.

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

> Using BEM? Checkout the [Working With BEM](https://github.com/One-Nexus/sQuery/wiki/Working-With-BEM) page

## API

* [Init Method](#init-method)
* [DOM Methods](#dom-methods)
* [Properties](#properties)

### Init Method

```js
sQuery.init({ ...options })
```

* Used for creating/updating `window.Synergy` object with desired configuration
* Used for attaching [DOM methods](#dom-methods) to Element/NodeList prototype

Available options:

<table class="table">
    <thead>
        <tr>
            <th>Option</th>
            <th>Type</th>
            <th>Default</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>elementProto</code></td>
            <td><code>Boolean</code></td>
            <td><code>true</code></td>
            <td>Attach sQuery methods to the Element prototype <a href="#init-footnote1"><sup>[1]</sup></a></td>
        </tr>
        <tr>
            <td><code>nodeListProto</code></td>
            <td><code>Boolean</code></td>
            <td><code>true</code></td>
            <td>Attach sQuery methods to the NodeList prototype <a href="#init-footnote1"><sup>[1]</sup></a></td>
        </tr>
        <tr>
            <td><code>preset</code></td>
            <td><code>('Synergy'|'BEM')</code></td>
            <td><code>'Synergy'</code></td>
            <td>Choose a naming convention preset</td>
        </tr>
        <tr>
            <td><code>Synergy</code></td>
            <td><code>Boolean</code></td>
            <td><code>true</code></td>
            <td>Update/create <code>window.Synergy</code> object</td>
        </tr>
        <tr>
            <td><a href="#optionsaltermethodname"><code>alterMethodName</code></a></td>
            <td><code>Array</code></td>
            <td><code>['sQuery']</code></td>
            <td>Set to alter method names when using a preset different to <code>'Synergy'</code></td>
        </tr>
        <tr>
            <td><code>modifierGlue</code></td>
            <td><code>String</code></td>
            <td><code>undefined</code></td>
            <td>Overwrite the <code>modifierGule</code> defined by <code>preset</code></td>
        </tr>
        <tr>
            <td><code>componentGlue</code></td>
            <td><code>String</code></td>
            <td><code>undefined</code></td>
            <td>Overwrite the <code>componentGlue</code> defined by <code>preset</code></td>
        </tr>
    </tbody>
</table>

<sup><a name="init-footnote1">[1]</a>: sQuery will only attach a method to the Element/NodeList prototype if it doesn't already exist - this is never the case using the default `Synergy` preset</sup>

### DOM Methods

* [.add()](https://github.com/One-Nexus/sQuery/wiki/.add())
* [.addModifier()](https://github.com/One-Nexus/sQuery/wiki/.addModifier())
* [.component()](https://github.com/One-Nexus/sQuery/wiki/.component())
* [.find()](https://github.com/One-Nexus/sQuery/wiki/.find())
* [.getChildComponent()](https://github.com/One-Nexus/sQuery/wiki/.getComponent())
* [.getChildComponents()](https://github.com/One-Nexus/sQuery/wiki/.getComponents())
* [.getModifiers()](https://github.com/One-Nexus/sQuery/wiki/.getModifiers())
* [.has()](https://github.com/One-Nexus/sQuery/wiki/.has())
* [.hasModifier()](https://github.com/One-Nexus/sQuery/wiki/.hasModifier())
* [.is()](https://github.com/One-Nexus/sQuery/wiki/.is())
* [.isComponent()](https://github.com/One-Nexus/sQuery/wiki/.isComponent())
* [.modifier()](https://github.com/One-Nexus/sQuery/wiki/.modifier())
* [.parent()](https://github.com/One-Nexus/sQuery/wiki/.parent())
* [.parentComponent()](https://github.com/One-Nexus/sQuery/wiki/.parentComponent())
* [.remove()](https://github.com/One-Nexus/sQuery/wiki/.remove())
* [.removeModifier()](https://github.com/One-Nexus/sQuery/wiki/.removeModifier())
* [.setComponent()](https://github.com/One-Nexus/sQuery/wiki/.setComponent())
* [.subComponent()](https://github.com/One-Nexus/sQuery/wiki/.subComponent())
* [.unsetComponent()](https://github.com/One-Nexus/sQuery/wiki/.unsetComponent())

### Properties

* [namespace](#namespace)
* [DOMNodes](#domnodes)
* [DOMNode](#domnode)

#### Namespace

```js
sQuery(query).namespace; // returns namespace of element(s) returned by `query`
```

#### DOMNodes

```js
sQuery(query).DOMNodes; // returns elements matched by `query`
```

#### DOMNode

```js
sQuery(query).DOMNode; // returns first element matched by `query`
```