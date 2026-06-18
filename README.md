# Tembeza
A modern, fast, fully customizable WordPress theme built for tour operators, safari companies, and travel agencies. Designed and developed in Kenya, built for the world's adventurers.
# Tembeza

**A modern WordPress theme built for tours, safaris, and travel companies — designed and developed in Kenya.**

> *Tembeza* (Swahili: "to tour / to take someone around") is a fast, flexible, and visually striking WordPress theme purpose-built for tour operators, safari companies, travel agencies, and adventure brands. Built with East African hospitality in mind, designed for adventurers everywhere.

---

##  Summary

Most travel-industry WordPress themes are generic, bloated, or built without any understanding of how tour and safari businesses actually operate — itineraries, package pricing, multi-day trips, destination galleries, and booking inquiries.

Tembeza was built to fix that. It's lightweight, SEO-friendly, mobile-first, and tailored specifically for the workflows of tour and travel companies, from boutique safari operators to large multi-destination agencies.

##  Features

- **Tour & Package Post Types** — dedicated custom post types for tours, destinations, and itineraries
- **Destination Galleries** — image-rich layouts optimized for showcasing landscapes, wildlife, and experiences
- **Booking & Inquiry Ready** — built-in support for booking/contact forms and integration with popular booking plugins
- **Itinerary Builder Layout** — day-by-day itinerary display blocks for multi-day tour packages
- **SEO Optimized** — clean semantic markup, schema-ready structure, fast load times
- **Mobile-First & Responsive** — designed for the growing share of travelers booking from mobile
- **Customizer Support** — colors, logo, homepage sections, and layout options without touching code
- **Translation Ready** — built with `.pot` file support for multilingual tour businesses
- **Lightweight & Fast** — no unnecessary bloat, optimized for performance and Core Web Vitals
- **WooCommerce Compatible** *(optional)* — for agencies selling packages or merchandise directly online

##  Screenshots

*(I will add screenshots of the homepage, tour listing page, single tour/itinerary page, and mobile view here)*

## Requirements

- WordPress 6.0 or higher
- PHP 8.0 or higher
- A modern browser for the live customizer preview

## Installation

1. Download the theme as a `.zip` file (or clone this repository).
2. In your WordPress dashboard, go to **Appearance → Themes → Add New → Upload Theme**.
3. Upload the `.zip` file and click **Install Now**.
4. Click **Activate**.
5. Go to **Appearance → Customize** to set up your logo, colors, and homepage sections.

For developers cloning directly from GitHub:

```bash
git clone https://github.com/<your-username>/tembeza.git
cd tembeza
```

Then copy or symlink the folder into your local WordPress `wp-content/themes/` directory.

## Customization

Tembeza is built to be customized without needing to dig into code:

- **Appearance → Customize** — update site identity, colors, and typography
- **Homepage sections** — toggle and reorder featured tours, testimonials, and destination highlights
- **Widgets & Menus** — standard WordPress widget areas and menu locations are supported

Developers extending the theme can find template files organized under `/template-parts/`, with tour-specific logic in `/inc/tours/`.

## Theme Structure

```
tembeza/
├── style.css
├── functions.php
├── header.php
├── footer.php
├── index.php
├── single-tour.php
├── archive-tour.php
├── template-parts/
│   ├── tour-card.php
│   ├── itinerary-day.php
│   └── destination-gallery.php
├── inc/
│   ├── tours/
│   ├── customizer.php
│   └── setup.php
└── assets/
    ├── css/
    ├── js/
    └── images/
```

## Roadmap

- [ ] Multi-currency price display
- [ ] Built-in availability calendar block
- [ ] Deeper integration with popular booking plugins
- [ ] Dark mode support
- [ ] Demo content importer (.xml) for one-click setup

## Contributing

Contributions, issues, and feature requests are welcome. If you'd like to contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Open a pull request

## License

This project is licensed under the GNU General Public License v2.0 or later — the standard license for WordPress themes. See the `LICENSE` file for details.

## Author

Built by **Eric**, a web developer based in Nairobi, Kenya.

If you use Tembeza for your tour or travel business, I'd love to hear about it — feel free to open an issue or reach out.

---

*Tembeza — take your visitors on a journey before they even book.*
