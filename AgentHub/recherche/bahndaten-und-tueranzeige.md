# Offizielle Bahndaten und Türanzeige (T-077)

Stand: 24.12.2026. Recherche für eine mögliche Bezahlversion mit Türanzeige.
Es wurden keine Konten, Schlüssel oder Käufe angelegt. Quellen stehen am Ende (Q1, Q2, …).

**Kurz gesagt**

- Heute holt die App alle Bahndaten über die inoffizielle Schnittstelle von bahn.de. Für eine kostenlose
  Open-Source-App geht das. Für eine Bezahl-App ist es zu riskant.
- Empfehlung Datenquelle: **OpenBoards API der DB InfraGO** (Nachfolger der Timetables API) für Züge.
  Die alte Timetables API nicht mehr anfangen: Seit November 2026 nimmt die DB keine neuen Abos mehr an,
  Abschaltung etwa Mitte 2027.
- Empfehlung Türanzeige: Zuerst ein **Türmodus in der App** auf einem alten Android-Gerät (kein Server, keine
  Zusatzkosten). Danach **TRMNL über Webhook**. Einen eigenen Server erst bauen, wenn der Markttest zeigt, dass
  Leute dafür zahlen.

---

## 1. Ist-Stand: Was die App heute nutzt

### Endpunkte

Alle Aufrufe laufen über `src/KackZug.Core/Bahn/BahnWebClient.cs`, Basis `https://www.bahn.de/web/api/`.
Die App schickt einen Browser-User-Agent, weil bahn.de eigene Namen mit 403 ablehnt (DesignDocument 6.1).

| Endpunkt | Wofür | Wer ruft auf |
|---|---|---|
| `GET reiseloesung/abfahrten?ortExtId=…` | Abfahrtstafel am Startbahnhof (Zeit, Gleis, Ausfall) | `Checking/BahnWebTripStatusSource.cs` |
| `GET reiseloesung/fahrt?journeyId=…` | Fahrtverlauf: Ankunft am Ziel, Teilausfall, Weiterfahrt | `BahnWebTripStatusSource.cs` |
| `GET angebote/verbindung/{vbid}` + `POST angebote/recon` | Geteilten Link aus dem DB Navigator einlesen | `Import/BahnWebConnectionResolver.cs` |
| `GET reiseloesung/orte?suchbegriff=…` | Bahnhofssuche bei der Eingabe von Hand | `Import/BahnWebStationSearch.cs` |
| `POST angebote/fahrplan` + `POST angebote/verbindung/teilen` | Teilen-Link für einen Tag erzeugen | `Sharing/ShareLinkCreator.cs` |

Die Dateien aus dem Auftrag: `DefaultPlatform.cs` und `AndroidPlatform.cs` rufen bahn.de nicht selbst auf
(nur `https://www.bahn.de` im Browser öffnen). `AlarmFlow.cs` zeigt nur die Meldung. Die Hintergrundprüfung
auf Android baut den Client in `src/KackZug.Android/CheckAlarmReceiver.cs` (Zeile 51) selbst; in der App
geschieht das in `src/KackZug.App/Services/AppServices.cs` (`CreateStatusSource`, `BahnClient`).

### Es gibt schon Schnittstellen

Der Code hat die Trennung schon, die eine zweite Datenquelle braucht:
`ITripStatusSource` (Prüfung), `IStationSearch`, `IConnectionResolver`, `IShareLinkCreator`. Die Desktop-Demo
nutzt dafür schon eigene Umsetzungen (`src/KackZug.Desktop/Demo*.cs`). Deshalb wurde in dieser Aufgabe
**kein Code geändert**: Eine neue Schnittstelle vor den Aufrufen wäre doppelt.

### Was bei Ausfall passiert

- Fehler werden in `BahnApiException` übersetzt: `Network` (kein Netz, Zeitüberschreitung, sonstige Fehler),
  `Blocked` (403, 429 oder Text `OPS_BLOCKED`), `NotFound` (404, 422, 500), `Format` (kein JSON).
- Prüfung: Die Strecke bekommt den Status **Unbekannt** mit Text, z. B. „bahn.de nimmt gerade keine Anfragen an".
- Hintergrund: Bei Unbekannt **eine** Wiederholung nach 2 Minuten (`BackgroundCheck.RetryDelay`), bei
  Zeitüberschreitung (9 s) ebenso. Danach nichts mehr bis zur nächsten geplanten Prüfung.
- Meldung: Unbekannt wird nur bei der letzten Vorlaufprüfung gemeldet, und nur wenn es neu ist
  (`TripChecker.ShouldNotify`). Es gibt also keinen Fehlalarm, aber im schlimmsten Fall auch keine Warnung.
- Import und Bahnhofssuche zeigen eine Fehlermeldung. Die Eingabe von Hand wählt die Bahnhöfe aber auch über die Bahnhofssuche
  von bahn.de. Ist bahn.de gesperrt, geht also auch die Eingabe von Hand nicht.
- Hinweis: Das DesignDocument (6.1) plant „bei Sperre für den Rest des Tages pausieren". Im Code wird eine Sperre
  wie ein Netzfehler behandelt (eine Wiederholung). Siehe Verbesserungsvorschläge im Bericht.

### Risiko für eine Bezahl-App

- **Technisch hoch.** Seit August 2026 sperrt die DB viele Anfragen an diese Schnittstellen mit 403/452 und
  `OPS_BLOCKED`, offenbar nach dem Netzwerk-Fingerabdruck des Programms (Q16). Das bekannte Projekt
  db-vendo-client warnt: „haphazard blocking", „very unreliable" (Q15). Die App hat ähnliche Sperren schon
  2026-10 nach ~6 Anfragen in 2 Minuten gesehen (DesignDocument 6.1). Ob die App heute noch durchkommt, hängt
  davon ab, dass jedes Handy wenige Anfragen von seiner eigenen IP schickt.
- **Rechtlich unklar.** Es gibt keine Erlaubnis und keinen Vertrag. Die App gibt sich als Browser aus. Das wurde
  hier nicht juristisch geprüft. Mit Geld im Spiel steigt das Risiko (Sperre, Abmahnung), und zahlende Kunden
  erwarten, dass die Warnung zuverlässig kommt.
- **Ergebnis:** Für die Bezahlversion eine offizielle Quelle nutzen. bahn.de höchstens noch für den Import von
  DB-Navigator-Links (dafür gibt es keinen offiziellen Weg) und nur mit klarer Fehlermeldung.

---

## 2. Offizielle Quellen

Der DB API Marketplace war am 24.12.2026 im Wartungsmodus (Q1). Angaben dazu stammen aus dem Archiv
(Stand Oktober bis Dezember 2026) und aus den Entwicklerseiten der DB (Q5–Q8). **Vor dem Antrag die
Bedingungen im Marketplace noch einmal lesen.**

| Quelle | Inhalt | Gewerblich? | Namensnennung / Lizenz | Limits / Kosten | Anmeldung |
|---|---|---|---|---|---|
| **OpenBoards** (DB InfraGO, Q4, Q5) | Abfahrts- und Ankunftstafeln, Plan + Echtzeit, Gleis Plan + Echtzeit, Haltausfälle, Störungen, Ersatzverkehr. Nur Eisenbahn, keine Busse/Trams | Marketplace offen für gewerbliche und private Nutzer (Q2). Lizenz im Portal prüfen | Vorgänger Timetables: CC BY 4.0 (Q3); für OpenBoards noch prüfen | kostenloser Plan, 10 Anfragen/s (Q4). Seit 11/2026 produktiv | DB-Kundenkonto, Marketplace-Anmeldung, Anwendung anlegen, Plan abonnieren → Client-ID + API-Key |
| **Timetables / IRIS** (Q3) | wie OpenBoards, XML, ca. 18 h voraus | ja, CC BY 4.0 | „Deutsche Bahn" nennen | kostenlos, 60/min | **keine neuen Abos**, Abschaltung ca. Mitte 2027 (Q4, Q17). Nicht mehr anfangen |
| **RIS::Journeys / RIS::Boards** (Q6, Q7) | Fahrtverlauf mit allen Halten, Prognosen, Gleise, Ausfälle, Ersatz, Durchbindung; Tafeln auch für Busse/Trams | nur mit Vertrag nach Prüfung durch die DB (laut RIS-Seite, Q8) | CC BY 4.0 bei RIS::Stations (Q8) | Beispiel RIS::Stations: Test 2 Monate kostenlos (10.000/Monat), dann ab 4.200 €/Jahr (Q8). Journeys/Boards: Preise im Portal prüfen | Antrag mit Begründung, Vertrag |
| **DB GTFS / GTFS-RT** (Q9) | Plan + Echtzeit von DB Fernverkehr und allen DB-Regio-Bereichen: Verspätung, Haltausfall, Gleiswechsel, Störungen. RT 24 h voraus | im Portal prüfen | im Portal prüfen | ganze Netze als Datei, Abruf alle 20 s empfohlen → nur für einen Server | API-Key über den Marketplace |
| **DELFI GTFS + GTFS-RT** (Q10, Q11) | ganz Deutschland, alle Verkehrsmittel. Echtzeit nur teilweise, Qualität laut db-rest oft schlechter als DB (Q14) | ja (offene Lizenz) | GTFS-RT laut gtfs.de: CC BY-SA (Q12). DELFI nennen | kostenlos; große Dateien → nur Server | Lizenz auf opendata-oepnv.de bestätigen, GTFS-RT über Mobilithek |
| **gtfs.de** (Q12, Q13) | GTFS ganz Deutschland, kostenloser GTFS-RT-Strom aus vielen Quellen | gemischt: einige Quellen nur mit „gesonderter Vereinbarung" → für Bezahl-App ungeeignet | CC 4.0 (Basis-GTFS) | Basis kostenlos (30 Tage), mehr kostenpflichtig | keine für Basis |
| **Transitous** (Q18) | Routing mit offenen Daten | **nein**, gewerblich verboten | — | — | — |
| **Verkehrsverbünde** (z. B. VBB, VRR, NVBW, VVO; Q12) | regionale Echtzeit für Bus/Tram/S-Bahn | je Verbund verschieden (CC BY 4.0, DL-DE-BY-2.0, teils nur mit Vertrag) | ja | meist kostenlos | je Verbund |
| **DB Open-Data-Portal** (Q19) | umgezogen: Daten jetzt in Mobilithek, GovData, Opendata-ÖPNV; APIs im Marketplace | — | — | — | — |

### Empfehlung Datenquelle

1. **OpenBoards API** als Hauptquelle für Züge. Sie passt zur heutigen Prüfung: Die App sucht schon heute
   einen Zug auf der Abfahrtstafel über EVA-Nummer, Zeit und Zugnummer (`BoardMatcher`). Statt
   `reiseloesung/fahrt` nimmt man die **Ankunftstafel am Ziel** (gleiche Zugnummer): Sie zeigt Ankunft,
   Gleis und ob der Halt ausfällt (Teilausfall).
2. Busse und Trams bleiben wie heute „nur Plan" (die App behandelt sie schon so, DesignDocument 6.1).
   Später bei Bedarf DELFI GTFS-RT auf einem Server.
3. RIS::Journeys erst, wenn die Bezahlversion Geld bringt (Vertrag, Kosten).
4. bahn.de bleibt in der freien Open-Source-Version. In der Bezahlversion nur noch für den Import von
   DB-Navigator-Links.

**Wo liegt der Schlüssel?** In der APK wäre er auslesbar (D-002). Zwei Wege:

- *Freie Version:* Nutzer trägt seinen eigenen OpenBoards-Schlüssel ein (wie in D-002 schon vorgesehen).
- *Bezahlversion:* ein kleiner eigener Weiterleitungs-Server hält den Schlüssel. Die App schickt nur
  EVA-Nummer und Zeitfenster, keine Namen und keinen Schichtplan. Der Server speichert Tafeln je Bahnhof
  60 Sekunden zwischen, damit viele Nutzer am selben Bahnhof nur eine Anfrage auslösen. Das ist eine
  Architekturänderung mit laufenden Kosten und braucht eine eigene Entscheidung.

### Architektur passend zum Code

```
ITripStatusSource                         (gibt es schon)
├── BahnWebTripStatusSource               (gibt es schon, bahn.de)
├── OpenBoardsTripStatusSource            (neu: Abfahrtstafel Start + Ankunftstafel Ziel)
└── FallbackTripStatusSource(primär, Ersatz)
        fragt zuerst die primäre Quelle; nur bei Ergebnis „Unknown" die Ersatzquelle
```

- **Eine Stelle zum Umschalten:** Heute wird die Quelle an zwei Stellen gebaut (`AppServices.CreateStatusSource`
  und `CheckAlarmReceiver`). Vor der neuen Quelle beide auf eine gemeinsame Fabrik umstellen.
- **Rückfall:** Primär OpenBoards, Ersatz bahn.de (nur freie Version). Schlägt beides fehl: Unbekannt wie heute.
- **Cache:** Wie heute je Prüfung pro Bahnhof (`_boardCache`). Neu: das letzte gute Ergebnis mit Uhrzeit in
  `CheckState` speichern, damit Anzeige und Türanzeige „Stand 06:12" zeigen können statt gar nichts.
- **Sperre:** Bei `Blocked` den Rest des Tages nicht mehr bei dieser Quelle anfragen, sondern gleich die Ersatzquelle.
- **Tests:** wie heute mit gespeicherten Antworten (`FakeHttpHandler`), je Quelle ein Satz Beispielantworten.

### Was der Entwickler beantragen müsste

1. DB-Kundenkonto (kostenlos) und Anmeldung im DB API Marketplace (Freischaltung durch die DB, kein Anspruch; Q2).
2. Eine Anwendung anlegen → Client-ID und API-Key.
3. Plan „OpenBoards" (kostenlos) abonnieren; dabei Servicebedingungen und Lizenz lesen und hier festhalten:
   gewerbliche Nutzung, Namensnennung, Weitergabe der Daten über einen eigenen Server.
4. Nur bei Bedarf später: RIS::Journeys (Antrag, Vertrag, Kosten) und DB GTFS-RT.

---

## 3. Türanzeige

Ziel der ersten Version: an der Wohnungstür auf einen Blick sehen **nächster Zug zur Schicht, Gleis,
Verspätung, wann ich losgehen muss**.

### TRMNL

- E-Paper-Rahmen mit Akku und WLAN. TRMNL OG 139 USD, TRMNL X 229 USD, kein Abo nötig (Q20). Versand und
  Zoll nach Deutschland nicht geprüft.
- Offen: Firmware GPL-3.0 (Q21), Server-Programme MIT (Q22). Das Gerät fragt den Server in festen Abständen
  nach einem Bild (`/api/display`, Antwort mit `image_url` und `refresh_rate`); 800×480, 1 bit (Q23).
- **Weg A – Private Plugin mit Webhook** (Q24): Die App schickt per `POST` ein kleines JSON (bis 5 kB) an die
  Webhook-Adresse des Nutzers. TRMNL zeichnet daraus das Bild mit einer HTML-Vorlage. Grenzen: 12 Sendungen
  pro Stunde (30 mit TRMNL+), neues Bild teils erst nach bis zu 15 Minuten. Braucht die kostenpflichtige
  „Developer Edition" am Gerät (Q25; Preis nicht geprüft).
- **Weg B – eigener Server (BYOS)** (Q23): Das Gerät zeigt auf einen eigenen Server (z. B. Terminus,
  LaraPaper, Inker). Kein Drittanbieter, aber jemand muss den Server betreiben (zu Hause oder von KackZug).
- **Weg C – öffentliches Plugin/Rezept** im TRMNL-Katalog: geht nur, wenn TRMNL die Daten selbst abholen kann.
  Die Schichtdaten liegen aber nur auf dem Handy. Passt deshalb nicht.

### Andere Geräte

| Gerät | Hinweis |
|---|---|
| Altes Android-Handy oder -Tablet | Die App selbst zeigt einen Vollbild-„Türmodus". Kein Server, keine Daten verlassen das Gerät. Braucht Strom. |
| Seeed reTerminal E1001 | 800×480 E-Paper, läuft mit TRMNL-Firmware (Q26) |
| M5PaperS3 | E-Paper, TRMNL-fähig per Browser-Flash (Q26) |
| Inkplate (Soldered) | E-Paper, Community-Firmware HomePlate (Q26) |
| Kindle/Kobo | nur mit Jailbreak (Q26), für Kunden ungeeignet |

CE-Kennzeichnung bei jedem Gerät vor einer Empfehlung beim Hersteller prüfen. Empfehlung: **keine Hardware
selbst verkaufen** (wer verkauft, hat Pflichten wie CE, Elektrogeräte- und Batteriegesetz). Nur Software und
eine Liste passender Geräte anbieten.

### Datenweg und Datenschutz

| Weg | Wie | Datenschutz |
|---|---|---|
| Türmodus in der App | keine Übertragung | am besten: nichts verlässt das Gerät |
| App → TRMNL-Cloud (Webhook) | App sendet nach jeder Prüfung Zug, Gleis, Verspätung, Losgehzeit | Bahnhof und Schichtzeiten verraten Wohnort und Arbeitszeiten → personenbezogen. Nutzer muss zustimmen; Datenschutzerklärung von TRMNL lesen. Nur das Nötigste senden, keinen Namen |
| App → Heimserver (BYOS im WLAN) | App schickt Daten im Heimnetz, Server malt das Bild | Daten bleiben zu Hause; Einrichtung für Laien zu schwer |
| KackZug-Server | Server kennt Schichtplan und fragt Bahndaten selbst ab | meiste Daten beim Anbieter, braucht Konten, Vertrag zur Auftragsverarbeitung, Löschkonzept. Erst später |

Handy als Server im Heimnetz ist unzuverlässig (Android stoppt Hintergrunddienste, siehe L-002).

### Aufwand für eine erste Version

| Teil | Aufwand |
|---|---|
| „Nächster Zug zur Schicht" im Core berechnen (aus `TripCalendar` + letztem Prüfergebnis) und neue Einstellung „Fußweg zum Bahnhof" für die Losgehzeit, mit Tests | klein (≈ 1 Tag) |
| Türmodus-Ansicht in der App (groß, dunkel, bleibt an) | klein bis mittel (≈ 1–2 Tage) |
| TRMNL-Webhook: Adresse in den Einstellungen, Senden nach jeder Prüfung, HTML-Vorlage | mittel (≈ 2 Tage + Test mit echtem Gerät) |
| Häufigere Aktualisierung (heute nur zu den Vorlaufzeiten) | hängt an der offiziellen Quelle; mit bahn.de wegen Sperren nicht ratsam |

Wichtig: Die Anzeige ist nur so frisch wie die letzte Prüfung. Heute prüft die App nur zu festen Vorlaufzeiten.
Für eine laufend aktuelle Türanzeige braucht es mehr Abfragen, und das geht nur sauber mit einer offiziellen Quelle.

---

## 4. Markttest: Fragebogen (nicht veröffentlicht)

Für Schichtarbeiter, die mit Bahn oder S-Bahn zur Arbeit fahren. Dauer etwa 2 Minuten.

1. Wie oft fährst du mit Zug oder S-Bahn zur Schicht? (täglich / mehrmals pro Woche / selten)
2. Wie erfährst du heute von Verspätungen oder Ausfällen? (DB Navigator / andere App / Anzeige am Bahnhof /
   gar nicht vorher)
3. Wie oft hast du in den letzten drei Monaten eine Schicht verpasst oder bist zu spät gekommen, weil ein Zug
   ausfiel oder zu spät war? (nie / 1–2 mal / öfter)
4. Stell dir eine kleine Anzeige an der Wohnungstür vor: Sie zeigt deinen nächsten Zug zur Schicht, das Gleis,
   die Verspätung und wann du losgehen musst. Wie nützlich wäre das für dich? (1 = gar nicht … 5 = sehr)
5. Was davon wäre dir am wichtigsten? (Losgehzeit / Verspätung / Gleis / Ausfall-Warnung / Ersatzverbindung)
6. Hättest du dafür ein altes Handy oder Tablet übrig, das an der Tür hängen kann? (ja / nein / weiß nicht)
7. Was würdest du bezahlen? (nichts / einmalig bis 5 € / einmalig bis 15 € / 1–2 € im Monat) Und für ein
   fertiges E-Paper-Gerät (ca. 130–150 €) zusätzlich? (ja / nein / vielleicht)
8. Wäre es für dich in Ordnung, wenn dafür dein Bahnhof und deine Schichtzeiten an einen Dienst im Internet
   gehen? (ja / nur wenn es nicht anders geht / nein)

---

## Folgeaufgaben (Vorschläge)

1. **OpenBoards-Zugang beantragen und Bedingungen festhalten** (von Hand, Entwickler)
   - Beschreibung: Konto im DB API Marketplace, Anwendung anlegen, kostenlosen OpenBoards-Plan abonnieren.
     Gewerbliche Nutzung, Namensnennung, Limits und Weitergabe über eigenen Server notieren. Eine
     Beispielantwort für einen echten Bahnhof als Testdatei ablegen (ohne Schlüssel).
   - DoD: Bedingungen stehen in dieser Datei; eine Beispielantwort liegt unter `AgentHub/specs/samples/`;
     Entscheidung „Bezahlversion mit OpenBoards ja/nein" im DecisionLog.
2. **OpenBoards als zweite Datenquelle mit Rückfall** (baut auf 1 auf)
   - Beschreibung: eine gemeinsame Fabrik für die Prüfquelle (statt `AppServices` und `CheckAlarmReceiver`),
     `OpenBoardsTripStatusSource` (Abfahrtstafel Start, Ankunftstafel Ziel) und `FallbackTripStatusSource`.
     Schlüssel vom Nutzer in den Einstellungen; ohne Schlüssel bleibt alles wie heute.
   - DoD: Tests mit gespeicherten OpenBoards-Antworten für pünktlich, verspätet, Gleiswechsel, Ausfall,
     Teilausfall; Rückfall-Test (primär Unknown → Ersatz); ohne Schlüssel unveränderte Ergebnisse.
3. **Türmodus in der App (erste Version)**
   - Beschreibung: Core berechnet „nächster Zug zur Schicht" mit Gleis, Verspätung und Losgehzeit (neue
     Einstellung Fußweg); Vollbild-Ansicht, die angeschaltet bleibt. Kein Server, kein TRMNL.
   - DoD: Tests für die Berechnung (inkl. Ausfall und Unbekannt); Ansicht auf Desktop und Android sichtbar;
     README nennt den Türmodus.

---

## Quellen (abgerufen am 24.12.2026)

- Q1 DB API Marketplace (Wartungsmodus): https://developers.deutschebahn.com/db-api-marketplace/apis/
- Q2 Allgemeine Nutzungsbedingungen DB API Marketplace (Stand 05/2022, Archiv 09.12.2026): http://web.archive.org/web/20261209094037/https://developers.deutschebahn.com/db-api-marketplace/apis/nutzungsbedingungen
- Q3 Timetables, Plan „Free", 60/min, CC BY 4.0, Hinweis OpenBoards (Archiv 15.11.2026): http://web.archive.org/web/20261115145329/https://developers.deutschebahn.com/db-api-marketplace/apis/product/timetables
- Q4 DB-Ankündigung Timetables → OpenBoards, keine neuen Timetables-Abos, OpenBoards 10 Anfragen/s: https://github.com/Tutorialwork/deutsche_bahn_api/issues/18 und https://github.com/openhab/openhab-addons/issues/22492 ; Produktseite: https://developers.deutschebahn.com/db-api-marketplace/apis/product/open-boards
- Q5 OpenBoards Dokumentation: https://developer-docs.deutschebahn.com/doku/apis/Open-API-Baustein-OpenBoards-14071662
- Q6 RIS::Journeys: https://developer-docs.deutschebahn.com/doku/apis/ris-journeys-10582266
- Q7 RIS::Boards: https://developer-docs.deutschebahn.com/doku/apis/ris-boards-10686900
- Q8 RIS::Stations, Zugang nach Prüfung, Preise, CC BY 4.0 (Archiv 19.10.2026): http://web.archive.org/web/20261019001547/https://developers.deutschebahn.com/db-api-marketplace/apis/product/ris-stations
- Q9 DB GTFS und GTFS-RT Datenströme: https://developer-docs.deutschebahn.com/doku/datenstroeme/stroeme-gtfs-10582270
- Q10 DELFI auf Opendata-ÖPNV: https://www.opendata-oepnv.de/ht/de/organisation/delfi/startseite
- Q11 DELFI GTFS-RT in der Mobilithek: https://mobilithek.info/offers/755009281410899968 (Seite heute nicht maschinell lesbar)
- Q12 gtfs.de Echtzeit und Lizenzliste: https://gtfs.de/de/realtime/
- Q13 gtfs.de Feeds: https://gtfs.de/de/feeds/
- Q14 db-rest „Why not to use this API": https://github.com/derhuerst/db-rest/blob/6/docs/readme.md
- Q15 db-vendo-client Readme: https://github.com/public-transport/db-vendo-client
- Q16 db-rest PR #82 „OPS_BLOCKED" (29.08.2026): https://github.com/derhuerst/db-rest/pull/82
- Q17 TransitMatrix Issue zur Abschaltung: https://github.com/alfi-floof/TransitMatrix/issues/4
- Q18 Transitous Nutzungsregeln: https://transitous.org/api/
- Q19 DB Open-Data-Portal (Umzugshinweis): https://data.deutschebahn.com/dataset/
- Q20 TRMNL Preise: https://usetrmnl.com/pricing
- Q21 TRMNL Firmware (GPL-3.0): https://github.com/usetrmnl/firmware
- Q22 TRMNL für Entwickler: https://usetrmnl.com/developers
- Q23 TRMNL BYOS: https://docs.usetrmnl.com/go/diy/byos
- Q24 TRMNL Webhooks: https://docs.trmnl.com/go/private-plugins/webhooks.md
- Q25 TRMNL Developer Edition: https://help.trmnl.com/en/articles/12410549-developer-edition-features
- Q26 TRMNL BYOD Geräteliste: https://docs.trmnl.com/go/diy/byod.md
