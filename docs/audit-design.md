# Design-Audit (28.11.2026)

**Stand: alle Befunde am selben Tag umgesetzt** (siehe „Umsetzung“ am Ende). Nachmessung: 0 Kanten neben dem Raster bei 1440 und 390 px, kein Text unter 12 px, kein Kontrast unter 4,5:1, keine Konsolenfehler, alle Tests grün.

Geprüft: Startseite und alle acht Module gegen `docs/styleguide.md`, auf Desktop (1440 px) und Telefon (390 px, Touch). Verfahren: ganzseitige Screenshots, dazu ein Playwright-Skript, das je Seite misst: Lage der Oberkanten auf dem 24-px-Raster, Schriftgrößen < 12 px, Textkontrast < 4,5:1, waagerechter Überlauf, Konsolenfehler, Canvas ohne `role`. Kontraste sind nachgerechnet (WCAG-Formel).

**Gesamturteil:** Das System trägt. Tokens, Farbe = Physik, Segment/Schalter/leise Aktion, Urteil → Kennwerte → Details sind in allen Modulen sauber umgesetzt. Keine Konsolenfehler, kein waagerechter Überlauf, keine Fremdfarben in Modulen, keine Radien oder Schatten. Auf dem Desktop liegen alle geprüften Kanten auf dem Raster. Die Schwächen liegen an drei Stellen:
(a) **Telefon-Raster:** Unter der Kopfzeile liegt auf allen Modulseiten alles 12 px neben den Punkten.
(b) **Formulare:** Es gibt kein gemeinsames Muster für Feld, Beschriftung und Einheit. Jedes Modul baut eigene Raster, und auf dem Telefon zerfallen sie.
(c) **Dichte auf dem Telefon:** Werkzeugleisten (Elektronik, Gefäß) schieben den Editor aus dem ersten Bildschirm.

Schweregrade: **A** verletzt eine Kernregel oder WCAG AA, sichtbar auf jeder Seite · **B** spürbare Unordnung oder ein Bruch der Regel in einem Modul · **C** Feinschliff oder Dokumentation.
Zuständig: **S** Style-Chat (`style.css`, Styleguide) · **Z** zentraler Chat (`util.js`, `chart.js`, Startseite) · **M** Modul-Chat.

## Rangfolge der Befunde

| # | Grad | Wer | Befund | Aufwand |
|---|---|---|---|---|
| 1 | A | S | Telefon: Die Kopfzeile ist 132 px hoch, das sind 5,5 Einheiten. Dadurch liegt jede Kante darunter 12 px zwischen zwei Punktreihen, auf allen acht Modulseiten (gemessen: 18–44 Elemente je Seite). Der Styleguide (§ 2) sagt das Gegenteil. Das Canvas-Raster folgt den Seitenpunkten, deshalb sitzen die Editorpunkte und der Editorrahmen sichtbar gegeneinander versetzt. | klein |
| 2 | A | S | Die Marke „⚠ knapp“ hat nur **4,16:1** Kontrast (`--warn` auf `--warn-a`, 14 px fett zählt nicht als großer Text). Sie steht in jedem Modul im Urteil. | klein |
| 3 | A | S | `<sub>`/`<sup>` werden in der Browser-Standardgröße 11,7 px gesetzt, also unter der 12-px-Grenze (§ 5). Betroffen: Statik (M, mod), Ergonomie (links/rechts, n), Gefäß, Material. Ohne `line-height:0` können sie zudem die 24-px-Zeile aufdehnen. | klein |
| 4 | B | S | `--warn` auf `--fill` hat **4,37:1** (Ergonomie, „Alle Werte“, markierte Zeile mit Überschreitung). | klein |
| 5 | B | S | Doppellinie unter der Kopfzeile: Die Kopfzeilenlinie (y 72) und die Panel-Oberlinie (y 96) laufen auf allen Modulseiten 24 px übereinander parallel, auf dem Telefon ebenso. Das wirkt wie ein leerer Streifen. Eine von beiden genügt. | klein |
| 6 | B | S+M | **Kein Formularmuster.** Statik (Querschnitt), Ergonomie (Maße), Fertigung und Elektronik legen Beschriftung, Zahlenfeld und Einheit jeweils anders an. Ergonomie mischt Felder und Häkchen in drei Spalten, und „verstellbar“ steht zweimal ohne erkennbaren Bezug. Auf dem Telefon steht die Beschriftung links und das 48-px-Feld etwa 300 px entfernt am rechten Rand (Statik, Ergonomie). Vorschlag: `.field` in style.css (Beschriftung 12 px über bzw. neben dem Feld, Feldbreite 96 px, Einheit direkt dahinter), dann ziehen die Module nach. | mittel |
| 7 | B | M | Elektronik, Telefon: Die Bauteilpalette (fünf Segmentreihen, umbrochen) ist etwa 430 px hoch. Der Schaltplan beginnt erst unterhalb des ersten Bildschirms. Außerdem sind es Aktionen (Bauteil hinzufügen) im Segment-Stil, der laut § 4 für sich ausschließende Wahl reserviert ist. Vorschlag: „+ Bauteil …“ als ein Knopf, der eine Galerie bzw. ein Menü öffnet (wie `dpGallery`). | mittel |
| 8 | B | S | Kennwert-Raster `.sts` (`auto-fit`, min. 168 px): Bei fünf Werten bleibt eine verwaiste Zelle mit leerer Fläche daneben (Elektronik Desktop 4 + 1, Ergonomie Telefon 2 + 2 + 1). Vorschlag: Die letzte Zelle füllt die Reihe (`:last-child:nth-child(odd)` bzw. eine feste Spaltenzahl je Breite). | klein |
| 9 | B | M | Material, Karte: Werkstoff- und Familiennamen überdecken sich im dichten Bereich (Naturstoff & Papier/Massivholz, Acryl/PA6, Leder/Elastomer). Die Beschriftung braucht eine Kollisionsprüfung, oder Namen erscheinen nur beim Hover bzw. für die Auswahl. | mittel |
| 10 | B | M | Elektronik: Im Panel „Kennwerte“ stehen die Eingaben (Laufzeit soll, Betrieb, im Gehäuse) vor dem Urteil. Das widerspricht „Urteil zuerst“. Die Eingaben gehören zum Editor oder unter die Kennwerte. | klein |
| 11 | B | Z+M | 17 Diagramm-Canvas haben weder `role="img"` noch eine Beschreibung (z. B. Statik c1–c5 und sc, Mechanik c1–c4, Gefäß c1–c3, Licht ech, Ergonomie dist, Fertigung flat). Für Screenreader sind sie unsichtbar. Vorschlag: `chart()` setzt `role="img"` und `aria-label` aus Titel und Achsen. | klein |
| 12 | C | S | Startseite, Desktop 1440 px: Die Karten enden bei x 1344, die Kopfzeilenlinie bei 1416. Rechts bleiben 72 px frei (§ 2 erlaubt bei zwei Spalten < 48 px; für vier Spalten fehlt eine Regel). Vorschlag: Spaltenbreite auf eine halbe Einheit runden oder den Rest dem Abstand zuschlagen. | klein |
| 13 | C | M | Canvas-Beschriftungen liegen auf Linien: Elektronik „LED rot / 21 mA“ auf dem Diodensymbol, Ergonomie „Füße hängen 25 mm“ auf der Bodenlinie und „Unterkante 650“ in der Figur, Mechanik „Strecklage“ auf dem Glied. | klein |
| 14 | C | M | Grad als Einheit uneinheitlich: Fertigung „≈ 1 °“ (° als kleine Einheit mit Abstand), Mechanik „360°“ (angehängt). § 9: ° ohne Leerzeichen und nicht verkleinert. | klein |
| 15 | C | M | Gefäß, Desktop: „Foto …“ steht allein in einer dritten Werkzeugzeile. Die Leiste lässt sich ordnen (Foto zu Vorlage/Stand merken oder ins „⋯“-Menü). | klein |
| 16 | C | S | Licht, Lichtverteilungskurve: Das Polardiagramm hat Kreis- und Strahlenlinien, § 8 sagt „keine Gitterlinien“. Für Polardiagramme sind sie sinnvoll. Die Ausnahme sollte im Styleguide stehen. | klein |
| 17 | C | S/Z | Dokumentation weicht vom Code ab: Styleguide § 6 (Galerie 11/13 px, „▦ Vorlage“ als Unicode, obwohl dort verboten), § 7 (Bemaßung 11 px) und § 8 (Achsen 11 px) widersprechen „nie unter 12 px“. `chart.js` nutzt bereits 12 px. Der letzte „Offene Punkt“ (12-px-Werkzeugzeilen) ist seit 22.11. überholt, ebenso der Kommentar in style.css Z. 43. In `konzept.md`, Roadmap „Jetzt“ 5, beschreibt den Stand vor der minimalen Startseite. | klein |

## Was gut ist (beibehalten)
- Farbe trägt nur Bedeutung. In keinem Modul gibt es eine eigene Farbe, alle Werte stehen in `:root`. Die Modulquadrate sind auf Desktop, Telefon und Startseite gleich.
- Die drei Ergebnisebenen sind überall gleich gebaut (`dpStats`). Die Urteilsstufen sind ohne Farbsehen unterscheidbar (Rahmen, Fläche, Füllung, Wort).
- Desktop-Raster: Alle Panels, Zeilen, Canvas und Kennwerte liegen auf ganzen Einheiten (0 Abweichungen in 8 Modulen).
- Telefon: kein waagerechter Überlauf. Die Urteilsleiste `#dp-bar` funktioniert, die Navigation hat zwei Zeilen mit vier Zellen.
- Tippflächen der Bedienelemente bei Touch 48 px. Die gemessenen kleineren Ziele sind Fließtext-Links (nach WCAG 2.5.8 ausgenommen) und Häkchen in `label.chk` (Tippfläche über das Label).

## Vorschlag zur Umsetzung
1. **Style-Chat, ein PR** (Nr. 1–5, 8, 12, 16, 17 Styleguide): Kopfzeile auf dem Telefon 144 px (Abstand Wortmarke–Navigation 24 statt 12 px) **oder** Seitenraster dort um 12 px senkrecht verschieben (`--gy`, analog `--gx`; dann `dpPhase` im zentralen Chat mitziehen). Empfehlung: 144 px, weil es nur style.css betrifft. „knapp“-Marke mit `--ink` als Schrift auf `--warn-a` und Rahmen sowie ⚠ in `--warn`, oder `--warn` dunkler: `#c62828` ergibt 5,6:1 auf Weiß, 4,64:1 auf `--warn-a` und 4,93:1 auf `--fill` und erledigt damit auch Nr. 4. Den ΔE-Abstand zu Bewegung bei Deutan (bisher 7,6) dann neu messen. `sub,sup{font-size:12px;line-height:0}`. Eine der beiden Linien entfernen. Regel für `.sts`. `.field` definieren (Nr. 6).
2. **Zentraler Chat:** `chart()` mit `role`/`aria-label` (Nr. 11).
3. **Modul-Chats** nach dem Style-PR: Formulare auf `.field` (Statik, Ergonomie, Fertigung, Elektronik), Elektronik-Palette und -Panelreihenfolge, Material-Beschriftung, Kleinkram Nr. 13–15.

Erfolgskriterium für eine Wiederholung: Das Messskript meldet 0 Kanten neben dem Raster auch bei 390 px, keinen Text < 12 px und keinen Kontrast < 4,5:1.

## Umsetzung (28.11.2026)
| # | Lösung |
|---|---|
| 1 | Telefon-Kopfzeile 144 px (Abstand Wortmarke–Navigation 24 px) |
| 2, 4 | `--warn` `#c62828`, `--warn-a` angepasst: 5,6:1 auf Weiß, 4,6:1 auf `--warn-a`, 4,9:1 auf `--fill` |
| 3 | `sub,sup{font-size:12px;line-height:0}`, `small{font-size:12px}` (auch `<small>` in „Alle Werte“ hatte 11,7 px) |
| 5 | `main` ohne Innenabstand oben: Panel-Oberlinie liegt auf der Kopfzeilenlinie |
| 6 | `.fl` in style.css (Beschriftungsspalte + Feld 96 px, `chk`, `chk.sub`, `off`); Statik und Ergonomie umgestellt, ihre lokalen Regeln entfernt. Fertigung und Elektronik behalten `.pair` in Werkzeugzeilen (dort passend) |
| 7 | Korrektur des Befunds: Die Palette ist eine Werkzeugwahl, Segment ist richtig. Gelöst ist die Höhe: auf dem Telefon Auswahlliste „+ Bauteil …“ |
| 8 | Container-Abfragen: Bei mehr Kennwerten als Spalten füllt der letzte die Reihe |
| 9 | `dpText` (Rand in `--bg`) und 4 px Mindestabstand zwischen Namen |
| 10 | Elektronik: Eingaben unter die Kennwerte |
| 11 | `chart()` setzt `role="img"`, `aria-label`, `data-ch`; `dpVerdict` überschreibt nur Zeichenflächen ohne `data-ch`; Statik `sc`, Fertigung `flat` mit festem `aria-label` |
| 12 | Rest der Abrundung geht in die Kartenabstände, soweit ganze Einheiten (1440 px: rechte Kante bündig bei 1416) |
| 13 | `dpText` in Elektronik, Ergonomie, Mechanik; LED-Beschriftung rechts neben den Leuchtpfeilen |
| 14 | `dpStat`: ° bleibt am Wert, nicht verkleinert; Fertigung ohne Leerzeichen |
| 15 | „Foto …“ unter den Editor zu den Fotoreglern (Telefon weiter im „⋯“-Menü) |
| 16, 17 | Styleguide: Polar-Ausnahme, 12 px statt 11 px, Galerie-Größen, kein „▦“, Offene Punkte, neue Regeln; style.css-Kommentar; konzept.md Roadmap 5 und Shared-Globale |
