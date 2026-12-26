# Orbit Counter

A React + Vite starter counter app practicing component state updates with `useState` and UI styling.

## What It Does
- Renders a hero section displaying the bundled starter graphics (`hero.png`, React logo, and Vite logo).
- Provides an interactive counter button (`Count is {count}`) powered by React's `useState(0)` hook that increments the count on each click.
- Demonstrates Vite hot module replacement (HMR) when editing `src/App.jsx`.

## Project Structure (`src/`)
```text
src/
├── assets/       # Bundled image assets (hero.png, react.svg, vite.svg)
├── App.css       # Component and layout styles for App
├── App.jsx       # Main App component with the interactive counter state
├── index.css     # Global base styles
└── main.jsx      # Application entry point
```

## Running Locally
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
