**Prüfungsleistung: Entwicklung eines Secure Medical Data Gateways (SMG)**

**1. Projektübersicht**

Sie entwickeln ein Python-basiertes Backend-System für ein medizinisches
Versorgungszentrum. Das Ziel ist es, eine Schnittstelle zu schaffen, die den Zugriff auf
sensible Patientendaten strikt nach dem **Least-Privilege-Prinzip** reguliert und jede
kritische Aktion revisionssicher protokolliert.

**2. Detaillierte Anforderungen: Programmierung (60%)**

**A. Identitäts- & Session-Management**

- **Nutzer-Datenbank:** Erstellen Sie mindestens 4 Testnutzer mit unterschiedlichen
    Rollen (Patient, Arzt, Abrechnung, Sanitäter).
- **Sicherer Login:** Passwörter dürfen **niemals** im Klartext gespeichert werden.
    Implementieren Sie ein sicheres Hashing-Verfahren (z. B. mit bcrypt oder hashlib
    unter Verwendung von Salts).
- **Session-Status:** Nach dem Login muss das System den Status der aktuellen
    Sitzung (User-ID und Rolle) im Speicher halten, um alle weiteren Abfragen zu
    autorisieren.

**B. Datenhaltung & Kryptographie ("Security at Rest")**

- **Verschlüsselte Datenbank:** Legen Sie eine Datenbank (SQLite oder JSON) mit
    mindestens 10 Patientendatensätzen an.
- **Feld-Level-Verschlüsselung:** Das Feld Diagnose muss in der Datenbank
    verschlüsselt gespeichert sein (z.B. AES-256 via cryptography.fernet). Der
    Schlüssel darf nicht hartcodiert im Skript stehen (verwenden Sie eine separate
    .key-Datei oder eine Umgebungsvariable).
- **Daten-Integrität:** Berechnen Sie beim Speichern einer Diagnose eine **HMAC-**
    **Prüfsumme**. Bei jedem Abruf muss das System prüfen, ob die Diagnose
    manipuliert wurde.


**C. Die Gateway-Logik (get_data Funktion)**

Das Programm muss eine zentrale Abfrage-Schnittstelle bieten. Die Ausgabe im CLI
muss sich dynamisch anpassen:


| Rolle | Erlaubte Felder | Formatierung |
| :--- | :--- | :--- |
| Arzt | Alle Felder | Klartext (nach Entschlüsselung) |
| Abrechnung | ID, Name, PLZ, Betrag | Diagnose wird durch [HIDDEN] ersetzt. |
| Patient | Alle Felder | Nur für den eigenen Datensatz (ID-Match erforderlich). |
| Sanitäter | ID, Name, Diagnose | Nur via Break-Glass-Protokoll (siehe unten). |

**D. Break-Glass & Audit-Logging**

Die Sanitäter-Rolle hat initial _keinen_ Zugriff. Fordert ein Sanitäter Daten an, muss ein
Workflow starten:

1. **Begründungspflicht:** Der Nutzer muss einen Grund eingeben (z. B.
    "Bewusstloser Patient").
2. **Militärisches Logging:** Ein Log-Eintrag wird generiert. Dieser muss folgende
    Felder enthalten: Timestamp, User_ID, Patient_ID, Action_Type, Reason_Input,
    Integrity_Hash_of_Log_Entry.
3. **Log-Schutz:** Der Log-Eintrag muss in eine lokale Datei audit_trail.log geschrieben
    werden, die nur im "Append-Only" Modus geöffnet wird.


**3. Architektur & Schriftlicher Entwurf (40%)**

**Teil 1: CIA-Schutzbedarfsanalyse**

Analysieren Sie die drei Datenklassen Ihres Systems:

1. **Stammdaten** (Name, PLZ)
2. **Medizinische Daten** (Diagnosen)
3. **Finanzdaten** (Beträge)
- Bewerten Sie jedes Feld nach **C** onfidentiality, **I** ntegrity und **A** vailability.
- Begründen Sie: Warum ist die Integrität einer Diagnose wichtiger als die
    Vertraulichkeit einer PLZ?

**Teil 2: Sicherheitskonzept & Cloud-Fragen**

1. **Key Management:** Erklären Sie Ihr Konzept zur Schlüsselspeicherung. Was
    passiert, wenn der Key verloren geht?
2. **Audit-Sicherheit:** Diskutieren Sie, wie Sie das Audit-Log schützen würden, wenn
    das System in einer **Public Cloud (PaaS)** läuft. Wie verhindern Sie, dass ein
    Cloud-Administrator die Logs löscht?
3. **Mensch-Prozess-Technik:** Der "Break-Glass"-Zugriff ist eine technische
    Funktion. Welche **organisatorischen Prozesse** müssen im Krankenhaus folgen,
    nachdem ein Sanitäter diesen Knopf gedrückt hat?
4. **Shared Responsibility:** Skizzieren Sie die Zuständigkeiten für Ihr "Secure
    Medical Gateway", wenn es bei einem Cloud-Anbieter als **PaaS** (Platform as a
    Service) betrieben wird. Wer ist für die Absicherung der get_data-Logik zuständig
    und wer für die physische Sicherheit der Server?

**Teil 3: Testdokumentation & Integritätstest**

Erstellen Sie ein Testprotokoll mit Screenshots oder Konsolenausgaben für:

- Ein erfolgreicher Login mit korrektem Passwort (Hash-Vergleich).
- Ein abgewiesener Zugriff (z. B. Abrechnung versucht Diagnose zu lesen).
- Ein erfolgreicher Break-Glass-Durchlauf inklusive Log-Eintrag.

Führen Sie anschließend einen Integritätstest durch: Editieren Sie manuell ein einzelnes
Zeichen in der verschlüsselten Diagnose innerhalb der medical_data.json.
Dokumentieren Sie (Screenshot), wie Ihr System auf diesen Manipulationsversuch
reagiert und begründen Sie, warum Verschlüsselung allein diesen Angriff nicht erkannt
hätte.


