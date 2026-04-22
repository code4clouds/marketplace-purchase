# Microsoft Commercial Marketplace — SaaS Subscription Lifecycle

Interactive diagrams of the end-to-end SaaS subscription lifecycle in the Microsoft Commercial Marketplace, based on the [official documentation](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/pc-saas-fulfillment-life-cycle).

## 🌐 Live Page

**[View the diagrams →](https://code4clouds.github.io/marketplace-purchase/)**

## 📁 Files

| File | Description |
|------|-------------|
| `index.html` | Static page with rendered Mermaid diagrams (GitHub Pages) |
| `mermaid.md` | Mermaid source diagrams in Markdown (renders natively on GitHub) |

## 📦 Subscription States

1. **PendingFulfillmentStart** — Purchased but not activated; 30-day window to call Activate API
2. **Subscribed (Active)** — Fully provisioned; customer is being billed
3. **Suspended** — Payment failed; 30-day grace period before auto-cancel
4. **Reinstated** — Payment received during suspension; restores to Active
5. **Unsubscribed** — Canceled (explicit or grace period expiry); terminal state

## 📐 Diagrams Included

- **State Machine** — Subscription states and transitions
- **Purchase & Activation** — Token resolution, SSO, and Activate API sequence
- **Update Flows** — Plan/quantity changes from Marketplace and Publisher sides
- **Suspension & Cancellation** — Grace period, reinstatement, and cleanup
