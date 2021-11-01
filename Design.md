## Sequence Diagrams

### Starting the Game
![Starting the Game](https://user-images.githubusercontent.com/90481627/139604448-54431e2c-d32b-4114-ba7e-833241f37f58.png)

### Exiting the Game
![Exiting the Game](https://user-images.githubusercontent.com/90481627/139604444-e3ff4787-d54c-4b96-acc2-0ae35d125c11.png)

### Loading a Game
![Loading Game](https://user-images.githubusercontent.com/90481627/139604445-709315e4-72a4-4884-8d95-d42914944b4e.png)

### Buying Stock
![Buy Stock](https://user-images.githubusercontent.com/90481627/138797631-3064814c-0558-4b75-90f3-e9f4911d74eb.png)

### Founding a New Chain
![Founding a Chain](https://user-images.githubusercontent.com/90481627/139604687-f1c067da-1418-4e09-b9d5-09958fe7b789.png)


### Merging Chain
![Performing a Merge](https://user-images.githubusercontent.com/90481627/139604440-d77e90d2-578c-4bb8-a550-91cd22e67de8.png)

### Drawing a Tile
![Draw Tile](https://user-images.githubusercontent.com/90481627/139604443-3cfc05ba-d9d8-49ad-8bf4-6bdfce8731fe.png)

### Ending the Game
![Sequence End Game](https://user-images.githubusercontent.com/90481627/139604446-e542c968-2531-4a18-821b-8b488749bd92.png)

## UI Design

### Main Menu
![Acquire main menu ui](https://user-images.githubusercontent.com/35161318/139602933-4a4fabef-81b0-4d3b-adda-c840f5fc9faf.png)

### Game Board
![Acquire gameboard ui](https://user-images.githubusercontent.com/35161318/139603205-c429a7fc-7e59-45a5-ba22-0b83d0379787.png)

### Action Menus
These menus get swapped out in the action box depending on the current game state
![Acquire action menu ui](https://user-images.githubusercontent.com/35161318/139602921-44a72cfd-db9f-4b95-8094-2318ed1966fd.png)

## Implementation Class Diagram
![Class Diagram](https://user-images.githubusercontent.com/90481627/139604441-b624e042-a4f9-459c-88bd-77f6802816b4.png)

## Design Patterns
* Singleton Pattern - Loader class. There should only ever be one loader object. Since Loader doesn't have any fields that must be kept private, it is a good choice for Singleton.
* Facade Pattern - Game class. The Game class hides the game's logic from the menu classes and the App class.
* Iterator Pattern - HotelChain class. Each HotelChain objects has a list of tiles that need to be kept track of. We will implement the iterator interface in this class. 
