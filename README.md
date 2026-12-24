# Indian income tax rules, as data

The figures of Indian income tax for each tax year: slabs, rebate, surcharge, limits, rates, holding periods, years for losses, due dates. A check runs every morning, reads the Income Tax Department's site and the text of the Income-tax Act, and takes in what has changed.

| File | What it holds |
| --- | --- |
| `rules/2026-27.json`, one for each year | the figures, with the section each one comes from |
| `rules/index.json` | the years, their revision, and what changed when |
| `status.json` | what the last check found |
| `law.json` | the text it compared with, so that the next change can be seen |
| `check.mjs` | the check, packed into one file |
| `app/` | locked update files for the SNQ Tax app |

A changed figure is taken in when it is believable next to the old one and still there a day later. A change of another kind is left for a person and reported as an issue.

These are not official figures and not tax advice. The law as published by the Government of India decides.

Kept by Shrinidhi Quants for SNQ Tax. The app itself is private.
