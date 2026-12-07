# A GeoSweeper adatvédelmi szabályzata

**Hatálybalépés dátuma:** 2026. december 7.

**Utolsó frissítés:** 2026. december 8.

## A rövid változat

A GeoSweeper semmilyen személyes adatot nem gyűjt, nem továbbít, nem ad el és nem oszt
meg. Minden tábla, amelyen játszik, minden beállítás, amelyet kiválaszt, és minden
ország, amelyet teljesített, kizárólag az Ön eszközén tárolódik. Az alkalmazás semmit
nem küld el nekünk, és eleve nincs létrehozandó fiók. A GeoSweeper csak három esetben
kapcsolódik bárhová: amikor a StoreKit vásárláskor vagy a vásárlás visszaállításakor
kommunikál az Apple-lel, amikor naponta egyszer ellenőrzi az App Store-ban, hogy van-e a
GeoSweeper alkalmazásnak újabb verziója, és amikor Ön szándékosan megnyit egy oldalt az
alkalmazáson belüli linkről (ezt a webhelyet, az App Store-t vagy az Apple saját jogi
oldalait). Mindhárom esetet alább ismertetjük, és egyik sem továbbítja az Ön
előrehaladását vagy bármilyen Önre vonatkozó azonosítót. A GeoSweeper által küldhető két
emlékeztető az Ön eszközén van ütemezve, és soha nem halad át szerveren.

## Kik vagyunk

A GeoSweeper alkalmazást Ivan Cayabyab fejleszti. A szabályzattal vagy az alkalmazással
kapcsolatos kérdéseit az ivnsjdev@gmail.com címre küldheti.

## Mit és hol tárol az alkalmazás

Minden, ami alább szerepel, kizárólag az Ön eszközén található, három hely egyikén:
`UserDefaults` (kis beállítási értékek), JSON-fájlok az alkalmazás saját Application
Support mappájában, vagy helyi SQLite-adatbázisok.

| Mi | Elsődleges tárolás | Automatikusan elküldjük magunknak? |
|---|---|---|
| Megjelenítési beállítások — táblatéma, neonszín, robbanási effektus, robbanás hangja, térképvetület (földgömb vagy sík), térkép nehézsége (Normal vagy Expert), az Infinite Tower nehézsége (Normal vagy Expert), hang és haptika be/ki | `UserDefaults` | Nem |
| Az alkalmazásban kiválasztott nyelv | `UserDefaults` | Nem |
| Az utoljára játszott mód, valamint hogy mely üdvözlő és játékszabály-képernyőket látta már | `UserDefaults` | Nem |
| Az ország, amelyet az egyes térképeken utoljára elkezdett, hogy a **Continue** gyorsgomb visszavihesse oda | `UserDefaults` | Nem |
| A Classic módban utoljára választott táblaméret és nehézség | `UserDefaults` | Nem |
| Reverse Minesweeper előrehaladás — mely rejtvényeket nyitotta meg, melyeket oldotta meg, és melyiket nyitotta meg utoljára | `UserDefaults` | Nem |
| Értékelési kérések nyilvántartása — azok a dátumok, amikor a GeoSweeper megkérte az iOS-t a beépített értékelőablak megjelenítésére, és hogy melyik mérföldkő váltotta ki a legutóbbit | `UserDefaults` | Nem |
| Frissítés-ellenőrzés nyilvántartása — mikor ellenőrizte a GeoSweeper utoljára az App Store-t, az ott látott legújabb verziószám, és hogy mely frissítési értesítést látta vagy rejtette már el | `UserDefaults` | Nem |
| Próbaidőszak-számlálók — az 5 ingyenes térképes országból és az 5 ingyenes Classic játékból mennyit használt fel | `UserDefaults` | Nem |
| Országonkénti eredmények — győzelmek, vereségek, legjobb idő és a feloldás időpontja minden országhoz, amellyel játszott, térképenként külön vezetve | Két JSON-fájl az alkalmazás Application Support mappájában: `progress.json` az Expert és `progress-normal.json` a Normal térképhez | Nem |
| Classic mód előzményei — a tábla mérete, nehézsége, az aknák száma, az idő, valamint a győzelem vagy vereség minden befejezett Classic játéknál | Egy JSON-fájl (`Classic/history.json`) az alkalmazás Application Support mappájában | Nem |
| Infinite Tower előrehaladás — az elért sor, a mentett nézet és a teljesített sorok, toronyonként külön vezetve | Két helyi SQLite-adatbázis: `Tower/world.sqlite` az Expert és `Tower/world-normal.sqlite` a Normal toronyhoz | Nem |
| Az Ön által engedélyezett emlékeztetők — az alább ismertetett két ütemezett értesítés | Az iOS saját értesítésütemezője, az Ön eszközén | Nem |

Ezek közül semmit nem továbbítunk, nem adunk el és nem osztunk meg senkivel, beleértve
saját magunkat is. A StoreKit saját forgalma, a frissítés-ellenőrzés és a megérintett
külső linkek (mindegyiket lásd alább) ezek közül semmit nem visznek magukkal. Az
iOS-eszköz biztonsági mentése tartalmazhatja ezeket a fájlokat az alkalmazás egészének
mentése részeként — ezt a mentést Ön vagy az iOS indítja, soha nem a GeoSweeper, és ott
marad, ahová Ön küldi (iCloud vagy a számítógépe), nem nálunk.

## Nincs fiók, nincs bejelentkezés, nincs felhő

A GeoSweeper soha nem kér nevet, e-mail-címet, telefonszámot, születési dátumot vagy
bármilyen más azonosító adatot — nincs mivel bejelentkezni, mert nincs fiók. Az
előrehaladása nem szinkronizálódik az iCloudon, a CloudKiten vagy bármely más
szolgáltatáson keresztül: kizárólag azon az eszközön létezik, amelyen játszik. Ha
ugyanazzal az országgal egy második eszközön játszik, ott elölről kezdődik, mert sehol
nincs szerveren tárolt példány, amelyből szinkronizálni lehetne.

## Amit szándékosan nem mentünk

Az éppen folyamatban lévő tábla — minden felfedett mező, minden lerakott zászló — játék
közben csak a memóriában létezik. Ez érvényes a térképen (Normal vagy Expert), a Classic
módban és a Reverse Minesweeper módban, ahol a megoldatlan rejtvényre lerakott aknák nem
mentődnek el. Ha játék közben bezárja az alkalmazást, az a tábla elvész; soha nem íródik
lemezre, és nincs automatikus mentés, amelyből egy befejezetlen táblát folytatni
lehetne. Csak egy *befejezett* játék (győzelem vagy vereség) frissíti az országonkénti
eredményeket vagy a Classic előzményeit, és csak egy megoldott rejtvény jelöli
megoldottként a Reverse Minesweeper rejtvényt. Az Infinite Tower az egyetlen kivétel,
szándékosan: az a sor, amelyen áll, minden lépés után mentésre kerül, ahogy fent
leírtuk.

## Az egyetlen dolog, ami úgy hangzik, mintha nem helyi lenne

Az alkalmazás első indításakor a térkép az Ön saját országa közelében nyílik meg — magán
az országon vagy egy közeli kis országon, hogy az első tábla gyors legyen. Ez az eszköz
**régióbeállításából** származik (a nyelvéhez és területi beállításaihoz kötött
országból, ugyanabból, amelyet az iOS a billentyűzet és a naptár kiválasztásához
használ) — nem GPS-ből, Wi-Fi-ből vagy a helymeghatározás bármely más formájából. A
GeoSweeper nem kér hozzáférést a helyadatokhoz, és nem tudná kiolvasni a koordinátáit,
még ha akarná sem.

## Emlékeztetők

A GeoSweeper első megnyitásakor az üdvözlőképernyőn az iOS megkérdezi, hogy az
alkalmazás küldhet-e Önnek értesítéseket. A GeoSweeper csak ekkor kérdez rá, és Ön nemet
mondhat; az alkalmazás mindkét esetben pontosan ugyanúgy működik. Ha engedélyezi, a
GeoSweeper legfeljebb két emlékeztetőt ütemez: egyet három nappal azután, hogy utoljára
megnyitotta az alkalmazást, és egyet hét nappal azután, mindkettőt helyi idő szerint 19
órakor kézbesítve. Minden alkalommal, amikor megnyitja az alkalmazást, mindkettő
későbbre tolódik, így aki tovább játszik, egyiket sem látja soha, a második után pedig
nem jön több.

Az emlékeztetők helyi értesítések: magát az iOS ütemezi őket az Ön eszközén, nem
szerverről érkeznek, és a GeoSweeper nem rendelkezik push-értesítési szolgáltatással,
eszköztokennel, sem semmilyen módon nem tud Önnek bármit küldeni az alkalmazáson
kívülről. A szövegük rögzített — rövid meghívás vissza a térképhez —, és nem tartalmaz
előrehaladási adatokat és semmi promóciós tartalmat. Bármikor kikapcsolhatja őket az
eszközén a **Settings → Notifications → GeoSweeper** alatt; az alkalmazás többé nem
kérdez rá.

## Frissítések ellenőrzése

Legfeljebb naponta egyszer, amikor megnyitja a GeoSweeper alkalmazást, az megkérdezi az
Apple nyilvános App Store-keresőszolgáltatását (`itunes.apple.com/lookup`), hogy a
GeoSweeper melyik verziója érhető el jelenleg az App Store-ban. A kérés csak a
GeoSweeper saját App Store-azonosítóját tartalmazza, amely mindenkinél ugyanaz — sem
fiókot, sem eszközazonosítót, sem előrehaladást, sem semmit arról, hogyan játszik. A
válasz egy verziószám. Ha ez újabb, mint az Ön által használt verzió, egy pötty jelenik
meg a Settings gombon, a Settings alatt pedig egy értesítés, amely az alkalmazás App
Store-oldalára mutató linket kínál. A verziószám az Ön eszközén marad, hogy az értesítés
magától eltűnhessen, miután frissített.

Mint minden internetes kérésnél, az Apple szervere válaszadáskor látja az eszköze
IP-címét. Ezt az Apple kezeli az [Apple adatvédelmi
szabályzata](https://www.apple.com/legal/privacy/) szerint, nem mi: a GeoSweeper soha
nem kapja meg az Ön IP-címét, és nekünk nincs olyan szerverünk, amelyhez a kérés
eljuthatna. Ha az ellenőrzés sikertelen, például mert Ön offline, semmi sem történik, és
az alkalmazás később újra megpróbálja.

## Engedélyek

Az egyetlen engedély, amelyet a GeoSweeper valaha kér, az értesítések küldése, a fent
ismertetett két emlékeztetőhöz. Soha nem kér hozzáférést a kamerához, a fotókönyvtárhoz,
a mikrofonhoz, a helyadatokhoz, a névjegyekhez, a naptárhoz, az egészségügyi adatokhoz
vagy a mozgásadatokhoz. Ez megfelel az alkalmazás `Info.plist` fájljának: egyetlen
használatleíró bejegyzés sincs benne, mert az értesítési engedélyhez nem kell ilyen.

## Vásárlások

A GeoSweeper ingyenesen letölthető, és mind a négy módjának saját ingyenes próbaidőszaka
van. Az első 5 országa — bármelyik térképen, bármelyik szintről, a Beginner szintet is
beleértve — ingyenesen játszható, és ha egyszer játszott egy országgal, az végleg
újrajátszható marad mindkét térképen, még a próbaidőszak kimerülése után is. A Classic
mód ugyanígy 5 ingyenes játékot ad. Az Infinite Tower az 5. sorig ingyenes, a Normal és
az Expert toronyban egyaránt. A Reverse Minesweeper módban 2 különböző rejtvényt nyithat
meg ingyen, és minden megnyitott rejtvény végleg újrajátszható marad. Ezeken a határokon
túl négy független vásárlás és egy csomag érhető el, mind egyszeri, nem fogyóeszköz
jellegű, az Apple StoreKit rendszerén keresztül kínálva és teljes egészében az Apple
által feldolgozva:

- **All Countries** — véglegesen feloldja mind a 204 országot a Normal és az Expert
  térképen egyaránt.
- **Classic Lifetime** — véglegesen feloldja a korlátlan Classic játékot, miután az 5
  ingyenes játékát felhasználta.
- **Infinite Tower Lifetime** — véglegesen feloldja az 5. soron túli mászást mindkét
  toronyban.
- **Unlock Reverse** — véglegesen felold egy Reverse Minesweeper rejtvényt minden
  országhoz.
- **Unlock Everything** — egyetlen vásárlás, amely egyszerre adja meg mind a négy
  fentit. Csak addig kínáljuk, amíg a négy közül egyik sem az Öné.

Egyik sem újul meg, és a GeoSweeper semmilyen előfizetést nem kínál.

Minden fizetést az Apple dolgoz fel, nem a GeoSweeper. Kártyaszám, számlázási cím vagy
Apple Account hitelesítő adat soha nem látható számunkra — a StoreKit csak azt közli az
alkalmazással, amire a vásárlási képernyő megjelenítéséhez és a hozzáférés megadásához
szüksége van: a megjelenítendő árat, és hogy jelenleg az Öné-e az egyes tételek. Ezek a
válaszok az Ön eszközén maradnak; a GeoSweeper nem üzemeltet saját vásárlási szervert,
és nincs hová elküldenie őket. A vásárlások visszaállítása megkéri az Apple-t, hogy
erősítse meg újra, mi tartozik az Ön Apple Accountjához, és a választ helyben alkalmazza
— nem hoz létre és nem továbbít új rekordot.

Lásd még az Apple [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) és [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/) dokumentumát,
amelyek magát a vásárlást szabályozzák.

## Levelezés az ügyfélszolgálattal

Ha az ivnsjdev@gmail.com címre ír, megkapjuk az e-mail-címét, mindazt, amit ír, és
bármely csatolmányt, amelyet hozzáad. Ezeket kizárólag arra használjuk, hogy
válaszoljunk Önnek, és megoldjuk a problémát, amely miatt írt — jogalapunk a jogos
érdekünk abban, hogy válaszoljunk a minket megkereső embereknek. Ez a postafiók egy
szabványos Gmail-fiók, amelyet a Google LLC kezel a [Google adatvédelmi
szabályzata](https://policies.google.com/privacy) szerint, és olyan infrastruktúrán fut,
amely az Ön országán kívül is lehet, ezért tüntetjük fel itt ezt az adattovábbítást. Az
ügyfélszolgálati e-maileket legfeljebb 24 hónapig őrizzük meg, majd töröljük; bármikor
kérheti egy adott e-mail korábbi törlését, ha ugyanerre a címre ír.

## Külső hivatkozások

A GeoSweeper vásárlási képernyői ennek a webhelynek az adatvédelmi szabályzatára és az
Apple Standard EULA dokumentumára hivatkoznak. A Settings hivatkozhat az App Store
értékelésíró oldalára, és ha frissítés érhető el, a GeoSweeper App Store-oldalára. Egyik
hivatkozáshoz sem fűzünk felhasználói adatot vagy alkalmazásspecifikus azonosítót — ezek
egyszerű URL-ek, mindenkinél ugyanazok.

## Nincs mire fogadni

A GeoSweeper nem tartalmaz alkalmazáson belüli pénznemet, zsákmányt, nyereménysorsolást,
sem olyan funkciót, ahol egy kimenetelre tétet lehetne tenni vagy fogadni lehetne.
Minden vásárlás rögzített, előre közölt ár a tartalomhoz való végleges hozzáférésért;
semmit nem lehet nyerni, veszíteni vagy kockára tenni.

## Amit NEM teszünk

- Semmilyen analitika, hibajelentés vagy telemetria
- Nincs hirdetés, nincsenek hirdetési hálózatok és hirdetési azonosítók
- Nincs alkalmazásokon vagy webhelyeken átívelő követés, és nincsenek adatbrókerek
- Nincsenek fiókok, bejelentkezés, jelszavak
- Nincs push-értesítési szerver — a két emlékeztető az Ön eszközén van ütemezve
- Nincs kamera, fotókönyvtár, mikrofon, névjegyek, pontos vagy hozzávetőleges helyadat,
  sem egészségügyi adat
- Nem tanítunk gépi tanulási modelleket az Ön adatain
- Semmilyen harmadik féltől származó SDK — az alkalmazás egyetlen kódja a sajátunk

Ez megegyezik a **Data Not Collected (nem gyűjtött adatok)** címkével, amelyet a
GeoSweeper az App Store-ban visel.

## Megőrzés és törlés

Az alkalmazás törlése minden fájlt töröl, amelyet az eszközén tárolt — a beállításokat,
az országonkénti eredményeit mindkét térképen, a Classic előzményeit, a Reverse
Minesweeper előrehaladását és mindkét Infinite Tower mászását —, és törli a még
ütemezett emlékeztetőket, azonnal és teljesen, mert soha nem volt szerveren tárolt
példány, amelyet megtarthatnánk vagy a mi oldalunkon törölhetnénk. A törlés előtt
készült iCloud-eszközmentés még tartalmazhat egy másolatot; ez a mentés teljes egészében
az Ön irányítása alatt áll az eszközén a
**Settings → your name → iCloud → Manage Account Storage** menüpontban. Az
ügyfélszolgálati e-maileket a fent leírtak szerint külön őrizzük meg és töröljük.

## Az Ön jogai

Mivel a GeoSweeper semmilyen példányt nem tárol az Ön alkalmazáson belüli adatairól, a
GDPR, az egyesült királysági GDPR és a CCPA/CPRA által leírt hozzáférési, helyesbítési,
adathordozási és törlési jogokat Ön már közvetlenül gyakorolja, a saját eszközén —
nálunk nincs olyan rekord, amelyet az Ön nevében kiadhatnánk vagy törölhetnénk. Az
egyetlen hely, ahol ténylegesen tárolunk valamit, egy Ön által nekünk küldött
ügyfélszolgálati e-mail, amelynek megtekintését, helyesbítését vagy törlését bármikor
kérheti az ivnsjdev@gmail.com címre írva. Nem adunk el és nem osztunk meg személyes
adatokat kontextusokon átívelő viselkedésalapú hirdetés céljára, és soha nem is tettük.
Ha úgy véli, hogy nem megfelelően kezeltük az adatait, joga van panaszt tenni a helyi
adatvédelmi hatóságnál.

## Gyermekek

A GeoSweeper általános közönség számára megfelelő korhatár-besorolással rendelkezik, és
nem kifejezetten gyermekeknek szól. Tudatosan senkitől nem gyűjtünk személyes adatokat,
a 13 év alatti gyermekeket is beleértve, és az alkalmazásban nincs semmi, ami erre képes
lenne — nincs csevegés, megosztás, közösségi funkció, hirdetés, sem olyan fiók, amelyen
keresztül egy harmadik fél elérhetne egy gyermeket.

## A szabályzat változásai

Ha ez a szabályzat megváltozik, a fenti dátum is vele együtt változik, és a GeoSweeper
adatkezelését érintő lényeges változást az adott frissítés kiadási megjegyzéseiben is
jelezzük.

A 2026. december 7-i frissítés hozzáadja a két opcionális emlékeztetőt és a napi
egyszeri frissítés-ellenőrzést, továbbá kiterjed a Reverse Minesweeper módra, a Normal
és az Expert toronyra, valamint az Unlock Everything csomagra.

## Kapcsolat

ivnsjdev@gmail.com
