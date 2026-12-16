# Alza (CZ + SK)

Alza je nejsložitější modul, proto má vlastní stránku. Platí pro **alza.cz** i **alza.sk**.

## Účet, nebo guest?

| Profil | Co bot dělá |
|--------|-------------|
| **S heslem** (reálný Alza účet) | **Auto (smart race)**: app kanál přes účet a web kanál závodí, který dá zboží do košíku dřív, ten checkoutne. Když jeden kanál selže, objednávku dokončí druhý. |
| **Bez hesla** | Jen web **guest** checkout. |

**Doporučujeme vždy reálné účty s heslem.** Guest je jen záloha:

- **Alza+ produkty guest nekoupí.** Potřebuješ účet, který má aktivní **Alza+** členství.
- Guest objednávka nepatří pod žádný účet a odkaz na ni nemusí jít otevřít bez přihlášení.

## Alza login a session

Alza má na přihlášení captchu, takže bot se heslem nepřihlásí na každém PC. Proto má každý Alza profil tlačítko **Alza login**:

1. V **Profiles** klikni u Alza profilu na **Alza login**
2. Otevře se okno se skutečnou přihlašovací stránkou Alzy (e-mail je předvyplněný)
3. Přihlas se **e-mailem a heslem** (Google / Apple login v tomhle okně nemusí fungovat)
4. Profil ukáže zelený štítek **Alza session**

Štítek **No Alza session** = tento počítač pro účet nemá přihlášení. Udělej Alza login, hlavně:

- na **Macu**,
- na **novém PC** nebo po přeinstalaci,
- u **SK účtů**,
- když štítek zežloutne (Alza přihlášení zrušila, např. po změně hesla).

Session se pak sama obnovuje, takže login stačí jednou.

> Alza login funguje jen v okně appky DustifyAIO, ne v prohlížeči.

## Alza SK

1. V profilu nastav **Alza account: SK** (účty z [Generatoru](generator.md) se SK nastaví samy a profil ukáže štítek **SK**)
2. U tasku použij **alza.sk** odkaz
3. AlzaBox vyhledej přes výběr v profilu, slovenské boxy (Bratislava apod.) se ukážou podle trhu profilu

SK odkaz musí běžet na SK profilu a CZ odkaz na CZ profilu, jinak task skončí chybou `Alza SK link needs an Alza SK profile`. Ceny a odkazy u SK objednávek (webhook, Stats) jsou v **€** a vedou na **alza.sk**.

## Settings → Alza checkout

Výchozí je **Auto (smart race)**. **Neměň to**, pokud přesně nevíš, co děláš. Změna kanálu je na vlastní riziko.

## Statusy, které stojí za vysvětlení

| Status | Co to znamená |
|--------|---------------|
| `Waiting for restock...` | Produkt není skladem, bot pořád zkouší ATC přes app i web. |
| `Waiting for restock... (Alza+ only)` | Produkt je jen pro Alza+ a tento účet ho koupit nemůže. |
| `Purchase limit reached` | Účet narazil na limit kusů (např. 1 ks na zákazníka a měsíc). Limity se neobcházejí. |
| `Waiting for restock... (IP blocked by Alza — use proxies)` | Alza zablokovala tvou IP. Pomůžou jen [proxies](proxies.md), s rotací bot přepne na další proxy sám. |

## Tipy

- **Nezapomeň mít v profilu vybraný AlzaBox**
- Moc tasků na stejný produkt z jedné IP = větší šance na blokaci, používej proxies
- Účty si dělej v [Generatoru](generator.md), propíšou se do Profiles
