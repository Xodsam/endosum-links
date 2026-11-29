# endosum-links

Remote product links for the EndoSum app's swap recommendations. The app reads this file in the background, at most about once a day:

https://xodsam.github.io/endosum-links/links.json

It lets a product link change without an app release, for example switching a plain link to an affiliate link.

## Format

```json
{
  "version": 1,
  "updated": "YYYY-MM-DD",
  "links": {
    "<recommendation id>": "https://..."
  }
}
```

- **Ids** come from the `id` field of each recommendation in `andrologyPhoneApp/Resources/SwapCatalog.json` in the app repo. Each id is the image file name without `.png`, e.g. `swap_recliner_monte_grano`.
- **Links must start with `https://`.** The app ignores any other entry, and it ignores the whole file if `version` isn't `1` or the JSON is broken. It then falls back to its last good copy, or the link built into the app.
- An id that isn't listed here simply uses the link built into the app.

## How to edit a link

1. Open `links.json` on GitHub and click the pencil (Edit) icon.
2. Change the URL next to the id, or add a new `"id": "https://..."` line. Mind the commas: every line except the last one in `links` ends with a comma.
3. Update `"updated"` to today's date.
4. Commit to `main`. GitHub Pages republishes within a minute or two. Phones pick it up the next time the app refreshes, within about a day.

Tip: paste the file into a JSON validator before committing if you're unsure. A broken file is ignored safely, but then no updates apply until it's fixed.
