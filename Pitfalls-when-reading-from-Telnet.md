Remember that some characters we read from Telnet are not displayed. I'm writing this here so I don't have to save the 12 MB dump that 
I logged to figure this out. Here are some byte sequences that the service returns that kinda screws up parsing unless you're prepared for them:

## Newlines
Each line is terminated with a carriage return and a line feed.

## "Working" spinner
Prints a rotating hyphen, backslash, pipe, and forward slash, each followed by a space, and interposed with two backspace characters. When that string is printed in logs and in the terminal, of course only the final character of the animation is displayed. It will still screw up parsing, and it's very difficult to track down unless you're logging every single byte you're reading from the stream. There's a `trace` logger in the connection code for exactly that.

Here's the exact sequence:

`Working ...    ` `\b` `\b` `-` ` ` `\b` `\b` `|` ` ` `\b` `\b` `|` ` ` `\b` `\b` `/` ` ` `\b` `\b` and so on. It ends on a forward slash and space, then another space, then two carriage returns, and a line feed.


## "Garbage" parsing rule
Usually found before and after the main block of info. The sequence before the block goes like this:

`\u001B` `[` `?` `1` `h` `\u001B` `=` `\r`, or, in hex, `0x1B5B 3F31 681B 3D0D`

And the sequence after the block goes like this:

`\u001B` `[` `K` `\u001B` `[` `?` `1` `l` `\u001B`, or, in hex: `0x1B5B 4B1B 5B3F 316C`

If someone understands telnet a little better, I would appreciate some insight as to what this is.