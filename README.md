# 🎯 Catch the Ball Game

A simple and interactive **Catch the Ball Game** built using **HTML, CSS, and JavaScript**. The player controls a paddle using the keyboard and tries to catch the falling ball. Each successful catch increases the score, while missing the ball ends the game.

## 📌 Project Overview

The Catch the Ball Game is a browser-based mini game designed to demonstrate fundamental **web development concepts**, including:

* HTML structure
* CSS styling
* JavaScript DOM manipulation
* Keyboard event handling
* Collision detection
* Random positioning
* Game animation using `requestAnimationFrame()`
* Score tracking
* Increasing game difficulty

The game has a simple dark-themed interface with a paddle at the bottom and a ball that continuously falls from the top.

## 🎮 How to Play

1. Click the **Start Game** button.
2. Use the **Left Arrow (←)** key to move the paddle left.
3. Use the **Right Arrow (→)** key to move the paddle right.
4. Catch the falling ball with the paddle.
5. Each successful catch increases your score.
6. The ball becomes faster after every successful catch.
7. If you miss the ball, the game ends.

## 🛠️ Technologies Used

| Technology                  | Purpose                                          |
| --------------------------- | ------------------------------------------------ |
| **HTML5**                   | Creates the structure of the game                |
| **CSS3**                    | Provides styling, layout, colors, and animations |
| **JavaScript**              | Implements game logic and interactions           |
| **DOM**                     | Controls game elements dynamically               |
| **requestAnimationFrame()** | Creates smooth ball movement                     |

## 📂 Project Structure

```text
Catch-the-Ball-Game/
│
├── index.html
└── README.md
```

The entire game is currently contained inside the `index.html` file, including the HTML, CSS, and JavaScript code.

## ✨ Features

### 🎯 Ball Catching

The player must position the paddle below the falling ball to catch it.

### 🕹️ Keyboard Controls

The paddle can be controlled using:

* `←` Left Arrow
* `→` Right Arrow

### 📊 Score System

Every successful catch increases the player's score by 1.

Example:

```text
Score: 5
```

### ⚡ Increasing Difficulty

The ball starts with a speed of `3`.

After every successful catch:

```javascript
speed += 0.3;
```

Therefore, the ball gradually becomes faster, making the game more challenging.

### 🎲 Random Ball Position

After each successful catch, the ball is placed at a random horizontal position:

```javascript
ballX = Math.random() * (gameArea.offsetWidth - 25);
```

This prevents the game from becoming predictable.

### 💥 Collision Detection

The game checks whether the falling ball overlaps with the player's paddle.

If the ball reaches the paddle and overlaps with it, the score increases and the ball is reset.

### 🎮 Game Over

If the player misses the ball, the game displays:

```text
Game Over! 🎮 Your Score: X
```

The game then stops.

## 🧠 How the Game Works

The basic game flow is:

```text
Start Game
     ↓
Ball starts falling
     ↓
Player moves paddle
     ↓
Check collision
     ↓
 ┌───────────────┐
 │ Ball caught?  │
 └───────┬───────┘
         │
    ┌────┴────┐
   YES       NO
    │          │
    ↓          ↓
Increase    Continue
score       falling
    │          │
    ↓          ↓
Increase    Ball reaches
speed       bottom?
    │          │
    └────┬─────┘
         ↓
      Missed?
         ↓
     Game Over
```

## 🔑 Important JavaScript Functions

### `startGame()`

Starts the game and initializes the score and ball.

```javascript
function startGame() {
  if (gameRunning) return;
  gameRunning = true;
  score = 0;
  speed = 3;
  resetBall();
  dropBall();
}
```

### `dropBall()`

Moves the ball downward and continuously checks for collision.

```javascript
function dropBall() {
  if (!gameRunning) return;

  ballY += speed;
  ball.style.top = ballY + "px";

  // Collision detection
}
```

The function uses:

```javascript
requestAnimationFrame(dropBall);
```

to create continuous animation.

### `resetBall()`

Resets the ball to the top and gives it a new random horizontal position.

```javascript
function resetBall() {
  ballY = 0;
  ballX = Math.random() * (gameArea.offsetWidth - 25);
  ball.style.left = ballX + "px";
  ball.style.top = ballY + "px";
}
```

## 💻 Running the Project

No installation or additional software is required.

### Step 1: Download or Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Open the Project

Open the project folder.

### Step 3: Run the Game

Open:

```text
index.html
```

in any modern web browser.

You can also use **Visual Studio Code** with the **Live Server** extension for easier development.

## 🌐 Browser Compatibility

The game works with modern browsers such as:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari

## 📸 Game Interface

The game contains:

* Game title
* Score display
* Game area
* Falling ball
* Player paddle
* Start Game button

## 🚀 Future Improvements

The game can be extended with additional features such as:

* ❤️ Lives system
* 🏆 High-score tracking
* 🔊 Sound effects
* 🎵 Background music
* ⏱️ Timer
* 🎚️ Difficulty levels
* 📱 Mobile/touch controls
* ⏸️ Pause and Resume buttons
* 🥇 Leaderboard
* 🎨 Multiple themes
* ✨ Ball and paddle animations

## 🎓 Learning Outcomes

This project helps demonstrate practical understanding of:

* HTML5
* CSS3
* JavaScript fundamentals
* Variables and functions
* Event listeners
* DOM manipulation
* Conditional statements
* Random number generation
* Collision detection
* Browser animation
* Basic game development logic

## 👩‍💻 Author

**Prepared by: Prathyusha Namani**

## 📄 License

This project is created for **learning and educational purposes**. You are free to modify and improve the project for personal learning.
