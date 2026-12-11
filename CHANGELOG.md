# Changelog

All notable public releases for **LookPose AI** (Web Studio, Visual AI Tools, and Chrome / Edge / Firefox Extension) are documented here.

---

## [v0.1.0 — Firefox Add-ons Release] — 2026-12-11

### Mozilla Firefox Extension (Live on Firefox Add-ons / AMO)
- Officially launched **[LookPose AI — Visual Fashion Try-On](https://addons.mozilla.org/en-US/firefox/addon/lookpose-ai-fashion-try-on/)** on Mozilla Firefox Add-ons (`Manifest V3`, native Firefox `sidebar_action`, zero-extra-permission page image capture, and Bearer-Only PKCE authentication).

---

## [v0.1.0 — Microsoft Edge Add-ons Release] — 2026-12-09

### Microsoft Edge Extension (Live on Microsoft Edge Add-ons)
- Officially launched **[LookPose AI — Visual Fashion Try-On](https://microsoftedge.microsoft.com/addons/detail/lookpose-ai-%E2%80%94-visual-fash/gpefbeipopjcpbbilbfmabfpganjapld)** on Microsoft Edge Add-ons (`Manifest V3`, native Edge Side Panel, synced with your LookPose AI account via PKCE Bearer authentication).

---

## [v0.1.0] — 2026-12-04

### Chrome Extension (Live on Chrome Web Store)
- Launched **[LookPose AI — Visual Fashion Try-On](https://chromewebstore.google.com/detail/lookpose-ai-%E2%80%94-visual-fash/cmiknnadbojpdnokmikbogcpfleejicn)** on the Chrome Web Store (`Manifest V3`).
- Added persistent **Chrome Side Panel** synced with Web Studio accounts via secure PKCE Bearer authentication.
- Added first-class hover-to-pick garment capture for **Amazon**, **Temu**, and **Pinterest**.
- Added **Region Snip** (crop a single garment out of a collage), **Right-Click Context Menu**, and **`Cmd/Ctrl+V` clipboard paste** for any website.
- Implemented privacy-first local canvas compression before uploading selected garment images to private storage (no `<all_urls>`, no browsing history collection).

### Web Studio (`lookposeai.com`)
- **3-Slot Visual Reference Studio** (Pose + Outfit + Model) with **445+ multi-angle line-art poses** (98 base poses × up to 5 angles), **240+ categorized outfits**, and **100+ studio fashion models**.
- Added **5 Body Shapes** (Pear, Apple, Hourglass, Rectangle, Inverted Triangle) and **3 Body Builds** (Slender, Regular, Curvy).
- Unified multi-model switching across **Google Gemini (Nano Banana)**, **FLUX Kontext Pro**, **ByteDance Seedream**, and **OpenAI GPT Image** (latest generation) at 1 credit per generation.
- Launched 3 shared-credit visual tools:
  - **[Photo Visual DNA Analyzer](https://lookposeai.com/visual-dna-analyzer/)**
  - **[AI Image Generator](https://lookposeai.com/ai-image-generator/)** (up to 16 reference images)
  - **[AI Image Analyzer](https://lookposeai.com/image-analyzer/)**
- Transparent pricing: **3 free daily credits** (resetting midnight UTC), one-time **$3.99 Starter Pack** (15 non-expiring credits), **Creator Plus**, and **Studio Pro**.
