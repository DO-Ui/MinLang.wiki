While loops in Minlang are essentially if statements but they run until the condition is false

To declare a while loop you add a `^` before an if statement and it will run until the condition is false

```
^{condition}{code to run};
```

Example:
```
var=1;
^{var<101}{[var];var=var+1;}; (Prints 1, 2, 3 ... 100)
```