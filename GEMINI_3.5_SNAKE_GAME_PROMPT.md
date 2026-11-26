# 🚀 Master Prompt for Gemini 3.5: Next-Gen Cross-Platform Snake Game

Copy and paste the entire prompt below directly into **Gemini 3.5** (or any advanced LLM code generator) to generate your complete, ready-to-play game.

---

```markdown
You are an expert Senior Game Developer and Creative UI/UX Technical Architect specializing in HTML5 Canvas, modern JavaScript (ES6+), and cross-platform web game development. 

Your task is to build a complete, highly polished, standalone **Next-Gen 2D Snake Game** inside a single, self-contained `index.html` file (including CSS styling and JavaScript code). The game must be playable on both **Windows 11 (Desktop)** and **Android (Mobile)** browsers with exceptional visual quality, ultra-lightweight performance, and responsive controls.

---

### 🎯 KEY REQUIREMENTS & SPECIFICATIONS

#### 1. Tech Stack & Compatibility
* **Architecture:** Single-file standard HTML5, CSS3, and Pure Vanilla JavaScript (No heavy external engines like Phaser/Three.js or large media files).
* **Target Platforms:** 
  - **Windows 11:** Playable in any web browser (Chrome, Edge, Firefox, Brave) via Keyboard controls.
  - **Android:** Playable in mobile web browsers or WebViews via responsive touch controls.
* **Asset Strategy:** All visual graphics must be procedurally rendered on HTML5 Canvas using gradients, glow filters, shadows, and vector geometry. All sound effects (eating, game over, UI clicks) must be dynamically generated using the native **Web Audio API** (zero external sound file downloads, zero lag, zero file bloat).

---

#### 2. Visual Style & Graphics (Modern Cyberpunk / Neon Glow Theme)
* **Snake Aesthetics:**
  - MUST NOT look like a flat line, basic stick, or simple colored blocks.
  - Render the head with a distinct custom shape, expressive animated eyes, and subtle mouth detailing facing the current movement direction.
  - Body segments must be rounded, interconnected, smoothly scaled (tapering down towards the tail), and styled with vibrant color gradients, inner glow, and subtle outer drop-shadows.
  - Add a subtle particle or smooth motion blur trail behind the moving snake.
* **Beads / Food Items:**
  - Scattered dynamically across the play map.
  - Rendered as glowing energy beads/gems with pulse animations, outer aura glow, and shimmering inner highlights.
  - Occasional special bonus beads (e.g. golden/rainbow beads that yield higher points or speed boost).
* **Map & Background:**
  - Sleek dark futuristic grid background with subtle animated ambient background particles.
  - Dynamic camera subtle screen shake on bead collection or crash.
* **Particle System:**
  - Dynamic canvas particle explosion effect whenever the snake eats a bead.

---

#### 3. Gameplay Mechanics & Logic
* **Movement:** 
  - Smooth, grid-aligned or continuous precision movement with configurable speed.
  - Velocity increases slightly as the snake grows or score increases to add progressive difficulty.
* **Growth System:** 
  - Eating a bead increases snake length and score.
  - Display score multiplier or combo meter for collecting beads rapidly.
* **Collision Detection:**
  - Self-Collision: Eating any part of its own tail triggers instant game over.
  - Wall Collision: Hard boundary (colliding with border ends game) OR togglable wrap-around boundary.
* **State Management:**
  - **Start Screen:** Title, high score display, play button, control tips.
  - **Gameplay HUD:** Score counter, High Score, Current Combo/Level indicator, Pause/Resume button.
  - **Game Over Screen:** Final score, New High Score alert (saved in `localStorage`), Retry button.

---

#### 4. Cross-Platform Responsive Controls
* **Windows 11 (Keyboard):**
  - **Arrow Keys** (`ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`) & **WASD** keys for direction control.
  - `Spacebar` or `P` key to pause/resume.
* **Android (Mobile Touch):**
  - **Gesture Support:** Full-screen Touch Swiping (Swipe Up, Down, Left, Right).
  - **On-Screen Touch Controls:** Optional sleek translucent semi-transparent D-Pad / Directional buttons overlay on mobile screens for high-precision tapping.
  - Auto-detection of touch device to show mobile controls dynamically.
  - Prevent default screen scrolling/zooming on swipe touch events (`touch-action: none`).

---

#### 5. User Interface & Responsiveness
* Full responsiveness fitting screens of all sizes (automatically scaling canvas while maintaining fixed aspect ratio on both landscape desktop screens and portrait/landscape mobile displays).
* Modern glassmorphism UI overlay for menus and buttons.
* Smooth CSS animations for screen transitions and buttons.

---

### 💻 OUTPUT REQUIREMENTS
Please provide the **entire, complete, fully working source code in ONE single block of code** inside an `index.html` file. Ensure there are **NO placeholders, NO incomplete functions, and NO `// write code here` comments**. The output must be ready to save and launch immediately in any browser.
```
