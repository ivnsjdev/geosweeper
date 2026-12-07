# Personvernerklæring for GeoSweeper

**Gjelder fra:** 7. desember 2026

**Sist oppdatert:** 8. desember 2026

## Kortversjonen

GeoSweeper samler ikke inn, overfører, selger eller deler noen personopplysninger. Hvert
brett du spiller, hver innstilling du velger, og hvert land du har klart, lagres kun på
din enhet. Ingenting sendes til oss, og det finnes ingen konto å opprette i det hele
tatt. GeoSweeper kobler seg bare til noe i tre tilfeller: StoreKit som snakker med Apple
når du gjør eller gjenoppretter et kjøp, en sjekk én gang om dagen mot App Store etter
en nyere versjon av GeoSweeper, og sider du bevisst åpner via en lenke i appen (dette
nettstedet, App Store eller Apples egne juridiske sider). Alle tre er beskrevet
nedenfor, og ingen av dem bringer med seg fremgangen din eller noen identifikator for
deg. De to påminnelsene GeoSweeper kan sende, planlegges på enheten din og går aldri via
en server.

## Hvem vi er

GeoSweeper er utviklet av Ivan Cayabyab. Spørsmål om denne erklæringen eller appen kan
sendes til ivnsjdev@gmail.com.

## Hva appen lagrer, og hvor

Alt nedenfor finnes kun på din enhet, på ett av tre steder: `UserDefaults` (små
innstillingsverdier), JSON-filer i appens egen Application Support-mappe, eller lokale
SQLite-databaser.

| Hva | Primær lagring | Sendes automatisk til oss? |
|---|---|---|
| Visningsinnstillinger — bretttema, neonfarge, eksplosjonseffekt, smellyd, kartprojeksjon (globus eller flatt), kartets vanskelighetsgrad (Normal eller Expert), vanskelighetsgrad for Infinite Tower (Normal eller Expert), lyd og haptikk på/av | `UserDefaults` | Nei |
| Språk du har valgt i appen | `UserDefaults` | Nei |
| Modusen du sist spilte, og hvilke velkomst- og veiledningsskjermer du allerede har sett | `UserDefaults` | Nei |
| Landet du sist startet på hvert kart, slik at snarveien **Continue** kan ta deg tilbake dit | `UserDefaults` | Nei |
| Brettstørrelsen og vanskelighetsgraden du sist valgte i Classic-modus | `UserDefaults` | Nei |
| Fremgang i Reverse Minesweeper — hvilke oppgaver du har åpnet, hvilke du har løst, og den du åpnet sist | `UserDefaults` | Nei |
| Bokføring av vurderingsforespørsler — datoene GeoSweeper har bedt iOS vise den innebygde vurderingsboksen, og hvilken milepæl som utløste den siste | `UserDefaults` | Nei |
| Bokføring av oppdateringssjekken — når GeoSweeper sist sjekket App Store, det nyeste versjonsnummeret den så der, og hvilket oppdateringsvarsel du allerede har sett eller skjult | `UserDefaults` | Nei |
| Tellere for prøveperioden — hvor mange av dine 5 gratis kartland og 5 gratis Classic-spill du har brukt | `UserDefaults` | Nei |
| Rekord per land — seire, tap, beste tid, og når du låste det opp, for hvert land du har spilt, lagret separat for hvert kart | To JSON-filer i appens Application Support-mappe: `progress.json` for Expert og `progress-normal.json` for Normal | Nei |
| Classic-modushistorikk — brettstørrelsen, vanskelighetsgraden, mineantallet, tiden, og seier eller tap for hvert fullført Classic-spill | En JSON-fil (`Classic/history.json`) i appens Application Support-mappe | Nei |
| Infinite Tower-fremgang — raden du har nådd, din lagrede visning, og hvilke rader du har klart, lagret separat for hvert tårn | To lokale SQLite-databaser: `Tower/world.sqlite` for Expert og `Tower/world-normal.sqlite` for Normal | Nei |
| Påminnelser du har tillatt — de to planlagte varslene som er beskrevet nedenfor | iOS' egen varselplanlegger, på enheten din | Nei |

Ingenting av dette overføres, selges eller deles med noen, heller ikke med oss.
StoreKits egen trafikk, oppdateringssjekken og de eksterne lenkene du trykker på (alle
nedenfor) bringer ikke med seg noe av dette. En iOS-enhetsbackup kan inneholde disse
filene som en del av å sikkerhetskopiere hele appen — den sikkerhetskopien igangsettes
av deg eller av iOS, aldri av GeoSweeper, og den havner der du sender den (iCloud eller
datamaskinen din), ikke hos oss.

## Ingen konto, ingen innlogging, ingen sky

GeoSweeper ber aldri om et navn, en e-postadresse, et telefonnummer, en fødselsdato
eller annen identifiserende informasjon — det finnes ingenting å logge inn med, fordi
det ikke finnes noen konto. Fremgangen din synkroniseres ikke via iCloud, CloudKit eller
noen annen tjeneste: den finnes kun på enheten du spiller på. Spill det samme landet på
en annen enhet, og det starter på nytt der, fordi det ikke finnes noen serverkopi noe
sted å synkronisere fra.

## Ting som bevisst ikke lagres

Brettet du holder på med — hver rute du har åpnet, hvert flagg du har plassert — finnes
bare i minnet mens du spiller. Dette gjelder på kartet (Normal eller Expert), i
Classic-modus og i Reverse Minesweeper, der minene du har plassert på en uløst oppgave,
ikke lagres. Lukk appen midt i et spill, og det brettet er borte; det skrives aldri til
disk, og det finnes ingen autolagringsfunksjon å gjenoppta et ufullført brett fra. Bare
et *avsluttet* spill (en seier eller et tap) oppdaterer rekorden per land eller
Classic-historikken, og bare en løst oppgave markerer en Reverse Minesweeper-oppgave som
løst. Infinite Tower er det ene unntaket, med vilje: raden du er på, lagres etter hvert
trekk, som beskrevet ovenfor.

## Det ene som høres ut som det ikke er lokalt

Første gang du starter appen, åpner kartet nær ditt eget land — på det, eller på et lite
land i nærheten, slik at det første brettet går raskt. Dette kommer fra enhetens
**regioninnstilling** (landet knyttet til språket og lokaliteten din, den samme som iOS
bruker til å velge tastatur og kalender) — ikke fra GPS, Wi-Fi eller noen annen form for
posisjonssporing. GeoSweeper ber ikke om posisjonstilgang og kunne ikke lest
koordinatene dine selv om appen ønsket det.

## Påminnelser

På velkomstskjermen første gang du åpner GeoSweeper, spør iOS om appen kan sende deg
varsler. Dette er den eneste gangen GeoSweeper spør, og du kan si nei; appen fungerer
nøyaktig likt uansett. Hvis du tillater dem, planlegger GeoSweeper høyst to påminnelser:
én tre dager etter at du sist åpnet appen, og én sju dager etter, hver levert kl. 19.00
lokal tid. Hver gang du åpner appen, utsettes begge, så den som fortsetter å
spille, ser aldri noen av dem, og etter den andre kommer det ingen flere.

Påminnelsene er lokale varsler: de planlegges på enheten din av iOS selv, sendes ikke
fra en server, og GeoSweeper har ingen tjeneste for push-varsler, ingen enhetstoken og
ingen måte å sende deg noe på utenfra appen. Teksten er fast — en kort invitasjon
tilbake til kartet — og inneholder ingen tall om fremgangen din og ikke noe
reklamepreget. Du kan når som helst slå dem av i **Settings → Notifications →
GeoSweeper** på enheten din; appen spør ikke igjen.

## Sjekk etter oppdateringer

Høyst én gang om dagen, når du åpner GeoSweeper, spør appen Apples offentlige
oppslagstjeneste for App Store (`itunes.apple.com/lookup`) hvilken versjon av GeoSweeper
som for øyeblikket ligger i App Store. Forespørselen inneholder bare GeoSweepers egen
App Store-ID, som er den samme for alle — ingen konto, ingen enhetsidentifikator, ingen
fremgang og ingenting om hvordan du spiller. Svaret er et versjonsnummer. Hvis det er
nyere enn det du kjører, vises en prikk på Settings-knappen, og et varsel i Settings
tilbyr en lenke til appens side i App Store. Versjonsnummeret lagres på enheten din,
slik at varselet kan forsvinne av seg selv når du har oppdatert.

Som med enhver forespørsel på internett ser Apples server enhetens IP-adresse når den
svarer. Den håndteres av Apple i henhold til [Apples
personvernerklæring](https://www.apple.com/legal/privacy/), ikke av oss: GeoSweeper
mottar aldri IP-adressen din, og vi har ingen server som forespørselen kunne nådd. Hvis
sjekken mislykkes, for eksempel fordi du er frakoblet, skjer det ingenting, og appen
prøver igjen senere.

## Tillatelser

Den eneste tillatelsen GeoSweeper noensinne ber om, er å sende varsler, for de to
påminnelsene som er beskrevet ovenfor. Den ber aldri om kamera, fotobibliotek, mikrofon,
posisjon, kontakter, kalender, helsedata eller bevegelsesdata. Dette stemmer med appens
`Info.plist`: det finnes ikke en eneste bruksbeskrivelse i den, fordi varseltillatelse
ikke krever noen.

## Kjøp

GeoSweeper er gratis å laste ned, og hver av de fire modusene har sin egen gratis
prøveperiode. De første 5 landene dine — på hvilket som helst av de to kartene, hvilket
nivå som helst, Beginner inkludert — er gratis å spille, og når du først har spilt et
land, forblir det spillbart for godt, på begge kartene, selv etter at den prøveperioden
er brukt opp. Classic-modus gir deg 5 gratis spill på samme måte. Infinite Tower er
gratis opp til rad 5, på Normal-tårnet så vel som på Expert-tårnet. Reverse Minesweeper
lar deg åpne 2 forskjellige oppgaver gratis, og enhver oppgave du har åpnet, forblir
spillbar for godt. Utover disse punktene finnes det fire uavhengige kjøp og én pakke,
alle engangskjøp, ikke-forbrukbare, tilbudt gjennom Apples StoreKit og behandlet
utelukkende av Apple:

- **All Countries** — låser permanent opp alle 204 land på både Normal- og
  Expert-kartet.
- **Classic Lifetime** — låser permanent opp ubegrensede Classic-spill når dine 5
  gratis er brukt opp.
- **Infinite Tower Lifetime** — låser permanent opp klatring forbi rad 5 i begge
  tårnene.
- **Unlock Reverse** — låser permanent opp en Reverse Minesweeper-oppgave for hvert
  land.
- **Unlock Everything** — ett enkelt kjøp som gir alle de fire ovenfor på én gang. Det
  tilbys bare så lenge du ikke eier noen av de fire.

Ingen av disse fornyes, og GeoSweeper tilbyr ikke noe abonnement av noe slag.

Apple, ikke GeoSweeper, behandler hver betaling. Intet kortnummer, ingen fakturaadresse
eller Apple-kontoopplysning er noensinne synlig for oss — StoreKit forteller appen bare
det den trenger for å vise en betalingsmur og gi tilgang: prisen som skal vises, og om
du for øyeblikket eier hvert enkelt element. De svarene blir på din enhet; GeoSweeper driver ingen egen
kjøpsserver og har ingen steder å sende dem. Å gjenopprette kjøp ber Apple bekrefte på
nytt hva Apple-kontoen din eier, og bruker svaret lokalt — det oppretter eller overfører
ingen ny post.

Se også Apples [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) og [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), som regulerer
selve kjøpet.

## Supportkommunikasjon

Hvis du sender e-post til ivnsjdev@gmail.com, mottar vi e-postadressen din, det du
skriver, og eventuelle vedlegg du velger å legge ved. Vi bruker det kun til å svare deg
og løse problemet du skrev om — vårt rettslige grunnlag er vår berettigede interesse i å
svare folk som kontakter oss. Den postboksen er en vanlig Gmail-konto, behandlet av
Google LLC i henhold til [Googles
personvernerklæring](https://policies.google.com/privacy), og driftet på infrastruktur
som kan ligge utenfor ditt eget land, som er grunnen til at denne overføringen er
oppgitt her. Vi lagrer support-e-poster i opptil 24 måneder og sletter dem deretter; du
kan når som helst be oss slette en bestemt e-post tidligere ved å skrive til samme
adresse.

## Eksterne lenker

GeoSweepers betalingsmurer lenker til dette nettstedets egen personvernerklæring og til
Apples Standard EULA. Settings kan lenke til App Stores side for å skrive en anmeldelse
og, når en oppdatering er tilgjengelig, til GeoSweepers side i App Store. Ingen
brukerdata eller appspesifikk identifikator legges ved noen av disse lenkene — de er
vanlige nettadresser, de samme for alle.

## Ingenting å satse

GeoSweeper har ingen spillvaluta, ingen loot, ingen premietrekninger og ingen funksjon
der et utfall satses eller veddes om. Hvert kjøp er en fast, oppgitt pris for permanent
tilgang til innhold; ingenting kan vinnes, tapes eller spilles bort.

## Det vi IKKE gjør

- Ingen analyse, krasjrapportering eller telemetri av noe slag
- Ingen reklame, ingen annonsenettverk og ingen reklameidentifikatorer
- Ingen sporing på tvers av apper eller nettsteder, og ingen datameglere
- Ingen kontoer, ingen innlogging, ingen passord
- Ingen server for push-varsler — de to påminnelsene planlegges på enheten din
- Ikke noe kamera, fotobibliotek, mikrofon, kontakter, presis eller omtrentlig posisjon,
  eller helsedata
- Ingen trening av maskinlæringsmodeller på dataene dine
- Ingen tredjeparts-SDK-er av noe slag — den eneste koden i denne appen er vår egen

Dette stemmer med merket **Data Not Collected (data samles ikke inn)** som GeoSweeper har
på App Store.

## Oppbevaring og sletting

Å slette appen sletter hver fil den har lagret på enheten din — innstillinger, rekorden
din per land på begge kartene, Classic-historikken, fremgangen i Reverse Minesweeper og
begge klatringene i Infinite Tower — og avlyser enhver påminnelse som fortsatt er
planlagt, umiddelbart og fullstendig, fordi det aldri fantes en serverkopi for oss å
beholde eller slette på vår side. En iCloud-enhetsbackup som ble tatt før slettingen,
kan fortsatt inneholde en kopi; den sikkerhetskopien er helt under din kontroll via
**Settings → your name → iCloud → Manage Account Storage** på enheten din.
Support-e-poster oppbevares og slettes separat, som beskrevet ovenfor.

## Dine rettigheter

Fordi GeoSweeper ikke beholder noen kopi av dataene dine i appen, er rettighetene til
tilgang, retting, eksport og sletting som GDPR, UK GDPR og CCPA/CPRA beskriver, noe du
allerede utøver direkte, på din egen enhet — det finnes ingen registrering her som vi
kan fremlegge eller slette på dine vegne. Det eneste stedet vi faktisk oppbevarer noe,
er en support-e-post du har sendt oss, og du kan når som helst be om å se, rette eller
slette den ved å skrive til ivnsjdev@gmail.com. Vi selger eller deler ikke
personopplysninger for atferdsbasert annonsering på tvers av kontekster, og har aldri
gjort det. Hvis du mener vi har håndtert dataene dine feil, har du rett til å klage til
din lokale datatilsynsmyndighet.

## Barn

GeoSweeper har en aldersgrense som passer for et generelt publikum, og er ikke spesifikt
rettet mot barn. Vi samler ikke bevisst inn personopplysninger fra noen, inkludert barn
under 13 år, og det finnes ingenting i appen som kunne gjort det — ingen chat, ingen
deling, ingen sosial funksjon, ingen reklame, og ingen konto for en tredjepart å nå et
barn gjennom.

## Endringer i denne erklæringen

Hvis denne erklæringen endres, endres datoen øverst med den, og en vesentlig endring i
hva GeoSweeper gjør med data vil også bli nevnt i den oppdateringens versjonsnotater.

Oppdateringen fra 7. desember 2026 legger til de to valgfrie påminnelsene og den daglige
oppdateringssjekken, og dekker Reverse Minesweeper, Normal- og Expert-tårnene og pakken
Unlock Everything.

## Kontakt

ivnsjdev@gmail.com
