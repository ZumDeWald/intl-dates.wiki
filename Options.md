Both `intlDates` and `useIntlDates` will accept an object of these options:

1. **locale** [_optional_]

   - default: "default" &nbsp; [_defaults to the locale identified by the browser_]<br />
   - This option allows you to get date information back in a specific language. <br />
   - Any valid locale acceptable to [Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl#locales_argument) will work.<br />
   - **[Detailed Example](https://github.com/ZumDeWald/intl-dates/wiki/examples#specify-locale)**
   - **Quick Example:**
```javascript
intlDates({ locale: "da-DK" })
 // or
useIntlDates({ locale: "da-DK" })
```

<br />

2. **date** [_optional_]

   - default: today's date <br />
   - This option allows you to get back date information based on a specific date. <br />
   - Any value accepted by the JavaScript [Date()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date#Parameters) constructor will work. <br />
   - **[Detailed Example](https://github.com/ZumDeWald/intl-dates/wiki/examples#specify-date)**
   - **Example:**
```javascript
intlDates({ date: "10/24/2020" })
// or
useIntlDates({ date: "10/24/2020" })
```

<br />

3. **weekStartsOn** [_optional_]

   - default: Sunday <br />
   - This option allows you to set the start of the week to Monday. <br />
   - Pass in the string "Monday" or "MON" . <br />
   - **[Detailed Example](https://github.com/ZumDeWald/intl-dates/wiki/examples#start-week-on-monday)**
   - **Example:**
```javascript
intlDates({ weekStartsOn: "Monday" })
// or
useIntlDates({ weekStartsOn: "Monday" })
```

<br />

### Multiple Options
   - You can pass no options or combine one to all of them in one object <br />
   - Example: 
```javascript
intlDates({
  locale: "es",
  date: "10/24/2020",
  weekStartsOn: "Monday",
})
// or
useIntlDates({
  locale: "da-DK",
  date: "1/12/1982",
  weekStartsOn: "Monday",
})
```

## More info:
- [Examples](https://github.com/ZumDeWald/intl-dates/wiki/examples)
- [What information is returned](https://github.com/ZumDeWald/intl-dates/wiki/date-info)