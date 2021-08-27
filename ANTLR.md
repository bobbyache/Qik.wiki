
# Important Resources

- [ANTLR4 Official Github Page](https://github.com/antlr/antlr4). 
ANTLR (ANother Tool for Language Recognition) is a powerful parser generator for reading, processing, executing, or translating structured text or binary files.

- [Antlr4.Runtime.Standard](https://www.nuget.org/packages/Antlr4.Runtime.Standard/) Nuet package

- [AntlrWorks2 Github Repository](https://github.com/tunnelvisionlabs/antlrworks2). This is an excellent visual tool to help you create an ANTLR source file. However, you'll have to compile the program yourself. You can currently find a copy of the old executable that seems to work over here `F:\Setups\Code Environments\DOT NET\ANTLR` ... Careful, it seems the first time you run it it creates registry settings or something and doesn't find modules if you move it again. Make sure you know where you want to put the exe and the other folder contents before running it for the first time.

- [Antlr (Official)](https://www.antlr.org/index.html)

### Possible .NET CORE Resources

## Install ANTLR Language Support for Visual Studio
[Source](https://github.com/tunnelvisionlabs/antlr4cs)

### Text Highlighing for G4 Grammars

- Open Visual Studio
- Select Tools → Extensions and Updates...
- In the left pane, select Online
- In the top right, type ANTLR to search for extensions
- If your version of Visual Studio is supported, the results pane will show the extension ANTLR 
	Language Support by Sam Harwell. You can click the result and then select Download to install the extension.
- Restart Visual Studio after installing the extension


## Compiling ANTLR

If you've added the "Language Suppport for Visual Studio" you'll be able to add a grammar from
the ANTLR section when you "Add New Item" to your project. At this point you should actually just
be able to build the project.

Note: If you get an error "ANTLR cannot generate ‘org.antlr.v4.codegen.CSharp_v4_5_1Target’ code as 
of version 4.1", it's because your .NET runtime is set higher than 4.5. Change this and the project
will build.

If you haven't added Language Support you'll have to follow the instructions located here:
https://github.com/tunnelvisionlabs/antlr4cs
"Add an existing grammar to the project"

Files generated in obj/Debug
-----------------------------
That is ok, they are exposed in the final dll, see:

The files are generated in the obj/Debug or obj/Release folder, depending on your active build 
configuration. They will not appear in the Solution Explorer, but the MSBuild configuration instructs 
Visual Studio to generate and locate the files for IntelliSense purposes from the moment they are 
saved.

Note: some build platform configurations and/or modifications to the project file can result in the
generated files being placed in a different intermediate output folder. The folders mentioned above 
are simply the most frequently used folders.
		(Sam Harwell - http://stackoverflow.com/questions/23776134/unable-to-generate-antlr-4-listener-through-visual-studio-2012)


# Common Lexer Rules

```
/* **********************************************************************************************
Expr.g4

Sample input:

	193
	a = 5
	b = 6
	a+b*2
	(1+2)*3
	
	Location: 33
	grun Expr prog -gui Expr.txt
********************************************************************************************** */

grammar Expr;

/** The start rule; begin parsing here. */
prog:   stat+ ; 

stat:   expr NEWLINE                
    |   ID '=' expr NEWLINE        
    |   NEWLINE                   
    ;

expr:   expr ('*'|'/') expr   
    |   expr ('+'|'-') expr   
    |   INT                    
    |   ID                    
    |   '(' expr ')'         
    ;

ID  :   [a-zA-Z]+ ;      // match identifiers <label id="code.tour.expr.3"/>
INT :   [0-9]+ ;         // match integers
NEWLINE:'\r'? '\n' ;     // return newlines to parser (is end-statement signal)
WS  :   [ \t]+ -> skip ; // toss out whitespace


/* **********************************************************************************************
CommonLexerRules.g4
Contains the lexer rules in one file, which is imported into the one below
********************************************************************************************** */

lexer grammar CommonLexerRules; // note "lexer grammar"

ID  :   [a-zA-Z]+ ;      // match identifiers
INT :   [0-9]+ ;         // match integers
NEWLINE:'\r'? '\n' ;     // return newlines to parser (end-statement signal)
WS  :   [ \t]+ -> skip ; // toss out whitespace

/* **********************************************************************************************
LibExpr.g4
Note how this file imports the previous file.

The biggest difference between the listener and visitor mechanisms is that
listener methods are called by the ANTLR-provided walker object, whereas
visitor methods must walk their children with explicit visit calls. Forgetting
to invoke visit() on a node’s children means those subtrees don’t get visited.

********************************************************************************************** */
grammar LibExpr;         // Rename to distinguish from original
import CommonLexerRules; // includes all rules from CommonLexerRules.g4
/** The start rule; begin parsing here. */
prog:   stat+ ; 

stat:   expr NEWLINE                
    |   ID '=' expr NEWLINE        
    |   NEWLINE                   
    ;

expr:   expr ('*'|'/') expr   
    |   expr ('+'|'-') expr  
    |   INT                    
    |   ID                    
    |   '(' expr ')'    
    ;
    


/* **********************************************************************************************
To use the Visitor pattern correctly, we'll need to add labels. Otherwise ANTLR only generates
one Visitor method per rule.
********************************************************************************************** */
grammar LabeledExpr; // rename to distinguish from Expr.g4

prog:   stat+ ;

stat:   expr NEWLINE                # printExpr
    |   ID '=' expr NEWLINE         # assign
    |   NEWLINE                     # blank
    ;

expr:   expr op=('*'|'/') expr      # MulDiv
    |   expr op=('+'|'-') expr      # AddSub
    |   INT                         # int
    |   ID                          # id
    |   '(' expr ')'                # parens
    ;

/* define some token names for the operator literals so that later we can reference token
names as Java constants in the visitor. */

MUL :   '*' ; // assigns token name to '*' used above in grammar
DIV :   '/' ;
ADD :   '+' ;
SUB :   '-' ;
ID  :   [a-zA-Z]+ ;      // match identifiers
INT :   [0-9]+ ;         // match integers
NEWLINE:'\r'? '\n' ;     // return newlines to parser (is end-statement signal)
WS  :   [ \t]+ -> skip ; // toss out whitespace

```