This is a game in the style of the hacking minigame from Fallout 3 and Fallout 4. 

The Terminal screen will display some words and several miscellaneous symbols. Every word is the same length, and clicking on one will tell the player how many letters out of their selection are in the right spot. For example, if the correct password was "benign" and the player clicked "design," the Terminal would return "4/6 correct."

The UI should resemble the UI in Fallout 3/4 as closely as possible.

Image from Fallout 3: ![fallout3hackinggame](https://attackofthefanboy.com/wp-content/uploads/2018/11/fallout-terminal-computer-hacking-guide.jpg)

The game can be broken up into the following React components (ignoring the columns of hexadecimal memory addresses):
![HackingMiniGameComponents](https://i.pinimg.com/originals/e3/2c/f5/e32cf52afc791126234bdf74eca741fb.jpg)``

## Game requirements
Each line has 12 symbols, each column has 16 lines and there are 2 columns, which means there are are a total of 384 symbols in the string.
There are usually 10-11 words

1. The game should generate a string of randomly placed symbols with words interspersed at random locations. In the original game, words can appear across lines and across columns.
2. The miscellaneous symbols include the four kinds of brackets, i.e (), {}, [] and <> . Finding matching opening and closing brackets in the same line with no other brackets in between has some special effects, such as resetting the number of tries or removing duds. Since we only need to check the symbols within the same line, the `Line` component can handle this (resetting the number of tries or removing duds will likely be functions defined in `Screen `that are passed to `Line `as props)
3. When the user clicks on a symbol that is a letter of a word, the game should be able to detect which word was clicked on.
      The game should display the words that the user clicked on and show the likeness of the guesses with the password 


### Generating the string of symbols
Best idea so far is to create one long array of characters (call this `symbolArray`), which includes the words and misc symbols interspersed between them, and then divide the array into equally sized, non-overlapping pieces, and each piece will be one line.

Need to generate a random starting index for each word in `symbolArray` between 0 and (`symbolArrayLength` - `wordLength`).
The characters of the words cannot overlap, so subsequent starting indices must be at least `wordLength` apart.
Can generate these random indices using a recursive algorithm:

let `wordIndices` be array of indices and `count `be the number of indices generated so far.

    generateWordIndices(wordIndices, start, end){
        if ((end - start) > wordLength AND count < numWords){
            rndIdx = random integer between start and end-1
            wordIndices[count++] = rndIdx
            generateWordIndices(wordIndices, start, rndIdx-wordLength)
            generateWordIndices(wordIndices, rndIdx+wordLength+1, end)
        }
    }

## Presentation Requirements:
- Hovering over a symbol highlights the symbol
    - If the symbol belongs to a word, highlights all the symbols of the word
- The list that gives feedback to the player on how close the guess was must grow upwards from the bottom
- Each line of symbols has an associated memory address. These are purely decorative

### Generating addresses
The terminals in Fallout 3/4 show a memory address before each line. The memory addresses are presented in hexadecimal. The consecutive addresses are 8 bits apart, i.e. the terminal is byte addressable. The memory space is from 0x0000 through to 0xFFFF

There are 32 lines visible in the terminal so the largest address of the first line is FFFF- (32*8) + 8.
Moroever the starting address (and every subsequent address) must be a multiple of 8

The following algorithm satisfies the above requirements:

    byteSize = 8;
    maxAddress = 0xFFFF - (32*byteSize)+byteSize;
    startingAddress = Math.ceil(Math.random()*maxAddress)
    remainder = startingAddress%byteSize;
    startingAddress = startingAddress - remainder; // Remove remainder to ensure that the address is a multiple of 8