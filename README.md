**WORK IN PROGRESS **

🀄 Mahjong Terminal Game (TypeScript)

A terminal-based Mahjong simulator built in TypeScript using Node.js.
This project models the fundamental mechanics of Mahjong — including tile shuffling, dealing, drawing, discarding, Pong/Kong/Chow detection, and basic game flow management.

📘 Features

✅ Game Initialization
	•	Automatically shuffles all Mahjong tiles.
	•	Deals 13 tiles to each player (dealer starts with 14).

✅ Turn-Based System
	•	Players take turns drawing and discarding tiles in clockwise order.

✅ Interactive Input
	•	Uses Node.js readline to prompt user input directly in the terminal.

✅ Meld Detection
	•	Pong (3 of a kind) and Kong (4 of a kind) automatically detected after discards.
	•	Chow (3-sequence) detection available for the next player.

Mahjong-App/
│
├── Backend/
│   ├── GameState.ts       # Core state object, initializes players, wall, and discards
│   ├── Players.ts         # Player model (name, hand, melds)
│   ├── Tiles.ts           # Tile model and full tile set definition
│   ├── Shuffle.ts         # Shuffling algorithm
│   ├── PlayerMove.ts      # Handles draw/discard logic and turn flow
│   ├── PongCheck.ts       # Detects and processes Pong/Kong claims
│   ├── ChowCheck.ts       # Detects and processes Chow claims
│   ├── WinCheck.ts        # Determines winning hands (4 melds + 1 pair)
│   └── ...
│
├── package.json
└── tsconfig.json


⚙️ Installation & Setup

1. Clone the repository
2. Install dependencies: npm install
3. Run Program: npm start


💻 Technologies Used
	•	TypeScript
	•	Node.js
