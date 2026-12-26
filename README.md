# Vaishnavi Traders

Static TV and fan catalogue. Open index.html in a browser to preview the site. Keep the assets folder beside it. No package installation or build is required.

## Upload to GitHub

1. Extract the ZIP on your computer.
2. Create a repository named vaishnavi-traders at https://github.com/new. You can use a private repository with Cloudflare Pages.
3. Use Upload files and drag index.html, README.md and the assets folder together into the repository. Commit to main.
4. Verify that index.html appears immediately on the repository home page. An extra enclosing folder will prevent deployment from the root.

## Publish the dealership catalogue on Cloudflare Pages

In Workers & Pages, create a Pages project and select Import an existing Git repository. Connect the repository and select main. Choose no framework, use exit 0 for the build command and enter . for the output directory. Leave the root directory at its default. Save and deploy. After publication, check all product categories and the WhatsApp enquiry links. Review pricing, availability, contact details and GSTIN before making the site public.

For direct upload without Git integration, you can also upload the original ZIP in Cloudflare Pages. To switch from direct upload to automatic Git deployments later, create a new Pages project.

## GitHub Pages

GitHub Pages restricts hosting online businesses and sites primarily intended to facilitate commercial transactions. Use Cloudflare Pages for the live dealership catalogue. For an eligible noncommercial version, the GitHub Pages source is Deploy from a branch, using main and /(root).

## File locations

- index.html holds the page layout, store details, search metadata and fallback TV listings.
- assets/css/style.css controls the desktop and mobile layout.
- assets/js/catalog.js holds the interactive catalogue, filtering, prices and enquiry links.
- assets/images/ contains the logo, background and original product images.

If you change the catalogue, update the fallback listings and metadata in index.html as well. Keep image names and capitalisation consistent with the JavaScript and CSS.

[Cloudflare Pages setup](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) · [GitHub Pages usage limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)

