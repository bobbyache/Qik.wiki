## Constants

The new line constant is `NEWLINE`.

# Functions

## Abreviate
#### Description**
Abbreviates text so that the following "Hello World".. "hello world".. "HelloWorld".. and "hello_world" turns into `hw`.
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => abbreviate(arg1, arg2, arg3)
```

## Base64 Decoding
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => base64Decode(arg1, arg2, arg3)
```

## Base64 Encoding
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => base64Encode(arg1, arg2, arg3)
```

## Camel Casing
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => camelCase(arg1, arg2, arg3)
```

## Current Date
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => currentDate(arg1, arg2, arg3)
```

## Double Quoting
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => doubleQuote(arg1, arg2, arg3)
```

## Guid (Generate)
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => guid(arg1, arg2, arg3)
```

## HTML Decoding
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => htmlDecode(arg1, arg2, arg3)
```

## HTML Encoding
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => htmlEncode(arg1, arg2, arg3)
```

## Indenting Lines
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => indentLine(arg1, arg2, arg3)
```

## Inline Decision
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => iif(arg1, arg2, arg3)
```

## Lower Casing
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => lowerCase(arg1, arg2, arg3)
```

## Padding Left
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => padLeft(arg1, arg2, arg3)
```

## Padding Right
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => padRight(arg1, arg2, arg3)
```

## Proper Casing
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => properCase(arg1, arg2, arg3)
```

## Removing Punctuation
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => removePunctuation(arg1, arg2, arg3)
```

## Removing Spaces
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => removeSpaces(arg1, arg2, arg3)
```

## Replacing
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => replace(arg1, arg2, arg3)
```

## Upper Casing
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => upperCase(arg1, arg2, arg3)
```

## URL Decoding
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => urlDecode(arg1, arg2, arg3)
```

## URL Encoding
#### Description**
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => urlEncode(arg1, arg2, arg3)
```



# Flow of Control

## The If Statement
```
@val_1 => "1";

@result =>
	if @val_1 == "1" then
		lowerCase("GREEN")
									
	else
		lowerCase("BLACK")
;
```
```
@val_1 => "2";

@result =>
	if @val_1 == "1" then
		lowerCase("GREEN")
		
	else if @val_1 == "2" then
		lowerCase("ORANGE")
		
	else if @val_1 == "2" then
		lowerCase("ORANGE")
		
	else
		lowerCase("BLACK")
;
```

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
        case "green" then "green"
        case "BLUE" then lowerCase(@val_2) == "gravy" ? upperCase("happy") : upperCase("sad")
        else "RED"
;
```
Here is an example showing how it can be used with string concatenation.
```

@result =>
	switch upperCase(@val_1)
		case "GREEN" then lowerCase("Green") + " grass"
		case "BLUE" then lowerCase("Blue") + " grass"
		else lowerCase("Yellow") + " grass"
;
```