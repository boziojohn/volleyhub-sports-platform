# VolleyHub

**VolleyHub** is a front-end web application built with **HTML5** and **CSS3** designed around a volleyball league and club hub. It presents league information, teams, fixtures/matches, standings, and interactive-style pages for managing clubs and match results, supported by local media assets such as team logos, squad rosters, sponsor graphics, photos, and match highlight videos.

## What the Project Is & What It Does

Rather than being a raw code skeleton, this project serves as a structured multi-page web interface for following and organizing volleyball competition content:

- **Home & Overview (`index.html`)**: Introduces the platform, featured highlights, league atmosphere, and navigation across the site.
- **Clubs & Rosters (`clubs.html`)**: Showcases participating volleyball clubs along with visual assets such as club logos and team roster imagery.
- **Matches & Standings (`matches.html`, `table.html`)**: Displays scheduled/played matches and league standings/tables for tracking team performance.
- **Club & Result Forms (`add_club.html`, `add_result.html`)**: Provides structured interfaces/pages for adding a new club or recording match results.
- **Authentication Views (`login.html`, `sign-up.html`)**: Includes user sign-in and registration pages for account-oriented workflows.
- **Styling & Media (`styles/style.css`, `media/`)**: Centralizes layout and visual styling in `style.css`, paired with organized folders for images, club logos, rosters, sponsors, and match highlight videos.

## Project Structure

```text
├── index.html            # Main landing page
├── clubs.html            # Volleyball clubs and roster showcase
├── matches.html          # Matches and fixtures view
├── table.html            # League standings / table view
├── add_club.html         # Page for adding a club
├── add_result.html       # Page for submitting match results
├── login.html            # User login page
├── sign-up.html          # User registration page
├── styles/
│   └── style.css         # Global styles and layout rules
└── media/
    ├── images/           # General volleyball photography
    ├── logos/            # Club logos
    ├── roster/           # Team roster images
    ├── sponsor/          # Sponsor logos
    └── videos/           # Match highlight videos

