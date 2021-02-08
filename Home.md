# Qik Order of business

- [ ] Get branch 2.0.0.0 Plugin-for-functions compiling correctly. This means getting the ANTLR4 grammar files generated again. Find out how to do this, and then document it for the future.
- [ ] You mistakenly modified and committed the README.txt for you master branch. You may get a conflict when trying to merge the child branch back to master.

# Qik Compilation

 - Current build of Qik relies on the [Dynamic Type Descriptor](https://www.codeproject.com/Articles/415070/Dynamic-Type-Description-Framework-for-PropertyGri). The source code and DLL is available on your personal OneDrive account in your projects folder.

# ANTLR Setup on Windows 10

### The Tool and the Runtime
ANTLR is actually made up of two main parts: 

- The **tool** is used to generate the lexer and parser. 
- The **runtime** is used to run them. 

#### The Tool
The tool is for the language engineer. The tool is always the same no matter which language you are targeting: it is a Java program that you need on your development machine. It is used to generate the lexer and parser.

The only requirement for the tool is that you have installed at least Java 1.7. To install the Java program, you need to download the latest version from the official site, which at the moment is [here](https://www.antlr.org/download/antlr-4.9.1-complete.jar)

> Using Visual Studio Code and its [plugin](https://marketplace.visualstudio.com/items?itemName=mike-lischke.vscode-antlr4) means that you will not need to have the Java Tool installed on your system.

#### The Runtime

The runtime is different for every language and must be available both to the developer and to the user. It is needed to run the program.


- [ANTLR Tool](ANTLR-Tool)
- [ANTLR4 Runtime](ANTLR4-Runtime)

## References

- [Tutorial: Create a .NET class library using Visual Studio Code](https://docs.microsoft.com/en-us/dotnet/core/tutorials/library-with-visual-studio-code)

- [The ANTLR Mega Tutorial](https://tomassetti.me/antlr-mega-tutorial/) is an excellent tutorial that covers all the basics of ANTLR. How to generate the grammar language files. There is information about getting this up and running in JavaScript as well as C#.

- ANTLRWorks 2 Is currently the tool used to generate and modify the grammar file. You can find the executable in OneDrive under Projects/ANTLRWorks.zip
  - [ANTLRWorks: An ANTLR Grammar Development Environment](https://www.antlr.org/papers/antlrworks-draft.pdf)
  - [ANTLRWorks: The ANTLR GUI Development Environment](https://www.antlr3.org/works/)
  - [Using ANTLRWorks with Java.g](http://openjdk.java.net/projects/compiler-grammar/antlrworks/index.html)

- Compiling Tips using the C# Target
  - [First steps with ANTLR4 in C #](http://franckgaspoz.fr/en/first-steps-with-antlr4-in-csharp/)
  - [Getting Started with Visual Studio 2015 with Antlr 4 and C# and a SQL Grammar](https://fullboarllc.com/getting-started-with-visual-studio-2015-antlr4-c-and-a-sql-grammar/)

- [ANTLR4 grammar syntax support](https://marketplace.visualstudio.com/items?itemName=mike-lischke.vscode-antlr4) Plugin for Visual Studio Code

