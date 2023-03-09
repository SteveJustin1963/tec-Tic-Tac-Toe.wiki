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