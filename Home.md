# intl-dates wiki
This wiki provides additional information for using the `intl-dates` package.

## Wiki Sections:
1. [What is returned by `intl-dates`](https://github.com/ZumDeWald/intl-dates/wiki/date-info)
2. [Available options](https://github.com/ZumDeWald/intl-dates/wiki/options)
3. [Examples && use cases](https://github.com/ZumDeWald/intl-dates/wiki/examples)


### Dependencies

_No outside libraries or code_ is needed by this package as it uses the power of the [JavaScript Intl object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat). <br />
This means no alerts that a dependency of a dependency has a security issue!

#### There are only 2 things to be aware of if using this package:

> 1.  The `useIntlDates` custom hook will only run in a React app v16.8.0 and up (React with support for hooks) and must be called in a functional component (not class-based) in accordance with the [React docs](https://reactjs.org/docs/hooks-intro.html).

> 2.  For either `intlDates` or `useIntlDates` to work the browser must support [**Intl.DateTimeFormat.formatToParts**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/formatToParts). Check [caniuse.com](https://caniuse.com/?search=Intl%3A%20DateTimeFormat%3A%20formatToParts) to make sure your target browsers are supported (_92.35% Global support at time of writing_)