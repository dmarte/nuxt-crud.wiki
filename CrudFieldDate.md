This field is used to display dates and input type dates.

> ### Customize the format
> You can customize the format used to display the date and the format the date should be stored using two methods:
> `displayFormat()` and `storeFormat()`
> To know more about formats you can use the list of formats available for MomenJS:
> [https://momentjs.com/docs/#/displaying/format/](https://momentjs.com/docs/#/displaying/format/)
```javascript

new CrudFieldDate('fieldName')
    // Set the format the date must be displayed
    .displayFormat('YYY-MM-DD')
    // Set the format the date must be stored (send to the server)
    .storeFormat('YYYY-MM-DD')
    // Set the min date with specific date
    .min('2021-09-01')
    // Shortcuts for min date
    .useTodayAsMinDate ()
    .useTomorrowAsMinDate()
    .useNextYearAsMinDate()
    .useNextMonthAsMinDate()
    // Shortcuts for max date
    .useTodayAsMaxDate() 
    .useTomorrowAsMaxDate()    
    .useNextYearAsMaxDate()
    .useNextMonthAsMaxDate()

```