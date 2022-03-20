Lists support integers, strings and booleans

Lists are 0 based

They are declared in a very similar way that variables are with the array name followed by the comma-separated contents in brackets `()`
```
# All valid list declarations
list=(1,2,3,4,5);
list=("word","word2","word3");
list=(true,false,true,true);
```

To access an element of a list the you specify the array followed by the index in brackets `()`
```
list=(1,2,3,4,5);
[list(0)]; # Outputs 1
<list(0)>; # Will replace the first index with user input
{list(0)==1}{["First index of the list is 1"];}; # Array in if statement
```

To change the value of a specific index in an array you specify the index and the new value
```
list=(1,2,3,4,5);
[list(0)]; # Outputs 1
list(0)=2;
[list(0)]; # Outputs 2
```

To append values to the end of the array you put the array name followed by a `+` and the additional values to add
```
list=(1,2,3,4,5);
list+(6);
[list(5)]; # Outputs 6
```

To remove a value from the list you put the array name followed by a `-` and the index to remove
```
list=(1,2,3,4,5);
[list(1)]; # Outputs 2
list-(0);
[list(1)]; # Outputs 3
```