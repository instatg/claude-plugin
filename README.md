# InstaTG for Claude

Run your Telegram shop from Claude: products from photos, orders, shipping.

InstaTG puts a shop inside Telegram. With this plugin, Claude works in your
InstaTG shop on your word: send photographs to your shop's bot and describe the
products in one sentence, and Claude makes them, hidden until you show them; ask
what came in yesterday and get every order with its number, buyer, total and
status; name the orders you sent and Claude marks them shipped, and each buyer
is told as from the admin; say a variant is sold out and its stock goes to zero.
Payments, the plan, refunds, legal facts, the theme and an order's conversation
stay in the shop's admin.

The connection to your shop is part of a paid InstaTG plan. InstaTG runs no
model: your own Claude does the work, and your shop only answers it. You choose
the shop with one press in InstaTG's Telegram bot, and the connection reaches
that shop alone; you can disconnect it in the admin at any time.

## Install

In Claude Code:

```text
/plugin marketplace add instatg/claude-plugin
/plugin install instatg@instatg
```

In Claude on the web or desktop: Customize → Plugins → Add, from the GitHub
repository `instatg/claude-plugin`.

The first time Claude reaches your shop it opens InstaTG's sign-in page: press
its button, then press your shop in the bot.

## What it holds

- The connection to `https://agent.instatg.com/mcp`.
- Five skills: products from photos, the orders of a period, shipping orders, a
  variant sold out, and what stays in the admin.

Instructions: https://instatg.com/uk/guides/instatg-u-claude ·
Support: support@instatg.com ·
Privacy: https://instatg.com/en/privacy ·
Terms: https://instatg.com/en/terms
