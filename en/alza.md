# Alza (CZ + SK)

Alza is the most complex module, so it has its own page. Everything here applies to **alza.cz** and **alza.sk**.

## Account or guest?

| Profile | What the bot does |
|---------|-------------------|
| **With password** (real Alza account) | **Auto (smart race)**: the app channel (your account) and the web channel race — whichever gets the item into the cart first checks out. If one channel fails, the other finishes the order. |
| **Without password** | Web **guest** checkout only. |

**We always recommend real accounts with a password.** Guest is only a backup:

- **Guest cannot buy Alza+ products.** You need an account with an active **Alza+** membership.
- A guest order does not belong to any account, and its order link may not open without logging in.

## Alza login and session

Alza puts a captcha on its login, so the bot cannot log in with a password on every PC. That is why every Alza profile has an **Alza login** button:

1. In **Profiles**, click **Alza login** on the Alza profile
2. A window with the real Alza login page opens (email pre-filled)
3. Log in with **email and password** (Google / Apple login may not work in this window)
4. The profile shows a green **Alza session** badge

A **No Alza session** badge means this computer has no login for that account. Do the Alza login especially:

- on **Mac**,
- on a **new PC** or after a reinstall,
- for **SK accounts**,
- when the badge turns yellow (Alza revoked the login, e.g. after a password change).

The session then refreshes itself, so one login is enough.

> Alza login only works inside the DustifyAIO app window, not in a browser.

## Alza SK

1. Set **Alza account: SK** in the profile (accounts from the [Generator](generator.md) are set to SK automatically and the profile shows an **SK** badge)
2. Use an **alza.sk** link on the task
3. Pick the AlzaBox through the picker in the profile — Slovak boxes (Bratislava etc.) show up based on the profile's market

An SK link must run on an SK profile and a CZ link on a CZ profile, otherwise the task stops with `Alza SK link needs an Alza SK profile`. Prices and links of SK orders (webhook, Stats) are in **€** and point to **alza.sk**.

## Settings → Alza checkout

The default is **Auto (smart race)**. **Don't change it** unless you know exactly what you're doing — changing the channel is at your own risk.

## Statuses worth explaining

| Status | Meaning |
|--------|---------|
| `Waiting for restock...` | Out of stock; the bot keeps trying ATC via app and web. |
| `Waiting for restock... (Alza+ only)` | Alza+-only product and this account can't buy it. |
| `Purchase limit reached` | The account hit a quantity limit (e.g. 1 per customer per month). Limits are not bypassed. |
| `Waiting for restock... (IP blocked by Alza — use proxies)` | Alza blocked your IP. Only [proxies](proxies.md) help; with rotation the bot switches proxy on its own. |

## Tips

- **Don't forget to select an AlzaBox in the profile**
- Many tasks on one product from one IP = higher chance of a block; use proxies
- Create accounts in the [Generator](generator.md) — they sync into Profiles
