# Samya Salon

**Where beauty finds balance.** A salon website and installable web app (PWA) for Samya Salon, Bhavnagar, Gujarat.

Built as a BCA software development competition project at V.S. Lakhani College of Computer Science by **Nisheet Trivedi, Akshraj Parmar and Shaktisinh Dahiya**.

## Features

- Responsive design for Android, iOS and desktop, with a mobile slide-in menu
- Services and rituals with expandable details, plus a For Her / For Him selector
- Online appointment booking with date and time selection
- 10-digit mobile number validation
- Shop with 23 products (combs, 11 shampoos, hairdryers, men's and women's grooming)
- Shopping cart and checkout with Card, UPI (QR code) and Cash options
- Booking and order requests sent by email
- Team, gallery, reviews and FAQ sections with scroll animations
- Installable PWA with offline support (manifest and service worker)

## Tech stack

| Part | Technology |
|------|------------|
| Structure | HTML5 |
| Styling | CSS3 (Grid, Flexbox, custom properties, media queries) |
| Logic | Vanilla JavaScript |
| App settings | JSON (`manifest.json`) |
| Offline support | Service Worker (JavaScript) |

There is no backend or database. Booking and order requests open a pre-filled email through `mailto:`.

## Project structure

```
samya-salon/
├── index.html
├── manifest.json
├── service-worker.js
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-512-maskable.png
│   └── apple-touch-icon.png
└── README.md
```

## Run locally

Open `index.html` in a browser. To test the PWA and service worker, serve it over localhost:

```
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push these files to a GitHub repository.
2. Go to **Settings > Pages**.
3. Under **Branch**, choose `main` and folder `/ (root)`, then Save.
4. Your site goes live at `https://<username>.github.io/<repo-name>/`.

## Install as an app

- **Android (Chrome):** open the live link, tap the menu, then **Install app**.
- **iPhone (Safari):** tap Share, then **Add to Home Screen**.

## Notes

- Product and team photos are loaded from Unsplash. Replace them with your own photos if you like.
- Card payment is a checkout form without a payment gateway. UPI works through the QR code.

## Team

Nisheet Trivedi,
