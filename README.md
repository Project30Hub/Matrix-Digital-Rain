# 🟩 Matrix Digital Rain

A lightweight, dependency-free Matrix-style digital rain animation rendered on an HTML5 Canvas. Inspired by the iconic falling character effect from *The Matrix* film series.

---

## 📸 Preview

A full-screen black background with cascading columns of green Katakana characters, Latin letters, and digits — each column falling at a randomised pace with a fade trail effect.

---

## 🚀 Getting Started

No build tools, no frameworks, no installs required.

1. Clone or download the file:
   ```bash
   git clone https://github.com/Project30Hub/matrix-rain.git

  open matrix_rain.html
# or just double-click the file

⚙️ How It Works
Concept
Detail
Rendering
HTML5 <canvas> with the 2D context API
Character set
Japanese Katakana + A–Z + 0–9
Font size
16px monospace
Columns
Derived from window.innerWidth / fontSize
Frame rate
~30 FPS via setInterval(draw, 33)
Fade effect
Semi-transparent black overlay (rgba(0,0,0,0.05)) drawn each frame
Reset logic
Each column resets to the top randomly once it passes the bottom (Math.random() > 0.975)

matrix-rain/
└── matrix_rain.html   # Single self-contained file — HTML + CSS + JS

🌐 Browser Support
Works in all modern browsers that support the Canvas API:
Chrome / Chromium ✅
Firefox ✅
Safari ✅
Edge ✅
📄 License
MIT — free to use, modify, and distribute.
👤 Author
Iphile Akho Selana
Portfolio: iphileakhoselana.co.za
GitHub: @Project30Hub
Email: dev@iphileakhoselana.co.za
