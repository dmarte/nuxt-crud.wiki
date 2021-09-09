### Default translations
```javascript
{
  "crud.actions.create": "Crear {resource}",
  "crud.actions.update": "Editar",
  "crud.actions.destroy": "Borrar",
  "crud.actions.index": "Lista",
  "crud.actions.confirm": "Confirmar",
  "crud.actions.cancel": "Cancelar",
  "crud.actions.save": "Guardar",
  "crud.title.detail": "Detalle {resource}",
  "crud.title.confirm": "¿Desea ejecutar esta acción?",
  "crud.title.destroy": "¿Desea borrar {resource}?",
  "crud.message.quick_search": "Busqueda rápida",
  "crud.message.update": "Se ha guardado exitosamente la información de {resource}.",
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

### Form title translations
For the form translation priority the module will try to find a translation in the given order.

```javascript
// in your translation file...
{
   // Priority order for title on forms
   // {mode} is a placeholder for "create" or "update"
   "crud.module.{moduleName}.title.create": "Custom module title for create", 


   "crud.module.{moduleName}.title.update": "Custom module title for update {resource}", 
   "crud.module.{moduleName}.title.index": "Custom module title index list", 
   // General field name used for all modules with the same field name.
   "attribute.{fieldName}": "Field name" 
}
```