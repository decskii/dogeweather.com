# Doge Weather (`dogeweather.com`) — Original Archive

> *wow. such weather. very forecast. much 2014. amaze.*

<img src="img/fbdoge.png" alt="Doge Weather" width="240">

Archival preservation of the original **Doge Weather** (`dogeweather.com`) website created in January 2014 by **Katia Eirin** and **Bennett Wong**. All HTML, CSS, JS, and artwork are preserved unmodified as a zero-build static site.

## What's Included

```text
├── index.html                    # Original HTML + inline CSS
├── weather.php                   # Archived 2014 JSON response (San Francisco)
├── js/
│   ├── jquery.dogeweather.js     # Floating Comic Sans phrase plugin
│   ├── main.js                   # Original weather.php + geolocation loader
│   ├── main2.js                  # Unused 2014 variant archived from www.dogeweather.com
│   └── vendor/
│       ├── jquery-1.9.0.min.js
│       └── konami.js
└── img/
    ├── doge/                     # All weather-condition Doge PNGs (01d–50n) + regular/favicon
    ├── sky-img/                  # All matching sky background PNGs (01d–50n)
    ├── doge-geo.png
    └── fbdoge.png
```

Drop the folder onto any static host (GitHub Pages, Cloudflare Pages, Netlify, or a local HTTP server).

## For Forkers & Users

- **Serve over HTTP(S), not `file://`:** Opening `index.html` directly from disk will block `$.getJSON('./weather.php')` due to browser CORS restrictions.
- **Swap `weather.php` / OpenWeatherMap for live forecasts:** Because the Wayback Machine captures HTTP responses rather than server-side PHP source code, `weather.php` holds the archived 2014 San Francisco JSON response so the site works out of the box on a static server. The unauthenticated OpenWeatherMap URL in `main.js` (used when clicking `such location`) now returns `401` without an API key—swap it for **Open-Meteo** (free, no key) or add your own OpenWeatherMap `appid`.
- **Use HTTPS for geolocation:** Modern browsers block `navigator.geolocation` on non-`localhost` `http://` origins, so deploy with HTTPS if you want the `such location` button to work.
- **Expect 2014-era quirks:** `index.html` uses a fixed `550px` centered layout (`viewport width=700`) and includes legacy Google Analytics / Facebook / Twitter embeds, and `jquery.dogeweather.js` doesn't clear its `setInterval` if `$.doge` is called a second time.
- **Licensing & attribution:** Preserve credit to **Katia Eirin & Bennett Wong** (and `konami.js` / jQuery's MIT notices). The original `katiaeirin/dogeweather` code and artwork have no open-source license, so treat this archive as a historical reference rather than MIT-licensed assets.

## Provenance

- **HTML, JavaScript & 18 PNGs:** Recovered directly from the Internet Archive Wayback Machine (`web.archive.org/web/*/dogeweather.com`, 2014–2022 snapshots).
- **Remaining 2014 Weather PNGs (`02n`, `03d/n`, `09d/n`, `10d/n`, `11d/n`, `13d`, `50d`):** Restored from the 2014 GitHub fork [`avargas/dogeweather`](https://github.com/avargas/dogeweather) of the original `katiaeirin/dogeweather` repository.

## Credits & Thanks

- **Kabosu & Atsuko Sato** — The beloved Shiba Inu and photographer behind the original 2010 Doge meme.
- **Katia Eirin (`@katiaeirin`) & Bennett Wong (`@benwo` / `@ennsu`)** — Original creators of `dogeweather.com`.
- **Angelo Vargas (`@avargas`)** — Early contributor (PR #1) and maintainer of the [`avargas/dogeweather`](https://github.com/avargas/dogeweather) fork that preserved the full 2014 image set.
- **Community Fork Maintainers (`@syuan100`, `@eduardocalazansjr`)** — Preserved the original 2014 `katiaeirin/dogeweather` commit history on GitHub.
- **Drake Weather (`drakeweather.com`)** — Credited in the original site footer as the inspiration for Doge Weather.
- **George Mandis** — Author of `konami-js` (`js/vendor/konami.js`, MIT License).
- **Internet Archive (Wayback Machine) & Software Heritage** — For preserving the 2014–2022 web snapshots and original repository history.

*so archive. very preserve. such nostalgia. wow.*
