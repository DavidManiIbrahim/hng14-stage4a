# AI Page Summarizer Chrome Extension

A Manifest V3 Chrome extension that extracts readable page content, sends it to either Google Gemini or OpenAI, and displays a structured summary with key insights. The extension keeps API keys secure by storing them in Chrome extension storage and never hardcodes secrets in the code. Users can choose their preferred AI provider.

##  Files

- `manifest.json` — Chrome Manifest V3 configuration
- `popup.html` — Extension popup UI
- `popup.css` — Popup styling and accessible layout
- `popup.js` — Popup behavior, API key storage, and messaging
- `background.js` — Service worker, AI API calls, caching, and error handling
- `content.js` — Page content extraction and optional in-page highlighting

##  Setup

1. Open Chrome and go to `chrome://extensions`.
2. Enable **Developer mode** in the top-right.
3. Click **Load unpacked** and select this repository folder (`STAGE4TASK`).
4. Get API keys:
   - **Gemini**: Visit [Google AI Studio](https://aistudio.google.com/app/apikey) and create a free API key
   - **OpenAI**: Visit [OpenAI Platform](https://platform.openai.com/api-keys) and create an API key
5. In the extension popup:
   - Select your preferred AI provider (Gemini or OpenAI)
   - Paste the corresponding API key
   - Click **Save API key**
6. Navigate to a content page, open the extension, and click **Summarize Page**.

## How it works

### Content extraction
- The content script tries semantic selectors first: `<article>`, `<main>`, and common content class names.
- Falls back to visibility filtering to exclude hidden elements, navigation, headers, and footers.
- Uses `innerText` as a last resort if tree walker extraction fails.
- Extracts up to 15,000 characters to balance API costs and content quality.

### AI integration
- The background service worker reads the stored API keys from `chrome.storage.local`.
- Users select their preferred AI provider via radio buttons in the popup.
- For **Gemini**: Sends requests to Google's Generative Language API (gemini-2.5-flash model).
- For **OpenAI**: Sends requests to OpenAI's Chat Completions API (gpt-3.5-turbo model).
- The API response is parsed into bullets, insights, reading time, and keywords.

### Caching
- Summaries are cached by URL and AI provider in `chrome.storage.local` (e.g., `url__gemini` vs `url__openai`).
- This prevents duplicate API calls on the same page and allows switching providers without losing previous results.

##  Security decisions

- No API keys are hardcoded in source files.
- The popup stores both Gemini and OpenAI API keys separately in Chrome extension storage only.
- Background service worker handles all network requests securely.
- Message payloads are validated by action name and include the selected provider.
- Content script highlights text safely and avoids aggressive DOM rewriting.
- Stored API keys can be removed by clearing the inputs and saving again.
- Each provider's API key is only used when that provider is selected.

##  Trade-offs

- The extension uses a simple heuristic parser instead of a full Readability library to keep the bundle small.
- Summaries are truncated to 15,000 characters to balance API costs and performance.

## ✨ Features

- **Dual AI Provider Support**: Choose between Gemini and OpenAI
- **API Key Management**: Securely store and manage multiple API keys
- **Smart Caching**: Cache results per URL and provider
- **Loading States**: Visual feedback during summarization
- **Error Handling**: Clear error messages for API failures
- **Copy to Clipboard**: Easy copying of summaries
- **Reading Time**: Estimated reading time for summaries
- **Keywords**: Automatic keyword extraction
- **Dark Mode**: Full dark mode support
- Highlighting is intentionally lightweight to reduce DOM impact.
- The summary output is cached to improve performance, but this cache can be cleared manually.

## Notes

- This extension is built for local installation only and should not be published to the Chrome Web Store.
- For best results, use it on article-like pages with text content.
