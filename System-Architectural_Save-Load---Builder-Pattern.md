SAVE AND LOAD THE GAME - BUILDER PATTERN
---

<!-- TOC -->

- [1. Ideas](#1-ideas)
- [2. Serialize and Deserialize](#2-serialize-and-deserialize)
- [3. Reference Objects](#3-reference-objects)

<!-- /TOC -->

# 1. Ideas
<a id="markdown-ideas" name="ideas"></a>

The idea to save and load the game is simple: json. For that, we can use [gson](https://github.com/google/gson), a famous library from Google to serialize and deserialize data to and from json.

Interestingly, `gson` also use builder pattern to construct it instance.

# 2. Serialize and Deserialize
<a id="markdown-serialize-and-deserialize" name="serialize-and-deserialize"></a>

To not polute the GameBoard class with save and load functions and properties, the class SerializableGame was created to hold all the data that need to be saved

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/models/serializers/SerializableGame.svg]]

To mark a field for serialize/deserialize, we use the gson annotation `@Expose`

For example, the private field `data` below is marked

```java
public class TestSave {
    @Expose
    private int data;
}
```

To create an instance of SerializableGame class, one must construct it using the Builder pattern as follow

```java
SerializableGame serializableGame = new SerializableGame.Builder().setCountries(countries)
                                                                  .setContinents(continents)
                                                                  .setBorders(borders)
                                                                  .setPlayers(players)
                                                                  .setCards(cards)
                                                                  .build();
```

The `build` method will correctly set all the data for serialization process.

And to re-construct data, you can use the following code

```java
SerializableGame serializableGame = new SerializableGame.Builder().setCountries(countries)
                                                                  .setContinents(continents)
                                                                  .setBorders(borders)
                                                                  .setPlayers(players)
                                                                  .setCards(cards)
                                                                  .reconstructGame();
```

The `reconstructGame` method will correctly re-construct all the game data as before you save.

# 3. Reference Objects
<a id="markdown-reference-objects" name="reference-objects"></a>

In Player class, each player hold a reference to previous and next player. In Country class, each country hold a reference to it's conquerer.

These kind of reference object is not supported by `gson` serialize or deserialize method (and I doubt that it will be supported by any other serialize/deserialize libraries).

To address this problem, I think of `TypeAdapter<?>` as gson [documented](https://github.com/google/gson/blob/master/UserGuide.md#custom-serialization-and-deserialization) here. This approach quickly become overkill and add complexity to the project.

> You still can see commit [96b8994](https://github.com/huntertran/soen6441-riskgame/commit/96b8994ee43263b563539d62a861211e59fe161c) to see the implementation (not completed) using `TypeAdapter`

Later on, I decided to create and extra private field contain only the name of the referenced object. When reconstructing, compare that name to create the reference.

This approach is much simpler, but it polute the model classes

```java
public class Player {
    private Player previousPlayer;

    /**
    * This field is only use for serialize
    * and deserialize
    */
    @Expose
    private String previousPlayerName;
}
```