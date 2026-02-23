# BrainyBot Delivery Service - Q-Learning Project

A web-based Q-Learning demonstration featuring a graphical interface with real-time Q-matrix visualization.

## Quick Start

### Installation

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Features

- **Q-Learning Algorithm** - Complete reinforcement learning implementation
- **Graphical Interface** - Pixel art canvas with connected floor tiles (64x64px)
- **Q-Matrix Display** - Real-time visualization of all Q-values (36 states x 4 actions)
- **Responsive Design** - Works on desktop, tablet, and mobile devices
- **Custom Font** - RasterForge pixel-style typography
- **Interactive Controls** - Train, reset, music toggle, and menu navigation

## Project Requirements

This project fulfills all academic requirements:

1. **Graphical Interface** - Web-based visual application using Next.js
2. **Q-Matrix Visualization** - Complete 36x4 table displayed in real-time
3. **Framework Flexibility** - Uses React/Next.js framework
4. **Unique Implementation** - Custom delivery game theme
5. **Documentation** - Complete written documentation included

## Project Structure

```
brainybot-delivery/
├── app/                # Next.js app directory
│   ├── page.tsx       # Main game component with menu
│   ├── layout.tsx     # Root layout with font config
│   └── globals.css    # Styles & responsive design
├── components/        # React components
│   ├── PixelWorld.tsx # Game canvas renderer
│   └── QTable.tsx     # Q-matrix display
├── lib/              # Core Q-learning logic
│   ├── config.ts     # Game configuration
│   ├── qlearning.ts  # Q-learning algorithm
│   ├── qtable.ts     # Q-matrix utilities
│   └── environment.ts # Environment dynamics
├── public/           # Static assets
│   ├── fonts/        # RasterForge font
│   ├── sprites/      # Game graphics (64x64px)
│   └── background3.jpg
└── DOCUMENTATION.md  # Complete technical documentation
```

## Q-Learning Parameters

- **Grid Size:** 6x6 (36 states)
- **Actions:** 4 (Left, Right, Up, Down)
- **Alpha (Learning Rate):** 0.1
- **Gamma (Discount Factor):** 0.9
- **Epsilon (Exploration):** 0.2
- **Tile Size:** 64x64 pixels for connected floor appearance
- **Start State:** 0 (top-left)
- **Goal State:** 35 (bottom-right)
- **Obstacles:** States 8, 14, 21

## How to Use

1. **Start Game** - Click start button on main menu
2. **Train Step** - Execute one Q-learning iteration
3. **Observe** - Watch agent move and Q-values update in real-time
4. **Reset** - Clear Q-matrix and restart training
5. **Music** - Toggle background music
6. **Menu** - Return to main menu

## Documentation

For complete documentation including Q-learning implementation details, code explanations, grid layout diagrams, and troubleshooting guide, see [DOCUMENTATION.md](./DOCUMENTATION.md)

## Technology Stack

- **Framework:** Next.js 15
- **Language:** TypeScript
- **Styling:** CSS3 with responsive design
- **Graphics:** HTML5 Canvas API
- **Font:** RasterForge Custom Font

## Responsive Design

The application automatically adapts to different screen sizes:

- Desktop (1200px+): Three-column layout
- Tablet (768px-1200px): Flexible two-column layout
- Mobile (<768px): Single-column vertical layout with touch optimization

## Production Build

```bash
npm run build
npm start
```

---

**Version:** 1.0.0  
**Last Updated:** December 16, 2025

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
