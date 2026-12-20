# setopy.github.io (root)

Holds `/.well-known/assetlinks.json`, which proves to Android that the
Scholarship Radar Play Store app (a Trusted Web Activity) owns
https://setopy.github.io/scholarship-radar-plan/.

`.nojekyll` is required, otherwise GitHub Pages hides the `.well-known` folder.

After PWABuilder generates the Android package, replace `assetlinks.json` with
the one it gives you. After the first Play Console upload, add the SHA-256 of
Google's **app signing key** (Play Console → Test and release → App integrity)
to the same `sha256_cert_fingerprints` list.
