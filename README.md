# Virtual Pace Clock (One‑File Site)

This repo hosts the **Virtual Pace Clock** as a single HTML page. It’s optimized for iPad/iPhone (Safari), laptops, and large displays. No build tools, no dependencies.

## Quick start (GitHub Pages)
1. Create a new GitHub repo (public is easiest), and upload the files in this folder (`index.html`, `.nojekyll`, this README).
2. In **Settings → Pages**, set **Source** to **Deploy from a branch**, choose your default branch (e.g., `main`) and **/ (root)**.
3. Save; wait for the site to build. Your URL will look like:  
   `https://<your-username>.github.io/<your-repo>/`

> Tip: To force-refresh client caches after you update the file, append a version query like `?v=9c4` to the URL, e.g. `https://…/index.html?v=9c4`.

## iPad/iPhone usage
- Open the site in Safari → **Share** → **Add to Home Screen** (optional).
- Tap **Enable Sound** once (required by iOS).
- Use **Big Digits** for full-screen, and consider **Auto‑Lock: Never** during practice.
- Save/load workouts with the A–F slots; share via **Copy Single Workout Code** or **Copy Multi Pack**.

## Custom defaults (optional)
Edit `index.html` and look for:
- `value="0,4,9,14"` (Multi‑beeps default for flights)
- `const VOICE_LEAD_30 / 10 / 5` (speech alignment in ms)
- Tone family `<select id="toneFamily">` default `<option selected>`

## Local backup
Slots are saved in browser local storage. As a quick backup, copy your **Multi Pack** code and store it somewhere safe; paste it back any time with **Paste Multi Pack**.

## License
You may use and share this page with your teams and clients.
