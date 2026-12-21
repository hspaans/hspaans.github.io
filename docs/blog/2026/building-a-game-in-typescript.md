---
blogpost: true
date: 2026-11-29 08:00:00
tags: TypeScript, Game Development, Learning
category: Dojo
---

# Building a game in TypeScript

Building a small browser game is one of the most enjoyable ways to learn a programming language. Instead of wiring up CRUD endpoints or configuration files, you immediately get visual feedback on screen—and every concept you add (movement, collisions, scoring, state machines, and modules) produces something you can actually play.

In this post, we will build **Square Dodger**, a 2D arcade game written in TypeScript using the HTML5 `<canvas>` API. This project started as a coding Dojo exercise combining [GitHub Codespaces](https://github.com/features/codespaces) with AI-assisted "vibe coding" using Google Gemini. Starting from an empty repository, we will set up a reproducible development container, build a working game loop in a single file, refactor it into clean TypeScript modules, and layer on extra arcade mechanics such as parallax backgrounds, shooting, and a boss fight.

**Prerequisites:**

- A GitHub account with access to GitHub Codespaces (or a local Node.js setup with VS Code)
- Basic familiarity with TypeScript or JavaScript concepts
- A couple of hours to set up the environment, experiment with the code, and playtest your changes

## Development Environment Setup

Before writing any game logic, we want a consistent environment that gives us Node.js, TypeScript, and a lightweight web server for previewing our HTML page in the browser.

### Setting up the devcontainer

As we are using GitHub Codespaces, we can define our entire development environment as code in `.devcontainer/devcontainer.json`. For this project, we will use the Node.js container image provided by Microsoft and automatically install the **Live Server** VS Code extension (`ms-vscode.live-server`) so we can preview the game with one click:

```json
{
  "name": "Node.js",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:4-24-trixie",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.live-server"
      ]
    }
  }
}
```

Once the Codespace or devcontainer starts, every dependency and editor extension is ready to go.

Next, let's create a `.gitignore` file so Git does not track generated build artifacts or installed packages. We will exclude `dist` (where our compiled JavaScript files will live) and `node_modules` (where npm stores third-party dependencies):

```console
dist
node_modules
```

### Preparing the project

With our environment ready, we can initialize a new Node.js project and install TypeScript as a development dependency. Run the following commands in the terminal:

```console
npm init -y
npm install typescript --save-dev
```

This creates a `package.json` file and installs the TypeScript compiler (`tsc`). Next, generate a default `tsconfig.json` file so we can configure how TypeScript compiles our code:

```console
npx tsc --init
```

We also want to separate our TypeScript source files from the compiled JavaScript output. Create a `src` directory (`mkdir src`) and update `tsconfig.json` so `rootDir` points to `./src` and `outDir` points to `./dist`:

```json
{
  "compilerOptions": {
    "rootDir": "./src",
    "outDir": "./dist"
    // other options...
  }
  // other configurations...
}
```

## Building the game

Now that the tooling is in place, let's start building the game step by step. We will begin with everything in a single file to get something playable as quickly as possible, and refactor into separate modules once the core gameplay is working.

### Setting up the HTML file

A browser game needs an HTML page to host the drawing surface and load our compiled JavaScript. Create an `index.html` file in the root directory of the project with an 800x400 `<canvas>` element and a `<script>` tag pointing to `dist/game.js`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>TypeScript Game</title>
</head>
<body>
    <canvas id="gameCanvas" width="800" height="400" style="border:1px solid black;"></canvas>
    <script src="dist/game.js"></script>
</body>
</html>
```

Later, once we compile our TypeScript code, you can right-click `index.html` and choose **Open with Live Server** (or click **Go Live** in the VS Code status bar) to play the game in your browser.

### Creating the game loop

Every real-time game is driven by a **game loop**: a repeating cycle that reads input, updates the game state, clears the screen, and redraws every object at around 60 frames per second.

Create `src/game.ts` with our initial player square, keyboard listeners, boundary checks, and `requestAnimationFrame` loop:

```typescript
// 1. Setup Canvas and Context
const canvas = document.getElementById('gameCanvas') as HTMLCanvasElement;
const ctx = canvas.getContext('2d')!;

// 2. Game State
let player = {
    x: 50,
    y: 50,
    size: 30,
    speed: 5
};

// Track which keys are pressed
const keys: { [key: string]: boolean } = {};

window.addEventListener('keydown', (e) => keys[e.key] = true);
window.addEventListener('keyup', (e) => keys[e.key] = false);

// 3. The Update Logic
function update() {
    if (keys['ArrowUp']) player.y -= player.speed;
    if (keys['ArrowDown']) player.y += player.speed;
    if (keys['ArrowLeft']) player.x -= player.speed;
    if (keys['ArrowRight']) player.x += player.speed;

    // Boundary checks
    player.x = Math.max(0, Math.min(canvas.width - player.size, player.x));
    player.y = Math.max(0, Math.min(canvas.height - player.size, player.y));
}

// 4. The Draw Logic
function draw() {
    // Clear the canvas every frame
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Draw Player
    ctx.fillStyle = 'blue';
    ctx.fillRect(player.x, player.y, player.size, player.size);
}

// 5. The Game Loop
function gameLoop() {
    update();
    draw();
    requestAnimationFrame(gameLoop);
}

// Start the game
gameLoop();
```

Notice how `update()` and `draw()` are kept separate: `update()` modifies coordinates and clamps the player inside the canvas boundaries using `Math.max` and `Math.min`, while `draw()` wipes the previous frame with `ctx.clearRect()` and renders the blue player square at its new position.

Now compile `src/game.ts` to `dist/game.js` using the TypeScript compiler:

```console
npx tsc
```

> [!TIP]
> To keep the compiler running and automatically recompile your code whenever you save changes, start `tsc` in watch mode:
>
> ```console
> npx tsc --watch
> ```

Open `index.html` with Live Server, and you should see a blue square that moves smoothly with the arrow keys!

### Adding the enemy and collision detection

Moving a square around an empty canvas gets boring quickly, so let's introduce obstacles to dodge. We will create an `Enemy` class that spawns just off the right edge of the canvas at a random height and speed, then scrolls toward the left edge. Once an enemy leaves the screen on the left, it wraps back to the right at a new random height.

Add the `Enemy` class to `src/game.ts`:

```typescript
class Enemy {
    x: number;
    y: number;
    size: number;
    speed: number;

    constructor(canvasWidth: number, canvasHeight: number) {
        this.size = 25;
        this.x = canvasWidth; // Start off-screen to the right
        this.y = Math.random() * (canvasHeight - this.size);
        this.speed = 2 + Math.random() * 3; // Random speed between 2 and 5
    }

    update() {
        this.x -= this.speed; // Move left
        // If it goes off-screen, reset to the right
        if (this.x + this.size < 0) {
            this.x = 800; // Assuming canvas width is 800
            this.y = Math.random() * (400 - this.size);
        }
    }

    draw(ctx: CanvasRenderingContext2D) {
        ctx.fillStyle = 'red';
        ctx.fillRect(this.x, this.y, this.size, this.size);
    }
}
```

Next, we need a way to detect when two squares overlap. We can use **Axis-Aligned Bounding Box (AABB)** collision detection, which returns `true` whenever both the horizontal and vertical projections of two rectangles overlap:

```typescript
function checkCollision(rect1: any, rect2: any): boolean {
    return (
        rect1.x < rect2.x + rect2.size &&
        rect1.x + rect1.size > rect2.x &&
        rect1.y < rect2.y + rect2.size &&
        rect1.y + rect1.size > rect2.y
    );
}
```

Now create an array of three enemies and update `update()` and `draw()` to move them, render them in red, and check for collisions with the player. For now, colliding with an enemy logs `"Hit!"` to the browser console and resets the player's position:

```typescript
const enemies: Enemy[] = [
    new Enemy(canvas.width, canvas.height),
    new Enemy(canvas.width, canvas.height),
    new Enemy(canvas.width, canvas.height)
];

function update() {
    // ... (Keep previous player movement code here)

    enemies.forEach(enemy => {
        enemy.update();

        // Check for collision
        if (checkCollision(player, enemy)) {
            console.log("Hit!");
            // Reset player position as a penalty
            player.x = 50;
            player.y = 50;
        }
    });
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Draw Player
    ctx.fillStyle = 'blue';
    ctx.fillRect(player.x, player.y, player.size, player.size);

    // Draw Enemies
    enemies.forEach(enemy => enemy.draw(ctx));
}
```

### Keeping Score

Dodging enemies is much more rewarding when the game tracks how long you survive. Let's add a live score counter and a session high score so players have something to beat.

Start by declaring `score` and `highScore` near your `player` definition at the top of `src/game.ts`:

```typescript
let score: number = 0;
let highScore: number = 0;
```

In `update()`, we increment `score` by `0.1` on every frame (roughly 6 points per second at 60 FPS). When the player hits an enemy, we check whether the current score beats `highScore` before resetting `score` back to `0`:

```typescript
function update() {
    // ... (Your previous player movement code)

    // Increase score slowly while alive
    score += 0.1;

    enemies.forEach(enemy => {
        enemy.update();

        if (checkCollision(player, enemy)) {
            // Update High Score before resetting
            if (score > highScore) {
                highScore = Math.floor(score);
            }

            // Reset game state on hit
            score = 0;
            player.x = 50;
            player.y = 50;
        }
    });
}
```

Finally, draw both values in the top-left corner of the canvas at the end of `draw()`. Using `Math.floor(score)` hides the fractional increments so the player sees clean whole numbers:

```typescript
function draw() {
    // ... (Clear canvas and draw player/enemies)

    // Set font styles
    ctx.fillStyle = "black";
    ctx.font = "20px Arial";

    // Draw Current Score
    // Math.floor removes the decimals from our 0.1 increments
    ctx.fillText(`Score: ${Math.floor(score)}`, 20, 30);

    // Draw High Score
    ctx.fillText(`Best: ${highScore}`, 20, 60);
}
```

### Providing a Power-Up

To add a risk-reward element to the gameplay, let's place a collectible power-up on the canvas that temporarily doubles the player's movement speed.

First, define a `PowerUp` class. Unlike the square player and enemies, we will render the power-up as a gold circle using `ctx.arc()` so it stands out immediately:

```typescript
class PowerUp {
    x: number;
    y: number;
    size: number = 15;
    active: boolean = true;

    constructor(canvasWidth: number, canvasHeight: number) {
        this.x = Math.random() * (canvasWidth - this.size);
        this.y = Math.random() * (canvasHeight - this.size);
    }

    draw(ctx: CanvasRenderingContext2D) {
        if (!this.active) return;
        ctx.fillStyle = 'gold'; // Shiny gold color
        ctx.beginPath();
        // Drawing a circle for the power-up
        ctx.arc(this.x + this.size / 2, this.y + this.size / 2, this.size / 2, 0, Math.PI * 2);
        ctx.fill();
    }
}
```

Next, extend the `player` object with `baseSpeed` and `boostTimer` so we know how long the speed boost should last and what speed to restore afterward. Also create an instance of `PowerUp`:

```typescript
let player = {
    x: 50,
    y: 50,
    size: 30,
    baseSpeed: 5,
    speed: 5,
    boostTimer: 0 // Frames remaining for the boost
};

let currentPowerUp: PowerUp | null = new PowerUp(canvas.width, canvas.height);
```

In `update()`, check whether the player touches an active power-up. Collecting it deactivates the power-up, doubles `player.speed` to `10`, and sets `boostTimer` to `300` frames (about 5 seconds at 60 FPS). Each subsequent frame decrements `boostTimer` until it reaches zero and resets the speed back to `baseSpeed`:

```typescript
function update() {
    // 1. Handle Movement
    if (keys['ArrowUp']) player.y -= player.speed;
    if (keys['ArrowDown']) player.y += player.speed;
    if (keys['ArrowLeft']) player.x -= player.speed;
    if (keys['ArrowRight']) player.x += player.speed;

    // 2. Power-Up Collision
    if (currentPowerUp && currentPowerUp.active && checkCollision(player, currentPowerUp)) {
        currentPowerUp.active = false;
        player.speed = 10;       // Double speed!
        player.boostTimer = 300; // Lasts for 300 frames (~5 seconds at 60fps)
    }

    // 3. Boost Timer Countdown
    if (player.boostTimer > 0) {
        player.boostTimer--;
    } else {
        player.speed = player.baseSpeed; // Reset speed
    }

    // 4. Enemy and Boundary Logic... (keep previous code)
}
```

Finally, update `draw()` so the player turns `'cyan'` while the speed boost is active—giving clear visual feedback—and render `currentPowerUp` on the canvas:

```typescript
function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Change color if boosted
    ctx.fillStyle = player.boostTimer > 0 ? 'cyan' : 'blue';
    ctx.fillRect(player.x, player.y, player.size, player.size);

    // Draw the power-up
    if (currentPowerUp) currentPowerUp.draw(ctx);

    // Draw Enemies and Score... (keep previous code)
}
```

### Starting the Game

Right now, the game jumps straight into the action as soon as the page loads, and hitting an enemy silently resets your score. Real arcade games use a **state machine** to separate the title screen, active gameplay, and game-over screen.

We can model those states cleanly with a TypeScript union type:

```typescript
type GameState = "START" | "PLAYING" | "GAMEOVER";
let currentState: GameState = "START";
```

Next, update the `keydown` listener so pressing `Enter` on the `"START"` or `"GAMEOVER"` screen calls a `resetGame()` helper and transitions into `"PLAYING"`. Notice how `resetGame()` restores the score, moves the player back to the starting corner, clears any active boost, and pushes all enemies back off-screen to the right:

```typescript
window.addEventListener('keydown', (e) => {
    keys[e.key] = true;

    // Press Enter to start or restart
    if (e.key === 'Enter') {
        if (currentState === "START" || currentState === "GAMEOVER") {
            resetGame();
            currentState = "PLAYING";
        }
    }
});

function resetGame() {
    score = 0;
    player.x = 50;
    player.y = 50;
    player.boostTimer = 0;
    // Reposition enemies to the right
    enemies.forEach(enemy => enemy.x = canvas.width + Math.random() * 200);
}
```

In `update()`, add an early return when `currentState !== "PLAYING"` so nothing moves on the title or game-over screens. When an enemy collides with the player, switch `currentState` to `"GAMEOVER"` instead of immediately restarting:

```typescript
function update() {
    if (currentState !== "PLAYING") return; // Skip logic if not playing

    // ... (All your player movement, enemy movement, and collision code goes here)

    // Modification: If hit, change state instead of just resetting
    enemies.forEach(enemy => {
        enemy.update();
        if (checkCollision(player, enemy)) {
            currentState = "GAMEOVER";
        }
    });
}
```

Finally, branch `draw()` on `currentState` to render the appropriate screen for each state:

```typescript
function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    if (currentState === "START") {
        ctx.fillStyle = "black";
        ctx.font = "30px Arial";
        ctx.textAlign = "center";
        ctx.fillText("SQUARE DODGER", canvas.width / 2, canvas.height / 2 - 20);
        ctx.font = "20px Arial";
        ctx.fillText("Press ENTER to Start", canvas.width / 2, canvas.height / 2 + 20);
        ctx.fillText("Use Arrow Keys to Move", canvas.width / 2, canvas.height / 2 + 50);
    }

    else if (currentState === "PLAYING") {
        // Draw player, enemies, and score as we did before
        ctx.fillStyle = player.boostTimer > 0 ? 'cyan' : 'blue';
        ctx.fillRect(player.x, player.y, player.size, player.size);
        enemies.forEach(e => e.draw(ctx));
        if (currentPowerUp) currentPowerUp.draw(ctx);

        ctx.fillStyle = "black";
        ctx.textAlign = "left";
        ctx.fillText(`Score: ${Math.floor(score)}`, 20, 30);
    }

    else if (currentState === "GAMEOVER") {
        ctx.fillStyle = "rgba(0, 0, 0, 0.7)"; // Dark overlay
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = "white";
        ctx.textAlign = "center";
        ctx.font = "40px Arial";
        ctx.fillText("GAME OVER", canvas.width / 2, canvas.height / 2);
        ctx.font = "20px Arial";
        ctx.fillText(`Final Score: ${Math.floor(score)}`, canvas.width / 2, canvas.height / 2 + 40);
        ctx.fillText("Press ENTER to Try Again", canvas.width / 2, canvas.height / 2 + 80);
    }
}
```

## Structuring the Code

Putting everything into a single `src/game.ts` file works well for prototyping, but as features accumulate it quickly becomes hard to navigate. Organizing a project into multiple files (modules) is a major step toward maintainable code: each class or helper gets its own focused file, connected via TypeScript `import` and `export` statements.

### The Project Structure

We will divide the game into logical components. Here is how your folder layout should look:

- `index.html`: The entry point.
- `src/`: Your TypeScript source files.
  - `main.ts`: The game loop and state management.
  - `player.ts`: The `Player` logic.
  - `enemy.ts`: The `Enemy` class.
  - `powerup.ts`: The `PowerUp` class.
  - `utils.ts`: Helper functions (like collision detection).
- `dist/`: Where the compiled JavaScript lives.

> [!NOTE]
> Remember to remove the old `src/game.ts` file (and `dist/game.js`), and after refactoring, make sure to update your `index.html` to point to `dist/main.js` instead of `dist/game.js`.

### Refactoring into Modules

Let's split each responsibility into its own file inside `src/`.

First, move the collision helper into `src/utils.ts`:

```typescript
export function checkCollision(rect1: any, rect2: any): boolean {
    return (
        rect1.x < rect2.x + rect2.size &&
        rect1.x + rect1.size > rect2.x &&
        rect1.y < rect2.y + rect2.size &&
        rect1.y + rect1.size > rect2.y
    );
}
```

Next, turn the player state, movement, and drawing logic into an exported `Player` class in `src/player.ts`:

```typescript
export class Player {
    x: number = 50;
    y: number = 50;
    size: number = 30;
    baseSpeed: number = 5;
    speed: number = 5;
    boostTimer: number = 0;

    update(keys: { [key: string]: boolean }, canvas: HTMLCanvasElement) {
        if (keys['ArrowUp']) this.y -= this.speed;
        if (keys['ArrowDown']) this.y += this.speed;
        if (keys['ArrowLeft']) this.x -= this.speed;
        if (keys['ArrowRight']) this.x += this.speed;

        // Boundaries
        this.x = Math.max(0, Math.min(canvas.width - this.size, this.x));
        this.y = Math.max(0, Math.min(canvas.height - this.size, this.y));

        if (this.boostTimer > 0) {
            this.boostTimer--;
        } else {
            this.speed = this.baseSpeed;
        }
    }

    draw(ctx: CanvasRenderingContext2D) {
        ctx.fillStyle = this.boostTimer > 0 ? 'cyan' : 'blue';
        ctx.fillRect(this.x, this.y, this.size, this.size);
    }
}
```

Do the same for `Enemy` in `src/enemy.ts`:

```typescript
export class Enemy {
    x: number;
    y: number;
    size: number;
    speed: number;

    constructor(canvasWidth: number, canvasHeight: number) {
        this.size = 25;
        this.x = canvasWidth;
        this.y = Math.random() * (canvasHeight - this.size);
        this.speed = 2 + Math.random() * 3;
    }

    update() {
        this.x -= this.speed;
        if (this.x + this.size < 0) {
            this.x = 800;
            this.y = Math.random() * (400 - this.size);
        }
    }

    draw(ctx: CanvasRenderingContext2D) {
        ctx.fillStyle = 'red';
        ctx.fillRect(this.x, this.y, this.size, this.size);
    }
}
```

And move `PowerUp` into `src/powerup.ts`:

```typescript
export class PowerUp {
    x: number;
    y: number;
    size: number = 15;
    active: boolean = true;

    constructor(canvasWidth: number, canvasHeight: number) {
        this.x = Math.random() * (canvasWidth - this.size);
        this.y = Math.random() * (canvasHeight - this.size);
    }

    draw(ctx: CanvasRenderingContext2D) {
        if (!this.active) return;
        ctx.fillStyle = 'gold';
        ctx.beginPath();
        ctx.arc(this.x + this.size / 2, this.y + this.size / 2, this.size / 2, 0, Math.PI * 2);
        ctx.fill();
    }
}
```

Finally, `src/main.ts` imports those building blocks and focuses solely on orchestrating game state, input, and the main loop:

```typescript
import { Player } from './player';
import { Enemy } from './enemy';
import { PowerUp } from './powerup';
import { checkCollision } from './utils';

const canvas = document.getElementById('gameCanvas') as HTMLCanvasElement;
const ctx = canvas.getContext('2d')!;

type GameState = "START" | "PLAYING" | "GAMEOVER";
let currentState: GameState = "START";

const player = new Player();
const enemies: Enemy[] = [
    new Enemy(canvas.width, canvas.height),
    new Enemy(canvas.width, canvas.height),
    new Enemy(canvas.width, canvas.height)
];
let currentPowerUp: PowerUp | null = new PowerUp(canvas.width, canvas.height);
let score = 0;

const keys: { [key: string]: boolean } = {};

window.addEventListener('keydown', (e) => {
    keys[e.key] = true;

    if (e.key === 'Enter') {
        if (currentState === "START" || currentState === "GAMEOVER") {
            resetGame();
            currentState = "PLAYING";
        }
    }
});

window.addEventListener('keyup', (e) => keys[e.key] = false);

function resetGame() {
    score = 0;
    player.x = 50;
    player.y = 50;
    player.boostTimer = 0;
    player.speed = player.baseSpeed;
    enemies.forEach(enemy => enemy.x = canvas.width + Math.random() * 200);
    currentPowerUp = new PowerUp(canvas.width, canvas.height);
}

function update() {
    if (currentState !== "PLAYING") return;

    player.update(keys, canvas);
    score += 0.1;

    if (currentPowerUp && currentPowerUp.active && checkCollision(player, currentPowerUp)) {
        currentPowerUp.active = false;
        player.speed = 10;
        player.boostTimer = 300;
    }

    enemies.forEach(enemy => {
        enemy.update();
        if (checkCollision(player, enemy)) {
            currentState = "GAMEOVER";
        }
    });
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    if (currentState === "START") {
        ctx.fillStyle = "black";
        ctx.font = "30px Arial";
        ctx.textAlign = "center";
        ctx.fillText("SQUARE DODGER", canvas.width / 2, canvas.height / 2 - 20);
        ctx.font = "20px Arial";
        ctx.fillText("Press ENTER to Start", canvas.width / 2, canvas.height / 2 + 20);
        ctx.fillText("Use Arrow Keys to Move", canvas.width / 2, canvas.height / 2 + 50);
    } else if (currentState === "PLAYING") {
        player.draw(ctx);
        enemies.forEach(e => e.draw(ctx));
        if (currentPowerUp) currentPowerUp.draw(ctx);

        ctx.fillStyle = "black";
        ctx.font = "20px Arial";
        ctx.textAlign = "left";
        ctx.fillText(`Score: ${Math.floor(score)}`, 20, 30);
    } else if (currentState === "GAMEOVER") {
        ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = "white";
        ctx.textAlign = "center";
        ctx.font = "40px Arial";
        ctx.fillText("GAME OVER", canvas.width / 2, canvas.height / 2);
        ctx.font = "20px Arial";
        ctx.fillText(`Final Score: ${Math.floor(score)}`, canvas.width / 2, canvas.height / 2 + 40);
        ctx.fillText("Press ENTER to Try Again", canvas.width / 2, canvas.height / 2 + 80);
    }
}

function gameLoop() {
    update();
    draw();
    requestAnimationFrame(gameLoop);
}

gameLoop();
```

### Compiling and Bundling

Because browsers don't natively understand TypeScript files or traditional CommonJS `require()` calls, you have two main options once you split your code into modules:

1. **ES Modules:** Set `"module": "ESNext"` in your `tsconfig.json` and load `dist/main.js` as a module in `index.html`.
2. **Bundlers (Recommended):** Tools like **Vite** or **Webpack** resolve all imports and bundle your modules into a single optimized JavaScript file for production.

Here is an updated `tsconfig.json` configured for modern ES modules and strict type-checking:

```json
{
  "compilerOptions": {
    "target": "ES2020",         /* Output modern JavaScript */
    "module": "ESNext",         /* Use modern module syntax (import/export) */
    "outDir": "./dist",         /* Redirect output to this folder */
    "rootDir": "./src",         /* Source files location */
    "strict": true,             /* Enable all strict type-checking options */
    "esModuleInterop": true,    /* Better compatibility with older libraries */
    "skipLibCheck": true,       /* Speed up compilation */
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"]       /* Look for all TS files in the src folder */
}
```

Then update the script tag in `index.html` with `type="module"`:

```html
<script type="module" src="dist/main.js"></script>
```

> [!NOTE]
> If you serve the compiled `dist/` files directly with Live Server (no bundler), browsers require explicit `.js` file extensions in relative module imports. Because `tsc` typically preserves import specifiers, make sure the emitted imports include `.js` (or use a bundler like Vite/Webpack, which resolves extensionless imports).

## Additional Features to Explore

Once your modular game loop is running cleanly, it is easy to drop in new classes and mechanics without tangling the rest of the codebase. Here are three fun upgrades to take Square Dodger even further.

### The Parallax Effect

A plain white background makes it harder to sense speed and movement. We can create a **parallax starfield** by spawning background particles of varying sizes and moving larger particles faster than smaller ones.

Create `src/background.ts` to represent each background particle:

```typescript
export class BackgroundParticle {
    x: number;
    y: number;
    size: number;
    speed: number;

    constructor(canvasWidth: number, canvasHeight: number) {
        this.x = Math.random() * canvasWidth;
        this.y = Math.random() * canvasHeight;
        this.size = Math.random() * 3 + 1; // Different sizes for depth
        this.speed = this.size * 0.5;      // Larger particles move faster (simulates depth)
    }

    update(canvasWidth: number) {
        this.x -= this.speed;
        // Reset to the right side if it goes off-screen
        if (this.x + this.size < 0) {
            this.x = canvasWidth;
            this.y = Math.random() * 400; // Randomize height on reset
        }
    }

    draw(ctx: CanvasRenderingContext2D) {
        ctx.fillStyle = "rgba(100, 100, 100, 0.5)"; // Subtle gray
        ctx.beginPath();
        ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
        ctx.fill();
    }
}
```

Import `BackgroundParticle` in `src/main.ts`, initialize 50 particles, update them during `"PLAYING"`, and make sure to draw them **first** in `draw()` so they appear behind the player and enemies:

```typescript
import { BackgroundParticle } from './background';

// Initialize 50 particles
const stars: BackgroundParticle[] = [];
for (let i = 0; i < 50; i++) {
    stars.push(new BackgroundParticle(canvas.width, canvas.height));
}

function update() {
    if (currentState !== "PLAYING") return;

    // Update background
    stars.forEach(star => star.update(canvas.width));

    // ... (Your other update logic)
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // DRAW BACKGROUND FIRST
    stars.forEach(star => star.draw(ctx));

    // DRAW GAME OBJECTS NEXT
    if (currentState === "PLAYING") {
        player.draw(ctx);
        enemies.forEach(e => e.draw(ctx));
    }
    // ...
}
```

**Why this works:** By tying each particle's speed to its size, you simulate 3D depth on a 2D plane. Smaller particles appear farther away because they drift across your field of vision more slowly.

> [!TIP]
> **The "Trail" Effect:** Instead of clearing the entire canvas with `ctx.clearRect()`, try drawing a semi-transparent white rectangle over the screen every frame:
>
> ```typescript
> ctx.fillStyle = "rgba(255, 255, 255, 0.3)";
> ctx.fillRect(0, 0, canvas.width, canvas.height);
> ```
>
> Because each frame only partially fades out the previous one, moving objects leave a smooth **motion blur** trail behind them!

### A Shooting Mechanic

Dodging is fun, but fighting back turns Square Dodger into an arcade space shooter. Let's add a `Projectile` class so the player can fire orange lasers by pressing the Spacebar.

Create `src/projectile.ts`:

```typescript
export class Projectile {
    x: number;
    y: number;
    size: number = 5;
    speed: number = 10;
    active: boolean = true;

    constructor(x: number, y: number) {
        this.x = x;
        this.y = y;
    }

    update() {
        this.x += this.speed; // Move right
        // Deactivate if off-screen
        if (this.x > 800) this.active = false;
    }

    draw(ctx: CanvasRenderingContext2D) {
        ctx.fillStyle = "orange";
        ctx.fillRect(this.x, this.y, this.size * 2, this.size);
    }
}
```

Next, import `Projectile` in `src/main.ts`, keep an array of active projectiles, and spawn a new bullet at the player's front edge whenever the Spacebar is pressed during `"PLAYING"`:

```typescript
import { Projectile } from './projectile';

let projectiles: Projectile[] = [];

// Inside your keydown listener
window.addEventListener('keydown', (e) => {
    if (e.code === 'Space' && currentState === "PLAYING") {
        // Spawn bullet at player position
        projectiles.push(new Projectile(player.x + player.size, player.y + player.size / 2));
    }
});
```

In `update()`, move every projectile, check for collisions with enemies (resetting hit enemies back off-screen and awarding `+10` bonus points), and filter out any inactive projectiles so the array doesn't grow forever:

```typescript
function update() {
    if (currentState !== "PLAYING") return;

    // 1. Update Projectiles
    projectiles.forEach((projectile) => {
        projectile.update();

        // 2. Check collision with enemies
        enemies.forEach((enemy) => {
            if (checkCollision(projectile, enemy)) {
                // Deactivate bullet on hit
                projectile.active = false;

                // Reset enemy to the right side (simulates a new one appearing)
                enemy.x = canvas.width + Math.random() * 200;
                enemy.y = Math.random() * (canvas.height - enemy.size);

                score += 10; // Bonus points for shooting!
            }
        });
    });

    // 3. Clean up inactive projectiles (Memory Management)
    projectiles = projectiles.filter(p => p.active);

    // ... rest of your update logic
}
```

Remember to also render the projectiles inside the `"PLAYING"` branch of `draw()` (and clear `projectiles = []` inside `resetGame()`):

```typescript
projectiles.forEach(p => p.draw(ctx));
```

### Having a Boss Enemy

Once players reach a higher score, regular enemies won't feel as threatening. Let's introduce a `Boss` enemy that enters the arena once the score reaches `100`. Unlike standard enemies, the boss stops near the right side of the screen, weaves up and down in a smooth sine wave, and displays a health bar that takes five hits to deplete.

Create `src/boss.ts`:

```typescript
export class Boss {
    x: number;
    y: number;
    size: number = 80; // Much bigger!
    health: number = 5;
    active: boolean = false;
    speed: number = 2;
    angle: number = 0; // Used for the sine wave movement

    constructor(canvasWidth: number) {
        this.x = canvasWidth + 100;
        this.y = 150;
    }

    update(canvasHeight: number) {
        if (!this.active) return;

        // Move into view, then stop at the 600px mark
        if (this.x > 600) {
            this.x -= this.speed;
        }

        // Vertical Sine Wave Movement
        this.angle += 0.05;
        this.y += Math.sin(this.angle) * 3;

        // Keep within bounds
        this.y = Math.max(0, Math.min(canvasHeight - this.size, this.y));
    }

    draw(ctx: CanvasRenderingContext2D) {
        if (!this.active) return;

        // Draw Boss Body
        ctx.fillStyle = "purple";
        ctx.fillRect(this.x, this.y, this.size, this.size);

        // Draw Health Bar above Boss
        ctx.fillStyle = "red";
        const healthBarWidth = (this.health / 5) * this.size;
        ctx.fillRect(this.x, this.y - 20, healthBarWidth, 10);
    }
}
```

In `src/main.ts`, import `Boss`, instantiate it, and wire up the trigger, bullet collision, and instant game-over collision inside `update()`:

```typescript
import { Boss } from './boss';

let boss = new Boss(canvas.width);

function update() {
    if (currentState !== "PLAYING") return;

    // 1. Trigger Boss at 100 points
    if (Math.floor(score) >= 100 && !boss.active) {
        boss.active = true;
    }

    if (boss.active) {
        boss.update(canvas.height);

        // 2. Check Bullet vs Boss
        projectiles.forEach(p => {
            if (p.active && checkCollision(p, boss)) {
                p.active = false;
                boss.health -= 1;

                if (boss.health <= 0) {
                    boss.active = false;
                    score += 50; // Big bonus!
                    boss.health = 5; // Reset for next time
                    boss.x = canvas.width + 100; // Move away
                }
            }
        });

        // 3. Check Player vs Boss (Insta-death)
        if (checkCollision(player, boss)) {
            currentState = "GAMEOVER";
        }
    }

    // ... rest of your update logic
}
```

Finally, call `boss.draw(ctx);` inside the `"PLAYING"` branch of `draw()`, and reset `boss.active = false`, `boss.health = 5`, and `boss.x = canvas.width + 100` in `resetGame()` so restarting after a game over gives the player a clean slate.

## Conclusion about vibe coding a game in TypeScript

Vibe coding with Google Gemini and GitHub Codespaces is an incredible way to learn and start building projects. Starting from nothing more than an idea, we set up a reproducible devcontainer, built a working HTML5 Canvas game loop in TypeScript, added enemies, scoring, power-ups, and game states, and refactored the prototype into modular files ready for features like parallax stars, shooting, and a boss fight.

If you want to keep experimenting with Square Dodger, try adding sound effects with the Web Audio API, persisting high scores in `localStorage`, or switching the build to Vite for hot module reloading. With a clean modular structure and AI-assisted coding, iterating on new game mechanics takes only minutes!
