# Generator

**Account generator** ti vytvoří účty pro podporované stránky: **Alza (CZ / SK)**, **CDMC**, **Toredo**, **Dobré knihy** a **Tolarie**.

## Jak generovat

1. Otevři **Generator**
2. Vyber **stránku**
3. Zadej e-mail:
   - konkrétní mail, **nebo**
   - catchall ve tvaru `@catchall.com` **nebo** `catchall.com` — bot si to přeber
4. Zvol **kolik účtů** chceš vytvořit
5. Heslo:
   - vlastní, **nebo**
   - random silné heslo, které vygeneruje bot
6. Volitelně zapni **proxies** (vyber group)
7. Spusť generování

## Specifika shopů

**Alza CZ / SK:**

- Vyber **CZ** nebo **SK**. SK účty dostanou slovenské telefonní číslo (`+421`) a v seznamu značku **(SK)**.
- Při propsání do Profiles se trh (CZ/SK) nastaví sám.

**CDMC / Toredo (captcha):**

Když registrace chce opsat text z obrázku, bot ti ukáže okno s obrázkem:

1. Opiš text a potvrď
2. Při chybě přijde nový obrázek (max. 3 pokusy)
3. Když to nevyjde nebo okno zavřeš, účet skončí `CDMC locked for now` (u Toreda `Toredo locked for now`) — zkus to později

**Tolarie:**

- Bot zkusí registraci sám. Když to nejde, otevře se **okno s registrací Tolarie** (nebo klikni **Open window**) — zaškrtni souhlas a dokonči registraci.
- Status `Account created - confirm manually in your email!` = **účet potvrď přes odkaz v e-mailu**, jinak se do něj bot nepřihlásí.

## Výsledky

- Vygenerované účty uvidíš v listu vedle
- Kliknutím na **password field** se heslo **zkopíruje do schránky**
- Účty se můžou **automaticky propsat do Profiles** — pak z nich rychle doděláš kompletní profily

## Tip

- Na Alzu generator + propis do Profiles = nejrychlejší cesta k ready účtům
- Catchall používej jen když máš doménu pod kontrolou
- Generuj s proxies, pokud shop / IP rate-limituje registrace
- Výstup si zálohuj (export Profiles), hesla nenechávej jen ve schránce
