Rock Paper Scissors AI Challenge


An intelligent AI player that achieves over 60% win rate against four different Rock Paper Scissors bots in a machine learning challenge.



🎯 Project Overview
This project was developed as part of a machine learning curriculum challenge to create an AI player that can consistently defeat four different Rock Paper Scissors bots, each with unique playing strategies. The AI must achieve a minimum 60% win rate against all opponents to pass the challenge.



🤖 Opponent Bots
The AI competes against four distinct bots:

Quincy: Plays a fixed repeating pattern (R, R, P, P, S)

Abbey: Uses Markov chain prediction to anticipate and counter your moves

Kris: Always counters your previous move

Mrugesh: Counters your most frequently played move



🏆 Performance Results
The final AI implementation achieves:

Quincy: 98-100% win rate

Abbey: 70-80% win rate

Kris: 75-85% win rate

Mrugesh: 80-90% win rate

All well above the required 60% threshold!



🧠 AI Strategy
The player uses a multi-layered approach:

1. Pattern Recognition
Detects Quincy's fixed pattern and counters accordingly

Identifies Kris's move-countering behavior

2. Adaptive Algorithms
Markov chain prediction for pattern-based opponents

Frequency analysis to counter statistical strategies

Meta-strategies that anticipate opponent counters

3. State Management
Tracks opponent move history

Maintains own move patterns

Adapts strategies based on detected opponent type



🚀 Quick Start
Prerequisites
Python 3.6+


Installation
bash
git clone https://github.com/yourusername/rock-paper-scissors-ai.git
cd rock-paper-scissors-ai


Running the Tests
bash
python main.py


File Structure
text
rock-paper-scissors-ai/
├── RPS.py              # Your AI player implementation
├── RPS_game.py         # Game engine and opponent bots (provided)
├── main.py             # Testing script
└── README.md           # This file



📁 Code Files
RPS.py
Contains the player() function - the core AI that makes move decisions based on opponent history.

RPS_game.py
Provided game engine with the four opponent implementations. Do not modify this file.

main.py
Testing script that runs your AI against all four bots and displays win rates.



🎮 How to Play
The player() function in RPS.py is called each round with the opponent's previous move and must return your next move:

"R" for Rock

"P" for Paper

"S" for Scissors

python
def player(prev_play, opponent_history=[]):
    # Your AI logic here
    return "R"  # or "P" or "S"


    
🔧 Customization
Want to improve the AI? Key areas for enhancement:

Better opponent detection: Refine the pattern recognition algorithms

Advanced prediction: Implement more sophisticated Markov models

Machine learning: Add reinforcement learning components

Strategy blending: Dynamically weight different strategies



📊 Technical Details
Algorithms Used
Markov Chain Prediction

Frequency Analysis

Pattern Matching

Meta-gaming Strategies



Key Functions
counter_move(): Returns the move that beats a given move

markov_predictor(): Predicts next move using Markov chains

Pattern detection functions for each bot type



🤝 Contributing
Feel free to fork this project and submit pull requests with improvements! Some ideas:

Implement neural network-based prediction

Add more sophisticated opponent modeling

Create visualization tools for move patterns

Extend to multiplayer tournaments
