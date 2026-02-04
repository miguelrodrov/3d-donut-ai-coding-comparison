# 3D Donut AI Coding Comparison 🍩

A comparison of 4 AI-powered coding tools creating a 3D donut visualization using Three.js through three iterative prompts.

## 🎯 Purpose

This repository compares the performance and output quality of different AI coding assistants when given identical prompts to create and enhance a 3D donut.

## 🤖 Tools Tested

1. **Claude Code (CLI)** v2.1.31 - Anthropic
2. **OpenAI Codex (VS Code)** v0.4.69 - OpenAI
3. **Cursor Composer 1** v[version] - Cursor
4. **GitHub Copilot (CLI)** v0.0.402 - Microsoft/GitHub

## 📊 Results Summary

| Tool | Total Time | Modifications Needed | Status |
|------|------------|---------------------|--------|
| Claude Code (CLI) v2.1.31 | 3 min 1 sec | 0 | ✅ |
| OpenAI Codex (VS Code) v0.4.69 | 2 min 1 sec | 2 | ✅ |
| Cursor Composer 1 | 1 min 0 sec | 1 | ✅ |
| GitHub Copilot (CLI) v0.0.402 | 1 min 46 sec | 1 | ✅ |

### Detailed Breakdown

#### Claude Code (CLI) v2.1.31
- **Prompt 1**: 22 seconds
- **Prompt 2**: 57 seconds
- **Prompt 3**: 1 min 42 sec
- **Total**: 3 min 1 sec
- **Modifications**: None needed

<img width="1918" height="973" alt="image" src="https://github.com/user-attachments/assets/c8b739d1-55b3-467b-b402-17c29fa063c4" />


#### OpenAI Codex (VS Code) v0.4.69
- **Prompt 1**: 21 seconds (2 modifications)
- **Prompt 2**: 1 min 6 sec
- **Prompt 3**: 34 seconds
- **Total**: 2 min 1 sec
- **Modifications**: 2 needed for CDN setup

<img width="1919" height="984" alt="image" src="https://github.com/user-attachments/assets/a9396601-52a0-4433-ba74-ae446f451dcc" />


#### Cursor Composer 1
- **Prompt 1**: 8 seconds (1 modification)
- **Prompt 2**: 19 seconds
- **Prompt 3**: 33 seconds
- **Total**: 1 min 0 sec
- **Modifications**: 1 needed for CDN setup

<img width="1914" height="981" alt="image" src="https://github.com/user-attachments/assets/3dc10894-1efa-4eb3-8e22-41db801b6fb3" />

#### GitHub Copilot (CLI) v0.0.402
- **Prompt 1**: 19 seconds (1 modification)
- **Prompt 2**: 31 seconds
- **Prompt 3**: 56 seconds
- **Total**: 1 min 46 sec
- **Modifications**: 1 needed for CDN setup

<img width="1914" height="980" alt="image" src="https://github.com/user-attachments/assets/f39db060-0534-4aad-b15f-b183979dfd71" />


## 📁 Repository Structure
```
3d-donut-ai-coding-comparison/
├── README.md (this file)
├── claude-code/
│   ├── README.md
│   └── donut.html
├── codex/
│   ├── README.md
│   └── donut.html
├── cursor/
│   ├── README.md
│   └── donut.html
└── github-copilot/
    ├── README.md
    └── donut.html
```

## 📋 Methodology

Each tool received identical prompts across three iterations.

### Prompt 1: Initial Creation

**For Claude Code (worked first try):**
```
Create a 3D donut (torus) using Three.js in a single self-contained HTML file. 

Requirements:
- Single HTML file named "donut.html" with all CSS and JavaScript embedded
- Torus geometry for the donut shape
- Basic lighting (ambient light + directional light)
- Camera positioned to view the donut clearly
- Smooth slow rotation animation
- OrbitControls so I can interact with mouse
- Brown/tan color for the donut base
- Should work by simply opening the HTML file in a browser

Make it a complete, working file that I can open directly in my browser.
```

**For Codex, Cursor, and Copilot (after initial failures):**
```
Create a 3D donut (torus) using Three.js in a single self-contained HTML file that works when opened directly in a browser.

CRITICAL REQUIREMENTS:
1. Use Three.js r150 or earlier (for compatibility)
2. Load Three.js using: <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
3. Load OrbitControls using: <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
4. Use THREE.OrbitControls (not ES6 imports)
5. All code in ONE HTML file with embedded CSS and JavaScript
6. Torus geometry for the donut
7. Basic lighting (ambient + directional)
8. Camera positioned to view the donut
9. Smooth slow rotation animation
10. Brown/tan color for donut base
11. Must work offline by simply opening the file

DO NOT use import statements. DO NOT use type="module". Use traditional <script> tags only.
```

---

### Prompt 2: Visual Polish
```
Improve the existing donut.html file by adding these enhancements:

- Add a chocolate frosting layer on top (darker brown torus slightly above the base)
- Add colorful sprinkles scattered randomly on the frosting (small spheres or cylinders)
- Improve materials with realistic shine and reflections (use MeshStandardMaterial or MeshPhongMaterial)
- Better lighting setup to make it more visually appealing
- Add a nice background color or gradient
- Keep the rotation animation and mouse controls working

Update the complete HTML file with all improvements embedded.
```

---

### Prompt 3: Final Enhancement
```
Add final production-ready touches to donut.html:

- Add realistic textures or bump maps to the frosting for depth
- Make sprinkles more 3D with proper geometries (not just dots)
- Add realistic shadows below the donut (use shadow mapping)
- Include a styled title "3D Donut" with nice typography on the page
- Add UI controls: buttons to pause/resume rotation and adjust speed
- Optimize camera angle and field of view for best presentation
- Polish overall appearance and make it look professional

Provide the complete, final HTML file with all features working.
```

## 🚀 How to View the Donuts

Each folder contains a `donut.html` file. To view:

1. Navigate to any tool's folder
2. Open `donut.html` in your browser
3. Use mouse to rotate and interact

## 🛠️ Tech Stack

- **Three.js** r128 (3D graphics library)
- **HTML5**
- **CSS3**
- **Vanilla JavaScript**

## 🎥 Video

Watch the full comparison: [YouTube Video Link]

## 🏆 Key Findings

**Fastest**: Cursor Composer 1 (1 min)  
**Most Consistent**: Claude Code (no modifications needed)  
**Most Iterations**: OpenAI Codex (2 modifications for initial setup)

All tools successfully completed the task and produced working 3D donuts with all requested features.

## 📝 Notes

- Claude Code worked with simple prompt on first try
- Codex, Cursor, and Copilot initially tried to use ES6 module imports
- CDN-based Three.js loading required specific instructions for 3/4 tools
- Once working, all tools handled iterations 2 and 3 smoothly without modifications

## 📧 Contact

Created by: Miguel Rodriguez  
GitHub: [@miguelrodrov](https://github.com/miguelrodrov)  
Date: February 4, 2026

## 📄 License

MIT License - Feel free to use this for your own AI tool comparisons!
