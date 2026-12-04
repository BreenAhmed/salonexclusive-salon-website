<div align="center">

# Salon Exclusive — Hair Salon & Product Website

**Full-stack website for Salon Exclusive: hair care, styling and the Re-born, STAS and Logomatter product lines, with a complete admin panel.**

[![Live site](https://img.shields.io/badge/live-salonexclusive.no-B76E79?style=flat-square)](https://salonexclusive.no)
![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?style=flat-square&logo=sass&logoColor=white)

</div>

---

## Overview

A premium salon website with video-led design that presents the salon's services and its own product lines, publishes a blog, and collects customer inquiries and product orders — all managed from a private admin panel.

## Features

**Public website**
- Landing page with hero video and product highlights
- Dedicated pages for the **Re-born** and **STAS** product lines
- Product detail pages with clean URLs (`/product/{id}`)
- Blog with listing and single-post pages
- Contact form with inquiry types saved to the database

**Admin panel** (`/admin`)
- Dashboard with overview statistics
- Product management (Re-born, STAS, Logomatter)
- Blog posts with draft / published / archived states
- Logomatter order tracking
- Contact inquiry inbox with status workflow
- Media uploads for blog content

See the [admin guide](admin/README.md) for details.

## Tech stack

| Layer | Technology |
|-------|------------|
| Backend | PHP (PDO) |
| Database | MySQL / MariaDB (`utf8mb4`) |
| Frontend | HTML, Bootstrap-based theme, jQuery, Owl Carousel, AOS |
| Styles | SCSS → `css/style.css` |
| Server | Apache with `mod_rewrite` |

## Getting started

```bash
git clone https://github.com/BreenAhmed/salonexclusive-salon-website.git
cd salonexclusive-salon-website
```

1. Create a database and import the structure:
   ```bash
   mysql -u USER -p DATABASE < database/schema.sql
   ```
2. Create your local credentials file (it is git-ignored):
   ```bash
   cp config/secrets.example.php config/secrets.php
   ```
   Fill in the database settings and choose a strong `ADMIN_PASSWORD` for the admin panel.
3. Make `uploads/` writable and serve the folder with Apache + PHP. If the site lives in a subfolder, set `RewriteBase` in `.htaccess`.

## Project structure

```
├── admin/        Admin panel (products, blog, orders, inquiries)
├── config/       Database configuration
├── css/ · scss/  Styles (SCSS source + compiled CSS)
├── js/ · fonts/ · images/
├── database/     schema.sql
├── uploads/      Media uploaded from the admin
├── index.php · reborn.php · stas.php · product.php
└── blog.php · blog-single.php · contact.php
```

## Security

Database credentials and the admin password are never committed — they live in `config/secrets.php` (or environment variables).

---

<div align="center">
Built by <a href="https://github.com/BreenAhmed">Breen</a>
</div>
