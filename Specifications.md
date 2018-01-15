### Execution model

The order of execution within a KSS Program should be followed as such:
**Statements/Declarations** are not sequentially executed in a program. This is purposeful to maintain a certain workflow which facilitates organization.

This is the execution order for any given portion of the program:
``` XML
1st. Imports
2nd. Variable Declarations
3rd. Template Declarations
4th. Styling Declarations
5th. Event Declarations
6th. Function Calls
7th. Method Calls
8th. Connections
9th. Disconnections
```
### Naming Conventions
**Variable, Template, and Function** names should be `lower-case and have under-scores separate the words`

Ex.
```css
var bool_variable: true

fun hello_function{}

template hello_temp{}

```

**Styling attributes (such as color, visibility, or an UI property being modified)** Should be all lower-case with `dashes [-]` separating words.

Ex.

```css
element{
   image-color: rgb(0,0,0),
   size-x: 100% + 2px
}
```

**Event** names should reflect the spelling of your event within your native code, while maintaining a 'On' in front of the name.
If you have, for example, an event inside a UI called 'Clicked', the event name should be 'OnClicked'

Ex.
```css
window > ui : OnClick{
   do_somthing()
}
```

