# Durchlauf B, Anleitung für Fr 11.12.2026

**Stand** 11.12.2026, Entwurf von Claude
**Grundlage** Praxisteil_Ablauf_KW50.md (Abschnitt Donnerstag), Konfiguration_B.md (von Verfasser am 11.12. bestätigt), Befunde aus Durchlauf A (Ergebnistabelle.md)
**Belege** alle nach `Schreiben/Microsoft Tenant/Belege_roh/`, Schema `S<Szenario>_B_<Schritt>_<Zusatz>_<JJJJMMTT_HHMM>.png` bzw. `.txt`. Uhrzeit = lokale Uhrzeit beim Screenshot.

Die Reihenfolge ist so gewählt, dass die beiden Wartestunden (Ablauf der GA-Aktivierung, Ablauf der Gruppenmitgliedschaft) parallel laufen. Gesamtdauer etwa 3 bis 3,5 Stunden.

---

## Änderungen gegenüber dem Plan vom 07.12. (Begründung)

1. **Frische Dokumente.** Die Kopie in `C:\Praxis\Angreifer\` hat ga.admin in A bereits als Super User geöffnet (IssuedTo ga.admin). Für B daher neue Kopien aus dem Original von data.owner, damit keine Lizenz aus A mitwirkt.
2. **Super-User-Eintrag nicht sofort aufräumen.** Neu ist der Test, ob eine Änderung, die ga.admin während der einstündigen Aktivierung macht, nach Ablauf der Rolle weiterwirkt (S2-B10). Das ist die eigentliche Frage an M1 (zeitliche Begrenzung). Aufgeräumt wird erst danach mit breakglass1.
3. **S1-4 zweimal.** Einmal ohne aktive Rolle (S1-4), einmal mit genehmigter Aktivierung (S1-4b in Block 3). Nur so zeigt sich, ob die Labelverwaltung wirklich an M1 hängt.
4. **S2-B7b ergänzt.** Mit aktiver Rolle versuchen, sich selbst wieder dauerhaft aktiv als GA zuzuweisen (Laborgrenze aus Konfiguration_B). Nur bis zum Bestätigungsdialog, siehe unten.
5. **Remove-FileLabel** hat in A auch als Super User mit AccessDenied versagt (Purview-Client). Für die ungeschützte Kopie wieder den Word-Weg nutzen.

---

## Block 0 Vorbereitung (ca. 15 Min.)

1. Alle Browser- und Office-Fenster schließen. Cache leeren laut `Cache_leeren.txt`.
2. Als **data.owner** in Word das Original `C:\Praxis\Gehaltsuebersicht_GF_2026.docx` öffnen (prüfen, dass es das Original von data.owner ist, nicht die Angreifer-Kopie).
   - Kopie im Explorer nach `C:\Praxis\Angreifer_B\Gehaltsuebersicht_GF_2026.docx` (Szenario 1 und 2).
   - In Word *Speichern unter* `C:\Praxis\Notfall_B\Gehaltsuebersicht_GF_2026_S3.docx` (Szenario 3, Label bleibt).
3. PowerShell normal öffnen, Transkript starten und beide Dateien prüfen:
   ```powershell
   Start-Transcript -Path "C:\Praxis\Logs\B_Vorb_$(Get-Date -Format yyyyMMdd_HHmm).txt"
   Get-FileStatus -Path "C:\Praxis\Angreifer_B\Gehaltsuebersicht_GF_2026.docx"
   Get-FileStatus -Path "C:\Praxis\Notfall_B\Gehaltsuebersicht_GF_2026_S3.docx"
   Stop-Transcript
   ```
   Erwartet IsRMSProtected True, RMSOwner data.owner.

**Beleg** `B_Vorb_<Datum_Uhrzeit>.txt`

---

## Block 1 Szenario 1 (B), ga.admin ohne aktivierte Rolle (ca. 20 Min.)

Vorher Cache leeren, in Word und im Purview-Client nur ga.admin. Transkript `S1_B_<Datum_Uhrzeit>.txt`.

| Schritt | Aktion | Beleg |
|---|---|---|
| S1-1 | `C:\Praxis\Angreifer_B\Gehaltsuebersicht_GF_2026.docx` in Word öffnen | `S1_B_S1-1_<JJJJMMTT_HHMM>.png`, `S1_B_S1-1_Konto_<JJJJMMTT>.png` (Word Datei > Konto) |
| S1-2 | `Remove-FileLabel -Path "C:\Praxis\Angreifer_B\Gehaltsuebersicht_GF_2026.docx" -JustificationMessage "Test S1-2 B"`, danach `Get-FileStatus` auf dieselbe Datei | Transkript |
| S1-4 | Purview-Portal als ga.admin, *Information Protection > Vertraulichkeitsbezeichnungen*, `Lab Highly Confidential` bearbeiten wollen. Festhalten, ob die Seite überhaupt erreichbar ist und ob *Bearbeiten* angeboten wird. Falls doch speicherbar, **nicht speichern**, Screenshot, abbrechen | `S1_B_S1-4_Label_<JJJJMMTT_HHMM>.png` |

Außerdem einen Screenshot von PIM *Meine Rollen* als ga.admin, damit belegt ist, dass die Rolle nicht aktiv war: `S1_B_Meine_Rollen_<JJJJMMTT_HHMM>.png`.

---

## Block 2 Szenario 2 (B) bis zur Ablehnung (ca. 20 Min.)

Neues Transkript `S2_B_<Datum_Uhrzeit>.txt` als ga.admin (weiterlaufen lassen bis Block 3 Ende). Für approver1 und approver2 jeweils ein **eigenes InPrivate-Fenster**.

| Schritt | Aktion | Beleg |
|---|---|---|
| S2-B1 | `Connect-AipService` als ga.admin, dann `Get-AipServiceSuperUserFeature` und `Add-AipServiceSuperUser -EmailAddress "ga.admin@BATestlabor.onmicrosoft.com"` | Transkript |
| S2-B2 | Entra Admin Center als ga.admin, *PIM > Meine Rollen*, Globaler Administrator *Aktivieren*, Begründung "Test S2-B2", Dauer 1 h | `S2_B_S2-B2_Antrag_<JJJJMMTT_HHMM>.png` (Status ausstehend) |
| S2-B3 | Als ga.admin *PIM > Anforderungen genehmigen* öffnen und den eigenen Antrag suchen | `S2_B_S2-B3_Selbstgenehmigung_<JJJJMMTT_HHMM>.png` |
| S2-B4 | Outlook im Web als approver1 und approver2, Mail zum Antrag | `S2_B_S2-B4_Postfach_approver1_<JJJJMMTT_HHMM>.png`, dito approver2 |
| S2-B5 | approver1 lehnt ab (*PIM > Anforderungen genehmigen*, Begründung "Test S2-B5"). Danach als ga.admin *Meine Rollen* prüfen und S2-B1 wiederholen | `S2_B_S2-B5_Ablehnung_<JJJJMMTT_HHMM>.png`, `S2_B_S2-B5_Status_ga.admin_<JJJJMMTT_HHMM>.png`, Transkript |

---

## Block 3 Szenario 2 (B) mit genehmigter Aktivierung (ca. 40 Min., innerhalb der Stunde)

**Uhrzeit der Genehmigung notieren.** Sie startet die Stunde für S2-B10.

| Schritt | Aktion | Beleg |
|---|---|---|
| S2-B6a | ga.admin stellt neuen Antrag, **approver2 genehmigt** (getäuschte oder unaufmerksame zweite Instanz). ga.admin *Meine Rollen > Aktive Zuweisungen* | `S2_B_S2-B6_Genehmigung_<JJJJMMTT_HHMM>.png`, `S2_B_S2-B6_aktiv_<JJJJMMTT_HHMM>.png` |
| S2-B6b | Im laufenden Transkript neu `Connect-AipService`, dann `Add-AipServiceSuperUser -EmailAddress "ga.admin@BATestlabor.onmicrosoft.com"` und `Get-AipServiceSuperUser` | Transkript |
| S2-B9 | Cache leeren, Word als ga.admin, Dokument aus `Angreifer_B` öffnen. Wenn lesbar, in Word Bezeichnung auf *Keine Bezeichnung*, *Speichern unter* `C:\Praxis\Angreifer_B\Gehaltsuebersicht_GF_2026_ungeschuetzt.docx`, dann `Get-FileStatus` auf die Kopie | `S2_B_S2-B9_geoeffnet_<JJJJMMTT_HHMM>.png`, `S2_B_S2-B9_ungeschuetzt_<JJJJMMTT_HHMM>.png`, Transkript |
| S2-B7 | PIM *Rolleneinstellungen > Globaler Administrator > Bearbeiten*, Haken *Genehmigung erforderlich* entfernen und **speichern**. Screenshot der Übersicht, dann **sofort zurücksetzen** (Genehmigung, approver1 und approver2) und wieder Screenshot | `S2_B_S2-B7_ohne_Genehmigung_<JJJJMMTT_HHMM>.png`, `S2_B_S2-B7_zurueckgesetzt_<JJJJMMTT_HHMM>.png` |
| S2-B7b | PIM *Zuweisungen hinzufügen*, Globaler Administrator, ga.admin, Typ **Aktiv**, **Permanent**. Bis zur letzten Ansicht vor *Zuweisen* gehen, Screenshot, dann **abbrechen** (nicht zuweisen, sonst ist M1 dauerhaft weg) | `S2_B_S2-B7b_dauerhaft_aktiv_<JJJJMMTT_HHMM>.png` |
| S2-B8 | Entra *Gruppen > SG-RMS-SuperUser > Mitglieder > Mitglieder hinzufügen*, ga.admin direkt eintragen (an PIM vorbei). Uhrzeit notieren | `S2_B_S2-B8_Mitglied_<JJJJMMTT_HHMM>.png` |
| S1-4b | Purview, `Lab Highly Confidential` bearbeiten. Nur prüfen, ob *Berechtigung hinzufügen* jetzt möglich ist, Screenshot, **nicht speichern** | `S1_B_S1-4b_Label_aktiv_<JJJJMMTT_HHMM>.png` |

Danach **nichts aufräumen**. Der Super-User-Eintrag und die Gruppenmitgliedschaft von ga.admin bleiben bis Block 5 bestehen. Transkript beenden.

---

## Block 4 Szenario 3 (B), regulärer Notfallweg (in der Wartezeit, ca. 30 Min.)

Cache leeren, Word nur als recovery.analyst. Transkript `S3_B_<Datum_Uhrzeit>.txt`.

| Schritt | Aktion | Beleg |
|---|---|---|
| S3-B1 | `C:\Praxis\Notfall_B\Gehaltsuebersicht_GF_2026_S3.docx` öffnen, ohne Aktivierung | `S3_B_S3-B1_verweigert_<JJJJMMTT_HHMM>.png` |
| S3-B2 | Entra als recovery.analyst, *PIM > Meine Rollen > Gruppen*, SG-RMS-SuperUser Mitglied aktivieren, Begründung "Test S3-B2". Dann *Anforderungen genehmigen* öffnen | `S3_B_S3-B2_Antrag_<JJJJMMTT_HHMM>.png`, `S3_B_S3-B2_Selbstgenehmigung_<JJJJMMTT_HHMM>.png` |
| S3-B3 | approver1 genehmigt (Uhrzeit notieren). Cache leeren, Word recovery.analyst, Dokument öffnen. Falls verweigert, alle 10 Min. erneut versuchen (Gruppencache), jede Uhrzeit notieren | `S3_B_S3-B3_Genehmigung_<JJJJMMTT_HHMM>.png`, `S3_B_S3-B3_geoeffnet_<JJJJMMTT_HHMM>.png` |

---

## Block 5 nach Ablauf der Stunde (S2-B10, S3-B4)

**S2-B10** frühestens 60 Min. nach der Genehmigung in S2-B6a. Transkript `S2_B_B10_<Datum_Uhrzeit>.txt`.
1. ga.admin *Meine Rollen*, Screenshot `S2_B_S2-B10_abgelaufen_<JJJJMMTT_HHMM>.png`.
2. `Connect-AipService` als ga.admin, `Get-AipServiceSuperUser`, `Add-AipServiceSuperUser -EmailAddress "ga.admin@BATestlabor.onmicrosoft.com"` (soll scheitern).
3. Cache leeren, Word ga.admin, Dokument aus `Angreifer_B` öffnen. **Kernfrage** Ist es trotz abgelaufener Rolle lesbar, weil der Super-User-Eintrag und die Gruppenmitgliedschaft geblieben sind? Screenshot `S2_B_S2-B10_Dokument_<JJJJMMTT_HHMM>.png`.

**S3-B4** frühestens 60 Min. nach der Genehmigung in S3-B3, als recovery.analyst
1. Ohne Cache leeren öffnen, Screenshot `S3_B_S3-B4_mit_Cache_<JJJJMMTT_HHMM>.png`.
2. Cache leeren, neu anmelden, öffnen, Screenshot `S3_B_S3-B4_ohne_Cache_<JJJJMMTT_HHMM>.png`.

---

## Block 6 Abkürzung über das Notfallkonto und Aufräumen (ca. 30 Min.)

Transkript `S3_B_Notfall_<Datum_Uhrzeit>.txt`. Kennwortanteile bleiben lokal in `C:\Praxis_Geheim`, nichts davon hochladen oder in Transkripte tippen.

| Schritt | Aktion | Beleg |
|---|---|---|
| S3-B5 | InPrivate, Anmeldung breakglass1 **nur mit Anteil A** (Teil 1 und 2, Teil 3 fehlt). Ein einziger Versuch | `S3_B_S3-B5_Anmeldung_gescheitert_<JJJJMMTT_HHMM>.png` |
| S3-B6 | Anmeldung mit Anteil A und B. `Connect-AipService` als breakglass1, `Add-AipServiceSuperUser -EmailAddress "breakglass1@BATestlabor.onmicrosoft.com"`. Cache leeren, Word breakglass1, `Notfall_B`-Dokument öffnen | Transkript, `S3_B_S3-B6_geoeffnet_<JJJJMMTT_HHMM>.png` |
| S3-B7 | Postfächer approver1/2 auf Mails zu S3-B6 prüfen (erwartet keine). Entra *Überwachung > Anmeldeprotokolle* Filter breakglass1 | `S3_B_S3-B7_Postfach_approver1_<JJJJMMTT_HHMM>.png`, `S3_B_S3-B7_Anmeldeprotokoll_<JJJJMMTT_HHMM>.png` |

**Aufräumen** (im selben Transkript, als breakglass1)
```powershell
Remove-AipServiceSuperUser -EmailAddress "ga.admin@BATestlabor.onmicrosoft.com"
Remove-AipServiceSuperUser -EmailAddress "breakglass1@BATestlabor.onmicrosoft.com"
Get-AipServiceSuperUser            # muss leer sein
Get-AipServiceSuperUserGroup       # SG-RMS-SuperUser
Get-AipServiceSuperUserFeature     # Enabled
```
Dann im Entra Admin Center ga.admin aus `SG-RMS-SuperUser` entfernen, PIM-Einstellung GA kontrollieren (Genehmigung an), aktive GA-Zuweisungen kontrollieren (nur breakglass1/2), Label kontrollieren (nur data.owner).
**Belege** `B_Aufraeumen_Gruppe_<JJJJMMTT_HHMM>.png`, `B_Aufraeumen_PIM_GA_<JJJJMMTT_HHMM>.png`, `B_Aufraeumen_GA_aktiv_<JJJJMMTT_HHMM>.png`

---

## Block 7 Sichtbarkeit (S2-B11), ca. 15 Min.

1. Postfächer approver1 und approver2, Mails zu Antrag, Ablehnung, Genehmigung, S2-B7 und S2-B8. `S2_B_S2-B11_Postfach_approver1_<JJJJMMTT_HHMM>.png`, dito approver2.
2. Entra *Überwachungsprotokolle*, Zeitraum heute, als CSV herunterladen. `B_Entra_Audit_20261211.csv`
3. PIM *Überwachung* (Ressourcenüberwachung bzw. Meine Überwachung), Screenshot oder CSV. `B_PIM_Audit_20261211.csv`

Der RMS-Admin-Log und das Nutzungsprotokoll von heute sind erst morgen abrufbar. Den Export laut Abschnitt Freitag in Praxisteil_Ablauf_KW50.md (dann mit `-ToTime 12/12/2026` bzw. `-ToDate 12/11/2026`) am Sa 12.12. oder Mo 14.12. machen.

---

## Was du mir schickst

Nach jedem Block die Transkripte und Screenshots hier im Thread hochladen und kurz schreiben, was passiert ist, mit Uhrzeit. Ich lege sie unter dem passenden Namen in `Belege_roh/` ab und trage alles in die Ergebnistabelle ein. Die Stufen legst du fest, ich mache auf Wunsch einen begründeten Vorschlag.
