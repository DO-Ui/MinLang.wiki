Minlang can print variables, strings, integers and booleans. To print something, you need to surround the thing you are printing with `[]` and an ending `;`

The syntax looks like this:
```
string_var="string to be printed";
integer_var=100;
boolean_var=true;
[string_var]; (Prints "string to be printed" followed by a newline)
[integer_var]; (Prints 100 followed by a newline)
[boolean_var]; (Prints 1 followed by a newline)
```

You can also print a string value by putting it directly in the square brackets
```
["string to print"];
```

You cannot print literal integers or booleans
```
[100]; (You cannot do this)
[true]; (Or this)
```

To print a line without a newline, add a `$` to the end of the var, string, int, etc.
```
["string to print"$]; (Prints without newline)
int_var=100;
[int_var$]; (Prints without newline)
```