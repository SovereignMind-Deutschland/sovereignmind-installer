# SovereignMind – Installer

<p align="center"><img src="logo.svg" alt="SovereignMind" width="300"></p>

**On-Premise KI-Assistent für den DACH-Mittelstand.** SovereignMind ist ein DSGVO-konformer
Chat-Assistent über die eigenen Firmendokumente (RAG), der beim Kunden läuft. Standardmäßig bleibt
alles auf dem eigenen Server: Es gibt keine Anbindung an OpenAI, Google oder andere Cloud-KI-APIs.
Sie entscheiden, ob die KI auf diesem Rechner, auf einem eigenen KI-Server im Haus oder, bewusst
und nachvollziehbar, bei einem Cloud-Anbieter läuft (ab Werk gesperrt, Freigabe nur durch einen Admin).

Dieses Repo enthält nur das, was für die Installation gebraucht wird. Der Quellcode ist nicht Teil davon.

**Stand:** SovereignMind wird derzeit ausschließlich als Demo zur Erprobung bereitgestellt. Die Nutzung im Produktivbetrieb ist nicht gestattet.
Ob und wann offizielle Lizenzen angeboten werden, ist offen; ein Anspruch auf den Abschluss einer Lizenz besteht nicht.

Präsentation: die aktuelle Fassung mit 18 Folien liegt auf der Github Page unter `praesentation/`. Themen: Problem, Lösung, Architektur, Funktionen, Assistenten, Schnittstellen, Stimmen, Tech-Stack und Geschäftsmodell).

## Wofür ist das gedacht?

Kanzleien, Personalabteilungen, Gesundheitswesen, Industrie: Überall liegen sensible Dokumente
(Verträge, Handbücher, Akten, Fertigungspläne), die nicht in eine US-Cloud dürfen. Ohne
freigegebene Alternative landen sie oft trotzdem in privaten ChatGPT-Accounts. SovereignMind
ist die selbst gehostete Alternative.

## Funktionen

- **Lokale KI:** Sprachmodell und Embeddings laufen auf der Hardware des Kunden (llama.cpp nativ
  auf dem Rechner, GPU über Vulkan). Das Chat-Modell wird automatisch nach
  verfügbarem VRAM gewählt (NVIDIA, AMD, Intel, sonst CPU) und kann der Admin im Bereich
  „KI-Einstellungen“ wechseln.
- **Chat mit Quellenbelegen:** Fragen in natürlicher Sprache, Antworten mit klickbaren
  Verweisen ins Originaldokument. Antworten in der Sprache der Frage (Deutsch, Englisch).
- **Dokumentenverwaltung:** PDF, DOCX, Tabellen u. a. werden automatisch geparst und
  durchsuchbar gemacht. Kategorien, Duplikaterkennung, Verarbeitungsstatus.
- **Mehrere Nutzer und Rollen:** Admin und Member, eigenes Branding pro Unternehmen.
- **Assistenten und Prompt-Bibliothek:** Assistenten mit Rolle, Persönlichkeit, Avatar und
  eigener Stimme sowie wiederverwendbare Vorlagen für das ganze Team.
- **Anbindung interner Systeme:** HTTP-Schnittstellen (DMS, ERP, Fachdatenbanken) lassen sich
  als Werkzeuge einbinden, die das Modell bei Bedarf selbst aufruft. Fertige Vorlagen für
  HubSpot, Zendesk, Stripe, Notion, Jira Cloud, Hero und Microsoft 365.
- **Antwort-Cache:** Wiederholte Fragen werden schneller beantwortet (Retrieval-Cache, optional Antwort-Cache).
  Berechtigungen und Wissensstand fließen in den Cache ein; der Admin kann ihn leeren oder zurücksetzen.
- **Dateien im Chat:** Dokumente direkt in einer Unterhaltung hochladen, ohne sie dauerhaft
  abzulegen.
- **Sprache:** Vorlesen mit mehreren Stimmen (Ramona, Karlsson, Thorsten), lokal
  verarbeitet (Qwen3-TTS, standardmäßig auf der CPU; die GPU wählt der Admin im Voice-Tab, die Unterstützung wird dann nachgeladen);
  der Admin schaltet es pro Unternehmen frei. Das Diktat ist noch nicht verfügbar.
- **Wissenspakete:** Vorverarbeitete Gesetze und Regelwerke als Pakete, die der Admin
  aus dem Katalog installiert oder als Datei importiert.
- **Themes:** Jeder Nutzer wählt Stil, Hell/Dunkel und Akzentfarbe; das Unternehmen kann eine
  Akzentfarbe vorgeben.
- **Support-Nachrichten:** Nutzer schreiben dem Admin über ein Kontaktformular.
- **Admin-Bereich:** Nutzer, Dokumente, Branding, Lizenz, KI-Einstellungen (Modelle, Assistenten,
  Vorlagen, Sprache), Wissenspakete, Support, Nutzungsstatistik, Logs, Hardware-Dashboard
  (unter Windows auf Wunsch mit Companion-Agent für genaue Host-Werte).

## Architektur in Kürze

```
Web-Oberfläche ──> Backend (Auth, Rollen, Lizenz, Mandanten)
                      ├─ Inferenz (llama.cpp)
                      ├─ Vektordatenbank (Qdrant)
                      ├─ Dokumentenverarbeitung (Docling)
                      ├─ Sprache (Vorlesen)
                      └─ PostgreSQL
```

Alles läuft nach der Installation als Dienst im Hintergrund. Es ist weder Docker noch WSL noch
sonst eine Vorarbeit nötig; llama-server (llama.cpp) und die Modelle liefert der Installer mit.

## Voraussetzungen

- Windows 10 (1809) / 11 / Server 2019+ (x64), Ubuntu / Debian (x64), aktuelle Version, oder macOS 14+ auf Apple Silicon (arm64; neu, nicht signiert)
- Administratorrechte (Windows) bzw. `sudo` (Linux, macOS)
- Linux: volles Bundle ca. 13 GB Download und ca. 26 GB Platz nach der Installation, minimales Bundle ca. 0,9 GB Download (dazu ca. 11 GB Modelle)
- Für gute Antwortzeiten eine GPU mit ausreichend VRAM; ohne GPU läuft alles auf der CPU, deutlich langsamer
- Ein Lizenzschlüssel (Token) und die E-Mail-Adresse, auf die er ausgestellt wurde (vom Anbieter)

## Installation

**Ein Befehl (minimale Variante, die Modelle werden beim Installieren geladen).** Das Skript ermittelt die neueste Version im Release, lädt die Dateien, prüft sie gegen `SHA256SUMS.txt` und startet den Installer. Den Endnutzer-Lizenzvertrag bestätigen Sie im Installer; das Skript stimmt nie für Sie zu. Es lässt sich vorab lesen (Befehl ohne `| iex` bzw. `| sh`).

```powershell
# Windows (PowerShell)
irm https://sovereignmind-deutschland.github.io/sovereignmind-website/install.ps1 | iex
```

```bash
# Linux (Ubuntu / Debian)
curl -fsSL https://sovereignmind-deutschland.github.io/sovereignmind-website/install.sh | sh
```

Optionen für den Installer: Windows `$env:SM_SETUP_ARGS = "/FRONTEND=off"` vor dem Befehl, Linux `SM_BUNDLE_ARGS="--no-frontend"` vor `sh`. `SM_VERSION` wählt eine bestimmte Version. Das Linux-Skript braucht in `/var/tmp` ca. 6 GB frei (`SM_DOWNLOAD_DIR` ändert den Ordner); `| sh -s -- --dry-run` prüft nur.

**macOS (Apple Silicon).** Es gibt keinen Einzeiler; das Archiv ist nicht signiert oder notarisiert. Mit `curl` geladen trägt es kein Quarantäne-Merkmal, Gatekeeper fragt nicht. Die Version aus dem Release einsetzen:

```bash
curl -fLO https://github.com/sovereignmind-deutschland/sovereignmind-installer/releases/download/v<Version>/sovereignmind-<Version>-macos-arm64.tar.gz
curl -fLO https://github.com/sovereignmind-deutschland/sovereignmind-installer/releases/download/v<Version>/SHA256SUMS.txt
grep macos-arm64 SHA256SUMS.txt | shasum -a 256 -c
tar xzf sovereignmind-<Version>-macos-arm64.tar.gz
cd sovereignmind-<Version>-macos-arm64 && bash install.sh
```

Deinstallation: `sudo bash uninstall.sh` im entpackten Ordner (`--purge` löscht auch die Daten). Die macOS-Fassung ist noch nicht vollständig abgenommen.

**Von Hand aus den Release-Dateien.** Windows: `SovereignMind-Setup-Minimal-<Version>.exe` samt `-N.bin`-Teilen herunterladen, die Summen mit `SHA256SUMS.txt` vergleichen (`Get-FileHash`) und die `.exe` als Administrator ausführen.

Linux: eine Datei, ein Befehl. Das Bundle entpackt sich selbst, installiert die Pakete nacheinander und löscht alles
Entpackte am Ende wieder. Eine Release-Datei darf bei GitHub höchstens 2 GiB groß sein, deshalb liegt das Bundle in Teilen
(`sovereignmind-installer-minimal_<Version>_amd64.run.part01` bis `partNN`). Alle Teile und `SHA256SUMS.txt` in einen Ordner laden:

```bash
cat sovereignmind-installer-minimal_<Version>_amd64.run.part* > sovereignmind-installer-minimal_<Version>_amd64.run
sha256sum -c --ignore-missing SHA256SUMS.txt        # jede Zeile muss "OK" sein
sudo bash sovereignmind-installer-minimal_<Version>_amd64.run
```

**Volles Paket (Modelle im Installer, für Rechner ohne Internet, ca. 13 GB).** Es liegt nicht im Release, sondern im Download-Ordner, den die Download-Seite verlinkt. Windows: `SovereignMind-Setup-Full-<Version>.exe` samt `-N.bin`-Teilen. Linux: `sovereignmind-installer-full_<Version>_amd64.run.part01` bis `partNN`, zusammenfügen und mit `sudo bash` starten wie oben.

Platz (Linux): volles Bundle ca. 13 GB Download, 7,7 GB (beim Update 13 GB) vorübergehend unter `/var/tmp`, ca. 26 GB installiert; minimales Bundle ca. 0,9 GB Download, 0,9 GB vorübergehend, dazu ca. 11 GB Modelle. Bei USB-Stick oder
eigenem Download-Server entfällt das Zusammenfügen. Optionen (`--accept-eula`, `--yes`, `--port`, `--no-lan`, `--full-backup` ...):
`bash <datei>.run --help`. Eine frühere Ollama-Installation des Pakets wird beim Update übernommen (Modelle ohne Neu-Download).

Danach ist die Oberfläche unter <http://localhost:5043> (mit eingerichtetem HTTPS-Namen auch unter `https://chat.example.de`) erreichbar. Beim ersten Aufruf führt die App
durch die Einrichtung (Lizenzschlüssel, Unternehmen, Admin-Passwort). Die Aktivierung läuft offline.

Vor der Installation ist der Endnutzer-Lizenzvertrag (EULA) zu bestätigen: Das Windows-Setup zeigt ihn als Lizenzseite,
das Linux-Bundle fragt per debconf (`sovereignmind/accept-eula`). Ohne Zustimmung wird nicht installiert. Automatisierte
Installation: Windows `/VERYSILENT` (gilt als Zustimmung), Linux `sudo bash <datei>.run --accept-eula --yes`.

Prüfsummen stehen in `SHA256SUMS.txt` im Release.

### Demo (ohne Lizenz, 24 Stunden)

Zum Ausprobieren gibt es keinen eigenen Installer: Installiert wird dieselbe Software wie bei der Vollversion; beim ersten Aufruf der Weboberfläche zeigt sie eine
Willkommensseite mit „Einrichten mit Lizenz“ und „Demo starten“. Die Demo läuft ohne Lizenzschlüssel höchstens 24 Stunden
(es zählt die Betriebszeit der Dienste, spätestens 24 Stunden nach dem ersten Start), löscht danach alle Daten (die App steht dann wieder auf der Willkommensseite und
lässt sich neu starten) und ist nur auf dem eigenen Rechner (`http://localhost:5043`) oder unter dem eingerichteten HTTPS-Namen (siehe „HTTPS“) erreichbar; unter jedem anderen Namen lehnt die Software sie ab.
Zugangsdaten: Admin `admin@demo.local` mit Passwort `sovereignmind`, Nutzer `test@sovereignmind.de` mit Passwort `sovereignmind`. Eingeschränkt sind u. a. Nutzerverwaltung (ein Sitzplatz),
Lizenz, Schnittstellen, Dokumentenzahl und -größe (50 / 200 MB); Sicherungen und Recovery-Kit gibt es in der Demo nicht. Mit einem gültigen Lizenzschlüssel schaltet ein Admin
die laufende Demo zur Vollversion frei (Daten übernehmen oder neu beginnen).

Installiert wird dieselbe Software wie oben beschrieben, auch mit dem Einzeiler. Der Endnutzer-Lizenzvertrag (Entwurf) wird in der App vor dem Start der Demo bestätigt.

### KI auf einem eigenen Server (optional)

Die KI (Chat und Embeddings) kann auf einem zweiten Rechner im eigenen Netz laufen. Auf dem KI-Server richtet `configure-ai-server` nur den `llama-server` ein (Bindung an die LAN-Adresse, Zugriffstoken, optional TLS, Firewall-Regel für das Teilnetz), auf dem Anwendungsserver zeigt `configure --llm-chat-url <Adresse> --llm-token-file <Datei>` darauf (Windows: `-Action AiServer` und `-Action SetLlm`, Zertifikat festlegen mit `--llm-tls-pin`). Das Token nie als Argument übergeben. Die frühere Variante `api` gibt es nicht mehr; ältere Werte werden als `minimal` behandelt. Ein Cloud-Anbieter für den Chat wird nicht im Installer, sondern danach im Admin-Bereich unter „Externe KI“ freigegeben; Embeddings bleiben immer lokal.

### HTTPS

Der Installer bringt Caddy als HTTPS-Proxy mit (Windows: Setup-Seite „HTTPS“, Dienst `SovereignMindProxy`; Linux: Dienst `sovereignmind-proxy`, Einrichtung mit
`sudo sovereignmind https chat.example.de <modus>`). Chat (`chat.`) und Admin-Bereich (`admin.`) sind zwei getrennte Apps mit eigenem Namen hinter demselben Backend; die Demo startet auch dort.
Für andere Geräte muss der LAN-Zugriff an sein (`sovereignmind lan on`).

| Modus | Zertifikat | Hinweis |
| --- | --- | --- |
| `internal` (Standard) | interne CA | Root-Zertifikat einmalig je Gerät installieren, sonst Browserwarnung |
| `acme-http` | Let's Encrypt (HTTP-01) | öffentlicher Name, Port 80 aus dem Internet |
| `acme-dns` | Let's Encrypt (DNS-01) | eigene Domain, API-Schlüssel des DNS-Anbieters |
| `wildcard` | mitgeliefertes Wildcard-Zertifikat | keine Browserwarnung; wird erst mit gültiger Lizenz aktiv, bis dahin `internal`; Namen per Hosts-Zeile oder Router-DNS |

## Lizenzen

Die Setup-Seite „Lizenzhinweise“ und das Paket nennen alle Drittkomponenten. Qwen3-TTS (Apache License 2.0) liegt mit
Volltext und NOTICE im Installationsordner unter `licenses`. Die mitgelieferten Avatare sind KI-generierte Gesichter
(als „KI-generiert“ gekennzeichnet) und CC0-Illustrationen; es sind keine Bilder echter Personen.

## Bedienung nach der Installation

Windows: Die Tray-App „SovereignMind Control“ zeigt den Status, startet und stoppt die Dienste und öffnet die Weboberfläche.

Linux: Das Kommando `sovereignmind` (kein root nötig für `open`, `url`, `status`; die übrigen Befehle rufen selbst `sudo` auf):

| Befehl | Wirkung |
| --- | --- |
| `sovereignmind open` | Weboberfläche im Browser öffnen |
| `sovereignmind status` | Version, Adressen, Gesundheit, Dienste, Autostart, KI-Server, Ordner |
| `sovereignmind url` | Adresse lokal und im Netzwerk |
| `sovereignmind start` / `stop` | alle Dienste starten bzw. stoppen |
| `sovereignmind restart [backend]` | alle Dienste oder nur das Backend neu starten |
| `sovereignmind autostart on\|off` | Start beim Hochfahren ein/aus |
| `sovereignmind logs [dienst] [--once]` | Protokoll (backend, postgres, qdrant, ingestion, voice, llm-chat, llm-embed) |
| `sovereignmind lan on\|off [IP]` | Zugriff aus dem Netzwerk ein/aus |
| `sovereignmind https NAME [MODUS]` | HTTPS-Name und Zertifikatsmodus einrichten, `https off` schaltet ab |
| `sovereignmind backup` | Sicherung jetzt starten |

Der Installer selbst (Windows-Setup, `.run`/`.deb`/`.rpm`) und das Kommando `sovereignmind` sind auf Deutsch; die Oberflächensprache der Weboberfläche (Deutsch, Englisch) wählt jedes Mitglied im Profil.

Beispielausgabe von `sovereignmind status`:

```text
SovereignMind 2026.11.16.1917   ● läuft

Weboberfläche:           http://localhost:5043
Im Netzwerk:             http://192.168.0.42:5043
Gesundheit:              antwortet

Dienste:
  Datenbank (PostgreSQL)        ● aktiv
  Vektordatenbank (Qdrant)      ● aktiv
  Dokumentenimport              ● aktiv
  Sprache                       ● aktiv
  KI-Server Chat                ● aktiv
  KI-Server Embeddings          ● aktiv
  Backend und Weboberfläche     ● aktiv

Autostart:               an
KI-Server:               llama.cpp b12191, GPU (Vulkan): NVIDIA GeForce RTX 5070 Laptop GPU
Nächste Sicherung:       Tue 2026-10-20

Programme:               /opt/sovereignmind
Daten:                   /var/lib/sovereignmind
Konfiguration:           /etc/sovereignmind
Logs:                    sovereignmind logs   (oder journalctl -u 'sovereignmind-*')
```

## Betrieb

Update (neues Bundle bzw. neues Setup ausführen, Daten und Lizenz bleiben erhalten), Sicherung, Wiederherstellung
(Recovery-Kit) und Deinstallation beschreibt das Betreiber-Handbuch, das mit dem Anbieter-Support ausgeliefert wird.
Linux entfernen: `sudo apt remove sovereignmind` (mit Daten: `sudo apt purge sovereignmind`).
