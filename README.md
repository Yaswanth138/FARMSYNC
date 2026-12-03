# FarmSync
https://farmsync-farm.netlify.app/


FarmSync is our group’s small farming website. We brought crop guides and smart-farming topics together so visitors can start at Home and follow whichever subject interests them.

It is a static site for now: the pages are made with HTML and CSS, and there is no setup step before viewing them.

## Take a look around

Open `home.html` in a browser. The menu takes you to the main sections:

- **Learning** has short introductions to rice, wheat, maize, sugarcane, and tomato.
- **Crop Calendar** gives a seasonal overview, a few crop-care notes, and growing conditions.
- **Smart Technologies** is the starting point for the soil, irrigation, weather, drone, and robotics pages.
- **About Us** has the project’s service and contact information.

There are also two buttons on Home: **Login** opens a sample sign-in page, while **Search** takes you to the Crop Calendar.

## If you are opening the project in VS Code

You can open `home.html` directly, or use Live Server to preview your edits. Keep `logo.png`, `background.mp4`, and `banner.mp4` beside the HTML files; the pages use them for the logo and banners. Some other images come from external websites, so they need an internet connection.

## Pages and styles

| Page | File | Styles |
| --- | --- | --- |
| Home | `home.html` | `styles.css` |
| Login | `login.html` | `styles.css` |
| Learning | `Learnings.html` | `Learnings.css` |
| Crop Calendar | `index.html` | `index.css` |
| Smart Technologies | `smarttech.html` | `smarttech.css` |
| Soil monitoring | `soil-monitoring.html` | `pages.css` |
| Smart irrigation | `irrigation.html` | `pages.css` |
| Weather monitoring | `weather-monitoring.html` | `pages.css` |
| Drone technology | `drone-technology.html` | `pages.css` |
| Robotics and automation | `robotics-automation.html` | `pages.css` |
| About Us | `Aboutus.html` | `Aboutus.css` |

`nav.css` contains the shared menu styles used across the pages.

## What is not connected yet

The Login page is only a visual example; it will not sign anyone in without an authentication service. Search is a shortcut to the calendar, not a search across the site. Images hosted elsewhere may change or stop loading.
