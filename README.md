# NN Sociale - Telecom Self-Care Landing Page

A French-language telecom self-care page prototype for "NN Social", built as a static front end with HTML, custom CSS, Bootstrap 5, and Vue 2.

## Overview

This project is a single-page interface that presents a mobile subscriber's account summary, internet and call balances, plan-switching offers, internet packages, promotions, and an online recharge section. It is a front-end prototype: balances, offers, phone number, and buttons are static demo values with no backend or account system.

The interface is primarily in French (with an "AR" language control), and the repository name/title reflect the "achat-forfait" page.

## Features

- **Account overview:** "Mon compte" header, displayed phone number, and a Free Fire diamond-pack promotion card.
- **Balance summary:** total credit, recharge credit, monthly plan, previous-month plan, internet usage, and international call minutes in card layouts.
- **Plan switcher:** side-by-side cards for 120 GB and 300 GB offers with bonus minutes and credit.
- **Internet packages:** a grid of prepaid internet plans with prices and "Acheter" buttons.
- **Promotions:** dedicated Free Fire and free Facebook sections.
- **Online recharge section:** a "Rechargement en ligne" area mentioning CIB card recharge, with a "Recharge Maintenant" button.
- **Vue interactions:** hamburger/close icon toggle, mobile navigation overlay, a collapsible help/question element, and dynamic copyright year.
- **Responsive layout and styling:** locally bundled Bootstrap 5.0.2, Font Awesome, custom framework CSS, and SCSS sources.

Buttons and purchase/recharge controls do not perform transactions; there is no payment or telecom API integration.

## Tech stack

- HTML5, CSS3/SCSS
- Bootstrap 5.0.2 and Font Awesome (vendored)
- Vue.js 2.7.14 (vendored) for menu/help state and the footer year

## Project structure

```text
NN-Sociale/
|-- index.html          Single-page layout and inline Vue instance
|-- css/                Bootstrap, Font Awesome, myFreamwork CSS/SCSS, style.css/SCSS and maps
|-- js/                 Bootstrap bundle, Font Awesome JS, Vue 2
|-- imgs/               Brand, promotion, and background images
|-- webfonts/           Font files
`-- README.md
```

## Getting started

No installation or build tools are required.

1. Open `index.html` directly in a modern browser.
2. Resize the viewport to check the responsive layout.
3. Use the menu icon to toggle the navigation overlay.

## Customization

- Replace the demo balance values, offers, prices, phone number, and branding in `index.html`.
- Edit `css/style.css` or the SCSS source files in `css/`; no Sass build script is included, so update the compiled CSS or compile the SCSS with your own tooling.
- Connect the recharge/purchase buttons to real services only after implementing authentication, validation, and secure payment handling.

## License

No license file is included. This repository is a front-end practice/template project with demo branding, copy, and third-party assets. Any material derived from a tutorial or third-party template, as well as bundled libraries, fonts, icons, and images, remains subject to its original terms.
