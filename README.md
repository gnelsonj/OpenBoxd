# OpenBoxd

A local-first, open-source home for a Letterboxd data export. Import an export ZIP (or select its extracted CSVs), browse your diary and reviews, keep a watchlist, and add new entries. Everything is stored in your browser on this computer.

## Run it

```sh
npm start
```

Then open [http://localhost:4173](http://localhost:4173). No account, server, or database is required.

## Import & privacy

Export your data from Letterboxd, then drop the ZIP onto OpenBoxd. The importer reads `watched.csv`, `diary.csv`, `reviews.csv`, `ratings.csv`, and `watchlist.csv` when present. You can also choose the extracted CSV files.

Your data never leaves the browser unless you explicitly enable metadata lookup. To enrich posters, cast, runtime, and streaming providers, add your own TMDB API read-access token in Settings. TMDB calls are made directly from your browser; no token or journal data is sent to OpenBoxd.

## Notes

- Streaming availability is powered by TMDB's watch-provider data when enrichment is enabled, with a direct JustWatch search link as a fallback. Availability can vary by country and changes frequently.
- Back up from Settings to download a portable JSON copy. Restore it on another computer using the same page.
- This project is unaffiliated with Letterboxd, TMDB, or JustWatch.

## License

MIT
