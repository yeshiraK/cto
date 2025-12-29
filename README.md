# Verossi — Editorial Landing Page

A minimal, editorial single-scroll landing page with strict design constraints focused on typography and architectural precision.

## Design Philosophy

**Aesthetic**: Editorial, architectural, calm, precise  
**Color Palette**: Black ink (#000000) on off-white paper (#fdfcf7)  
**Core Principle**: Minimalism through restraint

## Features

### Visual Design
- **Background**: Off-white paper (#fdfcf7)
- **Foreground**: Pure black (#000000)
- **No colors, gradients, glass morphism, or shadows**
- **Editorial and architectural aesthetic**

### CSS Grid Blueprint
- Pure CSS implementation using `linear-gradient` backgrounds
- 40px grid cells with thin black lines
- Rounded intersection nodes for architectural detail
- Sits behind content at low visual weight
- No SVG, canvas, or imported images required

### Typography
- **Title "Verossi"**: Space Mono with pixelated/bitmap rendering
  - Large, dominant, centered
  - Crisp rendering using `image-rendering: pixelated`
  - Uppercase transformation for editorial impact
  
- **Tagline**: "Editorial Typography & Design"
  - Crimson Text italic (Google Fonts)
  - Elegant serif contrast to monospace title
  - Centered below title with breathable spacing

### Animation
- Subtle fade-in animation on page load
- Gentle upward motion (translateY)
- CSS-only transitions (no JavaScript)
- Calm, unhurried timing (1.2s duration)

### Layout
- Single-scroll, centered layout
- Large whitespace and margins
- No navigation, buttons, cards, or sidebars
- Fully responsive with fluid typography scaling

## Technical Details

### Grid Implementation
The grid is created using three layered CSS gradients:

1. **Vertical lines**: `repeating-linear-gradient` every 40px
2. **Horizontal lines**: `repeating-linear-gradient` every 40px  
3. **Intersection nodes**: `radial-gradient` circles at 2px radius

All gradients use low-opacity black (`rgba(0, 0, 0, 0.08)` for lines, `0.15` for nodes) to maintain visual subtlety.

### Font Rendering
The pixelated effect on "Verossi" is achieved through:
- `image-rendering: pixelated` and `crisp-edges`
- `-webkit-font-smoothing: never`
- Heavy font-weight (700) on Space Mono
- Letter-spacing for geometric precision

### Responsive Design
Uses CSS `clamp()` for fluid typography:
- Title: `clamp(3rem, 12vw, 8rem)`
- Tagline: `clamp(1rem, 3vw, 1.5rem)`

Media queries adjust spacing and maintain grid visibility across viewport sizes.

## File Structure

```
/
├── index.html       # Semantic HTML structure
├── styles.css       # Complete styling and grid implementation
├── .gitignore       # Version control exclusions
└── README.md        # This file
```

## Usage

Simply open `index.html` in a modern web browser. No build process, dependencies, or frameworks required.

## Browser Support

Works in all modern browsers that support:
- CSS Grid
- CSS `clamp()`
- CSS custom properties
- `image-rendering` property

## Design Constraints

### ✅ DO
- Keep background #fdfcf7 and foreground #000000
- Maintain large whitespace and breathable margins
- Use only the specified fonts (Space Mono, Crimson Text)
- Keep animations subtle and calm

### ❌ DO NOT
- Add colors, gradients, or shadows
- Include navigation, buttons, or interactive elements
- Use SVG, canvas, or image imports for the grid
- Add frameworks or libraries (keep it vanilla HTML/CSS)
- Create aggressive animations or scroll-jacking effects

## License

This is a demonstration project for editorial design principles.
