- [x] 1. #send_fire and #receive_fire in human_player and computer_player
- [ ] 2. make game class
- [ ] 3. #setup in game
- [ ] 4. #game_over?
- [ ] 5. #take_turn
- [ ] 6. #run_game


## Game Phase (iteration 3):

* game class
  * attritubes: player (Player object), computer (Computer object)
  * methods: initialize, set_up, **take_turn,** **game_over?,** **run_game,**

## Game class

### methods:
  * Game methods should handle the phases of a battleship game (setup, taking turns, check if game is over, and outcome of game)
  * #run_game - call setup once on CPU and human player, loop: take_turn(human) -> game_over? -> take_turn(CPU) -> game_over?
    * once loop is broken, report winner
    * ```ruby
      until game is over
        take_turn(player)
        break if game is over
        take_turn(CPU)
      ```
  * #setup - call get_ready on human_player and computer_player
  * #take_turn - take (player) parameter, call send_fire on player (can be CPU or human)
  * #game_over? - tell you if all ships have been sunk for either CPU or player, report winner


### computer and human classes
  * #send_fire - return a validated coordinate (to fire at opponent's board)
  * #receive_fire - call fire_upon on the cell referenced by the given coordinate