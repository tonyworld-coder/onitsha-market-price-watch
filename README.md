# Onitsha Main Market Price Watch

## Description

Onitsha Main Market Price Watch is a responsive single-page website designed to help traders and buyers in Onitsha, Anambra State, know prices before entering the market. It provides a simple way to browse and compare example prices, save favourite items, and record personal market price notes.

**Know the price before you enter the market.**

## Features

- **Search:** Find items by name, market section, or unit.
- **Filter by market section:** All, Main Market, Ochanja Market, Head Bridge, Electronics Market, Fabric / Textile, Provisions, and Building Materials.
- **Sort:** Order items by Lowest Price, Highest Price, or Name.
- **Favourites with localStorage:** Save items using the heart button and view favourites only. Saved favourites remain in the same browser when storage is available.
- **Add Your Price:** Add an item, market section, Naira price, quantity/unit, observation date, and trend estimate to your local board.
- **Price Alert:** Save a target price for an item and see an on-page match when its displayed board price is at or below that target.
- **18 sample items:** Each includes its name, market section, price in Naira, unit, last-updated date, and Price Up, Price Down, or Stable badge.
- **Responsive design:** Sticky blurred navigation, a gradient hero, three stat cards, and rounded price cards that adapt to mobile screens.

## How to Run

### Open locally

1. Download or copy the project folder.
2. Double-click `index.html` to open it in a modern web browser.
3. Browse the items and try the search, filters, favourites, and forms.

No installation, build command, or backend server is required. JavaScript must be enabled. Google Fonts supplies Poppins when an internet connection is available; a system font is used otherwise.

### Live Link

Alternatively, open the hosted Live Link when one is available.

**Live Link:** Not provided yet. Add the deployed website URL here after publishing.

## Tech Used

- **HTML** for page structure and forms.
- **CSS** for styling, responsive layouts, and transitions.
- **JavaScript** for search, filters, sorting, favourites, submissions, and alerts.
- **localStorage** for browser-local saved data.
- **Single-file application:** All application HTML, CSS, JavaScript, and SVG artwork are contained in `index.html`. Poppins is loaded from Google Fonts with a local fallback.

## Project Structure

Main project files:

```text
MarketWatch/
|-- index.html    # Complete single-page application
`-- README.md     # Project documentation
```

Local backup or temporary files may also be present; they are not required to run the website.

## Author

**Tony Anajemba**

## Note

Prices, dates, and trend badges are **sample data for demonstration purposes**, not verified or live market quotes. Always confirm the current price, quantity, and quality with the seller before buying.

Favourites, submitted prices, and alert targets are stored only in the current browser when storage is available. They are not shared with other users or devices. Clearing browser storage removes saved data; opening the site at a different location or hosted address may use separate storage.

Price alerts are on-page comparisons only. They do not monitor live market prices, run background checks, or send email or SMS notifications.
