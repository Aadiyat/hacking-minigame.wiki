This is a game in the style of the hacking minigame from Fallout 3 and Fallout 4. 
It's a code-breaking game where the player must guess the correct secret word from a list of words of all the same length.
If the player guesses wrong they will be told how many letters of the word they chose are the same as the corresponding letter in the secret word.

The UI should resemble the UI in Fallout 3/4 as closely as possible.

Image from Fallout 3: ![fallout3hackinggame](https://attackofthefanboy.com/wp-content/uploads/2018/11/fallout-terminal-computer-hacking-guide.jpg)

The game can be broken up into the following React components (ignoring the columns of hexadecimal memory addresses):
![HackingMiniGameComponents](https://i.pinimg.com/originals/e3/2c/f5/e32cf52afc791126234bdf74eca741fb.jpg)``

## Game requirements
- In the original game, words can appear across lines and across columns. So the `Screen` component, which is one level higher than `Column` needs to generate the string characters (including special characters) and then distribute the characters across the `Columns `and `Lines `as props.
`Screen `will also check if the selected word is the correct word.

- The special characters include the four kinds of brackets, i.e (), {}, [] and <> . Finding matching opening and closing brackets in the same line with no other brackets in between has some special effects, such as resetting the number of tries or removing duds. Since we only need to check the characters within the same line, the `Line` component can handle this (resetting the number of tries or removing duds will likely be functions defined in `Screen `that are passed to `Line `as props)

- Each line has 12 characters, each column has 17 lines and there are 2 columns, which means there are are a total of 408 characters. There are usually 16 words. 

### Generating the string of special characters and words
Best idea so far is to create one long array of characters (call this `charArray`), which includes the words and special characters interspersed between them, and then divide the array into equally sized, non-overlapping pieces, and each piece will be one line.

Need to generate a random starting index for each word in `charArray` between 0 and (`charArrayLength` - `wordLength`).
The characters of the words cannot overlap, so subsequent starting indices must be at least `wordLength` apart.
Can generate these random indices using a recursive algorithm:

let `wordIndices` be array of indices and `count `be the number of indices generated so far.

    `generateWordIndices(wordIndices, start, end){`
        `if ((end - start) > wordLength AND count < numWords){`
            `rndIdx = random integer between start and end-1`
            `wordIndices[count++] = rndIdx`
            `generateWordIndices(wordIndices, start, rndIdx-wordLength)`
            `generateWordIndices(wordIndices, rndIdx+wordLength+1, end)`
        `}`
    `}`