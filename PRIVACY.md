# Torn Suite – Privacy Policy

Last updated: 2026‑03‑17

Torn Suite is a browser extension for the online game Torn. This policy explains what data the extension accesses, how it is used, and how it is protected.

## 1. Data We Access

Torn Suite only accesses data required to provide its in‑game tools:

- **Torn API key (provided by you)**
  - Stored locally in your browser using `chrome.storage`.
  - Used only to make requests directly to `https://api.torn.com/` on your behalf.

- **Torn game data**
  - Examples: user logs, items, travel information, bounties, crimes, and other in‑game events returned by the official Torn API.
  - Page content from `https://www.torn.com/` needed to render overlays and determine which tools to show.

Torn Suite does **not** access:
- Real‑world financial information (credit cards, bank accounts, etc.)
- Personal communications (emails, messages, chats)
- Your general browsing history outside of Torn
- GPS or device location

## 2. How We Use Your Data

Data is used only to provide Torn‑related functionality, including:

- Calculating and displaying item profit and loss
- Showing travel stock opportunities and travel capacity
- Grouping and summarizing in‑game income (bounties, crimes, other)
- Caching results locally to reduce API calls and speed up the UI

We do **not**:
- Sell or transfer your data to third parties
- Use your data for advertising, profiling, or marketing
- Use or transfer your data to determine creditworthiness or for lending

## 3. Data Storage and Sharing

- All extension state (including your API key, cached logs, and settings) is stored using the browser’s extension storage (`chrome.storage`) on your own device.
- The API key and game data are sent **only** to `https://api.torn.com/` as needed to fulfill the extension’s features.
- We do not operate our own backend that receives or stores your Torn data.

## 4. Permissions

Torn Suite requests only the permissions needed for its single purpose:

- `storage` – to store your settings, API key, and cached game data locally.
- `activeTab` / page access – to inject UI into Torn pages you already have open.
- `host permissions` – limited to `torn.com` and `api.torn.com` to read game pages and call the official API.
- `notifications` (if present) – used only for optional, user‑relevant notices (e.g., data ready), never for ads.

## 5. Remote Code

Torn Suite does **not** execute remote JavaScript or WebAssembly. All executable code runs from within the extension package. We do not use `eval` or similar dynamic code evaluation.

## 6. Your Choices

- You can remove or change your Torn API key at any time from the extension’s settings.
- You can clear the extension’s stored data via your browser’s extension management UI or the extension’s own reset options.
- You can uninstall the extension at any time, which removes its stored data from your browser.

## 7. Contact

If you have questions about this policy or how Torn Suite handles data, please contact the developer via Torn mail at the profile listed in the extension (“Made by Antonio_Balloni”) or through the Chrome Web Store listing contact details.
