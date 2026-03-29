# HOOPS — NBA Sports Feed

A React single-page application simulating a real-time NBA news and scores feed, built with infinite scroll and smooth animations.

## Live Demo

[jerebear02.github.io/hoops-feed](https://jerebear02.github.io/hoops-feed)

## Features

- React SPA with component-based architecture
- Infinite scroll using the IntersectionObserver API — loads new content automatically as you scroll
- Staggered fade-in animations on every feed item
- Live game scores with real-time status indicators
- News feed with categorized tags (Trade, Injury, Recap, Rumor, Award)
- Player stat leaders sidebar
- Conference standings with East/West toggle
- Fully responsive layout

## Technical Highlights

- `IntersectionObserver` for zero-dependency infinite scroll
- Simulated async data loading with pagination
- React `useCallback` to prevent unnecessary re-renders on scroll
- CSS `animation-delay` staggering for smooth feed reveals
- Sticky sidebar with `position: sticky`

## Tech Stack

React 18 · Vanilla CSS · IntersectionObserver API · HTML5

## Usage

No build step needed — just open `index.html` in a browser.
