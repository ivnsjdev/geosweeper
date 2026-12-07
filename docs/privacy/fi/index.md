# GeoSweeperin tietosuojakäytäntö

**Voimaantulopäivä:** 7. joulukuuta 2026

**Viimeksi päivitetty:** 8. joulukuuta 2026

## Lyhyesti

GeoSweeper ei kerää, välitä, myy eikä jaa mitään henkilötietoja. Jokainen pelaamasi
pelilauta, jokainen valitsemasi asetus ja jokainen läpäisemäsi maa tallennetaan vain
laitteellesi. Meille ei lähetetä mitään, eikä luotavaa tiliä ole lainkaan. GeoSweeper
ottaa yhteyden mihinkään vain kolmessa tapauksessa: kun StoreKit viestii Applen kanssa
tehdessäsi tai palauttaessasi ostoksen, kun sovellus tarkistaa kerran päivässä App
Storesta, onko GeoSweeperista uudempaa versiota, ja kun avaat tarkoituksella sivuja
sovelluksen sisäisestä linkistä (tämä sivusto, App Store tai Applen omat juridiset
sivut). Kaikki kolme kuvataan alla, eikä mikään niistä välitä edistymistäsi tai mitään
sinua yksilöivää tunnistetta. GeoSweeperin mahdollisesti lähettämät kaksi muistutusta
ajastetaan laitteellasi, eivätkä ne koskaan kulje palvelimen kautta.

## Keitä olemme

GeoSweeperin on kehittänyt Ivan Cayabyab. Tätä käytäntöä tai sovellusta koskevat
kysymykset voi lähettää osoitteeseen ivnsjdev@gmail.com.

## Mitä sovellus tallentaa ja minne

Kaikki alla mainittu on vain laitteellasi, jossakin kolmesta paikasta: `UserDefaults`
(pienet asetusarvot), JSON-tiedostot sovelluksen omassa Application Support -kansiossa
tai paikalliset SQLite-tietokannat.

| Mitä | Ensisijainen tallennuspaikka | Lähetetäänkö meille automaattisesti? |
|---|---|---|
| Näyttöasetukset — pelilaudan teema, neonväri, räjähdystehoste, räjähdysääni, kartan projektio (maapallo tai tasokartta), kartan vaikeustaso (Normal tai Expert), Infinite Towerin vaikeustaso (Normal tai Expert), äänet ja haptiikka päällä/pois | `UserDefaults` | Ei |
| Sovelluksessa valitsemasi kieli | `UserDefaults` | Ei |
| Viimeksi pelaamasi tila sekä mitkä tervetulo- ja peliohjenäkymät olet jo nähnyt | `UserDefaults` | Ei |
| Maa, jonka viimeksi aloitit kummallakin kartalla, jotta **Continue**-pikavalinta voi viedä sinut takaisin siihen | `UserDefaults` | Ei |
| Pelilaudan koko ja vaikeustaso, jotka valitsit viimeksi Classic-tilassa | `UserDefaults` | Ei |
| Reverse Minesweeperin edistyminen — mitkä tehtävät olet avannut, mitkä ratkaissut ja minkä avasit viimeksi | `UserDefaults` | Ei |
| Arviointikehotteiden kirjanpito — päivämäärät, joina GeoSweeper on pyytänyt iOS:ää näyttämään järjestelmän oman arviointi-ikkunan, ja mikä virstanpylväs laukaisi viimeisimmän | `UserDefaults` | Ei |
| Päivitystarkistuksen kirjanpito — milloin GeoSweeper viimeksi tarkisti App Storen, uusin siellä nähty versionumero ja mikä päivitysilmoitus sinulle on jo näytetty tai minkä olet piilottanut | `UserDefaults` | Ei |
| Ilmaiskokeilun laskurit — kuinka monta kartan 5 ilmaisesta maastasi ja 5 ilmaisesta Classic-pelistäsi olet käyttänyt | `UserDefaults` | Ei |
| Maakohtainen ennätys — voitot, tappiot, paras aika ja avausajankohta jokaiselle pelaamallesi maalle, erikseen kummallekin kartalle | Kaksi JSON-tiedostoa sovelluksen Application Support -kansiossa: `progress.json` Expertille ja `progress-normal.json` Normalille | Ei |
| Classic-tilan historia — jokaisen päättyneen Classic-pelin laudan koko, vaikeustaso, miinojen määrä, aika sekä voitto tai tappio | JSON-tiedosto (`Classic/history.json`) sovelluksen Application Support -kansiossa | Ei |
| Infinite Towerin edistyminen — saavuttamasi rivi, tallennettu näkymäsi ja läpäisemäsi rivit, erikseen kummallekin tornille | Kaksi paikallista SQLite-tietokantaa: `Tower/world.sqlite` Expertille ja `Tower/world-normal.sqlite` Normalille | Ei |
| Sallimasi muistutukset — alla kuvatut kaksi ajastettua ilmoitusta | iOS:n oma ilmoitusten ajastin, laitteellasi | Ei |

Mitään tästä ei välitetä, myydä eikä jaeta kenellekään, ei myöskään meille. StoreKitin
oma liikenne, päivitystarkistus ja napauttamasi ulkoiset linkit (kaikki kuvattu alla)
eivät välitä mitään tästä. iOS-laitteen varmuuskopio voi sisältää nämä tiedostot osana
koko sovelluksen varmuuskopiointia — sen varmuuskopion käynnistät sinä tai iOS, ei
koskaan GeoSweeper, ja se pysyy siellä, minne sen lähetät (iCloud tai tietokoneesi), ei
meillä.

## Ei tiliä, ei kirjautumista, ei pilveä

GeoSweeper ei koskaan kysy nimeä, sähköpostiosoitetta, puhelinnumeroa, syntymäaikaa tai
muita tunnistetietoja — kirjautua ei voi millään, koska tiliä ei ole. Edistymistäsi ei
synkronoida iCloudin, CloudKitin tai minkään muun palvelun kautta: se on vain
laitteella, jolla pelaat. Jos pelaat samaa maata toisella laitteella, se alkaa siellä
alusta, koska missään ei ole palvelinkopiota, josta synkronoida.

## Mitä tarkoituksella ei tallenneta

Kesken oleva pelilauta — jokainen avaamasi ruutu ja jokainen asettamasi lippu — on vain
muistissa pelatessasi. Tämä pätee kartalla (Normal tai Expert), Classic-tilassa ja
Reverse Minesweeperissä, jossa ratkaisemattomaan tehtävään asettamiasi miinoja ei
tallenneta. Jos suljet sovelluksen kesken pelin, lauta katoaa; sitä ei koskaan
kirjoiteta levylle, eikä automaattista tallennusta ole, josta keskeneräistä lautaa voisi
jatkaa. Vain *päättynyt* peli (voitto tai tappio) päivittää maakohtaisen ennätyksen tai
Classic-historian, ja vain ratkaistu tehtävä merkitsee Reverse Minesweeper -tehtävän
ratkaistuksi. Infinite Tower on ainoa poikkeus, tarkoituksella: rivi, jolla olet,
tallennetaan jokaisen siirron jälkeen, kuten yllä kuvataan.

## Se yksi asia, joka kuulostaa siltä, ettei se ole paikallinen

Kun käynnistät sovelluksen ensimmäisen kerran, kartta avautuu oman maasi lähelle — sen
kohdalle tai pieneen lähimaahan, jotta ensimmäinen lauta on nopea. Tämä perustuu
laitteesi **alueasetukseen** (kieleesi ja alueasetuksiisi liitetty maa, sama, jonka
perusteella iOS valitsee näppäimistön ja kalenterin) — ei GPS:ään, Wi-Fi-verkkoon eikä
mihinkään muuhun sijainnin seurantaan. GeoSweeper ei pyydä sijainnin käyttöoikeutta eikä
voisi lukea koordinaattejasi, vaikka haluaisi.

## Muistutukset

Tervetulonäkymässä, kun avaat GeoSweeperin ensimmäisen kerran, iOS kysyy, saako sovellus
lähettää sinulle ilmoituksia. Tämä on ainoa kerta, kun GeoSweeper kysyy, ja voit
kieltäytyä; sovellus toimii täsmälleen samoin kummassakin tapauksessa. Jos sallit ne,
GeoSweeper ajastaa enintään kaksi muistutusta: yhden kolme päivää ja toisen seitsemän
päivää sen jälkeen, kun viimeksi avasit sovelluksen, kumpikin klo 19.00 paikallista
aikaa. Aina kun avaat sovelluksen, molempia siirretään myöhemmäksi, joten
pelaamista jatkava ei koskaan näe kumpaakaan, eikä toisen jälkeen tule enempää.

Muistutukset ovat paikallisia ilmoituksia: iOS itse ajastaa ne laitteellasi, niitä ei
lähetetä palvelimelta, eikä GeoSweeperilla ole push-ilmoituspalvelua, laitetunnusta
(device token) eikä mitään keinoa lähettää sinulle mitään sovelluksen ulkopuolelta.
Niiden teksti on kiinteä — lyhyt kutsu palata kartalle — eikä se sisällä edistymislukuja
eikä mitään markkinointia. Voit poistaa ne käytöstä milloin tahansa laitteesi kohdassa
**Settings → Notifications → GeoSweeper**; sovellus ei kysy uudelleen.

## Päivitysten tarkistus

Enintään kerran päivässä, kun avaat GeoSweeperin, sovellus kysyy Applen julkiselta App
Storen hakupalvelulta (`itunes.apple.com/lookup`), mikä GeoSweeperin versio on
parhaillaan App Storessa. Pyyntö sisältää vain GeoSweeperin oman App Store -tunnuksen,
joka on sama kaikille — ei tiliä, ei laitetunnistetta, ei edistymistä eikä mitään siitä,
miten pelaat. Vastaus on versionumero. Jos se on uudempi kuin käyttämäsi versio,
Settings-painikkeeseen ilmestyy piste ja Settingsissä näkyvä ilmoitus tarjoaa linkin
GeoSweeperin App Store -sivulle. Versionumero säilytetään laitteellasi, jotta ilmoitus
voi kadota itsestään, kun olet päivittänyt.

Kuten minkä tahansa internetpyynnön kohdalla, Applen palvelin näkee laitteesi
IP-osoitteen vastatessaan. Apple käsittelee sen [Applen
tietosuojakäytännön](https://www.apple.com/legal/privacy/) mukaisesti, emme me:
GeoSweeper ei koskaan saa IP-osoitettasi, eikä meillä ole palvelinta, jonne pyyntö voisi
päätyä. Jos tarkistus epäonnistuu esimerkiksi siksi, että olet offline-tilassa, mitään
ei tapahdu ja sovellus yrittää myöhemmin uudelleen.

## Käyttöoikeudet

Ainoa käyttöoikeus, jota GeoSweeper koskaan pyytää, on lupa lähettää ilmoituksia yllä
kuvattuja kahta muistutusta varten. Se ei koskaan pyydä pääsyä kameraan, kuvakirjastoon,
mikrofoniin, sijaintiin, yhteystietoihin, kalenteriin, terveystietoihin tai
liiketietoihin. Tämä vastaa sovelluksen `Info.plist`-tiedostoa: siinä ei ole yhtään
käyttötarkoituksen kuvausta, koska ilmoituslupa ei sellaista vaadi.

## Ostot

GeoSweeperin lataaminen on ilmaista, ja jokaisella sen neljästä tilasta on oma ilmainen
kokeilunsa. Ensimmäiset 5 maatasi — kummalla tahansa kartalla, millä tahansa tasolla,
Beginner mukaan lukien — ovat ilmaisia pelata, ja kun olet pelannut maata, se pysyy
pelattavissa pysyvästi, kummallakin kartalla, vaikka kokeilu olisi käytetty.
Classic-tila antaa sinulle samalla tavalla 5 ilmaista peliä. Infinite Tower on ilmainen
riville 5 asti, niin Normal-tornissa kuin Expert-tornissakin. Reverse Minesweeperissä
voit avata 2 eri tehtävää ilmaiseksi, ja jokainen avaamasi tehtävä pysyy pelattavissa
pysyvästi. Näiden rajojen jälkeen tarjolla on neljä toisistaan riippumatonta ostosta ja
yksi paketti, kaikki kertaostoksia, ei-kuluvia, Applen StoreKitin kautta tarjottuja ja
kokonaan Applen käsittelemiä:

- **All Countries** — avaa pysyvästi kaikki 204 maata sekä Normal- että Expert-kartalla.
- **Classic Lifetime** — avaa pysyvästi rajattomat Classic-pelit, kun 5 ilmaista
  peliäsi on käytetty.
- **Infinite Tower Lifetime** — avaa pysyvästi kiipeämisen rivin 5 yli molemmissa
  torneissa.
- **Unlock Reverse** — avaa pysyvästi Reverse Minesweeper -tehtävän jokaiselle maalle.
- **Unlock Everything** — yksi ostos, joka antaa kaikki neljä yllä mainittua kerralla.
  Sitä tarjotaan vain niin kauan kuin et omista yhtäkään näistä neljästä.

Mikään näistä ei uusiudu, eikä GeoSweeper tarjoa minkäänlaista tilausta.

Apple, ei GeoSweeper, käsittelee jokaisen maksun. Korttinumero, laskutusosoite tai
Apple-tilisi tunnistetiedot eivät koskaan näy meille — StoreKit kertoo sovellukselle
vain sen, mitä se tarvitsee ostonäkymän näyttämiseen ja käyttöoikeuden myöntämiseen:
näytettävän hinnan ja sen, omistatko tällä hetkellä kunkin tuotteen. Nämä vastaukset pysyvät
laitteellasi; GeoSweeperilla ei ole omaa ostopalvelinta eikä paikkaa, jonne ne lähettää.
Ostosten palauttaminen pyytää Applea vahvistamaan uudelleen, mitä Apple-tilisi omistaa,
ja soveltaa vastausta paikallisesti — se ei luo eikä välitä mitään uutta tietuetta.

Katso myös Applen [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) ja [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), jotka koskevat
itse ostosta.

## Tukiviestintä

Jos lähetät sähköpostia osoitteeseen ivnsjdev@gmail.com, saamme sähköpostiosoitteesi,
kaiken mitä kirjoitat ja mahdolliset liitteet, jotka päätät lisätä. Käytämme niitä vain
vastataksemme sinulle ja korjataksemme ongelman, josta kirjoitit — oikeusperusteemme on
oikeutettu etumme vastata meihin yhteyttä ottaville. Postilaatikko on tavallinen
Gmail-tili, jota Google LLC käsittelee [Googlen
tietosuojakäytännön](https://policies.google.com/privacy) mukaisesti ja jota
ylläpidetään infrastruktuurissa, joka voi sijaita oman maasi ulkopuolella, minkä vuoksi
tästä siirrosta kerrotaan tässä. Säilytämme tukisähköposteja enintään 24 kuukautta ja
poistamme ne sitten; voit milloin tahansa pyytää meitä poistamaan tietyn viestin aiemmin
kirjoittamalla samaan osoitteeseen.

## Ulkoiset linkit

GeoSweeperin ostonäkymät linkittävät tämän sivuston omaan tietosuojakäytäntöön ja Applen
Standard EULA -sopimukseen. Settings voi linkittää App Storen arvion kirjoitussivulle
ja, kun päivitys on saatavilla, GeoSweeperin App Store -sivulle. Näihin linkkeihin ei
liitetä käyttäjätietoja eikä sovelluskohtaista tunnistetta — ne ovat tavallisia
URL-osoitteita, samoja kaikille.

## Ei mitään panostettavaa

GeoSweeperissä ei ole sovelluksen sisäistä valuuttaa, ei saalista, ei arvontoja eikä
mitään toimintoa, jossa lopputuloksesta lyödään vetoa tai sille asetetaan panos.
Jokainen ostos on kiinteä, ilmoitettu hinta pysyvästä pääsystä sisältöön; mitään ei voi
voittaa, hävitä eikä pelata uhkapelinä.

## Mitä EMME tee

- Ei analytiikkaa, kaatumisraportointia eikä minkäänlaista telemetriaa
- Ei mainontaa, ei mainosverkostoja eikä mainostunnisteita
- Ei sovellusten tai sivustojen välistä seurantaa eikä tietojen välittäjiä
- Ei tilejä, ei kirjautumista, ei salasanoja
- Ei push-ilmoituspalvelinta — kaksi muistutusta ajastetaan laitteellasi
- Ei kameraa, kuvakirjastoa, mikrofonia, yhteystietoja, tarkkaa tai likimääräistä
  sijaintia eikä terveystietoja
- Ei koneoppimismallien kouluttamista tiedoillasi
- Ei minkäänlaisia kolmannen osapuolen SDK:ita — sovelluksen ainoa koodi on omaamme

Tämä vastaa **Data Not Collected (tietoja ei kerätä)** -merkintää, joka GeoSweeperilla on
App Storessa.

## Säilytys ja poistaminen

Sovelluksen poistaminen poistaa jokaisen tiedoston, jonka se on tallentanut laitteellesi
— asetukset, maakohtaisen ennätyksesi molemmilla kartoilla, Classic-historian, Reverse
Minesweeperin edistymisen ja molemmat Infinite Tower -kiipeämiset — ja peruu kaikki
vielä ajastetut muistutukset, välittömästi ja kokonaan, koska meillä ei koskaan ollut
palvelinkopiota, jota säilyttää tai poistaa omalta puoleltamme. Ennen poistoa tehty
laitteen iCloud-varmuuskopio voi yhä sisältää kopion; se varmuuskopio on täysin
hallinnassasi laitteesi kohdassa **Settings → your name → iCloud → Manage Account
Storage**. Tukisähköpostit säilytetään ja poistetaan erikseen, kuten yllä kuvataan.

## Oikeutesi

Koska GeoSweeper ei säilytä kopiota sovelluksen tiedoistasi, GDPR:n, Iso-Britannian
GDPR:n ja CCPA/CPRA:n kuvaamia oikeuksia tietojen saantiin, oikaisuun, siirtoon ja
poistoon käytät jo suoraan omalla laitteellasi — meillä ei ole tietuetta, jonka voisimme
toimittaa tai poistaa puolestasi. Ainoa paikka, jossa meillä on jotain, on meille
lähettämäsi tukisähköposti, ja voit milloin tahansa pyytää nähdä, korjata tai poistaa
sen kirjoittamalla osoitteeseen ivnsjdev@gmail.com. Emme myy emmekä jaa henkilötietoja
kontekstien väliseen käyttäytymisperusteiseen mainontaan, emmekä ole koskaan tehneet
niin. Jos katsot, että olemme käsitelleet tietojasi väärin, sinulla on oikeus tehdä
valitus paikalliselle tietosuojaviranomaiselle.

## Lapset

GeoSweeperilla on suurelle yleisölle sopiva ikäluokitus, eikä sitä ole suunnattu
erityisesti lapsille. Emme tietoisesti kerää henkilötietoja keneltäkään, alle
13-vuotiaat lapset mukaan lukien, eikä sovelluksessa ole mitään, millä sen voisi tehdä —
ei chattia, ei jakamista, ei sosiaalisia toimintoja, ei mainontaa eikä tiliä, jonka
kautta kolmas osapuoli voisi tavoittaa lapsen.

## Muutokset tähän käytäntöön

Jos tämä käytäntö muuttuu, sivun yläreunan päivämäärä muuttuu sen mukana, ja olennainen
muutos siihen, mitä GeoSweeper tekee tiedoilla, mainitaan myös kyseisen päivityksen
julkaisutiedoissa.

Päivitys 7. joulukuuta 2026 lisää kaksi valinnaista muistutusta ja kerran päivässä
tehtävän päivitystarkistuksen sekä kattaa Reverse Minesweeperin, Normal- ja
Expert-tornit ja Unlock Everything -paketin.

## Yhteystiedot

ivnsjdev@gmail.com
