# Proxies

DustifyAIO proxies plně supportuje. Můžeš si je přidat, rozdělit do **groups** a pak group vybírat u **Tasků** i u **Generatoru**.

## Přidání proxies

1. Otevři sekci **Proxies**
2. Vytvoř group (např. `Residential CZ`, `Shopify`, `Generator`)
3. Vlož seznam proxies
4. Ulož

Groupy si organizuj podle použití — ať u tasku / generatoru rychle víš, co vybíráš.

## Testování

V UI můžeš:

- **otestovat všechny proxies** najednou
- **testovat postupně** a vidět, jak na tom jednotlivé IP jsou

Doporučení: před dropem / větším runem nejdřív otestuj group. Bad proxy vyhoď, ať ti nekazí session.

## Blokace shopů

Když shop zablokuje tvou IP, task to napíše:

- Alza: `Waiting for restock... (IP blocked by Alza — use proxies)`
- CDMC / Toredo: `... (IP blocked by shop protection, cooldown …s)`

Bot pak na té IP chvíli počká, aby blokaci neprodlužoval. **Jediné řešení je jiná IP** — proxy group u tasku. S rotací proxies bot přepne na další proxy sám. Hodně tasků na jeden produkt z jedné IP = rychlejší blokace.
