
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


## Run from Command-line

To run ANTLR from the command line in Windows, you need to use the full path on the command line like this:

- D:\Temporary\ANTLR>java -jar "C:\Users\bbdnet0505c\ANTLR\antlr-4.5.3-complete.jar"


Setting up ANTLR to run conveniently from the Command-line.
Source: https://levlaz.org/setting-up-antlr4-on-windows/
		See information about "CLASSPATH" at 
			http://docs.oracle.com/javase/tutorial/essential/environment/paths.html

## Add ANTLR to the CLASSPATH

CLASSPATH is an environmental variable. In order to set an environmental variable in Windows you will need to do the following.

1. Open Up File Explorer
2. Right Click on This PC
3. Select Properties
4. On the left hand side of the new window select Advanced system settings
5. On the bottom of this screen select Environment Variables…
6. This is a new computer with no CLASSPATH variable so I had to add a new one. If you have used other Java Libraries it is 
	possible that you may already have CLASSPATH defined. If you see CLASSPATH under System Variables append it with 
	C:\Javalib\antlr-4.5-complete.jar; 
	( in your case C:\ANTLR\antlr-4.5.3-complete.jar; )
	better to use this:
		.;C:\ANTLR\antlr-4.4-complete.jar
	otherwise you'll get a 
		"Can't load Hello as lexer or parser." error when you try and run grun see:
			http://stackoverflow.com/questions/23315302/antlr4-cant-load-hello-as-lexer-or-parser
	
	If you do not have a CLASSPATH variable defined, select **New…* and then enter CLASSPATH for the Variable Name, and 
	C:\Javalib\antlr-4.5-complete.jar for the Variable value.

## Create batch commands for ANTLR Tool and TestRig

In order to make ANTLR easier to run from the command line we will need to add two simple batch files somewhere in the 
PATH. I decided to put these in 

	C:\Javalib ( You put these in C:\ANTLR\ )
	
in order to keep them organized and together. C:\Javalib is not in the PATH by default so we must append the existing 
PATH variable just like we did in the previous step.

1. Open Up File Explorer
2. Right Click on This PC
3. Select Properties
4. On the left hand side of the new window select Advanced system settings
5. On the bottom of this screen select Environment Variables…
6. Find the PATH variable
7. Append ;C:\ANTLR\; to the existing PATH variable

Now we need to create the batch files.

1. Create a new file in C:\ANTLR called antlr4.bat
2. In this file enter java org.antlr.v4.Tool %*
3. Save this file
4. Create a new file in C:\ANTLR called grun.bat
5. In this file enter java org.antlr.v4.gui.TestRig %*
6. Save this file
7. This will now allow us to enter antrl4 and grun into a command prompt and launch ANTLR or the Testing Suite respectively.

## If you run "antlr4" you should see this:
ANTLR Parser Generator  Version 4.5.3
 -o ___              specify output directory where all output is generated
 -lib ___            specify location of grammars, tokens files
 -atn                generate rule augmented transition network diagrams
 -encoding ___       specify grammar file encoding; e.g., euc-jp
 -message-format ___ specify output style for messages in antlr, gnu, vs2005
 -long-messages      show exception details when available for errors and warni
gs
 -listener           generate parse tree listener (default)
 -no-listener        don't generate parse tree listener
 -visitor            generate parse tree visitor
 -no-visitor         don't generate parse tree visitor (default)
 -package ___        specify a package/namespace for the generated code
 -depend             generate file dependencies
 -D<option>=value    set/override a grammar-level option
 -Werror             treat warnings as errors
 -XdbgST             launch StringTemplate visualizer on generated code
 -XdbgSTWait         wait for STViz to close before continuing
 -Xforce-atn         use the ATN simulator for all predictions
 -Xlog               dump lots of logging info to antlr-timestamp.log


 To have ANTLR generate C#:
--------------------------
	antlr4 -Dlanguage=CSharp "D:\Temporary\ANTLR\Hello.g4"
	antlr4 -Dlanguage=CSharp "D:\Temporary\ANTLR\Hello.g4" -visitor
	
options:
--------
	-visitor (build the visitor classes)
	-no-listener (don't build listener classes)
	
Here is the Hello.g4 Test Grammar
---------------------------------
grammar Hello;

r	:	'hello' ID ;			// match keyword "hello" followed by identifier
ID	:	[a-z]+ ;				// match lower-case identifiers
WS	:	[ \t\r\n]+ -> skip ;	// skip spaces, tabs, newlines, \r (Windows)

--------------------------------------------------------------------------------------------------------------
If your run "grun" you should see this:
(you could call "grun" something like this "antlrtest"
--------------------------------------------------------------------------------------------------------------
	java org.antlr.v4.gui.TestRig GrammarName startRuleName
	  [-tokens] [-tree] [-gui] [-ps file.ps] [-encoding encodingname]
	  [-trace] [-diagnostics] [-SLL]
	  [input-filename(s)]
	Use startRuleName='tokens' if GrammarName is a lexer grammar.
	Omitting input-filename makes rig read from stdin.


--------------------------------------------------------------------------------------------------------------
Using grun or antlrtest (whichever way you've named it)
--------------------------------------------------------------------------------------------------------------
To get grun to actually work: http://stackoverflow.com/questions/16137713/how-to-run-a-java-program-from-the-command-line
javac -g .*java
"C:\Program Files\Java\jdk1.8.0_51\bin\javac" -g *.java

(Hello = your grammar file name)
grun Hello r -tokens 			# start the TestRig on grammar Hello at rule r

now type the following:
	hello parrt 					# input for the recognizer that you type

Ctrl+Z on Windows will give you the EOF character to terminate reading from standard input. TestRig prints out a list
of tokens


Switches
---------------------------------------------------------------------
-tokens 					prints out the token stream.
-tree 						prints out the parse tree in LISP form.
-gui 						displays the parse tree visually in a dialog box.
-ps file.ps 				generates a visual representation of the parse tree in PostScript and
							stores it in file.ps. The parse tree figures in this chapter were generated
							with -ps.
-encoding encodingname 		specifies the test rig input file encoding if the current
							locale would not read the input properly.

-trace 						prints the rule name and current token upon rule entry and exit.
-diagnostics 				turns on diagnostic messages during parsing. This generates messages
							only for unusual situations such as ambiguous input phrases.
-SLL 						uses a faster but slightly weaker parsing strategy.


To run the GUI for the parse tree, you can use the following command:
---------------------------------------------------------------------
grun Hello r -gui

 - Type in your input
 - Ctrl+Z for EOF
 - Your GUI should load
 - Ctr + C to terminate batch job after you're finished.

If you get an error like:
Source: http://stackoverflow.com/questions/16428098/groovy-shell-warning-could-not-open-create-prefs-root-node
	Jun 14, 2016 8:25:57 AM java.util.prefs.WindowsPreferences <init>
	WARNING: Could not open/create prefs root node Software\JavaSoft\Prefs at root 0
	x80000002. Windows RegCreateKeyEx(...) returned error code 5.

1. Go into your Start Menu and type regedit into the search field.
2. Navigate to path HKEY_LOCAL_MACHINE\Software\JavaSoft (Windows 10 seems to now have this here: HKEY_LOCAL_MACHINE\Software\WOW6432Node\JavaSoft)
3. Right click on the JavaSoft folder and click on New -> Key
4. Name the new Key Prefs and everything should work.

Alternatively, save and execute a *.reg file with the following content:
	Windows Registry Editor Version 5.00
	[HKEY_LOCAL_MACHINE\Software\JavaSoft\Prefs]
	
	
--------------------------------------------------------------------------------------------------------------
Once you have this all running, you can create a number of batch files to make your life easier...
--------------------------------------------------------------------------------------------------------------

Make sure you name your text input file the same name as your grammar file, and it must be a txt file.

runAST.bat - which calls the others
------------------------------------
@ECHO OFF
SETLOCAL
SET GRAMMARNAME=Hello
SET PAUSETIME=3

ECHO Running ANTLR...
CALL 1_Antlr.bat %GRAMMARNAME%
TIMEOUT %PAUSETIME%
ECHO Compiling Java Targets...
CALL 2_JavaC.bat
TIMEOUT %PAUSETIME%
ECHO Launching GUI Test...
CALL 3_gRun.bat %GRAMMARNAME%

1_Antlr.bat - run ANTLR
------------------------------------
@ECHO OFF
SETLOCAL
SET GRAMMARNAME=%1

antlr4 %GRAMMARNAME%.g4

2_JavaC.bat - compiles the .java files
------------------------------------
"C:\Program Files\Java\jdk1.8.0_51\bin\javac" .\*.java


3_gRun.bat - runs grun
------------------------------------
@ECHO OFF
SETLOCAL
SET GRAMMARNAME=%1

grun %GRAMMARNAME% r -gui %GRAMMARNAME%.txt



**************************************************************************************************************
More Command-line stuff (perhaps unrelated pasted from OneNote - not sure why documented)
- to do with NxtGrammar.g4 (your XessGenerator 1st attempt, seems like it)
**************************************************************************************************************
Commandline:
java -jar antlr-4.5-complete.jar -Dlanguage=CSharp "D:\Sandbox\My
Code\NatTreasury\trunk\Applications\NxtGenerator\Code\Prototypes\ANTLR\NxtGramma
r\NxtGrammar\Gen\NxtGrammar.g4"

java -jar antlr-4.5-complete.jar -Dlanguage=CSharp "CSV.g4" -visitor
java -jar antlr-4.5-complete.jar -Dlanguage=CSharp "JSON.g4" -visitor
