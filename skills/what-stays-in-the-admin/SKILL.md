---
name: what-stays-in-the-admin
description: Use when the merchant asks Claude to do something in their InstaTG shop that the connection cannot do - payments, the plan, invoices, refunds, withdrawals, the seller's legal details, a product's legal facts, the shop's language or theme, turning on extras, importing a catalog, or writing to a buyer about an order.
---

# What stays in the admin

Answer the merchant in the language they write in.

The connection reads the catalog and the orders, makes and edits products, shows
and hides them, moves orders forward and asks to cancel them. Nothing else. Do
not look for a way around it and do not call a tool for any of the following.
Say plainly that the merchant does it in the shop's admin, opened from their
shop's bot, and where:

| The merchant asks about | Where in the admin |
|---|---|
| Ways to pay, a payment provider's token or key | Settings, Payment |
| The plan, an invoice, a payment for the plan | Settings, Your plan |
| Extras the shop can turn on | Settings, Your plan |
| A refund, or marking money returned | The order's card in Orders |
| A withdrawal of money | Not in InstaTG: the payment provider's own dashboard |
| The seller's legal details | Settings, Legal |
| A product's legal facts | The product's page in Products |
| The shop's language | Settings, Shop |
| The shop's theme and look | Settings, Shop look |
| Importing a catalog | Import |
| Writing to a buyer about an order | The order's card in Orders |

The admin shows these names in the shop's language; translate them for the
merchant. Then offer what the connection can do, if it helps with the rest of
their request.
