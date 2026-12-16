# POWERBULL REWARDS / ختمات POWERBULL — Program Design

> **Status: PROPOSED. Nothing here is approved or active.** Stamp counts, rewards and conditions are placeholders for the owner to decide. Do not publish or promise any reward until one option is approved.

Platform: [QuickStamp Loyalty](https://quickstamployalty.com/). Advertised features: Apple/Google Wallet cards, QR enrollment, web cashier scanner, visit tracking, location notifications, push campaigns. Confirm current features and plan limits in the dashboard before relying on them.

## 1. Card design

| | |
|---|---|
| Name | POWERBULL REWARDS / ختمات POWERBULL |
| Logo | Original PowerBULL logo from [`brand/`](../../brand/), unaltered |
| Colours | PowerBULL red, black, charcoal, white. Exact HEX values to be taken from the logo file (provisional until checked) |
| Style | Automotive, modern, premium, high contrast |
| Concept images | [`creative/assets/`](creative/assets/) (`digital-loyalty-card-concept.jpg`, `loyalty-card-smartphone-concept.jpg`) |

**Card description (AR):** اجمع ختمة مع كل زيارة مؤهلة في PowerBULL Hub وقرّب من مكافأتك.
**Card description (EN):** Collect a stamp on every eligible visit to PowerBULL Hub and get closer to your reward.

**Welcome message (AR):** أهلاً بيك في ختمات POWERBULL! 🐂 كارتك جاهز. ابدأ اجمع ختماتك من أول زيارة مؤهلة.
**Welcome message (EN):** Welcome to POWERBULL REWARDS. Your card is ready. Start collecting stamps on your first eligible visit.

**Reward description:** `[PENDING — fill in after approval]`

## 2. Reward proposals

Costs and uptake are unknown, so the owner should test each option against HUB margins.

| | A (recommended) | B | C |
|---|---|---|---|
| Stamps needed | 8 | 5 | 10 |
| What earns a stamp | One stamp per visit with a qualifying purchase (minimum amount `[TBD]`) | One stamp per visit with any purchase | One stamp per qualifying purchase, with bonus stamp on selected products `[TBD]` |
| Reward | `[TBD]` — e.g. a car-care item or a percentage discount, chosen by the owner | `[TBD]` — small gift item | `[TBD]` — larger reward |
| Minimum purchase | `[TBD]` | None | `[TBD]` |
| Expiry | Stamps and reward validity `[TBD]` | `[TBD]` | `[TBD]` |
| Redemption | At PowerBULL Hub only, shown on the card to staff | Same | Same |

**Pros / cons**

- **A:** A minimum purchase protects margins and still rewards repeat visits. 8 stamps is reachable for regular customers. Needs a clear minimum amount.
- **B:** Easiest to explain and fastest reward, which helps early sign-ups. Weakest cost control, because tiny purchases earn stamps.
- **C:** Rewards bigger baskets and can push product groups. Slowest to reach, and bonus stamps make staff training harder.

**Recommendation:** A. It balances repeat visits with controlled cost. This is a recommendation only.

## 3. Enrollment and scanning flow (customer view)

1. Customer visits PowerBULL Hub.
2. Customer scans the displayed QuickStamp QR code (enrollment QR: [`quickstamp-enrollment-qr.png`](creative/assets/quickstamp-enrollment-qr.png)).
3. Customer adds the card to Apple Wallet or Google Wallet.
4. Customer shows the card on an eligible purchase.
5. Staff scan it with the QuickStamp web scanner.
6. The stamp count updates.

The enrollment QR is intended to be public. The scanner PIN and admin login are not, and are not stored in this repository.

## 4. Open items

- Approve one reward option and fill the `[TBD]` fields.
- Provide the exact HUB address (needed for location notifications). Coordinates and operating hours are not invented here.
- Check plan limits for notifications and locations.
- Decide whether to upgrade from the free trial. No purchase has been made.
