# Eco Fly Ash Brick — Digital Visiting Card

Responsive static website for Eco Fly Ash Brick, built with HTML, CSS and vanilla JavaScript.

## Vercel deployment
- Framework preset: **Other**
- Build command: leave blank
- Output directory: `.`
- Deploy from the repository root.

## Assets
The banner and logo in `index.html` currently reference the exact Facebook-hosted image URLs supplied for this project. If Facebook expires those CDN URLs, upload the originals to `assets/` and update the image paths.
The four product visuals are original SVG illustrations in `assets/products/`. Replace their paths in the `products` array with your own product photos when available.

## Contact saving
The Save Contact button shares a vCard through the phone's native share sheet when supported. Visitors must confirm adding it in Contacts; browsers cannot silently write to a visitor's address book. A VCF download is used as fallback.
