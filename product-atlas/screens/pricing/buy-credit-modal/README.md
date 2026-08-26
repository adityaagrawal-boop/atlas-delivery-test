# Buy Credit Popup

[Pricing](../README.md)

## What is this?

A popup for purchasing additional AI tokens as a one-time charge. The merchant specifies how many tokens they want, the price is calculated automatically ($1 per 10,000 tokens), and the purchase is processed through Shopify's one-time billing flow.

## How this helps your business

AI features (FAQ generation, schema suggestions) consume tokens. When a merchant runs out mid-cycle, they either wait until the next billing period or buy more. This popup removes the friction of waiting — merchants who are actively using AI features and finding value are the ones most likely to purchase, making this a strong revenue signal. Purchased tokens are tracked separately from plan-included tokens and don't expire at the end of the billing cycle.

## What you see here

**Credit balance badges (top):**
- Monthly/Yearly AI Token balance (from plan allocation)
- Purchase AI Token balance (from previous purchases)
- Each badge shows tone: green if tokens remain, purple if depleted

**Token purchase form (CommonForm):**
- AI token amount input field
- Calculated total price: updates automatically as the token amount changes ($1 per 10,000 tokens)

**Modal footer:**
- Primary action: "Purchase token for $X.XX" (dynamic price from form)

## What you can do from here

### Purchase tokens

- **What this does**: Creates a Shopify one-time charge for the specified token amount
- **Why you'd use this**: When you've exhausted your plan's AI tokens and need more before the next billing cycle
- **When you click this**: Submits the form, creates a one-time Shopify charge via the `plan/oneTimePurchase` endpoint, redirects to Shopify's billing confirmation page. On return, the tokens are credited and a toast confirms "Credit purchase successful" with a link to check balance in Settings.
- **What this changes behind the scenes**: Creates a `appPurchaseOneTimeCreate` charge on Shopify. On successful return, tokens are added to the merchant's `credits.purchase.aiToken` balance.
- **Business value**: Incremental revenue per transaction

### Cancel

- **What this does**: Closes the popup without purchasing
- **When you click this**: Modal closes, no charge created

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| AI token amount | Number input (CommonForm) | Sets how many tokens to purchase |
| Total price | Computed display | Shows calculated cost based on token amount ($1 per 10,000 tokens) |

## States

- **Default**: Form shows with current credit balances and empty token input
- **Price calculated**: As the merchant types a token amount, the total updates in real time and the primary action button label updates to show the new price
- **Processing**: After submit, redirects to Shopify billing — no loading spinner within the modal

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth, Pro, Plus, Ultimate (paid plan required)
- **Conditions**: "Buy credit" button visible on the current plan card for annual plans or legacy Premium100 plan, and only if `showBuyCreditButton` is enabled in the merchant profile

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Shopify Billing | Approve one-time charge | External (Shopify admin) |
| Settings (Credits tab) | Verify token balance after purchase | [Settings](/settings?tabindex=1) |

## How this connects to other parts of the app

- **Plan Cards / Comparison Table**: "Buy credit" button on the current plan opens this popup
- **Settings (Credits tab)**: After a successful purchase, the merchant is directed to Settings to verify their new balance
- **AI features (FAQ generation, etc.)**: Purchased tokens are consumed by AI-powered features across the app

## Common questions about this screen

**Q: Do purchased tokens expire?**
A: Purchased tokens are tracked separately from plan-included tokens. They persist until used, unlike plan tokens which reset each billing cycle.

**Q: What's the pricing?**
A: $1 per 10,000 AI tokens. The price updates in real time as you change the token amount.

**Q: Can I buy tokens on the Free plan?**
A: No. The buy credit option is only available for paid plan subscribers.
