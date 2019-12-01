TOURNAMENT MODE
---

# 1. Ideas

The tournament mode allows the game to be played fully automatically, then print the winner in a table.

The simulation player will be registered for a Strategy, defined by the user.

**Sample result**

|        | map1.map | map2.map   | map3.map   |
|--------|----------|------------|------------|
| Game 1 | CHEATER  | AGGRESSIVE | DRAW       |
| Game 2 | DRAW     | DRAW       | DRAW       |
| Game 3 | DRAW     | AGGRESSIVE | AGGRESSIVE |

# 2. Implementation

## 2.1. Boundary

The user input has some constraints:
- M = 1 to 5 different maps
- P = 2 to 4 different computer players strategies
- G = 1 to 5 games to be played on each map
- D = 10 to 50 maximum number of turns for each game.

To test for these constraints, I created the [`Boundary`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/Boundary.html) class with a lower value and an upper value.

Only 1 method `isInBoundary(int value, boolean isExclusive)` is exposed, allow check the value is between the lower and upper value or not, exclusive or inclusive.

## 2.2. Strategy names

To parse/compare the name of the Strategies, I created the [`StrategyName`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/enums/StrategyName.html) enum. This enum can return an instance of the corresponding Strategy from a string, ideal for parse user input.

## 2.3. The player's strategy

Because the strategy _belong_ to player (aka each computer player was assigned a strategy), it's best to store the strategy that player assigned **_inside_** the player class.

The name of the player will be the name of the Strategy

```java
for (Player player : GameBoard.getInstance().getGameBoardPlayer().getPlayers()) {
    player.setStrategy(StrategyName.fromString(player.getName()));
}
```

## 2.4. Controlling Tournament

A separate controller, TournamentController, was created to control the game played by a computer player

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/controllers/TournamentController.svg]]

Because this project currently using Singleton pattern, a new instance of `GameController` can be created to call methods in `GameController` class, but still access the same and only instance of `GameBoard`.

> This implementation needs to be changed when `Dependency Injection` implemented

### 2.4.1. Current Player

The computer player is like any other human player, but with strategy. To identify a player is in turn or not, each player have some properties

```java
// simplified code

public class Player {
    private Player nextPlayer;
    private Player previousPlayer;
    private GamePhase currentPhase;
    private boolean isPlaying = false;
}
```

A player holds a reference to next and previous player. This creates a simple version of Linked List.

To determine a player is playing (for save/load), call the method `Player.isPlaying()`

To get the player current phase, call the method `Player.getCurrentPhase()`

To get the player that are playing, simply call `GameController.getCurrentPlayer()`

### 2.4.2. Game phase

Basically, there are 3 phases described in the game's rule. But for the code to function, we need to invent some more:

| Phase           |  Value |
|-----------------|--------|
| LOST            | 0      |
| WAITING_TO_TURN | 1      |
| REINFORCEMENT   | 2      |
| ATTACK          | 3      |
| FORTIFICATION   | 4      |
| END_OF_GAME     | 5      |

The value is for easy checking if a player is allowed to change from lower value phase to higher value phase and vice versa