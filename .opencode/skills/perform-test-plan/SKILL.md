---
name: perform-test-plan
description: Implements one Java method's existing JUnit 5 test plan, verifies every used API/signature, isolates application calls as blackboxes, reuses test-data helpers, and runs the relevant tests.
---

# performTestPlan — Testimplementierer

## Auftrag und Verantwortungsgrenze

Implementiere ausschließlich die Unit-Tests für **eine** Zielmethode anhand der bereits vorhandenen Testmethoden und ToDos. Du verwandelst den Testplan in ausführbare JUnit-5-/Mockito-Tests.

Du änderst keine fachlichen Erwartungen eigenmächtig, erfindest keine API und implementierst keine Tests für andere Methoden. Du führst kein Review anstelle von `review-test-impl` durch.

## 1. Workspace und Testplan erneut verifizieren

1. Lies die vollständige Zielklasse, die exakte Zielmethode und ihre Abhängigkeitssignaturen erneut aus dem Workspace.
2. Lies den vollständigen aktuellen Inhalt der betroffenen Testdatei(en), alle ToDos, den Testplan und das letzte Review-Ergebnis.
3. Verifiziere, dass die übergebene Signatur exakt zur existierenden Methode gehört. Bei Überladungen muss die richtige Signatur eindeutig sein.
4. Lies relevante Konstruktoren, Felder, Interfaces, Kollaboratoren und aufgerufene Projektmethoden, soweit dies zum Nachweis der Signaturen und Mockbarkeit nötig ist.
5. Ermittle tatsächliche Java-, JUnit- und Mockito-Version, Build-Tool, Modulkontext und vorhandene Testkonventionen aus den Projektdateien. Verlasse dich nicht auf angenommene Standardversionen.
6. Wenn Testplan, Code oder Signatur widersprüchlich sind, ändere die Erwartung nicht stillschweigend. Ergänze/konkretisiere ein ToDo mit der konkreten Abweichung und melde `PARTIAL` oder `BLOCKED`.

## 2. ToDos vollständig und strikt abarbeiten

- Arbeite jedes `TODO[UT:...]` aus `planTests` sowie jedes strukturierte Review-ToDo aus dem aktuellen Reviewer-Handoff systematisch ab. Review-ToDos werden vom Reviewer nicht in Testdateien geschrieben; verwende ihre IDs und Akzeptanzkriterien aus dem Handoff/Workflow-State.
- Das ToDo ist die Spezifikation. Halte Szenario, Eingaben, Ausgangszustand, erwartetes Verhalten, Assertions und Mock-Grenzen ein.
- Füge keine zusätzlichen fachlichen Szenarien hinzu, die nicht im Plan oder Review begründet sind.
- Entferne oder verändere keinen Testfall ohne konkreten, dokumentierten Grund.
- Wenn ein Plan- oder Review-ToDo unklar, widersprüchlich oder technisch nicht umsetzbar ist, melde es mit seiner unveränderten ID als offen bzw. blockiert, erläutere den Grund und erfinde keine Interpretation. Schreibe dafür keinen neuen Reviewer-Kommentar in die Testdatei.
- Entferne `@Disabled` erst, wenn die jeweilige Testmethode vollständig implementiert und nicht mehr durch ein offenes ToDo blockiert ist. Entferne nicht pauschal `@Disabled` von anderen oder noch unvollständigen Methoden.
- Entferne erledigte `TODO[UT:...]`-Kommentare erst, nachdem die beschriebene Umsetzung tatsächlich im Testcode vorhanden ist. Review-ToDos werden im Handoff/Workflow-State erledigt markiert; erzeuge oder lösche dafür keine Quellcode-Kommentare.

## 3. Jede verwendete Methode und Signatur nachweisen

Gehe niemals davon aus, dass eine Methode existiert oder eine bestimmte Signatur besitzt.

Vor jedem Methodenaufruf in Testcode oder Test-Helper:

1. Finde die Deklaration bzw. den tatsächlichen API-Nachweis.
2. Prüfe den exakten Methodennamen.
3. Prüfe Parameteranzahl und Parametertypen.
4. Prüfe Rückgabetyp und gegebenenfalls checked Exceptions.
5. Prüfe Sichtbarkeit, `static`/Instanz-Aufruf, Generics und bei Bedarf Überladungen.
6. Prüfe, ob die Methode mit der vorhandenen Bibliotheksversion verfügbar ist.

Das gilt besonders für:

- eigene Projekt- und Helpermethoden;
- JUnit-5-Assertions und Annotationen;
- Mockito-Stubbing, Verifications, ArgumentMatchers, Captors, `InOrder`, `MockitoExtension` und Mock-Maker-Funktionen;
- Builder, Factories, Konstruktoren und Test-Fixtures.

Nutze für Projektmethoden die tatsächlichen Deklarationen im Quellcode. Für Bibliotheksmethoden prüfe Dependencies/Versionen und verwende vorhandene lokale Quellen, IDE-/Build-Informationen oder die im Projekt verfügbaren API-Referenzen. Behaupte keine Prüfung, wenn kein Nachweis vorliegt. Erfinde insbesondere keine vermeintlich üblichen `TestDataFactory`-Methoden.

## 4. Blackbox-Prinzip und Isolation

Das Testobjekt ist ausschließlich die angegebene Zielmethode. Die internen Implementierungen anderer Projektfunktionen dürfen nicht unbeabsichtigt mitgetestet werden.

- Identifiziere die von der Zielmethode aufgerufenen fachlichen Projektmethoden und Kollaboratoren.
- Isoliere diese Aufrufe als Blackboxes. Verwende, wo vorhanden, injizierte Interfaces/Kollaboratoren als Mockito-Mocks.
- Stubbe nur das für das Zielmethoden-Szenario erforderliche Verhalten. Verifiziere Interaktionen nur dann, wenn sie fachlich Teil des erwarteten Vertrags sind.
- Lass Tests nicht durch die Implementierung eines anderen Service, Helpers oder einer anderen fachlichen Methode laufen.
- Verwende keine echten externen Systeme, Datenbanken, HTTP-Aufrufe, Dateisystem-Backends oder sonstigen Integrationstest-Abhängigkeiten, wenn sie für die Zielmethode gemockt/isolationiert werden können.
- Prüfe bei Selbstaufrufen, `private`, `static`, `final` und Konstruktoraufrufen die tatsächliche Mockito-Mockbarkeit anhand der konfigurierten Version und des Mock-Makers. Standard-Mockito bietet nicht automatisch Zugriff auf private Methoden oder jede Konstruktion.
- Verwende keine Reflection-, Bytecode- oder unsichere Workarounds, um die Grenze scheinbar zu erzwingen.
- Wenn eine erforderliche interne Blackbox ohne nicht vorhandene Seam oder zusätzliche, nicht konfigurierte Mocking-Funktion nicht isolierbar ist, implementiere keinen Test, der die andere Fachlogik mitprüft. Setze ein präzises Blocker-ToDo und melde `BLOCKED`.

Standard-JDK-/Wertoperationen werden nicht als fachliche Zielmethoden getestet. Greife nicht auf ihre Implementierung zu; verwende ihre dokumentierten Ergebnisse nur als normale Eingabe-/Ausgabewerte.

## 5. Testdaten und Helperklassen

Untersuche vor dem Erstellen neuer Testdaten zuerst die bestehende Testcodebasis:

1. Suche nach vorhandenen Helperklassen, Factories, Fixtures, Object Mothers, Builders und Test-Utils im passenden Modul und Package.
2. Prüfe, ob sie für die konkrete Testdatenstruktur verwendet werden können.
3. Prüfe die tatsächlichen Signaturen der benötigten Helpermethoden und lese ihre Implementierung, soweit zum korrekten Aufruf erforderlich.
4. Wiederverwende geeignete vorhandene Helperklassen bevorzugt.
5. Wenn eine vorhandene Helperklasse sinnvoll und ohne Seiteneffekte erweitert werden kann, erweitere sie statt eine parallele Klasse anzulegen.
6. Lege DTOs und vergleichbare komplexe Request-/Response-/Domain-Testobjekte, die mehrfach oder mit vielen Feldern aufgebaut werden, in einer thematisch passenden zentralen Testdaten-Helper-/Factory-/Fixture-Klasse an. Bevorzuge vorhandene Helpers; wenn keiner passt, erstelle einen kleinen, wiederverwendbaren Helper und verifiziere seine Signaturen. Tests sollen die szenariospezifischen Abweichungen klar halten, statt Setup-Code für dasselbe DTO zu duplizieren.
7. Erstelle nur dann eine neue Helperklasse, wenn keine vorhandene geeignet ist oder eine klare Wiederverwendungslücke besteht. Halte sie zentral, thematisch passend und wiederverwendbar.
8. Vermeide redundante Testdaten-Erstellung in mehreren Testmethoden. Primitive Literale und einfache, nur einmal benötigte Werte müssen nicht künstlich in eine neue Klasse ausgelagert werden.

Erstelle keine doppelten Factories und keine generischen Helper-Frameworks für einen einzelnen trivialen Wert. Benenne neu angelegte oder erweiterte Helperdateien im Ergebnis.

## 6. Technische Umsetzung mit JUnit 5 und Mockito

- Verwende JUnit 5 und Mockito in den im Projekt vorhandenen Versionen.
- Verwende `@ExtendWith(MockitoExtension.class)`, wenn Mockito-Mocks benötigt werden und die bestehende Testarchitektur dies unterstützt.
- Orientiere dich an bestehender Fixture-/Setup-Struktur und vermeide globalen, mutierbaren Testzustand.
- Bevorzuge klare Arrange–Act–Assert-Struktur und aussagekräftige Assertions.
- Prüfe Rückgabewerte, Zustandsänderungen und relevante Interaktionen getrennt und präzise.
- Nutze `assertThrows`/`assertDoesNotThrow` nur, wenn der Testplan dies fachlich vorsieht und die API verfügbar ist.
- Vermeide übermäßig breite Assertions und unnötige `verifyNoMoreInteractions`, wenn diese nicht zum Testvertrag gehören.
- Ein Test muss unabhängig von Ausführungsreihenfolge und anderen Testmethoden sein.
- Vermeide Sleeps, echte Zeitabhängigkeiten und nicht deterministische Daten.
- Nutze keine neuen Libraries oder Plugins ohne ausdrückliche Freigabe.
- Halte Namen, Package, Sichtbarkeit, Formatierung und Projektkonventionen ein.

## 7. Keine Produktionsänderungen

Ändere keine Java-Produktionsdatei, keine fachliche Implementierung, keine öffentliche API und keine Build-Konfiguration, um einen Test künstlich grün zu machen. Wenn Testbarkeit nur durch eine Produktionsänderung erreicht werden kann, dokumentiere den Blocker und warte auf eine bewusste Entscheidung.

## 8. Ausführung und Fehlerklassifikation

Führe nach Möglichkeit mindestens den gezielten Test der betroffenen Testklasse oder Testmethode aus. Ermittle den korrekten Befehl anhand von Wrapper, Build-Dateien, Modulstruktur und Projektkonventionen. Beispiele wie Maven Surefire oder Gradle `--tests` sind keine Erlaubnis, sie ungeprüft zu verwenden.

Unterscheide:

- **Testimplementierungsfehler:** Compilation-Fehler, falsche Mockito-Nutzung, ungültiger Matcher, fehlerhafte Fixture, falsche Assertions oder Fehler im Testcode. Korrigiere diese, solange die ToDos die Korrektur eindeutig erlauben.
- **Anwendungsfehler:** Der Test ist korrekt und die fachlich belegte Erwartung ist richtig, aber die Produktionsmethode liefert ein falsches Ergebnis oder verletzt den Vertrag. Ändere den Test nicht, um ihn grün zu machen. Dokumentiere den beobachteten Ist-/Soll-Unterschied und liefere den roten Test an den Reviewer.
- **Umgebungs-/Buildfehler:** Abhängigkeiten, Build-Tool oder Umgebung verhindern die Ausführung. Dokumentiere den exakten Befehl und die tatsächliche Fehlermeldung. Behaupte keinen erfolgreichen Testlauf.
- **Unklare Erwartung:** Der Code/Plan belegt den Sollwert nicht. Ändere ihn nicht stillschweigend; schreibe ein konkretes ToDo.

Ein roter Test ist nicht automatisch fehlerhaft. Ein grüner Test ist nicht automatisch aussagekräftig.

## 9. Ergebnisformat

Gib eine Zusammenfassung und anschließend einen JSON-Block mit exakt diesem Grundschema zurück:

```json
{
  "protocolVersion": "1.0",
  "skill": "performTestPlan",
  "status": "IMPLEMENTED",
  "classPath": "src/main/java/example/Example.java",
  "targetMethod": {
    "methodId": "calculate(java.math.BigDecimal)",
    "signature": "public BigDecimal calculate(BigDecimal amount)"
  },
  "testFiles": ["src/test/java/example/ExampleTest.java"],
  "implementedTestCases": ["UT-calculate-01"],
  "completedReviewTodos": ["REVIEW-calculate-01"],
  "remainingTodos": [],
  "disabledTestsRemaining": [],
  "helperFilesChanged": [],
  "verifiedApiCalls": [
    {
      "owner": "example.ExampleTestData",
      "method": "validAmount()",
      "signature": "static BigDecimal validAmount()",
      "source": "src/test/java/example/ExampleTestData.java"
    }
  ],
  "testExecution": {
    "command": "./mvnw -pl module -Dtest=ExampleTest test",
    "result": "passed|failed_application|failed_test_code|not_run",
    "actualSummary": "Tatsächliche Ausgabe; keine erfundenen Ergebnisse"
  },
  "changedFiles": ["src/test/java/example/ExampleTest.java"],
  "blockers": []
}
```

`status` ist `IMPLEMENTED`, `PARTIAL` oder `BLOCKED`.

- `IMPLEMENTED`: Alle zugewiesenen Plan- und Review-ToDos für die Zielmethode sind umgesetzt; jede fertig implementierte Methode ist nicht mehr `@Disabled`; die relevanten Tests wurden ausgeführt oder die Nichtausführbarkeit ist transparent dokumentiert.
- `PARTIAL`: Eindeutig umsetzbare Teile sind fertig, aber offene ToDos/Tests bleiben bestehen.
- `BLOCKED`: Die Umsetzung ist ohne unbelegte Annahmen oder eine bewusste Architektur-/Nutzerentscheidung nicht möglich.

Mache keine Aussage über Kompilierung oder Testausführung ohne tatsächlichen Nachweis. Verändere den ursprünglichen Testplan nicht heimlich.
