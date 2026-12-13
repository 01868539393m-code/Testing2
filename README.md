# MoniR BG Studio — #MoniR-02
**Remove • Change • Create**

This is the free, personal-use, browser-only edition. GitHub Pages serves the static website; AI background removal runs locally in the visitor's browser using `@imgly/background-removal` and ONNX Runtime Web. No Python server, Render service, paid API key, or image upload is required.

## Publish on GitHub Pages
1. Upload `index.html` to the root of your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then Save.
5. Open the published HTTPS URL.

## First use
- The first background-removal request downloads the AI JavaScript/WASM/model assets from the IMG.LY CDN (roughly tens of MB, depending on the model build). Internet access is needed for this first download.
- The browser caches the model assets for later use. Actual speed and maximum image size depend on the phone/computer and available RAM.
- For lower-end Android devices, the app reduces very large input images to a maximum side of 1800 pixels before inference. Process batch images sequentially and avoid many large photos at once.
- The AI engine is not a fake/demo effect: it runs a segmentation model locally in the browser.

## Privacy
Selected photos are processed in the browser and are not sent to this website's server. The browser does fetch the AI library and model files from IMG.LY's CDN. Normal network metadata may therefore be visible to that CDN, but the photo itself is not sent as part of the model download.

## Third-party license notice
`@imgly/background-removal` is licensed under **AGPL-3.0**. See https://github.com/imgly/background-removal-js and https://www.gnu.org/licenses/agpl-3.0.html. If you publish or modify this website, review the AGPL requirements and provide the corresponding source code and license notices as required. This package is intended here for your personal, non-commercial use; personal use does not automatically waive license obligations.

## Limitations
- This requires a modern browser with WebAssembly support and enough memory. Older/low-memory phones may fail or be slow.
- AI model assets are hosted by the upstream CDN, so the first use requires internet access.
- GitHub Pages is free for public repositories subject to GitHub's current usage policies.
