Thu 3:23 PM
You sent

HI. Is the MINT array command good enough to do a 3x3 array?
John

Hi Stephen. Yes it is but you need to do some arithmetic .

You calculate the index into the array from the X and Y coordinates

'''
RowLength = 3
Index = Y * RowLength + X

\ ( x y -- i ) calculate index
:A 3 * + ; 
'''

The command A multiplies the y value by 3 and then adds x
John
John Hardy
Once you have the index you can access the array as you normally would with a one dimensional array
Thu 3:55 PM
You sent
thanks will try tonight. still agonising over tic tac toe.

John
John Hardy
It's a good project.
Write to John Hardy


