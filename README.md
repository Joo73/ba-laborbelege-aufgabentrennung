# Laborbelege zur Bachelorarbeit „Konzeption eines herstellerunabhängigen Referenzmodells zur Aufgabentrennung zwischen administrativer Infrastrukturkontrolle und kryptografischer Data Governance“

Dieses Repository enthält die vollständigen Belege des Praxisteils (Kapitel 4.4) der Bachelorarbeit im Studiengang Informatik (B.Sc.) an der IU Internationale Hochschule, Abgabe Dezember 2026. Die für das Verständnis und die Ergebnisse wichtigsten Belege stehen in der Arbeit selbst (Anhang). Hier liegt alles Weitere, damit jeder Laborschritt nachvollziehbar und überprüfbar ist.

Maßgeblich ist der Stand des Releases **v1.0**, auf den die Arbeit verweist.

## Worum es geht

Im Labor wurde in einem eigenen Microsoft-365-Testmandanten geprüft, ob ein Global Administrator allein auf ein mit einer Vertraulichkeitsbezeichnung verschlüsseltes Dokument zugreifen kann. Das geschah in zwei Durchläufen.

* **Durchlauf A** mit der Ausgangskonfiguration (permanente Global Administrators, Super-User-Funktion von Azure Rights Management frei schaltbar)
* **Durchlauf B** mit der Modellkonfiguration nach dem Referenzmodell der Arbeit (Maßnahmen M1 bis M6, u. a. PIM mit Genehmigung durch unabhängige Freigeber, Super-User-Gruppe mit zeitlich begrenzter Mitgliedschaft, Notfallkonto mit geteiltem Kennwort)

Geprüft wurden drei Szenarien (S1 Zugriff über die Bezeichnung, S2 Zugriff über die Super-User-Funktion, S3 kontrollierte Notfallentschlüsselung). Jeder Schritt wurde nach der vierstufigen Skala der Arbeit bewertet (verhindert, erschwert, nur erkennbar, wirkungslos).

## Aufbau

| Ordner | Inhalt |
|---|---|
| `01_Laborprotokoll/` | Vollständige Ergebnistabelle aller Schritte mit Zeit, Konto, Ergebnis und Beleg (`Ergebnistabelle.md`), Begründung der Stufenbewertung (`Stufenbewertung.md`) |
| `02_Setup/` | Ausgangskonfiguration A und Modellkonfiguration B, Laboranleitungen in der Fassung, nach der gearbeitet wurde |
| `03_Belege/` | Screenshots und PowerShell-Transkripte, nach Laborabschnitt sortiert (M0 Ausgangszustand, Modellkonfiguration B, Durchlauf A, Durchlauf B, Nachtest und Kontrolltest, Aufräumen) |
| `04_Logs/` | Auszüge aus den Protokollen (Azure-RMS-Admin- und -Nutzungsprotokoll, Microsoft Purview Unified Audit Log, Entra-Überwachungsprotokoll, PIM-Rollenverlauf) |
| `Belegverzeichnis.md` | Beschreibung jeder Belegdatei |

Die Dateinamen folgen dem Schema `<Szenario>_<Durchlauf>_<Schritt>_<Zusatz>_<JJJJMMTT_HHMM>`. In der Arbeit werden Belege mit Schritt und Datum zitiert (z. B. S2-B10, 11.12.2026). Über die Spalte „Beleg“ der Ergebnistabelle findet man die zugehörigen Dateien.

## Zeitangaben

Uhrzeiten in Dateinamen, Screenshots und der Ergebnistabelle sind Ortszeit (MEZ, UTC+1). Die Protokolle in `04_Logs/` stehen in UTC, wie sie exportiert wurden.

## Anonymisierung

Die Belege stammen aus einem Testmandanten, der nur für diese Arbeit angelegt wurde und nach dem Labor abläuft. Vor der Veröffentlichung wurden sie wie folgt bearbeitet.

* Domäne und Anzeigename des Mandanten bleiben lesbar. Der Mandant wurde nur für diese Arbeit angelegt, nach dem Labor wurden die Notfallkonten gesperrt bzw. geteilt gesichert, und er läuft im Januar 2027 ab. Die Mandanten-ID steht als `<MANDANTEN-ID>`.
* Alle übrigen GUIDs (Objekt-, Korrelations-, Anforderungs-IDs) sind durch fortlaufende Platzhalter `<ID-nnnn>` ersetzt. Gleiche GUIDs haben in allen Dateien denselben Platzhalter, sodass Zusammenhänge zwischen Protokollen erhalten bleiben.
* IP-Adressen, Geräte- und Tokenkennungen, Angaben zur MFA-App sowie Kennwortänderungswerte sind entfernt (`<IP>`, `<entfernt>`).
* Name und Gerät des Verfassers, private und Hochschulkonten sowie die Windows-Taskleiste sind in Screenshots geschwärzt und in Texten ersetzt.
* **Die Namen der Laborkonten bleiben lesbar** (ga.admin, data.owner, user.standard, approver1, approver2, recovery.analyst, breakglass1, breakglass2). Sie bezeichnen Rollen im Laborszenario, nicht Personen, und ohne sie wären die Belege nicht verständlich.
* Uhrzeiten bleiben überall sichtbar, weil die zeitliche Abfolge Teil der Befunde ist.

## Was nicht enthalten ist und warum

* **Rohexporte der Anmeldeprotokolle und Audits.** Sie enthalten zu jedem Eintrag IP-Adressen, Standorte, Geräte- und Token-IDs sowie viele Einträge ohne Bezug zum Labor. Veröffentlicht sind deshalb nur Auszüge mit den für die Auswertung nötigen Spalten, sensible Felder sind entfernt. Die Entra-Anmeldeprotokolle werden in der Arbeit nicht ausgewertet und fehlen ganz.
* **Die Word-Testdokumente.** Die geschützten Dateien tragen die Lizenzinformationen des Mandanten in sich. Der Inhalt (nur die fiktive Zeile „Referenz GF-2026-4711“) ist in den Screenshots sichtbar.
* **Kennwörter und Kennwortanteile des Notfallkontos.** Sie wurden nie in Transkripte geschrieben und liegen nur lokal beim Verfasser.

Die unbearbeiteten Originale liegen beim Verfasser und können der Hochschule auf Anfrage vorgelegt werden.

## Hinweis zur KI-Nutzung

Laboranleitungen, Ergebnistabelle und Stufenvorschlag wurden mit Unterstützung eines KI-Assistenten (Claude, Anthropic) aus den Transkripten und Screenshots des Verfassers erstellt. Alle Laborschritte hat der Verfasser selbst durchgeführt, die Stufen hat er selbst festgelegt. Einzelheiten stehen im Anhang der Arbeit.

## Lizenz

Eigene Texte, Tabellen und Auswertungen stehen unter [CC BY 4.0](LICENSE). Bildschirmfotos zeigen Oberflächen von Microsoft-Produkten. Die Rechte daran liegen bei Microsoft, sie sind hier nur als Beleg wiedergegeben.
