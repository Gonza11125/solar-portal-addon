# Changelog

## [0.8.3] - 2026-12-23

- Bezpečnostní aktualizace síťové knihovny axios (1.20 → 1.23) kvůli nahlášené zranitelnosti. Žádná změna chování pro uživatele.

## [0.8.2] - 2026-12-22

- Při prvním otevření doplňku jednou vyskočí lišta s nabídkou vyzkoušet Solario Pro na 14 dní zdarma. Jde zavřít a víckrát se neukáže; komu už běží zkušební doba nebo placený tarif, tomu se nenabídne.
- Karta „Včera“ na přehledu a roční a vlastní období v Grafech zase načtou denní souhrny; dotaz bez zvolené lokality končil chybou.
- Když Solario nenajde senzor výkonu sítě (například u některých měničů GoodWe), dlaždice Síť napíše „Senzor nenalezen“ místo nekonečného „Čeká na data“.
- V okně Podpora je i odkaz na Časté dotazy.
- Lišta s cookies se při prvním otevření už neukazuje: Solario používá jen nezbytné cookies a místní nastavení, na které souhlas není potřeba. Volba zůstává v Profilu.
- Dnešní spotřeba domu se dopočítá z výroby, sítě a baterie, když ji měnič hlásí zjevně nižší (některé měniče počítají jen to, co dům odebral přes ně); taková hodnota je označená „≈“.

## [0.8.0] - 2026-12-10

- **Otevře se samo, bez kódu.** V panelu Home Assistantu se Solario přihlásí samo, protože Home Assistant už ví, kdo jste (panel otevírají jen správci). Nová instalace nemusí generovat kód, přihlašovat se ani vybírat typ instalace: přístupový a obnovovací kód se zobrazí jednou v uvítacím okně a jsou potřeba jen mimo Home Assistant (port 3000, Solario Cloud). Port 3000 dál bez kódu nepustí.
- Instalace z obchodu doplňků je vždy vlastní Home Assistant. Solar Box se nastaví volbou `solar_box: true` před prvním spuštěním. Starší instalace bez zvoleného typu se zeptají jako dřív.
- Když v otevřeném panelu vyprší přihlášení, Solario se přihlásí znovu samo; po Odhlásit ne.
- Tlačítka „Časté dotazy“ vedou na dokumentaci doplňku, která má novou část Časté dotazy.
- Nový popis doplňku v obchodě se snímky obrazovky, odkazy na zásady ochrany osobních údajů a licenční podmínky.
- Než se spustí placení, jde 14 dní zdarma vyzkoušet Smart i Pro (dosud jen Pro). Po zkušební době se instalace vrátí na Local zdarma; tlačítko Rovnou zaplatit se do spuštění plateb neukazuje.
- **Zdroje z panelu Energie.** Kdo má v Home Assistantu nastavený panel Energie, nemusí v Solariu nic vybírat: výrobu FVE, odběr ze sítě a přetok si Solario převezme přímo odtud. Ruční volba a zdroje, které už fungují, mají přednost, takže stávajícím instalacím se čísla nezmění. Umí formát Home Assistantu 2026.12 (každý tarif je samostatný zdroj sítě) i starší.
- Dva tarifní registry (vysoký a nízký tarif) nebo dva střídače Solario z panelu Energie nepřebírá, aby neukazovalo jen polovinu energie; ty najde jako dosud.
- Chybí-li výroba nebo síť, ukáže Stav systému radu, jak panel Energie nastavit.
- **Vysoký a nízký tarif (VT/NT).** Registry VT a NT z panelu Energie Solario za odběr nepovažuje, protože každý je jen část. Celý elektroměr najde podle názvu (ověřeno ve skutečném Home Assistantu 2026.2, kde utility_meter neprozrazuje svůj zdroj).
- **Lepší rozpoznání měničů bez panelu Energie:** GoodWe, SolaX, Huawei, Fronius, Growatt a Victron. Wallbox, baterie ani tepelné čerpadlo se za výrobu nebo síť nepovažují.
- Okamžitý výkon domu se najde i pod názvem „House Consumption“ (GoodWe) a spotřeba domu i z celkového čítače („Total Load Consumption“).
- **Ruční výběr senzoru radí:** u každé veličiny je napsáno, co hledat, a u každého senzoru, jestli jde o čítač energie, hodnotu za období, nebo okamžitý výkon.
- Návod upozorňuje, že doplněk běží jen v Home Assistant OS a Supervised, ne v Home Assistant Container (Docker).
- Na stránce platby jde zvolit roční předplatné za cenu 10 měsíců.
- **Local je zatím zdarma**, včetně automatických aktualizací. Platí se jen Smart a Pro (osobní podpora, automatizace na míru, Solario Cloud). Kdo ze Smart nebo Pro přejde na Local, předplatné doběhne do konce zaplaceného období a dál má Local zdarma. Až bude Local zase placený, stačí jedna změna v kódu a všechny texty se přepnou samy.

## [0.7.67] - 2026-11-27

- **Skrývání automatizací.** Každé pravidlo v Automatizacích má tlačítko Skrýt. Skrytá automatizace dál běží, jen zmizí z přehledu, třeba upozornění nebo stará zkušební automatizace.
- Skryté automatizace jsou vidět pod kartami zařízení v sekci „Skryté automatizace (N)“. Každou lze tlačítkem Zobrazit vrátit zpět.
- Volba platí pro celý dům: doplněk i Solario Cloud ukazují totéž na všech zařízeních. Skrývat jde i v tarifu Local.

## [0.7.66] - 2026-11-27

- **Karta bojleru funguje i bez pomocníka v Home Assistantu.** U bojleru, který řídí pravidla Solaria, si Solario stav spočítá samo: z pravidel bojleru, signálu HDO, teploměru a měřáku výkonu. Ukáže, jestli bojler čeká na denní ohřev, hřeje ze slunce, čeká na HDO, hřeje při HDO, nebo je pro dnešek hotový, a odkdy.
- Dnešní ohřev je ukončený, když voda dosáhne cílové teploty, nebo když termostat vypne topení (bojler je sepnutý, ale už nebere proud). Bez teploměru a měřáku platí „ukončen“ po dnešním doběhnutí.
- Čas změny si doplněk pamatuje sám, takže ho restart Home Assistantu nepřepíše.
- Dům s vlastním označeným stavovým pomocníkem (solario_boiler_id) ho dál používá. Výpočet Solaria nastoupí jen tam, kde pomocník není, takže se bojler nikdy neukáže dvakrát.

## [0.7.65] - 2026-11-27

- Přehled zobrazuje stav bojleru a datum a čas poslední změny. Podporuje denní ohřev, čekání na HDO, ohřev při HDO, dokončení a vypnutí.
- Po připojení hotové stavové entity se karta přidá automaticky. V Automatizacích ji lze skrýt a tlačítkem přidat zpět.
- Propojený Solario Cloud přebírá stav, čas a umístění karty. Při výpadku spojení je poslední údaj označen jako historický.
- Správné přiřazení času i při postupném zápisu stavového pomocníku a pomocníku data a času.

## [0.7.64] - 2026-11-24

- **Automatizace podle zařízení.** Každé zařízení má jednu kartu, i když ho řídí víc pravidel. Bojler s ohřevem z přebytků, ohřevem v nízkém tarifu a ranním dohřátím je jedna karta „Bojler · 3 pravidla“, ne tři. Rolety, které spolu ovládá několik automatizací, jsou jedna karta „Rolety“.
- **Na kartě je hned vidět to hlavní:** co zařízení právě dělá, kdy poběží příště nebo kolik ještě chybí do spuštění, kolik tento měsíc ušetřilo a tlačítka Spustit, Dnes vynechat a Obnovit pro celé zařízení. U rolet Vytáhnout vše a Zatáhnout vše.
- **Po rozkliknutí** jsou všechna pravidla zařízení pod sebou: odkud jsou (Solario nebo Home Assistant), kdy se spouštějí a každá podmínka s aktuální hodnotou a nápisem „splněno“ nebo „brání“. Pod nimi nastavení a ruční ovládání zařízení. Pravidla z Home Assistantu jde jednotlivě vypnout a zapnout.
- **Méně opakování.** Samostatné bloky Ovládání, Právě teď a Všechny automatizace nahradil jeden seznam zařízení, rozdělený na Úsporu energie a Dům. Graf „Dnešní den“ má jednu řadu za zařízení se všemi jeho běhy.
- V Local se už neukazují přepínače, které by nešly použít; ruční ovládání je u karty s odkazem na Smart.
- Čitelnější texty a větší tlačítka na telefonu.

## [0.7.63] - 2026-11-24

- **„Systém vyžaduje pozornost“ jen při skutečné poruše.** Solario už nehlídá údaje, které dům nemá (wallbox, třetí string, vlhkost), krátký výpadek integrace střídače nehlásí a upozornění vytvoří až po 10 minutách. Když se odmlčí celý střídač, přijde jedno upozornění „Střídač nekomunikuje“ místo jednoho za každý údaj, a v noci, kdy střídač bez baterie spí, nepřijde žádné. Vybitá baterie, přetok nebo vysoká spotřeba nejsou porucha, ale zpráva o energii.
- **Odpojený senzor si Solario v noci nepřemapuje.** Entita, která na chvíli nehlásí, zůstane přiřazená a ukáže se jako „nehlásí hodnotu“, ne „Není v instalaci“.
- **Nový Stav systému.** Jasný verdikt, co Solario kontroluje (spojení, hodiny, výroba, zdroje dat, baterie) a co dělat, když něco nesedí. Tabulka ukazuje skutečné entity z Home Assistantu a jejich hodnoty.
- **Ruční oprava senzoru ve všech tarifech.** U každého údaje na Stavu systému je tlačítko Změnit a výběr jiné entity.
- **Poslat stav technikovi.** Souhrn stavu jde poslat e-mailem nebo zkopírovat, celý report stáhnout. Ve všech tarifech.
- **Včerejšek na přehledu.** Večer a ráno přehled ukáže, jak dopadl včerejší den, místo nul za dnešek.
- **Karta „Zítra“ ve Smart a Pro.** Odhad výroby z předpovědi v Home Assistantu (Forecast.Solar, Solcast nebo počasí) a rada, kdy pustit pračku a ohřev vody.
- **Návratnost ve Smart.** Ušetřeno od instalace a za kolik let se elektrárna vrátí. Export a PDF zůstávají v Pro.
- **Měsíční souhrn e-mailem ve Smart a Pro** (posílá Solario Cloud): kolik elektrárna vyrobila a ušetřila a jestli vše fungovalo.
- **Hodiny.** Když se hodiny Home Assistantu a vašeho zařízení rozcházejí, Solario už neukazuje dům jako offline a Stav systému na to upozorní.
- **Lepší rozpoznání střídačů Deye (Solarman):** stav baterie, výkon baterie a výkon sítě.
- Upozornění říkají, co se děje a co dělat; vyřešená ukazují, jak dlouho trvala. Stránka Upozornění odděluje poruchy od zpráv o energii.

## [0.7.62] - 2026-11-20

- **Tarif Local stojí 99 Kč měsíčně, s podporou a aktualizacemi.** Smart (249 Kč) a Pro (499 Kč) zůstávají a jde je pořád 14 dní zkoušet zdarma. Local zkušební dobu nemá, rovnou se předplatí v Profilu nebo hned při prvním spuštění.
- **Bez předplatného se nic nezablokuje.** Solario běží dál s funkcemi Localu: živý přehled, dnešní graf, úspora za 7 dní a už nastavené automatizace fungují a žádná data se nemažou. Chybí jen osobní podpora a aktualizace (a u Smart a Pro Solario Cloud a jejich funkce).
- **Automatické aktualizace podle předplatného.** Když předplatné začne, doplněk je v Home Assistantu jednou zapne, když skončí, jednou je vypne. Mezi tím nastavení nechává na vás. Dokud Solario předplatné neprodává, nic se nemění.
- **Přechod ze Smart nebo Pro na Local** je teď nižší tarif od konce zaplaceného období, ne zrušení předplatného.
- **Přehlednější Přehled, Grafy a Automatizace.** Přehled se jmenuje „Váš dům právě teď“ a zdroje dat ukáže, jen když některý chybí. V Grafech je nahoře velký graf a podrobnosti (souhrn, tok energie, porovnání) jsou pod tlačítkem. V Automatizacích každá karta ukáže to hlavní a „Tento měsíc N× · ušetřeno X Kč“; měřiče, statistiky a nastavení jsou pod „Zobrazit více“. Seznam zařízení a deník ukáží prvních pár položek a zbytek na klepnutí.
- **Jednodušší Ekonomika.** Nahoře je méně čísel, souhrn období a porovnání jsou pod tlačítkem „Zobrazit podrobnosti“ a soběstačnost je vysvětlená stejně jako na Přehledu.

## [0.7.61] - 2026-10-13

- **Graf „Dnešní den“ ukazuje spotřebu domu i u počítadla, které se během dne nuluje.** Některé senzory spotřeby se nulují třeba každou hodinu. Modrá čára pak měla díry, kopírovala výrobu a souhrn ukazoval nesmyslně malou spotřebu (0,2 kWh za celý den). Doplněk teď takové počítadlo pozná a spočítá spotřebu z okamžitých výkonů: výroba + síť − nabíjení baterie. Stejně to dělá Solario Cloud. Totéž platí pro přetok do sítě. Půlhodinu, kterou počítadlo nepokrylo, doplní ze stejných výkonů. Bez měřeného výkonu sítě se spotřeba nevykreslí, aby graf neukazoval nic vymyšleného.

## [0.7.60] - 2026-10-13

- **Graf „Dnešní den“ v záložce Automatizace už neztrácí spotřebu domu.** Když denní počítadlo spotřeby po zaokrouhlení poskočilo o setinu kWh zpátky (stává se, když přetok přibude dřív než výroba), zahodila se celá půlhodina a modrá čára měla díry. Malé poskoky zpět se teď přečtou správně; skutečné vynulování počítadla dál znamená mezeru. U domu s baterií se spotřeba dopočítaná z výroby a sítě nepoužije, protože by do ní spadlo nabíjení baterie.
- **Kontrola domu i na webu.** Doplněk se Smart nebo Pro posílá výsledek kontroly do Solario Cloud spolu s přehledem automatizací, takže karta „Co u vás půjde“ je i na webu. Žádost o automatizaci odeslaná z webu může nést souhrn kontroly pro tým Solario, když ho domácnost nechá zaškrtnutý.

## [0.7.59] - 2026-10-13

- **Kontrola domu v záložce Automatizace, na všech tarifech.** Karta „Co u vás půjde“ projde zařízení v Home Assistantu a ukáže:
  - Co dům má: rolety, bojler, topení, wallbox, spotřebiče, světla. Garáž, brány, zámky a alarm vynechá a napíše, že je Solario neovládá.
  - Kolik za posledních 30 dní odteklo do sítě a kolik by to doma ušetřilo.
  - U každé automatizace (bojler z přebytků, tepelné čerpadlo, auto, pračka a myčka, baterie, bazén, rolety), jestli jde nastavit hned, co chybí (zařízení, které Home Assistant umí zapnout, nebo měření přetoku), co pořídit a co Solario zvládne do té doby.
  - Kde zařízení už řídí vlastní automatizace domácnosti, karta to napíše. Solario ji nepřepíše a nastavení s ní sladí.
  - Kontrola jen čte názvy a stavy zařízení, nic nezapíná.
- **Žádost o automatizaci s výsledkem kontroly.** Tlačítko „Chci nastavit“ nebo „Chci poradit“ otevře předvyplněnou žádost. Když domácnost nechá zaškrtnuté „Přiložit výsledek kontroly domu“, dostane tým Solario k žádosti i krátké shrnutí kontroly (která zařízení, jaké měření, kolik jde do sítě). V seznamu žádostí domácnost dál vidí jen svůj text a ten se nikdy nezkracuje.
- Ukázkový dům má Kontrolu domu taky.

## [0.7.58] - 2026-10-13

- **Tarif Local je zdarma, napořád.** Nic se neplatí, není potřeba zkušební doba ani karta. Předplatné jsou jen Smart (249 Kč) a Pro (499 Kč) měsíčně. Ty jde pořád 14 dní zkoušet zdarma.
- **Co Local obsahuje.**
  - Živý přehled výroby, spotřeby, baterie a sítě, tok energie a stav systému.
  - Graf dnešního dne a úsporu v korunách za posledních 7 dní.
  - Vestavěná upozornění v aplikaci.
  - Aktualizace.
- **Co je nově jen ve Smart a Pro.**
  - Záložka Týden v Grafech. Local má jen Den, Smart má Den, Týden a Měsíc.
  - Denní souhrny starší než 7 dní.
  - Osobní podpora e-mailem a telefonem, jakmile Solario spustí platby. Local má návod a časté dotazy. Záruka na SolarBox, objednávky a platby se řeší vždy.
  - Starší dny se dál ukládají na všech tarifech. Po přechodu na Smart nebo Pro jsou hned vidět.
- **Aktualizace se už nikdy nevypínají.** Doplněk bez předplatného nechává automatické aktualizace, jak si je domácnost nastavila. Kde je starší verze po skončení předplatného vypnula, jednou je zase zapne.
- **Přechod na Local je zrušení předplatného.** Smart nebo Pro doběhne do konce zaplaceného období, pak doplněk přejde na Local zdarma. Data se nemažou.
- Výběr tarifu po prvním spuštění nabízí „Pokračovat s Local zdarma“ vedle zkušební doby Smart a Pro. Lišta „Bez předplatného“ zmizela.
- Ukázkový dům ukazuje Local jako „Zdarma“ s novými omezeními.

## [0.7.57] - 2026-10-12

- **Data se po výpadku nebo aktualizaci zase dostanou do Solario Cloud.** Když doplněk nemohl data několik minut odeslat (dům bez internetu, restart při aktualizaci), Solario Cloud je odmítl jako příliš stará a doplněk je zkoušel posílat pořád dokola. Nová data se pak do Cloudu nedostala a dům v Cloudu vypadal jako offline. Doplněk teď data, která už Cloud nepřijme, zahodí a pošle čerstvá. Když Cloud odmítne i čerstvá data kvůli času, napíše doplněk v Profilu, že je potřeba zkontrolovat hodiny Home Assistantu.

## [0.7.56] - 2026-10-12

- **Bezpečnost.**
  - Automatizace z Home Assistantu jde z aplikace a z webu zapnout, vypnout, spustit nebo vynechat jen tehdy, když všechny její kroky ovládají rolety, světla, spotřebiče, topení nebo posílají upozornění. Automatizace, která otvírá vrata nebo dveře, ovládá zámek, alarm, sirénu, kameru nebo ventil, spouští skript nebo scénu, nebo jejíž nastavení agent nepřečetl, se ovládá jen v Home Assistantu. Karta to napíše.
  - „Spustit teď“ zachová podmínky automatizace, stejně jako kdyby se spustila sama.
  - V panelu Ovládání nejsou dveře, okna na motor, zámky ani alarmy.
  - Kopie zálohy ve složce /share neobsahuje tajné klíče doplňku. Po obnovení z ní je potřeba doplněk znovu propojit se Solario Cloud v Profilu.
  - Webové rozhraní posílá bezpečnostní hlavičky (CSP, zákaz vložení do cizí stránky, nosniff).
- **Vzhled.**
  - Lépe čitelné texty: tmavší šedé popisky, zelené a oranžové texty a tmavé písmo na oranžových tlačítkách.
  - Přehled ukazuje v obrázku domu dnešní úsporu v Kč a čas posledních dat. Pár wattů už se neukazuje jako nabíjení, přetok nebo výroba.
  - Tmavý režim je čitelný na všech stránkách, fotky a obrázky mají své barvy.
  - Na notebooku v Home Assistantu už pod nadpisem stránky nezůstává prázdné místo. Na telefonu se čísla v dlaždicích nelámou a záložky období jdou posouvat.
  - Výroba, spotřeba, odběr ze sítě a přetok mají ve všech grafech stejnou barvu. Úspora je v Ekonomice zelená a osa je v Kč.
  - Upozornění s nulou už nejsou červená ani oranžová. V noci je v horní liště měsíc.
- **Srozumitelnější čísla a texty.**
  - Záložka Automatizace píše „Automatizace ušetřily v říjnu“, aby úspora automatizací nevypadala jako rozpor s úsporou na Přehledu. Při nule napíše „Zatím žádný běh ze slunce“.
  - „Teď běží ze slunce“ se ukáže jen u spotřebiče, který opravdu bere hlavně energii ze slunce.
  - Na telefonu ukazuje panel Ovládání v tarifu Local dvě zamčené dlaždice a odkaz „Další zařízení“ místo dvou obrazovek zamčených ovladačů.
  - Podpora nabízí telefon, jen když je vyplněný, a odkaz „Časté dotazy“ vede na web.
  - Opravené popisky barev v grafech, česká a anglická gramatika a anglické popisy tarifů v Profilu.

## [0.7.55] - 2026-10-10

- **Graf „Dnešní den“ na záložce Automatizace je užitečnější.**
  - Nad grafem je souhrn dne: kolik se vyrobilo, kolik dům spotřeboval, kolik odteklo do sítě a kolik energie ze slunce využily automatizace.
  - Graf ukazuje vedle výroby i spotřebu domu a přetok do sítě (zelená plocha), takže je vidět, kdy by se hodilo zapnout spotřebič.
  - Řádek „Spuštěno“ ukazuje, kdy se dnes spustily ostatní automatizace, třeba rolety nebo světla.
  - Po najetí myší (na mobilu dotykem) se ukáže každá půlhodina: výroba, spotřeba, přetok a co v ní běželo.
  - Řádky v grafu mají jen spotřebiče. Rolety a světla tam už nejsou a dva řádky se stejným názvem se rozliší jménem automatizace. Spotřebič, který dnes neběžel, to napíše.
- Automatizace rolet a světel od týmu Solario se už nepočítají jako spotřebiče: nejsou v „Právě teď“ ani v úspoře a „Pozastavit na dnes“ ani „Dovolená“ je nevypne.

## [0.7.54] - 2026-10-10

- **Záložka Automatizace ukazuje všechny automatizace domu.** Kromě těch, které nastavil tým Solario, i všechny vaše vlastní z Home Assistantu: rolety při západu slunce, osvětlení zahrady, útlum topení přes noc, upozornění na baterii a další.
  - U každé je napsané lidsky, kdy se spouští („při západu slunce (15 min předem)“, „každý den v 7:00“, „Venkovní teplota stoupne nad 28 °C“) a co ovládá.
  - Filtry Vše, Úspora energie, Rolety, Světla, Ostatní a Vypnuté.
  - Vlastní automatizace z Home Assistantu jde zapnout a vypnout, spustit teď nebo na dnešek vynechat.
  - Vlastní automatizace, která spíná bojler, wallbox nebo jiný spotřebič, se měří a počítá do úspory stejně jako automatizace od Solaria.
  - „Pozastavit na dnes“ a „Dovolená“ pozastaví jen automatizace, které spotřebovávají energii. Rolety a světla se dál řídí svými pravidly.
- **Nový panel Ovládání.** Všechny rolety v domě a zařízení, která automatizace řídí: bojler, wallbox, myčka, tepelné čerpadlo, světla.
  - Rolety: vytáhnout, zastavit, zatáhnout a nastavit polohu v procentech. Tlačítka pro všechny rolety najednou.
  - Spotřebiče a světla: zapnout a vypnout, u spotřebičů s měřákem i aktuální příkon.
  - Topení a ohřev vody: aktuální a cílová teplota, cíl jde změnit.
  - Garážová vrata a brány v panelu nejsou. Ty zůstávají v Home Assistantu.
- **Barevnější a přehlednější vzhled.** Nová úvodní část s úsporou za měsíc a stavem domu, barevné dlaždice a karty podle druhu zařízení.
- Ovládání automatizací a zařízení je součástí tarifů Smart a Pro. V tarifu Local záložka ukazuje vše, jen bez ovládání. Obnovit pozastavené automatizace jde vždy.
- Ve Smart a Pro je panel Ovládání i v Solario Cloud na webu. Příkaz z webu provede doplněk doma se stejnými kontrolami.
- Agent jednou za 15 minut přečte z Home Assistantu, co která automatizace dělá. Doplněk teď přijme od agenta až 3 MB dat najednou, aby se vešel i velký dům.

## [0.7.53] - 2026-10-09

- **Nová záložka Automatizace: co dům dělá sám a kolik to vynáší.**
  - **Právě teď:** co který spotřebič dělá. Bojler ohřívá ze slunce, auto čeká, až bude dost přetoku, a ukazuje, kolik ještě chybí.
  - **Měsíc:** kolik automatizace tento měsíc ušetřily a kolik energie vzaly ze slunce, ve srovnání se stejnými dny minulého měsíce.
  - **Dnešní den:** běhy spotřebičů nad dnešní výrobou.
  - **Pravidla:** každé je napsané lidsky, s ukazateli, jak blízko je splnění podmínek.
  - **Deník:** každý běh i úspora po dnech.
- **Úspora je jen z toho, co doplněk naměřil.**
  - Doplněk každou půlminutu sleduje spotřebič každé automatizace. Energii bere z jeho měřáku výkonu, jinak ji odhadne podle výkonu na štítku a označí jako odhad.
  - Ze slunce se počítá jen to, co v tu chvíli nedodala síť ani baterie.
  - Kde je nastavený nízký tarif, počítá se úspora proti němu, takže ukazuje menší ze dvou možných čísel.
- **Ovládání bez volání na Solario.**
  - „Spustit hned“ a „Dnes vynechat“ u každého spotřebiče.
  - „Pozastavit na dnes“ a „Dovolená“ až na 60 dní. Po návratu se znovu zapnou jen automatizace, které byly zapnuté.
  - Nastavení, která tým Solario u automatizace zpřístupní, například hranice přetoku, režim nabíjení auta nebo cílová teplota vody, a to jen v povoleném rozsahu.
- Když Home Assistant přestane hlásit spotřebič automatizace, objeví se v Upozorněních „Automatizace nemohla běžet“.
- Ve Smart a Pro je stejná záložka i v Solario Cloud na webu a ovládání z webu provede doplněk doma se stejnými kontrolami.
- Okna (například „Chci automatizaci“ nebo nabídka tarifu) jsou zase uprostřed obrazovky, ne v levém horním rohu.

## [0.7.52] - 2026-10-07

- **Jeden senzor už nemůže měřit dvě různé veličiny.** V jednom domě se počítadlo odběru ze sítě z elektroměru přiřadilo zároveň jako výroba FVE. „Vyrobeno dnes“ a „Nakoupená energie“ pak ukazovaly každý den stejné číslo a celková výroba se rovnala celkovému odběru. Doplněk teď jeden senzor použije jen pro jednu veličinu, třeba výrobu, odběr, přetok nebo spotřebu. Pokud je senzor přiřazený ke dvěma, ponechá ho té, které odpovídá jeho název. U druhé veličiny v diagnostice senzorů vysvětlí proč a hledá pro ni správný senzor. Když ho nenajde, hodnota se nezobrazí, místo aby byla špatně.
- Automatické hledání senzorů už nevezme počítadlo s „odběr“, „import“, „nakoupená“ nebo „elektroměr“ v názvu za výrobu FVE.
- Bezpečnostní aktualizace knihoven webového serveru doplňku: `proxy-addr` (kritická chyba umožňující podvrhnout IP adresu), `morgan` a `qs`.

## [0.7.51] - 2026-10-03

- **Přihlášení přes adresu v síti funguje, ať je zadaná jakkoli.** Když se aplikace otevřela přímo na portu 3000 jinak než číselnou adresou 192.168.x.x – například `http://homeassistant.local:3000` nebo přes jiný název počítače – správný přístupový kód skončil hláškou „Přihlášení selhalo“. Aplikace teď svou vlastní stránku pozná podle adresy, kterou prohlížeč použil. Stránky z jiných adres dál odmítá.
- Hláška u nesprávného kódu teď říká, co se stalo: tato instalace kód nezná. Dřív mluvila o „jednorázovém“ kódu, i když kód jednorázový není.
- **Předplatné podle pravidel, jak je lidé znají.** Připraveno na spuštění plateb; dokud je Solario nespustí, nic se nemění.
  - Vyšší tarif platí hned a strhne se jen rozdíl za zbytek zaplaceného období.
  - Nižší tarif i zrušení platí až od konce zaplaceného období. Do té doby zůstává tarif, za který je zaplaceno.
  - V Profilu je změna tarifu s potvrzením, zrušení, obnovení zrušeného předplatného, „Ponechat tarif“ u naplánované změny a odkaz na platební kartu a faktury.
  - Když předplatné skončí, doplněk to jednou oznámí oknem a dál běží jako Local bez služeb Solario, bez podpory a bez automatických aktualizací. Data se nemažou a po zaplacení se vše hned obnoví.
  - Když neprojde platba za další měsíc, tarif ještě 7 dní běží a doplněk upozorní na kartu.
  - Placené tarify zapíná Solario Cloud pro všechny instalace najednou. Volba `paid_upgrades_enabled` zůstává pro jednu instalaci.

## [0.7.50] - 2026-10-03

- **Žádost o automatizaci dojde vždy.** Dřív se žádost z doplňku, který není propojený se Solario Cloud (typicky tarif Local), jen uložila a čekala na propojení. Teď ji doplněk pošle rovnou týmu Solario, i bez propojení. Odejde jen to, co do žádosti vyplníte (typ, popis, e-mail a telefon), a anonymní číslo instalace, aby šlo žádosti z jednoho domu spárovat. Žádosti, které dosud čekaly, se odešlou samy během pár minut po aktualizaci.

## [0.7.49] - 2026-10-03

- **Tarif si volí každý sám, i se Solar Boxem.** Zmizelo „Spravováno instalatérem“ a „Tarif spravuje váš instalatér“: Solar Box si tarif vybere a změní v Profilu stejně jako vlastní Home Assistant. Kde aplikace dřív odkazovala na správce fotovoltaiky, uvádí teď tým Solario.
- Volby `support_email` a `support_phone` pro instalační firmy jsou pryč; tlačítko Podpora ukazuje vždy kontakt Solaria.
- **Stejné logo i v Home Assistantu.** Doplněk se v obchodě i v postranním panelu jmenuje Solario Home a na své stránce má logo Solaria (S se sluncem).

## [0.7.48] - 2026-10-03

- **Kód na tarif přímo v Profilu.** Kdo dostal od Solaria kód na tarif Smart nebo Pro, vloží ho v Profilu do karty „Máte kód na tarif?“ a tarif se zapne na dobu, kterou kód uvádí. Dřív bylo políčko schované v pokročilém profilu, jen pro vlastní Home Assistant a jen bez propojení s Cloudem. Teď funguje i pro Solar Box a i během zkušební doby.
- Když je Solario už propojené s jiným účtem Solario Cloud, kód se nespotřebuje a aplikace řekne proč.

## [0.7.47] - 2026-10-02

- **Jedno logo Solario všude.** Postranní panel, přihlášení, první spuštění, ikona záložky v prohlížeči i ikona add-onu v obchodě Home Assistantu teď používají stejné logo jako web Solario (S se sluncem). Dřív měla každá část jiné.
- V Profilu se údaje o instalaci, tarifu a předplatném už nepřekrývají s ručně psaným nápisem na fotografii vpravo.

## [0.7.46] - 2026-10-02

- **Jedna adresa podpory: info@solario.cloud.** Přihlašovací stránka, Profil, pokyny pro ztracený přístupový kód a předvyplněné e-maily teď všude uvádějí `info@solario.cloud` místo dřívější `podpora@solario.cloud`. Instalační firma si dál může nastavit vlastní `support_email`.

## [0.7.45] - 2026-10-02

- **Tlačítko Podpora.** V horní liště je nové tlačítko **Podpora** s e-mailem a telefonem na podporu Solario; stejný kontakt je i v kartě „Potřebujete poradit?“ v Profilu. Kontakt add-on načte ze Solario Cloud, až když panel otevřete, takže nová adresa nebo číslo platí bez nové verze. Když Cloud není dostupný, ukáže se jen produktová adresa, nikdy vymyšlené číslo.
- Instalační firma, která podporuje své zákazníky sama, může v nastavení add-onu vyplnit `support_email` a nově `support_phone`; pak se ukáže jen její kontakt.
- Předmět předvyplněných e-mailů už neobsahuje „+“ místo mezer.

## [0.7.44] - 2026-10-02

- **Žádost o automatizaci vyžaduje e-mail a telefon.** Formulář „Chci automatizaci“ se ptá na kontakt, aby se vám tým Solario mohl ozvat. Kontakt se uloží jen u žádosti a odešle se s ní do Solario Cloud; zařízení si ho pamatuje pro příští žádost.
- Solario Cloud pošle týmu Solario e-mail o každé nové žádosti, s domem, tarifem, popisem a kontaktem. Žádosti odeslané starší verzí add-onu bez kontaktu Cloud dál přijímá.

## [0.7.43] - 2026-09-28

- **Živé hodnoty v Solario Cloud.** Když má někdo dům otevřený v Cloudu, add-on posílá každé měření hned (zhruba každých 5 s), ne jednou za 30 s. Cloud tato živá měření drží jen v paměti a do databáze dál ukládá jedno měření za 30 s. Když se nikdo nedívá, add-on posílá jako dřív. Živá měření posílá jen Cloudu, který o ně požádá.
- **Baterie s obráceným znaménkem.** Některé měniče (například Alpha ESS) hlásí vybíjení jako kladné číslo. Add-on to pozná sám z vlastních měření (dům nemůže mít zápornou spotřebu; baterie, které klesá nabití, se vybíjí) a výkon baterie otočí. Tok energie a spotřeba v grafech pak sedí. Do Cloudu posílá hodnoty tak, jak je naměřil, Cloud si znaménko pozná sám.
- **Spotřeba domu se dopočítá i z denní energie měniče.** Když dům nemá vlastní měřič spotřeby a výrobu hlásí jako denní energii měniče, spotřeba se dopočítá (výroba + odběr − dodávka). U domu s baterií se takto nedopočítává, protože by nabíjení baterie vydávala za spotřebu.
- **Automatizace z Home Assistantu ukazují poslední spuštění** a to, jestli jsou zapnuté, podle Home Assistantu. Dřív u všech stálo „Zatím bez spuštění“.
- Anglický režim se už nezasekne na textu se slovem „minut“.

## [0.7.42] - 2026-09-27

Příprava předplatného pro všechny tarify. Platí jen se zapnutou volbou `paid_upgrades_enabled`; bez ní se pro zákazníky nic nemění.

- **Výběr tarifu po vytvoření přístupového kódu.** Nová stránka nabídne Local, Smart a Pro, každý na **14 dní zdarma** bez karty, nebo „Pokračovat bez tarifu“. Hodí se hlavně pro Solar Box: zákazník dostane jen odkaz na add-on a o Home Assistantu vědět nemusí.
- **Každý tarif je předplatné, i Local.** Zaplatit jde kdykoli během zkušební doby i po ní (Profil → „Zaplatit …“). Pruh nahoře ukazuje zbývající dny zkušební doby, konec zrušeného předplatného nebo že instalace běží bez předplatného.
- **Bez předplatného** běží add-on jako Local bez služeb a bez aktualizací: žádosti o automatizace na míru se neposílají, Solario Cloud se nepoužívá a add-on si přes Supervisor vypne automatické aktualizace. Měření, grafy a už nastavené automatizace běží dál, nic se nemaže. Po zaplacení se vše vrátí.
- Tarif Local neposílá do Solario Cloud žádná měření, ani při spuštění zkušební doby.
- Add-on nově žádá přístup k API Supervisoru (`hassio_api`) kvůli přepínání automatických aktualizací. Token dostane jen malý pomocný proces, webová část ho dál nemá.
- **Solario Cloud** (vyžaduje nasazení na `solario.cloud`): tarif Local v předplatném, zkušební doba vybraného tarifu (`POST /api/trials/start`, 14 dní, i pro Solar Box), webhook `subscription.updated` pro změnu tarifu nahoru i dolů a pro zrušení vzaté zpět, oprava zaplacení po zkušební době (import narážel na stejný přístupový kód). Tarif Local nemá přístup na web Cloudu. Starší add-ony a jejich 7denní zkušební Pro fungují beze změny.

## [0.7.41] - 2026-09-26

- **Požadavky na automatizaci na míru už neuvíznou ve stavu „Čeká na opakování“.** Add-on rozlišuje dočasný výpadek (Solario Cloud nedostupný nebo s chybou, zkouší se automaticky znovu) od odmítnutí (propojení neplatí, Cloud požadavek nepřijal). Odmítnutý požadavek už nezkouší každých 5 minut dokola; znovu ho pošle po novém propojení nebo tlačítkem „Zkusit znovu“.
- Každý požadavek ukazuje datum, text, stav (Odesláno, Čeká na opakování, Nepřijato, Uloženo v add-onu) a u neodeslaných srozumitelný důvod. Důvod se zapisuje i do logu add-onu.
- **Solario Cloud** (vyžaduje nasazení na `solario.cloud`): požadavek přijme i od instalace propojené párovacím kódem bez tarifu a zapíše ho jako Local. Dřív ho odmítal chybou 403, takže požadavky z Localu nikdy nedorazily. Přijetí požadavku žádné oprávnění nepřidává.

## [0.7.40] - 2026-09-26

Obsahuje i vše z 0.7.39 (příprava na platební bránu), která do Home Assistantu samostatně nevyšla.

- **Grafy: filtr hodnot.** Nad grafy je řádek „Zobrazit“ s přepínači Výroba, Spotřeba, Síť a Baterie. Volba platí pro všechny grafy na stránce a prohlížeč si ji pamatuje. Hodnota, pro kterou zvolené období nemá data, je zašedlá a poslední zobrazenou hodnotu nejde vypnout.
- **Stav baterie má vlastní graf** pod výkonem, na stejné časové ose. Výkon v kW a nabití v % už nesdílí jeden graf se dvěma stupnicemi; neznámý stav nabití je mezera, ne pád na nulu.
- **Sloupcové grafy** za den a za období ukazují i odběr ze sítě a dodávku do sítě.
- **Vlastní období opravdu funguje:** předvolby (Včera, Posledních 7 a 30 dní, Tento a Minulý měsíc, Posledních 365 dní), data se použijí až tlačítkem Zobrazit, prohozená data se srovnají, období se ořízne na dostupnou historii a šipky posouvají vybrané období o jeho délku. Dny se počítají v časovém pásmu domácnosti, ne v UTC. Jeden den starší, než sahá hodinová historie, se ukáže jako denní souhrn místo prázdného grafu. Výběr sahá tak daleko, jak daleko tarif drží denní souhrny.
- **Úvodní strana:** Dnešní bilance ukazuje pruhy „Kam šla dnešní výroba“ a „Odkud přišla spotřeba“ z již měřených hodnot a karta Ekonomika sloupečky úspory za posledních 7 dní (jen ověřené dny; den bez údaje je prázdné místo, ne nula).
- Barvy grafů jsou ověřené na rozlišitelnost i pro poruchy barvocitu: o odstín tmavší oranžová pro výrobu a sytější fialová pro síť.

## [0.7.39] - 2026-09-26

- **Připraveno na bezpečnou platební bránu a plynulý přechod na placený tarif.** Zatím skryté za volbou `paid_upgrades_enabled`, veřejná verze zůstává v tarifu Local.
- Profil provede zákazníka přechodem: potvrzení s cenou a podmínkami, platba v novém okně na `solario.cloud`, průběh ve třech krocích a potvrzení „Solario Smart je aktivní“ s odkazy na to, co se odemklo. Tarif se po zaplacení zapne sám.
- Druhé kliknutí, obnovení stránky ani druhá záložka nezaloží druhou platbu. Relace, která už může být zaplacená, se nikdy nepřepíše.
- Nahrazené a nedokončené platby add-on ještě 7 dní hlídá, takže pozdě potvrzená platba se neztratí. Dvojí platbu nepoužije a zákazníkovi řekne, jak o vrácení požádat.
- Změna tarifu u zaplaceného předplatného (Smart ↔ Pro, zrušení) vede do účtu na `solario.cloud`, add-on nezaloží druhé předplatné.
- Add-on pošle zákazníka platit jen na stránku služby Solario Cloud. Adresu jiného hostitele odmítne a adresu účtu už nebere z konfigurace.
- Pokročilá stránka profilu už neotevírá platbu přímo v rámu Home Assistantu, kde ji platební brány odmítají zobrazit. Vede do stejného postupu na Profilu.
- Soubor rozdělaných plateb přešel na verzi 2; soubor z 0.7.38 a starších se načte beze ztráty.
- Návrh pro web (volba brány, stránka platby, webhooky, účet zákazníka, doklady, právní minimum, test před spuštěním) je v `docs/solario-cloud-platby-navrh.md`.

## [0.7.38] - 2026-09-26

- **Levé menu při posouvání zůstává na místě.** Na delších stránkách (Grafy, Ekonomika, Upozornění) menu odjelo se stránkou a vedle grafů zůstal prázdný tmavý pruh. Příčinou bylo `overflow-x: hidden` na `body`, kvůli kterému se menu „přilepilo“ k prvku, který se sám nikdy neposouvá; nahrazeno `overflow-x: clip`.
- **Karta Profilu a úvodní obrázek Upozornění už nepřetékají** na obrazovkách do cca 1500 px. Dříve byly širší než stránka a usekávaly svůj pravý okraj včetně tlačítka „Upravit profil“.
- Z obrázku v kartě Profilu zmizela namalovaná kopie tlačítka „Upravit profil“, která po opravě přetékání prosvítala vedle skutečného tlačítka.
- Popisky tarifů Smart a Pro říkají, co tarif opravdu přidává, místo „automatizace na míru“; náhled vlastních pravidel Pro ve Smart má podobu karty.
- Dokumentace uvádí správně, že záložka „Celkem“ v Grafech patří k tarifu Pro.
- Žádná změna měření, ukládání dat ani API.

## [0.7.37] - 2026-09-25

- **Sloučeny obě vývojové linie.** Verze obsahuje vše z 0.7.33–0.7.36 i z 0.7.27–0.7.32. Historie, kterou 0.7.31/0.7.32 uložila do `/data/history`, se při prvním startu jednou převezme do denních souborů 0.7.33+ bez duplicit a původní složka se přejmenuje na `history.imported` (nic se nemaže).
- **Local ukazuje své hranice s vlastními čísly domácnosti.** Historie se ukládá stejně na všech tarifech, tarif určuje jen, jak daleko zpět je vidět. Grafy a Ekonomika proto říkají „Solario už uložilo N dní, Local ukazuje posledních 7“ a že Smart je zpřístupní hned po přechodu. Nový endpoint `GET /api/data/retention` vrací jen počty dní, nikdy měření.
- **Upozornění:** Local vidí, kolik událostí za posledních 30 dní nastalo a že je Smart doručí na telefon. Smart vidí, co přidávají vlastní pravidla z Pro.
- **Pro: Roční kalendář energie.** Každý den posledních 12 měsíců jako políčko podle výroby, nejlepší a průměrný den, výroba za 12 měsíců a každý měsíc vedle stejného měsíce loni. Počítá se jen z denních údajů označených jako ověřené; den bez údaje zůstane prázdný, nikdy nula. Ostatní tarify vidí uzamčený náhled, který zvýrazní jen dny, které už add-on uložil - bez vymyšlených hodnot.
- Tarifní karty a propagace slibují jen to, co add-on opravdu dělá: z Pro zmizelo „API“ (samostatný API přístup neexistuje), Smart už neslibuje „automatizace na míru“, ale počet automatizací v ceně.
- Nabídka 7denního zkušebního Pro se zobrazí jen tehdy, když jsou placené tarify zapnuté (`paid_upgrades_enabled`); jinak by šlo Pro vyzkoušet a pak nebylo co koupit.
- Opravena legenda grafu „Energie po hodinách“, která přetékala pod kartu.

## [0.7.36] - 2026-09-25

- **Přehled, Upozornění a Stav systému používají jeden společný výpočet globálního stavu.** Nemůže se už stát, že Přehled hlásí aktivní warningy a Stav systému současně zůstane zelený.
- Společný stav vychází ze stejného živého připojení, stejné diagnostiky provozních senzorů a stejného seznamu otevřených warning/critical upozornění.
- Všechny tři stránky načítají stejný rozsah alertů, takže se počet aktivních upozornění neliší kvůli jinému limitu API.
- Doplňkové diagnostické senzory, jako jednotlivé stringy nebo lifetime countery, zůstávají viditelné ve Stav systému, ale samy o sobě nesnižují globální stav domácnosti.
- Text globálního stavu je sjednocený: offline, kritická upozornění, aktivní warningy, chyba provozního zdroje, chybějící zdroj výroby nebo nedostupný provozní senzor.
- Opraven drobný text „k lokálnímu systému“.
- Žádná změna tarifů, výpočtu energie ani veřejného API.

## [0.7.35] - 2026-09-24

- Odstraněn obrázek domácnosti z karty **Rodinný dům** v levém sidebaru; zůstává pouze název domácnosti a pravdivý stav Online/Offline.
- Stavové indikátory v sidebaru i horní liště už při Offline nezůstávají zelené.
- Horní karta **Systém v pořádku / Systém vyžaduje pozornost** už nepoužívá univerzální text „Zkontrolujte připojení zařízení.“ pro každý problém.
- Přehled nyní rozlišuje: odpojený systém, kritický alert, běžný alert, chybějící zdroj výroby a nedostupný připojený zdroj dat. Barva a text odpovídají skutečnému důvodu.
- Informační alert sám o sobě už nepřepíná stav systému do červeného varování.
- Stránka **Stav systému** používá stejnou reason-aware logiku a ukazuje konkrétní problém místo zavádějícího textu o připojení.
- Žádná změna tarifů, měření ani API.

## [0.7.34] - 2026-09-24

- Opraven vizuální přetok textu v kruhovém ukazateli **Senzory z Home Assistantu**. Uvnitř zůstává jen počet zdrojů a krátké „zdrojů online“, text je vystředěný a nemůže přetéct přes zelený prstenec.
- Náhled domácnosti v levém sidebaru je nově čtvercový, lehce přiblížený a vycentrovaný na samotný dům, takže nepůsobí jako náhodný široký výřez s velkým množstvím prázdné oblohy.
- Žádná změna tarifů, logiky měření ani API.

## [0.7.33] - 2026-09-24

- Jedna serverová capability matrix pro Local / Smart / Pro. Tarifní karty, API a route guardy už neudržují vlastní rozdílné seznamy funkcí.
- **Local**: den + týden historie, základní ekonomika a aktuální Stav systému, pevné vestavěné alerty, katalog a formulář žádosti o automatizaci. Nepřipojený požadavek se uloží lokálně místo falešného odeslání.
- **Smart**: měsíc historie, detailní ekonomika, 30denní historie stavu, editovatelné vestavěné prahy, vzdálená upozornění/push přes ověřený Solario Cloud link a 1 automatizace v ceně.
- **Pro**: rok + vlastní období, dlouhodobá ekonomika, návratnost pouze z 365 úplných doložených dní, vlastní pravidla upozornění, servisní report, 3 automatizace v ceně, editor zařízení, CSV/PDF, API a webhooky.
- Alertové prahy se mezi Localem a Cloudem synchronizují v jednotkách, které opravdu používají. Okamžitá spotřeba domu se vyhodnocuje jen z přesného `home_power` senzoru; denní kWh se za okamžitý kW nevydávají.
- Downgrade nastavení nemaže: Local použije bezpečné výchozí prahy a Smart nevyhodnocuje Pro custom rules, uložená data ale zůstanou pro případný návrat k vyššímu tarifu.
- Automatizační požadavky Smart/Pro se přes device token ukládají do Cloud databáze. Local bez ověřeného linku drží požadavek v persistentní frontě a po propojení jej zkusí doručit.
- Obnovena ochrana SD karty z 0.7.31: detailní historie je po denních shardech, hodinové/denní agregace mají omezenou frekvenci zápisu a při plánovaném vypnutí se telemetrie flushne.
- Obnoveno chování 0.7.28–0.7.32: chybějící volitelný senzor je neutrální, nová instalace dostane jasný krok přiřazení senzorů, produkt se jmenuje Solario Home a `sun.sun` se nevydává za meteostanici.
- Přístupové kódy lze stáhnout při první registraci i po obnově. Text výslovně říká, že ztrátu obou kódů nelze vyřešit vzdáleným „dohledáním“.
- Smart cloudová stránka upozornění zobrazuje vestavěná pravidla a push; editor vlastních pravidel se zobrazí jen v Pro.

## [0.7.32] - 2026-09-22

- **„Meteostanice: Připojeno" svítilo úplně každému.** Řádek se řídil tím, jestli Solario dostalo snímek počasí — jenže ten je „dostupný" už tehdy, když Home Assistant zná jen polohu Slunce, a entita `sun.sun` je v každé instalaci. Za meteostanici se teď počítá jen skutečný zdroj: entita `weather.*` nebo naměřené ozáření. Instalace, která má jen polohu Slunce, vidí **„Jen poloha Slunce"**, a když není ani ta, „Není v instalaci"
- stejná oprava v kartě senzorů na Přehledu, aby se Nastavení a Přehled nerozcházely

## [0.7.31] - 2026-09-22

- **Add-on přestal ničit SD kartu.** Celá historie ležela v jednom souboru, který se přepisoval celý **každou minutu** — u třiceti dnů měření to je 4,7 MB na jeden zápis, tedy zhruba **7 GB denně**. Přitom nové měření přibývá jen jednou za pět minut. Nově má každý den vlastní soubor a přepisuje se jen ten dnešní, a jen když opravdu přibude měření: naměřeno **24 MB denně** místo gigabajtů
- **Hodinové a denní souhrny se ukládají v rozumných intervalech** (po 10 a 30 minutách) a navíc vždy při přelomu hodiny a dne, takže žádná hodina ani den nezůstanou nezapsané
- **Plánované zastavení nebo restart doplňku nic neztratí** — Solario si při vypnutí vše zapíše. Při tvrdém výpadku napájení se ztratí nanejvýš pár minut přírůstků v souhrnech, nikdy celá hodina
- **Aktualizace nic nemaže.** Uložená měření se jednorázově přesunou do souborů po dnech; denní soubory se zapíšou dřív, než se přepíše hlavní soubor, takže výpadek proudu uprostřed přesunu jen znamená, že se přesun zopakuje při dalším startu
- **Návrat na starší verzi zůstává bezpečný.** Hlavní soubor si ponechává formát, kterému starší verze rozumí, takže se nespustí s chybou. Denní soubory na disku počkají, a když se instalace vrátí na novější verzi, měření se spojí dohromady — žádné se neztratí ani nezapočítá dvakrát
- po obnovení ze zálohy se práva k souborům historie srovnají při startu, aby doplněk mohl dál zapisovat

## [0.7.30] - 2026-09-22

- **Čerstvá instalace už ví, kde začít.** Dokud Solario nemá senzor výroby, je první věcí na Přehledu pruh **Začněte přiřazením senzorů** s cestou do nastavení. Dosud se nová instalace tvářila jako hotová aplikace plná pomlček a nikde nebylo řečeno, co s tím
- **Volba typu instalace mluví jasně.** „Používám vlastní lokální instalaci" se jmenuje **„Mám vlastní Home Assistant"** a je u ní napsané, že volbu později nepůjde změnit
- **Ekonomika je na jednom místě.** Karta na Přehledu ukazuje dnešní odhad, nastavenou cenu a odkaz do Ekonomiky; měsíc, výkup i celá metodika výpočtu zůstávají na stránce Ekonomika, kde už stejně jsou. Přehled tak neodrazuje třemi výhradami nad jedním číslem
- **„Zdraví FVE" se jmenuje „Stav systému".** Stránka kontroluje spojení, senzory a komponenty — a sama přiznávala, že skryté servisní závady panelů nehodnotí. Název teď odpovídá tomu, co dělá

## [0.7.29] - 2026-09-22

Prvních deset minut nového zákazníka:

- **Automatizace mají konečně dveře.** Stránka slibovala „automatizace na míru od týmu Solario" a nenabízela jediný způsob, jak si o ně říct. Přibylo tlačítko **Požádat o automatizaci**, které otevře předvyplněný e-mail na adresu podpory (`support_email`, jinak produktová adresa) včetně ID lokality
- **Přihlašovací stránka se jmenuje jako produkt.** Stálo tam „Solar Portal", zatímco doplněk, menu i obchod říkají Solario Home. Zbytek starého názvu zmizel i z registrace
- **Pozdrav na přehledu byl rozbitý.** Výchozí jméno účtu je „Uživatel", takže první řádek zněl „Vítejte doma, Uživatel" — a bez jména dokonce „Vítejte doma, doma". Skloňování řešila výjimka jen pro dvě jména. Teď je tam prosté „Vítejte doma"
- **Přístupové kódy jdou stáhnout do souboru** místo ručního opisování a text o ztrátě kódů říká pravdu: kódy jsou jen na vašem serveru, nikdo je neobnoví na dálku, obnova vyžaduje zásah přímo v add-onu
- **Rozhraní mluví o Home Assistantu jménem.** Místo „lokálního systému" je všude Home Assistant, karta „Dostupnost dat" se jmenuje „Senzory z Home Assistantu" a z grafů zmizelo „uložené okno" a „rozdělení uloženého okna"
- webhooky se přesunuly mezi ostatní technické ovládání do „Pokročilého nastavení", takže mezi upozorněními a vzhledem aplikace už nevyskočí formulář s tokenem

## [0.7.28] - 2026-09-22

- **„Systém vyžaduje pozornost" svítilo pořád, i když bylo všechno v pořádku.** Stav systému vyžadoval, aby hlásilo *všech pět* zdrojů včetně meteostanice a chytrého elektroměru — tedy věcí, které většina domácností v Home Assistantu vůbec nemá. Nenamapovaný zdroj už není porucha: červeně je jen zdroj, který namapovaný je a přestal hlásit, dále výpadek spojení, chybějící zdroj výroby a otevřené upozornění závažnější než informační
- **„Dostupnost dat"** rozlišuje tři stavy místo dvou: zdroj hlásí data (zeleně), zdroj nehlásí hodnotu (červeně), a zdroj, který instalace nemá (šedě, „Není v instalaci"). Kolečko počítá jen zdroje, které skutečně existují, takže se z 3/5 nestane trvalá výtka
- **Upozornění** nebarvila stránku červeně podle závažnosti — stačila jedna informační zpráva. Informační události se dál vypisují, ale stav systému neovlivňují; přehled a stránka upozornění se tak konečně shodnou
- **Zařízení**: karta zařízení, které v instalaci není, byla oranžová „Bez dat" a napořád se počítala do „Vyžaduje pozornost". Nově je šedá „Není v instalaci" a do počtu nejde
- **Zařízení neukazují sebevědomé nuly.** Stav nabití, výkon, dnešní i celková výroba a dodávka do sítě se zobrazí jen tehdy, když za nimi stojí hlásící zdroj; jinak je tam „—"
- **Zdraví FVE**: kontrola baterie na instalaci bez baterie neznamená neúspěch, ale „neznámé", počet komponent se počítá jen z těch, které mají zdroj, a bez údaje o výšce Slunce se netvrdí, že „Slunce je pod obzorem"

## [0.7.27] - 2026-09-22

Návrat k aktuálnímu designu. Obsah je přesně ten, který vyšel jako 0.7.21, tedy včetně stránky Ekonomika; vyšší číslo má jen proto, aby ho Home Assistant nabídl instalacím, které mezitím dostaly 0.7.22 až 0.7.26.

## [0.7.21] - 2026-09-21

- Nový přehled Solario Home, samostatná Ekonomika a osm hlavních sekcí. Živé hodnoty jsou vykreslené nad čistou ilustrací domu.
- Automatizace jsou ve všech tarifech na míru a spravované týmem Solario. Zákaznický editor a početní limity byly odstraněny; přehled zachovává stav a historii spuštění. Dříve vypnutá pravidla se nezapínají.
- Kontextové nabídky Smart a Pro podle historie, ekonomiky a pokročilé správy, bez opakovaných reklamních oken.
- Ekonomické souhrny rozlišují chybějící data od nuly; Pro má CSV a tisk do PDF. Samostatný přínos baterie ani návratnost bez doložených vstupů nejsou slibovány.
- Pokročilé mapování, export a webhooky jsou oddělené od základního nastavení. V rozhraní se používá značka Solario.
- Ověřeno sestavením frontend/backend, integračními testy spravovaných automatizací a kontrolou devíti obrazovek na čtyřech šířkách.

## [0.7.20] - 2026-09-20

- Ekonomika v Přehledu: oddělený odhad úspory a výkupu, vysvětlení výpočtu a omezení baterií, označení historických přepočtů aktuální cenou. Chybějící finanční hodnoty nejsou nuly.
- Přehlednější rozložení grafů a Zdraví FVE bez prázdných reklamních sloupců a opakovaných karet aktivního Pro. Responzivní horní stavový panel.
- Nabídky používají ilustraci domu bez vloženého tlačítka; každá má jedno skutečné tlačítko. Smart vidí jednu nabídku Pro.
- Diagnostické entity agenta mají jednotku odpovídající normalizovanému číslu (kW/kWh). Diagnostika rozlišuje převoditelné jednotky a nesprávný fyzikální rozměr.
- Nenalezené volitelné senzory se v přehledu neoznačují za poruchu. Skutečně nakonfigurované zdroje s výpadkem zůstávají viditelné. Všechna doporučení lze rozbalit.
- Rychlý test volá existující API aktuálních dat. Text u baterie netvrdí bez podkladu, že nabíjí pouze ze slunce.
- Graf dne používá dnešní měření v nastaveném časovém pásmu. Historie se při otevřené stránce obnovuje.
- Kombinovaný graf správně kreslí také baterii a síť; baterie má vlastní procentní osu.
- Grafy nerozlišují přímou spotřebu a baterii bez podkladů pro přesné určení původu energie.
- Aktualizované české i anglické texty; cloudová nabídka neslibuje nativní mobilní aplikaci ani garantovanou zálohu.


## [0.7.19] - 2026-09-19

- Nabídka delší historie přímo v grafech vysvětluje přínos Smart a Pro, aniž by měnila zobrazená měření. Šipky respektují dostupná období.
- Jednotný stav tarifu pro přehled, grafy a profil. Pro již nenabízí přechod na Smart; spravované Solar Box instalace nedostávají samoobslužné nabídky.
- Nákupní tlačítka respektují skutečnou dostupnost placených aktivací. Otevření platebního procesu funguje i v prohlížečích blokujících pozdní vyskakovací okna a má záložní odkaz.
- Úspory a CSV export používají nastavenou měnu. Ověřená nulová úspora se zobrazí jako nula; chybějící teplota jako pomlčka.
- Denní historie omezuje skutečné kalendářní období, ne jen počet posledních záznamů. Neplatná data a obrácená období se odmítají.
- Hodinové souhrny nepřičítají celý výpadek sběru do hodiny obnovení. Chybějící čítač a krátký pokles čítače nevytvářejí falešný přírůstek.
- Prázdné vlastní období se nezaměňuje za aktuální historii; agregované grafy nepoužívají baterii z jiného podrobného okna.
- Nabídka zkoušky neblokuje první použití automatickým dialogem. Texty používají název Local a odpovídají dostupným funkcím.
- Lepší zalamování ovládání grafů a výběru dat, klávesnicové zvýraznění a označení aktivní navigace. Název a ikona karty prohlížeče odpovídají Solariu.

## [0.7.18] - 2026-09-19

- **historie podle tarifu, jak má být**: Local den a týden, Smart navíc měsíc, Pro navíc rok a vlastní výběr. Local měl dosud jen dnešek, přestože v úložišti data byla
- **Pro si může otevřít libovolný den až rok zpětně.** Podrobná měření po několika minutách se rok držet nedají - byly by to desítky megabajtů přepisovaných každou minutu - a tak vznikl hodinový souhrn: řádek na hodinu, rok jich je 8 760, tedy zhruba megabajt. Den z loňska tak pořád má svůj průběh. Ve výběru „Vlastní" stačí zadat stejné datum dvakrát a otevře se ten den po hodinách; jiný rozsah se vykreslí po dnech
- záložky v Grafech už nejsou natvrdo: backend hlásí, která období tarif obslouží, takže rozhraní nemůže nabídnout něco, co server odmítne
- u součtů z hodinových a denních souhrnů zmizelo porovnání polovin okna a procentuální odchylka - vztahovaly se k podrobné historii, ne k vybranému období
- tarifní karty a promo bloky říkají historii slovy („Historie: den, týden, měsíc a rok"), ne počtem dní, a berou ji z limitů, které backend skutečně vynucuje

## [0.7.17] - 2026-09-19

- **HDO se konečně počítá.** Úspora byla dnešní vlastní spotřeba krát jedna cena, přestože volba `entity_hdo_switch` v konfiguraci existovala a nikdo ji nečetl. V Nastavení přibyl nízký tarif a výkupní cena, obojí nepovinné - prázdné znamená počítat jednou cenou úplně stejně jako dosud. S vyplněným nízkým tarifem se denní úspora nespočítá až na konci dne jednou sazbou, ale přirůstá průběžně sazbou, která zrovna platí (podle stavu HDO spínače). Měsíční a celková úspora zůstává na hlavní ceně, protože pro zpětné rozdělení podle tarifu nejsou podklady
- **výkupní cena** se používá jen na energii dodanou do sítě a zobrazuje se odděleně - je to výnos, ne ušetřená energie
- **`entity_bojler_switch` a `entity_kotel_switch` odstraněny.** Posílaly se agentovi, agent je sbíral a nikdo je nikdy nečetl; kdo je vyplnil, neměl z toho nic. `entity_hdo_switch` zůstává a nově něco dělá
- **dlouhodobá historie pro tarif Pro.** Smart i Pro držely stejných 30 dní detailu. Nově vzniká denní souhrn - jeden řádek na den a lokalitu, pár set bajtů, takže pět let jich zabere míň než jeden den detailních dat. Local má 31 dní, Smart rok, Pro pět let. Grafy je používají: **Měsíc** už není jen čtyři čísla a poslední uložené okno pod nimi, ale třicet sloupců skutečných denních součtů, a Pro má navíc záložku **Rok**
- **„Projít senzory znovu"** v Nastavení. Špatně přiřazený zdroj se dosud dal opravit jen po jedné metrice ručně. Ruční volby zůstávají zachované
- **verze add-onu je vidět** v Nastavení. Backend ji četl jen kvůli anonymní telemetrii, takže zevnitř add-onu nešlo zjistit, co vlastně běží
- **soukromý e-mail majitele zmizel z produktu.** Byl na přihlašovací stránce, v Profilu, v odkazu na žádost o automatizaci a hlavně v pokynech pro ztrátu obou kódů, česky i anglicky. Výchozí adresa je nyní produktová a add-on má volbu `support_email`
- **placené tarify jsou volbou add-onu** (`paid_upgrades_enabled`), ne úpravou kódu
- smazáno 1075 řádků stránek, na které nevedl jediný import a které do každého buildu nosily staré ceny a staré texty

## [0.7.16] - 2026-09-19

- **„Systém v pořádku" znamenalo jen to, že agent poslal data.** Vybitá baterie, mrtvý senzor ani FVE, která přestala vyrábět, stav nezměnily. Nově je potřeba aktuální spojení, všechny zdroje, které instalace má, a žádné otevřené upozornění vážnější než informační
- **„Dostupnost dat" na Přehledu se ptala jen na to, jestli hodnota v payloadu existuje** - to platí dál i poté, co senzor za ní umře. Nyní čte stejnou diagnostiku po metrikách jako Zařízení a Zdraví FVE a rozlišuje, jestli zdroj není namapovaný, nebo přestal hlásit
- **baterie je konečně v energetické matematice.** „Kam šla výroba" počítala nabíjení baterie jako spotřebu domu a „Odkud šla spotřeba" vynechávala, co baterie vrátila. Obojí se počítá z uloženého výkonu baterie; kde ho add-on nezná, řekne to („Doma nebo do baterie") místo aby hádal. Pokrytí spotřeby na Přehledu bylo výroba/spotřeba, což při velkém přetoku ukazovalo 100 %, i když dům velkou část odebral ze sítě - nově je to podíl, který jste nemuseli koupit
- **období se jmenuje podle okna, které se opravdu vrátilo.** Na tarifu Local vrátí „Týden" 24 hodin, ale hodnoty pod ním se pořád jmenovaly „za týden"
- **Zdraví FVE**: baterie se nevyhodnocuje na instalaci bez baterie, „nevyrábí" ve dvě ráno už není varování (rozhoduje výška slunce) a jeden nepovinný senzor stringu nebo celkový čítač už neshodí celé zařízení na „Částečně" - diagnostika nese příznak `required`, který rozhraní dosud ignorovalo
- **vlastní období od–do v Grafech pro tarif Pro.** Politika tarifů to slibovala, ale nabízeno nebylo: `/data/history` uměl jen počet hodin. Endpoint nově přijímá `from` a `to`, ořízne je na to, co tarif uchovává, a mimo Pro je odmítne
- **wallbox má konečně co zobrazovat.** Karta čekala na `evPower` a `evEnergyToday`, které nikdo nevytvářel. Přibyly jako metriky `ev_power` a `ev_energy_today` včetně automatického rozpoznání a ručních přepisů `entity_ev_power` a `entity_ev_energy_today`. Nepovinné - bez nabíječky se karta dál nezobrazí. Třetí údaj býval počet nabíjení, který žádný senzor nehlásí; nahrazen stavem nabíjení
- **tvrzení, která kód nepokrývá, jsou pryč**: tarif Pro sliboval neomezené lokality, i když add-on žádnou vytvořit neumí; promo karty slibovaly chytrou nabíječku pro EV, predikce výroby a cloudové predikce; Upozornění slibovala, že vás okamžitě informují, ačkoli e-mail ani push add-on neodesílá. Slovo FREE zmizelo ze všeho, co vidí zákazník (interní identifikátor plánu zůstává `free`)
- **anglický režim je konečně anglický**: devět míst formátovalo čísla, data a časy natvrdo v `cs-CZ`
- **záloha nastavení obsahuje i předvolby zobrazení** (lokalita, časové pásmo, jednotky, přesnost hodnot, výchozí stránka, tipy, animace); dosud je obnova potichu nechala na výchozích hodnotách

## [0.7.15] - 2026-09-19

- **"Nabití baterie 5 388,8 kWh" a graf se stupnicí do 8000 kW opraveny.** Okamžitý výkon se ukládá v kW od verze 0.7.5, jenže vaše instalace se kvůli rozbitému buildu nemohla dostat výš než na 0.7.4, takže řádky v `/data` byly ve wattech. Přečtené jako kW jsou tisíckrát vyšší a integrál nabíjení baterie přes ně zase tisíckrát. Uložená historie se při načtení převede
- **jednotky výkonu sjednoceny na kW i v automatizacích.** Editor psal „W", ale porovnávalo se v kW - pravidlo „výroba > 3000" se tak nikdy nespustilo. Přetok do sítě se v témže enginu převáděl na watty, takže dvě výkonové veličiny byly navzájem tisíckrát vedle. Už uložené prahy se jednou převedou, takže pravidlo znamená to, co jeho autor zamýšlel. Opraveny také hlavičky CSV exportu (hlásily W u hodnot v kW) a zdvojená routa `/data/export`
- **Úspory jsou konečně vidět**: na Přehledu dnes, tento měsíc a celkem, u každé i energie, ze které se počítá; v Grafech za vybrané období. Období, jehož podklad backend nepovažuje za spolehlivý, ukazuje „—", ne sebejistou nulu
- **Dnešní bilance říká, jestli jste v plusu nebo v mínusu** a kolik procent spotřeby pokryla výroba
- **záložky Měsíc a Celkem už nejsou tentýž den pod jiným názvem.** Tarif Local ukládá 24 hodin historie, takže měsíc se z ní nedal nakreslit. Nově čtou kumulativní čítače, které agent odvozuje z Recorderu a které měsíc i celou instalaci skutečně pokrývají. Spotřeba domu takový čítač nemá, a tak ukazuje „—"
- **Zařízení a Zdraví FVE říkají, co add-on opravdu ví.** Obě stránky dřív odvozovaly všechno z jednoho příznaku, takže čtyři karty hlásily Online najednou a „Žádné kritické chyby" se tisklo bez jakékoli podmínky. Nově čtou diagnostiku po metrikách: „Zobrazit detail" u zařízení otevře seznam zdrojů dané karty (název entity, ID, aktuální hodnota, nalezený problém), přibyla karta Měnič, a kontrola, kterou add-on nedokáže zodpovědět, hlásí „Nelze určit" místo aby prošla
- **upozornění mají konečně kam se ukládat.** Měsíc historie v `/data`, počty podle závažnosti jsou skutečné a podmínka se zapíše jednou, ne při každém měření. Kromě čtyř podmínek, na kterých už stojí webhooky, se každou minutu vyhodnocují dvě nové: zdroj, který přestal hlásit hodnotu, a slunce vysoko nad obzorem, zatímco FVE půl hodiny nevyrábí
- **v Nastavení zmizely karty Zálohy a Export dat.** Přepínač „Automatické zálohování" nebyl přepínač - ukazoval, že nějaká záloha existuje, a kliknutím vytvořil další. Záloha se dělá automaticky jednou denně a nově se kopíruje i do `/share/solario/backups`, odkud ji vytáhnete přes File editor, Sambu nebo Terminal. Z pěti přepínačů upozornění zbyly tři, které opravdu řídí, co se zaznamenává; e-mail a push add-on nikdy neodesílal
- v Grafech přibyla energie po hodinách a dvě rozdělení: kam šla výroba a odkud šla spotřeba
- procenta srovnání už nevycházejí z nesrovnatelně malého základu („+12 200 %" bylo 12,4 kWh proti 0,1 kWh)
- legenda grafu se kreslila mimo kartu; řádky se nyní přizpůsobí obsahu

## [0.7.14] - 2026-09-18

- ceny tarifů opraveny i na kartě "Pokročilá správa" v Profilu - jediném zbylém místě, kde se ještě zobrazovaly natvrdo napsané částky 9,99 a 19,99 EUR. Nyní se berou z `/billing/me` jako na hlavní stránce Profilu; u tarifu Smart se navíc slibovalo 7 dní historie, ačkoli add-on jich dává 30

## [0.7.13] - 2026-09-18

- ceny tarifů nastaveny na skutečné: Local 99 Kč, Smart 249 Kč, Pro 499 Kč měsíčně. Dosud backend hlásil 0 / 9,99 / 19,99 EUR a Profil je tak i zobrazoval
- všechny obrázky přegenerovány ve dvojnásobném rozlišení s doostřením. Zdrojem jsou dodané návrhy, takže nejde o nově nasnímaný detail - jde o to, aby obrázek na velké obrazovce nezvětšoval prohlížeč (to je ta rozmazanost), ale aby se naopak zmenšoval z většího originálu
- rozložení nyní roste s obrazovkou: okraje stránky a mezery se odvozují od šířky okna, maximální šířka zvednuta z 1600 na 2400 px a nad 1700 a 2200 px se zvětšují karty, ikony i písmo. Grafy se místo pevné výšky drží poměru stran, takže na širokém monitoru vyrostou s kartou (na 2560 px je graf 304 px vysoký místo 161 px)
- štítek "Živá data" na Přehledu se nyní odvozuje od velikosti hero obrázku; při větší šířce nepřekrýval ten vytištěný v grafice a vykukoval zpod něj

## [0.7.12] - 2026-09-18

- **Aktualizace add-onu konečně projde.** Home Assistant si image nestaví, stahuje ho hotový z GHCR, a jeho build na větvi `main` selhával od verze 0.7.7 na kontrole `audit:i18n` (naposledy se úspěšně publikovala 0.7.6). Proto nešlo aktualizovat na nic novějšího. Doplněny všechny chybějící překlady na obou liniích vývoje, kontrola je čistá a build projde celý
- sloučeny dvě paralelně vyvíjené linie: přestavba všech osmi karet podle dodaných návrhů, oprava dnešní výroby a funkční ovládací prvky na jedné straně, a SVG ilustrace, převod výkonu v agentovi a oprava falešného "offline" na straně druhé
- **převod výkonu z wattů na kilowatty sjednocen na jedno místo.** Obě linie ho dělaly jinde - agent při sběru, rozhraní při zobrazení - a dohromady by daly hodnoty 1000x menší. Ponechán převod v agentovi, protože data uložená od verze 0.7.5 už jsou v kW a přepnutí zpět by rozbilo existující historii. Dopočítáno na všechna navazující místa: deklarované jednotky v katalogu metrik a v MQTT discovery (hlásily `W`, ačkoli hodnota už byla v kW), práh pro webhook přetoku (0,5 kW místo 500 W, jinak by se nikdy nespustil) a výpočet nabití baterie z historie

## [0.7.11] - 2026-09-18

- **Oprava selhání aktualizace add-onu** ("An unknown error occurred with app ad5e4ef7_solar_portal"). Image se staví přes několik kontrol a jedna z nich, `audit:i18n`, hlídá, že každý český text v rozhraní a každá česká hláška z backendu má anglický protějšek ve slovníku. Tato kontrola padala a build se tím zastavil - ve verzi 0.7.6 na 14 textech, po přestavbě stránek na 121. Doplněny všechny chybějící překlady, kontrola je nyní čistá
- při té příležitosti se ukázalo, že `ResidenceLightTranslationPairs` a `ResidenceLightAuditTranslationPairs` četl jen audit, ale běhové prostředí je vůbec nenačítalo - stránky Home Local proto zůstávaly v češtině i po přepnutí do angličtiny. Nyní jsou zapojené a anglické rozhraní skutečně funguje (ověřeno na všech osmi stránkách)

## [0.7.10] - 2026-09-18

- **"Výroba 500 kWh" a podobné nesmysly opraveny.** Automatické rozpoznávání senzorů dávalo u metriky "Výroba FVE dnes" vyšší skóre senzoru s "total"/"lifetime" v názvu (+5) než senzoru s "today"/"daily" (+3) - celkový čítač od instalace se tak dostal do kolonky dnešní výroby. Nyní se u denních metrik celkové čítače penalizují a celkové čítače mají vlastní kolonku (`solar_production_total`, `grid_import_total`, `grid_export_total`), o kterou si denní metriky nekonkurují
- add-on se navíc už nespoléhá jen na název a `state_class`: u každého energetického senzoru se ptá Recorderu, kolik ukazoval hned po půlnoci. Pokud už tehdy držel většinu své hodnoty, jde o kumulativní čítač a dnešní výroba se počítá jako rozdíl. Senzor, který přes půlnoc nespadne na nulu, se navíc trvale označí jako kumulativní - obojí pokryto testy
- každé tlačítko, řádek a dlaždice se šipkou "›" nyní skutečně někam vede: karty s počty upozornění odrolují na příslušný panel, řádky zdrojů a komponent otevřou Zařízení, řádek automatizace otevře editor, karta "Systém v pořádku" otevře Zdraví FVE. Šipka se vykresluje jen tam, kde opravdu něco dělá
- doplněna chybějící tlačítka z předlohy: "Spustit test" v Rychlé diagnostice (skutečně se zeptá backendu a vypíše, co odpověděl), "Zobrazit vše" u Doporučení údržby a zvětšení grafu na Grafech
- Nastavení spadla na bílou stránku, pokud odpověď na uložení webhooku nepřišla v očekávaném tvaru (`Cannot read properties of undefined`); stav se teď přepíše jen platným objektem a neúspěšné přepnutí se vrátí zpět
- vzhled všech osmi karet sladěn s předlohou: hustota, velikosti karet, ikon a písma, rozložení sloupců a řádků v Nastavení (popisek vlevo, ovládací prvek vyplní zbytek řádku) a graf na Přehledu kreslí dvě řady jako v návrhu

## [0.7.9] - 2026-09-17

- doděláno posledních pět karet podle návrhů: Přehled, Nastavení a Profil mají nový vzhled, domeček v "Aktuálním toku energie" byl vyříznut ve vyšším rozlišení a bez oříznutých šipek, a šipky kolem něj nyní kreslí aplikace, takže ukazují skutečný směr toku (nabíjení baterie míří k baterii, přetok do sítě dolů) - v návrhu mířila šipka vždy stejně bez ohledu na hodnotu
- seznam automatizací, "Namapování a dostupnost dat" a "Aktivní upozornění" nově vycházejí ze skutečných dat: dostupnost zdroje se pozná podle toho, zda add-on danou metriku opravdu dostává, a upozornění používají tytéž prahy (baterie ≤ 15 %, ≥ 98 %, přetok ≥ 500 W), na kterých se spouštějí webhooky - dřív si je stránka určovala sama
- "Nabití baterie" v Dnešní bilanci se dopočítává integrací skutečného výkonu baterie z uložené historie; dosud se odkazovalo na pole `batteryChargedToday`, které nikde neexistuje, takže vždy hlásilo 0,0 kWh
- Lokalita, Časové pásmo, Jednotky, Zobrazení hodnot, Výchozí stránka, Zobrazovat tipy a Zobrazovat animace se nyní skutečně ukládají a mají viditelný efekt (časové pásmo ovlivňuje všechna data a časy, jednotky teplotu, zobrazení hodnot počet desetinných míst, výchozí stránka to, kam add-on po otevření skočí)
- změna předvolby se okamžitě projeví na celé stránce; formátovací funkce čtou předvolby z modulu, o kterém React neví, takže se stránka po jejich načtení nebo změně znovu vykreslí
- tarify v Profilu ukazují skutečné ceny a limity z `/billing/me` pro všechny tři tarify a tlačítka opravdu otevřou platební bránu nebo Solario Cloud; dosud tam byly natvrdo napsané částky 99/249/499 Kč a tlačítka Smart a Pro nedělala nic
- "Napsat podporu" odkazovalo na soukromý e-mail majitele add-onu; nahrazeno odkazem na Solario Cloud
- v levém panelu se u tarifu zobrazovala pevná cena "499 Kč / měsíc"; nyní se bere z `/billing/me`
- `/billing/me` hlásilo u tarifu Smart historii 7 dní, zatímco `localPlanPolicy` (která ji skutečně vynucuje) dává 30 dní; limity se teď počítají z jednoho místa a hlídá je test
- "Členem od" a e-mail v Profilu nešlo naplnit - účet v Solario Local je přístupový kód, ne registrace e-mailem; nahrazeno domácností a datem propojení s cloudem, které add-on skutečně zná
- odstraněny nepoužívané komponenty původního rozhraní (`Card`, `PageHeader`, `KpiCard`, `PlanPromo`, `EnergyFlow` a další)

## [0.7.8] - 2026-09-17

- stránky Grafy, Zařízení, Automatizace, Upozornění a Zdraví FVE byly přestavěny přesně podle dodaných návrhů: nový vzhled karet s barevným podbarvením a barevnou hodnotou, větší písmo a ikony, fotografie na plnou plochu karty místo výřezu a širší odsazení od levého panelu
- fotografie byly znovu vyextrahovány z návrhů v plném rozlišení - dosavadní obrázky byly zmenšeniny, které se v rozhraní zvětšovaly zpět a byly proto rozmazané; `device-grid.webp` měl navíc poškozenou hlavičku a nešel vůbec vykreslit
- obrázek na Zdraví FVE měl v sobě napevno vykreslenou maketu karty "Celkový stav systému"; dosavadní pokus o její začernění domaloval do obrázku druhý dům. Nyní se používá čistý výřez z návrhu a skutečná karta se stavem je umístěna přesně přes tu vytištěnou
- seznam automatizací se načítal z `/automations`, což je adresa, kterou backend nikdy neposkytoval - stránka proto vždy ukazovala hlášku "žádné automatizace", i když jich systém měl plno. Nyní čte skutečné `/user-automations` a zobrazuje název, podmínky, poslední spuštění, režim a zdroj každé automatizace, s vyhledáváním a filtrem stavu
- "Porovnání období" v Grafech dřív dopočítávalo předchozí období jako násobek toho aktuálního (výroba × 0,84) - tedy vymyšlené číslo. Nyní se obě období počítají ze skutečné uložené historie a odznaky "↑/↓ %" u výroby a spotřeby z nich vycházejí
- nové styly kolidovaly s existujícími pravidly `product-redesign.css`, která používají stejnou předponu `sl-`; kvůli tomu se například karta "Aktuální tok energie" vykreslovala jako tmavé kruhy. Nové rozhraní má teď vlastní předponu `sol-`

## [0.7.7] - 2026-09-17

- Nastavení bylo z velké části jen maketa: název domácnosti/lokalita/časové pásmo byly natvrdo napsaný text, přepínače upozornění a "Automatické zálohování" nešly rozkliknout ani se nikam neukládaly, "Cena elektřiny" byla jen ke čtení, "Zálohovat nyní"/"Obnovit ze zálohy"/"Exportovat data"/"Diagnostické logy" nic nedělaly a "Jazyk"/"Motiv vzhledu" ukazovaly pevnou hodnotu. Teď je vše skutečně funkční: název domácnosti a cena elektřiny jdou upravit přímo v řádku, upozornění se ukládají, "Motiv vzhledu" opravdu přepíná do reálného tmavého režimu, "Zálohovat nyní"/"Obnovit ze zálohy" stahují a nahrávají skutečnou zálohu nastavení a mapování entit, "Exportovat data" stáhne CSV s historií a "Diagnostické logy" zobrazí, který senzor byl pro kterou metriku automaticky vybrán (a umožní ho ručně opravit)
- přibylo devět tlačítek napříč Přehledem/Zařízeními/Upozorněními/Profilem, která dřív nic nedělala ("Spravovat", "Zobrazit vše", "Zjistit více"...) - teď vedou na odpovídající stránku; "Upravit profil" a "Historie upozornění" byly odstraněny, protože pro ně neexistuje (a v případě profilu ani nemůže existovat) žádná funkce
- MQTT (lokálně) nyní skutečně publikuje živé metriky a Home Assistant MQTT discovery konfiguraci na lokální broker (add-on si o připojovací údaje řekne automaticky přes `services: mqtt:want`), místo aby jen natvrdo hlásilo "Připraveno"
- Webhooky měly hotové API na pozadí, ale nikde se nedaly nastavit a nikdy se samy nespustily - teď mají v Nastavení skutečný formulář a spouští se automaticky při nízkém/plném stavu baterie, přetoku do sítě, výpadku zařízení nebo jakékoli z těchto událostí

## [0.7.6] - 2026-09-17

- okamžitý výkon FVE, sítě a baterie (Přehled, Grafy, Zdraví FVE, Zařízení) se zobrazoval tisíckrát vyšší, než ve skutečnosti je - agent sbírá a ukládá tyto hodnoty ve wattech (viz `expectedUnit: 'W'` v metric-resolver.ts), ale rozhraní k nim jen připisovalo jednotku "kW" bez dělení 1000; běžná ranní hodnota 47 W výroby se tak zobrazovala jako 47,0 kW. Přidán převod na kW na všech místech, kde se okamžitý výkon zobrazuje; energetické (kWh/MWh) hodnoty tímto dotčeny nejsou

## [0.7.5] - 2026-09-17

- odznak "Systém v pořádku" v hlavičce, pilulka "Živá data" na Přehledu, seznam "Namapování a dostupnost dat", stav "Všechny komponenty v pořádku" a "Rychlá diagnostika" na Zdraví FVE a panely "Stav zdrojů"/"Poslední kontrola" na Upozorněních byly natvrdo zelené/OK bez ohledu na skutečné připojení - nyní všechny vycházejí ze skutečného stavu spojení stejně jako stránka Nastavení, která je již zobrazovala správně
- odstraněno pravidlo přepisující pozadí stránky Zdraví FVE na health-hero.webp - tento obrázek měl v sobě napevno vykreslenou maketu karty "Celkový stav systému / V pořádku", která se překrývala se skutečnou dynamickou kartou a zobrazovala dvě protichůdná hlášení najednou
- automatické rozpoznávání senzorů (průvodce nastavením v agentovi) řadilo jakýkoli senzor s jednotkou obsahující písmeno "w" mezi výkonové senzory - jelikož "Wh", "kWh" i "MWh" toto písmeno také obsahují, mohl se jako zdroj okamžitého výkonu (power_now/grid_power/battery_power) omylem navrhnout kumulativní energetický čítač, což vysvětluje nesmyslně vysoké a strnulé hodnoty výkonu na Přehledu a v Grafech

> Následující záznamy 0.7.5-0.7.8 pocházejí z druhé, souběžně vyvíjené linie
> (větev `main`). Čísla verzí se proto výše opakují; publikovaná z nich byla
> pouze 0.7.5 a 0.7.6.

## [0.7.8] - 2026-09-18

- nahrazeny všechny výřezy fotek (home-hero, alert-hero, health-hero, fotovoltaika, wallbox) vlastními vektorovými (SVG) ilustracemi vykreslenými přesně na míru rozměrům každého místa - žádné cropování ani nechtěné přiblížení
- pro vizuální konzistenci dostaly stejný ilustrační styl i baterie a distribuční síť (dřív reálné fotky, teď v jednotném stylu se zbytkem)
- zvětšeno písmo napříč téměř celým rozhraním - spousta textu byla 8-11 px, nyní minimálně 12 px a úměrně větší nadpisy

## [0.7.7] - 2026-09-18

- desítky tlačítek v Home Local rozhraní byly čistě dekorativní (bez jakékoli akce) - "Spravovat", "Zobrazit vše", "Spravovat zařízení", "Zobrazit detail", "Upravit profil", "Nastavit", "Zobrazit", "Exportovat data", "Zálohovat nyní", "Obnovit ze zálohy" a další nyní skutečně něco dělají (navigace na existující plnohodnotné stránky, reálné API volání, stažení souboru)
- všech 5 přepínačů upozornění a přepínač automatického zálohování v Nastavení nyní reálně ukládají svůj stav místo aby byly čistě vizuální
- cenu elektřiny lze v Nastavení skutečně upravit a uloží se na server
- nové tlačítko "Zálohovat nyní" doopravdy vyžádá okamžitou zálohu (nový endpoint `POST /system/backup/trigger` + root scheduler v `entrypoint.sh` teď kontroluje požadavek každých 10 s místo čekání celou hodinu)
- nové tlačítko "Exportovat data" stáhne reálná data (nový endpoint `GET /data/export`); "Vytvořit report" a "Diagnostické logy" mají také funkční stažení
- přepínač Měsíčně/Ročně u tarifů nyní skutečně přepočítává ceny (roční sleva 17 %)
- "Napsat podporu"/"Centrum nápovědy" otevřou e-mail na podporu

## [0.7.6] - 2026-09-18

- opraveno natahování/deformace hero fotek (Přehled, Upozornění, Zdraví FVE) na desktopu - CSS je natahovalo na pevný poměr stran (`52%/70%/58% x 100%`), správná "cover" varianta byla omylem jen v mobilní verzi stylů
- kartičky s metrikami na Přehledu (FVE, Spotřeba domu, Baterie, Síť) jsou nyní plně neprůhledné, aby pod nimi neprosvítal obsah fotky na pozadí
- nahrazena fotka domu na Přehledu za čistší výřez bez textu a tlačítek, lépe sedící na širokou plochu banneru

## [0.7.5] - 2026-09-18

- opravena chybějící konverze jednotek u výkonových hodnot (FVE, spotřeba, síť, baterie): pokud entita v Home Assistantu hlásí výkon ve W, hodnota se nyní správně převede na kW - dříve se zobrazovalo např. "Spotřeba domu 11 064,0 kW" místo "11,1 kW"
- opravena chyba, kdy systém hlásil "Dům offline" i s čerstvě přijatými daty - kontrola stáří dat byla citlivá na malý časový posun hodin mezi kontejnerem add-onu a prohlížečem a při posunu v opačném směru vždy vyhodnotila data jako neplatná

## [0.7.4] - 2026-09-16

- nové rozpoznatelné entity `entity_grid_power` a `entity_battery_power` (okamžitý výkon sítě a baterie ve W) - dosud tato data agent vůbec nesbíral, přestože je dashboard i graf toku energie zobrazovaly (vždy jako 0)
- historie (24h graf) nyní ukládá okamžitý výkon sítě a baterie u každého bodu, takže se "Spotřeba" a "Síť" v grafu Výroba a spotřeba počítají ze skutečných dat místo z energetického (kWh) čítače
- graf stavu baterie (%) má nyní vlastní pravou osu, aby nedeformoval měřítko výkonové (kW) osy
- home-hero.webp, alert-hero.webp, health-hero.webp, device-pv.webp a device-wallbox.webp nahrazeny skutečnými obrázky (předchozí soubory byly buď neplatná binární data, nebo poškozený obsah)

## [0.7.3] - 2026-09-16

- opravena duplicita "LOCAL LOCAL" v logu Home Local rozhraní (CSS omylem připojovalo text "LOCAL" k popisku, který už "LOCAL" obsahoval)
- stavové odznaky "Online" / "Připojeno" na stránkách Zařízení a Nastavení nyní odrážejí skutečný stav spojení s Home Assistant/agentem, dříve byly natvrdo zobrazeny jako připojené i při výpadku
- okamžitá hodnota "Spotřeba domu" (dashboard a graf toku energie) se už nepočítá z energetického (kWh) čítače spotřeby domu, ale odvozuje se z aktuálního výkonu FVE, sítě a baterie ve stejné jednotce (kW) - odstraňuje nesmyslně vysoké hodnoty a "zaseklé" grafy s osou naškálovanou na tisíce
- doplněny chybějící obrázky na pozadí stránek Upozornění a Zdraví FVE (`alert-hero.webp`, `health-hero.webp`), které byly v CSS odkazované, ale nikdy nebyly do repozitáře nahrány - zatím jako dočasná kopie hlavní úvodní fotky, doporučeno nahradit vlastními obrázky

## [0.6.32] - 2026-08-15

- cloudový entitlement nyní korektně aplikuje i normální downgrade `SMART/PRO -> FREE`, takže lokální add-on nemůže po změně tarifu ponechat stará placená oprávnění
- doplněny regresní testy pro aktivní downgrade na FREE i fail-closed přechod na FREE při `payment_failed`
- aktuální ozáření se po západu Slunce vždy vynuluje podle výšky Slunce, a to i když fyzický Home Assistant senzor krátce drží starou kladnou hodnotu
- doplněny regresní testy pro noční odhad, stale fyzický senzor ozáření a normální denní měření
- aktualizována instalační a konfigurační dokumentace pro veřejný Home Assistant repozitář a aktuální FREE limity
- ruční konfigurace energetických entit je správně popsána jako volitelný přepis automatického mapování

## [0.6.31] - 2026-08-15

- opraven první restart nové instalace, který mohl zneplatnit právě vytvořený přístupový kód kvůli chybné detekci staré bezpečnostní migrace
- doplněny přesné, jednotkami kontrolované Alpha ESS aliasy pro aktuální výrobu, kumulativní výrobu, import/export sítě, spotřebu domu, SOC a napětí baterie
- automatické uložení konfigurace agenta zachovává `deviceId`, automatizace a další provisionované hodnoty
- Supervisor token předaný pouze procesovým prostředím se nikdy nezapisuje do persistentního `agent-config.json`
- doplněny regresní testy pro první restart, Alpha ESS mapování a bezpečné ukládání konfigurace agenta

## [0.6.30] - 2026-08-15

- zásadní release hardening lokálního add-onu: oddělené neprivilegované procesy webu a agenta, omezený lokální backend a bezpečnější Ingress/LAN hranice
- agent kontroluje čas telemetrie a backend rozlišuje čerstvé a zastaralé spojení, aby web nezobrazoval stará data jako online
- lokální historie, automatizace a příkazy jsou kontrolované také na backendu podle tarifu a typu instalace
- automatizace nad tarifní limit se nemažou; stav vykonávání a lock se zachovávají serverově
- cloudové příkazy a telemetrie jsou izolované při odpojení a opětovném propojení
- zálohy a persistentní soubory mají zpřísněná oprávnění a add-on při pádu kritického procesu ukončí celý runtime místo ponechání částečně funkčního stavu

## [0.6.27] - 2026-08-08

- vlastní Home Assistant nyní bezpečně předává do propojeného Solario Cloud aktuální `automation.*`, takže web může skutečné HA automatizace načíst a zobrazit ve volbě „Vybrat z local system“
- HA automatizace lze z webu bezpečně povolit nebo zakázat; cloud nemůže přes tento kanál volat libovolné služby Home Assistantu
- Solar Box raw Home Assistant entity do cloudu neposílá; ručně ovladatelná zařízení se předávají pouze tarifu PRO
- cloudový device token zůstává šifrovaný v add-onu a do prohlížeče se neposílá; do cloudu se předává pouze allowlist potřebných atributů
- cloudové příkazy se přijímají pouze při čerstvém spojení lokálního HA agenta a znovu procházejí lokálním allowlistem entit a akcí

## [0.6.26] - 2026-08-05

- požadavky Solario Local na `/api/ha/*` nyní vždy používají právě vybranou lokalitu, takže seznam existujících automatizací Home Assistantu nezůstane prázdný kvůli neshodě `siteId`
- výchozí lokalita vyřešená z účtu nebo seznamu lokalit se uloží ještě před prvním načtením Home Assistant entit
- zachována přísná izolace dat mezi lokalitami; explicitně zadané `siteId` se nikdy nepřepisuje

## [0.6.25] - 2026-08-03

- opraveno chybějící připojení `/api/passkeys` v backendu Solario Local, které způsobovalo hlášku „Zařízení se nepodařilo načíst“, nouzové zobrazení FREE 0/0 a nefunkční vytvoření párování
- CI nově přímo ověřuje, že passkey API je v hotovém add-on image skutečně namontované a bez relace vrací 401 místo 404
- správa přihlášených zařízení po aktualizaci načte skutečný tarif a limity Free 2, Smart 5 nebo Pro 8

## [0.6.24] - 2026-08-03

- nové přihlášení přes passkey chráněný Face ID, otiskem prstu nebo PINem zařízení v Solario Local i cloudovém webu
- nové zařízení se přidává přes jednorázové dvouminutové QR párování, které se generuje pouze lokálně v prohlížeči bez odeslání tokenu externí službě
- každé zařízení má vlastní credential, název, poslední aktivitu a samostatnou možnost přejmenování nebo okamžitého odebrání
- odebrané nebo při downgrade pozastavené zařízení ztrácí přístup okamžitě, bez čekání na vypršení relace
- tarifní limity důvěryhodných zařízení jsou Free 2, Smart 5 a Pro 8; zařízení nad limit se při downgrade nemažou, ale bezpečně pozastaví
- doplněna ochrana proti opakovanému použití challenge a párovacího tokenu, kontrola sign counteru, HTTPS originu a RP ID
- cloudové credentialy, párování a challenge jsou uloženy odděleně v PostgreSQL s transakčními zámky a integračními testy
- přístupový kód zůstává dostupný jako záložní a obnovovací způsob přihlášení

## [0.6.23] - 2026-08-03

- add-on automaticky vyhledá bezpečné zdrojové entity podle ID, názvu, jednotky, device_class a state_class; ručně nastavená platná entita má vždy přednost
- chybějící denní a měsíční energetické hodnoty se přesně počítají z kumulativních čítačů a Home Assistant Recorderu bez vytváření pomocníků
- používají se pouze matematicky jednoznačné vztahy; spotřeba domu, teplota, stav baterie a jiné hodnoty se při chybějících nutných vstupech neodhadují
- systémový monitoring rozlišuje ruční zdroj, automaticky nalezenou entitu, přesný výpočet a stav Nenalezeno včetně vzorce a použitých vstupů
- nové instalace již neobsahují pevná ID Alpha ESS ani Shelly; všechna pole entit jsou volitelné ruční přepisy automatické detekce

## [0.6.22] - 2026-08-03

- kompletní správce zařízení je nyní přímo v dashboardové záložce Zařízení; samostatná položka mezi Přehledem a Profilem byla odstraněna
- stará adresa `/devices` bezpečně přesměruje na dashboard, takže nevznikají dvě odlišná místa pro stejnou funkci
- cookie lišta nabízí přijmout vše, odmítnout volitelné kategorie i vlastní výběr analytických a marketingových cookies
- souhlas je verzovaný, validovaný, okamžitě se promítá do profilu a při odvolání maže známá volitelná data z cookies i webového úložiště

## [0.6.21] - 2026-08-03

- automatické denní zálohy PostgreSQL, persistentních dat a konfigurace s uchováním dvou nejnovějších archivů
- tři bezpečné režimy přidání zařízení: Home Assistant, editor a YAML/JSON import
- předpověď výroby pro dnešní den zůstává stabilní po celý pražský kalendářní den

## [0.6.12] - 2026-07-29

- cloudový dashboard načítá propojení zařízení z PostgreSQL, takže po restartu backendu nezůstane chybně na obrazovce „Čeká se na spárování“
- partnerské SMART/PRO zařízení při ověření obnovuje trvalý stav online a jeho živá měření se ukládají do cloudové historie
- stav propojení se na dashboardu automaticky kontroluje každých pět sekund bez ručního obnovení stránky
- cloudový web i add-on mají responzivní hlavičky, navigaci, karty, modální okna, formuláře a párovací obrazovku pro mobil, tablet i notebook
- stránky jsou načítané po částech, takže úvodní JavaScript klesl přibližně ze 760–790 kB na 233 kB
- doplněna přísnější Content Security Policy a ověřeno 0 známých zranitelností ve všech produkčních balíčcích

## [0.6.11] - 2026-07-29

- nový jednorázový SMART/PRO kód může bezpečně znovu aktivovat již známý Solar Box nebo změnit jeho tarif bez vytvoření duplicitního účtu či lokality
- předchozí partnerský token stejné instalace se při úspěšné reaktivaci atomicky zneplatní; každý jednotlivý kód zůstává použitelný právě jednou
- opraveno odmítnutí `409`, které blokovalo nový kód u instalace aktivované starším partnerským kódem

## [0.6.10] - 2026-07-29

- vydávání jednorázových SMART/PRO kódů je dostupné pouze z produkčního Linux backend kontejneru přes šifrované SSH, nikoli přes webové API
- kód se po prvním úspěšném uplatnění definitivně spotřebuje a nelze jej znovu použít ani ve stejné instalaci
- plaintext kódu se nezapisuje do databáze, URL ani aplikačních logů; PostgreSQL uchovává jen HMAC otisk a auditní stav spotřebování

## [0.6.9] - 2026-07-29

- Solar Box po výběru placeného tarifu zobrazí přímo v informačním dialogu pole pro dlouhý jednorázový aktivační kód
- partnerské kódy nově aktivují tarif SMART i PRO podle tarifu zvoleného při jejich vydání
- vydání dalšího partnerského kódu je možné po 30 minutách místo po sedmi dnech
- stávající jednorázové PRO kódy zůstávají platné a bezpečně uložené pouze jako HMAC otisk

## [0.6.8] - 2026-07-28

- partnerská PRO aktivace nyní bezpečně přenese otisk lokálního přístupového kódu a vytvoří odpovídající cloudový účet
- po propojení se lze na `solario.cloud` přihlásit stejným přístupovým kódem jako do Solario Local
- již spotřebovaný PRO kód lze pro stejnou instalaci idempotentně dokončit bez vydání dalšího kódu
- profil propojené instalace nabízí opravu webového přihlášení původním PRO kódem bez nutnosti odpojovat cloud
- cloud při aktivaci vytvoří lokalitu, zařízení, celoživotní PRO předplatné a převezme lokální nastavení, mapování i historii

## [0.6.7] - 2026-07-28

- lokální účet se nově zobrazuje jako „Uživatel“ / „User“ místo technického označení „Administrator“
- existující instalace se starým označením se při načtení bezpečně normalizují bez změny interních oprávnění
- jednorázový partnerský PRO kód používá existující chráněnou aktivaci s uložením pouze kryptografického otisku

## [0.6.6] - 2026-07-28

- uživatelé se Solar Boxem mají spravované tarify; samoobslužná změna nebo zrušení předplatného je blokované v rozhraní i backendu
- editor, import a vlastní změny automatizací jsou pro Solar Box vypnuté, zatímco správcem připravené automatizace zůstávají aktivní pouze ke čtení
- požadavek na novou automatizaci lze odeslat správci fotovoltaiky e-mailem přímo z portálu
- cloud přebírá typ instalace z add-onu a používá stejné omezení tarifů a automatizací
- cloudový web má přepínání češtiny a angličtiny, sjednocené tarify, opravené texty cookies a postup při zapomenutém kódu
- doplněny serverové kontroly konzistence, testy zásad Solar Boxu a bezpečnostní audity produkčních závislostí

## [0.6.5] - 2026-07-26

- po prvním přihlášení je povinný jednorázový výběr mezi Solario Solar Boxem a vlastním Home Assistantem
- typ instalace se trvale ukládá pro danou lokalitu v add-onu a je viditelný v profilu; vzhled i funkce obou variant zůstávají stejné
- opraven závod při obnově relace, který mohl při přímém otevření přes Home Assistant předčasně zobrazit přihlášení
- doplněny anglické překlady průvodce, profilu, cookies, dashboardu a stránky Home Assistant automatizací včetně dynamických časů

