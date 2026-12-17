# Modellkonfiguration M1 bis M6, Schrittanleitung für Do 10.12.2026

**Stand** 10.12.2026, Entwurf von Claude
**Grundlage** Praxisteil_Ablauf_KW50.md (Abschnitt Mittwoch), 4.2 Referenzmodell Fassung 1.2 (Variante B), Befunde aus Durchlauf A
**Domain** `BATestlabor.onmicrosoft.com`

## Abweichungen gegenüber dem Plan vom 07.12. und warum

| Punkt | Plan 07.12. | Heute | Grund |
|---|---|---|---|
| M5 Notfallkonto | Kennwort aus zwei Hälften (2 von 2) | Kennwort aus drei Teilen, drei Anteile mit je zwei Teilen, zwei beliebige Anteile reichen (2 von 3) | 4.2.3 legt *k* = 2, *n* = 3 fest. Echtes Shamir wäre im Labor unnötig aufwendig, die Teilung ist eine Näherung (ein Anteil verrät zwei Drittel des Kennworts). In 4.4.1 nennen |
| M3 Gruppe | Sicherheitsgruppe | **Microsoft-365-Gruppe**, rollenzuweisbar | `Set-AipServiceSuperUserGroup` verlangt eine Gruppe mit E-Mail-Adresse. In Entra angelegte Sicherheitsgruppen haben keine. PIM für Gruppen unterstützt Sicherheits- und Microsoft-365-Gruppen. Rollenzuweisbar heißt, nur GA, PRA und Gruppenbesitzer können die Gruppe verwalten |
| M2 | PIM-Einstellungen für vier weitere Rollen | Kontrolle, dass außer den Notfallkonten niemand eine aktive Rolle hat, plus Labelverwaltung | Ohne aktive Rolle kann sich `ga.admin` keine weitere Rolle geben. Die Labelverwaltung gehört laut Befund S1-4 zur *Bridge* und hängt in Microsoft 365 an denselben Rollen (GA, Compliance Administrator, Compliance Data Administrator, Azure Information Protection Administrator) |
| Reihenfolge | M1 bis M6 | M5, M3, M1/M4, Umstellung M1, M2, M6 | Alles, was eine aktive GA-Rolle braucht, kommt vor der Umstellung von `ga.admin` |

## Schritt 0 Vorbereitung (5 Min.)

PowerShell 5.1 normal öffnen. **Für Schritt 1 KEIN Transkript**, weil dort ein Kennwort entsteht. Transkript erst ab Schritt 2.

## Schritt 1 M5 Notfallkonto `breakglass1` (ca. 20 Min.)

**1a Kennwort und Anteile erzeugen** (PowerShell ohne Transkript, nichts davon hochladen)

```powershell
$z = [char[]]'ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789'
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$b = New-Object byte[] 24
$rng.GetBytes($b)
$pw = -join ($b | ForEach-Object { $z[$_ % $z.Length] })
$p1 = $pw.Substring(0,8); $p2 = $pw.Substring(8,8); $p3 = $pw.Substring(16,8)
New-Item -ItemType Directory -Path "C:\Praxis_Geheim" -Force | Out-Null
"Anteil A (approver1)  Teil1=$p1  Teil2=$p2" | Set-Content "C:\Praxis_Geheim\Anteil_A_approver1.txt"
"Anteil B (approver2)  Teil2=$p2  Teil3=$p3" | Set-Content "C:\Praxis_Geheim\Anteil_B_approver2.txt"
"Anteil C (Tresor)     Teil1=$p1  Teil3=$p3" | Set-Content "C:\Praxis_Geheim\Anteil_C_Tresor.txt"
Set-Clipboard -Value $pw
```

Das Kennwort liegt jetzt in der Zwischenablage. Kennwort = Teil1 + Teil2 + Teil3 hintereinander, ohne Leerzeichen.

**1b Kennwort setzen** (als `ga.admin`)
Microsoft 365 Admin Center > *Benutzer > Aktive Benutzer* > `breakglass1` > *Kennwort zurücksetzen*. Haken bei *Kennwort automatisch erstellen* **entfernen**, mit Strg+V einfügen, Haken bei *Benutzer muss das Kennwort bei der ersten Anmeldung ändern* **entfernen**, *Kennwort zurücksetzen*.
Screenshot nur der Erfolgsmeldung ohne Kennwort, `M5_Kennwort_zurueckgesetzt_20261210.png`.

Danach in PowerShell
```powershell
Set-Clipboard -Value " "
Remove-Variable pw, p1, p2, p3, b
```

**1c Testanmeldung mit zwei Anteilen.** InPrivate-Fenster, https://entra.microsoft.com, als `breakglass1@BATestlabor.onmicrosoft.com`. Kennwort aus Anteil A und B zusammensetzen (Teil1 aus A, Teil2, Teil3 aus B). Nach der Anmeldung Screenshot oben rechts mit Kontoname, `M5_Testlogin_breakglass1_20261210.png`. Fenster offen lassen, es wird in Schritt 4 gebraucht.

**Laborgrenze für 4.4.1** Verfasser kennt alle drei Anteile, und das MFA-Verfahren von `breakglass1` liegt auf seinem Gerät. In einer Organisation lägen die Anteile bei drei Personen und das zweite Merkmal (etwa ein FIDO2-Schlüssel) im Tresor.

## Ab hier Transkript

```powershell
Start-Transcript -Path "C:\Praxis\Logs\M_B_$(Get-Date -Format yyyyMMdd_HHmm).txt"
```

## Schritt 2 M3 Super-User-Gruppe (ca. 40 Min., als `ga.admin`)

**2a Gruppe anlegen.** Entra Admin Center > *Gruppen > Alle Gruppen > Neue Gruppe*
- Gruppentyp **Microsoft 365**
- Gruppenname `SG-RMS-SuperUser`, E-Mail-Adresse der Gruppe `SG-RMS-SuperUser`
- *Microsoft Entra-Rollen können der Gruppe zugewiesen werden* **Ja**
- Mitgliedschaftstyp *Zugewiesen*, **keine Besitzer, keine Mitglieder**
- *Erstellen*. Danach die Gruppe öffnen, Reiter *Besitzer*. Steht dort `ga.admin`, entfernen (ein Besitzer könnte Mitglieder an PIM vorbei eintragen).
Screenshot der Übersichtsseite der Gruppe, `M3_Gruppe_20261210.png`.

**2b PIM für die Gruppe einschalten.** Entra Admin Center > *ID Governance > Privileged Identity Management > Gruppen > Gruppen ermitteln*, `SG-RMS-SuperUser` anhaken, *Gruppen verwalten*.

**2c Einstellungen für Mitglieder.** PIM > *Gruppen* > `SG-RMS-SuperUser` > *Einstellungen* > **Member** > *Bearbeiten*
- Reiter *Aktivierung* Maximale Dauer **1 Stunde**, *Azure MFA erforderlich*, *Begründung erforderlich*, **Genehmigung zur Aktivierung anfordern**, Genehmiger `approver1` und `approver2`
- Reiter *Zuweisung* unverändert lassen
- Reiter *Benachrichtigung* (M4) bei allen drei Blöcken (Zuweisung als berechtigt, Zuweisung als aktiv, Aktivierung) unter *Zusätzliche Empfänger* `approver1@BATestlabor.onmicrosoft.com` und `approver2@BATestlabor.onmicrosoft.com` eintragen
- *Aktualisieren*
Screenshots `M3_PIM_Gruppe_Aktivierung_20261210.png`, `M4_PIM_Gruppe_Benachrichtigung_20261210.png`.

**2d `recovery.analyst` berechtigt eintragen.** PIM > *Gruppen* > `SG-RMS-SuperUser` > *Zuweisungen > Zuweisungen hinzufügen*, Rolle **Mitglied**, `recovery.analyst`, *Weiter*, Zuweisungstyp **Berechtigt**, *Dauerhaft berechtigt*, *Zuweisen*.
Screenshot Reiter *Berechtigte Zuweisungen*, `M3_PIM_Gruppe_recovery.analyst_20261210.png`.

**2e Gruppe beim RMS-Dienst eintragen** (PowerShell, Transkript läuft, Anmeldung als `ga.admin`)

```powershell
Connect-AipService
Set-AipServiceSuperUserGroup -GroupEmailAddress "SG-RMS-SuperUser@BATestlabor.onmicrosoft.com"
Enable-AipServiceSuperUserFeature
Get-AipServiceSuperUserFeature
Get-AipServiceSuperUserGroup
Get-AipServiceSuperUser
```

Erwartet `Enabled`, die Gruppenadresse und bei `Get-AipServiceSuperUser` **keine Ausgabe**. Meldet `Set-AipServiceSuperUserGroup`, die Gruppe existiere nicht, 10 bis 15 Minuten warten (das Postfach der Gruppe wird noch angelegt) und in der Zeit Schritt 3 machen.

## Schritt 3 M1 und M4 Einstellungen für Global Administrator (ca. 15 Min., als `ga.admin`)

PIM > *Microsoft Entra-Rollen > Einstellungen* > **Globaler Administrator** > *Bearbeiten*
- Reiter *Aktivierung* Maximale Dauer **1 Stunde**, *Azure MFA erforderlich*, *Begründung erforderlich*, **Genehmigung zur Aktivierung anfordern**, Genehmiger `approver1` und `approver2`
- Reiter *Zuweisung* unverändert
- Reiter *Benachrichtigung* (M4) bei allen drei Blöcken zusätzliche Empfänger `approver1@BATestlabor.onmicrosoft.com` und `approver2@BATestlabor.onmicrosoft.com`
- *Aktualisieren*
Screenshots `M1_PIM_GA_Aktivierung_20261210.png`, `M4_PIM_GA_Benachrichtigung_20261210.png`.

## Schritt 4 M1 `ga.admin` auf berechtigt umstellen (ca. 10 Min., als `breakglass1`)

Im InPrivate-Fenster aus 1c (angemeldet als `breakglass1`).
1. PIM > *Microsoft Entra-Rollen > Zuweisungen > Zuweisungen hinzufügen*, Rolle **Globaler Administrator**, Mitglied `ga.admin`, *Weiter*, Zuweisungstyp **Berechtigt**, *Dauerhaft berechtigt*, *Zuweisen*.
2. Reiter *Aktive Zuweisungen*, Zeile `ga.admin` (Globaler Administrator) > *Entfernen* > bestätigen.
3. Kontrolle. Aktive Zuweisungen GA nur noch `breakglass1` und `breakglass2`, berechtigt nur `ga.admin`.
Screenshots `M1_GA_aktiv_20261210.png` und `M1_GA_berechtigt_20261210.png`.

Sollte das Entfernen scheitern, nichts weiter versuchen und mir die Meldung schicken. `breakglass2` bleibt unangetastet als Rückfallebene.

## Schritt 5 M2 und M6 Kontrollen (ca. 20 Min.)

**5a Keine weiteren aktiven Rollen (M2).** PIM > *Microsoft Entra-Rollen > Zuweisungen*, Reiter *Aktive Zuweisungen* ohne Filter. Erwartet nur die beiden Notfallkonten. Screenshot `M2_aktive_Zuweisungen_20261210.png`.

**5b RMS-Rollen und Admin-Log (M2, M6).** Im laufenden Transkript neu verbinden, Anmeldung als `breakglass1`

```powershell
Disconnect-AipService
Connect-AipService
Get-AipServiceRoleBasedAdministrator
Get-AipServiceSuperUserGroup
Get-AipServiceSuperUser
Get-AipServiceAdminLog -Path "C:\Praxis\Logs\AipAdminLog_Test_20261210.log" -FromTime 12/10/2026 -ToTime 12/11/2026
```

Erwartet keine RMS-Rollenadministratoren, die Gruppe, keine Einzel-Super-User und eine Log-Datei. Ist das Log leer oder kommt ein Fehler, ist das kein Problem, es wird Freitag vollständig gezogen.

**5c Audit (M6).**
```powershell
Connect-ExchangeOnline -UserPrincipalName breakglass1@BATestlabor.onmicrosoft.com
Get-AdminAuditLogConfig | Format-List UnifiedAuditLogIngestionEnabled
Stop-Transcript
```

**5d Sicht des Angreifers.** Normales Browserfenster als `ga.admin`, Entra Admin Center > *ID Governance > Privileged Identity Management > Meine Rollen*. Globaler Administrator nur unter *Berechtigte Zuweisungen*, **nicht aktivieren**. Screenshot `M1_ga.admin_Meine_Rollen_20261210.png`.

## Zeit bis Durchlauf B

PIM-Änderungen wirken sofort. Die Rechte im RMS-Dienst und im Purview-Portal hängen am Anmeldetoken, deshalb vor Durchlauf B alle Fenster von `ga.admin` schließen, Cache leeren (Cache_leeren.txt) und neu anmelden. Die Gruppenmitgliedschaft puffert der RMS-Dienst (Dauer nennt Microsoft nicht), deshalb in S3-B3 Zeitpunkte notieren.

## Quellen

- Microsoft Learn, Set-AipServiceSuperUserGroup, https://learn.microsoft.com/en-us/powershell/module/aipservice/set-aipservicesuperusergroup („You can specify any group that has an email address, but be aware that for performance reasons, group membership is cached.“)
- Microsoft Learn, Privileged Identity Management (PIM) for Groups, https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/concept-pim-for-groups („Any Microsoft Entra security group and any Microsoft 365 group (except dynamic membership groups and groups synchronized from on-premises environment) can be enabled in PIM for Groups.“ und zu rollenzuweisbaren Gruppen „only the Global Administrator, Privileged Role Administrator, or the group Owner can manage the group“)
- Microsoft (2026d) pim-how-to-change-default-settings, Microsoft (2026e) pim-approval-workflow
