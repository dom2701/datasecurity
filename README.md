# Secure Medical Data Gateway (SMG)

Das **Secure Medical Data Gateway (SMG)** ist ein hochsicheres, Python-basiertes Backend-System für medizinische Versorgungszentren. Es fungiert als zentrale Schnittstelle (Gateway) zur Verwaltung und Bereitstellung sensibler Patientendaten und setzt das **Least-Privilege-Prinzip** strikt um.

## Kernfunktionen

* **Rollenbasierte Zugriffskontrolle (RBAC):** Dynamische Filterung und Aufbereitung von Daten je nach Nutzerrolle (`Arzt`, `Patient`, `Abrechnung`, `Sanitäter`).
* **Sicheres Identitäts- & Session-Management:** Passwort-Hashing im Frontend & Backend (Salted bcrypt/Argon2) sowie zustandslose Sitzungsverwaltung via Redis.
* **Security at Rest:** Feld-Level-Verschlüsselung sensibler medizinischer Daten (Diagnosen) mittels AES-256 (`cryptography.fernet`).
* **Datenintegrität:** Schutz vor unbemerktem Manipulieren von Datensätzen in der Datenbank durch HMAC-Prüfsummen.
* **Break-Glass-Protokoll & Audit-Logging:** Notfallzugriff für Sanitäter mit zwingender Begründung, militärischem Logging in ein manipulationssicheres "Append-Only"-Log (`audit_trail.log`) und kryptografischer Versiegelung der Log-Einträge.

## Technologie-Stack

* **Backend-Framework:** Python / [FastAPI](https://fastapi.tiangolo.com/) (Hohe Performance, Async, OpenAPI)
* **Datenbank:** MariaDB (Persistenz für Nutzer, Rollen und Patientendaten)
* **In-Memory-Datastore:** Redis (Session-Management & Caching)
* **Sicherheit & Kryptographie:** `cryptography` (AES-256 Fernet, HMAC), Hashing-Bibliotheken (bcrypt/Argon2)

## Projektstruktur & Dokumentation

Weitere Informationen zur Architektur, Schutzbedarfsanalyse und dem Sicherheitskonzept finden Sie in der detaillierten Dokumentation:

* [Anforderungsdokument (Programmierung & Architektur)](Anforderungsdokument.md)
* [Architekturdiagramm & Datenfluss](documentation/Architekturdiagramm.md)
* [Ursprünglicher Programmentwurf (Aufgabenstellung)](Programmentwurf.md)

## Setup & Ausführung

*(Hinweis: Die genauen Start-Befehle können je nach finalem Deployment-Setup leicht abweichen. Das Projekt enthält eine `docker-compose.yml` für die Containerisierung.)*

### Lokale Entwicklung (mit Docker Compose)

1. Repository klonen und in das Projektverzeichnis wechseln:
   ```bash
   git clone https://github.com/dom2701/datasecurity.git
   cd datasecurity
   ```
2. Umgebungsvariablen konfigurieren:
   * .env Datei kopieren und anpassen
3. Docker-Container (Backend, MariaDB, Redis) starten:
   ```bash
   docker-compose up --build
   ```
4. Die API-Dokumentation (Swagger UI) ist nach dem Start standardmäßig unter `http://localhost:8000/docs` erreichbar.

### Rollen und Test-Daten

Das System wird bei der Initialisierung mit mindestens 4 Testnutzern ausgestattet, um die verschiedenen Berechtigungsstufen zu evaluieren:
* `Patient`: Darf nur die eigenen Daten komplett einsehen.
* `Arzt`: Darf alle Patientendaten im Klartext einsehen.
* `Abrechnung`: Sieht nur finanzielle und demografische Daten (Diagnosen sind als `[HIDDEN]` maskiert).
* `Sanitäter`: Standardmäßig kein Zugriff. Datenfreigabe nur über das dokumentierte *Break-Glass-Protokoll*.
