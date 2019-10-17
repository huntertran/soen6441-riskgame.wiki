Should follow the Google Java Style Guide at [https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html)

The most important rules as follow:

<!-- TOC -->

- [Naming](#naming)
- [Formatting](#formatting)
    - [Indentation](#indentation)
    - [Braces](#braces)
    - [Line break](#line-break)
    - [Comment and javadoc](#comment-and-javadoc)
    - [Miscellaneous](#miscellaneous)

<!-- /TOC -->

# 1. Naming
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

## 2.1. Indentation

Use 4 spaces for indentation. The battle between tab vs space is on going, but for the sake of cross-platform IDE, please use spaces as Google chosen to use in all of their Java projects.

> Eclipse default use tab character for indentation. To correct, set as follow:
>
> Click `Window` » `Preferences` > Expand `General` » `Editors` > Click `Text Editors` > Check `Insert spaces for tabs`.
>
> Source: [this Stack Overflow answer](https://stackoverflow.com/questions/407929/how-do-i-change-eclipse-to-use-spaces-instead-of-tabs)

## 2.2. Braces

Use braces at every block possible, even if there is no code or single line of code inside the block.

## 2.3. Line break

If a method or class have more than 3 parameters, put each parameter in a new line.

```java
public int sampleMethod (
    int param1,
    int param2,
    int param3) {
    // your code for method here
}
```

## 2.4. Comment and javadoc

Use `//` to add your comment (only when it's absolutely necessary. A clean code does not need comment).

Use `/* .... */` for javadoc

## 2.5. Miscellaneous

- One statement per line
- Line break before blocks (`if`, loops, switch, etc)
- Line break before `return`