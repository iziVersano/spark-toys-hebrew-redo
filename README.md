# Spark Toys Hebrew — WordPress Theme

A custom WooCommerce theme for Spark Toys, a Hebrew RTL educational toys storefront.

## About

Spark Toys (`spark-toys.com`) sells Hebrew-speaking educational toys for children.
This repo contains the custom WordPress theme built with:
- PHP / WordPress + WooCommerce
- Tailwind CSS (compiled to `assets/css/main.css`)
- Vanilla JS (cart drawer, hero carousel, search overlay)

## Theme Setup

```bash
cd spark-toys-theme
npm install
npm run build    # compiles Tailwind → assets/css/main.css
```

To deploy: upload `spark-toys-theme.zip` via **WP Admin → Appearance → Themes → Add New → Upload Theme**.

## Key Features

- **Hero carousel** — three auto-playing product videos with mute/fullscreen controls
- **Hot Products section** — 3 product cards displayed below the hero
- **Search overlay** — triggered by the header search button; submits to WooCommerce product search
- **Cart drawer** — slides in from the right, powered by the WC Store API
- **Spark Editor** — custom WP admin panel to manage hero products and categories
- **RTL Hebrew** — full right-to-left layout using the Heebo and Assistant typefaces

## Project Structure

```
spark-toys-theme/
  assets/css/        Tailwind source + compiled output
  assets/js/         Cart drawer + main UI (search, nav, video)
  assets/videos/     Hero carousel videos (hero.mp4, galgal.mp4, soldier.mp4)
  inc/               REST endpoints + Spark Editor admin UI
  woocommerce/       WooCommerce template overrides (cart, single product)
  front-page.php     Homepage — hero, hot products, categories, benefits
  header.php         Site header, navigation, cart drawer, search overlay
  search.php         Search results page
  functions.php      Theme setup, WC hooks, AJAX handlers, Customizer settings
```

## Customizing via WP Admin

**Header / Logo:** Appearance → Customize → Site Identity
**WhatsApp button:** Appearance → Customize → פרטי קשר → WhatsApp number
**Hero videos:** Appearance → Customize → Spark Hero Videos
**Hot products / Featured products:** WP Admin → Spark Editor

## Staging

Staging URL: `https://spark-toys.com/prometheus` (WooCommerce REST API v3)
