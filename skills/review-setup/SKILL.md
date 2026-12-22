---
name: review-setup
description: Sets up Superdesk product reviews for a Shopify store, or checks an existing setup and finds what is costing it reviews. Use when a merchant is new to Superdesk, asks what's missing or why few reviews come in, wants to turn on review requests, change when they go out, add reminders, reward photo reviews, change the review form, widgets, language or logo, or copy a setup to another store.
---

# Review setup

Leave the merchant with a store that collects reviews and shows them. Do what you can yourself; ask
them only for decisions and for the steps in their theme.

## Start

1. `list_stores`. One store: use it. Several: ask which.
2. `get_store_setup` with only `shop`. Its `checklist` has the steps in order. `done: null` means
   only the merchant can see it, so ask; never report it as missing or done.
3. Say where they stand in a few lines: what works, the one gap that matters most, what is optional.
   Then offer to fix that gap. Don't read the checklist out.

**The gap that matters most**, in this order:

1. Review requests are off: almost no reviews arrive without them.
2. Reviews don't show on the product page: shoppers can't see what was collected.
3. No stars under the product title: shoppers miss that there are reviews.
4. Requests go out at the wrong time, or without a reminder.
5. Logo, language, rich snippets, a reward for photos.

If they moved from another reviews app, their old reviews come first: use the review-import skill.

If the reviews you see on the way mention an injury, an allergic reaction or a safety risk, say so in
one line, whatever the merchant asked. Leave the rest of the reviews for the review-inbox skill.

## Change

- One step at a time: say what you suggest and why in a sentence, do the dry run, show what changes
  in plain words (not field names), and save after their yes with the `base` it returned.
- **"Just do it all":** prepare everything, change nothing yet, and end with one numbered list: what
  you suggest, with the values you chose and why, and what you need to know. One answer can approve
  all of it. Turning on review requests is its own numbered question in that list. Five items at
  most, the ones that bring reviews first; name the rest in one line for afterwards.
- `STALE` means someone changed it meanwhile: read again and redo the change.
- Theme steps are the merchant's: give the checklist's `link` and say what to click. Ask first
  whether the widget is already there, because each link adds another one.
- `copy_setup` copies between two of their stores. Its dry run says what stays as it is; read that
  part to them.

## Advice worth giving

- **Timing.** Days count from when the order ships, not from when it arrives. Add the usual delivery
  time and enough days to use the product: a few for clothes or gifts, two weeks or more for
  skincare, supplements or anything that needs time. Orders abroad can have their own wait. If you
  don't know the delivery time, ask; it is the one number that matters. Products that need different
  waits share one, so choose the longer.
- **Customers from before.** Superdesk can also ask people who ordered earlier, the quickest way to
  the first reviews. The merchant chooses the dates, sees who would get it and starts it in Superdesk:
  https://admin.superdesk.com/reviews/workflows/past-orders. You
  can't start it from the chat, and the Starter plan doesn't have it.
- **Reminders.** One reminder is a good start. A second is the merchant's choice.
- **Reward.** A coupon for a photo or video brings more of them. It goes to every honest review,
  whatever its rating. Ask what they can afford; never choose the amount for them.
- **Look.** For the emails, use the review-emails skill.

## Turning on review requests

This emails real customers. Before it:

1. Show the email they will get (`show_email`, or the picture from `preview_email`).
2. Do the dry run and say who gets it and when, including its `notes`. Only orders that ship from
   then on get a request.
3. Ask plainly: "Shall I turn on review requests?" Only a clear yes to that question counts, not an
   earlier "set everything up". Say too that another app's review emails must be off first.
4. Save with the dry run's `base` and `confirm`.

## Finish

Two short lists: what is set up now, and what is left for the merchant, with links. Say when the
first requests can go out.

## If something doesn't work

- No Superdesk tools: the merchant connects Superdesk first. In Claude Code, `/mcp`, then Superdesk.
- One tool is missing: it wasn't allowed. They reconnect and allow it.
- `STORE_NOT_ELIGIBLE`: Superdesk isn't installed or has no active plan. Pass on the message's link.
