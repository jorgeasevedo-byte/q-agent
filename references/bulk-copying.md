# Bulk Copying — What an Outsider Could Take Unnoticed

On-demand reference for **P09 (`CAB-RP 2.0`)**, **Plan C** and `skills/q-audit-readonly`.
It applies when the product serves data worth copying: listings, prices, maps, catalogs,
articles or any API. Skip it with a one-line reason when nothing served has that value.

An access audit asks "can this person open it?". This one asks "can someone take all of
it, and would anyone notice?". A page that is public on purpose can still fail here.

---

## 1. List Every Door

Build the list from the code, not from the menu or the sitemap, newest routes first:
pages, data files, tile or asset hosts, API routes, exports, feeds and preview deployments.

For each door record:

| Column | Question |
|---|---|
| Data | What does it give away, and how much per request? |
| Account | Does it need one? |
| Limit | How many, per what (address, IPv6 prefix, account, network)? |
| Log | What records the request? |
| Alarm | What would notice bulk reading, and who is told? |

> **Hard rule:** a valuable door with no limit or no alarm is a finding, even when an
> earlier report mentioned it in passing.

## 2. Usual Blind Spots

- One file or page that holds the whole dataset.
- Trust in a value the client sends, such as a user agent name.
- A second host (assets, tiles, preview URL) outside the main site's rules.
- A limit per address only: rotating addresses, or one home's IPv6 range, reset it.
- Sign-up with no limit per network, so each new account brings a new allowance.
- Reports that list only the most requested paths: many paths read once never show.

## 3. Evidence

- Read the traffic reports for copying that already happened. State the period, whether
  the counts are sampled and where a top list was cut.
- "Not in the top list" is not "not happening". Write `not visible` instead.
- Never test in bulk against the live product. Use the code, a local copy or a staging host.

## 4. Closing the Loop

- Repeat after each release that adds a route or a data file.
- A risk an earlier report left as a "next step" with no decision is an open finding.
- State in the report which areas were never audited, so silence is not read as a pass.
