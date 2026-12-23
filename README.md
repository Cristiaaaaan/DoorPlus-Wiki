<picture><img src=".github/readme/banner.svg" width="100%" alt="Door+ Wiki: documentation of Door+, big animated doors for Paper. MkDocs Material, GitHub Pages, PDF export."></picture>

Source of the Door+ documentation, published at **https://cristiaaaaan.github.io/DoorPlus-Wiki/** from the
`gh-pages` branch.

<picture><img src=".github/readme/features.svg" width="100%" alt="Sections: getting started, doors, access, integrations, reference, developers, help."></picture>

## Build

```
pip install -r requirements.txt
mkdocs serve                 # local preview
mkdocs build --strict        # check links and anchors
mkdocs gh-deploy --strict    # build and publish to gh-pages
```

PDF export: run `mkdocs serve`, open `http://127.0.0.1:8000/DoorPlus-Wiki/print_page/` in Chrome with the
wiki in light mode (sun/moon button), then Print → Save as PDF, A4, background graphics on.
