

## Use Cases

### Starting the Game

| Actions by User                                                 | Actions by Program                                                                                                                                  |
|-----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| 1) User opens program and selects "Start Game"                  |                                                                                                                                                     |
|                                                                 | 2) System checks if there is already a saved game. If there is, ask the user if they want to open it. If there isn't, go to step (5).               |
| 3) User selects "Yes"/"No" whether they want to play saved game |                                                                                                                                                     |
|                                                                 | 4) If "Yes", load the game. If "No", go to step (5).                                                                                                |
|                                                                 | 5) System prompts for how many people will play.                                                                                                    |
| 6) User enters the number of players                            |                                                                                                                                                     |
|                                                                 | 7) System creates player accounts, gives each player $6,000, creates a blank game board, decides who goes first, gives each player 6 starting tiles |


### Exiting the Game

| Actions by User                | Actions by System                                       |
|--------------------------------|---------------------------------------------------------|
| 1) User requests to exit game |                                                         |
|                                | 2) System asks if they want to save the game            |
| 3) User responds "Yes"/"No"    |                                                         |
|                                | 4) If the user wants to save, the system saves the game |
|                                | 5) System exits                                         |

### Loading a Game

| Actions by User                           | Actions by System                                               |
|-------------------------------------------|-----------------------------------------------------------------|
| 1) User selects the option to load a game |                                                                 |
|                                           | 2) System loads the state of the game since the last use case.  |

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

| Actions By Actor                                   | Actions By System                                                              |
|----------------------------------------------------|---------------------------------------------------------------------------------|
| 1) User places tile next to one that is alone      |                                                                                 |
|                                                    | 2) Prompt user for choice of hotel chain from the chain choices still available |
| 3) User chooses a chain from the selection offered |                                                                                 |
|                                                    | 4) Put chain marker onto tile just played to mark the chain                     |
|                                                    | 5)System gives user a free stock of the hotel chain just made                   |                             


### Merging Chain(s)

| Actions By Actor                                                 | Actions By System                                                                                                                                                                                                                                                                                       |
|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1) A user places a tile that connects two or more hotel chain(s) |                                                                                                                                                                                                                                                                                                          |
|                                                                  | 2) System decides which chain is acquired                                                                                                                                                                                                                                                                 |
|                                                                  | 3) System determines who the primary and secondary shareholders are                                                                                                                                                                                                                                      |
|                                                                  | 4) Pay out primary and secondary shareholders                                                                                                                                                                                                                                                            |
|                                                                  | 5) Asks shareholders whether they want to hold, trade or sell stocks.  Show reference chart and calculate how much money they gain by selling                                                                                                                                                            |
| 6) Player decides what they want to do                           |                                                                                                                                                                                                                                                                                                          |
|                                                                  | 7) If user decides to hold stock, the stock has no value until chain becomes active again.   
|                                                                  |   If user decides to trade, they can get one stock of the chain the that acquired the old chain for two of the acquired chain. 
|                                                                  |   If user decides to sell, the bank pays the user amount based on reference table. |
|                                                                  | 8) System makes acquired chains available again                                                                                                                                                                                                                                                           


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

## Use Case Diagram
![UseCase1](https://user-images.githubusercontent.com/90481627/137667090-aaff5b8c-d3ce-47b1-9f23-22ec2e1c1799.png)
![Buy Stock](https://user-images.githubusercontent.com/90481627/138797631-3064814c-0558-4b75-90f3-e9f4911d74eb.png)
