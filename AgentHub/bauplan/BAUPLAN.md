# Bauplan des Projekts

Erzeugt aus AgentHub/bauplan/*.json (Revision 10); nicht von Hand ändern.
Lage in dp im Rahmen (x/y, Breite×Höhe), Farben sind Rollen des Design-Systems.
Notiz zum Projekt: KackZug: Android-App für Pendler. Schichten mit fester Hin- und Rückverbindung aus dem DB Navigator, Wochenplan, Einzelfahrten; prüft im Hintergrund bei bahn.de und meldet laut Ausfall, Verspätung, Gleiswechsel und gefährdete Anschlüsse. Kein Konto, keine eigene Server-Seite; Daten bleiben als JSON auf dem Gerät. Desktop-Fassung nur zum Entwickeln (gleiche Oberfläche, 400×820). Sprachen de/en, Design hell/dunkel, Akzentfarbe wählbar.
Startseite: woche
Themes: light, dark (jede Farbrolle gibt es in jedem Theme)

## Seiten
- woche: Woche (Handy 360×736, Elemente 30, Zustände 7, Gruppe App)
- fahrt-detail: Detail eines Tages oder einer Einzelfahrt (Handy 360×736, Elemente 23, Zustände 5, Gruppe App)
- fahrten: Einzelfahrten (Handy 360×736, Elemente 22, Zustände 2, Gruppe App)
- schichten: Schichten (Handy 360×736, Elemente 15, Zustände 1, Gruppe App)
- schicht-editor: Schicht bearbeiten (Handy 360×1120, Elemente 24, Zustände 1, Gruppe App)
- einstellungen: Einstellungen (Handy 360×2128, Elemente 42, Zustände 2, Gruppe App)
- tutorial: Kurzanleitung (Handy 360×736, Elemente 11, Zustände 2, Dialog, Gruppe App)
- import: Verbindung übernehmen (Handy 360×1280, Elemente 25, Zustände 5, Blatt von unten, Gruppe App)
- von-hand: Verbindung von Hand (Handy 360×736, Elemente 20, Zustände 2, Blatt von unten, Gruppe App)
- rueckfrage: Rückfrage (Handy 360×736, Elemente 6, Zustände 1, Dialog, Gruppe App)
- alarm: Alarm (Vollbild) (Handy 360×736, Elemente 8, Zustände 0, Gruppe Android)
- benachrichtigung: Benachrichtigung (Handy 360×176, Elemente 5, Zustände 0, Tray-Menü, Gruppe Android)

## Farben (zusätzliche Rollen aus dem Design-System)
- surface-alt – Zweite Fläche: Segmentleisten, Tageskarten, weiche Kästen (AppSurfaceAltBrush)
- accent-ink – Akzent als Schrift/Link, lesbar auf Fläche (AppAccentInkBrush)
- accent-soft – Zarte Akzentfläche: Update-Hinweis, gewählte Kachel (AppAccentSoftBrush)
- accent-pressed – Akzent gedrückt (AppAccentPressedBrush)
- focus – Fokusrahmen (AppFocusBrush)
- disabled – Gesperrte Schrift (AppDisabledBrush)
- ok – Pünktlich / erlaubt, Fläche (AppOkBrush); Schrift darauf AppOnOkBrush
- ok-ink – Pünktlich als Schrift (AppOkInkBrush)
- late – Verspätet, Fläche in Bahn-Gelb (AppLateBrush); Schrift darauf AppOnLateBrush
- late-ink – Verspätung/Hinweis als Schrift (AppLateInkBrush)
- late-soft – Zarte Verspätungsfläche (AppLateSoftBrush)
- cancel – Ausfall/fehlt, Fläche (AppCancelBrush); Schrift darauf AppOnCancelBrush
- cancel-ink – Ausfall/Löschen als Schrift (AppCancelInkBrush)
- cancel-soft – Zarte Ausfallfläche (AppCancelSoftBrush)
- unknown – Noch nicht geprüft, Fläche (AppUnknownBrush); Schrift darauf AppOnUnknownBrush
- overlay – Abdunkeln hinter Dialog und Blatt (AppOverlayBrush)
- shift-1 – Schichtfarbe 1, Blau (Shift1Brush); Schrift darauf AppOnShiftBrush
- shift-2 – Schichtfarbe 2, Violett (Shift2Brush)
- shift-3 – Schichtfarbe 3, Petrol (Shift3Brush)
- shift-4 – Schichtfarbe 4, Pink (Shift4Brush)
- shift-5 – Schichtfarbe 5, Braun (Shift5Brush)
- shift-6 – Schichtfarbe 6, Grau (Shift6Brush)

## Bausteine (kommen mehrfach vor; Elemente mit „Baustein <id>“)
- kopfzeile „Kopfzeile“ (Quelle src/KackZug.App/Views/MainView.axaml) – Logo und Schriftzug KackZug; auf jeder Hauptseite.
- hauptleiste „Hauptleiste“ (Quelle src/KackZug.App/Views/MainView.axaml) – Vier Reiter mit Symbol: Woche, Fahrten, Schichten, Einstellungen.
- tageszeile „Tageszeile“ (Quelle src/KackZug.App/Views/WeekView.axaml) – Ein Tag der Woche: Streifen, Tag/Datum, Schicht-Auswahl, Details, Hin/Rück mit Live-Abzeichen.
- fahrtkarte „Fahrtkarte (Detail)“ (Quelle src/KackZug.App/Themes/Templates.axaml) – TripDetailTemplate: große Zeit, Abzeichen, Teilstrecken mit Live-Stand, Navigator-Knopf.
- teilstrecke „Teilstrecke“ (Quelle src/KackZug.App/Themes/Templates.axaml) – LegTemplate/DetailLegTemplate: Zeiten, Schiene mit Haltepunkten, Bahnhöfe, Linie, Gleis/Zug.
- einzelfahrtkarte „Einzelfahrt-Karte“ (Quelle src/KackZug.App/Views/TripsView.axaml) – Kicker, Name, Datum, Zeiten, Strecke, Abzeichen, Details, Navigator, Löschen.
- schichtkarte „Schicht-Karte“ (Quelle src/KackZug.App/Views/ShiftsView.axaml) – Name als farbiges Schild, Hin- und Rückverbindung als Text.
- verbindungskarte „Verbindungskarte“ (Quelle src/KackZug.App/Views/ShiftsView.axaml) – ConnectionCardTemplate: Richtung, Entfernen, Teilstrecken oder Hinweis „Noch keine Verbindung“.
- einstellungsgruppe „Einstellungsgruppe“ (Quelle src/KackZug.App/Views/SettingsView.axaml) – Karte mit Zeilen (Klasse group/setting), Trennlinien zwischen den Zeilen.
- einstellungszeile „Einstellungszeile“ (Quelle src/KackZug.App/Views/SettingsView.axaml) – Titel, Hinweis in caption, rechts Schalter/Feld/Abzeichen.
- teilstrecke-eingabe „Teilstrecke von Hand“ (Quelle src/KackZug.App/Views/ManualEntryView.axaml) – Von/Nach mit Suche, Abfahrt, Ankunft, Linie, Zugnummer.
- haltestellensuche „Haltestellensuche“ (Quelle src/KackZug.App/Views/ManualEntryView.axaml) – StationPickerTemplate: Suchfeld, Suchen, Treffer; gewählt: Name mit „Ändern“.

## Pfeile
- woche/hauptleiste --Antippen, Sofort--> fahrten – Hauptleiste auf jeder Hauptseite gleich.
- woche/hauptleiste --Antippen, Sofort--> schichten – Hauptleiste auf jeder Hauptseite gleich.
- woche/hauptleiste --Antippen, Sofort--> einstellungen – Hauptleiste auf jeder Hauptseite gleich.
- fahrten/hauptleiste --Antippen, Sofort--> woche – Hauptleiste auf jeder Hauptseite gleich.
- schichten/hauptleiste --Antippen, Sofort--> woche – Hauptleiste auf jeder Hauptseite gleich.
- einstellungen/hauptleiste --Antippen, Sofort--> woche – Hauptleiste auf jeder Hauptseite gleich.
- woche/tag-details --Antippen, Sofort--> fahrt-detail
- woche/mehrere --Antippen, Sofort--> woche:markieren (Zustandswechsel)
- woche/sammel-uebernehmen --Antippen, Sofort--> woche:toast (Zustandswechsel)
- woche/pruefen --Antippen, Sofort--> woche:prueft (Zustandswechsel)
- woche/wochenwahl --Antippen, Sofort--> woche:naechste (Zustandswechsel)
- fahrt-detail/zurueck --Antippen, Sofort--> woche – Zur Woche oder zu den Fahrten, je nach Herkunft; auch Zurück-Taste.
- fahrt-detail/navigator --Antippen, Sofort--> fahrt-detail:navigator (Zustandswechsel)
- fahrten/fahrt-details --Antippen, Sofort--> fahrt-detail
- fahrten/fahrt-loeschen --Antippen, Einblenden--> rueckfrage:fahrt
- fahrten/hand --Antippen, Schieben--> von-hand
- schichten/schicht --Antippen, Sofort--> schicht-editor
- schichten/neu --Antippen, Sofort--> schicht-editor:neu
- schichten/hand --Antippen, Schieben--> von-hand
- schicht-editor/speichern --Antippen, Sofort--> schichten – Mit Meldung „Gespeichert. Ich pass auf.“
- schicht-editor/abbrechen --Antippen, Sofort--> schichten
- schicht-editor/loeschen --Antippen, Einblenden--> rueckfrage
- rueckfrage/abbrechen --Antippen, Sofort--> schichten – Zurück, wo der Dialog geöffnet wurde.
- rueckfrage/bestaetigen --Antippen, Sofort--> schichten – Nach dem Löschen: Liste mit Meldung.
- einstellungen/tutorial --Antippen, Einblenden--> tutorial
- tutorial/los --Antippen, Einblenden--> woche
- tutorial/zu-einstellungen --Antippen, Einblenden--> einstellungen
- tutorial/ueberspringen --Antippen, Einblenden--> woche
- woche/kopfzeile --Von selbst, Einblenden--> tutorial – Beim ersten Start und nach einem Update erscheint die Kurzanleitung von selbst.
- woche/kopfzeile --Von selbst, Schieben--> import – Teilen aus dem DB Navigator öffnet das Import-Blatt über der aktuellen Seite.
- import/fehler-hand --Antippen, Sofort--> von-hand
- import/aendern --Antippen, Sofort--> von-hand
- import/speichern --Antippen, Sofort--> schichten – Bei Einzelfahrt: zu den Fahrten.
- import/abbrechen --Antippen, Sofort--> woche – Schließt das Blatt; dahinter die vorige Seite.
- von-hand/weiter --Antippen, Sofort--> import:von-hand
- von-hand/abbrechen --Antippen, Sofort--> woche – Schließt das Blatt.
- von-hand/von-suchen --Antippen, Sofort--> von-hand:treffer (Zustandswechsel)
- benachrichtigung/knoepfe --Antippen, Sofort--> fahrt-detail – Tippen auf die Meldung öffnet die App.
- alarm/gesehen --Antippen, Sofort--> woche – Schließt den Alarm; die App bleibt, wo sie war.

## Seite woche: Woche
Rahmen: Handy 360×736 (Gruppe App)
Notiz: Startseite. Die Woche Montag bis Sonntag: jedem Tag eine Schicht geben oder frei lassen, Hin- und Rückfahrt einzeln an/aus, Live-Stand je Fahrt als Abzeichen. Vergangene Tage sind gesperrt und blass, heute ist hervorgehoben („HEUTE“). Kopfzeile, Update-Hinweis und Meldung (Toast) gehören zur Hülle (MainView) und gelten auf jeder Hauptseite; sie sind hier als Zustände eingetragen.
Hintergrund: bilder/woche-week-checked.png (Bildschirmfoto der Desktop-Fassung, Screenshot-Tour mit Beispieldaten)
Elemente:
- Karte (kopfzeile) oben bei 0/0, 360×48, surface, Baustein kopfzeile, Inhalt nebeneinander, Abstand s
  - Bild „Logo: Zug mit Gesicht auf orangem Grund“ (logo) oben links bei 16/8, 32×32
  - Text „KackZug“ (marke) oben links bei 56/8, 120×32, Schrift title – „Kack“ in accent-ink, „Zug“ in text.
- Navigation (hauptleiste) unten bei 0/680, 360×56, surface, Baustein hauptleiste, Einträge: Woche | Fahrten | Schichten | Einstellungen, Daten: Reiter aus MainViewModel.NavItems, tut: Wechselt die Hauptseite – Gewählt: Woche. Gewählter Reiter in accent mit kurzem Balken oben.
- Bereich (inhalt) Mitte bei 0/48, 360×632, Inhalt untereinander, scrollt senkrecht, Abstand m
  - Karte „Version 0.6.0 ist da.“ (update) oben bei 0/48, 360×128, accent-soft, anfangs unsichtbar, Inhalt untereinander, Daten: UpdateController: BannerText, NotesText – Update-Hinweis über jeder Hauptseite; Notizen höchstens 3 Zeilen; X blendet aus.
    - Knopf (update-schliessen) oben rechts bei 320/56, 32×32, anfangs unsichtbar, Symbol „Kreuz“, tut: Blendet den Hinweis aus
    - Fortschritt (update-fortschritt) oben bei 16/104, 328×8, accent, anfangs unsichtbar
    - Knopf „Jetzt aktualisieren“ (update-jetzt) oben bei 16/128, 328×40, accent, anfangs unsichtbar, tut: Lädt das Update von GitHub und startet die Installation
  - Reiter (wochenwahl) oben bei 16/64, 328×40, surface-alt, Einträge: Diese Woche | Nächste Woche, tut: Wechselt zwischen dieser und nächster Woche
  - Text „Diese Woche“ (wochentitel) oben bei 16/112, 328×32, Schrift h2
  - Text „Woche vom 21.12. bis 27.12.26“ (wochenzeit) oben bei 16/144, 328×16, muted, Schrift caption
  - Karte „Noch keine Schicht“ (leer) Mitte bei 16/176, 328×160, anfangs unsichtbar, Symbol „Teilen“ – Erklärt: im DB Navigator „Teilen“ und KackZug wählen.
  - Knopf „Jetzt prüfen (heute und morgen)“ (pruefen) oben bei 16/176, 328×48, accent, Symbol „Neu laden“, tut: Prüft heute und morgen live bei bahn.de
  - Fortschritt (prueft) oben bei 16/232, 328×8, accent, anfangs unsichtbar
  - Liste (tage) Mitte bei 16/232, 328×424, Inhalt untereinander, Abstand m, Daten: WeekViewModel.Days (7 Tage der gewählten Woche)
    - Karte (tag) Mitte bei 16/232, 328×168, surface-alt, Baustein tageszeile, wiederholt ×7 – Farbstreifen links in der Schichtfarbe; Tag und Datum; Schicht-Auswahl; Hin/Rück-Schalter mit Live-Abzeichen und „geprüft hh:mm“.
      - Auswahl (tag-schicht) Mitte bei 88/248, 128×32, shift-1, Einträge: frei | Frühdienst | Spätdienst, Daten: Schichten aus Schichten-Seite, tut: Setzt die Schicht des Tages
      - Knopf „Details“ (tag-details) Mitte rechts bei 248/248, 88×32, accent-ink, Symbol „Pfeil rechts“, tut: Öffnet die Detailansicht des Tages
      - Schalter „Hin 05:42“ (tag-hin) Mitte bei 88/296, 112×40, tut: Schaltet die Hinfahrt an diesem Tag an oder aus
      - Marke „?“ (tag-hin-status) Mitte rechts bei 288/304, 48×24, unknown, Daten: Letzter Live-Stand (StatusBadge) – Farben: ok, late, cancel, unknown; Text z. B. „+8 min“.
      - Schalter „Rück 14:48“ (tag-rueck) Mitte bei 88/352, 112×40, tut: Schaltet die Rückfahrt an diesem Tag an oder aus
      - Marke „?“ (tag-rueck-status) Mitte rechts bei 288/360, 48×24, unknown
  - Knopf „Mehrere Tage setzen“ (mehrere) unten bei 16/632, 328×40, Symbol „Kalender“, tut: Schaltet Markieren ein: Häkchen an jedem Tag, Leiste unten
- Karte (sammelleiste) unten bei 0/528, 360×152, surface, anfangs unsichtbar, Inhalt untereinander – Leiste unten über der Hauptleiste, solange markiert wird.
  - Text „Markierte Tage bekommen diese Schicht:“ (sammel-text) unten bei 16/544, 328×16, anfangs unsichtbar, Schrift caption
  - Auswahl (sammel-schicht) unten bei 16/568, 328×40, anfangs unsichtbar, Einträge: frei | Frühdienst | Spätdienst
  - Knopf „Abbrechen“ (sammel-abbrechen) unten links bei 16/624, 160×40, anfangs unsichtbar
  - Knopf „Übernehmen“ (sammel-uebernehmen) unten rechts bei 184/624, 160×40, accent, anfangs unsichtbar, tut: Setzt die Schicht auf alle markierten Tage
- Marke „3 Tage auf „Frühdienst“ gesetzt.“ (toast) unten bei 16/592, 328×48, text, anfangs unsichtbar – Kurze Meldung unten, Text in background-Farbe, verschwindet von selbst.
Zustände (sonst „normal“):
- Noch keine Schicht (leer): leer: sichtbar; pruefen: unsichtbar; tage: unsichtbar
- Prüft gerade (prueft): prueft: sichtbar
- Nächste Woche (naechste): wochentitel: Text „Nächste Woche“; wochenzeit: Text „Woche vom 28.12. bis 03.01.27“ – Nur heute/künftige Tage sind änderbar; nächste Woche ist ganz änderbar.
- Mehrere Tage setzen (markieren): mehrere: unsichtbar; sammelleiste: sichtbar; sammel-text: sichtbar; sammel-schicht: sichtbar; sammel-abbrechen: sichtbar; sammel-uebernehmen: sichtbar – Jeder änderbare Tag zeigt ein Häkchen zum Markieren.
- Update verfügbar (update): update: sichtbar; update-schliessen: sichtbar; update-jetzt: sichtbar
- Update lädt (update-laedt): update: sichtbar; update-fortschritt: sichtbar; update-schliessen: sichtbar – Statt des Knopfs ein Fortschrittsbalken; auf Android ggf. erst die Erlaubnis „Apps installieren“.
- Meldung (toast): toast: sichtbar

## Seite fahrt-detail: Detail eines Tages oder einer Einzelfahrt
Rahmen: Handy 360×736 (Gruppe App)
Notiz: Ersetzt die Liste auf „Woche“ oder „Fahrten“ (gleiche Vorlage TripDetailTemplate). Je Fahrt eine Karte: große Abfahrtszeit (durchgestrichen bei Ausfall), Abzeichen, „jetzt hh:mm“, Teilstrecken mit Live-Stand, Hinweise (Umstieg gefährdet), „Gerade geprüft“, Knopf zum DB Navigator. Zurück-Taste von Android schließt die Ansicht.
Hintergrund: bilder/fahrt-detail-trip-detail.png (Bildschirmfoto der Desktop-Fassung, Screenshot-Tour mit Beispieldaten)
Elemente:
- Karte (kopfzeile) oben bei 0/0, 360×48, surface, Baustein kopfzeile, Inhalt nebeneinander, Abstand s
  - Bild „Logo: Zug mit Gesicht auf orangem Grund“ (logo) oben links bei 16/8, 32×32
  - Text „KackZug“ (marke) oben links bei 56/8, 120×32, Schrift title – „Kack“ in accent-ink, „Zug“ in text.
- Navigation (hauptleiste) unten bei 0/680, 360×56, surface, Baustein hauptleiste, Einträge: Woche | Fahrten | Schichten | Einstellungen, Daten: Reiter aus MainViewModel.NavItems, tut: Wechselt die Hauptseite – Gewählt: Woche oder Fahrten. Gewählter Reiter in accent mit kurzem Balken oben.
- Bereich (inhalt) Mitte bei 0/48, 360×632, Inhalt untereinander, scrollt senkrecht, Abstand m
  - Knopf „‹ Zurück zur Woche“ (zurueck) oben links bei 16/80, 160×24, accent-ink, tut: Schließt die Detailansicht – Bei Einzelfahrten „‹ Zurück zu den Fahrten“.
  - Text „Donnerstag, 24.12.“ (titel) oben bei 16/120, 328×32, Schrift h2
  - Text „Frühdienst“ (schicht) oben bei 16/152, 328×16, Schrift caption
  - Text „An diesem Tag ist keine Fahrt eingeschaltet.“ (keine) oben bei 16/184, 328×24, muted, anfangs unsichtbar
  - Fortschritt (prueft) oben bei 16/176, 328×8, accent, anfangs unsichtbar
  - Liste (fahrten) Mitte bei 16/176, 328×496, Inhalt untereinander, Abstand m, Daten: TripDetailViewModel.Trips (Hin- und Rückfahrt)
    - Karte (fahrt) Mitte bei 16/176, 328×496, Baustein fahrtkarte, wiederholt ×2, Inhalt untereinander
      - Text „Hinfahrt“ (fahrt-titel) oben bei 32/192, 296×24, Schrift title
      - Text „05:42“ (grosse-zeit) Mitte links bei 32/224, 120×48, Schrift h1
      - Marke „+8 · Anschluss knapp“ (abzeichen) Mitte bei 152/232, 168×32, late
      - Text „jetzt 05:50“ (jetzt) Mitte bei 32/280, 296×16, late-ink, Schrift small
      - Liste (teilstrecken) Mitte bei 32/304, 296×216, Inhalt untereinander, Daten: LegDetailLine je Teilstrecke
        - Bereich (teilstrecke) Mitte bei 32/304, 296×88, Baustein teilstrecke, wiederholt ×3 – Zeit links, Schiene mit zwei Haltepunkten, Bahnhof; Linie als Kasten, Live-Abzeichen, Gleis/Zug; Fußweg als eigene Zeile mit Symbol.
      - Text „Umstieg in Beispielhausen: 0 Min. Puffer – Anschluss gefährdet“ (hinweise) unten bei 32/528, 296×40, Schrift caption
      - Text „Gerade geprüft“ (geprueft) unten bei 32/576, 296×16, Schrift caption
      - Knopf „Im DB Navigator öffnen“ (navigator) unten bei 32/600, 296×48, Symbol „Zug“, tut: Öffnet die Verbindung im DB Navigator oder im Browser
  - Knopf „Live prüfen“ (live) unten bei 16/632, 328×40, accent, anfangs unsichtbar, Symbol „Neu laden“ – Unter den Karten, nach unten gescrollt.
- Marke „Der DB Navigator ist nicht installiert. Die Verbindung öffnet im Browser.“ (toast) unten bei 32/600, 296×48, text, anfangs unsichtbar
Zustände (sonst „normal“):
- Keine Fahrt an (keine): keine: sichtbar; fahrten: unsichtbar; live: unsichtbar
- Prüft gerade (prueft): prueft: sichtbar
- Navigator wird vorbereitet (navigator): navigator: Text „Verbindung wird vorbereitet …“, gesperrt
- Zug fällt aus (ausfall): grosse-zeit: Farbe cancel-ink; abzeichen: Text „Fällt aus“, Farbe cancel – Große Zeit durchgestrichen.
- Meldung (toast): toast: sichtbar

## Seite fahrten: Einzelfahrten
Rahmen: Handy 360×736 (Gruppe App)
Notiz: Fahrten an einem einzelnen Tag (z. B. Konzert). Vergangene Fahrten löscht KackZug von selbst. Je Karte: Kicker (HEUTE/MORGEN), Name, Datum, Zeiten, Strecke, Live-Abzeichen, Details, DB Navigator, Löschen mit Rückfrage.
Hintergrund: bilder/fahrten-trips-light.png (Bildschirmfoto der Desktop-Fassung, Screenshot-Tour mit Beispieldaten)
Elemente:
- Karte (kopfzeile) oben bei 0/0, 360×48, surface, Baustein kopfzeile, Inhalt nebeneinander, Abstand s
  - Bild „Logo: Zug mit Gesicht auf orangem Grund“ (logo) oben links bei 16/8, 32×32
  - Text „KackZug“ (marke) oben links bei 56/8, 120×32, Schrift title – „Kack“ in accent-ink, „Zug“ in text.
- Navigation (hauptleiste) unten bei 0/680, 360×56, surface, Baustein hauptleiste, Einträge: Woche | Fahrten | Schichten | Einstellungen, Daten: Reiter aus MainViewModel.NavItems, tut: Wechselt die Hauptseite – Gewählt: Fahrten. Gewählter Reiter in accent mit kurzem Balken oben.
- Bereich (inhalt) Mitte bei 0/48, 360×632, Inhalt untereinander, scrollt senkrecht, Abstand m
  - Text „Einzelfahrten“ (titel) oben bei 16/64, 328×32, Schrift h2
  - Knopf „Jetzt prüfen (alle Fahrten)“ (pruefen) oben bei 16/104, 328×48, accent, Symbol „Neu laden“, tut: Prüft alle Einzelfahrten live
  - Fortschritt (prueft) oben bei 16/160, 328×8, accent, anfangs unsichtbar
  - Karte „Noch keine Einzelfahrt“ (leer) oben bei 16/104, 328×160, anfangs unsichtbar, Symbol „Zug“ – Erklärt, wie man eine Einzelfahrt aus dem DB Navigator teilt.
  - Liste (fahrten) Mitte bei 16/160, 328×232, Inhalt untereinander, Abstand m, Daten: TripsViewModel.Trips (OneOffTrip, nach Datum)
    - Karte (fahrt) Mitte bei 16/160, 328×232, Baustein einzelfahrtkarte, wiederholt ×3, Inhalt untereinander – Streifen links in accent.
      - Text „MORGEN“ (fahrt-kicker) oben Mitte bei 32/176, 200×16, accent-ink, Schrift caption
      - Text „Konzert im Stadtpark“ (fahrt-name) oben bei 32/192, 264×24, Schrift title
      - Knopf (fahrt-loeschen) oben rechts bei 304/184, 32×32, Symbol „Mülleimer“, tut: Fragt nach und löscht die Fahrt
      - Text „Freitag, 25.12.2026“ (fahrt-datum) oben bei 32/216, 264×16, Schrift caption
      - Text „22:10 → 22:41“ (fahrt-zeiten) Mitte bei 32/240, 264×24, Schrift title
      - Text „Beispielhausen → Musterstadt Hbf“ (fahrt-strecke) Mitte bei 32/264, 264×16, muted
      - Marke „?“ (fahrt-status) Mitte links bei 32/288, 48×24, unknown
      - Knopf „Details“ (fahrt-details) Mitte rechts bei 248/288, 88×32, accent-ink, tut: Öffnet die Detailansicht der Fahrt
      - Knopf „Im DB Navigator öffnen“ (fahrt-navigator) Mitte bei 32/328, 304×48, Symbol „Zug“
  - Knopf „Verbindung von Hand eingeben“ (hand) Mitte bei 16/400, 328×48, Symbol „Plus“, tut: Öffnet die Eingabe von Hand
  - Text „Nur falls Teilen aus dem DB Navigator nicht klappt.“ (hand-hinweis) Mitte bei 16/456, 328×16, Schrift caption
Zustände (sonst „normal“):
- Keine Einzelfahrt (leer): leer: sichtbar; pruefen: unsichtbar; fahrten: unsichtbar
- Prüft gerade (prueft): prueft: sichtbar

## Seite schichten: Schichten
Rahmen: Handy 360×736 (Gruppe App)
Notiz: Liste der Schichten (z. B. Frühdienst) mit gespeicherter Hin- und Rückverbindung. Eine Verbindung kommt meist über „Teilen“ aus dem DB Navigator (öffnet den Import), sonst von Hand. Tippen auf eine Karte öffnet den Editor.
Hintergrund: bilder/schichten-shifts-light.png (Bildschirmfoto der Desktop-Fassung, Screenshot-Tour mit Beispieldaten)
Elemente:
- Karte (kopfzeile) oben bei 0/0, 360×48, surface, Baustein kopfzeile, Inhalt nebeneinander, Abstand s
  - Bild „Logo: Zug mit Gesicht auf orangem Grund“ (logo) oben links bei 16/8, 32×32
  - Text „KackZug“ (marke) oben links bei 56/8, 120×32, Schrift title – „Kack“ in accent-ink, „Zug“ in text.
- Navigation (hauptleiste) unten bei 0/680, 360×56, surface, Baustein hauptleiste, Einträge: Woche | Fahrten | Schichten | Einstellungen, Daten: Reiter aus MainViewModel.NavItems, tut: Wechselt die Hauptseite – Gewählt: Schichten. Gewählter Reiter in accent mit kurzem Balken oben.
- Bereich (inhalt) Mitte bei 0/48, 360×632, Inhalt untereinander, scrollt senkrecht, Abstand m
  - Text „Schichten“ (titel) oben links bei 16/64, 200×32, Schrift h2
  - Knopf „Neue Schicht“ (neu) oben rechts bei 216/64, 128×40, accent, Symbol „Plus“, tut: Öffnet den Editor für eine neue Schicht
  - Karte „Noch keine Schicht“ (leer) oben bei 16/120, 328×160, anfangs unsichtbar, Symbol „Teilen“
  - Liste (schichten) Mitte bei 16/120, 328×456, Inhalt untereinander, Abstand m, Daten: ShiftsViewModel.Shifts
    - Karte (schicht) oben bei 16/120, 328×144, Baustein schichtkarte, wiederholt ×3, Inhalt untereinander, tut: Öffnet den Editor dieser Schicht – Streifen links in der Schichtfarbe.
      - Marke „Frühdienst“ (schicht-name) oben links bei 32/136, 120×32, shift-1
      - Text „Hinfahrt: 05:42 Musterstadt Hbf → …“ (schicht-hin) oben bei 32/176, 296×32
      - Text „Rückfahrt: 14:48 Beispielhausen → …“ (schicht-rueck) oben bei 32/216, 296×32
  - Knopf „Verbindung von Hand eingeben“ (hand) unten bei 16/592, 328×48, Symbol „Zug“, tut: Öffnet die Eingabe von Hand
  - Text „Nur falls Teilen aus dem DB Navigator nicht klappt.“ (hand-hinweis) unten bei 16/648, 328×16, Schrift caption
Zustände (sonst „normal“):
- Keine Schicht (leer): leer: sichtbar; schichten: unsichtbar

## Seite schicht-editor: Schicht bearbeiten
Rahmen: Handy 360×1120 (Gruppe App); Inhalt scrollt senkrecht
Notiz: Ersetzt die Schichtenliste. Name, Farbe aus sechs Schichtfarben, Hin- und Rückverbindung als Karten mit Teilstrecken (Entfernen je Richtung), Speichern, Abbrechen, Löschen mit Rückfrage. Lange Seite, scrollt; das Foto zeigt nur den oberen Teil und ist deshalb nicht gesetzt.
Elemente:
- Karte (kopfzeile) oben bei 0/0, 360×48, surface, Baustein kopfzeile, Inhalt nebeneinander, Abstand s
  - Bild „Logo: Zug mit Gesicht auf orangem Grund“ (logo) oben links bei 16/8, 32×32
  - Text „KackZug“ (marke) oben links bei 56/8, 120×32, Schrift title – „Kack“ in accent-ink, „Zug“ in text.
- Navigation (hauptleiste) unten bei 0/1064, 360×56, surface, Baustein hauptleiste, Einträge: Woche | Fahrten | Schichten | Einstellungen, Daten: Reiter aus MainViewModel.NavItems, tut: Wechselt die Hauptseite – Gewählt: Schichten. Gewählter Reiter in accent mit kurzem Balken oben.
- Bereich (inhalt) Mitte bei 0/48, 360×1016, Inhalt untereinander, scrollt senkrecht, Abstand l
  - Text „Schicht bearbeiten“ (titel) oben bei 16/64, 328×32, Schrift h2
  - Text „Name“ (name-label) oben bei 16/112, 328×16, Schrift caption
  - Eingabe „Frühdienst“ (name) oben bei 16/128, 328×40, Daten: z. B. Frühdienst
  - Text „Farbe“ (farbe-label) oben bei 16/184, 328×16, Schrift caption
  - Liste (farben) oben bei 16/200, 328×48, Inhalt nebeneinander, Abstand s, Einträge: Blau | Violett | Petrol | Pink | Braun | Grau, tut: Wählt die Schichtfarbe (Haken) – Runde Farbflächen shift-1 bis shift-6; die gewählte trägt einen Haken.
  - Karte (hin) Mitte bei 16/264, 328×320, Baustein verbindungskarte, Inhalt untereinander
    - Text „Hinfahrt“ (hin-titel) oben Mitte bei 32/288, 200×24, Schrift title
    - Knopf „Entfernen“ (hin-entfernen) oben rechts bei 232/280, 104×32, cancel-ink, Symbol „Mülleimer“, tut: Entfernt die Hinverbindung
    - Text „Noch keine Verbindung. Tipp im DB Navigator auf „Teilen“ und wähl KackZug.“ (hin-keine) oben bei 32/320, 296×40, muted, anfangs unsichtbar
    - Liste (hin-strecken) Mitte bei 32/320, 296×248, Inhalt untereinander, Daten: LegLine je Teilstrecke
      - Bereich (hin-strecke) oben bei 32/320, 296×72, Baustein teilstrecke, wiederholt ×3
  - Karte (rueck) Mitte bei 16/600, 328×200, Baustein verbindungskarte, Inhalt untereinander
    - Text „Rückfahrt“ (rueck-titel) Mitte bei 32/624, 200×24, Schrift title
    - Knopf „Entfernen“ (rueck-entfernen) Mitte rechts bei 232/616, 104×32, cancel-ink, Symbol „Mülleimer“
    - Liste (rueck-strecken) Mitte bei 32/656, 296×128, Inhalt untereinander
      - Bereich (rueck-strecke) Mitte bei 32/656, 296×72, Baustein teilstrecke
  - Knopf „Speichern“ (speichern) unten bei 16/824, 328×48, accent, tut: Speichert und zeigt die Liste mit Meldung „Gespeichert. Ich pass auf.“
  - Knopf „Abbrechen“ (abbrechen) unten bei 16/888, 328×48, tut: Zurück zur Liste
  - Knopf „Schicht löschen“ (loeschen) unten bei 16/952, 328×48, cancel-ink, Symbol „Mülleimer“, tut: Fragt nach und löscht die Schicht
Zustände (sonst „normal“):
- Neue Schicht (neu): titel: Text „Neue Schicht“; name: Text „“; loeschen: unsichtbar; hin-keine: sichtbar; hin-strecken: unsichtbar; hin-entfernen: unsichtbar

## Seite einstellungen: Einstellungen
Rahmen: Handy 360×2128 (Gruppe App); Inhalt scrollt senkrecht
Notiz: Lange Seite in Gruppen. Jede Änderung speichert sofort und zeigt kurz „Gespeichert“. Zahlenfelder prüfen beim Verlassen. Das Foto zeigt nur den oberen Teil und ist deshalb nicht gesetzt (Bilder: settings-*.png der Tour).
Elemente:
- Karte (kopfzeile) oben bei 0/0, 360×48, surface, Baustein kopfzeile, Inhalt nebeneinander, Abstand s
  - Bild „Logo: Zug mit Gesicht auf orangem Grund“ (logo) oben links bei 16/8, 32×32
  - Text „KackZug“ (marke) oben links bei 56/8, 120×32, Schrift title – „Kack“ in accent-ink, „Zug“ in text.
- Navigation (hauptleiste) unten bei 0/2072, 360×56, surface, Baustein hauptleiste, Einträge: Woche | Fahrten | Schichten | Einstellungen, Daten: Reiter aus MainViewModel.NavItems, tut: Wechselt die Hauptseite – Gewählt: Einstellungen. Gewählter Reiter in accent mit kurzem Balken oben.
- Bereich (inhalt) Mitte bei 0/48, 360×2024, Inhalt untereinander, scrollt senkrecht, Abstand xs
  - Text „Einstellungen“ (titel) oben bei 16/64, 328×32, Schrift h2
  - Text „Damit Alarme sicher ankommen“ (rechte-titel) oben bei 16/112, 328×24, muted, Schrift small
  - Karte (rechte) oben bei 16/144, 328×80, Baustein einstellungsgruppe, Inhalt untereinander
    - Karte „Benachrichtigungen“ (recht) oben bei 24/152, 312×64, Baustein einstellungszeile, wiederholt ×4, Daten: IPlatform.Permissions – Android: Benachrichtigungen, Exakte Alarme, Vollbild, Akku-Optimierung; je Zeile „Erlaubt“ (ok) oder „Fehlt“ (cancel) mit Knopf „Erlauben“. Desktop: Hinweis statt Liste.
  - Text „Wann geprüft wird“ (wann-titel) oben bei 16/240, 328×24, muted, Schrift small
  - Karte (wann) oben bei 16/272, 328×344, Baustein einstellungsgruppe, Inhalt untereinander
    - Häkchen „Vor der ersten Abfahrt: 2 Std., 90 Min., 1 Std., 45 Min., 30 Min., 15 Min. vorher“ (vorlauf) oben bei 24/280, 312×120 – Mehrfachwahl, Häkchen in accent; Hinweis „Echtzeit gibt es meist erst kurz vorher.“
    - Schalter „Am Abend vorher prüfen“ (abend) oben bei 24/416, 312×48
    - Eingabe „Uhrzeit 20:00“ (abend-zeit) oben bei 24/480, 312×48 – Nur sichtbar, wenn Abend-Check an; ungültig: Hinweis in late-ink.
    - Schalter „Auch melden, wenn alles im Plan ist“ (abend-ok) oben bei 24/544, 312×64
  - Text „Was gemeldet wird“ (was-titel) oben bei 16/632, 328×24, muted, Schrift small
  - Karte (was) Mitte bei 16/664, 328×456, Baustein einstellungsgruppe, Inhalt untereinander
    - Eingabe „Verspätung ab 5 Minuten“ (verspaetung) oben bei 24/672, 312×56
    - Eingabe „Zeit zum Umsteigen 4 Minuten“ (umstieg) Mitte bei 24/744, 312×56
    - Schalter „Hartnäckig melden“ (hartnaeckig) Mitte bei 24/816, 312×48
    - Schalter „Alarmton“ (ton) Mitte bei 24/880, 312×48
    - Schalter „Vollbild-Alarm“ (vollbild) Mitte bei 24/944, 312×48
    - Schalter „Nicht stören durchbrechen“ (nichtstoeren) Mitte bei 24/1008, 312×48
    - Knopf „Testalarm“ (testalarm) Mitte bei 24/1072, 312×40, Symbol „Glocke“, tut: Löst einen Probealarm aus
  - Text „Neue Woche“ (neue-woche-titel) Mitte bei 16/1136, 328×24, muted, Schrift small
  - Karte (neue-woche) Mitte bei 16/1168, 328×96, Baustein einstellungsgruppe, Inhalt untereinander
    - Häkchen „Woche von vorher übernehmen / Leer beginnen“ (kopieren) Mitte bei 24/1176, 312×80 – Zwei Optionsknöpfe (eine Wahl).
  - Text „Aussehen“ (aussehen-titel) Mitte bei 16/1280, 328×24, muted, Schrift small
  - Karte (aussehen) unten bei 16/1312, 328×296, Baustein einstellungsgruppe, Inhalt untereinander
    - Reiter „Sprache“ (sprache) Mitte bei 24/1320, 312×56, Einträge: System | Deutsch | English
    - Reiter „Design“ (thema) Mitte bei 24/1392, 312×40, Einträge: System | Hell | Dunkel
    - Knopf „Akzentfarbe (Farbwähler)“ (akzent) unten bei 24/1448, 312×48 – ColorPicker; ändert accent zur Laufzeit.
    - Liste „Farbvorlagen“ (vorlagen) unten bei 24/1512, 312×88, Einträge: Orange (Standard) | Petrol | Blau | Violett | Schiefer, tut: Setzt die Akzentfarbe
  - Text „Updates“ (updates-titel) unten bei 16/1624, 328×24, muted, Schrift small
  - Karte (updates) unten bei 16/1656, 328×200, Baustein einstellungsgruppe, Inhalt untereinander
    - Schalter „Nach Updates suchen“ (update-pruefen) unten bei 24/1664, 312×48
    - Schalter „Vorabversionen“ (vorab) unten bei 24/1728, 312×48
    - Knopf „Jetzt nach Updates suchen“ (update-jetzt) unten bei 24/1792, 312×56, Symbol „Neu laden“, tut: Fragt GitHub nach einer neuen Version
  - Knopf „Kurzanleitung zeigen“ (tutorial) unten bei 16/1880, 328×40, Symbol „Fragezeichen“, tut: Öffnet die Kurzanleitung
  - Text „Version 0.5.1“ (version) unten bei 16/1936, 328×16, Schrift caption
  - Text „Kein Angebot der Deutschen Bahn. Angaben ohne Gewähr.“ (haftung) unten bei 16/1960, 328×48, Schrift caption
- Marke „Gespeichert“ (gespeichert) unten Mitte bei 96/2024, 168×40, ok, anfangs unsichtbar, Symbol „Haken“ – Blendet kurz unten ein, wenn eine Einstellung gespeichert wurde.
Zustände (sonst „normal“):
- Gespeichert (gespeichert): gespeichert: sichtbar
- Abend-Check aus (abend-aus): abend-zeit: unsichtbar

## Seite tutorial: Kurzanleitung
Rahmen: Handy 360×736 (Dialog, Gruppe App)
Notiz: Dialog über der App beim ersten Start und nach jedem Update (dann mit Versionstext). Sechs Schritte: Willkommen, Verbindung teilen, Woche planen, Einzelfahrten, Prüfen und melden, Damit Alarme ankommen. Punkte zeigen den Schritt. Zurück-Taste geht einen Schritt zurück.
Hintergrund: bilder/tutorial-tutorial-1.png (Bildschirmfoto der Desktop-Fassung, Screenshot-Tour mit Beispieldaten)
Elemente:
- Bereich (abdunkeln) Mitte bei 0/0, 360×736, overlay, Inhalt untereinander
  - Karte (karte) Mitte bei 16/104, 328×528, Inhalt untereinander, Abstand l
    - Bild „Logo (Schritt 1) oder Symbol im Kreis“ (bild) oben Mitte bei 112/128, 136×136
    - Text „Willkommen bei KackZug“ (titel) Mitte bei 40/288, 280×32, Schrift title
    - Text „KackZug prüft deine Zugverbindungen zur Arbeit und meldet sich laut, wenn etwas nicht stimmt.“ (text) Mitte bei 40/328, 280×96, muted
    - Liste (punkte) Mitte bei 128/440, 104×16, Inhalt nebeneinander, Einträge: 1 | 2 | 3 | 4 | 5 | 6 – Aktueller Punkt in accent.
    - Knopf „Weiter“ (weiter) unten bei 40/472, 280×48, accent
    - Knopf „Los geht's“ (los) unten bei 40/472, 280×48, accent, anfangs unsichtbar, tut: Schließt die Kurzanleitung
    - Knopf „Zu den Einstellungen“ (zu-einstellungen) unten bei 40/528, 280×40, anfangs unsichtbar, tut: Schließt und öffnet Einstellungen
    - Knopf „Zurück“ (zurueck) unten links bei 40/576, 120×40, anfangs unsichtbar
    - Knopf „Überspringen“ (ueberspringen) unten rechts bei 200/576, 120×40, tut: Schließt die Kurzanleitung
Zustände (sonst „normal“):
- Mittlerer Schritt (mitte): zurueck: sichtbar; titel: Text „Verbindung teilen“
- Letzter Schritt (letzter): weiter: unsichtbar; los: sichtbar; zu-einstellungen: sichtbar; zurueck: sichtbar; ueberspringen: unsichtbar; titel: Text „Damit Alarme ankommen“

## Seite import: Verbindung übernehmen
Rahmen: Handy 360×1280 (Blatt von unten, Gruppe App); Inhalt scrollt senkrecht
Notiz: Blatt von unten, öffnet sich, wenn ein Link aus dem DB Navigator mit „Teilen“ an KackZug geht (Android-Intent). Lädt die Verbindung bei bahn.de, zeigt die Teilstrecken und fragt: für eine Schicht (welche, Hin/Rück) oder als Einzelfahrt (Datum, Name). Ersetzt es eine vorhandene Fahrt, steht Vorher/Nachher da. Lang, scrollt; Foto nicht gesetzt, weil es nur den oberen Teil zeigt.
Elemente:
- Bereich (abdunkeln) Mitte bei 0/0, 360×1280, overlay, Inhalt untereinander
  - Karte (blatt) Mitte bei 0/0, 360×1280, surface, Inhalt untereinander, scrollt senkrecht, Abstand l – Ecken oben rund, Griff oben.
    - Text „Verbindung wird geladen …“ (laedt-titel) oben bei 16/32, 328×24, anfangs unsichtbar, Schrift title
    - Fortschritt (laedt-balken) oben bei 16/64, 328×8, accent, anfangs unsichtbar
    - Text „Hm, den Link konnte ich nicht lesen.“ (fehler-titel) oben bei 16/32, 328×48, cancel-ink, anfangs unsichtbar, Schrift title, Symbol „Warnung“
    - Knopf „Von Hand eingeben“ (fehler-hand) oben bei 16/96, 328×48, accent, anfangs unsichtbar, tut: Wechselt zur Eingabe von Hand
    - Text „Verbindung erkannt“ (titel) oben bei 16/32, 240×24, Schrift title
    - Knopf „Eingabe ändern“ (aendern) oben rechts bei 256/24, 88×32, anfangs unsichtbar, tut: Zurück zur Eingabe von Hand
    - Text „22:10 Beispielhausen → Musterstadt Hbf 22:41 (RB21)“ (zusammenfassung) oben bei 16/56, 328×40, muted
    - Liste (strecken) oben bei 16/104, 328×104, surface-alt, Inhalt untereinander
      - Bereich (strecke) oben bei 24/112, 312×88, Baustein teilstrecke
    - Text „Wofür ist die Verbindung?“ (wofuer) oben bei 16/224, 328×32, Schrift title
    - Reiter (art) oben bei 16/264, 328×96, accent-soft, Einträge: Schicht | Einzelfahrt – Zwei große Wahlkacheln mit Symbol und Untertitel („Jede Woche wieder“ / „Nur an einem Tag“).
    - Text „Welche Schicht?“ (schicht-label) oben bei 16/376, 328×16, Schrift caption
    - Liste (schichtwahl) Mitte bei 16/400, 328×224, Inhalt untereinander, Abstand s, Einträge: Frühdienst | Spätdienst | Nachtdienst | Neue Schicht, Daten: ImportViewModel.Targets – Optionsknöpfe als Kacheln; gewählte Kachel accent-soft mit accent-Rand.
    - Eingabe (neuer-name) Mitte bei 16/632, 328×48, Daten: Name der neuen Schicht, z. B. Frühdienst
    - Text „Hin- oder Rückfahrt?“ (richtung-label) Mitte bei 16/696, 328×16, Schrift caption
    - Reiter (richtung) Mitte bei 16/720, 328×48, surface-alt, Einträge: Hinfahrt | Rückfahrt
    - Eingabe „25.12.2026“ (datum) oben links bei 16/400, 160×40, anfangs unsichtbar – Datumsfeld; daneben der Wochentag; Fehler in late-ink.
    - Eingabe (fahrtname) Mitte bei 16/464, 328×40, anfangs unsichtbar, Daten: Name der Fahrt, höchstens 60
    - Karte „Die vorhandene Fahrt wird ersetzt“ (ersetzt) unten bei 16/784, 328×160, surface-alt, anfangs unsichtbar – Vorher (muted) und Nachher.
    - Text „Gleise konnten gerade nicht geladen werden.“ (hinweis) Mitte bei 16/784, 328×32, late-ink, anfangs unsichtbar, Schrift caption
    - Knopf „Speichern“ (speichern) unten bei 16/960, 328×48, accent, tut: Speichert und schließt; Meldung „Hinfahrt für Frühdienst gespeichert.“
    - Knopf „Abbrechen“ (abbrechen) unten bei 16/1024, 328×48, tut: Schließt das Blatt
    - Text „Gespeichert wird das Muster (Bahnhöfe, Uhrzeiten, Linie), nicht das Datum.“ (speicher-hinweis) unten bei 16/1088, 328×48, Schrift caption
Zustände (sonst „normal“):
- Lädt (laedt): laedt-titel: sichtbar; laedt-balken: sichtbar; titel: unsichtbar; zusammenfassung: unsichtbar; strecken: unsichtbar; wofuer: unsichtbar; art: unsichtbar; schicht-label: unsichtbar; schichtwahl: unsichtbar; neuer-name: unsichtbar; richtung-label: unsichtbar; richtung: unsichtbar; speichern: unsichtbar; abbrechen: unsichtbar; speicher-hinweis: unsichtbar
- Link nicht lesbar (fehler): fehler-titel: sichtbar; fehler-hand: sichtbar; titel: unsichtbar; zusammenfassung: unsichtbar; strecken: unsichtbar; wofuer: unsichtbar; art: unsichtbar; schicht-label: unsichtbar; schichtwahl: unsichtbar; neuer-name: unsichtbar; richtung-label: unsichtbar; richtung: unsichtbar; speichern: unsichtbar; speicher-hinweis: unsichtbar – „Abbrechen“ heißt hier „Schließen“.
- Als Einzelfahrt (einzelfahrt): schicht-label: unsichtbar; schichtwahl: unsichtbar; neuer-name: unsichtbar; richtung-label: unsichtbar; richtung: unsichtbar; datum: sichtbar; fahrtname: sichtbar
- Ersetzt vorhandene Fahrt (ersetzt): ersetzt: sichtbar
- Nach Eingabe von Hand (von-hand): aendern: sichtbar; hinweis: sichtbar

## Seite von-hand: Verbindung von Hand
Rahmen: Handy 360×736 (Blatt von unten, Gruppe App)
Notiz: Im selben Blatt wie der Import, wenn Teilen nicht klappt (Knopf auf Schichten/Fahrten oder nach Lesefehler). Je Teilstrecke: Von/Nach mit Haltestellensuche bei bahn.de, Abfahrt, Ankunft, Linie, Zugnummer. Fußwege ergänzt KackZug selbst. „Weiter“ führt zur Zuordnung (Import, bereit).
Hintergrund: bilder/von-hand-manual-empty.png (Bildschirmfoto der Desktop-Fassung, Screenshot-Tour mit Beispieldaten)
Elemente:
- Bereich (abdunkeln) Mitte bei 0/0, 360×736, overlay, Inhalt untereinander
  - Karte (blatt) Mitte bei 0/0, 360×736, surface, Inhalt untereinander, scrollt senkrecht, Abstand l
    - Text „Verbindung von Hand“ (titel) oben bei 16/32, 328×24, Schrift title
    - Text „Pro Zug, Bus oder Bahn eine Teilstrecke. Fußwege beim Umsteigen ergänzt KackZug selbst.“ (intro) oben bei 16/56, 328×40, muted
    - Liste (strecken) Mitte bei 16/104, 328×400, Inhalt untereinander, Abstand m, Daten: ManualEntryViewModel.Legs
      - Karte (strecke) Mitte bei 16/104, 328×400, surface-alt, Baustein teilstrecke-eingabe, Inhalt untereinander – „Entfernen“ ab der zweiten Teilstrecke.
        - Text „Teilstrecke 1“ (strecke-titel) oben Mitte bei 32/120, 200×16, Schrift small
        - Eingabe (von) oben Mitte bei 32/160, 200×40, Baustein haltestellensuche, Daten: Bahnhof oder Haltestelle – Suchfeld mit „Suchen“, Ergebnisliste; nach Wahl Name mit „Ändern“.
        - Knopf „Suchen“ (von-suchen) oben rechts bei 240/160, 88×40, tut: Sucht Haltestellen bei bahn.de
        - Liste (treffer) Mitte bei 32/208, 296×88, anfangs unsichtbar, Inhalt untereinander, Einträge: Musterstadt Hbf | Musterstadt Süd
        - Eingabe (nach) Mitte bei 32/312, 200×40, Baustein haltestellensuche, Daten: Bahnhof oder Haltestelle
        - Knopf „Suchen“ (nach-suchen) Mitte rechts bei 240/312, 88×40
        - Eingabe „06:42“ (abfahrt) Mitte links bei 32/376, 136×40
        - Eingabe „07:10“ (ankunft) Mitte rechts bei 184/376, 136×40
        - Eingabe „RE 1, Bus 11“ (linie) Mitte links bei 32/440, 136×40
        - Eingabe „4711“ (zugnummer) Mitte rechts bei 184/440, 136×40
    - Knopf „Umstieg: weitere Teilstrecke“ (umstieg) unten bei 16/520, 328×48, Symbol „Plus“
    - Text „Abfahrt fehlt bei Teilstrecke 1.“ (fehler) unten bei 16/576, 328×24, cancel-ink, anfangs unsichtbar
    - Knopf „Weiter“ (weiter) unten bei 16/608, 328×48, accent, tut: Baut die Verbindung und zeigt die Zuordnung
    - Knopf „Abbrechen“ (abbrechen) unten bei 16/664, 328×48
Zustände (sonst „normal“):
- Suchergebnisse (treffer): treffer: sichtbar
- Eingabe unvollständig (fehler): fehler: sichtbar

## Seite rueckfrage: Rückfrage
Rahmen: Handy 360×736 (Dialog, Gruppe App)
Notiz: Ein Bestätigungsdialog für alles, was etwas löscht (ConfirmViewModel): Schicht löschen, Einzelfahrt löschen. Bestätigen ist rot (destructive).
Hintergrund: bilder/rueckfrage-shift-delete-confirm.png (Bildschirmfoto der Desktop-Fassung, Screenshot-Tour mit Beispieldaten)
Elemente:
- Bereich (abdunkeln) Mitte bei 0/0, 360×736, overlay, Inhalt untereinander
  - Karte (karte) Mitte bei 16/280, 328×176, Inhalt untereinander, Abstand m
    - Text „Schicht löschen?“ (titel) Mitte bei 40/304, 280×24, Schrift title
    - Text „„Frühdienst“ wird gelöscht. Tage mit dieser Schicht sind danach frei.“ (text) Mitte bei 40/336, 280×48
    - Knopf „Abbrechen“ (abbrechen) Mitte bei 120/400, 104×40, tut: Schließt
    - Knopf „Löschen“ (bestaetigen) Mitte rechts bei 232/400, 88×40, cancel-ink, tut: Löscht und zeigt eine Meldung
Zustände (sonst „normal“):
- Einzelfahrt löschen (fahrt): titel: Text „Fahrt löschen?“; text: Text „„Konzert im Stadtpark“ wird gelöscht.“

## Seite alarm: Alarm (Vollbild)
Rahmen: Handy 360×736 (Gruppe Android)
Notiz: Nur Android, eigene Activity (AlarmActivity), kein Avalonia: erscheint über dem Sperrbildschirm bei Ausfall, Verspätung oder gefährdetem Anschluss, mit Ton/Vibration bis „Gesehen“. Pulsierender Block in der Farbe der Schwere. Kein Foto (nur auf dem Gerät).
Elemente:
- Bereich (grund) Mitte bei 0/0, 360×736, background, Inhalt untereinander, Abstand l
  - Text „HINFAHRT · FRÜHDIENST“ (kicker) oben bei 24/48, 312×24, muted, Schrift small
  - Karte (block) oben bei 24/96, 312×160, cancel, Inhalt untereinander – Farbe nach Schwere (cancel/late), pulsiert.
    - Text „Zug fällt aus“ (schlagzeile) oben bei 48/120, 264×48, onaccent, Schrift h1
    - Text „RE7 05:42 Musterstadt Hbf“ (zugzeile) oben bei 48/184, 264×32, onaccent, Schrift title
  - Text „Nächste Verbindung 06:12, Ankunft 06:48.“ (text) Mitte bei 24/280, 312×248, muted, Schrift body
  - Knopf „Gesehen“ (gesehen) unten bei 24/552, 312×72, surface, tut: Bestätigt und stoppt Ton
  - Knopf „Im DB Navigator öffnen“ (navigator) unten bei 24/640, 312×56, tut: Bestätigt und öffnet den DB Navigator

## Seite benachrichtigung: Benachrichtigung
Rahmen: Handy 360×176 (Tray-Menü, Gruppe Android)
Notiz: Nur Android: Meldung in der Leiste (Kanäle Störung, Störung bei Nicht stören, leise, Info). Bei Störung mit Knöpfen; Tippen öffnet die App. Abend-Check „alles im Plan“ als Info ohne Knöpfe.
Elemente:
- Karte (meldung) Mitte bei 8/16, 344×136, surface, Inhalt untereinander
  - Text „KackZug · jetzt“ (app) oben bei 24/24, 312×16, muted, Schrift caption
  - Text „Hinfahrt: RE7 +8 min“ (titel) Mitte bei 24/48, 312×24, Schrift title
  - Text „Anschluss in Beispielhausen knapp.“ (text) Mitte bei 24/72, 312×24
  - Menü (knoepfe) unten bei 24/104, 312×40, Einträge: Gesehen | Im DB Navigator öffnen, tut: Gesehen: stoppt Wiederholung; Navigator: öffnet die Verbindung

## Tabellen
- kackzug.json (appdata): SchemaVersion int (Pflicht), Settings Settings (Pflicht), Shifts Shift[], CurrentWeek WeekPlan, NextWeek WeekPlan, Trips OneOffTrip[], CheckStates CheckState[], LastUpdateCheck datetime – Datei im App-Ordner (AppDataStore), ein JSON-Objekt AppData; kein SQL.
- Shift (shift): Id guid (Primärschlüssel), Name text (Pflicht), ColorHex text, Outbound SavedConnection, Return SavedConnection – Teil von kackzug.json
- WeekPlan.Days (dayplan): Day weekday (Primärschlüssel), ShiftId guid (Fremdschlüssel), OutboundEnabled bool, ReturnEnabled bool – 7 Tage je Woche (WeekStart), aktuelle und nächste Woche
- OneOffTrip (oneofftrip): Id guid (Primärschlüssel), Name text, TravelDate date (Pflicht), Connection SavedConnection (Pflicht), CreatedAt datetime – Einzelfahrt; vergangene löscht DataMaintenance
- SavedConnection / Leg (savedconnection): Legs[].Kind ride|walk, Legs[].From / To Station(Name, EvaNumber), Legs[].PlannedDeparture / Arrival time, Legs[].Line / TrainNumber / PlannedPlatform text, ImportedAt datetime – Verbindung als Liste von Teilstrecken; Muster ohne Datum
- CheckState (checkstate): Date date (Primärschlüssel), ShiftId guid (Fremdschlüssel), Direction outbound|return (Primärschlüssel), LastStatusHash text, LastNotifiedHash text, LastCheckedAt datetime – Letzter Prüfstand je Datum, Schicht, Richtung; verhindert doppelte Meldungen
- pending-alarms.json (pendingalarm): NotificationId int (Primärschlüssel), Headline text, Text text – Zweite Datei (PendingAlarmStore): Alarme, die noch bestätigt werden müssen
Beziehungen:
- dayplan.ShiftId n-1 shift.Id – leer = frei
- checkstate.ShiftId n-1 shift.Id

## Endpunkte
- GET /web/api/reiseloesung/orte (orte) „Haltestellen suchen“: Eingaben suchbegriff, typ=ALL, limit=10; Ausgaben Orte mit EVA-Nummer – bahn.de (fremd, ohne Schlüssel); Eingabe von Hand
- GET /web/api/angebote/verbindung/{vbid} (verbindung) „Geteilte Verbindung lesen“: Ausgaben recon-Zeichenkette – Import
- POST /web/api/angebote/recon (recon) „Verbindung auflösen“: Ausgaben Teilstrecken mit Zeiten, Gleisen; schreibt datenbank:savedconnection – beim Speichern – Import
- POST /web/api/angebote/fahrplan (fahrplan) „Verbindungen suchen“ – Prüfung und Alternativen
- GET /web/api/reiseloesung/abfahrten (abfahrten) „Abfahrtstafel“: Eingaben ortExtId, Zeit; schreibt datenbank:checkstate – Prüfergebnis – Live-Stand je Zug
- GET /web/api/reiseloesung/fahrt (fahrt) „Fahrtverlauf“: Eingaben journeyId; schreibt datenbank:checkstate – Live-Stand, Gleis
- POST /web/api/angebote/verbindung/teilen (teilen) „Link für DB Navigator“: Ausgaben vbid – Knopf „Im DB Navigator öffnen“
- GET /repos/{owner}/{repo}/releases (releases) „Releases (GitHub)“: Eingaben per_page – api.github.com, Update-Prüfung

## Dienste
- Dienst KackZug-App (app) auf Android-Handy (Avalonia) – Oberfläche; Desktop-Fassung nur zum Entwickeln
- Dienst Hintergrundprüfung (pruefung) auf Android (AlarmManager, Receiver) – CheckAlarmReceiver/BootReceiver; BackgroundCheck plant nächste Prüfung, meldet
- Speicher JSON-Dateien (speicher) auf App-Ordner auf dem Gerät – kackzug.json, pending-alarms.json
- Fremder Dienst bahn.de Web-API (bahn), nur benannt (keine Schlüssel im Plan) – inoffiziell, ohne Konto
- Fremder Dienst DB Navigator (navigator), nur benannt (keine Schlüssel im Plan) – Teilt Links an KackZug; wird zum Öffnen einer Verbindung gestartet
- Fremder Dienst GitHub Releases (github), nur benannt (keine Schlüssel im Plan) – Updates (APK)
Verbindungen:
- app --Datei--> speicher
- pruefung --Datei--> speicher
- app --HTTPS--> bahn
- pruefung --HTTPS--> bahn
- navigator --Android-Intent (Teilen)--> app
- app --HTTPS--> github
- app --HTTPS--> api:releases
