# Glassmorphism Neon Calculator

A stunning, modern web-based calculator featuring a futuristic **Glassmorphism UI** combined with a vibrant, animated **Neon Border**. Built purely with HTML, CSS, and vanilla JavaScript.

## ✨ Features

- **Futuristic Glassmorphism:** Uses CSS backdrop filters, subtle inner borders, and transparency to achieve a sleek "frosted glass" effect.
- **Dynamic Neon Border:** An animated, multi-colored border that flows seamlessly around the calculator casing.
- **Advanced Cursor Deletion (DEL):** Unlike basic calculator builds, this version features an intelligent backspace function that removes characters precisely where your cursor is positioned, rather than just slicing from the end.
- **Hover & Click Physics:** Micro-interactions that scale up on hover with reactive glow changes and depress organically when clicked.
- **Responsive Layout:** Centered perfectly using Flexbox with smooth parallax positioning on hover.

## 🛠️ Built With

- **HTML5:** Semantic structural layout.
- **CSS3:** Advanced styling featuring CSS variables, gradients, pseudo-elements (`::before`/`::after`), and custom keyframe animations.
- **JavaScript (Vanilla):** Light logic handling button inputs, safe cursor deletion manipulation, and expression evaluations.

## 🔬 Deep Dive: Neon Border Animation

The glowing, moving border is achieved using layered pseudo-elements and CSS `@keyframes`. Here is a breakdown of how it works under the hood:

1. **The Core Canvas:** The `.calculator` wrapper uses `position: relative` and `overflow: hidden` to restrict its layout boundaries.
2. **The Animated Background (`::before`):** - Placed exactly 2px wider than the calculator box (`top: -2px`, etc.) and set to `z-index: -2` to sit in the back.
   - It utilizes a linear gradient consisting of multiple vibrant cyan, blue, and purple stop-points.
   - By stretching the gradient to `background-size: 400%`, it pushes the rest of the colors out of view, setting the stage for movement.
3. **The Core Keyframes:**
   ```css
   @keyframes neonBorder {
       0%   { background-position: 0% 50%; }
       50%  { background-position: 100% 50%; }
       100% { background-position: 0% 50%; }
   }

## 📸 Screenshot
<img width="1366" height="768" alt="Preview" src="https://github.com/user-attachments/assets/1c32bbd8-2762-46da-8a98-40b1fdb994dd" />
