**********************************************Welcome to the Ex2-4 wiki!*************************************************

******Ex4- About the Game:******

GeoBox class:
represents the obstacles on the GameBoard and as a field object represents the board's layout.

Game class:
holds lists of all the game pieces: fruits, packmans, ghosts and obstacles.

GameBoard class:
holds all the game sets played by the player and keeps an updated log.

Play class:
where the actual game takes place.
the class updates all the game pieces' location according to their speed and direction, 
as well as hold the score of the player, time left to play, number of times player went out of bounds etc.

game play:
for every move the player do, the other game pieces do too.
first a new Play object is created, the players' ids are inserted and the game is set to start.
every time rotate(degree) method is called, it means the player made a move to advance in the direction of degree.
as a result, rotate calls for a method named move() and start a series of methods, 
each changing or testing the other game pieces in accordance to the player advance.
move() actually change the player's location in the direction specified, then run a string of tests to:
1. check if the player is in the position to eat any fruit.
2. check if player is in the position to eat any packman.
3. check if any ghost is in the position to eat the player.
4. check if player is in the board's bounds or in any of the obstacles.
then updates the play statistics accordingly.
move then calls method run().
run() first advance all the ghosts on the board in the direction of the new location of the player.
then move each packman toward it's closest fruit.

when the game is over(when all fruits were eaten or when time runs out) a report is sent to the server
containing the players' ids, the map id, game score and log time.

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

******player-algorithm:******

1. determine whether the game has obstacles or not.
2. if the game has no obstacles the player simply eats whatever is closest to its location.
3. if the game has obstacles:
  3.1. we make a list of all the obstacles and use their LatLonAlt to generate a list of same locations for the player to 
       move between them.
  3.2. we assign each element on the list a number telling us how many points away is it from a target.
  3.3. we make the algorithm search the closest point in the list to the player, that is also he one closest to a fruit
       and also the player can reach in a straight line with no problem.
       and then create a path by always searching for the next point that is in direct line to the previous point, and 
       that is closer to a fruit than the previous


**classes and methods:**

PlayerAlgo class:

private ArrayList SafePoints;
private Path;

public PlayerAlgo(obstacles);      //create the SafePoints list from the obstacles list
public assignDistance( fruits);    // assign all the safe points a number according to the fruits list.
public CreatePath(Packman player); //create a path according to the players location.


////////////////////////////////////////////
Node class:

private LatLonAlt location;
private int close2fruit;

the class represents a safe point for the player to use.