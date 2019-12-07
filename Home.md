# Welcome to the Battleship wiki!

## Current steps (iteration 3):

* game class
  * attritubes: player (Player object), computer (Computer object)
  * methods: initialize, set_up
* human_player class
  * attritubes: board (Board object), ships (Array)
  * methods: initialize, get_ready
* computer_player class
  * attritubes: board (Board object), remaining_guess (Array)
  * methods: initialize, get_ready

## class Game

### attritubes: 
  * a game object should have a HumanPlayer object and a ComputerPlayer object. the player and computer each have their own boards.

### methods:
  * Game methods should handle the phases of a battleship game (setup, taking turns, check if game is over, and outcome of game)
  * #initialize:
    * initialize - should instantiate the player and computer
  * #set_up:
    * set_up should just call the respective get_ready methods of the player and computer
      * this should result in the player's and computer's boards having ships on them. All of the work to place ships will be done in the Player and Computer classes, #set_up will simply invoke those methods
      * ```ruby
        def set_up
          computer.get_ready
          player.get_ready
        end
        ```

## class Human_Player

### attritubes: 
  * @board - Board object - containing his/her own ships
  * @ships - array of their Ship objects

### methods:
  * Player methods should handle choosing where to place ships, picking a coordinate to fire at the enemy, and having a coordinate (picked by the computer) fired at on their own board
  * #initialize - should instantiate the board
  * #get_ready:
    * print prompt with instructions
      * run for each ship in @ships:
        * loop: prompt for valid coodinates
          * capture user input
          * slice up into an array of coordinate keys
          * run valid_placement? on that array
          * if not: print feedback and restart loop
          * if valid: place ship and go to next ship in @ships

```ruby
  @ships.each do |ship|
  coordinates = gets.chomp
  
  array = []
  array << coordinates
  #validation loop
  board.place(ship, array)
```


```
~
```
