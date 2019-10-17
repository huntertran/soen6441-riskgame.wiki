# Pack and run from console

To pack the project, simply run:

```s
mvn package
```

A file called `soen6441riskgame-1.0-SNAPSHOT.jar` will be created in `\target` folder

To run the project (with or without commands and args)

```s
# change directory to target folder, or the folder contain the compiled .jar file

cd target

# run the .jar file with java

java -jar .\soen6441riskgame-1.0-SNAPSHOT.jar [your_command] [your_args]
```

> The `1.0-SNAPSHOT` part of the generated .jar file is the version number, indicated in `pom.xml` file in root project

# Generate the javadoc

```s
# go to the root directory of the project
mvn javadoc:javadoc
```

The javadoc files will be generated at `\target\site\apidocs`

> Copy this folder to `\docs` to update Github pages for javadocs
>
> We are working on automatically target the `\docs` folder on each build

# Other commands

All of these commands are using the root project folder

**Compile the project**

```s
mvn compile
```

**Run the unit tests**

```s
mvn clean test
```