# Polityka prywatności dla GeoSweeper

**Data wejścia w życie:** 7 grudnia 2026 r.

**Ostatnia aktualizacja:** 8 grudnia 2026 r.

## Krótka wersja

GeoSweeper nie gromadzi, nie przekazuje, nie sprzedaje ani nie udostępnia żadnych danych
osobowych. Każda plansza, na której grasz, każde wybrane ustawienie i każdy ukończony
kraj są przechowywane tylko na Twoim urządzeniu. Nic nie jest do nas wysyłane i w ogóle
nie ma konta do założenia. GeoSweeper łączy się z czymkolwiek tylko w trzech
przypadkach: gdy StoreKit komunikuje się z Apple podczas dokonywania lub przywracania
zakupu, gdy raz dziennie sprawdzany jest App Store pod kątem nowszej wersji GeoSweeper,
oraz gdy celowo otwierasz strony z linku w aplikacji (tę witrynę, App Store lub strony
prawne samego Apple). Wszystkie trzy przypadki opisano poniżej i żaden z nich nie
przenosi Twoich postępów ani żadnego Twojego identyfikatora. Dwa przypomnienia, które
GeoSweeper może wysłać, są planowane na Twoim urządzeniu i nigdy nie przechodzą przez
serwer.

## Kim jesteśmy

GeoSweeper tworzy Ivan Cayabyab. Pytania dotyczące tej polityki lub aplikacji można
wysyłać na adres ivnsjdev@gmail.com.

## Co i gdzie przechowuje aplikacja

Wszystko, co wymieniono poniżej, znajduje się tylko na Twoim urządzeniu, w jednym z
trzech miejsc: `UserDefaults` (niewielkie wartości ustawień), pliki JSON we własnym
folderze Application Support aplikacji lub lokalne bazy danych SQLite.

| Co | Główne miejsce przechowywania | Wysyłane automatycznie do nas? |
|---|---|---|
| Ustawienia wyświetlania — motyw planszy, kolor neonu, efekt eksplozji, dźwięk wybuchu, projekcja mapy (globus lub płaska), poziom trudności mapy (Normal lub Expert), poziom trudności Infinite Tower (Normal lub Expert), dźwięk i haptyka wł./wył. | `UserDefaults` | Nie |
| Język wybrany w aplikacji | `UserDefaults` | Nie |
| Tryb, w który grałeś ostatnio, oraz które ekrany powitalne i ekrany z zasadami gry już widziałeś | `UserDefaults` | Nie |
| Kraj, który ostatnio zacząłeś na każdej mapie, aby skrót **Continue** mógł Cię do niego zabrać | `UserDefaults` | Nie |
| Rozmiar planszy i poziom trudności, które ostatnio wybrałeś w trybie Classic | `UserDefaults` | Nie |
| Postępy w Reverse Minesweeper — które łamigłówki otworzyłeś, które rozwiązałeś i którą otworzyłeś ostatnio | `UserDefaults` | Nie |
| Dane prośby o ocenę — daty, w których GeoSweeper poprosił iOS o wyświetlenie systemowego okna oceny, oraz który kamień milowy wywołał ostatnie z nich | `UserDefaults` | Nie |
| Dane sprawdzania aktualizacji — kiedy GeoSweeper ostatnio sprawdzał App Store, najnowszy numer wersji, jaki tam zobaczył, oraz które powiadomienie o aktualizacji już widziałeś lub ukryłeś | `UserDefaults` | Nie |
| Liczniki okresu próbnego — ile z Twoich 5 darmowych krajów na mapie i 5 darmowych gier Classic już wykorzystałeś | `UserDefaults` | Nie |
| Wyniki dla każdego kraju — wygrane, przegrane, najlepszy czas i moment odblokowania, dla każdego kraju, w który grałeś, prowadzone osobno dla każdej mapy | Dwa pliki JSON w folderze Application Support aplikacji: `progress.json` dla Expert i `progress-normal.json` dla Normal | Nie |
| Historia trybu Classic — rozmiar planszy, poziom trudności, liczba min, czas oraz wygrana lub przegrana każdej ukończonej gry Classic | Plik JSON (`Classic/history.json`) w folderze Application Support aplikacji | Nie |
| Postępy w Infinite Tower — osiągnięty rząd, zapisany widok i ukończone rzędy, prowadzone osobno dla każdej wieży | Dwie lokalne bazy danych SQLite: `Tower/world.sqlite` dla Expert i `Tower/world-normal.sqlite` dla Normal | Nie |
| Przypomnienia, na które się zgodziłeś — dwa zaplanowane powiadomienia opisane poniżej | Własny harmonogram powiadomień iOS na Twoim urządzeniu | Nie |

Nic z tego nie jest przesyłane, sprzedawane ani udostępniane nikomu, w tym nam. Własny
ruch StoreKit, sprawdzanie aktualizacji i linki zewnętrzne, w które stukasz (wszystko
opisane poniżej), nie przenoszą niczego z tych danych. Kopia zapasowa urządzenia iOS
może zawierać te pliki w ramach tworzenia kopii zapasowej całej aplikacji — taką kopię
inicjujesz Ty lub iOS, nigdy GeoSweeper, i pozostaje ona tam, dokąd ją wyślesz (iCloud
lub Twój komputer), a nie u nas.

## Bez konta, bez logowania, bez chmury

GeoSweeper nigdy nie prosi o imię, adres e-mail, numer telefonu, datę urodzenia ani
żadne inne dane identyfikujące — nie ma się do czego logować, bo nie ma konta. Twoje
postępy nie są synchronizowane przez iCloud, CloudKit ani żadną inną usługę: istnieją
tylko na urządzeniu, na którym grasz. Zagraj w ten sam kraj na drugim urządzeniu, a
zacznie się tam od nowa, ponieważ nigdzie nie ma kopii na serwerze, z której można by
synchronizować.

## Co celowo nie jest zapisywane

Plansza, na której właśnie grasz — każde odkryte pole, każda postawiona flaga — jest
przechowywana tylko w pamięci podczas gry. Dotyczy to mapy (Normal lub Expert), trybu
Classic oraz Reverse Minesweeper, gdzie miny postawione na nierozwiązanej łamigłówce nie
są zapisywane. Zamknij aplikację w trakcie gry, a ta plansza zniknie; nigdy nie jest
zapisywana na dysku i nie ma automatycznego zapisu, z którego można by wznowić
niedokończoną planszę. Tylko *ukończona* gra (wygrana lub przegrana) aktualizuje wyniki
dla kraju lub historię Classic i tylko rozwiązana łamigłówka oznacza łamigłówkę Reverse
Minesweeper jako rozwiązaną. Infinite Tower jest jedynym wyjątkiem, celowo: rząd, na
którym jesteś, jest zapisywany po każdym ruchu, jak opisano powyżej.

## Jedyna rzecz, która brzmi, jakby nie była lokalna

Przy pierwszym uruchomieniu aplikacji mapa otwiera się w pobliżu Twojego kraju — na nim
albo na małym kraju w pobliżu, aby pierwsza plansza poszła szybko. Wynika to z
**ustawienia regionu** na Twoim urządzeniu (kraju powiązanego z Twoim językiem i
ustawieniami regionalnymi, tego samego, którego iOS używa do wyboru klawiatury i
kalendarza), a nie z GPS, Wi-Fi ani żadnej innej formy śledzenia lokalizacji. GeoSweeper
nie prosi o dostęp do lokalizacji i nie mógłby odczytać Twoich współrzędnych, nawet
gdyby chciał.

## Przypomnienia

Na ekranie powitalnym, przy pierwszym otwarciu GeoSweeper, iOS pyta, czy aplikacja może
wysyłać Ci powiadomienia. To jedyny raz, kiedy GeoSweeper o to pyta, i możesz odmówić;
aplikacja działa dokładnie tak samo w obu przypadkach. Jeśli się zgodzisz, GeoSweeper
zaplanuje najwyżej dwa przypomnienia: jedno trzy dni po ostatnim otwarciu aplikacji i
jedno siedem dni po nim, każde dostarczane o 19:00 Twojego czasu lokalnego. Za każdym
razem, gdy otwierasz aplikację, oba są przesuwane, więc ktoś, kto dalej gra, nigdy nie
zobaczy żadnego z nich, a po drugim nie ma już kolejnych.

Przypomnienia są powiadomieniami lokalnymi: planuje je na Twoim urządzeniu sam iOS, nie
są wysyłane z serwera, a GeoSweeper nie ma usługi powiadomień push, tokenu urządzenia
ani żadnego sposobu, by wysłać Ci cokolwiek spoza aplikacji. Ich treść jest stała —
krótkie zaproszenie do powrotu na mapę — i nie zawiera żadnych danych o postępach ani
niczego promocyjnego. Możesz je w każdej chwili wyłączyć w
**Settings → Notifications → GeoSweeper** na swoim urządzeniu; aplikacja nie zapyta
ponownie.

## Sprawdzanie aktualizacji

Najwyżej raz dziennie, gdy otwierasz GeoSweeper, aplikacja pyta publiczną usługę
wyszukiwania App Store firmy Apple (`itunes.apple.com/lookup`), która wersja GeoSweeper
jest obecnie w App Store. Zapytanie zawiera tylko własny identyfikator App Store
aplikacji GeoSweeper, który jest taki sam dla wszystkich — żadnego konta, żadnego
identyfikatora urządzenia, żadnych postępów i niczego o tym, jak grasz. Odpowiedzią jest
numer wersji. Jeśli jest nowszy niż ten, którego używasz, na przycisku Settings pojawia
się kropka, a w Settings powiadomienie z linkiem do strony aplikacji w App Store. Numer
wersji jest przechowywany na Twoim urządzeniu, aby powiadomienie mogło samo zniknąć po
aktualizacji.

Jak przy każdym zapytaniu w internecie, serwer Apple widzi adres IP Twojego urządzenia,
gdy odpowiada. Zajmuje się tym Apple zgodnie z [Polityką prywatności
Apple](https://www.apple.com/legal/privacy/), a nie my: GeoSweeper nigdy nie otrzymuje
Twojego adresu IP, a my nie mamy serwera, do którego zapytanie mogłoby trafić. Jeśli
sprawdzenie się nie powiedzie, na przykład dlatego, że jesteś offline, nic się nie
dzieje, a aplikacja spróbuje ponownie później.

## Uprawnienia

Jedynym uprawnieniem, o które GeoSweeper kiedykolwiek prosi, jest wysyłanie powiadomień,
na potrzeby dwóch opisanych wyżej przypomnień. Nigdy nie prosi o dostęp do aparatu,
biblioteki zdjęć, mikrofonu, lokalizacji, kontaktów, kalendarza, danych o zdrowiu ani
danych o ruchu. Odpowiada to plikowi `Info.plist` aplikacji: nie ma w nim ani jednego
wpisu z opisem użycia, ponieważ uprawnienie do powiadomień go nie wymaga.

## Zakupy

GeoSweeper można pobrać za darmo, a każdy z jego czterech trybów ma własny darmowy okres
próbny. Twoje pierwsze 5 krajów — na dowolnej mapie, z dowolnego poziomu, łącznie z
Beginner — jest darmowych, a gdy już zagrasz w dany kraj, pozostaje on dostępny do
ponownej gry na zawsze, na obu mapach, nawet po wyczerpaniu tego okresu próbnego. Tryb
Classic daje Ci w ten sam sposób 5 darmowych gier. Infinite Tower jest darmowy do rzędu
5, zarówno na wieży Normal, jak i na wieży Expert. Reverse Minesweeper pozwala za darmo
otworzyć 2 różne łamigłówki, a każda otwarta łamigłówka pozostaje dostępna do ponownej
gry na zawsze. Poza tymi limitami istnieją cztery niezależne zakupy i jeden pakiet,
wszystkie jednorazowe, niekonsumpcyjne, oferowane przez StoreKit firmy Apple i w całości
przetwarzane przez Apple:

- **All Countries** — na stałe odblokowuje wszystkie 204 kraje zarówno na mapie Normal,
  jak i na mapie Expert.
- **Classic Lifetime** — na stałe odblokowuje nieograniczone gry Classic po
  wykorzystaniu Twoich 5 darmowych.
- **Infinite Tower Lifetime** — na stałe odblokowuje wspinaczkę powyżej rzędu 5 na obu
  wieżach.
- **Unlock Reverse** — na stałe odblokowuje łamigłówkę Reverse Minesweeper dla każdego
  kraju.
- **Unlock Everything** — jeden zakup, który daje naraz wszystkie cztery powyższe. Jest
  oferowany tylko wtedy, gdy nie posiadasz żadnego z tych czterech.

Żaden z nich się nie odnawia, a GeoSweeper nie oferuje żadnej subskrypcji.

Każdą płatność przetwarza Apple, a nie GeoSweeper. Żaden numer karty, adres
rozliczeniowy ani dane logowania do Apple Account nie są dla nas nigdy widoczne —
StoreKit przekazuje aplikacji tylko to, czego potrzebuje, by wyświetlić ekran zakupu i
przyznać dostęp: cenę do wyświetlenia oraz to, czy obecnie posiadasz każdy z produktów.
Te odpowiedzi pozostają na Twoim urządzeniu; GeoSweeper nie prowadzi własnego serwera
zakupów i nie ma ich dokąd wysłać. Przywracanie zakupów prosi Apple o ponowne
potwierdzenie, co posiada Twój Apple Account, i stosuje odpowiedź lokalnie — nie tworzy
ani nie przesyła żadnego nowego rekordu.

Zobacz też dokumenty Apple [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) oraz [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), które regulują
sam zakup.

## Korespondencja z pomocą techniczną

Jeśli napiszesz na ivnsjdev@gmail.com, otrzymamy Twój adres e-mail, wszystko, co
napiszesz, oraz każdy załącznik, który zdecydujesz się dodać. Używamy tego wyłącznie,
aby Ci odpowiedzieć i rozwiązać problem, w sprawie którego piszesz — naszą podstawą
prawną jest nasz prawnie uzasadniony interes w odpowiadaniu osobom, które się z nami
kontaktują. Ta skrzynka to zwykłe konto Gmail, przetwarzane przez Google LLC zgodnie z
[Polityką prywatności Google](https://policies.google.com/privacy) i utrzymywane na
infrastrukturze, która może znajdować się poza Twoim krajem, dlatego ten transfer jest
tu ujawniony. Przechowujemy e-maile do pomocy technicznej przez maksymalnie 24 miesiące,
a następnie je usuwamy; w każdej chwili możesz poprosić o wcześniejsze usunięcie
konkretnego e-maila, pisząc na ten sam adres.

## Linki zewnętrzne

Ekrany zakupu w GeoSweeper zawierają linki do polityki prywatności tej witryny i do
Standard EULA firmy Apple. Settings może zawierać link do strony pisania recenzji w App
Store oraz, gdy dostępna jest aktualizacja, do strony GeoSweeper w App Store. Do żadnego
z tych linków nie są dołączane żadne dane użytkownika ani identyfikator specyficzny dla
aplikacji — to zwykłe adresy URL, takie same dla wszystkich.

## Nic do obstawiania

GeoSweeper nie ma waluty w aplikacji, łupów, losowań nagród ani żadnej funkcji, w której
stawia się lub obstawia wynik. Każdy zakup to stała, jawna cena za stały dostęp do
treści; niczego nie można wygrać, przegrać ani postawić.

## Czego NIE robimy

- Żadnej analityki, raportowania awarii ani telemetrii jakiegokolwiek rodzaju
- Żadnych reklam, sieci reklamowych ani identyfikatorów reklamowych
- Żadnego śledzenia między aplikacjami lub witrynami i żadnych brokerów danych
- Żadnych kont, logowania ani haseł
- Żadnego serwera powiadomień push — dwa przypomnienia są planowane na Twoim urządzeniu
- Żadnego aparatu, biblioteki zdjęć, mikrofonu, kontaktów, dokładnej ani przybliżonej
  lokalizacji, ani danych o zdrowiu
- Żadnego trenowania modeli uczenia maszynowego na Twoich danych
- Żadnych zewnętrznych SDK jakiegokolwiek rodzaju — jedyny kod w tej aplikacji jest nasz

Odpowiada to etykiecie **Data Not Collected (dane nie są zbierane)**, którą GeoSweeper ma
w App Store.

## Przechowywanie i usuwanie

Usunięcie aplikacji usuwa każdy plik, który zapisała na Twoim urządzeniu — ustawienia,
Twoje wyniki dla krajów na obu mapach, historię Classic, postępy w Reverse Minesweeper i
obie wspinaczki w Infinite Tower — oraz anuluje wszystkie wciąż zaplanowane
przypomnienia, natychmiast i całkowicie, ponieważ nigdy nie istniała kopia na serwerze,
którą moglibyśmy przechowywać lub usuwać po naszej stronie. Kopia zapasowa urządzenia w
iCloud wykonana przed usunięciem może nadal zawierać kopię; ta kopia zapasowa jest w
pełni pod Twoją kontrolą poprzez
**Settings → your name → iCloud → Manage Account Storage** na Twoim urządzeniu. E-maile
do pomocy technicznej są przechowywane i usuwane osobno, jak opisano powyżej.

## Twoje prawa

Ponieważ GeoSweeper nie przechowuje żadnej kopii Twoich danych z aplikacji, prawa
dostępu, sprostowania, eksportu i usunięcia opisane w RODO, brytyjskim RODO (UK GDPR) i
CCPA/CPRA wykonujesz już bezpośrednio, na własnym urządzeniu — nie ma tu żadnego
rekordu, który moglibyśmy udostępnić lub usunąć w Twoim imieniu. Jedynym miejscem, w
którym coś przechowujemy, jest e-mail, który wysłałeś do pomocy technicznej, i w każdej
chwili możesz poprosić o wgląd w niego, jego poprawienie lub usunięcie, pisząc na
ivnsjdev@gmail.com. Nie sprzedajemy ani nie udostępniamy danych osobowych na potrzeby
reklamy behawioralnej opartej na różnych kontekstach i nigdy tego nie robiliśmy. Jeśli
uważasz, że niewłaściwie obeszliśmy się z Twoimi danymi, masz prawo złożyć skargę do
lokalnego organu ochrony danych.

## Dzieci

GeoSweeper ma klasyfikację wiekową odpowiednią dla ogółu odbiorców i nie jest skierowany
konkretnie do dzieci. Nie zbieramy świadomie danych osobowych od nikogo, w tym od dzieci
poniżej 13. roku życia, a w aplikacji nie ma niczego, co by to umożliwiało — żadnego
czatu, udostępniania, funkcji społecznościowych, reklam ani konta, przez które osoba
trzecia mogłaby dotrzeć do dziecka.

## Zmiany w tej polityce

Jeśli ta polityka się zmieni, data na górze zmieni się razem z nią, a istotna zmiana w
tym, co GeoSweeper robi z danymi, zostanie również odnotowana w informacjach o wydaniu
tej aktualizacji.

Aktualizacja z 7 grudnia 2026 r. dodaje dwa opcjonalne przypomnienia i codzienne
sprawdzanie aktualizacji oraz obejmuje Reverse Minesweeper, wieże Normal i Expert oraz
pakiet Unlock Everything.

## Kontakt

ivnsjdev@gmail.com
