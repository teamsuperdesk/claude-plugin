---
name: review-import
description: Moves a Shopify store's existing reviews into Superdesk from another reviews app's CSV export, checks the file first, and helps finish the switch without double emails or double widgets. Use when a merchant is switching or has switched reviews app, wants to bring or import old reviews, has a reviews CSV file, asks how an import is going, or wants to undo one.
---

# Review import

Reviews took years to collect. Move them carefully, prove they arrived, then finish the switch.

## 1. Get the file

Ask which app they use now and for its CSV export; it is usually in that app's settings, under export
or reviews. `reviews_import` takes these as `provider`: `judgeme`, `loox`, `okendo`, `junip`,
`stamped`, `fera`, `shopify` (Shopify Product Reviews) or `superdesk-template`. From any other app,
put the reviews into Superdesk's template first, if you can work with files:
https://assets.superdesk.com/csv/SUPERDESK-CSV-TEMPLATE.csv

If they can't find the export, tell them to ask that app's support for "a CSV export of all reviews".
Don't guess at menus.

Ask at the same time whether that app still sends review emails. If Superdesk's are on too
(`get_store_setup`), customers get two: say so now, not after the import.

## 2. Check it before importing

The file has customers' email addresses. Never show them or repeat rows in the chat.

If you can read files, look at the columns and count: reviews, ratings, earliest and latest date,
rows without a product or a rating, repeated rows. Then say it in two lines: "1,240 reviews from 2021
to last week, average 4.7. 12 have no rating and may be skipped."

Newest review months old? Ask whether the export is fresh and complete. Say too if the columns don't
look like that app's export, or if `reviews_import_status` shows the same file was imported before.

## 3. Import after their yes

They confirm three things: the store, the app it came from, and that the reviews will show in the
store. "Bring it in" with the file is not that yet: say what you found in it, then ask.

- **You can run commands or send files:** `upload: true`, send the file with one PUT to `uploadUrl`
  (header `Content-Type: text/csv`, within 15 minutes), then call again with `upload_id` and
  `provider`. This works for any size and keeps customers' details out of the chat.
- **Otherwise:** up to 100 KB goes in `csv` as text. For a larger file, the merchant imports it in
  Superdesk's admin.

One import runs at a time in a store.

## 4. Prove it

`reviews_import_status` gives imported, skipped, duplicate and invalid. Compare with your count and
explain any difference in plain words. Then find two or three imported reviews with `reviews_search`
and suggest the merchant opens those products in their store.

Something wrong? `reviews_import_undo` removes that import, if this connection started it. Say how
many reviews will go, and ask first.

## 5. Finish the switch

The part people forget. Go through it with them:

- **Requests:** turn off review emails in the old app before turning them on in Superdesk, or
  customers get two.
- **Theme:** remove the old app's review widgets and stars, then check a product page shows one set.
- **Stars in Google:** only one app should give Google the ratings. Switch the old one off.
- **The old app:** keep it until the reviews and their photos look right in the store. Then they can
  remove it.

Next is the review-setup skill for whatever is left.
