# AJR remote config

The AJR app (build 33 and later) downloads `config.json` from
https://link2waleed.github.io/ajr-config/config.json at launch and when it is reopened.
Edit `config.json` on GitHub and commit: apps pick it up within minutes (GitHub Pages
cache) and, for the Islamic date correction, within an hour when the app is reopened.

The file must stay valid JSON. Check it at https://jsonlint.com before committing.

## Update prompts

- `hardUpdate.enabled: true` + `minVersion: "1.0.4"` → users on an older version must update.
- `softUpdate.enabled: true` + `minVersion` → users on an older version see a dismissible prompt.
- `enabled: false` → off.

## Islamic date correction (Saudi moon sighting)

AJR follows Saudi Arabia's Umm al-Qura calendar, calculated in advance. When Saudi Arabia
announces a month start a day apart from it (e.g. the moon is not seen and the month is
completed to 30 days), set:

```json
"hijriCorrection": { "days": -1, "from": "2027-02-08" }
```

| Field | Meaning |
|---|---|
| `days` | `-1`: the month began a day **later** than the app shows (dates move a day back). `+1`: a day **earlier**. Only -2 to 2. |
| `from` | First Gregorian day (`YYYY-MM-DD`) it applies. Optional. |
| `until` | Last Gregorian day it applies (included). Optional: without it, it stays until removed. |

Example: the app says Ramadan starts Mon 8 Feb 2027, Saudi Arabia announces Tue 9 Feb →
`{ "days": -1, "from": "2027-02-08" }`: 8 Feb becomes 30 Sha'ban and 9 Feb 1 Ramadan.

It moves the Hijri date on Home and Prayer Times, Ramadan/Eid banners and pop-ups, the
Ramadan journal prompt and daily challenge, and the White Days pop-up and notification.
Set `"hijriCorrection": []` to go back to Umm al-Qura. Invalid values are ignored.

## Free access for everyone (build 33 and later)

```json
"freeAccess": { "from": "2027-02-07", "until": "2027-03-10" }
```

No paywall for anyone from `from` to `until` (both included, the phone's own date).
Subscribers are billed as usual. Delete the field (or add `"enabled": false`) to switch
it off; afterwards people without a subscription see the paywall at their next app start.
A typo (date not `YYYY-MM-DD`, or `from` after `until`) is ignored: the paywall stays.

Current window: Ramadan 1448, from the day before the expected 1 Ramadan (Mon 8 Feb 2027)
through the day after the expected Eid (Tue 9 Mar), to allow a day either way for the
moon sighting.
