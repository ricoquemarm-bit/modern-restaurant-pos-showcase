# Modern Restaurant POS — Portfolio Showcase

![Exact dashboard shown on Rico Integration](screenshots/portfolio-preview.png)

A portfolio-safe restaurant operations concept connecting table service, active orders, menu modifiers, kitchen production, split-payment workflows, staff visibility, and daily sales.

## Matching interface details

| Service and order controls | Kitchen and sales operations |
| --- | --- |
| ![Restaurant interface top](screenshots/interface-top.png) | ![Restaurant interface bottom](screenshots/interface-bottom.png) |

## Architecture

```mermaid
flowchart LR
  A[Floor and takeaway] --> B[POS order service]
  B --> C[Kitchen display]
  C --> D[Ready and served status]
  B --> E[Payment adapters]
  B --> F[Menu and inventory]
  D --> G[Shift reporting]
  E --> G
```

## Product coverage

- Point of sale and interactive cart
- Visual table map
- Kitchen ticket board
- Order history and menu administration
- Staff coverage and labor indicators
- Sales and service reports
- Account-security interface

Open `demo/index.html` for a safe static preview. The complete interactive source remains private. All names, orders, prices, tables, and performance values are fictional. No payment integration, card data, credential, private endpoint, or customer record is included.

[Rico Integration](https://ricointegration.com/)
