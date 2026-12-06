# N1C Consensus Guidelines website

An overview of the N1C guidelines and frameworks, with one page per guideline. It's built with Jekyll, which GitHub Pages runs for you automatically: you edit simple text files, and GitHub builds the site.

## Folder structure

```
_config.yml              Site title, description and the N1C / Gene Registry links
index.html               Landing page (the tiles)
_guidelines/             One file per guideline: this is where the content lives
  meta.md
  eligible-genes-diseases.md
  aso.md
  aso-extended.md
  gene-editing.md
  gene-replacement.md
  mrna-replacement.md
  rna-editing.md
guideline-template.md    Copy this to add a new guideline
_layouts/                Page templates (default.html = header/footer, guideline.html = guideline page)
_includes/               Small reusable pieces (tile, status label, link button)
assets/css/style.css     All styling
assets/img/              Logos
assets/icons/            Put guideline icons here
```

## Publish with GitHub Pages
1. Create a repository and upload all the files, keeping the folder structure.
2. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", then choose `main` and `/ (root)`.
3. After a minute or two the site is live at `https://<your-org>.github.io/<repo>/`.
   - If you use that address, open `_config.yml` and set `baseurl: "/<repo>"`.
   - If you use your own domain (for example `guidelines.n1collaborative.org`), add it under **Settings → Pages → Custom domain** and leave `baseurl` empty.

## Common tasks

**Edit a guideline:** open its file in `_guidelines/` and change the fields at the top. GitHub's web editor works fine for this.

**Add a guideline:** copy `guideline-template.md` into `_guidelines/` and give it a new name. The file name becomes the page address (`antibody.md` → `/antibody/`). Fill in the fields and the tile appears on the landing page automatically.

**Mark a version as released:** change its `status` from `development` to `available`, then add its `links`.

**Add a link that isn't live yet:** give it a `label` and a `detail` but no `url`. It shows as a greyed-out "coming soon" button.

**Add an icon:** put the image in `assets/icons/` and set `icon: /assets/icons/<file>` in the guideline's file.

**Add a longer description:** write it in Markdown below the closing `---` of the guideline's file.

## Fields in a guideline file

| Field | Values |
|---|---|
| `title` | Name shown on the tile and page |
| `tier` | `overarching`, `gene-disease` or `modality` (which level of the landing page) |
| `order` | Position within its level (lower comes first) |
| `status` | `available` or `development` |
| `icon` | Path to an icon, or `""` for an empty slot |
| `scope` | One-line description |
| `versions` | List of versions, each with `version`, `date`, `status` and `links` |
| `tools` | Tool links (the section is hidden when empty) |
| `materials` | Assessment forms and supplementary files (hidden when empty) |

Each link has a `label`, an optional `detail` (small grey text) and a `url`.

## Previewing on your own computer (optional)
Install Ruby and Jekyll (`gem install jekyll`), then run `jekyll serve` in this folder and open http://localhost:4000.

## Logo
The logo files were taken from a screenshot of n1collaborative.org. Replace `assets/img/logo.png` and `assets/img/logo-white.png` with your original files, keeping the same names, for the sharpest result.
