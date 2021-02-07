An **ANTLR4 runtime** is required for your project. I can be installed via nuget.

There are currently two parallel projects involved here. Heres how to choose the right one.

## ANTLR4.Runtime.Standard

If you are using the ANTLR4 tool, or the Visual Studio Code extension, to generate your C# lexer and parser then you need to use the ANTLR4.Runtime.Standard. 

### Visual Studio Code
This is the one to use for .NET Core. This gets you the most updated version of ANTLR. Use Visual Studio Code as your IDE. This will allow you to use the the [Visual Studio Code Extension](https://marketplace.visualstudio.com/items?itemName=mike-lischke.vscode-antlr4). 

### Build Tool
Since the runtime comes with its own build tool, you do not need to install the ANTLR tools on your system. You can use the extension plugin's own build tool.

### References
- [Github Project](https://github.com/antlr/antlr4)
- [Nuget Package](https://www.nuget.org/packages/Antlr4.Runtime.Standard)
## ANTLR4.Runtime (Original)

If you are using the Visual Studio Extension you need to use the nuget package ANTLR4.runtime, authored by sharwell.

[More Information](Original-ANTLR4-CSharp-Runtime)

- [Using ANTLR4 with VsCode and VsCode-Tasks](https://www.youtube.com/watch?v=FPSuCMNoK-0) is a silent video which shows how someone is generating via Visual Studio Code
