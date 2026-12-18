# Prosound AV Solutions

Source files for the `prosoundavsolutions.com` website, hosted on cPanel at
`/home/prosound/prosoundavsolutions.com` under Prosound AV and Digital Solutions LLC, Dubai.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Public maintenance page (single file, no build step) |
| `logo.webp` | Prosound AV and Digital Solutions logo (transparent background, for dark surfaces) |
| `.htaccess` | Redirects all HTTP requests to HTTPS |

## Deploy

Upload `index.html` and `.htaccess` to the document root
`/home/prosound/prosoundavsolutions.com` in cPanel File Manager.

## Local preview

Open `index.html` in a browser, or run a quick local server:

```sh
python3 -m http.server 8080
```
