# NEXUS – Quellcode zur Einsicht (24.12.2026)

Die ZIP-Archive enthalten den unveränderten technischen Stand der Testversionen,
ergänzt um aktualisierte Dokumentation. Keine echten Gesprächsdaten, privaten
K19-Unterlagen, Zugangsschlüssel, Datenbanken oder FreeJarvis-Quellcode enthalten.
Ein Muster-Scan auf verbreitete Schlüssel, E-Mail-Adressen und lokale Benutzerpfade
zeigte keine Treffer. Dies ist keine Garantie für eine vollständige Sicherheitsprüfung.

| Paket | Erneute automatisierte Prüfung (Linux, Python 3.12.16) |
| --- | --- |
| [Memory Hub v0.1.2](NEXUS_Memory_Hub_v0.1.2_SourceReview.zip) | 55/55 (4,147 s) |
| [FreeJarvis-Testwissen-Adapter v0.1.0](NEXUS_Jarvis_Testwissen_v0.1.0_SourceReview.zip) | 9/9 (0,560 s) |

[SHA-256-Prüfsummen](SHA256SUMS.txt) ermöglichen die Überprüfung der ZIP-Dateien.
Die Adaptertests verwenden die veröffentlichten FreeJarvis-Module von Max Kröner
als separate Testabhängigkeit, nicht als Inhalt des Archivs.

Auf Windows dokumentierte Bastian 55/55 Hub-Tests sowie den lokalen Werkzeugaufruf.
Die Modellantwort ordnete eine Datensatz-ID falsch zu: Beide Sensorwerte gehören
zum ersten Eintrag; der zweite erläutert die fehlende Evidenz für einen Defekt.
Weitere Überprüfung ist erforderlich. Keine realen K19-Messwerte, keine
Produktivfreigabe und keine Cloud-Anbindung.

Die Projektidee, Leitung und praktischen Windows-Tests stammen von Bastian
Mitterlehner; Ausgangsprototyp des Hubs laut übergebener Doku von Claude/Anthropic,
Weiterentwicklung und Adapter von ChatGPT/OpenAI GPT-6.2.
FreeJarvis ist das eigenständige Projekt von Max Kröner.

**Lizenzstatus:** Quellcode öffentlich zur Einsicht und fachlichen Prüfung.
Eine allgemeine Lizenz zur Nutzung, Änderung oder Weiterverteilung bleibt
ausstehend. Die nach Gesetz oder GitHub-Nutzungsbedingungen geltenden Rechte
bleiben unberührt. Keine Open-Source-Lizenz festgelegt; keine Rechte an FreeJarvis
erteilt. Siehe LICENSE_STATUS.md in beiden Archiven.
