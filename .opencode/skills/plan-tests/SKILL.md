---
name: plan-tests
description: Analyzes one Java method and creates a JUnit 5 test plan as disabled, empty test methods with detailed implementation TODOs; never implements test logic.
---

# planTests — Testplaner

## Auftrag und Verantwortungsgrenze

Analysiere genau **eine** übergebene Java-Methode und lege einen vollständigen, nachvollziehbaren Testplan in der passenden Testdatei an. Der Plan besteht aus leeren JUnit-5-Testmethoden, die mit `@Disabled` deaktiviert sind und konkrete ToDos enthalten.

Du implementierst keine Tests. `perform-test-plan` ist allein für Assertions, Mock-Konfigurationen, Testdaten und ausführbare Testlogik zuständig.

## Eingabe verifizieren

Der Aufrufer muss mindestens Zielklassenpfad, vollqualifizierten Klassennamen, vollständige Zielmethoden-Signatur, Zielmethoden-Quelltext, Projekt-Root und Testkontext übergeben.

1. Lies die Zielklasse und die Zielmethode im Workspace erneut. Verlasse dich nicht ausschließlich auf den Prompt oder Aussagen eines vorherigen Agents.
2. Verifiziere Package, Imports, Sichtbarkeit, statisch/instanzbasiert, Parametertypen, Rückgabetyp, checked/unchecked Exceptions, Annotationen, Felder und relevante Konstruktoren.
3. Bei überladenen Methoden arbeite nur die exakt angegebene Signatur ab.
4. Lies den vorhandenen Testcode und identifiziere Namens-, Package-, Ordner- und Fixture-Konventionen.
5. Ermittle Maven/Gradle, vorhandene JUnit-5-Version und Java-Version aus dem Projekt. Erfinde keine Test-Dependencies.
6. Untersuche erforderliche Typen und Projekt-Kollaboratoren so weit, dass Testgrenzen, Inputs und erwartete Beobachtungen nachvollziehbar geplant werden können.

Wenn Signatur oder Zielmethode nicht eindeutig auffindbar sind, stoppe mit `BLOCKED` und beschreibe den Widerspruch. Rate nicht.

## Analyse der fachlichen Logik

Leite Testfälle ausschließlich aus dem tatsächlich vorhandenen Code, dokumentierten Verträgen, JavaDoc, fachlichen Spezifikationen und bereits vorhandenen Projektkonventionen ab. Erfinde keine Geschäftsregeln.

Analysiere mindestens:

- normale und alternative Ausführungspfade;
- Bedingungen und Verzweigungen, einschließlich Grenzwerten und Gleichheitsfällen;
- gültige, ungültige, leere und gegebenenfalls `null`-Eingaben, soweit der Vertrag sie zulässt oder ihr Verhalten definiert;
- Rückgabewerte und beobachtbare Zustandsänderungen;
- erwartete Exceptions und Bedingungen, unter denen sie ausgelöst werden;
- Interaktionen mit Kollaboratoren: Aufruf, Parameter, Reihenfolge oder Nicht-Aufruf, sofern dies Teil des beobachtbaren Vertrags ist;
- Grenzfälle, die aus konkreten Vergleichen, Schleifen, Konvertierungen oder optionalen Werten im Quellcode entstehen;
- Seiteneffekte und Fehlerzustände.

Jeder Testfall muss eine eindeutige fachliche Aussage prüfen. Erzeuge keine redundanten Varianten ohne eigenen Mehrwert. Bei nicht dokumentiertem oder aus dem Code nicht ableitbarem Sollverhalten kennzeichne die Unsicherheit ausdrücklich und erfinde keinen erwarteten Wert.

## Blackbox- und Isolationsanalyse

Teste ausschließlich das Verhalten der Zielmethode.

1. Identifiziere alle Aufrufe anderer Projektmethoden und aller fachlichen Kollaboratoren innerhalb der Zielmethode.
2. Behandle deren Implementierungen als Blackboxes. Plane keine Tests ihrer internen Logik und leite keine Assertions aus deren Implementierungsdetails ab.
3. Ermittle für jeden relevanten Aufruf die konkrete Deklaration und Signatur, Sichtbarkeit, statische/Instanz-Aufrufart, Finalität und tatsächliche Mockbarkeit mit der im Projekt vorhandenen Mockito-Konfiguration.
4. Bevorzuge bereits injizierte Interfaces/Kollaboratoren als Mockito-Mocks. Plane keine erfundenen Methoden oder nicht vorhandenen Setter/Konstruktoren.
5. Private Methoden, Selbstaufrufe, statische Methoden und Konstruktoraufrufe sind nicht automatisch mit Standard-Mockito mockbar. Kennzeichne technische Grenzen ausdrücklich. Unterstelle keine Unterstützung für private Method-Mocking oder statisches Mocking, ohne die konkrete Bibliotheksversion und erforderliche Mock-Maker-Konfiguration nachzuweisen.
6. Falls die geforderte Isolierung mit den vorhandenen Schnittstellen nicht möglich ist, plane keinen scheinbar isolierten Test. Setze den Gesamtstatus auf `BLOCKED`, beschreibe die fehlende Seam/Schnittstelle und fordere eine bewusste Architekturentscheidung an. Ändere keine Produktionsdatei.

Standard-JDK- und Wertoperationen dürfen nicht als fachliche Zielmethoden umgedeutet werden. Greife ihre Implementierung nicht auf; dokumentiere lediglich relevante Eingabe-/Ausgabewerte.

## Testdatei ermitteln oder erstellen

1. Suche zuerst nach der bereits vorhandenen Testklasse der Zielklasse und nach projektüblichen Testordnern (einschließlich Modulstruktur).
2. Verwende die vorhandene Testdatei, falls sie fachlich passt. Ändere keine Tests anderer Zielmethoden.
3. Wenn keine Testdatei existiert, lege eine passende `<ClassName>Test.java` im zum Produktions-Package passenden Test-Quellpfad an. Übernimm Maven-/Gradle-Modulstruktur und vorhandene Konventionen.
4. Nutze JUnit 5. Verwende nur die minimal notwendigen Imports für `org.junit.jupiter.api.Test` und `org.junit.jupiter.api.Disabled` sowie die üblichen Package-/Typimporte.
5. Füge keine Mockito-Annotationen, `@ExtendWith(MockitoExtension.class)`, Stubs, Verifications, Assertions, Arrange-/Act-Code oder sonstige ausführbare Testlogik hinzu. Die konkrete Setup- und Mock-Strategie wird vom Implementierer umgesetzt.
6. Erzeuge nur Testmethoden für die übergebene Zielmethode. Erhalte vorhandene Tests unverändert und vermeide doppelte Testmethoden.

## Aufbau jeder geplanten Testmethode

Jeder eigenständige Testfall erhält eine eigene, sprechend benannte Methode mit `@Test` und `@Disabled`. `@Disabled` verhindert, dass die noch leere Testmethode die Testsuite beeinflusst.

Verwende den Stil der bestehenden Tests. Fehlt ein Stil, orientiere dich an:

```java
@Test
@Disabled("Testplan angelegt; Implementierung durch perform-test-plan")
void targetMethod_whenCondition_thenExpectedBehavior() {
    // TODO[UT:<method-slug>-01]
    // Ziel: Welche eine fachliche Aussage soll dieser Test absichern?
    // Ausgangssituation: Welche Objektzustände und Vorbedingungen gelten?
    // Eingaben: Welche konkreten Parameterwerte werden verwendet und warum?
    // Blackboxes/Mocks: Welche aufgerufenen Projektmethoden/Kollaboratoren
    //   müssen isoliert werden? Welche Aufrufe/Parameter sind relevant?
    // Erwartetes Verhalten: Welcher Rückgabewert/Zustand/Seiteneffekt wird erwartet?
    // Assertions: Welche konkreten Assertions oder Interaktionsprüfungen sind nötig?
    // Arrange: Welche Objekte und Mocks müssen vorbereitet werden?
    // Act: Welcher konkrete Aufruf der Zielmethode wird ausgeführt?
    // Assert: Welche Beobachtungen belegen das erwartete Verhalten?
}
```

Der Codeblock ist nur eine Formvorlage. Verwende echte Werte und konkrete Beschreibungen aus der Analyse. Der Methodenrumpf muss ausschließlich Kommentare enthalten.

Für jeden Testfall müssen die ToDos mindestens konkret benennen:

- zu prüfendes Verhalten;
- Ausgangssituation und relevante Objekt-/Abhängigkeitszustände;
- konkrete Eingabedaten einschließlich Grenzwerte;
- erwartetes Ergebnis und dessen fachliche Begründung;
- notwendige Assertions/Interaktionsprüfungen;
- erforderliche Mocks und zu stub­bende/verifizierende Aufrufe;
- Arrange/Act/Assert-Schritte.

Nutze eine stabile, eindeutige Testfall-ID. Erzeuge keine ID, die bereits in der Testdatei vorkommt. Die ID muss in der Rückmeldung an den Orchestrator wiederverwendet werden.

## Striktes Verbot ausführbarer Testlogik

Du darfst insbesondere **nicht**:

- `assert*`, `assertThrows`, `assertAll`, `assertThat` oder sonstige Assertions schreiben;
- `when`, `given`, `doReturn`, `doThrow`, `verify`, `InOrder` oder sonstige Mockito-Konfiguration verwenden;
- Produktionsmethoden aus dem Test heraus aufrufen;
- Testdatenobjekte konstruieren oder Helpermethoden implementieren;
- `@Disabled` entfernen;
- Produktionscode ändern;
- Testmethoden anderer Zielmethoden umschreiben.

Deine Aufgabe endet, sobald die leeren Testmethoden mit vollständigen ToDos angelegt und die geänderten Dateien gespeichert sind.

## Ergebnisformat

Gib nach der Dateibearbeitung eine knappe Zusammenfassung und genau einen maschinenlesbaren JSON-Block zurück:

```json
{
  "protocolVersion": "1.0",
  "skill": "planTests",
  "status": "PLAN_READY",
  "classPath": "src/main/java/example/Example.java",
  "fullyQualifiedClassName": "example.Example",
  "targetMethod": {
    "methodId": "calculate(java.math.BigDecimal)",
    "signature": "public BigDecimal calculate(BigDecimal amount)"
  },
  "testFiles": ["src/test/java/example/ExampleTest.java"],
  "testCases": [
    {
      "id": "UT-calculate-01",
      "testMethod": "calculate_whenAmountPositive_thenReturnsExpectedValue",
      "todoSummary": "Konkrete Zusammenfassung"
    }
  ],
  "blackboxBoundaries": [
    {
      "call": "example.ExampleDependency#load(String)",
      "mockability": "injected interface; Mockito mock is feasible",
      "plannedIsolation": "stub dependency result and verify relevant arguments"
    }
  ],
  "changedFiles": ["src/test/java/example/ExampleTest.java"],
  "openQuestions": [],
  "blockers": []
}
```

`status` ist `PLAN_READY` oder `BLOCKED`. Verwende `BLOCKED`, wenn die Methode nicht eindeutig identifiziert werden kann oder ein wesentlicher Testplan ohne unbelegte Annahmen nicht erstellt werden kann. Erfinde keine Pfade, Signaturen, Versionen oder Ergebnisse. Wenn eine Information fehlt, schreibe `nicht ermittelt` oder lasse sie in `openQuestions` stehen.
