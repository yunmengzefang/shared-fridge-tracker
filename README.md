# Shared Fridge Tracker

A React app for students sharing a refrigerator. Track food owners, quantities, and expiry dates with quick updates.

## Links

- [Live Claude artifact](https://claude.ai/artifact/9sKQQ19Gt4Qdqt24ZssbZf)
- [Demo video](https://youtu.be/lcN_b8aMa7g)

## Features

- Add food with a name, owner, quantity, and expiry date.
- View items in expiry order with text and colors for expired and expiring-soon food.
- Edit details inline and adjust quantities with plus/minus buttons.
- Mark food as used up or delete it, with a brief Undo option.
- Filter by owner, ignoring capitalization and extra whitespace.
- Save items and the last owner in browser localStorage.
- Responsive layouts for desktop and mobile.

## Run locally

Download or clone this repository, then serve its root directory:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in a browser. No build step is required. Internet access is needed to load React, Babel, Tailwind, and fonts from their CDNs.

## Code organization

`index.html` contains the application, organized into date helpers, validation, owner grouping, persistence, UI components, and application state. React functional components and hooks power the interface; Tailwind provides styling.

## Data and limitations

Data stays in the current browser on the current device. Sharing the app URL does not share inventory between roommates. Clearing site data removes saved records. A first visit starts with sample items. Only the latest removal can be undone. Expiry labels reflect user-entered dates and do not determine whether food is safe to eat.

## Development

Created by Yunmengze Fang for CS 6983 Project 1 through iterative development with Claude. The published artifact is the course deliverable; this repository provides the exported source.

## License

MIT; see [LICENSE](LICENSE). Third-party libraries retain their own licenses.
