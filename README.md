**Title & Description**

This is a short maze game coded in Microsoft Excel VBA, in partial fulfilment for the module GEI1001: Computational Reasoning. 

While the intention for this assignment was meant to showcase what we've learnt in the module, I wanted to make it more "interesting", while ensuring it abided by the project requirements. 
This resulted in the creation of this game - and while it is by no means perfect, I enjoyed every bit of it. 
To add some depth to the plot, this game blends elements of 8-bit JRPGs (like Nintendo's Zelda and Fire Emblem), and multi-choice options (like Henry Stickmin), where the player can encounter various endings depending on their choices in the game. 

**Installation & Software**
- Simply download the Excel attachment (xlsm), it should load normally. 
- No additional software is needed. 

**Gameplay**

_Before we start_
- This game is divided into three "acts", as denoted by the three spreadsheets (or parts, however you will)
- Click the spreadsheet "Act 1" 
- Your character is the yellow cell containing "O_O", and the aim of the game is to guide him to the end using the "up", "down", "left" and "right" buttons. 

1. Click "Start" to start the game, and follow the instructions stated on the pop-ups, which outlines the storyline of the entire game. 
2. For help; or for debugging purposes, the code for the game is available in under "Developer" > "View Code". There, you can find explanations if you are stuck.  

_How to play_
You could click the directional buttons as stated above, or you could use WASD to move the character around. 

**Instructions**
_Act 1_

<img width="684" height="473" alt="Screenshot 2026-08-06 at 9 54 42 PM" src="https://github.com/user-attachments/assets/2c3a87fc-16bf-4f2e-bb64-ef32fdf77c93" />

^this is what you should be looking at under the spreadsheet "Act 1" 

- You will start on the spreadsheet "Act 1" 
- Hitting the mines (coded in lime green) will kill you. However, there are a few secret exits hidden throughout the maze. (Hint: Look at the dead-ends, and see which ones do not fit the pattern) 
- Your goal is to reach the other end of the maze, which would bring the player to the next "Act" 
- Each key input is counted as a single "move". If 100 moves are made without escaping the maze, the player would automatically die and be teleported back to the start. 
- Hitting the wall (denoted in the black cells) exactly 5 times will also kill you. 
- At any point, you could reset the maze by clicking the "reset" button.

<img width="88" height="74" alt="Screenshot 2026-08-06 at 10 41 16 PM" src="https://github.com/user-attachments/assets/7b529edb-8314-44f9-92e9-57d12e45b44b" />

Additionally, this box is a counter. This is present at every playable spreadsheet, and will record the number of moves, fails, attempts you've made. 

_Act 2_ 

<img width="692" height="479" alt="Screenshot 2026-08-06 at 10 42 53 PM" src="https://github.com/user-attachments/assets/24279201-6cd0-470e-bb57-e9f89b4a53e8" />

^this is what you should be seeing in "Act 2" 

- After completing "Act 1", you will be instantly brought to the spreadsheet labelled "Act 2" 
- Click the "Instructions" button for further instructions to complete the second challenge. 
- To exit the maze, you must reach the dark blue cell. The black cells are walls. DO NOT run into them (ie. your next input cannot result in the character hitting a wall) 
- You *must* collect all 10 gems (as denoted by the diamond emoji => 💎) AND exit the maze in *70 moves or less*, without hitting any of the walls. Failure to meet any one of these conditions is an instant fail. 
- You have infinite attempts, and if you're stuck, you can click the "Hints" button for additional help. 
- Completing "Act 2" will automatically bring you to the spreadsheet labelled "Act 3"

_Act 3_

<img width="618" height="523" alt="Screenshot 2026-08-06 at 10 47 59 PM" src="https://github.com/user-attachments/assets/a2838d44-2eaa-4d8f-8b69-1e067ceecd19" />

^this is what you should be seeing in "Act 3" 
- Use the legend as a reference in your quest to seal the darkness.
- You start with 15 energy, which operates in a similar way to "moves". Every input (using the manual buttons) would consume 1 energy, which can be replenished. You have a shield of 20 points, which will be given to you by the Wizard (see Wizard emoji) 
- You have 5 hearts ("lives"). Once 15 energy is depleted, you lose one heart. Once you lose five hearts, you die, and the game resets, sending you back to the start. 
- Energy packs (denoted in the "plus" emoji ➕) will restore your energy back to 15. 

_Enemies & Environmental Hazards_: 
- Going into any environmental hazards (eg. "Quicksand" - white cells; "Water" - cyan cells) will instantly deplete your hearts, sending you back to the start as well.
- The dark blue squares are abandoned huts. There may or may not be something in there.
- Red squared denote teleporters. They could help you progress, or send you straight into the sand. 
- Cross emoji (❌) denotes monsters. If you do not have a shield, you will lose energy. Otherwise, your shield will lose 1 hp when running into them. 
- Your goal is to reach the town, doing which marks the end of the game. Thanks for playing! 

*There are also a few easter eggs which I have hidden in this game!! 
