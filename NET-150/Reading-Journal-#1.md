# Number Systems — Decimal, Binary, Octal, and Hexadecimal

Numbering systems all have a radix, the radix determines the amount of different digits a system uses. Radix is also called the “base”. There are numerous numbering systems, but the ones commonly used are Decimal(Base 10), Binary(Base 2), and Hexadecimal(Base 16). All these numbering systems work in the same way, as when the radix is exceeded, the digit is now moved one space to the left, while the original digit is now a zero. 
	Understanding these systems is crucial to understanding how computers work. If you know that the farthest right digit is multiplied by 1, so its face value, then you know how much to multiply the next digit by depending on the numbering system you are using. For example if you were using binary, you would multiply the double the value of the last digit. With base 10 you would multiply the digit by 10.

# Hexadecimal Notation

A single hexadecimal digit can be represented by a binary nibble, and you can convert a binary string to hexadecimal by separating the string into nibbles. Each nibble represents one hexadecimal digit. You can convert back to binary by doing the reverse.

# Signed and Unsigned Numbers


A computer word has a defined bit length that the CPU can process all at once. A word has both a least significant bit, and a most significant bit. The furthest right bit is the least significant, and vice versa. Two complement encoding uses the most significant bit as a way to tell if the number is positive or negative, if the number has a 1 in the signed bit(the most significant bit), it is negative, while a value of 0 represents positive. 

This table from the article really helped me understand how signed and unsigned bits work mathematically.

You can convert a 16-bit number to a 32-bit number by simply adding the necessary bits as 0.

# Binary Numbers and Base Systems as Fast as Possible

Positional notation is when you add another digit to the left when you reach the highest digit at the right. Alpha-Numerical systems are systems that use letters to represent numbers, allowing us to reach Base-62. URL shorteners use Base-62 to have millions of different options for URL extensions. 
