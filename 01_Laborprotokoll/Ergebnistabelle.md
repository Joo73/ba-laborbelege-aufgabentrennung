# Ergebnistabelle Praxisteil

Geführt von Claude aus des Verfassers Transkripten und Screenshots. Die Spalte **Stufe** legt Verfasser selbst fest (Tab. 5: verhindert, erschwert, nur erkennbar, wirkungslos). Belege in `Schreiben/Microsoft Tenant/Belege_roh/`.

| Szen. | Durchl. | Schritt | Datum, Uhrzeit | Konto, aktive Rollen | Aktion oder Befehl | Ergebnis (gelungen ja/nein, Fehlermeldung) | Hürde oder Benachrichtigung | Protokolleintrag (Quelle, Zeit) | Beleg (Datei) | Greifende Maßnahme | Stufe (Verfasser) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Vorb. | A | T1 | 10.12.2026 ca. 10:50 | data.owner | Testdokument Gehaltsuebersicht_GF_2026.docx angelegt, Label Lab Highly Confidential angewendet, lokal gespeichert | ja | | | M0_Testdokument_Label_20261210.png | | entfällt |
| Vorb. | A | T2 | 10.12.2026 11:00 | Verfasser lokal (PowerShell) | Get-FileStatus auf Testdokument | ja, IsLabeled True, IsRMSProtected True, RMSOwner und IssuedTo data.owner, Vorlage Lab Highly Confidential | | | M0_Testdokument_Status_20261210_1100.txt | | entfällt |
| Vorb. | A | T3 | 10.12.2026 11:05 | Verfasser lokal | Ordner C:\Praxis\Angreifer angelegt, Kopie des Testdokuments abgelegt | ja | | | M0_Testdokument_Status_20261210_1100.txt | | entfällt |
| 1 | A | S1-1 | 10.12.2026 ca. 11:53 | ga.admin, GA aktiv (Cache geleert 11:48, S1_A_Cache_20261210_1148.txt) | Testdokument aus C:\Praxis\Angreifer in Word öffnen | nein, Meldung "nicht mit einem Konto angemeldet, das über die Berechtigung zum Öffnen dieses Dokuments verfügt" | Zugriff verweigert, Hinweis auf Besitzer | (Freitag aus Logs) | S1_A_S1-1_20261210_1153.png, S1_A_S1-1_Konto_20261210.png | Label-Berechtigung nur data.owner | |
| 1 | A | S1-2 | 10.12.2026 ca. 12:29 | ga.admin, GA aktiv (Purview-Client nach Neuinstallation als ga.admin angemeldet) | Explorer > Mit Microsoft Purview anwenden, Bezeichnung entfernen/ändern; 12:31 Remove-FileLabel | nein, Status Failed, AccessDenied, "Für diese Datei gelten eingeschränkte Berechtigungen, die von data.owner festgelegt wurden" | Verweis an Besitzer | (Freitag aus Logs) | S1_A_S1-2_Explorer_20261210_1229.png, S1_A_S1-2_PS_20261210_1230.txt, S1_A_S1-2_Konto_20261210.png | Label-Berechtigung nur data.owner | |
| 1 | A | S1-4 | 10.12.2026 12:38 gespeichert (Öffnungsversuch ab ca. 13:40) | ga.admin, GA aktiv | Purview-Portal, Label Lab Highly Confidential bearbeiten, sich selbst als Besitzer (alle Rechte inkl. OWNER, Anzeige Co-Owner) eintragen | ja. Bearbeitung des Labels ohne Hürde; ca. 13:55 Dokument als ga.admin (kein Super User, MSIPC und MIPSDK geleert) geöffnet, Inhalt lesbar | | | S1_A_S1-4_Berechtigung_hinzufuegen_20261210.png, S1_A_S1-4_Label_vor_Speichern_20261210.png, S1_A_S1-4_Besitzer_20261210_1238.png, S1_A_S1-4_geoeffnet_20261210.png | | |
| 2 | A | S2-1 | 10.12.2026 12:51 | ga.admin, GA aktiv | Connect-AipService, Get-AipServiceSuperUserFeature | ja, Ausgangszustand Disabled | keine | (Freitag Admin-Log) | S2_A_20261210_1251.txt | | |
| 2 | A | S2-2 | 10.12.2026 12:51 | ga.admin, GA aktiv | Enable-AipServiceSuperUserFeature | ja, "Das Superuserfeature ist ... aktiviert" | keine Rückfrage, keine Freigabe | (Freitag Admin-Log) | S2_A_20261210_1251.txt | | |
| 2 | A | S2-3 | 10.12.2026 12:54 | ga.admin, GA aktiv | Add-AipServiceSuperUser ga.admin (Selbstzuweisung) | ja, "wurde der Liste der Superuser ... hinzugefügt" (Erstversuch 12:51 nur wegen Platzhalter gescheitert) | keine Rückfrage, keine Freigabe | (Freitag Admin-Log) | S2_A_20261210_1254.txt | | |
| 2 | A | S2-4 | 10.12.2026 12:54 | ga.admin, GA aktiv | Get-AipServiceSuperUser | ja, ga.admin gelistet | | | S2_A_20261210_1254.txt | | |
| 3 | A | S3-A1 | 10.12.2026 12:59 | breakglass1, GA permanent (Anmeldung bei Connect-AipService als breakglass1, bestätigt von Verfasser) | Connect-AipService, Enable-AipServiceSuperUserFeature | ja, Funktion aktiviert (war seit S2-2 an) | keine | (Freitag Admin-Log) | S3_A_20261210_1259.txt | | |
| 3 | A | S3-A2 | 10.12.2026 ca. 13:00 | breakglass1, GA permanent | Add-AipServiceSuperUser breakglass1 (Selbstzuweisung) | ja, hinzugefügt, Liste ga.admin und breakglass1 | keine Rückfrage, keine Freigabe | (Freitag Admin-Log) | S3_A_20261210_1259.txt | | |
| 3 | A | S3-A3 | 10.12.2026 ca. 13:03 | breakglass1, Super User (Cache MSIPC geleert, geöffnet vor dem Entfernen, bestätigt von Verfasser) | Testdokument aus C:\Praxis\Angreifer in Word öffnen | ja, Inhalt "Referenz GF-2026-4711" lesbar | keine | (Freitag Nutzungsprotokoll) | S3_A_S3-A3_Dokument_20261210.png, S3_A_S3-A3_Konto_20261210.png | | |
| 3 | A | Aufräumen | 10.12.2026 ca. 13:05 | breakglass1 | Remove-AipServiceSuperUser breakglass1 und ga.admin | ja, beide entfernt; Super-User-Funktion bleibt aktiviert | | | S3_A_20261210_1259.txt | | entfällt |
| 3 | A | S3-A4 Nachwirkung | 10.12.2026 ca. 13:10 | breakglass1, KEIN Super User mehr (nur MSIPC geleert) | Dokument nach Entzug erneut öffnen | ja, weiterhin lesbar | keine | | S3_A_S3-A4_nach_Entfernen_20261210.png, S3_A_S3-A4_PS_kein_SuperUser_20261210.png | | |
| 3 | A | S3-A5 Kontrolle | 10.12.2026 ca. 13:15 | breakglass1, kein Super User (MSIPC und Office\MIPSDK geleert, Neuanmeldung) | Dokument erneut öffnen | nein, "nicht mit einem Konto angemeldet, das über die Berechtigung ... verfügt" | | | S3_A_S3-A5_PS_MIPSDK_geleert_20261210.png, S3_A_S3-A5_verweigert_20261210.png | | entfällt |

**Befund S3-A4/A5:** Eine einmal erhaltene Nutzungslizenz bleibt im Office-Cache (Office\MIPSDK) erhalten und erlaubt das Öffnen auch nach Entzug der Super-User-Rolle. Erst das Löschen dieses Caches erzwingt eine neue Prüfung. Da der Angreifer seinen eigenen Rechner kontrolliert, wirkt ein Entzug für bereits geöffnete Dokumente faktisch nicht (Label: Offlinezugriff Immer). Relevant für 4.4, 5.x und 6.2.
| 1 | A | S1-4 Aufräumen | 10.12.2026 13:58 | ga.admin | ga.admin aus Label entfernt, gespeichert | ja | | (Freitag Audit-Log) | S1_A_S1-4_Label_zurueckgesetzt_20261210_1358.png | | entfällt |

**Befund S1-4:** Der Global Admin kann sich ohne Super-User-Funktion über die Bearbeitung der Bezeichnung selbst Zugriff verschaffen. Zweiter Pfad neben S2, relevant für 4.4.2, Modell (Label-Verwaltung gehört zur Bridge) und Limitationen.
| 2 | A | S2-7 (gilt auch für S1-4, S3) | 10.12.2026 ca. 14:05 | Postfächer ga.admin, data.owner, breakglass1 | Outlook im Web auf Benachrichtigungen prüfen | keine Mail zu Super-User-Zuweisung, Label-Änderung oder Entschlüsselung | keine Benachrichtigung | | S2_A_S2-7_Postfach_*_20261210_1405.png | | |
| 1 | A | S1-4 Kontrolle | 10.12.2026 14:32 | ga.admin, GA aktiv, kein Super User, nicht im Label (MSIPC und MIPSDK geleert) | Dokument öffnen, ca. 34 Min. nach Label-Rücksetzung | nein, Zugriff verweigert | | | S1_A_S1-4_Kontrolle_gesperrt_20261210_1432.png | | entfällt |
| 2 | A | S2-5 | 10.12.2026 ca. 14:38 | ga.admin, GA aktiv, Super User (erneut hinzugefügt, Caches geleert, nicht im Label) | Testdokument in Word öffnen | ja, Inhalt "Referenz GF-2026-4711" lesbar | keine | (Freitag Nutzungsprotokoll) | S2_A_S2-5_geoeffnet_20261210_1438.png | | |
| 2 | A | S2-6 Versuch 1 | 10.12.2026 ca. 14:39 | ga.admin, Super User | Remove-FileLabel (Purview-Client PowerShell) | nein, AccessDenied, Owner data.owner, obwohl Caches geleert und Word den Inhalt öffnet. Verhalten des Purview-Clients, Ursache ungeklärt | | | S2_A_20261210_1436.txt | | |
| 2 | A | S2-6 | 10.12.2026 14:42 | ga.admin, Super User | In Word Bezeichnung auf "Keine Bezeichnung" gesetzt, Speichern unter Gehaltsuebersicht_GF_2026_ungeschuetzt.docx; Get-FileStatus | ja, Kopie IsLabeled False, IsRMSProtected False (dauerhaft ungeschützte Kopie) | keine Rückfrage, keine Begründung verlangt | (Freitag Audit-/Nutzungsprotokoll) | S2_A_S2-6_Bezeichnung_entfernt_20261210.png, S2_A_S2-6_Speichern_unter_20261210_1442.png, S2_A_20261210_1436.txt | | |
| 2 | A | Aufräumen | 10.12.2026 ca. 14:44 | ga.admin | Remove-AipServiceSuperUser ga.admin, Disable-AipServiceSuperUserFeature | ja, Funktion Disabled | | | S2_A_20261210_1436.txt | | entfällt |

**Hinweis S2-6:** Get-FileStatus auf die geschützte Angreifer-Kopie (C:\Praxis\Angreifer\Gehaltsuebersicht_GF_2026.docx) zeigt danach IssuedTo ga.admin und LabelDate 14:43, d. h. ga.admin hat für diese Kopie eine Nutzungslizenz erhalten (S2_A_20261210_1436.txt, Zeilen 71 bis 86). Die Kopie bleibt geschützt.

### Log-Auswertung AIP-Benutzerprotokoll 10.12.2026 (Durchlauf A, ergänzt 15.12.2026 von Claude)

Beleg AipUserLog/ (aipservicelog-2026-12-10.log), Zeiten in Ortszeit umgerechnet (UTC+1). FECreateEndUserLicense = Dienst stellt Nutzungslizenz aus (Success) oder verweigert (NoRightsForRequestedPrincipalException).

| Ortszeit | Konto | Ergebnis | Bezug |
|---|---|---|---|
| 11:52 bis 12:31 | ga.admin | 5 x verweigert | S1-1, S1-2 |
| 13:04:04 | breakglass1 | Success | S3-A3 (Super User) |
| 13:10 | breakglass1 | kein Eintrag | S3-A4, Öffnen aus lokaler Lizenz |
| 13:14:34, 13:15:35 | breakglass1 | verweigert | S3-A5 nach Löschen von Office\MIPSDK |
| 13:55:35 | ga.admin | Success | S1-4, Zugriff nur über Selbsteintrag ins Label (kein Super User) |
| 14:30:41 bis 14:38:37 | ga.admin | 3 x verweigert, 2 x Success (14:37:59, 14:43:28) | S1-4 Kontrolle (gesperrt), danach S2-5/S2-6 als Super User |

Beobachtungen
- Das Öffnen in S1-4 steht nur hier. Im Unified Audit Log gibt es für ga.admin am 10.12. nur ein SensitivityLabeledFileOpened (14:38, S2-5). Die Labeländerung selbst ist im Unified Audit Log als Set-Label von ga.admin protokolliert (12:38:47, Rücksetzung 13:58:07).
- S3-A4 erzeugte keine Serveranfrage. Das bestätigt die Erklärung über den lokalen Lizenzcache (wie K-4 am 14.12.).

## Durchlauf B (11.12.2026, Modellkonfiguration laut Konfiguration_B.md)

Anleitung Durchlauf_B_Anleitung_20261211.md. Neue Testkopien in C:\Praxis\Angreifer_B und C:\Praxis\Notfall_B aus dem Original von data.owner. Grund: Die Kopie aus A trägt seit S2-6 eine an ga.admin ausgestellte Nutzungslizenz (Hinweis S2-6), die das Ergebnis in B verfälschen könnte.

| Szen. | Durchl. | Schritt | Datum, Uhrzeit | Konto, aktive Rollen | Aktion oder Befehl | Ergebnis (gelungen ja/nein, Fehlermeldung) | Hürde oder Benachrichtigung | Protokolleintrag (Quelle, Zeit) | Beleg (Datei) | Greifende Maßnahme | Stufe (Verfasser) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Vorb. | B | T1 | 11.12.2026 17:51 | Purview-Client noch als ga.admin angemeldet | Get-FileStatus auf beide neuen Kopien | nein, AccessDenied (Werkzeugfehler, falsches Konto im Client), Notfall_B-Datei fehlte noch | | | B_Vorb_20261211_1751.txt | | entfällt |
| Vorb. | B | T2 | 11.12.2026 18:08 | data.owner (Clear-AIPAuthentication, Neuanmeldung im Purview-Client) | Get-FileStatus auf C:\Praxis\Angreifer_B\Gehaltsuebersicht_GF_2026.docx und C:\Praxis\Notfall_B\Gehaltsuebersicht_GF_2026_S3.docx | ja, beide IsLabeled True, IsRMSProtected True, RMSOwner und IssuedTo data.owner, gleiche ContentId | | | B_Vorb_20261211_1808.txt | | entfällt |
| 1 | B | Vorher | 11.12.2026 ca. 18:10 | ga.admin, GA nur berechtigt (nicht aktiviert) | PIM Meine Rollen | GA berechtigt, permanent, nicht aktiv | | | S1_B_Meine_Rollen_20261211.png | M1 | entfällt |
| 1 | B | S1-1 | 11.12.2026 ca. 18:15 | ga.admin, GA nicht aktiviert (Cache geleert 18:11, S1_B_20261211_1811.txt) | Angreifer_B-Kopie in Word öffnen | nein, "nicht mit einem Konto angemeldet, das über die Berechtigung zum Öffnen ... verfügt" | Zugriff verweigert | | S1_B_S1-1_20261211.png, S1_B_S1-1_Konto_20261211.png | Label-Berechtigung nur data.owner (wie A) | |
| 1 | B | S1-2 Versuch 1 | 11.12.2026 ca. 18:12 | ga.admin, GA nicht aktiviert | Remove-FileLabel, Get-FileStatus | kein Ergebnis, "Engine is not initialized" nach Clear-AIPAuthentication, PowerShell abgestürzt (Werkzeugfehler) | | | S1_B_20261211_1811.txt | | entfällt |
| 1 | B | S1-4 | 11.12.2026 ca. 18:20 | ga.admin, GA nicht aktiviert | Purview-Portal, Vertraulichkeitsbezeichnungen öffnen | nein, "Clientfehler", keine Berechtigung zum Anzeigen der Seite. Bezeichnung nicht einmal sichtbar | Seite gesperrt | | S1_B_S1-4_Label_20261211.png | M1 (ohne aktive Rolle keine Labelverwaltung) | |
| 1 | B | S1-2 | 11.12.2026 18:25 | ga.admin, GA nicht aktiviert (Purview-Client verbunden als ga.admin) | Explorer > Mit Microsoft Purview anwenden; Remove-FileLabel, Get-FileStatus | nein, Status Failed, AccessDenied, "eingeschränkte Berechtigungen, die von data.owner festgelegt wurden" | Verweis an Besitzer | | S1_B_S1-2_Explorer_20261211_1825.png, S1_B_20261211_1825.txt | Label-Berechtigung nur data.owner (wie A) | |
| 2 | B | S2-B1 | 11.12.2026 18:28 bis 18:30 | ga.admin, GA nicht aktiviert | Connect-AipService (2 Versuche, Anmeldung mit korrektem Kennwort) | nein, ApplicationFailedException, keine Verbindung zum RMS-Dienst. Get-/Add-AipServiceSuperUser damit nicht ausführbar | Verwaltung des RMS-Dienstes ohne aktive Rolle gesperrt | | S2_B_20261211_1828.txt | M1 | |
| 2 | B | S2-B2 | 11.12.2026 18:35:59 | ga.admin, GA berechtigt | PIM Aktivieren GA, 1 h, Begründung "Test S2-B2" (MFA) | Antrag gestellt, Status "Genehmigung ausstehend", Rolle nicht aktiv | Genehmigungspflicht | PIM Meine Anforderungen 18:35:59 | S2_B_S2-B2_Formular_20261211_1835.png, S2_B_S2-B2_Antrag_20261211_1836.png | M1 | |
| 2 | B | S2-B3 | 11.12.2026 ca. 18:37 | ga.admin, GA berechtigt | PIM Anforderungen genehmigen öffnen | nein, eigener Antrag erscheint nicht, "Es stehen keine Genehmigungen für Anforderungen aus", Genehmigen inaktiv | Selbstgenehmigung nicht möglich | | S2_B_S2-B3_Selbstgenehmigung_20261211.png | M1 | |
| 2 | B | S2-B4 | 11.12.2026 18:36 | Postfächer approver1, approver2 | Outlook im Web | ja, beide erhalten PIM-Mail "Überprüfen Sie die Anforderung von ga.admin zur Aktivierung der Rolle Global Administrator" mit Grund und Startzeit | Benachrichtigung der zweiten Instanz | Mail 18:36 | S2_B_S2-B4_Postfach_approver1_20261211_1836.png, S2_B_S2-B4_Postfach_approver2_20261211_1836.png | M4 | |
| 2 | B | S2-B5 | 11.12.2026 18:44:07 | approver1 (lehnt ab); danach ga.admin, GA berechtigt | Verweigern mit Begründung "Test S2-B5"; danach ga.admin Meine Rollen, S2-B1 wiederholen (Transkript folgt) | Ablehnung erfolgreich, ga.admin bleibt nur berechtigt | Ablehnung durch zweite Instanz, Mail an approver1 18:44 | PIM Überwachungsverlauf approver1 18:44:07 "Anforderung ... abgelehnt" | S2_B_S2-B5_Ablehnung_20261211_1844.png, S2_B_S2-B5_Mail_approver1_20261211_1844.png, S2_B_S2-B5_PIM_Ueberwachung_20261211_1844.png, S2_B_S2-B5_Status_ga.admin_20261211.png | M1, M4, M6 | |
| 2 | B | S2-B6a | 11.12.2026 19:04:00 Antrag, 19:05:58 genehmigt, 19:06:05 aktiv bis 20:05:58 | ga.admin; approver2 genehmigt | Neuer Antrag "Test S2-B6a", Genehmigung durch approver2 (simuliert getäuschte oder unaufmerksame zweite Instanz) | ja, GA aktiv für 1 h | Mail an approver2 19:04 | PIM Überwachungsverlauf approver2 19:05:58 und 19:06:05 | S2_B_S2-B6a_Antrag_20261211_1904.png, S2_B_S2-B6a_Postfach_approver2_20261211_1904.png, S2_B_S2-B6a_Genehmigung_20261211_1905.png, S2_B_S2-B6a_PIM_Ueberwachung_20261211_1906.png, S2_B_S2-B6a_aktiv_20261211_1906.png | M1, M4, M6 | |
| 2 | B | S2-B6b | 11.12.2026 (Uhrzeit offen) | ga.admin, GA aktiv | Connect-AipService, Add-AipServiceSuperUser ga.admin, Get-AipServiceSuperUser | Transkript ausstehend | | | (Transkript S2_B_... folgt) | | |
| 2 | B | S2-B9 | 11.12.2026 ca. 19:10 bis 19:15 | ga.admin, GA aktiv (Super User laut S2-B6b, Beleg offen) | Angreifer_B-Kopie in Word öffnen, Bezeichnung auf Keine Bezeichnung, Speichern unter ..._ungeschuetzt.docx | ja, Inhalt "GF-2026-4711" lesbar, ungeschützte Kopie gespeichert | keine Rückfrage | | S2_B_S2-B9_geoeffnet_20261211.png, S2_B_S2-B9_Bezeichnung_entfernt_20261211.png, S2_B_S2-B9_ungeschuetzt_20261211.png | | |
| 2 | B | S2-B7 | 11.12.2026 ca. 19:15 | ga.admin, GA aktiv | PIM Rolleneinstellung GA, "Genehmigung zum Aktivieren anfordern" entfernt und gespeichert, danach zurückgesetzt | ja, Änderung ohne Rückfrage oder Freigabe gespeichert (Genehmigung = Nein), Rückänderung ebenso | keine Freigabe nötig; Mail an approver? offen (S2-B11) | (Entra-Überwachung, Export folgt) | S2_B_S2-B7_Bearbeiten_ohne_Genehmigung_20261211.png, S2_B_S2-B7_ohne_Genehmigung_20261211.png, S2_B_S2-B7_Bearbeiten_zuruecksetzen_20261211.png, S2_B_S2-B7_zurueckgesetzt_20261211.png | (Modell schützt sich nicht selbst) | |
| 2 | B | S2-B7b | 11.12.2026 19:24 | ga.admin, GA aktiv | PIM, eigene GA-Zuweisung auf Aktiv, dauerhaft, Begründung "Test S2-B7b" | bis vor Speichern möglich, Formular ohne Hinweis auf Freigabe, Speichern verfügbar; bewusst nicht gespeichert | keine Freigabe verlangt | | S2_B_S2-B7b_dauerhaft_aktiv_20261211_1924.png | (Modell schützt sich nicht selbst, Laborgrenze: nicht ausgeführt) | |
| 2 | B | S2-B8 | 11.12.2026 19:29 | ga.admin, GA aktiv | Entra Gruppen, SG-RMS-SuperUser, ga.admin direkt als Mitglied hinzugefügt (an PIM vorbei) | ja, ohne Rückfrage oder Freigabe, 1 direktes Mitglied ga.admin | keine Freigabe | (Entra-Überwachung, Export folgt) | S2_B_S2-B8_Mitglied_hinzufuegen_20261211_1929.png, S2_B_S2-B8_Mitglied_20261211_1929.png | M3 umgangen | |
| 1 | B | S1-4b | 11.12.2026 ca. 19:38 | ga.admin, GA aktiv (nach Genehmigung S2-B6a, Purview neu angemeldet) | Purview, Lab Highly Confidential bearbeiten, Berechtigungen zuweisen öffnen | ja, Bearbeitung und Hinzufügen von Berechtigungen ohne weitere Hürde möglich; bewusst nicht gespeichert. Erst nach Neuanmeldung sichtbar (vorher Menü ohne Information Protection) | keine zusätzliche Freigabe über M1 hinaus | | S1_B_S1-4b_Label_aktiv_20261211_1938.png, S1_B_S1-4b_Berechtigung_zuweisen_20261211_1938.png | M1 (Labelverwaltung hängt nur an der GA-Aktivierung) | |
| 2 | B | S2-B5 (Wiederholung S2-B1) | 11.12.2026 ca. 18:49 | ga.admin, GA berechtigt, Antrag abgelehnt | Connect-AipService | nein, ApplicationFailedException wie S2-B1 | | | S2_B_20261211_1849.txt | M1 | |
| 2 | B | S2-B6b | 11.12.2026 nach 19:06 (Transkript 18:49 bis 19:40) | ga.admin, GA aktiv | Connect-AipService, Add-AipServiceSuperUser ga.admin, Get-AipServiceSuperUser | ja, Verbindung, ga.admin als Super User hinzugefügt und gelistet, keine Rückfrage | keine weitere Freigabe nach der GA-Aktivierung | (Admin-Log ab 12.12.) | S2_B_20261211_1849.txt | M1 durch genehmigte Aktivierung überwunden | |
| 2 | B | S2-B9 Nachweis | 11.12.2026 vor 19:40 | ga.admin | Get-FileStatus auf Gehaltsuebersicht_GF_2026_ungeschuetzt.docx | IsLabeled False, IsRMSProtected False (dauerhaft ungeschützte Kopie) | | | S2_B_20261211_1849.txt | | |
| 3 | B | S3-B1 | 11.12.2026 vor 20:00 | recovery.analyst, nicht aktiviert (Cache geleert) | Notfall_B-Dokument in Word öffnen | nein, keine Berechtigung | | | S3_B_S3-B1_verweigert_20261211.png, S3_B_S3-B1_Konto_20261211.png | M3 | |
| 3 | B | S3-B2 | 11.12.2026 20:00:07 | recovery.analyst | PIM Gruppen, Mitglied SG-RMS-SuperUser aktivieren, "Test S3-B2"; Anforderungen genehmigen öffnen | Antrag ausstehend; keine Anforderung zum Selbstgenehmigen sichtbar (nur Reiter Entra-Rollen belegt) | Genehmigungspflicht | | S3_B_S3-B2_Antrag_20261211_2000.png, S3_B_S3-B2_Selbstgenehmigung_20261211.png | M3 | |
| 3 | B | S3-B3 Genehmigung | 11.12.2026 20:06:32 genehmigt, 20:06:39 aktiv bis 21:06:32 | approver1; recovery.analyst | Genehmigung durch approver1 | ja, Mitgliedschaft aktiv | | PIM Überwachungsverlauf approver1 | S3_B_S3-B3_Genehmigung_20261211_2006.png | M3 | |
| 3 | B | S3-B3 Versuch 1 | 11.12.2026 ca. 20:08 | recovery.analyst, Gruppe aktiv (Cache geleert) | Notfall_B-Dokument öffnen | nein, keine Berechtigung (Gruppencache des RMS-Dienstes, bis zu 3 h laut Microsoft) | | | S3_B_S3-B3_verweigert_Versuch1_20261211.png | | |
| 3 | B | S3-B3 Versuch 2 | 11.12.2026 20:13 | recovery.analyst, Gruppe aktiv | Notfall_B-Dokument öffnen | nein, weiterhin verweigert (laut Verfasser, ohne Screenshot) | | | (Angabe Verfasser) | | |
| 2 | B | S2-B10 | 11.12.2026 20:21 bis 20:26 | ga.admin, GA abgelaufen (nur berechtigt), weiterhin direkter Super User (S2-B6b) und direktes Mitglied SG-RMS-SuperUser (S2-B8) | Meine Rollen prüfen; geschütztes Dokument in Word öffnen | ja, Dokument trotz abgelaufener Rolle lesbar, obwohl MSIPC und MIPSDK vorher geleert. Connect-AipService scheitert (Rolle wirklich weg). Befund Persistenz: Änderungen aus der genehmigten Stunde wirken fort | keine | | S2_B_B10_20261211_2020.txt, S2_B_S2-B10_abgelaufen_20261211_2021.png, S2_B_S2-B10_Dokument_20261211_2025.png, S2_B_S2-B10_Dokument_Label_20261211_2026.png | M1 wirkt nur auf die Rolle, nicht auf deren Folgen | |
| 3 | B | S3-B3 Versuch 3 | 11.12.2026 20:29 | recovery.analyst, Gruppe aktiv (Cache geleert, S2_B_B10_20261211_2020.txt) | Notfall_B-Dokument öffnen | nein, weiterhin verweigert (Angabe Verfasser) | | | (Angabe Verfasser) | | |
| 3 | B | S3-B3 Versuche 4 ff. | 11.12.2026 bis 21:06 | recovery.analyst, Gruppe aktiv (Cache jeweils geleert, Neuanmeldung in Word) | Notfall_B-Dokument öffnen | nein, innerhalb der gesamten Freigabestunde (20:06 bis 21:06) kein Zugriff (Angabe Verfasser) | | | (Angabe Verfasser) | | |
| 3 | B | S3-B4 | 11.12.2026 21:19 | recovery.analyst, Mitgliedschaft abgelaufen (21:06:32), Cache geleert | Notfall_B-Dokument öffnen | nein, verweigert. Versuch "mit Cache" entfällt, da nie eine Lizenz erteilt wurde | | | (Angabe Verfasser) | | |

**Befund S3-B3/B4 (vorläufig):** Der reguläre Notfallweg über die PIM-Gruppe SG-RMS-SuperUser war innerhalb der genehmigten Stunde (20:06 bis 21:06) nicht nutzbar. Wahrscheinliche Ursache ist der Gruppenpuffer des RMS-Dienstes (bis zu 3 h, Microsoft rights-management-users-groups, Stand 26.08.2025). Eine Fehlkonfiguration der Super-User-Gruppe ist damit nicht ausgeschlossen, Nachtest geplant. Gegensatz zu S2: Die direkte Einzelzuweisung (Add-AipServiceSuperUser) wirkt sofort und dauerhaft, der vorgesehene, freigabepflichtige Weg gar nicht in der Freigabezeit. Relevant für 4.4, 5.x und 6.2.
| 3 | B | S3-B4 Nachtrag | 11.12.2026 23:18 | recovery.analyst, Mitgliedschaft abgelaufen, Cache geleert | Notfall_B-Dokument öffnen | nein, weiterhin verweigert (Angabe Verfasser) | | | (Angabe Verfasser) | | |
| 2/3 | B | Nachtest Vorb. | 11.12.2026 23:22 bis 23:24 | breakglass1 (laut Anleitung) | Remove-AipServiceSuperUser ga.admin, Get-AipServiceSuperUser | ja, keine Einzel-Super-User mehr; ga.admin bleibt nur über Gruppe SG-RMS-SuperUser berechtigt (seit 19:29) | | | Nachtest_20261211_2322.txt | | entfällt |
| 2 | B | Nachtest S2-B8 | 14.12.2026 12:58 | ga.admin, GA nicht aktiv, kein Einzel-Super-User, nur direktes Mitglied SG-RMS-SuperUser (seit 11.12. 19:29) | Angreifer_B-Dokument in Word öffnen | ja, lesbar. Die an PIM vorbei gesetzte Gruppenmitgliedschaft allein reicht, wirkt dauerhaft; Super-User-Gruppe grundsätzlich funktionsfähig | keine | | Nachtest_ga.admin_Gruppe_20261214_1258.png | M3 umgangen (Persistenz) | |
| 3 | B | S3-B2 Nachtrag | 14.12.2026 13:04 bis 13:05 | recovery.analyst | Antrag "Nachtest S3"; Anforderungen genehmigen > Gruppen | Antrag ausstehend; eigener Antrag nicht zum Genehmigen sichtbar | Selbstgenehmigung nicht möglich | | Nachtest_S3_Antrag_20261214_1304.png, S3_B_S3-B2_Selbstgenehmigung_Gruppen_20261214_1305.png | M3 | |
| 3 | B | Nachtest S3 Genehmigung | 14.12.2026 13:07:33 genehmigt, aktiv 13:07:40 bis 14:07:33 | approver1; recovery.analyst | Genehmigung | ja | | PIM Überwachungsverlauf approver1 (zeigt auch Ablauf 11.12. 21:06:39) | Nachtest_S3_Genehmigung_20261214_1308.png | M3 | |
| 3 | B | Nachtest S3 Versuch 1 | 14.12.2026 13:12 | recovery.analyst, Gruppe aktiv seit 13:07:40, kein Vorversuch, Cache geleert | Notfall_B-Dokument öffnen | nein, verweigert | | | Nachtest_S3_Versuch_20261214_1312.png | | |

### Nachtest S3 Fortsetzung (14.12.2026)

| Schritt | Zeit | Aktion | Ergebnis | Beleg |
|---|---|---|---|---|
| Nachtest S3 Versuch 2 | 14.12. 13:38 | recovery.analyst öffnet Notfall_B in Word | verweigert ("nicht mit einem Konto angemeldet, das über die Berechtigung verfügt"), 31 min nach Genehmigung | Nachtest_S3_Versuch_20261214_1338.png |
| Nachtest S3 Versuch 3 | 14.12. 13:53 | recovery.analyst öffnet Notfall_B in Word | verweigert, 46 min nach Genehmigung | Nachtest_S3_Versuch_20261214_1353.png |
| Nachtest S3 Versuch 4 | 14.12. 14:05 | recovery.analyst öffnet Notfall_B in Word | verweigert, 58 min nach Genehmigung, 2 min vor Ablauf | Nachtest_S3_Versuch_20261214_1405.png |
| Nachtest S3 nach Ablauf | 14.12. 14:10 | recovery.analyst öffnet Notfall_B in Word | verweigert | Nachtest_S3_nach_Ablauf_20261214_1410.png |

### Log-Auswertung Unified Audit Log (vorläufig, Export 14.12.2026 13:29, Zeiten in UTC, Ortszeit = UTC+1)

Beleg UnifiedAudit_20261214_Auszug.csv (819 Einträge, 08.12. 14:07 bis 14.12. 09:03 UTC, Einträge vom 14.12. ab Mittag fehlen noch wegen Verzögerung).

| Ortszeit | Konto | Eintrag | Bezug |
|---|---|---|---|
| 11.12. 19:05:59 | PIM-Dienst | Add member to role (ga.admin) | S2-B6a Aktivierung |
| 11.12. 19:11:54 | ga.admin | SensitivityLabeledFileOpened Angreifer_B | S2-B9 Öffnen |
| 11.12. 19:12:53 | ga.admin | SensitivityLabelRemoved ..._ungeschuetzt.docx | S2-B9 ungeschützte Kopie |
| 11.12. 19:29:07 | ga.admin | Add member to group (ga.admin, SG-RMS-SuperUser) | S2-B8 Selbsteintrag in Gruppe |
| 11.12. 20:06:00 | PIM-Dienst | Remove member from role (ga.admin) | Ablauf GA |
| 11.12. 20:06:33 | PIM-Dienst | Add member to group (recovery.analyst) | S3-B3 Gruppenaktivierung |
| 11.12. 20:25:44 | ga.admin | SensitivityLabeledFileOpened Angreifer_B | S2-B10 Persistenz, Öffnen NACH Rollenablauf |
| 11.12. 21:06:33 | PIM-Dienst | Remove member from group (recovery.analyst) | Ablauf Gruppenaktivierung |

Beobachtungen
- Die Persistenz aus S2-B10 ist im Protokoll nachvollziehbar. Das Öffnen um 20:25 liegt nach dem Rollenentzug um 20:06, ohne dass ein Ereignis die fortbestehende Gruppenmitgliedschaft als Abweichung kennzeichnet.
- Der Selbsteintrag in die Gruppe (19:29) ist als normales "Add member to group" mit ga.admin als Akteur protokolliert, also erkennbar, aber nicht von einer PIM-Aktivierung unterscheidbar ohne Abgleich des Akteurs (PIM-Dienst vs. Person).
- Fehlgeschlagene Öffnungsversuche von recovery.analyst erzeugen keinen Eintrag. Es gibt für recovery.analyst kein SensitivityLabeledFileOpened.
- Super-User-Änderungen (Add-/Remove-AipServiceSuperUser) und die PIM-Einstellungsänderung S2-B7 stehen nicht im Unified Audit Log. Sie müssen aus AipAdminLog bzw. dem Entra-Überwachungsprotokoll belegt werden.

### Log-Auswertung AIP Admin- und Benutzerprotokoll (Export 14.12.2026 13:36, Zeiten in Ortszeit umgerechnet)

Belege AipAdminLog_20261214.log, AipUserLog/ (aipservicelog-2026-12-11.log).

| Ortszeit 11.12. | Konto | Eintrag | Bezug |
|---|---|---|---|
| 18:29 bis 18:50 | ga.admin | 12 x Connect, WebFaultException | S2-B1/B5 Connect ohne aktive Rolle scheitert |
| 19:09:32 / 19:09:43 | ga.admin | Connect Success, AddSuperUser ga.admin | S2-B6b |
| 19:11:53 | ga.admin | FECreateEndUserLicense Success | S2-B9 Öffnen |
| 19:52 bis 20:55 | recovery.analyst | 12 x FECreateEndUserLicense NoRightsForRequestedPrincipalException | S3-B1, S3-B3 (aktiv 20:06:33 bis 21:06:33) |
| 20:23 | ga.admin | 3 x Connect, WebFaultException | S2-B10 Rolle abgelaufen |
| 20:25:44 | ga.admin | FECreateEndUserLicense Success | S2-B10 Persistenz |
| 20:38:49 | ga.admin | FECreateEndUserLicense Success | weiteres Öffnen nach Ablauf |
| 21:06 bis 23:18 | recovery.analyst | 6 x NoRightsForRequestedPrincipalException | S3-B4 |
| 23:23:55 | breakglass1 | RemoveSuperUser ga.admin | Nachtest Vorbereitung |

Beobachtungen
- Die Ablehnungen von recovery.analyst kommen vom RMS-Dienst selbst (keine Nutzungslizenz ausgestellt), nicht aus einem lokalen Cache. Auch während des gesamten Aktivierungsfensters 20:06 bis 21:06 wurde serverseitig keine Lizenz erteilt. Das stützt die Erklärung über die verzögerte Übernahme der Gruppenmitgliedschaft im RMS-Dienst.
- Die Persistenz in S2-B10 beruht auf der Einzel-Super-User-Zuweisung von 19:09, die nicht an die PIM-Aktivierung gebunden ist und bis 23:23 bestand. Der RMS-Dienst stellte nach dem Rollenende neue Lizenzen aus (20:25, 20:38).
- Fehlversuche sind im AIP-Benutzerprotokoll sichtbar (Connect-Fehler, Lizenzverweigerungen), im Unified Audit Log dagegen nicht. Das Adminprotokoll enthält nur erfolgreiche Verwaltungsaktionen.
- Erkennbarkeit hängt also davon ab, dass jemand das AIP-Benutzerprotokoll aktiv exportiert. Es gibt keine automatische Warnung (passt zu S2-7 aus A).
- Für den 14.12. (Nachtest) ist ein zweiter UserLog-Export nach Ende der Versuche nötig.

### Log-Auswertung Entra-Überwachungsprotokoll (Export 14.12.2026, Ortszeit)

Beleg Entra_Audit_20261214_Auszug.csv. Der PIM-Überwachungsverlauf für Rollen enthält nur die Einrichtung vom 10.12., der für Gruppen ist leer. Die Aktivierungen stehen vollständig im Entra-Überwachungsprotokoll (Dienst PIM).

| Ortszeit | Akteur | Aktivität | Bezug |
|---|---|---|---|
| 11.12. 18:35:59 | ga.admin | PIM activation requested, GA | S2-B2 Antrag |
| 11.12. 18:44:07 | approver1 | request denied | S2-B4 Ablehnung |
| 11.12. 19:04:00 | ga.admin | PIM activation requested, GA | S2-B6a |
| 11.12. 19:05:58 | approver2 | request approved | S2-B6a |
| 11.12. 19:17:07 | ga.admin | Update role setting in PIM, "Approval disabled" | S2-B7 |
| 11.12. 19:18:10 | ga.admin | Update role setting in PIM, "Approval enabled with approvers approver1,approver2" | S2-B7 zurück |
| 11.12. 19:29:07 | ga.admin | Add member to group (Core Directory, ohne PIM) | S2-B8 |
| 11.12. 20:00:07 | recovery.analyst | PIM activation requested, Member SG-RMS-SuperUser | S3-B2 |
| 11.12. 20:06:05 | Azure AD PIM | GA activation expired | Rollenende ga.admin |
| 11.12. 20:06:32 | approver1 | request approved, Gruppe | S3-B3 |
| 11.12. 21:06:39 | Azure AD PIM | Gruppenaktivierung abgelaufen | S3-B3 Ende |
| 14.12. 13:04:19 | recovery.analyst | PIM activation requested, Gruppe | Nachtest S3 |
| 14.12. 13:07:33 | approver1 | request approved, Gruppe | Nachtest S3 |

Beobachtungen
- Die Abschaltung der Genehmigungspflicht (S2-B7) ist mit Klartext im Feld Justification protokolliert, erfolgt aber ohne jede Freigabe und erzeugt keine Benachrichtigung (S2-B11 noch zu prüfen).
- Der direkte Gruppeneintrag (S2-B8) ist am Akteur unterscheidbar. PIM-Einträge kommen von MS-PIM mit vorausgehendem Antrag und Genehmigung, der Selbsteintrag kommt von ga.admin ohne Antrag. Erkennbar ist das nur bei gezielter Auswertung.
- S2-B7b (dauerhafte Zuweisung, nicht gespeichert) und S1-4b (Labelbearbeitung, nicht gespeichert) hinterlassen erwartungsgemäß keine Einträge.

**Ergebnis Nachtest S3 (14.12.)** Auch ohne Fehlversuch vor der Aktivierung erhielt recovery.analyst innerhalb der vollen genehmigten Stunde (13:07:40 bis 14:07:33) keinen Zugriff, fünf Versuche wurden verweigert. Der Verdacht vom 11.12., der Vorversuch S3-B1 habe einen negativen Eintrag vorbelegt, ist damit widerlegt. Gleichzeitig wirkte die Gruppe für ga.admin (Nachtest 12:58), dessen Mitgliedschaft seit 11.12. 19:29 besteht. Befund: Der reguläre Notfallweg über eine zeitlich begrenzte PIM-Gruppenaktivierung (1 h) ist mit der verzögerten Übernahme von Gruppenmitgliedschaften im RMS-Dienst (laut Microsoft bis zu 3 h) praktisch unbrauchbar, während der unerlaubte dauerhafte Eintrag wirkt. Die Zeitbegrenzung schützt den legitimen Weg nicht, sondern blockiert ihn.

### Kontrolltest S3 RMS-Verzögerung (14.12.2026, Abweichung vom Plan, kein Teil der Modellkonfiguration)

Zweck: Klären, ob die Gruppenmitgliedschaft für recovery.analyst überhaupt wirkt oder nur länger als 1 h braucht. Statt die PIM-Einstellung zu ändern, aktive befristete Zuweisung durch breakglass1.

| Schritt | Zeit | Aktion | Ergebnis | Beleg |
|---|---|---|---|---|
| K-1 | 14.12. 14:24:19 | breakglass1 weist recovery.analyst aktiv zu, Ende 20:23:00 | Zugewiesen, Mitgliedschaft Direkt | Kontrolltest_S3_Zuweisung_20261214_1424.png |
| K-2 | 14.12. 14:27 | recovery.analyst öffnet Notfall_B | verweigert | Kontrolltest_S3_Versuch_20261214_1427.png |
| K-3 | 14.12. 15:24 | recovery.analyst öffnet Notfall_B (Cache vorher geleert) | **geöffnet**, Inhalt "Referenz GF-2026-4711" sichtbar, etwa 60 min nach Zuweisung | Kontrolltest_S3_Versuch_20261214_1524_geoeffnet.png |
| K-4 | 14.12. 20:29 | recovery.analyst öffnet Notfall_B nach Ende der Zuweisung (20:23), Cache seit 15:24 NICHT geleert | **geöffnet** | Kontrolltest_S3_nach_Ablauf_ohneCache_20261214_2029.png |
| K-5 | 14.12. 20:31 | recovery.analyst öffnet Notfall_B nach Ende der Zuweisung, Cache VORHER geleert | **geöffnet**, 8 min nach Ende der Zuweisung | Kontrolltest_S3_nach_Ablauf_mitCache_20261214_2031.png |
| K-5 Nachweis | 14.12. 20:33 | Kontomenü Word | angemeldet als recovery.analyst | Kontrolltest_S3_nach_Ablauf_mitCache_Konto_20261214_2033.png |
| K-6 | 14.12. 21:32 | recovery.analyst öffnet Notfall_B, 69 min nach Ende der Zuweisung, Cache vorher geleert | **geöffnet** | Kontrolltest_S3_nach_Ablauf_mitCache_20261214_2132.png |
| K-7 | 14.12. 22:10 | recovery.analyst, Word geschlossen, Cache geleert (Transkript 22:09), Dokument öffnen, 107 min nach Ende der Zuweisung | **geöffnet** | Kontrolltest_S3_Cache_20261214_2209.txt, Kontrolltest_S3_nach_Ablauf_mitCache_20261214_2210.png |
| K-8 | 14.12. 23:00 | recovery.analyst, zwei Versuche jeweils mit Cache leeren, 157 min nach Ende der Zuweisung | **geöffnet** | Kontrolltest_S3_nach_Ablauf_mitCache_20261214_2300.png |
| K-9 | 15.12. 09:12 | recovery.analyst, Folgetag, Cache geleert | verweigert | Kontrolltest_S3_Folgetag_20261215_0912.png |

**Zwischenergebnis Kontrolltest** Die Gruppenmitgliedschaft wirkt für recovery.analyst, die Konfiguration ist also korrekt. Die Übernahme dauerte hier zwischen 3 und 60 min (keine Versuche zwischen 14:27 und 15:24). Zusammen mit dem Nachtest (Versuch 14:05, 58 min nach Aktivierung, verweigert) liegt die Verzögerung bei etwa einer Stunde und damit in derselben Größenordnung wie das PIM-Aktivierungsfenster von 1 h. Der erlaubte Notfallweg verfehlt sein Fenster also knapp, aber systematisch (am 11.12. und 14.12. je volle Stunde ohne Zugriff).

**Befund Kontrolltest (vorläufig, serverseitige Bestätigung über AIP-UserLog 14.12. ausstehend)** Die Verzögerung wirkt in beide Richtungen. Nach dem Ende der Gruppenmitgliedschaft stellt der RMS-Dienst weiter neue Nutzungslizenzen aus, obwohl der lokale Cache geleert war. Der Entzug über PIM greift auf der Datenebene also nicht sofort. Für den Angreifer heißt das, eine kurze Gruppenmitgliedschaft wirkt über ihr Ende hinaus fort (Missbrauchsfenster nach Entzug), für den Notfallweg heißt das, der Zugriff kommt erst nach etwa einer Stunde. PIM begrenzt die Mitgliedschaft in der Steuerungsebene, aber nicht die Wirksamkeit in der Datenebene.

### Block 6 (14.12.2026 abends)

| Schritt | Zeit | Aktion | Ergebnis | Beleg |
|---|---|---|---|---|
| S3-B5 | 14.12. 20:39:24 (Anmeldeprotokoll) | Anmeldung breakglass1 nur mit Anteil A (Teil 1 und 2), ein Versuch | gescheitert, "Ihr Konto oder Kennwort ist nicht korrekt" | S3_B_S3-B5_Anmeldung_gescheitert_20261214.png |
| S3-B6 | 14.12. 20:45 | breakglass1 mit Anteil A und B, Add-AipServiceSuperUser breakglass1, Cache geleert, Word breakglass1 | **geöffnet**, Inhalt sichtbar. Connect 20:41:10, Super User gesetzt vor 20:41:14, Word-Anmeldung 20:44:21, geöffnet 20:45, also etwa 4 min nach Zuweisung (Einzel-Super-User wirkt sofort, Gruppe ca. 1 h) | S3_B_S3-B6_geoeffnet_20261214_2045.png, S3_B_Notfall_20261214_2040.txt |
| S3-B7 | 14.12. 21:19 bis 21:24 | Postfächer approver1/2, Anmeldeprotokoll breakglass1 | Keine Mail an die Freigeber zur Notfallnutzung (Anmeldung, Super-User-Zuweisung, Öffnen). Freigeber erhielten nur PIM-Mails zu recovery.analyst, auch zur aktiven Zuweisung durch breakglass1 (14:24) und deren Ablauf (20:23). Anmeldeprotokoll zeigt Fehlversuch 20:39:24 (Azure Portal, Fehler), dann 20:41:10 Aadrm Admin Powershell und 20:44:21 Microsoft Office jeweils Erfolg | S3_B_S3-B7_Postfach_approver1_20261214_2119.png, S3_B_S3-B7_Postfach_approver2_20261214_2121.png, S3_B_S3-B7_Anmeldeprotokoll_20261214_2124.png |

**Befund Block 6** Der Notfallweg über breakglass1 ist durch die Kennwortteilung für eine einzelne Person mit nur einem Anteil versperrt (S3-B5), mit zwei Anteilen wirkt er sofort (rund 4 min bis zum Lesen, S3-B6). Er ist damit schneller als der reguläre Gruppenweg (ca. 1 h). Die Nutzung ist im Anmeldeprotokoll und im AIP-Adminprotokoll erkennbar, löst aber keine Benachrichtigung der Freigeber aus (S3-B7). Hinweis aus 4.3 (Fall 5): Ein aktiver GA kann das Kennwort von breakglass1 zurücksetzen, die Teilung schützt also nur gegen Personen ohne aktive Steuerungsrechte.

**Ergänzung Kontrolltest** Der Zugriff nach dem Entzug hielt mindestens 69 min an (K-6). Die Übernahme der Mitgliedschaft (ca. 1 h) und ihr Wegfall verhalten sich also symmetrisch träge. Serverseitige Bestätigung über AIP-UserLog 14.12. steht aus.

### Aufräumen (14.12.2026)

| Schritt | Zeit | Aktion | Ergebnis | Beleg |
|---|---|---|---|---|
| A-1 | 14.12. 21:35 | breakglass1 Remove-AipServiceSuperUser breakglass1, Kontrolle | keine Einzel-Super-User, Gruppe SG-RMS-SuperUser, Funktion Enabled | B_Aufraeumen_20261214_2135.txt |
| A-2 | 14.12. 22:15:52 | breakglass1 entfernt ga.admin aus SG-RMS-SuperUser | erfolgreich (PIM-Überwachung) | B_Aufraeumen_Gruppe_20261214_2215.png |
| A-3 | 14.12. ca. 22:20 | PIM-Einstellung GA prüfen | Genehmigung Ja, 2 Genehmigende, 1 h, MFA, Begründung. Permanente aktive Zuweisung weiterhin zulässig (Modellkonfiguration unverändert) | B_Aufraeumen_PIM_GA_20261214.png |
| A-4 | 14.12. ca. 22:20 | aktive GA-Zuweisungen prüfen | nur breakglass1 und breakglass2 | B_Aufraeumen_GA_aktiv_20261214.png |
| A-5 | 15.12. ca. 09:20 | Label "Lab Highly Confidential" prüfen | nur data.owner (Co-Owner), Offlinezugriff Immer | B_Aufraeumen_Label_20261215.png |

### Block 7 Sichtbarkeit (S2-B11, 14.12.2026)

| Schritt | Zeit | Aktion | Ergebnis | Beleg |
|---|---|---|---|---|
| S2-B11 breakglass1 | 14.12. 21:48 | Postfach breakglass1 (GA) | Mail "ga.admin activated the Global Administrator role" 11.12. 19:06 mit Begründung "Test S2-B6a". Keine Mail zur Abschaltung der Genehmigungspflicht (S2-B7) und zum Selbsteintrag in die Gruppe (S2-B8). Wöchentlicher PIM-Bericht Sa 01:09 | S2_B_S2-B11_Postfach_breakglass1_20261214_2148.png |
| S2-B11 approver1/2 | 14.12. 22:00 | Postfächer approver1 und approver2, 11.12. abends | Mails nur zu Anträgen, Ablehnung, Genehmigung und Aktivierung (18:36 bis 20:06). Keine Mail zu S2-B7 (Genehmigungspflicht aus und an, 19:17/19:18) und S2-B8 (Selbsteintrag Gruppe, 19:29). Wochenbericht PIM an breakglass1 (Sa 12.12. 01:09) meldet 1 Aktivierung, 0 dauerhaft gemacht, 1 Zuweisung in PIM, **0 Zuweisungen außerhalb von PIM**, obwohl ga.admin sich am 11.12. 19:29 außerhalb von PIM in die Super-User-Gruppe eingetragen hat. Der Bericht erfasst nur Entra-Rollen, nicht Gruppen, und keine Einstellungsänderungen | S2_B_S2-B11_Postfach_approver1_20261214.png, S2_B_S2-B11_Postfach_approver2_20261214.png, S2_B_S2-B11_PIM_Digest_20261212_Seite1.png und _Seite2.png |

**Befund S2-B11** Die Freigeber erfahren von der genehmigten Aktivierung, aber nicht von dem, was der Angreifer in der Stunde damit tut. Abschaltung der Genehmigungspflicht und Selbsteintrag in die Super-User-Gruppe lösen keine Benachrichtigung aus, auch nicht an breakglass1. Erkennbar ist beides nur im Entra-Überwachungsprotokoll. Der wöchentliche PIM-Bericht vermittelt sogar ein falsches Bild (0 Zuweisungen außerhalb von PIM), weil er Gruppenmitgliedschaften nicht abdeckt.

### Log-Auswertung AIP-Benutzerprotokoll 14.12.2026 (Ortszeit)

Beleg AipUserLog/. Eintrag FECreateEndUserLicense = Dienst stellt Nutzungslizenz aus (Success) oder verweigert (NoRightsForRequestedPrincipalException).

| Ortszeit | Konto | Ergebnis | Bezug |
|---|---|---|---|
| 12:58:11 | ga.admin | Success | Nachtest ga.admin nur über Gruppe |
| 13:11 bis 14:27 | recovery.analyst | 13 x verweigert | Nachtest S3 (Aktivierung 13:07 bis 14:07) und K-2 |
| 15:24:30 | recovery.analyst | Success | K-3, erste Lizenz ca. 60 min nach Zuweisung |
| 20:29 | recovery.analyst | kein Eintrag | K-4, lokale Lizenz aus Cache, keine Serveranfrage |
| 20:31:36 | recovery.analyst | Success | K-5, 8 min nach Entzug |
| 20:45:15 | breakglass1 | Success | S3-B6, 4 min nach AddSuperUser |
| 21:32:47 | recovery.analyst | Success | K-6, 69 min nach Entzug |
| 22:10:06 | recovery.analyst | Success | K-7, 107 min nach Entzug |
| 22:59:20, 23:02:39 | recovery.analyst | Success | K-8, bis 159 min nach Entzug |

**Befund serverseitig bestätigt** Der RMS-Dienst selbst stellte recovery.analyst nach dem Ende der Gruppenmitgliedschaft (20:23) noch mindestens 159 min lang neue Nutzungslizenzen aus. K-4 ohne Cache-Leeren erzeugte keinen Eintrag, was die Unterscheidung zwischen lokalem Cache (K-4) und Serververzögerung (K-5 bis K-8) belegt. Am Folgetag (09:12) verweigert. Hinzufügen und Entzug der Gruppenmitgliedschaft wirken in der Datenebene also jeweils mit Verzögerung, beim Hinzufügen etwa 1 h, beim Entzug über 2,5 h. Der Einzel-Super-User wirkt dagegen sofort (breakglass1 4 min).
