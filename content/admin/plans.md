# Plans & Limits

Aserith uses a **user-owned premium model**: your subscription belongs to your Discord account and can be shared to servers you choose via [`/account`](/docs/reference/commands) (`premium`) or `/me/subscription`.

For up to date data, see [Pricing and Limits](/docs/reference/pricing).

## Subscribing

Premium is a monthly PayPal subscription that renews by itself. Subscribe from `/premium`, the home page pricing, or `/me/subscription`.

| You want to                    | What happens                                                                                                                                                    |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Upgrade**                    | You only need to pay the price difference for the remainder of the month. The new tier starts immediately and the new price applies from the following renewal. |
| **Downgrade**                  | Nothing is charged and you get to keep your tier until the month ends. Afterwards, you switch.                                                                  |
| **Undo a downgrade**           | Revert back to your tier again. This is only possible before its month ends.                                                                                    |
| **Cancel**                     | **Cancel auto-renew** on `/me/subscription`. This stops PayPal from charging you again and you get to keep your premium until the month ends.                   |
| **Keep a month-by-month plan** | **Turn on auto-renew**. The first charge is when your current premium ends.                                                                                     |

- **Failed payment:** premium stays on for a few days while PayPal retries, and Aserith sends you a DM.
- **Refund:** premium immediately ends when the payment is refunded.
- **Price changes:** your price stays the same until you change plans.

## Free Trials and Gifts

- **Free trial:** when trials are offered, start one from the plan window. No PayPal and no card. Only one trial period is possible per Discord account. To prevent abuse, brand new accounts are not allowed to start a free trial period.
- **Gift:** A free premium given to you for a set time.
- Subscribing during a free trial or gift costs nothing until it ends.

## Server Sponsorship & Share Links

Subscribers can sponsor servers using their plan's server share slots:

- **Manage Sponsorships (`/me/subscription`):** Lists servers where Aserith is installed and shows each server's current sponsorship state.
- **Per-Server Sponsorship Page (`/me/subscription/server/<id>`):** Enable or revoke your plan's sponsorship for a server from one page, and return straight to the dashboard page you came from.
- **Shareable Invitation Links:** Copy a direct share link for any server so another subscriber can open `/me/subscription/server/<id>` and sponsor that server with their own plan.
- **Server Overview Status:** The server overview displays the active Aserith plan name provided by sponsorship without exposing the sponsoring account's Discord ID.
- **What Follows the Plan:** A server's limits (e.g. counters, voice rooms, role menus, shop items, and more) follow the plan shared to it. Your personal AI allowance follows your own plan; background AI features (e.g. music autoplay or scheduled report summaries) use the server's allowance. See [AI Usage Limits](/docs/ai/limits).

Prices, tiers, and every limit are listed in [Pricing and Limits](/docs/reference/pricing).
