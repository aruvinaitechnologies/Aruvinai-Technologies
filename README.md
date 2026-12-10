# Aruvinai Technologies (FastAPI)

Responsive static-style landing website served by a FastAPI backend.

## Run locally
1. Install Python 3.10+.
2. Open a terminal in this project folder.
3. Install packages:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the backend:
   ```bash
   python app.py
   ```
   Or:
   ```bash
   uvicorn app:app --reload
   ```
5. Open the website: http://127.0.0.1:8000
6. API health check: http://127.0.0.1:8000/api/health
7. FastAPI docs: http://127.0.0.1:8000/docs

## Structure
- `app.py`: FastAPI backend and website route
- `templates/index.html`: website HTML
- `static/style.css`: styling
- `static/script.js`: client-side menu behavior
- `robots.txt` and `sitemap.xml`: crawl directives and sitemap served from the application root

## Before publishing
The project currently uses the Railway deployment URL as its canonical URL. Before publishing on a new custom domain, update the canonical link, structured data URL, `robots.txt`, both sitemap copies, and Google Search Console. Update the contact email and LinkedIn URL when Aruvinai Technologies accounts are available.
