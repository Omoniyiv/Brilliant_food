
# Brilliant Food

A responsive recipe website built with HTML, vanilla JavaScript, and Tailwind CSS. The project showcases recipe cards, custom theme colors, responsive layouts, and a mobile navigation menu.

## Features

- Responsive three-column recipe layout on larger screens
- Mobile-friendly navigation menu
- Tailwind CSS utility classes and custom theme colors
- Recipe cards with images, cooking times, and author names
- Hover and transition effects
- Google-hosted Nunito font

## Tech Stack

- HTML5
- Vanilla JavaScript
- Tailwind CSS
- npm

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) with npm
- A modern web browser

### Installation

Clone the repository and install the project dependencies:

```bash
git clone https://github.com/Omoniyiv/Brilliant_food.git
cd Brilliant_food
npm install
```

### Run the Project

Open a terminal and start the Tailwind CSS watcher:

```bash
npm run build-css
```

Keep that process running while editing `src/styles.css` or Tailwind classes in `public/index.html`.

In a second terminal, serve the `public` directory:

```bash
npx live-server public
```

Your browser will open at the address shown in the terminal, usually `http://127.0.0.1:8080`.

To generate `public/output.css` once without starting a watcher, run:

```bash
npx @tailwindcss/cli -i ./src/styles.css -o ./public/output.css
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run build-css` | Watches Tailwind source files and rebuilds `public/output.css` |
| `npx live-server public` | Starts a local development server for the static site |
| `npx @tailwindcss/cli -i ./src/styles.css -o ./public/output.css` | Builds the CSS once |

## Project Structure

```text
Brilliant_food/
├── public/
│   ├── img/
│   │   ├── curry.jpg
│   │   ├── noodles.jpg
│   │   └── stew.jpg
│   ├── index.html
│   ├── index.js
│   └── output.css
├── src/
│   └── styles.css
├── package.json
└── package-lock.json
```

## Customization

- Update page content and recipe cards in `public/index.html`.
- Change the mobile menu behavior in `public/index.js`.
- Modify theme values and custom component styles in `src/styles.css`.
- Add or replace recipe images in `public/img/`.

After changing HTML or JavaScript class names, keep the Tailwind watcher running so `public/output.css` stays up to date.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit and push your changes.
4. Open a pull request describing the update.