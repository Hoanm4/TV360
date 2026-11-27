# TV360 – Landing page (Vững Xây)

Static site, no build step.

- `index.html` – trang chính
- `assets/` – ảnh SVG
- `vendor/`, `support.js` – runtime render (giữ nguyên)

Chạy local: `python3 -m http.server` rồi mở http://localhost:8000

Deploy: Vercel → Add New Project → import repo này → Framework Preset: **Other**, để trống Build Command / Output Directory → Deploy.
