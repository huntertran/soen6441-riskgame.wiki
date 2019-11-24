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

<!-- /TOC -->

# 1. Player command handle
<a id="markdown-player-command-handle" name="player-command-handle"></a>

The game start with a while loop to wait for the player command

[[out/Architectural Diagrams/General/general.svg]]

# 2. Model-View-Controller
<a id="markdown-model-view-controller" name="model-view-controller"></a>

## 2.1. Model
<a id="markdown-model" name="model"></a>

> For detail diagram of each model, please head to javadoc of models at [model package summary](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/package-summary.html)

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/models/package-summary.svg]]

### 2.1.1. Commands
<a id="markdown-commands" name="commands"></a>

Static classes that contains all the map and game commands. When comparing commands, use these static value for consistent.

### 2.1.2. Serializers
<a id="markdown-serializers" name="serializers"></a>

The class [`SerializableGame`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/serializers/SerializableGame.html) is to implement save and load game function using `Builder Pattern`.

### 2.1.3. Strategies
<a id="markdown-strategies" name="strategies"></a>

This folder to group all game playing strategies and it's `IStrategy` interface, using `Strategy Pattern`.

## 2.2. Controllers
<a id="markdown-controllers" name="controllers"></a>

The controllers control the game logic and call the corresponding methods in models

## 2.3. Views
<a id="markdown-views" name="views"></a>

To separate each views, the views extends abstract class [`SeparatedView`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/views/SeparatedView.html).

This class can print the game output to another PrintStream other than the `standard` print stream at `System.out`

# 3. GameBoard Singleton
<a id="markdown-gameboard-singleton" name="gameboard-singleton"></a>

The game using Singleton Pattern to implement game board.

