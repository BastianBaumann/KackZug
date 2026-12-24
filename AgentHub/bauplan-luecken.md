# Lückenliste Bauplan (Ist-Stand KackZug, 2026-12-24)

Quelle: KackZug, Stand b88ac93. Seiten: 12, Pfeile: 39, Bilder: 7 (Screenshot-Tour der Desktop-Fassung mit
Beispieldaten, `KACKZUG_SCREENSHOTS` + `KACKZUG_DEMO=1`, eigener Datenordner). Geprüft mit `core/board/bauplan.py`
(AgentHub dev 6dad6a8d97), Revision 10.

| # | Wo (Datei / Seite) | Was die App hat | Wie im Plan gelöst | Wichtig? |
|---|---|---|---|---|
| 1 | SettingsView.axaml / einstellungen, ShiftsView.axaml / schicht-editor, ImportView.axaml / import | Lange Seiten, die scrollen; die Screenshot-Tour fotografiert nur den sichtbaren Teil (400×820) | Rahmen lang (bis 2128 dp), **ohne Foto**: `background_changes` passt den Rahmen an die Bildgröße an, ein Ausschnitt-Foto würde die Seite kürzen. Fotos liegen nur in der Tour (`settings-*.png`, `shift-editor.png`, `import-*.png`) | wichtig |
| 2 | MainView.axaml / alle Hauptseiten | Hülle mit Kopfzeile, Hauptleiste, Update-Hinweis, Meldung (Toast), Overlays für Dialog/Blatt/Kurzanleitung über **jeder** Seite | Kopfzeile/Hauptleiste als Bausteine auf jeder Seite; Update-Hinweis und Toast nur als Zustände auf `woche` mit Notiz „gilt auf jeder Hauptseite“ | wichtig |
| 3 | TripDetailTemplate / fahrt-detail | Dieselbe Detailansicht ersetzt die Liste in „Woche“ **und** „Fahrten“; Zurück-Text und Ziel hängen von der Herkunft ab | Eine Seite, Pfeile von beiden; Rückpfeil nur zu `woche`, Notiz nennt „Fahrten“ | mittel |
| 4 | Dialoge, Blätter / tutorial, import, von-hand, rueckfrage | Liegen über der Seite, von der aus sie geöffnet wurden; Schließen führt dorthin zurück | Pfeil „zurück“ geht fest zu einer Seite (meist `woche`), Notiz „zurück, wo geöffnet“. Ein Pfeil „zurück zur vorigen Seite“ fehlt im Format | mittel |
| 5 | Android-Intent „Teilen“ / import | Import startet von außen (DB Navigator teilt einen Link), nicht über ein Element | Pfeil `auto` vom Element `kopfzeile` der Startseite mit Notiz; ein Auslöser „von außen / System“ fehlt | mittel |
| 6 | WeekView.axaml / woche | Tageszeile mit Zuständen je Zeile (heute, vergangen und gesperrt, markierbar, Schicht frei) – 7 Zeilen mit unterschiedlichem Stand | Eine Zeile `repeat: 7` + Notizen; Zustände gelten nur für die ganze Seite, nicht für eine einzelne Wiederholung | mittel |
| 7 | WeekView, ShiftsView / woche, schichten | Farbe kommt aus den Daten (Schichtfarbe je Schicht, frei wählbar aus sechs) | Rollen `shift-1`…`shift-6` als Zusatzfarben, Beispiel `shift-1`; „Farbe aus Daten“ lässt sich nicht ausdrücken | klein |
| 8 | SettingsView.axaml / einstellungen | Akzentfarbe zur Laufzeit wählbar (ColorPicker, Vorlagen) – alle `accent`-Rollen ändern sich | Notiz am Element `akzent`; Themes nur hell/dunkel, keine wählbare Akzentfarbe | klein |
| 9 | ImportView.axaml / import | Zwei große Wahlkacheln (Schicht/Einzelfahrt) und Optionsknöpfe als Kacheln | `tabs` bzw. `list` mit Notiz; eine Elementart „Optionsgruppe/Kachelwahl“ fehlt | klein |
| 10 | SettingsView.axaml / einstellungen | Mehrfachwahl Vorlaufzeiten (6 Häkchen), Optionsknöpfe „Neue Woche“ | je **ein** `checkbox`-Element, Optionen in Text/Notiz | klein |
| 11 | Templates.axaml (LegTemplate) / fahrt-detail, schicht-editor, import | Teilstrecke mit Schiene und Haltepunkten (gezeichnete Linie, Kreise) | Behälter mit Baustein `teilstrecke` und Notiz; Linien/Formen gibt es nicht | klein |
| 12 | Templates.axaml / fahrt-detail | Große Zeit durchgestrichen bei Ausfall | Zustand `ausfall` färbt `cancel-ink`, Notiz „durchgestrichen“ | klein |
| 13 | AlarmActivity.cs / alarm | Eigene Android-Activity über dem Sperrbildschirm, Block pulsiert, Ton/Vibration bis „Gesehen“ | Seite in Gruppe Android, Notiz; Animation, Ton und „über dem Sperrbildschirm“ nicht abbildbar; kein Foto (nur Gerät) | mittel |
| 14 | AlarmFlow.cs, AlertNotifier.cs / benachrichtigung | Benachrichtigung mit Knöpfen, vier Kanäle | Seite `tray` mit `menu`; Seitenart „Benachrichtigung“ fehlt, `tray` ist die nächste | klein |
| 15 | Hintergrundprüfung (CheckAlarmReceiver, BootReceiver, BackgroundCheck) | Zeitgesteuerte Prüfung ohne Oberfläche | Nur in `server.json` als Dienst; Zeitpläne (Abend, Vorlauf) stehen in Notizen | klein |
| 16 | kackzug.json / datenbank | Eine JSON-Datei mit verschachtelten Listen statt Tabellen | Tabellen-Kästen je Teil mit Notiz „Teil von kackzug.json“; Verschachtelung nur über Feldtypen | klein |
| 17 | Lokalisierung (UiStrings.de/en) | Alle Texte de/en, Sprache in den Einstellungen umschaltbar | Plan zeigt deutsche Texte; Sprachen nur in der Plan-Notiz | klein |

## Nicht übernommen
- Desktop-Fassung (`src/KackZug.Desktop`) – nur zum Entwickeln, zeigt dieselbe Oberfläche in einem Fenster 400×820;
  keine eigene Seite, keine Varianten.
- Startbild (`SplashOverlay.cs`) – kurzes Logo beim Start ohne Bedienung.
- Systemdialoge von Android (Erlaubnisse, „Apps installieren erlauben“ beim Update) – gehören nicht zur App; im
  Zustand `update-laedt` und in der Notiz der Rechte-Gruppe erwähnt.
- Zustände der Kurzanleitung je Schritt (6 Schritte) – als „mittlerer“ und „letzter“ Schritt zusammengefasst.
- Fehlermeldungen in Zahlenfeldern der Einstellungen – nur in Notizen.

## Feste Werte statt Rollen
- `src/KackZug.Android/AlarmActivity.cs:28-30, 175-207` – feste Farben (fast schwarzer Grund, rotes Block, helles
  Grau, Weiß), unabhängig vom Design → als `background`, `cancel`, `muted`, `onaccent`, `surface` eingetragen.
- `src/KackZug.Android/AlertNotifier.cs:22-24` – Farben der Benachrichtigung → `cancel`, `ok`, `muted` (nur Notiz).
- `src/KackZug.App/Services/ThemeService.cs:12-26` – Akzent-Vorlagen als Farbwerte → Element `vorlagen` mit Namen.
- `src/KackZug.App/ViewModels/ColorOption.cs:12` – sechs Schichtfarben als Werte, gleich `Shift1Brush`…`Shift6Brush`
  in `Tokens.axaml` → `shift-1`…`shift-6`.

## Offene Fragen an den Entwickler
- Sollen lange Seiten (Einstellungen, Schicht-Editor, Import) ein langes Foto bekommen? Dafür bräuchte die
  Screenshot-Tour eine Aufnahme des ganzen Scrollinhalts oder der Baukasten ein Foto, das oben anliegt, ohne den
  Rahmen zu kürzen.
