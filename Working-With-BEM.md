## 1. Update Synergy/sQuery Parameters

Pass the relevant options when calling [`sQuery.init()`](https://github.com/One-Nexus/sQuery/wiki#init-method):

```js
sQuery.init({ 
    componentGlue: '__', 
    modifierGlue: '--', 
    multipleClasses: true 
});
```

###### Or

```js
sQuery.init({ preset: 'BEM' });
```

Doing so will update/create a global window.Synergy object which allows other Synergy tools to share the same configuration ([Learn more](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#7-synergy-contract) about this convention), similar to manually doing something like:

```js
window.Synergy = { 
    ...(window.Synergy || {}),

    componentGlue: '__', 
    modifierGlue: '--' , 
    multipleClasses: false 
};
```

> Setting `multipleClasses` to `true` ensures that sQuery will add new classes when applying modifiers, rather than chaining modifiers to the same class

## 2. Update API

Certain API method names contain the terms `module` or `component`, so if using a different preset like `BEM`, you would still have to work with method names like `getComponent`, even though you refer to `components` as `elements` (so you would ideally prefer to use `getElement`). This property can alter the method names to match that of your preset.

### Update sQuery API

* Add `sQuery` to `options.alterMethodName` array

> This is added by default, so your API will automatically be updated when using a specified preset such as BEM

```js
sQuery.init({ 
    // to reiterate, doing this would be superfluous
    // as it's done by default
    alterMethodName: ['sQuery']
});
```

###### Before

```jsx
sQuery('#fizz').getComponent('buzz');

// or...
sQuery.getComponent(document.getElementByID('fizz'), 'buzz');
```

###### After

```jsx
sQuery('#fizz').getElement('buzz');

// or...
sQuery.getElement(document.getElementByID('fizz'), 'buzz');
```

### Update Element/NodeList Prototypes (optional)

* Add `elementProto` and/or `nodeListProto` to `options.alterMethodName` array

```js
sQuery.init({ 
    alterMethodName: ['elementProto', 'nodeListProto']
});
```

With `elementProto` and/or `nodeListProto` set to `true` when calling [`sQuery.init`](https://github.com/One-Nexus/sQuery/wiki/.init()), you can alter the method names before they are attached to the respective prototypes, meaning you could now do `Element.prototype.getElement` instead of `Element.prototype.getComponent`.

```jsx
document.getElementById('fizz').getComponent('buzz');
```

when using the `BEM` preset this method would become:

```jsx
document.getElementById('fizz').getElement('buzz');
```

> Doing this is dangerous because `Element` already exists in web APIs - as sQuery will not overwrite existant properties on the prototype, you risk the sQuery API not working properly if certain names ever clash in the future (as it stands there are currently no clashes)