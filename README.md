# ZNL-Showfile-Siegel – Alpha 0.1

**Prototyp des ZentrumNeueLichtkultur (ZNL). Kein fertiges Produkt.**

Das ZNL-Showfile-Siegel verbindet Urheberschaft, Nutzungsrechte und eine KI-Erklärung nachweisbar mit einem Showfile, unabhängig vom Pult (grandMA3, grandMA2, Hog 4, ChamSys MagicQ, Avolites Titan und andere).

Diese Alpha ist ein Test für Lichtdesignerinnen, Programmierer und Operatoren. Wir wollen wissen, ob der Ablauf im Alltag funktioniert.

**App öffnen:** über die GitHub-Pages-Adresse dieses Repositorys, oder `index.html` herunterladen und im Browser öffnen. Sie funktioniert auch offline.

## Was die App macht

1. **Schlüssel:** Einmal einen persönlichen Schlüssel erzeugen. Die Schlüsseldatei (`…_PRIVAT.json`) sicher aufbewahren und nie weitergeben.
2. **Siegeln:** Showfile hineinziehen, Urheber, Rechte und KI-Erklärung ausfüllen. Die App erzeugt eine Begleitdatei mit genau dem Namen des Showfiles plus `.znl-siegel.json`:
   - `Fernsehshow XY v2.3.show.gz` → `Fernsehshow XY v2.3.show.gz.znl-siegel.json`
3. **Prüfen:** Showfile und Begleitdatei laden. Die App zeigt, ob der Inhalt unverändert ist und die Signatur gültig ist.

Bei einer geänderten Show das Siegel der Vorversion mitladen. Die Werk-ID bleibt, die Versionsnummer steigt, und das neue Siegel verweist auf das alte.

Das Showfile verlässt den Rechner nicht. Alle Berechnungen laufen lokal im Browser.

## Was das Siegel belegt und was nicht

| Belegt | Belegt nicht |
|---|---|
| Diese Erklärung wurde zu genau dieser Datei abgegeben. | Wer die Person hinter dem Schlüssel ist. |
| Datei und Erklärung sind seit dem Siegeln unverändert. | Dass das Showfile ein Werk im Sinne des Urheberrechts ist. |
| Spätere Versionen hängen nachvollziehbar an früheren. | Einen unabhängig bestätigten Zeitpunkt (die Alpha nutzt die Uhr des eigenen Rechners). |
| | Schutz vor Kopien oder KI-Training. Das Siegel ist eine Erklärung, kein Kopierschutz. |

Das ZNL vertritt die These, dass das Showfile das Werk ist. Ob ein Gericht das so sieht, ist offen. Deshalb bezieht sich das Siegel auf das Showfile **und** auf die darin festgehaltene Lichtgestaltung.

Rechtlich nicht geprüft. Keine Rechtsberatung.

## Bekannte Grenzen der Alpha

- **Neu speichern ändert die Datei.** Manche Pulte schreiben beim Speichern Zeitstempel oder interne Daten neu, auch ohne inhaltliche Änderung. Dann passt das Siegel nicht mehr. Bitte melden, bei welchen Pulten das passiert.
- **Eine Datei pro Siegel.** Hog-4-Shows (Ordner) bitte als Backup-Archiv siegeln.
- **Kein unabhängiger Zeitstempel** (RFC 3161). Folgt in einer späteren Version.
- **Format 0.1 kann sich ändern.** Siegel aus der Alpha sind Testsiegel.

## Rückmeldung

Über [Issues](../../issues) in diesem Repository oder per Mail an showfile-siegel@zentrumneuelichtkultur.de.

Besonders hilfreich: Pult, Software-Version, Dateiendung und ob das Siegel nach einem erneuten Speichern ohne Änderung noch passt.

## Inhalt des Repositorys

- `index.html` – die App (eine Datei, keine Abhängigkeiten)
- `SPEC.md` – Format der Begleitdatei, Version 0.1
- `testdaten/` – Beispiel-Showfile mit gültigem Siegel
- `CHANGELOG.md` – Versionen

---
ZentrumNeueLichtkultur · https://zentrumneuelichtkultur.de/showfile-siegel/
