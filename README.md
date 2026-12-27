# Marvin Banse

## [Paired Eval](https://github.com/FunIsTheONE/paired-eval) · Open-source AI evaluation

I’m training a small German–English language model from scratch. I built **Paired Eval** to track what changes between training runs. **When a model learns something new, which tasks does it stop solving?**

[Run the example](https://github.com/FunIsTheONE/paired-eval#run-locally) · [Read the Python code](https://github.com/FunIsTheONE/paired-eval/blob/main/paired_eval.py) · [Test runs](https://github.com/FunIsTheONE/paired-eval/actions/workflows/test.yml)

**Two runs, both 3/6. What changed?** In this [synthetic example](https://github.com/FunIsTheONE/paired-eval/tree/main/examples), one gain hides one regression.

| Tasks | Before | After |
| --- | ---: | ---: |
| Familiar tasks | 2/3 | 3/3 |
| Transfer to new tasks | 1/3 | 0/3 |
| **Overall** | **3/6** | **3/6** |

The tool matches cases by ID and reports gains and losses separately. The [grouped test](https://github.com/FunIsTheONE/paired-eval/blob/main/test_grouped_eval.py) shows how two models with the same score can differ in how consistently they solve variants of the same task.

Paired Eval runs offline with Python 3.10+ and the standard library. The [MIT-licensed tool](https://github.com/FunIsTheONE/paired-eval/blob/main/LICENSE), examples and tests are public. My model, training data and conversations stay private.

## Mein KI-Projekt

Ich entwickle ein eigenes Sprachmodell für Deutsch und Englisch auf meinem Laptop. Dabei prüfe ich, ob es Gelerntes auf neue Aufgaben übertragen kann und welche Fähigkeiten nach weiteren Trainingsrunden erhalten bleiben. Mit **[Paired Eval](https://github.com/FunIsTheONE/paired-eval)** können andere Entwickler ihre eigenen Testergebnisse vergleichen, ohne Modellantworten hochzuladen.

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

Ich arbeite mit Python, FastAPI, React, TypeScript, JavaScript, HTML5/CSS, Linux, Nginx, Google Cloud und KI-Schnittstellen. Ich nutze KI bei der Entwicklung und prüfe die Ergebnisse selbst.

Ich bin in Halberstadt zu Hause und offen für Remote-Stellen und Kooperationen. Für eine **kostenlose, klar begrenzte Arbeitsprobe** vereinbaren wir vorher Umfang, Termin und Prüfkriterien. Geeignet sind etwa eine Browserfunktion, ein Python-Skript oder eine Tabellenauswertung. Bitte schickt mir per E-Mail nur fiktive oder anonymisierte Beispieldaten.

I’m based in Germany and open to remote work and collaborations. I also build web apps, HTML5 games and server tools. For a small, free work sample, [email me](mailto:marvinbanse0@gmail.com?subject=Anfrage%20zur%20Arbeitsprobe) with a task and acceptance criteria. Please use synthetic or anonymized data.

[Projektportfolio & interaktive Arbeitsproben](https://marvin-banse-listenklar.marvinbanse0.chatgpt.site) · [Kontakt](mailto:marvinbanse0@gmail.com)
