# Dodge or die 

### You want to live? Better dodge that object falling down on you!

This mobile game is played by two users at the same time.
There are three columns, where on player places a heavy object, and the other player places his character.

* Two roles
  * Dodger
  * Killer

If both players are ready, the heavy object falls down..
* Heavy object hits 
  * Players don't switch sides
  * Player with heavy object gets two points
  * Sides remain the same until the heavy object misses the character
* Heavy object misses character
  * Players switch sides and character gets one point
  * Previous character now places the heavy object

The game continues until one player has reached exactly 15 points
If one player reaches more than 15 points, he gets -5 points.



# Technical information

* Socket.io including express.js for data exchange between player devices and server instance
* Game stores difference between points of each game in a database with the two usernames (nedb)
  * Own points and points of opponent are shown during the match
  * All scores can be viewed after every match
* Objects are DOM-elements
* Implementation in Typescript
* CSS-Framework -> W3.CSS