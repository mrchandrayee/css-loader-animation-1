# CSS Loader Animation — Five Effects

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/css-loader-animation-1/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

Runnable recreation of the 23.77-second screen recording titled **CSS Loader Animation**.

## Loaders shown in the video

1. 🌋 Liquid Lava Loader
2. 🧊 Holographic Cube Loader
3. ⚛️ Quantum Orbit Loader
4. ⚡ Cyber Circuit Loader
5. 🌀 Infinity Portal Loader

## CSS transcribed from visible screen text

The following rules are readable in the video and are reproduced in the project:

### Liquid Lava Loader
```css
@keyframes blob {
  50% {
    border-radius: 30% 70% 60% 40% / 40% 30% 70% 60%;
    transform: scale(1.1);
  }
}

.lava {
  width: 70px;
  height: 70px;
  background: linear-gradient(45deg, #ff5f1f, #ffb703);
  border-radius: 50%;
  animation: blob 2s infinite;
}
```

### Holographic Cube Loader
```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.cube {
  width: 60px;
  height: 60px;
  border: 3px solid #67e8f9;
  transform-style: preserve-3d;
  animation: spin 3s linear infinite;
}
```

### Quantum Orbit Loader
```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.orbit {
  width: 70px;
  height: 70px;
  border: 2px solid #475569;
  border-radius: 50%;
  position: relative;
  animation: spin 2s linear infinite;
}

.orbit::before {
  content: "";
  position: absolute;
  width: 10px;
  height: 10px;
  background: #22d3ee;
  border-radius: 50%;
  top: -5px;
  left: 30px;
}
```

### Cyber Circuit Loader
```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.circuit {
  width: 80px;
  height: 80px;
  background:
    repeating-linear-gradient(
      90deg, #22c55e 0 4px, transparent 4px 8px
    ),
    repeating-linear-gradient(
      #22c55e 0 4px, transparent 4px 8px
    );
  animation: spin 6s linear infinite;
}
```

### Infinity Portal Loader
```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.portal {
  width: 70px;
  height: 70px;
  border: 5px solid transparent;
  border-top-color: #8b5cf6;
  border-right-color: #06b6d4;
  border-radius: 50%;
  animation: spin 3s linear infinite;
}
```

## Run

1. Extract the ZIP.
2. Open `index.html` in Chrome, Firefox, Safari or Edge.
3. All five loaders animate automatically. Use the Pause animations button to pause or resume them.

No dependencies, build step, external fonts, images or internet connection are required.

## Files

- `index.html` — loader preview and code snippets
- `style.css` — layout, all five loader animations and responsive styles
- `script.js` — pause/resume control
- `README.md` — transcription and setup notes

## Accuracy note

The video shows code snippets alongside the animations, and the snippets above are transcribed from the readable screen portions. Some portions of the source are not visible in the recording; the surrounding page structure and any missing implementation details have been completed to make the five demonstrations work as a standalone project. The Holographic Cube is implemented as the rotating outlined square visible in the recording.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
