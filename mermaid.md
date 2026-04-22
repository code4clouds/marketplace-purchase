# GitHub Marketplace Purchase Flow

```mermaid
flowchart TD
    A["🔍 Discovery & Browsing"] --> B["📋 Plan/Product Selection"]
    B --> C{"🔐 Authenticated?"}
    C -- No --> D["Sign In / Sign Up"]
    D --> C
    C -- Yes --> E{"Org Purchase?"}
    E -- Yes --> F{"Owner or<br/>Billing Manager?"}
    F -- No --> G["❌ Insufficient Permissions"]
    F -- Yes --> H["💳 Billing & Payment"]
    E -- No --> H
    H --> I{"Payment Method<br/>on File?"}
    I -- No --> J["Add Payment Method"]
    J --> K["Review Order"]
    I -- Yes --> K
    K --> L["✅ Confirm Purchase"]
    L --> M["GitHub Fires<br/>marketplace_purchase Webhook"]
    M --> N{"App Type?"}
    N -- "GitHub App" --> O["Install on Selected Repos<br/>(installation webhook)"]
    N -- "OAuth App" --> P["OAuth Authorization<br/>(code → token exchange)"]
    O --> Q["Redirect to Setup URL"]
    P --> Q
    Q --> R["🔧 App Backend Provisioning"]
    R --> S["Verify Purchase via API<br/>GET /user/marketplace_purchases"]
    S --> T["Create Customer Record<br/>& Feature-Gate"]
    T --> U["🎉 Purchase Complete"]

    U --> V{"Ongoing Management"}
    V --> W["Upgrade Plan"]
    V --> X["Downgrade Plan"]
    V --> Y["Cancel Subscription"]
    V --> Z["Trial → Paid Conversion"]

    W --> W1["Immediate Change<br/>(Prorated)"]
    W1 --> M
    X --> X1["Deferred to End<br/>of Billing Cycle"]
    X1 --> X2["pending_change Webhook"]
    Y --> Y1["cancelled Webhook"]
    Y1 --> Y2["App Cleans Up<br/>Customer Data"]
    Z --> Z1["purchased Webhook<br/>(Trial Expiry)"]

    style A fill:#4CAF50,color:#fff
    style L fill:#2196F3,color:#fff
    style U fill:#FF9800,color:#fff
    style G fill:#f44336,color:#fff
    style M fill:#9C27B0,color:#fff
```

## Webhook Actions

| Action | Trigger |
|--------|---------|
| `purchased` | New purchase or trial-to-paid conversion |
| `changed` | Plan upgrade or downgrade (immediate) |
| `pending_change` | Downgrade scheduled for end of billing cycle |
| `pending_change_cancelled` | Pending downgrade was reversed |
| `cancelled` | Subscription cancellation |

## Key Implementation Notes

- **Never trust webhooks alone** — always verify via `GET /user/marketplace_purchases`
- **Handle all 5 webhook actions** — incomplete handlers cause billing/feature drift
- **Run periodic reconciliation** — a daily cron catches missed webhooks
- **GitHub handles all billing math** — prorating, trial expiry, and payment collection are automatic
