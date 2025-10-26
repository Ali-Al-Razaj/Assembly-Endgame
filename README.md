# 🎮 Assembly Endgame

A word-guessing game built with **React** — implemented as part of the “Learn React” course on [Scrimba.com](https://scrimba.com/) by Bob Ziroll.

---

## 📘 About the Project

This project is a React-based variation of the classic Hangman-style game.  
In this version, the goal is to guess a hidden word within a limited number of attempts.  
Incorrect guesses result in the elimination of programming languages until either the word is fully revealed (win) or all languages are lost (lose).

This implementation follows along with the lessons from the Scrimba course “Learn React” by Bob Ziroll.  
While the game concept was provided in the course, the code is written by me and reflects my learning and practice of React fundamentals.

---

## 🧠 What I Learned

By building this project I practiced and reinforced several React and web development concepts:

- React components and props  
- React hooks (e.g., `useState`, `useEffect`)  
- Conditional rendering, dynamic UI updates  
- Event handling (clicks, keyboard inputs)  
- Basic game logic implementation in React  

---

## 🕹️ How to Play

1. A hidden word is chosen.  
2. You guess letters by clicking on the on-screen keyboard.  
3. If your guess is correct, the letter appears in the word.  
4. If your guess is incorrect, one programming language icon is eliminated.  
5. You have a limited number of incorrect guesses.  
6. **You win** if you reveal the full word before all languages are eliminated.  
7. **You lose** if you make too many incorrect guesses and lose all the languages.

---

## ⚙️ Installation & Setup

To run the project locally:

```bash
# Clone the repository
git clone https://github.com/Ali-Al-Razaj/Assembly-Endgame.git

# Navigate into the project folder
cd Assembly-Endgame

# Install dependencies
npm install

# Run the development server
npm run dev
