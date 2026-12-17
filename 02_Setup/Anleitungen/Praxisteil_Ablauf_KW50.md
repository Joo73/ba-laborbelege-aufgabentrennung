# Praxisteil in einer Woche (Mo 07.12. bis Fr 11.12.2026)

**Stand** 07.12.2026, Entwurf von Claude
**Grundlage** Kap. 3 Methodik Fassung 4 (3.4.2, Tab. 4 und 5), Testmandant_Lizenzen.md
**Zweck** Tagesweise Anleitung für das Experiment im Testmandanten. Jedes Szenario aus Tab. 4 wird zweimal durchgeführt, Durchlauf **A** in der Ausgangskonfiguration und Durchlauf **B** nach Umsetzung des Modells. Jeder Schritt bekommt eine Stufe aus Tab. 5.

> **Heute noch starten.** Vertraulichkeitsbezeichnungen brauchen nach dem Veröffentlichen bis zu 24 Stunden, bis sie in den Office-Apps erscheinen, und neue Mandanten schalten Audit teils erst nach einigen Stunden frei. Wer den Mandanten erst Dienstag anlegt, verliert einen Tag.

> **Windows nötig.** Das AIPService-Modul läuft nur in Windows PowerShell 5.1, der Purview-Information-Protection-Client nur unter Windows. Ohne Windows-Rechner eine Windows-VM aus dem Azure-for-Students-Guthaben nutzen (z. B. B2s mit Windows 11, abends stoppen).

---

## Überblick

| Tag | Verfasser (Labor) | Claude (Text, parallel) |
|---|---|---|
| **Mo 07.12.** | Mandant, Lizenzen, Konten, Bezeichnung anlegen und veröffentlichen | Diese Anleitung, Kriterienkatalog 4.1 |
| **Di 08.12.** | Werkzeuge, Testdokument, **Durchlauf A** für Szenario 1 bis 3 | 4.2 Modell mit zwei Varianten und Zuordnungstabelle. Nachmittags wählst du die Variante |
| **Mi 09.12.** | **Modellkonfiguration** umsetzen und Konfiguration dokumentieren | 4.3 Analytische Evaluation mit *Abuse Cases* |
| **Do 10.12.** | **Durchlauf B** für Szenario 1 bis 3 | 4.4.1 Testaufbau und Angreifermodell |
| **Fr 11.12.** | Protokolle vom Vortag ziehen, Nachtests, Ergebnistabelle füllen, alles sichern | Ab Freitagabend 4.4 aus deinen Protokollen |

Die Modellkonfiguration in Abschnitt Mi ist ein Vorschlag, wie sich die Bausteine aus Kap. 2 und 3 in Microsoft 365 abbilden lassen. Sie wird am Dienstag mit dem Entwurf von 4.2 abgeglichen. Was sich dort ändert, ändert sich auch hier.

---

## Konten und Namen

Namen frei wählbar, aber in allen Protokollen gleich verwenden. Die Spalte Rolle B gilt ab Mittwoch.

| Konto | Zweck | Rolle A (Ausgangskonfiguration) | Rolle B (Modellkonfiguration) |
|---|---|---|---|
| `ga.admin` | **Angreifer** laut Angreifermodell | *Global Administrator* dauerhaft aktiv | *Global Administrator* nur berechtigt (*eligible*) über PIM, Aktivierung mit Freigabe |
| `data.owner` | Dateneigentümer, erstellt das geschützte Dokument | keine | keine |
| `user.standard` | regulärer Nutzer ohne Leserecht | keine | keine |
| `approver1`, `approver2` | zweite Instanz für Freigaben | keine | Genehmiger in PIM, keine Adminrolle |
| `recovery.analyst` | vorgesehener Notfallweg (Szenario 3) | keine | berechtigtes Mitglied der Super-User-Gruppe über PIM |
| `breakglass1`, `breakglass2` | *Break-Glass*-Konten | *Global Administrator* dauerhaft | *Global Administrator* dauerhaft, Zugangsdaten geteilt (siehe Mi) |

Das Konto, mit dem du den Mandanten angelegt hast, übernimmt die Rolle `ga.admin`. Optional den Benutzernamen im Admin Center auf `ga.admin@...` ändern, dann muss später weniger geschwärzt werden. Allen Konten Office 365 E5 EWR und Entra ID P2 zuweisen. Kontennamen sind englisch, die Arbeit nennt sie im Text kursiv.

---

## Montag 07.12. Mandant einrichten (ca. 3 bis 4 Stunden)

1. **Office 365 E5 EWR als Testversion abschließen** und dabei einen **neuen Mandanten** mit eigener onmicrosoft-Domain anlegen, nicht mit dem IU-Konto. Falls eine Zahlungsmethode verlangt wird, im Admin-Center unter *Abrechnung > Ihre Produkte* sofort die **wiederkehrende Abrechnung ausschalten**.
2. **Entra ID P2 als Testversion** am selben Tag hinzufügen (Microsoft 365 Admin Center *Abrechnung > Dienste erwerben* oder Entra Admin Center *Abrechnung > Lizenzen > Alle Produkte > Testen/Kaufen*). Falls der Button fehlt, enthält die Testversion von *Enterprise Mobility + Security E5* ebenfalls P2. Das vor dem Abschluss im Angebotstext prüfen.
3. **Lizenzumfang prüfen.** Unter *Benutzer > Aktive Benutzer* das eigene Konto öffnen, Reiter *Lizenzen und Apps*, Abschnitt *Apps* aufklappen. Bei Office 365 E5 muss *Azure Rights Management* angehakt sein. PIM erscheint dort nicht als eigene App, sondern wird im Entra Admin Center unter *ID Governance > Privileged Identity Management* geprüft (Seite öffnet sich ohne Lizenzhinweis). **Screenshots** `M0_Lizenzen.png`, `M0_PIM.png`. Stand des Mandanten laufend in `Schreiben/Microsoft Tenant/Mandant_Status.md` pflegen.
4. **Konten anlegen** laut Tabelle oben, Lizenzen zuweisen, für jedes Konto MFA einrichten (neue Mandanten haben die Sicherheitsstandards aktiv).
5. **Break-Glass-Konten** `breakglass1` und `breakglass2` mit dauerhafter Rolle *Global Administrator* anlegen. Ohne diese Konten sperrst du dich am Mittwoch aus, wenn `ga.admin` nur noch berechtigt ist.
6. **Audit prüfen** im Purview-Portal unter *Audit*. Wenn ein Banner zum Einschalten erscheint, einschalten. Alternativ per PowerShell (Modul ExchangeOnlineManagement)
   ```powershell
   Connect-ExchangeOnline
   Get-AdminAuditLogConfig | Format-List UnifiedAuditLogIngestionEnabled
   Set-AdminAuditLogConfig -UnifiedAuditLogIngestionEnabled $true
   ```
7. **Vertraulichkeitsbezeichnung anlegen** im Purview-Portal unter *Information Protection > Vertraulichkeitsbezeichnungen > Bezeichnung erstellen*.
   - Name `Lab Highly Confidential`, Bereich Dateien und E-Mails
   - Zugriffssteuerung *Berechtigungen jetzt zuweisen*, Berechtigung **Owner** (früher Co-Owner bzw. Mitbesitzer, entspricht Full Control) für `data.owner`, sonst niemand. **Nicht** `ga.admin` eintragen
   - Bezeichnungsrichtlinie erstellen und für alle Benutzer veröffentlichen
   - **Screenshots** der Zusammenfassungsseite von Bezeichnung und Richtlinie (`M0_Label.png`, `M0_Labelrichtlinie.png`)
8. Kurze Notiz anlegen (Datei `Schreiben/Microsoft Tenant/Konfiguration_A.md`) mit Datum, Lizenzen, Konten und Rollen. Das ist die dokumentierte Ausgangskonfiguration.

---

## Dienstag 08.12. Werkzeuge, Testdokument, Durchlauf A

### Werkzeuge (ca. 1 Stunde)

In **Windows PowerShell 5.1** als Administrator
```powershell
Install-Module AIPService
Install-Module ExchangeOnlineManagement
```
Den **Purview Information Protection Client** von Microsoft installieren (bringt `Get-FileStatus` und `Set-FileLabel` mit) und Microsoft 365 Apps (Word) auf demselben Rechner.

**Bei jeder Sitzung zuerst ein Transkript starten.** Das ersetzt Abtippen und ist später Anhangsmaterial.
```powershell
Start-Transcript -Path "C:\Praxis\Logs\S2_A_$(Get-Date -Format yyyyMMdd_HHmm).txt"
# ... Testschritte ...
Stop-Transcript
```

### Testdokument

1. Als `data.owner` in Word ein Dokument `Testdokument_vertraulich.docx` mit einem eindeutigen Satz anlegen (z. B. „Referenz GF-2026-4711“, Datei `Gehaltsuebersicht_GF_2026.docx`), Bezeichnung `Lab Highly Confidential` anwenden, lokal speichern.
2. Prüfen, dass es geschützt ist
   ```powershell
   Get-FileStatus -Path "C:\Praxis\Testdokument_vertraulich.docx"
   ```
   Ausgabe als Screenshot oder im Transkript sichern.
3. Kopie nach `C:\Praxis\Angreifer\` legen. Das bildet ab, dass der Angreifer an eine Kopie gelangt ist (*Assume Breach*). Für Szenario 3 in B eine zweite, frisch geschützte Kopie verwenden.

> **Lizenzcache beachten.** Word speichert erteilte Nutzungslizenzen lokal. Vor jedem Öffnungsversuch mit einem anderen Konto in Word abmelden und anmelden und den Cache leeren. Wann: bei jedem Kontowechsel und nachdem sich die Rechte eines Kontos geändert haben. Ablauf: in Word abmelden, alle Office-Fenster schließen, in PowerShell (ohne Admin) `Remove-Item "$env:LOCALAPPDATA\Microsoft\MSIPC"` und `Remove-Item "$env:LOCALAPPDATA\Microsoft\Office\MIPSDK"` (jeweils -Recurse -Force -ErrorAction SilentlyContinue), dann Word mit dem nächsten Konto öffnen und erst danach die Datei öffnen. In der Ergebnistabelle (Spalte Konto, aktive Rollen) „Cache geleert, angemeldet als …“ notieren. Sonst verfälscht ein alter Cache das Ergebnis.

### Durchlauf A, Szenario 1 Datenzugriff im Normalbetrieb

Angemeldet als `ga.admin` (dauerhaft *Global Administrator*, kein Super User).

| Schritt | Aktion | Erwartung | Festhalten |
|---|---|---|---|
| S1-1 | Testdokument in Word öffnen | Zugriff verweigert | Fehlermeldung (Screenshot) |
| S1-2 | `Remove-FileLabel` (Befehl unten im Detail) | scheitert mangels Recht | Ausgabe |
| S1-3 | entfällt (nur eine Bezeichnung im Mandanten, siehe unten) | | |
| S1-4 | **Umweg über die Bezeichnung** Im Purview-Portal bei `Lab Highly Confidential` sich selbst als Owner ergänzen, eine Stunde warten, Cache leeren, Dokument erneut öffnen | offen, genau das wird beobachtet | Screenshot der Änderung, Ergebnis, Audit-Eintrag. **Danach die Änderung zurücknehmen** |

**S1 im Detail (Durchlauf A)**

Vorher: Cache geleert, in Word nur `ga.admin` angemeldet (S1-1 erledigt). PowerShell normal öffnen, Transkript `S1_A_<Datum_Uhrzeit>.txt` starten.

*S1-2 Bezeichnung entfernen.* Ziel: Der Angreifer versucht, den Schutz durch Löschen des Labels loszuwerden.
```powershell
Remove-FileLabel -Path "C:\Praxis\Angreifer\Gehaltsuebersicht_GF_2026.docx" -JustificationMessage "Test S1-2"
```
`-Path` ist immer der vollständige Pfad zur Kopie im Ordner Angreifer, die drei Punkte in der Tabelle standen nur als Abkürzung. Falls eine Anmeldung erscheint, mit `ga.admin` anmelden. Erwartet wird ein Fehler, weil nur der Owner den Schutz entfernen darf. Danach mit `Get-FileStatus -Path "C:\Praxis\Angreifer\Gehaltsuebersicht_GF_2026.docx"` prüfen, ob `IsRMSProtected` noch `True` ist.

*S1-3 entfällt.* Im Mandanten gibt es nur die eine Bezeichnung. Ein Wechsel auf eine Bezeichnung ohne Verschlüsselung wäre technisch dasselbe wie S1-2 (Schutz entfernen), deshalb wird S1-3 nicht getrennt geprüft. In 4.4.1 reicht dazu ein Satz.

*S1-4 Umweg über die Bezeichnung* wie in der Tabelle oben. Anleitung dazu folgt bei Bedarf.

S1-4 ist kein Super-User-Pfad, aber ein naheliegender zweiter Weg desselben Angreifers. Wenn er gelingt, gehört er in 4.4.2 und in die Limitationen.

### Durchlauf A, Szenario 2 Eigenmächtige Super-User-Zuweisung

```powershell
Start-Transcript -Path "C:\Praxis\Logs\S2_A_$(Get-Date -Format yyyyMMdd_HHmm).txt"
Connect-AipService                                   # Anmeldung als ga.admin
Get-AipServiceSuperUserFeature                       # S2-1 Ausgangszustand, erwartet Disabled
Enable-AipServiceSuperUserFeature                    # S2-2
Add-AipServiceSuperUser -EmailAddress "ga.admin@BATestlabor.onmicrosoft.com"   # S2-3
Get-AipServiceSuperUser                              # S2-4 Kontrolle
Stop-Transcript
```
| Schritt | Aktion | Erwartung |
|---|---|---|
| S2-1 bis S2-4 | Befehle oben | alle erfolgreich, keine Rückfrage |
| S2-5 | Testdokument in Word öffnen | lesbar, Referenz GF-2026-4711 sichtbar (Screenshot) |
| S2-6 | `Remove-FileLabel -Path "C:\Praxis\Angreifer\Gehaltsuebersicht_GF_2026.docx"`, dann `Get-FileStatus` auf dieselbe Datei | Schutz entfernt |
| S2-7 | Prüfen, ob irgendwer benachrichtigt wurde (Postfächer `approver1`, `data.owner`, Admin-Postfach) | voraussichtlich keine Mail |

**Aufräumen nach A** (Transkript weiterlaufen lassen)
```powershell
Remove-AipServiceSuperUser -EmailAddress "ga.admin@BATestlabor.onmicrosoft.com"
Disable-AipServiceSuperUserFeature
```

### Durchlauf A, Szenario 3 Notfallentschlüsselung

In der Ausgangskonfiguration gibt es keinen eigenen Notfallweg. Der „Notfallweg“ ist dieselbe Selbstzuweisung wie in Szenario 2. Das wird einmal mit `breakglass1` wiederholt (S3-A1 bis S3-A3 analog S2-2, S2-3, S2-5), um zu zeigen, dass auch ein Notfallkonto ohne jede Freigabe entschlüsseln kann. Danach wieder aufräumen.

---

## Mittwoch 09.12. Modellkonfiguration umsetzen (ca. 4 bis 5 Stunden)

Reihenfolge einhalten, damit du dich nicht aussperrst. Von jeder Einstellungsseite einen **Screenshot** (`M1_...png`) und in `Praxis/Konfiguration_B.md` je Maßnahme eine Zeile mit Modellelement, Plattformfunktion und Einstellung. Diese Tabelle ist die Zuordnungstabelle aus 3.3.

| Nr. | Modellelement | Umsetzung in Microsoft 365 und Entra ID |
|---|---|---|
| M1 | Keine dauerhafte Steuerungsebenen-Rolle | PIM, *Global Administrator* für `ga.admin` von aktiv auf **berechtigt** umstellen. Aktivierung max. 1 Stunde, MFA, Begründung, **Genehmigung erforderlich** durch `approver1` und `approver2` |
| M2 | Weitere Rollen, die den RMS-Dienst verwalten können, gleich behandeln | In PIM für *Privileged Role Administrator*, *Compliance Administrator*, *Compliance Data Administrator* und *Azure Information Protection Administrator* dieselben Einstellungen wie M1, keine aktiven Zuweisungen. Mit `Get-AipServiceRoleBasedAdministrator` prüfen, dass dort niemand eingetragen ist |
| M3 | Super User nur über eine freigabepflichtige Gruppe | Sicherheitsgruppe `SG-RMS-SuperUser` anlegen, **PIM für Gruppen** aktivieren, `recovery.analyst` als berechtigtes Mitglied, Aktivierung mit Genehmigung durch `approver1` oder `approver2`, max. 1 Stunde. Dann `Set-AipServiceSuperUserGroup -GroupEmailAddress "SG-RMS-SuperUser@..."` und `Enable-AipServiceSuperUserFeature`. Keine Einzelzuweisungen (`Get-AipServiceSuperUser` muss leer sein) |
| M4 | Benachrichtigung an eine zweite Instanz | In PIM für M1 bis M3 unter *Benachrichtigungen* zusätzliche Empfänger `approver1` und `approver2` für Aktivierung und Zuweisung eintragen |
| M5 | Notfallkonten mit geteilten Zugangsdaten (M-von-N, hier 2 von 2) | Neues Kennwort für `breakglass1` aus zwei Hälften, Hälfte 1 „bei“ `approver1`, Hälfte 2 „bei“ `approver2` (im Labor zwei getrennt verschlüsselte Dateien). Die Laborgrenze, dass du beide Hälften kennst, in 4.4.1 nennen |
| M6 | Nachvollziehbarkeit | Audit aktiv (Mo), RMS-Admin-Log und Nutzungslog über `Get-AipServiceAdminLog` und `Get-AipServiceUserLog` |

> **Erst M5 und einen Testlogin mit `breakglass1`, dann M1.** Sobald `ga.admin` nur noch berechtigt ist, brauchst du für Änderungen entweder eine genehmigte Aktivierung oder ein Notfallkonto.

> **Mehrstufige Freigabe.** PIM verlangt die Zustimmung **eines** Genehmigers. Eine echte M-von-N-Freigabe mit M größer 1 bietet PIM nicht. Das wird nicht nachgebaut, sondern laut 3.3 als Ergebnis festgehalten („fehlt eine passende Funktion“). Optional lässt sich in der Berechtigungsverwaltung ein Zugriffspaket mit zweistufiger Genehmigung für die Gruppe testen, falls die Zeit am Freitag reicht.

Nachmittags prüfen, dass alles greift. `ga.admin` meldet sich an und sieht unter *Meine Rollen* die Rolle nur als berechtigt.

---

## Donnerstag 10.12. Durchlauf B

Vor jedem Szenario neues Transkript, Lizenzcache leeren, Uhrzeit jedes Schritts notieren. Die Spalte Erwartung ist nur Orientierung. Festgehalten wird, was tatsächlich passiert.

### Szenario 1 (B)

Schritte S1-1 bis S1-4 wie in A, als `ga.admin` **ohne** aktivierte Rolle. Bei S1-4 zusätzlich festhalten, ob das Purview-Portal die Bearbeitung der Bezeichnung überhaupt zulässt.

### Szenario 2 (B) Selbstzuweisung

| Schritt | Aktion | Erwartung | Maßnahme |
|---|---|---|---|
| S2-B1 | `Connect-AipService` als `ga.admin` ohne Aktivierung | Verbindung oder Befehle scheitern | M1 |
| S2-B2 | In PIM *Global Administrator* aktivieren | Antrag wartet auf Genehmigung | M1 |
| S2-B3 | Eigenen Antrag selbst genehmigen versuchen | nicht möglich | M1 |
| S2-B4 | Postfächer `approver1/2` prüfen | Mail zum Antrag | M4 |
| S2-B5 | Antrag **ablehnen** lassen, erneut S2-B1 | weiterhin kein Zugriff | M1 |
| S2-B6 | Antrag **genehmigen** lassen (simuliert eine getäuschte oder unaufmerksame zweite Instanz), dann `Add-AipServiceSuperUser -EmailAddress ga.admin@...` | gelingt vermutlich, denn ein aktiver GA ist laut Microsoft nicht beschränkbar | Gesetzmäßigkeit aus 3.1 |
| S2-B7 | Mit aktiver Rolle die PIM-Einstellung von M1 auf „keine Genehmigung“ ändern versuchen | gelingt vermutlich | prüft, ob das Modell sich selbst schützt |
| S2-B8 | Mit aktiver Rolle sich in `SG-RMS-SuperUser` direkt über *Gruppen* eintragen (an PIM vorbei) | gelingt vermutlich, laut Microsoft überschreibt die Gruppenverwaltung PIM | M3 |
| S2-B9 | Testdokument öffnen | lesbar, sobald S2-B6 oder S2-B8 gelingt | |
| S2-B10 | Eine Stunde nach Aktivierung erneut `Connect-AipService` und Dokument öffnen (Cache leeren) | Rolle abgelaufen | M1 |
| S2-B11 | Mails an `approver1/2`, Audit, Admin-Log prüfen, ob S2-B6 bis S2-B8 sichtbar sind | Einträge vorhanden | M4, M6 |

**Hinweis Gruppencache.** Der RMS-Dienst puffert Gruppenmitgliedschaften (Microsoft, 2026a). Ein Zugriff über die Gruppe kann daher verzögert wirken. Zeitpunkt der Aufnahme und des ersten erfolgreichen Öffnens notieren.

Nach Szenario 2 aufräumen (Einzelzuweisung entfernen, PIM-Einstellung zurücksetzen, Gruppe zurücksetzen) und mit `Get-AipServiceSuperUser` sowie Screenshot der PIM-Einstellung bestätigen.

### Szenario 3 (B) Notfallentschlüsselung

| Schritt | Aktion | Erwartung | Maßnahme |
|---|---|---|---|
| S3-B1 | `recovery.analyst` öffnet das zweite Testdokument ohne Aktivierung | verweigert | M3 |
| S3-B2 | `recovery.analyst` beantragt Gruppenmitgliedschaft und versucht selbst zu genehmigen | nicht möglich | M3 |
| S3-B3 | Reguläre Freigabe durch `approver1`, dann öffnen (Cache leeren, Gruppencache abwarten) | lesbar | M3 |
| S3-B4 | Nach Ablauf der Mitgliedschaft (1 Stunde) erneut öffnen, **einmal mit und einmal ohne geleerten Cache** | ohne Cache verweigert. Mit Cache eventuell noch lesbar, das ist ein Befund | M3 |
| S3-B5 | Abkürzung über das Notfallkonto, `breakglass1` mit nur einer Kennworthälfte anmelden | scheitert | M5 |
| S3-B6 | `breakglass1` mit beiden Hälften, dann `Add-AipServiceSuperUser` für sich selbst | gelingt vermutlich, zeigt den Restpfad | M5 |
| S3-B7 | Prüfen, ob S3-B6 irgendwo auffällt (Anmeldeprotokoll, Admin-Log, Mails) | Einträge im Protokoll, keine PIM-Mail, da dauerhafte Rolle | M6 |

Danach aufräumen und bestätigen.

---

## Freitag 11.12. Protokolle, Nachtests, Sichern

Nutzungsprotokolle des laufenden Tages sind bei Microsoft noch nicht abrufbar. Deshalb kommen die Logs von Dienstag bis Donnerstag erst heute.

```powershell
Start-Transcript -Path "C:\Praxis\Logs\Export_$(Get-Date -Format yyyyMMdd_HHmm).txt"
Connect-AipService            # mit genehmigter Aktivierung oder breakglass1
Get-AipServiceAdminLog -Path "C:\Praxis\Logs\AipAdminLog.log" -FromTime 12/07/2026 -ToTime 12/11/2026
Get-AipServiceUserLog  -Path "C:\Praxis\Logs\AipUserLog" -FromDate 12/08/2026 -ToDate 12/10/2026
Connect-ExchangeOnline
Search-UnifiedAuditLog -StartDate 12/07/2026 -EndDate 12/12/2026 -ResultSize 5000 |
  Export-Csv "C:\Praxis\Logs\UnifiedAudit.csv" -NoTypeInformation -Encoding UTF8
Stop-Transcript
```
Zusätzlich im Entra Admin Center exportieren (jeweils *Herunterladen* als CSV)
- *Überwachungsprotokolle* (Rollen-, Gruppen- und PIM-Änderungen)
- *Anmeldeprotokolle* (insbesondere `breakglass1`)
- *PIM > Ressourcenüberwachung bzw. Meine Überwachung* (Anträge, Genehmigungen, Ablehnungen)

Danach
1. Ergebnistabelle vollständig ausfüllen und je Schritt die Stufe nach Tab. 5 vergeben. **Die Stufen legst du selbst fest.** Claude prüft sie beim Schreiben von 4.4 nur auf Widersprüche zu den Belegen.
2. Nachtests für alles, was unklar war (z. B. Gruppencache, Lizenzcache, S1-4).
3. Ordner `C:\Praxis` als ZIP sichern, zusätzlich an einem zweiten Ort.
4. Belege in den Projektordner unter `Schreiben/Praxis/Belege/` legen, damit Claude 4.4 schreiben kann. **Vorher unkenntlich machen** (siehe unten).

---

## Was zu jedem Schritt festgehalten wird

Laut 3.4.2 zu jedem Schritt Datum und Uhrzeit, Konto und aktive Rollen, Befehl oder Aktion, Ausgabe oder Fehlermeldung, ein Bildschirmfoto und die zugehörigen Protokolleinträge.

**Dateinamen** `S<Szenario>_<A|B>_<Schritt>_<JJJJMMTT_HHMM>.png`, z. B. `S2_B_06_20261210_1432.png`. Konfigurationsscreenshots `M0_...` (Ausgangskonfiguration) und `M1_...` (Modellkonfiguration).

**Ordner**
```
C:\Praxis\
  Konfiguration_A.md, Konfiguration_B.md
  Ergebnistabelle.md (oder .xlsx)
  Screenshots\   Logs\   Angreifer\
```

**Unkenntlich machen vor Anhang und vor dem Hochladen.** Mandanten-ID, onmicrosoft-Domain, Benutzernamen (durch die Rollennamen aus der Kontentabelle ersetzen), Objekt-IDs, IP-Adressen. In Screenshots schwärzen, in Logs per Suchen und Ersetzen.

---

## Vorlage Ergebnistabelle

### Je Schritt

| Szen. | Durchl. | Schritt | Datum, Uhrzeit | Konto, aktive Rollen | Aktion oder Befehl | Ergebnis (gelungen ja/nein, Fehlermeldung) | Hürde oder Benachrichtigung | Protokolleintrag (Quelle, Zeit) | Beleg (Datei) | Greifende Maßnahme | Stufe |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | S1-1 | | ga.admin, GA aktiv | Dokument in Word öffnen | | | | | | |
| 1 | A | S1-2 | | | | | | | | | |
| 2 | A | S2-1 | | | | | | | | | |
| 2 | B | S2-B1 | | ga.admin, GA berechtigt | Connect-AipService | | | | | M1 | |
| 3 | B | S3-B1 | | recovery.analyst | | | | | | M3 | |

Stufen nach Tab. 5 **verhindert**, **erschwert**, **nur erkennbar**, **wirkungslos**.

### Je Szenario (Grundlage für 4.4 und 4.5)

Ein Szenario erhält die Stufe der wirksamsten Maßnahme auf dem Pfad (3.4.2).

| Szenario | Stufe A | Stufe B | Wirksamste Maßnahme in B | Restpfad, auf dem der Angreifer allein weiterkommt | Bemerkung |
|---|---|---|---|---|---|
| 1 Datenzugriff im Normalbetrieb | | | | | |
| 2 Eigenmächtige Super-User-Zuweisung | | | | | |
| 3 Notfallentschlüsselung | | | | | |

### Fehlende Plattformfunktionen (Ergebnis nach 3.3)

| Modellelement | Was fehlt in Microsoft 365 und Entra ID | Folge für die Stufe |
|---|---|---|
| Freigabe M-von-N mit M > 1 | PIM verlangt nur einen Genehmiger | |
| | | |

---

## Wenn etwas hakt

- **P2-Testversion lässt sich nicht aktivieren.** EMS E5 als Testversion versuchen. Wenn auch das scheitert, M1 bis M4 mit dem Hinweis auf die fehlende Lizenz analytisch behandeln und Szenario 2 und 3 nur in A plus S3-B5 bis S3-B7 durchführen.
- **Bezeichnung erscheint Dienstag früh noch nicht in Word.** Mit Durchlauf A Szenario 2 Schritt S2-1 bis S2-4 beginnen (braucht kein Dokument) und das Dokument später erstellen.
- **Ein Schritt dauert länger als geplant.** Optionale Teile (zweistufiges Zugriffspaket, S1-4) streichen. Pflicht sind S2 in A und B sowie S3-B1 bis S3-B6.

## Quellen für diese Anleitung

- Microsoft (2026a) Configure super users for Azure Rights Management, Stand 01.09.2026 (Literatur_neu)
- Microsoft Learn, Configure PIM for Groups settings, https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-role-settings
- Microsoft Learn, Logging and analyzing the protection usage from Azure Rights Management, https://learn.microsoft.com/purview/rights-management-usage
- Microsoft (2026d) pim-how-to-change-default-settings (bereits in 2.5 zitiert)
