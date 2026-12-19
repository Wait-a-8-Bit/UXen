---
titel: "Cognitive Walkthrough: Erlernbarkeit ohne Testpersonen prüfen"
bereich: methoden
erstellt: 2026-12-19
zuletzt_geprueft: 2026-12-19
---

# Cognitive Walkthrough: Erlernbarkeit ohne Testpersonen prüfen

**Wofür:** Du willst wissen, ob Menschen einen Ablauf beim ersten Mal ohne Anleitung schaffen, hast aber noch keine Testpersonen. Im Cognitive Walkthrough geht ihr eine Aufgabe Schritt für Schritt aus Sicht neuer Nutzer durch und beantwortet bei jedem Schritt dieselben vier Fragen.

## Auf einen Blick

| Punkt | Angabe |
| --- | --- |
| Beteiligte | 2 bis 6 Personen aus verschiedenen Bereichen, z. B. Design, Produkt, Entwicklung, Fachseite; allein geht es auch |
| Dauer | etwa 90 Minuten für zwei vollständige Aufgaben, dazu die Vorbereitung |
| Material | Prototyp in beliebiger Detailtiefe oder fertiges Produkt, Zielgruppe, Aufgabe, aufgeschriebene Schrittfolge |
| Ergebnis | Liste der Schritte, an denen neue Nutzer vermutlich scheitern, jeweils mit Begründung |

## Wann geeignet

- **Gut geeignet:** neue, komplexe oder ungewohnte Abläufe, besonders früh in der Entwicklung. Beispiel: ein Tablet zur Anmeldung in einer Arztpraxis.
- **Weniger geeignet:** Websites mit vertrauten Standardmustern, etwa ein einfacher Bestellvorgang. Dort lohnt der Aufwand meist nicht.
- **Kein Ersatz für Tests:** Es sind keine Nutzer beteiligt. Die Ergebnisse bleiben Vermutungen.

| Methode | Blickwinkel | Leitfrage |
| --- | --- | --- |
| Cognitive Walkthrough | neue Nutzer, gedanklich eingenommen | Ist dieser Ablauf beim ersten Mal verständlich? |
| Heuristische Evaluation | Fachleute mit Richtlinien | Wo verstößt die Oberfläche gegen bekannte Grundsätze? |
| Usability-Test | echte Nutzer | Was passiert tatsächlich? |

## Ablauf

1. **Zielgruppe festlegen.** Beschreibt, was sie schon weiß und kennt. Pro Durchgang nur eine Zielgruppe.
2. **Aufgabe wählen.** Nehmt eine zentrale oder kritische Aufgabe, keine Randfunktion.
3. **Richtige Schrittfolge aufschreiben.** Haltet vorab jede Handlung bis zum Ziel fest, auch zulässige Nebenwege. Handgriffe, die immer zusammengehören, dürfen ein Schritt sein.
4. **Rollen verteilen.** Eine Person moderiert, eine zeigt den Ablauf, eine protokolliert. Alle dürfen mitbewerten.
5. **Regeln nennen.** Nicht umgestalten, nicht verteidigen, beim Verhalten der Nutzer bleiben.
6. **Schritt für Schritt bewerten.** Beantwortet die vier Fragen und notiert bei jedem Nein den Grund. Ein einziges Nein genügt, dann gilt der Schritt als nicht bestanden.
7. **Weitergehen, als hätte es geklappt.** So bleiben auch die späteren Schritte prüfbar.
8. **Zusammenfassen.** Nennt die nicht bestandenen Schritte, legt die nächsten fest und sucht Lösungen erst danach.

## Die vier Fragen

Sie gehen auf Wharton u. a. (1994) zurück und sind hier sinngemäß formuliert. Die rechte Spalte enthält Erfahrungswerte.

| Nr. | Frage | Typischer Grund für ein Nein |
| --- | --- | --- |
| 1 | **Ziel:** Wollen neue Nutzer an dieser Stelle überhaupt das erreichen, was der Schritt bewirkt? | Der Schritt ist nur aus Sicht des Systems nötig. |
| 2 | **Sichtbarkeit:** Bemerken sie, dass die richtige Handlung möglich ist? | Das Element liegt im Menü oder außerhalb des sichtbaren Bereichs. |
| 3 | **Zuordnung:** Verstehen sie, dass genau diese Handlung zu ihrem Ziel führt? | Fachbegriff, mehrdeutiges Symbol, zwei ähnliche Buttons. |
| 4 | **Rückmeldung:** Erkennen sie danach, dass sie vorangekommen sind? | Keine Bestätigung, oder die Änderung ist kaum zu sehen. |

**Kurzfassung bei wenig Zeit:** Spencer (2000) fasst die Fragen 1 bis 3 zusammen: Wissen die Nutzer, was hier zu tun ist? Und: Merken sie, dass es richtig war und sie ihrem Ziel näher sind? Notiert wird nur, was nicht überzeugt. Das geht schneller, ist laut Autor aber wahrscheinlich gröber und zeigt die Ursachen weniger deutlich.

## Protokoll zum Kopieren

```markdown
# Cognitive Walkthrough: [Aufgabe]
Datum: [Datum] · Geprüft: [Prototyp oder Version] · Protokoll: [Rolle]
Zielgruppe: [wer] · Vorwissen: [was sie kennt, was nicht]
Start: [Bildschirm] · Geschafft, wenn: [sichtbares Ergebnis]

| Nr. | Richtige Handlung | Ziel | Sichtbarkeit | Zuordnung | Rückmeldung | Bestanden | Begründung |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [Was wird wo getippt oder eingegeben?] | ja/nein | ja/nein | ja/nein | ja/nein | ja/nein | [Warum?] |

Ideen für später (nicht diskutieren): [Stichworte]
Nächste Schritte: [Befund, zuständig, Termin]
```

## Beispiel (erfunden)

Aufgabe: in der App einer Bücherei ein ausgeliehenes Buch verlängern. Zielgruppe: nutzt die App zum ersten Mal, kennt Apps allgemein gut.

| Nr. | Richtige Handlung | Bestanden | Begründung |
| --- | --- | --- | --- |
| 1 | Auf der Startseite „Mein Konto“ antippen | nein | Zuordnung: Hinter „Mein Konto“ erwarten neue Nutzer eher Adresse und Passwort als ihre Bücher. |
| 2 | In der Liste das Buch antippen | ja | Titel und Rückgabedatum sind zu sehen, die Detailansicht öffnet sich. |
| 3 | „Verlängern“ antippen | nein | Rückmeldung: Der Button wird nur grau. Ein neues Rückgabedatum erscheint nicht. |

## Typische Fehler

- **Die Gruppe sucht den Weg selbst.** Bewertet wird die vorher festgelegte Schrittfolge, nicht das eigene Herumprobieren.
- **Es wird gleich umgestaltet oder gerechtfertigt.** Beides kostet Zeit. Ideen kommen in die Liste für später.
- **Streit über Schrittgröße und Nebenwege.** Klärt das vor dem Termin.
- **„Ich finde das klar.“** Begründet aus dem Vorwissen der Zielgruppe, nicht aus dem eigenen.
- **Vermutungen klingen wie Fakten.** Schreibt „neue Nutzer könnten hier …“ statt „das ist ein Problem“.

## Wie verlässlich ist das?

Spencer verglich die Kurzfassung in einem einzelnen Projekt bei Microsoft mit einem Usability-Test derselben Oberfläche. Der Test fand neun Probleme, sechs davon hatte der Walkthrough bereits benannt. Von 13 vorhergesagten Problemen hatten zwei keinen Bezug zu den Testergebnissen. Die Person, die den Test durchführte, war beim Walkthrough dabei, der Vergleich war also nicht unabhängig.

Für die Praxis: Behebt zuerst, was eindeutig ist, und prüft die übrigen Befunde mit Nutzern, zum Beispiel mit dem [Usability-Testplan](../vorlagen/usability-testplan.md).

## Quellen

- [Nielsen Norman Group: Evaluate Interface Learnability with Cognitive Walkthroughs, 13.02.2022](https://www.nngroup.com/articles/cognitive-walkthroughs/), abgerufen am 19.12.2026 (gespeicherte Fassung vom 18.12.2026)
- [Nielsen Norman Group: How to Conduct a Cognitive Walkthrough Workshop, 10.04.2022](https://www.nngroup.com/articles/cognitive-walkthrough-workshop/), abgerufen am 19.12.2026 (gespeicherte Fassung vom 18.12.2026)
- [Spencer (2000): The Streamlined Cognitive Walkthrough Method, CHI 2000, S. 353–359, Volltext als PDF](https://fluidproject.atlassian.net/wiki/download/attachments/11606775/p353-spencer.pdf?api=v2), DOI 10.1145/332040.332456 laut [Literatureintrag](https://bibtex.github.io/CHI-2000-Spencer.html), beide abgerufen am 19.12.2026
- [Oregon State University, Kursseite CS589: Cognitive Walkthrough, bare bones](https://web.engr.oregonstate.edu/~burnett/CS589HCI/CognitiveWalkBareBones.html), abgerufen am 19.12.2026

---

Automatisiert mit KI erstellt. Angaben ohne Gewähr, bitte vor dem Einsatz prüfen.
