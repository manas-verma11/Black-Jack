# 🃏 Blackjack – Classic Card Game

A browser-based Blackjack game built using **HTML, CSS, and JavaScript**, powered by Vite. Test your luck, draw cards, and try to reach 21 without going over!

🌐 **[Play Live Demo](https://black-jack-tawny.vercel.app/)**

---

## 📌 About the Project

Blackjack is a classic casino-style card game where the objective is to get a card total as close to 21 as possible without exceeding it.

This project is a simple interactive implementation of Blackjack, created to practice JavaScript fundamentals, DOM manipulation, functions, arrays, conditional logic, and event handling.

Players can start a game, draw additional cards, and track their current card total through a simple interface.

## ✨ Features

- **Start Game:** Begin a new round with two randomly generated cards.
- **Draw New Card:** Draw additional cards while the game is active.
- **Dynamic Card Generation:** Cards are generated randomly.
- **Blackjack Detection:** Automatically identifies when the total reaches 21.
- **Bust Detection:** Ends the active round when the total exceeds 21.
- **Live Game Updates:** Displays the current cards, total score, and game status.
- **Player Chips:** Displays the player's initial chip balance.

## 🎮 Game Rules

1. Start the game to receive two random cards.
2. Your goal is to reach a total of 21.
3. Select **NEW CARD** to draw another card.
4. If your total is exactly 21, you win with Blackjack.
5. If your total exceeds 21, you are out of the game.
6. If your total is 20 or below, you can continue drawing cards.

### Card Values

| Card | Value |
|---|---:|
| Ace | 11 |
| 2–10 | Face value |
| Jack, Queen, King | 10 |

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Game structure |
| CSS3 | Styling and layout |
| JavaScript (ES6) | Game logic and interactivity |
| Vite | Development server and build tool |

## 📂 Project Structure

```text
Black-Jack/
│
├── images/
│   └── table.png
│
├── index.html
├── index.css
├── index.js
├── package.json
├── vite.config.js
└── README.md
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/manas-verma11/Black-Jack.git
```

### 2. Navigate to the Project Directory

```bash
cd Black-Jack
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Open in Browser

Vite will provide a local development URL, usually:

```text
http://localhost:5173
```

Open the URL in your browser to start playing!

## 🧠 Concepts Practiced

This project helped reinforce several fundamental JavaScript concepts:

- Variables and objects
- Arrays and array manipulation
- Functions and function calls
- Conditional statements (`if`, `else if`, `else`)
- Loops
- Random number generation using `Math.random()`
- DOM manipulation using `textContent`
- Event handling through HTML button interactions
- Managing game state using Boolean variables

## 🔮 Future Improvements

Potential enhancements for future versions:

- [ ] Add a proper deck of 52 cards.
- [ ] Implement correct Ace valuation (1 or 11).
- [ ] Add a Stand option for players.
- [ ] Introduce dealer gameplay.
- [ ] Implement betting and chip management.
- [ ] Add win, loss, and draw statistics.
- [ ] Improve mobile responsiveness.
- [ ] Add card animations and sound effects.
- [ ] Add a restart game option.

## 👨‍💻 Author

**Manas Verma**

- GitHub: [@manas-verma11](https://github.com/manas-verma11)
- LinkedIn: [Manas Verma](https://linkedin.com/in/manas-verma-b7444b203)

---

⭐ If you find this project interesting, consider giving the repository a star!

*Built as a hands-on project to strengthen JavaScript fundamentals and frontend development skills.*