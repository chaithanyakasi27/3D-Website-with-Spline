# 🌐 3D Website Landing Page (Spline + WebGL)

A modern **3D landing page** built with **HTML, CSS, and Spline**, featuring smooth scroll animations, gradient effects, and a fully responsive layout.  
This project demonstrates how to integrate **interactive 3D content on the web** using lightweight frontend tools.

---

## 🎥 Demo Video
👉 **YouTube:**  
[![3D Website Demo](https://img.youtube.com/vi/6Dmhy4kUWec/0.jpg)](https://www.youtube.com/watch?v=6Dmhy4kUWec)

👉 **GitHub Preview:**  
https://github.com/chaithanyakasi27/3D-Website-with-Spline/blob/main/video/3dwebsite_with_spline.mp4

---

---

## ✨ Features

- 🎨 Modern dark UI with animated gradient background  
- 🧠 Interactive **3D model** embedded using **Spline**  
- ✨ Smooth scroll animations using **AOS (Animate On Scroll)**  
- 📱 Fully responsive (Desktop, Tablet, Mobile)  
- ⚡ No framework – pure **HTML + CSS + JS**  
- 🎯 Clean layout suitable for portfolios or product landing pages  

---

## 🛠️ Tech Stack

- **HTML5**
- **CSS3** (Flexbox, Media Queries, Animations)
- **Spline Viewer**
- **AOS (Animate On Scroll)**
- **WebGL (via Spline)**

---

## 📂 Project Structure

```bash
3d-website/
│
├── index.html        # Main HTML file
├── style.css         # Styles & responsive design
├── gradient.png      # Background gradient image
└── README.md         # Project documentation
```

---

## 🚀 How to Run Locally

### Option 1: Open directly
Double-click **index.html**  
(Works best with a local server)

### Option 2: VS Code Live Server (Recommended)

1. Install **Live Server** extension
2. Right-click `index.html`
3. Select **Open with Live Server**

---

## 🧩 3D Model Integration (Spline)

```html
<spline-viewer
  class="robot-3d"
  url="https://prod.spline.design/o7iHSd2VqAQyrOFn/scene.splinecode">
</spline-viewer>
```

Replace the URL with your own Spline scene link.

---

## 🎞️ Animations (AOS)

```html
<link rel="stylesheet" href="https://unpkg.com/aos@next/dist/aos.css" />
<script src="https://unpkg.com/aos@next/dist/aos.js"></script>
<script>
  AOS.init();
</script>
```

---

## 📱 Responsive Design

- Desktop: Full 3D experience  
- Tablet: Scaled model and adjusted layout  
- Mobile: Optimized text and hidden navigation  

---

## 🎯 Use Cases

- Personal portfolio landing page
- 3D product showcase
- Creative agency website
- WebGL experiments

---

## 👤 Author

**Chaithanya Kasireddy**  
Machine Learning Engineer | 3D | Generative AI  

---

## 📜 License

For educational and portfolio use only.
