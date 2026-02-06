# Generative Art - Chaikin Curves

A mesmerizing generative art piece built with p5.js that creates flowing, organic curves using the Chaikin curve smoothing algorithm. Each artwork is unique yet reproducible through seed-based random generation.

## Features

### 🎨 Color Palette
- **#F9DBBD** - Soft peach
- **#FCA17D** - Warm coral
- **#DA627D** - Rose pink
- **#9A348E** - Deep purple
- **#0D0628** - Dark navy

Colors cycle sequentially through each curve, creating a rhythmic visual flow.

### 🌱 Seed-Based Generation
- Uses deterministic random number generation (Mulberry32 algorithm)
- Same seed always produces the same artwork
- Perfect for sharing and reproducing specific designs
- Default seed: `12345`

### ✨ Smooth Curve Animation
- Curves draw progressively from start to finish
- Watch as each line flows across the canvas
- Adjustable animation speed (50-1000 pixels/second)
- Pause/Resume controls

### 🎛️ Fully Configurable
All parameters are adjustable in real-time:
- **Box Size** (30-100px) - Size of each grid cell
- **Gap** (10-50px) - Spacing between boxes
- **Points** (3-15) - Number of random points per curve
- **Iterations** (1-5) - Chaikin smoothing iterations
- **Speed** (50-1000) - Animation speed in pixels/second

## How It Works

### The Algorithm

1. **Grid Generation**: Canvas is divided into a grid of boxes with configurable size and gaps
2. **Point Creation**: Random points are generated within each box using seeded RNG
3. **Chaikin Smoothing**: The corner-cutting algorithm progressively smooths the polyline:
   - Each line segment is replaced by two new points at 1/4 and 3/4 positions
   - Process repeats for specified iterations
   - Results in beautifully smooth, organic curves
4. **Color Assignment**: Colors cycle sequentially through the palette
5. **Animation**: Curves draw one by one with configurable speed

### Chaikin Curve Algorithm

The Chaikin algorithm is a corner-cutting technique that creates smooth curves from polygonal lines:

```
For each iteration:
  For each line segment P1→P2:
    Q = 0.75*P1 + 0.25*P2
    R = 0.25*P1 + 0.75*P2
    Replace P1→P2 with Q→R
```

More iterations = smoother curves, but also more points to draw.

## Usage

### Getting Started

1. Open `index.html` in a web browser
2. Watch the animation draw the curves
3. Adjust parameters using the control panel
4. Enter different seed values to explore new designs

### Controls

- **Seed**: Enter any number to generate a specific pattern
- **Box Size**: Adjust the size of grid cells
- **Gap**: Change spacing between cells
- **Points**: More points = more complex curves
- **Iterations**: Higher values = smoother curves
- **Speed**: Control animation speed
- **Regenerate**: Create new artwork with current seed
- **Pause/Resume**: Control animation playback

### Tips for Best Results

- **For organic flows**: Use 5-9 points with 3-4 iterations
- **For geometric patterns**: Use 3-4 points with 1-2 iterations
- **For fast previews**: Set speed to 500-1000
- **For meditative viewing**: Set speed to 50-100
- **Interesting seeds to try**: `42`, `2024`, `99999`, `7777`, `12345`

## Technical Details

### Dependencies
- p5.js (v1.7.0) - Loaded from CDN

### Browser Compatibility
Works in all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript
- CSS3

### Performance
- Optimized for smooth 60fps animation
- Handles hundreds of curves efficiently
- Delta-time based animation for consistent speed

## Customization

### Changing Colors
Edit the `COLOR_PALETTE` array in the code:
```javascript
let COLOR_PALETTE = [
    '#F9DBBD',
    '#FCA17D',
    '#DA627D',
    '#9A348E',
    '#0D0628'
];
```

### Adjusting Canvas Size
Modify `canvasWidth` and `canvasHeight`:
```javascript
let canvasWidth = 800;
let canvasHeight = 600;
```

### Background Color
Change the RGB values in `background()`:
```javascript
background(250, 248, 245); // Soft warm white
```

## Math Behind the Magic

### Seeded Random (Mulberry32)
A fast, high-quality pseudorandom number generator that ensures reproducibility:
```javascript
function seededRandom(seed) {
    return function() {
        let t = seed += 0x6D2B79F5;
        t = Math.imul(t ^ t >>> 15, t | 1);
        t ^= t + Math.imul(t ^ t >>> 7, t | 61);
        return ((t ^ t >>> 14) >>> 0) / 4294967296;
    }
}
```

### Color Cycling
Colors are assigned sequentially using modulo arithmetic:
```javascript
colorIndex = (colorIndex + 1) % COLOR_PALETTE.length;
```

## License

Free to use and modify. Created with p5.js and love for generative art.

## Inspiration

This project explores:
- Procedural generation
- Deterministic randomness
- Curve smoothing algorithms
- Color theory and harmony
- Animation and timing

## Future Ideas

- [ ] Export as SVG or PNG
- [ ] Multiple curve styles (closed loops, spirals)
- [ ] Gradient fills
- [ ] Interactive drawing mode
- [ ] Gallery of featured seeds
- [ ] Sound reactive animations
- [ ] 3D variations

---

**Enjoy creating beautiful, reproducible generative art! 🎨**

*Try seed `42` for a cosmic experience, or `2024` for something contemporary.*