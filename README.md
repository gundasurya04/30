# React Router Example

A minimal Vite + React app showing client-side routing with `react-router-dom`.

Features
- Four main routes: Home, Dashboard, Login, Signup
- Active navigation with `NavLink`
- Simple client-side signup validation
- 404 fallback route for unknown paths

Installation

```bash
npm install
```

How to run (development)

```bash
npm run dev
```

Open http://localhost:5173 in your browser.

Testing the routes
- Navigate using the top bar to confirm each route renders the correct page.
- Visit `/signup` to test the signup form and client-side validation (username, email, password, confirm password).

Project layout
- `src/App.jsx` — routing and 404 fallback
- `src/components/NavBar.jsx` — navigation using `NavLink`
- `src/pages/*` — page components: Home, Dashboard, Login, Signup
- `src/index.css` — global styles

Notes
- This is a demo; authentication is not implemented server-side. Form submission simply navigates to `/dashboard` on success.
