# Material 3 inspired Midnight theme for SearXNG

Drop-in black-and-blue dark palette for SearXNG's `simple` theme. Only
overrides the CSS custom properties (`--color-*`) the theme already
reads so it survives image upgrades. Also includes a few mobile
touch-ups — bigger tap targets, no iOS auto-zoom on the search box,
safe-area padding for notches, no stray sideways scroll.

**Mobile:**

<p align="center">
  <img src="screenshots/general.jpg" width="280" alt="General search results on mobile">
  &nbsp;&nbsp;
  <img src="screenshots/images.jpg" width="280" alt="Image search results on mobile">
</p>

## New install

Use `docker-compose.yml` as-is (it's a full `core` + `valkey` + `caddy`
stack) and put `midnight-m3.css` next to it:

```sh
docker compose up -d
```

## Existing install

Add these two things to your `core` service:

```yaml
volumes:
  - ./midnight-m3.css:/config/midnight-m3.css:ro
entrypoint: ["/bin/sh", "-c"]
command:
  - |
    cat /config/midnight-m3.css >> /usr/local/searxng/searx/static/themes/simple/sxng-ltr.min.css
    cat /config/midnight-m3.css >> /usr/local/searxng/searx/static/themes/simple/sxng-rtl.min.css
    rm -f /usr/local/searxng/searx/static/themes/simple/sxng-ltr.min.css.gz
    rm -f /usr/local/searxng/searx/static/themes/simple/sxng-ltr.min.css.br
    rm -f /usr/local/searxng/searx/static/themes/simple/sxng-rtl.min.css.gz
    rm -f /usr/local/searxng/searx/static/themes/simple/sxng-rtl.min.css.br
    exec /usr/local/searxng/entrypoint.sh
```

Then recreate the container:

```sh
docker compose up -d --force-recreate core
```

## After starting

Open the site and set the theme to **Dark** (or **Auto**, if your OS
is in dark mode) in SearXNG's preferences.

## Notes

- CSS-only
- The append runs on every container start but nothing accumulates:
  the container filesystem resets from the image each time.
