# Tic Tac Toe Game

A simple Tic Tac Toe game built with Next.js, React, TypeScript, and Tailwind CSS.

The app lets two players take turns placing `X` and `O` on a 3x3 board. It detects wins across rows, columns, and diagonals, handles draw games, and includes a reset button after the game ends.

## Features

- Two-player Tic Tac Toe gameplay
- Current turn display
- Winner detection
- Draw detection
- Play Again reset button
- Custom app icon from `public/tic-tac-toe.png`
- Built with the Next.js App Router

## Tech Stack

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS 4

## Project Structure

```text
src/
  app/
    globals.css
    layout.tsx
    page.tsx
  components/
    Header.tsx
    TicTacToe.tsx
public/
  tic-tac-toe.png
```

## Getting Started

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

On Windows PowerShell, if `npm run dev` is blocked by the script execution policy, use:

```bash
npm.cmd run dev
```

Open the app in your browser:

```text
http://localhost:3000
```

## Available Scripts

```bash
npm run dev
```

Runs the development server with Turbopack.

```bash
npm run build
```

Creates a production build.

```bash
npm run start
```

Starts the production server after building.

```bash
npm run lint
```

Runs the configured lint command.

## Main Files

- `src/app/page.tsx` renders the page using the header and game components.
- `src/app/layout.tsx` defines app metadata, fonts, global CSS, and the app icon.
- `src/components/Header.tsx` displays the page header.
- `src/components/TicTacToe.tsx` contains the game state, turn logic, win detection, draw detection, and reset behavior.
- `src/app/globals.css` contains global styles and Tailwind setup.

## Build Check

To confirm the project is working:

```bash
npm.cmd run build
```

The build should complete successfully.
