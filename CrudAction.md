Actions allow you to trigger events on each module. This triggers could be in two categories `standalone` or not.

**Standalone**

This are events that do not depend on any resource, like `create` actions that not requiere a resource in the context loaded.

**Inline**

Show the trigger inline on each row of resource and on detail top if needed.

**Not inline**

Show the trigger within a dropdown of actions.

### Default actions

##### `CrudActionCreate()`
Show the create action button.

##### `CrudActionDetail()`
Show the detail button on each row of index.

##### `CrudActionUpdate()`
Show the update button for each row and detail page.

##### `CrudActionIndex()`
Show the button to show the go to index on detail page.

#### Default actions
```javascript

new CrudModule('customModule')
    // This st the Create, Update, Index and Detail actions
    .withDefaultActions()
```

#### Confirmation
You can create actions with confirmations as follow:
```javascript
new CrudAction('actionName')
    // Enable confirmation before run this action
    .withConfirmation()
    // Set the confirmation title
    .confirmationTextTitle('translation_key')
    // Set the confirmation body message
    .confirmationTextBody('translation_key')
    // Set the confirmation text cancel button
    .confirmationTextCancel('translation_key')
    // Set the confirmation text submit 
    .confirmationTextSubmit('translation_key')
    // Style the action modal as destructive (red) style
    .confirmationStyleDestructive()
```