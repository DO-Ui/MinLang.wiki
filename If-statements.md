If statements are very similar to while loops in terms of syntax.

The syntax looks like this:
```
{condition to check for}{code to run if condition is true};
```

The code that you run in the if statement needs to be separated by semicolons `;`

If statements can be used to compare integers to integers, strings to strings and booleans to booleans. You cannot compare two different data types.

Integer Comparison:
```
When comparing integers, you are allowed to use greater than '>' or less than '<' symbols
var=100;
{var>50}{["var is larger than 50"];};
{var<200}{["var is smaller than 200"];};
{var==100}{["var is 100"];};
```

String Comparison:
```
var="string";
{var=="string"}{[var];}; (Prints "string")
```

Boolean Comparison:
```
var=true;
{var==true}{[var];}; (Prints 1)
```

You can also compare two string or boolean vars directly with `==` and you can compare two integer vars with `==`, `>`, `<` and with the newest release `!=` 🥳
```
var1=100;
var2=200;
{var1<var2}{["var2 is larger than var1"];};
{var!=var2}{["var1 is not equal to var2"];};
```