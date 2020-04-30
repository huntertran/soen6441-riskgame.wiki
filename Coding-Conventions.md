Should follow the Google Java Style Guide at [https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html)

The most important rules as follow:

<!-- TOC -->

- [Use the Coding convention](#use-the-coding-convention)
    - [Eclipse](#eclipse)
    - [VSCode](#vscode)
- [Naming](#naming)
- [Formatting](#formatting)
    - [Indentation](#indentation)
    - [Braces](#braces)
    - [Line break](#line-break)
    - [Comment and javadoc](#comment-and-javadoc)
    - [Miscellaneous](#miscellaneous)

<!-- /TOC -->

# 1. Use the Coding convention

## 1.1. Eclipse

Download the file here: [Coding Convention Rule by Hunter Tran](https://gist.githubusercontent.com/huntertran/7ebbeb855aa7e234ec26922667a07cfe/raw/fee78be03e4fa2aefcd0e7d325700b05631fe207/java-convention.xml)

Import to Eclipse

![import code style](https://i.imgur.com/rUt87vV.png)

## 1.2. VSCode

For Visual Studio Code, first, you need Java Extension by RedHat

Then, in VSCode setting, search for `java.format.settings.url` and put in the link to the online XML file

The `settings.json` should have this line:

```json
"java.format.settings.url": "https://gist.githubusercontent.com/huntertran/7ebbeb855aa7e234ec26922667a07cfe/raw/fee78be03e4fa2aefcd0e7d325700b05631fe207/java-convention.xml",
```

# 2. Naming
Use CamelCase name

```java
public class SampleClassName() {

    public static final int SAMPLE_CONSTANT_NAME = 5;

    String theExampleNamingOfString = "Hello world";

    public int sampleMethod() {
        return 0;
    }
}
```

No abbreviation, no snake_case naming, no Hungarian notation

Name for understanding. When naming anything in your source code, please think carefully and use clearly understandable words.

- Method: use verb (e.g: `subtractArmy()`)
- Interface: use adjective or noun phrases (e.g: `Readable`, `ImmutableList`)
- Class: use noun (e.g: `Country`, `Army`)

# 3. Formatting

## 3.1. Indentation

Use 4 spaces for indentation. The battle between tab vs space is ongoing, but for the sake of cross-platform IDE, please use spaces as Google chose to use in all of their Java projects.

> Eclipse default use tab character for indentation. To correct, set as follow:
>
> Click `Window` » `Preferences` > Expand `General` » `Editors` > Click `Text Editors` > Check `Insert spaces for tabs`.
>
> Source: [this Stack Overflow answer](https://stackoverflow.com/questions/407929/how-do-i-change-eclipse-to-use-spaces-instead-of-tabs)

## 3.2. Braces

Use braces at every block possible, even if there is no code or a single line of code inside the block.

## 3.3. Line break

If a method or class has more than 3 parameters, put each parameter in a new line.

```java
@Annotation({ "Test",
              "Test2" })
public int sampleMethod (int param1,
                         int param2,
                         int param3) {
    // your code for method here
}
```

## 3.4. Comment and javadoc

Use `//` to add your comment (only when it's absolutely necessary. A clean code does not need comment).

Use `/* .... */` for javadoc

## 3.5. Miscellaneous

- At most one statement per line
- Line break before blocks (`if`, loops, switch, etc)
- Line break before `return`