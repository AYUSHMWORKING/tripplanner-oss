# Tripplanner

A single-page group-trip planner for editing an itinerary, tracking shared expenses in INR, and estimating an equal split between travelers.

## Try it locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser. No build step or app server is required.
3. Try the fictional demo or add a new trip. Export a CSV before reloading: entries are held in memory and do not persist across reloads.

Tripplanner has no app backend. The page fetches styling resources from the Tailwind CDN and Google Fonts. Exported CSVs include the itinerary and financial entries you entered, so keep them private if they contain real information. The app estimates equal splits; it does not make bookings or move money.

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to help.

## License

[MIT](LICENSE).
