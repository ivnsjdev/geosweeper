# Datenschutzerklärung für GeoSweeper

**Datum des Inkrafttretens:** 7. Dezember 2026

**Letzte Aktualisierung:** 8. Dezember 2026

## Die Kurzversion

GeoSweeper erhebt, überträgt, verkauft oder teilt keinerlei personenbezogene Daten. Jedes
Spielfeld, das Sie spielen, jede Einstellung, die Sie wählen, und jedes Land, das Sie
geschafft haben, wird nur auf Ihrem Gerät gespeichert. Nichts wird an uns gesendet, und es
gibt von vornherein kein Konto, das Sie anlegen müssten. GeoSweeper verbindet sich nur in
drei Fällen mit irgendetwas: StoreKit, das mit Apple kommuniziert, wenn Sie einen Kauf
tätigen oder wiederherstellen, eine tägliche Abfrage im App Store, ob es eine neuere
Version von GeoSweeper gibt, und Seiten, die Sie bewusst über einen Link in der App öffnen
(diese Website, den App Store oder Apples eigene rechtliche Seiten). Alle drei werden unten
beschrieben, und keiner davon überträgt Ihren Fortschritt oder irgendeine Kennung von
Ihnen. Die zwei Erinnerungen, die GeoSweeper senden kann, werden auf Ihrem Gerät geplant
und laufen nie über einen Server.

## Wer wir sind

GeoSweeper wird von Ivan Cayabyab entwickelt. Fragen zu dieser Datenschutzerklärung oder
zur App können Sie an ivnsjdev@gmail.com senden.

## Was die App speichert und wo

Alles Folgende befindet sich nur auf Ihrem Gerät, an einem von drei Orten: `UserDefaults`
(kleine Einstellungswerte), JSON-Dateien im eigenen Application-Support-Ordner der App oder
lokale SQLite-Datenbanken.

| Was | Hauptspeicherort | Automatisch an uns gesendet? |
|---|---|---|
| Anzeigeeinstellungen – Spielfeld-Design, Neonfarbe, Explosionseffekt, Explosionsgeräusch, Kartenprojektion (Globus oder flach), Kartenschwierigkeit (Normal oder Expert), Schwierigkeit von Infinite Tower (Normal oder Expert), Ton und Haptik ein/aus | `UserDefaults` | Nein |
| Sprache, die Sie in der App gewählt haben | `UserDefaults` | Nein |
| Der Modus, den Sie zuletzt gespielt haben, und welche Willkommens- und Spielanleitungsbildschirme Sie bereits gesehen haben | `UserDefaults` | Nein |
| Das Land, das Sie auf jeder Karte zuletzt begonnen haben, damit die Abkürzung **Continue** Sie dorthin zurückbringen kann | `UserDefaults` | Nein |
| Die Spielfeldgröße und der Schwierigkeitsgrad, die Sie im Classic-Modus zuletzt gewählt haben | `UserDefaults` | Nein |
| Fortschritt in Reverse Minesweeper – welche Rätsel Sie geöffnet haben, welche Sie gelöst haben und welches Sie zuletzt geöffnet haben | `UserDefaults` | Nein |
| Verwaltung der Bewertungsanfrage – die Daten, an denen GeoSweeper iOS gebeten hat, die systemeigene Bewertungsabfrage anzuzeigen, und welcher Meilenstein die letzte ausgelöst hat | `UserDefaults` | Nein |
| Verwaltung der Update-Prüfung – wann GeoSweeper zuletzt im App Store nachgesehen hat, die neueste Versionsnummer, die es dort gefunden hat, und welchen Update-Hinweis Sie bereits gesehen oder ausgeblendet haben | `UserDefaults` | Nein |
| Zähler der Gratis-Testphase – wie viele Ihrer 5 kostenlosen Länder auf der Karte und Ihrer 5 kostenlosen Classic-Spiele Sie verbraucht haben | `UserDefaults` | Nein |
| Bilanz pro Land – Siege, Niederlagen, Bestzeit und wann Sie es freigeschaltet haben, für jedes Land, das Sie gespielt haben, getrennt für jede Karte geführt | Zwei JSON-Dateien im Application-Support-Ordner der App: `progress.json` für Expert und `progress-normal.json` für Normal | Nein |
| Classic-Verlauf – Spielfeldgröße, Schwierigkeitsgrad, Minenanzahl, Zeit sowie Sieg oder Niederlage jedes abgeschlossenen Classic-Spiels | Eine JSON-Datei (`Classic/history.json`) im Application-Support-Ordner der App | Nein |
| Fortschritt in Infinite Tower – die Reihe, die Sie erreicht haben, Ihr gespeicherter Bildausschnitt und welche Reihen Sie geräumt haben, getrennt für jeden Turm geführt | Zwei lokale SQLite-Datenbanken: `Tower/world.sqlite` für Expert und `Tower/world-normal.sqlite` für Normal | Nein |
| Erinnerungen, die Sie erlaubt haben – die zwei unten beschriebenen geplanten Mitteilungen | Die eigene Mitteilungsplanung von iOS, auf Ihrem Gerät | Nein |

Nichts davon wird übertragen, verkauft oder mit irgendjemandem geteilt, auch nicht mit uns.
Der eigene Datenverkehr von StoreKit, die Update-Prüfung und die externen Links, auf die
Sie tippen (alles unten beschrieben), enthalten nichts davon. Eine iOS-Gerätesicherung kann
diese Dateien als Teil der Sicherung der App als Ganzes enthalten – diese Sicherung wird von
Ihnen oder von iOS gestartet, niemals von GeoSweeper, und sie bleibt dort, wohin Sie sie
senden (iCloud oder Ihr Computer), nicht bei uns.

## Kein Konto, keine Anmeldung, keine Cloud

GeoSweeper fragt nie nach einem Namen, einer E-Mail-Adresse, einer Telefonnummer, einem
Geburtsdatum oder anderen identifizierenden Angaben – es gibt nichts, womit Sie sich
anmelden könnten, weil es kein Konto gibt. Ihr Fortschritt wird nicht über iCloud, CloudKit
oder einen anderen Dienst synchronisiert: Er existiert nur auf dem Gerät, auf dem Sie
spielen. Spielen Sie dasselbe Land auf einem zweiten Gerät, beginnt es dort von vorn, weil
es nirgendwo eine Serverkopie gibt, von der synchronisiert werden könnte.

## Was absichtlich nicht gespeichert wird

Das Spielfeld, auf dem Sie gerade spielen – jedes aufgedeckte Feld, jede gesetzte Flagge –
wird nur im Arbeitsspeicher gehalten, während Sie spielen. Das gilt auf der Karte (Normal
oder Expert), im Classic-Modus und in Reverse Minesweeper, wo die Minen, die Sie auf einem
ungelösten Rätsel platziert haben, nicht gespeichert werden. Schließen Sie die App mitten
im Spiel, ist dieses Spielfeld weg; es wird nie auf den Speicher geschrieben, und es gibt
keine automatische Speicherung, um ein unfertiges Spielfeld fortzusetzen. Nur ein
*abgeschlossenes* Spiel (ein Sieg oder eine Niederlage) aktualisiert die Bilanz pro Land
oder den Classic-Verlauf, und nur ein gelöstes Rätsel markiert ein
Reverse-Minesweeper-Rätsel als gelöst. Infinite Tower ist die einzige Ausnahme, und zwar
absichtlich: Die Reihe, auf der Sie sich befinden, wird nach jedem Zug gespeichert, wie
oben beschrieben.

## Das Einzige, was so klingt, als wäre es nicht lokal

Beim ersten Start der App öffnet sich die Karte in der Nähe Ihres eigenen Landes – auf
diesem oder auf einem kleinen Land in der Nähe, damit das erste Spielfeld schnell geht.
Das ergibt sich aus der **Regionseinstellung** Ihres Geräts (dem Land, das an Ihre Sprache
und Ihr Gebietsschema gebunden ist, demselben, das iOS zur Auswahl einer Tastatur und eines
Kalenders verwendet) – nicht aus GPS, WLAN oder irgendeiner anderen Form der
Standortverfolgung. GeoSweeper fordert keinen Standortzugriff an und könnte Ihre
Koordinaten nicht einmal dann auslesen, wenn es wollte.

## Erinnerungen

Auf dem Willkommensbildschirm fragt iOS Sie beim ersten Öffnen von GeoSweeper, ob die App
Ihnen Mitteilungen senden darf. Dies ist das einzige Mal, dass GeoSweeper fragt, und Sie
können ablehnen; die App funktioniert in beiden Fällen genau gleich. Wenn Sie zustimmen,
plant GeoSweeper höchstens zwei Erinnerungen: eine drei Tage nachdem Sie die App zuletzt
geöffnet haben und eine sieben Tage danach, jeweils um 19:00 Uhr Ortszeit. Jedes Mal, wenn
Sie die App öffnen, werden beide verschoben, sodass jemand, der weiterspielt, keine von
beiden je sieht, und nach der zweiten kommen keine weiteren.

Die Erinnerungen sind lokale Mitteilungen: sie werden von iOS selbst auf Ihrem Gerät
geplant, nicht von einem Server gesendet, und GeoSweeper hat keinen Push-Mitteilungsdienst,
kein Geräte-Token und keine Möglichkeit, Ihnen von außerhalb der App etwas zu senden. Ihr
Text ist fest vorgegeben – eine kurze Einladung, zur Karte zurückzukehren – und enthält
keine Fortschrittszahlen und nichts Werbliches. Sie können sie jederzeit unter
**Settings → Notifications → GeoSweeper** auf Ihrem Gerät ausschalten; die App fragt dann
nicht erneut.

## Prüfung auf Updates

Höchstens einmal am Tag, wenn Sie GeoSweeper öffnen, fragt die App beim öffentlichen
App-Store-Suchdienst von Apple (`itunes.apple.com/lookup`) nach, welche Version von
GeoSweeper derzeit im App Store ist. Die Anfrage enthält nur die eigene App-Store-ID von
GeoSweeper, die für alle gleich ist – kein Konto, keine Gerätekennung, keinen Fortschritt
und nichts darüber, wie Sie spielen. Die Antwort ist eine Versionsnummer. Ist sie neuer als
die, die Sie verwenden, erscheint ein Punkt auf der Settings-Schaltfläche, und ein Hinweis
in Settings bietet einen Link zur App-Store-Seite. Die Versionsnummer wird auf Ihrem Gerät
gespeichert, damit der Hinweis nach dem Update von selbst verschwinden kann.

Wie bei jeder Anfrage im Internet sieht der Server von Apple beim Antworten die IP-Adresse
Ihres Geräts. Diese wird von Apple gemäß der
[Datenschutzrichtlinie von Apple](https://www.apple.com/legal/privacy/) verarbeitet, nicht
von uns: GeoSweeper erhält Ihre IP-Adresse nie, und wir haben keinen Server, den die Anfrage
erreichen könnte. Schlägt die Prüfung fehl, etwa weil Sie offline sind, passiert nichts, und
die App versucht es später erneut.

## Berechtigungen

Die einzige Berechtigung, um die GeoSweeper jemals bittet, ist das Senden von Mitteilungen,
für die zwei oben beschriebenen Erinnerungen. Es fragt nie nach Kamera, Fotomediathek,
Mikrofon, Standort, Kontakten, Kalender, Gesundheitsdaten oder Bewegungsdaten. Das
entspricht der `Info.plist` der App: Sie enthält keinen einzigen Eintrag zur
Nutzungsbeschreibung, weil die Mitteilungsberechtigung keinen benötigt.

## Käufe

GeoSweeper ist kostenlos zum Herunterladen, und jeder seiner vier Modi hat seine eigene
kostenlose Testphase. Ihre ersten 5 Länder – auf einer der beiden Karten, in jeder Stufe,
Beginner eingeschlossen – sind kostenlos spielbar, und sobald Sie ein Land gespielt haben,
bleibt es dauerhaft wieder spielbar, auf beiden Karten, auch nachdem diese Testphase
aufgebraucht ist. Der Classic-Modus gibt Ihnen auf dieselbe Weise 5 kostenlose Spiele.
Infinite Tower ist bis Reihe 5 kostenlos, auf dem Normal-Turm wie auf dem Expert-Turm.
Reverse Minesweeper lässt Sie 2 verschiedene Rätsel kostenlos öffnen, und jedes Rätsel,
das Sie geöffnet haben, bleibt dauerhaft wieder spielbar. Darüber hinaus gibt es vier
voneinander unabhängige Käufe und ein Paket, alle einmalig, nicht verbrauchbar, über
Apples StoreKit angeboten und vollständig von Apple abgewickelt:

- **All Countries** – schaltet dauerhaft alle 204 Länder auf der Normal- und auf der
  Expert-Karte frei.
- **Classic Lifetime** – schaltet dauerhaft unbegrenzte Classic-Spiele frei, sobald Ihre
  5 kostenlosen aufgebraucht sind.
- **Infinite Tower Lifetime** – schaltet dauerhaft das Klettern über Reihe 5 hinaus auf
  beiden Türmen frei.
- **Unlock Reverse** – schaltet dauerhaft ein Reverse-Minesweeper-Rätsel für jedes Land
  frei.
- **Unlock Everything** – ein einziger Kauf, der alle vier oben genannten auf einmal
  gewährt. Er wird nur angeboten, solange Sie keinen der vier besitzen.

Keiner davon verlängert sich, und GeoSweeper bietet keinerlei Abonnement an.

Apple, nicht GeoSweeper, wickelt jede Zahlung ab. Keine Kartennummer, keine
Rechnungsadresse und keine Zugangsdaten Ihres Apple Account sind für uns jemals sichtbar –
StoreKit teilt der App nur mit, was sie braucht, um eine Kaufseite anzuzeigen und Zugriff
zu gewähren: den anzuzeigenden Preis und ob Sie den jeweiligen Artikel derzeit besitzen.
Diese Antworten bleiben auf Ihrem Gerät; GeoSweeper betreibt keinen eigenen Kaufserver und
kann sie nirgendwohin senden. Beim Wiederherstellen von Käufen wird Apple
gebeten, erneut zu bestätigen, was Ihr Apple Account besitzt, und die Antwort wird lokal
angewendet – dabei wird kein neuer Datensatz erstellt oder übertragen.

Siehe auch Apples
[App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), die
[Media Services Terms](https://www.apple.com/legal/internet-services/itunes/) und das
[Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), die den
Kauf selbst regeln.

## Kommunikation mit dem Support

Wenn Sie eine E-Mail an ivnsjdev@gmail.com senden, erhalten wir Ihre E-Mail-Adresse, alles,
was Sie schreiben, und jeden Anhang, den Sie hinzufügen. Wir verwenden dies nur, um Ihnen
zu antworten und das Problem zu beheben, zu dem Sie geschrieben haben – unsere
Rechtsgrundlage ist unser berechtigtes Interesse, Personen zu antworten, die uns
kontaktieren. Dieses Postfach ist ein gewöhnliches Gmail-Konto, das von Google LLC gemäß
der [Datenschutzerklärung von Google](https://policies.google.com/privacy) verarbeitet und
auf einer Infrastruktur gehostet wird, die sich außerhalb Ihres eigenen Landes befinden
kann, weshalb diese Übermittlung hier offengelegt wird. Wir bewahren Support-E-Mails bis zu
24 Monate auf und löschen sie dann; Sie können uns jederzeit bitten, eine bestimmte E-Mail
früher zu löschen, indem Sie an dieselbe Adresse schreiben.

## Externe Links

Die Kaufseiten von GeoSweeper verlinken auf die Datenschutzerklärung dieser Website und auf
Apples Standard EULA. Settings kann auf die Seite zum Schreiben einer Bewertung im App Store
verlinken und, wenn ein Update verfügbar ist, auf die App-Store-Seite von GeoSweeper. An
keinen dieser Links werden Nutzerdaten oder app-spezifische Kennungen angehängt – es sind
einfache URLs, für alle gleich.

## Nichts zu verwetten

GeoSweeper hat keine In-App-Währung, keine Beute, keine Verlosungen und keine Funktion, bei
der ein Ergebnis eingesetzt oder verwettet wird. Jeder Kauf ist ein fester, offen
angegebener Preis für dauerhaften Zugriff auf Inhalte; nichts kann gewonnen, verloren oder
verspielt werden.

## Was wir NICHT tun

- Keine Analyse, keine Absturzberichte und keine Telemetrie jeglicher Art
- Keine Werbung, keine Werbenetzwerke und keine Werbekennungen
- Kein app- oder websiteübergreifendes Tracking und keine Datenhändler
- Keine Konten, keine Anmeldung, keine Passwörter
- Kein Push-Mitteilungsserver – die zwei Erinnerungen werden auf Ihrem Gerät geplant
- Kein Zugriff auf Kamera, Fotomediathek, Mikrofon, Kontakte, genauen oder ungefähren
  Standort oder Gesundheitsdaten
- Kein Training von Machine-Learning-Modellen mit Ihren Daten
- Keinerlei SDKs von Drittanbietern – der einzige Code in dieser App ist unser eigener

Dies entspricht dem Etikett **Data Not Collected (keine Daten erfasst)**, das GeoSweeper im
App Store trägt.

## Aufbewahrung und Löschung

Das Löschen der App löscht jede Datei, die sie auf Ihrem Gerät gespeichert hat –
Einstellungen, Ihre Bilanz pro Land auf beiden Karten, den Classic-Verlauf, den
Fortschritt in Reverse Minesweeper und beide Aufstiege in Infinite Tower – und storniert
jede noch geplante Erinnerung, sofort und vollständig, weil es nie eine Serverkopie gab,
die wir behalten oder auf unserer Seite löschen könnten. Eine iCloud-Gerätesicherung, die
vor dem Löschen erstellt wurde, kann noch eine Kopie enthalten; diese Sicherung steht
vollständig unter Ihrer Kontrolle über
**Settings → your name → iCloud → Manage Account Storage** auf Ihrem Gerät.
Support-E-Mails werden, wie oben beschrieben, getrennt aufbewahrt und gelöscht.

## Ihre Rechte

Da GeoSweeper keine Kopie Ihrer App-Daten aufbewahrt, sind die Rechte auf Auskunft,
Berichtigung, Export und Löschung, die DSGVO, UK-DSGVO und CCPA/CPRA beschreiben, Rechte,
die Sie bereits direkt auf Ihrem eigenen Gerät ausüben – hier gibt es keinen Datensatz, den
wir in Ihrem Namen herausgeben oder löschen könnten. Das Einzige, was wir tatsächlich
aufbewahren, ist eine Support-E-Mail, die Sie uns geschickt haben, und Sie können jederzeit
verlangen, diese einzusehen, zu berichtigen oder zu löschen, indem Sie an
ivnsjdev@gmail.com schreiben. Wir verkaufen oder teilen keine personenbezogenen Daten für
kontextübergreifende verhaltensbasierte Werbung und haben das nie getan. Wenn Sie der
Meinung sind, dass wir mit Ihren Daten falsch umgegangen sind, haben Sie das Recht, bei
Ihrer örtlichen Datenschutzbehörde Beschwerde einzulegen.

## Kinder

GeoSweeper hat eine Altersfreigabe für ein allgemeines Publikum und richtet sich nicht
speziell an Kinder. Wir erheben wissentlich keine personenbezogenen Daten von irgendwem,
auch nicht von Kindern unter 13 Jahren, und nichts in der App könnte das – kein Chat, kein
Teilen, keine sozialen Funktionen, keine Werbung und kein Konto, über das Dritte ein Kind
erreichen könnten.

## Änderungen dieser Datenschutzerklärung

Wenn sich diese Datenschutzerklärung ändert, ändert sich auch das Datum oben, und eine
wesentliche Änderung daran, was GeoSweeper mit Daten macht, wird zusätzlich in den
Versionshinweisen des jeweiligen Updates vermerkt.

Das Update vom 7. Dezember 2026 fügt die zwei optionalen Erinnerungen und die tägliche
Update-Prüfung hinzu und deckt Reverse Minesweeper, den Normal- und den Expert-Turm sowie
das Paket Unlock Everything ab.

## Kontakt

ivnsjdev@gmail.com
