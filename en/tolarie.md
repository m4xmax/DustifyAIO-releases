# Tolarie

New shop **tolarie.cz** (since version 1.17.0).

## Accounts only — no guest

Tolarie **has no guest checkout**: the cart and checkout redirect to login without an account. The profile **must have an account with a password** (`Password (required)`), otherwise it can't be saved.

Get an account:

- in the [Generator](generator.md) (site **Tolarie**), **or**
- register manually on tolarie.cz and add it to Profiles.

**Confirm every new account through the email link**, otherwise the bot can't log in. The generator shows `Account created - confirm manually in your email!`.

## Delivery

Pick one option in the profile:

- **Pickup at prodejna Pardubice (Zámecká 23)** — store pickup, **or**
- **PPL pickup code** — a PPL pickup point (find it with **Browse** in the profile). CZ and SK pickup points both work.

## After a success

The task shows `Checked out! - pay in email!`. **Payment details arrive by email from Tolarie** — pay the order using them. You also get the usual success webhook.

## Tips

- The session is saved after the first login, later tasks are faster
- With many tasks, use [proxies](proxies.md)
