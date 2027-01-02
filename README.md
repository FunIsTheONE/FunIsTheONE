# Marvin Banse · Local AI and open-source evaluation

I maintain **[Paired Eval](https://github.com/FunIsTheONE/paired-eval)**, a Python tool that shows which test cases a model update breaks, even when its total score stays the same. I built it while training a small German–English language model and testing **Lucy**, my local AI project.

[Run the bug report example](https://github.com/FunIsTheONE/paired-eval/blob/main/examples/bug-reports.md) · [Inspect the tests](https://github.com/FunIsTheONE/paired-eval/blob/main/test_grouped_eval.py) · [Check CI](https://github.com/FunIsTheONE/paired-eval/actions/workflows/test.yml) · [Local AI results](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/local-ai-2027-01-02.md)

## Can a fix survive a reworded report?

Imagine an update that fixes one description of a tag ordering bug but breaks one description of a timeout bug. If you only track the total, the release looks fine.

| Synthetic example | Baseline | Candidate |
| --- | ---: | ---: |
| Individual reports passing | 4 / 6 | 4 / 6 |
| Bugs fixed under both wordings | **2 / 3** | **1 / 3** |

I added a [group regression check](https://github.com/FunIsTheONE/paired-eval/blob/main/grouped_eval.py) that can stop this release. The [example](https://github.com/FunIsTheONE/paired-eval/blob/main/examples/bug-reports.md) includes the reports, acceptance checks and synthetic scores. Run it from the repository root with Python 3.10+ and the standard library.

~~~sh
python grouped_eval.py examples/bug-reports-before.jsonl examples/bug-reports-after.jsonl --size 2 --gate group
~~~

The example prints a report and deliberately exits with status 1. I maintain the command-line tools, fixtures and tests under the [MIT license](https://github.com/FunIsTheONE/paired-eval/blob/main/LICENSE).

## Lucy · Can earlier experience change the next decision?

**2 January 2027** · In my island simulation, an agent can keep working on a design or take a break. I wanted to know whether changing the history of what helped could change its next move, even with the most recent result held constant.

In four synthetic checks, the earlier planner matched the option favored by the supplied history **once**. The revised planner matched it **four times**. These checks test a particular behavior in a private prototype. The public Paired Eval example above uses separate, fictional data.

<details>
<summary>See all four decisions, the test setup and limitations</summary>

| Last attempt | Earlier examples favored | Earlier planner | Revised planner |
| --- | --- | --- | --- |
| Improved | Keep working | Keep working | Keep working |
| Improved | Garden | Keep working | Garden |
| Unchanged | Keep working | Read | Keep working |
| Unchanged | Garden | Read | Garden |

I ran both versions at the same simulated time with the same energy, weather and available activities. Each fixture supplied 20 earlier comparisons with a deliberately strong difference between the options. A pass means the planner chose the option that had done better in that fixture.

These were development tests. The result leaves open whether the planner improves outcomes on new tasks. I also ran **107 local software tests** and checked scheduling over **120 simulated days**. Those checks cover software behavior and continuity. They cannot establish consciousness or general intelligence.

My next experiment will freeze the scoring criteria, hold back entire task families and measure the outcome of the next attempt after a delay.

</details>

I started saving checkpoints on **20 December 2026** and published Paired Eval on **23 December**. I build independently, using ChatGPT to challenge ideas and Codex to help implement and test them. My [language experiments](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/local-ai-2027-01-02.md) separate the 3.11-million-parameter model from the rules surrounding it. The model alone gained just one answer on one fixed 20-question set. [Earlier work on predicting mistakes](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/self-assessment.md)

**My local setup** · ASUS TUF Gaming A18 (FA808UH) with an AMD Ryzen 7 260, 16 GB RAM and an NVIDIA GeForce RTX 5050 Laptop GPU (8 GB VRAM). I already have the hardware I need for these experiments.

## How I would use six months of ChatGPT Pro and Codex

Through [Codex for Open Source](https://openai.com/form/codex-for-oss/), I would focus on maintaining Paired Eval. I would use Codex to turn issue reports into minimal test cases, review changes against earlier behavior and document what each release fixes or breaks.

My next public milestone is a worked example with two actual versions of a small Python program. Readers will be able to regenerate the scores from the tests and verify the exit codes in CI.

**Open to paid AI evaluation and developer tools work, including at OpenAI.** I work remotely from Germany.

[Request a walkthrough of the latest results](mailto:marvinbanse0@gmail.com?subject=Paired%20Eval%20-%20Live%20Review%20Request&body=Hi%20Marvin%2C%0A%0AI%20would%20like%20to%20arrange%20a%20live%20review%20of%20the%20latest%20aggregate%20results.%0A%0AName%20and%20team%3A%0APurpose%20of%20the%20review%3A%0APreferred%20times%20and%20time%20zone%3A%0A%0APlease%20contact%20me%20at%20this%20work%20address%20to%20arrange%20the%20session.)

I can walk through aggregate results in a scheduled session. The link opens an email draft. Private conversations, training data, model weights and the local environment stay private.

## Mein KI-Projekt

Ich entwickle Lucy auf meinem Laptop. In einer simulierten Inselwelt prüfe ich, wie sich frühere Erfahrungen auf spätere Entscheidungen auswirken. In vier gezielten Testfällen wählte die neue Planung viermal die zuvor erfolgreichere Möglichkeit. Ob das bei neuen Aufgaben tatsächlich zu besseren Ergebnissen führt, will ich als Nächstes messen. Meine langfristige Frage ist, ob sich aus Erfahrung ein Selbstbild entwickeln kann.

Aus diesen Versuchen ist [Paired Eval](https://github.com/FunIsTheONE/paired-eval) entstanden. Das Werkzeug zeigt zum Beispiel, wenn eine Software nach einem Update gleich viele Tests besteht, aber bei einer anderen Formulierung desselben Problems scheitert. [Ergebnisse zum Sprachmodell und zu den Sprachregeln](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/local-ai-2027-01-02.md)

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
