# Personalized Content Dashboard - Upgraded Starter

This upgraded starter includes:
- NewsAPI and TMDB proxy API routes (use env vars or fall back to mock data)
- Mock social posts (kept as mock)
- Favorites (Redux + localStorage)
- Trending page (top items by popularity)
- Debounced search across News + Movies
- Load More pagination button
- Drag-and-drop reordering (react-beautiful-dnd)
- Dark mode toggle persisted to localStorage
- Sample unit test and Cypress instructions

## Setup

1. Copy the project and install dependencies
```bash
npm install
```

2. Create `.env.local` in project root with (if you have keys):
```
NEXT_PUBLIC_NEWS_API_KEY=your_newsapi_key_here
NEXT_PUBLIC_TMDB_API_KEY=your_tmdb_key_here
```

If keys are not provided, the API routes return mock data for offline testing.

3. Run dev server
```bash
npm run dev
```

4. Open http://localhost:3000

## Tests
- Unit tests: `npm test`
- Cypress: `npm run cypress:open` (add tests under cypress/e2e)

## Notes for submission
- Replace mock social API with real social integrations only if required.
- Do NOT commit real API keys.
