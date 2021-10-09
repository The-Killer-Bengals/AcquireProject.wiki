## Use Cases

### Starting the Game

| Actions by User                      | Actions by System                                                                                                                                   |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| 1) User opens program                |                                                                                                                                                     |
|                                      | 2) System prompts for how many people will play                                                                                                      |
| 3) User enters the number of players |                                                                                                                                                     |
|                                      | 4) System creates player accounts, gives each player $6,000, creates a blank game board, decides who goes first, gives each player 6 starting tiles |


### Buying Stock

| Actions by User                      | Actions by System                                                                                      |
|-----------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| 1.) User attempts to buy stock                      |                                                                                                                |
|                                                     | 2.) System brings up reference chart                                                                           |
|                                                     | 3.) System asks user which stock they want to buy                                                              |
| 4.) User specifies which stock they will buy        |                                                                                                                |
|                                                     | 5.) If request is valid and user has enough funds, System gives User requested stock                           |
|                                                     | 6.) If purchases this turn are less than 3 stocks, System requests if User would like to make another purchase |
| 7.) User answers in the affirmative or the negative |                                                                                                                |
|                                                     | 8.) If User answers in affirmative, System goes back to Step 2.)                                               |


### Founding a New Chain

| Actions By User                                  | Actions By System                                                              |
|----------------------------------------------------|---------------------------------------------------------------------------------|
| 1) User places tile next to one that is alone      |                                                                                 |
|                                                    | 2) Prompt user for choice of hotel chain from the chain choices still available |
| 3) User chooses a chain from the selection offered |                                                                                 |
|                                                    | 4) Put chain marker onto tile just played to mark the chain                     |
|                                                    | 5)System gives user a free stock of the hotel chain just made                   |     


### Drawing a Tile                                

| Actions by User                | Actions by System                  |
|--------------------------------|------------------------------------|
| 1) User requests to draw stock |                                    |
|                                | 2) System gives User an available random tile |
|                                | 3) System ends User's turn         |


### Ending the Game

| Actions by User                                       | Actions by System                                                                        |
|-------------------------------------------------------|------------------------------------------------------------------------------------------|
|                                                       | 1) System recognizes that User has at least 41 tiles                                     |
|                                                       | 2) System prompts User if they would like to end the game                                |
| 3) If User answers in the affirmative or the negative |                                                                                          |
|                                                       | 4) If User answered in the affirmative, end the game. If negative, System continues game |  


## Business Rules
| Business Rules                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------|
| 1) If a player places a tile that does not perform a merge, grow a chain, or found a chain no effect takes place. |
| 2) If multiple mergers would take place the two biggest are merged first.                                         |
| 3) If no moves are legal a player may discard their entire hand, draw 6 new tiles and continue their turn         |  
| 4) If a player has no money they continue to take their turn and must wait for a merge to make more money         |                                                                           