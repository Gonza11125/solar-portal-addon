# Solario Home

**Vaše fotovoltaika přehledně, česky a v korunách.** Solario ukáže výrobu, spotřebu domu, baterii a síť, spočítá úsporu v korunách a pohlídá, že elektrárna vyrábí. Senzory si najde samo, většinou z panelu Energie. Žádný YAML.

![Přehled Solario Home](https://raw.githubusercontent.com/Gonza11125/solar-portal-addon/main/docs/prehled.jpg)
<sub>Ukázkový dům se smyšlenými daty.</sub>

## Začínáme

> **Kde Solario Home běží:** jen v **Home Assistant OS** nebo **Supervised**, tedy tam, kde má Home Assistant v Nastavení položku Doplňky (Aplikace). V **Home Assistant Container** (Docker, Synology, Unraid) ani v **Core** doplňky instalovat nejdou, takže ani Solario. Kterou instalaci máte, zjistíte v **Nastavení → Systém → Opravy → ⋮ → Informace o systému**, řádek *Typ instalace*.

1. Dejte **Spustit** a otevřete Solario v postranním panelu Home Assistantu. Přihlásí vás samo, Home Assistant už ví, kdo jste.
2. Při prvním otevření uvidíte přístupový a obnovovací kód. Uložte si je; budete je potřebovat jen pro přístup mimo Home Assistant (telefon přes místní síť, Solario Cloud).
3. Senzory výroby, spotřeby, baterie a sítě si Solario během chvilky najde samo. Co nenajde, ukáže ve **Stavu systému**, kde správný senzor vyberete ze seznamu.

## Co umí

- **Přehled domu právě teď**: výroba, spotřeba, baterie, odběr a přetok do sítě a dnešní úspora v Kč.
- **Úspora v korunách** podle vaší ceny elektřiny, i se dvěma tarify VT a NT (HDO).
- **Stav systému**: pozná, když elektrárna nevyrábí nebo přestala posílat data, a řekne, co dělat.
- **Kontrola domu**: kolik elektřiny teče do sítě a co by šlo doma využít.
- **Vaše automatizace z Home Assistantu** přehledně na jednom místě.

## Kolik to stojí

**Tarif Local je zdarma**, včetně aktualizací. Tarify Smart a Pro (historie za měsíc a rok, přístup odkudkoli přes Solario Cloud, upozornění na telefon, automatizace na míru) si můžete **14 dní vyzkoušet zdarma a bez karty** v Profilu nebo na stránce tarifů. Placení spouštíme později; po zkušební době se Solario samo vrátí na Local, nic se nezablokuje a data se nemažou.

## Soukromí a bezpečnost

- V tarifu Local zůstávají měření u vás doma. Do Solaria jde jen to, co sami odešlete (žádost o automatizaci na míru), a anonymní statistiky, pokud je zapnete volbou `anonymous_usage_stats`.
- Solario se otevírá přes Home Assistant Ingress jen správcům Home Assistantu. Volitelný port 3000 pro místní síť je ve výchozím stavu vypnutý a i po zapnutí přijímá jen adresy z místní sítě a chce přístupový kód.
- Token Supervisoru má jen sběrná část doplňku; webová část ho nedostane. Obě běží pod oddělenými neprivilegovanými účty.
- Automatické zálohy dat doplňku jsou v `/data/backups` a kopie v `/share/solario/backups` (bez tajných klíčů).

## Pomoc

Návod a časté dotazy jsou na kartě **Dokumentace**. Když něco nefunguje, napište na **info@solario.cloud** a připište, jaký máte střídač.

[Zásady ochrany osobních údajů](https://solario.cloud/web/zasady-ochrany-osobnich-udaju.html) · [Licenční podmínky](https://solario.cloud/web/licencni-podminky.html)
