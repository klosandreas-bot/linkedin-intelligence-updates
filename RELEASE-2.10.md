# LinkedIn Intelligence V2.10.0 – 10.12.2026

Mehrere frei konfigurierbare Websites, getrennte lokale Google- und Bing-Statistik; Google Search Analytics (API/XLSX), Bing Traffic/Query (API), lokale LIVE-JSON-Zähler, Portfolio, SEO-Prüfkandidaten, Datenstände und Reichweitendiagnose.

Periodische Website- und LinkedIn-DMA-Abrufe sowie dedizierter Excel-Eingangsordner sind im Dashboard aktivierbar, standardmäßig deaktiviert und nur bei laufender Anwendung aktiv. Keine automatischen Veröffentlichungen. Neue Creator Analytics-Berechtigungen sind nicht implementiert.

Jeder Nutzer autorisiert seine eigenen APIs. Google Login optional mit google-auth-oauthlib, Google-XLSX optional mit openpyxl. Bei Bing eigener API-Key; ausschließlich lesende Methoden. Google-Refresh-Zugangsdaten liegen lokal im Benutzerbereich, nicht verschlüsselt. Bestehende LinkedIn-Daten und Konfiguration bleiben unverändert. Website-Daten liegen getrennt im lokalen Benutzerbereich.

Teststand: 16 Originaltests, 11 Erweiterungstests, HTTP-Test mit drei Website-Profilen, Signatur- und Installations-/Rollbacktest mit Originalupdater bestanden. V2.4-Updater akzeptiert beide signierten Archive. Live-API- und Windows-Tests stehen aus.

## Rollback

V2.9.6 ist mit Originalarchiv, Manifest und Signatur auf dem Branch rollback/v2.9.6 gesichert. Eine separat signierte Rückfallversion 2.10.1 liegt unter rollback/2.10.1/. Sie enthält den Programmcode der V2.9.6. Sie ist NICHT aktiv.

Nur bei Rückfallfreigabe: das Rückfallarchiv unverändert in das Repository-Hauptverzeichnis übernehmen und das zugehörige latest.json sowie latest.sig gemeinsam in einem Commit aktivieren. V2.10.1 ist höher als 2.10.0, daher greift der automatische Updater. Die nächste neue Funktionsversion muss dann mindestens 2.10.2 sein. Nutzerdateien bleiben erhalten. Keine privaten Signaturschlüssel oder Nutzerdaten im Repository.
