# Änderungsprotokoll

Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/).

## [Unveröffentlicht]

> **Hinweis zum Update:** Der Admin meldet sich künftig mit E-Mail und Passwort an. Die Einrichtung übernimmt dafür die E-Mail der Lizenz; bei bestehenden Installationen hinterlegt der Admin sie einmalig nach dem Update.

### Hinzugefügt
- KI auf einem eigenen Server im Haus: `configure-ai-server` (Linux, Windows) richtet nur den KI-Server ein, `configure --llm-chat-url … --llm-token-file …` bzw. unter macOS `--llm-chat-url`, `--llm-embedding-url`, `--llm-token-file`, `--llm-tls-pin` zeigen den Anwendungsserver darauf. Die TLS-Betriebsart „insecure“ bietet der Installer nicht an.
- Ein Cloud-Anbieter für den Chat wird nicht im Installer, sondern im Admin-Bereich freigegeben (ab Werk gesperrt).
