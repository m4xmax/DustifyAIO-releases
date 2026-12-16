# Tolarie

Nový shop **tolarie.cz** (od verze 1.17.0).

## Jen s účtem — guest nejde

Tolarie **nemá guest checkout**: košík i objednávka bez přihlášení přesměrují na login. Profil proto **musí mít účet s heslem** (`Password (required)`), jinak ho nejde uložit.

Účet:

- založ v [Generatoru](generator.md) (site **Tolarie**), **nebo**
- zaregistruj ručně na tolarie.cz a přidej do Profiles.

**Nový účet musíš potvrdit v e-mailu**, jinak se do něj bot nepřihlásí. Generator to ukáže statusem `Account created - confirm manually in your email!`.

## Doručení

V profilu vyber jednu možnost:

- **Pickup at prodejna Pardubice (Zámecká 23)** — osobní odběr na prodejně, **nebo**
- **PPL pickup code** — výdejní místo PPL (vyhledáš ho přímo v profilu). Jde CZ i SK výdejní místo.

## Po úspěchu

Task ukáže `Checked out! - pay in email!`. **Platební údaje přijdou e-mailem od Tolarie**, objednávku zaplať podle nich. Přijde ti i success webhook jako u ostatních shopů.

## Tipy

- Session se ukládá po prvním přihlášení, další tasky už jsou rychlejší
- U hodně tasků používej [proxies](proxies.md)
