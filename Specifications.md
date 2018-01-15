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