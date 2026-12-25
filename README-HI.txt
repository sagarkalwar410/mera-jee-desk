# Mera JEE Desk — AI backend upgrade

## What changed
- Existing `index.html` UI and study features are preserved.
- The old Claude Artifact-only `window.claude.use("sample")` dependency is replaced with a same-origin Netlify Function.
- Text doubts, JSON quiz generation, and JPG/PNG/WEBP image questions are routed through the server.
- The Gemini API key is read only from the Netlify Function environment; it is not stored in HTML or JavaScript.
- Existing local study data and offline/PWA files remain in place.

## Required one-time setup
1. Deploy this folder through a Git-connected Netlify site or Netlify CLI so that `netlify/functions/ai.mjs` is deployed as a Function. A static drag-and-drop upload alone may publish the HTML but not build the Function.
2. In Netlify, open **Site configuration / Project configuration → Environment variables**.
3. Add `GEMINI_API_KEY` with a Gemini API key. Never paste the key into `index.html`, chat, or a public GitHub file.
4. Trigger a fresh deploy after adding the variable.
5. Test the Doubt Solver and image question feature.

## Notes
- Model: `gemini-2.5-flash` using Google's `generateContent` API.
- Image uploads accepted: JPEG, PNG, WEBP, up to 6 MB each; max 2 images per request.
- API use may incur charges or have quotas depending on the Google account/project. Check usage and billing limits before use. If account setup requires an adult, ask a parent/guardian to help.
- AI can make mistakes. Verify important formulas, exceptions, and syllabus details with trusted textbooks and official exam notices.
