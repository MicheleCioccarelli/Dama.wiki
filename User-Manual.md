This guide is for newcomers, it is about the rules of the game and how to use the program.

## General rules
The game is a 2-player game played on a 64-squares checkerboard, each player starts with 12 regular pieces: damine.

The objective of the game is to leave the enemy with nothing but despair, which can be achieved either by eating all of their pieces or making them type "resign", a command for resigning (more info about commands later).

The damina can only move diagonally by one square, and has to proceed forward. 
It's objective is to get to the other side of the board without dying and eating as many enemy damine as possible in the process.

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
All you have to do is type what the opponent should have done with "\*": if the enemy had to C5xB4, you type C5\*B4, then you put a space and your other move.

    C5*B4 F4-G5

This information and a commands list can be accessed at any time by typing "aiuto", the instructions are in italian though.
