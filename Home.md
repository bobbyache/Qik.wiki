# Qik


## Setup on Windows 10

- [The ANTLR Mega Tutorial](https://tomassetti.me/antlr-mega-tutorial/) is an excellent tutorial that covers all the basics of ANTLR. How to generate the grammar language files. There is information about getting this up and running in JavaScript as well as C#.
You'll want to take information from this tutorial and add it to this Wiki!

Also see:
- [PATH and CLASSPATH](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
- [Setting the CLASSPATH Variable in Windows 10](https://fullboarllc.com/setting-the-classpath-variable-in-windows-10/)
- [Java Tutorials - Common Problems (and Their Solutions)](https://docs.oracle.com/javase/tutorial/getStarted/problems/index.html) - See why 'javac' is not recognized as an internal or external command, operable program or batch file


ANTLR is actually made up of two main parts: the tool, used to generate the lexer and parser, and the runtime, needed to run them.

The tool will be needed just by you, the language engineer, while the runtime will be included in the final software created by you.

The tool is always the same no matter which language you are targeting: it is a Java program that you need on your development machine. It is used to generate the lexer and parser. While the runtime is different for every language and must be available both to the developer and to the user. It is needed to run the program.

The only requirement for the tool is that you have installed at least Java 1.7. To install the Java program, you need to download the latest version from the official site, which at the moment is [here](https://www.antlr.org/download/antlr-4.9.1-complete.jar)

### Instructions
1. copy the downloaded tool where you usually put third-party java libraries (ex. /usr/local/lib or C:\Program Files\Java\libs)
2. add the tool to your CLASSPATH. Add it to your startup script (ex. .bash_profile)
3. (optional) add also aliases to your startup script to simplify the usage of ANTLR


```
// 1. Copy antlr-4.9.1-complete.jar in C:\Program Files\Java\libs (or wherever you prefer)
// 2. Append the location of ANTLR to the CLASSPATH variable on your system, or create a CLASSPATH variable if you have not done so before
// you can do to that by pressing WIN + R and typing sysdm.cpl, then selecting Advanced (tab) > Environment variables > System Variables
// CLASSPATH -> .;C:\Program Files\Java\libs\antlr-4.9.1-complete.jar;%CLASSPATH%
// 3. Add aliases
// create antlr4.bat  
java org.antlr.v4.Tool %* 
// create grun.bat  
java org.antlr.v4.gui.TestRig %*
// put them in the system PATH or any of the directories included in your PATH
```

You can check that you can execute the jar file by typing this at the command line.
```
java -jar "C:\Programs\ANTLR\antlr-4.9.1-complete.jar"
```

You should get something to the effect of...

```
C:\Code\you\ANTLR>java -jar "C:\Programs\ANTLR\antlr-4.9.1-complete.jar"
ANTLR Parser Generator  Version 4.9.1
 -o ___              specify output directory where all output is generated
 -lib ___            specify location of grammars, tokens files
 -atn                generate rule augmented transition network diagrams
...

```
And what this will tell you is that your CLASSPATH is successfully set up.

Ensure that you can run the ANTLR Tools successfully:
```
java org.antlr.v4.Tool -Dlanguage=JavaScript "C:\Code\you\ANTLR\QikTemplate.g4"
java org.antlr.v4.Tool -Dlanguage=CSharp "C:\Code\you\ANTLR\QikTemplate.g4"
java org.antlr.v4.Tool -Dlanguage=Java "C:\Code\you\ANTLR\QikTemplate.g4"
```
If it runs correctly, you should generate the source files that you need.

Once you've set up the batch files you'll be able to do the same thing like this:
```
antlr4 -Dlanguage=JavaScript "C:\Code\you\ANTLR\QikTemplate.g4"
```


### Test Rig
In order to get the Test Rig to work you'll have to do a little more work. The Test Rig relies on the Java classes to be generated in order to work. On top of this, you'll need to compile those classes so that Test Rig can use reflection on the executable to run your file through the resulting Lexer and Parser. You'll find you need to follow these steps.

Generate the Java Source Files
```
C:\Code\you\ANTLR>java org.antlr.v4.Tool -Dlanguage=Java "C:\Code\you\ANTLR\QikTemplate.g4"
```
Use the Java compiler to generate the executable
```
javac qiktemplate*.java
```
You might find that you get the following error:
> 'javac' is not recognized as an internal or external command,
operable program or batch file.

This is because Windows cannot find the compiler. It may be because you haven't installed it, or it might be that the path is not setup correctly for Windows to find it. Here are some steps to help you [configure it](https://docs.oracle.com/javase/tutorial/getStarted/problems/index.html). The JDK can be installed from [here](https://docs.oracle.com/javase/8/docs/technotes/guides/install/windows_jdk_install.html).



## Order of business

- [ ] Get branch 2.0.0.0 Plugin-for-functions compiling correctly. This means getting the ANTLR4 grammar files generated again. Find out how to do this, and then document it for the future.
- [ ] You mistakenly modified and committed the README.txt for you master branch. You may get a conflict when trying to merge the child branch back to master.

## Compiling Tips

- [First steps with ANTLR4 in C #](http://franckgaspoz.fr/en/first-steps-with-antlr4-in-csharp/)
- [Getting Started with Visual Studio 2015 with Antlr 4 and C# and a SQL Grammar](https://fullboarllc.com/getting-started-with-visual-studio-2015-antlr4-c-and-a-sql-grammar/)

In order to have your generated files build to the obj folder of your solution you'll need to make sure that your g4 template has the following properties set for the file.

- Build Action: Antlr4
- Copy to Output Directory: Do not copy
- Custom Tool MSBuild:Compile

Nuget Package References

- Antlr4 (v4.6.6) by Sam Harwell, Terence Parr
- Antlr4.CodeGenerator (v4.6.6) by Sam Harwell, Terence Parr
- Antlr4.Runtime(v4.6.6) by Sam Harwell, Terence Parr

## ANTLRWorks 2
Is currently the tool used to generate and modify the grammar file. You can find the executable in OneDrive under Projects/ANTLRWorks.zip
- [ANTLRWorks: An ANTLR Grammar Development Environment](https://www.antlr.org/papers/antlrworks-draft.pdf)
- [ANTLRWorks: The ANTLR GUI Development Environment](https://www.antlr3.org/works/)
- [Using ANTLRWorks with Java.g](http://openjdk.java.net/projects/compiler-grammar/antlrworks/index.html)
