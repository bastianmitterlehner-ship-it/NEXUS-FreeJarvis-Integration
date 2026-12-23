# NEXUS – FreeJarvis Integration

Ein unabhängiges, nichtkommerzielles Forschungs- und Hobbyprojekt für ein lokales KI-System mit gemeinsamem, nachvollziehbarem Wissensspeicher.

## Quellcode zur Einsicht – 24.12.2026

| Paket | Erneute automatisierte Prüfung unter Linux |
| --- | --- |
| [NEXUS Memory Hub v0.1.2 – Quellcode und Testpaket](NEXUS_Memory_Hub_v0.1.2_SourceReview.zip) | 55/55 bestanden |
| [NEXUS Testwissen v0.1.0 – eigenständiger FreeJarvis-Adapter](NEXUS_Jarvis_Testwissen_v0.1.0_SourceReview.zip) | 9/9 bestanden |

[Prüfergebnisse, Herkunft und Lizenzstatus](QUELLCODE-PRUEFUNG.md) · [SHA-256-Prüfsummen](SHA256SUMS.txt). Die Archive enthalten die unveränderten technischen Testversionen mit aktualisierten Anleitungen. Kein FreeJarvis-Quellcode, keine privaten Wissensdaten.

**Lizenz noch nicht festgelegt.** Öffentlich zur Einsicht und fachlichen Prüfung; keine allgemeine Nutzungs- oder Weiterverteilungslizenz, soweit Rechte nicht bereits nach Gesetz oder GitHub-Nutzungsbedingungen gelten. Kein Produktivbetrieb.

## Die Idee und ihre Entstehung

Bastian Mitterlehner ([@bastianmitterlehner-ship-it](https://github.com/bastianmitterlehner-ship-it)) ist Initiator und Ideengeber von NEXUS. Seine Vision: Mehrere KI-Systeme sollen gemeinsam arbeiten, Wissen über einzelne Gespräche hinaus nutzen, Quellen nachvollziehen und Ergebnisse kritisch überprüfen können – unter menschlicher Kontrolle.

**KI-gestützte technische Umsetzung:** ChatGPT (OpenAI) entwickelte im gemeinsamen Arbeitsprozess wesentliche Teile der technischen Umsetzung, der Testpakete, der Weiterentwicklung des Memory Hub und den FreeJarvis-Wissensadapter. Bastian gab die Richtung und Anforderungen vor, traf Freigabeentscheidungen, richtete die Komponenten an seinem Windows-PC ein und führte die praktischen Tests aus. Der frühe Memory-Hub-Prototyp und Architekturentwurf entstanden mit Claude (Anthropic). Die Beiträge werden getrennt dokumentiert, statt die Arbeit anderer als eigene auszugeben.

> **Ein ausdrückliches Dankeschön an Max Kröner (irgendwasmitIT)** für [Project FreeJarvis V3 Ultra](https://github.com/Max902507/FreeJarvis-V3-Ultra). Seine Arbeit stellt die Benutzeroberfläche und Agentenfunktionen bereit, auf deren Grundlage wir die Integration erproben. Dieses Repository ist ein unabhängiges Projekt; es ist kein offizielles FreeJarvis-Repository und behauptet keine Zusammenarbeit mit seinem Autor.

## Was NEXUS erreichen soll

- Gemeinsamen lokalen Wissensabruf für unterschiedliche KI-Agenten ermöglichen.
- Originale, abgeleitete Aussagen, Hypothesen und Prüfergebnisse unterscheiden.
- Quellen, beteiligte Modelle und menschliche Entscheidungen nachvollziehbar halten.
- Berechtigungen beschränken und automatische Aktionen kontrollieren.
- FreeJarvis als Benutzeroberfläche nutzen, während NEXUS Memory Hub eigenständig bleibt.

## Aktuelle Architektur

```mermaid
flowchart TD
    U[Menschliche Projektleitung] --> J[FreeJarvis 3.1.1]
    J --> A[NEXUS-Test · Gemma3 4B]
    J --> V[NEXUS-Verification · Qwen3 8B]
    J --> W[NEXUS-Wissen · Qwen3 8B]
    W --> P[NEXUS Testwissen Adapter v0.1.0]
    P -->|Lokale API · Reader · nur TEST| M[NEXUS Memory Hub v0.1.2]
    M --> D[(SQLite · Volltextsuche)]
    M --> T[Originaldatentresor · Integritätsprüfung]
    M --> L[Herkunft · Audit-Protokoll]
```

Der Wissenszugriff ist bisher nur für NEXUS-Wissen und künstliche Testdaten eingerichtet. Eigenständige Forschungsdaten sowie die Anbindung weiterer Agenten sind nicht Teil dieses Tests.

## Entwicklungsstand

Stand der praktischen Tests: 23. Dezember 2026 (Europe/Berlin).

| Komponente | Nachgewiesener Stand |
| --- | --- |
| FreeJarvis | Version 3.1.1, lokal auf Windows 11 |
| Ollama | Gemma3:4B und Qwen3:8B; lokale Inferenz |
| Memory Hub v0.1.0 | 29 automatisierte Tests im frühen Prototyp |
| Memory Hub v0.1.1 | 38 von 38 Tests unter Windows bestanden |
| Memory Hub v0.1.2 | 55 von 55 unter Windows bestanden (5,443 Sekunden) |
| Berechtigungen | Projektbezogener Test-Lesezugang ohne Admin-Rechte für den KI-Agenten |
| Wissensadapter v0.1.0 | Werkzeug `nexus_testwissen_suchen` innerhalb FreeJarvis erfolgreich aufgerufen |
| Quellenzuordnung | Verbesserungsbedürftig: eine Temperatur wurde dem falschen Datensatz zugeordnet |
| Echte Forschungsdaten und externe KI-Anbieter | Noch nicht in den integrierten Test einbezogen |

Die Testläufe dokumentieren die geprüften Funktionen. Sie stellen keine umfassende Sicherheitszertifizierung oder wissenschaftliche Bestätigung von Forschungsannahmen dar.

## Meilenstein: Erster Wissensabruf

Beim Auftrag NEXUS-WISSEN-001 rief der lokale Agent über den Adapter zwei synthetische Datensätze ab. Die angegebenen Temperaturen betrugen 20 °C und 25 °C am selben Messort zur selben Messzeit. Ein Defekt eines bestimmten Sensors war damit nicht bewiesen. Der Agent kennzeichnete die Testdaten als künstlich, ordnete aber eine der Temperaturen der falschen Quellen-ID zu. Dieser Fehler ist der nächste Ansatzpunkt unserer Entwicklung.

## Nächste Schritte

- [x] Lokale KI-Modelle und FreeJarvis einrichten.
- [x] Memory Hub mit Import, Suche, Provenienz und Integritätsprüfung erproben.
- [x] Projektbezogene Leseberechtigung und lokalen Wissensadapter testen.
- [x] Ersten Wissensabruf direkt aus einem FreeJarvis-Agenten ausführen.
- [ ] Quellen-IDs unverändert und datensatzbezogen wiedergeben lassen.
- [ ] Integrierte Negativtests (keine Treffer, verweigerte Zugriffe, veränderte Daten).
- [ ] Reproduzierbare lokale Installation und Dokumentation.
- [x] Eigene Testkomponenten zur öffentlichen Quellcode-Einsicht bereitstellen.
- [ ] Eigene Softwarelizenz nach Prüfung festlegen.
- [ ] Weitere Agenten und externe KI-Systeme kontrolliert anbinden.
- [ ] Eigenständige NEXUS-Agentensteuerung und menschliche Freigaben erweitern.

## Datenschutz und Veröffentlichung

Dieses öffentliche Repository enthält Projektdokumentation und die geprüften Quellcodepakete. Private K19-Forschungsdaten, Gesprächsexporte, produktive Datenbanken, Tresor-Dateien, Schlüssel und lokale Konfigurationen bleiben außerhalb des Repositories.

## Urheberschaft und Lizenzhinweise

- Projektidee, Anforderungen, Auswahl, Freigaben und praktische Windows-Tests: Bastian Mitterlehner.
- KI-gestützte Entwicklung, Überarbeitung, Integration und Dokumentation: ChatGPT (OpenAI); frühe Memory-Hub-Architektur und Prototyp mit Claude (Anthropic).
- FreeJarvis: Max Kröner (irgendwasmitIT), [Originalprojekt](https://github.com/Max902507/FreeJarvis-V3-Ultra).
- FreeJarvis steht unter der [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Siehe auch [Originallizenz v3.1.1](https://github.com/Max902507/FreeJarvis-V3-Ultra/blob/v3.1.1/LICENSE).

Required Notice: Copyright 2026 Max Kröner (irgendwasmitIT)

Dieses Repository enthält keinen FreeJarvis-Quellcode. Die Lizenz des Originals wird nicht geändert. Für die eigenen Beiträge wurde noch keine separate Softwarelizenz ausgewählt. Die Quellcodepakete werden zur Einsicht bereitgestellt; eine weitergehende Lizenzfreigabe bleibt einer gesonderten Entscheidung vorbehalten.
