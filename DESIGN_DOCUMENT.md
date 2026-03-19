# FilmClub Website - Design Document

**Project:** University Film Club Static Website  
**Date:** March 2026  
**Purpose:** Digital platform for university film club to showcase movies, engage students, and collect feedback and membership requests.

---

## 1. Website Plan & Structure

### 1.1 Information Architecture

The website follows a hierarchical structure with the homepage as the primary entry point:

```
Homepage (index.html)
├── Movie Detail Pages
│   ├── Interstellar
│   ├── Avatar
│   ├── Avengers
│   ├── Jurassic Park
│   └── Lion King
├── About Page (about.html)
├── Contact/Join Form (contact.html)
└── Movie Suggestion Form (suggest.html)
```

**Advantages:**
- Minimal navigation depth (max 1 click from homepage)
- Clear pathways for different user goals
- Modular, easy-to-maintain HTML files

### 1.2 Key Pages & Functionality

**Homepage (index.html)**
- Movie card grid showcasing featured films
- Featured/Upcoming trailer toggle
- Language selector (English/Spanish)
- Dark/Light mode toggle
- Call-to-action sections for joining and suggesting movies

**Movie Detail Pages**
- Individual pages per film with:
  - High-quality cover images
  - Plot summaries and reviews
  - Genre, runtime, and release year information
  - Bilingual content switching

**About Page (about.html)**
- Club mission and values
- Club history and achievements
- Member testimonials
- Contact information

**Engagement Pages**
- `contact.html`: Join club application form
- `suggest.html`: Movie suggestion submission form
- Both forms include confirmation feedback and localStorage persistence

---

## 2. Design & Layout (Wireframes)

### 2.1 Layout System

The website uses a responsive, mobile-first approach:

#### Header/Navigation (All Pages)
```
┌──────────────────────────────────────────────────────────┐
│  FilmClub Logo          Language Toggle | Dark Mode     │
│  Navigation Menu (responsive hamburger on mobile)        │
└──────────────────────────────────────────────────────────┘
```

#### Homepage Main Content
```
┌──────────────────────────────────────────────────────────┐
│                   HERO SECTION                           │
│  Welcome message + Call-to-action buttons               │
├──────────────────────────────────────────────────────────┤
│  FEATURED TRAILER SECTION                                │
│  [YouTube/Local Video]  | Toggle Button                 │
│  Bilingual subtitles (English/Spanish)                  │
├──────────────────────────────────────────────────────────┤
│               MOVIE CARDS GRID (Responsive)              │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Avatar  │ │Avengers │ │Interst. │ │Jurassic │       │
│  │  Cover  │ │  Cover  │ │  Cover  │ │  Cover  │       │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘       │
│  - Clickable                                            │
│  - Shows rating, genre on hover                         │
│  - Links to detail pages                                │
├──────────────────────────────────────────────────────────┤
│          ENGAGEMENT SECTIONS                             │
│  [Join the Club] Button | [Suggest a Movie] Button     │
├──────────────────────────────────────────────────────────┤
│               FOOTER                                     │
│  Copyright | Social Links | Additional Resources       │
└──────────────────────────────────────────────────────────┘
```

#### Movie Detail Page
```
┌──────────────────────────────────────────────────────────┐
│  [Back to Home] Button                                  │
├──────────────────────────────────────────────────────────┤
│          MOVIE HERO SECTION                              │
│  ┌──────────┬─────────────────────────────────┐         │
│  │  Cover   │  Title                          │         │
│  │  Image   │  Year | Runtime | Rating        │         │
│  │          │  Genre Tags                     │         │
│  └──────────┴─────────────────────────────────┘         │
├──────────────────────────────────────────────────────────┤
│  MOVIE SYNOPSIS & DETAILS                                │
│  - Plot summary (bilingual)                              │
│  - Cast and crew information                             │
│  - Director and production details                       │
│  - Club member reviews                                   │
├──────────────────────────────────────────────────────────┤
│  RELATED RECOMMENDATIONS                                 │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐                    │
│  │ Similar │ │ Similar │ │ Similar │                    │
│  │ Movies  │ │ Movies  │ │ Movies  │                    │
│  └─────────┘ └─────────┘ └─────────┘                    │
└──────────────────────────────────────────────────────────┘
```

#### Form Pages (contact.html, suggest.html)
```
┌──────────────────────────────────────────────────────────┐
│  Page Title & Description                                │
├──────────────────────────────────────────────────────────┤
│  FORM FIELDS                                             │
│  ├─ Text Input Fields (Name, Email, etc.)               │
│  ├─ Textarea (Comments/Suggestions)                      │
│  ├─ Select/Checkbox Options                             │
│  └─ Submit Button                                        │
├──────────────────────────────────────────────────────────┤
│  CONFIRMATION MESSAGE (on successful submission)         │
│  "Thank you! Your submission has been saved."           │
└──────────────────────────────────────────────────────────┘
```

### 2.2 Responsive Breakpoints

| Breakpoint | Screen Size | Layout Changes |
|-----------|------------|-----------------|
| **Desktop** | 1024px+ | 4-column grid, horizontal nav, full sidebar |
| **Tablet** | 768-1023px | 2-column grid, vertical nav toggle, adjusted spacing |
| **Mobile** | <768px | 1-column layout, hamburger menu, full-width content |

---

## 3. Design Choices & Rationale

### 3.1 Visual Design & Color Palette

#### Dark Mode (Primary)
- **Background:** Deep charcoal (#1a1a1a)
- **Text:** Light gray/white (#f0f0f0)
- **Accent:** Vibrant cinema gold (#ffd700) / Electric blue (#00bfff)

#### Light Mode (Secondary)
- **Background:** Clean white (#ffffff)
- **Text:** Dark gray (#333333)
- **Accent:** Deep blue (#003d7a) / Gold (#cc8c00)

**Rationale:**
- Dark mode as default matches film/cinema industry aesthetics
- Toggle provides accessibility for different lighting conditions
- Consistent branding across web and cinema experience
- Reduces eye strain for students using site frequently

### 3.2 Typography

**Font Choices:**
- **Headings:** System font stack (Segoe UI, Roboto, sans-serif)
- **Body Text:** System font stack for maximum performance
- **Code/Data:** Monospace fallback for system consistency

**Font Sizing:**
- H1: 2.5rem (40px) / 2rem (32px) mobile
- H2: 2rem (32px) / 1.5rem (24px) mobile
- H3: 1.5rem (24px) / 1.25rem (20px) mobile
- Body: 1rem (16px) / 0.95rem (15px) mobile
- Small: 0.875rem (14px)

**Rationale:**
- System fonts = faster load times (no font file downloads)
- Familiar typefaces improve readability
- Hierarchical sizing ensures clear information hierarchy
- Mobile sizing maintains readability without zooming
- Better accessibility for users with visual impairments

### 3.3 Layout & Spacing

**Grid System:**
- Flexbox for flexible, responsive navigation and components
- CSS Grid for structured movie card layouts
- Consistent spacing scale: 8px, 16px, 24px, 32px, 48px

**Component Spacing:**
- Padding: 16px-32px for main containers
- Margin: 24px-32px between major sections
- Gap: 16px between grid items (scales with viewport)

**Rationale:**
- Flexbox/Grid provide modern, browser-supported responsive design
- Consistent spacing scale creates visual rhythm and harmony
- Breathing room reduces cognitive load
- Predictable spacing aids users with visual processing differences

### 3.4 Imagery & Media

**Movie Cover Images:**
- High-quality JPEGs optimized for web (compressed at 85% quality)
- Consistent aspect ratio (3:4 cinema standard)
- Alt text for accessibility ("Avatar movie poster" format)
- Responsive sizing (100% width, max-width constraints)

**Video & Trailers:**
- YouTube embedded for featured trailers (widely accessible)
- Local video file for upcoming movies (full control, no autoplay)
- Multiple subtitle tracks (English & Spanish .vtt files)
- Responsive iframe with aspect-ratio property

**Rationale:**
- JPEGs suitable for photographic content (poster images)
- Aspect-ratio property prevents layout shift as images load
- YouTube provides excellent uptime; local files provide control
- Subtitle tracks support accessibility and bilingual audience

### 3.5 Interactivity & User Experience

**Language Switching:**
- Toggle button in header (English ↔ Spanish)
- JavaScript updates all page text via data attributes
- Selection stored in localStorage (persists across visits)
- Clear labeling with language codes (EN/ES)

**Dark Mode Toggle:**
- Icon-based toggle (sun/moon) in header
- System preference detection (prefers-color-scheme media query)
- User override stored in localStorage
- Smooth CSS transitions (0.3s) between modes

**Form Interactions:**
- Clear visual feedback on focus (outline, border color change)
- Success/error messages with aria-live regions
- Form data stored in localStorage for data retention
- Confirmation message displayed on submission

**Rationale:**
- Language persistence = better UX for returning users
- Dark mode toggle respects accessibility guidelines and preferences
- localStorage keeps data without server (static site requirement)
- Visual focus indicators help keyboard users navigate
- Confirmation feedback reassures users their submission was received

### 3.6 Accessibility Features

**Semantic HTML:**
- `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>` elements
- Proper heading hierarchy (H1 > H2 > H3, no skipped levels)
- `<label>` elements associated with form inputs

**ARIA & Keyboard Navigation:**
- aria-live regions for form feedback messages
- Keyboard-accessible navigation menu
- Skip navigation link (hidden, focusable with Tab)
- Focus management in modal-like elements

**Color & Contrast:**
- 4.5:1 minimum contrast ratio (WCAG AA) for text
- Do not rely on color alone to convey information (text labels included)
- Support for Windows High Contrast mode

**Images & Media:**
- Descriptive alt text for all movie poster images
- Captions/subtitles for video content
- Avoid flashing content (seizure risk)

**Rationale:**
- Semantic HTML improves both accessibility and SEO
- Keyboard navigation essential for users unable to use mouse
- aria-live ensures screen readers announce dynamic changes
- 4.5:1 contrast ratio is WCAG AA standard (legal requirement)
- Bilingual site benefits from clear, descriptive labeling

### 3.7 Performance Decisions

**Static Site Architecture:**
- No database or backend required
- Fast page loads (no server processing)
- localStorage for simple data persistence (suggestions, applications)
- Easy hosting (any static file server: GitHub Pages, Netlify, etc.)

**CSS & JavaScript:**
- Single, unified CSS file (styles.css) reduces HTTP requests
- Inline critical CSS for above-the-fold content
- Modular JavaScript with clear separation of concerns
- No external framework dependencies (vanilla JS)

**Optimization:**
- Image optimization (compression, responsive sizing)
- Lazy loading for below-the-fold content (loading="lazy")
- CSS media queries minimize unnecessary styling
- Python dev server with no-cache headers for development

**Rationale:**
- Static site = fastest possible load times
- No external frameworks = fewer dependencies, smaller bundle size
- localStorage sufficient for membership/suggestion management
- Single CSS file reduces HTTP requests and complexity

### 3.8 Internationalization (i18n)

**Bilingual Approach:**
- All text stored in JavaScript object (e.g., translations = {...})
- HTML uses data attributes (data-en, data-es) with content
- Language toggle button updates all text via DOM manipulation
- No page reload required for language switching

**Rationale:**
- Avoids maintaining duplicate HTML files
- Single CSS file works for both languages
- Fast language switching improves UX
- Bilingual interface attracts diverse student population
- Spanish support increases inclusivity

### 3.9 Mobile-First Approach

**Design Philosophy:**
- Base styles target smallest screens (mobile)
- Media queries progressively enhance for larger screens
- Touch-friendly default button sizes (minimum 44x44px)
- Vertical scrolling prioritized over horizontal

**Benefits:**
- Faster initial CSS load (less bloat for mobile)
- Cleaner, simpler base styles
- Ensures essential features work on all devices
- Progressive enhancement = better browser compatibility

**Rationale:**
- Majority of users access on mobile devices
- Smaller CSS payload improves performance
- Simplicity-first approach reduces bugs
- Students likely to access via phones on campus

---

## 4. Design Consistency & Branding

### Visual Hierarchy
1. **Logo/Brand** - Top left, always visible
2. **Navigation & Controls** - Header, easy access
3. **Page Title** - Large, clear, defines page purpose
4. **Primary Content** - Main article, movie cards, forms
5. **Secondary Content** - Recommendations, related links
6. **Footer** - Links, copyright, less prominent

### Component Consistency
- All buttons styled identically (color, padding, hover effects)
- All cards use same shadow, border radius, spacing
- All form inputs have consistent styling and focus states
- All links underlined or color-indicated for accessibility

### Branding Elements
- Film strip/reel iconography in header
- Cinema-inspired color palette (gold/blue)
- "FilmClub" logo appears on every page
- Consistent language/tone (friendly, welcoming)

---

## 5. Future Enhancements & Scalability

### Potential Improvements
1. **User Profiles** - Track favorited movies and viewing history
2. **Search Functionality** - Find movies by title, genre, year
3. **Comments & Ratings** - Allow users to review and rate movies
4. **Event Calendar** - Upcoming screening times and locations
5. **Backend Database** - Replace localStorage with persistent database
6. **Analytics** - Track popular movies, form submissions, user behavior
7. **Admin Panel** - Easy movie/content management without code
8. **Notification System** - Email alerts for new movies and club events

### Scalability Considerations
- Current architecture supports 50+ movie detail pages
- Static hosting scales to thousands of concurrent users
- localStorage supports typical form submissions without server
- Page templates are modular, easy to replicate

---

## 6. Testing & Quality Assurance

### Cross-Browser Testing
- Chrome/Edge (Chromium-based)
- Firefox (Gecko engine)
- Safari (WebKit, iOS)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Accessibility Testing
- Axe DevTools for automated accessibility checks
- Manual keyboard navigation testing
- Screen reader testing (NVDA/JAWS)
- Color contrast verification (WCAG AA)

### Responsive Testing
- Mobile (320px, 375px, 414px)
- Tablet (768px, 1024px)
- Desktop (1440px, 1920px)
- Real device testing on actual smartphones/tablets

### Performance Testing
- PageSpeed Insights analysis
- Lighthouse audit (performance, accessibility, best practices)
- Real-world network conditions (slow 3G simulation)

---

## 7. Deployment & Hosting

### Current Hosting Options
1. **GitHub Pages** - Free, no configuration needed
2. **Netlify** - Free tier, easy deployment
3. **Any static web host** - AWS S3, Azure Static Web Apps, etc.

### Development Server
- `python dev_server.py` (no-cache headers prevent stale content)
- Alternative: `py -m http.server 5500`

### Version Control
- Git repository for code management
- Feature branches for new pages/features
- Main branch stable and deployable

---

## Conclusion

The FilmClub website is designed with:

✅ **User-centered approach** - Students and film enthusiasts  
✅ **Accessibility prioritized** - WCAG AA compliance  
✅ **Mobile-first responsive design** - Works on all devices  
✅ **Bilingual international support** - English and Spanish  
✅ **Fast static architecture** - Instant page loads  
✅ **Extensible, maintainable codebase** - Easy to expand  
✅ **Cinema-inspired aesthetic** - Professional and thematic  

The design balances modern web standards with simplicity, ensuring the site is fast, accessible, inclusive, and easy to maintain and expand.
