# Orchestrierter Java-Unit-Test-Workflow für OpenCode

Dieses Paket enthält vier Skills und drei passende OpenCode-Subagent-Profile. Der Workflow ist auf Java-Projekte mit JUnit 5 und Mockito ausgelegt und arbeitet pro Klasse strikt eine Methode nach der anderen ab.

## Inhalt

| Anforderung / Rolle | OpenCode-Skill-ID | Anzeigename | Subagent-Profil |
|---|---|---|---|
| Orchestrierung | `create-unit-tests` | `createUnitTests` | Primärer Agent / aktueller Chat |
| Testplanung | `plan-tests` | `planTests` | `unit-test-planner` |
| Testimplementierung | `perform-test-plan` | `performTestPlan` | `unit-test-implementer` |
| Review | `review-test-impl` | `reviewTestImpl` | `unit-test-reviewer` |

Die Skill-ID wird bei OpenCode aus dem Verzeichnispfad abgeleitet. Die Anzeigenamen im Frontmatter behalten die vom Auftrag vorgegebenen camelCase-Namen. OpenCode empfiehlt für portable IDs lowercase kebab-case.

## Installation

1. Kopiere den enthaltenen Ordner `.opencode/` in das Root-Verzeichnis deines Java-Projekts. Führe vorhandene `.opencode`-Verzeichnisse zusammen; überschreibe keine bestehenden Dateien ungeprüft.
2. Prüfe, ob dein primärer OpenCode-Agent die drei Subagents starten darf. Falls nicht, übernimm den passenden `agents.<dein-primary-agent>.permissions`-Abschnitt aus `.opencode/config/subagent-permissions.example.jsonc` in deine bestehende `opencode.json` oder `opencode.jsonc`. Das Beispiel verwendet `build`; bei einem anderen primären Agenten muss der Schlüssel entsprechend angepasst werden.
3. Starte OpenCode neu bzw. lade die Projektkonfiguration neu, falls deine laufende Session die neuen Skills/Agent-Profile noch nicht erkennt.
4. Stelle sicher, dass dein primärer Agent die Skill- und Subagent-Tools verwenden darf.

Die drei Agent-Profile setzen absichtlich kein eigenes `model`. Sie erben damit das in der jeweiligen Session verwendete Modell. Das vermeidet einen erfundenen Provider-Identifier für Gemma 4 31B; die konkrete Modellregistrierung bleibt in deiner bestehenden OpenCode-Konfiguration.

## Aufruf

Im Projekt-Root im OpenCode-Chat zum Beispiel:

```text
@create-unit-tests src/main/java/com/example/service/ExampleService.java
```

Alternativ kann der Nutzer den Skill `create-unit-tests` laden und den Klassenpfad im Auftrag nennen.

## Ablauf

```text
createUnitTests
   |
   +--> neue Session: unit-test-planner
   |       Skill: plan-tests
   |       Ergebnis: leere @Test + @Disabled-Methoden mit detaillierten TODOs
   |
   +--> neue Session: unit-test-implementer
   |       Skill: perform-test-plan
   |       Ergebnis: implementierte Tests, Helper, Testlauf
   |
   +--> neue Session: unit-test-reviewer
           Skill: review-test-impl
           Ergebnis: APPROVED oder NEEDS_IMPROVEMENT + Review-ToDos im Handoff
                    |
          APPROVED --+--> nächste Methode
                    |
          NEEDS_IMPROVEMENT --> neue Implementierer-Session (setzt Review-ToDos um)
                                  --> neue Reviewer-Session
                                  --> Wiederholung bis APPROVED
```

Jeder Schritt und jede Nachbesserungsiteration startet einen neuen Subagent-Aufruf und damit eine frische Child-Session. Es wird kein Session-Kontext zwischen Planer, Implementierer und Reviewer geteilt. Die Übergabe erfolgt explizit über Promptdaten und den gemeinsamen tatsächlichen Workspace.

## Zustand und Fortschritt

Der Orchestrator führt einen persistenten Datensatz unter:

```text
.opencode/state/unit-test-workflow/<fully-qualified-class>.json
```

Der Datensatz hält Methodenliste, vollständige Methodensignaturen, Status, Iterationszähler, Testdateien, offene ToDos und Session-IDs fest. Das Template liegt unter `.opencode/templates/workflow-state.template.json`.

Der tatsächliche Dateiinhalt hat Vorrang vor Statusbehauptungen. Eine Methode wird erst nach einem expliziten `APPROVED` des Reviewers als abgeschlossen markiert. `BLOCKED` ist ein interner Haltepunkt des Orchestrators, keine dritte Reviewer-Entscheidung. Nach zwei aufeinanderfolgenden Iterationen ohne Fortschritt hält der Orchestrator an, statt Endlosschleifen zu erzeugen.

## Qualitätsregeln

- Immer nur eine Zielmethode gleichzeitig bearbeiten; überladene Methoden werden anhand ihrer vollständigen Signatur unterschieden.
- `planTests` erzeugt ausschließlich leere, deaktivierte Testmethoden und konkrete TODOs. Keine Assertions oder Mocks.
- `performTestPlan` implementiert nur den vorliegenden Testplan. Jede verwendete Methode und Signatur wird im Projekt oder anhand der vorhandenen Bibliotheksversion verifiziert.
- Andere fachliche Projektmethoden und Kollaboratoren werden als Blackboxes behandelt. Nicht mockbare Grenzen werden als Blocker ausgewiesen, nicht durch erfundene Mockito-Funktionen kaschiert.
- Vor neuen Testdaten-Helpern werden vorhandene Helper gesucht und bevorzugt wiederverwendet.
- `reviewTestImpl` ist für Projektdateien vollständig read-only (übliche Build-Artefakte ausgenommen) und liefert konkrete Review-ToDos nur im strukturierten Handoff. Der Orchestrator übergibt sie dem Worker; der Ablauf wechselt Reviewer → Worker → Reviewer.
- Der Orchestrator verwaltet nur Ablauf und Status; er ändert keine Produktions-, Test- oder Helper-Dateien und beurteilt keine Testqualität.
- Der Reviewer führt einen echten Compile- und Testlauf aus. IntelliJ IDEA-Diagnosen werden nur dann als solche ausgewiesen, wenn eine IntelliJ-Integration oder ein Diagnoseexport tatsächlich vorliegt; Maven-/Gradle-Compiler-Ausgaben sind davon getrennt.
- Komplexe oder wiederholt verwendete DTO-Testdaten werden über zentrale Testdaten-Helper/Factories/Fixtures erstellt; triviale Einmalwerte bleiben direkt im Test.
- Ein roter Test aufgrund eines nachgewiesenen Fehlers in der Anwendung kann korrekt sein. Ein grüner, aber wirkungsloser Test ist nicht akzeptabel.
- Keine Produktionsdateien werden im Workflow geändert.

## Voraussetzungen und Hinweise

- Ein Java-Projekt mit bestehender Maven- oder Gradle-Konfiguration.
- JUnit 5 und Mockito sollten bereits vorhanden sein; die Skills erfinden keine Dependency-Versionen und fügen ohne Auftrag keine Bibliotheken hinzu.
- Die Agent-Profile erben das in der Session gewählte Modell. Die Qualität der Orchestrierung hängt außerdem davon ab, dass der verwendete Modell-/Provider-Eintrag in OpenCode die erforderlichen Tool-Aufrufe unterstützt.
- Die OpenCode-Subagent-Funktion startet Child-Sessions im Hintergrund. Der Orchestrator ist angewiesen, das jeweilige Abschluss-/Idle-Ergebnis abzuwarten, bevor der nächste Workflow-Schritt startet.

## Weitere Verbesserungsvorschläge

- **Tool-Berechtigungen statt Prompt-Regeln:** Die Rollenregeln allein verhindern keine Tool-Aufrufe. Ergänze nach Prüfung der OpenCode-Version separate Berechtigungsprofile: Orchestrator mit Lese-/Subagent-Zugriff und eng begrenztem Status-Schreibzugriff, Reviewer ohne Schreibzugriff und Worker mit Schreibzugriff nur auf Test-/Helper-Dateien. Die bestehende Beispielkonfiguration erlaubt Subagent-Aufrufe, setzt diese Schreibgrenzen aber nicht durch.
- **IntelliJ-Diagnose-Handoff:** Wenn IntelliJ-Diagnosen nicht direkt über eine Integration verfügbar sind, kann der Nutzer den Build-/Compiler-Output oder einen exportierten Problems-Ausschnitt an den Orchestrator geben. Dieser reicht die unveränderten Daten an den Reviewer weiter; Build-Ergebnisse dürfen nicht als IntelliJ-Inspections ausgegeben werden.
- **Handoff-Vertrag automatisiert prüfen:** Ergänze später JSON-Schemas oder kleine Workflow-Tests für Planer-, Worker- und Reviewer-Handoffs. Damit lassen sich fehlende Review-ToDos, ungültige Entscheidungen und versehentliche `changedFiles` des read-only Reviewers früh erkennen.

## Aktuelle OpenCode-Dokumentation

- Skills: https://opencode.ai/docs/skills/
- Agents: https://opencode.ai/docs/agents/
- Tools / Subagent: https://opencode.ai/docs/tools/
