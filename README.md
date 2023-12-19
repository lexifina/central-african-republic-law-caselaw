# Central African Republic: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Central African Republic's case law, which global-law reads at `central-african-republic/national/caselaw/`.

Decisions of the courts of République centrafricaine and of the international courts that judge its cases, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-supreme/`, `cour-de-cassation/`, `cour-d-etat/`, `cour-d-appel-*/`, ... `<année>/` | Decisions of the courts of République centrafricaine held by Juricaf | Juricaf (AHJUCAF), pseudonymised text |
| `ccja/<année>/` | OHADA Cour commune de justice et d'arbitrage judgments on appeals from courts of République centrafricaine | Juricaf (AHJUCAF); earlier rows from the Hugging Face OHADA CCJA corpus |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the pseudonymised version it publishes.

Currently: 110 decisions from 1982-09-04 to 2023-12-19, 98.2% of the 112 published by these sources (juricaf 53; ccja_found 25; ccja_read 1323; ccja_total 1323; ccja_scaled 25; legacy_not_elsewhere {'national': 25, 'cc': 1, 'ccja': 8}); 2 held back (family 1, minor 1). By court: Cour de cassation (République centrafricaine) 48, Cour commune de justice et d'arbitrage (OHADA) 33, Cour suprême de la République centrafricaine 13, Tribunal administratif (République centrafricaine) 10, Cour d'appel de Bangui (République centrafricaine) 5, Cour constitutionnelle centrafricaine 1.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
