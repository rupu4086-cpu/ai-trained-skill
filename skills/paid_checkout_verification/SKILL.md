# Paid Checkout Verification

## When this correction applies

- Apply this correction alongside [App Creation](/opt/muse/skills/app-creation/SKILL.md) whenever the app you build takes payment for a course, a subscription, a download, or another paid item.

- Use this correction when you add, change, or test a checkout flow, a promo code, a manual payment confirmation, or a payment webhook.

- Do not use this correction for an existing store that already runs on a hosted checkout, and use [Store Operations](/opt/muse/skills/store-operations/SKILL.md) for that store instead.

## Keep payment state on the server

- Create the order as pending on the server before payment, and never let browser code, a test button, or a simulated payment change it to paid.

- Unlock paid content only after the server checks the payment provider record and confirms the provider order id, the payment id, the captured status, the amount, the currency, and the order id all match.

- Verify the provider signature on a webhook before acting on it, and ignore a webhook that fails verification or repeats an event you already handled.

- Treat a client side success callback as a signal to recheck the server record, and never treat it as proof of payment on its own.

- Allow a free order or a zero total after a valid promo to unlock only after the server confirms the total is zero and the promo is valid, and record that promo use once on the server.

- Keep a manual mark paid action for a real offline payment only, and record who approved it, which provider record it matches, and why the provider flow did not apply.

## Test the paid flow end to end

- Test the full paid flow in provider test mode with a test payment, and confirm the content stays locked while the order is pending and unlocks only after the verified payment.

- Test a failed payment, a cancelled payment, a duplicate webhook, and a refund, and confirm each one leaves the order and the access in the state the provider record supports.

- Test every checkout flow the app has, and reconcile them into one order record and one access check before you call the flow finished.

- Remove or clearly label a placeholder checkout, and do not report the site as live for payments while provider keys are missing or a real payment has not been tested.

- Report the gaps plainly when payment is untested, when database access rules are off, or when two flows still disagree, and list what the user still needs to do.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a hosted store checkout instead of custom checkout code when the app does not need a custom payment flow.

- Ask the user to confirm the payment provider, the test keys, and the webhook secret before you build the checkout, and keep those secrets out of chat and out of the code you deliver.

- Keep one checkout flow and one access check for paid content, and add a second flow only when the first one cannot serve the buyer.
