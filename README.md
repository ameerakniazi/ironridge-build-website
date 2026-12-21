# Ironridge Build Co. Website

A multi-page website for **Ironridge Build Co.**, a fictional general contractor offering commercial, residential and renovation construction. It's built with **HTML5 and CSS3 only**: no JavaScript, frameworks or build tools.

**Live website:** https://ameerakniazi.github.io/ironridge-build-website/

## Student Details

| | |
|---|---|
| **Name** | Ameer Ahmed Khan Niazi |
| **Registration No** | 260201089 |
| **Section** | CS-07 B |

## Pages

| File | Page | Contents |
|---|---|---|
| `index.html` | Home | Image slideshow, services overview, "Why Ironridge" section, key numbers, call to action |
| `services.html` | Services | Commercial construction, new residential builds, renovations, project management |
| `projects.html` | Projects | Recent work: Maple Street Office Block, Hillcrest Family Home, Oakview Kitchen Remodel, Harbor Retail Plaza |
| `about.html` | About | Company story and the team: Saad (Founder), Sarim (Site Manager), Ameer (Project Estimator) |
| `safety.html` | Safety | Daily site briefings, certified crews, inspections |
| `contact.html` | Contact | Quote request form and contact details |
| `careers.html` | Careers | Open positions and what the company offers |

## Features

- **Seven linked pages**, each sharing the same header navigation and footer, with the current page highlighted in the menu
- **Automatic slideshow** on the home page, made only with CSS `@keyframes` (three photos fading in turn)
- **Full-width photo section** with a frosted "glass" text box
- **Responsive layout** that adapts to phones and tablets using CSS media queries (`max-width: 820px`)
- **Contact form** with required fields, an email field and a project-type dropdown. It submits through `mailto:`, so it opens the visitor's email app.
- **Consistent styling** from one shared stylesheet, `styles.css`, using CSS variables for colours and the Google Fonts *Barlow* and *Barlow Condensed*

## Folder Structure

```
ironridge-build-website/
├── index.html
├── services.html
├── projects.html
├── about.html
├── safety.html
├── contact.html
├── careers.html
├── styles.css
├── README.md
├── image-01.jpg
├── image-02.jpg
├── image-03.jpg
└── image-04.jpg
```

## How to Run

No installation is needed.

1. Keep all the files, including the 4 photos, together in one folder.
2. Double-click **`index.html`** to open it in any web browser (Chrome, Edge, Firefox).
3. Use the menu at the top to move between pages.

An internet connection is only needed for the Google Fonts. Without one, the site still works but falls back to a system font.

## Technologies Used

- **HTML5:** page structure, navigation, forms
- **CSS3:** layout (Flexbox and Grid), colours, animation, responsive design
