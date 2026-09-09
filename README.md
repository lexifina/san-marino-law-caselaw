# San Marino law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is San Marino's case law, which global-law reads at `san-marino/national/caselaw/`. The legislation is in [lexifina/san-marino-law](https://github.com/lexifina/san-marino-law).

Decisions of the Collegio Garante della Costituzionalità delle Norme, San Marino's constitutional court (constitutional review of laws, admissibility of referendums, conflicts between constitutional bodies, review of the Capitani Reggenti and of judges), as published by the Collegio itself in the "Pronunce" database on collegiogarante.sm: sentenze, ordinanze, pareri and the verbali verifying referendum signatures, from the first sentenza (1/2004) on. One file and one commit per decision, in decision-date order, each commit dated the day of the decision and credited to the Collegio. Protected matters (minors, family, sexual offences, health, asylum) are left out. Layout: `collegio-garante/<year>/<kind>-<number>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 188 decisions from 2004-02-10 to 2026-09-09 (96.9% of the 194 pronunce listed on collegiogarante.sm); 4 held back as protected; 2 scanned without a text layer. 27 pronunce published only as scans without a text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`); OCR text is checked (the Collegio's vocabulary, the pronuncia's own number, the year in its heading) and held when it fails.

The ordinary courts (Tribunale Unico: Commissario della Legge, Giudice d'Appello, Giudice per la Terza Istanza) do not publish their judgments online, so they are not here.
