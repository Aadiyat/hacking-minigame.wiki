This is a game in the style of the hacking minigame from Fallout 3 and Fallout 4. 
It's a code-breaking game where the player must guess the correct secret word from a list of words of all the same length.
If the player guesses wrong they will be told how many letters of the word they chose are the same as the corresponding letter in the secret word.

The UI should resemble the UI in Fallout 3/4 as closely as possible.

Image from Fallout 3: ![fallout3hackinggame](https://attackofthefanboy.com/wp-content/uploads/2018/11/fallout-terminal-computer-hacking-guide.jpg)

# Phase 1
Each word is 7 characters long. The two columns of words are independent of each other. Each column is 12 characters wide, and has 14 rows. Select 10 of the 14 rows at random to contain a word. Choose a random starting location between 0 and 12-word length

# Next phase
Start implementing word wrap around and overflow from one column to the next column.
