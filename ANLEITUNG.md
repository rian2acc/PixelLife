# PIXEL LIFE — Anleitung

PIXEL LIFE ist eine Offline-Ökosystem-Simulation im Spiel-Look. Du beobachtest, wie viele verschiedene Tierarten auf einer unendlichen, pixeligen Welt leben, fressen, jagen und sich fortpflanzen – von Hasen und Hirschen über Fische, Enten, Frösche und Schildkröten bis zu Bienen, Schmetterlingen, Vögeln, Fledermäusen, Wölfen und Bären. Dazu kommen nachtaktive Monster, die im Morgenlicht verschwinden, und Golems, die Dörfer beschützen. Dörfer, Wüstentempel, Ruinen, Hexenhütten, Iglus, Mineneingänge und Türme entstehen deterministisch aus dem Seed. Gene verändern sich über Generationen, und ein Stammbaum hält Eltern, Kinder und Mutationen fest. Eine Chronik hält Meilensteine und Gen-Trends pro Art fest, dynamische Ereignisse wie Dürre, Waldbrand oder Tierwanderung bringen Krisen ins Ökosystem, und eine Einstiegs-Checkliste mit kurzer Hilfe pro Seitenfach erklärt die Bedienung. Du kannst eingreifen: Futter geben, Tiere aussetzen, Fels, Wasser und Wiese malen, Meteore einschlagen lassen. Spielstände bleiben im Browser erhalten, alte Spielstände laden weiter, und du kannst Seeds oder ganze Welten als Link teilen.

Die ganze Simulation läuft in einer einzigen Datei (`index.html`) im Browser. Kein Internet nötig, keine Bibliotheken, kein Server. Für den Home-Bildschirm auf Handy und Tablet kommen `manifest.webmanifest` und die Icon-Dateien dazu.

---

## 1. Schnellstart

1. Öffne `index.html` im Browser. Halte das Gerät quer (Horizontalansicht).
2. Die Welt startet automatisch mit dem Seed `PIXELLIFE-01`.
3. Die Karte ist die Hauptfläche. Links wählst du Werkzeuge, rechts öffnest du Menüs, oben pausierst du und stellst das Tempo ein. Unten links auf der Karte steht eine freiwillige **Einstiegs-Checkliste** in fünf Schritten; mit **Überspringen** blendest du sie aus, in **Optionen** holst du sie zurück.
4. Klicke oder tippe mit dem Werkzeug **Auswahl** auf eine Kreatur. Der Inspektor öffnet sich als Seitenfach und die Karte verfolgt die Kreatur automatisch.
5. Die Karte zoomst du mit Mausrad, zwei Fingern oder den Buttons **− / + / Einpassen** oben rechts auf der Karte. Mit dem Werkzeug **Auswahl** ziehst du die Karte, um sie zu verschieben.

---

## 2. Querformat-Layout

Die ganze Seite ist ein festes Spiel-Fenster ohne Seitenscrollen. Die Karte füllt den Platz in der Mitte randlos aus und wird automatisch so groß wie möglich eingepasst. Menüs liegen wie bei einem Aufbau-Spiel rundherum.

| Bereich | Inhalt |
|---|---|
| **Obere Leiste** | Logo, vier Zähler (Pflanzenfresser, Raubtiere, Pflanzendecke, Generation), **Pause**, Tempo **1× / 5× / 20×**. |
| **Linke Leiste** | Die sieben Werkzeuge: **Auswahl**, **Futter**, **Tier**, **Fels**, **Wasser**, **Wiese**, **Meteor**. Das aktive Werkzeug ist farbig hervorgehoben. |
| **Rechte Leiste** | Die sieben Menüs: **Kreatur**, **Statistik**, **Ereignisse**, **Orte**, **Arten**, **Chronik**, **Optionen**. Ein Klick öffnet das passende Seitenfach, ein zweiter Klick schließt es. |
| **Karte** | Zeigt die Welt und wird direkt gezoomt und verschoben. Oben links stehen Zeit, Lauf-Status, Biom, Wetter, bei aktiver Krise ein Krisen-Chip, bei aktivem Werkzeug **Tier** die Artenauswahl und ein eventuelles Karten-Overlay, oben rechts die Zoom-Leiste, unten links der Hinweis zum aktiven Werkzeug (und die Einstiegs-Checkliste, solange sie sichtbar ist), unten rechts die Legende. |
| **Seitenfach** | Öffnet sich über der rechten Kartenseite. Schließen mit **✕**, erneutem Klick auf das Menü oder **Esc**. Oben im Fach sitzt ein **?**-Button mit kurzer Hilfe zum Fach. Eine verfolgte Kreatur rückt in den sichtbaren Kartenbereich links neben dem Fach. |

- **Zähler**: Auf schmalen Bildschirmen zeigen die vier Zähler nur Symbol und Zahl. Die Namen stehen als Tooltip und in der **Statistik**.
- **Hochformat (Handy)**: Drehst du das Gerät hochkant, erscheint der Hinweis **Bitte quer halten**. Mit **Trotzdem so spielen** nutzt du ein Ersatz-Layout: Karte oben, Werkzeuge und Menüs als Leisten unten, Seitenfächer als Schubladen von unten.
- **Sicherer Bereich**: Notch und Home-Leiste (iPhone) werden ausgespart.

---

## 3. Die Welt

- **Unendlich**: Die Welt besteht aus Chunks mit je **16 × 16 Feldern** (4 × 4 Pixel pro Feld). Neue Chunks entstehen deterministisch aus dem Seed, sobald du sie erkundest.
- **Chunk-Streaming**: Ein festes Simulationsfenster von 117 Chunks (13 × 9) ist gleichzeitig geladen; Kamera und Zoom haben keinen Einfluss auf die Simulation. Entladene Chunks werden als kompakter Snapshot inklusive pausierter Kreaturen zwischengespeichert (höchstens 512) und beim Zurückkehren wiederhergestellt; ältere Snapshots werden vergessen und bei Bedarf deterministisch neu erzeugt. Spieler-Edits bleiben erhalten.
- Geländearten: **Wiese** (grün), **Wasser** (blau), **Fels** (grau).
- **5 Biome** aus Temperatur- und Feuchtigkeitsrauschen: **Wiese**, **Wald**, **Wüste**, **Sumpf**, **Tundra**. Jedes Biom hat eigene Farbpaletten, Pflanzenwachstum und Tragfähigkeit.
- **Wetter**: Klar, Regen, Sturm (mit Blitz), Dürre und Schnee wechseln deterministisch. Wetter beeinflusst Pflanzenwachstum und Sichtweite und wird auf der Karte und als Chip angezeigt.
- **Dynamische Ereignisse**: Zusätzlich zum Wetter können Krisen ausbrechen (Tierwanderung, Krankheitswelle, Dürrekatastrophe, Waldbrand, Kälteeinbruch, Algenblüte, Invasionsart). Sie laufen deterministisch aus dem Seed, werden im Ereignisprotokoll und in der Chronik festgehalten und lassen sich in **Optionen** mit einem Schalter komplett abschalten. Details in Abschnitt 12.
- **Tragfähigkeit pro Chunk**: Jeder Chunk begrenzt die Zahl der Pflanzenfresser und Raubtiere. Volle Chunks blockieren Geburten und neu ausgesetzte Tiere.
- **Strukturen (Minecraft-artig)**: Deterministisch aus dem Seed und passend zum Biom entstehen Dörfer (4–5 Häuser, Felder, Kreuzwege, Brunnen, Bewohner und ein Golem), Wüstentempel, Ruinen, Hexenhütten, Iglus, Mineneingänge und Türme. Sie liegen überlappungsfrei auf einem 48er-Raster und werden auch über Chunk-Grenzen korrekt gestempelt; Spieler-Edits haben Vorrang. Entdeckte Orte erscheinen im Menü **Orte** und lassen sich per Klick anspringen. Dorfbewohner arbeiten tagsüber auf Feldern und am Brunnen und gehen nachts nach Hause.
- **Ortsfunktionen**: Jeder entdeckte Ort wirkt automatisch in seiner Umgebung; die Wirkung steht im Menü **Orte** unter dem Eintrag. **Dorf**: Bewohner, Golem und Nachtwache. **Turm**: deckt beim Entdecken alle Orte im Umkreis von 144 Feldern (3 Rasterzellen) auf; ein so aufgedeckter Turm wirkt ebenfalls. **Ruine**: Pflanzen wachsen im Umkreis von 24 Feldern 35 % schneller. **Hexenhütte**: Geburten im Umkreis von 16 Feldern mutieren um 18 Prozentpunkte häufiger (maximal 100 %). **Iglu**: Landtiere im Umkreis von 18 Feldern verbrauchen im Winter und bei Schnee 45 % weniger Energie. **Wüstentempel**: Tiere im Umkreis von 18 Feldern pausieren nach der Brut 25 % kürzer; Jungtiere starten mit 46 % statt 36 % Energie. **Mine**: In der Nacht fliegen bis zu 2 Fledermäuse pro Mine im Umkreis von 20 Feldern (Prüfung alle 300 Ticks).
- **Wildtiere überall (Minecraft-artig)**: Jeder neu betretene Chunk erhält einmalig einen deterministischen Artenplan aus Seed, Biom und Wasserfläche. Landbewohner, Fische/Wassertiere, Uferarten und Flugtiere werden passend zu ihrem Lebensraum ausgesetzt; Raubtiere nur bei genug Beute. Alle 45 Schritte (0,75 s bei 1×) füllt die Natur fehlende Arten langsam nach. Arten, die einen Chunk verlassen, werden pausiert und beim Zurückkehren wiederhergestellt. So bleibt die Tierwelt über die ganze unendliche Karte verteilt und die Zahl der Tiere trotzdem begrenzt.
- **Nachtmonster und Golems**: Nachts erwachen Nachtkriecher, Knochenläufer und Schattenflatterer in der Nähe geladener Dörfer (höchstens 7) und belagern Dorf oder Golem. Jedes entdeckte Dorf erhält einen Golem, der rund um den Brunnen patrouilliert, Monster im Dorfradius jagt und sich nach einer Zerstörung regeneriert. Im Morgenlicht lösen sich alle Nachtmonster auf.
- Pflanzen wachsen auf Wiese. Landtiere bewegen sich auf Wiese, Wassertiere im Wasser, Amphibien in Wiese und Wasser, Flugtiere überall.
- **Tag/Nacht**: Ein Tag dauert 90 Sekunden bei 1×. Nacht senkt das Pflanzenwachstum und die Sichtweite.
- **Jahreszeiten**: 4 Jahreszeiten (Frühling, Sommer, Herbst, Winter), je 2 Tage. Wachstumsfaktoren: Frühling 1.25, Sommer 1.08, Herbst 0.85, Winter 0.55.
- Startzeit: Tag 1, 07:12.
- **Spielstand**: Auto-Save alle 6 Sekunden und beim Schließen/Wechseln des Tabs. Gespeichert werden Chunks, Kreaturen, Gene, Abstammung, Wetter, Spieleränderungen und RNG-Zustand pro Seed (`pixellife.world.v1:<seed>`).

---

## 4. Karte zoomen und verschieben

Die Karte ist immer bedienbar. Einen eigenen Vollbild-Modus gibt es nicht mehr.

- **Zoomen**: Drehe das Mausrad (zoomt um den Mauszeiger). Auf Touch-Geräten ziehe zwei Finger auseinander oder zusammen (Pinch). Alternativ nutzt du die Zoom-Leiste oben rechts auf der Karte: **−**, **+** und **Einpassen**. Die Anzeige zeigt den Zoom in Prozent (100 % = ganze Karte eingepasst, von **10 %** bis **1400 %**).
- **Verschieben**: Mit dem Werkzeug **Auswahl** ziehst du die Karte mit der Maus oder mit einem Finger (Greif-Cursor). Die Pfeiltasten verschieben ebenfalls. Mit jedem anderen Werkzeug verschieben und zoomen zwei Finger gleichzeitig.
- **Doppelklick / Doppeltipp**: Wechselt im Werkzeug **Auswahl** zwischen ganzer Karte (Einpassen) und 3-facher Vergrößerung an der geklickten Stelle.
- **Grenzen**: Die Welt ist unendlich; die Karte lässt sich frei in alle Richtungen verschieben. Beim Verfolgen darf sie überstehen, damit die Kreatur nicht hinter Fach oder HUD verschwindet.
- **Werkzeuge**: Alle sieben Werkzeuge wirken direkt auf der gezoomten Karte – überall in der unendlichen Welt, auch weit außerhalb der Startfläche. Klicks treffen die Felder unter dem Zeiger, auch bei 300 % oder mehr.
- **Verfolgen**: Wählst du mit **Auswahl** eine Kreatur aus, zoomt die Karte weich auf 3-fache Größe und folgt ihr automatisch. Die Kreatur bleibt mittig im sichtbaren Bereich links neben einem offenen Seitenfach. Oben auf der Karte erscheint der Chip **VERFOLGT Art #ID** mit **✕**; damit, mit **Esc**, durch Ziehen der Karte, die Pfeiltasten, **Einpassen** oder den Tod der Kreatur endet das Verfolgen. Mausrad und **+ / −** behalten das Verfolgen bei. Der Button **Verfolgen** (Kreuz-Symbol) im Kopf des Kreatur-Fachs startet es erneut.
- **Weiche Übergänge**: **+ / −**, **Einpassen** und der Wechsel ins Verfolgen sind kurze weiche Übergänge; Mausrad und Pinch zoomen sofort.
- **Tasten**: `+` zoomt hinein, `-` zoomt heraus, `0` passt die ganze Karte ein, die Pfeiltasten verschieben (mit Umschalttaste schneller), `Esc` beendet das Verfolgen bzw. schließt ein Seitenfach, die Leertaste pausiert.
- Die Simulation läuft beim Zoomen und Verschieben weiter. Pause und Tempo bleiben erhalten.
- Der Zoom reicht von **10 % bis 1400 %**. Ab etwa 70 % Zoom (oder sobald der Ausschnitt größer als das Simulationsfenster ist) schaltet die Karte auf die vereinfachte Darstellung um: Chunk-Bilder als Makro-Kacheln, Dörfer und Strukturen als Symbole, Kreaturen als farbige Punkte, Golems als goldene Punkte. So bleiben auch bei 10 % 60 FPS am PC möglich.

---

## 5. Kreaturen

### Arten-Registry

Alle Tiere laufen über eine feste Arten-Registry. Jede Art hat eigenes Pixel-Sprite, Habitat, Nahrung, Verhalten und Rolle in der Nahrungskette. Es gibt 28 Einträge: 24 wilde, platzierbare Arten, 3 Nachtmonster und den Golem. Alte Spielstände mit „Pflanzenfresser“/„Raubtier“ werden automatisch als Feldhase/Rotfuchs geladen.

| Gruppe | Arten |
|---|---|
| **Landtiere (12)** | Feldhase, Feldmaus, Waldhirsch, Wildschwein, Felsenziege, Wüstenkamel, Fellmammut, Waldkäfer (Pflanzenfresser); Rotfuchs, Grauwolf, Braunbär, Ringelnatter (Raubtiere). |
| **Wassertiere (4)** | Karpfen, Rotfeder, Stockente (Pflanzenfresser); Hecht (Raubtier). |
| **Amphibien (2)** | Sumpfschildkröte (Pflanzenfresser); Teichfrosch (Raubtier). |
| **Flugtiere (6)** | Wildbiene, Distelfalter, Feldsperling (Pflanzenfresser); Schwalbe, Mäusebussard, Abendsegler (Raubtiere). |
| **Nachtmonster (3)** | Nachtkriecher, Knochenläufer, Schattenflatterer – erscheinen nur nachts, jagen alle Arten und verschwinden im Morgenlicht. |
| **Golem (1)** | Steingolem – beschützt jedes entdeckte Dorf, nicht platzierbar. |

### Verhalten

- **Pflanzenfresser**: fliehen vor Raubtieren und Monstern, fressen Pflanzen (Wassertiere und Amphibien weiden im Wasser, Flugtiere überall) und suchen dann einen Partner.
- **Raubtiere**: jagen ihre Beute laut Registry (z. B. Fuchs Hasen und Mäuse, Hecht Karpfen und Rotfedern, Bussard Mäuse und Hasen), sobald sie hungrig sind; sonst Partner suchen oder Umherstreifen.
- **Nachtmonster**: erscheinen nachts in der Nähe geladener Dörfer (höchstens 7), jagen Beute im Umkreis oder belagern Dorf und Golem. Bei Sonnenaufgang lösen sie sich auf.
- **Steingolem**: patrouilliert um den Brunnen seines Dorfes, greift Monster im Umkreis an und regeneriert sich langsam; stirbt er, kehrt er nach einer Weile zurück.
- **Wege und Gruppe**: Um Fels oder Wasser herum suchen Kreaturen lokal einen Weg (A*-Pfadsuche auf den geladenen Chunks). Tiere derselben Art streifen in lockeren Gruppen mit gemeinsamer Laufrichtung.

### Energie, Kampf und Gesundheit

- Jede Kreatur hat Maximalenergie und Lebenspunkte (`hp`) gemäß ihren Artwerten und Genen. Pflanzenfresser fressen Pflanzen, Raubtiere, Monster und Amphibien-Räuber erbeuten andere Tiere (Energiegewinn abhängig von Größe und Energie der Beute).
- Pro Schritt wird der Grundverbrauch (`upkeep`) abgezogen. Größere, schnellere und stoffwechselintensivere Tiere verbrauchen mehr.
- Kampf: Raubtiere und Monster verursachen Schaden abhängig von Größe und Angriffswert; Beute kann zurückschlagen. Ein Treffer tötet nicht sofort – Tiere haben Lebenspunkte, die im Inspektor und als Balken sichtbar sind. Golems teilen 4–6 Schaden aus, Monster teilen 2 aus.
- Bei Energie ≤ 0 verhungert eine Kreatur.

### Alter, Fortpflanzung und Tod

- Lebensdauer, Reife und Zuchtwerte kommen aus der Arten-Registry (kleine Arten leben kürzer und pflanzen sich schneller fort, große länger und langsamer).
- Fortpflanzung nur mit Partner derselben Art; Kosten und Cooldown hängen von Art, Fruchtbarkeit und Bestandsdichte ab. Bei dichtem Bestand pausieren Geburten länger (Dichtebremse je Art und Chunk).
- Tod durch Verhungern, Altersschwäche, Kampf (Beute, Monster, Golem), Sonnenaufgang (nur Nachtmonster), Meteoritentreffer oder Krisen (Krankheit, Algenblüte, Waldbrand).
- Beim Tod wächst auf dem Feld, auf dem die Kreatur starb, eine Pflanze nach (mehr bei Alters- und Verhungertod, weniger bei Beutetod). Nach einem Waldbrand wächst dort nichts nach.

---

## 6. Gene und Abstammung

Jede Kreatur hat 6 Gene. Sie werden bei der Fortpflanzung gemittelt und können mutieren.

| Gen | Bedeutung | Bereich |
|---|---|---|
| **Tempo** | Bewegungsgeschwindigkeit | 0.45 – 1.65 |
| **Sichtweite** | Radius für Nahrung, Partner, Raubtiere | 3 – 24 |
| **Größe** | Körpergröße, beeinflusst Maximalenergie, Angriff und Verbrauch | 0.55 – 1.75 |
| **Stoffwechsel** | Verbrauch und Bewegungseffizienz | 0.5 – 1.6 |
| **Fruchtbarkeit** | Zuchtbereitschaft und Zwillingschance | 0.15 – 1.0 |
| **Farbe** | Farbton in Grad (Hue), nur Optik | 0 – 360° |

- Standardwerte (Tempo, Sichtweite, Größe, Stoffwechsel, Fruchtbarkeit, Farbe) sind je Art in der Arten-Registry hinterlegt; die Farbe bleibt rein optisch.
- Jeder Vorteil kostet laufend Energie (Upkeep steigt mit Tempo, Sichtweite, Größe, Stoffwechsel, Fruchtbarkeit).
- Mutationen verändern Werte bei der Weitergabe leicht (Mutationsrate einstellbar).
- **Stammbaum**: Für jede Kreatur werden Geburt, Eltern, Kinder, Lebenszeit und Mutationen protokolliert. Im Inspektor siehst du die Linie (z. B. „Gen 1 · Eltern #51 × #31“), klickbare Eltern- und Kinder-Chips sowie die Mutationen des Tieres. Klickst du einen Chip an, springt die Auswahl zu diesem Vorfahren oder Nachkommen.
- Die Abstammung wird mitgespeichert und beim Laden wiederhergestellt. Alte Spielstände ohne Stammbaum starten mit den lebenden Tieren als Gründern.
- **Merkmale am Tier**: In der **Chronik** lässt sich die Hervorhebung einschalten. Tiere, die deutlich über dem Art-Standard liegen (mehr als 12 %), tragen dann sichtbare Marker auf der Karte: **Tempo** eine goldene Schweifspur, **Größe** eine kräftige Silhouette mit breiterem Schatten, **Sichtweite** einen hellen Leuchtpunkt nach vorn. Der Farbton kommt ohnehin aus dem Farb-Gen. Der Schalter ändert nur die Anzeige und wird im Browser gespeichert.

---

## 7. Werkzeuge

Wähle ein Werkzeug in der linken Leiste. Das aktive Werkzeug ist farbig hervorgehoben. Den Hinweis dazu liest du unten links auf der Karte. Alle Werkzeuge wirken direkt auf der Karte, auch wenn sie gezoomt oder verschoben ist. Die **Pinselgröße** (1–5) stellst du im Menü **Optionen** ein; sie gilt für Futter, Fels, Wasser und Wiese.

| Werkzeug | Wirkung |
|---|---|
| **Auswahl** | Klicke auf eine Kreatur, um Gene, Energie, Generation und Abstammung zu sehen. |
| **Futter** | Klicken oder Ziehen düngt Pflanzen im Pinselradius (+1.3 pro Feld, max. 4.0). Radius = 1.6 + 0.7 × Pinselgröße. Nur auf Wiese. |
| **Tier** | Wähle oben links in der Artenauswahl eine Art (Landtiere, Wassertiere, Amphibien, Flugtiere oder Nachtmonster) und klicke auf passendes Gelände: Wiese, Wasser, Ufer oder Luft. Das Tier kommt mit zufälligen Genen, reif und mit 86 % Energie. Volle Chunks oder falsches Gelände blockieren das Aussetzen; ein Umriss zeigt das Ziel. Der Steingolem ist nicht platzierbar. |
| **Fels** | Klicken oder Ziehen setzt Fels in einem Quadrat von (2 × Pinselgröße − 1) Feldern. Kreaturen werden nicht begraben, Pflanzen verschwinden. |
| **Wasser** | Klicken oder Ziehen setzt Wasser in Pinselgröße. Kreaturen auf den Feldern werden nicht überschrieben; Pflanzen verschwinden. |
| **Wiese** | Klicken oder Ziehen setzt Wiese in Pinselgröße mit Startpflanzen. Entfernt Wasser und Fels. |
| **Meteor** | Klicke auf die Welt. Ein Meteorit schlägt ein (Radius 10): zerstört Pflanzen, tötet Kreaturen, setzt in der Mitte und zufällig Fels. Ereignis wird protokolliert. |

Alle Geländeänderungen werden als Spieler-Edits erfasst, gespeichert und in Welt-Links mitgeteilt.

---

## 8. Optionen: Seed und Regler

Öffne das Menü **Optionen** in der rechten Leiste.

| Element | Funktion |
|---|---|
| **Seed** (Textfeld) | Name des Zufalls-Startwerts. Gleicher Seed = gleicher Lauf. |
| **Zufall** | Erzeugt einen zufälligen Seed und startet neu. |
| **Neustart** | Startet die Welt mit dem eingegebenen Seed neu. |
| **Pinselgröße** | 1–5 Felder, Standard 2. Gilt für Futter, Fels, Wasser und Wiese. |
| **Mutationsrate** | 0 % – 50 %, Schritt 1 %, Standard 12 %. Wahrscheinlichkeit, dass ein Gen bei der Weitergabe mutiert. |
| **Pflanzenwachstum** | 25 % – 250 % (Faktor 0.25 – 2.50), Schritt 5 %, Standard 100 %. Multipliziert das Grundwachstum der Pflanzen. |
| **Speichern** | Schreibt den kompletten Spielstand sofort in den Browser. |
| **Laden** | Lädt den gespeicherten Spielstand des Seeds aus dem Browser. |
| **Seed-Link kopieren** | Kopiert einen Link mit `?seed=<seed>`, der eine frische Welt mit diesem Seed startet. |
| **Welt-Link kopieren** | Kopiert einen kompakten Link mit `#w=…`, der Seed, Regler, Tick, Wetter, Kamera, Spieler-Edits, Kreaturen, Kodex, aktive Krise sowie Chronik und Gen-Trends enthält und die Welt beim Öffnen fortsetzt. |
| **Dynamische Ereignisse** | Schalter für Krisen (Standard: an). Ausgeschaltet bleibt die Welt ruhig; eine laufende Krise endet sofort. |
| **Einstieg erneut zeigen** | Blendet die Einstiegs-Checkliste wieder ein und setzt ihre fünf Schritte zurück. |

- Regler und Pinselgröße wirken sofort auf die laufende Simulation.
- Der Spielstand wird automatisch alle 6 Sekunden und beim Verlassen/Wechsel des Tabs gespeichert; die letzte Speicherung beim Schließen wird auch im Worker-Modus zugestellt. Ein Statusfeld zeigt Speichern, Laden und Share-Ergebnisse an.
- **Seed- und Welt-Links überschreiben keinen vorhandenen Spielstand**: Ist für den Seed bereits ein Spielstand gespeichert, bleibt er beim Öffnen eines Links erhalten und wird nicht automatisch überschrieben. Erst manuelles Speichern oder ein Neustart ersetzt ihn. Gibt es noch keinen Spielstand, speichert der Autosave die geöffnete Link-Welt nach 6 Sekunden. So bleiben bestehende Spielstände sicher, und alte Spielstände laden weiter.
- **Enter** im Seed-Feld startet neu. Nach **Neustart** oder **Zufall** schließt sich das Seitenfach und die Karte ist wieder frei.
- Tempo und Pause werden bei einem Neustart zurückgesetzt (1×, läuft).
- Pause und Tempo liegen immer oben rechts: **Pause/Weiter** und **1× / 5× / 20×**. Die Schrittweite bleibt fest (60 Schritte/Sekunde), nur die Darstellung beschleunigt sich.

---

## 9. Kreatur-Inspektor

Wähle eine Kreatur mit dem Werkzeug **Auswahl** auf der Karte (oder tippe sie auf Touch-Geräten an). Der Inspektor öffnet sich automatisch als Seitenfach **Kreatur**, und die Karte verfolgt die Kreatur. Ein Klick auf freie Fläche oder **×** hebt die Auswahl auf und schließt das Fach. Im Kopf des Fachs sitzt neben dem Art-Badge der Button **Verfolgen** (Kreuz-Symbol): Er startet das Verfolgen erneut, auch wenn du es vorher mit **✕** am Chip beendet hast.

Er zeigt:

- **Name** und **ID** (#Nummer).
- **Farbfeld** (entspricht dem Farb-Gen).
- **Status-Badge**: Artname (z. B. „Feldhase“) oder „Pausiert“ / „Verstorben“.
- **Zustand**: Flieht, Frisst, Jagt Beute, Sucht Partner, Ruht, Belagert Dorf (Nachtmonster), Streift umher (bzw. Pausiert (Chunk entladen) / Verstorben).
- **Energie**: aktuell / Maximum und Balken (rot < 25 %, gelb 25–55 %, grün ≥ 55 %).
- **Generation**, **Alter** (mm:ss), **Nachkommen**.
- **Beute** (Raubtiere und Nachtmonster): Anzahl getöteter Tiere.
- **Merkmale**: Zeigt erkannte Marker (z. B. „Schnell“, „Groß“, „Scharfäugig“), sobald ein Gen deutlich über dem Art-Standard liegt.
- **Abstammung**: Linie (Gründer oder Gen mit Eltern-IDs und Todestag), klickbare **Eltern**- und **Kinder**-Chips sowie die **Mutationen** dieses Tieres (Merkmal und Änderung, z. B. „Tempo +0.08“ oder „Farbe 94° → 102°“).
- **6 Gene** mit Balken (normiert auf ihren Wertebereich) und Zahlenwert.
- Hinweis: Jeder Vorteil kostet laufend Energie; Mutationen verändern Werte bei der Weitergabe.

Über das Menü **Kreatur** in der rechten Leiste öffnest du das Fach auch ohne Auswahl. Dort steht dann ein kurzer Hinweis.

---

## 10. Arten-Kodex

Das Menü **Arten** in der rechten Leiste öffnet den Kodex mit allen **28 Arten** der Registry, gruppiert in Landtiere, Wassertiere, Amphibien, Flugtiere, Nachtmonster und Golem.

- **Entdecken**: Wähle eine Kreatur mit **Auswahl** aus, setze eine Art mit dem Werkzeug **Tier** aus oder beobachte sie bei mindestens **150 % Zoom** im sichtbaren Kartenbereich. Golems werden per Auswahl oder Beobachtung entdeckt. Jede Art zählt einmal.
- **Karten**: Unentdeckte Arten zeigen eine Silhouette, ihre Rolle und eine Lebensraum-Spur. Entdeckte Arten zeigen Pixel-Sprite, Name, aktive Anzahl in der geladenen Welt, Tag der ersten Sichtung, Lebensraum und Nahrung.
- **Ziele (8)**: Erste Sichtung (1 Art), Forscherblick (5), Zehn Arten (10), Halbe Wildnis (15), Fast vollständig (20), Alle Arten (28), Generation 5 und Generation 10. Erreichte Ziele werden einmal im Ereignisprotokoll gemeldet.
- **Rückwärtskompatibel**: Der Kodex ist nur Metadatum und beeinflusst weder Simulation noch Zufall. Alte Spielstände und alte Welt-Links starten mit leerem Kodex; erreichte Generationsziele werden beim nächsten Prüfen nachgetragen. Spielstand und Welt-Link speichern den Kodex optional mit.

---

## 11. Chronik, Gen-Trends und Merkmale

Das Menü **Chronik** in der rechten Leiste öffnet das siebte Seitenfach. Es hat drei Bereiche:

- **Meilensteine**: Bis zu 60 Einträge, neueste oben. Festgehalten werden der Chronik-Start, die erste Mutation (mit Merkmal und Änderung), neue Gen-Rekorde, die schnellste Läuferin bzw. der schnellste Läufer (sobald ein Tick-Ziel überschritten ist) sowie die Generationen 5, 10, 15 und 20. Wichtige Meilensteine erscheinen zusätzlich im Ereignisprotokoll unter **Leben**.
- **Gen-Trends pro Art**: Alle 15 Sekunden (900 Ticks) wird für jede gesichtete wilde Art der Durchschnitt von Tempo, Sichtweite, Größe, Stoffwechsel und Fruchtbarkeit als normierter Wert (0–1000) gespeichert; aufbewahrt werden die letzten 40 Samples (10 Minuten). Wähle oben eine Art. Jede Zeile zeigt den aktuellen Durchschnitt, einen Balken im Wertebereich des Gens und die Veränderung seit dem ältesten Sample (▲/▼). Die Zusammenfassung nennt die stärkste Verschiebung. Ist eine Art gerade nicht gesichtet, zeigt die Zeile den letzten Messwert.
- **Merkmale am Tier**: Schalter **Hervorheben** für die Marker auf der Karte (Tempo: goldene Schweifspur, Größe: kräftige Silhouette und breiterer Schatten, Sichtweite: heller Leuchtpunkt nach vorn; Farbe kommt aus dem Farb-Gen). Die Einstellung wird im Browser gespeichert.

Chronik und Trends sind reines Metadatum und verbrauchen keine Zufallszahlen. Sie werden im Spielstand und im Welt-Link optional mitgespeichert; alte Spielstände und alte Links starten mit einer backgefüllten Chronik und einem ersten Trend-Sample.

---

## 12. Dynamische Ereignisse

Bei eingeschaltetem Schalter prüft die Simulation alle 60 Ticks, ob eine Krise beginnt. Welche Krise kommt, entscheidet `sim.rng` aus den aktuell geladenen Chunks und Beständen. Die erste Krise kommt nach 30–70 Sekunden (bei 1×), danach folgt die nächste einige Sekunden nach dem Ende der vorherigen. Der Krisen-Chip oben links auf der Karte zeigt Name und Restzeit; die Hilfe steht als Tooltip und im Ereignisprotokoll unter **Krise** (bernstein).

| Krise | Wirkung | Dauer |
|---|---|---|
| **Tierwanderung** | Eine Herde einer vorhandenen Pflanzenfresser-Art zieht ins Gebiet (6–10 Tiere). | 15 s |
| **Krankheitswelle** | Eine häufige Art wird krank: Tiere verlieren Energie und können sterben (höchstens 35 % des Bestands). Futter hält die Energie hoch. | 25–35 s |
| **Dürrekatastrophe** | Pflanzen wachsen nur 45 % so schnell und trocknen alle 10 Ticks leicht aus. Regen, Wasser und Wiese helfen. | 35 s |
| **Waldbrand** | Flammen fressen Pflanzen im Radius 3–8 Felder und töten Tiere in der Nähe (höchstens 10). Regen schwächt die Flammen, Wasser im Gebiet löscht sie. | 14 s |
| **Kälteeinbruch** | Landtiere und Amphibien verbrauchen 55 % mehr Energie; Iglus schützen auch bei Kälteeinbruch. | 30–35 s |
| **Algenblüte** | Wassertiere verbrauchen 35 % mehr Energie und können sterben (höchstens 30 % der Wassertiere). Mehr Wasser verdünnt die Blüte. | 30 s |
| **Invasionsart** | Eine gebietsfremde Pflanzenfresser-Art breitet sich aus (7–10 Tiere). Räuber, Fels oder Meteorite begrenzen sie. | 25 s |

- **Schalter**: In **Optionen** unter **Ereignisse** schaltest du **Dynamische Ereignisse** ein oder aus (Standard: an). Ausschalten beendet eine laufende Krise sofort und verhindert neue Krisen; der normale Simulationszufall läuft weiter. Einschalten plant die nächste Krise nach 20–40 Sekunden.
- **Deterministisch**: Start, Typ, Ziel und Verlauf hängen nur von Seed, Tick und Bestand ab und nutzen ausschließlich `sim.rng`. Bei ausgeschaltetem Schalter verbrauchen Krisen keine Zufallszahlen.
- **Rückwärtskompatibel**: Alte Spielstände und alte Welt-Links starten mit **Dynamische Ereignisse: an**, ohne laufende Krise und mit geplanter nächster Krise. Spielstand und Welt-Link speichern den Schalter, die laufende Krise und den nächsten Krisenzeitpunkt optional mit.

---

## 13. Zähler und Statistik

In der oberen Leiste stehen vier Zähler mit Symbol und Farbe:

- **Pflanzenfresser** (grün): Anzahl.
- **Raubtiere** (rot): Anzahl.
- **Pflanzendecke** (grün, Pflanze): Prozent der maximalen Pflanzenmasse auf Wiesen.
- **Generation** (violett): höchste erreichte Generation.

Das Menü **Statistik** in der rechten Leiste öffnet das Seitenfach mit Details, Diagrammen und Karten-Overlays:

- **Karten-Overlay**: **Aus**, **Bevölkerung** (Dichte und Pflanzenfresser-/Raubtieranteil pro Chunk), **Pflanzen** (durchschnittliche Pflanzendecke pro Chunk) oder **Merkmale** (Hotspot eines wählbaren Gens für Pflanzenfresser oder Raubtiere). Bei „Merkmale“ wählst du das Merkmal im Auswahlfeld; die Art kommt aus dem Umschalter im Gen-Diagramm. Das aktive Overlay steht als Chip auf der Karte.
- **Pflanzenfresser**: Ø Generation.
- **Raubtiere**: Ø Generation.
- **Nachtmonster / Golems**: aktive Nachtmonster und lebende Golems.
- **Arten**: Zahl aktiver Arten und Größe der Registry.
- **Pflanzendecke**: Wachstumsfaktor.
- **Generation**: Maximum und aktuelle Mutationsrate.

---

## 14. Diagramme

Im Seitenfach **Statistik** findest du zwei Live-Diagramme (letzte 10 Minuten):

- **Population**: Linien für Pflanzenfresser (grün), Raubtiere (rot) und Nachtmonster (violett).
- **Durchschnittsgene**: Normierte Durchschnittswerte der Gene einer Art. Umschaltbar zwischen Pflanzenfresser und Raubtier (Buttons über dem Diagramm). Legende zeigt die aktuellen Mittelwerte.

Datenpunkt alle 5 Sekunden (bei 1×). Maximale Historie 30 Minuten. Auf schmalen Bildschirmen scrollst du im Seitenfach nach unten.

---

## 15. Ereignisprotokoll

Das Menü **Ereignisse** öffnet die Liste der letzten 90 Ereignisse mit Zeitstempel (Tag + Uhrzeit). Kategorien:

- Welt (grau/teal): Welt erschaffen, geteilte Welt geladen, neuer Ort entdeckt (mit Ortsfunktion), Turm deckt weitere Orte auf.
- Jahreszeit (gelb): Jahreszeitenwechsel.
- Wetter (blau): Wetterwechsel (Regen, Sturm, Dürre, Schnee, Klar).
- Gefahr (rot): Aussterben einer Art, Meteorit.
- Krise (bernstein): Beginn und Ende dynamischer Ereignisse (Tierwanderung, Krankheitswelle, Dürre, Waldbrand, Kälteeinbruch, Algenblüte, Invasionsart), inklusive Opfern und Ausgang.
- Leben (grün): Höchststand, neue Generation, neue Kodex-Art, Kodex-Ziel erreicht, Fledermäuse verlassen eine Mine, Chronik-Meilensteine.
- Werkzeug (violett): Tiere aussetzen, Futter verteilen, Fels/Wasser/Wiese setzen.

---

## 16. HUD auf der Karte

- Links oben: **Tag X · Jahreszeit · HH:MM** (bei Nacht wird der Punkt blau). Darunter der Lauf-Status: **Tempo × · LÄUFT** bzw. **PAUSE · Tempo ×** (gelb).
- Ebenfalls oben links: Chips für **Biom**, **Wetter**, bei aktiver Krise **⚠ Name · Restzeit** (bernstein), das aktive **Karten-Overlay** und – beim Werkzeug **Tier** – die Artenauswahl mit Farbsymbol, Gruppen und Namen.
- Über der Karte: Beschriftungen entdeckter Orte mit Namen und Symbol (Dorf, Tempel, Ruine, Hexenhütte, Iglus, Mine, Turm); nachts erscheinen Nachtmonster und Golems im Geschehen.
- Rechts oben: Zoom-Leiste mit **−**, Prozentanzeige, **+** und **Einpassen**.
- Oben mittig, nur beim Verfolgen: Chip **VERFOLGT Art #ID** mit **✕** zum Beenden. Er sitzt immer über dem sichtbaren Kartenbereich, nicht hinter einem offenen Seitenfach.
- Unten links: aktives Werkzeug und kurzer Hinweis; davor liegt bei Bedarf die Einstiegs-Checkliste **Erste Schritte** (fünf Schritte, Überspringen-Button, Fortschritt 0 / 5 bis 5 / 5).
- Unten rechts: Legende (Pflanzenfresser, Raubtier, Nachtmonster, Golem). Auf schmalen Querformat-Bildschirmen (bis 1000 px Breite) und im Hochformat-Ersatzlayout ist sie ausgeblendet.

---

## 17. Bedienung (Maus, Touch, Tastatur)

- **Menüs**: Klick auf ein Menü in der rechten Leiste öffnet das Seitenfach, erneuter Klick oder **✕** schließt es. **Esc** schließt ein offenes Seitenfach. Das **?** im Kopf jedes Fachs klappt die kurze Hilfe ein oder aus; beim Schließen des Fachs wird sie zurückgesetzt.
- **Klick mit einem Werkzeug** wirkt direkt auf der Karte.
- **Ziehen** wirkt mit Futter, Fels, Wasser und Wiese.
- **Zoomen**: Mausrad, zwei Finger (Pinch) oder die Zoom-Leiste **− / + / Einpassen** oben rechts auf der Karte.
- **Verschieben**: Mit **Auswahl** die Karte mit der Maus oder einem Finger ziehen. Mit jedem Werkzeug verschieben zwei Finger die Karte zusammen mit dem Zoom.
- **Auswahl**: Klick oder Tipp auf eine Kreatur wählt sie aus und startet das Verfolgen. Klick auf freie Fläche hebt die Auswahl auf. Eine Kreatur auswählen beendet das Verschieben nicht.
- **Doppelklick / Doppeltipp**: wechselt im Werkzeug **Auswahl** zwischen Einpassen und 3× an der geklickten Stelle.
- **Touch**: Canvas nutzt `touch-action: none`, Buttons sind für Touch optimiert. Ein Finger verschiebt (mit **Auswahl**) oder wirkt als Werkzeug, zwei Finger zoomen und verschieben.
- **Tastatur**: Leertaste pausiert (wenn kein Eingabefeld oder Button aktiv ist). `Esc` schließt ein Seitenfach oder beendet das Verfolgen. `+` und `-` zoomen, `0` passt die Karte ein, Pfeiltasten verschieben.

---

## 18. Determinismus

- Gleicher Seed plus gleiche Eingaben (Werkzeuge, Regler) ergeben denselben Lauf.
- Zufall basiert auf Mulberry32 aus einem Hash des Seed-Strings. Der komplette RNG-Zustand wird gespeichert und geladen.
- Alle Zufallszahlen kommen aus `sim.rng`. Kein `Math.random`.
- Chunk-Erzeugung, Biome, Artenpläne, Strukturen, Wildbestand, Golem- und Nachtmonster-Aktionen, Wetterwechsel, Pflanzenwachstum, Geburten und Mutationen sind deterministisch. Ortsfunktionen nutzen nur vorhandene Ortsdaten (Turm-Aufdeckung ohne Zufall). Der Arten-Kodex, die Chronik und die Gen-Trends sind reines Metadatum und verbrauchen keine Zufallszahlen. Dynamische Ereignisse nutzen ausschließlich `sim.rng`; ihr Zeitplan wird beim Start und Laden aus Seed und Tick abgeleitet, nicht aus `Math.random`. Die Simulation läuft in einem Web Worker mit fester 60-Hz-Taktung und Reihenfolge; fällt der Worker aus, läuft derselbe Kern im Hauptthread weiter.
- Bildschirmgröße, Kamera und Framerate beeinflussen die Simulation nicht: Das Simulationsfenster ist fest (13×9 Chunks), gerendert wird nur der sichtbare Ausschnitt. Der Kartenausschnitt wird im Spielstand gespeichert, damit die geladenen Tiere erhalten bleiben.

---

## 19. Leistung

- Feste Schritte mit 60 Hz, Rendering entkoppelt.
- **Web Worker**: Der Simulationskern läuft in einem eigenen Thread. Der Hauptthread erhält kompakte Snapshots (Kreaturen, geänderte Chunks, Pflanzenwerte, Ereignisse, Historie, Abstammung) und zeichnet nur. So bleibt die Bedienung flüssig.
- **Render-Batching**: Terrain, Pflanzen und Wasser werden pro sichtbarem Chunk in einem gebündelten Durchgang gezeichnet; Chunk-Daten werden direkt gelesen statt pro Zelle neu gesucht.
- Genau 117 (13×9) geladene Chunks bilden das Simulationsfenster; bis zu 512 ferne Chunks liegen komprimiert als Snapshot vor. Darüber hinaus werden alte Chunks deterministisch neu erzeugt, Spieler-Edits bleiben gespeichert. So bleibt der Spielstand auch nach weitem Erkunden klein.
- **Vereinfachte Darstellung**: Unter 70 % Zoom oder sobald der Ausschnitt größer als das Simulationsfenster ist, zeichnet die Karte Chunk-Bilder als Makro-Kacheln (64 × 64), Kreaturen als farbige Punkte, Dörfer und Strukturen als Symbole und Golems als goldene Punkte. Chunk-Budget 128; Ziel sind 60 FPS am PC und 30 FPS am Handy.
- Wildtiere werden pro Chunk bestimmt und langsam nachbesiedelt; die Zahl bleibt über `MAX_CREATURES` (4.000), die Tragfähigkeit und die Wild-Zielgröße begrenzt. Lokale A*-Wegfindung und räumliches 10-Zellen-Gitter beschleunigen die Nachbarsuche.
- Die Karte füllt die verfügbare Fläche randlos. Gezeichnet wird nur der sichtbare Ausschnitt der Welt, mit höchstens 2-facher Pixeldichte; Pixel-Art bleibt scharf.
- Die Kamera folgt weich, Zoom-Buttons und Einpassen nutzen kurze weiche Übergänge. Die Karte passt sich beim Drehen des Geräts oder Öffnen eines Faches sofort an.

---

## 20. Tipps

- Winter ist hart: Pflanzenwachstum nur 0.55. Bei zu vielen Tieren droht Verhungern. Die Dichtebremse hilft, aber extreme Werte (z. B. Pflanzenwachstum 0.25×) können zum Aussterben führen.
- Zu hohe Mutation (50 %) kann Gene destabilisieren.
- Meteorite sind ein guter Weg, um Populationen zu reduzieren und Felsbarrieren zu schaffen.
- Futter ist hilfreich, um Pflanzenfresser-Populationen zu stabilisieren.
- Beobachte das Ereignisprotokoll: Aussterben-Ereignisse und Höchststände zeigen Trends.
- Nachts erwachen Nachtmonster rund um Dörfer; Golems verteidigen sie. Im Morgenlicht verschwinden die Monster von selbst.
- Entdeckte Dörfer, Tempel, Ruinen, Hexenhütten, Iglus, Mineneingänge und Türme findest du im Menü **Orte** und springst per Klick hin. Jeder Ortstyp hat dort eine eigene Umgebungswirkung.
- Für den Arten-Kodex reichen Auswahl, Aussetzen oder Beobachten ab 150 % Zoom. Türme decken beim Entdecken weitere Orte im Umkreis von drei Rasterzellen auf – ein Rundgang lohnt sich.
- Ein Blick in die **Chronik** lohnt sich: Die Gen-Trends zeigen, welche Merkmale in einer Art gerade steigen oder fallen, und die Marker auf der Karte machen schnelle, große und scharfäugige Tiere sofort sichtbar.
- Bei **Dürre** helfen Regen, Wasser und Wiese; bei **Waldbrand** löscht Wasser im Gebiet die Flammen; bei **Kälte** schützen Iglus; bei **Krankheit** und **Algenblüte** hilft Futter bzw. mehr Wasser. Wenn du deine Welt ruhig halten willst, schalte **Dynamische Ereignisse** in den Optionen aus.

---

## 21. Als Web-App auf den Home-Bildschirm

- **iPhone und iPad (Safari)**: Öffne die Seite, tippe auf **Teilen** (Quadrat mit Pfeil) und dann auf **Zum Home-Bildschirm** → **Hinzufügen**. Auf dem Home-Bildschirm erscheint das Pixel-Icon: die lime-farbene Kreatur mit Sonne, Pflanze und Teich. Die App startet ohne Browser-Leiste.
- **Android (Chrome)**: Öffne das Menü **⋮** und tippe auf **App installieren** oder **Zum Startbildschirm hinzufügen**. Chrome nutzt Name, Farbe und Icon aus `manifest.webmanifest`.
- **Querformat**: Starte das Spiel auf dem Handy im Querformat. Im Hochformat erscheint der Dreh-Hinweis.
- **Dateien**: `apple-touch-icon.png` (180 × 180) für iOS, `icon-192.png` und `icon-512.png` für Android, `manifest.webmanifest` für Name, Theme-Farbe und Start.
- **Sicherer Bereich**: Notch und Home-Leiste werden im Querformat und im Hochformat-Ersatzlayout ausgespart.

---

*PIXEL LIFE — Deterministische Ökosystem-Simulation · unendliche 16 × 16 Chunks · 60 Hz · Web Worker · Offline-fähig.*
