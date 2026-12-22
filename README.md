# HOSUE — Luxury Real Estate & Property Template

A state-of-the-art, premium HTML5/CSS3/Vanilla JS website template built for high-end single property listings, luxury suites, and real estate concierge services. Designed with a custom light-sage green, white, and luxury gold palette, featuring diagonal parallax splits, interactive testimonials, and a standalone local administration dashboard.

---

## 💎 Key Features

- **Cohesive Branding Theme:** Seamless transitions from dark slate variables to a premium, lightweight, light green/gold color scheme matching the flagship property illustrations.
- **Capsule Navigation Header:** A floating white capsule menu with sticky scroll tracking, hamburger toggle support for mobile viewports, and clean non-dropdown paths.
- **Custom Skewed Hero Split:** A diagonal split banner (`skewX` layout) separating a desaturated overlay panel from a bright villa photo, finished with a thick white border line and a floating pricing badge.
- **Local Storage Admin Console (`admin.html`):** A standalone, hidden administrative dashboard that captures contact inquiries, private tour bookings, and newsletter signups. Updates **live in real-time** via custom event hooks when forms are submitted in other tabs. Includes simulation controls and client-side CSV downloads.
- **Zero-Dependency Dev Server:** Includes a lightweight static server (`server.js`) using native Node.js libraries to bypass browser `localStorage` restrictions over the `file://` protocol.
- **Clean Responsive Styling:** Full fluid layouts built using vanilla CSS variables, transitions, and flex/grid systems (no bloated utility frameworks like Tailwind).

---

## 📂 Project Organization

```text
hosue/
├── assets/
│   ├── css/
│   │   ├── style.css       # Core subpage styling & layouts
│   │   ├── pages.css       # Form inputs, blog grids, & green branding accents
│   │   └── hosue.css       # Flagship index layout, diagonal splits, & overrides
│   ├── images/             # Premium imagery, vectors, & star decorations
│   └── js/
│       └── hosue.js        # Testimonial sliders, scroll handlers, & form captures
├── about.html              # Custom hero & agent overview (Alex Roy profile)
├── apartments.html         # Luxury suite cards & property grids
├── blog.html               # Main design journal & article list
├── blog-single.html        # Featured article page
├── contact.html            # Private consultation schedule booking form
├── index.html              # Flagship homepage (hero carousel & property slider)
├── admin.html              # Standalone Local Admin Panel (concierge inbox)
├── server.js               # Zero-dependency Node.js dev server script
└── README.md               # Project documentation
```

---

## 🚀 Running the Project

To ensure that the browser is allowed to share the local database (`localStorage`) across different pages (which is often blocked by browsers running on raw `file://` local files), run the included local server:

1. Make sure you have **Node.js** installed on your system.
2. Open your terminal in the project's root folder.
3. Start the dev server:
   ```bash
   node server.js
   ```
4. Open the following address in your browser:
   **[http://localhost:8080/](http://localhost:8080/)**

---

## 🛡️ Admin Concierge Panel

To review requests, schedule tours, or export customer data:
1. Navigate directly to **[http://localhost:8080/admin.html](http://localhost:8080/admin.html)** (note: this link is purposely omitted from the public navbar to keep the administration dashboard private).
2. Use the filters to browse by *Consultation Request*, *Message*, or *Newsletter Subscription*.
3. Click **Simulate Mock Data** to instantly pre-populate the grid with sample submissions to test and inspect the dashboard's features.
4. Click **Export CSV** to download all client records into an Excel-compatible spreadsheet.
