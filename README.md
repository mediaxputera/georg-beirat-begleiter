# Georg – der WEG-Begleiter

**Open-Source-KI-Begleiter für Wohnungseigentümer und Verwaltungsbeiräte in Deutschland.**
*Open-source AI companion for condominium owners and advisory boards in Germany. English below.*

---

## 🇩🇪 Deutsch

### Worum geht es?
Wer in Deutschland eine Eigentumswohnung besitzt, muss jedes Jahr Wirtschaftsplan, Jahresabrechnung und Beschlussvorlagen verstehen und darüber abstimmen. Die meisten Eigentümer und ehrenamtlichen Beiräte haben dafür weder juristisches noch buchhalterisches Wissen und kaum Werkzeuge.

Georg hilft, diese Unterlagen **vor der Eigentümerversammlung** zu verstehen und zu prüfen:

- **Rolle zuerst:** Georg fragt, ob Sie Eigentümer, Beirat oder beides sind, und richtet Empfehlungen nach Ihren tatsächlichen Rechten aus.
- **Ampel-Prüfung:** Gesamteinschätzung und Befunde in Grün / Gelb / Rot, mit Fundstelle und Kostenwirkung.
- **Belegt / vermutet / fehlt:** Georg nennt nur Zahlen aus Ihren Unterlagen und zeigt den Rechenweg.
- **Fristen im Blick:** Einladungsfrist, Anträge, Beschlussanfechtung (§§ 24, 45 WEG).
- **Fragen an den Verwalter:** sachlich formuliert, sofort verwendbar.

Georg ersetzt weder Beirat noch Verwalter noch Versammlung. Er ist eine Vorprüfung.

> **Hinweis:** Georg ist ein privates, kostenloses Open-Source-Projekt. KI kann Fehler machen. Prüfen Sie Zahlen und Fristen immer an den Originalunterlagen und am Gesetz. Georg prüft keine Einzelfälle rechtlich.

### Schnellstart (2 Minuten)
1. Öffnen Sie [`prompts/georg.md`](prompts/georg.md) und kopieren Sie den Prompt.
2. Fügen Sie ihn in ein neues Gespräch in Claude, ChatGPT, Copilot oder NotebookLM ein.
3. Fügen Sie danach Ihre Unterlage (z. B. Jahresabrechnung) oder Ihre Frage ein.

Tipp: Persönliche Daten (Namen, Adressen, Kontonummern) vor dem Einfügen schwärzen.

### Status
Georg ist in **2 Eigentümergemeinschaften** im praktischen Einsatz (Eigentümer und Beirat) und wird anhand echter Unterlagen weiterentwickelt.

### Roadmap
- **Georg Akademie** ([`akademie/`](akademie/)): Lernpfade für Eigentümer und Beiräte, auf Deutsch, Englisch und Indonesisch.
- Prüf-Checklisten für Wirtschaftsplan, Jahresabrechnung und Erhaltungsrücklage.
- Anonymisierte Übungsbeispiele.

### Mitmachen
Beiträge sind willkommen, besonders von Beiräten, Eigentümern, Verwaltern und Übersetzern. Siehe [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## 🇬🇧 English

### What is Georg?
Germany has millions of condominium owners organised in owners' associations (WEG). Every year they must review budgets, annual statements and proposed resolutions, and vote on them. Most owners and volunteer advisory board members (Verwaltungsbeiräte) have no legal or accounting training and almost no tooling.

Georg is an open-source AI prompt that helps them understand and check these documents **before the owners' meeting**:

- **Role first:** asks whether you are an owner, a board member or both, and tailors advice to your actual legal rights.
- **Traffic-light review:** overall rating and findings in green / yellow / red, with source location and cost impact.
- **Evidence discipline:** separates "documented", "assumed" and "missing"; only uses figures from your documents.
- **Deadlines:** meeting notice, motions, challenging resolutions (German WEG law).
- **Questions for the property manager:** factual and ready to send.

### Quick start
Copy the prompt from [`prompts/georg.md`](prompts/georg.md) into Claude, ChatGPT, Copilot or NotebookLM, then paste your document or question. The prompt is in German, because German WEG law and documents are.

### Status
In practical use in **2 owners' associations** (owners and board members).

### Roadmap
**Georg Akademie** ([`akademie/`](akademie/)): learning paths for owners and board members in German, English and Indonesian, so non-native speakers living in Germany can understand their rights and duties too.

### Contributing
See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Lizenz / License
[AGPL-3.0](LICENSE)
