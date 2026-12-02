# NEXORA — Premium Laptop Store

A responsive, static laptop storefront with an interactive procedural 3D laptop hero, product catalogue, category filters, sorting, product detail modal, cart and WhatsApp order handoff.

## Run locally

You can open `index.html` directly in a modern browser. For best results, run a small local web server from this folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Configure your store

1. Open `config.json`.
2. Replace `2348000000000` with your WhatsApp number including country code, without `+`, spaces or dashes. Example format: `2348012345678`.
3. Edit product names, prices, descriptions, specifications and image URLs in `app.js`.
4. Change the brand name and contact details in `index.html` as required.

**Important:** Product names, specifications and prices currently serve as editable demo content. Confirm real stock, exact specifications and prices before accepting orders. WhatsApp is the order handoff; payment processing and inventory management are not connected. Newsletter signup is a visual demo until connected to an email marketing service.

## Publish with GitHub Pages

1. Create a new repository on GitHub, for example `nexora-laptop-store`.
2. Upload the contents of this folder (not the ZIP file itself) to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your site URL will appear in the Pages settings.

No build command is required. The 3D scene loads Three.js from jsDelivr, and fonts/product photos load from external providers, so visitors need an internet connection for those assets.

## Project structure

```text
nexora-laptop-store/
├── index.html
├── styles.css
├── app.js
├── config.json
├── README.md
└── .nojekyll
```
