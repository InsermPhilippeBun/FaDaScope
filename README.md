# GitHub Pages tutorial website starter

This repository contains a complete MkDocs Material tutorial site that is
automatically built and published with GitHub Actions.

## Files you must edit first

1. Open `mkdocs.yml`.
2. Replace:
   - `My Tutorial`
   - `Your Name`
   - `YOUR_USERNAME`
   - `YOUR_REPOSITORY`
3. Choose the correct `site_url`:
   - Personal/user site: `https://USERNAME.github.io/`
   - Project site: `https://USERNAME.github.io/REPOSITORY/`
4. Edit the Markdown pages inside `docs/`.
5. Replace `docs/assets/images/logo.svg` and the example image when ready.

## Publish from the GitHub website

1. Create a new GitHub repository.
2. Upload every file and folder from this starter.
3. Open **Settings > Pages**.
4. Under **Build and deployment > Source**, select **GitHub Actions**.
5. Open the **Actions** tab and wait for the workflow to finish.
6. Return to **Settings > Pages** and use **Visit site**.

## Work locally on Windows with Conda

```powershell
conda create -n tutorial-site python=3.13 -y
conda activate tutorial-site
pip install -r requirements.txt
mkdocs serve
```

Open the local address printed by MkDocs in your browser. Saving a Markdown or
CSS file automatically refreshes the preview.

Build a final local copy with:

```powershell
mkdocs build --strict
```

## Recommended editing workflow

- Use GitHub Desktop to clone the repository.
- Edit Markdown in Visual Studio Code.
- Preview with `mkdocs serve`.
- Commit and push with GitHub Desktop.
- GitHub Actions publishes the update automatically.

## Main folders

```text
docs/
├── index.md
├── getting-started.md
├── tutorial/
│   ├── index.md
│   ├── step-1.md
│   ├── step-2.md
│   └── step-3.md
├── troubleshooting.md
├── about.md
├── assets/
│   └── images/
└── stylesheets/
    └── extra.css
```
