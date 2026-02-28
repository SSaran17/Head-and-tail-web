# Head & Tail — Creative Studio

A sleek, dark-themed creative studio website with an animated login page, particle background, and scroll-driven color transition.

## 🗂 File Structure

```
headandtail/
├── index.html    # Main HTML structure
├── style.css     # All styles (dark theme, animations, responsive)
├── script.js     # Interactivity: cursor, particles, scroll effects
└── README.md
```

## ✨ Features

- **Animated Login Page** — Email/password form with Google & GitHub social login buttons
- **Custom Cursor** — Smooth trailing ring cursor with hover state
- **3D Particle Canvas** — 80 depth-aware particles that react to mouse movement
- **B&W → Color Transition** — Particles shift from grayscale to full color as you scroll
- **Scroll Reveal Animations** — Elements fade in as they enter the viewport
- **Magnetic Buttons** — Hover effect that subtly pulls buttons toward the cursor
- **Animated Stat Counters** — Numbers count up when scrolled into view
- **Fully Responsive** — Mobile-friendly layout at 768px breakpoint

## 🚀 Getting Started

No build tools required. Just open `index.html` in a browser or serve it locally:

```bash
# Python
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

Then visit `http://localhost:8080`.

## 🎨 Customization

### Colors
Edit the CSS variables at the top of `style.css`:

```css
:root {
  --black:   #0a0a0a;
  --white:   #f5f5f0;
  --accent1: #e63946;  /* red */
  --accent2: #f4a261;  /* orange */
  --accent3: #2a9d8f;  /* teal */
  --accent4: #c77dff;  /* purple */
}
```

### Contact Email
Replace `headsandtailsorg@gmail.com` in `index.html` with your own email address.

### Particle Count
In `script.js`, change the `COUNT` value:

```js
const COUNT = 80; // increase or decrease particle density
```

## 🛠 Tech Stack

- Vanilla HTML, CSS, JavaScript (no frameworks)
- [Google Fonts](https://fonts.google.com/) — Playfair Display, DM Sans, Cormorant Garamond
- Canvas API for particle animation

## 📄 License

MIT — free to use and modify.
