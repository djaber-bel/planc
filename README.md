# TOONHUB - Character Figurines Carousel Hero

A full-viewport hero section built with React, TypeScript, Vite, and Tailwind CSS featuring an interactive character carousel with smooth animations.

## Features

- **Interactive carousel** with smooth 650ms transitions using cubic-bezier easing
- **Responsive design** with mobile and desktop layouts
- **Smooth image preloading** on component mount
- **Dynamic background colors** that transition with carousel rotation
- **Grain overlay effect** using SVG fractalNoise
- **Accessible navigation** with arrow buttons
- **Giant ghost text** display with Anton font
- **Lucide React icons** for navigation arrows

## Tech Stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- Lucide React

## Setup

1. Install dependencies:
```bash
npm install
```

2. Start development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Project Structure

```
src/
├── components/
│   └── ToonhubHero.tsx    # Main carousel component
├── App.tsx                 # App wrapper
├── main.tsx               # React entry point
└── index.css              # Tailwind styles
```

## Fonts

The project uses Google Fonts:
- **Anton** - Display font for headings and large text
- **Inter** - Body font for regular text

Both fonts are preloaded in `index.html` for optimal performance.

## Image Data

The carousel displays 4 character figurines with associated colors:
- Character 1: Orange (#F4845F)
- Character 2: Green (#6BBF7A)
- Character 3: Pink (#E882B4)
- Character 4: Blue (#6EB5FF)

All images are preloaded on component mount for smooth carousel transitions.

## Carousel Logic

- **Center role**: Largest scale (1.68x desktop, 1.25x mobile), no blur, full opacity
- **Left/Right roles**: Medium scale (1x), 2px blur, 0.85 opacity
- **Back role**: Small scale (1x), 4px blur, positioned behind center

Clicking arrows rotates all roles, triggering simultaneous color and image transitions.