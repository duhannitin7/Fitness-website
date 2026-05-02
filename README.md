# 💪 Fitness Website

A fully responsive, modern fitness and gym trainer website built with **HTML5**, **CSS3**, **SCSS**, **Bootstrap 4**, and **jQuery**. Designed to showcase gym services, training programs, pricing plans, and blog content with a sleek dark-themed UI and smooth animations.

---

## 🌐 Live Preview

> Open `index.html` in your browser to view the website locally.

---

## 📸 Screenshots

| Page | Description |
|------|-------------|
| **Home** | Hero slider, training categories, services, gallery, pricing, blog, video section |
| **About** | Detailed about section with imagery and trainer information |
| **Courses** | Training courses and programs offered |
| **Pricing** | Flexible membership plans with feature breakdowns |
| **Gallery** | Image gallery showcasing gym facilities and workouts |
| **Blog** | Blog listing with sidebar widgets (categories, tags, newsletter) |
| **Blog Details** | Full blog post with comments section and author info |
| **Contact** | Contact form with Google Maps integration and location details |
| **Elements** | UI component showcase (buttons, accordions, tabs, etc.) |

---

## ✨ Features

- 🎨 **Dark-Themed Modern UI** — Sleek black background with bold red accents for a powerful gym aesthetic
- 📱 **Fully Responsive** — Mobile-first design that adapts beautifully to all screen sizes (desktop, tablet, mobile)
- 🎬 **Smooth Animations** — WOW.js powered scroll-triggered animations throughout the site
- 🖼️ **Interactive Gallery** — Hover-direction-aware overlay effects on gallery images
- 💰 **Pricing Cards** — Clean pricing section with feature checklists and call-to-action buttons
- 📝 **Blog System** — Full blog listing and detail pages with sidebar widgets, categories, and tags
- 📧 **Contact Form** — Functional contact form with Google Maps integration
- 🎥 **Video Section** — Embedded YouTube video popup with Magnific Popup
- 🍔 **Mobile Navigation** — SlickNav mobile menu for seamless small-screen navigation
- ⬆️ **Back to Top** — Scroll-to-top button for improved UX
- ⏳ **Preloader** — Animated loading screen for a polished feel
- 🔝 **Sticky Header** — Navigation bar that sticks on scroll for easy access

---

## 🗂️ Project Structure

```
Fitness-Website/
├── index.html              # Homepage
├── about.html              # About page
├── courses.html            # Training courses page
├── pricing.html            # Membership pricing page
├── gallery.html            # Photo gallery page
├── blog.html               # Blog listing page
├── blog_details.html       # Blog post detail page
├── contact.html            # Contact page with form & map
├── elements.html           # UI elements showcase
├── main.html               # Alternate entry point
├── contact_process.php     # Server-side contact form handler
├── .gitignore              # Git ignore rules
├── README.md               # Project documentation
├── Doc/                    # Documentation & syntax highlighter assets
└── assets/
    ├── css/                # Compiled CSS stylesheets
    │   ├── style.css       # Main stylesheet
    │   ├── bootstrap.min.css
    │   ├── owl.carousel.min.css
    │   ├── fontawesome-all.min.css
    │   ├── animate.min.css
    │   ├── magnific-popup.css
    │   ├── slick.css
    │   └── ...
    ├── scss/               # SCSS source files
    │   ├── style.scss      # Main SCSS entry point
    │   ├── _variables.scss # Design tokens & variables
    │   ├── _mixins.scss    # Reusable SCSS mixins
    │   ├── _common.scss    # Global styles & utilities
    │   ├── _headerMenu.scss
    │   ├── _footer.scss
    │   ├── _h1-hero.scss
    │   ├── _pricing.scss
    │   ├── _gallery.scss
    │   ├── _blog_page.scss
    │   ├── _contact.scss
    │   └── ...
    ├── js/                 # JavaScript files
    │   ├── main.js         # Custom main script
    │   ├── contact.js      # Contact form handling
    │   ├── bootstrap.min.js
    │   ├── owl.carousel.min.js
    │   ├── slick.min.js
    │   ├── wow.min.js
    │   ├── jquery.magnific-popup.js
    │   └── ...
    ├── img/                # Image assets
    │   ├── hero/           # Hero section images
    │   ├── gallery/        # Gallery & section images
    │   ├── icon/           # SVG & PNG icons
    │   ├── logo/           # Brand logos
    │   ├── post/           # Blog post images
    │   ├── elements/       # UI elements images
    │   └── favicon.ico
    └── fonts/              # Custom icon fonts (Flaticon)
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic page structure |
| **CSS3** | Styling, animations, and transitions |
| **SCSS/Sass** | Modular and maintainable stylesheets |
| **Bootstrap 4** | Responsive grid system and UI components |
| **jQuery 1.12** | DOM manipulation and plugin integration |
| **Font Awesome 5** | Icon library |
| **Flaticon** | Custom fitness-themed icons |
| **Owl Carousel** | Touch-enabled carousel/slider |
| **Slick Slider** | Hero section slider |
| **WOW.js** | Scroll-triggered CSS animations |
| **Animate.css** | CSS animation library |
| **Magnific Popup** | Responsive lightbox & video popup |
| **Gijgo** | Date picker widget |
| **SlickNav** | Responsive mobile menu |
| **Waypoints** | Trigger functions on scroll position |
| **CounterUp** | Animated number counters |

---

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Optional: A local development server (e.g., VS Code Live Server extension)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/duhannitin7/Fitness-Website.git
   ```

2. **Navigate to the project**
   ```bash
   cd Fitness-Website
   ```

3. **Open in browser**
   ```bash
   # Simply open index.html in your browser
   # Or use VS Code Live Server for hot-reloading
   ```

### SCSS Compilation (Optional)

If you want to modify styles and recompile SCSS:

```bash
# Install Sass globally
npm install -g sass

# Watch for changes and compile
sass --watch assets/scss/style.scss:assets/css/style.css
```

---

## 📄 Pages Overview

### 🏠 Home (`index.html`)
The landing page features a full-screen hero slider with animated text, training category cards, service offerings (Body Building, Muscle Gain, Weight Loss), an interactive hover-direction gallery, pricing plans, about section, blog previews, video background section, and contact information.

### 👤 About (`about.html`)
Detailed information about the gym trainer with imagery, background story, and a call-to-action to explore courses.

### 📚 Courses (`courses.html`)
Showcases available training programs and courses with descriptions and imagery.

### 💰 Pricing (`pricing.html`)
Three-tier membership pricing cards with feature checklists including free riding, unlimited equipment, personal trainer access, weight losing classes, and flexible month-to-month plans.

### 🖼️ Gallery (`gallery.html`)
A responsive image gallery showcasing gym facilities, training sessions, and fitness achievements with interactive hover effects.

### 📰 Blog (`blog.html`)
Blog listing page with featured images, date stamps, category tags, and a sidebar with search, categories, popular posts, and tag cloud widgets.

### 📖 Blog Details (`blog_details.html`)
Full blog post view with rich content, author bio section, navigation between posts, comment section with threaded replies, and a comment submission form.

### 📞 Contact (`contact.html`)
Contact page featuring an embedded Google Map, contact form with validation, and location/phone/email information cards.

### 🧩 Elements (`elements.html`)
A comprehensive UI component showcase including buttons, accordions, tabs, form elements, counters, and typography samples.

---

## 🎨 Customization

### Colors
The primary color scheme is defined in `assets/scss/_variables.scss`:
- **Primary/Theme Color**: `#FF0000` (Red)
- **Background**: `#000` (Black)
- **Text**: `#fff` (White)

### Fonts
- **Headings**: [Oswald](https://fonts.google.com/specimen/Oswald) — Bold, condensed sans-serif
- **Body**: [Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed) — Clean, readable sans-serif

---

## 📱 Browser Support

| Browser | Support |
|---------|---------|
| Chrome | ✅ Latest |
| Firefox | ✅ Latest |
| Safari | ✅ Latest |
| Edge | ✅ Latest |
| Opera | ✅ Latest |
| IE 11 | ⚠️ Partial |

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Nitin Duhan**

- GitHub: [@duhannitin7](https://github.com/duhannitin7)

---

## 🙏 Acknowledgments

- [Bootstrap](https://getbootstrap.com/) — Responsive CSS framework
- [Font Awesome](https://fontawesome.com/) — Icon library
- [Google Fonts](https://fonts.google.com/) — Oswald & Roboto Condensed typefaces
- [WOW.js](https://wowjs.uk/) — Scroll animation library
- [Owl Carousel](https://owlcarousel2.github.io/OwlCarousel2/) — Touch carousel plugin
- [Magnific Popup](https://dimsemenov.com/plugins/magnific-popup/) — Lightbox plugin

---

⭐ **If you found this project useful, please consider giving it a star!**
