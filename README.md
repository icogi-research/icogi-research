# Horizon Colour Academic Website

This is the real HTML/CSS/JavaScript implementation inspired by the AI mockup. The mockup itself was only a design image; this folder is the working website.

## Preview it

- Double-click `index.html`, or
- Open the folder in VS Code and use the **Live Server** extension.

For a local server from a terminal:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Edit member photos

The sample AI portraits are in `assets/`:

- `aisha.webp`
- `miguel.webp`
- `elena.webp`
- `wei.webp`
- `nandi.webp`
- `luca.webp`

To replace a photo:

1. Crop your real photo to portrait orientation, ideally 4:5.
2. Save it in `assets/`, preferably as WebP or JPEG.
3. In `index.html`, find the member and replace the `src`, for example:

```html
<img src="assets/your-name.webp" alt="Dr Your Name">
```

The CSS automatically crops photos neatly with `object-fit: cover`.

## Edit colours

At the top of `styles.css`, edit the variables under `:root`. The site also includes three clickable palettes in the top navigation: Horizon, Ocean, and Plum.

## Edit content

Open `index.html` in VS Code and replace all sample names, bios, publications, email addresses, projects, partners, and `href="#"` links.

## Publish

Upload the entire folder, including `assets`, rather than uploading only `index.html`.
