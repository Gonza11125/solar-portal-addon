# Solario Home pro Home Assistant

**Vaše fotovoltaika přehledně, česky a v korunách.** Solario Home je doplněk do Home Assistantu, který ukáže výrobu, spotřebu domu, baterii a síť, spočítá úsporu v korunách a pohlídá, že elektrárna vyrábí. Senzory si najde samo, většinou z panelu Energie, který už máte nastavený. Žádný YAML.

[![Přidat repozitář Solario Home do Home Assistantu](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FGonza11125%2Fsolar-portal-addon)

![Přehled: výroba, spotřeba domu, baterie, síť a dnešní úspora v korunách](docs/prehled.jpg)
<sub>Ukázkový dům se smyšlenými daty.</sub>

## Co umí

- **Přehled domu právě teď**: výroba, spotřeba, baterie, odběr a přetok do sítě a dnešní úspora v Kč.
- **Úspora v korunách** podle vaší ceny elektřiny, i se dvěma tarify VT a NT (HDO).
- **Stav systému**: pozná, když elektrárna nevyrábí nebo přestala posílat data, a řekne, co dělat. Spící střídač v noci za poruchu nepovažuje.
- **Kontrola domu**: ukáže, kolik elektřiny teče do sítě a co by šlo doma využít (bojler, auto, tepelné čerpadlo, spotřebiče).
- **Vaše automatizace z Home Assistantu** přehledně na jednom místě.
- Česky i anglicky, na počítači i na telefonu.

| Ekonomika | Stav systému |
|---|---|
| ![Ekonomika: úspora za dnešek, měsíc a posledních 7 dní](docs/ekonomika.jpg) | ![Stav systému: co Solario hlídá](docs/stav-systemu.jpg) |

## Požadavky

- **Home Assistant OS nebo Supervised**, tedy instalace, která má v Nastavení položku Doplňky (Aplikace). V Home Assistant Container (Docker, Synology, Unraid) ani v Core doplňky instalovat nejdou.
- Raspberry Pi 4 nebo 5, Home Assistant Green nebo Yellow, nebo počítač x86-64 (architektury `aarch64` a `amd64`).
- Střídač v Home Assistantu. Nejlépe funguje s nastaveným panelem Energie.

## Instalace

1. Klikněte na tlačítko výše, nebo v Home Assistantu otevřete **Nastavení → Doplňky → Obchod s doplňky → ⋮ → Repozitáře** a přidejte `https://github.com/Gonza11125/solar-portal-addon`.
2. Najděte **Solario Home**, dejte **Nainstalovat** a pak **Spustit**.
3. Otevřete Solario v postranním panelu Home Assistantu. Přihlásí vás samo a senzory si během chvilky najde.
4. Co nenajde, ukáže ve **Stavu systému**, kde správný senzor vyberete ze seznamu.

## Kolik to stojí

**Tarif Local je zdarma**, včetně aktualizací. Tarify Smart a Pro (historie za měsíc a rok, přístup odkudkoli přes Solario Cloud, upozornění na telefon, automatizace na míru) si můžete **14 dní vyzkoušet zdarma a bez karty**. Placení spouštíme později; po zkušební době se Solario samo vrátí na Local a nic se neplatí.

## Soukromí

V tarifu Local zůstávají měření u vás doma. Do Solaria jde jen to, co sami odešlete (žádost o automatizaci na míru), a anonymní statistiky, pokud je zapnete. Podrobně v [zásadách ochrany osobních údajů](https://solario.cloud/web/zasady-ochrany-osobnich-udaju.html).

## Pomoc a zpětná vazba

Solario je nové a ladíme ho na co nejvíce střídačích. Když něco nefunguje nebo se senzor nenašel, napište na **info@solario.cloud** jaký máte střídač. Odpovídáme osobně.

[Dokumentace a časté dotazy](solar_portal/DOCS.md#časté-dotazy) · [Changelog](solar_portal/CHANGELOG.md) · [Licenční podmínky](LICENSE.md)
