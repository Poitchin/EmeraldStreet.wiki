# The Ministry, Taxes & Loans

The **Ministry** oversees the server's economy—collecting taxes, issuing small business loans, and occasionally enacting economic policies to cool down or stimulate activity. (Server operators can toggle each of these systems independently with `/emeraldstreet`.)

## Taxes & Arrears

- **Capital gains tax:** A **15%** tax on realized trading profits. Tax owed is held back from your withdrawable balance and settled automatically when cash is available.
- **Corporate tax:** A **15%** tax on company profits taken out beyond the capital you put in.
- **Arrears:** If you owe tax (or unpaid cover-up costs) that cannot be collected right away, it enters **arrears**. Unpaid arrears after a week incur a fine and freeze new buys until settled.

## Small Business Loans

Private companies (other than **Startups**) can borrow from the Treasury via a **small business loan**:
- Repayments are drawn from company profits above your capital.
- You cannot expand a company while a Treasury loan is still unpaid.
- If a company closes without enough in its vault to repay its loan, the shortfall is charged to the owner's account (cancelling open order-book bids if needed) and triggers a temporary loan ban.

## Ministry Policies

The Ministry periodically reviews the server's economy and announces **measures**—temporary **levies** or **grants** on specific flows (such as company profits, growth fees, or luxury purchases).
- Upcoming measures are announced in advance so you have time to adapt before they take effect.
- You can check active and upcoming measures in the Terminal's **News** and **Ministry** views.
