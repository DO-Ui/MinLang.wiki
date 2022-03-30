## About some of the features and limitations
- Minlang supports only integers, booleans and strings
- Math can only be done with integers
- Variables should be a-z with underscores '_' allowed (Technically you can use anything but I haven't tested it)
- Nested while and if statements work partially although an if statement in a while loop skips all the code after the if (bug)
- The language should be turing complete
## Syntax overview
- Spaces should not be used anywhere except for inside quotes `""`
- Newlines signify the end of a line
- Semicolons signify the end of every command and must be used between commands

Example:
```
# Hello world printed with print command
["Hello World"]; (Prints Hello World)

# Hello world inside an if statement
{true==true}{["Hello World"]; (Notice the semi colon here to signify the end of a command)};
```

## Some side notes
- Variables that are declared are usable and modifiable in any scope
- Basically all variables are declared as global

Example:
```
{true==true}{var2=100;}; (Declared in an if statement)
[var2]; (Still prints 100)
```