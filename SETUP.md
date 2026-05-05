# GitHub Wiki Setup Instructions

## Files in this folder

| File | GitHub Wiki Page Name |
|---|---|
| `Home.md` | Home (landing page) |
| `Meeting-Notes.md` | Meeting-Notes |
| `Personas.md` | Personas |
| `Job-Stories.md` | Job-Stories |
| `Design-and-Planning.md` | Design-and-Planning |
| `Database-Diagrams.md` | Database-Diagrams |
| `Class-Diagrams.md` | Class-Diagrams |

---

## How to add these to your GitHub Wiki

### Option A — Copy & Paste (quickest)

1. Go to your GitHub repo → **Wiki** tab → **New Page**
2. Name the page exactly as shown in the table above (hyphens, no spaces)
3. Paste the contents of the matching `.md` file
4. Save

Repeat for each file. Create `Home` last so its links work.

### Option B — Clone the Wiki & Push (recommended for teams)

GitHub wikis are themselves Git repositories.

```bash
# Clone your wiki repo (separate from your main repo)
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.wiki.git
cd YOUR_REPO.wiki

# Copy all the template files in
cp /path/to/wiki-templates/*.md .

# Commit and push
git add .
git commit -m "Add wiki templates"
git push
```

> Your wiki must have at least one page created via the GitHub UI before you can clone it.

---

## Tips

- **Mermaid diagrams** render natively in GitHub Wiki — no plugins needed.
- **Images** — drag and drop directly into the GitHub Wiki editor to upload and embed them.
- **Links between pages** use the format `[Page Title](Page-Name)` matching the wiki page name.
- Keep notes rough — these are working documents, not formal reports.
