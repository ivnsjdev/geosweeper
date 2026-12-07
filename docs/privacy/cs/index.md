# Zásady ochrany osobních údajů pro GeoSweeper

**Datum účinnosti:** 7. prosince 2026

**Poslední aktualizace:** 8. prosince 2026

## Krátká verze

GeoSweeper neshromažďuje, nepřenáší, neprodává ani nesdílí žádné osobní údaje. Každá
hrací plocha, kterou hrajete, každé nastavení, které zvolíte, a každá země, kterou jste
dohráli, jsou uloženy pouze ve vašem zařízení. Nic se nám neodesílá a vůbec není potřeba
zakládat žádný účet. GeoSweeper se k čemukoli připojuje jen ve třech případech: když
StoreKit komunikuje s Apple při nákupu nebo jeho obnovení, při kontrole App Storu jednou
denně, zda existuje novější verze GeoSweeper, a když záměrně otevřete stránky z odkazu v
aplikaci (tento web, App Store nebo vlastní právní stránky Apple). Všechny tři případy
jsou popsány níže a žádný z nich nepřenáší váš postup ani žádný váš identifikátor. Dvě
připomenutí, která GeoSweeper může poslat, se plánují ve vašem zařízení a nikdy
neprocházejí přes server.

## Kdo jsme

GeoSweeper vyvíjí Ivan Cayabyab. Dotazy k těmto zásadám nebo k aplikaci můžete posílat
na ivnsjdev@gmail.com.

## Co aplikace ukládá a kde

Vše níže uvedené je uloženo pouze ve vašem zařízení, na jednom ze tří míst:
`UserDefaults` (malé hodnoty nastavení), soubory JSON ve vlastní složce Application
Support aplikace nebo místní databáze SQLite.

| Co | Hlavní úložiště | Automaticky odesíláno nám? |
|---|---|---|
| Nastavení zobrazení — motiv hrací plochy, neonová barva, efekt výbuchu, zvuk výbuchu, projekce mapy (glóbus nebo plochá), obtížnost mapy (Normal nebo Expert), obtížnost Infinite Tower (Normal nebo Expert), zvuk a haptika zap./vyp. | `UserDefaults` | Ne |
| Jazyk zvolený v aplikaci | `UserDefaults` | Ne |
| Režim, který jste naposledy hráli, a které uvítací obrazovky a obrazovky s pravidly hry jste již viděli | `UserDefaults` | Ne |
| Země, kterou jste naposledy začali na každé mapě, aby vás k ní zkratka **Continue** mohla vrátit | `UserDefaults` | Ne |
| Velikost hrací plochy a obtížnost, které jste naposledy zvolili v režimu Classic | `UserDefaults` | Ne |
| Postup v Reverse Minesweeper — které hlavolamy jste otevřeli, které jste vyřešili a který jste otevřeli naposledy | `UserDefaults` | Ne |
| Evidence žádostí o hodnocení — data, kdy GeoSweeper požádal iOS o zobrazení systémového okna hodnocení, a který milník vyvolal to poslední | `UserDefaults` | Ne |
| Evidence kontroly aktualizací — kdy GeoSweeper naposledy kontroloval App Store, nejnovější číslo verze, které tam viděl, a které oznámení o aktualizaci jste již viděli nebo skryli | `UserDefaults` | Ne |
| Počítadla zkušební verze — kolik z vašich 5 bezplatných zemí na mapě a 5 bezplatných her Classic jste využili | `UserDefaults` | Ne |
| Výsledky pro jednotlivé země — výhry, prohry, nejlepší čas a kdy jste zemi odemkli, pro každou zemi, kterou jste hráli, vedené zvlášť pro každou mapu | Dva soubory JSON ve složce Application Support aplikace: `progress.json` pro Expert a `progress-normal.json` pro Normal | Ne |
| Historie režimu Classic — velikost hrací plochy, obtížnost, počet min, čas a výhra či prohra každé dokončené hry Classic | Soubor JSON (`Classic/history.json`) ve složce Application Support aplikace | Ne |
| Postup v Infinite Tower — dosažená řada, uložený výřez zobrazení a dokončené řady, vedené zvlášť pro každou věž | Dvě místní databáze SQLite: `Tower/world.sqlite` pro Expert a `Tower/world-normal.sqlite` pro Normal | Ne |
| Připomenutí, která jste povolili — dvě naplánovaná oznámení popsaná níže | Vlastní plánovač oznámení systému iOS ve vašem zařízení | Ne |

Nic z toho se nikomu nepřenáší, neprodává ani nesdílí, ani nám. Vlastní provoz StoreKit,
kontrola aktualizací a externí odkazy, na které klepnete (vše popsáno níže), nic z toho
nepřenášejí. Záloha zařízení iOS může tyto soubory obsahovat jako součást zálohy
aplikace jako celku — tuto zálohu spouštíte vy nebo iOS, nikdy GeoSweeper, a zůstává
tam, kam ji pošlete (iCloud nebo váš počítač), ne u nás.

## Žádný účet, žádné přihlášení, žádný cloud

GeoSweeper nikdy nežádá jméno, e-mailovou adresu, telefonní číslo, datum narození ani
žádné jiné identifikační údaje — není se k čemu přihlašovat, protože žádný účet
neexistuje. Váš postup se nesynchronizuje přes iCloud, CloudKit ani žádnou jinou službu:
existuje jen v zařízení, na kterém hrajete. Zahrajte si stejnou zemi na druhém zařízení
a začne tam od začátku, protože nikde neexistuje kopie na serveru, ze které by se dalo
synchronizovat.

## Co se záměrně neukládá

Hrací plocha, kterou právě rozehráváte — každé odkryté políčko, každá umístěná vlajka —
je uchovávána jen v paměti, dokud hrajete. To platí na mapě (Normal nebo Expert), v
režimu Classic a v Reverse Minesweeper, kde se miny, které jste umístili na nevyřešený
hlavolam, neukládají. Zavřete aplikaci uprostřed hry a tato hrací plocha zmizí; nikdy se
nezapisuje na disk a neexistuje žádné automatické ukládání, ze kterého by šlo
nedokončenou hru obnovit. Pouze *dokončená* hra (výhra nebo prohra) aktualizuje výsledky
pro zemi nebo historii Classic a pouze vyřešený hlavolam označí hlavolam Reverse
Minesweeper jako vyřešený. Infinite Tower je záměrně jedinou výjimkou: řada, na které
jste, se ukládá po každém tahu, jak je popsáno výše.

## Jediná věc, která zní, jako by nebyla místní

Při prvním spuštění aplikace se mapa otevře u vaší vlastní země — přímo na ní nebo na
malé zemi poblíž, aby první hra byla krátká. Vychází to z **nastavení oblasti** vašeho
zařízení (země spojené s vaším jazykem a místním nastavením, téže, kterou iOS používá k
výběru klávesnice a kalendáře) — ne z GPS, Wi-Fi ani z jakékoli jiné formy sledování
polohy. GeoSweeper nežádá o přístup k poloze a nemohl by číst vaše souřadnice, ani kdyby
chtěl.

## Připomenutí

Na uvítací obrazovce při prvním otevření GeoSweeper se iOS zeptá, zda vám aplikace smí
posílat oznámení. Je to jediný okamžik, kdy se GeoSweeper ptá, a můžete odmítnout;
aplikace funguje úplně stejně v obou případech. Pokud oznámení povolíte, GeoSweeper
naplánuje nejvýše dvě připomenutí: jedno tři dny po posledním otevření aplikace a jedno
sedm dní poté, každé doručené v 19:00 vašeho místního času. Pokaždé, když aplikaci
otevřete, se obě odloží, takže kdo dál hraje, žádné z nich nikdy neuvidí, a po druhém už
žádná další nepřijdou.

Připomenutí jsou místní oznámení: naplánuje je ve vašem zařízení samotný iOS, neposílají
se ze serveru a GeoSweeper nemá žádnou službu push oznámení, žádný token zařízení a
žádný způsob, jak vám cokoli poslat mimo aplikaci. Jejich text je pevný — krátká
pozvánka zpět na mapu — a neobsahuje žádné údaje o postupu ani nic propagačního. Kdykoli
je můžete vypnout v **Settings → Notifications → GeoSweeper** ve svém zařízení; aplikace
se už znovu nezeptá.

## Kontrola aktualizací

Nejvýše jednou denně, když otevřete GeoSweeper, se aplikace zeptá veřejné vyhledávací
služby App Storu od Apple (`itunes.apple.com/lookup`), která verze GeoSweeper je
aktuálně v App Storu. Požadavek obsahuje pouze vlastní identifikátor GeoSweeper v App
Storu, který je stejný pro všechny — žádný účet, žádný identifikátor zařízení, žádný
postup a nic o tom, jak hrajete. Odpovědí je číslo verze. Pokud je novější než verze,
kterou používáte, objeví se na tlačítku Settings tečka a v Settings oznámení s odkazem
na stránku aplikace v App Storu. Číslo verze se uchovává ve vašem zařízení, aby oznámení
mohlo po aktualizaci samo zmizet.

Stejně jako u každého požadavku na internetu vidí server Apple při odpovědi IP adresu
vašeho zařízení. Tu zpracovává Apple podle [Zásad ochrany osobních údajů společnosti
Apple](https://www.apple.com/legal/privacy/), ne my: GeoSweeper vaši IP adresu nikdy
nedostává a nemáme žádný server, na který by požadavek mohl dorazit. Pokud kontrola
selže, například proto, že jste offline, nic se nestane a aplikace to zkusí znovu
později.

## Oprávnění

Jediné oprávnění, o které GeoSweeper kdy žádá, je posílání oznámení, a to pro dvě výše
popsaná připomenutí. Nikdy nežádá o přístup k fotoaparátu, knihovně fotek, mikrofonu,
poloze, kontaktům, kalendáři, zdravotním údajům ani údajům o pohybu. To odpovídá souboru
`Info.plist` aplikace: není v něm jediná položka s popisem použití, protože oprávnění k
oznámením žádnou nevyžaduje.

## Nákupy

GeoSweeper lze stáhnout zdarma a každý z jeho čtyř režimů má vlastní bezplatnou zkušební
verzi. Vašich prvních 5 zemí — na kterékoli mapě, z jakékoli úrovně, včetně Beginner —
můžete hrát zdarma, a jakmile zemi jednou zahrajete, zůstane navždy znovu hratelná, na
obou mapách, i po vyčerpání této zkušební verze. Režim Classic vám stejným způsobem dává
5 her zdarma. Infinite Tower je zdarma do řady 5, na věži Normal i na věži Expert.
Reverse Minesweeper vám umožní zdarma otevřít 2 různé hlavolamy a každý otevřený
hlavolam zůstane navždy znovu hratelný. Za těmito hranicemi existují čtyři nezávislé
nákupy a jeden balíček, všechny jednorázové, nespotřební, nabízené přes StoreKit od
Apple a zpracovávané výhradně společností Apple:

- **All Countries** — trvale odemkne všech 204 zemí na mapě Normal i na mapě Expert.
- **Classic Lifetime** — trvale odemkne neomezené hry Classic, jakmile vyčerpáte svých
  5 bezplatných.
- **Infinite Tower Lifetime** — trvale odemkne stoupání nad řadu 5 na obou věžích.
- **Unlock Reverse** — trvale odemkne hlavolam Reverse Minesweeper pro každou zemi.
- **Unlock Everything** — jediný nákup, který najednou poskytne všechny čtyři výše
  uvedené. Nabízí se jen tehdy, když nevlastníte žádný z těchto čtyř.

Žádný z nich se neobnovuje a GeoSweeper nenabízí žádné předplatné jakéhokoli druhu.

Každou platbu zpracovává Apple, nikoli GeoSweeper. Žádné číslo karty, fakturační adresa
ani přihlašovací údaje k Apple Account nejsou pro nás nikdy viditelné — StoreKit sdělí
aplikaci jen to, co potřebuje k zobrazení nákupní obrazovky a udělení přístupu: cenu k
zobrazení a to, zda každou položku aktuálně vlastníte. Tyto odpovědi zůstávají ve vašem
zařízení; GeoSweeper neprovozuje vlastní nákupní server a nemá je kam poslat. Obnovení
nákupů požádá Apple o opětovné potvrzení, co vlastní váš Apple Account, a odpověď
použije místně — nevytváří ani nepřenáší žádný nový záznam.

Viz také dokumenty Apple [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) a [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), kterými se
řídí samotný nákup.

## Komunikace s podporou

Pokud napíšete na ivnsjdev@gmail.com, obdržíme vaši e-mailovou adresu, cokoli napíšete,
a jakoukoli přílohu, kterou se rozhodnete přidat. Používáme to pouze k tomu, abychom vám
odpověděli a vyřešili problém, kvůli kterému píšete — naším právním základem je náš
oprávněný zájem odpovídat lidem, kteří nás kontaktují. Tato schránka je běžný účet
Gmail, který zpracovává Google LLC podle [Zásad ochrany osobních údajů společnosti
Google](https://policies.google.com/privacy), a je hostována na infrastruktuře, která se
může nacházet mimo vaši zemi, a proto je tento přenos zde uveden. E-maily podpory
uchováváme nejvýše 24 měsíců a poté je mažeme; kdykoli můžete požádat o dřívější smazání
konkrétního e-mailu napsáním na stejnou adresu.

## Externí odkazy

Nákupní obrazovky GeoSweeper odkazují na zásady ochrany osobních údajů tohoto webu a na
Standard EULA od Apple. Settings může odkazovat na stránku pro napsání recenze v App
Storu a, když je k dispozici aktualizace, na stránku GeoSweeper v App Storu. K žádnému z
těchto odkazů se nepřipojují žádná uživatelská data ani identifikátor specifický pro
aplikaci — jde o prosté adresy URL, stejné pro všechny.

## Není o co hrát

GeoSweeper nemá žádnou měnu v aplikaci, žádnou kořist, žádná slosování o ceny a žádnou
funkci, kde by se o výsledek hrálo nebo sázelo. Každý nákup je pevná, předem uvedená
cena za trvalý přístup k obsahu; nic nelze vyhrát, prohrát ani prosázet.

## Co NEDĚLÁME

- Žádná analytika, hlášení pádů ani telemetrie jakéhokoli druhu
- Žádné reklamy, reklamní sítě ani reklamní identifikátory
- Žádné sledování napříč aplikacemi či weby a žádní zprostředkovatelé dat
- Žádné účty, žádné přihlašování, žádná hesla
- Žádný server push oznámení — dvě připomenutí se plánují ve vašem zařízení
- Žádný fotoaparát, knihovna fotek, mikrofon, kontakty, přesná ani přibližná poloha, ani
  zdravotní údaje
- Žádné trénování modelů strojového učení na vašich datech
- Žádné SDK třetích stran jakéhokoli druhu — jediný kód v této aplikaci je náš vlastní

To odpovídá označení **Data Not Collected (údaje nejsou shromažďovány)**, které GeoSweeper
nese v App Storu.

## Uchovávání a mazání

Smazáním aplikace se smažou všechny soubory, které ve vašem zařízení uložila —
nastavení, vaše výsledky pro jednotlivé země na obou mapách, historie Classic, postup v
Reverse Minesweeper a obě stoupání v Infinite Tower — a zruší se všechna dosud
naplánovaná připomenutí, okamžitě a úplně, protože nikdy neexistovala kopie na serveru,
kterou bychom mohli uchovávat nebo mazat na naší straně. Záloha zařízení na iCloudu
vytvořená před smazáním může stále obsahovat kopii; tato záloha je zcela pod vaší
kontrolou přes **Settings → your name → iCloud → Manage Account Storage** ve vašem
zařízení. E-maily podpory se uchovávají a mažou zvlášť, jak je popsáno výše.

## Vaše práva

Protože GeoSweeper neuchovává žádnou kopii vašich dat z aplikace, práva na přístup,
opravu, export a výmaz, která popisují GDPR, britské GDPR a CCPA/CPRA, uplatňujete již
přímo, ve svém vlastním zařízení — není zde žádný záznam, který bychom za vás mohli
poskytnout nebo vymazat. Jediné místo, kde něco skutečně uchováváme, je e-mail, který
jste nám poslali na podporu, a kdykoli můžete požádat o jeho zobrazení, opravu nebo
smazání napsáním na ivnsjdev@gmail.com. Osobní údaje neprodáváme ani nesdílíme pro účely
behaviorální reklamy napříč kontexty a nikdy jsme to nedělali. Pokud se domníváte, že
jsme s vašimi údaji nakládali nesprávně, máte právo podat stížnost u místního úřadu pro
ochranu osobních údajů.

## Děti

GeoSweeper má věkové hodnocení vhodné pro širokou veřejnost a není určen speciálně
dětem. Vědomě neshromažďujeme osobní údaje od nikoho, včetně dětí mladších 13 let, a v
aplikaci není nic, co by to umožňovalo — žádný chat, žádné sdílení, žádná sociální
funkce, žádná reklama a žádný účet, přes který by se třetí strana mohla k dítěti dostat.

## Změny těchto zásad

Pokud se tyto zásady změní, změní se spolu s nimi i datum nahoře a podstatná změna v
tom, co GeoSweeper dělá s daty, bude také uvedena v poznámkách k vydání dané
aktualizace.

Aktualizace ze 7. prosince 2026 přidává dvě volitelná připomenutí a kontrolu aktualizací
jednou denně a pokrývá Reverse Minesweeper, věže Normal a Expert a balíček Unlock
Everything.

## Kontakt

ivnsjdev@gmail.com
