LOAD AND SAVE MAP - ADAPTER PATTERN
---

# 1. Map types

There are 2 type of map that can be loaded into game:
* Domination map type, defined [here](https://github.com/huntertran/soen6441-riskgame/wiki/Map)
* Conquest map type, sample [here](http://www.windowsgames.co.uk/conquest_maps.html)

These 2 type of the map re-present a same structure when loaded into game. Just different in format.

## 1.1. Main differences

|            | Domination                              | Conquest                          |
|------------|-----------------------------------------|-----------------------------------|
| borders    | in separated part                       | in territory definition           |
| name       | don't have space and special characters | have space and special characters |
| continents | delimiter is comma                      | delimiter is equal mark           |

## 1.2. Choosing pattern

To address this problem, one could create new command to load `conquest` map type, and implement appropriate methods. But loading Domination map and Conquest map share a lot common methods. To reuse these method, we can use `Adapter Pattern` with a common default interface

# 2. Architectural

This diagram show the architectural of Map reader/writer functions

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/utils/map/package-summary.svg]]

## 2.1. [`MapReadable`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/utils/map/MapReadable.html) interface

[`MapReadable`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/utils/map/MapReadable.html) interface have all the common function implemented using `default` declaration
* `default void addBorders(int countryOrder, int... borderWithCountries)`
* `default void addContinent(String continentName, String continentValue, int... order)`
* `default void addCountry(int order, String name, int continentOrder, Coordinate coordinate)`
* `default boolean isStillInCurrentDataBlock(int currentLineIndex, List<String> lines)`
* `default List<String> readMapFile(String fileName)`

To read details of each function, go to the [`MapReadable`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/utils/map/MapReadable.html) interface

## 2.2. `ConquestMapReadable` and `DominationMapReadable` interface

These 2 interface extends the MapReadable interface, and declare functions to read/write to/from conquest and domination map.

## 2.3. [`MapReaderAdapter`](https://huntertran.github.io/soen6441-riskgame/javadocs/soen6441riskgame/utils/map/MapReaderAdapter.html) class

[[https://github.com/huntertran/soen6441-riskgame/blob/master/docs/javadocs/soen6441riskgame/utils/map/MapReaderAdapter.svg]]

This class implement both the `ConquestMapReadable` interface and `DominationMapReadable` interface, and work as a 2-ways adapter. User can load a conquest map, then save it as a domination map and vice versa.

# 3. Handle optional load/save map command

Originally, the `loadmap` and savemap `command` only accept 1 parameter: the path to domination map file.

To extend this function to accept conquest map type, I added another parameter at the end. The command sample as below:

```bash
# load conquest map
loadmap path_to_file -conquest

# save conquest map
savemap path_to_file -conquest
```

A simple `if-else` block in App.java check for this value, and convert to boolean `isConquestMapType` to feed the `MapController`.

[[out/Architectural Diagrams/ConquestMapCommandHandler/conquest_map_command_handler.svg]]