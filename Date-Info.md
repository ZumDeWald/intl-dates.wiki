# What is returned by `intl-dates`

Both the `intlDates` function and `useIntlDates` hook return an object named _dates_ with various date-related information allowing you to simply grab it and arrange it as you need. <br />

The _dates_ object returned contains the following data:

| Variable       | Type   | Format                          | Example      |
|----------------|--------|---------------------------------|--------------|
| dateDMY        | string | DD-MM-YYYY                      | "21-01-2021" |
| dateMDY        | string | MM-DD-YYYY                      | "01-21-2021" |
| dateYMD        | string | YYYY-MM-DD                      | "2021-01-21" |
| dayOfMonth     | string | day numeric                     | "21"         |
| monthLong      | string | month full name                 | "January"    |
| monthShort     | string | month short name                | "Jan"        |
| monthNumeric   | string | month numeric                   | "01"         |
| weekStartDate* | string | first day of week as YYYY-MM-DD | "2021-01-17" |
| weekEndDate*   | string | last day of week as YYYY-MM-DD  | "2021-01-23" |
| weekdayLong    | string | month full name                 | "Thursday"   |
| weekdayShort   | string | month short name                | "Thu"        |
| year           | string | year numeric                    | "2021"       |

> * weekStartDate defaults to the Sunday starting the selected week (change with 'weekStartsOn' option).
> * weekEndDate defaults to the Saturday ending the selected week (change with 'weekStartsOn' option).

## More info
- [Options](https://github.com/ZumDeWald/intl-dates/wiki/options)
- [Examples](https://github.com/ZumDeWald/intl-dates/wiki/examples)