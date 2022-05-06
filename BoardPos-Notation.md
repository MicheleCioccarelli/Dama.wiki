The board position notation (boardPos for short) is a compact way to describe a board position, useful for testing

The notation prototype is `PCR_` where `P` is the Piece, `C` is the column, and `R` is the row.  
All the individual PCRs are separated by an `_`

`P` can be w, W, b or B, where the letter is the piece's color (black or white)  
If the piece is a damina the letter is lowercase. Uppercase for damone

For example the BoardPos noatation for this board:

    ╔═════╦═════╦═════╦═════╦═════╦═════╦═════╦═════╗
8   ‖     ‖  ○  ‖     ‖  ○  ‖     ‖  ○  ‖     ‖  ○  ‖
    ╠═════╬═════╬═════╬═════╬═════╬═════╬═════╬═════╣
7   ‖  ○  ‖     ‖  ○  ‖     ‖  ○  ‖     ‖  ○  ‖     ‖
    ╠═════╬═════╬═════╬═════╬═════╬═════╬═════╬═════╣
6   ‖     ‖  ○  ‖     ‖  ○  ‖     ‖  ○  ‖     ‖  ○  ‖
    ╠═════╬═════╬═════╬═════╬═════╬═════╬═════╬═════╣
5   ‖     ‖     ‖     ‖     ‖     ‖     ‖     ‖     ‖
    ╠═════╬═════╬═════╬═════╬═════╬═════╬═════╬═════╣
4   ‖     ‖     ‖     ‖     ‖     ‖     ‖     ‖     ‖
    ╠═════╬═════╬═════╬═════╬═════╬═════╬═════╬═════╣
3   ‖  ●  ‖     ‖  ●  ‖     ‖  ●  ‖     ‖  ●  ‖     ‖
    ╠═════╬═════╬═════╬═════╬═════╬═════╬═════╬═════╣
2   ‖     ‖  ●  ‖     ‖  ●  ‖     ‖  ●  ‖     ‖  ●  ‖
    ╠═════╬═════╬═════╬═════╬═════╬═════╬═════╬═════╣
1   ‖  ●  ‖     ‖  ●  ‖     ‖  ●  ‖     ‖  ●  ‖     ‖
    ╚═════╩═════╩═════╩═════╩═════╩═════╩═════╩═════╝
       A     B     C     D     E     F     G     H     

Is: `wA1_wC1_wE1_wG1_wB2_wD2_wF2_wH2_wA3_wC3_wE3_wG3_bB6_bD6_bF6_bH6_bA7_bC7_bE7_bG7_bB8_bD8_bF8_bH8_`