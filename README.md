# LearnHub — Moodle Theme
**Version:** 1.0.0 (Build 20241007)
**Requires:** Moodle 4.5 (build 20241007)
**Parent theme:** Boost

---

## Overview

LearnHub is the official IBS Software LMS theme, built as a child of Moodle's Boost theme.  
It provides a clean, branded experience for product training across **iTravel**, **iFlight Crew**, and **iStay** programmes.

### Design highlights
- IBS Software cyan (`#00bcd4`) brand colour throughout
- **Sora** display typeface + **DM Sans** body font (loaded from Google Fonts)
- Responsive navigation drawer with product-category groupings
- Animated course cards with completion progress bars
- Branded login page, frontpage hero banner, and custom footer
- Full SCSS compilation via Boost's pipeline — all colours overridable from admin settings

---

## Installation

1. **Upload** — Go to `Site administration → Plugins → Install plugins`, upload `theme_learnhub.zip`, and follow the prompts.  
   _Or_ extract the zip into `<moodle_root>/theme/learnhub/` manually.

2. **Upgrade database** — Visit `Site administration → Notifications` to run any pending upgrade steps.

3. **Activate** — Go to `Site administration → Appearance → Themes → Theme selector` and choose **LearnHub**.

4. **Configure** — Go to `Site administration → Appearance → Themes → LearnHub` to:
   - Upload your logo
   - Override the brand colour
   - Override the background colour
   - Paste custom SCSS snippets

---

## File structure

```
theme/learnhub/
├── amd/src/
│   └── loader.js              AMD module (scroll shadow, progress bar animation)
├── classes/output/
│   ├── core_renderer.php      Custom renderer (logo, footer copyright)
│   └── icon_system_fontawesome.php
├── lang/en/
│   └── theme_learnhub.php     English language strings
├── layout/
│   ├── columns1.php           Single-column (popup / print)
│   ├── columns2.php           Standard two-column (most pages)
│   ├── embedded.php           Embedded / redirect
│   ├── frontpage.php          Site front page (hero banner)
│   ├── login.php              Login page
│   ├── maintenance.php        Maintenance mode
│   └── secure.php             Secure / exam mode
├── pix/
│   ├── favicon.ico
│   └── screenshot.png
├── scss/
│   ├── pre.scss               Bootstrap variable overrides (brand colours, fonts)
│   └── post.scss              LearnHub custom component styles
├── templates/
│   ├── columns1.mustache
│   ├── columns2.mustache
│   ├── drawer-blocks.mustache
│   ├── drawer-nav.mustache
│   ├── embedded.mustache
│   ├── footer.mustache
│   ├── frontpage.mustache
│   ├── login.mustache
│   ├── maintenance.mustache
│   ├── navbar.mustache
│   ├── page-header.mustache
│   └── secure.mustache
├── config.php                 Theme configuration
├── lib.php                    SCSS callbacks & pluginfile handler
├── settings.php               Admin settings page
└── version.php                Plugin metadata (Moodle 4.5 / build 20241007)
```

---

## Customisation

### Changing colours without code
Navigate to **Site administration → Appearance → Themes → LearnHub** and use the colour pickers for:
- **Brand colour** (default `#00bcd4`)
- **Background colour** (default `#f4f8fb`)

Then purge the theme cache (`Site administration → Development → Purge all caches`).

### Adding custom SCSS
Paste raw SCSS into the **Raw SCSS** or **Extra SCSS** field in the admin settings — it is compiled alongside the theme's own stylesheets.

---

## Compatibility

| Component | Version |
|-----------|---------|
| Moodle LMS | 4.5 (build 20241007) |
| PHP | 8.1 – 8.3 |
| Bootstrap | 4.6 (via Boost parent) |
| Font Awesome | 6.x (via Boost parent) |

---

## Licence

GNU General Public License v3 or later — http://www.gnu.org/copyleft/gpl.html  
© 2024 IBS Software
