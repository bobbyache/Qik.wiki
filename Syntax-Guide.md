## The Switch Statement

`@testVal` is compared to the case list and if a match the appropriate value is returned. In this case it is the upper case value of the test value.
```
@testVal => "Green";

@result => 
    switch @testVal
        case "Yellow" then "YELLOW"
        case "Green" then "GREEN"
        else "RED"
;
```
In this example a function is performed on `@val_1` and the function result is compared to the case list. If a match is found a ternery check is made from another value (`val_2`). The result in this case is "HAPPY". 
```
@val_1 => "Blue";
@val_2 => "GRAVY";

@result =>
    switch upperCase(@val_1)
        case "green" : "green"
        case "BLUE" : lowerCase(@val_2) == "gravy" ? upperCase("happy") : upperCase("sad")
        else "RED"
;
```
Here is an example showing how it can be used with string concatenation.
```

@result =>
	switch upperCase(@val_1)
		case "GREEN" : lowerCase("Green") + " grass"
		case "BLUE" : lowerCase("Blue") + " grass"
		else lowerCase("Yellow") + " grass"
;
```