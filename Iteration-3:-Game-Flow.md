## Game Phase (iteration 3):

* game class
  * attritubes: player (Player object), computer (Computer object)
  * methods: initialize, set_up, **take_turn,** **game_over?,** **begin_game,** **report_winner**

## class Game

### methods:
  * Game methods should handle the phases of a battleship game (setup, taking turns, check if game is over, and outcome of game)
  * #start_game
  * #setup - call get_ready on human_player and computer_player
  * #take_turn - have human pick coordinate to fire on > check for game_over CPU fires on a coordinate of the human's > check game_over
  * #game_over? - tell you if all ships have been sunk for either CPU or player, report winner


### computer and human classes
  * send_fire - return a coordinate to send fire to opponent's board
  * receive_fire