# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## [17.0.18] - 2026-12-02

### Fixed

- Deutsche Übersetzungen vollständig: fehlende Texte ergänzt, Deutsch (Schweiz) und Deutsch (Österreich) vollständig.

## [17.0.17] - 2026-12-02

### Fixed
- Touch: Die Knöpfe der Galerieleiste, der Knopf „Galerie-Ansicht“ in den Dateien und die Krumen haben eine 44 × 44 Pixel große Fläche (vorher 32 × 32). Auf schmalen Telefonen stehen die Krumen in einer eigenen Zeile über den Knöpfen.

## [17.0.16] - 2026-11-25

### Security
- Sicherheit verbessert

## [17.0.15] - 2026-11-25

### Fixed
- Öffentliche Galerie: Mit wenigen Bildern steht die Fußzeile ohne Rollen im Fenster.

## [17.0.14] - 2026-11-24

### Fixed
- Teilen: Der Knopf meldet Sprachausgaben, ob das Teilen-Feld offen ist.

## [17.0.13] - 2026-11-23

### Fixed
- Teilen: Escape schließt den Aufklapper und setzt den Fokus zurück auf „Teilen“.

## [17.0.12] - 2026-11-22

### Behoben
- Galerie: Beim Öffnen springt die Fläche nicht mehr nach unten; die Galerieleiste steht sofort an ihrem Platz und bleibt beim Rollen oben.

## [17.0.11] - 2026-11-13

### Behoben
- Galerieleiste: Sortieren, Neu, Teilen, Albuminfo und Dateiliste als runde Symbolknöpfe; die gewählte Sortierung ist als gedrückt erkennbar, die Tab-Reihenfolge folgt der Anzeige.
- Fotowand mit Seitenrand; Fokusring an Kacheln und Brotkrume nicht mehr abgeschnitten.
- Diashow: weißer Fokusring auf dem dunklen Grund, am Fensterrand nicht abgeschnitten; Rückfragen erscheinen über der Diashow; nach dem Schließen steht der Fokus wieder auf dem Bild, auch wenn es mit der Maus geöffnet wurde.
- Fehlerseite ohne Fehlercode zeigt „nicht gefunden“ statt einer kaputten Galerie im Anmelderahmen.

## [17.0.10] - 2026-11-13

### Behoben
- Knopf „Galerie-Ansicht“ auf Linkseiten und in der Dateiliste: Symbol mittig, als runder Symbolknopf ohne Kante.

## [17.0.9] - 2026-11-10

### Behoben
- Sicherheit verbessert.

## [17.0.8] - 2026-11-06

### Behoben
- Fehler behoben.

## [17.0.7] - 2026-11-04

### Behoben
- Sicherheit verbessert.
- Fehler behoben.

## [17.0.6] - 2026-11-04

### Behoben

- Fehler behoben.

## [17.0.5] - 2026-10-29

### Behoben

- Diashow als modaler Dialog: benannt nach dem Bild, Fokus darin, Tab bleibt
  in der Diashow, die Seite dahinter ist nicht erreichbar, nach dem Schließen
  steht der Fokus wieder auf dem Bild bzw. der Datei.
- Diashow: Die Steuerung blendet sich nicht aus, solange ein Knopf den
  Tastaturfokus hat; die Leertaste auf einem Knopf löst nur diesen aus.
- Fotowand: Kacheln tragen ihren Namen auch vor dem Laden des Vorschaubilds.
- Neu-Menü lesbar (volle Deckkraft), Info-Link im Teilen-Dialog benannt.
- Brotkrumen zeigen das geöffnete Album und bei genug Platz den ganzen Pfad;
  kein Trenner mehr hinter der letzten Krume.
- Linkseite auf Telefonen: „Zu Ihrer owncloud.online hinzufügen“ bricht im
  Knopf um.

## [17.0.4] - 2026-10-08

### Behoben

- Album- und Bildnamen in den Kacheln brechen um, statt mit „…“ zu enden; der
  ganze Name stand vorher nur beim Überfahren mit der Maus da.
- Diashow: der Bildname bricht um.
- Werkzeugleiste: reicht die Zeile nicht, bekommen die Brotkrumen eine eigene
  Zeile und rollen bei Bedarf waagerecht – bei 320 px fehlte der Albumname
  ganz. Gilt angemeldet und auf der Linkseite.
- Teilen-Liste der Galerie: Namen brechen um.
- Diashow: Die Symbolknöpfe (Weiter, Zurück, Abspielen, Schließen,
  Herunterladen, Löschen, Drehen) tragen ihren Namen als aria-label statt als
  durchsichtigen Wert; der Wert war breiter als der Knopf.

## [17.0.3] - 2026-10-07

### Fixed

- Anrede (de): „{owner} hat dies mit Dir … geteilt“ – „dir“ klein wie in der übrigen Oberfläche.
- Anrede (de): „Wählen Sie ein Passwort für den öffentlichen Link“ stand im Du-Katalog in Sie-Form – jetzt „Wähle ein Passwort …“.
- Sprache: Das Popup „Zu deiner owncloud.online hinzufügen“ mit unbrauchbarer Serveradresse fragte seine Texte im Katalog von files_sharing ab, der auf der öffentlichen Galerieseite nicht geladen ist – Titel und Meldung standen englisch. Sie kommen jetzt aus dem Galerie-Katalog.
- Sprache: „Error loading slideshow template“ lief über die Domäne core, die den Text nicht kennt; jetzt gallery.
- Sprache: Die Fehler der Infobox („Could not load the description/copyright notice: …“) bauten den Schlüssel aus Text und Fehlermeldung zusammen und wurden nie übersetzt; jetzt mit Platzhalter `{message}` (wird dabei maskiert).
- Sprache: „Proceed“ (Passwortseite eines geschützten Galerie-Links), „Home“ (Logo) und „Remote address“ (Sprachausgabe) fehlten in de und de_DE.
- Anrede: „Dein/Dich/Dir“ auf den Linkseiten klein.

## [17.0.2] - 2026-09-23

### Changed

- Ist der Media Viewer eingeschaltet, öffnet ER Bilder per Klick; die Galerie setzt sich für diese Typen nicht mehr als zweite Standardaktion. Vorher erschien bei jedem Klick das Auswahlmenü „Wie möchtest du diese Datei öffnen?“. „In Galerie öffnen“ steht im Aktionsmenü (… bzw. Rechtsklick). Ohne Media Viewer bleibt die Galerie Standard.

## [17.0.1] - 2026-09-23

### Fixed

- Aus main übernommen (df1ea7bf): chore(deps): Entwicklungsabhaengigkeiten ohne Schwachstellenmeldungen

## [17.0.0] - 2026-09-22

Redesign-Linie (owncloud.online 11.1). Für 11.0 gilt weiter der Zweig `main`.

### Fixed

- Galerie-App: Die Fotowand ließ sich im Redesign nicht rollen und lud nach den
  ersten zwei Bildschirmhöhen keine Bilder mehr nach. Sie rollt jetzt in
  `#content`, das Nachladen hört dort und am Fenster (Linkseite).
- Reihen wurden auf die Fensterbreite gerechnet und rechts abgeschnitten
  (neben der Seitenleiste um 244 px); maßgeblich ist jetzt die Breite der
  Fotowand.
- Neu-Knopf (Hochladen, Album ausblenden) war unsichtbar; er steht wieder in
  der Werkzeugleiste. Hochgeladene Bilder erschienen erst nach Neuladen der
  Seite in der Fotowand.
- Werkzeugleiste, Albuminfo und Freigabe-Aufklapper sitzen unter der
  Kopfleiste statt über ihr; die Brotkrume bekommt den Platz, der neben den
  Knöpfen wirklich frei ist, und bricht nicht mehr in eine zweite Zeile um.
- Diashow aus der Dateien-App: in Favoriten, Freigaben und Tags (nach einem
  Ansichtswechsel oder beim Direkteinstieg über `?view=`) brach sie mit einem
  TypeError ab; nach dem Schließen landete man in „Alle Dateien“ statt in der
  Ansicht, aus der man kam.
- Diashow: Schließen, bevor das Bild geladen war, warf einen TypeError und
  schrieb den Bildpfad nachträglich in die Adresse.
- Knopf „Galerie-Ansicht“ in der Dateien-App verschwand nach dem ersten
  Ansichtswechsel und zeigte danach auf den alten Ordner; er steht jetzt im
  Kartenkopf der Liste statt in einer eigenen Zeile über der Tabelle.
- Freigabe per Link aus der Galerie legte nie einen Link an (abgefragter
  Kernschalter `enforcePasswordForPublicLink` existiert nicht mehr; maßgeblich
  ist `enforceLinkPasswordReadOnly`). Bei Passwortzwang wird der Link jetzt mit
  dem eingegebenen Passwort angelegt; Link löschen und neu anlegen im selben
  Dialog trifft die richtige Freigabe.
- Öffentliche Galerie: Kopf mit dem Markup der Linkseite des Kerns (Logo
  links, Herunterladen und Hinzufügen rechts statt über dem Instanznamen),
  Werkzeugleiste klebt beim Rollen oben, Nachladen beim Rollen funktioniert.

### Changed

- Rahmen der Knöpfe in der Werkzeugleiste mit 3:1-Kontrast
  (`--oco-border-control`), Wurzel der Brotkrume als Knopf ausgezeichnet.
- Hinweis zu Fremdserver-Freigaben nennt „Servern“ statt „ownClouds“.
- Verweise auf fremde Repositories (Changelog-Historie, Code-Kommentare) als
  Text statt als Link.
- Voraussetzung owncloud.online 11.1.

### Added

- `tests/visual/pruefe-gallery.js` (60 Prüfungen: Galerie-App, Dateien-App,
  Linkseite und öffentliche Galerie in 1440 und 400 px) mit
  `tests/visual/gallery-testdaten.sh`.

## [16.1.9] - 2026-09-22

### Changed

- Entwicklungsabhaengigkeiten: `guzzlehttp/guzzle` 6.5.8 -> 7.15.5,
  `guzzlehttp/psr7` 1.9.1 -> 2.13.1, `guzzlehttp/promises` 1.5.1 -> 2.5.3,
  `symfony/polyfill-intl-idn` auf 1.38.1. `composer audit --locked` meldete
  darauf **14** Schwachstellen in drei Paketen.

  Ausgeliefert wurde davon nichts: Guzzle haengt hier nur an codeception und
  steht unter `require-dev`, ein `composer install --no-dev` liess es
  draussen. Der Produktivbaum war und ist ohne Befund. Die 14 Meldungen
  haben aber jede Pruefung dieser App zugemuellt und damit echte Funde
  verdeckt - `composer audit --locked` ist jetzt auch mit
  Entwicklungsabhaengigkeiten sauber.

  codeception bleibt auf 4.2.1, die Aufloesung ist unveraendert.

### Fixed

- `composer.json` verwies bei `homepage`, `support.issues` und
  `support.source` noch auf ein persoenliches Konto statt auf das
  Fork-Repository. `appinfo/info.xml` war bereits richtig.

## [16.1.7] - 2026-08-13

### Changed

- README als Betriebsdokumentation neu geschrieben: Installation, Einstellungen,
  Kommandozeile und Fehlersuche; tote und fremde Verweise entfernt.

## [16.1.6] - 2026-08-13

### Changed

- Produktname, Beschreibung und übersetzte Zeichenketten nennen owncloud.online;
  Verweise auf Fehlerbereich, Repository und Dokumentation zeigen auf das eigene
  Repository. Screenshots aus fremden Repositories entfernt.

## [Unreleased] - xxxx-xx-xx

## [16.1.5] - 2026-07-09

### Fixed

- The 16.1.4 market package was missing the bundled frontend libraries under `js/vendor/` (bigshot, commonmark, dompurify, eventsource polyfill), so opening an image failed with "bigshot is not defined" and the slideshow never loaded. Packaging is fixed; no code changes.

## [16.1.4] - 2026-07-09

### Fixed

- Slideshow showed a black screen with an endless spinner instead of the enlarged image: the slideshow template used a self-closing `<div/>` which modern jQuery (>= 3.5) no longer expands, so the image container ended up inside a hidden progress element. Clicking an image now opens the zoomable fullscreen view again; downloads only happen via the download button.

## [16.1.2] - 2021-10-05

### Fixed

- Show proper name in file menu - Fileactions: get rid of deprecate register function, adjust name, displayName and icon Upstream #836
- Don't return files when accessing a share files drop Upstream #839
- Unbreak gallery with gallery.cnf Upstream #840
- Align password public protected link, with new Login-UI - Apply new auth form design Upstream #846


## [16.1.1] - 2018-12-11

### Changed

- Set max version to 10 because core platform is switching to Semver

## [16.1.0] - 2018-07-11

### Fixed

- Rotate images in the browser Upstream #764
- Do not break if mount is not available Upstream #739
- Fix to work properly with 10.0.9 Upstream #738



# Archived entries

gallery (15.0.0)
* Drag and drop files and folders Upstream #405 (@oparoz)
* Upload straight from the app Upstream #25 (@oparoz)
* Show thumbnails as soon as they're received Upstream #29 (@oparoz)
* Add missing options in share dialogue Upstream #565 Upstream #213 (@imjalpreet)
* Add flickr style gradients (@raghunayyar)
* Full Album Name is now shown on hovering (@imjalpreet)
* Fix the download button on public pages Upstream #554 (@imjalpreet)
* Close the share dialogue when performing another action Upstream #545 (@viraj96)
* PHP7 compatibility

gallery (14.5.0)
* Make the slideshow controls work with a light background Upstream #51 (@jancborchardt @oparoz)
* Replace feof()/fread() errors when reading some files with error messages Upstream #395 (@oparoz)

gallery (14.4.0)
* More gallery.cnf parameter validation Upstream #477 (@oparoz)
* Bring back smooth scrolling on mobile Upstream #524 (@oparoz)
* Improve SVG cleanup after purification Upstream #481 (@oparoz)
* Big area for "next" and "prev" buttons Upstream #457 (@0xb0ba)
* Introduce support for shorter URLs Upstream #517 (@oparoz)
* Remove IE8 support Upstream #514 (@oparoz)

gallery (14.3.0)
* Add visual feedback when clicking on albums Upstream #416 (@oparoz)
* Protect app from bad JPEGs Upstream #420 (@oparoz)
* Fix empty album presentation when images can't be processed (@oparoz)
* More efficient breadcrumbs (@oparoz)
* A few minor visual glitches (@oparoz)

gallery (14.2.0)
* [security] Purify SVGs Upstream #373 (@oparoz)
* Restore sharing on 8.2 Upstream #359 (@PVince81 @icewind1991 @oparoz)
* Fix empty page for public galleries Upstream #414 Upstream #418 (@henni @oparoz)
* Fix displaying album icon on Chrome Upstream #397 (@oparoz)

gallery (14.1.0)
* [security] Update DomPurify to fix a vulnerability in Firefox and to fix browser problems (@oparoz)
* Fix problems with sub-album thumbnails on HighDPI screens Upstream #377 (@oparoz)
* Fix ordering of thumbnails in sub-albums Upstream #382 (@oparoz)
* Update the "no pictures found" landing page to be in line with Files Upstream #290 (@jancborchardt)

gallery (14.0.0)
* Make Gallery the new official app to display images in ownCloud
* [security] Sanitize markdown descriptions Upstream #295 (@oparoz/@LukasReschke)
* [security] Send SVGs as text files on download endpoints Upstream #347 (@oparoz/@LukasReschke)
* [security] Keep error messages in cookies Upstream #296 (@oparoz/@LukasReschke)
* [security] Print filenames as text, not html Upstream #294 (@oparoz/@LukasReschke)
* New RESTful API to serve config, file list, thumbnails or previews to apps Upstream #5 (@oparoz)
* Make button to toggle the background colour optional Upstream #226 (@oparoz)
* Pick a background colour for the photowall Upstream #288 (@oparoz)
* Add a busy spinner whilst loading thumbs Upstream #130 (@oparoz)
* Turn the gallery/files view button into a switch Upstream #145 (@oparoz/@jancborchardt)
* Use SVG icons Upstream #331 (@oparoz)
* Send the media type icon if the browser can't parse a preview Upstream #346 (@oparoz)
* Restore IE9/10 compatibility (@oparoz)
* Restore IE8 compatibility for the slideshow (@oparoz)
* Fix external share permission logic Upstream #218 (@oparoz)
* Fix native SVG previews on IE Upstream #238 (@oparoz)
* Fix slideshow controls contrast, remove duplicate code Upstream #222 (@jancborchardt )
* Fix slideshow when the folder contains a single image Upstream #246 (@oparoz)

gallery (13.0.0)
* Caching and JS performance improvements (@oparoz)
* Make the app compatible with the "back" button #160 (@oparoz,@setnes)
* Fix broken view when going back to a nested folder #206 (@oparoz)
* Add missing folder navigation if user switched to an empty folder from the Files app #76 (@oparoz)
* Save the sorting order for the current session #198 (@oparoz)
* Exit the slideshow with one click when in fullscreen mode #200 (@oparoz)
* Render native SVGs directly and use fallback for older browsers (@oparoz)
* fix image titles / labels #191 (@jancborchardt )

gallery (12)
* Use IDs instead of paths to retrieve thumbnails #27 (@oparoz)
* Cache albums instead of parsing the folders every time #41 (@oparoz)
* Dont send back media type icon #174 (@oparoz)
* Fix rotation on mobile devices #142 (@setnes, @oparoz)
* Fix JS loader regexp so that it only works on shared links #138 (@oparoz)
* Refresh slideshow picture when it's been updated #149 (@oparoz)
* Limit the number of previews we generate #157 (@setnes)
* "Add to ownCloud" straight from the app #144 (@oparoz)
* Improve name sorting #189 (@oparoz)
* Create direct download link by adding filename to public link #156 (@oparoz)
* Add the possibility to enable federated shares on 8.0 #201 (@oparoz)
* Fix infobox resizing #165 (@oparoz)
* Fix public reshares #163 (@oparoz)
* Catch exceptions thrown by isMounted() #162 (@oparoz)
* Make native SVG support optional #187 (@oparoz)
* Replace logo-wide on share page with better icon + text #153 (@jancborchardt)
* Fix EOF for some patches (@setnes, @oparoz)
* Fix bullet point style for Markdown text #147 (@oparoz)

gallery (8.1.11)
* Keep the browsing position in the Files app when exiting the slideshow #126 (@oparoz)

gallery (2.0.10)
* Add the possibility to enable external shares via the configuration file (only works on 8.1) (@oparoz)
* Fix slideshow loading for when the app is installed in a custom folder #121 (@oparoz)
* Don't load the slideshow on the files public page for single items #123 (@oparoz)
* Make album labels tighter #117 (@oparoz)
* Only load supported image formats in the Files slideshow #127 (@oparoz)

gallery (2.0.9)
* Restore the ability to see images located on local, shared folders #120 (@oparoz)
* Fix Url builder for public side (@oparoz)

gallery (2.0.8)
* Introduce album configuration via a text file #85 (@oparoz)
* Introduce buttons to sort content by name and upload date #90 and #91 (@oparoz)
* Introduce image labels #106 (@oparoz)
* Shrink the breadcrumb when there is very little space left #108 (@oparoz)
* Remove permission loading routine and send the information about the current folder with the files (@oparoz)
* Remove extra slash in preview URL #100 (@oparoz)
* Fix thumbnail rendering so that the view doesn't break when a new request is made while the previous one is still not completed #56 (@oparoz)
* Fix searching algorithm to only return a maximum of 4 images per album #112 (@oparoz)
* Javascript cleanup #57 (@oparoz)

gallery (2.0.7)
* Improved IE11 compatibility

gallery (2.0.6)
* Fix the logic implemented to limit the number of thumbnails to preload #60 (@oparoz)
* Fix all thumbnails instead of just the square ones. Preview in core can return previews of the wrong dimensions, so we fix them (@oparoz)
* Always fill the albums with up to 4 pictures if we find enough at a lower level #65 (@oparoz)
* Fix converted SVGs #63 (@oparoz)
* Ignore broken files and folders when building a map of the current folder #69 (@oparoz)
* Only return pictures of the first 2nd level sub-folder which contains pictures bug #79 (@oparoz)
* Always show the Gallery button in the files app, making it possible to start the Gallery from any folder #73 (@oparoz)

gallery (2.0.5)
* Fix performance issues related to the initialisation of the view by only loading folders and media files belonging to the current folder #17 (@oparoz)
* Don't scan folders containing a '.nomedia' file #58 (@oparoz based on @jsalatiel's idea)
* Don't scan folders stored on external storage (@oparoz)
* Disable search field (since it's not working) #37 (@oparoz)
* Display an error message in the slideshow if something went wrong when generating the full screen preview (@oparoz)
* Change the default background of large previews to white so that dark images with a transparent background can be viewed #40 (@oparoz)
* Let the user change the background colour of large previews #40 (@oparoz)
* Fix the path to media type icons so that it works on all configurations (@oparoz)
* Calculate picture size properly on High DPI devices (@oparoz)
* Fix controls on mobile devices (@oparoz)

gallery (2.0.0)
* ownCloud 8 only
* Includes patch to previsualise Raw files (@oparoz)

gallery (1.0.3)
* First release using the AppFramework (@oparoz)
* ownCloud 7 compatible (@oparoz)
* Supports all the media types ownCloud has been configured to convert to PNG (@oparoz)
* Download a file straight from the slideshow (@libasys,@oparoz)
* Download all the pictures shown in a public gallery (@oparoz)
* Fullscreen previews with zoom support (@davidrapin, @oparoz)
* Batch loading of thumbnails (@icewind1991, @oparoz)
* Prettier albums (@libasys,@oparoz)
* Native SVG support, without conversion (@oparoz)
* Loads the gallery exactly where you were in the Files app (@oparoz)
* Various fixes to the preview generator (@oparoz)
* Make the gallery button available in the Files app (non-shared area) (@oparoz)
* Generate gallery links straight from the share dialogue in the Files app (@oparoz)
* Includes performance patches to avoid constantly generating new previews (@oparoz)
