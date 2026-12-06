import json
import os
import re
import html
import shutil
from pathlib import Path
from urllib.parse import urlparse
from datetime import datetime, timezone

ROOT = Path(__file__).resolve().parent.parent
OUTPUT = ROOT / "site"
POSTS_DIR = OUTPUT / "posts"

REPOSITORY = os.getenv(
    "GITHUB_REPOSITORY",
    "editorimran260-lgtm/imran-editz"
)

owner, repo = REPOSITORY.split("/", 1)
SITE_URL = f"https://{owner}.github.io/{repo}"


def safe_text(value):
    return html.escape(str(value or "").strip())


def safe_url(value):
    value = str(value or "").strip()

    if not value:
        return ""

    parsed = urlparse(value)

    if parsed.scheme not in ("http", "https"):
        return ""

    return html.escape(value, quote=True)


def make_slug(app):
    slug = str(app.get("slug") or "").strip().lower()

    if not slug:
        slug = str(app.get("app_name") or "post").lower()

    slug = re.sub(r"[^a-z0-9-]+", "-", slug)
    slug = re.sub(r"-+", "-", slug).strip("-")

    return slug or "post"


def page_template(app, slug):
    name = safe_text(app.get("app_name"))
    short = safe_text(app.get("short_description"))
    description = safe_text(app.get("full_description"))
    cover = safe_url(app.get("cover_photo_url"))

    version = safe_text(app.get("app_version"))
    size = safe_text(app.get("app_size"))
    developer = safe_text(app.get("developer"))
    requirements = safe_text(app.get("requirements"))
    update_date = safe_text(app.get("update_date"))

    seo_title = safe_text(
        app.get("seo_title") or app.get("app_name")
    )

    meta_description = safe_text(
        app.get("meta_description") or short
    )

    keywords = app.get("keywords", [])
    if not isinstance(keywords, list):
        keywords = []

    keywords = safe_text(", ".join(map(str, keywords)))

    features = app.get("features", [])
    if not isinstance(features, list):
        features = []

    screenshots = app.get("additional_screenshots_url", [])
    if not isinstance(screenshots, list):
        screenshots = []

    play_link = safe_url(app.get("google_play_store_link"))
    download_link = safe_url(app.get("download_link"))

    feature_html = "".join(
        f"<li>{safe_text(item)}</li>"
        for item in features
        if str(item).strip()
    )

    screenshot_html = "".join(
        f'<img src="{safe_url(url)}" alt="{name} screenshot" loading="lazy">'
        for url in screenshots
        if safe_url(url)
    )

    if cover:
        cover_html = (
            f'<img class="cover" src="{cover}" '
            f'alt="{name}" fetchpriority="high">'
        )
    else:
        cover_html = (
            '<div class="cover-placeholder">Imran Editz</div>'
        )

    buttons = ""

    if download_link:
        buttons += (
            f'<a class="button primary" href="{download_link}" '
            'target="_blank" rel="noopener noreferrer">Download App</a>'
        )

    if play_link:
        buttons += (
            f'<a class="button secondary" href="{play_link}" '
            'target="_blank" rel="noopener noreferrer">Google Play</a>'
        )

    canonical = f"{SITE_URL}/posts/{slug}.html"

    return f"""<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#EAF2F0">
<title>{seo_title} | Imran Editz</title>
<meta name="description" content="{meta_description}">
<meta name="keywords" content="{keywords}">
<link rel="canonical" href="{canonical}">
<meta property="og:type" content="article">
<meta property="og:title" content="{seo_title}">
<meta property="og:description" content="{meta_description}">
<meta property="og:url" content="{canonical}">
<meta property="og:site_name" content="Imran Editz">
{f'<meta property="og:image" content="{cover}">' if cover else ''}

<style>
:root {{
  --bg:#EAF2F0;
  --surface:#FFFFFF;
  --green:#238A60;
  --green-dark:#176B49;
  --text:#263F39;
  --muted:#71847D;
  --border:rgba(35,138,96,.13);
  --shadow:0 15px 40px rgba(37,91,69,.09);
}}
* {{box-sizing:border-box}}
body {{
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:Arial,sans-serif;
  line-height:1.7;
}}
header {{
  padding:17px 5%;
  background:rgba(255,255,255,.8);
  border-bottom:1px solid var(--border);
}}
.brand {{
  color:var(--green-dark);
  font-weight:800;
  font-size:21px;
  text-decoration:none;
}}
.container {{
  width:min(850px,92%);
  margin:35px auto;
}}
.article {{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:25px;
  padding:25px;
  box-shadow:var(--shadow);
}}
h1 {{
  font-size:clamp(27px,6vw,40px);
  line-height:1.25;
  margin:18px 0 8px;
}}
h2 {{color:var(--green-dark);margin-top:30px}}
.cover {{
  width:100%;
  max-height:430px;
  object-fit:contain;
  border-radius:18px;
  background:var(--bg);
}}
.cover-placeholder {{
  min-height:180px;
  display:grid;
  place-items:center;
  background:var(--bg);
  border-radius:18px;
  color:var(--green-dark);
  font-weight:bold;
}}
.short {{color:var(--muted);font-size:17px}}
.meta {{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(130px,1fr));
  gap:10px;
  margin:22px 0;
}}
.meta div {{
  background:var(--bg);
  border-radius:13px;
  padding:12px;
  overflow-wrap:anywhere;
}}
.meta small {{display:block;color:var(--muted)}}
ul {{padding-left:22px}}
li {{margin:8px 0}}
.screenshots {{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(130px,1fr));
  gap:12px;
}}
.screenshots img {{
  width:100%;
  border-radius:14px;
  background:var(--bg);
}}
.actions {{
  display:flex;
  flex-wrap:wrap;
  gap:12px;
  margin-top:25px;
}}
.button {{
  display:inline-block;
  padding:12px 21px;
  border-radius:13px;
  text-decoration:none;
  font-weight:700;
}}
.primary {{background:var(--green);color:white}}
.secondary {{
  background:var(--bg);
  color:var(--green-dark);
  border:1px solid var(--border);
}}
.back {{
  display:inline-block;
  margin-bottom:15px;
  color:var(--green-dark);
  text-decoration:none;
  font-weight:bold;
}}
footer {{
  text-align:center;
  padding:25px;
  color:var(--muted);
}}
@media(max-width:520px) {{
  .article {{padding:16px}}
}}
</style>
</head>
<body>
<header>
  <a class="brand" href="{SITE_URL}/">Imran Editz</a>
</header>
<main class="container">
  <a class="back" href="{SITE_URL}/">← Back to Home</a>
  <article class="article">
    {cover_html}
    <h1>{name}</h1>
    <p class="short">{short}</p>
    <div class="meta">
      <div><small>Version</small>{version or "Not specified"}</div>
      <div><small>App Size</small>{size or "Not specified"}</div>
      <div><small>Developer</small>{developer or "Not specified"}</div>
      <div><small>Updated</small>{update_date or "Not specified"}</div>
    </div>
    <h2>About this App</h2>
    <p>{description or short}</p>
    {f'<h2>Features</h2><ul>{feature_html}</ul>' if feature_html else ''}
    <h2>Requirements</h2>
    <p>{requirements or "Please check the official app listing."}</p>
    {f'<h2>Screenshots</h2><div class="screenshots">{screenshot_html}</div>' if screenshot_html else ''}
    <div class="actions">{buttons}</div>
  </article>
</main>
<footer>
  © {datetime.now(timezone.utc).year} Imran Editz
</footer>
</body>
</html>
"""


def main():
    database = ROOT / "database.json"

    if not database.exists():
        raise FileNotFoundError("database.json not found")

    with database.open("r", encoding="utf-8") as file:
        apps = json.load(file)

    if not isinstance(apps, list):
        raise ValueError("database.json must contain a JSON array")

    if OUTPUT.exists():
        shutil.rmtree(OUTPUT)

    OUTPUT.mkdir(parents=True)
    POSTS_DIR.mkdir(parents=True)

    shutil.copy2(ROOT / "index.html", OUTPUT / "index.html")

    for folder_name in ("assets", "images", "css", "js"):
        source = ROOT / folder_name
        if source.is_dir():
            shutil.copytree(source, OUTPUT / folder_name)

    for file_name in ("robots.txt", "favicon.ico", "favicon.png"):
        source = ROOT / file_name
        if source.is_file():
            shutil.copy2(source, OUTPUT / file_name)

    (OUTPUT / ".nojekyll").touch()

    sitemap_urls = [f"{SITE_URL}/"]
    used_slugs = set()

    for app in apps:
        if not isinstance(app, dict):
            continue

        if str(app.get("status", "")).lower() != "published":
            continue

        slug = make_slug(app)

        if slug in used_slugs:
            raise ValueError(f"Duplicate post slug: {slug}")

        used_slugs.add(slug)

        page = POSTS_DIR / f"{slug}.html"
        page.write_text(
            page_template(app, slug),
            encoding="utf-8"
        )

        sitemap_urls.append(f"{SITE_URL}/posts/{slug}.html")
        print(f"Generated: posts/{slug}.html")

    sitemap = [
        '<?xml version="1.0" encoding="UTF-8"?>',
        '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">'
    ]

    for url in sitemap_urls:
        sitemap.append(
            f"<url><loc>{html.escape(url)}</loc></url>"
        )

    sitemap.append("</urlset>")

    (OUTPUT / "sitemap.xml").write_text(
        "\n".join(sitemap),
        encoding="utf-8"
    )

    print(f"Build complete: {len(used_slugs)} published posts")


if __name__ == "__main__":
    main()
