# Digitale Visitenkarte Hannah Brief · LeanSustain

Eigenständiges GitHub-Pages-Repository. Stand 03.12.2026.

## Hochladen
1. Neues öffentliches Repository anlegen, Name: `karte`.
2. Alle Dateien dieses Ordners hochladen (inkl. Ordner `fonts/` und der Datei `.nojekyll`).
3. Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
4. Adresse prüfen (siehe unten), dann auf dem Handy „Kontakt speichern“ testen.

## Adresse
Der QR-Code auf der gedruckten Karte und in `qr-karte.svg` zeigt auf **https://leansustain.de/karte/**.
Das klappt nur, wenn die Website im Repository `<benutzername>.github.io` liegt und dort die Domain leansustain.de eingetragen ist: Dann erscheint jedes weitere Repository automatisch unter leansustain.de/<repo-name>/.
Sonst: Subdomain `karte.leansustain.de` (CNAME bei IONOS auf `<benutzername>.github.io`, Domain in Settings → Pages eintragen) und QR-Codes neu erzeugen.

## Pflege
Kontaktdaten stehen in `index.html` und `hannah-brief.vcf`. Impressum und Datenschutz verlinken auf leansustain.de.
