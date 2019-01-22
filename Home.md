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

> Using BEM? Checkout the [Working With BEM](https://github.com/One-Nexus/sQuery/wiki/Working-With-BEM) page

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