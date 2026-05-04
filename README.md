# IMGD5010_CA_Assignment6
This Repo was created for Assignment 6 of Charlie Robert's IMGD5010 in 2026.

## Goal with the Game of Life

I had a minor, but specific goal when editing the code with Conway's Game of Life. The original Conway's Game has strict rules regarding which cells get to live/die depending on their neighbors' states. After generating a basic Game of Life algorithm, I played around with these states. My goal was to create more living than dead cells, as well as to allow more groups without generating a full "living" game board. 

This process saw me editing a few key lines of text: the  list of if/else if statements that establish these rules. First, I split the core rule that determines whether currently living cells should switch off. The next was splitting the if statement that set groups to dead, so that it only did so if the target cell was active and 3 neighbor cells were also alive. The final results look akin to a series of QR codes. But since the goal was a more "living" version of the game, I also set the basic cell value to be alive, giving a border to the board.



https://github.com/user-attachments/assets/80f09ff5-e426-4a29-9ac9-4b62100a5607

Here is the link to the simple p5.js project: https://editor.p5js.org/ELZBH/sketches/rrFEsVBBs
