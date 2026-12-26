# portfolio-rebuild

Using Mistral, Astro to rebuild my portfolio.

## Development

```sh
npm install
npm run dev      # start local dev server
npm run build    # build static site to dist/
npm run preview  # preview the production build locally
```

## Deployment

Both providers build with `npm run build` and publish the `dist/` folder.

### Cloudflare Pages

1. Connect this repo to Cloudflare Pages from the dashboard.
2. Choose **Workers & Pages → Create → Pages → Connect to Git**.
3. Use the **Astro** framework preset, build command `npm run build`, and output
   directory `dist`.

### Netlify

1. Connect this repo to Netlify from the dashboard.
2. Choose **Add new site → Import an existing project**.
3. Use build command `npm run build` and publish directory `dist`.

## Custom domain

The sample domain is set in `astro.config.mjs` (`site` option). Replace it with
your custom domain when ready — both providers issue free SSL certificates for
custom domains.
