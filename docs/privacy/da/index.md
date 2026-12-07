# Privatlivspolitik for GeoSweeper

**Gældende fra:** 7. december 2026

**Sidst opdateret:** 8. december 2026

## Den korte version

GeoSweeper indsamler, videresender, sælger eller deler ikke nogen personoplysninger.
Hvert bræt du spiller, hver indstilling du vælger, og hvert land du har klaret, gemmes
udelukkende på din enhed. Intet sendes til os, og der er slet ikke nogen konto at
oprette. GeoSweeper forbinder sig kun til noget i tre tilfælde: StoreKit, der taler med
Apple, når du foretager eller gendanner et køb, et tjek én gang om dagen af App Store
for en nyere version af GeoSweeper, og sider du bevidst åbner via et link i appen (dette
websted, App Store eller Apples egne juridiske sider). Alle tre er beskrevet nedenfor,
og ingen af dem medbringer dine fremskridt eller nogen identifikator for dig. De to
påmindelser, GeoSweeper kan sende, planlægges på din enhed og går aldrig gennem en
server.

## Hvem vi er

GeoSweeper er udviklet af Ivan Cayabyab. Spørgsmål om denne politik eller appen kan
sendes til ivnsjdev@gmail.com.

## Hvad appen gemmer, og hvor

Alt nedenfor findes udelukkende på din enhed, ét af tre steder: `UserDefaults` (små
indstillingsværdier), JSON-filer i appens egen Application Support-mappe, eller lokale
SQLite-databaser.

| Hvad | Primær lagring | Sendes automatisk til os? |
|---|---|---|
| Visningsindstillinger — brættema, neonfarve, eksplosionseffekt, smældlyd, kortprojektion (globus eller flad), kortets sværhedsgrad (Normal eller Expert), sværhedsgrad for Infinite Tower (Normal eller Expert), lyd og haptik til/fra | `UserDefaults` | Nej |
| Sprog du har valgt i appen | `UserDefaults` | Nej |
| Den tilstand du sidst spillede, og hvilke velkomst- og vejledningsskærme du allerede har set | `UserDefaults` | Nej |
| Det land du sidst startede på hvert kort, så genvejen **Continue** kan føre dig tilbage til det | `UserDefaults` | Nej |
| Den brætstørrelse og sværhedsgrad du sidst valgte i Classic-tilstand | `UserDefaults` | Nej |
| Fremskridt i Reverse Minesweeper — hvilke opgaver du har åbnet, hvilke du har løst, og den du åbnede sidst | `UserDefaults` | Nej |
| Bogføring af vurderingsanmodninger — datoerne hvor GeoSweeper har bedt iOS vise den indbyggede vurderingsboks, og hvilken milepæl der udløste den seneste | `UserDefaults` | Nej |
| Bogføring af opdateringstjekket — hvornår GeoSweeper sidst tjekkede App Store, det nyeste versionsnummer den så der, og hvilken opdateringsmeddelelse du allerede har set eller skjult | `UserDefaults` | Nej |
| Tællere for den gratis prøveperiode — hvor mange af dine 5 gratis kortlande og 5 gratis Classic-spil du har brugt | `UserDefaults` | Nej |
| Rekord pr. land — sejre, nederlag, bedste tid, og hvornår du låste det op, for hvert land du har spillet, gemt separat for hvert kort | To JSON-filer i appens Application Support-mappe: `progress.json` for Expert og `progress-normal.json` for Normal | Nej |
| Historik for Classic-tilstand — brætstørrelsen, sværhedsgraden, antallet af miner, tiden og sejr eller nederlag for hvert afsluttet Classic-spil | En JSON-fil (`Classic/history.json`) i appens Application Support-mappe | Nej |
| Infinite Tower-fremskridt — den række du har nået, din gemte visning, og hvilke rækker du har klaret, gemt separat for hvert tårn | To lokale SQLite-databaser: `Tower/world.sqlite` for Expert og `Tower/world-normal.sqlite` for Normal | Nej |
| Påmindelser du har tilladt — de to planlagte notifikationer, der er beskrevet nedenfor | iOS' egen notifikationsplanlægger, på din enhed | Nej |

Intet af dette overføres, sælges eller deles med nogen, heller ikke med os. StoreKits
egen trafik, opdateringstjekket og de eksterne links du trykker på (alle nedenfor)
medbringer intet af dette. En iOS-enhedsbackup kan indeholde disse filer som en del af
at sikkerhedskopiere hele appen — den backup igangsættes af dig eller af iOS, aldrig af
GeoSweeper, og den ender der, hvor du sender den hen (iCloud eller din computer), ikke
hos os.

## Ingen konto, ingen login, ingen sky

GeoSweeper beder aldrig om et navn, en e-mailadresse, et telefonnummer, en fødselsdato
eller andre identificerende oplysninger — der er intet at logge ind med, fordi der ikke
er nogen konto. Dine fremskridt synkroniseres ikke via iCloud, CloudKit eller nogen
anden tjeneste: de findes udelukkende på den enhed, du spiller på. Spil det samme land
på en anden enhed, og det starter forfra der, fordi der ikke findes nogen serverkopi
noget sted at synkronisere fra.

## Ting der bevidst ikke gemmes

Brættet du er midt i — hvert felt du har åbnet, hvert flag du har placeret — findes kun
i hukommelsen, mens du spiller. Det gælder på kortet (Normal eller Expert), i
Classic-tilstand og i Reverse Minesweeper, hvor de miner, du har placeret på en uløst
opgave, ikke gemmes. Luk appen midt i et spil, og det bræt er væk; det skrives aldrig
til disken, og der er ingen autogem-funktion at genoptage et ufærdigt bræt fra. Kun et
*afsluttet* spil (en sejr eller et nederlag) opdaterer rekorden pr. land eller
Classic-historikken, og kun en løst opgave markerer en Reverse Minesweeper-opgave som
løst. Infinite Tower er den eneste undtagelse, med vilje: den række, du er på, gemmes
efter hvert træk, som beskrevet ovenfor.

## Det ene, der lyder som om det ikke er lokalt

Første gang du starter appen, åbner kortet nær dit eget land — på det, eller på et lille
land tæt på, så det første bræt er hurtigt overstået. Det kommer fra din enheds
**regionsindstilling** (landet knyttet til dit sprog og din lokalitet, den samme som iOS
bruger til at vælge et tastatur og en kalender) — ikke fra GPS, Wi-Fi eller nogen anden
form for lokationssporing. GeoSweeper anmoder ikke om adgang til placering og kunne ikke
aflæse dine koordinater, selv hvis appen ønskede det.

## Påmindelser

På velkomstskærmen første gang du åbner GeoSweeper, spørger iOS, om appen må sende dig
notifikationer. Det er den eneste gang, GeoSweeper spørger, og du kan sige nej; appen
fungerer præcis på samme måde uanset hvad. Hvis du tillader dem, planlægger GeoSweeper
højst to påmindelser: én tre dage efter du sidst åbnede appen, og én syv dage efter,
hver leveret kl. 19.00 lokal tid. Hver gang du åbner appen, bliver begge udskudt, så
den, der bliver ved med at spille, aldrig ser nogen af dem, og efter den anden kommer
der ikke flere.

Påmindelserne er lokale notifikationer: de planlægges på din enhed af iOS selv, sendes
ikke fra en server, og GeoSweeper har ingen push-notifikationstjeneste, intet
enheds-token og ingen måde at sende dig noget udefra appen. Teksten er fast — en kort
invitation tilbage til kortet — og indeholder ingen tal om dine fremskridt og intet
reklamemæssigt. Du kan til enhver tid slå dem fra i **Settings → Notifications →
GeoSweeper** på din enhed; appen spørger ikke igen.

## Tjek for opdateringer

Højst én gang om dagen, når du åbner GeoSweeper, spørger appen Apples offentlige
opslagstjeneste for App Store (`itunes.apple.com/lookup`), hvilken version af GeoSweeper
der aktuelt ligger i App Store. Forespørgslen indeholder kun GeoSweepers eget App
Store-id, som er det samme for alle — ingen konto, ingen enhedsidentifikator, ingen
fremskridt og intet om, hvordan du spiller. Svaret er et versionsnummer. Hvis det er
nyere end den version, du kører, vises en prik på Settings-knappen, og en meddelelse i
Settings tilbyder et link til appens side i App Store. Versionsnummeret gemmes på din
enhed, så meddelelsen kan forsvinde af sig selv, når du har opdateret.

Som ved enhver forespørgsel på internettet ser Apples server din enheds IP-adresse, når
den svarer. Den håndteres af Apple i henhold til [Apples
privatlivspolitik](https://www.apple.com/legal/privacy/), ikke af os: GeoSweeper
modtager aldrig din IP-adresse, og vi har ingen server, som forespørgslen kunne nå. Hvis
tjekket mislykkes, for eksempel fordi du er offline, sker der intet, og appen prøver
igen senere.

## Tilladelser

Den eneste tilladelse, GeoSweeper nogensinde beder om, er at sende notifikationer, til
de to påmindelser beskrevet ovenfor. Den beder aldrig om kameraet, fotobiblioteket,
mikrofonen, placering, kontakter, kalender, sundhedsdata eller bevægelsesdata. Dette
stemmer overens med appens `Info.plist`: der er ikke et eneste
anvendelsesbeskrivelses-punkt i den, fordi tilladelse til notifikationer ikke kræver et.

## Køb

GeoSweeper er gratis at downloade, og hver af dens fire tilstande har sin egen gratis
prøveperiode. Dine første 5 lande — på et hvilket som helst af de to kort, uanset
niveau, Beginner inklusive — er gratis at spille, og når du først har spillet et land,
forbliver det spilbart for altid, på begge kort, også efter at den prøveperiode er brugt
op. Classic-tilstand giver dig 5 gratis spil på samme måde. Infinite Tower er gratis op
til række 5, på Normal-tårnet og på Expert-tårnet ligeså. Reverse Minesweeper lader dig
åbne 2 forskellige opgaver gratis, og enhver opgave, du har åbnet, forbliver spilbar for
altid. Ud over disse punkter er der fire uafhængige køb og én pakke, alle engangskøb,
ikke-forbrugbare, udbudt gennem Apples StoreKit og behandlet udelukkende af Apple:

- **All Countries** — låser permanent alle 204 lande op på både Normal- og
  Expert-kortet.
- **Classic Lifetime** — låser permanent op for ubegrænsede Classic-spil, når dine 5
  gratis er brugt op.
- **Infinite Tower Lifetime** — låser permanent op for at klatre forbi række 5 i begge
  tårne.
- **Unlock Reverse** — låser permanent en Reverse Minesweeper-opgave op for hvert land.
- **Unlock Everything** — ét enkelt køb, der giver alle fire ovenstående på én gang. Det
  tilbydes kun, så længe du ikke ejer nogen af de fire.

Ingen af disse fornyes, og GeoSweeper tilbyder intet abonnement af nogen art.

Apple, ikke GeoSweeper, behandler enhver betaling. Intet kortnummer, ingen
faktureringsadresse eller Apple-kontooplysning er nogensinde synlig for os — StoreKit
fortæller kun appen, hvad den behøver for at vise en betalingsmur og give adgang: prisen
der skal vises, og om du i øjeblikket ejer hvert enkelt element. De svar bliver på din enhed;
GeoSweeper driver ikke sin egen købsserver og har ingen steder at sende dem hen. At
gendanne køb beder Apple om at bekræfte igen, hvad din Apple-konto ejer, og anvender
svaret lokalt — det opretter eller overfører ingen ny registrering.

Se også Apples [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) og [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), som regulerer
selve købet.

## Support-kommunikation

Hvis du sender en e-mail til ivnsjdev@gmail.com, modtager vi din e-mailadresse, det du
skriver, og enhver vedhæftet fil, du vælger at tilføje. Vi bruger det udelukkende til at
svare dig og løse det problem, du skrev om — vores retlige grundlag er vores legitime
interesse i at svare folk, der kontakter os. Den postkasse er en almindelig Gmail-konto,
behandlet af Google LLC i henhold til [Googles
privatlivspolitik](https://policies.google.com/privacy), og hostet på infrastruktur, der
kan befinde sig uden for dit eget land, hvilket er grunden til, at denne overførsel
oplyses her. Vi opbevarer support-e-mails i op til 24 måneder og sletter dem derefter;
du kan til enhver tid bede os om at slette en bestemt e-mail før da ved at skrive til
samme adresse.

## Eksterne links

GeoSweepers betalingsmure linker til dette websteds egen privatlivspolitik og til Apples
Standard EULA. Settings kan linke til App Stores side for at skrive en anmeldelse og,
når en opdatering er tilgængelig, til GeoSweepers side i App Store. Ingen brugerdata
eller appspecifik identifikator vedhæftes nogen af disse links — de er almindelige
URL'er, de samme for alle.

## Intet at satse

GeoSweeper har ingen spilvaluta, ingen loot, ingen præmietrækninger og ingen funktion,
hvor et udfald indsættes eller væddes om. Hvert køb er en fast, oplyst pris for
permanent adgang til indhold; intet kan vindes, tabes eller spilles væk.

## Hvad vi IKKE gør

- Ingen analyse, fejlrapportering eller telemetri af nogen art
- Ingen reklamer, ingen annoncenetværk og ingen reklameidentifikatorer
- Ingen sporing på tværs af apps eller websteder, og ingen datamæglere
- Ingen konti, intet login, ingen adgangskoder
- Ingen server til push-notifikationer — de to påmindelser planlægges på din enhed
- Intet kamera, intet fotobibliotek, ingen mikrofon, ingen kontakter, ingen præcis eller
  omtrentlig placering, og ingen sundhedsdata
- Ingen træning af maskinlæringsmodeller på dine data
- Ingen tredjeparts-SDK'er af nogen art — den eneste kode i denne app er vores egen

Dette stemmer overens med mærket **Data Not Collected (data indsamles ikke)**, som
GeoSweeper har på App Store.

## Opbevaring og sletning

Sletning af appen sletter hver fil, den har gemt på din enhed — indstillinger, din
rekord pr. land på begge kort, Classic-historikken, fremskridtene i Reverse Minesweeper
og begge klatreture i Infinite Tower — og annullerer enhver påmindelse, der stadig er
planlagt, øjeblikkeligt og fuldstændigt, fordi der aldrig var en serverkopi, som vi
kunne beholde eller slette på vores side. En iCloud-enhedsbackup lavet før sletningen
kan stadig indeholde en kopi; den backup er helt under din kontrol via **Settings → your
name → iCloud → Manage Account Storage** på din enhed. Support-e-mails opbevares og
slettes separat, som beskrevet ovenfor.

## Dine rettigheder

Fordi GeoSweeper ikke beholder nogen kopi af dine data i appen, er de rettigheder til
adgang, berigtigelse, eksport og sletning, som GDPR, UK GDPR og CCPA/CPRA beskriver,
nogle du allerede udøver direkte på din egen enhed — der findes ingen registrering her,
som vi kan udlevere eller slette på dine vegne. Det eneste sted, vi rent faktisk
opbevarer noget, er en support-e-mail, du har sendt os, og du kan til enhver tid bede om
at se, rette eller slette den ved at skrive til ivnsjdev@gmail.com. Vi sælger eller
deler ikke personoplysninger til adfærdsbaseret annoncering på tværs af kontekster, og
det har vi aldrig gjort. Hvis du mener, vi har håndteret dine data forkert, har du ret
til at klage til din lokale databeskyttelsesmyndighed.

## Børn

GeoSweeper har en aldersvurdering, der egner sig til et bredt publikum, og er ikke
rettet specifikt mod børn. Vi indsamler ikke bevidst personoplysninger fra nogen,
herunder børn under 13 år, og der er intet i appen, der kunne gøre det — ingen chat,
ingen deling, ingen social funktion, ingen reklame, og ingen konto, som en tredjepart
kan nå et barn igennem.

## Ændringer af denne politik

Hvis denne politik ændres, ændres datoen øverst med den, og en væsentlig ændring af,
hvad GeoSweeper gør med data, vil også blive nævnt i den opdaterings udgivelsesnoter.

Opdateringen fra 7. december 2026 tilføjer de to valgfrie påmindelser og det daglige
opdateringstjek og dækker Reverse Minesweeper, Normal- og Expert-tårnene og pakken
Unlock Everything.

## Kontakt

ivnsjdev@gmail.com
