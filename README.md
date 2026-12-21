<div align="center">

# Real Electronics — TV Repair Website

**A responsive, serverless business website for a TV repair and electronics service on Relief Road, Ahmedabad.**

### [🔗 View Live Website](https://786riyaz.github.io/Bilal-TV-Repairing/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2017+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)
![Web3Forms](https://img.shields.io/badge/Forms-Web3Forms-d9b068?style=for-the-badge)
![License: ISC](https://img.shields.io/badge/License-ISC-34d399?style=for-the-badge)

<img src="00_UT/01_Hero.png" width="92%" alt="Real Electronics home page with headline, booking buttons and service badges" />

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Visual Gallery](#visual-gallery)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Architectural Decisions](#architectural-decisions)
- [Frontend Architecture](#frontend-architecture)
- [Form Processing and API Reference](#form-processing-and-api-reference)
- [Security](#security)
- [Third-Party Integrations](#third-party-integrations)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Error Handling and Validation](#error-handling-and-validation)
- [Performance, Accessibility and SEO](#performance-accessibility-and-seo)
- [Deployment](#deployment)
- [Code Quality](#code-quality)
- [Developer](#developer)
- [License](#license)

---

## Project Overview

Real Electronics is a single-page website that presents a local TV repair business and turns visitors into service enquiries. It covers the services offered, the repair process, supported brands, customer reviews, common questions and the shop location, and it lets customers book a repair by form, phone or WhatsApp.

The site is built with plain HTML, CSS and JavaScript. It has no build step, application server or database. Form submissions are delivered to the business by email through [Web3Forms](https://web3forms.com).

| Item | Detail |
|---|---|
| Business | Real Electronics, serving since 2017 |
| Location | Haza Patel Pol, Relief Road, Kalupur, Ahmedabad 380001 |
| Phone / WhatsApp | +91 70467 00376 |
| Email | nextrar1@gmail.com |
| Application type | Static single-page website |
| Hosting | GitHub Pages |
| Live website | [786riyaz.github.io/Bilal-TV-Repairing](https://786riyaz.github.io/Bilal-TV-Repairing/) |

## Visual Gallery

### Services and Process

<table>
  <tr>
    <td width="50%"><img src="00_UT/03_Services.png" alt="TV repair services grid" /></td>
    <td width="50%"><img src="00_UT/04_Process.png" alt="Four-step repair process" /></td>
  </tr>
  <tr>
    <td align="center"><b>Repair Services</b></td>
    <td align="center"><b>How It Works</b></td>
  </tr>
</table>

### Brands and Customer Trust

<table>
  <tr>
    <td width="50%"><img src="00_UT/05_Brands.png" alt="Filterable grid of supported TV brands" /></td>
    <td width="50%"><img src="00_UT/06_Review.png" alt="Customer testimonials" /></td>
  </tr>
  <tr>
    <td align="center"><b>Supported Brands</b></td>
    <td align="center"><b>Customer Reviews</b></td>
  </tr>
</table>

### Support and Booking

<table>
  <tr>
    <td width="50%"><img src="00_UT/07_FAQ.png" alt="Frequently asked questions accordion" /></td>
    <td width="50%"><img src="00_UT/08_Booking.png" alt="Repair booking form and contact details" /></td>
  </tr>
  <tr>
    <td align="center"><b>Frequently Asked Questions</b></td>
    <td align="center"><b>Repair Booking</b></td>
  </tr>
</table>

### Footer

<p align="center">
  <img src="00_UT/09_Footer.png" width="80%" alt="Site footer with map, links and newsletter signup" />
</p>

## Key Features

### Customer-facing

| Feature | Description |
|---|---|
| Repair booking form | Collects name, phone, email, TV brand, issue type and details, with inline validation |
| One-tap contact | `tel:`, `mailto:` and WhatsApp links, plus a floating WhatsApp button |
| Service catalogue | Screen replacement, power supply, audio, connectivity, board-level and Smart TV services |
| Brand explorer | Ten brands with category filters and a scrolling logo ticker |
| Repair process | Booking, free diagnosis, repair and warranty in four steps |
| Reviews and FAQ | Testimonial cards, rating summary and an expandable FAQ |
| Location | Embedded Google Map with a directions link |
| Newsletter signup | Email capture from the footer |

### Interface

- Sticky header with a scrolled state and active-section highlighting
- Slide-in mobile menu that closes by button, backdrop, link or <kbd>Esc</kbd>
- Smooth scrolling that accounts for header height
- Animated statistics and scroll-reveal effects
- Toast notifications and a back-to-top button

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Markup | HTML5 | Semantic structure, native `<details>` accordion |
| Styling | CSS3 | Custom properties, Grid, Flexbox, media queries, keyframes |
| Behaviour | Vanilla JavaScript | DOM events, `fetch`, `async`/`await`, `IntersectionObserver` |
| Animation | AOS 2.3.4 | Scroll-triggered reveals |
| Icons | Font Awesome 6.5.0 | Interface and brand icons |
| Typography | Plus Jakarta Sans | Display and body text |
| Email delivery | Web3Forms | Form submission to inbox |
| Hosting | GitHub Pages | Static file hosting |
| Tooling | Node.js, `ignore` ^7.0.17 | Source-merging utility |

## System Architecture

```mermaid
flowchart LR
    V([Visitor's browser])
    subgraph Host[GitHub Pages]
        H[index.html]
        C[index.css]
        J[index.js]
        A[assets/]
    end
    subgraph External[External services]
        W[Web3Forms API]
        CDN[cdnjs, unpkg, Google Fonts]
        M[Google Maps embed]
        U[Unsplash]
    end
    I([Business inbox])

    V -->|HTTPS| Host
    V --> CDN
    V --> M
    V --> U
    J -->|POST JSON| W
    W -->|Email| I
```

## Architectural Decisions

| Decision | Benefit |
|---|---|
| Static site without a framework | No build pipeline; the repository is the deployable artifact |
| Managed form service instead of a custom backend | Enquiries reach the inbox with no server to run or secure |
| Libraries loaded from CDNs | Small repository and no bundling |
| Data attributes for behaviour | Counters and brand filters are configured in markup |
| Native `<details>` for the FAQ | Accessible expand and collapse without JavaScript |
| Local SVG fallback for the hero photo | The hero keeps its artwork if the remote image fails |

## Frontend Architecture

### Page composition

```mermaid
flowchart TD
    T[Top bar and header] --> H[Hero #home]
    H --> S[Statistics]
    S --> SV[Services #services]
    SV --> P[Process #how-it-works]
    P --> B[Brands #brands]
    B --> R[Reviews #testimonials]
    R --> F[FAQ #faq]
    F --> C[Contact #contact]
    C --> FT[Footer]
```

### Technical implementations

**Active navigation.** A passive `scroll` listener finds the last `section[id]` above the header offset and marks the matching desktop and mobile links as active. The same handler toggles the header style after 60 px and shows the back-to-top button after 400 px.

**Animated counters.** An `IntersectionObserver` with a 0.5 threshold starts each `.sb-num[data-target]` counter once. A `requestAnimationFrame` loop applies cubic ease-out over two seconds, then adds `%` or `+` according to the label.

**Brand filtering.** Each tile lists its categories in `data-category`. Selecting a filter shows matching tiles and replays their entry animation.

| Filter | Value |
|---|---|
| All | `all` |
| LED / LCD | `led` |
| OLED / QLED | `oled` |
| Smart TV | `smart` |

**Call-to-action routing.** Every `.cta-button` button closes the mobile menu, scrolls to the booking form and focuses its first field.

**Resize handling.** A 250 ms debounce closes the mobile menu above 1100 px and refreshes AOS positions.

### Design system

Colours, gradients, radii, shadows and easing are defined as CSS custom properties on `:root`.

| Token | Value | Role |
|---|---|---|
| `--bg` | `#0a0a0c` | Page background |
| `--card` | `#141417` | Card surface |
| `--cyan` | `#d9b068` | Primary gold accent |
| `--text` | `#f3ece0` | Body text |
| `--muted` | `#9a948a` | Secondary text |
| `--green` | `#34d399` | Availability indicator |

### Responsive behaviour

| Maximum width | Main changes |
|---|---|
| 1100 px | Burger menu replaces desktop navigation |
| 992 px | Services and reviews use two columns |
| 900 px | Hero and contact sections stack |
| 640 px | Services and reviews use one column |
| 560 px | Header booking button is hidden |

## Form Processing and API Reference

The website consumes one external endpoint.

```http
POST https://api.web3forms.com/submit
Content-Type: application/json
Accept: application/json
```

### Booking request flow

```mermaid
sequenceDiagram
    actor U as Customer
    participant F as Booking form
    participant J as index.js
    participant W as Web3Forms
    participant B as Business inbox

    U->>F: Submit
    F->>J: submit event
    J->>J: Validate required fields
    alt Invalid input
        J-->>U: Inline errors and toast
    else Valid input
        J->>J: Disable button, show spinner
        J->>W: POST form data as JSON
        alt success is true
            W->>B: Email enquiry
            J-->>U: Reset form, confirm callback
        else Request fails
            J-->>U: Offer phone and WhatsApp
        end
        J->>J: Restore button
    end
```

<details>
<summary><b>Booking request fields</b></summary>

| Field | Source | Required | Client validation |
|---|---|---|---|
| `access_key` | Hidden input | Yes | — |
| `subject` | Hidden input | Yes | — |
| `from_name` | Hidden input | Yes | — |
| `botcheck` | Hidden checkbox | Sent only if ticked | Spam trap |
| `Full Name` | Text | Yes | At least 2 characters |
| `Phone` | Telephone | Yes | 7–20 digits, spaces, `+`, `-`, `(`, `)` |
| `Email` | Email | No | — |
| `TV Brand` | Select | Yes | A brand must be selected |
| `Issue Type` | Select | Yes | An issue must be selected |
| `Message` | Text area | No | — |

**Brands:** Samsung, LG, Sony, Panasonic, TCL, Hisense, Philips, Toshiba, Sharp, Vizio, Other.

**Issue types:** Screen Damage / Lines, No Power / Won't Turn On, No Sound, No Display / Black Screen, HDMI / Connectivity, Smart TV / Software, Overheating, Other.

</details>

<details>
<summary><b>Newsletter request body</b></summary>

```json
{
  "access_key": "<value of the access_key input>",
  "email": "customer@example.com",
  "subject": "New Newsletter Signup — Real Electronics"
}
```

The address is checked for a valid email format before it is sent. Each signup arrives in the business inbox as an email.

</details>

## Security

| Measure | Implementation |
|---|---|
| Spam protection | Hidden `botcheck` honeypot on the booking form |
| Safe notifications | Toasts are written with `textContent`, so messages are never parsed as HTML |
| Input validation | Required booking fields are checked before any request |
| Duplicate prevention | Submit controls are disabled while a request is in progress |
| External links | New-tab links use `rel="noopener"` |
| Small attack surface | No user accounts, sessions, server code or database |
| Local data | The site's scripts write no cookies or browser storage |

The Web3Forms access key is part of the client-side markup, as required for browser-based submission. It identifies the destination form and is not an administrative credential.

## Third-Party Integrations

| Service | Use |
|---|---|
| [Web3Forms](https://web3forms.com) | Booking and newsletter email delivery |
| Google Maps | Embedded shop location and directions |
| WhatsApp (`wa.me`) | Direct customer chat |
| Google Fonts | Web typography |
| cdnjs | Font Awesome stylesheet |
| unpkg | AOS stylesheet and script |
| Unsplash | Hero and social-preview photography |

## Project Structure

```text
Bilal-TV-Repairing/
├── index.html                 # Page structure, content and metadata
├── index.css                  # Design tokens, layout, responsive rules
├── index.js                   # Interactions, validation, form delivery
├── assets/
│   ├── brands/                # Ten SVG brand logos
│   └── img/                   # Logos, icons, fallback hero artwork
├── 00_UT/                     # Interface screenshots
├── 00_File_Merger_Tool/
│   └── MergeCodeFile/
│       ├── mergeFiles.cjs     # Merges project sources into one text file
│       └── merge-ignore.txt   # Exclusion rules for the merger
├── .nojekyll                  # Disables Jekyll processing on GitHub Pages
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser
- Git
- Python 3 or any static file server (optional)
- Node.js (only for the source-merging utility)

### Installation

```bash
git clone https://github.com/786riyaz/Bilal-TV-Repairing.git
cd Bilal-TV-Repairing
```

### Local development

```bash
python -m http.server 8000
```

Open `http://localhost:8000`. The website needs no dependency installation. An internet connection is required for CDN assets, the map and form delivery.

### Source-merging utility

Run from the project root on Windows:

```bash
npm install
node 00_File_Merger_Tool/MergeCodeFile/mergeFiles.cjs
```

The script scans the project, applies `merge-ignore.txt` and writes `TV Repairing Complete Code.txt`.

## Configuration

The site uses no environment variables. Settings live directly in the source files.

| Setting | Location |
|---|---|
| Web3Forms access key | Hidden `access_key` input in `index.html` |
| Email subject and sender name | Hidden `subject` and `from_name` inputs |
| Form endpoint | `EMAIL_ENDPOINT` in `index.js` |
| Phone and WhatsApp number | `index.html` links and `index.js` fallback messages |
| Business metadata | Meta tags and JSON-LD in `index.html` |
| Theme colours | `:root` in `index.css` |
| Brand logos | `assets/brands/` (replace using the same filename) |

## Error Handling and Validation

| Scenario | Behaviour |
|---|---|
| Invalid required field | Field is highlighted with a message, and the first error is scrolled into view |
| Correction while typing | The field is revalidated immediately |
| Rejected access key | A configuration message is shown |
| Other API rejection | The server message is shown with phone and WhatsApp fallback |
| Network failure | Customer is directed to call or send a WhatsApp message |
| Invalid newsletter email | Toast is shown and the input is focused |
| Hero image failure | `hero-tv.svg` is displayed |
| AOS unavailable | Script checks prevent AOS calls from raising errors |

## Performance, Accessibility and SEO

**Performance**
- Static delivery with no framework runtime
- Deferred scripts and passive scroll and resize listeners
- Lazy loading for brand logos, footer logo and map
- Vector brand artwork and early connections to Google Fonts
- Scroll animations disabled when the page loads below 768 px

**Accessibility**
- Visible keyboard focus styles
- Reduced-motion support through `prefers-reduced-motion`
- ARIA labels on icon controls and `aria-expanded` on the menu button
- Polite live region for notifications
- Labelled booking fields and descriptive image text

**Search and sharing**
- Descriptive title, meta description and robots directive
- Open Graph and Twitter Card tags
- `LocalBusiness` structured data with address, contact and rating details

## Deployment

The repository is published directly through GitHub Pages.

```mermaid
flowchart LR
    D[Local changes] -->|git push| R[GitHub repository]
    R --> P[GitHub Pages]
    P -->|HTTPS| V([Visitors])
```

1. Push the code to the publishing branch.
2. In the repository, open **Settings → Pages**.
3. Select **Deploy from a branch**, choose the branch and the root folder, then save.

No build command is required.

## Code Quality

- Structure, presentation and behaviour are kept in separate files
- JavaScript runs in strict mode
- Optional chaining and existence checks protect DOM interactions
- Validation rules are declared in one configuration object
- Styling values are centralised as design tokens

## Developer

Developed and maintained by **[786riyaz](https://github.com/786riyaz)**.

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/786riyaz/Bilal-TV-Repairing/issues).

## License

This project is licensed under the **ISC License**, as declared in `package.json`.

Third-party libraries, photographs, brand names and logos remain the property of their respective owners.
