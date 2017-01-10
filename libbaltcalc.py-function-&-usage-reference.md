# overview
libbaltcalc is a balanced ternary integer mathematics and logic library for the python programming language.
## notation
this library uses what some may refer to as the "polarity notation"        
where the positive digit is shown as `+`        
the negative digit is shown as `-`     
and zero is shown as `0`      
### notation order
the order of the Balanced Ternary numbers in this library's functions are the same as in standard decimal notation. least significant digit on the right.          
ie in the integer:
`+00-`      
`-` is the least significant digit while          
`+` is the most significant digit. 
## notes
### note 1
balanced ternary numbers are handled as text strings, while decimal numbers are handled as integers
this is due to python's lack of native Balanced Ternary support. 
# list of functions
## decimal & Balanced ternary conversion
### Balanced Ternary to Decimal      
`libbaltcalc.BTTODEC(<NUMBER-TO-CONVERT>)`        
this function converts a balanced ternary integer to a signed decimal integer.      
example: `libbaltcalc.BTTODEC("+-")` returns `2`       
example: `libbaltcalc.BTTODEC("-+")` returns `-2`        
### Decimal to Balanced Ternary     
`libbaltcalc.DECTOBT(<NUMBER-TO-CONVERT>)`       
this function converts a signed decimal integer to Balanced Ternary integer.       
example: `libbaltcalc.DECTOBT(2)` returns `+-`      
example: `libbaltcalc.DECTOBT(-2)` returns `-+`      
## math functions
### balanced ternary addition      
`libbaltcalc.btadd("<numA>", "<numB>")`       
this function adds two balanced ternary numbers and returns the result.        
example: `libbaltcalc.btadd("+-", "+-")` returns `++`       
### balanced ternary subtraction      
`libbaltcalc.btsub("<numA>", "<numB>")`       
this function subtracts two balanced ternary numbers and returns the result.        
example: `libbaltcalc.btsub("+-", "+-")` returns `0`     
example: `libbaltcalc.btsub("++", "+-")` returns `+-`     
example: `libbaltcalc.btsub("+-", "++")` returns `-+`     
### balanced ternary multiplication      
`libbaltcalc.btmul("<numA>", "<numB>")`       
this function multiplies two balanced ternary numbers and returns the result.        
example: `libbaltcalc.btmul("+-", "+-")` returns `++`       
example: `libbaltcalc.btmul("+-", "++")` returns `+0-`       
### balanced ternary division       
`libbaltcalc.btdev("<numA>", "<numB>")`       
this function divides two balanced ternary numbers and returns the result.     
special note: This function may not reproduce accurate results. This is due technical limitations of this library. (this library can only handle integers)      
example: `libbaltcalc.btdev("++", "+-")` returns `+-`              
example: `libbaltcalc.btdev("+-", "++")` returns `0`       
example: `libbaltcalc.btdev("+-", "+-")` returns `+`             
## logic operations
### invert
`libbaltcalc.BTINVERT("<numA>")`        
this function takes either a single-trit number or a multi-trit number and returns the inversion of it. i.e: `+0-0` inverts to `-0+0` and vice versa        
example: `libbaltcalc.BTINVERT("+0-0")` returns `-0+0`     
example: `libbaltcalc.BTINVERT("-0+0")` returns `+0-0`     
example: `libbaltcalc.BTINVERT("+")` returns `-`     
example: `libbaltcalc.BTINVERT("-")` returns `+`    
example: `libbaltcalc.BTINVERT("0")` returns `0`     