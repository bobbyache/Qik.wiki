## C# ANTLR Target

The original version of Qik uses Visual Studio and Sam Harwell's Antlr4 runtime. However, one needs to use the Antlr4.Runtime.Standard runtime with .NET Core. This hightlights the steps for the original runtime (non .NET Core) below.

In order to have your generated files build to the obj folder of your solution you'll need to make sure that your g4 template has the following properties set for the file.

- Build Action: Antlr4
- Copy to Output Directory: Do not copy
- Custom Tool MSBuild:Compile

Nuget Package References

- Antlr4 (v4.6.6) by Sam Harwell, Terence Parr
- Antlr4.CodeGenerator (v4.6.6) by Sam Harwell, Terence Parr
- Antlr4.Runtime(v4.6.6) by Sam Harwell, Terence Parr