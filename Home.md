# Chess AI Comparison Test
<p align="center">
  <img src="https://github.com/MisterM3/ChessEnginesAT/assets/96468487/37ae09d2-e4b3-4d24-8a79-feae373d6259" alt="animated" />
</p>

## Brief Description:
AI (Artificial Intelligence) is used for a lot of different games, and for a lot of reasons, from pathfinding to finding the best move to make on a chess board. This project looks at AI in the latter, making various AIs to then let them play against each other in chess.

In chess AIs two of the most important things are score and speed:

* Score: How well does the AI perform in playing chess
* Speed: How quick can an AI do it’s turn

For this two different AIs were made one based on Minimax, with alpha-beta pruning and two evaluations, and one based on the Monte Carlo Tree Search.
Both the chess and the AIs have been made using Unity, based on one tutorial about making chess engines in general, one tutorial about how Monte Carlo works, and the chess programming wiki.
### Evaluation Proposal: 
Implement Minimax, alpha-beta pruning, and Monte Carlo Tree Search in chess with different evaluation functions to see which one is the best in memory usage, and win rate against the other algorithms.
### Relevance:
Chess AIs have been important since the beginning of computers, as in 1950 Turing wrote the first ever chess AI called “Turbochamp”. (Clark & Steadman, 2017) In 1997 the computer Deep Blue beat a world chess champion. (Deep Blue | IBM, n.d.-b). The current best chess AI is Stockfish (CCRL - Index, n.d.). Which is an open-source AI, which is still being updated, with the newest version released on 24th of February 2024. (Stockfish 16.1, 2024) It was and is therefore still a cornerstone of AI.
## Notes:
### Scores:
Throughout this paper, there will be mentions of the score. This score is based on the Material and Mobility that each side has, this is the same as the simple evaluation. A positive score means an advantage to White, and a negative score means an advantage to Black. 
### Rounds:
All the AIs have played 15 rounds against each other and themselves, both as black and as white. As all chess AIs have trouble finishing games, as I didn’t add an endgame database to keep them simple, the rounds all last 40 moves as that’s the average amount of moves per game (Chess Statistics, n.d.).
## AI’s:
For the tests, a couple of AIs were made, two of them used the Minimax algorithm but with two different evaluations, and the other used the Monte Carlo Tree Search.
### Minimax:
Minimax is an AI that makes a tree diagram with all the possible moves. It then goes from the outer ends of the tree and goes back to the start. Whilst going back to the start it will keep in mind the score of each board, and go down the tree based on the best move for whichever player's turn it is, alternating between the minimum value and the maximum value. 
An improvement that can be implemented is alpha-beta pruning (Wikipedia contributors, 2024). Simply put, alpha-beta pruning is the idea that when a node is not being picked, because of the reason that a better node is available, the AI doesn’t need to check further into the node. This makes it so Minimax can ignore a lot more nodes, and go quicker. This was implemented in most cases. The only reason an AI didn’t use alpha-beta pruning was to check the speed against the other engines.
The minimax AI was implemented using Negamax (Negamax - Chessprogramming wiki, n.d.). Whilst normal Minimax AI are made by separating the functions for the Min player and Max player, the Negamax uses one function but negates the score every time it goes one up in the tree. For the testing, a depth of three was used in all cases.
The minimax gets its score based on the evaluation that’s attached to it. For the test two evaluations were made, named the simple evaluation and the advanced evaluation.
### Simple Evaluation:
The simple evaluation consisted of taking the material value of everything on the board (Material - Chessprogramming wiki, n.d.), and the mobility value of everything (Mobility - Chessprogramming wiki, n.d.), which is based on how many spaces each piece could move.
These both were afterward multiplied by a specific value and added together to create the final score of: score = (Material * 5) + (Mobility * 1)
### Advanced Evaluation:
The advanced evaluation was an expanded version of the simple evaluation in which it was also counted how many pieces were attacking the middle four spaces of the board, this was done as control of the middle is one of the important chess rules.
Both scores were multiplied and added to create the score: score = (Material * 10) + (Middle Attack * 2) + (Mobility * 1)
***

### Monte Carlo Tree Search:
The other AI which was used was an implementation of the Monte Carlo Tree Search algorithm. 
Monte Carlo plays a current game by doing random moves until it reaches a ‘terminal’ point. Which in this game, is after five random moves. 
Monte Carlo consists of four steps: selection, expansion, simulation, and backpropagation. (AI and Games, 2018).
Selection: Selects a new state in the tree to expand. (It does this based using the upper confidence bound applied to trees, which can be seen in this video)
Expansion: Makes a new node at the selected state
Simulation: Plays out the game with random moves until it reaches a terminal state, and returns a value on how it performed.
Backpropagation: Update the value of every state that led to the node, based on the score returned by the simulation.
It does this thousands of times, and in the end, picks the node with the best win-to-loss ratio.
## Comparing Wins Against Each Other:
Two values were used to compare how effective they were, the total amount of wins, draws, and losses. The score was also being kept track of, to see how big the advantage was which one side had. 
To see who wins and for the score, the simple evaluation was used. If the score was positive after 40 turns white would win, if it was negative black would win, and if it was close to zero it would be a draw.

### Results:
**End Result Game**| ![EMMS](https://github.com/MisterM3/ChessEnginesAT/assets/96468487/d92f3897-6aa6-47b2-902c-e22c740f45fd)|![EMMA](https://github.com/MisterM3/ChessEnginesAT/assets/96468487/368149af-1ec1-4be0-a242-7cc1cd156ac3)|![EMC](https://github.com/MisterM3/ChessEnginesAT/assets/96468487/66ad0148-680e-4fbf-b691-49eb0b4d3aa7)
:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:
**Score**| ![Score MMS](https://github.com/MisterM3/ChessEnginesAT/assets/96468487/0820a8ab-cc0d-4c98-b988-eb9cf5f18af2)| ![Score MMA](https://github.com/MisterM3/ChessEnginesAT/assets/96468487/1d2f5bf1-85b9-4470-9e7d-5b79b76cd74a)|![Score MC](https://github.com/MisterM3/ChessEnginesAT/assets/96468487/2aa3582a-227f-4515-87fa-ab732f02f9a7)


### Analysis:
One immediate thing that can be seen is that in most cases white wins the match. Another thing that can be seen is that the Monte Carlo Tree Search performs significantly worse than the MiniMax AI’s. This could be because Minimax bases its move on every board, and also evaluates the board to see how good or bad a board is instead of Monte Carlo Tree Search, which only checks if the board is currently winning or losing.
Another thing to note is that in most cases the scores change gradually, and there are no big jumps of scores moving to the positive the first turn, and negative the other turn. The score just gradually increases or decreases over time. This shows that whilst a board would be losing, it would still try to win, and do the best moves it could in the situation.
## Comparing Speed against Each Other:
For comparing speed, the number of boards were used which an AI needed to check per turn. This was done as it’s consistent compared to the time it takes, which could be influenced by the computer specs and by running the build in the Unity Engine.
### Results:
<p align="middle">
<img src="https://github.com/MisterM3/ChessEnginesAT/assets/96468487/5df8c875-174d-4b35-a9c1-94e8ed1fb4be" width="600">
</p>

### Analysis:
One thing that can be seen in the graph is that the Monte Carlo Tree Search takes in more boards than both the MiniMax AI’s, which are both roughly the same, as the evaluation doesn’t change the amount of boards checked. Another thing that can be seen is that the further the game progresses, the less boards need to be checked and the quicker the program can run. This is unsurprising, as the further the AIs go in a round of chess, the fewer pieces there are on the board, and thus the less amount of total boards there are to check.

## Alpha Beta Pruning Vs No Alpha Beta Pruning:
30 games were also done where the Minimax AI didn’t use any pruning. The results are added to the last chart.
### Results:
<p align="middle">
<img src="https://github.com/MisterM3/ChessEnginesAT/assets/96468487/017a370c-dca3-4d4e-b0df-ea5ce0194a60" width="600">
</p>

### Analysis:
The huge increase of boards needed to be checked without alpha-beta pruning can be seen, as without pruning the AI needs to check ten times as many boards as it would with alpha-beta pruning. This shows that alpha-beta pruning does come with an incredible performance increase, as it would be ten times quicker than a Minimax AI without pruning, as it needs to check 10 times fewer boards.

 
***

## Sources:
* AI and Games. (2018, February 12). AI 101: Monte Carlo Tree Search [Video]. YouTube. https://www.youtube.com/watch?v=lhFXKNyA0QA
* CCRL - Index. (n.d.). https://computerchess.org.uk/ccrl/4040/index.html
* Center Control - Chessprogramming wiki. (n.d.). https://www.chessprogramming.org/Center_Control
* Chess Statistics. (n.d.). https://www.chessgames.com/chessstats.html
* Clark, L., & Steadman, I. (2017, June 7). Alan Turing and his legacy of codebreaking, AI and the birth of computer science. WIRED. https://www.wired.com/story/turing-contributions/?page=all
* Deep Blue | IBM. (n.d.). https://www.ibm.com/history/deep-blue
* Evaluation - Chessprogramming wiki. (n.d.). https://www.chessprogramming.org/Evaluation
* Material - Chessprogramming wiki. (n.d.). https://www.chessprogramming.org/Material
* Mobility - Chessprogramming wiki. (n.d.). https://www.chessprogramming.org/Mobility
* Negamax - Chessprogramming wiki. (n.d.). https://www.chessprogramming.org/Negamax
* Sebastian Lague. (2021, February 12). Coding Adventure: Chess [Video]. YouTube. https://www.youtube.com/watch?v=U4ogK0MIzqk
* Stockfish 16.1. (2024, February 24). Stockfish. https://stockfishchess.org/blog/2024/stockfish-16-1/
* Wikipedia contributors. (2024, January 24). Alpha–beta pruning. Wikipedia. https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning
