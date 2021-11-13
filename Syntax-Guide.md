## Constants

The new line constant is `NEWLINE`.

# Functions

### Abreviate
#### Description
Abbreviates text so that the following `Hello World`, `hello world`, `HelloWorld`, and `hello_world`, turns into `hw`.
#### Arguments:
- *Arg1* - **Required**. desc
#### Usage
```
@output => abbreviate(expression)
```

### Base64 Decoding
#### Description
Decode to the original text from Base64 format.
#### Arguments:
- *Arg1* - **Required**. The string or expression to decode.
#### Usage
```
@output => base64Decode(expression)
```

### Base64 Encoding
#### Description
Encodes a text string to a Base64 format.
#### Arguments:
- *Arg1* - **Required**. The string or expression to encode.
#### Usage
```
@output => base64Encode(expression)
```

### Camel Casing
#### Description
Write compound words or phrases with no spaces and an initial lowercase letter, with each remaining word element beginning with an uppercase letter:
#### Arguments:
- *Arg1* - **Required**. The compound words (or phrase).
#### Usage
```
@output => camelCase(expression)
```

### Current Date
#### Description
Display today's date.
#### Arguments:
- *Arg1* - Optional. The required format of the date string. The default is`dd/MM/yyyy`. The format is based on the [.NET string format rules](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) for `DateTime`.

#### Usage
```
@output => currentDate([date_expression])
```

### Double Quoting
#### Description
Surround the text expression argument with double quotes.
#### Arguments:
- *Arg1* - **Required**. The text expression to double quote.
#### Usage
```
@output => doubleQuote(expression, [expression2], [expression3])
```

### GUID (Generate)
#### Description
Generates a random GUID.
#### Arguments:
- *Arg1* - Optional. Use `u` or `U` for upper case or `l` or `L` for lower case. If no argument is specified, a lower case GUID is generated.
#### Usage
```
@output => guid([expression])
```

### HTML Decoding
#### Description
Decodes from HTML encoded text back to normal text.
HTML encoding makes sure that text is displayed correctly in the browser and not interpreted by the browser as HTML. For example, if a text string contains a less than sign 9(<) or greater than sign (>), the browser would interpret these characters as the opening or closing bracket of an HTML tag.
#### Arguments:
- *Arg1* - **Required**. The HTML text to decode.
#### Usage
```
@output => htmlDecode(expression)
```

### HTML Encoding
#### Description
HTML encoding makes sure that text is displayed correctly in the browser and not interpreted by the browser as HTML. For example, if a text string contains a less than sign 9(<) or greater than sign (>), the browser would interpret these characters as the opening or closing bracket of an HTML tag.
#### Arguments:
- *Arg1* - **Required**. The HTML text to encode.
#### Usage
```
@output => htmlEncode(expression)
```

### Indenting Lines
#### Description
Indents text by a specified number of spaces or tabs (defaulting to tabs).
#### Arguments:
- *Arg1* - **Required**. The expression to be indented.
- *Arg2* - **Required**. The number of indentations.
- *Arg3* - Optional. The type of indentation specified by either "TAB" or "SPACE" constant text. Defaults to "SPACE".
#### Usage
```
@output => indentLine(expression, noOfIndentations, [type])
```

### Inline Decision
#### Description
Return either `expression2` or `expression3` based on whether `expression` is true or not. Supported operators include `!=` and `==`.
#### Arguments:
- *Arg1* - **Required**. The expression to compare for equality.
- *Arg2* - **Required**. The true output.
- *Arg3* - **Required**. The false output.
#### Usage
```
@output => iif(expression, [expression2], [expression3])
```

## Lower Casing
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => lowerCase(expression, [expression2], [expression3])
```

## Padding Left
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => padLeft(expression, [expression2], [expression3])
```

## Padding Right
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => padRight(expression, [expression2], [expression3])
```

## Proper Casing
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => properCase(expression, [expression2], [expression3])
```

## Removing Punctuation
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => removePunctuation(expression, [expression2], [expression3])
```

## Removing Spaces
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => removeSpaces(expression, [expression2], [expression3])
```

## Replacing
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => replace(expression, [expression2], [expression3])
```

## Upper Casing
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => upperCase(expression, [expression2], [expression3])
```

## URL Decoding
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => urlDecode(expression, [expression2], [expression3])
```

## URL Encoding
#### Description
desc
#### Arguments:
- *Arg1* - **Required**. desc
- *Arg2* - Optional. desc
### Usage
```
@output => urlEncode(expression, [expression2], [expression3])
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