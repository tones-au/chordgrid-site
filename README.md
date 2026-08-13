# chordgrid-site

The public site for ChordGrid, served by GitHub Pages at
**https://chordgrid.tones-au.com**.

It exists for one required reason — Google Play will not accept an app without a
privacy policy reachable at a public URL, on a page not behind a login — and the
landing page is there so the root of the domain is not a 404.

```
CNAME                 chordgrid.tones-au.com
.nojekyll             served as-is; no Jekyll build
index.html            landing page
privacy-policy.html   served at /privacy-policy, without the extension
```

## The URL in Play Console

**Policy → App content → Privacy policy**, set to:

```
https://chordgrid.tones-au.com/privacy-policy
```

GitHub Pages resolves the extensionless path to `privacy-policy.html` on its
own, which is how the same arrangement works on `gigfee.tones-au.com`.

## No third-party requests

Neither page loads a font, a script, a cookie or a tracker. That is deliberate
rather than minimalist: ChordGrid's entire privacy claim is that it ships without
the Android internet permission, and a page making that claim while fetching a
webfont from someone else's server undercuts it for no benefit. The type is a
system stack and the mark is inline SVG.

## When in-app purchases ship

`privacy-policy.html` is accurate for ChordGrid 0.1.0, which has no billing and
no network permission. Google Play Billing requires `INTERNET`, so **three
sentences on this page stop being true the moment billing ships** — the lede, the
paragraph beneath it, and the last bullet under "What the app does not do".

The replacement wording, and the other Play declarations that change with it, are
written up in the app repository at `store/play-console-setup.md`, section 3a.
Update this page in the same release, not after it.
