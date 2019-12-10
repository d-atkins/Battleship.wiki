- [x] 1. #send_fire and #receive_fire in human_player and computer_player
- [x] 2. make game class
- [x] 3. #setup in game
- [ ] 4. #take_turn
- [ ] 5. #print_boards - call computer.print_board and human.print_board
- [ ] 6. #game_over?
- [ ] 7. #run_game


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
        take_turn(player, CPU)
        break if game is over
        take_turn(CPU, player)
      ```
  * **#setup** - call get_ready on human_player and computer_player
  * **#take_turn** (attacker, defender) - invoke send_fire on attacker, invoke receive_fire on defender
    ```ruby
    coordinate = player.send_fire
    defender.receive_fire(coordinate)
    ```
    
  * **#game_over?** - tell you if all ships have been sunk for either CPU or player, report winner
    ```ruby
    if player.ships.all?{ |ship| ship.sunk?} 
      puts "I won!"
      return true
    end
    if computer.ships.all? { |ship| ship.sunk? }
      puts "You won!"
      return true
    end
    false
    ```

### computer and human classes
  * #send_fire - return a validated coordinate (to fire at opponent's board)
  * #receive_fire - call fire_upon on the cell referenced by the given coordinate