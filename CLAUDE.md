# Notes (internal, billing)

## Expiry lock
- `PAID_UNTIL` lives at the top of `<head>` in `index.html` (inline gate script). It is end-of-day Asia/Baku (`+04:00`).
- After that moment visitors only see "Sayt müvəqqəti olaraq əlçatan deyil." (az/tr/ru/en), with `noindex`, and no site assets load.
- To extend: `/expiry-lock <new date>` (or edit that one date), commit, push.
- Days-left chip: neutral translucent pill in the hero's top-right corner, number only; reads `window.PAID_UNTIL`. Strings are `paidDaysLeft` / `paidLastDay` in the `translations` object. Last 3 days the number turns red. It is a billing marker, not part of the campaign.
