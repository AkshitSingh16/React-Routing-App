# React Client-Side Routing Demo

A simple React project demonstrating client-side routing using **react-router-dom**.

## Features
- Client-side routing with `BrowserRouter`, `Routes`, and `Route`
- Navigation bar using `NavLink` (with active link highlighting)
- 3 pages: Home, About, Contact
- A catch-all 404 "Not Found" page for unmatched routes
- No page reloads when navigating — pure client-side routing

## Project Structure
```
react-routing-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   └── Navbar.js
│   ├── pages/
│   │   ├── Home.js
│   │   ├── About.js
│   │   ├── Contact.js
│   │   └── NotFound.js
│   ├── App.js
│   ├── index.js
│   └── index.css
└── package.json
```

## How to Run

1. Extract the zip file and open a terminal in the project folder.

2. Install dependencies:
   ```
   npm install
   ```

3. Start the development server:
   ```
   npm start
   ```

4. Open your browser at:
   ```
   http://localhost:3000
   ```

5. Click the navbar links (Home / About / Contact) — notice the URL changes and the page
   content updates instantly, with NO full page reload. Try visiting a random URL like
   `http://localhost:3000/xyz` to see the 404 page in action.

## Key Concepts Demonstrated

- **`BrowserRouter`** — wraps the app and enables routing using the HTML5 history API.
- **`Routes` / `Route`** — defines which component renders for each URL path.
- **`NavLink`** — like a normal link, but knows when it's "active" so you can style it.
- **`path="*"`** — catch-all route used to show a 404 page for unknown URLs.
