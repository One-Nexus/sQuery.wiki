## 1. Update Component/Modifier Glue

Pass the relevant options when calling [`sQuery.init()`](https://github.com/One-Nexus/sQuery/wiki#init-method):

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

## 2. Update API

Certain method names potentially contain the terms `module` or `component`, so if using a different preset like `BEM`, you would still have to work with method names like `getComponent`, even though you refer to `components` as `elements`. This property can alter the method names to match that of your preset.

### Update Global sQuery Object

* Add `sQuery` to `options.alterMethodName` array (added by default)

```js
sQuery.init({ alterMethodName: ['sQuery']});
```

The safest way to use method names that follow the naming convention defined by `options.preset` (if set to something other than `Synergy`, e.g. `BEM`) is for you to access the renamed method from the global `sQuery` object, passing the [Synergy selector](#query) as the first parameter, and the rest of the normal method's parameters afterwards.

###### Before

```jsx
sQuery('#fizz').getComponent('buzz');
```

###### After

```jsx
sQuery.getElement('#fizz', 'buzz');
```

### Update Element/NodeList Prototypes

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

> Doing this is dangerous because `Element` already exists in web APIs, meaning properties that should now be things like [`parentElement`](https://developer.mozilla.org/en-US/docs/Web/API/Node/parentElement) won't be affected by sQuery as expected