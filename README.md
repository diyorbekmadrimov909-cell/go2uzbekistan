# Go2Uzbekistan

Front-end of [go2uzbekistan.com](https://go2uzbekistan.com), a travel website for people visiting Uzbekistan and Central Asia.

## Features

- 17 private tours, destinations and a booking form
- 7 site languages, with prices in EUR, USD and UZS
- Runs as a static site; Supabase is optional

## Run locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000

To store bookings in a database, add your own Supabase URL and public anon key in `assets/config.js`. Never commit a `service_role` key.

## What is not included

This repository holds the main single-page site only. The admin panel, the separate guide pages and local image files are not included, so some links and images will not work in a local copy.

## Contributing

Issues and pull requests are welcome, especially for translations, accessibility and traveler safety information.

## License

The source code is under the MIT License. The Go2Uzbekistan name, logo, business details, texts and photos are not covered by it. Third-party images and libraries keep their own licenses.
