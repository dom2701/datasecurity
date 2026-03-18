# Anforderungsdokument: Secure Medical Data Gateway (SMG)

## 1. Einleitung
Dieses Dokument beschreibt die funktionalen, nicht-funktionalen und technischen Anforderungen für die Entwicklung des "Secure Medical Data Gateways" (SMG), eines Backend-Systems für ein medizinisches Versorgungszentrum. Ziel des Systems ist es, den Zugriff auf sensible Patientendaten strikt nach dem **Least-Privilege-Prinzip** zu regulieren und jede kritische Aktion revisionssicher zu protokollieren.

## 2. Technischer Stack & Architektur
Das Projekt nutzt eine moderne, skalierbare und sichere Architektur:
*   **Backend-Framework:** Ein "State of the Art" Python-Framework (Empfehlung: **FastAPI**, aufgrund seiner hohen Performance, asynchronen Natur und der automatischen Validierung/Dokumentation).
*   **Datenbank:** **MariaDB** für die relationale und persistente Speicherung der Nutzer- und Patientendaten (ersetzt die im Entwurf genannte SQLite/JSON-Lösung für den produktiven Einsatz).
*   **Session-Management:** **Redis** als In-Memory-Datenspeicher zur schnellen und sicheren Verwaltung von Benutzersitzungen (Sessions).
*   **Kryptographie:** `cryptography.fernet` (AES-256) für die Verschlüsselung sowie Bibliotheken für sicheres Hashing (z. B. `bcrypt` oder `Argon2`).

## 3. Funktionale Anforderungen

### 3.1 Identitäts- & Session-Management
*   **Nutzerrollen:** Das System muss mindestens vier Testnutzer mit den folgenden Rollen bereitstellen: `Patient`, `Arzt`, `Abrechnung`, `Sanitäter`.
*   **Sicheres Login & Passwort-Hashing:**
    *   Passwörter dürfen niemals im Klartext verarbeitet oder gespeichert werden.
    *   **Frontend-Hashing:** Das Passwort wird bereits im Frontend ein erstes Mal gehasht (z.B. mittels SHA-256), bevor es über das Netzwerk an das Backend gesendet wird.
    *   **Backend-Hashing & Speicherung:** Das Backend hasht den empfangenen Hash erneut (z.B. mit bcrypt/Argon2) unter Verwendung eines kryptographisch sicheren Salts. Der resultierende Hash und der Salt werden in der MariaDB gespeichert.
*   **Session-Status (Redis):** Nach erfolgreichem Login wird eine Sitzung in **Redis** erstellt. Diese speichert essenzielle Autorisierungsdaten (User-ID, Rolle), um alle weiteren Abfragen effizient und zustandslos zu validieren.

### 3.2 Datenhaltung & Kryptographie ("Security at Rest")
*   **Datenbestand:** Die MariaDB-Datenbank muss mit mindestens 10 Patientendatensätzen (Stammdaten, medizinische Daten, Finanzdaten) initialisiert werden.
*   **Feld-Level-Verschlüsselung:** Das Datenfeld `Diagnose` muss zwingend verschlüsselt in der MariaDB gespeichert werden (z. B. AES-256). Der Schlüssel darf nicht im Quellcode hartcodiert sein, sondern muss über eine Umgebungsvariable oder eine externe `.key`-Datei geladen werden.
*   **Daten-Integrität (HMAC):** Beim Speichern einer `Diagnose` muss eine HMAC-Prüfsumme generiert und mitgespeichert werden. Beim Abruf der Daten muss das System diese Prüfsumme validieren, um unbemerkte Manipulationen an den verschlüsselten Daten zu erkennen.

### 3.3 Gateway-Logik (Die zentrale `get_data`-Schnittstelle)
Die API muss eine zentrale Schnittstelle für den Datenabruf bereitstellen. Die Datenrückgabe ist streng rollenbasiert:

| Rolle | Erlaubte Felder | Formatierung |
| :--- | :--- | :--- |
| **Arzt** | Alle Felder | Klartext (nach erfolgreicher Entschlüsselung) |
| **Abrechnung** | ID, Name, PLZ, Betrag | Das Feld `Diagnose` wird durch den String `[HIDDEN]` ersetzt. |
| **Patient** | Alle Felder | Zugriff ausschließlich auf den **eigenen** Datensatz (ID-Match zwingend). |
| **Sanitäter** | ID, Name, Diagnose | Zugriff initial gesperrt. Nur via Break-Glass-Protokoll auslesbar. |

### 3.4 Break-Glass-Protokoll & Audit-Logging
Die Rolle `Sanitäter` hat im Normalfall keinen Zugriff auf Patientendaten. Für Notfälle muss ein "Break-Glass"-Workflow implementiert werden:
1.  **Begründungspflicht:** Der Sanitäter muss eine zwingende Begründung für den Notfallzugriff eingeben (z. B. "Bewusstloser Patient").
2.  **Militärisches Logging:** Bei Auslösung muss ein detaillierter Log-Eintrag mit folgenden Feldern erstellt werden:
    *   `Timestamp`
    *   `User_ID`
    *   `Patient_ID`
    *   `Action_Type` (z.B. "BREAK_GLASS_ACCESS")
    *   `Reason_Input`
    *   `Integrity_Hash_of_Log_Entry` (Kryptographischer Hash über den gesamten Log-Eintrag zur Manipulationssicherheit).
3.  **Log-Schutz:** Dieser Log-Eintrag muss revisionssicher in eine lokale Datei (`audit_trail.log`) geschrieben werden. Diese Datei darf technisch bedingt nur im **"Append-Only"**-Modus geöffnet werden.

## 4. Nicht-funktionale Anforderungen & Dokumentation (Architektur)

Neben der Programmierung muss eine schriftliche Architekturdokumentation erstellt werden, die folgende Themen abdeckt:

### 4.1 CIA-Schutzbedarfsanalyse
*   Analyse der Datenklassen: Stammdaten (Name, PLZ), Medizinische Daten (Diagnosen), Finanzdaten (Beträge).
*   Bewertung jedes Feldes nach **C**onfidentiality, **I**ntegrity und **A**vailability.
*   Begründung von Abwägungen (z. B. Warum ist die Integrität der Diagnose wichtiger als die Vertraulichkeit der PLZ?).

### 4.2 Sicherheitskonzept & Cloud-Szenarien
*   **Key Management:** Konzept zur Schlüsselspeicherung und Notfallplan bei Schlüsselverlust.
*   **Audit-Sicherheit in der Public Cloud (PaaS):** Strategien zum Schutz des Audit-Logs vor Manipulation (z. B. durch kompromittierte Cloud-Administratoren).
*   **Mensch-Prozess-Technik:** Definition der organisatorischen Prozesse im Krankenhaus, die nach der Nutzung der Break-Glass-Funktion zwingend greifen müssen.
*   **Shared Responsibility:** Klärung der Zuständigkeiten (z.B. Anwendungssicherheit vs. physische Sicherheit) in einem PaaS-Betriebsmodell.

## 5. Test- und Abnahmekriterien
Die Softwarequalität und Sicherheit muss durch dokumentierte Tests nachgewiesen werden:
*   **Authentifizierung:** Erfolgreicher Login mit korrektem Passwort (inkl. Verifizierung der Hash-Kette Frontend->Backend->DB).
*   **Autorisierung:** Erfolgreicher Nachweis eines abgewiesenen Zugriffs (z. B. User `Abrechnung` versucht, `Diagnosen` im Klartext zu lesen).
*   **Notfallzugriff:** Ein vollständiger, erfolgreicher Break-Glass-Durchlauf inklusive korrekt formatiertem und gehashtem Log-Eintrag.
*   **Integritätstest:** Ein manueller Manipulationsversuch (Änderung eines Zeichens in der verschlüsselten Datenbank) muss vom System durch die HMAC-Prüfung erkannt und abgewiesen werden. Dabei ist zu begründen, warum Verschlüsselung allein diese Manipulation nicht verhindert hätte.
