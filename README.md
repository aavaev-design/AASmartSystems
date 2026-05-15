# AAsmartSystems — Intelligent Orchestration

A high-performance, cinematic landing page featuring a dynamic, WebGPU-accelerated 3D data network visualization. Built for **AAsmartSystems**, a company specializing in AI Automation, AI Agents, and BPMN orchestration.

## 🚀 Features

- **WebGPU Data Network**: A real-time compute-shader-driven network of 3,000+ crystalline nodes and dynamic connection lines.
- **Cinematic Visuals**: Dark-mode aesthetic with stark glowing accents, glassmorphism UI, and premium typography.
- **Scroll-Driven Storytelling**: An immersive journey through the platform's value pillars via smooth camera transitions.
- **Live Settings Menu**: An interactive debug/tuning panel (press **`S`**) to adjust the visualization in real-time, including:
  - Node Density & Flow Speed
  - Line Thickness & Growth Speed
  - Pulse Frequency & Rendering Intensity
  - Depth of Field (DoF) and Bokeh settings
- **Responsive Design**: Fully optimized for desktop and mobile experiences.

## 🛠️ Technology Stack

- **Core**: HTML5, Vanilla CSS3, Javascript (ES6+)
- **Graphics**: [Three.js](https://threejs.org/) with WebGPU Renderer
- **Shaders**: TSL (Three.js Shading Language) for GPU compute and material logic
- **Fonts**: Geist and JetBrains Mono (Google Fonts)

## 📦 Getting Started

### Prerequisites
- A modern web browser with **WebGPU** support (e.g., Chrome 113+, Edge 113+).

### Running Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/aavaev-design/AASmartSystems.git
   ```
2. Serve the directory using a local HTTP server (required for WebGPU module imports):
   ```bash
   # Using npx
   npx http-server
   
   # Or using Python
   python -m http.server
   ```
3. Open `index.html` in your browser.

## ⚙️ Interaction
- **Scroll**: Navigate through the system architecture stages.
- **Keyboard `S`**: Toggle the advanced visual settings panel.
- **Mouse Movement**: Interact with the data network nodes (repel/attract effect).

---

© 2026 AAsmartSystems. All rights reserved.
