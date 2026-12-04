# Privacy & Browser Extension Permissions

Privacy is a foundational design principle of **LookPose AI**. Below is a concise summary of how the Web Studio and Chrome Extension handle your data and permissions.

For the complete legal privacy policy, visit **[lookposeai.com/privacy](https://lookposeai.com/privacy/)**.

---

## Chrome Extension Permission Minimization

We intentionally avoid broad blanket permissions (`<all_urls>`):

- **Explicit built-in hosts only**: First-class hover overlays run only on explicitly declared shopping domains (Amazon, Temu, Pinterest).
- **On-demand permissions for other sites**: On any other website, the extension only activates when you explicitly click the toolbar icon, use the right-click context menu, use Region Snip, or paste (`Cmd/Ctrl+V`) an image.
- **No browsing history tracking**: We never track your visited URLs, search history, shopping cart contents, checkout pages, or form inputs/passwords.
- **Local image compression & zero SSRF**: When you pick or snip a garment image in your browser, the image is captured and compressed locally in your browser before being uploaded directly to your private LookPose storage.
- **Secure cross-device sign-in (PKCE)**: Signing into the Chrome Extension uses OAuth-style PKCE authorization on `lookposeai.com` and stores a scoped Bearer token locally in extension storage — never asking for your password.

## Data Ownership & Contact

- Generated outputs and uploaded references belong to your account and are stored privately.
- For privacy or account deletion requests, email **`hello@lookposeai.com`** or review [lookposeai.com/privacy](https://lookposeai.com/privacy/).
