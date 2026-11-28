# App privacy policies

One folder per app. Each policy has its own address and opens only that app's page.

| App | Policy address (after GitHub Pages is on) |
|---|---|
| VlogMile | `https://anupam92402.github.io/app-privacy-policies/vlogmile/privacy-policy/` |

## Layout

```
index.html                        homepage: the only page that lists apps
404.html                          plain "not found" page, lists nothing
.nojekyll                         serve the files exactly as they are
<app>/privacy-policy/index.html   one app's policy, no links to anything else
```

## Adding an app

1. Create `<app>/privacy-policy/index.html` (copy an existing policy and edit it).
2. Do not add navigation or links to other apps on a policy page.
3. If the homepage should list the app, add one line to `index.html`.

## Note

GitHub Pages is public. The pages are separated by address, but anyone who knows or guesses an
address can open it, and the repository's files are public too. Nothing here is private or
password-protected.
