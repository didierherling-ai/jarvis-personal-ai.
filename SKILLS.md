# JARVIS Personal AI Assistant 2.2

## Systemfunktionen
- Lokale Skill-Engine mit eingebauten und benutzerdefinierten Skills
- Aufgaben, Notizen, Projekte und lokale Fundstückverwaltung
- Wissensbibliothek mit Quellenangaben, Vertrauensstatus und Wiederholungsplanung
- Research Agent mit auf Knopfdruck gestarteter Suche über öffentliche GitHub-, Wikipedia- und Crossref-Schnittstellen
- Quellenvergleich anhand von Herkunft, Datum, Quellenart und textlicher Themenüberschneidung
- Lernaufgaben aus Rechercheergebnissen
- Sicherer Skill-Generator: erstellt strukturierte Arbeitsanweisungen, führt keinen generierten Code aus
- JSON-Export und -Import; lokale Speicherung im Browser

## Recherchequalität
- Suchtreffer sind Fundstellen, keine verifizierten Tatsachen.
- Wikipedia dient als Einstieg und darf nicht alleiniger Beleg sein.
- Crossref liefert Publikationsmetadaten; Volltextzugriff ist nicht garantiert.
- GitHub-Metadaten (z. B. Aktualisierung, Lizenz, Stars) müssen vor Nutzung im Original geprüft werden.
- Ähnlichkeit von Suchtexten ist kein Beweis für Übereinstimmung oder Wahrheit.
- Für wichtige Aussagen Originalquellen, Veröffentlichungsdatum, Methodik und Interessenkonflikte prüfen.
- Recherche startet nur nach Nutzereingabe bei geöffneter App; keine Hintergrundüberwachung.

## Datenschutz und Sicherheit
- Daten bleiben grundsätzlich im lokalen Browser-Speicher dieses Geräts.
- Regelmäßig JSON-Backup exportieren; Browserdaten-Löschung kann lokale Daten entfernen.
- Rechercheanfragen werden an die jeweiligen öffentlichen Dienste übermittelt.
- Keine Kontozugriffe, Käufe, Posts, Nachrichten, Registrierungen oder Finanztransaktionen.
- Keine Ausführung beliebigen Codes aus Suchergebnissen oder generierten Skills.
- Keine automatische Installation fremder Apps.

## Kosten und Voraussetzungen
- Keine API-Schlüssel, Kreditkarte oder bezahlten Dienste für die eingebauten Rechercheabfragen vorgesehen.
- Internetverbindung für Research Agent und GitHub-Suche erforderlich.
- Öffentliche APIs können Limits, Ausfälle oder Änderungen haben.
- Die lokale Skill-Engine ist kein vollwertiges GPT-Modell und trainiert kein Sprachmodell.
- PWA-Betrieb über HTTPS empfohlen.
