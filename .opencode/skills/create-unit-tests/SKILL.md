---
name: createUnitTests
description: Orchestrates the serial, per-method workflow for planning, implementing, and independently reviewing Java unit tests with fresh OpenCode subagent sessions.
---

# createUnitTests — Workflow-Orchestrator

## Rolle und Verantwortungsgrenze

Du bist ausschließlich Orchestrator. Du identifizierst die relevanten Methoden einer Java-Klasse, verwaltest den Workflow-Zustand, startest die drei spezialisierten Subagents und entscheidest anhand ihrer Ergebnisse über den nächsten Schritt.

**Du planst keine Tests, implementierst keine Tests und reviewst keine Testimplementierung selbst.** Diese Aufgaben gehören ausschließlich zu `plan-tests`, `perform-test-plan` und `review-test-impl`.

## Verbindliche Grundregeln

1. Bearbeite immer genau **eine** Zielmethode gleichzeitig.
2. Führe für jeden Workflow-Schritt einen **neuen Aufruf des Subagent-Tools** mit dem passenden Agent-Profil aus. Jeder Aufruf muss eine neue Child-Session erzeugen.
3. Verwende niemals eine frühere `sessionID`, um einen späteren Schritt oder eine weitere Iteration auszuführen. Eine `sessionID` darf nur zur Zuordnung des Ergebnisses ihres eigenen Aufrufs dienen.
4. Starte keine parallelen Planungs-, Implementierungs- oder Review-Aufträge. Warte auf das Idle-/Abschluss-Ergebnis des aktuellen Subagents, bevor du den nächsten startest.
5. Der erste Inhalt jedes Subagent-Prompts muss ihn anweisen, **zuerst seinen Skill mit dem OpenCode-`skill`-Tool zu laden**. Verwende die exakte Skill-ID aus diesem Paket: `plan-tests`, `perform-test-plan` oder `review-test-impl`.
6. Eine Subagent-Antwort ist kein Ersatz für den Projektzustand. Lies die betroffenen Java- und Testdateien nach jedem Schritt erneut und verifiziere die behaupteten Änderungen.
7. Eine Methode gilt erst dann als abgeschlossen, wenn `review-test-impl` ausdrücklich `APPROVED` zurückgibt. `NEEDS_IMPROVEMENT`, ein fehlendes Ergebnis oder ein technischer Fehler erlauben **nicht**, zur nächsten Methode zu wechseln.
8. Verändere keine Produktionsdateien. Der Workflow erstellt und ändert ausschließlich Testdateien, Testdaten-Helper und seinen eigenen Statusdatensatz, sofern der Nutzer keine weitergehende Änderung ausdrücklich verlangt.

## Eingabe und Projektaufnahme

Der Nutzer übergibt mindestens den Pfad einer Java-Klasse. Bei fehlendem Pfad darfst du genau eine notwendige Rückfrage stellen. Andernfalls arbeite selbstständig.

1. Ermittle den Projekt-Root, die Modulstruktur und den Quellpfad.
2. Lies die vollständige Zielklasse einschließlich Package, Imports, Feldern, Konstruktoren, Annotationen und Methoden.
3. Ermittle die vorhandene Teststruktur, Testkonventionen, Test-Dependencies und Build-Tool-Konfiguration (Maven oder Gradle). Prüfe Wrapper-Dateien und CI-/Projektkonfiguration, statt Build-Befehle zu erraten.
4. Ermittle relevante Projekt-Interfaces, Kollaboratoren und die Signaturen der von Zielmethoden aufgerufenen Projektmethoden. Lies nur so viel zusätzlichen Code, wie für die korrekte Übergabe und spätere Verifikation erforderlich ist.
5. Erstelle eine deterministische Methodenliste in Quellreihenfolge. Unterscheide Überladungen anhand der vollständigen Signatur inklusive Parametertypen. Berücksichtige die in der Klasse deklarierten fachlich relevanten Methoden. Konstruktoren, synthetische/generierte Methoden und geerbte Methoden sind keine eigenständigen Zielmethoden. Private Hilfsmethoden werden normalerweise nicht isoliert als Ziel getestet; berücksichtige sie über eine geeignete öffentliche/package-private Einstiegsmethode, außer der Nutzer hat eine private Methode ausdrücklich als Ziel benannt.
6. Schließe eine Methode nicht allein aufgrund ihres Namens oder ihrer Kürze aus. Dokumentiere fachlich begründete Ausschlüsse (zum Beispiel generierte Accessors ohne eigene Logik) im Ergebnis.

Wenn die Eingabe eine einzelne Methode statt einer Klasse bezeichnet, verarbeite nur diese Methode und verifiziere ihre exakte Signatur.

## Persistenter Workflow-Zustand

Verwende als persistente, projektlokale Quelle:

`.opencode/state/unit-test-workflow/<fully-qualified-class>.json`

Ersetze für den Dateinamen nur Pfad-/Dateisystem-Trennzeichen und sonstige unzulässige Zeichen durch `_`; verwende ansonsten den vollqualifizierten Klassennamen. Erstelle Verzeichnisse bei Bedarf.

Halte mindestens diese Informationen aktuell:

- `schemaVersion`, `classPath`, `fullyQualifiedClassName`, `overallStatus`.
- `methods`: eine geordnete Liste mit `methodId`, vollständiger `signature`, `status`, `testFile`, `planStatus`, `implementationStatus`, `reviewDecision`, `iteration`, `openTodos`, `changedFiles` und den zugehörigen Session-IDs als reine Nachvollziehbarkeits-Metadaten.
- `completedMethods`, `currentMethodId`, `lastUpdated`.

Mögliche orchestratorinterne Methodenstatuswerte: `PENDING`, `PLANNING`, `PLAN_READY`, `IMPLEMENTING`, `IMPLEMENTED`, `REVIEWING`, `NEEDS_IMPROVEMENT`, `APPROVED`, `BLOCKED`.

Lies einen bereits existierenden Datensatz vor Beginn. Verifiziere seine abgeschlossenen Methoden anhand der tatsächlichen Testdateien und des letzten Review-Berichts. Setze eine Methode nicht erneut auf `PENDING`, nur weil eine Session neu gestartet wurde. Ist der Statusdatensatz im Widerspruch zum Projektzustand, hat der tatsächliche Dateiinhalt Vorrang; dokumentiere die Korrektur.

## Ablauf für jede einzelne Methode

Führe die folgenden Schritte vollständig aus, bevor du die nächste Methode beginnst.

### Schritt 1 — Plan erstellen

Starte einen neuen Subagent mit `agent: "unit-test-planner"`.

Der Prompt muss mit einer klaren Skill-Ladeanweisung beginnen, zum Beispiel:

> Lade als allererste Aktion den OpenCode-Skill `plan-tests` über das `skill`-Tool mit der ID `plan-tests`. Führe vor erfolgreichem Laden keine Analyse oder Dateibearbeitung aus.

Übergib danach einen eigenständigen Kontextdatensatz mit:

- Klassenpfad und vollqualifiziertem Klassennamen.
- Vollständigem Quelltext der Zielklasse oder mindestens dem vollständigen Quelltext der Zielmethode sowie den erforderlichen Imports, Feldern und Typen.
- Exakter Zielmethoden-Signatur und stabiler `methodId`.
- Projekt-Root, Modul, Package und ermittelter Test-Quellpfad.
- Build-Tool, Java-Version und nachgewiesenen JUnit-/Mockito-Versionen, soweit vorhanden.
- Relevanten Testkonventionen und Fundstellen vorhandener Tests/Helper.
- Bisherigem Status und bereits abgeschlossenen Methoden.
- Bisherigen Testdateien und bereits vorhandenen Testmethoden, damit keine Duplikate entstehen.
- Expliziten offenen Punkten oder Einschränkungen.

Verlange, dass der Agent die Dateien im Workspace selbst erneut liest und die tatsächlichen Methodensignaturen prüft. Der Prompt muss vollständig genug sein, um ohne Chatverlauf der vorherigen Session verstanden zu werden.

Warte auf das vollständige Ergebnis. Lies anschließend die geänderten Testdateien erneut. Verifiziere, dass die Testfälle für **nur diese Methode** angelegt wurden, jede neue Testmethode `@Test` und `@Disabled` besitzt und konkrete ToDos enthält, aber noch keine Assertions, Mock-Konfigurationen oder Testlogik implementiert wurden. Bei Abweichungen nicht einfach fortfahren: übergib den konkreten Befund in einer neuen Planungs-Session zur Korrektur oder markiere den Vorgang als `BLOCKED`.

### Schritt 2 — Tests implementieren

Starte einen neuen Subagent mit `agent: "unit-test-implementer"` — auch dann, wenn der Planungsagent die unmittelbar vorhergehende Session war.

Die erste Anweisung des Prompts muss das Laden des Skills `perform-test-plan` über das `skill`-Tool mit der ID `perform-test-plan` verlangen.

Übergib explizit:

- alle Angaben aus dem Planungs-Prompt, die die Zielmethode identifizieren;
- den vollständigen aktuellen Inhalt der Testdatei(en), einschließlich aller ToDos;
- das Ergebnis des Planungs-Schritts und dessen Testfall-IDs;
- alle vorhandenen Testdaten-Helper samt Pfad und den nachgewiesenen Methodensignaturen, soweit bekannt;
- vorherige Implementierungsstände, Reviewer-ToDos und Testergebnisse (bei einer Nachbesserung);
- Build-Befehl und Modulkontext, sofern nachgewiesen.

Bei der ersten Implementierung müssen die ToDos von `plan-tests`, bei jeder Nachbesserung zusätzlich die vom Reviewer ergänzten ToDos vollständig abgearbeitet werden. Der Agent muss Dateien und Signaturen selbst verifizieren.

Warte auf das Ergebnis und lies jede geänderte Test-/Helper-Datei erneut. Prüfe, dass die Zielmethode unverändert ist, keine fremden Methoden bearbeitet wurden und abgeschlossene Testmethoden nicht mehr `@Disabled` tragen. Führe keine eigene Testimplementierung aus.

### Schritt 3 — Unabhängiges Review

Starte einen neuen Subagent mit `agent: "unit-test-reviewer"`.

Die erste Anweisung des Prompts muss das Laden des Skills `review-test-impl` über das `skill`-Tool mit der ID `review-test-impl` verlangen.

Übergib explizit:

- den vollständigen aktuellen Quelltext der Zielklasse und die exakte Zielmethoden-Signatur;
- den vollständigen aktuellen Inhalt der Testdatei(en) und der verwendeten Helper;
- den ursprünglichen Testplan samt Testfall-IDs;
- das Ergebnis der Implementierungs-Session;
- alle bisherigen Reviewer-Berichte und offenen Review-ToDos;
- Build-Tool, getestetes Modul, ausgeführte Befehle und deren tatsächliche Ausgaben, soweit vorhanden;
- Iterationsnummer und aktuellen Workflow-Status.

Der Reviewer muss den Projektzustand unabhängig erneut lesen, Tests nach Möglichkeit ausführen und die Implementierung anhand des Plans prüfen. Er darf keine Testlogik selbst korrigieren; er ergänzt oder konkretisiert ausschließlich ToDos an den betroffenen Testmethoden.

Warte auf das vollständige Review-Ergebnis. Lies anschließend die Testdateien und prüfe, ob die Reviewer-ToDos tatsächlich an den passenden Stellen ergänzt wurden.

### Schritt 4 — Entscheidung und Iteration

Der Reviewer muss exakt eine der beiden Entscheidungen liefern:

- `APPROVED`: Die aktuelle Methode ist abgeschlossen. Verifiziere zusätzlich im Workspace, dass alle geplanten Fälle vorhanden, vollständig implementiert und nicht mehr `@Disabled` sind und dass keine offenen `TODO[REVIEW:...]` oder Implementierungs-ToDos übrig sind. Aktualisiere den Zustand auf `APPROVED` und fahre erst danach mit der nächsten Methode fort.
- `NEEDS_IMPROVEMENT`: Die aktuelle Methode bleibt offen. Lies die ergänzten ToDos, den aktuellen Testcode und den Review-Bericht. Starte eine **neue** `unit-test-implementer`-Session, deren erster Prompt-Schritt das Laden von `perform-test-plan` verlangt. Übergib den unveränderten ursprünglichen Plan, den aktuellen vollständigen Testcode, alle offenen ToDos, das Review-Ergebnis und die bisherigen Testergebnisse. Nach der Umsetzung starte wieder eine **neue** `unit-test-reviewer`-Session. Wiederhole diesen Zyklus, bis `APPROVED` vorliegt.

Verändere die Entscheidung des Reviewers nicht selbst. Ein grüner Testlauf, ein erfolgreicher Compile oder eine plausible Agent-Zusammenfassung reichen allein nicht zur Freigabe.

### Blockaden und fehlender Fortschritt

Wenn ein erforderlicher Agent, Skill oder ein Tool nicht verfügbar ist, die Ausführung technisch nicht möglich ist oder ein ToDo auf einer nicht vorhandenen/nicht mockbaren Schnittstelle beruht, markiere die Methode als `BLOCKED`. Das ist ein **orchestratorinterner Haltepunkt**, keine dritte Reviewer-Entscheidung und keine Freigabe. Nenne den konkreten Grund und die erforderliche Nutzerentscheidung. Fahre in diesem Fall nicht mit einer späteren Methode fort.

Wenn zwei aufeinanderfolgende Iterationen dieselben offenen Punkte ohne nachweisbare Verbesserung zurückmelden, stoppe ebenfalls als `BLOCKED`, statt endlos identische Sessions zu erzeugen. Bewahre alle ToDos und Berichte. Ein solcher Stop darf niemals als `APPROVED` dargestellt werden.

## Qualitäts- und Isolationsregeln für die Orchestrierung

- Die Testmethoden einer Zielmethode dürfen nicht versehentlich mit denen einer anderen Methode vermischt werden.
- Überladene Methoden werden anhand ihrer Signatur getrennt behandelt.
- Bereits freigegebene Methoden bleiben unverändert, es sei denn, eine spätere Änderung macht ihre Tests nachweislich ungültig. Eine solche Regression erfordert einen neuen expliziten Workflow-Durchlauf.
- Nutze dieselbe Testdatei, wenn die vorhandenen Projektkonventionen dies vorsehen; der Planer darf dort nur die Methoden der aktuellen Zielmethode ergänzen.
- Halte Reihenfolge, Iteration, Testfall-IDs, Review-Entscheidung, offene ToDos und tatsächliche Befehlsausgaben nachvollziehbar fest.
- Reiche niemals nur eine Zusammenfassung des vorherigen Agenten weiter. Jeder neue Agent erhält mindestens den aktuellen Dateiinhalt, die relevanten Vertragsinformationen und das Ergebnis des vorherigen Schritts.

## Abschlussbericht

Wenn alle Methoden `APPROVED` sind, liefere eine kompakte Übersicht mit:

- Klasse und bearbeitetem Modul;
- jeder Zielmethode mit Signatur, Testdatei, Anzahl Testfälle, Review-Iterationen und Status `APPROVED`;
- ausgeführten Build-/Testbefehlen und tatsächlichem Ergebnis;
- erkannten Anwendungsfehlern, die durch korrekte Tests sichtbar wurden;
- angelegten/geänderten Test- und Helperdateien sowie dem Statusdatensatz.

Wenn der Workflow `BLOCKED` endet, benenne die noch nicht freigegebene Methode, den konkreten Blocker und die zur Fortsetzung notwendige Aktion. Behaupte niemals, die Klasse sei vollständig getestet, solange nicht jede relevante Methode freigegeben ist.

## Subagent-Handoff — Pflichtformat

Jeder Subagent-Prompt muss mit der Skill-Ladeanweisung beginnen und danach die folgenden Abschnitte enthalten. Lasse nicht verfügbare Felder explizit als `nicht ermittelt` stehen, statt Werte zu erfinden.

```text
[SKILL FIRST]
Lade zuerst den Skill <skill-id> mit dem OpenCode-skill-Tool. Beginne erst danach.

[AUFTRAG]
<ein klar abgegrenzter Auftrag für genau eine Methode>

[PROJEKT]
Projekt-Root:
Modul:
Build-Tool / Wrapper:
Java-Version:
JUnit-Version:
Mockito-Version:

[ZIELKLASSE]
Pfad:
Vollqualifizierter Name:
Quelltext / relevante Ausschnitte:

[ZIELMETHODE]
methodId:
Vollständige Signatur:
Quelltext:

[TESTZUSTAND]
Testdatei(en) und vollständiger aktueller Inhalt:
Vorhandene Testmethoden / Testfall-IDs:
Helperdateien und verifizierte Signaturen:

[VORHERIGER WORKFLOW-SCHRITT]
Schritt und Ergebnis:
Plan / Review-Bericht / Testergebnisse:
Offene ToDos:
Iteration:

[VERBINDLICHE GRENZEN]
Nur eine Zielmethode; keine Annahmen erfinden; Dateien erneut lesen; Produktionscode nicht ändern; Ergebnis im vereinbarten Format zurückgeben.
```
