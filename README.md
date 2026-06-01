# My First React App

A simple React + Vite movie search application that fetches movie data from The Movie Database (TMDB) and tracks trending search terms using Appwrite.

## Features

- Search for movies by title with instant results
- Display movie cards with poster, title, release date, and overview
- Show a loading spinner while requests are in progress
- Track trending searches using Appwrite document counts
- Built with React, Vite, Tailwind CSS, and Appwrite SDK

## Project structure

- `src/App.jsx` — main app logic, search handling, and movie list rendering
- `src/appwrite.js` — Appwrite integration for tracking and loading trending movies
- `src/components/Search.jsx` — search input component
- `src/components/MovieCard.jsx` — movie card UI component
- `src/components/Spinner.jsx` — loading indicator

## Requirements

- Node.js installed
- TMDB API key
- Appwrite project, database, and collection configured for trending search tracking

## Environment variables

Create a `.env` file in the project root with the following values:

```env
VITE_TMDB_API_KEY=<your_tmdb_api_key>
VITE_APPWRITE_PROJECT_ID=<your_appwrite_project_id>
VITE_APPWRITE_DATABASE_ID=<your_appwrite_database_id>
VITE_APPWRITE_COLLECTION_ID=<your_appwrite_collection_id>
```

## Install dependencies

```bash
npm install
```

## Run locally

```bash
npm run dev
```

Then open the local URL shown in the terminal (usually `http://localhost:5173`).

## Build for production

```bash
npm run build
```

## Preview production build

```bash
npm run preview
```

## Notes

- The app uses TMDB bearer token authorization through `VITE_TMDB_API_KEY`.
- Trending movies rely on Appwrite documents stored in the configured database and collection.
- If Appwrite is not configured, the app still works for movie search but trending data will be unavailable.
