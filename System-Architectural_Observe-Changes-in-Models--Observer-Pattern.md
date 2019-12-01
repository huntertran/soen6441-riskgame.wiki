OBSERVE CHANGES IN MODELS - OBSERVER PATTERN
---

<!-- TOC -->

- [1. Observables](#1-observables)
- [2. Observers](#2-observers)
- [3. Changed properties](#3-changed-properties)

<!-- /TOC -->

> Deprecated in Java 9. Use listener pattern instead

# 1. Observables
<a id="markdown-observables" name="observables"></a>

The `Country`, `Player` and `Continent` class extends the `Observable` class, and implement `Viewable` interface.

[[./out/Architectural Diagrams/Observers/observers.svg]]

For changes that you need to notify users, call Observable class methods as follow

```java
// some changes in values
setChanged();
notifyObservers();
```

# 2. Observers
<a id="markdown-observers" name="observers"></a>

The observers is the views: `ExchangeCardView`, `PhaseView` and `PlayersWorldDominationView`

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/views/package-summary.svg]]

> For each view details, go to the [views](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/views/package-summary.html) javadoc

# 3. Changed properties
<a id="markdown-changed-properties" name="changed-properties"></a>

A drawback of Observer pattern in Java 8 is that you don't know which properties are changed. To address this problem, the [`ChangedProperty`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/enums/ChangedProperty.html) enum was created.

```java
public enum ChangedProperty {
    CARD,
    GAME_PHASE
}
```

Then, you call the `notifyObservers()` a bit differently

```java
// some changes in values

// if the card property was changed
setChanged();
notifyObservers(ChangedProperty.CARD);
```

And in Observer, update() method check for the changed property enum

```java
public class YourView implements Observer {
    @Override
    public void update(Observable o, Object arg) {
        ChangedProperty property = (ChangedProperty) arg;

        if (property != ChangedProperty.CARD) {
            return;
        }

        // functions to update the view
    }
}
```