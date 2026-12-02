# Entscheidungen – Relaunch kita-neufang.de

Protokoll der Abmachungen zum Umstieg von WordPress auf eine statische Website.
Neue Entscheidungen bitte unten ergänzen (mit Datum).

---

## 2026-10-12 – Relaunch als statische One-Page

### Ziel
Die bisherige WordPress-Seite https://kita-neufang.de/ wird durch eine **statische Website** ersetzt, damit alle Inhalte direkt mit KI (Claude Code) im Git-Repository bearbeitet werden können.

### Technik
| Entscheidung | Begründung |
|---|---|
| Reines HTML/CSS/JS, **kein Build-Tool, kein Framework** | Einfachste Bearbeitung durch KI und Menschen, keine Abhängigkeiten, die veralten |
| **One-Page** (`index.html`) mit Sprungmarken | Wunsch nach neuem, intuitivem One-Page-Design |
| Impressum und Datenschutz als **eigene Seiten** | Rechtlich üblich, von jeder Seite aus direkt erreichbar |
| Schriften (Fraunces, Nunito) **lokal gehostet** | Kein Google-Fonts-Abruf → keine Datenübertragung an Dritte (DSGVO) |
| **Keine externen Dienste** (kein Google Maps, kein Facebook, kein Tracking, keine Cookies) | Datenschutz; Karte nur als **Link** zu Google Maps (keine eingebettete Karte → keine Einwilligung nötig) |
| `.htaccess` mit 301-Weiterleitungen der alten WordPress-URLs | Bestehende Links, Lesezeichen und Google-Treffer bleiben gültig |
| Detailtexte der Angebote in nativen `<dialog>`-Fenstern | Seite bleibt kompakt, Details auf Klick |
| Vergangene Schließtage werden per JS automatisch ausgegraut | Weniger Pflegeaufwand |

### Hosting & Veröffentlichung
- Hosting bleibt beim **bisherigen Webhoster**, Upload per **FTP(S)** mit `deploy.ps1`.
- Zugangsdaten stehen in `deploy.env` (lokal, per `.gitignore` ausgeschlossen – **nie committen**).
- Vor dem ersten Upload: WordPress auf dem Server sichern und entfernen.

### Design
- Gestaltung nach dem vorgegebenen Referenz-Screenshot: Salbeigrün, Creme, Pastell-Kreise, Wellen-Übergänge, Serifen-Überschriften.
- **Bisheriges Logo bleibt** (Wiedererkennung); die Seite nutzt das ruhige Grün-Design, Logo-Rot/-Gelb nur als kleine Akzente.
- Die Sektion „Was Eltern sagen“ aus der Vorlage wird **nicht** umgesetzt, da es keine echten Elternstimmen gibt. Stattdessen: grünes Band mit dem Leitspruch **„Man ist nie zu klein, um großartig zu sein“** und den Zahlen 10 Mitarbeiterinnen / 45 Kinder / 3 Gruppen.
- Grundsatz: **keine erfundenen Inhalte** (Zitate, Termine, Angaben) – nur, was die Kita liefert.

### Inhalte & Bilder
- Alle Texte wurden von der alten Seite übernommen (Startseite, „Lernen, entdecken und wachsen“, Elternbeiträge, Voranmeldung, Impressum).
- **Team-Fotos werden weiterhin gezeigt** (übernommen von der alten Seite).
- Voranmeldung bleibt ein PDF zum Ausdrucken (`assets/docs/Voranmeldung.pdf`).
- Illustrationen (Hero, Über uns, Angebote, Gruppen) werden **mit ChatGPT generiert**; Prompts in `BILDER-PROMPTS.md`. Bis sie vorliegen, zeigt die Seite SVG-Ersatzgrafiken.

### Kontaktdaten
- **Telefon: 09260 / 785** ist korrekt. Die abweichende Nummer 786 aus dem alten Impressum/Datenschutz wurde überall ersetzt.

### Rechtstexte
- Impressum: Rechtsgrundlage auf **§ 5 DDG** aktualisiert (TMG ist seit Mai 2024 abgelöst); veralteter Hinweis auf die EU-Streitschlichtungsplattform entfernt.
- Datenschutzerklärung neu und schlank formuliert, passend zur Seite ohne Cookies und Drittdienste.

---

## 2026-10-12 – Bilderzeugung ohne Zusatzkosten

- **Keine OpenAI-API** (kostet pro Bild extra) und **keine Fernsteuerung der ChatGPT-App/-Webseite** (Grauzone laut Nutzungsbedingungen).
- Stattdessen: **Codex CLI** mit ChatGPT-Plus-Login; Bilder laufen über das Plus-Kontingent. Skript `tools/bilder_generieren.py` liest die Prompts aus `BILDER-PROMPTS.md`.
- Das Skript wird **vom Nutzer selbst gestartet**, nicht von Claude Code (Claude darf keinen weiteren autonomen Agenten starten). Danach übernimmt Claude Code Prüfung, Optimierung und Einbau.

- Originale liegen in `bilder-roh/` (nicht in Git), die Website nutzt aufbereitete WebP-Dateien (`tools/bilder_aufbereiten.py` entfernt das von ChatGPT mitgemalte Karomuster).

---

## 2026-10-12 – Träger, Datenschutz, Gruppen

- **Träger:** Katholische Kirchenstiftung St. Laurentius Neufang (im Impressum und in der Datenschutzerklärung).
- **Datenschutzrecht:** Wegen kirchlicher Trägerschaft gilt das **KDG** statt der DSGVO. Aufsicht: Katholisches Datenschutzzentrum Bayern, Nürnberg.
- **Webhoster:** ALL-INKL.COM (Neue Medien Münnich, Friedersdorf).
- **Gruppenbesetzung:** Maßgeblich ist die Team-Zuordnung; die Gruppentexte wurden angepasst (Edelsteine: Kita-Leitung + Erzieherin + 2 päd. Zweitkräfte; Goldtaler: Erzieherin + 2 päd. Zweitkräfte – Stand 2026-10-13; Perlen: Erzieherin/Krippenpädagogin + päd. Zweitkraft/Krippenpädagogin).
- **Mitarbeiterzahl** wird automatisch aus der Anzahl der Personen im Team-Abschnitt berechnet.
- **Reihenfolge der Gruppen** überall: Edelsteine, Goldtaler, Perlen.

---

## 2026-10-12 – Verschlüsselter Upload

- Upload ausschließlich **verschlüsselt**: Standard ist **FTPS** (FTP über TLS, `--ssl-reqd` erzwingt TLS).
- Alternativ **SFTP** über das in Windows enthaltene OpenSSH, mit SSH-Schlüssel statt Passwort (`PROTOKOLL=sftp` in `deploy.env`). Voraussetzung: SSH-Zugang im ALL-INKL-Tarif verfügbar und im KAS aktiviert.

---

## 2026-10-12 – Erster Upload & Umschaltung ohne WordPress-Löschung

- Neue Seite liegt bei ALL-INKL im eigenen Ordner **`/kita-static`** (`FTP_DIR` in `deploy.env`); WordPress bleibt unverändert in `/kita`.
- **Live-Schaltung** erfolgt im KAS, indem das Domain-Ziel von `kita-neufang.de` von `/kita/` auf `/kita-static/` umgestellt wird. **Rückweg:** Pfad zurückstellen.
- FTPS-Upload mit **`--tls-max 1.2`**, da TLS 1.3 zwischen Windows-Schannel und dem ALL-INKL-Server die Datenverbindung abbricht (Fehler 426, 0-Byte-Dateien).
- Erster Upload am 2026-10-12: 34/34 Dateien, Größen geprüft.

---

## 2026-10-12 – Entwurf „Rundgang“

- Wunsch der Kita-Leitung: Bereich „Rundgang“ mit Unterpunkten (Gruppen, Garten, Turnraum …), die man anklicken kann, um Fotos zu sehen.
- Umsetzungsvorschlag: eigener Abschnitt auf der Startseite (zwischen Gruppen und Team, mit Menüpunkt) mit **Kacheln je Bereich**; Klick öffnet eine **Vollbild-Galerie** (Blättern, Pfeiltasten, Wischen, Vorschauleiste, Bildunterschriften).
- Entwurf mit Platzhalter-Fotos unter **https://dev.kita-neufang.de/entwurf-rundgang/** (seit 2026-10-13 nur noch auf der passwortgeschützten Testseite, vorher öffentlich unter kita-neufang.de/entwurf-rundgang/). Dateien: `entwurf-rundgang/`.

---

## 2026-10-12 – Slogan im Hero als „Treppe“

- Der Slogan „Gemeinsam lernen, entdecken und wachsen“ wirkte zu groß und eintönig.
- Umsetzung (Variante C aus drei Entwürfen): „Gemeinsam“ klein als Überzeile, darunter drei Zeilen, die nach unten **größer und weiter eingerückt** werden – die Schrift „wächst“. Klassen `.slogan`, `.z1`–`.z3` in `style.css`.

---

## 2026-10-12 – Kein Fortschrittsbalken

- Der Lesefortschritt-Balken unter dem Header wurde entfernt: Er lenkte ab, und auf einer Seite, in der Eltern gezielt zu Abschnitten springen, sagt er wenig aus. Die Orientierung übernehmen die gleitende Menü-Markierung und der Nach-oben-Knopf.
- Bewusst **keine** seitliche Punkte-Navigation: wiederholt nur das Menü, auf dem Handy kein Platz, kollidiert mit dem Nach-oben-Knopf.

---

## 2026-10-13 – Testseite auf eigener Subdomain

- Vor dem Veröffentlichen gibt es eine Testseite unter **https://dev.kita-neufang.de/** (Server-Ordner `/kita-static-dev`, neben `/kita-static`). Hochladen mit `deploy.ps1 -Dev`.
- Subdomain statt Unterordner `/test/`: Die Live-`.htaccess` (Weiterleitungen, 404-Seite, Caching) wirkt dort nicht hinein, Test und Live bleiben sauber getrennt.
- Die Testseite ist **passwortgeschützt** (nur über HTTPS abgefragt), sendet `noindex` und wird nicht zwischengespeichert. `robots.txt` allein würde nur Suchmaschinen fernhalten, nicht neugierige Besucher.
- **Kein eigenes lokales Dev-Verzeichnis** (zwei Kopien laufen auseinander). Stattdessen sichert `deploy.ps1` den Ablauf über Git ab: Live nur mit committetem Stand, Warnung + Rückfrage, wenn die Seiten-Dateien nicht dem zuletzt auf der Testseite hochgeladenen Stand entsprechen; Tags `dev`/`live` zeigen, was wo liegt.

---

## 2026-10-13 – Änderungswünsche der Kita-Leitung

- **Schwimmkurs:** Hinweis auf den Schwimmgutschein des Staatsministeriums entfernt (gibt es nicht mehr); Text der Kita-Leitung übernommen, inkl. Unterstützung durch einen Bademeister.
- **Feste im Jahreskreis:** Pater Haagen ist nicht mehr tätig → „Begegnungen mit Gemeindereferenten“.
- **Team:** Karin Wiedel ausgeschieden (entfernt); Sybille Fröba nur noch in der Perlengruppe. Mitarbeiterzahl jetzt 9 (automatisch). Gruppentexte entsprechend angepasst: Edelsteine und Goldtaler je **zwei** päd. Zweitkräfte.
- **Kinderzahl** wird nicht mehr angezeigt, da sie sich im Lauf des Jahres ändert. Die Zahlenleiste passt sich der Anzahl der Kacheln an.
- **Öffnungszeit Freitag:** 07:00 – 14:00 Uhr (auch im JSON-LD). Abholung freitags durchgehend 11:45 – 14:00 Uhr.
- Gruppentexte (je zwei Zweitkräfte) und Sommerferien ab Samstag 07.08.2027 von der Kita-Leitung bestätigt.
- **Schließtage 2026/2027** eingetragen, Kindergartenbeginn 01.09.2027.

---

## 2026-10-13 – Rundgang wird zu „Fotos der Gruppenräume“

- Feedback der Kita-Leitung: Die Fotos (kommen per USB-Stick, bereits nach Gruppen sortiert) sollen im Bereich **„Drei Gruppen, ein Haus“** erscheinen – Klick auf eine Gruppe zeigt die Bilder ihrer Gruppenräume.
- Umsetzung im Entwurf: Jede Gruppen-Karte hat unten eine Foto-Vorschau (3 Bilder, Anzahl) mit Knopf „Gruppenräume ansehen“; er öffnet dieselbe Vollbild-Galerie wie vorher. Der eigene Abschnitt „Rundgang“ (mit Eingang, Turnraum, Garten) und sein Menüpunkt entfallen.
- Bis die echten Fotos da sind: Platzhalter in `entwurf-rundgang/bilder/<gruppe>/`.
- Nachtrag (gleicher Tag): Auf dem Stick sind auch Fotos vom Haus von außen, vom Garten, vom Turnraum und weiteren Bereichen; die Kita wünscht sie „an passenden Stellen“. Vorschlag im Entwurf:
  - neuer Abschnitt **„Unser Haus“** (mit Menüpunkt; seit Nachtrag **vor** den Gruppen – Rundgang von außen nach innen, „Drei Gruppen, ein Haus“ knüpft daran an; ohne eigenen Hintergrund, damit er nahtlos an die Leitspruch-Welle anschließt) mit Kacheln *Haus von außen*, *Garten*, *Turnraum*, *Weitere Räume* – Klick öffnet die Galerie;
  - im Angebot **„Draußen spielen“** ein Knopf „Fotos von unserem Garten“ (öffnet dieselbe Garten-Galerie).
  - Kacheln und Bildunterschriften werden angepasst, sobald klar ist, welche Fotos es gibt (Bildunterschriften nur nach Angabe der Kita). Denkbar außerdem: Außenansicht beim Kontakt („So erreichen Sie uns“).

---

## Offene Punkte

- [x] **Schließtage 2026/2027** eingetragen (2026-10-13).
- [x] Träger ergänzt.
- [x] Vertretungsberechtigte Person im Impressum: Jochen Kotschenreuther.
- [ ] Prüfen, ob die Kirchenstiftung eine*n **betriebliche*n Datenschutzbeauftragte*n** benannt hat; ggf. in `datenschutz.html` ergänzen.
- [ ] **Auftragsverarbeitungsvertrag** mit ALL-INKL abschließen/prüfen (KAS → Vertragsdaten).
- [x] Webhoster ergänzt.
- [x] KDG statt DSGVO umgesetzt.
- [x] ChatGPT-Illustrationen erzeugt (händisch), aufbereitet und eingebaut.
- [x] Mitarbeiterzahl aus Team übernommen (automatisch).
- [x] Kinderzahl entfernt (Wunsch der Kita-Leitung, 2026-10-13).
- [x] Gruppenbesetzung an Team-Zuordnung angepasst.
- [ ] **Fotos (Gruppenräume + Unser Haus, ehem. Rundgang):** Fotos vom Stick einbauen; Entwurf mit Kita-Leitung abstimmen; Fotos (Querformat, möglichst **ohne erkennbare Kinder** bzw. nur mit schriftlicher Einwilligung der Eltern); danach in die Startseite übernehmen und Entwurfsordner löschen.
- [ ] Klären, ob der ALL-INKL-Tarif SSH/SFTP enthält (sonst FTPS nutzen).
- [x] Erster Upload nach `/kita-static` (2026-10-12).
- [x] **Live-Schaltung** am 2026-10-12: Domain-Ziel auf `/kita-static/`, Seite und Weiterleitungen getestet (www → ohne www, HTTP → HTTPS, alte WordPress-URLs → neue Abschnitte).
- [ ] **Testseite einrichten:** im KAS Subdomain `dev.kita-neufang.de` mit Ziel `/kita-static-dev/` anlegen, SSL (Let's Encrypt) aktivieren; `DEV_*` in `deploy.env` eintragen; erster `deploy.ps1 -Dev`.
- [ ] Später (nach erfolgreichem Betrieb): WordPress in `/kita` sichern und entfernen.

---

## 2026-10-13 – Fotos auf der Startseite veröffentlicht

- Die echten Fotos vom USB-Stick (bereits nach Bereichen sortiert, je ein Titelbild mit Präfix `1_`) ersetzen die Platzhalter. Aufbereitung mit `tools/galerie_aufbereiten.py` (lange Kante 1600 px).
- Auf dem Foto der **Infowand** sind Gesichter und Namen (Team, Elternbeirat, Kinderfotos) **verwischt** – Kinder und Eltern sollen auf der Website nicht erkennbar sein.
- Bildunterschriften beschreiben, was auf dem Foto zu sehen ist; vom Betreiber so freigegeben.
- Der Entwurf wurde unverändert in die Startseite übernommen (Abschnitt „Unser Haus“ mit Menüpunkt, Foto-Knöpfe in den Gruppen-Karten, Garten-Knopf im Dialog „Draußen spielen“). Ordner `entwurf-rundgang/` gelöscht; CSS/JS stecken jetzt in `style.css` bzw. `main.js`, Fotos in `assets/img/galerie/`.

---

## 2026-10-13 – Teilen-Vorschau, 404-Seite, Jahreszeiten im Hero

- **Vorschaubild beim Teilen** (WhatsApp, Facebook …): eigenes Bild `assets/img/teilen.jpg` (1200×630) mit Logo, Slogan und Hero-Illustration statt nur des Logos; erzeugt mit `tools/teilen_bild.py`. Dazu vollständige `og:`-Angaben und `twitter:card`.
- **Eigene Fehlerseite** `404.html` mit absoluten Pfaden statt `index.html`: Unter Adressen wie `/irgendwas/tiefer` fehlten sonst Design und Bilder (relative Pfade). Sie verlinkt die wichtigsten Abschnitte der Startseite.
- **Jahreszeit im Hero:** Statt eigener Illustrationen je Jahreszeit fällt über dem vorhandenen Bild eine dezente Ebene – Frühling (März–Mai) Blütenblätter, Herbst (Sept.–Nov.) Blätter, Winter (Dez.–Feb.) Schnee, Sommer nichts (die Sonne lacht ja). Kein Pflegeaufwand, keine zusätzlichen Bilder; bei „Bewegung reduzieren“ abgeschaltet, außerhalb des Bildschirms angehalten.
- Anrede vereinheitlicht („Tippen Sie …“ bei den Angeboten), „Unser Haus“ auch im Footer verlinkt.

---

## 2026-10-13 – Leitlinie: Seite nicht überladen

Neue Inhalte sollen die Seite nicht unübersichtlich machen. Deshalb gilt:

1. **Höchstens ein neuer Abschnitt** („Gut zu wissen“). Alles andere kommt in bestehende Abschnitte oder in Dialoge.
2. **Zugeklappt statt ausgeschrieben:** Längere Texte stehen hinter einem Klick (Dialog wie bei den Angeboten, Frage-Antwort-Liste in „Gut zu wissen“).
3. **Das Menü wächst nicht** (8 Punkte + Voranmeldung). Kommt ein Punkt dazu, werden andere zusammengelegt – geplant: „Zeiten“ und „Beiträge“ → „Zeiten & Beiträge“, sobald „Gut zu wissen“ online geht.
4. **Was nur zeitweise gilt, erscheint nur zeitweise** (z. B. Stellenangebote mit Ablaufdatum, wie bei den Schließtagen).
5. **Keine weiteren Effekte:** Sonne, Schmetterling und Jahreszeiten-Ebene reichen.
6. **Auf dem Handy prüfen:** vor und nach jeder Erweiterung Seitenlänge und Übersicht in Handygröße ansehen.
7. **Aufräumen:** veraltete oder nie gebrauchte Inhalte wieder entfernen.

Zuordnung der geplanten Inhalte:

| Inhalt | Ort |
|---|---|
| Eingewöhnung, Tagesablauf, Essen, Mitbringen, Platzvergabe, Krankheit, Elternbeirat/Förderverein | Abschnitt „Gut zu wissen“ (Frage-Antwort-Liste, zugeklappt) |
| Zuschüsse zum Beitrag | ein Satz unter den Beitragstabellen |
| Telefonzeiten | eine Zeile beim Telefon im Kontakt |
| Konzeption (PDF) | Link unter dem Text bei „Über uns“ |
| Stellenangebote | schmales Band über dem Footer, nur solange gesucht wird |
| Alltagsfotos, Team-Gruppenfoto | bestehende Galerien bzw. Team-Abschnitt |

### Vorlage „Gut zu wissen“

- Abschnitt steht in `index.html` zwischen Elternbeiträgen und Voranmeldung, ist aber mit `hidden data-entwurf` **ausgeblendet**. Ansehen mit `?entwurf` an der Adresse (z. B. `https://dev.kita-neufang.de/?entwurf#gut-zu-wissen`).
- Die Fragen sind Vorschläge; Antworten liefert die Kita-Leitung (bis dahin Platzhalter „Antwort folgt“). Fragen ohne Antwort werden gestrichen.
- Online gehen: `hidden data-entwurf` entfernen, Menüpunkt „Gut zu wissen“ ergänzen und „Zeiten“/„Beiträge“ zusammenlegen (siehe oben).

---

## 2026-10-13 – Nur ein Knopf im Titelbild

- Der Knopf im Titelbild heißt **„Lernen Sie uns kennen“** und führt zu „Über uns“ (vorher „Unsere Angebote“ → sprang über „Über uns“ hinweg).
- Der Knopf **„Zur Voranmeldung“ im Titelbild entfällt**: Die Voranmeldung ist über den hervorgehobenen Menüpunkt jederzeit erreichbar; doppelt wirkte sie zu aufdringlich.
- Das **Titelbild ist mindestens bildschirmhoch** (abzüglich Menüleiste), Inhalt senkrecht mittig. Beim Öffnen ist so nur die Startseite zu sehen, auch auf großen Monitoren (vorher schaute dort schon „Über uns“ herein). Auf Handy und Laptop war das Titelbild ohnehin höher als der Bildschirm.
- Der kurze **gelbe Unterstrich unter angesprungenen Überschriften entfällt**: Er verschwand nach gut einer Sekunde wieder und wirkte wie ein Darstellungsfehler. Wo man ist, zeigt die gleitende Menü-Markierung.
- **Text im Titelbild:** mehr Abstand zwischen Slogan und Begrüßungstext, „Herzlich willkommen“ fett hervorgehoben, Zeilenumbruch ohne einzelnes Wort am Ende (`text-wrap: pretty`). „lernen,“ bleibt bewusst grau und am kleinsten – dunkel wirkte es zu dominant.
- **Angebots-Dialoge:** Der farbige Kreis im Kopf zeigt jetzt das Bild der Kachel (war leer). `main.js` übernimmt es beim Öffnen, im HTML muss es nicht doppelt stehen.

---

## 2026-10-14 – Titelbild im Winter

- Fallende **Blätter, Blüten und Schneeflocken bleiben kurz auf der Wiese liegen** (an zufälliger Stelle, etwa 3–5 Sekunden) und verblassen dann.
- **Im Winter zeigt das Titelbild eine verschneite Fassung** (`hero-3-winter`): Schnee passte nicht zu Kindern in Sommerkleidung. Gleicher Bildaufbau, Kinder warm angezogen, Schneemann statt Sandburg, Schneeflocke statt Marienkäfer.
- Der Tausch passiert in einem kleinen Skript direkt hinter dem Bild (nicht erst in `main.js`), damit nicht kurz das Sommerbild aufblitzt. Ganz verhindern lässt sich der Download des Sommerbilds im Winter so nicht; das wird bewusst in Kauf genommen.
- **Im Frühling fliegen drei Schmetterlinge** quer durchs Bild statt fallender Blütenblätter (die wirkten unpassend).
- **Im Sommer schweben Pusteblumen-Samen** von der Wiese schräg nach oben (vorher nur die Sonne). Seifenblasen und Hummeln wurden verworfen.
- **Die Jahreszeit wechselt zum astronomischen Termin** statt am Monatsersten: Frühling ab 20.3., Sommer ab 21.6., Herbst ab 23.9., Winter ab 21.12. (feste Tage, je nach Jahr ±1 Tag). So liegt z. B. Anfang Dezember noch Herbstlaub und erst ab Weihnachten Schnee.
- Nachtrag 2026-12-02: **Der Winter beginnt schon am 1.12.** (Adventszeit) statt am 21.12. und dauert bis 19.3.; der Herbst also nur noch 23.9.–30.11. Die übrigen Wechsel bleiben astronomisch.
- Offen: Das Grundbild zeigt eigentlich Frühling (blühende Kastanie); eine Herbstfassung wäre auf dem gleichen Weg möglich.
