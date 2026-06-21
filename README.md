# Spark Toys Hebrew — WordPress Theme

A custom WooCommerce theme for [Spark Toys](https://spark-toys.com), built with Tailwind CSS and designed for a Hebrew RTL storefront.

## Customizing the Site Header via WP Admin

You can change header content without touching template files:

1. Log in to **WP Admin** (`/wp-admin`)
2. Go to **Appearance → Customize**
3. Under **Site Identity** you can update the logo, site title, and tagline
4. Under **Spark Toys Settings** (theme panel) you can:
   - Upload a custom logo image
   - Enable/disable the WhatsApp button and set the number
   - Change hero video URLs (Video 1, 2, 3)
5. Click **Publish** to save

> To change the header navigation links, go to **Appearance → Menus** and assign a menu to the **Primary Menu** location.

## Theme Setup

```bash
cd spark-toys-theme
npm install
npm run build    # compiles Tailwind CSS → assets/css/main.css
```

To deploy: upload `spark-toys-theme.zip` via **Appearance → Themes → Add New → Upload Theme**.

## Project Structure

```
spark-toys-theme/
  assets/css/        Tailwind source + compiled CSS
  assets/js/         Cart drawer + main UI interactions
  assets/videos/     Hero carousel videos
  inc/               REST endpoints + Spark Editor admin panel
  woocommerce/       WooCommerce template overrides
  front-page.php     Homepage template
  header.php         Site header + nav
  search.php         Search results page
```

## WooCommerce REST API (Staging)

Staging URL: `https://spark-toys.com/prometheus`
WC REST API v3 — consumer key/secret stored in project secrets.
