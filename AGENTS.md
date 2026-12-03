## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Verification

Use Node.js >=22.23.4 for npm commands. Older Node.js versions are unsupported by this Astro version.

Run `npm run build` for the production build. Verify city search, map marker, date selection and the day slider in the browser. Geocoding uses Open-Meteo; map geometry uses world-atlas via jsDelivr. Astronomy Engine calculates positions locally. The reflection score is an explicitly experimental interpretation, never a validated financial prediction.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
