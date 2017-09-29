Source page : http://dept-info.labri.fr/ENSEIGNEMENT/edd/undead/game_8h.html
Go to this page for a detailed function documentation

This files describes the programming interface of a puzzle game, named 'Haunted Mirror'. More...
`#include <stdbool.h>`

Go to the [Source code](http://dept-info.labri.fr/ENSEIGNEMENT/edd/undead/game_8h_source.html) of this file


## Macros
`#define 	NB_POSSIBLE_FILLINGS   6`
 
`#define 	NB_DIR   4`


## Typedefs
`typedef enum content_e 	content`
 	possible contents of a square on the board. MIRROR stands for a mirror at +45 degrees (/), ANTIMIRROR at -45 degrees (\) (mnemonic is slash and antislash).
 
`typedef enum direction_e 	direction`
 	the fourth cardinal directions
 
`typedef struct game_s * 	game`
 	The structure pointer that stores the game.
 
`typedef const struct game_s * 	cgame`
 	The structure constant pointer that stores the game That means that it is not possible to modify the game using this pointer. See also: http://www.geeksforgeeks.org/const-qualifier-in-c/ See also this more technical discussion: http://stackoverflow.com/questions/8504411/typedef-pointer-const-weirdness. 


## Enumerations
 `enum  	content_e {
   **EMPTY, MIRROR, ANTIMIRROR, VAMPIRE,**
   **GHOST, ZOMBIE**
 }`


 possible contents of a square on the board. MIRROR stands for a mirror at +45 degrees (/), ANTIMIRROR at -45 degrees (\) (mnemonic is slash and antislash).
 
` enum  	direction_e { N, S, E, W }`
  	the fourth cardinal directions 


## Functions
**Version 1 of Game API**
`game 	new_game ()`
 	creates an empty game with all squares set to empty, all labels and the number of required monsters set to 0. More...
 
`game 	setup_new_game (int *labels[NB_DIR], content *board, int required_nb_ghosts, int required_nb_vampires, int required_nb_zombies)`
 	creates a game from a board description. It uses a given board possibly with its mirrors, and a list of labels.
 
`void 	add_mirror (game game, int dir, int col, int line)`
 	adds a mirror on the game board
 
`void 	set_required_nb_seen (game game, direction side, int pos, int value)`
 	sets the label of a game
 
`void 	set_required_nb_monsters (game game, content monster, int value)`
 	modifies the aimed number of a given monster on the board
 
`game 	copy_game (cgame g_src)`
 	Clone the game g_src.
 
`void 	delete_game (game g)`
 	Destroy the game and free allocated memory.
 
`int 	required_nb_seen (cgame game, direction side, int pos)`
 	return the label on the side of the board
 
`content 	get_content (cgame game, int col, int line)`
 	get the content of a square in the board
 
`int 	required_nb_monsters (cgame game, content monster)`
 	indicates the aimed number of a given monster on the board
 
`bool 	is_game_over (cgame g)`
 	Test if the game is over (that is the grid is filled according to the requirements).

`void 	restart_game (game g)`
 	Restart a game by cleaning monsters from the board.
 
`bool 	add_monster (game game, content monster, int col, int line)`
 	adds a monster on the game board. Can also be used to remove any monster by adding EMPTY. This function does not have effect on mirrors so it can be used safely in the course of the game.
 
`int 	current_nb_seen (cgame game, direction side, int pos)`
 	says how many monsters can be seen on the current game board 
 
`int 	current_nb_monsters (cgame game, content monster)`
 	counts the current number of monsters of a given type 