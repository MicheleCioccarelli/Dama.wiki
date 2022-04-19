Questa è una guida per chi non ha mai giocato a dama, ci sono le regole e come usare il programma

## Regole del gioco
La dama si gioca in due su una scacchiera, ogni giocatore inizia con 12 `damine`  

L'obiettivo del gioco è lasciare il nemico con niente a parte disperazione, ciò può essere fatto mangiando tutte le sue damine o facendogli scrivere `RESIGN` nella linea di comando  

La damina si può muovere in diagonale di una casella e non può voltarsi
La sua missione è arrivare dall'altra parte della scacchiera (senza morire e mangiando più nemici possibie) e diventare una `damona`


When a damina mercilessly murders one of it's enemies it advances by 2 squares instead of the usual 1.
Once it gets to the end it becomes a *damina on steroids*, a.k.a damone.

A damone can move in any direction it pleases and only cares about other damoni, meaning it cannot be eaten by normal damine

The game ends when one player resigns or has no moves left to make, the program is supposed to identify this condition on its own.

###   How to make moves
There are three types of moves: move, eat, and blow.

1.Move, as you may have guessed, is used when you want to move one of your pieces.
You just have to type the name of the square you are moving from and the one you want to move to, separated by "-"
(for example if you type A3-B4, the damina in column A row 3 will go in column B row 4)

    A3-B4

2.Eat, use this when you want to kill an enemy soldier, syntax is almost the same as for move: just use "x" instead of "-"

    A3xB4

3.Blow, this is for when your opponent is a fool and you want to remind them.

Blowing a piece allows you to snipe an enemy soldier who was slacking off and to make another move at the same time.

This means that if the opponent could have eaten one of your damine but didn't, you can "blow off the board" your opponent's piece which could have eaten one of yours.

For example if the enemy's damina in in C5 could have eaten your damina in B4, but your opponent decided to move another piece, you can kill his damina in C5, and make another move/eat move.
All you have to do is type what the opponent should have done with "\*": if the enemy had to C5xB4, you type C5\*B4, then you put a '_' and your other move.

    C5*B4_F4-G5

This information and a commands list can be accessed at any time by typing "aiuto", the instructions are in italian though.
