# Paras Hospital landing page

A static HTML/CSS website deployed to Static.app through GitHub Actions.

## Repository structure

```text
.
├── index.html
├── style.css
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Deployment

- Production branch: `main`
- Static.app project ID: `h80qyk739m`
- Build directory: repository root (`./`)
- Build step: none required; this is a plain HTML/CSS/JavaScript site.
- GitHub Actions deploys on every push to `main`; it can also be started manually from the Actions tab.

### Required GitHub secret

In **Settings → Secrets and variables → Actions**, create:

- Name: `STATIC_APP_API_KEY`
- Value: your Static.app API key

Do not put the API key in source files or commit it to the repository.

## Assets

The page's CSS is stored in `style.css`. The page currently references its article image from an external image URL, so no local `images/` directory is required. If you later add local images, place them in `images/` and reference them with relative paths such as `./images/example.webp`.

## Before publishing

Update the example canonical URL, Open Graph URL/image, and structured-data publisher/site URLs in `index.html` to the actual live website URL and site details. Confirm the external image URL remains publicly accessible.
