# FarmSync

FarmSync is a simple static website about farming information and technology. It is built with HTML and CSS and has no build or installation step.

## Open the website

Open `home.html` in a browser. You can also open the folder in VS Code and use a local preview extension.

Keep the local assets in the project folder:

- `logo.png` is used in the shared navigation.
- `background.mp4` is used on the Home and Login pages.
- `banner.mp4` is used on the Learning page.

Some page images are loaded from external websites and need an internet connection.

## Website flow

1. Start at **Home** for the FarmSync introduction and links.
2. Choose **Learning** to view information about rice, wheat, maize, sugarcane, and tomatoes.
3. Choose **Crop Calendar** to view seasonal planting guidance, crop care notes, and growing conditions.
4. Choose **Smart Technologies** to see the available farming technologies. Each card opens a detail page:
   - Soil monitoring
   - Smart irrigation
   - Weather monitoring
   - Drone technology
   - Robotics and automation
5. Use **About Us** for service and contact information.
6. **Login** opens a sample sign-in form. The **Search** button on Home opens the Crop Calendar.

The shared navigation on each page links back to the main sections of the site. Service links in the footers also connect related pages.

## Main files

| File | Purpose |
| --- | --- |
| `home.html` | Main landing page |
| `login.html` | Front-end sign-in form example |
| `Learnings.html` | Crop learning page |
| `index.html` | Seasonal crop calendar |
| `smarttech.html` | Smart technology overview |
| `soil-monitoring.html` | Soil monitoring information |
| `irrigation.html` | Smart irrigation information |
| `weather-monitoring.html` | Weather monitoring information |
| `drone-technology.html` | Drone technology information |
| `robotics-automation.html` | Robotics and automation information |
| `Aboutus.html` | About, service, and contact information |

## Stylesheets

- `nav.css` styles the shared site header and navigation.
- `styles.css` styles the Home page and Login form.
- `Learnings.css` styles the Learning page.
- `index.css` styles the Crop Calendar.
- `smarttech.css` styles the technology overview.
- `pages.css` styles the technology detail pages.
- `Aboutus.css` styles the About Us footer.

## Current limits

- Login is a visual example only. It does not check credentials or create accounts; that requires a secure backend.
- Search currently opens the Crop Calendar. It does not search page content.
- Page images hosted elsewhere may change or become unavailable.
