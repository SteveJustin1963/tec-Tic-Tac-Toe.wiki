under construction

## How to create a 3x3 array in MINT:
- Use the MINT array command to create an array.
- Use arithmetic to calculate the index into the array from the X and Y coordinates.
- Access the array using the calculated index as you would with a one-dimensional array.
- Here is an example of how to calculate the index:

```
RowLength = 3
Index = Y * RowLength + X

\ ( x y -- i ) calculate index
:A 3 * + ; 
```
The command A multiplies the Y value by 3 and then adds X.

With the calculated index, you can access the array as you would with a one-dimensional array. For example, to set the value at position (1, 2) in the array:

```
1 2 A   \ calculate index
42 !    \ set value at calculated index
```
This sets the value at position (1, 2) to 42 in the array.


## playing with some code
```
:C \[ 0 0 0 0 0 0 0 0 0 ] b! ; \\clear-board, 
:  0 board@ 0= " " .
  0 board@ 1= "X" .
  0 board@ 2= "O" .
  1 board@ 3= " " .
  1 board@ 4= "X" .
  1 board@ 5= "O" .
  2 board@ 6= " " .
  2 board@ 7= "X" .
  2 board@ 8= "O" .
; \\ print-board 

```


\\\\\\\\\\\\\\\\\\\\\\

```
variable board 3 3 matrix
variable current-player
: init-board 0 board 9 cells erase ;
: print-board
  ." Tic Tac Toe Board:" cr
  ." ---------------" cr
  board 3 3 matrix do
    i 3 mod 0= if ." |" then
    i cell+ @ case
      0 of ."  " endof
      1 of ." X" endof
      2 of ." O" endof
    endcase
    i 3 mod 2= if ." |" cr ." ---------------" cr then
  loop ;
: player-move
  ." Enter your move (1-9): " accept parse-number dup 1- 3 /mod swap 3 * swap 1- 2 * + current-player !
  current-player @ board +! 1 ;
: computer-move
  board 3 3 matrix do
    i cell+ @ 0= if
      i cell+ 1 = if 1 i cell+ ! current-player @ swap 1+ current-player ! exit then
      i cell+ 3 = if 1 i cell+ ! current-player @ swap 3+ current-player ! exit then
      i = if 1 i cell+ ! current-player @ swap 4+ current-player ! exit then
    endif
  loop
  board 9 cells 0 count begin dup while dup 1- 3 /mod swap 3 * swap 1- 2 * + 0= until swap 1+ current-player ! ;
: check-winner ( -- flag )
  board 3 3 matrix do
    i 3 mod 0= if
      i cell+ @ i cell+ 1+ @ i cell+ 2+ @ and and if true exit then
      i cell+ @ i cell+ 3+ @ i cell+ 6+ @ and and if true exit then
    endif
  loop false ;
: tic-tac-toe
  init-board
  0 current-player !
  begin
    print-board
    current-player @ 1 = if player-move else computer-move then
    check-winner if ." Game over. " current-player @ 1+ .s ." wins!" cr exit then
    board 9 cells 0 count 9 = if ." Game over. It's a tie!" cr exit then
  again ;
```
\\\\\\\\\\\
 
```
variable b 3 3 matrix  \\ already done in I
: s ." >1 2 3" cr ." >4 5 6" cr ." >7 8 9" cr ;  \\mint  :S 1 2 3 ... \$ 4 5 6 ... \$ 7 8 9 ...\$ ;
: i b 9 fill ;  	\\mint :I \[123456789] 'b! ;
: p b swap ! s ;	\\mint :P b@ $ 			
: c b random 9 mod @ 0= if c else b @ 0= if c then loop b swap ! s ;
: w b 3 3 matrix-do dup 2 + 1 + = if true exit then i cell+ @ case 0 of false endof 1 of true endof 2 of true endof endcase loop false ;
: g i p begin s w if ." Game over. " b @ 2 = if ." You win!" else ." Computer wins." then cr exit then b matrix-count 9 = if ." Game over. Tie." cr exit then c repeat ;
```


This version uses shorter variable names (b instead of board, s instead of send-board, i instead of init-board, p instead of player-move, c instead of computer-move, w instead of check-win, and g instead of game-loop). It also uses a more concise syntax for defining functions, and removes unnecessary spaces and line breaks.

The s function outputs the game board to the serial terminal in ASCII format. The i function initializes the board to all zeros. The p function prompts the player to enter a number from 1 to 9 corresponding to the location on the board, and updates the board accordingly. The c function generates a random move for the computer and updates the board accordingly. The w function checks if there is a winner on the board. The g function is the main game loop that alternates between player and computer moves until a winner is found or the board is full, and outputs the winner or declares a tie.

Note that while this version is more compact, it may be more difficult to read and understand for someone who is not familiar with the syntax and semantics of Forth.

 
-------------------------
`explain this line...: s ." >1 2 3" cr ." >4 5 6" cr ." >7 8 9" cr ;`

This line defines a function in Forth called s. The function outputs the game board to the serial terminal in ASCII format.

The function consists of several commands:
```
." >1 2 3" cr outputs the string >1 2 3 to the serial terminal, followed by a carriage return character (cr). The ." command is used to output a string literal in Forth.
." >4 5 6" cr outputs the string >4 5 6 to the serial terminal, followed by a carriage return character (cr).
." >7 8 9" cr outputs the string >7 8 9 to the serial terminal, followed by a carriage return character (cr).
So the overall effect is to output the game board in the following format:
 
shell
Copy code
>1 2 3
>4 5 6
>7 8 9
The cr command is used to move the cursor to a new line after each row of the game board is output, so that the next row will be output on a new line.
```
-------
explain this line...: i b 9 fill ;

This line of Forth code initializes a variable-length array called b with the value 0 in each element.

Here's what each part of the line does:
```
i is a Forth word that returns the size of the data stack in cells. In this case, it returns the value 0, since the stack is empty.
b is the name of the array that we want to initialize.
9 is the length of the array. In this case, we are initializing an array with 9 elements.
fill is a Forth primitive that takes a value and an array and initializes each element of the array with that value. In this case, we want to initialize each element of the array b with the value 0. So fill initializes the array b with 9 zeros.
So the overall effect of this line is to create an array b with 9 elements, and initialize each element to 0.
```


## issues with code:

1.   using a `matrix` word that is not standard in Forth. Forth doesn't have built-in matrix data types. Instead, you'd have to manage your matrix as an array and calculate the index from the row and column coordinates.

2.   checking the winner in the `check-winner` word, you're not considering all winning cases. As it stands, the word checks only the horizontal and vertical lines from the left top corner, but you should check all rows, all columns, and both diagonals.

3.   `computer-move` word, you have blocks of code that look like they're supposed to handle choosing a cell, but these conditions (`i cell+ 1 =`, `i cell+ 3 =`, `i =`) are not clear. The computer should ideally be making its move based on the current state of the board, choosing an empty cell.

4.   no user input validation in the `player-move` word. The user could input values outside the range of 1-9 or choose an already filled cell.

5. The `init-board` word sets all cells to `0`. If we're to follow the convention that `0` represents an empty cell, `1` represents 'X' and `2` represents 'O', then we need to make sure that the initial value of `current-player` is either `1` or `2` (i.e., the game always starts with 'X' or 'O').

6. The usage of words like `matrix`, `cell+`, `do`, `mod`, `count`, `parse-number` and others suggest that you're either using a custom Forth environment with added functionality or there's some confusion about standard Forth words. Forth is a highly extensible language and many systems add their own words, but the ones you've mentioned aren't standard.

Due to Forth's wide variety of implementations and lack of a universal standard library, writing a universally applicable code can be challenging. If you're using a specific Forth system, you'll need to refer to its documentation to understand how to properly implement these features.


## matrix 
In standard Forth, there isn't a built-in matrix or 2D array type. However, you can implement one by using a 1D array and managing the indexing yourself. Here's a basic idea of how you could do it:

First, define the size of your matrix:

```forth
variable rows
variable columns
variable matrix
```

Next, you could create a word to initialize your matrix:

```forth
: init-matrix ( n m -- )
  rows !
  columns !
  rows @ columns @ * allot ;
```

This word will consume two values from the stack to set the number of rows and columns and then allocate enough space for all elements in the matrix.

Then, you could define a word to calculate the index of an element in the matrix:

```forth
: idx ( row col -- addr )
  columns @ * + cells matrix + ;
```

This word consumes the row and column indices, calculates the linear index, and returns the memory address of the corresponding cell.

You can use this word to create words for getting and setting the elements in the matrix:

```forth
: m@ ( row col -- n )
  idx @ ;

: m! ( n row col -- )
  >r >r r@ idx ! r> drop ;
```

With these words, you can handle a matrix as a 2D array. For example, you can set the value at the 3rd row and 2nd column to 5 like so:

```forth
5 2 1 m!
```

And you can fetch the value from the same location like this:

```forth
2 1 m@
```

Note that in Forth, the array indices are 0-based, so `2 1 m@` fetches the value at the 3rd row and 2nd column. If you prefer 1-based indices, you could adjust the `idx` word accordingly.

Keep in mind that different Forth systems might have different words for memory allocation and other operations, so be sure to consult your system's documentation.



## Iterate
- dice
- checkers
- chess
- bridge
- go
- two up
- pokies 3 wheel
- lotto
- minesweeper
- nim
- 


## Ref
- https://en.wikipedia.org/wiki/Tic-tac-toe
- https://rosettacode.org/wiki/Tic-tac-toe
- https://www.quora.com/What-is-the-most-simple-least-lines-of-code-implementation-of-a-tic-tac-toe-game-you-could-write-in-the-C-programming-language

