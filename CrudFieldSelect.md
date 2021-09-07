This field is used to display a field select type on crud modules.

### Options
You may use options as a play array of strings or an array of objects.

##### Array of strings
```javascript

new CrudField('fieldName').options(['option_1', 'option_2'])

```

#### Array of objects
```javascript
new CrudField('fieldName').options([
  {
   // Here you can use your label
   // NOTE: here you can use a translation key if you want this label to be translated.
    text: 'label',
   // The value must be used to send to the server.
    value: 'value'
  }
])
```