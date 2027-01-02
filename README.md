# Marvin Banse · Local AI and evaluation

I train a small German–English language model on my laptop and maintain **[Paired Eval](https://github.com/FunIsTheONE/paired-eval)**, an open-source Python tool for finding regressions hidden by an unchanged score.

[Run the example](https://github.com/FunIsTheONE/paired-eval#run-locally) · [Read the latest results](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/local-ai-2027-01-02.md) · [Inspect the tests](https://github.com/FunIsTheONE/paired-eval/actions/workflows/test.yml) · [Get in touch](mailto:marvinbanse0@gmail.com?subject=AI%20evaluation%20collaboration)

## What changed in my AI? · 2 January 2027

“Does the greenhouse need electricity?” and “Is electricity necessary for the greenhouse?” ask the same question. My system could answer one phrasing and miss the other. To find out why, I tested the language model and the rule-based interpreter separately.

| What I tested | What I observed |
| --- | --- |
| German question wording | Across 121 rounds, selecting a rule recovered **952** previously missed cases and preserved all **484** direct controls. The examples repeat a small set of sentence patterns. |
| Language model alone | After 450 more training steps, the two fixed test scores went from 2/20 and 0/20 to **2/20 and 1/20**. One additional answer is weak evidence of progress. |
| Continuity in a simulated world | A local agent can receive a message during a break, return to it later and refer to an earlier workshop event. Its model selects among prepared phrases. **31 local software tests** passed across five suites. |

[Check the counts and limitations](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/local-ai-2027-01-02.md) · [Earlier experiment on predicting mistakes](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/self-assessment.md)

I started saving model checkpoints on **20 December 2026** and published Paired Eval on **23 December**. I build this project independently, using ChatGPT to challenge ideas and Codex to help implement and test them. My current model has **3.11 million parameters**. The simulation gives me a way to test memory, timing and decisions across days.

**My local setup** · ASUS TUF Gaming A18 (FA808UH) with an AMD Ryzen 7 260, 16 GB RAM and an NVIDIA GeForce RTX 5050 Laptop GPU (8 GB VRAM). I already have the hardware I need for these experiments.

## Paired Eval · My open-source work

In the [six-case example](https://github.com/FunIsTheONE/paired-eval/tree/main/examples), both runs score **3/6**. One familiar task improves while a transfer case breaks. The tool identifies the swap, and an optional check can stop a release. The [grouped check](https://github.com/FunIsTheONE/paired-eval/blob/main/grouped_eval.py) also asks whether every wording of a task passes.

I maintain the [comparison code](https://github.com/FunIsTheONE/paired-eval/blob/main/paired_eval.py), test cases, examples and [CI workflow](https://github.com/FunIsTheONE/paired-eval/actions/workflows/test.yml). The tool runs offline with Python 3.10+ and the standard library. [MIT license](https://github.com/FunIsTheONE/paired-eval/blob/main/LICENSE)

### How I would use six months of ChatGPT Pro and Codex

For [Codex for Open Source](https://openai.com/form/codex-for-oss/), my priority is to make Paired Eval useful to other maintainers. I would use Codex to reproduce reported bugs with synthetic inputs, review fixes against regression tests and prepare release notes.

My first planned example asks whether a coding assistant can fix the same bug when developers describe it differently. I would publish the synthetic reports, scoring rules and results, including any regressions.

**Open to paid AI evaluation and developer tools work, including at OpenAI.** I work remotely from Germany.

[Request a walkthrough of the latest results](mailto:marvinbanse0@gmail.com?subject=Paired%20Eval%20-%20Live%20Review%20Request&body=Hi%20Marvin%2C%0A%0AI%20would%20like%20to%20arrange%20a%20live%20review%20of%20the%20latest%20aggregate%20results.%0A%0AName%20and%20team%3A%0APurpose%20of%20the%20review%3A%0APreferred%20times%20and%20time%20zone%3A%0A%0APlease%20contact%20me%20at%20this%20work%20address%20to%20arrange%20the%20session.)

I can walk through aggregate results in a scheduled session. The link opens an email draft. Private conversations, training data, model weights and the local environment stay private.

## Mein KI-Projekt

Seit dem 20. Dezember 2026 trainiere ich auf meinem Laptop ein eigenes Sprachmodell. In einer simulierten Inselwelt mit Haus, Nachbarschaft und Werkstatt prüfe ich, wie ein KI-System frühere Ereignisse später wieder aufgreift. Mich interessiert, ob sich aus Erfahrung einmal Selbstbewusstsein entwickeln könnte. Die bisherigen Versuche messen einzelne Fähigkeiten und belegen kein Bewusstsein.

[Meine aktuelle Auswertung](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/local-ai-2027-01-02.md) trennt die Fortschritte der Sprachregeln von denen des Modells. Als Nächstes will ich ganze Satzmuster zurückhalten und später prüfen, ob eine gelernte Strategie auch bei unbekannten Formulierungen hilft.

**KI-Entwicklungswerkstatt** · In einem weiteren Python-Prototyp erprobe ich die Zusammenarbeit mehrerer KI-Helfer. Er speichert Arbeitsstände und berücksichtigt Verbrauchsgrenzen. Bei Fehlern oder ausgeschöpften Kontingenten können manuelle Eingriffe nötig sein.

## Weitere Projekte

| Projekt | Was ich entwickelt habe |
| --- | --- |
| NEXORA | Webplattform mit React, TypeScript und FastAPI auf Linux mit Nginx, DNS und HTTPS. Die frühere Cloud-Demo pausiert. |
| JACKPOT CHAINSTORM | Spielbarer HTML5-Prototyp mit Kaskaden, Kettenmechanik und Bonusfunktionen ohne Echtgeldbetrieb. |
| BombSquad / Ballistica | Linux-Spielserver ohne grafische Oberfläche, den ich mit Python angepasst habe. |
| Bäckerei-Workflow-App | Prototyp für Anwesenheit, Kühlkontrollen, Reinigungslisten, Retouren und Abschriften. Die Einführung im Betrieb ist offen. |
| Geschichtsquiz | 200 Fragen mit Quellen und zusätzlicher KI-Prüfung. Integration, Codeprüfung und Abschlusstests stehen aus. |

Als weiteres Projekt plane ich ein **Minecraft-Bedrock-Fantasy-RPG** mit Fähigkeiten, Quests und Dungeons. Der automatische Bauablauf ist noch offen.

## Zusammenarbeit · Work with me

Ich möchte **bei OpenAI arbeiten** oder in einem bezahlten Projekt an der Auswertung von KI-Systemen mitwirken. Für meine bisherigen Versuche reicht mein eigener Laptop aus. [Veröffentlichte Forschungsnotizen](https://github.com/FunIsTheONE/FunIsTheONE/tree/main/research)

Ich arbeite mit Python, FastAPI, React, TypeScript, JavaScript, HTML5/CSS, Linux, Nginx, Google Cloud und KI-Schnittstellen. Ich nutze KI bei der Entwicklung und prüfe die Ergebnisse selbst.

Ich bin in Halberstadt zu Hause und offen für Remote-Stellen und Kooperationen. Für eine **kostenlose, klar begrenzte Arbeitsprobe** vereinbaren wir vorher Umfang, Termin und Prüfkriterien. Geeignet sind etwa eine Browserfunktion, ein Python-Skript oder eine Tabellenauswertung. Bitte schickt mir per E-Mail nur fiktive oder anonymisierte Beispieldaten.

I’m based in Germany and open to remote work and collaborations. I also build web apps, HTML5 games and server tools. For a small, free work sample, [email me](mailto:marvinbanse0@gmail.com?subject=Anfrage%20zur%20Arbeitsprobe) with a task and acceptance criteria. Please use synthetic or anonymized data.

[Projektportfolio & interaktive Arbeitsproben](https://marvin-banse-listenklar.marvinbanse0.chatgpt.site) · [Kontakt](mailto:marvinbanse0@gmail.com)
