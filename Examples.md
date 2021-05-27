The only difference in usage between `intlDates` and `useIntlDates` is the context in which they are brought into your project. <br />
The examples below offer a look into how to import/use this package in both environments for clarity.

### Jump to section
- [Common Use](#common-use)
- [Specify Date](#specify-date)
- [Specify Locale](#specify-locale)
- [Date Ranges](#date-ranges)
- [Start week on Monday](#start-week-on-monday)

## Common Use

Simply get date-related info and format it as you need. Consider the following if today was _Saturday, October 24, 2020_.<br />

##### Using `intlDates` function

```javascript
import { intlDates } from 'intl-dates'; // Bring the function into your code as a named export

// Retrieve and destructure the 'dates' object from the intlDates function
const dates = intlDates();

...

  <div>
  `Today is ${dates.weekdayLong} ${dates.monthShort} ${dates.dayOfMonth}, ${dates.year}`
  </div>

...

// Would result in "Today is Saturday, Oct 24, 2020"

```
<br />

##### Using `useIntlDates` custom hook

```javascript
import useIntlDates from 'intl-dates'; // Bring the hook into your component

const MyComponent = () => {

  // Retrieve and destructure the 'dates' object from the useIntlDates hook
  const dates = useIntlDates();

  return(
    <div>
    `Today is ${dates.weekdayLong} ${dates.monthShort} ${dates.dayOfMonth}, ${dates.year}`
    </div>
  )
}

// Would result in "Today is Saturday, Oct 24, 2020"

```

<br />

## Specify Date

Return date information based on a specific date. Consider if you wanted to get information based on _Monday, February 15, 1999_.<br />

##### Using `intlDates` function

```javascript
import { intlDates } from 'intl-dates'; // Bring the function into your code as a named export

// Retrieve and destructure the 'dates' object from the intlDates function
const dates = intlDates({
  date: "2/15/1999"  // Specify a date in options object
});

...

  <div>
  `Today is ${dates.weekdayLong} ${dates.monthShort} ${dates.dayOfMonth}, ${dates.year}`
  </div>

...

// Would result in "Today is Monday, Feb 15, 1999"

```
<br />

##### Using `useIntlDates` custom hook

```javascript
import useIntlDates from 'intl-dates'; // Bring the hook into your component

const MyComponent = () => {

  // Retrieve and destructure the 'dates' object from the useIntlDates hook
  const dates = useIntlDates({
    date: "2/15/1999"  // Specify a date in options object
    });

  return(
    <div>
    `Today is ${dates.weekdayLong} ${dates.monthShort} ${dates.dayOfMonth}, ${dates.year}`
    </div>
  )
}

// Would return "Today is Monday, Feb 15, 1999"

```

<br />

## Specify Locale

Passing a locale through the options object will return the data in a specific language. Consider the following if you wanted to be sure the day of the week and month returned in Danish.

> Note: the default locale is set to 'default', which allows the browser to choose which locale is used.

##### Using `intlDates` function

```javascript
import { intlDates } from 'intl-dates'; // Bring the function into your code as a named export

// Retrieve and destructure the 'dates' object from the intlDates function
const dates = intlDates({
  locale: "da-DK"  // Set the locale to return in Danish
});

...

  <div>
  `I dag er ${dates.weekdayLong} den ${dates.dayOfMonth}. ${dates.monthShort} ${dates.year}`
  </div>

...

// Would result in "I dag er lørdag den 24. okt 2020"

```
<br />

##### Using `useIntlDates` custom hook

```javascript
import useIntlDates from 'intl-dates'; // Bring the hook into your component

const MyComponent = () => {

  // Retrieve and destructure the 'dates' object from the useIntlDates hook
  const dates = useIntlDates({
    locale: "da-DK"  // Set the locale to return in Danish
  });

  return(
    <div>
    `I dag er ${dates.weekdayLong} den ${dates.dayOfMonth}. ${dates.monthShort} ${dates.year}`
    </div>
  )
}

// Would return "I dag er lørdag den 24. okt 2020"

```

<br />

## Date Ranges

Say you need the dates for the first and last day of a week to request a range of data from an API for that week.
This would be either Sunday and Saturday of the given week **--or--** Monday and Sunday if `weekStartsOn` option is set to Monday. <br /> <br />
The following would make the request with the date for the first day of the week coming from `dates.weekStartDate` and the last day of the week from `dates.weekEndDate` in the format 'YYYY-MM-DD': <br />

> Note: These dates are based on the _current_ week by default, but using the `date` option will change `weekStartDate` and `weekEndDate` to be based on the first and last day of _the week in which the specified date falls_.

##### Using `intlDates` function

```javascript
import { intlDates } from 'intl-dates'; // Bring the function into your code as a named export

// Retrieve and destructure the 'dates' object from the intlDates function
const dates = intlDates();

fetch(`[urlToYourAPI]/getByDateRange?startDate=${dates.weekStartDate}&endDate=${dates.weekEndDate}`)


  // Use the returned data

```
<br />

##### Using `useIntlDates` custom hook

```javascript
    import React, { useEffect } from 'react';
    import useIntlDates from 'intl-dates'; // Bring the hook into your component

    const MyComponent = () => {

      // Retrieve and destructure the 'dates' object from the useIntlDates hook
      const dates = useIntlDates();

      useEffect(() => {
        fetch(`[urlToYourAPI]/getByDateRange?startDate=${dates.weekStartDate}&endDate=${dates.weekEndDate}`)
      }, [dates])

      return(

      // Use the returned data

      )

    }
```

<br />

## Start week on Monday
Perhaps you live in or are serving a place where a week is considered to start on Monday. The `weekStartsOn` option allows for this. Consider the following if today was _Saturday October 24, 2020_.

> Note: This option currently only affects the weekStartDate and weekEndDate information.

##### Using `intlDates` function

```javascript
import { intlDates } from 'intl-dates'; // Bring the function into your code as a named export

// Retrieve and destructure the 'dates' object from the intlDates function
const dates = intlDates({
  weekStartsOn: "Monday"  // Specify "Monday" or "MON"
});

console.log(`The start of this week is ${dates.weekStartDate}`);
console.log(`The end of this week is ${dates.weekEndDate}`);


  // The start of this week is 2020-10-19  /* (Monday) */
  // The end of this week is 2020-10-25  /* (Sunday) */

```
<br />

##### Using `useIntlDates` custom hook

```javascript
import useIntlDates from 'intl-dates'; // Bring the hook into your component

const MyComponent = () => {

  // Retrieve and destructure the 'dates' object from the useIntlDates hook
  const dates = useIntlDates({
    weekStartsOn: "Monday"  // Specify "Monday" or "MON"
  });

  return(
    <div>
     <p>
       The start of this week is {dates.weekStartDate}
     </p>
     <p>
       The end of this week is {dates.weekEndDate}
     </p>
    </div>
  )
}
  // The start of this week is 2020-10-19  /* (Monday) */
  // The end of this week is 2020-10-25  /* (Sunday) */

```