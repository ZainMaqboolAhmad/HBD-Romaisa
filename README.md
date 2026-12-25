# Romaisa — A Little More Than Words

A single-file birthday experience. All images and audio are embedded in `index.html`; no build tools or asset folders are required.

## Run locally

Open `index.html` in a modern browser. For the most reliable test, use a local server (for example, VS Code Live Server).

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html`, `.nojekyll`, and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for the Pages deployment to finish, then open the published URL.

## If the page looks blank

- Confirm `index.html` is in the repository root (not inside another folder).
- Open the repository's **Actions** tab and check that the Pages deployment completed successfully.
- Hard-refresh the published page or open it in a private tab.
- Use an up-to-date browser; the page uses modern CSS features and embedded media.
- Sound starts only after the first tap/click because browsers block autoplay audio.
