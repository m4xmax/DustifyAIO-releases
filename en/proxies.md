# Proxies

DustifyAIO fully supports proxies. Add them, split them into **groups**, then select a group on **Tasks** and in the **Generator**.

## Adding proxies

1. Open **Proxies**
2. Create a group (e.g. `Residential CZ`, `Shopify`, `Generator`)
3. Paste your proxy list
4. Save

Organize groups by use case so you always know what you’re selecting on a task / generator run.

## Testing

In the UI you can:

- **test all proxies** at once
- **test them one by one** to see how each IP performs

Recommendation: test the group before a drop / bigger run. Remove bad proxies so they don’t ruin sessions.

## Shop blocks

When a shop blocks your IP, the task says so:

- Alza: `Waiting for restock... (IP blocked by Alza — use proxies)`
- CDMC / Toredo: `... (IP blocked by shop protection, cooldown …s)`

The bot then waits on that IP for a while so the block doesn’t get longer. **The only fix is a different IP** — a proxy group on the task. With proxy rotation the bot switches to the next proxy by itself. Many tasks on one product from one IP = faster block.
