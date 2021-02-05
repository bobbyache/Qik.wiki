# Qik

- [The ANTLR Mega Tutorial](https://tomassetti.me/antlr-mega-tutorial/) is an excellent tutorial that covers all the basics of ANTLR. How to generate the grammar language files. There is information about getting this up and running in JavaScript as well as C#.

You'll want to take information from this tutorial and add it to this Wiki!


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
