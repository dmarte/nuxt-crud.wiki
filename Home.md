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

## Available methods

### `dispatchBeforeCreate(vuexActionPath)`
Dispatch a a given vuex action before the module create a new resource.

### `dispatchBeforeUpdate(vuexActionPath)`
Dispatch a a given vuex action before the module update the resource.

### `action(name)`
Register a module action.