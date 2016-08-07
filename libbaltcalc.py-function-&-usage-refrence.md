# overview
## notation
this library uses what some may refer to as the "polarity notation"        
where the positive digit is shown as `+`        
the negative digit is shown as `-`     
and zero is shown as `0`      
### notation order
the order of the Balanced Ternary numbers in this library's functions are the same as in standard decimal notation. least significant digit on the right.          
ie in the number:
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