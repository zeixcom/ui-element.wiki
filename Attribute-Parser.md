# Attribute Parser

Web Components can have observed attributes, that trigger the `attributeChangedCallback`:

    js`static observedAttributes = ['value']`

UIElement parses these attributes according to a declarative static Property called `attributeMap`:

    js`static attributeMap = {
        value: asInteger
    }`