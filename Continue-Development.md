Continue Development
---

<!-- TOC -->

- [1. Pack and run from console](#1-pack-and-run-from-console)
- [2. Generate the javadoc [DEPRECATED]](#2-generate-the-javadoc-deprecated)
- [3. Other commands](#3-other-commands)

<!-- /TOC -->

# 1. Pack and run from console
<a id="markdown-pack-and-run-from-console" name="pack-and-run-from-console"></a>

To pack the project, simply run:

```s
mvn package
```

a file called `soen6441riskgame-[version]-SNAPSHOT.jar` will be created in `\target` folder

To run the project (with or without commands and args)

```s
# change directory to target folder, or the folder contains the compiled .jar file

cd target

# run the .jar file with java

java -jar .\soen6441riskgame-[version]-SNAPSHOT.jar [your_command] [your_args]
```

# 2. Generate the javadoc [DEPRECATED]
<a id="markdown-generate-the-javadoc-deprecated" name="generate-the-javadoc-deprecated"></a>

GENERATING JAVADOC IN JAVA 13 NO LONGER REQUIRE SUBMODULE

The javadoc command requires git submodules to be cloned

If you've already cloned the repo:

```s
git submodule init
git submodule update
```

otherwise

```s
git clone --recursive https://github.com/huntertran/soen6441-riskgame.git
```

then

```s
# go to the root directory of the project
mvn -f plugins/uml-java-doclet/pom.xml clean install
mvn javadoc:javadoc
```

The javadoc files will be generated at `\docs\javadocs`. When you commit the newly created files to GitHub, they will be deployed to the project home page

# 3. Other commands
<a id="markdown-other-commands" name="other-commands"></a>

All of these commands are using the root project folder

**Compile the project**

```s
mvn compile
```

**Run the unit tests**

```s
mvn clean test
```