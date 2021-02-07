## ANTLR Tool

### Download, Install, and run the Tool
- Download the ANTLR Tool Jar file from [here](https://www.antlr.org/download/antlr-4.9.1-complete.jar).
- Copy it and put it where you want to run it from, such as `C:\Program Files\Java\libs`.
- Add the tool to your `CLASSPATH` in your System environment variables. If you don't have it simply create it. See [PATH and CLASSPATH](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html).
  - Variable: CLASSPATH
  - Value: `.;C:\Program Files\Java\libs\antlr-4.9.1-complete.jar;%CLASSPATH%`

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

### Creating the Optional Batch Files

Create batch files put them in the directory you want to run them from. Add this directory to your `PATH` environment variable. This will simplify you use of the tool.

antlr4.bat contents:
```
java org.antlr.v4.Tool %* 
```
grun.bat contents:
```
java org.antlr.v4.gui.TestRig %*
```
Once you've set up the batch files you'll be able to do the same thing like this:
```
antlr4 -Dlanguage=JavaScript "C:\Code\you\ANTLR\QikTemplate.g4"
```

### Test Rig
One must run the Java language option in order to use the Test Rig. Generate the Java Source Files
```
C:\Code\you\ANTLR>java org.antlr.v4.Tool -Dlanguage=Java "C:\Code\you\ANTLR\QikTemplate.g4"
```

These sources files must then be compiled. Test Rig uses reflection on the executable to run a file through the resulting Lexer and Parser. The following steps must be followed:

Use the Java compiler to generate the executable
```
javac qiktemplate*.java
```
You might find that you get the following error:
> 'javac' is not recognized as an internal or external command,
operable program or batch file.

This is because Windows cannot find the compiler. It may be because you haven't installed it, or it might be that the path is not setup correctly for Windows to find it. Here are some steps to help you [configure it](https://docs.oracle.com/javase/tutorial/getStarted/problems/index.html). The JDK can be installed from [here](https://docs.oracle.com/javase/8/docs/technotes/guides/install/windows_jdk_install.html).

### References

- [PATH and CLASSPATH](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
- [Setting the CLASSPATH Variable in Windows 10](https://fullboarllc.com/setting-the-classpath-variable-in-windows-10/)
- [Java Tutorials - Common Problems (and Their Solutions)](https://docs.oracle.com/javase/tutorial/getStarted/problems/index.html) - See why 'javac' is not recognized as an internal or external command, operable program or batch file
