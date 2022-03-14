## About some of the features
- Minlang supports only integers, booleans and strings
- Math can only be done with integers
- Variables should be a-z with underscores '_' allowed (Technically you can use anything but I haven't tested it)
- Lines must end with a semicolon ';' and code inside an if or while statement must also end with a semicolon ';'
- Nested while and if statements are supported (Somehow)
- The language should be turing complete
## Some side notes
- Variables that are declared are usable and modifiable in any scope
- Basically all variables are declared as global

Example:
```
{true==true}{var2=100;}; (Declared in an if statement)
[var2]; (Still prints 100)
```