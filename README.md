# EMRG Restoration Solutions website

Live at https://www.emrgrestoration.com. Netlify deploys automatically from the `main` branch.

- Each page is `index.html` inside its folder (`/services/water-damage-restoration/index.html`, etc.).
- Videos, images and the hero animation are in `assets/`.
- `_redirects` sends old Squarespace links to the new pages.
- `netlify.toml` holds the Netlify settings (no build step; the repository root is published as-is).
- The callback form uses Netlify Forms (`name="callback"`).
