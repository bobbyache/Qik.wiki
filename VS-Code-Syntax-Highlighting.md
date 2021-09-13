## Project Creation and Management

So the syntax highlighting syntax stuff goes in here: `C:\Users\[USER]\.vscode\extensions` and its basically comes from here: `C:\Code\you\QikSyntaxHighlighting\VSCode\qik`

- Use Yeoman generator which is an NPM package that you can install that can help start creating syntaxes.
- Create a directory where you'd like to create your project.
- Install Yeoman `npm install -g yo generator-code` and type `yo code` and select New Language Support.
- Answer a few questions that the generator asks you.
- This will generate a basic template for you to start adding your new syntax grammar.
- A bunch of files will be created. `package.json` contains the language configuration and the `syntaxes` folder contains the `tpl.tmLanguage.json` which is the one you need to modify. Note you will need some `regex` knowledge.
- You'll edit your file.
- Once happy, you can copy the whole directory that contains your syntax highlighting to  `C:\Users\[USER]\.vscode\extensions`.
-Open VS Code and ensure that your syntax highlighting has been recognized for the files with an extension you provided in the `package.json`.

## **Your References**

### YouTube walkthru
- [Create Custom Syntax Highlighting in VS Code](https://www.youtube.com/watch?v=5msZv-nKebI) is a YouTube walkthru of how to create Syntax Highlighting. 
- [Here](https://youtu.be/5msZv-nKebI?t=186) is where he creates a template project using NPM.
- [Here](https://youtu.be/5msZv-nKebI?t=387) is where he shows how to configure the extensions in the `package.json` file.
- [Here](https://youtu.be/5msZv-nKebI?t=699) is where he starts talking about adding the stuff to VS Code extension directory. 

### Other
- [Writing a TextMate Grammar - Lessons Learned](https://www.apeth.com/nonblog/stories/textmatebundle.html)
- [Syntax Highlight Guide](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide)
- [VS Code Syntax Scope Inspector](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide#scope-inspector) Ctrl + Shift + P and select `Developer: Inspect Editor Tokens and Scopes`
- [A list of common scopes. To have your grammar as broadly supported as possible, build on existing scopes.](https://macromates.com/manual/en/language_grammars)
- [Applicable Regular Expression Guide](https://macromates.com/manual/en/regular_expressions) and on [Github](https://github.com/kkos/oniguruma/blob/master/doc/RE). You can also [test these using Rubular](https://rubular.com/)
- -[The Color Theme Guide describes how to create a color theme.](https://code.visualstudio.com/api/extension-guides/color-theme#syntax-colors)
- [Book - TextMate: Power Editing for the Mac](https://www.amazon.com/gp/product/097873923X/ref=dbs_a_def_rwt_bibl_vppi_i1)
- [Look here too](https://gist.github.com/Aerijo/b8c82d647db783187804e86fa0a604a1)

