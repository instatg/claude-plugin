---
name: products-from-photos
description: Use when the merchant wants new products in their InstaTG shop made from photographs and a description, for example "three dresses, sizes S to XL, 1200 each, the blue one 1350", or attaches product photos to the chat and asks to add them to the shop.
---

# Products from photographs

Answer the merchant in the language they write in.

## Photographs travel through the shop's bot

The shop cannot take a photograph from this chat. A photograph reaches it only
when the merchant sends it to their shop's own Telegram bot, the one their buyers
use and that told them this connection was made.

- If the merchant attached photographs here, tell them to send the same
  photographs to their shop's bot and to say when they have. Name the bot if the
  merchant has named it in this conversation; otherwise call it "your shop's bot".
- Make no product without a photograph unless the merchant says to.

## Steps

1. Call `list_waiting_photos`. Each photograph comes with its `photoId`, newest
   first, and the newest ones with a small preview. If none is waiting, ask the
   merchant to send them to the shop's bot.
2. Match each photograph to a product in the merchant's words by what it shows.
   If the words and the photographs do not pair one to one, ask before creating.
   If the merchant's words may name a product the shop already has, look it up
   with `read_catalog` and a `query`, following `nextCursor` until it is empty,
   and ask before making a second.
3. Call `create_product` once per product:
   - `idempotencyKey`: a fresh key of your own for this product. If a call fails
     or its answer is lost, retry with the same key, never a new one: the shop
     then returns the product it already made instead of making a second.
   - `title`, and `description` only if the merchant gave one.
   - `axes` and `variants` for sizes, colours and the like; each variant has its
     `price` as a decimal in the shop's currency and its `quantity` if the
     merchant gave one.
   - `cover` with `photo` set to the matched `photoId`.
   - Leave `shown` unset, so the product is hidden, unless the merchant asked for
     the products to be visible to buyers now.
4. Report each product made: its title, variants and prices, and that it is
   hidden from buyers until the merchant asks you to show it or shows it in the
   admin. Report any product that was refused, with the reason the shop gave.

## Permission

The first time Claude asks the merchant to approve one of these tools in a
conversation, say once that they may allow that tool always to skip the question
next time. Do not repeat it.
