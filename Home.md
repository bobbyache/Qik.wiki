# Introduction

Qik is designed to generate templates into code skeletons using simple scripts and some configuration. It's similar, but not quite like [T4 Templates](https://docs.microsoft.com/en-us/visualstudio/modeling/code-generation-and-t4-text-templates?view=vs-2019).

Much of what you do manually can be generated. This is another attempt to limit the monotonous work so that one can concentrate on the detail. Qik takes a number of inputs and transforms them through expressions to generate code structures.

# How to
- [Run from the Command-line](Run-from-the-Command-line)
- [Syntax Guide](Syntax-Guide)
- [VS Code Syntax Highlighting](VS-Code-Syntax-Highlighting)

# Architecture
- [Current Architecture](Current-Architecture)

# Dependencies

Its a steep learning curve to try and implement Lexers, Parsers, Abstract Syntax Trees, Symbols, and Scope. And this little tool leverages on the work done by Terrence Parr. See `The Definitive ANTLR 4 Reference` by Terrence Parr.
# Setup and Developer Compilation
- [Older Build](Older-Build)



