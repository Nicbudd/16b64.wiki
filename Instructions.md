Where `x` and `y` are referenced, `x` is the first item on the stack and `y` is
the second item on the stack. Instructions are case sensitive.

# By Function

## Bitwise
`A`	x AND y  
`N`	NOT x  
`O`	x OR y  
`X`	x XOR y  
`L`	x cyclic shift left by y places  
`R`	x cyclic shift right by y places  
`l`	x cyclic shift left by 1  
`r`	x cyclic shift right by 1  

## Loop and Flag
`a`	x + y, set flag true if overflow  
`b`	flag = LSB of x  
`c`	x < y, set flag to result  
`e`	x == y, set flag to result  
`g`	x > y, set flag to result  
`i`	invert flag  
`(`	start of loop  
`)`	loop if flag == TRUE  

## Mathematical
`M`     y modulo x  
`a`	x + y, set flag true if overflow  
`L`	x cyclic shift left by y places  
`R`	x cyclic shift right by y places  
`l`	x cyclic shift left by 1  
`r`	x cyclic shift right by 1   

## IO
`C`	push x to STDOUT as two one-byte char  
`H`     push single STDIN char to two 2-byte words  
`I`	push single STDIN char to one 2-byte word (may cause issues for multilingual symbols above 0xFFFF in unicode)  
`J`     push two STDIN char to one 2-byte word (LS byte of first char appended to LS byte of second char)  
`U`	push x to STDOUT as Unicode  
`V`	push yx to STDOUT as Unicode 


## Stack Management
`D`	duplicate x  
`F`	find value x positions down in the stack and move it to the top  
`S`	swaps x, y on stack  
`d`	delete x  
`f`	find value x%16 positions down in the stack and move it to the top (4 bit version of F)  
`y`     Pull bottom of stack to top of stack 
`z`     Push x to bottom of stack  


# Alphabetical

`A`	x AND y  
`B`  
`C`	push x to STDOUT as two one-byte char  
`D`	duplicate x  
`E`  
`F`	find value x positions down in the stack and move it to the top   
`G`  
`H`     push single STDIN char to two 2-byte words  
`I`	push single STDIN char to one 2-byte word (may cause issues for multilingual symbols above 0xFFFF in unicode)  
`J`     push two STDIN char to one 2-byte word (LS byte of first char appended to LS byte of second char)  
`K`  
`L`	x cyclic shift left by y places  
`M`     y modulo x  
`N`	NOT x  
`O`	x OR y  
`P`  
`Q`  
`R`	x cyclic shift right by y places  
`S`	swaps x, y on stack  
`T`  
`U`	push x to STDOUT as Unicode  
`V`	push yx to STDOUT as Unicode 
`W`  
`X`	x XOR y  
`Y`	
`Z`	
`a`	x + y, set flag true if overflow  
`b`	flag = LSB of x  
`c`	x < y, set flag to result  
`d`	delete x  
`e`	x == y, set flag to result  
`f`	find value x%16 positions down in the stack and move it to the top (4 bit version of `F`)  
`g`	x > y, set flag to result  
`h`  
`i`	invert flag  
`j`  
`k`  
`l`	x cyclic shift left by 1  
`m`  
`n`  
`o`  
`p`  
`q`  
`r`	x cyclic shift right by 1  
`s`  
`t`  
`u`  
`v`  
`w`  
`x`  
`y`     Pull bottom of stack to top of stack 
`z`     Push x to bottom of stack  
`(`	start of loop  
`)`	loop if flag == TRUE  