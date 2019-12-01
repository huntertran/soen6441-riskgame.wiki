PLAYER STRATEGY - STRATEGY PATTERN
---

<!-- TOC -->

- [1. Rules](#1-rules)
- [2. Implementation](#2-implementation)
    - [2.1. Strategy Interface](#21-strategy-interface)
    - [2.2. The Cheater Strategy](#22-the-cheater-strategy)
    - [2.3. StrategyName enum](#23-strategyname-enum)

<!-- /TOC -->

# 1. Rules
<a id="markdown-rules" name="rules"></a>

You can find the rule for each strategy inside the javadoc

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/models/strategies/package-summary.svg]]

# 2. Implementation
<a id="markdown-implementation" name="implementation"></a>

The player's strategy implementation, of course, use the `Strategy Pattern`

## 2.1. Strategy Interface
<a id="markdown-strategy-interface" name="strategy-interface"></a>

For each turn, a player has to do 4 things:
1. Exchange Cards
2. Reinforce
3. Attack
4. Fortify

To simulate a player, the [`Strategy`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/Strategy.html) interface register many actions, with some default method:
- [`reinforce(Country countryToReinforce, int numberOfArmies)`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/Strategy.html#reinforce-soen6441riskgame.models.Country-int-)
- [`attack(Country attackingCountry, Country defendingCountry, int numberOfDice)`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/Strategy.html#attack-soen6441riskgame.models.Country-soen6441riskgame.models.Country-int-)
- [`attackEnd()`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/Strategy.html#attackEnd--)
- [`attackMove(int army)`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/Strategy.html#attackMove-int-)
- [`exchangeCards(Player player)`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/Strategy.html#exchangeCards-soen6441riskgame.models.Player-)
- [`fortify(Country fromCountry, Country toCountry, int armiesAmount)`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/Strategy.html#fortify-soen6441riskgame.models.Country-soen6441riskgame.models.Country-int-)
- [`fortifyNone()`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/Strategy.html#fortifyNone--)

Each strategy has a different implementation of `reinforce`, `attack` and `fortify` (except for [`Cheater`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/CheaterStrategy.html) strategy). If you break the code to even smaller pieces, you can see that all the strategies have the same actions. The only difference is the target countries and the number of armies for each command. So choosing the corresponding country and calculate the number of armies are the things we need to implement.

To generalize the common part, I use the `default` methods on interface. You can read more about the default method in interface [here](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html).

## 2.2. The Cheater Strategy
<a id="markdown-the-cheater-strategy" name="the-cheater-strategy"></a>

The [Cheater](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/models/strategies/CheaterStrategy.html) strategy don't even care about picking one country to do its actions. That's why its implementation is a bit different than the others.

The tricky one is populating all the country to reinforce or fortify, which is extracted into 2 methods: `getFortifyFromCountry` and `getCountriesToFortify`

## 2.3. StrategyName enum
<a id="markdown-strategyname-enum" name="strategyname-enum"></a>

You can read more about StrategyName enum in the architectural document of [Tournament mode](./System-Architectural_Tournament-mode#22-strategy-names)