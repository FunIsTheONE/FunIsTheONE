# Marvin Banse

> **Open to paid roles and project work · Remote from Germany**  
> I’d love to work at **OpenAI** on AI evaluation and developer tools. I’d use Paired Eval to test whether Codex can fix the same bug when different developers describe it in their own words. [Get in touch](mailto:marvinbanse0@gmail.com?subject=AI%20evaluation%20collaboration)

## [Paired Eval](https://github.com/FunIsTheONE/paired-eval) · Open-source AI evaluation

I train a small German–English language model from scratch on my laptop. I built **Paired Eval** to answer a question I kept running into during training.

**When a model learns something new, which tasks does it stop solving?**

[Run the example](https://github.com/FunIsTheONE/paired-eval#run-locally) · [Read the code](https://github.com/FunIsTheONE/paired-eval/blob/main/paired_eval.py) · [View test runs](https://github.com/FunIsTheONE/paired-eval/actions/workflows/test.yml) · [MIT license](https://github.com/FunIsTheONE/paired-eval/blob/main/LICENSE)

### Eight days of work on my own AI · 20–28 December 2026

I develop this project independently. I work through ideas in long conversations with ChatGPT, then use Codex to turn them into code and tests. I compare the results case by case to see what improved and what broke.

**My local setup** · ASUS TUF Gaming A18 (FA808UH) with an AMD Ryzen 7 260, 16 GB RAM and an NVIDIA GeForce RTX 5050 Laptop GPU (8 GB VRAM). I already have the hardware I need for these experiments.

| Date | Milestone |
| --- | --- |
| 20 Dec | I saved the first checkpoint of my own language model and tested the first two versions locally. |
| 23 Dec | I published [Paired Eval](https://github.com/FunIsTheONE/paired-eval/tree/79d3b9a4a350f256555054163a4f89e33d201cef) and added a check for consistency across different versions of the same task. |
| 28 Dec | I [published a two-day comparison](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/self-assessment.md) of the system’s predictions and its actual scores. Its forecasts improved even though it solved one fewer case. |

[Research notes](https://github.com/FunIsTheONE/FunIsTheONE/tree/main/research) · [Paired Eval development history](https://github.com/FunIsTheONE/paired-eval/commits/main/)  
I share selected results, limitations and reproducible examples. Private conversations, training data and model weights stay off GitHub.

### Request a live review

[Request a walkthrough of the latest results](mailto:marvinbanse0@gmail.com?subject=Paired%20Eval%20-%20Live%20Review%20Request&body=Hi%20Marvin%2C%0A%0AI%20would%20like%20to%20arrange%20a%20live%20review%20of%20the%20latest%20aggregate%20results.%0A%0AName%20and%20team%3A%0APurpose%20of%20the%20review%3A%0APreferred%20times%20and%20time%20zone%3A%0A%0APlease%20contact%20me%20at%20this%20work%20address%20to%20arrange%20the%20session.)

I can show the latest aggregate measurements in a live session and explain how I check for regressions. The link opens an email draft. Sending it lets me see your request and arrange a time with you. It grants no access to my computer or private data.

### Same score, different skills

In this [reproducible example](https://github.com/FunIsTheONE/paired-eval/tree/main/examples), both runs pass half the cases. A gain on a familiar task hides a regression on a new one.

| Synthetic cases | Before | After | Gained | Lost |
| --- | ---: | ---: | ---: | ---: |
| Familiar tasks | 2/3 | 3/3 | 1 | 0 |
| Transfer tasks | 1/3 | 0/3 | 0 | 1 |
| **Overall** | **3/6** | **3/6** | **1** | **1** |

I maintain the Python tool, examples and tests. Paired Eval matches cases by ID and reports gains and losses separately. The [grouped evaluation](https://github.com/FunIsTheONE/paired-eval/blob/main/grouped_eval.py) checks whether **every variant** of a task passes. Both checks run offline with Python 3.10+ and the standard library.

### Can an AI learn its own limits?

I want to understand whether **self-awareness could emerge from an AI’s own experience**. My first experiments ask whether a system can predict its performance, recognize a recurring mistake and choose a better approach on the next task.

**28 December 2026 · Local experiment**  
My system predicted its scores more accurately on the second day of synthetic exercises. The average prediction error fell from **5.31 to 3.74 percentage points**, even as the system solved one fewer case. Estimating a skill and having it are two different things. These results do not establish consciousness.

[Read the results, limitations and next experiment](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/self-assessment.md) · [Reproduce the public consistency test](https://github.com/FunIsTheONE/FunIsTheONE/blob/main/research/self-assessment.md#reproduce-the-public-example)

## Mein KI-Projekt

Den ersten Stand meines eigenen Sprachmodells habe ich am **20. Dezember 2026** auf meinem Laptop gespeichert. Acht Tage später habe ich veröffentlicht, wie gut das System seine eigene Leistung einschätzen konnte. ChatGPT und Codex unterstützen mich beim Programmieren und Testen.

Kann eine KI durch eigene Erfahrungen lernen, wo ihre Grenzen liegen? Und könnte sich daraus eines Tages Bewusstsein entwickeln? Diese Fragen treiben mich an. Momentan prüfe ich, wie gut mein System seine Leistung vorhersagt und wie es mit neuen Formulierungen umgeht. Über [Paired Eval](https://github.com/FunIsTheONE/paired-eval) teile ich das Prüfwerkzeug und künstliche Beispiele. Modellgewichte, Trainingsdaten und Gespräche bleiben privat.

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
