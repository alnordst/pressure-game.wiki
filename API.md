# Overview

## Base URL
http://alnordst.tplinkdns.com:3000/

# Endpoints

## GETs
All GET requests require no authentication.

### /players
List all players.
Returns array of [player objects](#player-object).

### /player/:id
Get player by id.
Returns a [player object](#player-object).

### /games
List all games.
Returns array of [game objects](#game-object).

### /games/:id
Get game by id with computed board.
Returns a [game object](#game-object) with computed [board](#board).

### /maps
List all maps.
Returns array of [map objects](#map-object).

### /map/:name
Get map by name with computed board.
Returns a [map object](#map-object) with computed [board](#board).

### /games-with-player/:id
Get list of games in which specified player is a participant.
Returns array of [game objects](#game-object).

### /player-from-discord-id/:id
Get player by discord id.
Returns a [player object](#player-object)

## POSTs
All POST requests are authenticated with bearer token against Discord’s OAuth2. Include in header:
```
Authorization: Bearer <client token>
```

### /find-game
Engage in matchmaking system to find a game. Starts a game if a match can be found, otherwise posts a challenge for another player to later matchmake with.
##### Request Body
Field | Data Type | Description
--- | --- | ---
map | string (optional) | Name of map user wishes to play on. If omitted, a random map will be chosen.
password | string (optional) | A password is used to do ‘private’ matchmaking. To connect to a passworded challenge, the user must provide the same password when finding a game.
strict | bool (number) (optional, default 0) | Specify if game should be in strict mode. In strict mode, users cannot undo moves.
##### Responses
Code | Payload | Expectation
---- | ------- | -----------
200 | [game object](#game-object) with computed [board](#board) | Match was found, game was started, returns initial game state.
204 | | Challenge was issued
400 | ‘Duplicate challenge’ | User has already submitted a challenge that looks like this one.

### /move
Make a move in a game.
##### Request Body
Field | Data Type | Description
--- | --- | ---
game | number | Game id.
from | [heading](heading) | Heading of square to move from.
to | [heading](heading) | Heading of square to move to.
##### Responses
Code | Payload | Expectation
---- | ------- | -----------
200 | [game object](#game-object) with computed [board](#board) | Move submitted successfully. Returns new game state.
400 | ‘Invalid move.’ | Move submitted is not valid.
401 | | Forbidden. User is not a participant in the game, it is not their turn, or the game is already over.
404 | | Game not found.

### /undo
Undo a move in a game. Game must not be strict.
##### Request Body
Field | Data Type | Description
--- | --- | ---
game | number | Game id.
##### Responses
Code | Payload | Expectation
---- | ------- | -----------
200 | [game object](#game-object) with computed [board](#board) | Move undone successfully. Returns new game state.
401 | | User is not a participant in the game.
403 | | Game is strict, over, or a move has not been made yet.
404 | | Game not found.

### /concede
Concede the game.
##### Request Body
Field | Data Type | Description
--- | --- | ---
game | number | Game id.
##### Responses
Code | Payload | Expectation
---- | ------- | -----------
200 | | Game successfully conceded.
401 | | User is not a participant in the game.
403 | | Game is already over.
404 | | Game not found.

### /offer-draw
Offers a draw in current game. If both players offer a draw, the game is ended with a draw.
##### Request Body
Field | Data Type | Description
--- | --- | ---
game | number | Game id.
##### Responses
Code | Payload | Expectation
---- | ------- | -----------
200 | | Opponent had already offered a draw, the game is ended with a draw.
204 | | Draw successfully offered.
404 | | Game not found.

### /submit-map
Submit a map for others to play on. Map must not share a name with any existing maps.
##### Request Body
Field | Data Type | Description
--- | --- | ---
map | Partial [map object](#map-object)) | Include name, ranks, files, units, and terrain.
##### Responses
Code | Payload | Expectation
---- | ------- | -----------
200 | | Map submitted successfully.
400 | ‘There is already a map with that name.’ | Map name is not unique.
400 | ‘Invalid map’ | Map did not pass validation.

### /update-settings
Update user settings.
##### Request Body
Field | Data Type | Description
--- | --- | ---
settings | [settings object](#settings-object) |
##### Responses
Code | Payload | Expectation
---- | ------- | -----------
200 | | Settings updated successfully.
400 | | Failed to update settings, probably a malformed settings object.

# Data Types

### Player Object
A player's profile and user settings.
Field | Data Type | Description
----- | --------- | -----------
id | number | internal database key
discord_id | string | Discord user id (stored as a string to avoid rounding)
username | string | Discord username
discord_notifications | bool (number) | setting for the Discord bot, it will ping user for events if true

### Game Object
Combination of game data, map data, and data from the game's latest state.
Field | Data Type | Description
----- | --------- | -----------
id | number | internal database key
red_player_id | number | id of player set to red in this game
red_player | string | username of player set to red in this game
blue_player_id | number | id of player set to blue in this game
blue_player | string | username of player set to blue in this game
to_move | string | possible values are 'red', and 'blue' - indicates which player's turn it is to move
strict | bool (number) | in a strict game, undo actions are not allowed
is_complete | bool (number) | true if game has ended
winner | string | possible values are null, 'red', and 'blue' - indicates winner if game is over
moves_taken | number | number of board states in this game's history - starts at one for the initial state
last_state_id | number | internal database key for the most recent state of this game
last_move_ts | timestamp | timestamp of last state created for this game
units | [Unit String](#unit-string) | unit positions for the most recent state of this game
map_id | number | id of map this game is played on
map_name | string | name of map this game is played on
terrain | [Terrain String](#terrain-string) | terrain tile layout according to this game's map
ranks | number | number of ranks (rows) in this game's map
files | number | number of files (columns) in this game's map

### Map Object
Field | Data Type | Description
----- | --------- | -----------
id | number | internal database key
map_name | string | unique map name
ranks | number | number of ranks (rows) in map
files | number | number of files (columns) in map
terrain | [Terrain String](#terrain-string) | terrain tile layout
units | [Unit String](#unit-string) | initial unit layout for map
creator_id | number | id of player who submitted map

### Settings Object

### Board
The board is a matrix of objects representing squares of the board, where `board[i][j]` retrieves the square at the *i-th* row from the top and the *j-th* column from the left.
##### Square
Field | Data Type | Description
----- | --------- | -----------
terrain | object | [see below](#terrain)
unit | object | [see below](#unit)
heading | [heading](#heading) | heading for this square
threat | object | [see below](#threat)
defense | number | cumulative defense modifier for a unit on this square
availableMoves | array of [headings](#heading) | headings of squares that this unit can legally move to
threatenedBy | object | [see below](#threatenedBy)

##### Terrain
Field | Data Type | Description
----- | --------- | -----------
name | string | name of terrain square, should inform the look of the square
type | string | type of the terrain square, should inform behavior
passable | bool | true if the terrain can be occupied by a unit
obstructs | bool | true if the terrain obstructs sniper threat lines

##### Unit
Field | Data Type | Description
----- | --------- | -----------
type | string | unit type
team | string | indicates which team the unit belongs to: 'red' or 'blue'
threatens | array | array of headings of squares that this unit threatens

##### Threat
Field | Data Type | Description
----- | --------- | -----------
red | number | amount of threat imposed by red units on this square
blue | number | amount of threat imposed by blue units on this square

##### ThreatenedBy
Field | Data Type | Description
----- | --------- | -----------
red | array | array of headings of red units that threaten this square
blue | array | array of headings of blue units that threaten this square

### Unit String
A string with each character representing a square of the board. Squares are covered left to right, top to bottom:
```
abc
def  =>  'abcdefghi'
ghi
```
##### Unit String Key
Character | Type | Team
--------- | ---- | ----
A | artillery | red
a | artillery | blue
C | command | red
c | command | blue
I | infantry | red
i | infantry | blue
S | sniper | red
s | sniper | blue
T | tank | red
t | tank | blue

### Terrain String
A string with each character representing a square of the board. Squares are covered left to right, top to bottom:
```
abc
def  =>  'abcdefghi'
ghi
```
##### Terrain String Key
Character | Name | Type
--------- | ---- | ----
p | plains | standard
f | forest | protected
r | road | exposed
m | mountain | impassable

### Heading
Represents a square of the board, a string structured as `<character><number>` ex: `b5`. Character case is ignored, `c5` and `C5` are equivalent. The character represents the file (column) starting from the left at `a` and the number represents the rank (row) starting from the bottom at 1.
```
3 | a3 b3 c3
2 | a2 b2 c2
1 | a1 b1 c1
------------
  | a  b  c 
```
