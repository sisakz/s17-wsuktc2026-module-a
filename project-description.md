# Test Project Outline – Module A – Design Implementation

## Competition time

Competitors will have **3 hours** to complete Module A.

## Introduction

**SkyDrop** is a startup that operates autonomous drone delivery stations across major cities, handling last-mile delivery for restaurants, pharmacies, and retailers.

After securing Series B funding, SkyDrop needs a marketing website to attract business partners in new cities. A design team started the project and completed a full mockup for the Home page and a wireframe for the About page — but the project ran behind schedule and the business needs to launch now. The Contact page was never designed; only its requirements were documented.

Your job is to build all three pages. Implement the Home page exactly as designed, interpret the About page wireframe using the brand identity, and create the Contact page yourself based on the requirements below.

## General Description of Project and Tasks

You will implement a **three-page marketing website** for SkyDrop: Home, About, and Contact.

**Technology stack:** HTML, CSS, and JavaScript. You may optionally use the provided Tailwind or Bootstrap CSS (see Assets). No JavaScript UI frameworks (React, Vue, etc.) and no build step. Page interactivity must be vanilla JavaScript (Bootstrap's own bundle is permitted).

**Provided vs. custom work:**

- The Home page must match the provided mockup and reference video.
- The About page must follow the provided wireframe; visual styling is your decision within the brand.
- The Contact page has no mockup or wireframe — you design it while maintaining consistency with the other pages.

**Responsive design:** breakpoints at **480px**, **768px**, and **1024px**. The desktop layout must scale cleanly on large screens, including 4K displays.

**Assets:** logos, images, copy, optional CSS libraries, and design references are provided under `assets/`. All page text is in `assets/texts.txt`.

## Requirements

### Brand

#### Colours

| Token         | Value     | Usage                                                      |
| ------------- | --------- | ---------------------------------------------------------- |
| Primary       | `#0b3d91` | Main brand colour — buttons, links, header accents         |
| Primary Light | `#1a5bc4` | Hover states                                               |
| Primary Dark  | `#082a63` | Gradients, dark backgrounds                                |
| Accent        | `#00b4d8` | Secondary highlights, gradient endpoints, icon backgrounds |
| Accent Light  | `#7dd8e8` | Subtle accents                                             |
| Dark          | `#1a1a2e` | Footer background, dark text headings                      |
| Text          | `#2d2d2d` | Body text                                                  |
| Text Light    | `#555555` | Secondary text, descriptions                               |
| White         | `#ffffff` | Backgrounds, light text on dark                            |
| Light         | `#f4f7fa` | Section backgrounds, input fields                          |
| Border        | `#dde3ea` | Borders, dividers                                          |

These colours are also provided as CSS custom properties in `assets/patterns.css`.

#### Social brand colours (for hover states)

| Platform    | Colour    |
| ----------- | --------- |
| X (Twitter) | `#000000` |
| LinkedIn    | `#0a66c2` |
| Instagram   | `#e4405f` |
| Facebook    | `#1877f2` |

#### Design elements

- Border radius: `4px` across all elements (sharp corners)
- Font: system font stack (Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif)

#### Assets provided

- Logo in two versions: `assets/img/logo_dark.png` (for light backgrounds) and `assets/img/logo_light.png` (for dark backgrounds)
- FontAwesome provided in `assets/fonts/fontawesome.min.css`
- A selection of images in `assets/img/` — use whichever are appropriate for design implementation.
- Favicon sets in `assets/img/favicon-dark/` and `assets/img/favicon-light/` — use whichever matches your theme
- All page text in `assets/texts.txt`
- Optional CSS libraries in `assets/vendor/` — Tailwind (`assets/vendor/tailwind/tailwind.js`, Play CDN, no build step) and Bootstrap 5.3 (`assets/vendor/bootstrap/bootstrap.min.css` + `assets/vendor/bootstrap/bootstrap.bundle.min.js`). Use either, or write your own CSS — your choice.

### Home Page

Implement the provided mockup as designed. Refer to `assets/samples/home.png` for the full page layout and `assets/samples/home.mp4` for animations and interaction behaviour.

#### Sticky Header

- Logo left, nav links right (Home, About, Contact)
- Fixed on scroll, white background, subtle shadow

#### Hero (Video Background)

- Full-screen looping video background with dark overlay
- Heading with rotating text: cycles "Medicine" → "Food" → "Parcels" (vertical slide-up animation)
- Paragraph + two buttons side by side:
  - Primary filled button: "Get Started" → Contact
  - Outline light button: "Learn More" → About
- Sitewide button hover behaviour applies (see General Requirements)

#### Features (6 cards)

- 3-column grid
- Each card: rounded-square icon (primary→accent gradient bg), heading, description
- Hover: card lifts, deeper shadow, accent bottom border appears, icon scales up

| Card | Icon                | Heading             |
| ---- | ------------------- | ------------------- |
| 1    | `fa-bolt`           | 15-Minute Delivery  |
| 2    | `fa-shield-halved`  | Collision Avoidance |
| 3    | `fa-leaf`           | Zero Emissions      |
| 4    | `fa-map-marked-alt` | City-Wide Coverage  |
| 5    | `fa-box-open`       | Smart Packaging     |
| 6    | `fa-chart-line`     | Live Tracking       |

#### Stats (Parallax)

- CSS parallax background image (`parallax-sky.jpg`) + dark overlay
- 4 stat items in a row, each in a semi-transparent glass card
- Numbers: gradient text fill (white→accent), animate from 0 to target on scroll (eased)
- Labels: uppercase, letter-spacing

#### How It Works (4 steps)

- 4 cards in a row, light background
- Each card: gradient accent bar on top edge, numbered circle (primary→accent gradient + drop shadow), heading, description
- Hover: card lifts

#### CTA

- Gradient background (primary-dark → primary → accent)
- Decorative translucent circles in background
- Frosted-glass icon badge centred above heading (`fa-paper-plane`)
- Paragraph + single outline button (inverts on hover)

#### Footer

- Dark background (`#1a1a2e`)
- Column 1: light logo, description, social icons (X, LinkedIn, Instagram, Facebook)
- Columns 2–4: Company, Services, Legal — each with heading + link list
- Social icons: `fa-x-twitter`, `fa-linkedin-in`, `fa-instagram`, `fa-facebook-f` — platform brand colours on hover (see Brand)
- Copyright bar at bottom with dynamic year (see General Requirements)

### About Page

A wireframe is provided in `assets/samples/about-wireframe.png`. Visual styling (colours, spacing, effects) is your decision — keep it consistent with the Home page and brand.

All content and images for this page are provided in `assets/texts.txt` and `assets/img/`.

**Section notes:**

- **Page hero**: gradient background, decorative circles, frosted icon badge (`fa-rocket`), breadcrumb
- **Mission**: two-column — image with floating stat overlay card on left, tag label + heading with accent underline + paragraphs + CTA button on right
- **Values**: dark parallax background, 3 cards with icons:

| Card | Icon           | Heading        |
| ---- | -------------- | -------------- |
| 1    | `fa-bullseye`  | Safety First   |
| 2    | `fa-seedling`  | Sustainability |
| 3    | `fa-handshake` | Community      |

- **Team**: 3 member cards with photos, name, title
- **CTA + Footer**: match Home page

### Contact Page

No mockup or wireframe is provided. Design this page yourself while maintaining visual consistency with the other pages.

**Requirements:**

- Contact details: Head Office address, email addresses, phone number, operations hours
- Contact form:
  - First Name (required)
  - Last Name (required)
  - Email Address (required, must validate format)
  - Phone Number (optional)
  - Subject dropdown (required): Request a Demo, Pricing & Plans, Partnership Enquiry, Technical Support, Press & Media, Other
  - Message textarea (required)
  - Submit button
  - Client-side validation with visual feedback for invalid fields
  - Success state on submission
- Map with location
- Social media links
- CTA section
- Navigation and footer consistent with other pages

Copy and contact details for this page are in `assets/texts.txt`.

### General Requirements

- Valid HTML5 and CSS3
- Technology stack as stated in General Description (optional Tailwind/Bootstrap from `assets/vendor/`, vanilla JavaScript only, no build tooling)
- Responsive design at the breakpoints stated in General Description
- Mobile hamburger navigation
- Active page in navigation must be visually indicated and not be a link
- Colour contrast will be checked with WAVE; pages must have no WAVE contrast errors
- Aria labels must be present on all interactive elements (navigation links, buttons, form controls, social/icon links)
- Social hover states must use each platform's brand colour (see Brand)
- All buttons must use a left-to-right fill sweep animation on hover with colour inversion
- Border radius of 4px across all elements (sharp corners), as in Brand
- All pages must include the provided favicon
- Copyright year in the footer must be set dynamically with JavaScript

## Assessment

Module A will be assessed in a current stable browser. Assessment will include:

- Visual accuracy of the Home page against `assets/samples/home.png` and interaction behaviour shown in `assets/samples/home.mp4`
- Creative interpretation of the About page wireframe (`assets/samples/about-wireframe.png`) while maintaining brand consistency
- Contact page design quality, required elements, and form validation behaviour
- Responsive layout at the specified breakpoints and large desktop viewports
- Valid HTML5 and CSS3 (W3C validators; warnings may be ignored)
- Accessibility: WAVE contrast checks with no contrast errors; aria labels on interactive elements
- Navigation behaviour including mobile hamburger menu and active-page indication
- Sitewide interaction details as specified in Requirements (button hover, social colours, parallax and scroll animations, dynamic copyright year)

## Mark distribution

| WSOS SECTION | Description                            | Points |
| ------------ | -------------------------------------- | ------ |
| 1            | Work organization and self-management  | 1      |
| 2            | Communication and interpersonal skills | 1      |
| 3            | Design Implementation                  | 13     |
| 4            | Front-End Development                  | 2      |
| 5            | Back-End Development                   | 0      |
| **Total**    |                                        | **17** |
