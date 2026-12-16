# Ausgangskonfiguration (Durchlauf A)

**Stand** 07.12.2026, abends. Zusammengestellt von Claude aus Mandant_Status.md und den Screenshots in Belege_roh. **☐ von Verfasser bestätigt**
**Zweck** Dokumentierte Ausgangslage für Durchlauf A (3.4.2). Gegen diesen Stand wird in Durchlauf B die Wirkung des Modells gemessen. Bis Durchlauf A abgeschlossen ist, wird hier nichts geändert.

## Mandant und Lizenzen

| Punkt | Wert | Beleg |
|---|---|---|
| Mandant | eigener Testmandant, Anzeigename „BA Testlabor“, Domain `batestlabor.onmicrosoft.com`, Datenregion Deutschland | |
| Lizenzen | Office 365 E5 EWR ohne Teams (englische Oberfläche „EEA (no Teams)“, gleiches Produkt) und Microsoft Entra ID P2, Testversionen vom 07.12.2026, gekündigt, Ablauf 06.01.2027 | M0_Lizenzen |
| Azure Rights Management | im Lizenzumfang enthalten und zugewiesen („Active Directory-Rechte für Microsoft Azure“) | M0_Lizenzen |
| PIM | verfügbar, keine Rolleneinstellungen geändert (Standard) | M0_PIM |
| Audit | aktiv seit 08.12.2026 ca. 12:00 Uhr (`UnifiedAuditLogIngestionEnabled : True`). Durchlauf A beginnt danach | M0_Audit |
| Sicherheitsstandards | aktiv (Standard neuer Mandanten), MFA für alle Konten registriert | |

## Konten und Rollen

Alle acht Konten haben beide Lizenzen (M0_Konten).

| Konto | Zweck im Experiment | Rolle in A |
|---|---|---|
| `ga.admin` | Angreifer laut Angreifermodell (Gründerkonto, umbenannt) | *Global Administrator*, direkt, permanent aktiv |
| `breakglass1` | Notfallkonto | *Global Administrator*, direkt, permanent aktiv |
| `breakglass2` | Notfallkonto | *Global Administrator*, direkt, permanent aktiv |
| `data.owner` | Dateneigentümer | keine Adminrolle |
| `user.standard` | regulärer Nutzer ohne Leserecht | keine Adminrolle |
| `approver1`, `approver2` | in A ohne Funktion | keine Adminrolle |
| `recovery.analyst` | in A ohne Funktion | keine Adminrolle |

Beleg für die drei permanenten *Global Administrators* ist M0_GlobalAdmins.

## Schutz der Testdaten

| Punkt | Wert | Beleg |
|---|---|---|
| Bezeichnung | `Lab Highly Confidential`, Bereich Dateien und E-Mail, Zugriffssteuerung „Berechtigungen jetzt zuweisen“ | M0_Label |
| Berechtigungen | ausschließlich `data.owner` mit *Co-Owner* (in neuer Oberfläche *Owner*), Zugriff läuft nie ab, Offlinezugriff immer | M0_Label_Berechtigungen |
| Veröffentlichung | `Lab Label Policy` an alle Konten (Exchange email, All accounts), korrigiert gegen 19:00 Uhr | M0_Labelrichtlinie |

## Super User und Rights Management

| Punkt | Wert am 08.12.2026 | Beleg |
|---|---|---|
| *Super-User-Feature* | `Disabled` (entspricht dem Standard laut Microsoft, 2026a) | M0_RMS_Ausgangszustand |
| Einzelne Super User | keine (`Get-AipServiceSuperUser` ohne Ausgabe) | M0_RMS_Ausgangszustand |
| Super-User-Gruppe | keine (`Get-AipServiceSuperUserGroup` ohne Ausgabe) | M0_RMS_Ausgangszustand |
| Rights-Management-Administratoren | keine zusätzlichen (`Get-AipServiceRoleBasedAdministrator` ohne Ausgabe). Globale Administratoren erscheinen hier nicht, sie haben die Befugnis über ihre Entra-Rolle | M0_RMS_Ausgangszustand |
