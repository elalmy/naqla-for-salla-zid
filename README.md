<a href="https://ahmed-abdelhamed.com/en/naqla-for-salla-zid/"><img src=".wordpress-org/banner-1544x500.png" alt="Naqla Store Migrator for Salla and Zid"></a>

# Naqla Store Migrator for Salla and Zid

[![WordPress.org version](https://img.shields.io/wordpress/plugin/v/naqla-for-salla-zid?label=WordPress.org&logo=wordpress)](https://wordpress.org/plugins/naqla-for-salla-zid/)
[![CI](https://github.com/elalmy/naqla-for-salla-zid/actions/workflows/ci.yml/badge.svg)](https://github.com/elalmy/naqla-for-salla-zid/actions/workflows/ci.yml)
![WordPress 6.4+](https://img.shields.io/badge/WordPress-6.4%2B-21759b)
![PHP 8.0+](https://img.shields.io/badge/PHP-8.0%2B-777bb4)
[![License: GPL v2 or later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](LICENSE)

Moves a Salla or Zid store to WooCommerce from the raw Excel or CSV export, with the Arabic text repaired on the way in.

**[Product page](https://ahmed-abdelhamed.com/en/naqla-for-salla-zid/)** · **[All my products](https://ahmed-abdelhamed.com/en/products/)** · **[About the author](https://ahmed-abdelhamed.com/en/about/)**

## Why this plugin

Salla and Zid exports often break the moment they are opened in Excel: garbled Arabic, lost variations, Arabic digits read as text. Naqla reads the untouched file, detects the platform and maps the Arabic or English columns for you.

## Features

- **Built-in `.xlsx` and `.csv` reader** with no external PHP libraries.
- **Arabic encoding repair** for Windows-1256, UTF-16 and BOM files, including Arabic digits.
- **Variable products** from Zid parent/child rows and Salla inline options, with nested categories.
- **Orders (HPOS), customers and coupons**, with Arabic order statuses mapped.
- **SEO:** Rank Math and Yoast meta, 301 redirects and an old-sitemap scanner.
- **Local images** converted to WebP.
- **Dry run, rollback** and a launch readiness check for Gulf stores.

## Screenshots

| Dashboard | Product importer |
| --- | --- |
| ![Dashboard](.wordpress-org/screenshot-1.png) | ![Product importer](.wordpress-org/screenshot-2.png) |
| **Orders, customers and coupons** | **301 redirects and sitemap scanner** |
| ![Orders, customers and coupons](.wordpress-org/screenshot-3.png) | ![301 redirects and sitemap scanner](.wordpress-org/screenshot-4.png) |

## Installation

**From WordPress.org:** in your dashboard open **Plugins → Add New**, search for **Naqla Store Migrator for Salla and Zid**, then install and activate it. You can also use WP-CLI:

```bash
wp plugin install naqla-for-salla-zid --activate
```

**From GitHub:** download `naqla-for-salla-zid.zip` from the [latest release](https://github.com/elalmy/naqla-for-salla-zid/releases/latest) and upload it under **Plugins → Add New → Upload Plugin**.

Requires WordPress 6.4+ and PHP 8.0+, with WooCommerce 8.0+ active.

## WP-CLI

```bash
wp naqla-sz import salla-products.xlsx --platform=salla
wp naqla-sz import zid-products.csv --platform=zid
wp naqla-sz stats
wp naqla-sz rollback <id>
```

Declares compatibility with WooCommerce HPOS and Cart & Checkout Blocks.

## Privacy and external services

Files are processed inside your WordPress site. The only outgoing requests download the images listed in your export and, if you ask for it, read your old store's sitemap. Naqla is an independent project and is not affiliated with Salla or Zid.

## بالعربي

<div dir="rtl">

إضافة ووردبريس مجانية بتقرا ملفات تصدير سلة وزد الخام زي ما هي، وبتصلّح العربي تلقائيًا، وبتبني متجرك في ووكومرس بالمنتجات والطلبات والعملاء مع حماية روابطك في جوجل.

- [الصفحة الرسمية والشرح: نقلة لسلة وزد](https://ahmed-abdelhamed.com/naqla-for-salla-zid/)
- [كل المنتجات والإضافات اللي بنيتها](https://ahmed-abdelhamed.com/products/)
- [عن أحمد عبد الحميد](https://ahmed-abdelhamed.com/about/)

</div>

## Author

Built by **[Ahmed Abdelhamed](https://ahmed-abdelhamed.com/en/about/)**, a media buyer and WordPress developer. This plugin is one of the [products and free tools](https://ahmed-abdelhamed.com/en/products/) I build from problems I meet in client work.

Found a bug or have an idea? [Open an issue](https://github.com/elalmy/naqla-for-salla-zid/issues). For guides and details, see the [Naqla Store Migrator for Salla and Zid page](https://ahmed-abdelhamed.com/en/naqla-for-salla-zid/).

## License

[GPL-2.0-or-later](LICENSE). Changes are listed in [CHANGELOG.md](CHANGELOG.md).
