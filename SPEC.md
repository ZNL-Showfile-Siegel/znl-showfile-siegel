# ZNL-Showfile-Siegel – Spezifikation 0.3 (Entwurf)

Status: Alpha. Felder und Regeln können sich bis Version 1.0 ändern.

## 1. Grundprinzip

Das Showfile wird nicht gelesen oder verändert. Es wird als Folge von Bytes behandelt. Das Siegel ist eine separate JSON-Datei (Begleitdatei), die den SHA-256-Hash des Showfiles, die Erklärungen des Urhebers und eine Ed25519-Signatur enthält.

Damit funktioniert das Verfahren für jedes Pult und jedes Dateiformat.

## 2. Dateiname

Die Begleitdatei heißt exakt wie das Showfile, einschließlich seiner Endung, gefolgt von `.znl-siegel.json`.

| Showfile | Begleitdatei |
|---|---|
| `Test-Showfile.show` | `Test-Showfile.show.znl-siegel.json` |
| `Fernsehshow XY v2.3.show.gz` | `Fernsehshow XY v2.3.show.gz.znl-siegel.json` |
| `Gala 2027.shw` | `Gala 2027.shw.znl-siegel.json` |

Der Name wird nicht verändert, gekürzt oder normalisiert. Der ursprüngliche Dateiname steht zusätzlich in `datei.name`. Weicht der Name beim Prüfen ab, ist das ein Hinweis, kein Fehler.

## 3. Felder

| Feld | Typ | Bedeutung |
|---|---|---|
| `schema` | Text | `znl-showfile-siegel/0.3` (0.1 und 0.2 werden weiter geprüft) |
| `werk_id` | UUID | Bleibt über alle Versionen eines Werks gleich |
| `version` | Zahl | 1 beim ersten Siegel, +1 je Folgeversion |
| `datei.name` | Text | Dateiname beim Siegeln |
| `datei.groesse` | Zahl | Größe in Byte |
| `datei.sha256` | Hex | SHA-256 über alle Bytes des Showfiles |
| `datei.inhalt` | Objekt oder null | Inhalts-Fingerabdruck: `methode` und `sha256`, siehe Abschnitt 5a |
| `erklaerung` | Text | Bezug auf Showfile und darin festgehaltene Lichtgestaltung |
| `urheber` | Text | Name des Urhebers |
| `rechteinhaber` | Text | Inhaber der Nutzungsrechte, Standard = Urheber |
| `namensnennung` | Text | Gewünschte Form der Nennung |
| `nutzungsrechte` | Text | Eingeräumte Rechte, frei formuliert |
| `produktion` | Text | Produktion oder Werktitel |
| `pult` | Text | Pult und Software-Version |
| `ai_use` | Objekt | KI-Erklärung, siehe Abschnitt 4 |
| `vorversion` | Objekt oder null | `datei_sha256` und `siegel_sha256` der Vorversion |
| `erstellt` | ISO 8601 | Zeitpunkt nach lokaler Uhr |
| `zeitquelle` | Text | In 0.1 immer „lokale Uhr“ |
| `software` | Text | Erzeugende Software |
| `info` | URL | Seite der Initiative, damit Empfänger eines Siegels mehr erfahren (ab 0.3) |
| `signatur` | Objekt | `alg` = `Ed25519`, `public_key` (base64url, 32 Byte), `wert` (base64url) |

## 4. KI-Erklärung (`ai_use`)

Je Zweck einer der Werte `nicht_erlaubt`, `eingeschraenkt`, `erlaubt`. Voreinstellung: `nicht_erlaubt`.

| Schlüssel | Zweck |
|---|---|
| `generatives_training` | Training generativer KI |
| `sonstiges_training` | Sonstiges KI-Training |
| `ki_als_vorlage` | Nutzung als Vorlage oder Eingabe für KI |
| `data_mining` | Text- und Data-Mining, Analyse |
| `hersteller_dienste` | KI-Dienste des Pult-Herstellers |
| `nichtkommerzielle_forschung` | Nicht kommerzielle Forschung |

`hinweis` (Text) erläutert „eingeschränkt“.

Für nicht kommerzielle Forschung greift in der EU voraussichtlich eine gesetzliche Ausnahme (§ 60d UrhG); die Erklärung hält den Willen des Urhebers fest, bindet dort aber möglicherweise nicht.

## 5a. Inhalts-Fingerabdruck

Viele Pulte schreiben beim Speichern Angaben neu, die nichts mit der Show zu tun haben. Für bekannte Formate wird deshalb zusätzlich ein Fingerabdruck über den Inhalt gebildet, bei dem genau diese Angaben ausgelassen werden. Prüfergebnis:

1. `datei.sha256` passt → **identisch**
2. sonst `datei.inhalt.sha256` passt → **inhaltlich unverändert**
3. sonst → **verändert**

### Methode `magicq-1` (ChamSys MagicQ, `.shw`)

Erkannt an der Endung `.shw` und dem Dateianfang `\ MagicQ Show File`. Ermittelt durch Doppelspeicher-Test mit MagicQ PC 1.9.5: Beim Speichern ohne Änderung unterscheiden sich nur zwei Zeilen.

1. Bytes als Latin-1 lesen, an LF trennen, ein CR am Zeilenende entfernen.
2. Zeilen, die mit `\ Time:` beginnen, auslassen.
3. In Zeilen, die mit `J,` beginnen, das 4. kommagetrennte Feld (Speicherzeit als Unix-Zeit, hexadezimal) durch `*` ersetzen.
4. Zeilen mit LF verbinden, als UTF-8 kodieren, SHA-256 bilden.

Nicht ausgelassen werden unter anderem Software-Version, Gerätename, IP, Bildschirm- und Fensterlayout und der Programmer-Zustand. Ein Wechsel von Version oder Gerät ergibt daher „verändert“.

## 5. Signatur

1. Alle Felder außer `signatur` werden kanonisch serialisiert: JSON ohne Leerraum, Schlüssel jedes Objekts alphabetisch (Unicode-Codepunkte) sortiert, Zeichenketten nach `JSON.stringify`.
2. Diese UTF-8-Bytes werden mit Ed25519 signiert.
3. Signatur und öffentlicher Schlüssel kommen in `signatur`.

Prüfen: `signatur` entfernen, kanonisch serialisieren, mit `public_key` verifizieren; SHA-256 des Showfiles mit `datei.sha256` vergleichen.

`vorversion.siegel_sha256` ist der SHA-256 der kanonischen Serialisierung des vollständigen Vorgänger-Siegels einschließlich `signatur`.

## 6. Schlüssel

Der Schlüssel wird lokal erzeugt. Die Signatur belegt Gleichheit des Schlüsselinhabers, nicht seine Identität. Eine Bindung an Personen ist in 0.1 nicht vorgesehen.

## 7. Geplant (nicht in 0.1)

- Unabhängiger Zeitstempel nach RFC 3161
- Mehrere Dateien bzw. Ordner per Manifest (Hog 4)
- Inhalts-Fingerabdruck für grandMA3, grandMA2, Hog 4, Avolites Titan (nach Doppelspeicher-Tests)
- Rechtefeld im Showfile selbst (Stufe 1) und native Signatur im Pult (Stufe 2), nur mit den Herstellern
