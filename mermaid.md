# Microsoft Commercial Marketplace — SaaS Subscription Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PendingFulfillmentStart: Customer purchases\nSaaS offer

    PendingFulfillmentStart --> Subscribed: Publisher calls\nActivate Subscription API
    PendingFulfillmentStart --> Unsubscribed: 30 days elapsed\nwithout activation (voided)

    Subscribed --> Subscribed: Plan Change or\nQuantity Update
    Subscribed --> Suspended: Payment failed
    Subscribed --> Unsubscribed: Customer / CSP\ncancels subscription
    Subscribed --> Subscribed: Auto-renewal\n(if enabled)

    Suspended --> Subscribed: Payment received\n(Reinstated)
    Suspended --> Unsubscribed: 30-day grace\nperiod expires

    Unsubscribed --> [*]
```

## Purchase & Activation Flow

```mermaid
sequenceDiagram
    actor Customer
    participant Marketplace as Microsoft Marketplace
    participant Landing as Publisher Landing Page
    participant Publisher as Publisher Backend
    participant API as Fulfillment API

    Customer->>Marketplace: Purchase SaaS offer
    Marketplace-->>Customer: Show "Configure account now" button
    Customer->>Landing: Click configure (token in URL)
    Landing->>API: POST Resolve API (x-ms-marketplace-token)
    API-->>Landing: Purchase details (subscription ID, plan, offer)
    Landing->>Customer: Microsoft Entra SSO sign-in
    Customer->>Landing: Complete SaaS configuration
    Landing->>Publisher: Provision SaaS account
    Publisher->>API: POST Activate Subscription API
    API-->>Marketplace: Billing cycle starts
    Marketplace-->>Customer: Subscription is Active (Subscribed)
```

## Update Flows

```mermaid
sequenceDiagram
    participant Customer
    participant Marketplace as Microsoft Marketplace
    participant Webhook as Publisher Webhook
    participant Publisher as Publisher Backend
    participant API as Operations API

    rect rgb(40, 50, 70)
        Note over Customer, API: Update initiated from Marketplace
        Customer->>Marketplace: Change plan or quantity
        Marketplace->>Webhook: POST webhook (action: ChangePlan / ChangeQuantity)
        Webhook->>Publisher: Process changes
        Publisher->>API: PATCH Update Status of Operation (Success/Failure)
        Note right of API: Must respond within 10s
    end

    rect rgb(50, 40, 70)
        Note over Customer, API: Update initiated from Publisher
        Publisher->>API: POST Change Plan / Change Quantity API
        API->>Marketplace: Apply change
        Marketplace->>Webhook: POST webhook (confirm change)
        Webhook->>Publisher: Apply change on publisher side
        Publisher->>API: PATCH Update Status of Operation (Success)
    end
```

## Suspension & Cancellation

```mermaid
sequenceDiagram
    participant Marketplace as Microsoft Marketplace
    participant Webhook as Publisher Webhook
    participant Publisher as Publisher Backend

    rect rgb(70, 50, 40)
        Note over Marketplace, Publisher: Suspension (payment failure)
        Marketplace->>Webhook: POST webhook (action: Suspended)
        Publisher->>Publisher: Limit/block customer access
        Note over Marketplace: 30-day grace period begins
    end

    alt Payment received within 30 days
        Marketplace->>Webhook: POST webhook (action: Reinstated)
        Publisher->>Publisher: Restore full access
    else Grace period expires
        Marketplace->>Webhook: POST webhook (action: Unsubscribe)
        Publisher->>Publisher: Retain data ≥ 7 days, then clean up
    end
```

## Subscription States

| State | API Value | Description |
|-------|-----------|-------------|
| Purchased (not activated) | `PendingFulfillmentStart` | Customer bought offer; publisher must activate within 30 days |
| Active | `Subscribed` | Fully provisioned; customer is being billed |
| Suspended | `Suspended` | Payment failed; 30-day grace period before auto-cancel |
| Reinstated | `Suspended` → `Active` | Payment received during grace period; subscription restored |
| Canceled | `Unsubscribed` | Explicitly canceled or grace period expired; terminal state |

## Webhook Actions

| Action | Trigger |
|--------|---------|
| `ChangePlan` | Customer changed subscription plan |
| `ChangeQuantity` | Customer changed license quantity |
| `Suspended` | Payment failed |
| `Reinstated` | Payment received after suspension |
| `Unsubscribe` | Cancellation or grace period expiry |
| `Renew` | Auto-renewal at end of billing term (inform-only) |

## Key Implementation Notes

- **Landing page must be available 24/7** — Microsoft redirects customers there for activation and management
- **Resolve API** exchanges the marketplace token for purchase details (subscription ID, plan, offer)
- **Activate Subscription API** starts the billing cycle — don't call until provisioning is complete
- **10-second webhook response window** — PATCH operation status within 10s or the change auto-succeeds
- **30-day activation window** — unactivated purchases are voided and moved to `Unsubscribed`
- **30-day suspension grace period** — retain data and allow recovery; auto-cancels if payment isn't received
- **Retain customer data ≥ 7 days** after cancellation for recovery on request
- **Microsoft Entra SSO** is required on the landing page (multitenant, work/school + personal accounts)
