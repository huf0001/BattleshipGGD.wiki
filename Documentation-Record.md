Ideally, this page should be updated as documentatioon is managed or maintained.

***

# Src
## src/DeploymentController
* Controls the player and their actions during the deployment phase of the game
* Each method has been documented
## src/DiscoveryController
* This class controls the battling phase of the game.
* Each method has been documented
## src/EndingGameController
* Manages player interaction at the end of a game (win/loss)
* Each method has been documented
## src/GameController
* Manages user input and displays the current "state" the game is in.
* Each method has been documented
* The following methods have near identical comments:
    * CurrentState
    * ComputerPlayer
    * HumanPlayer
## src/GameLogic
* Basic framework of the game window and loading of resources
* Each method has been documented
## src/GameResources
* Loads different types of assets such as fonts, images and sounds into the game.
* The following methods lack comments:
    * LoadFonts
    * LoadSounds
    * LoadMusic
    * ShowLoadingScreen
    * PlaySwinGameIntro
    * ShowMessage
    * EndLoadingScreen
    * NewFont
    * NewImage
    * NewTransparentColorImage
    * NewTransparentColourImage
    * NewSound
    * NewMusic
    * FreeFonts
    * FreeImages
    * FreeMusic
    * FreeResources
## src/GameState
* Controls the actions and view currently displayed to the player.
* Is an _enum_
* Each method has been documented
## src/HighScoreController
* Displays high scores to the user within the menu.
* Each method has been documented
## src/MenuController
* Responsible for drawing and managing user interaction for menus in the game, such as the Main menu, settings menu and the game menu
* Each method has been documented
## src/UtilityFunctions
* Includes a number of utility methods for drawing and interacting with the mouse.
* The following methods lack comments:
    * AddExplosion
    * AddSplash
    * AddAnimation
    * UpdateAnimations
    * DrawAnimations
    * DrawAnimationSequence

***

# Model
## model/AIHardPlayer
* The AI will know directions of ships when it has found 2 ship tiles and will try to destroy ships it knows the directions of.
* If that ship is not destroyed, it will shoot the other way.
* If the ship is still not destroyed, it will know it has encountered multiple ships.
* The AI will try destroy all tiles around suspected ships.
* Each method has been documented.
## model/AIMediumPlayer
* The AI of a medium difficulty player. It will try and destroy ships by searching tiles around where they have landed a successful hit.
* Each method has been documented.
## model/AIOption
* Is an _enum_
* Each method has been documented.
## model/AIPlayer
* Basic AI for enemy players. Can randomly place ships, generate co-ordinates and fire at tiles.
* Each method has been documented.
## model/AttackResult
* Gives the result of a shot after it has been made (hit or miss)
* Each method has been documented.
## model/BattleShipsGame
* Adds two players to the game and ensures both have deployed all of their ships successfully before starting the game.
* Swaps turns between players
* Check if players have had their ships destroyed
* Each method has been documented.
## model/Direction
* Allows the change of orientation of a player's ships (horizontally or vertically)
* Is an _enum_
* Each method has been documented.
## model/ISeaGrid
* Defines the read-only interface of a grid.
* Allows each player to see their opponent's grid.
* Each method has been documented.
## model/Player
* An interactable player grid where ships can be previewed and deployed.
* The following methods lack comments:
    * RandomiseDeployment
    * Hits
    * IsDestroyed
## model/ResultOfAttack
* Is an _enum_
* Dictates the result of a player's attack (hit or miss)
* Each method has been documented.
## model/SeaGrid
* The ships are deployed onto the SeaGrid
* Viewable via ISeaGrid, which is a read-only version
* Each method has been documented.
## model/SeaGridAdapter
* Allows the change in sea grid view. Whenever a ship is presented, it changes the view into a sea tile instead of a ship tile.
* Each method has been documented.
## model/Ship
* Contains all necessary details about a ship.
    * Size
    * Number of hits taken
    * Location on grid
* The following methods lack comments:
    * Column
    * Direction
    * IsDestroyed
    * Hit
## model/ShipName
* Stores the names of each ship in the game.
* Each method has been documented.
## model/Tile
* A tile knows it's location on the grid, and if it has been shot at before
* Each method has been documented.
## model/TileView
* Displays values for a given tile.
* Is an _enum_
* Each method has been documented.
