# Cine-Stream — Redux State Architecture

A movie discovery application built with Next.js 15 and Redux Toolkit, featuring centralized state management, global filters, persistent favorites, and a global theme manager.

## Features

### Movie Discovery
- Search movies using the OMDb API.
- Debounced search with a 500ms delay.
- Infinite scrolling using Intersection Observer.
- Dynamic movie detail pages.
- Movie information including plot, genre, director, and actors.

### Redux Toolkit State Management
Three centralized Redux slices:

- **Favorites:** Add, remove, clear, and manage favorite movies.
- **Filters:** Manage global search, category, and price range filters.
- **Theme:** Switch between light and dark modes.

### Favorites Persistence
- Favorites saved in LocalStorage.
- State hydration on application startup.
- Cross-tab synchronization.
- SSR-safe implementation.

### Global Filtering
- Category-based filtering.
- Minimum and maximum price range.
- Active filter indicators.
- Reset filters functionality.
- Responsive filter sidebar.

### Theme Manager
- Global light/dark theme toggle.
- Redux-controlled theme state.
- LocalStorage persistence.
- CSS variables for consistent styling.

### Performance Optimization
- `useMemo` for derived calculations.
- `useCallback` for stable event handlers.
- `React.memo` for selected components.
- Memoized favorite ID lookups.

## Tech Stack

- Next.js 15 (App Router)
- React
- JavaScript
- Redux Toolkit
- React Redux
- OMDb API
- CSS
- LocalStorage
- Node.js Testing

## Redux Architecture

```text
Redux Store
│
├── favoritesSlice
│   ├── toggleFavorite
│   ├── clearFavorites
│   └── hydrateFavorites
│
├── filtersSlice
│   ├── setSearchQuery
│   ├── setCategory
│   ├── setPriceRange
│   └── resetFilters
│
└── themeSlice
    ├── setTheme
    ├── toggleTheme
    └── hydrateTheme
```

Components dispatch actions to update the store and use Redux selectors to access the latest state.

## API Configuration

This project uses the OMDb API for movie data.

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_OMDB_API_KEY=your_api_key
NEXT_PUBLIC_OMDB_BASE_URL=https://www.omdbapi.com
```

Get an API key from the OMDb website.

Never commit your actual API key to GitHub.

## Installation

```bash
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

## Testing

Run unit tests:

```bash
npm test
```

Run ESLint:

```bash
npm run lint
```

Create a production build:

```bash
npm run build
```

## Verification

- Unit Tests: 11/11 Passed
- ESLint: 0 warnings, 0 errors
- Production Build: Successful
- Next.js: 15.5.29

## Redux DevTools

Redux DevTools can be used during development to inspect state changes across the Favorites, Filters, and Theme slices.

## Project Structure

```text
Sprint-10/
├── app/
├── components/
├── lib/
├── store/
│   ├── store.js
│   ├── StoreProvider.jsx
│   ├── favoritesSlice.js
│   ├── filtersSlice.js
│   └── themeSlice.js
├── tests/
├── public/
├── README.md
├── Prompts.md
└── package.json
```

## Project Objective

The objective of Sprint 10 was to implement advanced frontend state architecture using Redux Toolkit, build globally connected filters, improve component performance, and introduce persistent global theme management.