# Attribute Parser

Web Components can have observed attributes, that trigger the `attributeChangedCallback`:

```js
static observedAttributes = ['value']
```

UIElement parses these attributes according to a declarative static Property called `attributeMap`:

```js
static attributeMap = {
    value: asInteger
}
```

The `UIElement` base class will assign them to signals in the component with the same name as key:

```js
this.get('value') // will return the current value of the `value` signal as an integer `number` or `undefined` if not a number
```