# ☕ Coffee Lover

A responsive website for a speciality coffee shop, built with HTML5, CSS3 and vanilla JavaScript.

![Coffee Lover home page](images/screenshot-home.png)

## Menu preview
![Coffee menu section](images/screenshot-menu.png)

## Features
- Sticky navigation with a mobile menu
- Hero section with latte art illustration
- Six drinks with descriptions, prices and Add to Cart buttons
- Shopping cart with quantity controls, saved in the browser
- About, Why Choose Us, gallery, reviews and contact sections
- Responsive layout, light and dark themes, reduced-motion support

## Built with
HTML5, CSS3 (Grid, Flexbox, custom properties), JavaScript, inline SVG and Google Fonts (Fraunces, DM Sans).

## Getting started
```bash
git clone https://github.com/YOUR-USERNAME/coffee-lover.git
cd coffee-lover
```
Then open `index.html` in your browser. There is nothing to install or build.

## Project structure
```
coffee-lover/
├── index.html
├── css/style.css
├── js/script.js
├── images/          README screenshots
├── .gitignore
└── README.md
```

## Customising
| To change | Edit |
|---|---|
| Colours | `:root` in `css/style.css` |
| Drinks and prices | `menu` in `js/script.js` |
| Gallery artwork | the "Artwork" section of `js/script.js` |
| Reviews | the reviews list in `js/script.js` |
| Contact details and hours | `index.html` |

## Deploy with GitHub Pages
Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Limitations
Checkout and the contact form are demos: no payment is taken and no message is sent. Contact details and reviews are samples, and the map is a placeholder.
