### Function 1: Download App

A user should be able to download the app.

### Function 2: Update App

A user should be notified of new releases and be able to update the app.

### Function 3: Register Account

A user should be able to register a new account.

### Function 4: Login / Logout

A user should be able to login / logout of their account.

Dependencies: Everything that requires authentication.

### Function 5: Player Creation

A user should be able to create a character.

### Function 6: Player Progression

A user should be able to progress their character through levels.
More Info: User progression will happen in a number of ways:
1. player levels: players will level up as they earn experience from defeating enemies
2. player resources:
   1. players will earn money as they defeat enemies
   2. players will earn new items as they defeat enemies to improve their character
   3. players will be able to customize their character as they progress to tailor to their play style (e.g. class, skills)
      1. these customizations will be for purchase with money earned in-game

_The above description was added due to comment on line 3 of the comment sheet_

Dependencies: Battles (FR9)

### Function 7: Interactive Map View

User should be able to see an AR map which serves as the main map screen of the game.

Dependencies: Battles (FR9)

### Function 8: Interactive Map Objects

There should be objects on the map (enemies, items, etc.) that the user can interact with

### Function 9: Battles

A user should be able to find enemies on the map and start encounters with them. Battles should be turn 
       based and end in either the player being defeated or the enemy being defeated.
    
If a character is defeated, they will lose a portion of their gold (amount undecided), and they must use potion items to restore their health

_Description was added due to comment on line 5 of the comment sheet_

### Function 10: Rewards

Upon defeating an opponent, a player should receive rewards from the encounter.

Dependencies: Progression (FR6), Inventory and Items (FR11)

### Function 11: Inventory and Items

An inventory of items gathered by the player (data stored on server backend and frontend method for displaying player's inventory)

### Function 12: Server

A server for storing information on players, login authentication, game world hosting.

### Function 13: Abilities

The player's character will gain abilities by leveling up, which can be chosen and taken into battles to be used against enemies. Abilities will serve special functions such as dealing different types of damage, protecting the player, or restoring health.

Dependencies: Progression (FR6), Battles (FR9)

### Future Function:

Multiplayer where you can see a friend near your character. 