There are a lots of these fruit machine style games available on mobile platforms, and according to my wife they are very popular. Certainly she has several of them on her mobile phone.

![GoBandit Screenshot](https://github.com/ricktimmis/gobandit/raw/master/docs/screenshot1.png)


I figured that writing a game of that style would be fun, and would provide an opportunity to experiment with Go, and also the SDL2 ( Simple DirectMedia Layer ) giving the ability for multi platform deployment.

GoBandit implements a simple reel based fruit machine style game, initially populated with 3 reels, nudge buttons, a score board and a 'Go' button for operating the machine. However I have structure the code in an extensible way, using a few base structs and interfaces. I've tried hard to keep the code clean, and clear whilst incorporating good documentation to help newcomers get on board with the project.
One key aspect of this design, is the open sourcing of it. Keeping it simple, and uncomplicated, so that perhaps those with less coding experience can get involved and explore and contribute their first pull request.

Although not typically idiomatic, I have kept more initialisation functions and detail in main.go, so that the code their describes well what is getting configured, initialised. Also the games main loop is in main.go making it easy to see how the functions operate together to operate the game.

## A brief overview of the technical design.

GoBandit consists of the custom defined types; Tiles, Board, Score and Control. Each of these types has a number of associated functions. Both Control and Tiles implement Controller and Tileset interfaces respectively.

The main.go file initialises the main structures, and then passes pointer references to the Controller interface. The controller interface implements our control type, data structure and game play logic. 

Implementing in this way, via an interface, enables us to separate the control type from the implementation code. The beauty of this, is that main.go now becomes plug-able. We can instantiate any control code that we choose to write, provided it implements the functions defined in the controller interface, i.e spin(), nudge(), hold().

We take the same approach with Tiles and their respective TileSet interface, this enables us to have tiles that make up a Fruit Machine, but this could easily be a card game with 52 cards in the set, or a clone of some of the other popular apps that fit into this genre. Doing so is as easy as adding a new folder with a set of tile images in the “/resources/tile_images/” folder.

## Getting Involved

It is my hope the budding Gophers will want to experiment with the code base, and I actively want to encourage pull requests. There is ample opportunity to add multiple game themes, graphics and sound. Further to this the board is easily configurable for up to 8 columns and 8 rows, and the scoring rule sets use a rudimentary 'dependency injection' ( really its function passing ) making it easy to create 'rulesetsr to apply to the board.
The code base at the time of writing is at version 0.75, and there are plenty of FIXME issues on GitHub to get started with. 
Even if you don't want to contribute code, download it and try the game out, perhaps raise some GitHub issues for features or improvements that you'd like to see.