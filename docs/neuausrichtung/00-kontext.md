# Neuausrichtung zur gehosteten SaaS: Kontextsammlung

Stand: 27.11.2026. Dieses Dokument sammelt den Kontext, bevor geplant und programmiert wird.
Es ist die Grundlage für die nächsten Schritte mit Antigravity und Claude. **In dieser Phase
wird kein Code geändert.**

## 1. Entscheidungen vom 27.11.2026 (Kristian)

| Thema | Entscheidung |
|---|---|
| Betrieb | Die Suite wird **gehostet** (SaaS). Self-Hosting ist nicht mehr der Hauptweg |
| Ansatz | Die SaaS wird **neu gedacht**. Der heutige Code ist Ausgangsbasis, kein Korsett |
| Oberfläche | Die schlanke Oberfläche mit fünf Menüpunkten ist **nicht** gesetzt. Informationsarchitektur und Design werden neu entworfen |
| Regelwerke | Vorerst nur **ISO 27001, DSGVO, NIS2 und EU AI Act**. Nicht aufgenommen werden ISO 9001, SOC 2 und das Schweizer DSG |
| Funktionsumfang | Funktionen aus einer gesehenen Produktdemo (Compliance-Plattform), die der Suite fehlen, kommen hinzu (Abschnitt 4) |
| Umgang mit der Demo | Übernommen wird der Funktionsumfang, nicht die Umsetzung: eigene Texte, eigene Vorlagen, eigene Referenzcodes, eigene Kursnamen, eigenes Design. Nichts wird kopiert |
| Phishing-Simulation | Wird über einen Anbieter **angebunden**, nicht selbst gebaut |
| Schulungsinhalte | **KI erstellt Entwürfe**, Kristian prüft und gibt frei |
| Integrationen | Zuerst je Thema die wichtigste, zum Testen (Abschnitt 5) |
| Werkzeuge | Entwicklung künftig über Google Antigravity mit Claude. GitHub bleibt die maßgebliche Quelle |

## 2. Zielbild in einem Absatz

Eine gehostete Compliance-Plattform für ISO 27001, DSGVO, NIS2 und den EU AI Act. Kunden
arbeiten in strikt getrennten Mandanten. Eine eigene Demo-Umgebung mit zurücksetzbaren Daten
dient der Vorführung. Eine getrennte Management-Instanz zeigt dem Betreiber Kunden, Status,
Lizenzen, Versionen und Nutzung. Zugriff von dort auf Kundendaten gibt es nur ausdrücklich
freigegeben und protokolliert. Integrationen sammeln Nachweise automatisch, KI erstellt
Entwürfe, die ein Mensch freigibt.

## 3. Bestand: was trägt, was neu gedacht wird

Grundlage: `CLAUDE.md`, `docs/architecture/`, `docs/deployment.md`, `docs/offene-punkte.md`,
Schema unter `packages/db/src/schema/` (gelesen am 27.11.2026).

**Trägt und sollte erhalten bleiben**
- Mandantentrennung in PostgreSQL per Row-Level-Security, App-Rolle ohne `BYPASSRLS`,
  `withTenant()` für jede Abfrage
- Globaler Normenkatalog mit Crosswalk; eine Maßnahme bedient mehrere Regelwerke
- RBAC mit Vier-Augen-Prinzip in Service und DB-Triggern, unveränderliches Audit-Log
- Fachlogik, die geprüft statt nur gespeichert wird: SoA als Abfrage, BIA-Prüfungen,
  Art.-30-Verzeichnis, DSFA, KI-Register mit abgeleiteter Risikoklasse, NIS2-Meldefristen
- Nachweisablage je Mandant mit SHA-256, Audit-Paket als ZIP, CSV ohne Formel-Injection
- Tests (46 Testdateien), CI auf GitHub

**Fehlt für das Zielbild**
- Management-Instanz: Rolle `platform_admin` und Rechte `platform.*` sind angelegt, es gibt
  aber keine API und keine Oberfläche. Heute läge sie in derselben App und Benutzertabelle
- Mandanten automatisch anlegen, sperren, exportieren, löschen; Lizenzen und Abrechnung
- Demo als eigene Umgebung mit automatischem Zurücksetzen (heute ein Mandant mit
  veröffentlichtem Passwort, ohne Reset)
- Sicherung und Wiederherstellung je Mandant (heute nur die ganze Datenbank)
- Integrationsrahmen (Verbindungen, Abgleich, automatische Prüfungen je Control)
- KI-Funktionen im Produkt
- Getrennte Umgebungen Entwicklung, Demo, Produktion; Monitoring (noch nicht geprüft)

**Widersprüche, die aufgelöst werden müssen**
- `CLAUDE.md` nennt oben „optimiert für Azure“, die freigegebene Entscheidung lautet
  „PostgreSQL selbst betrieben, kein Cloud-Dienst“
- Lebenslauf und Website nennen die Suite „Open Source“; die Lizenz ist PolyForm Internal Use
- IT-Grundschutz ist voll eingebaut, gehört aber nicht zu den vier gewählten Regelwerken
- `CLAUDE.md` ist zum Teil Änderungsprotokoll und sehr lang; Antigravity liest sie nicht
  (Abschnitt 6)

## 4. Funktionsumfang: was aus der Demo hinzukommt

In eigenen Worten beschrieben. Abgleich mit dem Repository vom 27.11.2026.

| Nr. | Funktion | Heute in der Suite |
|---|---|---|
| F1 | **Integrationen** mit automatischen Prüfungen je Control (Ergebnis bestanden oder nicht bestanden, Nachweis automatisch) | fehlt |
| F2 | **Phishing-Simulation** über einen angebundenen Anbieter, Ergebnisse je Kampagne im ISMS | fehlt |
| F3 | **Hinweisgeber-Meldeportal** (HinSchG), anonym, mit Zugangsschlüssel je Meldung | fehlt |
| F4 | **Schulungskatalog** mit Kursinhalten, Zertifikat, jährlicher Wiederholung, Erinnerungen; Inhalte als KI-Entwurf mit Freigabe | fehlt; heute nur Zuweisung und Abschluss |
| F5 | **Dokumentvorlagen** für Richtlinien und Verfahren, Branding je Mandant, Veröffentlichen, Lesebestätigung als Nachweis | teilweise; Lesebestätigung vorhanden |
| F6 | **Dienstleister-Modul** mit Bewertung, AVV und Nachweisen | fehlt; heute Asset-Kategorie |
| F7 | **Rechtsregister** (Gesetze und Pflichten, die für den Mandanten gelten) | fehlt |
| F8 | **Risikokatalog** mit vorgefertigten Szenarien (Bedrohung, Schwachstelle) | nur Titelvorschläge |
| F9 | **Geführte Einrichtung** je Regelwerk: Schritt für Schritt mit Sprung zur Stelle | teilweise; Gap-Analyse und erste Schritte vorhanden |
| F10 | **Mitarbeiterportal**: meine Dokumente, meine Schulungen, meine Aufgaben | teilweise („Mein Bereich“) |
| F11 | **API-Schlüssel** für Kunden (nur lesend) | fehlt |
| F12 | **Geräte-Compliance** (Bildschirmsperre, Virenschutz, Verschlüsselung) | fehlt; Vorschlag: über MDM anbinden statt eigenem Agenten |
| F13 | **Fragebogen-Audits** (z. B. Abteilungsaudits Datenschutz, KI-Risikoanalyse je System) | teilweise; Audits nach 9.2 vorhanden |

Wo die Suite heute schon weiter ist, bleibt das erhalten: SoA-Freigabe mit
Versionsverlauf, Projektplan bis zur Zertifizierung, Audit-Paket, Management-Review,
BIA, NIS2-Cockpit.

## 5. Integrationen zum Testen (Vorschlag, je Thema eine)

| Thema | Vorschlag | Was sie liefert |
|---|---|---|
| Quellcode | GitHub | Branch-Schutz, Reviews, Dependabot, Mitglieder (nur lesend) |
| Cloud | AWS (lesende IAM-Rolle) | Konfiguration, z. B. öffentliche Buckets, MFA, Logging |
| Identität | Microsoft Entra ID / Microsoft 365 | Benutzer, MFA-Status, Ein- und Austritte |
| Personal | Personio | Beschäftigte, Abteilungen, Status für Einladen und Sperren |
| Geräte | Microsoft Intune | Gerätezustand statt eigenem Agenten |
| Phishing | Anbieter offen (Abschnitt 7) | Kampagnen und Klickraten |
| KI | Anbieter offen (Abschnitt 7) | Entwürfe für Schulungen, Richtlinien, Risikoszenarien |

Jede Integration braucht ein Testkonto beim Anbieter. Alle Integrationen lesen nur.

## 6. Antigravity und Claude: was das Repo dafür braucht

Antigravity liest Regeln aus `AGENTS.md`, `GEMINI.md` oder `.agents/rules/*.md` im
Arbeitsbereich, **nicht** aus `CLAUDE.md` (Quelle: antigravity.google/docs/rules, abgerufen
27.11.2026). Damit beide Werkzeuge dieselben Regeln sehen:

- `AGENTS.md` wird die gemeinsame, kurze Regeldatei (Ziel, Stack, harte Regeln, Befehle)
- `CLAUDE.md` verweist darauf und enthält nur Claude-spezifisches
- Die langen Begründungen aus `CLAUDE.md` wandern als Architekturentscheidungen (ADRs)
  nach `docs/architecture/decisions/`
- `main` wird geschützt: Änderungen nur per Pull Request mit grüner CI

## 7. Offene Fragen

1. Zielkunden und Größe; sollen Berater mehrere Kundenmandanten verwalten können?
2. Geschäftsmodell: Preise, Pakete, Testphase, Abrechnung
3. Isolation: gemeinsame Datenbank mit RLS für alle, mit Option auf eigene Installation?
4. Hosting-Anbieter und Datenstandort (Deutschland oder EU)
5. Zeit und Betriebsbudget, Betrieb allein oder mit Partner
6. IT-Grundschutz: ausblenden oder entfernen?
7. Self-Hosting weiter anbieten oder einstellen?
8. Phishing-Anbieter
9. KI-Anbieter und Ort der Datenverarbeitung
10. Sprachen der Oberfläche: nur Deutsch oder Deutsch und Englisch?
11. Produktname und Domain
12. Lizenz: PolyForm Internal Use beibehalten? „Open Source“ in Lebenslauf und Website korrigieren

## 8. Plan bis zum Programmierstart

| Phase | Inhalt | Ergebnis |
|---|---|---|
| 0 | Kontext sammeln (dieses Dokument), offene Fragen klären, Antigravity verbinden | beantwortete Fragen, `AGENTS.md` |
| 1 | Produktziel, Zielgruppen, Funktionsumfang, Nicht-Ziele | Produktbeschreibung |
| 2 | Architektur: Mandanten und Isolation, Management-Instanz, Demo-Umgebung, Identität, Hosting, Integrationsrahmen, KI | ADRs |
| 3 | Informationsarchitektur und Designsystem neu | Klickdummy |
| 4 | Priorisierter Umsetzungsplan in kleinen, testbaren Schritten | Aufgabenliste |
| 5 | Umsetzung mit Antigravity und Claude | erst nach Freigabe |
