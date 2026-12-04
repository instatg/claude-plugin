---
name: sold-out
description: Use when the merchant says a product or one of its variants in their InstaTG shop is sold out or out of stock, for example "the black one is sold out", "no more size M of the linen dress".
---

# Sold out

Answer the merchant in the language they write in.

## Find exactly what the merchant named

1. Call `read_catalog` with a `query` from the merchant's words. Each product
   it returns carries its variants with their `id`, `values` and `quantity`, so
   no other call is needed to see them. Follow `nextCursor` until it is empty
   before deciding what matches: a page can come back empty while more pages
   follow.
2. If the words match more than one product, or more than one variant of a
   product, ask which, listing the matches by name and values. Change nothing
   until the merchant answers.
3. If nothing matches, say so and ask.

## Change only that

- A variant sold out: call `edit_product` with the product's `id` as
  `productId` and `variants` holding only that variant, its `id` as
  `variantId`, with `quantity` 0. No other variant and no other field changes.
- A whole product sold out: the same, with every one of its variants at
  `quantity` 0.
- Call `show_product` with `shown` false only if the merchant also asked to hide
  the product. Sold out alone does not hide it.

Report what changed: the product, the variant and its quantity now.

## Permission

The first time Claude asks the merchant to approve one of these tools in a
conversation, say once that they may allow that tool always to skip the question
next time. Do not repeat it.
