# URL mappings (redirects)

The live redirect rules in Squarespace: **Settings › Developer Tools › URL Mappings**. Change this file first, commit, then paste the whole list into Squarespace and save.

Rules only apply when no real page exists at the old address. Keep the specific `/full-calendar/...` rules above the `[name]` one.

```
/join -> /newsletter 301
/learn -> /classes 301
/events -> /calendar 301
/full-calendar -> /calendar 301
/volunteers -> /volunteer 301
/bike-clubs -> /clubs 301
/smart-cycling -> /full-calendar?category=Smart%20Cycling 301
/gala -> /calendar/golden-gear-gala 302
/full-calendar/golden-gear-awards -> /calendar/golden-gear-gala 302
/ebike-classifications-and-laws -> /e-bikes 301
/resources/be-safe-follow-the-rules -> /safety-tips 301
/full-calendar/ciclosdias-1 -> /ciclosdias-signup-form 301
/poolparty -> /calendar/memorial-day-pool-party 301
/ciclosdias -> /calendar/ciclosdias-san-ysidro 301
/full-calendar/[name] -> /calendar/[name] 301
/event/[name] -> /calendar 301
/volunteering -> /volunteer 301
/board -> /staff-board 301
/team -> /staff-board 301
/staff -> /staff-board 301
/bike-donations -> /rebike-donate-a-bike 301
/advocacy-letters -> /start-here 301
/ebikes -> /e-bikes 301
```

## December 30, 2026: old-site redirects

The last nine rules were added after Google Analytics showed 1,423 views of the 404 page from December 2 to 29, 2026. Most looked automated: 1,390 had no referring site, and the addresses were mainly from the old website. The redirects are for the few real visitors following old links.

- **Tested live, logged out:** all nine new rules work in one hop, and the earlier rules still go to the same places.
- **Still a 404 on purpose:** `/civicrm/...`. Redirecting it would send automated traffic to real pages and inflate their numbers.
- **Still a 404:** `/full-calendar/...` addresses whose event no longer exists under `/calendar/...`, such as `comicon-ride`.
- **No replacement page yet:** `/bike-shops-in-san-diego-county/`, which had visits from sandiego.gov.
- **To undo:** paste back the list in [baseline/url-mappings-2026-12-30.txt](baseline/url-mappings-2026-12-30.txt).
