# Nonstop Boxing – Info-Seite

Statische Seite für www.nonstop-boxing.de (kein Build, kein Server nötig). Referenzseite für die Store-Version 1.4 (Jahresabo, Werbung, Vereinspakete). Der Ordner `fassung-1.2/` ist überholt.

- `index.html`: Startseite. `fuer-boxer.html`, `fuer-trainer.html`, `preise.html`, `fragen.html`, `warum-dieser-plan.html`: Inhalt
- `impressum.html`, `datenschutz.html`, `nutzungsbedingungen.html`: Pflichtseiten
- `stil.css`, `lightbox.js`, `icon.svg`, `favicon.ico`, `apple-touch-icon.png`, `img/` (Bilder und Store-Abzeichen von Apple und Google)

**Hochladen:** Den Inhalt der Datei `nonstop-boxing-info.zip` entpacken und alle Dateien in das Hauptverzeichnis der Domain legen (dort muss `index.html` direkt liegen). Immer das ganze Zip hochladen.

**Für die iPhone-App:** `mindestversion.json` (Version, ab der die App keinen Update-Hinweis zeigt) und `.htaccess` (erlaubt der App den Abruf) gehören mit auf den Server. Soll die App zum Update auffordern, erhöht man `min` in der Datei.

**Fassung 1.2:** Im Ordner `fassung-1.2/` liegen die Seiten mit Preisen, Paketen und Werbung (Stand vor 1.1). Mit Version 1.2 die Dateien von dort zurück ins Hauptverzeichnis kopieren (der Ordner kommt nicht ins Zip). Dann Datenschutz und Nutzungsbedingungen noch einmal prüfen.

**Zip bauen:** `zip -r nonstop-boxing-info.zip . -x '.git/*' '.gitignore' '.DS_Store' '*/.DS_Store' 'README.md' 'nonstop-boxing-info.zip' 'fassung-1.2/*'`

**Vorschau lokal:** `python3 -m http.server 8150` in diesem Ordner, dann `http://localhost:8150/`.

Kontakt: support@nonstop-boxing.de
