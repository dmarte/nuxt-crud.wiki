Create a `crud.config.js` file within your project root to configure all your needed modules.

### Define your modules

CRUD MODULES are used to build the basic UI needed (index, forms, detail page).

It is important to notice the module name is used to determine the API endpoints to make the requests.

E.g. Module fields will try to get the api endpoint `{API_URL}/api/fields`.

It is important to notice that the name of the module will define the url that will be used `{FRONT_URL}/{MODULE_PREFIX}/{MODULE_NAME}`

To define a module you must create an instance of CrudModule class.

```javascript
// In your nuxt.config.js
{
    // Here should be the list of modules to be available in your app
    modules: [
      // Register the module "fields"
      new CrudModule('fields'),
    ],
    api: {
      // This prefix will be prepended to all endpoints
      prefix: '/api/'
    }
}

```
> NOTE: We use a module named "fields" but you can use whatever name you want, just be sure to use slug-case convention for the name.
> Add fields to your modules
Fields represent the input schema that define how the data abstracted and displayed within the different UI views (index, forms and detail pages).


**Don't forgot to import your needed classes.**

## Listen field changes

To listen for field changes you can listen the root change with the following structure:

```javascript
// In your component
export default {
  mounted() {
    // NOTE: fieldName should be the name of the field you want to listen
    this.$root.$on('change.fieldName', (field) => {
       // do your magic here
    })
  }
}
```
> #### IMPORTANT
> The listener will give you a `field` object which is a representation of the field data that change.

**Base Field Structure**
|Field|Type|Description|
|---|---|---|
|name|string|The name of the field.
|is|string|The component that is used to be rendered.
|params|object|Custom parameters set on field definition.
|label|string|The translation label for the field.
|response|CrudResponse|The `CrudResponse` object used to handle the server response.
|disabled|boolean|Flag to know if the field should be disabled.
|hint|string|Visual help.
|value|any|The current value used by the field.
|items?|array\|undefined|Items used by fields with options (Selectors)
|placeholder?|string\|undefined|Placeholder used by text fields.

## Available methods

### `resourceWrapper(<String> path) : CrudModule`
When your response for detail page is wrapped with some common data you don't want to use it on your fields you can use the `resourceWrapper` method to indicate that all fields in detail and form mode will be taken from there.

```javascript
// Imagine your response is wrapped within "data" property.
{
 "data" : { name: "Jon Doe" }
}

// But you want to use  your field in this form.
new CrudFieldText('name')

// You need to set up your  module to wrap your data
new CrudModule('my_module').resourceWrapper('data')
```

### `dispatchBeforeCreate(vuexActionPath)`
Dispatch a a given vuex action before the module create a new resource.

### `dispatchBeforeUpdate(vuexActionPath)`
Dispatch a a given vuex action before the module update the resource.

### `action(name)`
Register a module action.