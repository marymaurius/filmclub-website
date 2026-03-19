# University Film Club Website

Static bilingual website (English/Spanish) for a university film club.

## Project Purpose

This project provides a digital space for the film club to:

- Show current movies and trailers
- Present movie details and reviews
- Share information about the club
- Let users suggest movies
- Let students submit a join request form

The site is focused on accessibility, responsive layout, and simple static deployment.

## Technologies Used

- HTML5 (semantic structure with `header`, `nav`, `main`, `section`, `article`, `footer`)
- CSS3 (Flexbox, Grid, media queries, responsive media sizing, dark mode)
- Vanilla JavaScript (language/theme switching, dynamic trailer section, form handling)
- Python 3 (optional local dev server with no-cache headers)

## Current Project Structure

- `index.html`: homepage with movie cards, primary controls, and featured/upcoming trailer toggle
- `interstellar.html`, `avatar.html`, `avengers.html`, `jurassic.html`, `lionking.html`: movie detail pages
- `about.html`: club information page
- `contact.html`: join-the-club form page
- `suggest.html`: movie suggestion form page
- `styles.css`: shared styling, responsive behavior, dark mode
- `dev_server.py`: local no-cache development server
- `img/`: images used by movie cards
- `videos/`: local video and subtitle tracks (`.vtt`)

## Main Features

### Bilingual Interface

- Language selector in homepage controls
- English/Spanish text updates through JavaScript
- Language preference stored in `localStorage` (`language` key)
- Preference reused on movie, about, contact, and suggest pages

### Theme Mode

- Day/Night toggle on all major pages
- Stored in `localStorage` (`nightMode` key)

### Media & Trailers

- Homepage shows a random featured YouTube trailer
- Toggle button switches to a local upcoming-movies video
- Subtitle tracks in English and Spanish

### Forms

- `suggest.html`: movie suggestion form
  - Saves submissions in `localStorage` as `movieSuggestions`
- `contact.html`: film club join form
  - Saves submissions in `localStorage` as `clubApplications`

### Semantic & Accessibility Updates

- Added `main` landmarks across pages
- Added `nav` landmarks for control/navigation areas
- Proper labels for form controls
- `alt` text on images
- `aria-live` feedback on form result messages

### Responsive Design

- Flexbox and Grid layouts used throughout
- Media query for smaller screens
- Responsive iframe/video behavior with `width: 100%`, `max-width`, and `aspect-ratio`
- Horizontal scroll behavior for movie cards on narrow devices

## Run Locally

Requirements:

- Python 3.x

Option A (basic static server):

```powershell
py -m http.server 5500
```

Option B (recommended, no cache):

```powershell
py dev_server.py
```

Open:

- `http://127.0.0.1:5500/index.html`

Stop server:

- `Ctrl + C`

## Deployment Instructions

This is a static project, so it can be deployed on any static host.

### Option 1: Netlify

1. Create a Netlify site.
2. Drag and drop the project folder or connect a Git repo.
3. Publish the site.

### Option 2: GitHub Pages

1. Push project to a GitHub repository.
2. Open repository Settings -> Pages.
3. Set the source branch and save.

### Option 3: Vercel

1. Import the repository in Vercel.
2. Deploy as a static site.

### Option 4: Traditional Hosting

Upload all project files to your public web directory (`public_html` or equivalent).

## Troubleshooting

### Changes not visible

1. Use `py dev_server.py`.
2. Hard refresh (`Ctrl + F5`).
3. Disable cache in browser DevTools.

### Port already in use

Use another port, for example:

```powershell
py -m http.server 5501
```

### Form appears to fail

- Check browser console for errors
- Ensure `localStorage` is enabled
- Ensure required fields and checkboxes are completed

## Notes

- Forms currently store data locally in the browser (no backend yet).
- A backend integration (Google Sheets/API) can be added later if needed.
