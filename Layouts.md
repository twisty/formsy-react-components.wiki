There are currently three layout modes that you can select.

1. [Horizontal](#horizontal)
2. [Vertical](#vertical)
3. [Element only](#element-only)

The default layout is "Horizontal".

## Horizontal layout

```jsx
<Input
  name="my-input"
  type="text"
  layout="horizontal"
/>
```

The horizontal layout aims to mirror the [Bootstrap horizontal form layout](http://getbootstrap.com/css/#forms-horizontal).

This layout requires that the enclosing form has the `form-horizontal` classname applied.

The default classes are `col-sm-3` for the labels, and `col-sm-9` for the element. It is possible to modify these classes, see [Modifying CSS class names](#modifying-css-class-names).

## Vertical layout

```jsx
<Input
  name="my-input"
  type="text"
  layout="vertical"
/>
```

This is similar to the horizontal layout, except we don’t add any grid classes to the component. This layout is the same as the [Bootstrap basic form example](http://getbootstrap.com/css/#forms-example).

## “Element only” layout

```jsx
<Input
  name="my-input"
  type="text"
  layout="elementOnly"
/>
```

Only renders the form control.

# Modifying CSS class names

We may also add or remove CSS class names on the markup generated for the enclosing row, label, and element wrapper.

Class names are added or removed using the ["deduped" version of JedWatson/classnames](https://github.com/JedWatson/classnames#alternate-dedupe-version).

```jsx
<Input
  name="cssRowTweak"
  id="example"
  type="text"
  rowClassName="yellow"
  labelClassName={[{'col-sm-3': false}, 'col-sm-5']}
  elementWrapperClassName={[{'col-sm-9': false}, 'col-sm-7']}
/>
```

The html generated for the example above is:

```html
<div class="form-group row yellow">
  <label class="control-label col-sm-5" for="example">This row is yellow</label>
  <div class="col-sm-7">
    <input class="form-control" name="cssRowTweak" value="" type="text" id="example">
  </div>
</div>
```

---

See the [Layout tweaks](http://twisty.github.io/formsy-react-components/playground/) in the playground for an example ([code](https://github.com/twisty/formsy-react-components/blob/1c15bdffa3f1511d333eb9084d621a6a95e7715e/playground/app.js#L254-L268)).
