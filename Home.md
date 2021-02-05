# Qik

## Order of business

- [ ] Get branch 2.0.0.0 Plugin-for-functions compiling correctly. This means getting the ANTLR4 grammar files generated again. Find out how to do this, and then document it for the future.
- [ ] You mistakenly modified and committed the README.txt for you master branch. You may get a conflict when trying to merge the child branch back to master.

## Compiling Tips

- [First steps with ANTLR4 in C #](http://franckgaspoz.fr/en/first-steps-with-antlr4-in-csharp/) - Description
- [Getting Started with Visual Studio 2015 with Antlr 4 and C# and a SQL Grammar](https://fullboarllc.com/getting-started-with-visual-studio-2015-antlr4-c-and-a-sql-grammar/) - Description

In order to have your generated files build to the obj folder of your solution you'll need to make sure that your g4 template has the following properties set for the file.


## ANTLRWorks 2
Is currently the tool used to generate and modify the grammar file. You can find the executable in OneDrive under Projects/ANTLRWorks.zip
- Build Action: Antlr4
- Copy to Output Directory: Do not copy
- Custom Tool MSBuild:Compile

Nuget Package References

- Antlr4 (v4.6.6) by Sam Harwell, Terence Parr
- Antlr4.CodeGenerator (v4.6.6) by Sam Harwell, Terence Parr
- Antlr4.Runtime(v4.6.6) by Sam Harwell, Terence Parr



