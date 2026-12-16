# Modellkonfiguration (Durchlauf B)

**Stand** 10.12.2026, 21:30 Uhr, Modellkonfiguration vollständig umgesetzt. Zusammengestellt von Claude aus des Verfassers Screenshots und Transkripten. **☑ von Verfasser bestätigt (11.12.2026)**
**Zweck** Dokumentierte Modellkonfiguration nach Variante B (4.2) für Durchlauf B. Die Tabelle unten ist die Zuordnungstabelle nach 3.3 (Modellelement, Plattformfunktion, Einstellung) und Vorlage für 4.4.1.
**Anleitung** [Modellkonfiguration_Anleitung_20261210.md](../Praxis/Modellkonfiguration_Anleitung_20261210.md)
**Ausgangslage** [Konfiguration_A.md](Konfiguration_A.md). Was hier nicht steht, ist unverändert wie in A.

## Umgesetzte Maßnahmen

| Nr. | Modellelement (Ebene, 4.2) | Plattformfunktion | Einstellung | Beleg | Stand |
|---|---|---|---|---|---|
| M1 | Keine dauerhaft aktive Rolle der *Control Plane*, Öffnung nur mit Freigabe durch *R_A* (Anforderungen 1 bis 3 an die *Bridge*) | Entra PIM, Rolle *Global Administrator* | `ga.admin` berechtigt statt aktiv. Aktivierung max. 1 h, MFA, Begründung, Genehmigung durch `approver1` oder `approver2` | M1_PIM_GA_Aktivierung, M1_PIM_GA_Uebersicht, M1_GA_aktiv, M1_GA_berechtigt, M1_ga.admin_Meine_Rollen | ✅ 10.12. 19:55 |
| M2 | Weitere Rollen mit Zugriff auf die *Bridge* (RMS-Dienst, Labelverwaltung) gleich behandeln | Entra-Rollen, RMS-Rollenadministratoren | keine aktiven Zuweisungen außer `breakglass1/2`, keine RMS-Rollenadministratoren | M1_GA_aktiv, M_B_Kontrolle_20261210_2008.txt | ✅ 10.12. 20:08 |
| M3 | *Bridge* nur über freigabepflichtige Gruppe, *R_B* | PIM für Gruppen, Super-User-Gruppe des RMS-Dienstes | Microsoft-365-Gruppe `SG-RMS-SuperUser`, rollenzuweisbar, ohne Besitzer (Ersteller wurde automatisch Besitzer, entfernt). `recovery.analyst` berechtigtes Mitglied bis 10.12.2027 (PIM-Standard max. 1 Jahr). Aktivierung max. 1 h, MFA, Begründung, Genehmigung durch `approver1` oder `approver2`. `Set-AipServiceSuperUserGroup`, Super-User-Funktion Enabled, keine Einzel-Super-User | M3_Gruppe, M3_Gruppe_Besitzer(_vorher), M3_PIM_Gruppe_Aktivierung, M3_PIM_Gruppe_Zuweisung_*, M_B_20261210_1716.txt | ✅ 10.12. 18:15  |
| M4 | Benachrichtigung der Freigebenden | PIM-Benachrichtigungen | zusätzliche Empfänger `approver1`, `approver2` für Zuweisung und Aktivierung bei GA und `SG-RMS-SuperUser` | M4_PIM_GA_Benachrichtigung, M4_PIM_Gruppe_Benachrichtigung | ✅ 10.12. 18:30 |
| M5 | Notfallweg mit verteiltem Geheimnis, *k* = 2, *n* = 3 (4.2.3) | organisatorisch, Kennwort `breakglass1` | Kennwort aus drei Teilen, Anteile A (`approver1`), B (`approver2`), C (Tresor) mit je zwei Teilen, zwei Anteile reichen. Testanmeldung mit A und B | M5_Kennwort_Formular, M5_Kennwort_zurueckgesetzt, M5_Testlogin_breakglass1 | ✅ 10.12. 17:15 |
| M6 | Nachvollziehbarkeit | Purview Audit, RMS-Admin-Log, Entra-Überwachungsprotokolle | Audit aktiv seit 08.12. (erneut bestätigt 10.12. 21:23), Admin-Log-Export funktioniert, Tagesdaten erst Fr | M_B_Kontrolle_20261210_2008.txt, M_B_Audit_20261210_2123.txt, AipAdminLog_Test_20261210.log (leer) | ✅ 10.12. 21:23 |

## Modellelemente ohne Umsetzung im Labor (Ergebnis nach 3.3)

| Modellelement | Was fehlt oder warum nicht im Labor | Prüfung in B |
|---|---|---|
| *Trust Anchor* als Schlüsselhoheit (*Double Key Encryption*) | braucht einen eigenen DKE-Dienst, analytisch in 4.3 | Grenze in 4.4.1 |
| *Trust Anchor* als getrennte Freigabedomäne (PAM mit *Dual Control*, Idira) | externes System, analytisch in 4.3, Ausblick 6.3 | entfällt |
| Freigaberegeln außerhalb der *Control Plane* (T4, F2) | fehlt, ein aktiver GA kann PIM-Einstellungen und Gruppen ändern | S2-B7, S2-B8 |
| Freigabe *k* von *R_A* mit *k* > 1 | fehlt, in PIM entscheidet der erste Genehmiger | S2-B6 |
| DSD zwischen *R_C* und *R_B* | fehlt als technische Regel | S2-B6, S2-B8 |
| Labelverwaltung als Teil der *Bridge* | keine eigene Freigabe, hängt an denselben Rollen wie M1 und M2 | S1-4 in B |
| Entzug wirkt auf bereits geöffnete Dokumente | fehlt, Nutzungslizenz bleibt im Office-Cache (Befund S3-A4) | S3-B4 |

## Laborgrenzen

- Die Teilung des Notfallkennworts ist eine Näherung an Shamir. Ein Anteil verrät zwei Drittel des Kennworts.
- Verfasser kennt alle Anteile, und das MFA-Verfahren von `breakglass1` liegt auf seinem Gerät.
- `breakglass2` bleibt als dauerhafter GA mit unverändertem Kennwort, um eine Aussperrung zu vermeiden. In 4.4.1 nennen, Restpfad wie `breakglass1`.
- Freigebende und Angreifer werden von derselben Person bedient.
- PIM-Zuweisungsregeln für GA unverändert (permanente aktive Zuweisung weiterhin zulässig). Ein aktivierter GA könnte sich wieder dauerhaft aktiv zuweisen, prüfbar in Durchlauf B.
- Praktischer Hinweis, kein Befund. Exchange Online PowerShell in einem eigenen Fenster starten, nicht im selben Fenster wie AIPService (beide Module bringen unterschiedliche Versionen der Anmeldebibliothek Microsoft.Identity.Client mit). `-DisableWAM` schaltet zusätzlich den Windows-Anmeldebroker ab und dient als Rückfall.

## Befunde während der Einrichtung

- Ersteller einer Microsoft-365-Gruppe wird automatisch Besitzer, auch wenn im Formular keiner gewählt ist. Ein Besitzer kann Mitglieder an PIM vorbei eintragen. Manuell entfernt.
- Eine Gruppe erscheint unter "PIM enabled" erst nach der ersten PIM-Einstellung oder Zuweisung.
- PIM für Gruppen erlaubt standardmäßig höchstens ein Jahr Berechtigung.

## Vor Durchlauf B

Alle Fenster von `ga.admin` schließen, Cache leeren (Cache_leeren.txt), neu anmelden. Administrative Arbeiten nur noch mit `breakglass1` (Anteile A und B).

## Änderungsprotokoll

| Datum, Uhrzeit | Was | Konto |
|---|---|---|
| 10.12.2026 ca. 17:05 | M5 Kennwort von breakglass1 zurückgesetzt, drei Anteile angelegt (Belege M5_Kennwort_Formular, M5_Kennwort_zurueckgesetzt, URL mit Objekt-ID vor Anhang schwärzen) | ga.admin |
| 10.12.2026 ca. 17:15 | M5 Testanmeldung breakglass1 mit Anteil A und B erfolgreich (Beleg M5_Testlogin_breakglass1) | breakglass1 |
| 10.12.2026 ca. 17:20 | M3 Gruppe SG-RMS-SuperUser angelegt (Belege M3_Gruppe_Formular, M3_PIM_Gruppenliste). Hinweis: Anmeldung in diesem Fenster war breakglass1, nicht ga.admin | breakglass1 |
| 10.12.2026 17:17 | Gruppe erstellt (laut Übersicht). Befund: Ersteller breakglass1 wurde automatisch Besitzer, obwohl im Formular keine Besitzer gewählt waren (Beleg M3_Gruppe_Besitzer_vorher) | breakglass1 |
| 10.12.2026 ca. 17:30 | Besitzer breakglass1 aus SG-RMS-SuperUser entfernt, 0 Besitzer | ga.admin |
| 10.12.2026 ca. 17:35 | PIM-Einstellung Member der Gruppe (1 h, MFA, Begründung, Genehmigung approver1/2) und Benachrichtigungen (M4). recovery.analyst berechtigt bis 10.12.2027 | ga.admin |
| 10.12.2026 17:16 bis 18:15 | Set-AipServiceSuperUserGroup SG-RMS-SuperUser, Super-User-Funktion Enabled, keine Einzel-Super-User (M_B_20261210_1716.txt) | ga.admin |
| 10.12.2026 ca. 18:30 | PIM-Einstellung Globaler Administrator: Aktivierung 1 h, MFA, Begründung, Genehmigung approver1/2, Benachrichtigungen (M1, M4). Zuweisungsregeln unverändert (permanent aktiv weiterhin zulässig) | ga.admin |
| 10.12.2026 19:55 | ga.admin Global Administrator von aktiv auf berechtigt (permanent) umgestellt. Aktiv nur noch breakglass1, breakglass2 | breakglass1 |
| 10.12.2026 20:08 | Kontrolle RMS (M2, M6): keine RMS-Rollenadmins, Feature Enabled, Gruppe gesetzt, keine Einzel-Super-User, Admin-Log exportiert. Exchange-Verbindung Werkzeugfehler | breakglass1 |
| 10.12.2026 21:23 | Audit bestätigt (True), Exchange-Verbindung mit -DisableWAM in eigenem Fenster | breakglass1 |
| 10.12.2026 21:28 | Sicht ga.admin: GA nur berechtigt, nicht aktiviert. Modellkonfiguration abgeschlossen | ga.admin |
