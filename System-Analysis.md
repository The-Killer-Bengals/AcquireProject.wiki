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

| Actions By Actor                                   | Actions By System                                                              |
|----------------------------------------------------|---------------------------------------------------------------------------------|
| 1) User places tile next to one that is alone      |                                                                                 |
|                                                    | 2) Prompt user for choice of hotel chain from the chain choices still available |
| 3) User chooses a chain from the selection offered |                                                                                 |
|                                                    | 4) Put chain marker onto tile just played to mark the chain                     |
|                                                    | 5)System gives user a free stock of the hotel chain just made                   |       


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
|                                                                  | 7)
- If user decides to hold stock, the stock has no value until chain becomes active again.  
- If user decides to trade, they can get one stock of the chain the that acquired the old chain for two of the acquired chain.
- If user decides to sell, the bank pays the user amount based on reference table. |
|                                                                  | 8) System makes acquired chains available again                                                                                                                                                                                                                                                           |
