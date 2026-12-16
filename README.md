# Image Search with React

A photo search application that uses the Unsplash API, built with React and Tailwind CSS.

The application lives in `Projects /Search Functionality ReactJS/searchengine`.

## Features

- Browse a feed of recent photos
- Search by keyword, with the Enter key or the search button
- Load further results page by page
- Open any photo in a full-screen viewer
- Animated loading indicator

## Tech stack

React 18, Tailwind CSS, Framer Motion, react-photo-view, Unsplash API

## Getting started

Requires Node.js 18 or later and a free [Unsplash API access key](https://unsplash.com/developers).

```bash
cd "Projects /Search Functionality ReactJS/searchengine"
npm install
```

Create a `.env` file beside `package.json`:

```
REACT_APP_UNSPLASH_KEY=your_access_key
```

Then run `npm start` and open http://localhost:3000.
