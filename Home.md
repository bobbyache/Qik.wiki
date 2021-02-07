# Qik Order of business

- [ ] Get branch 2.0.0.0 Plugin-for-functions compiling correctly. This means getting the ANTLR4 grammar files generated again. Find out how to do this, and then document it for the future.
- [ ] You mistakenly modified and committed the README.txt for you master branch. You may get a conflict when trying to merge the child branch back to master.

# ANTLR Setup on Windows 10

### The Tool and the Runtime
ANTLR is actually made up of two main parts: the tool, used to generate the lexer and parser, and the runtime, needed to run them. 

The tool will be needed just by you, the language engineer, while the runtime will be included in the final software created by you. 

The tool is always the same no matter which language you are targeting: it is a Java program that you need on your development machine. It is used to generate the lexer and parser. While the runtime is different for every language and must be available both to the developer and to the user. It is needed to run the program.

The only requirement for the tool is that you have installed at least Java 1.7. To install the Java program, you need to download the latest version from the official site, which at the moment is [here](https://www.antlr.org/download/antlr-4.9.1-complete.jar)

[ANTLR Tool](ANTLR-Tool)

## C# ANTLR Target

In order to have your generated files build to the obj folder of your solution you'll need to make sure that your g4 template has the following properties set for the file.

- Build Action: Antlr4
- Copy to Output Directory: Do not copy
- Custom Tool MSBuild:Compile

Nuget Package References

- Antlr4 (v4.6.6) by Sam Harwell, Terence Parr
- Antlr4.CodeGenerator (v4.6.6) by Sam Harwell, Terence Parr
- Antlr4.Runtime(v4.6.6) by Sam Harwell, Terence Parr

## References
- [The ANTLR Mega Tutorial](https://tomassetti.me/antlr-mega-tutorial/) is an excellent tutorial that covers all the basics of ANTLR. How to generate the grammar language files. There is information about getting this up and running in JavaScript as well as C#.

- ANTLRWorks 2 Is currently the tool used to generate and modify the grammar file. You can find the executable in OneDrive under Projects/ANTLRWorks.zip
  - [ANTLRWorks: An ANTLR Grammar Development Environment](https://www.antlr.org/papers/antlrworks-draft.pdf)
  - [ANTLRWorks: The ANTLR GUI Development Environment](https://www.antlr3.org/works/)
  - [Using ANTLRWorks with Java.g](http://openjdk.java.net/projects/compiler-grammar/antlrworks/index.html)

- Compiling Tips using the C# Target
  - [First steps with ANTLR4 in C #](http://franckgaspoz.fr/en/first-steps-with-antlr4-in-csharp/)
  - [Getting Started with Visual Studio 2015 with Antlr 4 and C# and a SQL Grammar](https://fullboarllc.com/getting-started-with-visual-studio-2015-antlr4-c-and-a-sql-grammar/)

- [ANTLR4 grammar syntax support](https://marketplace.visualstudio.com/items?itemName=mike-lischke.vscode-antlr4) Plugin for Visual Studio Code

Also see:
- [PATH and CLASSPATH](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
- [Setting the CLASSPATH Variable in Windows 10](https://fullboarllc.com/setting-the-classpath-variable-in-windows-10/)
- [Java Tutorials - Common Problems (and Their Solutions)](https://docs.oracle.com/javase/tutorial/getStarted/problems/index.html) - See why 'javac' is not recognized as an internal or external command, operable program or batch file
