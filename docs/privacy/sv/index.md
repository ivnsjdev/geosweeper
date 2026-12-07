# Integritetspolicy för GeoSweeper

**Gäller från:** 7 december 2026

**Senast uppdaterad:** 8 december 2026

## Kortversionen

GeoSweeper samlar inte in, överför, säljer eller delar någon personlig information.
Varje bräde du spelar, varje inställning du väljer och varje land du har klarat lagras
enbart på din enhet. Ingenting skickas till oss, och det finns inget konto att skapa
över huvud taget. GeoSweeper ansluter bara till något i tre fall: StoreKit som pratar
med Apple när du gör eller återställer ett köp, en kontroll en gång om dagen mot App
Store efter en nyare version av GeoSweeper, och sidor du medvetet öppnar via en länk i
appen (den här webbplatsen, App Store eller Apples egna juridiska sidor). Alla tre
beskrivs nedan, och inget av dem för med sig dina framsteg eller någon identifierare för
dig. De två påminnelser som GeoSweeper kan skicka schemaläggs på din enhet och passerar
aldrig via en server.

## Vilka vi är

GeoSweeper utvecklas av Ivan Cayabyab. Frågor om denna policy eller appen kan skickas
till ivnsjdev@gmail.com.

## Vad appen lagrar, och var

Allt nedan finns enbart på din enhet, på ett av tre ställen: `UserDefaults` (små
inställningsvärden), JSON-filer i appens egen Application Support-mapp, eller lokala
SQLite-databaser.

| Vad | Primär lagring | Skickas automatiskt till oss? |
|---|---|---|
| Visningsinställningar — brädtema, neonfärg, explosionseffekt, smällljud, kartprojektion (glob eller platt), kartans svårighetsgrad (Normal eller Expert), svårighetsgrad för Infinite Tower (Normal eller Expert), ljud och haptik på/av | `UserDefaults` | Nej |
| Språk du har valt i appen | `UserDefaults` | Nej |
| Läget du senast spelade, och vilka välkomst- och instruktionsskärmar du redan har sett | `UserDefaults` | Nej |
| Landet du senast startade på varje karta, så att genvägen **Continue** kan ta dig tillbaka dit | `UserDefaults` | Nej |
| Brädstorleken och svårighetsgraden du senast valde i Classic-läget | `UserDefaults` | Nej |
| Framsteg i Reverse Minesweeper — vilka pussel du har öppnat, vilka du har löst, och det du öppnade senast | `UserDefaults` | Nej |
| Bokföring för betygsförfrågan — datumen då GeoSweeper har bett iOS visa den inbyggda betygsrutan, och vilken milstolpe som utlöste den senaste | `UserDefaults` | Nej |
| Bokföring för uppdateringskontrollen — när GeoSweeper senast kontrollerade App Store, det nyaste versionsnumret den såg där, och vilket uppdateringsmeddelande du redan har sett eller dolt | `UserDefaults` | Nej |
| Räknare för gratisprovet — hur många av dina 5 gratis kartländer och 5 gratis Classic-spel du har använt | `UserDefaults` | Nej |
| Rekord per land — vinster, förluster, bästa tid, och när du låste upp det, för varje land du har spelat, sparat separat för varje karta | Två JSON-filer i appens Application Support-mapp: `progress.json` för Expert och `progress-normal.json` för Normal | Nej |
| Classic-lägeshistorik — brädstorlek, svårighetsgrad, minantal, tid, och vinst eller förlust för varje avslutat Classic-spel | En JSON-fil (`Classic/history.json`) i appens Application Support-mapp | Nej |
| Infinite Tower-framsteg — raden du har nått, din sparade vy, och vilka rader du har klarat, sparat separat för varje torn | Två lokala SQLite-databaser: `Tower/world.sqlite` för Expert och `Tower/world-normal.sqlite` för Normal | Nej |
| Påminnelser du har tillåtit — de två schemalagda notiserna som beskrivs nedan | iOS egen notisschemaläggare, på din enhet | Nej |

Inget av detta överförs, säljs eller delas med någon, inte heller med oss. StoreKits
egen trafik, uppdateringskontrollen och de externa länkar du trycker på (alla nedan) för
inte med sig något av detta. En säkerhetskopia av iOS-enheten kan innehålla dessa filer
som en del av att hela appen säkerhetskopieras — den säkerhetskopian initieras av dig
eller av iOS, aldrig av GeoSweeper, och den hamnar där du skickar den (iCloud eller din
dator), inte hos oss.

## Inget konto, ingen inloggning, inget moln

GeoSweeper ber aldrig om ett namn, en e-postadress, ett telefonnummer, ett födelsedatum
eller någon annan identifierande information — det finns inget att logga in med,
eftersom det inte finns något konto. Dina framsteg synkroniseras inte via iCloud,
CloudKit eller någon annan tjänst: de finns enbart på enheten du spelar på. Spela samma
land på en annan enhet, och det börjar om där, eftersom det inte finns någon serverkopia
någonstans att synkronisera från.

## Sådant som medvetet inte sparas

Brädet du håller på med — varje ruta du har öppnat, varje flagga du har placerat — finns
bara i minnet medan du spelar. Detta gäller på kartan (Normal eller Expert), i
Classic-läget och i Reverse Minesweeper, där minorna du har placerat på ett olöst pussel
inte sparas. Stäng appen mitt i ett spel och det brädet är borta; det skrivs aldrig till
disk, och det finns ingen autosparfunktion att återuppta ett oavslutat bräde från. Bara
ett *avslutat* spel (en vinst eller en förlust) uppdaterar rekordet per land eller
Classic-historiken, och bara ett löst pussel markerar ett Reverse Minesweeper-pussel som
löst. Infinite Tower är det enda undantaget, med avsikt: raden du är på sparas efter
varje drag, som beskrivs ovan.

## Det enda som låter som det inte är lokalt

Första gången du startar appen öppnas kartan nära ditt eget land — på det, eller på ett
litet land i närheten, så att det första brädet går snabbt. Det kommer från enhetens
**regioninställning** (landet kopplat till ditt språk och din lokal, samma som iOS
använder för att välja tangentbord och kalender) — inte från GPS, Wi-Fi eller någon
annan form av platsspårning. GeoSweeper begär ingen platsåtkomst och skulle inte kunna
läsa dina koordinater ens om appen ville.

## Påminnelser

På välkomstskärmen första gången du öppnar GeoSweeper frågar iOS om appen får skicka
notiser till dig. Det är den enda gången GeoSweeper frågar, och du kan säga nej; appen
fungerar exakt likadant oavsett. Om du tillåter dem schemalägger GeoSweeper högst två
påminnelser: en tre dagar efter att du senast öppnade appen, och en sju dagar efter, var
och en levererad kl. 19.00 lokal tid. Varje gång du öppnar appen skjuts båda upp, så den
som fortsätter spela ser aldrig någon av dem, och efter den andra kommer inga fler.

Påminnelserna är lokala notiser: de schemaläggs på din enhet av iOS själv, skickas inte
från en server, och GeoSweeper har ingen tjänst för push-notiser, ingen enhetstoken och
inget sätt att skicka dig något utifrån appen. Texten är fast — en kort inbjudan
tillbaka till kartan — och innehåller inga framstegssiffror och inget reklaminnehåll. Du
kan när som helst stänga av dem i **Settings → Notifications → GeoSweeper** på din
enhet; appen frågar inte igen.

## Kontroll av uppdateringar

Högst en gång om dagen, när du öppnar GeoSweeper, frågar appen Apples offentliga
uppslagstjänst för App Store (`itunes.apple.com/lookup`) vilken version av GeoSweeper
som för närvarande finns på App Store. Förfrågan innehåller bara GeoSweepers eget App
Store-ID, som är detsamma för alla — inget konto, ingen enhetsidentifierare, inga
framsteg och ingenting om hur du spelar. Svaret är ett versionsnummer. Om det är nyare
än det du kör visas en prick på Settings-knappen, och ett meddelande i Settings erbjuder
en länk till appens sida på App Store. Versionsnumret sparas på din enhet, så att
meddelandet kan försvinna av sig självt när du har uppdaterat.

Som med alla förfrågningar på internet ser Apples server enhetens IP-adress när den
svarar. Den hanteras av Apple enligt [Apples
integritetspolicy](https://www.apple.com/legal/privacy/), inte av oss: GeoSweeper tar
aldrig emot din IP-adress, och vi har ingen server som förfrågan skulle kunna nå. Om
kontrollen misslyckas, till exempel för att du är offline, händer ingenting och appen
försöker igen senare.

## Behörigheter

Den enda behörighet GeoSweeper någonsin ber om är att skicka notiser, för de två
påminnelserna som beskrivs ovan. Appen ber aldrig om kameran, fotobiblioteket,
mikrofonen, plats, kontakter, kalender, hälsodata eller rörelsedata. Detta stämmer med
appens `Info.plist`: det finns inte en enda användningsbeskrivning i den, eftersom
notisbehörighet inte kräver någon.

## Köp

GeoSweeper är gratis att ladda ner, och vart och ett av dess fyra lägen har sin egen
gratis provperiod. Dina första 5 länder — på vilken av kartorna som helst, vilken nivå
som helst, Beginner inräknat — är gratis att spela, och när du väl har spelat ett land
förblir det spelbart för gott, på båda kartorna, även efter att den provperioden är
förbrukad. Classic-läget ger dig 5 gratis spel på samma sätt. Infinite Tower är gratis
upp till rad 5, på Normal-tornet såväl som på Expert-tornet. Reverse Minesweeper låter
dig öppna 2 olika pussel gratis, och varje pussel du har öppnat förblir spelbart för
gott. Utöver dessa gränser finns det fyra oberoende köp och ett paket, alla engångsköp,
icke-förbrukningsbara, erbjudna genom Apples StoreKit och hanterade helt av Apple:

- **All Countries** — låser permanent upp alla 204 länder på både Normal- och
  Expert-kartan.
- **Classic Lifetime** — låser permanent upp obegränsade Classic-spel när dina 5 gratis
  är förbrukade.
- **Infinite Tower Lifetime** — låser permanent upp klättring förbi rad 5 i båda
  tornen.
- **Unlock Reverse** — låser permanent upp ett Reverse Minesweeper-pussel för varje
  land.
- **Unlock Everything** — ett enda köp som ger alla fyra ovanstående på en gång. Det
  erbjuds bara så länge du inte äger något av de fyra.

Inget av dessa förnyas, och GeoSweeper erbjuder ingen prenumeration av något slag.

Apple, inte GeoSweeper, hanterar varje betalning. Inget kortnummer, ingen
faktureringsadress eller Apple-kontouppgift är någonsin synlig för oss — StoreKit talar
bara om för appen vad den behöver för att visa en betalvägg och ge åtkomst: priset som
ska visas, och om du för närvarande äger respektive artikel. De svaren stannar på din enhet;
GeoSweeper driver ingen egen köpserver och har ingenstans att skicka dem. Att återställa
köp ber Apple bekräfta igen vad ditt Apple-konto äger och tillämpar svaret lokalt — det
skapar eller överför ingen ny post.

Se även Apples [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) och [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), som reglerar
själva köpet.

## Supportkommunikation

Om du mejlar ivnsjdev@gmail.com tar vi emot din e-postadress, det du skriver, och
eventuella bilagor du väljer att lägga till. Vi använder det bara för att svara dig och
åtgärda problemet du skrev om — vår rättsliga grund är vårt berättigade intresse av att
svara personer som kontaktar oss. Den brevlådan är ett vanligt Gmail-konto, hanterat av
Google LLC enligt [Googles integritetspolicy](https://policies.google.com/privacy), och
hostat på infrastruktur som kan vara belägen utanför ditt eget land, vilket är skälet till
att den överföringen anges här. Vi sparar supportmejl i upp till 24 månader och raderar dem
sedan; du kan när som helst be oss radera ett specifikt mejl tidigare genom att skriva
till samma adress.

## Externa länkar

GeoSweepers betalväggar länkar till den här webbplatsens egen integritetspolicy och till
Apples Standard EULA. Settings kan länka till App Stores sida för att skriva en
recension och, när en uppdatering finns tillgänglig, till GeoSweepers sida på App Store.
Ingen användardata eller appspecifik identifierare bifogas någon av dessa länkar — de är
vanliga webbadresser, samma för alla.

## Inget att satsa

GeoSweeper har ingen spelvaluta, ingen loot, inga prisdragningar och ingen funktion där
ett utfall satsas eller vadslås om. Varje köp är ett fast, angivet pris för permanent
åtkomst till innehåll; ingenting kan vinnas, förloras eller spelas bort.

## Det vi INTE gör

- Ingen analys, kraschrapportering eller telemetri av något slag
- Ingen reklam, inga annonsnätverk och inga reklamidentifierare
- Ingen spårning mellan appar eller webbplatser, och inga datamäklare
- Inga konton, ingen inloggning, inga lösenord
- Ingen server för push-notiser — de två påminnelserna schemaläggs på din enhet
- Ingen kamera, inget fotobibliotek, ingen mikrofon, inga kontakter, ingen exakt eller
  ungefärlig plats, och ingen hälsodata
- Ingen träning av maskininlärningsmodeller på dina data
- Inga tredjeparts-SDK:er av något slag — den enda koden i appen är vår egen

Detta stämmer med etiketten **Data Not Collected (data samlas inte in)** som GeoSweeper
har på App Store.

## Bevarande och radering

Att radera appen raderar varje fil den lagrat på din enhet — inställningar, ditt rekord
per land på båda kartorna, Classic-historiken, framstegen i Reverse Minesweeper och båda
klättringarna i Infinite Tower — och avbryter alla påminnelser som fortfarande är
schemalagda, omedelbart och fullständigt, eftersom det aldrig fanns en serverkopia för
oss att behålla eller radera på vår sida. En iCloud-säkerhetskopia av enheten som gjorts
före raderingen kan fortfarande innehålla en kopia; den säkerhetskopian står helt under
din kontroll via **Settings → your name → iCloud → Manage Account Storage** på din
enhet. Supportmejl sparas och raderas separat, som beskrivits ovan.

## Dina rättigheter

Eftersom GeoSweeper inte behåller någon kopia av dina data i appen är de rättigheter
till åtkomst, rättelse, export och radering som GDPR, UK GDPR och CCPA/CPRA beskriver
sådana du redan utövar direkt, på din egen enhet — det finns ingen uppgift här som vi
kan tillhandahålla eller radera å dina vägnar. Den enda plats vi faktiskt behåller något
är ett supportmejl du har skickat oss, och du kan när som helst be att få se, rätta
eller radera det genom att skriva till ivnsjdev@gmail.com. Vi säljer eller delar inte
personuppgifter för beteendebaserad annonsering över olika sammanhang, och har aldrig
gjort det. Om du anser att vi har hanterat dina uppgifter felaktigt har du rätt att
lämna in ett klagomål till din lokala tillsynsmyndighet för dataskydd.

## Barn

GeoSweeper har en åldersgräns lämplig för en allmän publik och riktar sig inte specifikt
till barn. Vi samlar inte medvetet in personlig information från någon, inklusive barn
under 13 år, och det finns inget i appen som skulle kunna göra det — ingen chatt, ingen
delning, ingen social funktion, ingen reklam, och inget konto för en tredje part att nå
ett barn genom.

## Ändringar av denna policy

Om denna policy ändras kommer datumet högst upp att ändras med den, och en väsentlig
ändring av vad GeoSweeper gör med data kommer också att noteras i den uppdateringens
versionsnoteringar.

Uppdateringen den 7 december 2026 lägger till de två valfria påminnelserna och
uppdateringskontrollen en gång om dagen, och omfattar Reverse Minesweeper, Normal- och
Expert-tornen och paketet Unlock Everything.

## Kontakt

ivnsjdev@gmail.com
