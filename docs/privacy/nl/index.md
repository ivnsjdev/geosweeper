# Privacybeleid voor GeoSweeper

**Ingangsdatum:** 7 december 2026

**Laatst bijgewerkt:** 8 december 2026

## De korte versie

GeoSweeper verzamelt, verzendt, verkoopt of deelt geen persoonlijke informatie. Elk bord
dat je speelt, elke instelling die je kiest en elk land dat je hebt uitgespeeld, wordt
alleen op je apparaat opgeslagen. Er wordt niets naar ons gestuurd, en er is om te
beginnen ook geen account om aan te maken. GeoSweeper maakt alleen in drie gevallen
ergens verbinding mee: StoreKit dat met Apple communiceert wanneer je een aankoop doet
of herstelt, een controle eenmaal per dag in de App Store op een nieuwere versie van
GeoSweeper, en pagina's die je bewust opent via een link in de app (deze site, de App
Store of de eigen juridische pagina's van Apple). Alle drie worden hieronder beschreven,
en geen ervan bevat je voortgang of een identificatiegegeven van jou. De twee
herinneringen die GeoSweeper kan sturen, worden op je apparaat ingepland en gaan nooit
via een server.

## Wie we zijn

GeoSweeper is ontwikkeld door Ivan Cayabyab. Vragen over dit beleid of de app kun je
sturen naar ivnsjdev@gmail.com.

## Wat de app opslaat, en waar

Alles hieronder staat alleen op je apparaat, op een van drie plaatsen: `UserDefaults`
(kleine instellingswaarden), JSON-bestanden in de eigen Application Support-map van de
app, of lokale SQLite-databases.

| Wat | Primaire opslag | Automatisch naar ons verzonden? |
|---|---|---|
| Weergave-instellingen — bordthema, neonkleur, explosie-effect, explosiegeluid, kaartprojectie (wereldbol of plat), moeilijkheidsgraad van de kaart (Normal of Expert), moeilijkheidsgraad van Infinite Tower (Normal of Expert), geluid en haptiek aan/uit | `UserDefaults` | Nee |
| Taal die je in de app hebt gekozen | `UserDefaults` | Nee |
| De modus die je het laatst hebt gespeeld, en welke welkomst- en uitlegschermen je al hebt gezien | `UserDefaults` | Nee |
| Het land waarmee je het laatst bent begonnen op elke kaart, zodat de snelkoppeling **Continue** je ernaar terug kan brengen | `UserDefaults` | Nee |
| De bordgrootte en moeilijkheidsgraad die je het laatst hebt gekozen in de Classic-modus | `UserDefaults` | Nee |
| Voortgang in Reverse Minesweeper — welke puzzels je hebt geopend, welke je hebt opgelost, en welke je het laatst hebt geopend | `UserDefaults` | Nee |
| Administratie van beoordelingsverzoeken — de datums waarop GeoSweeper iOS heeft gevraagd het ingebouwde beoordelingsvenster te tonen, en welke mijlpaal het laatste verzoek veroorzaakte | `UserDefaults` | Nee |
| Administratie van de updatecontrole — wanneer GeoSweeper de App Store het laatst heeft gecontroleerd, het nieuwste versienummer dat het daar zag, en welke updatemelding je al hebt gezien of verborgen | `UserDefaults` | Nee |
| Tellers voor de gratis proefperiode — hoeveel van je 5 gratis kaartlanden en 5 gratis Classic-spellen je hebt gebruikt | `UserDefaults` | Nee |
| Record per land — overwinningen, verliezen, beste tijd en wanneer je het hebt ontgrendeld, voor elk land dat je hebt gespeeld, apart bijgehouden voor elke kaart | Twee JSON-bestanden in de Application Support-map van de app: `progress.json` voor Expert en `progress-normal.json` voor Normal | Nee |
| Geschiedenis van de Classic-modus — de bordgrootte, moeilijkheidsgraad, het aantal mijnen, de tijd en winst of verlies van elk voltooid Classic-spel | Een JSON-bestand (`Classic/history.json`) in de Application Support-map van de app | Nee |
| Voortgang in Infinite Tower — de rij die je hebt bereikt, je opgeslagen weergave en welke rijen je hebt uitgespeeld, apart bijgehouden voor elke toren | Twee lokale SQLite-databases: `Tower/world.sqlite` voor Expert en `Tower/world-normal.sqlite` voor Normal | Nee |
| Herinneringen die je hebt toegestaan — de twee ingeplande meldingen die hieronder worden beschreven | De eigen meldingsplanner van iOS, op je apparaat | Nee |

Niets hiervan wordt verzonden, verkocht of gedeeld met wie dan ook, ook niet met ons.
Het eigen verkeer van StoreKit, de updatecontrole en de externe links waarop je tikt
(allemaal hieronder) bevatten niets hiervan. Een reservekopie van een iOS-apparaat kan
deze bestanden bevatten als onderdeel van de reservekopie van de app als geheel — die
reservekopie wordt gestart door jou of door iOS, nooit door GeoSweeper, en blijft waar
je hem naartoe stuurt (iCloud of je computer), niet bij ons.

## Geen account, geen login, geen cloud

GeoSweeper vraagt nooit om een naam, e-mailadres, telefoonnummer, geboortedatum of
andere identificerende informatie — er is niets om mee in te loggen, omdat er geen
account is. Je voortgang wordt niet gesynchroniseerd via iCloud, CloudKit of een andere
dienst: die staat alleen op het apparaat waarop je speelt. Speel hetzelfde land op een
tweede apparaat en het begint daar opnieuw, omdat er nergens een serverkopie is om vanaf
te synchroniseren.

## Wat bewust niet wordt bewaard

Het bord waar je middenin zit — elk vakje dat je hebt geopend, elke vlag die je hebt
geplaatst — wordt alleen in het geheugen bewaard terwijl je speelt. Dit geldt op de
kaart (Normal of Expert), in de Classic-modus en in Reverse Minesweeper, waar de mijnen
die je op een onopgeloste puzzel hebt geplaatst niet worden opgeslagen. Sluit je de app
midden in een spel, dan is dat bord weg; het wordt nooit naar de schijf geschreven, en
er is geen automatische opslag om een onvoltooid bord te hervatten. Alleen een
*voltooid* spel (een overwinning of een verlies) werkt het record per land of de
Classic-geschiedenis bij, en alleen een opgeloste puzzel markeert een Reverse
Minesweeper-puzzel als opgelost. Infinite Tower is de enige uitzondering, met opzet: de
rij waarop je zit wordt na elke zet opgeslagen, zoals hierboven beschreven.

## Het enige dat klinkt alsof het niet lokaal is

Wanneer je de app voor het eerst start, opent de kaart bij je eigen land — erop, of op
een klein land in de buurt, zodat het eerste bord snel gespeeld is. Dit komt van de
**regio-instelling** van je apparaat (het land dat aan je taal en landinstelling is
gekoppeld, hetzelfde land dat iOS gebruikt om een toetsenbord en een kalender te kiezen)
— niet van gps, wifi of een andere vorm van locatietracking. GeoSweeper vraagt geen
toegang tot je locatie en zou je coördinaten niet kunnen lezen, zelfs als het dat zou
willen.

## Herinneringen

Op het welkomstscherm, de eerste keer dat je GeoSweeper opent, vraagt iOS of de app je
meldingen mag sturen. Dit is de enige keer dat GeoSweeper het vraagt, en je kunt nee
zeggen; de app werkt in beide gevallen precies hetzelfde. Als je ze toestaat, plant
GeoSweeper maximaal twee herinneringen in: één drie dagen en één zeven dagen nadat je de
app voor het laatst hebt geopend, elk afgeleverd om 19.00 uur lokale tijd.
Elke keer dat je de app opent, worden beide uitgesteld, zodat iemand die blijft spelen
geen van beide ooit ziet, en na de tweede komen er geen meer.

De herinneringen zijn lokale meldingen: ze worden door iOS zelf op je apparaat
ingepland, niet vanaf een server verstuurd, en GeoSweeper heeft geen pushmeldingsdienst,
geen apparaattoken en geen manier om je iets van buiten de app te sturen. De tekst staat
vast — een korte uitnodiging om terug te keren naar de kaart — en bevat geen
voortgangscijfers en niets promotioneels. Je kunt ze op elk moment uitzetten via
**Settings → Notifications → GeoSweeper** op je apparaat; de app vraagt het niet
opnieuw.

## Controleren op updates

Hoogstens eenmaal per dag, wanneer je GeoSweeper opent, vraagt de app aan de openbare
opzoekdienst van Apple voor de App Store (`itunes.apple.com/lookup`) welke versie van
GeoSweeper momenteel in de App Store staat. Het verzoek bevat alleen de eigen App
Store-ID van GeoSweeper, die voor iedereen hetzelfde is — geen account, geen
apparaat-ID, geen voortgang en niets over hoe je speelt. Het antwoord is een
versienummer. Als dat nieuwer is dan de versie die je gebruikt, verschijnt er een stip
op de Settings-knop en biedt een melding in Settings een link naar de pagina van
GeoSweeper in de App Store. Het versienummer wordt op je apparaat bewaard, zodat de
melding vanzelf kan verdwijnen zodra je hebt bijgewerkt.

Zoals bij elk verzoek op internet ziet de server van Apple het IP-adres van je apparaat
wanneer hij antwoordt. Dat wordt door Apple verwerkt onder [het privacybeleid van
Apple](https://www.apple.com/legal/privacy/), niet door ons: GeoSweeper ontvangt nooit
je IP-adres, en wij hebben geen server die het verzoek zou kunnen bereiken. Als de
controle mislukt, bijvoorbeeld omdat je offline bent, gebeurt er niets en probeert de
app het later opnieuw.

## Toestemmingen

De enige toestemming waar GeoSweeper ooit om vraagt, is om meldingen te sturen, voor de
twee hierboven beschreven herinneringen. Het vraagt nooit om de camera, fotobibliotheek,
microfoon, locatie, contacten, agenda, gezondheidsgegevens of bewegingsgegevens. Dit
komt overeen met de `Info.plist` van de app: daar staat geen enkele gebruiksbeschrijving
in, omdat toestemming voor meldingen er geen nodig heeft.

## Aankopen

GeoSweeper is gratis te downloaden, en elk van de vier modi heeft een eigen gratis
proefperiode. Je eerste 5 landen — op een van beide kaarten, op elk niveau, Beginner
inbegrepen — zijn gratis te spelen, en zodra je een land hebt gespeeld, blijft het
voorgoed opnieuw speelbaar, op beide kaarten, ook nadat die proefperiode op is. De
Classic-modus geeft je op dezelfde manier 5 gratis spellen. Infinite Tower is gratis
tot en met rij 5, op de Normal-toren en de Expert-toren allebei. Met Reverse
Minesweeper kun je 2 verschillende puzzels gratis openen, en elke puzzel die je hebt
geopend blijft voorgoed opnieuw speelbaar. Daarbuiten zijn er vier losse aankopen en één
bundel, allemaal eenmalig, niet-verbruikbaar, aangeboden via StoreKit van Apple en
volledig door Apple verwerkt:

- **All Countries** — ontgrendelt permanent alle 204 landen op zowel de Normal- als de
  Expert-kaart.
- **Classic Lifetime** — ontgrendelt permanent onbeperkt Classic-spellen zodra je 5
  gratis spellen op zijn.
- **Infinite Tower Lifetime** — ontgrendelt permanent het klimmen voorbij rij 5 in
  beide torens.
- **Unlock Reverse** — ontgrendelt permanent een Reverse Minesweeper-puzzel voor elk
  land.
- **Unlock Everything** — één aankoop die alle vier hierboven in één keer geeft. Deze
  wordt alleen aangeboden zolang je geen van de vier bezit.

Geen hiervan wordt verlengd, en GeoSweeper biedt geen enkel abonnement aan.

Apple, niet GeoSweeper, verwerkt elke betaling. Geen kaartnummer, factuuradres of
inloggegevens van je Apple Account zijn ooit voor ons zichtbaar — StoreKit vertelt de
app alleen wat die nodig heeft om een betaalscherm te tonen en toegang te verlenen: de
prijs die moet worden weergegeven, en of je elk item op dit moment bezit. Die antwoorden
blijven op je apparaat; GeoSweeper heeft geen eigen aankoopserver en kan ze nergens
naartoe sturen. Aankopen herstellen vraagt Apple opnieuw te bevestigen wat je Apple
Account bezit en past het antwoord lokaal toe — er wordt geen nieuw gegeven aangemaakt
of verzonden.

Zie ook Apple's [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), de [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) en de [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), die op de
aankoop zelf van toepassing zijn.

## Communicatie met support

Als je een e-mail stuurt naar ivnsjdev@gmail.com, ontvangen wij je e-mailadres, wat je
schrijft en elke bijlage die je toevoegt. We gebruiken dat alleen om je te antwoorden en
het probleem op te lossen waarover je schreef — onze rechtsgrond is ons gerechtvaardigd
belang om te reageren op mensen die contact met ons opnemen. Die mailbox is een
standaard Gmail-account, verwerkt door Google LLC onder [het privacybeleid van
Google](https://policies.google.com/privacy), en gehost op infrastructuur die zich
buiten je eigen land kan bevinden; daarom wordt die doorgifte hier vermeld. We bewaren
supportmails maximaal 24 maanden en verwijderen ze daarna; je kunt ons op elk moment
vragen een specifieke e-mail eerder te verwijderen door naar hetzelfde adres te
schrijven.

## Externe links

De betaalschermen van GeoSweeper linken naar het eigen privacybeleid van deze site en
naar de Standard EULA van Apple. Settings kan linken naar de pagina in de App Store om
een recensie te schrijven en, wanneer er een update beschikbaar is, naar de pagina van
GeoSweeper in de App Store. Aan geen van deze links worden gebruikersgegevens of een
app-specifieke identificatie toegevoegd — het zijn gewone URL's, voor iedereen
hetzelfde.

## Niets om op te wedden

GeoSweeper heeft geen in-app-valuta, geen loot, geen prijstrekkingen en geen functie
waarbij op een uitkomst wordt ingezet of gewed. Elke aankoop is een vaste, vooraf
vermelde prijs voor permanente toegang tot inhoud; er valt niets te winnen, te verliezen
of te gokken.

## Wat we NIET doen

- Geen analyse, crashrapportage of telemetrie van welke aard ook
- Geen advertenties, geen advertentienetwerken en geen advertentie-ID's
- Geen tracking tussen apps of websites, en geen databrokers
- Geen accounts, geen login, geen wachtwoorden
- Geen server voor pushmeldingen — de twee herinneringen worden op je apparaat ingepland
- Geen camera, fotobibliotheek, microfoon, contacten, precieze of globale locatie, of
  gezondheidsgegevens
- Geen training van machine-learningmodellen op je gegevens
- Geen SDK's van derden van welke aard ook — de enige code in deze app is die van
  onszelf

Dit komt overeen met het label **Data Not Collected (geen gegevens verzameld)** dat
GeoSweeper in de App Store heeft.

## Bewaren en verwijderen

Als je de app verwijdert, wordt elk bestand dat hij op je apparaat heeft opgeslagen
verwijderd — instellingen, je record per land op beide kaarten, de Classic-geschiedenis,
de voortgang in Reverse Minesweeper en beide klimtochten in Infinite Tower — en wordt
elke nog ingeplande herinnering geannuleerd, direct en volledig, omdat er nooit een
serverkopie was die wij konden bewaren of aan onze kant konden verwijderen. Een
iCloud-reservekopie van het apparaat die vóór het verwijderen is gemaakt, kan nog een
kopie bevatten; die reservekopie heb je volledig zelf in de hand via **Settings → your
name → iCloud → Manage Account Storage** op je apparaat. Supportmails worden apart
bewaard en verwijderd, zoals hierboven beschreven.

## Jouw rechten

Omdat GeoSweeper geen kopie van je in-app-gegevens bewaart, zijn de rechten op inzage,
correctie, export en verwijdering die de AVG, de UK GDPR en de CCPA/CPRA beschrijven
rechten die je al rechtstreeks uitoefent, op je eigen apparaat — er is hier geen gegeven
dat wij namens jou kunnen verstrekken of wissen. De enige plek waar we wel iets bewaren,
is een supportmail die je ons hebt gestuurd, en je kunt op elk moment vragen om die in
te zien, te corrigeren of te verwijderen door te schrijven naar ivnsjdev@gmail.com. We
verkopen of delen geen persoonlijke informatie voor contextoverschrijdende
gedragsgerichte advertenties, en hebben dat ook nooit gedaan. Als je vindt dat wij
verkeerd met je gegevens zijn omgegaan, heb je het recht een klacht in te dienen bij je
lokale toezichthouder voor gegevensbescherming.

## Kinderen

GeoSweeper heeft een leeftijdsclassificatie die geschikt is voor een algemeen publiek en
is niet specifiek op kinderen gericht. We verzamelen niet bewust persoonlijke informatie
van wie dan ook, ook niet van kinderen onder de 13, en er zit niets in de app dat dat
zou kunnen — geen chat, geen delen, geen sociale functie, geen advertenties en geen
account waarlangs een derde een kind zou kunnen bereiken.

## Wijzigingen in dit beleid

Als dit beleid verandert, verandert de datum bovenaan mee, en een wezenlijke wijziging
in wat GeoSweeper met gegevens doet, wordt ook vermeld in de release-opmerkingen van die
update.

De update van 7 december 2026 voegt de twee optionele herinneringen en de dagelijkse
updatecontrole toe, en behandelt Reverse Minesweeper, de Normal- en Expert-toren en de
bundel Unlock Everything.

## Contact

ivnsjdev@gmail.com
