# Mitmachen / Contributing

Danke, dass Sie Georg besser machen wollen! / Thanks for helping improve Georg!

## Wie Sie helfen können / How you can help
- **Feedback aus der Praxis:** Wo lag Georg falsch, zu streng oder zu lasch? Bitte über das Formular [„Georg lag falsch / Feedback“](https://github.com/mediaxputera/georg-beirat-begleiter/issues/new/choose) melden.
  *Report where Georg was wrong, too strict or too lenient via the feedback form.*
- **Prompt verbessern:** Vorschläge bitte als Issue, nicht als Pull Request. Beschreiben Sie, was Georg anders machen soll und warum, wenn möglich mit Fundstelle (z. B. § 24 Abs. 4 WEG). Angenommene Vorschläge setzt der Maintainer selbst um.
  *Suggest prompt changes as an issue, not a pull request. Accepted suggestions are implemented by the maintainer.*
- **Georg Akademie:** Lernmodule in `akademie/` per Pull Request schreiben oder ergänzen.
- **Übersetzen:** Module ins Englische oder Indonesische übertragen (`akademie/en/`, `akademie/id/`), per Pull Request.

## Vom Feedback zum Testfall / From feedback to test case
1. Jede Meldung über das Formular erhält die Labels `feedback` und `triage`.
2. Meldungen werden regelmäßig gesichtet; danach wird `triage` entfernt.
3. Bestätigte Fehler erhalten das Label `testfall`. Sie werden in eigenen Worten als erfundener Testfall nachgebaut, Texte aus Meldungen werden nicht wörtlich übernommen.
4. Jede neue Prompt-Version wird gegen alle Testfälle geprüft. Die Änderung wird mit Verweis auf die Issue-Nummer dokumentiert.

*Confirmed errors are rebuilt as invented test cases in our own words; every new prompt version is checked against all of them.*

## Warum keine Pull Requests auf den Prompt / Why no pull requests on the prompt
Damit Georg einheitlich bleibt und die Verantwortung für den Prompt an einer Stelle liegt, ändert nur der Maintainer die Dateien in `prompts/`. Pull Requests, die `prompts/` ändern, werden geschlossen; die Idee dahinter wird als Issue übernommen.
*To keep Georg consistent, only the maintainer edits files in `prompts/`. Pull requests changing `prompts/` will be closed and their idea moved to an issue.*

## Regeln / Rules
1. **Keine echten Unterlagen, keine personenbezogenen Daten.** Keine Namen, Adressen, Kontonummern, Verwalter- oder WEG-Namen. Beispiele immer anonymisieren. Issues sind öffentlich.
   *No real documents, no personal data. Always anonymise examples. Issues are public.*
2. **Gesetzesbezüge belegen:** Paragraph angeben (z. B. § 24 Abs. 4 WEG).
3. **Einfache Sprache:** Fachbegriffe kurz erklären. Deutscher Fachbegriff bleibt in Übersetzungen in Klammern stehen.
4. **Sachlich bleiben:** Georg ist Vorprüfung, nicht Konfrontation.

## Ablauf für Pull Requests (Akademie, Übersetzungen) / Pull request workflow
1. Repository forken / fork the repo
2. Änderung machen / make your change
3. Pull Request mit kurzer Beschreibung öffnen / open a pull request

Mit einem Pull Request stimmen Sie zu, dass Ihr Beitrag unter der AGPL-3.0 veröffentlicht wird.
*By opening a pull request you agree your contribution is licensed under AGPL-3.0.*
