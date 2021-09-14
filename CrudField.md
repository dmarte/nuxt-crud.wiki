This package use what we call "fields" to render each type of data you want your module manage. In this section you will find the **common features for fields*, special abilities for each fields are described on their corresponding pages.


### Dynamic paramters
```javascript
// With the instance of our field
new CrudFieldHidden('fieldName') // <- This could by any type of field
    // Get the value of the field from the vuex state
    .valueFromVuexState('your_vuex_state_path')
    // Get the value of the field a vuex getter
    .valueFromVuexGetter('your_vuex_state_path')

```

### Visibility
```javascript
new CrudFieldText('fieldName') // <- This could be any type of field
  .hideOnIndex()
  .hideWhenCreating()
  .hideWhenUpdating()
  .hideOnDetail()
  .hideOnForms()
  .onlyOnForms()
  .onlyWhenCreating()
  .onlyWhenUpdating()
  .onlyOnDetail()
  // This give you the ability to show the field 
  // only when a given "fieldName" have the desired "value"
  .visibleWhen(fieldName, fieldValue)
  .filterable()
  .onlyOnFilter()


```
