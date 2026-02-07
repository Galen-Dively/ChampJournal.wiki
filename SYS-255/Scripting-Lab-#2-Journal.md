I already have a live version of kali installed on my device.
For all of my bash scripts I would first make the executable using "chmond +x filename.bash"
During the third script I was having an issue in my 3rd line, I was receiving errors such as "/exist.bash: line 3: syntax error near unexpected token `then'
./exist.bash: line 3: `if[-f "$filename"];then'
" I figured out after some troubleshooting that I forgot to add a space before -f. 
The last of the exercises I had zero issues completing .

