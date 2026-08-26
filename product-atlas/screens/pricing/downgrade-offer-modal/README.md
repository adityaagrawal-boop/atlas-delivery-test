# Downgrade Offer Popup

[Pricing](../README.md)

## What is this?

A retention popup that appears when a merchant tries to switch from their current plan to a lower-tier plan. Instead of immediately processing the downgrade, it presents a 50% lifetime discount on the current plan as a counter-offer, alongside the option to proceed with the downgrade.

## How this helps your business

When a merchant on Pro tries to switch to Growth, the revenue drop is significant. This popup intercepts the downgrade with a 50% discount on the current plan — making Pro at 50% off ($14.99) still more valuable to the business than Growth at full price ($9.99). The "Recommended" badge and visual emphasis guide the merchant toward the discount option. Every interaction (accept discount or proceed with downgrade) sends a Slack notification so the team can track downgrade patterns.

## What you see here

**Modal title:** "Exclusive Limited-Time Offer – Just For You!"

**Discount offer card (DiscountStep component — shared with Plan Cancel Popup):**
- "Exclusive One Time Offer" badge
- Confetti explosion animation
- "Congratulations!!" headline
- 50% OFF lifetime discount badge
- "Stay With Us And Save 50% lifetime discount!" text
- Struck-through original price → discounted price per interval
- Savings line: "You'll save $X on every Month" (and yearly equivalent if on annual plan)
- Benefits list: full feature access, lifetime discount, cancel anytime, priority support

**Recommended upgrade button:**
- "Upgrade current plan (Pro) with 50% discount" button with "Recommended" badge and thumbs-up icon
- Discount price breakdown below the button

**Downgrade button:**
- "Upgrade (Growth) plan" button showing the lower plan's price and any active discount
- Discount price breakdown below (if promo discount applies)

## What you can do from here

### Accept 50% discount on current plan

- **What this does**: Re-subscribes to the current plan with a 50% lifetime discount
- **Why you'd use this**: To keep your current plan's features at a much lower price
- **When you click this**: Closes the modal, initiates Shopify billing with the discounted price. Sends Slack notification: "User clicked on Upgrade Plan from downgrade options."
- **Business value**: Retains the merchant at a higher tier than the downgrade target

### Proceed with downgrade

- **What this does**: Switches to the lower-tier plan the merchant originally selected
- **Why you'd use this**: If you genuinely don't need the current plan's features
- **When you click this**: Closes the modal, initiates Shopify billing for the lower plan. Sends Slack notification: "User clicked on DownGrade Plan - [Plan Name]."

### Close modal

- **What this does**: Cancels the downgrade attempt entirely
- **Why you'd use this**: Changed your mind about switching plans
- **When you click this**: Modal closes, subscription unchanged

## Controls on this screen

No inputs or toggles. Two action buttons with visual hierarchy (recommended + standard).

## States

- **Single state**: The popup always shows the same layout with the 50% discount offer and the downgrade option. The only variation is the plan names and prices based on the current plan and target plan.

## Who sees this

- **Roles**: All merchants
- **Plans**: Any paid plan merchant who selects a lower-tier plan
- **Conditions**: Only triggers when the target plan has lower priority than the current plan AND the merchant doesn't already have a discount ≥50% AND the discounted current plan price isn't already lower than the target plan price

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Shopify Billing | Approve discounted re-subscription or downgrade | External (Shopify admin) |

## How this connects to other parts of the app

- **Plan Cards / Comparison Table**: Any upgrade button for a lower-tier plan triggers this popup instead of going directly to Shopify billing
- **Plan Cancel Popup**: Shares the DiscountStep component for visual consistency between retention offers
- **Slack pricing channel**: Sends notifications for both accept-discount and proceed-downgrade actions

## Common questions about this screen

**Q: Is the 50% discount really permanent?**
A: Yes, it's a lifetime discount applied to every future billing cycle for that plan.

**Q: What if I already have a promo code discount?**
A: If your existing discount is ≥50%, or if the discounted current plan price is already lower than the target plan, the downgrade popup won't appear — you'll go directly to Shopify billing for the lower plan.
