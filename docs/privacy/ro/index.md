# Politica de Confidențialitate pentru GeoSweeper

**Data intrării în vigoare:** 7 decembrie 2026

**Ultima actualizare:** 8 decembrie 2026

## Versiunea pe scurt

GeoSweeper nu colectează, nu transmite, nu vinde și nu partajează nicio informație
personală. Fiecare tablă pe care o joci, fiecare setare pe care o alegi și fiecare țară pe
care ai finalizat-o este stocată doar pe dispozitivul tău. Nimic nu ne este trimis, și nici
măcar nu există un cont de creat. GeoSweeper se conectează la ceva doar în trei cazuri:
StoreKit care comunică cu Apple atunci când faci sau restaurezi o achiziție, o verificare
zilnică în App Store pentru a vedea dacă există o versiune mai nouă a GeoSweeper, și
paginile pe care le deschizi în mod deliberat printr-un link din aplicație (acest site, App
Store sau propriile pagini legale ale Apple). Toate trei sunt descrise mai jos, și niciunul
nu transportă progresul tău sau vreun identificator al tău. Cele două mementouri pe care
GeoSweeper le poate trimite sunt programate pe dispozitivul tău și nu trec niciodată
printr-un server.

## Cine suntem

GeoSweeper este dezvoltat de Ivan Cayabyab. Întrebările despre această politică sau despre
aplicație pot fi trimise la ivnsjdev@gmail.com.

## Ce stochează aplicația, și unde

Tot ce urmează există doar pe dispozitivul tău, în unul din trei locuri: `UserDefaults`
(valori mici de setări), fișiere JSON în folderul propriu Application Support al
aplicației, sau baze de date locale SQLite.

| Ce | Stocare principală | Trimis automat la noi? |
|---|---|---|
| Setări de afișare — tema tablei, culoarea neon, efectul de explozie, sunetul de explozie, proiecția hărții (glob sau plată), dificultatea hărții (Normal sau Expert), dificultatea Infinite Tower (Normal sau Expert), sunet și vibrații pornite/oprite | `UserDefaults` | Nu |
| Limba pe care ai ales-o în aplicație | `UserDefaults` | Nu |
| Ultimul mod pe care l-ai jucat, și ce ecrane de bun venit și de explicare a jocului ai văzut deja | `UserDefaults` | Nu |
| Ultima țară pe care ai început-o pe fiecare hartă, astfel încât scurtătura **Continue** să te poată duce înapoi la ea | `UserDefaults` | Nu |
| Mărimea tablei și dificultatea pe care le-ai ales ultima dată în modul Classic | `UserDefaults` | Nu |
| Progresul în Reverse Minesweeper — ce puzzle-uri ai deschis, pe care le-ai rezolvat și pe care l-ai deschis ultima dată | `UserDefaults` | Nu |
| Evidența solicitărilor de evaluare — datele la care GeoSweeper a cerut iOS-ului să afișeze fișa nativă de evaluare, și ce prag a declanșat ultima solicitare | `UserDefaults` | Nu |
| Evidența verificării actualizărilor — când a verificat GeoSweeper ultima dată App Store, cel mai nou număr de versiune pe care l-a văzut acolo, și ce notificare de actualizare ai văzut deja sau ai ascuns | `UserDefaults` | Nu |
| Contoarele perioadei de probă gratuite — câte dintre cele 5 țări gratuite de pe hartă și cele 5 jocuri Classic gratuite ai folosit | `UserDefaults` | Nu |
| Recordul pe fiecare țară — victorii, înfrângeri, cel mai bun timp și când ai deblocat-o, pentru fiecare țară jucată, păstrat separat pentru fiecare hartă | Două fișiere JSON în folderul Application Support al aplicației: `progress.json` pentru Expert și `progress-normal.json` pentru Normal | Nu |
| Istoricul modului Classic — mărimea tablei, dificultatea, numărul de mine, timpul și victoria sau înfrângerea fiecărui joc Classic finalizat | Un fișier JSON (`Classic/history.json`) în folderul Application Support al aplicației | Nu |
| Progresul în Infinite Tower — rândul la care ai ajuns, vizualizarea salvată și rândurile pe care le-ai finalizat, păstrate separat pentru fiecare turn | Două baze de date locale SQLite: `Tower/world.sqlite` pentru Expert și `Tower/world-normal.sqlite` pentru Normal | Nu |
| Mementourile pe care le-ai permis — cele două notificări programate descrise mai jos | Programatorul de notificări propriu al iOS, pe dispozitivul tău | Nu |

Niciuna dintre acestea nu este transmisă, vândută sau partajată cu nimeni, inclusiv cu noi.
Traficul propriu al StoreKit, verificarea actualizărilor și linkurile externe pe care le
atingi (toate descrise mai jos) nu transportă nimic din acestea. O copie de rezervă a
dispozitivului iOS poate include aceste fișiere ca parte a copierii de rezervă a întregii
aplicații — acea copie de rezervă este inițiată de tine sau de iOS, niciodată de
GeoSweeper, și rămâne oriunde o trimiți (iCloud sau calculatorul tău), nu la noi.

## Fără cont, fără autentificare, fără cloud

GeoSweeper nu cere niciodată un nume, o adresă de e-mail, un număr de telefon, o dată de
naștere sau orice altă informație de identificare — nu există nimic cu care să te
autentifici, pentru că nu există niciun cont. Progresul tău nu se sincronizează prin
iCloud, CloudKit sau orice alt serviciu: există doar pe dispozitivul pe care joci. Joacă
aceeași țară pe un al doilea dispozitiv și va porni de la zero acolo, pentru că nu există
nicio copie pe un server de unde să se sincronizeze.

## Ceva ce în mod deliberat nu este salvat

Tabla pe care joci în acest moment — fiecare pătrat pe care l-ai deschis, fiecare steag pe
care l-ai plasat — este păstrată doar în memorie cât timp joci. Acest lucru este valabil pe
hartă (Normal sau Expert), în modul Classic și în Reverse Minesweeper, unde minele pe care
le-ai plasat pe un puzzle nerezolvat nu sunt salvate. Închide aplicația la mijlocul unui
joc și acea tablă dispare; nu este niciodată scrisă pe disc, și nu există o salvare
automată pentru a relua o tablă neterminată. Doar un joc *finalizat* (o victorie sau o
înfrângere) actualizează recordul pe țară sau istoricul Classic, și doar un puzzle rezolvat
marchează un puzzle Reverse Minesweeper ca rezolvat. Infinite Tower este singura excepție,
în mod intenționat: rândul pe care te afli este salvat după fiecare mutare, așa cum este
descris mai sus.

## Singurul lucru care sună ca și cum nu ar fi local

Prima dată când deschizi aplicația, harta se deschide lângă propria ta țară — chiar pe ea
sau pe o țară mică din apropiere, astfel încât prima tablă să fie una rapidă. Acest lucru
provine din **setarea de regiune** a dispozitivului tău (țara asociată limbii și setărilor
regionale tale, aceeași pe care iOS o folosește pentru a alege o tastatură și un calendar)
— nu din GPS, Wi-Fi sau orice altă formă de urmărire a locației. GeoSweeper nu solicită
acces la locație și nu ar putea citi coordonatele tale nici chiar dacă ar vrea.

## Mementouri

Pe ecranul de bun venit, prima dată când deschizi GeoSweeper, iOS te întreabă dacă
aplicația îți poate trimite notificări. Este singura dată când GeoSweeper întreabă, și poți
refuza; aplicația funcționează exact la fel în ambele cazuri. Dacă le permiți, GeoSweeper
programează cel mult două mementouri: unul la trei zile după ultima dată când ai deschis
aplicația și unul la șapte zile după, fiecare livrat la ora 19:00, ora locală. De fiecare
dată când deschizi aplicația, amândouă sunt amânate, așa că cine continuă să joace nu vede
niciodată niciunul dintre ele, iar după al doilea nu mai urmează altele.

Mementourile sunt notificări locale: sunt programate pe dispozitivul tău de iOS însuși, nu
sunt trimise de pe un server, iar GeoSweeper nu are niciun serviciu de notificări push,
niciun token de dispozitiv și nicio modalitate de a-ți trimite ceva din afara aplicației.
Textul lor este fix — o scurtă invitație de a reveni la hartă — și nu conține cifre despre
progres și nimic promoțional. Le poți dezactiva oricând din
**Settings → Notifications → GeoSweeper** pe dispozitivul tău; aplicația nu va mai
întreba.

## Verificarea actualizărilor

Cel mult o dată pe zi, când deschizi GeoSweeper, aplicația întreabă serviciul public de
căutare App Store al Apple (`itunes.apple.com/lookup`) ce versiune a GeoSweeper se află în
prezent în App Store. Cererea conține doar ID-ul App Store al GeoSweeper, care este același
pentru toată lumea — niciun cont, niciun identificator de dispozitiv, niciun progres și
nimic despre cum joci. Răspunsul este un număr de versiune. Dacă este mai nou decât cel pe
care îl folosești, pe butonul Settings apare un punct, iar o notificare în Settings oferă un
link către pagina aplicației din App Store. Numărul de versiune este păstrat pe dispozitivul
tău, astfel încât notificarea să poată dispărea de la sine după ce ai actualizat.

Ca la orice cerere pe internet, serverul Apple vede adresa IP a dispozitivului tău atunci
când răspunde. Aceasta este gestionată de Apple conform
[Politicii de Confidențialitate a Apple](https://www.apple.com/legal/privacy/), nu de noi:
GeoSweeper nu primește niciodată adresa ta IP, iar noi nu avem niciun server la care să
ajungă cererea. Dacă verificarea eșuează, de exemplu pentru că ești offline, nu se întâmplă
nimic și aplicația încearcă din nou mai târziu.

## Permisiuni

Singura permisiune pe care o cere GeoSweeper este cea de a trimite notificări, pentru cele
două mementouri descrise mai sus. Nu cere niciodată acces la cameră, biblioteca foto,
microfon, locație, contacte, calendar, date de sănătate sau date de mișcare. Acest lucru se
potrivește cu `Info.plist` al aplicației: nu există nicio intrare de descriere a utilizării
în el, pentru că permisiunea pentru notificări nu necesită niciuna.

## Achiziții

GeoSweeper este gratuit de descărcat, iar fiecare dintre cele patru moduri ale sale are
propria perioadă de probă gratuită. Primele tale 5 țări — pe oricare dintre hărți, orice
nivel, inclusiv Beginner — sunt gratuite de jucat, iar odată ce ai jucat o țară, aceasta
rămâne rejucabilă pentru totdeauna, pe ambele hărți, chiar și după ce acea perioadă de
probă este consumată. Modul Classic îți oferă 5 jocuri gratuite în același fel. Infinite
Tower este gratuit până la rândul 5, atât pe turnul Normal, cât și pe turnul Expert.
Reverse Minesweeper îți permite să deschizi gratuit 2 puzzle-uri diferite, iar orice
puzzle pe care l-ai deschis rămâne rejucabil pentru totdeauna. Dincolo de aceste puncte,
există patru achiziții independente și un pachet, toate unice, neconsumabile, oferite prin
StoreKit-ul Apple și procesate în întregime de Apple:

- **All Countries** — deblochează permanent toate cele 204 țări, atât pe harta Normal, cât
  și pe harta Expert.
- **Classic Lifetime** — deblochează permanent jocuri Classic nelimitate odată ce cele 5
  gratuite sunt consumate.
- **Infinite Tower Lifetime** — deblochează permanent urcarea peste rândul 5 pe ambele
  turnuri.
- **Unlock Reverse** — deblochează permanent un puzzle Reverse Minesweeper pentru fiecare
  țară.
- **Unlock Everything** — o singură achiziție care le acordă pe toate cele patru de mai sus
  deodată. Este oferită doar cât timp nu deții niciuna dintre cele patru.

Niciuna dintre acestea nu se reînnoiește, iar GeoSweeper nu oferă niciun abonament de
niciun fel.

Apple, nu GeoSweeper, procesează fiecare plată. Niciun număr de card, adresă de facturare
sau credențial Apple Account nu ne este vreodată vizibil — StoreKit îi spune aplicației
doar ce are nevoie pentru a afișa un ecran de achiziție și pentru a acorda acces: prețul de
afișat și dacă deții deja fiecare articol. Aceste răspunsuri rămân pe dispozitivul tău;
GeoSweeper nu operează propriul server de achiziții și nu are unde să le trimită.
Restaurarea achizițiilor îi cere Apple să reconfirme ce deține contul tău Apple și aplică
răspunsul local — nu creează și nu transmite nicio înregistrare nouă.

Vezi de asemenea
[App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/) al Apple,
[Media Services Terms](https://www.apple.com/legal/internet-services/itunes/) și
[Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), care
guvernează achiziția în sine.

## Comunicări de suport

Dacă trimiți un e-mail la ivnsjdev@gmail.com, primim adresa ta de e-mail, tot ce scrii și
orice atașament pe care alegi să îl adaugi. Le folosim doar pentru a-ți răspunde și pentru
a rezolva problema despre care ai scris — temeiul nostru legal este interesul nostru
legitim de a răspunde celor care ne contactează. Această căsuță poștală este un cont Gmail
standard, procesat de Google LLC conform
[Politicii de Confidențialitate a Google](https://policies.google.com/privacy), și găzduit
pe infrastructură care poate fi localizată în afara țării tale, motiv pentru care acest
transfer este menționat aici. Păstrăm e-mailurile de suport până la 24 de luni și apoi le
ștergem; ne poți cere să ștergem un anumit e-mail mai devreme, oricând, scriindu-ne la
aceeași adresă.

## Linkuri externe

Ecranele de achiziție ale GeoSweeper trimit către politica de confidențialitate a acestui
site și către Standard EULA al Apple. Settings poate trimite către pagina de scriere a unei
recenzii din App Store și, când este disponibilă o actualizare, către pagina GeoSweeper din
App Store. Nicio dată de utilizator și niciun identificator specific aplicației nu este
adăugat la vreunul dintre aceste linkuri — sunt URL-uri simple, identice pentru toată
lumea.

## Nimic de mizat

GeoSweeper nu are monedă în aplicație, pradă, extrageri de premii sau vreo funcție în care
un rezultat este mizat sau pariat. Fiecare achiziție are un preț fix, anunțat, pentru acces
permanent la conținut; nimic nu poate fi câștigat, pierdut sau jucat la noroc.

## Ce NU facem

- Nicio analiză, raportare de erori sau telemetrie de niciun fel
- Nicio publicitate, nicio rețea publicitară și niciun identificator publicitar
- Nicio urmărire între aplicații sau site-uri, și niciun broker de date
- Niciun cont, nicio autentificare, nicio parolă
- Niciun server de notificări push — cele două mementouri sunt programate pe dispozitivul
  tău
- Niciun acces la cameră, biblioteca foto, microfon, contacte, locație precisă sau
  aproximativă, sau date de sănătate
- Nicio antrenare de modele de învățare automată pe datele tale
- Niciun SDK terț de niciun fel — singurul cod din această aplicație este al nostru

Acest lucru corespunde etichetei **Data Not Collected (date necolectate)** pe care
GeoSweeper o are în App Store.

## Păstrare și ștergere

Ștergerea aplicației elimină fiecare fișier pe care l-a stocat pe dispozitivul tău —
setări, recordul tău pe țară de pe ambele hărți, istoricul Classic, progresul din Reverse
Minesweeper și ambele urcări din Infinite Tower — și anulează orice memento încă programat,
imediat și complet, pentru că nu a existat niciodată o copie pe server pe care noi să o
păstrăm sau să o ștergem la rândul nostru. O copie de rezervă iCloud a dispozitivului
făcută înainte de ștergere poate încă conține o copie; acea copie de rezervă este în
întregime sub controlul tău prin
**Settings → your name → iCloud → Manage Account Storage** de pe dispozitivul tău.
E-mailurile de suport sunt păstrate și șterse separat, așa cum este descris mai sus.

## Drepturile tale

Deoarece GeoSweeper nu păstrează nicio copie a datelor tale din aplicație, drepturile de
acces, corectare, export și ștergere descrise de GDPR, UK GDPR și CCPA/CPRA sunt drepturi
pe care le exerciți deja direct, pe propriul tău dispozitiv — nu există aici nicio
înregistrare pe care noi să o producem sau să o ștergem în numele tău. Singurul loc unde
păstrăm ceva este un e-mail de suport pe care ni l-ai trimis, și poți cere să îl vezi, să
îl corectezi sau să îl ștergi oricând, scriindu-ne la ivnsjdev@gmail.com. Nu vindem și nu
partajăm informații personale pentru publicitate comportamentală trans-contextuală, și nu
am făcut-o niciodată. Dacă crezi că am gestionat greșit datele tale, ai dreptul să depui o
plângere la autoritatea ta locală de protecție a datelor.

## Copii

GeoSweeper are o clasificare de vârstă potrivită pentru publicul general și nu este
direcționat în mod special către copii. Nu colectăm cu bună știință nicio informație
personală de la nimeni, inclusiv de la copii sub 13 ani, și nu există nimic în aplicație
care ar putea face asta — niciun chat, nicio partajare, nicio funcție socială, nicio
publicitate și niciun cont prin care un terț să poată ajunge la un copil.

## Modificări ale acestei politici

Dacă această politică se schimbă, data din partea de sus se va schimba odată cu ea, iar o
modificare substanțială a modului în care GeoSweeper gestionează datele va fi menționată și
în notele de lansare ale acelei actualizări.

Actualizarea din 7 decembrie 2026 adaugă cele două mementouri opționale și verificarea
zilnică a actualizărilor, și acoperă Reverse Minesweeper, turnurile Normal și Expert și
pachetul Unlock Everything.

## Contact

ivnsjdev@gmail.com
