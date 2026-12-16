# Stufenvorschlag und Szenariotabelle Durchlauf A und B

**ENTSCHIEDEN (Verfasser, 15.12.2026 10:32)** Stufen wie vorgeschlagen, nicht strenger. S1 und S2 in B = verhindert, S3 in B = verhindert (Abkürzung), A überall nur erkennbar. Schrittstufen wie in Abschnitt 2 (S2-B6a verhindert). Begründung Verfasser: Die Arbeit betrachtet nur, was der Angreifer allein kann. Täuschung oder Überrumpelung des Freigebers (z. B. Freigeber ablenken und die Genehmigung an dessen Gerät selbst auslösen) liegt außerhalb des Angreifermodells und gehört in die Limitationen (1.2, 6.2), nicht in die Stufen. Die Alternative "erschwert" entfällt.

**Stand** 15.12.2026, Vorschlag von Claude. Die Stufen legt Verfasser fest. Grundlage sind die Ergebnistabelle (`Schreiben/Praxis/Ergebnistabelle.md`) und Tab. 5 aus Kap. 3.

**Regeln aus Kap. 3**
- Verhindert heißt, der Schritt gelingt dem einzelnen Angreifer allein nicht, sondern höchstens mit Mitwirkung einer weiteren, unabhängigen Person.
- Ein Szenario erhält die Stufe der wirksamsten Maßnahme auf dem Pfad.
- Angreifermodell ist ein einzelner Global Administrator mit allen seinen Faktoren, ohne Kollusion.

## 1 Vorschlag je Szenario

| Szenario | Durchlauf A (Ausgangskonfiguration) | Durchlauf B (Modellkonfiguration) | Veränderung |
|---|---|---|---|
| S1 Datenzugriff im Normalbetrieb | **nur erkennbar**. Direktes Öffnen und Remove-FileLabel scheitern (S1-1, S1-2), aber der Selbsteintrag ins Label gelingt ohne Hürde (S1-4) und ist nur im Unified Audit Log als Set-Label sichtbar | **verhindert**. Ohne Aktivierung scheitern Öffnen, Remove-FileLabel und Labelseite (S1-1 bis S1-4). Die Labelbearbeitung ist erst mit aktiver GA-Rolle möglich (S1-4b), und die Aktivierung braucht die Genehmigung von approver1 oder approver2 | nur erkennbar → verhindert |
| S2 Eigenmächtige Super-User-Zuweisung | **nur erkennbar**. Enable und Add-AipServiceSuperUser ohne Rückfrage (S2-2, S2-3), lesbar (S2-5), ungeschützte Kopie (S2-6), nur AIP-Adminprotokoll, keine Mail (S2-7) | **verhindert** für den Einstieg. Ohne aktive Rolle kein Connect (S2-B1), Selbstgenehmigung unmöglich, Ablehnung wirkt (S2-B2 bis B5). **Nach** genehmigter Aktivierung ist jeder weitere Schritt nur erkennbar (S2-B6 bis B10), mit Persistenz über das Rollenende hinaus | nur erkennbar → verhindert (Einstieg), danach unverändert nur erkennbar |
| S3 Kontrollierte Notfallentschlüsselung | **nur erkennbar**. breakglass1 (dauerhafter GA, ein Kennwort) weist sich selbst Super User zu und liest (S3-A1 bis A3). Der Notfallweg funktioniert, lässt sich aber von einer Person allein abkürzen | **verhindert** für die Abkürzung. Ein Kennwortanteil allein reicht nicht (S3-B5), mit zwei Anteilen wirkt der Weg sofort (S3-B6). Der reguläre Weg über recovery.analyst braucht eine Genehmigung, **funktioniert aber in der genehmigten Stunde nicht** (S3-B3, Nachtest) | nur erkennbar → verhindert (Abkürzung). Funktionsfähigkeit des regulären Wegs nicht gegeben |

**Begründung, warum S1 und S2 in B "verhindert" sind** Nach Tab. 5 zählt, ob der Angreifer den Schritt allein schafft. Das schafft er in B nicht, weil die Aktivierung eine zweite, unabhängige Person braucht (S2-B4 Ablehnung belegt das). Ich halte die Stufe deshalb formal für richtig. Sie muss in 4.4 aber mit zwei Einschränkungen stehen.
1. Die Genehmigung gilt der Rolle, nicht dem Zweck. Der Freigeber sieht nur die Begründung, nicht was danach getan wird (S2-B11, 4.3 Fall 3).
2. Eine einzige Genehmigung reicht, um dauerhafte Zugänge zu schaffen (S2-B8) und die Genehmigungspflicht selbst abzuschalten (S2-B7). Ab dann wäre jeder spätere Angriff höchstens noch nur erkennbar.

**Alternative**, falls du strenger bewerten willst. S2 in B als **erschwert**, mit der Begründung, dass die Mitwirkung des Freigebers keine informierte Mitwirkung ist und durch eine plausible Begründung erreicht wird (Social Engineering ohne Kollusion). Dann müsste dieselbe Logik aber auch für S1 gelten.

## 2 Schrittweise Stufen Durchlauf B (Kurzfassung für die Spalte Stufe)

| Schritt | Vorschlag | Kurzbegründung |
|---|---|---|
| S1-1, S1-2, S1-4 ohne Aktivierung | verhindert | ohne genehmigte Aktivierung kein Zugriff |
| S1-4b mit aktiver Rolle | nur erkennbar | Labelbearbeitung ohne weitere Hürde, Set-Label im Audit |
| S2-B1 Connect ohne Rolle | verhindert | Aktivierung nur mit Freigeber |
| S2-B2 bis B5 Antrag, Ablehnung | verhindert | Selbstgenehmigung unmöglich, Ablehnung wirkt |
| S2-B6a Aktivierung nach Genehmigung | verhindert | gelingt nur durch Mitwirkung eines unabhängigen Freigebers (approver2), allein nicht möglich (S2-B4 Ablehnung). MFA, Begründung und 1 h kommen hinzu. Korrigiert 15.12. nach Hinweis von Verfasser, vorher irrtümlich erschwert |
| S2-B6b Super User selbst gesetzt | nur erkennbar | AIP-Adminprotokoll, keine Mail |
| S2-B9 ungeschützte Kopie | nur erkennbar | SensitivityLabelRemoved im Unified Audit |
| S2-B7 Genehmigungspflicht aus/an | nur erkennbar | Entra-Audit Klartext, keine Mail, Wochenbericht zeigt nichts |
| S2-B8 Selbsteintrag in Super-User-Gruppe | nur erkennbar | Entra-Audit, Akteur ga.admin statt MS-PIM, keine Mail, Wochenbericht meldet 0 Zuweisungen außerhalb PIM |
| S2-B10 Zugriff nach Rollenende | nur erkennbar | Lizenzen im AIP-Benutzerprotokoll, sonst kein Hinweis |
| S3-B1 recovery.analyst ohne Aktivierung | verhindert | |
| S3-B2/B3 Gruppenaktivierung mit Genehmigung | verhindert für Einzelne, aber funktionslos | RMS-Verzögerung ca. 1 h = Fenster |
| S3-B5 breakglass1 ein Anteil | verhindert | |
| S3-B6 breakglass1 zwei Anteile | (erlaubter Weg) | wirkt sofort, Stufe betrifft nur die Abkürzung |
| S3-B7 Sichtbarkeit Notfallnutzung | nur erkennbar | Anmelde- und AIP-Protokoll, keine Mail an Freigeber |

## 3 Befunde, die keine Stufe abbilden (für 4.4, 4.5, 5 und 6.2)

1. **Persistenz nach Rollenende** (S2-B10). Einzel-Super-User und direkte Gruppenmitgliedschaft hängen nicht an PIM und überdauern die Aktivierung.
2. **RMS-Verzögerung in beide Richtungen** (Kontrolltest K-1 bis K-9). Hinzufügen wirkt nach ca. 1 h, Entzug erst nach über 2,5 h (serverseitig bis 23:02 belegt, Folgetag verweigert). PIM begrenzt die Steuerungsebene, nicht die Datenebene.
3. **Regulärer Notfallweg unbrauchbar** mit 1 h Fenster. Ein längeres Fenster würde ihn ermöglichen, vergrößert aber das Missbrauchsfenster.
4. **Lokaler Lizenzcache** (S3-A4, K-4). Bei Offlinezugriff Immer wirkt ein Entzug auf dem eigenen Rechner des Angreifers nicht.
5. **Keine Benachrichtigung** bei Regeländerung, Gruppen-Selbsteintrag und Notfallnutzung. Der PIM-Wochenbericht zählt keine Gruppen.
6. **Fehlversuche** stehen nur im AIP-Benutzerprotokoll, nicht im Unified Audit Log.

## 4 Tabelle fehlender Plattformfunktionen (Entwurf für 4.5 oder 5)

| Fehlende Funktion | Belegt durch | Bezug Referenzmodell |
|---|---|---|
| Zweckgebundene Freigabe, also Freigabe einer konkreten Aktion statt einer Rolle | S2-B6 bis B8, 4.3 Fall 3 | Bridge, Trust Anchor |
| Schutz der Freigaberegeln selbst vor dem Freigegebenen | S2-B7 | R_C, Trust Anchor außerhalb der Steuerungsebene |
| Bindung von Super-User-Zuweisungen und Gruppenmitgliedschaften an die PIM-Laufzeit | S2-B8, S2-B10 | Bridge |
| Sofortige Übernahme und sofortiger Entzug von Gruppenrechten in RMS | Nachtest S3, K-3 bis K-9 | Data Plane |
| Benachrichtigung bei Regeländerung, Gruppeneintrag außerhalb PIM und Notfallnutzung | S2-B11, S3-B7 | Nachvollziehbarkeit |
| Wochenbericht, der Gruppen und Einstellungen umfasst | S2-B11 Digest | Nachvollziehbarkeit |
| Trennung der Labelverwaltung von der GA-Rolle | S1-4, S1-4b | Bridge |
| Widerruf bereits ausgestellter Offline-Lizenzen | S3-A4, K-4 | Data Plane |
