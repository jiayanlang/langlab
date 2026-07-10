# Free Website Plan for the Jiayan Lang Research Group

## Recommended Route

Use a static website hosted on GitHub Pages. This follows the general direction of GitHub's `personal-website` topic: keep the site as source-controlled files, publish it for free, and update it through Git commits.

## Why This Route

- Free hosting with GitHub Pages.
- No backend or database needed.
- Easy to maintain for a research group.
- Works with a custom domain later.
- The current site can be published as-is because it is plain HTML and CSS.

## Publishing Steps

1. Create a GitHub repository, for example `lang-lab.github.io` or `labweb`.
2. Upload `index.html`, `styles.css`, `assets/`, `data/`, and `docs/`.
3. In GitHub, open `Settings -> Pages`.
4. Choose `Deploy from a branch`.
5. Select the `main` branch and the repository root.
6. Save. GitHub will provide a public URL after the first deployment.

## Optional Upgrade Later

If the group wants a larger site with many publications or members, migrate to a static site generator:

- Jekyll: native GitHub Pages support, simple academic pages.
- Hugo: very fast, good for larger content.
- Astro: modern components, still outputs static pages.
- Quarto: useful if publications, talks, and academic documents become central.

## Style Direction

The current draft follows the spirit of The Yang Lab website:

- Centered lab name and institution-style subtitle.
- Simple horizontal navigation.
- Large research image header.
- Short welcome text.
- Research, team, publications, news, and contact sections.
- Restrained academic typography and quiet colors.

## Content Checklist Before Launch

- Confirm official English lab name.
- Add verified institution, department, address, and email.
- Replace draft research wording with text from the X-MOL profile or the PI.
- Add current team members and photos if available.
- Add selected publications with DOI links.
- Add real news items and recruitment information.
- Check mobile layout after final content is inserted.
