## Acceptance Tests

### Starting the Game

**Given:** The "Start Game" button has been clicked\
**And:** 4 people want to play a new game\
**When:** The players ask for a 4 person game\
**Then:** The computer creates 4 player accounts and gives each one $6,000

### Saving the Game

**Given:** The "Save Game" button has been clicked\
**When:** The player(s) chooses the option of saving the newest game\
**Then:** The previous game file is overwritten with the newest game state 

### Exiting the Game 

**Given** The "Save Game" button has not been clicked\
**When:** The "Exit" button is clicked\
**Then:** The system exits without saving

### Loading a Saved Game

**Given:** The players have loaded the program and have selected "Start Game"\
**When:** The players click on "Load Saved Game"\
**Then:** The system loads the saved game state

### Buying Stock

**Given:** The SACKSON Chain is of size 10 and player 2 has $4,000\
**When:** Player 2 buys 2 stock in SACKSON\
**Then:** Player 2 is charged $1,200 and receives 2 stock in SACKSON\
\
**Given:** The CONTINENTAL chain is of size 35 and player 3 has $300\
**When:** Player 3 buys 1 stock in CONTINENTAL\
**Then:** The computer voids the transaction and player 3 is charged nothing and player 3 receives no stock

### Founding a New Chain

**Given:** There is a tile on space A2 and there are no tiles next to A2\
**When:** Player 1 places a tile on A3 and chooses to found the FESTIVAL chain\
**Then:** The computer places the FESTIVAL chain tile on A2 and A3 and player 1 receives 1 stock in the FESTIVAL chain 

### Merging Chains

**Given:** The FESTIVAL chain is of size 4 and the IMPERIAL chain is of size 10\
**When:** Player 5 places C3 which connects the FESTIVAL and IMPERIAL\
**Then:** The IMPERIAL chain acquires the FESTIVAL chain\
\
**Given:** The FESTIVAL chain is of size 4, the IMPERIAL chain is of size 10, and the AMERICAN chain is of size 15\
**When:** Player 2 places A4 which connects all three chains\
**Then:** AMERICAN acquires IMPERIAL and then acquires FESTIVAL\
\
**Given:** Player 1 has 5 stock in the TOWER chain, and player 3 has 4 stock, and no other players have stock in the TOWER chain and the TOWER chain is of size 10\
**When:** TOWER is acquired by AMERICAN\
**Then:** Player 1 receives $8,000 primary shareholders bonus, and Player 3 receives $4,000 secondary shareholders bonus\
\
**Given:** FESTIVAL is being acquired by AMERICAN and Player 1 has 4 FESTIVAL stock\
**When:** Player 1 chooses to trade all their FESTIVAL stock for AMERICAN\
**Then:** Player 1 receives 2 stock of AMERICAN\
\
**Given:** TOWER, size 4, is being acquired by IMPERIAL and Player 4 has 3 TOWER stock\
**When:** Player 4 decides to sell their stock\
**Then:** Player 4 receives $1800 (3 X 600)\

### Drawing a Tile

**Given:** There are still tiles left to give out\
**When:** Player would like to draw a tile\
**Then:** The player is given a random tile out of those remaining

### Ending the Game

**Given:** Player 3 has 41 tiles controlled\
**When:** Player 3 would like to end the game\
**Then:** The computer ends the game\
\
**Given:** Player 3 has 41 tiles controlled\
**When:** Player 3 would not like to end the game\
**Then:** The computer does continues the game

