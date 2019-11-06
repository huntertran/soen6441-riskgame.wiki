**<span style="text-decoration:underline;">CONCORDIA UNIVERSITY</span>**

**<span style="text-decoration:underline;">DEPARTMENT OF</span>**

**<span style="text-decoration:underline;">COMPUTER SCIENCE AND SOFTWARE ENGINEERING  </span>**

**SOEN 6441: Advanced Programming Practices**

**Fall 2019**

**Project **

**Risk Domination Game**

**(Build 2)**

**<span style="text-decoration:underline;">Architectural Design Document  </span>**

**<span style="text-decoration:underline;">Team Name: Group_U_I  </span>**


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>ID</strong>
   </td>
  </tr>
  <tr>
   <td>Van Tuan Tran
   </td>
   <td>40124288
   </td>
  </tr>
  <tr>
   <td>Benjamin Osei Asante
   </td>
   <td>40080998
   </td>
  </tr>
  <tr>
   <td>Tejinder Singh
   </td>
   <td>40114377
   </td>
  </tr>
  <tr>
   <td>Bharti Saini
   </td>
   <td>40089008
   </td>
  </tr>
  <tr>
   <td>Roger Madhu
   </td>
   <td>40076461
   </td>
  </tr>
</table>




**Refactoring**

As we are developing the game in iterative development model. Refactoring was done on the basis of notes documented during the demonstration of build 1. Some other refactoring issues was also identified during the analysis of build 2 in our weekly team meeting, which was to minimize copulation between classes and increase modularity. Some of the major refactoring which has taken place are as follows:



1. Overall system structure (Folder organization)
2. Command line input object model creation
3. Implementation of better exception handling methods
4. Separation of objects
5. Improved validation for maps
6. Improved map creation model

<span style="text-decoration:underline;">Overall system structure (Folder organization)</span>

In respect to build 1, our folder structure was organized more separately, for example, the folder “commands” containing the files “GameCommands.java” and “MapEditorCommands.java” was in separate folder which has been taken inside the “Controllers” folder due to the corelation of tasks between the two.

<span style="text-decoration:underline;">Command line input object model creation</span>

We have changed the traditional command parser from build 1 to object creation parser. Now all command line inputs are converted into command model object which is fed to our game and the game interprets it as necessary.

<span style="text-decoration:underline;">Implementation of better exception handling methods</span>

We have reviewed the scope of our game and implemented enhanced exception handling, for example, the inputs are now tested where necessary for integer, double, string, wrong input. If the program finds an error in the input or the game, it handles it by separated handler for NullPointerException, NumberFormatException, InvalidInputException, etc.

<span style="text-decoration:underline;">Separation of objects</span>

The singleton object GameBoard has been separated into GameBoardMap, GameBoardPlayer, Resettable. The Country, Player, Continent has also been refactored as was necessary to segregate classes and improve modularity.

<span style="text-decoration:underline;">Improved validation for maps</span>

The map tree validation methods has been improved as noted in build 1 demo. Now the map validator contains additional validation criteria to ensure proper working of the system.

<span style="text-decoration:underline;">Improved map creation model</span>

The map creation model which generates the map file has been improved as per notes from build 1 demo. Additional information has been removed from the map file.

All the refactoring was done on files which are associated with test cases. We also have automatic test suite setup in our github repository ensuring every push does not break the codebase.
