### Default translations
```javascript
{
  "crud.message.quick_search": "Search" // Used in the search field text box.
}
```

### Field name translations
The package will try get the field label based on the field name used in the following order.

```javascript
// in your translation file...
{
   // Modify the field name specifically for a given module
   "crud.module.{moduleName}.attribute.{fieldName}": "Custom field name", 
   // General field name used for all modules with the same field name.
   "attribute.{fieldName}": "Field name" 
}
```