# Movie Wishlist 🎬

A modern, modular web application built entirely in JavaScript, designed to make it easy to create a personal list of movies you want to watch and quickly search for films in the global OMDb API database.

## 📱 Demo

![Travel Weather Planner Demo](https://github.com/reshetovadarina/movie-wishlist/blob/main/travelweatherplanner.gif)

## ⚡Features

* **List management:** Add movies manually with their title, release year, genre, and watch status.
* **OMDb API integration:** Search for movies by title asynchronously and view their details (poster, title, year).
* **Save from API:** Add found movies directly to your local wishlist.
* **State saving:** Automatically save your movie list and chosen theme to `localStorage`.
* **Data security:** Render data using `textContent` to prevent XSS attacks.
* **Responsive design:** The layout is optimized for mobile screens using CSS Flexbox and media queries (`@media`).
* **Accessibility (A11y):** Uses semantic `<label>` tags for manual form inputs and clear keyboard focus outlines.
* **Theme toggle:** Switch between light and dark UI modes.

## 🛠️ Tech Stack

* **HTML5** (Semantic and accessible markup)
* **CSS3** (Custom Scrollbars, Transitions, Media Queries)
* **Vanilla JavaScript** (Pure JS without third-party libraries)
* **ES6+ Modules** (Modular project structure)
* **OMDb API** (Global movie database)

## 📂 Project Structure

Only the main interface page and documentation stay in the root folder. All helper files are organized into folders:

* `index.html` — Semantic page and form structure without inline styles (located in the root).
* `README.md` — Main guide, overview, and project documentation (located in the root).
* `css/` — Dedicated folder for styles:
  * `css/style.css` — Global styles, responsive media queries, animations, and dark theme classes.
* `js/` — Isolated folder for app logic and ES modules:
  * `js/script.js` — Main entry point that initializes and starts the app.
  * `js/events.js` — Keyboard, mouse, and tab-switching event handlers that connect modules together.
  * `js/state.js` — Isolated data array management, state saving, and clean `localStorage` handling.
  * `js/render.js` — Renders UI elements, movie cards, toasts, and loading messages in the DOM.
  * `js/api.js` — Handles asynchronous network requests (`fetch`, `async/await`) to OMDb.
  * `js/movies.js` — Default starting array of movies for the first app launch.
  * `js/helpers.js` — General helper utilities (generating unique IDs, `debounce` function).
  * `js/validation.js` — Pure logic checks for the form (duplicate movies and valid release years).

## 🔗 Live Demo

You can see the project in action and test it live on GitHub Pages: 
https://reshetovadarina.github.io/movie-wishlist/

## 🔑 Note on the API Key

This project uses a free API key to make requests. It is intentionally left public in `api.js` and stored in a public repository because:
* This is a non-commercial learning project with daily request limits.
* The key does not contain any private billing or personal developer data.
* The project is hosted on GitHub Pages as a static site (without a backend), where any API keys would still be visible in the browser's Network tab.
