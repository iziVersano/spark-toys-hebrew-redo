# Spark Toys Hebrew — WordPress Theme

A custom WooCommerce theme for Spark Toys, built with Tailwind CSS.

## Hosting & Domain Management

The production site runs at **spark-toys.com** hosted on a managed WordPress server.

### Getting Host Credentials

To add or manage domains (including CADA domain):

1. Log in to the hosting control panel (cPanel / Plesk) using the credentials held by the site owner
2. Navigate to **Domains → Add Domain** (or "Addon Domains")
3. Enter the new domain name and set the document root to the WordPress installation directory
4. Update the domain's DNS records to point to the server IP (`84.95.247.51`)
5. Wait for DNS propagation (up to 48 hours)

### SSH Access

Emergency access and theme deploys:
- **Host:** `sparktoy@84.95.247.51` on port 22
- Password: stored securely with the site owner — not committed to this repo

### Adding a New Domain

1. Add the domain in the hosting panel (step above)
2. In WP Admin → Settings → General, update "Site Address" if needed
3. Configure any required SSL certificate via the hosting panel or Let's Encrypt

> Contact the hosting provider or site owner for credential access.

## Theme Setup

```bash
cd spark-toys-theme
npm install
npm run build
```

Deploy via **Appearance → Themes → Add New → Upload Theme** using `spark-toys-theme.zip`.
