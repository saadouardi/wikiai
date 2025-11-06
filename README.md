# WikiAI Frontend (Standalone)

This is a **vanilla JavaScript + Bootstrap** implementation of the WikiAI frontend you can run locally, independent of any backend. It uses the public **Wikipedia API** for live data and includes mock fallbacks when offline.

## Pages
- `index.html` — Search page
- `article.html` — Article details: summary, keywords, basic Q&A
- `mindmap.html` — Interactive keyword mind map (vis-network)

## Features
- Search top results from Wikipedia
- Show article summary
- Extract top keywords (client-side)
- Lightweight Q&A (keyword-based sentence retrieval)
- Interactive mind map (client-side, vis-network)
- Mobile-friendly Bootstrap UI

## How to run
Just open `index.html` in your browser.
For best results (and to avoid any CORS/file path issues), serve the folder:

```bash
# Python 3
cd wikiAI-frontend
python -m http.server 8000

# Then open http://localhost:8000/index.html
```

## Tech stack
- Bootstrap 5 (CDN)
- vis-network (CDN)
- Vanilla JS modules
- Wikipedia REST + Action API

## Wire-up with Backend later
- Replace Wikipedia API calls in `assets/js/api.js` with your backend endpoints (Flask/Django)
- Pass the keywords and article content from your backend to the pages (avoid client-side extraction)
- Replace the naive Q&A with the actual LLM endpoint

## Folder structure
```
wikiAI-frontend/
  index.html
  article.html
  mindmap.html
  assets/
    css/styles.css
    js/api.js
    js/main.js
    js/article.js
    js/mindmap.js
    img/
```

## Notes
- The Q&A here is a placeholder (no LLM). It finds sentences that match question keywords.
- Mind map connects the topic node to keywords and lightly connects neighbors for a clean graph.
- If Wikipedia API fails (offline), the app falls back to mock data so you can demo UX.
