SYSTEM ARCHITECTURAL
---

<!-- TOC -->

- [1. Player command handle](#1-player-command-handle)
- [2. Model-View-Controller](#2-model-view-controller)
    - [2.1. Model](#21-model)
        - [2.1.1. Commands](#211-commands)
        - [2.1.2. Serializers](#212-serializers)
        - [2.1.3. Strategies](#213-strategies)
    - [2.2. Controllers](#22-controllers)
    - [2.3. Views](#23-views)
- [3. GameBoard Singleton](#3-gameboard-singleton)
- [4. Utilities](#4-utilities)
    - [4.1. Map utilities](#41-map-utilities)
    - [4.2. Presenter](#42-presenter)

<!-- /TOC -->

# 1. Player command handle
<a id="markdown-player-command-handle" name="player-command-handle"></a>

The game starts with a while loop to wait for the player command

[[out/Architectural Diagrams/General/general.svg]]

# 2. Model-View-Controller
<a id="markdown-model-view-controller" name="model-view-controller"></a>

## 2.1. Model
<a id="markdown-model" name="model"></a>

> For detail diagram of each model, please head to javadoc of models at [model package summary](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/package-summary.html)

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/models/package-summary.svg]]

### 2.1.1. Commands
<a id="markdown-commands" name="commands"></a>

Static classes that contain all the map and game commands. When comparing commands, use these static values for consistent.

### 2.1.2. Serializers
<a id="markdown-serializers" name="serializers"></a>

The class [`SerializableGame`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/serializers/SerializableGame.html) is to implement save and load game function using `Builder Pattern`.

### 2.1.3. Strategies
<a id="markdown-strategies" name="strategies"></a>

This folder to group all game playing strategies and it's `Strategy` interface, using `Strategy Pattern`.

## 2.2. Controllers
<a id="markdown-controllers" name="controllers"></a>

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/controllers/package-summary.svg]]

The controllers control the game logic and call the corresponding methods in models

Specially, the TournamentController have an instance of GameController, because TournamentController need to call some methods in GameController to control the game automatically

## 2.3. Views
<a id="markdown-views" name="views"></a>

To separate each view, the views extend abstract class [`SeparatedView`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/views/SeparatedView.html).

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/views/package-summary.svg]]

This class can print the game output to another PrintStream other than the `standard` print stream at `System.out`

# 3. GameBoard Singleton
<a id="markdown-gameboard-singleton" name="gameboard-singleton"></a>

The game using Singleton Pattern to implement the game board.

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/singleton/package-summary.svg]]

The singleton [`GameBoard`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/singleton/GameBoard.html) contains the static instance of these classes:

1. [`GameBoardMap`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/singleton/GameBoardMap.html): hold data for map (countries, continents, borders, etc)
2. [`GameBoardPlayer`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/singleton/GameBoardPlayer.html): hold data for players
3. [`GameBoardPlaying`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/singleton/GameBoardPlaying.html): hold playing data (attacking country, defending country, etc)

The 3 class above implement [`Resetable`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/singleton/Resettable.html) interface, meaning they can be reset to its original state

# 4. Utilities
<a id="markdown-utilities" name="utilities"></a>

To help the development process, some utilities have been extracted to static methods:

1. [`ConsolePrinter`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/utils/ConsolePrinter.html): help print the output in an appropriate format
2. [`GraphChecker`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/utils/GraphChecker.html): implement connected graph algorithm to check for a graph or mini graph is connected or not
3. [`GameHelper`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/utils/GameHelper.html): contains helper methods for playing the game
3. [`Parser`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/utils/Parser.html): check and parse user input

## 4.1. Map utilities
<a id="markdown-map-utilities" name="map-utilities"></a>

The folder `utils/map` is to implement Adapter pattern for Map reader. Head to [Load and Save map - Adapter Pattern](./System-Architectural_Load-and-Save-map--Adapter-Pattern) wiki for more details.

## 4.2. Presenter
<a id="markdown-presenter" name="presenter"></a>

The folder `utils.presenter` is to implement separated views for Observers. Head to [Observe Changes in Model](./System-Architectural_Observe-Changes-in-Models) wiki for more details