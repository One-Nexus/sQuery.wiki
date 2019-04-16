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

sQuery is used for interacting with DOM elements that follow the [Synergy naming convention](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#3-naming-convention).

> [Learn how to integrate with React components](#TODO)

###### Example

```html
<div class="foo">
    <div class="foo_bar"><div>
    <div class="foo_bar-alpha"><div>
</div>

<div class="foo-fizz">
    <div class="foo_bar"><div>
    <div class="foo_bar-beta"><div>
</div>
```

```js
sQuery('foo').getComponents('bar').addModifier('buzz');
```

###### Result

```html
<div class="foo">
    <div class="foo_bar-buzz"><div>
    <div class="foo_bar-alpha-buzz"><div>
</div>

<div class="foo-fizz">
    <div class="foo_bar-buzz"><div>
    <div class="foo_bar-beta-buzz"><div>
</div>
```

### Why?

In a world where DOM elements are becoming more structured and modular, querying DOM elements via classes becomes WET, affecting things like readability, scalability and maintainability. The Synergy naming convention (as used above) keeps the DOM as clean and DRY as possible by only requiring one class per element, even if that element has modifiers ([learn more](#TODO)).

Consider attempting something like the above using vanilla JS:

```js
// get all `foo` modules
const foos = document.querySelectorAll('.foo, [class*="foo-"]');

foos.forEach(foo => {
    // get all `bar` components
    const bars = foo.querySelectorAll('.foo_bar, [class*="foo_bar-"]');

    bars.forEach(bar => {
        // replace old class with new class
        bar.classList.forEach(className => {
            if (className.indexOf('foo_bar') === 0) {
                bar.classList.replace(className, `${className}-buzz`);
            }
        });
    }
});
```

Something like this would be a common occurance in projects that use the Synergy naming convention (and indeed any convention that requires you to query DOM elements and manipulate their `classList` property, such as BEM), so by identifying and abstracting these commonly-occurring behaviours into their own API, sQuery allows you to interact with structured DOM elements effortlessly by targeting [modules](#TODO) and [components](#TODO) and adding/removing [modifiers](#TODO) to them, allowing you to achieve the above with that one liner from earlier:

```js
sQuery('foo').getComponents('bar').addModifier('buzz');
```

## Installation & Setup

```
npm install --save @onenexus/squery
```

```jsx
import 'sQuery' from '@onenexus/squery';

sQuery.init(); 
```

> See the [`sQuery.init()`](#init) method for advanced setup

> Using BEM? Checkout the [Working With BEM](https://github.com/One-Nexus/sQuery/wiki/Working-With-BEM) page

## API

* [Init](#init)
* [DOM Methods](#dom-methods)

### Init

```js
sQuery.init({ ...options })
```

* Used for creating/updating `window.Synergy` object with desired configuration ([learn more](#TODO))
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

DOM methods can be used in the following ways:

###### Return value of `sQuery()` function

* Element(s) retreived via a [Synergy query](#TODO)
* Automatically passes modifier/component glue

> See the [`sQuery()`](https://github.com/One-Nexus/sQuery/wiki/sQuery()) page for more information

```js
sQuery(query)[method](...args);
```

###### Property of sQuery

* Element(s) must be explicitly passed as the first argument
* Modifier/component glue needs to be passed via the `config` argument of the method

```js
sQuery[method](node, ...args, config);
```

###### Via Element/NodeList Prototype

* Requires setting up via the [`sQuery.init()` method](#init)
* Automatically passes modifier/component glue

```js
Element[method](...args);
NodeList[method](...args);
```

#### Methods

* [.add()](https://github.com/One-Nexus/sQuery/wiki/.addModifier())
* [.addModifier()](https://github.com/One-Nexus/sQuery/wiki/.addModifier())
* [.component()](https://github.com/One-Nexus/sQuery/wiki/.component())
* [.components()](https://github.com/One-Nexus/sQuery/wiki/.component())
* [.find()](https://github.com/One-Nexus/sQuery/wiki/.find())
* [.getComponent()](https://github.com/One-Nexus/sQuery/wiki/.getComponent())
* [.getComponents()](https://github.com/One-Nexus/sQuery/wiki/.getComponents())
* [.getModifiers()](https://github.com/One-Nexus/sQuery/wiki/.getModifiers())
* [.getModules()](https://github.com/One-Nexus/sQuery/wiki/.getModules())
* [.getSubComponent()](https://github.com/One-Nexus/sQuery/wiki/.getSubComponent())
* [.getSubComponents()](https://github.com/One-Nexus/sQuery/wiki/.getSubComponents())
* [.has()](https://github.com/One-Nexus/sQuery/wiki/.hasModifier())
* [.hasModifier()](https://github.com/One-Nexus/sQuery/wiki/.hasModifier())
* [.is()](https://github.com/One-Nexus/sQuery/wiki/.is())
* [.isComponent()](https://github.com/One-Nexus/sQuery/wiki/.isComponent())
* [.isModule()](https://github.com/One-Nexus/sQuery/wiki/.isModule())
* [.modifier()](https://github.com/One-Nexus/sQuery/wiki/.modifier())
* [.module()](https://github.com/One-Nexus/sQuery/wiki/.module())
* [.modules()](https://github.com/One-Nexus/sQuery/wiki/.module())
* [.parent()](https://github.com/One-Nexus/sQuery/wiki/.parent())
* [.remove()](https://github.com/One-Nexus/sQuery/wiki/.removeModifier())
* [.removeModifier()](https://github.com/One-Nexus/sQuery/wiki/.removeModifier())
* [.setComponent()](https://github.com/One-Nexus/sQuery/wiki/.setComponent())
* [.subComponent()](https://github.com/One-Nexus/sQuery/wiki/.subComponent())
* [.subComponents()](https://github.com/One-Nexus/sQuery/wiki/.subComponent())
* [.unsetComponent()](https://github.com/One-Nexus/sQuery/wiki/.unsetComponent())