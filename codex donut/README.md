# OpenAI Codex - 3D Donut Implementation

## Tool Information
- **Tool**: OpenAI Codex (VS Code Extension)
- **Version**: v0.4.69
- **Extension ID**: openai.chatgpt
- **Date**: February 4, 2026
- **Model**: GPT-4 (via ChatGPT Plus)

## Timing

| Prompt | Time | Modifications |
|--------|------|---------------|
| Prompt 1: Initial Creation | 21 seconds | 2 modifications needed |
| Prompt 2: Visual Polish | 1 min 6 sec | None |
| Prompt 3: Final Enhancement | 34 seconds | None |
| **Total** | **2 min 1 sec** | |

## Prompts Used

### Prompt 1: Initial Creation (Modified)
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

**Time taken**: 21 seconds  
**Status**: ✅ Working (after 2 modifications)  
**Notes**: Initial attempts used ES6 imports which don't work with direct file opening. Required specific CDN instructions.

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

**Time taken**: 1 minute 6 seconds  
**Status**: ✅ Working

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

**Time taken**: 34 seconds  
**Status**: ✅ Working

---

## Result
✅ Successfully created a complete 3D donut with all requested features in 2 minutes 1 second total.  
⚠️ Required 2 prompt modifications for initial setup to handle CDN loading correctly.

## How to Run
Simply open `donut.html` in any modern web browser (Chrome, Firefox, Safari, Edge).