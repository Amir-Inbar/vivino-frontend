# Vivino-style wine app (frontend)

A wine discovery and review app inspired by Vivino. It was a two-person team
project, built over about three weeks (January–February 2022).

**Team:** [@zivtal](https://github.com/zivtal) (most of the code) and
[@Amir-Inbar](https://github.com/Amir-Inbar) (reviews, ratings, comments and
likes; adding wines).

## What it does

- **Browse and filter wines:** multi-select and range filters, quick sort, and
  search, with infinite scroll on the results page.
- **Wine page:** header and details, taste profile, food pairings, more wines
  from the same winery, and a wine slider.
- **Reviews:** rating stats, star ratings, written reviews, comments and likes.
- **Winery page:** winery header and its wines.
- **Accounts and editing:** sign up and log in, plus an add-wine page (`/addwine`).

## Stack

React 17 (Create React App), React Router 5, Redux + redux-thunk, Axios, Sass.

## Run locally

```bash
npm install
npm start          # http://localhost:3000
```

The app calls a REST backend at `http://localhost:3030/api/` in development
(`/api/` in production). The backend isn't part of this repository, so most
pages need it running to show data.

Other scripts: `npm run build`, `npm test`.
