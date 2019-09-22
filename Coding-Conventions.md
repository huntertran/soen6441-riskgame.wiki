Should follow the Google Java Style Guide at [https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html)

The most important rules as follow:

<!-- TOC -->

- [1. Naming](#1-naming)
- [2. Formatting](#2-formatting)
    - [2.1. Indentation](#21-indentation)
    - [2.2. Braces](#22-braces)
    - [2.3. Line break](#23-line-break)
    - [2.4. Comment and javadocs](#24-comment-and-javadocs)
    - [2.5. Miscellaneous](#25-miscellaneous)

<!-- /TOC -->

# 1. Naming
<a id="markdown-naming" name="naming"></a>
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

Name for understand. When naming anything in your source code, please think it carefully and use clearly understandable words.

- Method: use verb (e.g: `subtractArmy()`)
- Interface: use adjective or noun phrases (e.g: `Readable`, `ImmutableList`)
- Class: use noun (e.g: `Country`, `Army`)

# 2. Formatting
<a id="markdown-formatting" name="formatting"></a>

## 2.1. Indentation
<a id="markdown-indentation" name="indentation"></a>

Use 4 spaces for indentation. The battle between tab vs space are continues, but for the sake of cross-platform IDE, please use spaces as Google chosen to use in all of their Java project.

> Eclipse default use tab character for indentation. To correct, set as follow:
>
> Click `Window` » `Preferences` > Expand `General` » `Editors` > Click `Text Editors` > Check `Insert spaces for tabs`.
> 
> Source: [this stackoverflow answer](https://stackoverflow.com/questions/407929/how-do-i-change-eclipse-to-use-spaces-instead-of-tabs)

## 2.2. Braces
<a id="markdown-braces" name="braces"></a>

Use braces at every block possible, even if there is no code or single line of code inside the block.

## 2.3. Line break
<a id="markdown-line-break" name="line-break"></a>

If a method or class have more than 3 parameters, put each parameter in a new line.

```java
public int sampleMethod (
    int param1,
    int param2,
    int param3) {
    // your code for method here
}
```

## 2.4. Comment and javadocs
<a id="markdown-comment-and-javadocs" name="comment-and-javadocs"></a>

Use `//` to add your comment (only when it's absolutely necessary. A clean code does not need comment).

Use `/* .... */` for javadocs

## 2.5. Miscellaneous
<a id="markdown-miscellaneous" name="miscellaneous"></a>

- One statement per line
- Line break before blocks (`if`, loops, switch, etc)
- Line break before `return`