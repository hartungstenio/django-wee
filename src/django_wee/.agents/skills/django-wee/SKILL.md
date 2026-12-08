---
name: django-wee
description: Official django-wee usage guidance. Use when integrating or troubleshooting django-wee in a Django project, including short URL creation, redirects, expiration, site configuration, caching, and cleanup.
---

# django-wee

Official django-wee skill for using the library's current APIs and conventions in
Django projects.

Use this skill when changing a Django application where `django-wee` is already
installed. It describes consumer-side integration and usage; do not modify the
django-wee library itself unless the user asks to change the library.

## Quick Reference

- Configure `django_wee` and `django.contrib.sites`, include `django_wee.urls`,
  and apply migrations; see [Configure django-wee](#configure-django-wee).
- Create URLs with `create_short_url` or `acreate_short_url`, then build paths
  with `reverse`; see [Create short URLs](#create-short-urls).
- Choose `expiration` or `ttl` for per-URL expiry; they cannot be combined.
- Use `django_wee.urls_async` for async redirects in ASGI projects.
- Clean up expired URLs with `delete_expired_short_urls`; use `--dry-run` to
  preview deletions.

## Configure django-wee

1. Add `"django_wee"` and `"django.contrib.sites"` to `INSTALLED_APPS`. Set
   `SITE_ID` to the project's current `django.contrib.sites.models.Site` record.
2. Include the package URL configuration in the project's root URLconf:

   ```python
   from django.urls import include, path

   urlpatterns = [
       path("s/", include("django_wee.urls")),
   ]
   ```

   For an ASGI project that should use the async redirect view, include
   `"django_wee.urls_async"` instead.
3. Apply migrations with `python manage.py migrate`.

## Create short URLs

Use the public shortcuts, not direct model creation. They validate and persist
the destination, populate the configured cache, and return a `ShortUrl`:

```python
from django.urls import reverse
from django_wee.shortcuts import create_short_url

short_url = create_short_url("https://example.com/article")
path = reverse("django_wee:redirect", args=[short_url.code])
```

In async code, await `acreate_short_url` instead. To set expiry, pass either a
timezone-aware `expiration` datetime or a `ttl` in seconds or as a
`datetime.timedelta`; they are mutually exclusive. If neither is passed,
`WEE_DEFAULT_TTL` applies, or the URL does not expire when that setting is
absent. Schemeless hostnames are normalized to `https://`; relative paths are
resolved against the current site.

## Resolve and maintain URLs

The included redirect route looks up URLs for the current Django site, returns
404 for missing or expired codes, and responds with 301 by default. Set
`WEE_PERMANENT_REDIRECT = False` for temporary (302) redirects.

For application code that needs a destination directly, use
`resolve_short_url(code, site)` or its async variant `aresolve_short_url`.
To query records, `ShortUrl.objects.alive()` includes unexpired and
non-expiring records; `.expired()` includes only records whose expiry has
passed.

Clean up expired records with:

```console
python manage.py delete_expired_short_urls
```

Use `--older-than "7 days"` to restrict cleanup and `--dry-run` to preview it.

## Configuration and troubleshooting

No `WEE_*` setting is required. Important optional settings:

- `WEE_DEFAULT_TTL`: default lifetime for newly created URLs.
- `WEE_PERMANENT_REDIRECT`: choose permanent (default) or temporary redirects.
- `WEE_CACHE_ALIAS`, `WEE_CACHE_TIMEOUT`, `WEE_CACHE_PREFIX`: configure the
  Django cache used for short-URL lookups.
- `WEE_MIN_LEN`, `WEE_ALPHABET`: configure generated Sqids codes.

If route resolution returns 404, check the included URL prefix, code, expiry,
and current site. If current-site lookup fails or records are associated with
the wrong domain, check `django.contrib.sites`, `SITE_ID`, and the matching
`Site` record. For the complete setting reference and current API behavior,
consult the installed package's README and source.
