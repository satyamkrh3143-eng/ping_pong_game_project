# 🕹️ Classic Pong Game (Vanilla JS)

Who doesn't love a classic? This is a simple, two-player **Pong clone** built from scratch using just **HTML, CSS, and plain old vanilla JavaScript**. All the action is rendered on an HTML `<canvas>` element—no heavy frameworks, just pure browser fun!

## ✨ What's Inside?

I focused on keeping the core game loop smooth and responsive. Here are the main features:

* **Local Two-Player:** Grab a friend for some head-to-head action on the same keyboard.
* **Progressive Difficulty:** The ball gets **faster** every time it hits a paddle, keeping you on your toes.
* **Scoreboard:** A straightforward score tracker right above the canvas.
* **Quick Reset:** Use the "Reset" button to instantly start a new match.
* **Clean Canvas Rendering:** Everything is drawn and updated using the Canvas API for that authentic arcade feel.

---

## 🚀 How to Play

It's Pong—simple to learn, tough to master!

### Controls

| Player | Move Up | Move Down |
| :----: | :-----: | :-------: |
| **Player 1 (Left Paddle)** | `W` | `S` |
| **Player 2 (Right Paddle)** | `Arrow Up` | `Arrow Down` |

### The Goal

The first player to reach **10 points** wins the game. You score a point when your opponent misses the ball and it crosses the back line!

---

## ⚙️ The Tech Stack

This project is intentionally kept minimal to focus on core JavaScript game development principles.

* **HTML (`index.html`):** The blueprint—sets up the game container and the crucial `<canvas>` element.
* **CSS (`style.css`):** Basic styling to make things look clean and center the game board.
* **JavaScript (`script.js`):** The brain—handles everything from drawing the paddles and ball to the game loop (`nextTick`), input handling (`changeDirection`), and all the tricky collision detection.

---

## 💻 Getting It Running Locally

Want to fire up the game on your machine? It's super easy—you just need a web browser!

1.  **Clone the Repository:**
    ```bash
    git clone [YOUR-REPO-LINK]
    ```
2.  **Jump into the folder:**
    ```bash
    cd simple-javascript-pong
    ```
3.  **Launch the Game:**
    Find the `index.html` file and double-click it, or drag it into any modern browser tab. That's it!

---

## 🤝 Got Ideas?

I'm always open to improving this classic. If you spot a bug, have an idea for a feature (like adding an AI opponent?), or want to refactor something, please feel free to **open an issue** or submit a **pull request**!
