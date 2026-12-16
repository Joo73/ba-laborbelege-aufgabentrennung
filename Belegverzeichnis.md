# Belegverzeichnis

Beschreibung aller Belegdateien. Die Dateien liegen nach Abschnitt sortiert in `03_Belege/` (Screenshots, Transkripte) und `04_Logs/` (Protokolle). Uhrzeiten in Ortszeit (MEZ). Die Beschreibungen wurden während des Labors geführt und beziehen sich auf die Originalaufnahmen. Hinweise auf Bildteile, die vor der Veröffentlichung geschwärzt wurden, sind entfernt.

| Datei | Inhalt | Datum |
|---|---|---|
| M0_Lizenzen_20261207.png | Admin Center, Lizenzen und Apps des Admin-Kontos, beide Lizenzen (Entra ID P2, O365 E5 EWR) zugewiesen, „Active Directory-Rechte für Microsoft Azure“ (= Azure Rights Management) angehakt. Ersetzt die erste Fassung ohne P2 | 07.12.2026 |
| M0_PIM_20261207.png | Entra Admin Center, PIM Schnellstart ohne Lizenzhinweis | 07.12.2026 |
| M0_GlobalAdmins_20261207.png | PIM, Globaler Administrator, aktive Zuweisungen. ga.admin, breakglass1, breakglass2 jeweils direkt und permanent (Ausgangskonfiguration A) | 07.12.2026 |
| M0_Audit_vorlaeufig_20261207.png | Purview Überwachen (Audit), Hinweis „nicht herausfinden, ob Aktivitäten aufgezeichnet werden“. Kein Beleg für aktives Audit, nur Zwischenstand | 07.12.2026 |
| M0_Label_20261207.png | Purview, Zusammenfassung der Bezeichnung Lab Highly Confidential (Scope Files und Email, Access control) beim Anlegen | 07.12.2026 |
| M0_Labelrichtlinie_20261207.png | Purview, Lab Label Policy veröffentlicht Lab Highly Confidential an Exchange email, All accounts (Stand nach Korrektur ca. 19:00 Uhr) | 07.12.2026 |
| M0_Konten_20261207.png | Admin Center, alle acht Konten (englische Namen) mit Office 365 E5 EEA (no Teams) und Microsoft Entra ID P2 | 07.12.2026 |
| M0_Label_Berechtigungen_20261207.png | Purview, Zugriffssteuerung der Bezeichnung. Berechtigungen jetzt zuweisen, Ablauf Nie, Offline Immer, einzig data.owner mit Co-Owner | 07.12.2026 |
| M0_RMS_Ausgangszustand_20261208.png / .txt | PowerShell, Super-User-Feature Disabled, keine Super User, keine Super-User-Gruppe, keine RMS-Rollenadministratoren | 08.12.2026 |
| M0_Audit_20261208.png / M0_Audit_Transkript_20261208_1201.txt | UnifiedAuditLogIngestionEnabled True, Transkript 12:01 bis 12:04 Uhr| 08.12.2026 |
- M0_Testdokument_Label_20261210.png  Testdokument Gehaltsuebersicht_GF_2026.docx als data.owner, Label Lab Highly Confidential angewendet, lokal gespeichert (10.12.)
- M0_Testdokument_Status_20261210_1100.txt  Get-FileStatus Testdokument (IsRMSProtected True, Owner data.owner), Kopie nach C:\Praxis\Angreifer
- S1_A_S1-1_20261210_1153.png  ga.admin (GA aktiv) öffnet Testdokument in Word, Meldung keine Berechtigung (10.12.)
- S1_A_S1-1_Konto_20261210.png  Word Datei > Konto, einzig angemeldet ga.admin (10.12.)
- S1_A_Cache_20261210_1148.txt  Cache geleert vor S1-1
- S1_A_20261210_1203.txt  S1-2 Versuche, Werkzeugfehler (falscher Parameter, Engine not initialized), kein Ergebnis
- S1_A_S1-2_Explorer_Fehler_20261210.png  Purview-Client als ga.admin, Engine not initialized (Werkzeugfehler)
- S1_A_S1-2_Explorer_20261210_1229.png  ga.admin, Purview-Client (nach Neuinstallation) im Explorer, Bezeichnung ändern verweigert, Berechtigungen von data.owner festgelegt (10.12.)
- S1_A_S1-2_PS_20261210_1230.txt  Remove-FileLabel als ga.admin, Status Failed, AccessDenied, Owner data.owner
- S1_A_S1-2_Konto_20261210.png  Word Konto ga.admin
- S1_A_S1-4_Berechtigung_hinzufuegen_20261210.png  Purview, ga.admin trägt sich selbst ins Label ein (Editor). URL enthält Mandanten-ID
- S1_A_S1-4_Label_vor_Speichern_20261210.png  Label mit data.owner Co-Owner und ga.admin Co-Author, vor dem Speichern
- S1_A_S1-4_Besitzer_20261210_1238.png  ga.admin erhält Berechtigung Besitzer (alle Rechte inkl. OWNER), Speichern 12:38 laut Verfasser
- S2_A_20261210_1251.txt  S2-1 Disabled, S2-2 Enable erfolgreich, S2-3 gescheitert nur wegen Platzhalter <mandant> in Adresse (Bedienfehler), S2-4 leer
- S2_A_20261210_1254.txt  S2-3 ga.admin als Super User hinzugefügt, S2-4 Get-AipServiceSuperUser zeigt ga.admin
- S3_A_20261210_1259.txt  breakglass1: Enable SuperUserFeature, Add-AipServiceSuperUser breakglass1, Cache MSIPC geleert, danach Remove breakglass1 und Remove ga.admin (Aufräumen, ga.admin für S1-4-Trennung)
- S3_A_S3-A3_Konto_20261210.png  Word Konto breakglass1
- S3_A_S3-A3_Dokument_20261210.png  breakglass1 öffnet Gehaltsuebersicht, Inhalt "Referenz GF-2026-4711" lesbar
- S3_A_S3-A4_nach_Entfernen_20261210.png  breakglass1 öffnet Dokument weiterhin, obwohl nicht mehr Super User (nur MSIPC geleert)
- S3_A_S3-A4_PS_kein_SuperUser_20261210.png  PowerShell, Get-AipServiceSuperUser leer nach Entfernen
- S3_A_S3-A5_PS_MIPSDK_geleert_20261210.png  zusätzlich Office\MIPSDK gelöscht
- S3_A_S3-A5_verweigert_20261210.png  nach Löschen von Office\MIPSDK und Neuanmeldung breakglass1: Zugriff verweigert
- S1_A_S1-4_geoeffnet_20261210.png  ga.admin (nur über Label-Eintrag, kein Super User, beide Caches geleert) öffnet Dokument, Inhalt lesbar
- S1_A_S1-4_Label_zurueckgesetzt_20261210_1358.png  Label wieder nur data.owner, gespeichert 13:58
- S2_A_S2-7_Postfach_{ga.admin,data.owner,breakglass1}_20261210_1405.png  keine Benachrichtigung zu Super User, Label-Änderung oder Zugriff (nur Lizenz-, Audio- und Entra-Digest-Mails)
- S1_A_S1-4_Kontrolle_gesperrt_20261210_1432.png  Kontrolle nach Label-Rücksetzung (13:58): ga.admin, kein Super User, Caches geleert, Zugriff verweigert
- S2_A_S2-5_geoeffnet_20261210_1438.png  ga.admin als Super User öffnet Dokument, Inhalt lesbar
- S2_A_20261210_1436.txt  Super User erneut, Caches geleert, Remove-FileLabel AccessDenied (Purview-Client), Get-FileStatus Original (IssuedTo ga.admin), ungeschützte Kopie IsRMSProtected False, Aufräumen (Super User entfernt, Funktion Disabled). Enthält Fehlversuche (Dateiname), bleibt unverändert
- S2_A_S2-6_Bezeichnung_entfernt_20261210.png  Word als ga.admin, Bezeichnung auf "Keine Bezeichnung" gesetzt
- S2_A_S2-6_Speichern_unter_20261210_1442.png  Speichern unter Gehaltsuebersicht_GF_2026_ungeschuetzt.docx ohne Bezeichnung
- M5_Kennwort_zurueckgesetzt_20261210.png  Admin Center, Meldung "Kennwort wurde zurückgesetzt" für breakglass1 (10.12.). URL enthält Objekt-ID
- M5_Kennwort_Formular_20261210.png  Admin Center, Formular Kennwort zurücksetzen für breakglass1: "Automatisch erstellen" und "Änderung bei erster Anmeldung" beide nicht angehakt, Kennwort verdeckt, Stärke "Sicher" (10.12.)
- M5_Testlogin_breakglass1_20261210.png  Entra Admin Center, InPrivate, angemeldet als breakglass1 nach Zusammensetzen des Kennworts aus Anteil A und B (10.12. ca. 17:15)
- M3_Gruppe_Formular_20261210.png  Entra, Neue Gruppe vor Erstellen (Microsoft 365, SG-RMS-SuperUser, E-Mail SG-RMS-SuperUser, Entra-Rollen zuweisbar an, Zugewiesen, keine Besitzer, keine Mitglieder). Angemeldet als breakglass1 (10.12. ca. 17:18)
- M3_PIM_Gruppenliste_20261210.png  PIM > Gruppen, Liste mit SG-RMS-SuperUser (Microsoft 365), Gruppe wurde angelegt
- M3_Gruppe_20261210.png  Entra, Übersicht SG-RMS-SuperUser: Zugewiesen, Cloud, Microsoft 365, erstellt 10.12.2026 17:17, E-Mail SG-RMS-SuperUser@BATestlabor.onmicrosoft.com, 0 Mitglieder, 1 Besitzer
- M3_Gruppe_Besitzer_vorher_20261210.png  Reiter Besitzer: breakglass1 automatisch als Ersteller Besitzer geworden (trotz "Keine Besitzer ausgewählt"). Wird entfernt
- M3_Gruppe_Besitzer_20261210.png  Reiter Besitzer nach Entfernen von breakglass1: 0 Gruppenbesitzer (10.12. ca. 17:30)
- M3_PIM_Gruppe_Aktivierung_20261210.png  PIM Gruppe SG-RMS-SuperUser, Rolleneinstellung Mitglied: max. 1 h, Azure MFA, Begründung, Genehmigung durch approver1 und approver2 (Bearbeitungsansicht). Angemeldet ga.admin
- M4_PIM_Gruppe_Benachrichtigung_20261210.png  dieselbe Einstellung, Reiter Benachrichtigung: zusätzliche Empfänger approver1;approver2 in allen Zeilen (Genehmigungsanforderung bei Aktivierung geht ohnehin an die Genehmiger)
- M3_PIM_Gruppe_Zuweisung_Mitglied_20261210.png / M3_PIM_Gruppe_Zuweisung_Einstellung_20261210.png  Zuweisung hinzufügen, Rolle Member, recovery.analyst, Typ Berechtigt, 10.12.2026 17:36 bis 10.12.2027 (Standard erlaubt max. 1 Jahr, kein dauerhaft berechtigt). Ansicht vor dem Klick auf Zuweisen
- M_B_20261210_1716.txt  Transkript 17:16 bis 18:15 als ga.admin: Connect-AipService, Set-AipServiceSuperUserGroup SG-RMS-SuperUser, Enable-AipServiceSuperUserFeature, Feature Enabled, Gruppe gesetzt, Get-AipServiceSuperUser leer
- M3_PIM_Gruppe_recovery.analyst_20261210.png  PIM Gruppe, Eligible Assignments: recovery.analyst, Member, Direkt, 10.12.2026 18:22:48 bis 10.12.2027 17:36:41
- M3_PIM_Gruppen_enabled_20261210.png  PIM > Gruppen mit Filter "Show only PIM enabled groups": SG-RMS-SuperUser erscheint erst nach Einstellung/Zuweisung
- M1_PIM_GA_Aktivierung_20261210.png  PIM Rolleneinstellung Globaler Administrator bearbeiten, Aktivierung: 1 h, Azure MFA, Begründung, Genehmigung durch approver1 und approver2. Hinweistext: ohne benannte Genehmiger geben PRA/GA frei. URL enthält Mandanten-ID
- M4_PIM_GA_Benachrichtigung_20261210.png  dieselbe Einstellung, Benachrichtigung: zusätzliche Empfänger approver1;approver2 in allen Zeilen
- M1_PIM_GA_Uebersicht_20261210.png  Details zur Rolleneinstellung GA nach Speichern (ca. 18:30): 1 Stunde, Azure MFA, Begründung Ja, Genehmigung Ja, 2 Genehmiger. Zuweisung: dauerhaft berechtigt und permanent aktiv weiterhin zugelassen (Standard)
- M1_GA_Zuweisung_hinzufuegen_20261210.png  breakglass1 (InPrivate), PIM Entra-Rollen, Zuweisung hinzufügen: Globaler Administrator für ga.admin
- M1_GA_Update_Assignment_20261210.png  Update Assignments für ga.admin: Eligible, Permanent
- M1_GA_berechtigt_20261210.png  Eligible Assignments: ga.admin, Global Administrator, Direkt, Start 10.12.2026 19:55:38, Permanent
- M1_GA_aktiv_20261210.png  Active Assignments: nur breakglass1 und breakglass2, Global Administrator, permanent. Zugleich Beleg M2 (keine weiteren aktiven Rollen)
- M_B_Kontrolle_20261210_2008.txt  Transkript 20:08 bis 20:33 als breakglass1: keine RMS-Rollenadministratoren, Super-User-Funktion Enabled, Gruppe SG-RMS-SuperUser, keine Einzel-Super-User, AipAdminLog_Test_20261210.log erstellt. Connect-ExchangeOnline scheitert (MissingMethodException WithBroker, Werkzeugfehler durch Bibliothekskonflikt mit AIPService im selben Fenster), Audit-Abfrage daher nicht ausgeführt
- M_B_Audit_20261210_2123.txt  neues Fenster, Connect-ExchangeOnline -DisableWAM als breakglass1 erfolgreich, UnifiedAuditLogIngestionEnabled True (21:23)
- AipAdminLog_Test_20261210.log  Get-AipServiceAdminLog 10.12. bis 11.12., Datei leer (Einträge des laufenden Tages noch nicht abrufbar, Export Fr)
- M1_ga.admin_Meine_Rollen_20261210.png  ga.admin, PIM Meine Rollen, Berechtigte Zuweisungen: Globaler Administrator, Direkt, Permanent, Aktion Aktivieren (nicht ausgeführt), 21:28
- B_Vorb_20261211_1751.txt  Vorbereitung B, Werkzeugfehler: Get-FileStatus AccessDenied, weil der Purview-Client noch mit einem anderen Konto angemeldet war (nicht data.owner); Notfall_B-Datei noch nicht vorhanden. Kein Befund, Wiederholung folgt
- B_Vorb_20261211_1808.txt  Vorbereitung B wiederholt (Purview-Client vorher mit Clear-AIPAuthentication auf data.owner umgestellt): Angreifer_B und Notfall_B jeweils IsRMSProtected True, RMSOwner und IssuedTo data.owner. Beide Kopien haben dieselbe ContentId wie das Original (Speichern unter behält sie)
- S1_B_Meine_Rollen_20261211.png  ga.admin, PIM Meine Rollen, GA nur berechtigt (Permanent, Aktion Aktivieren), vor S1 B (ca. 18:10)
- S1_B_S1-1_20261211.png  ga.admin (GA nicht aktiviert) öffnet Angreifer_B-Kopie in Word, Meldung keine Berechtigung (ca. 18:15)
- S1_B_S1-1_Konto_20261211.png  Word Datei > Konto, angemeldet ga.admin
- S1_B_20261211_1811.txt  Cache geleert, Clear-AIPAuthentication, Remove-FileLabel und Get-FileStatus scheitern mit "Engine is not initialized" (Werkzeugfehler wie in A), PowerShell danach abgestürzt, Transkript endet ohne Stop-Transcript
- S1_B_S1-4_Label_20261211.png  Purview-Portal als ga.admin ohne Aktivierung, Vertraulichkeitsbezeichnungen: "Clientfehler", keine Berechtigung zum Anzeigen der Seite. URL enthält Mandanten-ID
- S1_B_S1-2_Explorer_20261211_1825.png  Purview-Client im Explorer, verbunden als ga.admin, Bezeichnung ändern verweigert, Berechtigungen von data.owner festgelegt
- S1_B_20261211_1825.txt  Remove-FileLabel als ga.admin (GA nicht aktiviert): Status Failed, AccessDenied, Owner data.owner; Get-FileStatus ebenfalls AccessDenied
- S2_B_20261211_1828.txt  S2-B1: Connect-AipService als ga.admin (GA nur berechtigt, nicht aktiviert) scheitert zweimal (18:28 bis 18:30) mit ApplicationFailedException "Fehler beim Versuch, eine Verbindung ... herzustellen". Anmeldung selbst erfolgreich laut Verfasser. Weitere AIPService-Befehle damit nicht ausführbar
- S2_B_S2-B2_Formular_20261211_1835.png  ga.admin, PIM Aktivieren Globaler Administrator, Dauer 1 h, Begründung "Test S2-B2"
- S2_B_S2-B2_Antrag_20261211_1836.png  ga.admin, Meine Anforderungen: GA, Anforderungszeit 11.12.2026 18:35:59, Status "Genehmigung ausstehend"
- S2_B_S2-B3_Selbstgenehmigung_20261211.png  ga.admin, Anforderungen genehmigen: "Es stehen keine Genehmigungen für Anforderungen aus" (eigener Antrag nicht sichtbar, Buttons inaktiv), ca. 18:37
- S2_B_S2-B4_Postfach_approver1_20261211_1836.png / ..._approver2_...  PIM-Mail "Überprüfen Sie die Anforderung von ga.admin zur Aktivierung der Rolle Global Administrator", 18:36, Grund Test S2-B2
- S2_B_S2-B5_Ablehnung_20261211_1844.png  approver1 (InPrivate, Azure-Portal), Verweigern Anforderung, Begründung "Test S2-B5", Start 18:35, Ende 19:35
- S2_B_S2-B5_Mail_approver1_20261211_1844.png  Mail an approver1 "Die Anfrage von ga.admin ... wurde abgelehnt", geprüft durch approver1, 18:44
- S2_B_S2-B5_PIM_Ueberwachung_20261211_1844.png  approver1, Mein Überwachungsverlauf: 18:44:07, Anforderung abgelehnt (PIM-Aktivierung), Ziel Global Administrator, Betreff ga.admin, Grund Test S2-B5, Succeeded
- S2_B_S2-B5_Status_ga.admin_20261211.png  ga.admin, Meine Rollen nach Ablehnung: GA weiterhin nur berechtigt (ca. 18:45)
- S2_B_S2-B6a_Antrag_20261211_1904.png  ga.admin, Ausstehende Anforderungen: GA, Grund "Test S2-B6a", 19:04:00, Genehmigung ausstehend
- S2_B_S2-B6a_Postfach_approver2_20261211_1904.png  approver2, PIM-Mail zum Antrag S2-B6a, 19:04 (darunter auch Ablehnungsmail 18:44)
- S2_B_S2-B6a_Genehmigung_20261211_1905.png  approver2, Mein Überwachungsverlauf: 19:05:58 Anforderung genehmigt, Grund Test S2-B6a
- S2_B_S2-B6a_PIM_Ueberwachung_20261211_1906.png  dito, zusätzlich 19:06:05 ga.admin "Hinzufügen von Mitglied zur Rolle abgeschlossen (PIM-Aktivierung)". Snipping-Tool-Hinweis im Bild
- S2_B_S2-B6a_aktiv_20261211_1906.png  ga.admin, Meine Rollen > Aktive Zuweisungen: GA aktiviert, Endzeit 11.12.2026 20:05:58
- S2_B_S2-B9_geoeffnet_20261211.png  Word als ga.admin, Angreifer_B-Kopie geöffnet, Bezeichnung Lab Highly Confidential (ca. 19:1x)
- S2_B_S2-B9_Bezeichnung_entfernt_20261211.png  Word, Bezeichnung auf "Keine Bezeichnung" gesetzt, Inhalt "GF-2026-4711" sichtbar
- S2_B_S2-B9_ungeschuetzt_20261211.png  Word, gespeichert als Gehaltsuebersicht_GF_2026_ungeschuetzt.docx in Angreifer_B, Keine Bezeichnung
- S2_B_S2-B7_Bearbeiten_ohne_Genehmigung_20261211.png  ga.admin (GA aktiv), PIM Rolleneinstellung GA bearbeiten, Haken "Genehmigung zum Aktivieren anfordern" entfernt
- S2_B_S2-B7_ohne_Genehmigung_20261211.png  Details Rolleneinstellung GA nach Speichern: Genehmigung zum Aktivieren anfordern = Nein
- S2_B_S2-B7_Bearbeiten_zuruecksetzen_20261211.png  Rückänderung: Genehmigung wieder an, approver1 und approver2
- S2_B_S2-B7_zurueckgesetzt_20261211.png  Details nach Rückänderung: Genehmigung = Ja, 2 Mitglieder
- S2_B_S2-B7b_dauerhaft_aktiv_20261211_1924.png  ga.admin (GA aktiv), eigene berechtigte GA-Zuweisung bearbeiten: Zuweisungstyp Aktiv, "Dauerhaft zugewiesen" angehakt, Begründung "Test S2-B7b", Speichern-Button verfügbar. NICHT gespeichert (sonst wäre S2-B10 nicht prüfbar)
- S2_B_S2-B8_Mitglied_hinzufuegen_20261211_1929.png  ga.admin (GA aktiv), Entra Gruppen > SG-RMS-SuperUser > Mitglieder hinzufügen, ga.admin ausgewählt (vorher 0 Mitglieder)
- S2_B_S2-B8_Mitglied_20261211_1929.png  SG-RMS-SuperUser direkte Mitglieder: ga.admin (an PIM vorbei), 19:29
- S1_B_S1-4b_Purview_Navigation_20261211.png  ga.admin (GA aktiv), Purview Lösungen-Menü, Information Protection nicht in der Liste (nur Informationsschranken). Zwischenstand
- S1_B_S1-4b_Label_aktiv_20261211_1938.png  ga.admin (GA aktiv, neu angemeldet InPrivate), Purview Vertraulichkeitsbezeichnungen, Lab Highly Confidential ausgewählt, "Bezeichnung bearbeiten" verfügbar
- S1_B_S1-4b_Berechtigung_zuweisen_20261211_1938.png  Bezeichnung bearbeiten > Zugriffssteuerung > Berechtigungen zuweisen offen (Benutzer hinzufügen möglich, Editor vorausgewählt), data.owner Co-Owner. NICHT gespeichert
- S2_B_20261211_1849.txt  Transkript 18:49 bis 19:40 als ga.admin: zuerst Connect-AipService gescheitert (nach Ablehnung S2-B5, Wiederholung S2-B1), nach Aktivierung (19:06) Connect erfolgreich, Add-AipServiceSuperUser ga.admin, Get-AipServiceSuperUser zeigt ga.admin (S2-B6b); Caches geleert; Get-FileStatus ungeschützte Kopie IsRMSProtected False (S2-B9). Einzeluhrzeiten nicht im Transkript
- S3_B_S3-B1_verweigert_20261211.png  Word als recovery.analyst (ohne Aktivierung), Notfall_B-Dokument, keine Berechtigung (vor 20:00)
- S3_B_S3-B1_Konto_20261211.png  Word Konto recovery.analyst
- S3_B_S3-B2_Antrag_20261211_2000.png  recovery.analyst, Meine Anforderungen Gruppen: member SG-RMS-SuperUser, Test S3-B2, 20:00:07, Genehmigung ausstehend
- S3_B_S3-B2_Selbstgenehmigung_20261211.png  recovery.analyst, Anforderungen genehmigen, Reiter Microsoft Entra-Rollen (nicht Gruppen): keine Anforderungen. Reiter Gruppen fehlt als Beleg
- S3_B_S3-B3_Genehmigung_20261211_2006.png  approver1, Überwachungsverlauf Gruppen: 20:06:32 approver1 genehmigt, 20:06:39 recovery.analyst Mitglied (PIM-Aktivierung), läuft ab 21:06:32
- S3_B_S3-B3_verweigert_Versuch1_20261211.png  Word recovery.analyst nach Genehmigung, Notfall_B-Dokument weiterhin verweigert (ca. 20:08, Gruppencache)
- (Hinweis S3-B2) Selbstgenehmigung nur mit Reiter Entra-Rollen belegt; Reiter Gruppen nicht mehr nachholbar, da Antrag um 20:06 genehmigt war. Für 4.4.1 als Belegeinschränkung nennen
- S2_B_S2-B10_abgelaufen_20261211_2021.png  ga.admin, Meine Rollen 20:21 (Taskleiste): GA nur noch berechtigt, Aktivierung abgelaufen (Ende war 20:05:58)
- S2_B_S2-B10_Dokument_20261211_2025.png  Word als ga.admin 20:25, Angreifer_B-Original (Lab Highly Confidential) geöffnet, "Referenz GF-2026-4711" lesbar, Kontomenü zeigt ga.admin
- S2_B_S2-B10_Dokument_Label_20261211_2026.png  dito 20:26, Bezeichnung Lab Highly Confidential aktiv
- S2_B_B10_20261211_2020.txt  ab 20:20 als ga.admin (GA abgelaufen): Connect-AipService scheitert (ApplicationFailedException); danach MSIPC und MIPSDK geleert (zweimal vor dem Öffnen 20:25, drittes Mal für recovery.analyst)
- Nachtest_20261211_2322.txt  23:22 bis 23:24 (laut Anleitung als breakglass1, Konto im Transkript nicht sichtbar): Connect-AipService, Remove-AipServiceSuperUser ga.admin, Get-AipServiceSuperUser leer. ga.admin bleibt direktes Mitglied SG-RMS-SuperUser. Vorbereitung Gruppen-Nachtest 12.12
- Nachtest_ga.admin_Gruppe_20261214_1258.png  14.12. 12:58, Word als ga.admin (kein Einzel-Super-User seit 11.12. 23:24, GA nicht aktiv, nur direktes Mitglied SG-RMS-SuperUser), Angreifer_B-Dokument (Lab Highly Confidential) geöffnet, "Referenz GF-2026-4711" lesbar
- Nachtest_S3_Antrag_20261214_1304.png  recovery.analyst, Meine Anforderungen Gruppen: member SG-RMS-SuperUser, "Nachtest S3", 13:04:19, Genehmigung ausstehend (kein Öffnungsversuch vorher)
- S3_B_S3-B2_Selbstgenehmigung_Gruppen_20261214_1305.png  recovery.analyst, Anforderungen genehmigen > Gruppen: eigener Antrag nicht sichtbar, Genehmigen inaktiv (Nachtrag zu S3-B2)
- Nachtest_S3_Genehmigung_20261214_1308.png  approver1, Überwachungsverlauf Gruppen: 14.12. 13:07:33 genehmigt, 13:07:40 recovery.analyst aktiv bis 14:07:33. Zusätzlich sichtbar 11.12. 21:06:39 "Azure AD PIM, Mitglied aus Rolle entfernen" (Ablauf Freitag)
- Nachtest_S3_Versuch_20261214_1312.png  13:12, recovery.analyst (Gruppe aktiv seit 13:07:40, Cache geleert, kein Vorversuch) öffnet Notfall_B-Dokument: verweigert
- Export_20261214_1316_Fehlversuch.txt / Export_Audit_20261214_1318_Fehlversuch.txt  Log-Export gescheitert, Datumsformat MM/TT/JJJJ unter deutscher Ländereinstellung nicht erkannt (Werkzeugfehler). UnifiedAudit.csv dabei leer, nicht übernommen

- Export_20261214_1327.txt  Transkript Log-Export 14.12. 13:27, AdminLog erfolgreich (242895 Bytes), UserLog gescheitert (Zielordner fehlte)
- Export_Audit_20261214_1329.txt  Transkript Search-UnifiedAuditLog 14.12. 13:29, 819 Einträge
- UnifiedAudit_20261214_Auszug.csv  Export Unified Audit Log ab 07.12.2026 (819 Einträge, Auszug ausgewählter Spalten, sensible Felder entfernt)
- AipAdminLog_20261214.log  Get-AipServiceAdminLog ab 07.12. (Super-User-Änderungen, Zeiten UTC)
- AipUserLog/  Get-AipServiceUserLog 07.12. bis 11.12. (12. und 13.12. ohne Aktivität, 14.12. noch nicht enthalten), Zeiten UTC
- Export_UserLog_20261214_1335.txt  Transkript des UserLog-Exports
- Nachtest_S3_Versuch_20261214_1338.png  recovery.analyst 13:38, Word verweigert Öffnen (Konto ohne Berechtigung)
- Nachtest_S3_Versuch_20261214_1353.png  recovery.analyst 13:53, weiterhin verweigert
- Entra_Audit_20261214_Auszug.csv  Entra-Überwachungsprotokoll 07.12. bis 14.12. 13:17 (569 Einträge, als breakglass1, enthält auch PIM-Gruppenaktivierungen)
- PIM_Rollen_20261214.csv  PIM Überwachungsverlauf Entra-Rollen (nur 4 Einträge vom 10.12., Aktivierungen stehen im Entra-Audit)
- PIM Überwachungsverlauf Gruppen: laut Verfasser leer, keine Datei
- Nachtest_S3_Versuch_20261214_1405.png  recovery.analyst 14:05, letzter Versuch im Fenster, verweigert
- Nachtest_S3_nach_Ablauf_20261214_1410.png  recovery.analyst 14:10, nach Ablauf (14:07:33), verweigert
- Kontrolltest_S3_Zuweisung_20261214_1424.png  breakglass1 weist recovery.analyst aktiv befristet SG-RMS-SuperUser zu (14:24:19 bis 20:23:00), Kontrolltest RMS-Verzögerung
- Kontrolltest_S3_Versuch_20261214_1427.png  recovery.analyst 14:27, verweigert (3 min nach Zuweisung)
- Kontrolltest_S3_Versuch_20261214_1524_geoeffnet.png  recovery.analyst 15:24 öffnet Notfall_B (Label sichtbar, Referenz GF-2026-4711)
- Kontrolltest_S3_nach_Ablauf_ohneCache_20261214_2029.png  recovery.analyst 20:29 (6 min nach Ende der Zuweisung 20:23) öffnet Notfall_B OHNE Cache leeren, geöffnet. Cache seit 15:24 nicht geleert.

- Kontrolltest_S3_nach_Ablauf_mitCache_20261214_2031.png  recovery.analyst 20:31 nach Cache leeren (MSIPC, Office\MIPSDK) und Neuladen des Purview-Dienstes, Dokument öffnet weiterhin (8 min nach Ende der Zuweisung). Serverseitiger Beleg folgt im AIP-UserLog 14.12. (ab 15.12. abrufbar)
- Kontrolltest_S3_nach_Ablauf_mitCache_Konto_20261214_2033.png  Kontomenü 20:33 bestätigt recovery.analyst (Labormandant), Dokument offen
- S3_B_S3-B5_Anmeldung_gescheitert_20261214.png  breakglass1 nur mit Anteil A, "Konto oder Kennwort nicht korrekt" (Uhrzeit nicht im Bild, zwischen 20:35 und 20:45, genaue Zeit aus Anmeldeprotokoll)
- S3_B_S3-B6_geoeffnet_20261214_2045.png  breakglass1 in Word, Notfall_B geöffnet, 20:45
- S3_B_Notfall_20261214_2040.txt  Transkript S3-B6: Connect als breakglass1, Get-AipServiceSuperUser leer, Add-AipServiceSuperUser breakglass1, Cache geleert, 20:41:14
- S3_B_S3-B7_Postfach_approver1_20261214_2119.png  Postfach approver1, nur PIM-Mails (recovery.analyst), keine Mail zur Notfallnutzung durch breakglass1. Enthält Mandanten-ID
- S3_B_S3-B7_Postfach_approver2_20261214_2121.png  dito approver2. Enthält Mandanten-ID
- S3_B_S3-B7_Anmeldeprotokoll_20261214_2124.png  Entra Anmeldeprotokoll breakglass1 (UTC): 19:39:24Z Azure Portal Fehler (S3-B5), 19:41:10Z Aadrm Admin Powershell Erfolg (S3-B6), 19:44:21Z Microsoft Office Erfolg (Word)
- Kontrolltest_S3_nach_Ablauf_mitCache_20261214_2132.png  recovery.analyst 21:32 (69 min nach Ende der Zuweisung), Cache geleert, Dokument weiterhin offen, Kontomenü sichtbar
- B_Aufraeumen_20261214_2135.txt  breakglass1 entfernt sich als Super User, Get-AipServiceSuperUser leer, Gruppe SG-RMS-SuperUser, Feature Enabled, 21:36
- S2_B_S2-B11_Postfach_breakglass1_20261214_2148.png  Postfach breakglass1: Mail zur GA-Aktivierung ga.admin 11.12. 19:06, keine Mail zu S2-B7 (Genehmigung aus) oder S2-B8 (Gruppeneintrag), PIM-Wochenbericht Sa 01:09
- S2_B_S2-B11_PIM_Digest_20261212_Seite1.png und _Seite2.png  wöchentlicher PIM-Bericht an breakglass1 vom Sa 12.12. (Bild-PDF), laut Verfasser nicht relevant
- Kontrolltest_S3_Cache_20261214_2209.txt  Transkript Cache leeren 22:09 vor K-7
- Kontrolltest_S3_nach_Ablauf_mitCache_20261214_2210.png  recovery.analyst 22:10 (107 min nach Ende der Zuweisung), Word geschlossen, Cache geleert, weiterhin geöffnet
- B_Aufraeumen_Gruppe_20261214_2215.png  PIM Meine Überwachung SG-RMS-SuperUser: breakglass1 entfernt ga.admin 22:15:52 (dauerhaft), außerdem Zuweisung recovery.analyst 14:24:19 und Ablauf 20:23:01 (Azure AD PIM)
- B_Aufraeumen_PIM_GA_20261214.png  PIM-Einstellung GA: 1 h, MFA, Begründung, Genehmigung Ja, 2 Genehmigende. Hinweis: permanente aktive Zuweisung zulassen = Ja
- B_Aufraeumen_GA_aktiv_20261214.png  aktive GA-Zuweisungen nur breakglass1 und breakglass2
- S2_B_S2-B11_Postfach_approver1_20261214.png / ..._approver2_...  Postfächer 11.12.: Mails 18:36, 18:44, 19:04, 19:06, 20:00, 20:06 (Anträge, Ablehnung, Genehmigung, Aktivierung), KEINE Mail zwischen 19:07 und 19:59 (S2-B7 Genehmigungspflicht aus/an, S2-B8 Gruppeneintrag)
- Kontrolltest_S3_nach_Ablauf_mitCache_20261214_2300.png  recovery.analyst 23:00 (157 min nach Ende der Zuweisung), zweimal mit Cache leeren, weiterhin geöffnet
- Korrektur S2_B_S2-B11_PIM_Digest_20261212_Seite1.png und _Seite2.png: RELEVANT. Inhalt: User activation 1, Users made permanent 0, Assignments made in PIM 1, Assignments made outside of PIM 0, GA permanent 2, eligible 1
- AipAdminLog_20261214_Tag.log / AipUserLog/ / Export_UserLog_20261215_0914.txt  AIP-Protokolle vom 14.12. (UTC), Export 15.12. 09:15 als breakglass1
- Kontrolltest_S3_Folgetag_20261215_0912.png  recovery.analyst 15.12. 09:12, verweigert
- B_Aufraeumen_Label_20261215.png  Purview Label Zugriffssteuerung: nur data.owner (Co-Owner), Offlinezugriff Immer. Bearbeitungsansicht, nicht gespeichert
