# Germany — legal sources (verified)

## NIS2UmsuCG / BSIG 2025

<!-- meta: theme=statute; type=reference; date=2026-07-26; surfaces=data,docs; guard=none -->

- **Official citation:** Gesetz zur Umsetzung der NIS-2-Richtlinie und zur
  Regelung wesentlicher Grundzüge des Informationssicherheitsmanagements in der
  Bundesverwaltung vom 2. Dezember 2025, Bundesgesetzblatt Teil I, 2025, Nr.
  301, ausgegeben zu Bonn am **5. Dezember 2025**. Article 1 enacts the
  BSI-Gesetz ("BSIG 2025"); Artikel 29 repeals the BSI-Gesetz of 2009.
  "NIS2UmsuCG" is the usual name: the act has no short title (corrected
  2026-11-20; see the section of that date).
- **Official URLs:**
  - BGBl. announcement: https://www.recht.bund.de/bgbl/1/2025/301/VO.html
  - Regelungstext (PDF): https://www.recht.bund.de/bgbl/1/2025/301/regelungstext.pdf
  - Consolidated BSIG 2025: https://www.gesetze-im-internet.de/bsig_2025/
  - BSI press, "ab morgen in Kraft" (05-12-2025): https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2025/251205_NIS-2-Umsetzungsgesetz_in_Kraft.html
- **Retrieved:** 2026-06-03 (official BGBl + BSI press).

### Verified facts

| Fact | Source | Detail | Status |
|---|---|---|---|
| Published | BGBl. I 2025 Nr. 301 | 5 December 2025 | ✅ |
| **Entry into force** | BSI press "ab morgen in Kraft" (05-12) + BGBl | **6 December 2025** | ✅ |
| Mechanism | BGBl text | Art. 1 enacts a new BSIG ("BSIG 2025"); Art. 2 to 28 amend other texts; Art. 29 repeals the BSIG of 14 August 2009 (corrected 2026-11-20) | ✅ |
| Authority | BSIG / BSI | BSI = national authority + CSIRT; about 29,500 entities with duties for the first time (BSI, read 2026-11-20); no source on file gives the number of all entities covered | ✅ |
| Categories | BSIG | "besonders wichtige" + "wichtige Einrichtungen" | ✅ |

### Corrections to internal data (official source wins)

`transposition-references.ts` (DE block) has `transposedAt`/`enforcementDate =
"2025-03-01"` → **wrong**. Official entry into force is **2025-12-06**.
`de.yaml` already has the correct date (`entry_into_force` 2025-12-06) — align
`transposition-references.ts` to it.

> Note: `de.yaml`'s `law.provisional: true` is about Reglyze's **article-mapping**
> pending German-auditor validation, NOT the law's status — the NIS2UmsuCG **is
> in force** (2025-12-06). Keep that distinction in the provisional reason.

### Still to pin (next pass)

- §32 (Aufsicht/inspections) and §38 (management-body duty) exact wording — the
  DE gap analysis flagged `transposition-references.ts` prose as mis-citing these
  vs `de.yaml`; verify against the consolidated BSIG 2025 (gesetze-im-internet)
  before rewording customer copy.

## Supply chain — BSIG 2025 § 30

<!-- meta: theme=supply-chain; type=reference; date=2026-10-29; surfaces=data,doc-gen; guard=apps/core-api/test/multi-frame-export.test.ts -->

- **Source read:** consolidated BSIG 2025, https://www.gesetze-im-internet.de/bsig_2025/__30.html
- **Retrieved + read:** 2026-07-25 (§ 30 Abs. 1–8 read in full); 2026-10-29 (Abs. 1–9 read again in full, for the presumption question).

### Fact table

| Fact | Source | Verbatim (official) | Status |
|---|---|---|---|
| Supply chain = § 30 Abs. 2 **Nr. 4** | § 30 Abs. 2 Nr. 4 | "Sicherheit der Lieferkette einschließlich sicherheitsbezogener Aspekte der Beziehungen zu unmittelbaren Anbietern oder Diensteanbietern" | ✅ |
| **General documentation duty** over the whole risk-management obligation | § 30 Abs. 1 Satz 3 | "Die Einhaltung der Verpflichtung nach Satz 1 ist durch die Einrichtungen zu dokumentieren." | ✅ |
| NIS2 art. 21(3) (supplier-specific vulnerabilities, product quality, coordinated risk assessments) is **NOT** transposed in § 30 | § 30 Abs. 1–8 | Abs. 3–5 concern the precedence of Commission implementing acts; Abs. 6 concerns certification; no Absatz reproduces art. 21(3) | ✅ (absence confirmed on the full section) |
| Certification can be made mandatory for named ICT products/services/processes | § 30 Abs. 6 | "dürfen … bestimmte IKT-Produkte, IKT-Dienste und IKT-Prozesse nur verwenden, wenn diese über eine Cybersicherheitszertifizierung gemäß europäischer Schemata nach Artikel 49 der Verordnung (EU) 2019/881 verfügen" (by Rechtsverordnung under § 56 Abs. 3) | ✅ |
| **No supplier register, no data-exposure duty** | § 30 | § 30 lists the measure areas; it mandates neither a supplier inventory nor documentation of what data a supplier can access | ✅ (absence confirmed) |
| **No presumption of conformity** for IT-Grundschutz or for "ISO/IEC 27001 auf der Basis von IT-Grundschutz" | § 30 Abs. 1–9 | § 30 names no standard and contains neither "Vermutung" nor "vermutet" nor "Grundschutz" (read in full 2026-10-29). Until that day the IT-Grundschutz profile export told the auditor that such a certificate "confers a strong presumption of conformity with § 30 BSIG". | ✅ (absence confirmed, 2026-10-29) |
| Sector-specific security standards: proposed, then found suitable by the BSI on request | § 30 Abs. 8 Satz 1 und 3 | "Besonders wichtige Einrichtungen und ihre Branchenverbände können branchenspezifische Sicherheitsstandards zur Gewährleistung der Anforderungen nach Absatz 1 vorschlagen." / "Das Bundesamt stellt auf Antrag fest, ob die vorgeschlagenen Sicherheitsstandards branchenspezifisch und geeignet sind, die Anforderungen nach Absatz 1 zu gewährleisten und veröffentlicht diese auf seiner Internetseite." | ✅ (2026-10-29) |
| The same for operators of critical installations | § 30 Abs. 9 | "Betreiber kritischer Anlagen können branchenspezifische Sicherheitsstandards zur Gewährleistung der Anforderungen in Bezug auf kritische Anlagen nach § 30 Absatz 1 Satz 1 in Verbindung mit § 31 Absatz 1 und 2 Satz 1 vorschlagen. Absatz 8 Satz 2 bis 6 gilt entsprechend." | ✅ (2026-10-29) |

### Why this matters to the product

Germany transposes 21(2)(d) verbatim and adds nothing prescriptive on suppliers
— but § 30 Abs. 1 Satz 3 turns **evidence itself into the statutory duty**:
compliance must be documented. For a German customer the selling point is not a
supplier register (not required) but the auditable trail that the supply-chain
measure was taken. Note also Abs. 6: an ICT product may become unusable unless
EU-certified, once the BMI issues the Rechtsverordnung — a supply-chain
constraint worth tracking, adjacent to Poland's high-risk-supplier regime.

## Defect: every Article 21 control of a German organisation cited § 31 BSIG, which binds operators of critical installations alone, and the mapping misquoted § 30 (fixed 2026-11-19)

<!-- meta: theme=statute,documents; type=scope-error,wrong-citation,law-misread,overclaim,test-pinned; date=2026-11-19; surfaces=data,ui,doc-gen,prompt,test; guard=packages/regulatory-data/test/de-measures-follow-30-31.test.ts,packages/regulatory-data/test/nis2-mappings-loader.test.ts -->

- **Primary texts read on 2026-11-19 (07:18 UTC):** §§ 30 and 31 of the
  BSIG as it stands, one page each:
  - https://www.gesetze-im-internet.de/bsig_2025/__30.html (sha256
    `3fd7dcb4383f5871c8c5527cbf8b96270ab2dfafa0aa886502c124c274dbd86a`), kept
    as `docs/research/eur-lex/de-bsig-2025-par-30.txt`;
  - https://www.gesetze-im-internet.de/bsig_2025/__31.html (sha256
    `1869439237918fdadad1a2ca004dae5522ee4472d0a37e778b9b34b3a73c65ae`), kept
    as `docs/research/eur-lex/de-bsig-2025-par-31.txt`.

  The converter that made both reproduces the archived `-par-32.txt` byte for
  byte. The whole act on one page,
  https://www.gesetze-im-internet.de/bsig_2025/BJNR12D0B0025.html, fetched the
  same day at 03:39 UTC, has the sha256 recorded on 2026-11-15 (`436bc1fa…`,
  « Zuletzt geändert durch Art. 8 G v. 22.10.2026 I Nr. 318 ») and the same
  § 31. § 28 Abs. 1 was read in the archived `-par-28.txt`.
- **Why:** the T7 review of the German documents handed over a lead: § 31
  mapped to Article 21, « KRITIS only ». The mapping was then read whole
  against §§ 30 and 31.

### Fact table

| Fact | Source | Verbatim (official) | Status |
|---|---|---|---|
| § 30 binds the essential and the important entities | § 30 Abs. 1 Satz 1 | "Besonders wichtige Einrichtungen und wichtige Einrichtungen sind verpflichtet, geeignete, verhältnismäßige und wirksame technische und organisatorische Maßnahmen, die in Absatz 2 konkretisiert werden, zu ergreifen, …" | ✅ |
| § 31 binds operators of critical installations alone, in both its paragraphs | § 31 Abs. 1 and 2 | "(1) Für Betreiber kritischer Anlagen gelten …" / "(2) Betreiber kritischer Anlagen sind verpflichtet, für die informationstechnischen Systeme, Komponenten und Prozesse, die für die Funktionsfähigkeit der von ihnen betriebenen kritischen Anlagen maßgeblich sind, Systeme zur Angriffserkennung einzusetzen." | ✅ |
| Operators of critical installations are essential entities | § 28 Abs. 1 Nr. 1 | "Als besonders wichtige Einrichtung gelten 1. Betreiber kritischer Anlagen," | ✅ |
| State of the art: « sollen »; the all-hazards approach: « müssen »; the list is a minimum | § 30 Abs. 2 Satz 1 and 2 | "Maßnahmen nach Absatz 1 sollen den Stand der Technik einhalten, die einschlägigen europäischen und internationalen Normen berücksichtigen und müssen auf einem gefahrenübergreifenden Ansatz beruhen. Die Maßnahmen müssen zumindest Folgendes umfassen:" | ✅ |
| Secured emergency communication only where appropriate | § 30 Abs. 2 Nr. 10 | "… sowie gegebenenfalls gesicherte Notfallkommunikationssysteme innerhalb der Einrichtung." | ✅ |
| Abs. 5 itself empowers the Federal Ministry of the Interior | § 30 Abs. 5 | "… können diese Bestimmungen vom Bundesministerium des Innern im Benehmen mit den jeweils betroffenen Ressorts durch Rechtsverordnung, die nicht der Zustimmung des Bundesrates bedarf, … präzisiert und erweitert werden." | ✅ |
| Mandatory certification needs an ordinance, and § 30 names no scheme | § 30 Abs. 6 | "… dürfen durch Rechtsverordnung nach § 56 Absatz 3 bestimmte IKT-Produkte, IKT-Dienste und IKT-Prozesse nur verwenden, wenn diese über eine Cybersicherheitszertifizierung gemäß europäischer Schemata nach Artikel 49 der Verordnung (EU) 2019/881 verfügen." | ✅ |
| § 30 names no standard | § 30 Abs. 1 to 9 | no "ISO", "27001" or "Grundschutz" in the paragraph | ✅ (absence, 2026-11-19) |

### What was wrong, and what changed

- **The citation.** `formatNationalArticleCitation` prints every article of
  a mapping that does not carry `cite: false`. The Article 21 mapping listed
  §§ 30 and 31, so every Article 21 control of every German organisation read
  « BSIG 2025 (NIS2UmsuCG) §§ 30, 31 »: in the assessment report
  (`nationalArticleCitation`, `apps/core-api/src/routes/assessments.routes.ts`),
  its export (`apps/core-api/src/lib/assessment-export.ts`), the compliance
  view (`apps/core-api/src/routes/compliance.routes.ts`) and the control lines
  of the generation prompt (`[national: …]`,
  `apps/ai-service/src/lib/prompt-builder.ts`). For an organisation that
  operates no critical installation, § 31 is no part of its duty. § 31 now
  carries `cite: false`, the mechanism the Dutch, Austrian and Bulgarian
  mappings use for an article that is not the entity's own general duty. It
  stays in the mapping, with a summary that says whom it binds. The citation
  reads « BSIG 2025 (NIS2UmsuCG) § 30 ». The loader test had pinned
  « §§ 30, 31 ».
- **The quotes.** The § 30 Abs. 2 quote read « Die Maßnahmen müssen den Stand
  der Technik berücksichtigen, einschlägige europäische und internationale
  Normen berücksichtigen und einen gefahrenübergreifenden Ansatz verfolgen.
  Sie umfassen mindestens... », words the act does not have: for the state of
  the art it says « sollen … einhalten ». The § 30 Abs. 1 quote left out
  « , die in Absatz 2 konkretisiert werden, » without marking the cut. Both
  are now the act's words, and § 31 Abs. 2 Satz 1 is quoted.
- **The summaries.** The Abs. 2 summary said the ten numbers « reprennent
  verbatim » the directive's letters, gave Nr. 1, 7, 8 and 9 in other words
  than the act's, and Nr. 10 without « gegebenenfalls ». It now gives each
  number in the act's words. The Abs. 3 to 5 summary put the ministry's power
  in « § 56 BSIG »; Abs. 5 grants it. The Abs. 6 summary called the paragraph
  the legal vector of « EUCC, EUCS, EU5G »; it names no scheme and acts
  through an ordinance. The § 31 summary now says that it binds operators of
  critical installations alone.
- **The notes.** They said the BSI publishes « Handreichungen » recognising
  ISO 27001 and IT-Grundschutz as acceptable means, and compared the KRITIS
  overlay and the recognition of ISO 27001 with France, Italy and Belgium. No
  source for any of it was on file, and it is gone. `verification` cited a
  « Mindestmaß » the paragraph does not contain. The YAML comments keep the
  retired wording.

Of these, only the citation reaches a customer. No app and no prompt prints
the quotes, summaries or notes of a national article: `formatCountryPromptContext`
prints the law, the authority, the dates, the CSIRT and `document_context`.

### Documents already delivered

The report, its export and the compliance view compute the citation when they
are read, so they change with the deploy.



### Not done

- Whether a German organisation operates a critical installation is not
  recorded, so an operator also sees « § 30 » alone in the citation: true,
  though § 31 adds to it.
- The Article 24 mapping lists §§ 52, 53 and 55, whose titles are the BSI's
  certification, conformity assessment and the voluntary IT security label,
  not duties of the entities. No control carries Article 24, so no citation
  prints them. They were not read in full.
- The one-line citations of the other countries were not checked for an
  article that binds only some of the entities.

## Registration, supervision, sanctions, governance — BSIG 2025 (verified 2026-07-26)

<!-- meta: theme=registration,sanctions,governance; type=reference,wrong-citation; date=2026-10-29; surfaces=data; guard=none; debt=a test cross-checking every § cited in the product against the index would be possible but heavy, and the four faulty § are corrected and covered by the citation tests -->

- **Source read:** official consolidated text, https://www.gesetze-im-internet.de/bsig_2025/
  (§§ 33, 38, 61, 65 read in full; complete table of contents noted)
- **Retrieved + read:** 2026-07-26
- **Re-read 2026-10-29 for § 38, the management's training duty, and its exits:**
  the Bundesgesetzblatt itself, BGBl. 2025 I Nr. 301, "Ausgegeben zu Bonn am
  5. Dezember 2025", 68 pages, sealed by the Bundesamt für Justiz (`pdfsig`:
  "Signature Field Name: BfJ-Siegel", "Signature Validation: Signature is Valid."),
  https://www.recht.bund.de/bgbl/1/2025/301/regelungstext.pdf?__blob=publicationFile&v=3,
  sha256 `674d68c367cf719b5af7753526168cce85a8fba1a7bae41b0291b77c3187bf93`,
  read with `pdftotext -layout`. Compared the same day with the consolidated
  texts, https://www.gesetze-im-internet.de/bsig_2025/ (its "Stand: Zuletzt
  geändert durch Art. 8 G v. 22.10.2026 I Nr. 318"),
  https://www.gesetze-im-internet.de/enwg_2005/__5e.html and
  https://www.gesetze-im-internet.de/tkg_2021/__165.html: every paragraph quoted
  in the rows dated 2026-10-29 carries the same words in both.

### Verified facts

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| **Registration: 3 ROLLING months** from the day the entity comes under the regime | § 33 Abs. 1 | "sind verpflichtet, **spätestens drei Monate, nachdem sie erstmals oder erneut als eine der vorgenannten Einrichtungen gelten**, dem Bundesamt … folgende Angaben zu übermitteln" | ✅ |
| **Joint BSI + BBK** registration desk | § 33 Abs. 1 | "über eine **gemeinsam vom Bundesamt und dem Bundesamt für Bevölkerungsschutz und Katastrophenhilfe eingerichtete Registrierungsmöglichkeit**" | ✅ |
| Operators of critical installations register under **ANOTHER act** | § 33 Abs. 2 | "Die Registrierung von Betreibern kritischer Anlagen erfolgt gemäß **§ 8 des KRITIS-Dachgesetzes**." | ✅ |
| § 38 = duty of the MANAGEMENT: implement the § 30 measures and oversee their implementation | § 38 Abs. 1 | "(1) Geschäftsleitungen besonders wichtiger Einrichtungen und wichtiger Einrichtungen sind verpflichtet, die von diesen Einrichtungen nach § 30 zu ergreifenden Risikomanagementmaßnahmen umzusetzen und ihre Umsetzung zu überwachen." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| ⚠️ **Personal CIVIL liability of the executive TOWARDS THEIR OWN ENTITY**, by reference to company law | § 38 Abs. 2 | "Geschäftsleitungen, die ihre Pflichten nach Absatz 1 verletzen, **haften ihrer Einrichtung für einen schuldhaft verursachten Schaden** nach den auf die Rechtsform der Einrichtung anwendbaren Regeln des **Gesellschaftsrechts**. Nach diesem Gesetz haften sie nur, wenn die … gesellschaftsrechtlichen Bestimmungen keine Haftungsregelung nach Satz 1 enthalten." | ✅ |
| § 38 = duty of the MANAGEMENT: attend training **regularly**. The paragraph sets no interval, no certificate and no provider, and says nothing of staff | § 38 Abs. 3 | "(3) Die Geschäftsleitungen besonders wichtiger Einrichtungen und wichtiger Einrichtungen müssen regelmäßig an Schulungen teilnehmen, um ausreichende Kenntnisse und Fähigkeiten zur Erkennung und Bewertung von Risiken und von Risikomanagementpraktiken im Bereich der Sicherheit in der Informationstechnik zu erlangen sowie um die Auswirkungen von Risiken sowie Risikomanagementpraktiken auf die von der Einrichtung erbrachten Dienste beurteilen zu können." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| Who the "Geschäftsleitung" is; the heads of federal administration bodies are not | § 2 Nr. 13 | "13. „Geschäftsleitung“ eine natürliche Person, die nach Gesetz, Satzung oder Gesellschaftsvertrag zur Führung der Geschäfte und zur Vertretung einer besonders wichtigen Einrichtung oder wichtigen Einrichtung berufen ist; Leiterinnen und Leiter von Einrichtungen der Bundesverwaltung nach § 29 gelten nicht als Geschäftsleitung;" | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| ⚠️ **Exit:** § 38 does not apply to public telecom networks and services, nor to energy operators under §§ 5c to 5e EnWG (Satz 2 and 4 of the same paragraph narrow the exit: further critical installations, other Annex activities, an energy installation run as a side activity) | § 28 Abs. 5 Satz 1 | "(5) Die §§ 30, 31, 32, 35, 36, 38, 39, 61 und 62 gelten nicht für besonders wichtige Einrichtungen und wichtige Einrichtungen, die 1. ein öffentliches Telekommunikationsnetz betreiben oder öffentlich zugängliche Telekommunikationsdienste erbringen oder 2. Energieversorgungsnetze, Energieanlagen oder digitale Energiedienste nach dem Energiewirtschaftsgesetz betreiben und den Regelungen der §§ 5c bis 5e des Energiewirtschaftsgesetzes unterliegen." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| ⚠️ **Exit:** § 38 does not apply to DORA financial entities, nor to gematik and the Telematikinfrastruktur services | § 28 Abs. 6 Nr. 1 and 2 | "(6) Die §§ 30, 31, 32, 35, 36, 38 und 39 gelten nicht für 1. Finanzunternehmen nach Artikel 2 Absatz 2 der Verordnung (EU) 2022/2554 und Unternehmen, für die die Anforderungen der Verordnung (EU) 2022/2554 aufgrund von § 1a Absatz 2 und 2a des Kreditwesengesetzes oder § 293 Absatz 5 des Versicherungsaufsichtsgesetzes gelten, 2. die Gesellschaft für Telematik nach § 306 Absatz 1 Satz 3 des Fünften Buches Sozialgesetzbuch, Betreiber von Diensten der Telematikinfrastruktur im Hinblick auf die nach § 311 Absatz 6 und § 325 des Fünften Buches Sozialgesetzbuch zugelassenen Dienste und Betreiber von Diensten, soweit sie die Telematikinfrastruktur für nach § 327 Absatz 2 bis 5 des Fünften Buches Sozialgesetzbuch bestätigte Anwendungen nutzen." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| ⚠️ **Exit:** federal administration bodies follow the rules for particularly important entities, § 38 excepted | § 29 Abs. 2 | "(2) Für Einrichtungen der Bundesverwaltung sind die Regelungen für besonders wichtige Einrichtungen anzuwenden, nicht jedoch die Regelungen der §§ 38, 40 Absatz 3 und der §§ 61 und 65." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| Energy operators: the same training duty, in the EnWG | § 5e Abs. 3 EnWG, inserted by Art. 17 Nr. 2 NIS2UmsuCG | "(3) Die Geschäftsleitung eines Betreibers nach § 5c Absatz 1 Satz 1 Nummer 1 bis 3 muss regelmäßig an Schulungen teilnehmen, um ausreichende Kenntnisse und Fähigkeiten zur Erkennung und Bewertung von Risiken und von Risikomanagementpraktiken im Bereich der Sicherheit in der Informationstechnik zu erlangen sowie um die Auswirkungen von Risiken sowie Risikomanagementpraktiken auf die von der Einrichtung erbrachten Dienste beurteilen zu können." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| Public telecom networks and services: the same duty, in the TKG ("von Risiken sowie Risikomanagementpraktiken", where § 38 Abs. 3 has "von Risiken und von Risikomanagementpraktiken") | § 165 Abs. 2d TKG, inserted by Art. 25 Nr. 11 Buchstabe b NIS2UmsuCG | "(2d) Die Geschäftsleitungen von Betreibern öffentlicher Telekommunikationsnetze und Anbietern öffentlich zugänglicher Telekommunikationsdienste, die besonders wichtige Einrichtungen im Sinne von § 28 Absatz 1 Satz 1 Nummer 3 des BSI-Gesetzes oder wichtige Einrichtungen im Sinne von § 28 Absatz 2 Satz 1 Nummer 2 des BSI-Gesetzes sind, müssen regelmäßig an Schulungen teilnehmen, um ausreichende Kenntnisse und Fähigkeiten zur Erkennung und Bewertung von Risiken sowie Risikomanagementpraktiken im Bereich der Sicherheit in der Informationstechnik zu erlangen sowie um die Auswirkungen von Risiken sowie Risikomanagementpraktiken auf die von der Einrichtung erbrachten Dienste beurteilen zu können." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| Staff training is one of the § 30 measures, not a sentence of § 38 | § 30 Abs. 2 Satz 2 Nr. 7 | "7. grundlegende Schulungen und Sensibilisierungsmaßnahmen im Bereich der Sicherheit in der Informationstechnik," | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| Supervision: the BSI **orders audits by independent third parties**, it does not conduct them itself; § 38 Abs. 3 is among the duties it can have audited | § 61 Abs. 1 | "(1) Das Bundesamt kann gegenüber einzelnen besonders wichtigen Einrichtungen anordnen, Audits, Prüfungen oder Zertifizierungen von unabhängigen Stellen zur Prüfung der Erfüllung der Verpflichtungen nach § 30 Absatz 1 Satz 1, auch in Verbindung mit § 31 Absatz 1 und 2 Satz 1 und § 32 Absatz 1 bis 3 sowie § 38 Absatz 3 durchführen zu lassen." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| Important entities: the BSI checks § 38 Abs. 3 when facts justify it (for particularly important entities it can order an audit, § 61 Abs. 1, previous row) | § 62 | "Rechtfertigen Tatsachen die Annahme, dass eine wichtige Einrichtung Verpflichtungen nach § 30 Absatz 1 Satz 1, § 32 Absatz 1 bis 3 und § 38 Absatz 3 nicht oder nicht richtig umsetzt, so kann das Bundesamt deren Einhaltung überprüfen und Maßnahmen nach § 61 treffen." | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| ⚠️ **3-year moratorium** for the other particularly important entities | § 61 Abs. 3 | "Das Bundesamt kann auch gegenüber **anderen** besonders wichtigen Einrichtungen **frühestens drei Jahre nach Inkrafttreten dieses Gesetzes** die Vorlage von Nachweisen … anordnen." | ✅ |
| Fines: **§ 65**, with SIX bands depending on the offence | § 65 Abs. 5 | "bei besonders wichtigen Einrichtungen … **bis zu zehn Millionen Euro**, bei wichtigen Einrichtungen … **bis zu sieben Millionen Euro**"; then bands at **5 M**, **2 M**, **1 M**, **500 000** and **100 000 euros** depending on the breach | ✅ |
| Percentages: **2 %** / **1.4 %** of the Gesamtumsatz, via § 30 Abs. 2 Satz 2 OWiG | § 65 | "mit einer Geldbuße bis zu **2 Prozent des Gesamtumsatzes**" / "bis zu **1,4 Prozent des Gesamtumsatzes**" | ✅ |
| ⚠️ **No cumulation with a GDPR fine**, for the same conduct | § 65 Abs. 11 | "Verhängen die … Aufsichtsbehörden gemäß Artikel 58 Absatz 2 Buchstabe i der Verordnung (EU) 2016/679 eine Geldbuße, so **darf eine weitere Geldbuße für einen Verstoß nach diesem Gesetz, der sich aus demselben Verhalten ergibt** …, **nicht verhängt werden**." | ✅ |

**For a training record (2026-10-29).** The provision a German attestation
cites is § 38 Abs. 3 BSIG for the Geschäftsleitung of a particularly important
or important entity, § 5e Abs. 3 EnWG for an operator under § 5c Abs. 1 Satz 1
Nr. 1 to 3 EnWG, and § 165 Abs. 2d TKG for a public telecom network or service
that is a particularly important or important entity. For a DORA financial
entity, gematik, a Telematikinfrastruktur service or a federal administration
body, § 38 does not apply (§ 28 Abs. 6, § 29 Abs. 2). All three paragraphs say
"regelmäßig" and none sets an interval, a duration, a certificate or a provider.

### Four wrong citations corrected in `transposition-references.ts` (DE)

The German block carried five bullets. **Only one cited the right paragraph.**

| What we displayed | Reality |
|---|---|
| « Three-month registration deadline (**§ 33** BSIG) » | ✅ **Correct.** The only accurate bullet. Enriched (rolling deadline, joint BSI/BBK desk) |
| « KRITIS obligations stack on NIS 2 (**§§ 8a, 8b** BSIG) » | ❌ **These paragraphs no longer exist.** The BSIG 2025 runs from § 1 to § 66 with neither 8a nor 8b; § 8 deals with defence against malware for the federal communication technology. KRITIS registration now falls under the **KRITIS-Dachgesetz** (§ 33 Abs. 2) |
| « BSI on-site inspections without prior notice (**§ 32** BSIG) » | ❌ **§ 32 = Meldepflichten** (notification obligations). The supervisory power lies in **§ 61**, and it consists in **ordering audits by third parties**, not in conducting unannounced visits. No mention of Vor-Ort or unangekündigt in § 61. And § 61 Abs. 3 sets a **3-year moratorium** that our data ignored |
| « Designated **IT-Sicherheitsbeauftragter** (**§ 38** BSIG) … must be designated and reported to the BSI » | ❌ **§ 38 creates no CISO position.** It carries the duties of the management: implementation, oversight, training. And its Abs. 2 establishes a **personal civil liability of the executive towards their entity**, which our data did not carry at all |
| « Fine cap up to € 10 M / 2 % codified (**§ 64** BSIG) » | ❌ **§ 64 = Zuwiderhandlungen durch Institutionen der sozialen Sicherung.** The fines are in **§ 65**, and they are **graduated in six bands** (100 k, 500 k, 1 M, 2 M, 5 M, then 10 M / 7 M), not a single cap |

### The German fact worth selling

§ 38 Abs. 2 is a **fourth model** of executive liability, distinct from
the three others already verified:

| Country | Mechanism | Towards whom |
|---|---|---|
| 🇵🇱 PL | Administrative fine up to **300 % of the remuneration** (art. 73a ust. 4) | The State |
| 🇭🇷 HR | Administrative fine of **1 000 to 6 000 €** (čl. 101. st. 2.) | The State |
| 🇫🇷 FR / 🇮🇹 IT | **Ban / incapacity to exercise** management functions | (non-pecuniary sanction) |
| 🇩🇪 DE | **Civil liability for the damage caused**, by reference to company law | **Their own entity** |

Germany does not punish the executive, it makes them **liable to their
company**. The cap is therefore not a statutory amount but the loss suffered, which
can exceed by very far the administrative fines of the other countries.

### Method note

The GDPR no-cumulation rule now appears in **two** verified transpositions
(FR art. 37 I last subparagraph, DE § 65 Abs. 11). It is no longer a French
singularity, it is a pattern to look for systematically in the other countries.

## ⛔ A BSI fine of € 850 000 was asserted in public, and it is fabricated (2026-07-27)

<!-- meta: theme=sanctions; type=fabrication; date=2026-07-27; surfaces=marketing,ui; guard=apps/web/test/no-unsourced-enforcement-claims.test.ts -->

Three public surfaces asserted, as a fact:

> « The German Federal Office for Information Security (BSI) issued the first
> significant NIS2 fine in Europe, EUR 850,000 against a mid-sized cloud service
> provider for failing to implement adequate incident detection measures and for
> late reporting of a security incident. This case sets a precedent for active
> enforcement across the EU. » (February 2026)

Locations: `/[locale]/nis2-fines` (« Recent enforcement cases » card +
FAQ answer), and `/[locale]/tools/nis2-fine-calculator` (red box
« Recent enforcement reality » **and the JSON-LD `FAQPage`**, hence the form read
by search engines and assistants).

**No corroboration.** Neither bsi.bund.de, nor bmi.bund.de, nor heise, nor golem,
which would certainly cover the first NIS2 fine in Europe. The two independent and
exhaustive German NIS2 trackers, `openkritis.de` and `nisd2.eu`, list
**only theoretically possible sanctions**, none imposed.

**The trap to remember.** A web search *seemed* to confirm the claim:
the third result was Reglyze's own page, and the automatic summary
served our own sentence back to us as proof. **A well-ranked fabrication
becomes its own source.** Never accept a confirmation
without looking at which domain it comes from.

Aggravating factor: Google ranked this page at **position 3.6 on « first nis2
fine »**, so it was served precisely to the people who were trying to find out
whether a fine had taken place. 

**Replaced by** the honest answer (no verifiable fine, and why that is
not reassuring), backed by the facts already verified higher up in this
document: § 61 Abs. 1 (the BSI *orders* the audits, it does not conduct them),
§ 61 Abs. 3 (3-year moratorium for the other particularly important
entities), § 33 Abs. 1 (registration, 3 rolling months, joint BSI/BBK
desk), § 38 Abs. 2 (personal civil liability of the executive),
§ 65 Abs. 11 (no cumulation with a GDPR fine).

**Guarded by** `apps/web/test/no-unsourced-enforcement-claims.test.ts`. The rule
is not "never talk about fines" but "never assert one that we
cannot name". If a real fine is published: add it with
the authority, the date and the official decision, then **extend the test to
require that citation**, do not delete it.

## The registration deadline was presented as fixed at 6 March 2026 (corrected 2026-07-27)

<!-- meta: theme=registration; type=deadline-model,surface-inconsistency; date=2026-07-27; surfaces=marketing,ui; guard=apps/web/test/de-registration-deadline-rolling.test.ts -->

§ 33 Abs. 1 BSIG, already verified above, sets a **rolling** clock:

> « sind verpflichtet, **spätestens drei Monate, nachdem sie erstmals oder erneut**
> als eine besonders wichtige oder wichtige Einrichtung gelten »

6 March 2026 is only three months after the entry into force of the NIS2UmsuCG
(6 December 2025). It is the right date for the entities **already affected on
that day**, and for them only. An entity that crosses a threshold, or that is
designated later, has three months from its own trigger.

**The pattern of the defect is worth remembering**, because it repeats elsewhere:
the German prose was **rigorous** (« für bereits am 6.12.2025 betroffene
Einrichtungen **war** die Frist der 6. März 2026 », in the past tense and qualified), and the
elements that catch the eye were **not**. The nuance was written and then
summarised wrongly in the badge, the title and the meta.

Corrected on five surfaces:

| Surface | Before |
|---|---|
| Hero badge of `/de/bsi-registrierung` | « Frist: 6. März 2026 » in primary colour |
| `metaDescription` of that page | « …, Frist 6. März 2026, Ablauf über… » |
| `ogDescription` | « Frist 6. März 2026, Ablauf über… » |
| Alert title of the diagnostic | « Registrierung beim BSI ausstehend — Frist 6. März 2026 » |
| Three next steps of the diagnostic | « Beim BSI registrieren (§ 33) — Frist 6. März 2026. » |

As of 27 July, that date had been **past for four and a half months**. A
company entering the scope in July read that it had already missed
the deadline, while its clock had just started. For a compliance
product, manufacturing panic over a verifiable fact is the wrong mistake to make.

The date is not banned: it remains correct for the initial cohort, and people
search for it. What is banned is presenting it **bare, as the deadline**,
in a title, a badge or a meta. Guarded by
`apps/web/test/de-registration-deadline-rolling.test.ts`, which requires a
qualifier on the same line and is verified by mutation.


## Legal-frame corpus of the generated documents (delivered 2026-08-25)

<!-- meta: theme=documents; type=delivery; date=2026-08-25; surfaces=data,prompt; guard=packages/regulatory-data/test/legal-frames.test.ts -->

Extension of the "validated skeleton" (see docs/legal-sources/italy.md, entry of
2026-08-25): the « Rechtlicher Rahmen » section of the documents generated for this country is
composed by `packages/regulatory-data/src/doc-corpus/legal-frames.ts` from
the verified facts of THIS index and inserted verbatim by ai-service (placeholder
`{{QUADRO_LEGALE}}`). Content of the block: BSIG 2025: identity + EIF 06-12-2025, § 30 (+ Dokumentationspflicht), § 32 (Meldepflichten, without deadlines: not pinned here), § 33 (3 months, BSI+BBK, reference to KRITIS-DachG), § 38 (Geschäftsleitung), § 61 (bwE only; wE: § 62 NOT verified → paragraph absent), § 65 (bands). Rule: any fact absent from
this index is ABSENT from the block; enriching = verifying here first.

## § 32 (notification deadlines) + §§ 61-62 (aufsicht by category) — verified 2026-08-25

<!-- meta: theme=incident,sanctions; type=reference; date=2026-08-25; surfaces=data,prompt; guard=packages/regulatory-data/test/legal-frames.test.ts -->

- **Source read:** gesetze-im-internet.de (official consolidated text of the BSIG 2025),
  pages `bsig_2025/__32.html`, `__61.html`, `__62.html`. **Retrieved:** 2026-08-25.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| § 32 = « Meldepflichten »; **frühe Erstmeldung 24 h** | § 32 | "unverzüglich, spätestens jedoch innerhalb von 24 Stunden nach Kenntniserlangung" | ✅ |
| **Meldung 72 h** | § 32 | "unverzüglich, spätestens jedoch innerhalb von 72 Stunden nach Kenntniserlangung" | ✅ |
| **Abschlussmeldung: 1 month after the Meldung** (not after becoming aware) | § 32 | "spätestens einen Monat nach Übermittlung der Meldung des Sicherheitsvorfalls" | ✅ |
| § 61 = « Aufsichts- und Durchsetzungsmaßnahmen für **besonders wichtige** Einrichtungen » | § 61 (Überschrift) | verbatim | ✅ |
| § 62 = « Aufsichts- und Durchsetzungsmaßnahmen für **wichtige** Einrichtungen », **ex post on the basis of facts** | § 62 | "Rechtfertigen Tatsachen die Annahme, dass eine wichtige Einrichtung Verpflichtungen … nicht oder nicht richtig umsetzt, so kann das Bundesamt deren Einhaltung überprüfen und Maßnahmen nach § 61 treffen." | ✅ |

Resolves the two gaps noted in the corpus entry of 2026-08-25 (§ 32 deadlines,
§ 62): the DE corpus block and the lint rules can now carry them.

## Incident stages as § 32 BSIG names them (verified 2026-10-28)

<!-- meta: theme=incident; type=reference,wrong-citation; date=2026-10-28; surfaces=data,ui,marketing,prompt; guard=packages/regulatory-data/test/incident-stage-names-statutes.test.ts -->

Read on gesetze-im-internet.de, `https://www.gesetze-im-internet.de/bsig_2025/__32.html`,
retrieved 2026-10-28. The product called the 24-hour stage "Frühwarnung" (the
directive's German wording, and the Austrian NISG's) and the last one
"Abschlussbericht". The BSIG says otherwise.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Recipient: a joint reporting office of the BSI and the BBK | § 32 Abs. 1 Satz 1 | "folgende Informationen an eine vom Bundesamt und dem Bundesamt für Bevölkerungsschutz und Katastrophenhilfe eingerichtete gemeinsame Meldestelle zu melden" | ✅ |
| 24 h: "frühe Erstmeldung" | § 32 Abs. 1 Nr. 1 | "unverzüglich, spätestens jedoch innerhalb von 24 Stunden nach Kenntniserlangung von einem erheblichen Sicherheitsvorfall, eine frühe Erstmeldung" | ✅ |
| 72 h: "Meldung über diesen Sicherheitsvorfall" | § 32 Abs. 1 Nr. 2 | "unverzüglich, spätestens jedoch innerhalb von 72 Stunden nach Kenntniserlangung von einem erheblichen Sicherheitsvorfall, eine Meldung über diesen Sicherheitsvorfall" | ✅ |
| On request: "Zwischenmeldung" | § 32 Abs. 1 Nr. 3 | "auf Ersuchen des Bundesamtes eine Zwischenmeldung über relevante Statusaktualisierungen" | ✅ |
| One month: "Abschlussmeldung" | § 32 Abs. 1 Nr. 4 | "spätestens einen Monat nach Übermittlung der Meldung des Sicherheitsvorfalls gemäß Nummer 2, vorbehaltlich Absatz 2, eine Abschlussmeldung" | ✅ |
| Still running: "Fortschrittsmeldung"; the Abschlussmeldung after final handling, with no period | § 32 Abs. 2 | "legt die betreffende Einrichtung statt einer Abschlussmeldung zu diesem Zeitpunkt eine Fortschrittsmeldung vor. Die Abschlussmeldung ist dem Bundesamt nach abschließender Bearbeitung des Sicherheitsvorfalls durch die betreffende Einrichtung vorzulegen." | ✅ |
| The duty starts with the reporting channel | § 32 Abs. 1 Satz 2 | "Die Verpflichtung nach Satz 1 gilt frühestens ab Einrichtung des Meldewegs." | ✅ |

What the product does with it (2026-10-28): the DE incident config, the German
fiche and the `/de` pages use these names. § 32 Abs. 2 fixes no period for the
Abschlussmeldung after a Fortschrittsmeldung; Reglyze keeps counting the
directive's month (art. 23(4)(e)) and says so in the label. The app's generic
German UI keeps "Frühwarnung", which is right for Austria.

## The entry into force was in the German file, where nothing read it (fixed 2026-11-05)

<!-- meta: theme=statute; type=surface-inconsistency; date=2026-11-05; surfaces=data,prompt; guard=packages/regulatory-data/test/country-prompt-context-dates.test.ts -->

No legal fact changes here. The date is the one verified at the top of this
file on 2026-06-03: published in BGBl. 2025 I Nr. 301 on 5 December 2025, in
force on 6 December 2025.

`packages/regulatory-data/src/nis2-mappings/countries/de.yaml` carried it
under `law.adoption_chronology.entry_into_force`. The loader reads
`law.entry_into_force`, one level up, and every other country file writes it
there. So the German mapping loaded no date, and the country context handed
to a model had no "Entry into force" line. That had been so since the loader
shipped on 2026-05-22. The section above ("`de.yaml` already has the correct
date") was right about the value and did not check where it was written.

Measured on 2026-11-05, for the twenty-two country files, what the loader
returns against the tracker and the references: twenty agree on a date in all
the tables that carry one, France has none in any (its bill is not adopted),
and Germany was the only file whose date did not load.

What it reached. The country context goes to documents generated on the
directive's baseline and to the crisis exercise on the same path. German
organisations take IT-Grundschutz for their documents, and that path never
receives this block, so their documents are unchanged: 15 prompts of 15
identical before and after. On the baseline path, each of the 30 German
document prompts and the exercise prompt gains exactly one line, "Entry into
force: 2025-12-06". The Austrian, French and Dutch prompts, taken as controls,
are identical.

The date is now at `law.entry_into_force`. The guard no longer says "when a
mapping declares a date, it must be ISO": for each country it compares what
the mapping file loads, and what the context says, with the tracker's date,
and requires no line at all where no law is in force.

## Defect: every German Article 23 control cited § 36 BSIG, which binds the BSI, and the mapping gave §§ 35 and 36 the directive's words (fixed 2026-11-19)

<!-- meta: theme=incident; type=wrong-citation,law-misread; date=2026-11-19; surfaces=data,ui,doc-gen,prompt; guard=packages/regulatory-data/test/art23-citations-name-the-entity-duty.test.ts -->

- **Why:** the one-line citation of the Article 23 controls read « BSIG 2025
  (NIS2UmsuCG) §§ 32, 36, 35 » for every organisation registered in Germany.
  It is printed in the assessment report, its export, the compliance view and
  the control lines of the generation prompt (`[national: …]`). § 36 is the
  BSI's article.
- **Read on 2026-11-19, in full:** § 36 on gesetze-im-internet.de
  (https://www.gesetze-im-internet.de/bsig_2025/__36.html, HTML sha256
  `ab3af2a903e1d9683d1e5c0f121ca1c972f598466d6eddd79520328b32695563`), kept as
  `docs/research/eur-lex/de-bsig-2025-par-36.txt`; § 35 as kept in
  `docs/research/eur-lex/de-bsig-2025-par-35.txt`; Article 23 of the directive
  in `docs/research/eur-lex/nis2-en.txt` and `nis2-fr.txt`.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The BSI confirms receipt, within 24 hours where possible, and gives guidance on request | § 36 Abs. 1 | « übermittelt das Bundesamt dieser unverzüglich und nach Möglichkeit innerhalb von 24 Stunden eine Bestätigung über den Eingang der Meldung und, auf Ersuchen der Einrichtung, Orientierungshilfen oder operative Beratung zu Abhilfemaßnahmen » | verified |
| The BSI may make the entity inform the public, or inform it itself | § 36 Abs. 2 | « so kann das Bundesamt nach Anhörung der betreffenden Einrichtung diese dazu verpflichten, die Öffentlichkeit über den erheblichen Sicherheitsvorfall zu informieren. Das Bundesamt kann entsprechend der Voraussetzungen nach Satz 1 die Öffentlichkeit auch selbst informieren. » | verified |
| The entity informs the recipients of its services when the BSI orders it | § 35 Abs. 1 | « kann das Bundesamt besonders wichtigen Einrichtungen und wichtigen Einrichtungen anordnen, die Empfänger ihrer Dienste unverzüglich über diesen erheblichen Sicherheitsvorfall zu unterrichten » | verified |
| Five sectors tell their recipients what they can do about a significant cyber threat, when the recipient's interests prevail | § 35 Abs. 2 | « Besonders wichtige Einrichtungen und wichtige Einrichtungen aus den Sektoren Finanzwesen, Leistungen der Sozialversicherung sowie Grundsicherung für Arbeitsuchende, digitale Infrastruktur, Verwaltung von IKT-Diensten und Digitale Dienste teilen [...] mit » ; « Die Pflichten nach Satz 1 oder 2 gelten nur dann, wenn in Abwägung der Interessen der Einrichtung und des Empfängers die Interessen des Empfängers überwiegen. » | verified |
| The directive's response includes initial feedback on the incident | Directive Art. 23(5) | "a response to the notifying entity, including initial feedback on the significant incident and, upon request of the entity, guidance or operational advice" | verified |

**What changed** (`countries/de.yaml`):

- § 36 carries `cite: false`, as the Belgian art. 36 and 37 do since the
  Belgian correction of the same day, and as the CSIRT articles of the Slovak,
  Hungarian, Finnish and Latvian mappings do. The citation reads « BSIG 2025
  (NIS2UmsuCG) §§ 32, 35 ». § 36 stays in the mapping.
- The § 36 summary gave the directive's « retour d'information initial »
  where the act gives a confirmation of receipt, and left Abs. 2 out.
- The § 35 entry, labelled art23(8) and anchored on Abs. 1 alone, said § 35
  makes every entity inform the recipients of its services. Abs. 1 needs the
  BSI's order; Abs. 2 binds five sectors, under a balance of interests.
  Art. 23(8) of the directive has the single point of contact forward
  notifications to the other Member States.
- The Article 23 notes said § 36 « codifie EXPLICITEMENT le retour
  d'information 24h », and the CSIRT's role list said « Réponse initiale ».
  Both now say a confirmation of receipt. No app or prompt prints either; the
  citation is what reached the customer.

**Delivered documents:** the report, its export and the compliance view
compute the citation when they are read.



## § 65 in full, with §§ 35 and 38: six bands, a percentage above EUR 500 million of turnover, no second fine after a GDPR fine, no fine for the training duty (read 2026-11-05)

<!-- meta: theme=sanctions,governance; type=reference; date=2026-11-05; surfaces=marketing,mcp,data; guard=apps/web/test/fines-pages-articles-32-34.test.ts,packages/regulatory-data/test/transpositions-fines-follow-the-record.test.ts -->

- **Source read:** official consolidated text,
  https://www.gesetze-im-internet.de/bsig_2025/__65.html, `__35.html` and
  `__38.html`.
- **Retrieved + read:** 2026-11-05. § 65 in full (Abs. 1 to 11, where the page
  ends), § 35 and § 38 in full. The three texts as read are kept in
  `docs/research/eur-lex/de-bsig-2025-par-65.txt`, `-par-35.txt` and
  `-par-38.txt`; every quotation below is a whole paragraph, number or
  sentence of them.

| Fact | Where | Verbatim (official, DE) | Verdict |
|---|---|---|---|
| Six bands, by the offences of Abs. 1 to 4 they sanction; the first distinguishes the two classes | § 65 Abs. 5 | "(5) Die Ordnungswidrigkeit kann geahndet werden: 1. in den Fällen des Absatzes 2 Nummer 1 Buchstabe d, Nummer 2 bis 5 und 9, a) bei besonders wichtigen Einrichtungen nach § 28 Absatz 1 Satz 1 mit einer Geldbuße bis zu zehn Millionen Euro, b) bei wichtigen Einrichtungen im Sinne des § 28 Absatz 2 Satz 1 mit einer Geldbuße bis zu sieben Millionen Euro, 2. in den Fällen des Absatzes 2 Nummer 11 mit einer Geldbuße bis zu fünf Millionen Euro, 3. in den Fällen des Absatzes 2 Nummer 1 Buchstabe a mit einer Geldbuße bis zu zwei Millionen Euro, 4. in den Fällen des Absatzes 1 und des Absatzes 2 Nummer 10 mit einer Geldbuße bis zu einer Million Euro, 5. in den Fällen des Absatzes 2 Nummer 1 Buchstabe c, Nummer 6, 8, 12 bis 16 und des Absatzes 4 mit einer Geldbuße bis zu fünfhunderttausend Euro und 6. in den Fällen des Absatzes 2 Nummer 1 Buchstabe b, Nummer 7 und 17 und des Absatzes 3 mit einer Geldbuße bis zu hunderttausend Euro. In den Fällen des Satzes 1 Nummer 3 und 4 ist § 30 Absatz 2 Satz 3 des Gesetzes über Ordnungswidrigkeiten anzuwenden." | verified |
| Particularly important entity above EUR 500 million of total turnover: up to 2 % of it, for the offences of the first band | § 65 Abs. 6 | "(6) Gegenüber einer besonders wichtigen Einrichtung im Sinne des § 28 Absatz 1 Satz 1 mit einem Gesamtumsatz von mehr als 500 Millionen Euro kann abweichend von Absatz 5 Satz 1 Nummer 1 Buchstabe a, auch in Verbindung mit § 30 Absatz 2 Satz 2 des Gesetzes über Ordnungswidrigkeiten, eine Ordnungswidrigkeit in den Fällen des Absatzes 2 Nummer 1 Buchstabe d, Nummer 2 bis 5 und 9 mit einer Geldbuße bis zu 2 Prozent des Gesamtumsatzes geahndet werden." | verified |
| Important entity above EUR 500 million of total turnover: up to 1.4 % | § 65 Abs. 7 | "(7) Gegenüber einer wichtigen Einrichtung im Sinne des § 28 Absatz 2 Satz 1 mit einem Gesamtumsatz von mehr als 500 Millionen Euro kann abweichend von Absatz 5 Satz 1 Nummer 1 Buchstabe b, auch in Verbindung mit § 30 Absatz 2 Satz 2 des Gesetzes über Ordnungswidrigkeiten, eine Ordnungswidrigkeit in den Fällen des Absatzes 2 Nummer 1 Buchstabe d, Nummer 2 bis 5 und 9 mit einer Geldbuße bis zu 1,4 Prozent des Gesamtumsatzes geahndet werden." | verified |
| The turnover is the worldwide revenue of the undertaking the entity belongs to, in the financial year before the decision, and it may be estimated | § 65 Abs. 8 | "(8) Gesamtumsatz im Sinne der Absätze 6 und 7 ist die Summe aller Umsatzerlöse, die das Unternehmen, dem die besonders wichtige Einrichtung oder die wichtige Einrichtung angehört, in dem der Behördenentscheidung vorausgegangenen Geschäftsjahr weltweit erzielt hat. Der Gesamtumsatz kann geschätzt werden." | verified |
| The halving of the maximum for negligence does not apply to the first band nor to the percentages | § 65 Abs. 9 | "(9) § 17 Absatz 2 des Gesetzes über Ordnungswidrigkeiten ist in den Fällen des Absatzes 5 Satz 1 Nummer 1 sowie der Absätze 6 und 7 nicht anzuwenden." | verified |
| Who imposes: the Federal Ministry of the Interior for one offence, the BSI for all the others | § 65 Abs. 10 | "(10) Verwaltungsbehörde im Sinne des § 36 Absatz 1 Nummer 1 des Gesetzes über Ordnungswidrigkeiten ist 1. in den Fällen des Absatzes 2 Nummer 11 das Bundesministerium des Innern und 2. in den Fällen der Absätze 1, 3 und 4 sowie in den Fällen des Absatzes 2, die nicht in Nummer 1 genannt sind, das Bundesamt." | verified |
| A GDPR fine bars a further fine under the BSIG for the same conduct | § 65 Abs. 11 | "(11) Verhängen die in Artikel 55 oder 56 der Verordnung (EU) 2016/679 genannten Aufsichtsbehörden gemäß Artikel 58 Absatz 2 Buchstabe i der Verordnung (EU) 2016/679 eine Geldbuße, so darf eine weitere Geldbuße für einen Verstoß nach diesem Gesetz, der sich aus demselben Verhalten ergibt wie jener Verstoß, der Gegenstand der Geldbuße nach Artikel 58 Absatz 2 Buchstabe i der Verordnung (EU) 2016/679 war, nicht verhängt werden." | verified |
| First band: failing to take a measure of § 30 | § 65 Abs. 2 Nr. 2 | "2. entgegen § 30 Absatz 1 Satz 1 eine dort genannte Maßnahme nicht, nicht richtig, nicht vollständig oder nicht rechtzeitig ergreift," | verified |
| First band: failing to report under § 32 | § 65 Abs. 2 Nr. 4 | "4. entgegen § 32 Absatz 1 Satz 1 eine Meldung nicht, nicht richtig, nicht vollständig oder nicht rechtzeitig macht," | verified |
| Fifth band (500,000 euros): failing to register or to update the registration | § 65 Abs. 2 Nr. 6 | "6. entgegen § 33 Absatz 1 oder 2 Satz 1, jeweils auch in Verbindung mit einer Rechtsverordnung nach § 56 Absatz 4 Satz 1, oder entgegen § 34 Absatz 1 eine Angabe nicht, nicht richtig, nicht vollständig oder nicht rechtzeitig übermittelt," | verified |
| First band: disregarding an enforceable order to inform the recipients of the services | § 65 Abs. 2 Nr. 1 d | "d) § 35 Absatz 1 Satz 1 oder § 36 Absatz 2 Satz 1 zuwiderhandelt," | verified |
| Informing the recipients of the services of a significant incident is due on the BSI's order | § 35 Abs. 1 Satz 1 | "(1) Im Fall eines erheblichen Sicherheitsvorfalls kann das Bundesamt besonders wichtigen Einrichtungen und wichtigen Einrichtungen anordnen, die Empfänger ihrer Dienste unverzüglich über diesen erheblichen Sicherheitsvorfall zu unterrichten, der die Erbringung des jeweiligen Dienstes beeinträchtigen könnte." | verified |
| The training duty of the management | § 38 Abs. 3 | "(3) Die Geschäftsleitungen besonders wichtiger Einrichtungen und wichtiger Einrichtungen müssen regelmäßig an Schulungen teilnehmen, um ausreichende Kenntnisse und Fähigkeiten zur Erkennung und Bewertung von Risiken und von Risikomanagementpraktiken im Bereich der Sicherheit in der Informationstechnik zu erlangen sowie um die Auswirkungen von Risiken sowie Risikomanagementpraktiken auf die von der Einrichtung erbrachten Dienste beurteilen zu können." | verified (same words as the row of 2026-10-29 above) |

Readings, not quotations:

- The bands are six: up to 10 million euros (7 million for an important
  entity), 5 million, 2 million, 1 million, 500,000 and 100,000. "Seven
  severity tiers" counted the two amounts of the first band as two tiers; the
  act numbers six.
- The percentage is not "the higher of the two" in the act's words. It is an
  exception to the first band, open only above EUR 500 million of total
  turnover, the point from which 2 % exceeds 10 million and 1.4 % exceeds
  7 million. The base is the undertaking's worldwide revenue (Abs. 8), as in
  Article 34(4) and (5) of the directive. The result is the level those
  paragraphs require (`eu.md`).
- § 65 Abs. 1 to 4 name no breach of § 38. The training duty of § 38 Abs. 3
  is supervised (§§ 61 and 62, rows above) and carries no fine of its own
  under this act. The liability of § 38 Abs. 2 is owed to the entity, under
  company law.
- In Germany an entity tells the recipients of its services about a
  significant incident when the BSI orders it to (§ 35 Abs. 1). § 35 Abs. 2 is
  a different duty, on significant cyber threats, for five sectors.
- Abs. 11 carries Article 35(2) of the directive. Where the BSIG places the
  duty to inform the data protection authorities (Article 35(1)) was not read.

**Defect closed with this reading (2026-11-05).** The English country page
(twice) and the deviation table still said "seven" bands, and the same table
said of Germany that "the non-bis-in-idem rule is not statutorily codified".
Both are told in `eu.md`, "the public fines pages read Article 34 as a
ceiling". The row of 2026-07-26 above cites the percentages "via § 30 Abs. 2
Satz 2 OWiG"; the act's words are "auch in Verbindung mit", inside Abs. 6 and
7, and the fine calculator's page said the same. It now cites Abs. 6 and 7.
The German mapping file had no national article for Article 35 of the
directive and called that a gap; it now carries Abs. 11, and its summary of
Abs. 2 gives the bands as Abs. 5 sets them.


## Public administration: the BSIG covers the federal level only, and the onboarding form put municipalities, counties and universities under it (read and fixed 2026-11-05)

<!-- meta: theme=scoping; type=fabrication; date=2026-11-05; surfaces=data,ui,i18n,docs; guard=packages/regulatory-data/test/public-admin-de-follows-the-bsig.test.ts,apps/web/test/onboarding-public-admin-help.test.ts,packages/regulatory-data/test/national-size-tests.test.ts -->

- **Source read:** official consolidated text,
  https://www.gesetze-im-internet.de/bsig_2025/__28.html, `__29.html`,
  `__2.html`, `__43.html`, `__44.html`, `__45.html`, `anlage_1.html`,
  `anlage_2.html` and the table of contents, `index.html`.
- **Retrieved + read:** 2026-11-05. §§ 28, 29, 43, 44 and 45 in full, both
  annexes in full, row by row, § 2 for its Nr. 12 and 22, and the table of
  contents for the titles of the sixty-six paragraphs. The texts as read are
  kept in `docs/research/eur-lex/de-bsig-2025-par-28.txt`, `-par-29.txt`,
  `-par-2.txt`, `-par-43.txt`, `-par-44.txt`, `-par-45.txt`, `-anlage-1.txt`,
  `-anlage-2.txt` and `-inhalt.txt`; every quotation below is a whole
  paragraph, number, sentence, title or table cell of them.

| Fact | Where | Verbatim (official, DE) | Status |
|---|---|---|---|
| The act's public administration is the federal one: three kinds of body | § 29 Abs. 1 | "(1) Einrichtungen der Bundesverwaltung im Sinne dieses Gesetzes sind, mit Ausnahme der Institutionen der Sozialen Sicherung und der Deutschen Bundesbank, 1. Bundesbehörden, 2. öffentlich-rechtlich organisierte IT-Dienstleister der Bundesverwaltung sowie 3. weitere Körperschaften, Anstalten und Stiftungen des öffentlichen Rechts sowie ihre Vereinigungen, ungeachtet ihrer Rechtsform, auf Bundesebene, soweit durch das Bundesamt im Einvernehmen mit dem jeweils zuständigen Ressort angeordnet." | verified (gesetze-im-internet.de, 2026-11-05) |
| Such a body follows the rules for particularly important entities, four provisions excepted | § 29 Abs. 2 | quoted above in this file, under "Exit: federal administration bodies follow the rules for particularly important entities, § 38 excepted" | verified (BGBl. 2025 I Nr. 301, 2026-10-29) |
| It is not itself a particularly important entity, unless it operates a critical installation | § 28 Abs. 1, last sentence | "Davon ausgenommen sind Einrichtungen der Bundesverwaltung, sofern sie nicht gleichzeitig Betreiber kritischer Anlagen sind." | verified (gesetze-im-internet.de, 2026-11-05) |
| Nor an important entity | § 28 Abs. 2, last sentence | "Davon ausgenommen sind besonders wichtige Einrichtungen und Einrichtungen der Bundesverwaltung." | verified (gesetze-im-internet.de, 2026-11-05) |
| Four portfolios and services are further excepted, among others from §§ 30, 33 and 35 | § 29 Abs. 3 Satz 1 | "(3) Die Geschäftsbereiche des Auswärtigen Amts und des Bundesministeriums der Verteidigung sowie der Bundesnachrichtendienst und das Bundesamt für Verfassungsschutz sind zusätzlich zu den Regelungen gemäß Absatz 2 von den Regelungen des § 7 Absatz 5 Satz 4, der §§ 10, 13 Absatz 1 Satz 1 Nummer 1 Buchstabe e sowie der §§ 30, 33 und 35 ausgenommen." | verified (gesetze-im-internet.de, 2026-11-05) |
| The four provisions § 29 Abs. 2 sets aside, by their titles: the duty of management bodies, the contact point, the supervision of particularly important entities, the fines | table of contents | "§ 38 Umsetzungs-, Überwachungs- und Schulungspflicht für Geschäftsleitungen besonders wichtiger Einrichtungen und wichtiger Einrichtungen"; "§ 40 Nationale Verbindungsstelle sowie zentrale Melde- und Anlaufstelle für besonders wichtige und wichtige Einrichtungen"; "§ 61 Aufsichts- und Durchsetzungsmaßnahmen für besonders wichtige Einrichtungen"; "§ 65 Bußgeldvorschriften" | verified (gesetze-im-internet.de, 2026-11-05) |
| In a federal body the head is responsible for the conditions of information security | § 43 Abs. 1 Satz 1 | "(1) Die Leitung der Einrichtung der Bundesverwaltung ist dafür verantwortlich, unter Berücksichtigung der Belange des IT-Betriebs die Voraussetzungen zur Gewährleistung der Informationssicherheit zu schaffen." | verified (gesetze-im-internet.de, 2026-11-05) |
| The head attends training regularly | § 43 Abs. 2 | "(2) Die Leitung der Einrichtung der Bundesverwaltung muss regelmäßig an Schulungen teilnehmen, um ausreichende Kenntnisse und Fähigkeiten zur Erkennung und Bewertung von Risiken und von Risikomanagementpraktiken im Bereich der Informationssicherheit zu erlangen sowie die Auswirkungen von Risiken sowie Risikomanagementpraktiken auf die von der Einrichtung erbrachten Dienste beurteilen zu können." | verified (gesetze-im-internet.de, 2026-11-05) |
| Registering the body under § 33 falls to its head | § 43 Abs. 4 | "(4) Die Registrierung von Einrichtungen der Bundesverwaltung nach § 33 obliegt der Leitung der Einrichtung der Bundesverwaltung." | verified (gesetze-im-internet.de, 2026-11-05) |
| A federal body meets minimum requirements: the BSI standards, IT-Grundschutz and the federal minimum standards | § 44 Abs. 1 Satz 1 und 2 | "(1) Die Einrichtungen der Bundesverwaltung müssen Mindestanforderungen zum Schutz der in der Bundesverwaltung verarbeiteten Informationen erfüllen. Die Mindestanforderungen ergeben sich aus den BSI-Standards und dem Grundschutzkompendium (IT-Grundschutz) sowie aus den Mindeststandards für die Sicherheit in der Informationstechnik des Bundes (Mindeststandards) in den jeweils geltenden Fassungen." | verified (gesetze-im-internet.de, 2026-11-05) |
| Meeting them satisfies § 30, unless an implementing act of the Commission goes further | § 44 Abs. 2 Satz 1 | "(2) Durch die Umsetzung der Mindestanforderungen nach Absatz 1 Satz 1 ist die Erfüllung der Vorgaben nach § 30 gewährleistet, soweit nicht die Europäische Kommission einen Durchführungsrechtsakt gemäß Artikel 21 Absatz 5 Unterabsatz 2 der NIS-2-Richtlinie erlässt, in dem die technischen und methodischen Anforderungen über die Mindestanforderungen aus Absatz 1 Satz 1 hinausgehen." | verified (gesetze-im-internet.de, 2026-11-05) |
| The head appoints an information security officer and at least one deputy | § 45 Abs. 1 | "(1) Jede Leitung einer Einrichtung der Bundesverwaltung bestellt für ihre Einrichtung eine Informationssicherheitsbeauftragte oder einen Informationssicherheitsbeauftragten und bestimmt mindestens eine zur Vertretung berechtigte Person." | verified (gesetze-im-internet.de, 2026-11-05) |
| Everyone else is caught by entity type and size, and a legally dependent unit of a territorial authority that sells goods or services is caught the same way: particularly important | § 28 Abs. 1 Nr. 4 | "4. sonstige natürliche oder juristische Personen oder rechtlich unselbstständige Organisationseinheiten einer Gebietskörperschaft, die anderen natürlichen oder juristischen Personen entgeltlich Waren oder Dienstleistungen anbieten und die einer der in Anlage 1 bestimmten Einrichtungsarten zuzuordnen sind, und a) mindestens 250 Mitarbeiter beschäftigen oder b) einen Jahresumsatz von über 50 Millionen Euro und zudem eine Jahresbilanzsumme von über 43 Millionen Euro aufweisen." | verified (gesetze-im-internet.de, 2026-11-05) |
| The same, one size down: important | § 28 Abs. 2 Nr. 3 | "3. sonstige natürliche oder juristische Personen oder rechtlich unselbstständige Organisationseinheiten einer Gebietskörperschaft, die anderen natürlichen oder juristischen Personen entgeltlich Waren oder Dienstleistungen anbieten und die einer der in den Anlagen 1 und 2 bestimmten Einrichtungsarten zuzuordnen sind und a) mindestens 50 Mitarbeiter beschäftigen oder b) einen Jahresumsatz und eine Jahresbilanzsumme von jeweils über 10 Millionen Euro aufweisen." | verified (gesetze-im-internet.de, 2026-11-05) |
| The operator of a critical installation is particularly important, with no size test | § 28 Abs. 1 Nr. 1 | "1. Betreiber kritischer Anlagen," | verified (gesetze-im-internet.de, 2026-11-05) |
| A critical installation is defined by another act | § 2 Nr. 22 | "22. „kritische Anlage“ eine Anlage im Sinne des § 2 Nummer 3 des KRITIS-Dachgesetzes;" | verified (gesetze-im-internet.de, 2026-11-05) |
| The Recommendation's method of counting is not applied to a legally dependent unit of a territorial authority | § 28 Abs. 4 Satz 1 | "(4) Bei der Bestimmung von Mitarbeiteranzahl, Jahresumsatz und Jahresbilanzsumme nach den Absätzen 1 und 2 ist außer für rechtlich unselbstständige Organisationseinheiten einer Gebietskörperschaft die Empfehlung der Kommission (2003/361/EG) mit Ausnahme von Artikel 3 Absatz 4 des Anhangs anzuwenden." | verified (gesetze-im-internet.de, 2026-11-05) |
| The shared service providers of Länder and municipalities are outside the act once Land law regulates them | § 28 Abs. 8 | "(8) Dieses Gesetz findet keine Anwendung auf rechtlich unselbstständige Organisationseinheiten von Gebietskörperschaften und auf juristische Personen, an denen ausschließlich Gebietskörperschaften, ausgenommen der Bund, beteiligt sind, wenn sie 1. zu dem Zweck errichtet wurden, im öffentlichen Auftrag Leistungen für Verwaltungen zu erbringen, und 2. durch vergleichbare landesrechtliche Vorschriften unter Bezugnahme auf diesen Absatz reguliert werden." | verified (gesetze-im-internet.de, 2026-11-05) |
| Annex 1 has seven sectors, and public administration is not one of them | Anlage 1, column B | Energie; Transport und Verkehr; Finanzwesen; Gesundheit; Wasser; Digitale Infrastruktur; Weltraum | verified (gesetze-im-internet.de, 2026-11-05) |
| Annex 2 has seven sectors, and public administration is not one of them (the page breaks the second name across a line) | Anlage 2, column B | Transport und Verkehr; Abfall- bewirtschaftung; Produktion, Herstellung und Handel mit chemischen Stoffen; Produktion, Verarbeitung und Vertrieb von Lebensmitteln; Verarbeitendes Gewerbe/Herstellung von Waren; Anbieter digitaler Dienste; Forschung | verified (gesetze-im-internet.de, 2026-11-05) |
| A hospital is a listed entity type, whoever owns it | Anlage 1, Nr. 4.1.1 | "Erbringer von Gesundheitsdienstleistungen im Sinne der Richtlinie 2011/24/EU" | verified (gesetze-im-internet.de, 2026-11-05) |
| Research is one row, and an educational institution is not a research institution | Anlage 2, Nr. 7.1.1, and § 2 Nr. 12 | "Forschungseinrichtungen"; "12. „Forschungseinrichtung“ eine Einrichtung, deren primäres Ziel es ist, angewandte Forschung oder experimentelle Entwicklung im Hinblick auf die Nutzung der Ergebnisse dieser Forschung für kommerzielle Zwecke durchzuführen; Bildungseinrichtungen gelten nicht als Forschungseinrichtungen;" | verified (gesetze-im-internet.de, 2026-11-05) |

**What the act says, in short.**

1. Public administration is under the act at federal level only (§ 29). No
   row of either annex names an administration, a municipality, a Landkreis,
   a school or a university. § 28 names territorial authorities twice: for
   their units that sell goods or services in a listed sector (Abs. 1 Nr. 4,
   Abs. 2 Nr. 3) and for their shared service providers (Abs. 8).
2. The directive covers regional administration on a risk-based assessment
   (Article 2(2)(f)(ii)) and leaves local administration and education to
   each member state (Article 2(5)); both are quoted in `eu.md`. The federal
   act takes up neither.
3. A public hospital, a municipal water or waste-water unit, an energy
   utility or a waste service is caught like any operator of its type, by the
   two size tests of § 28. Public ownership does not change the thresholds.
   For a legally dependent unit of a territorial authority, § 28 Abs. 4 does
   not apply the Recommendation when staff, turnover and balance sheet total
   are determined, and does not say what is counted instead.
4. A university is not under the act as a university.
5. A federal body is not supervised under § 61 and is not fined under § 65,
   and § 38, the duty of management bodies, does not apply to it (§ 29
   Abs. 2). Its own chapter gives its head the responsibility for the
   conditions of information security, a regular training and the
   registration under § 33 (§ 43 Abs. 1, 2 and 4), sets minimum requirements
   (§ 44 Abs. 1) and has the head appoint an information security officer
   (§ 45 Abs. 1).

**What the product said.** The German public-administration configuration
(`packages/regulatory-data/src/country-configs/public-admin.ts`) is shown at
the first step of onboarding to a German organisation that says it is a
public body, in five languages. Since 2026-05-24 it said, on no source:

- "Kommunen above a population threshold + Landkreise + öffentliche
  Krankenhäuser + Hochschulen are all in scope", and for the municipality
  "typically 30 000+ population". The act has no population threshold and
  does not cover a municipality's administration.
- "NIS2UmsuCG brings all Kreise into NIS 2 scope (no population threshold at
  this tier)", with the class "essential". A test pinned it: "DE Landkreis is
  classified essential (every Kreis in scope, no threshold)".
- that public universities "qualify as PA-shape entities + as research /
  education sector under the directive baseline". § 2 Nr. 12 says the
  opposite of the second half.
- that a public hospital is essential "by virtue of the health sector in
  Annex I + bed-count thresholds". The act has two size tests and no bed
  count; a hospital of 50 to 249 staff under the two financial ceilings
  is an important entity.
- "§ 28 NIS2UmsuCG" as the legal basis (§ 28 is the BSIG's; the NIS2UmsuCG is
  the act that rewrote it), "BSI-KritisV § 8", and "the existing § 8a BSIG
  regime" (the 2025 act has no § 8a; critical installations are §§ 31 and
  39).
- that a mayor "signs § 33 BSIG registrations + § 32 BSIG incident
  notifications to BSI", that "the BSI typically accepts either" hospital
  director "as the named signatory", that "the § 33 BSIG registration uses
  the AGS as primary", and that for the three audit courts "NIS 2 compliance
  evidence is increasingly part of the BRH's programmed audit catalogue".
  None of this is in the act or on any page of the BSI read for this file.

Two more surfaces carried the premise. The help under the onboarding toggle
said in nineteen languages that municipalities, public hospitals and public
universities "face country-specific NIS 2 obligations". The German quick
diagnostic said that public administration is "auf Bundesebene … besonders
wichtig (Art. 3 Abs. 1 Buchst. d)" and that "Länder und Kommunen sind wichtige
Einrichtungen, soweit das BSIG sie erfasst".



No stored organisation carried a German public-administration shape when
this was found.

**What changed.**

- The configuration says what the act says, in its five languages: the
  regime note, the entity types, the signatory roles and the three audit
  bodies. A municipality, a Landkreis and a university are classed
  `out_of_scope` with the provisions that say so; a hospital is
  `threshold_dependent` with the two tests of § 28. The entity types stay
  selectable, because such bodies do sign up, for a utility or a hospital of
  theirs or by their own choice.
- The signatory roles no longer say who signs "for NIS 2 purposes". Who signs
  for a municipality or a Kreis follows the municipal or county code of the
  Land, which is not read here, and the strings say so.
- The audit bodies are described as what they are: courts of audit, not
  cyber-security supervisors.
- The toggle's help says that each country's law treats public bodies
  differently and leaves some of them out, in nineteen languages.
- The German diagnostic says that the act covers the federal level only and
  that it assumes a federal body.

**What a second reading of the change found, the same day.** The first
correction stated § 29 and left the screens around it as they were.

- The German quick diagnostic added the § 29 sentence to the verdict of any
  particularly important entity. The same screen then said that the sector
  "steht in Anhang I", promised "laufende Aufsicht (§ 61)" and fines under
  § 65, and told the reader to involve the management body under § 38: the
  provisions § 29 Abs. 2 sets aside. A federal body now has its own verdict.
  It names no annex, cites §§ 29, 43, 44 and 45, and says that §§ 61 and 65
  do not apply. Its registration notice names no route and no date: the route
  and the dates of the other verdicts were read for companies.
- The configuration had no entity type for a federal body, while the
  diagnostic sends one to the form with the box ticked and the form requires
  an entity type. It has one now, listed first, with the head of the body as
  signatory (§ 43).
- The hospital entry said "Public ownership does not change the test" in five
  languages. It now carries the qualifier of § 28 Abs. 4, as this record did.
- The scope tree `packages/regulatory-data/src/nis2-mappings/scope/de.yaml`
  cited "§ 28 Abs. 6 Nr. 5 BSIG" for the federal administration. § 28 Abs. 6
  has two numbers, financial entities and the gematik. The node also put the
  administration of Länder and municipalities in scope "wenn sie spezifisch
  durch Landesgesetze adressiert wird", which nothing read says. It now cites
  § 29 and § 44, and the tree no longer titles § 28 "Anwendungsbereich" and
  § 29 "Begriffsbestimmungen".
- The configuration's `scopeStatus` stays `mixed`, and the definition of that
  value now says what it covers: entity types that do not share one
  classification, one of which may be outside the national act.
- The guard on the toggle's help matched spelled forms of the word for a duty
  and could not read "obligación", "υποχρέωση", "obowiązek", "meldplicht",
  "pligt" or "velvollisuus". It matches stems on text without diacritics, and
  proves it on usual forms of the word in the nineteen languages.

**What the scope check says since 2026-11-05.** It gave a German regional or
local administration the directive's general sentence: an important entity
"where the member state so provides", and for a municipality "check the
national transposition". The engine has a German entry now, and an outcome the
national rules did not have, a level the national act leaves out.

| Level stated | Verdict | Basis |
|---|---|---|
| Federal, or not stated | essential, whatever the size | § 29 Abs. 1 und 2 |
| Land | important, the directive's reading | Article 2(2)(f)(ii) and 3(2); the federal act does not cover it |
| Municipality or Landkreis, no other sector declared | out of scope, as outside the federal act | § 29; neither Anlage; Article 2(5)(a) |
| Municipality or Landkreis, a listed sector declared | that sector's class by size | § 28 Abs. 1 Nr. 4 und Abs. 2 Nr. 3 |

The verdict names what was not read, in these words: "A Land may bind its own
administration and its municipalities; the law of the Länder is not read
here." For the Land level it adds "no duty under the BSIG follows from it",
and for the unit of a municipality "so the figures entered are taken as
given".

The same day the sentence the application shows above an out-of-scope
organisation's dashboards lost its Article 2(1) and its thresholds of 50 staff
and EUR 10 million, in the nineteen languages. It was false for a municipality
of any size, and it was already false for Slovenia, Estonia and Latvia, whose
acts write their own size tests.

**Open.**

- **The law of the sixteen Länder is not read.** A Land may bind its own
  administration and its municipalities. Nothing in the product may say that
  it does, or that it does not.
- The Land verdict is the directive's, kept until that law is read. It can
  overstate. The municipal verdict means outside the federal act, and nothing
  more.
- Finland and Denmark have the same outcome since the same day (`finland.md`,
  `denmark.md`).
- The scope check takes the size of a municipal unit from the figures the
  user enters. The inputs have one set of figures for the whole organisation,
  so a user who enters the municipality's figures gets an overstated verdict.
- § 28 Abs. 8 is not modelled: a shared service provider regulated by Land law
  still reads as its sector.
- §§ 46 to 48 (the information security officers of the ministries, the
  digitalisation projects, the coordinator) are not read. Of §§ 43 to 45,
  read in full, the product uses the sentences quoted above and no other.
- **How a federal body registers is not read.** § 33 and the pages of the BSI
  were read for companies. The federal verdict of the quick diagnostic names
  no route and no date.
- **The scope tree cites a § 28 the act does not have.**
  `packages/regulatory-data/src/nis2-mappings/scope/de.yaml` refers to "§ 28
  Abs. 6 Nr. 1" to "Nr. 5", to "§ 28 Abs. 7 Nr. 1" and "Nr. 2" and to "§ 28
  Abs. 4 (Vorrang DORA)". In the text as read, the classes and their size
  tests are Abs. 1 and 2, Abs. 4 is the counting rule, Abs. 6 has two numbers
  and Abs. 7 has none. Only the federal node is re-anchored. No production
  code reads the tree: its reader, `getScope()`, has no caller outside the
  tests. Nothing may be cited from it until each node is read against § 28.
- The German quick diagnostic calls its two sector lists "Anhang I" and
  "Anhang II des BSIG 2025". Those are the directive's annexes. The act has
  Anlage 1 and Anlage 2, with seven sectors each. The lists are not compared
  with the two Anlagen row by row here.
- The consolidated § 2 carries an editorial note that an amending instruction
  of Article 8 of the act of 22 October 2026 (BGBl. 2026 I Nr. 318, the act
  modernising the Federal Police Act, in effect on 28 October 2026) could not
  be carried out. What else that act changed in the BSIG is not read. Every
  quotation of this file read before 28 October 2026 is to be compared with
  the consolidated text.
- `packages/regulatory-data/src/nis2-mappings/scope/de.yaml` asks whether the
  entity operates a critical installation "im Sinne der BSI-KritisV oder der
  KRITIS-Schwellenwerte des § 31 BSIG". § 2 Nr. 22 defines it by the
  KRITIS-Dachgesetz. Not corrected here: the KRITIS-Dachgesetz is not read.

## Where a report is filed (read 2026-11-05)

<!-- meta: theme=incident; type=reference; date=2026-11-05; surfaces=data; guard=packages/regulatory-data/test/country-configs-incident-reporting.test.ts -->

`https://www.bsi.bund.de/meldung`, the portal our configuration named, answered 404.

- **Source read:** BSI, "NIS-2-Meldepflicht",
  https://www.bsi.bund.de/DE/Themen/Regulierte-Wirtschaft/NIS-2-regulierte-Unternehmen/NIS-2-Infopakete/NIS-2-Meldepflicht/NIS-2-Meldepflicht_node.html,
  retrieved 2026-11-05.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The portal has a guide for reporting | BSI, NIS-2-Meldepflicht | "Eine Anleitung zur Meldung über das BSI-Portal finden Sie hier." | ✅ |
| Before registration, a form in the MIP | BSI, NIS-2-Meldepflicht | "Einrichtungen, die vom BSI -Gesetz betroffen sind und vor Registrierung im BSI -Portal einen erheblichen Sicherheitsvorfall erleiden, melden diesen dem BSI über ein Online-Formular im Melde- und Informationsportal (MIP)." | ✅ |
| KRITIS and federal bodies keep their channels for now | BSI, NIS-2-Meldepflicht | "KRITIS und Bundesbehörden nutzen vorübergehend ihre bisherigen Meldewege." | ✅ |

The configuration now points at https://portal.bsi.bund.de/.

## The German fiche read again: the act as consolidated, the BSI's pages, and a source that had moved (2026-11-14)

<!-- meta: theme=statute,registration; type=reference,surface-inconsistency; date=2026-11-14; surfaces=marketing; guard=apps/web/test/country-germany-fiche.test.ts -->

- **Why:** the German fiche printed "Letzte Prüfung: 2026-06-01" and a next
  reading due after 2026-09-01 (audit of 2026-11-13, finding M3).
- **Sources read on 2026-11-14 (02:36 to 02:45 UTC):**
  - the consolidated act, https://www.gesetze-im-internet.de/bsig_2025/ : its
    status line and §§ 30, 32, 33, 38, 39, 61, 62 and 65 ;
  - the three amending acts of the summer and autumn of 2026 in the
    Bundesgesetzblatt (https://www.recht.bund.de/bgbl/1/2026/221/VO.html,
    `/226/`, `/318/`), each in its PDF ;
  - the BSI's pages: NIS-2-Pflichten, the registration guide, the press release
    of 5 December 2025.

### The act as it stands

Status line of the consolidated text: "BSI-Gesetz vom 2. Dezember 2025 (BGBl.
2025 I Nr. 301, S. 2), das zuletzt durch Artikel 8 des Gesetzes vom 22. Oktober
2026 (BGBl. 2026 I Nr. 318) geändert worden ist", and "Es tritt gem. Art. 30
dieses G am 6.12.2025 in Kraft."

| Amending act | What it changes in the BSIG | Read |
|---|---|---|
| Art. 4 of the act of 11 March 2026 (BGBl. 2026 I Nr. 66, published 16 March 2026) | read on 2026-11-17 (it was « not read » here on 2026-11-14): Teil 9 and a § 66 inserted, the BSIG as promulgated ending at § 65 ; § 2 Nr. 22 and 24 replaced (definitions by reference to the KRITIS-Dachgesetz) ; § 11 Abs. 4 ; § 28 Abs. 8 struck ; § 33 Abs. 2 replaced ; **§ 39 Abs. 4 inserted**: "Die Verpflichtung nach Absatz 1 Satz 1 gilt nicht für Betreiber kritischer Anlagen, die auf Grundlage von § 5 Absatz 7 des KRITIS-Dachgesetzes als solche bestimmt wurden." ; § 56 Abs. 4 struck ; § 65 Abs. 2 Nr. 1 a) replaced | in full, 2026-11-17 |
| Art. 9 of the act of 21 July 2026 (BGBl. 2026 I Nr. 221, published 28 July 2026) | § 2 Nr. 23 (critical components) ; § 33 Abs. 1 and 2 (wording) ; § 33 Abs. 5 replaced: "Wenn sich nach Absatz 1 zu übermittelnde Angaben ändern, sind diese Änderungen dem Bundesamt unverzüglich, spätestens jedoch binnen zwei Wochen ab dem Zeitpunkt, zu dem die Einrichtung Kenntnis von der Änderung erhalten hat, zu übermitteln." ; § 35 Abs. 2 Satz 1 replaced (the entities of five sectors tell the recipients of their services, and the Bundesamt, what those recipients can do against a significant cyber threat) ; § 66 replaced (§ 33 Abs. 2 and 5 apply once an ordinance under the KRITIS-Dachgesetz is in force) | in full |
| Art. 8 Abs. 1 of the act of 23 July 2026 (BGBl. 2026 I Nr. 226) | Anlage 1 Nr. 1.2.1, column D: "GEG" becomes "GModG" | in full |
| Art. 8 of the act of 22 October 2026 (BGBl. 2026 I Nr. 318, published 27 October 2026) | § 2 Abs. 14 Satz 1 Nr. 1 | in full |

None of them touches a fact the fiche states.

**Corrected 2026-11-17:** that sentence was written without the March act,
and one of its paragraphs reaches a fact below. § 39 Abs. 4 takes out of the
proof of § 39 Abs. 1 Satz 1 the operators determined under § 5 Abs. 7 of the
KRITIS-Dachgesetz, the power by which the Länder find an installation
significant "ohne die Voraussetzungen der Rechtsverordnung des Absatzes 1 Satz
1 zu erfüllen" (Artikel 1 of the same act). The fiche's « dreijährliche
Nachweispflichten (§ 39) » stays true of every operator the federal thresholds
designate; whether any Land has yet determined an installation that way was
not checked, so no surface was changed. Separately, § 33 Abs. 5 as replaced in
July (two weeks for every change) applies only once the ordinance under the
KRITIS-Dachgesetz is in force (§ 66); until then the version in force up to 28
July 2026 applies. No surface of the product states either version.

### The facts of the fiche against the text read that day

| Fact on the fiche | Where | Verbatim |
|---|---|---|
| Registration at the latest three months after an entity first qualifies | § 33 Abs. 1 | "spätestens drei Monate, nachdem sie erstmals oder erneut als eine der vorgenannten Einrichtungen gelten oder Domain-Name-Registry-Dienste anbieten" |
| 24 hours, 72 hours, one month | § 32 Abs. 1 | "unverzüglich, spätestens jedoch innerhalb von 24 Stunden nach Kenntniserlangung von einem erheblichen Sicherheitsvorfall, eine frühe Erstmeldung" ; "innerhalb von 72 Stunden nach Kenntniserlangung" ; "spätestens einen Monat nach Übermittlung der Meldung des Sicherheitsvorfalls gemäß Nummer 2" |
| Up to EUR 10 million and EUR 7 million, 2 % and 1.4 % above EUR 500 million of turnover | § 65 Abs. 5 to 7 | "mit einer Geldbuße bis zu zehn Millionen Euro" ; "mit einer Geldbuße bis zu sieben Millionen Euro" ; "mit einem Gesamtumsatz von mehr als 500 Millionen Euro" |
| The management implements, oversees and is trained, and is liable to its entity | § 38 Abs. 1 to 3 | "sind verpflichtet, die von diesen Einrichtungen nach § 30 zu ergreifenden Risikomanagementmaßnahmen umzusetzen und ihre Umsetzung zu überwachen." ; "haften ihrer Einrichtung für einen schuldhaft verursachten Schaden nach den auf die Rechtsform der Einrichtung anwendbaren Regeln des Gesellschaftsrechts." ; "müssen regelmäßig an Schulungen teilnehmen" |
| Proof every three years for operators of critical installations | § 39 Abs. 1 | "frühestens drei Jahre nachdem sie erstm[als]" |

The fiche said "Die Geschäftsleitung haftet persönlich (§ 38)". § 38 Abs. 2
gives a liability towards the entity, under company law: the fiche now says
that, with the paragraph.

### The BSI's pages

- NIS-2-Pflichten: a registration in two steps, "Mein Unternehmenskonto" then
  the BSI-Portal ; "Einrichtungen müssen sich spätestens drei Monate, nachdem
  sie erstmals oder erneut NIS-2-betroffen sind, registrieren." ; "Änderungen
  sind dem BSI unverzüglich, spätestens nach zwei Wochen, über das BSI-Portal
  zu übermitteln." ; about 29,500 entities for which legal duties arise for
  the first time ("erstmals", quoted in the section of 2026-11-20).
- Press release of 5 December 2025: the portal "wird am 6. Januar 2026
  freigeschaltet".
- **The registration guide had moved.** The fiche and the English page linked
  `.../NIS-2-regulierte-Unternehmen/NIS-2-Anleitung-Registrierung/Anleitung-Registrierung_node.html`,
  which answered 404. The BSI serves it at
  `.../NIS-2-regulierte-Unternehmen/BSI-Portal/NIS-2-Anleitung-Registrierung/Anleitung-Registrierung_node.html`.
  Both now link the second.
- Not read: the government draft on bmi.bund.de, whose server refuses an
  automated reading (HTTP 400 on every page). The fiche keeps its date of
  2026-06-01 for it.

### Due again

After 2027-02-14, or earlier when the ordinance under the KRITIS-Dachgesetz
enters into force (§ 66 makes § 33 Abs. 2 and 5 depend on it).

## § 38 on the German pages: the liability is owed to the entity, and no sentence makes the duty non-delegable (2026-11-14)
<!-- meta: theme=governance,sanctions; type=law-misread,overclaim,surface-inconsistency; date=2026-11-14; surfaces=marketing,ui,i18n; guard=apps/web/test/de-management-duty-says-what-section-38-says.test.ts -->

§ 38 read again on gesetze-im-internet.de on 2026-11-14 (the consolidated
BSIG, BGBl. 2025 I Nr. 301): the same three paragraphs as on 2026-10-29,
quoted in the tables above. Abs. 2 covers a breach of the duties of Abs. 1
("ihre Pflichten nach Absatz 1"), not the training of Abs. 3.

On 2026-10-29 the fiche's "Die Geschäftsleitung haftet persönlich (§ 38)"
became the liability towards the entity. The other German surfaces had been
written from the old fiche and kept sentences the paragraph does not carry:

| What a surface said | Where | What was read |
|---|---|---|
| "kann persönlich haften", "haftet persönlich", "persönliche Haftung", "persönliche Verantwortung", "persönliche Pflicht" | the German landing (heading, FAQ), `/de/faq`, `/de/nis2-bussgelder` (description, Open Graph, FAQ, hero, section heading, block), `/de/nis2-pflichten` (description, card, block), `/de/bsi-massnahmen-konformitaet` (description, FAQ, box), and, spelled "haftet persoenlich", `/de/vorfallsmeldung-bsi` and `/de/wesentliche-wichtige-einrichtungen` (next section) | § 38 Abs. 2: "haften ihrer Einrichtung für einen schuldhaft verursachten Schaden nach den auf die Rechtsform der Einrichtung anwendbaren Regeln des Gesellschaftsrechts" |
| "Diese Pflicht ist nicht delegierbar", "eine nicht delegierbare Pflicht" | `/de/nis2-bussgelder`, `/de/nis2-pflichten`, the IT-Grundschutz dashboard | no sentence of § 38 says so; `nis2-mappings/countries/de.yaml` had noted it on 2026-10-29 |
| "Die Geschäftsleitung trägt nach § 38 (eine persönliche) Verantwortung", under the registration and under the incident report | `/de/bsi-registrierung`, `/de/vorfallsmeldung-bsi` | § 38 Abs. 1 covers the measures of § 30; the registration is § 33, the report § 32. The sentence is removed and nothing replaces it |
| "keine direkte Geldbuße gegen Leitungspersonen" | the IT-Grundschutz dashboard, the same German sentence in its 22 languages | what was read is narrower: § 65 Abs. 1 to 4 name no breach of § 38 (above). The dashboard says that, and no more |
| "Geschäftsleitung nicht eingebunden, überwacht oder geschult — § 38 BSIG", in the list "Was ein Bußgeld auslöst" | `/de/nis2-bussgelder` | § 65 Abs. 1 to 4 name no breach of § 38: the item is removed |
| "unabhängig davon, ob die übrigen § 30-Pflichten erfüllt sind" | `/de/nis2-bussgelder` (twice), `/de/bsi-registrierung` | registering is § 33, not one of the measures of § 30: "ob die Maßnahmen nach § 30 umgesetzt sind" |
| "einige der höchsten Bußgelder im europäischen Cybersicherheitsrecht" | `/de/nis2-bussgelder`, hero | § 65 carries the ceilings that Article 34(4) and (5) of the directive require every Member State to provide at least (`eu.md`, section of 2026-11-05): a floor, not a peak. The comparison is removed |

The fiche said "verletzt sie diese Pflichten" after naming the training of
Abs. 3; it now says "die Pflichten nach Abs. 1", like the pages.

The English pages (`countries-seo.ts`, the body of `/nis2-fines`) already said
"liable to their own company". The Article description of `/nis2-fines` said
"personal liability for directors" and now says what its body says. No other
language carried the sentence: every page and the dictionary were searched for
the object (§ 38 BSIG with a liability, a personal responsibility or a
delegation), in the languages of the product.

Not read: whether a member of the management can be fined personally under the
general law of administrative offences. No surface says either way.

**The English fines page, 2026-11-19.** It said « Directors are personally
liable to their own company » and that § 38 Abs. 2 « routes the management
body's breach of its § 30 duties back through company law », with neither
the fault nor the damage of Abs. 2. It now says that managers who breach
their duty to implement the § 30 measures and to monitor their
implementation are liable to their entity for the damage they culpably
cause, under the company-law rules of its legal form, and that the BSIG
itself makes them liable only where those rules contain no such liability
(Abs. 2, second sentence); its table row names the damage culpably
caused. The guard reads each paragraph and list item of the page that ties
a liability to § 38 Abs. 2, requires the breach, the fault and the damage,
and refuses « personally liable ». Mutation run, each file restored by its
md5: 3 caught (the old paragraph back; the row, then the paragraph, without
the damage and the fault), 1 control passes (a sentence on Abs. 3 that
states no liability).


## § 32 on the German pages: the Abschlussmeldung counts from the Meldung, and two pages written without umlauts (2026-11-14)
<!-- meta: theme=incident; type=deadline-model,wrong-citation,surface-inconsistency; date=2026-11-14; surfaces=marketing; guard=apps/web/test/de-pages-say-what-section-32-says.test.ts -->

What § 32 says is in the two sections of 2026-08-25 and 2026-10-28 above,
read on gesetze-im-internet.de: the first two deadlines count from becoming
aware of the incident (Abs. 1 Nr. 1 and 2), the Abschlussmeldung is due
"spätestens einen Monat nach Übermittlung der Meldung des Sicherheitsvorfalls
gemäß Nummer 2" (Abs. 1 Nr. 4), and the duty applies "frühestens ab
Einrichtung des Meldewegs" (Abs. 1 Satz 2).

`/de/vorfallsmeldung-bsi` and `/de/wesentliche-wichtige-einrichtungen` were
written without umlauts ("fuer", "ueber", "Maerz", "Bussgelder"). The search
of 2026-10-28 for "Frühwarnung" and the one of the same day for § 38 could not
see them, so both pages kept what had been corrected elsewhere:

| What a surface said | Where | What was read |
|---|---|---|
| "Fruehwarnung" for the 24-hour stage | `/de/vorfallsmeldung-bsi` (hero), `/de/wesentliche-wichtige-einrichtungen` (obligations) | § 32 Abs. 1 Nr. 1: "eine frühe Erstmeldung" |
| "Die Geschaeftsleitung haftet persoenlich (§ 38)" | the same two pages | § 38 Abs. 2, previous section |
| "Alle Fristen laufen ab Kenntnis des Vorfalls", "Abschlussmeldung binnen eines Monats — jeweils ab Kenntnis des Vorfalls" | `/de/vorfallsmeldung-bsi` (under the stages and in its FAQ, where the sentence before it said the opposite), `/de/faq` | § 32 Abs. 1 Nr. 4: one month after the Meldung was sent |
| "Diese Pflicht gilt seit dem Inkrafttreten … am 6. Dezember 2025 unmittelbar" | `/de/vorfallsmeldung-bsi`, hero | § 32 Abs. 1 Satz 2: from the establishment of the reporting channel at the earliest. The sentence now says both |
| "an das CERT-Bund zu melden" | `/de/wesentliche-wichtige-einrichtungen` | the other pages say "an das BSI (operativ: CERT-Bund)"; § 32 Abs. 1 Satz 1 names a joint office of the BSI and the BBK. The page now says "dem BSI", like the others |

The two pages now carry their umlauts and their ß, and a test keeps every page
of the German, Austrian and German-speaking Belgian clusters, the German
landing and the two German fiches spelled that way (`keywords` lists and
addresses are exempt). The pages that give the month without saying from when
(`/de/nis2-pflichten`, `/de/nis2-checkliste`) are not wrong and were left as
they are.

## Defect: the IT-Grundschutz course said the BSIG sets no reporting deadline in hours (found 2026-11-15)

<!-- meta: theme=incident,framework,registration; type=deadline-model,stale-statute,scope-error,law-misread,overclaim,surface-inconsistency; date=2026-11-15; surfaces=marketing,data,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

- **Primary texts read on 2026-11-15 (07:52 to 07:55 UTC):**
  - the consolidated BSIG,
    https://www.gesetze-im-internet.de/bsig_2025/BJNR12D0B0025.html (sha256
    `436bc1fac7a1137776855655aaddb8f5f3e005e991e95e074dbfe9c763a2cb3c`;
    "Ausfertigungsdatum: 02.12.2025", "Zuletzt geändert durch Art. 8 G v.
    22.10.2026 I Nr. 318"): § 2 Nr. 11, § 5 Abs. 3 Nr. 5, § 28 Abs. 1,
    § 30 Abs. 1 and 2, § 32, § 33 Abs. 1, § 39 Abs. 3, § 40 Abs. 1 and
    § 44 Abs. 1;
  - the BSI's page on the reporting duty,
    https://www.bsi.bund.de/DE/Themen/Regulierte-Wirtschaft/NIS-2-regulierte-Unternehmen/NIS-2-Infopakete/NIS-2-Meldepflicht/NIS-2-Meldepflicht_node.html
    (sha256 `7fb1ae4ae7996cbfb04fee3484993580981553d2615908f380c056fe47d8ccfd`);
  - the BSI's page on the IT-Grundschutz-Kompendium,
    https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/IT-Grundschutz-Kompendium/it-grundschutz-kompendium_node.html
    (sha256 `e49ba5f9cc2e5d23a7d17d162f1a0a96f57eaea37726398790afb236e0a14a12`):
    "Das IT-Grundschutz-Kompendium Edition 2023 ist seit dem 1. Februar 2023
    verfügbar", "Die IT-Grundschutz-Bausteine sind in zehn unterschiedliche
    Schichten aufgeteilt".
- **Why:** the German national course
  (`marketing/training/foundations-it-grundschutz`, four modules served to
  German organisations since 2026-06-29) had no guard against its own texts.
  Read against the BSIG after the Portuguese course, its incident module said
  "Dieses Modul nennt bewusst keine starren Stundenfristen" and "Maßgeblich
  ist der Grundsatz der unverzüglichen Meldung ab Kenntnisnahme, nicht eine
  starre Stundenfrist", under a callout titled "Keine erfundenen Fristen". The
  BSIG sets the hours. The course also put the duty on "Organisationen, die
  ihm unterliegen (etwa Betreiber Kritischer Infrastrukturen)", the class of
  the BSI-Gesetz of 14 August 2009, which the BSIG of 2025 names only in the
  transitional rule of § 39 Abs. 3; it sent every report "an das BSI über sein
  CERT-Bund", made the final report one the BSI may ask for, required "eine
  verantwortliche Person" named in advance, and called IT-Grundschutz "die
  nachweisbare Grundlage gegenüber dem BSI im Rahmen des BSIG". Its first
  module announced a module on "die Verantwortung der Leitung" that the course
  does not have.

| Fact | Article | Official text |
|---|---|---|
| Who reports, and to whom | BSIG § 32 Abs. 1 Satz 1 | "Besonders wichtige Einrichtungen und wichtige Einrichtungen sind verpflichtet, folgende Informationen an eine vom Bundesamt und dem Bundesamt für Bevölkerungsschutz und Katastrophenhilfe eingerichtete gemeinsame Meldestelle zu melden:" |
| The first stage | § 32 Abs. 1 Nr. 1 | "unverzüglich, spätestens jedoch innerhalb von 24 Stunden nach Kenntniserlangung von einem erheblichen Sicherheitsvorfall, eine frühe Erstmeldung, in der angegeben wird, ob der Verdacht besteht, dass der erhebliche Sicherheitsvorfall auf rechtswidrige oder böswillige Handlungen zurückzuführen ist oder grenzüberschreitende Auswirkungen haben könnte" |
| The second stage | § 32 Abs. 1 Nr. 2 | "unverzüglich, spätestens jedoch innerhalb von 72 Stunden nach Kenntniserlangung von einem erheblichen Sicherheitsvorfall, eine Meldung über diesen Sicherheitsvorfall, in der die in Nummer 1 genannten Informationen bestätigt oder aktualisiert werden und eine erste Bewertung des erheblichen Sicherheitsvorfalls, einschließlich seines Schweregrads und seiner Auswirkungen, sowie gegebenenfalls die Kompromittierungsindikatoren angegeben werden" |
| On request | § 32 Abs. 1 Nr. 3 | "auf Ersuchen des Bundesamtes eine Zwischenmeldung über relevante Statusaktualisierungen" |
| The final report, in every case | § 32 Abs. 1 Nr. 4 | "spätestens einen Monat nach Übermittlung der Meldung des Sicherheitsvorfalls gemäß Nummer 2, vorbehaltlich Absatz 2, eine Abschlussmeldung", with a) to d): the detailed description, "Angaben zur Art der Bedrohung beziehungsweise ihrer zugrunde liegenden Ursache", the measures taken and ongoing, the cross-border effects |
| From when | § 32 Abs. 1 Satz 2 | "Die Verpflichtung nach Satz 1 gilt frühestens ab Einrichtung des Meldewegs." |
| An incident still running | § 32 Abs. 2 | "Dauert der Sicherheitsvorfall zum in Absatz 1 Satz 1 Nummer 4 genannten Zeitpunkt noch an, legt die betreffende Einrichtung statt einer Abschlussmeldung zu diesem Zeitpunkt eine Fortschrittsmeldung vor. Die Abschlussmeldung ist dem Bundesamt nach abschließender Bearbeitung des Sicherheitsvorfalls durch die betreffende Einrichtung vorzulegen." |
| Operators of critical facilities | § 28 Abs. 1 Nr. 1; § 32 Abs. 3 | "Als besonders wichtige Einrichtung gelten 1. Betreiber kritischer Anlagen"; they are "zusätzlich verpflichtet, Angaben zur Art der betroffenen Anlage und der kritischen Dienstleistung sowie zu den Auswirkungen des Sicherheitsvorfalls auf diese Dienstleistung zu übermitteln" |
| A significant incident | § 2 Nr. 11 | "ein Sicherheitsvorfall, der a) schwerwiegende Betriebsstörungen der Dienste oder finanzielle Verluste für die betreffende Einrichtung verursacht hat oder verursachen kann oder b) andere natürliche oder juristische Personen durch erhebliche materielle oder immaterielle Schäden beeinträchtigt hat oder beeinträchtigen kann" |
| The BSI's roles | § 5 Abs. 3 Nr. 5; § 40 Abs. 1 | "seine Aufgaben als zuständige Behörde, CSIRT und zentrale Anlaufstelle im Sinne der NIS-2-Richtlinie wahrzunehmen"; "Das Bundesamt ist die nationale Verbindungsstelle sowie die zentrale Melde- und Anlaufstelle für die Aufsicht für besonders wichtige Einrichtungen und wichtige Einrichtungen" |
| Registration asks for contact data, not a named person | § 33 Abs. 1 Nr. 2 | "Anschrift und aktuelle Kontaktdaten, einschließlich E-Mail-Adresse, öffentliche IP-Adressbereiche und Telefonnummern" |
| IT-Grundschutz, prescribed to the federal administration | § 44 Abs. 1 | "Die Einrichtungen der Bundesverwaltung müssen Mindestanforderungen zum Schutz der in der Bundesverwaltung verarbeiteten Informationen erfüllen. Die Mindestanforderungen ergeben sich aus den BSI-Standards und dem Grundschutzkompendium (IT-Grundschutz) sowie aus den Mindeststandards …" |
| The measures of the other entities | § 30 Abs. 1 and 2 | "geeignete, verhältnismäßige und wirksame technische und organisatorische Maßnahmen"; "Maßnahmen nach Absatz 1 sollen den Stand der Technik einhalten, die einschlägigen europäischen und internationalen Normen berücksichtigen" |
| The channel, before registration | BSI, page on the reporting duty | "Einrichtungen, die vom BSI-Gesetz betroffen sind und vor Registrierung im BSI-Portal einen erheblichen Sicherheitsvorfall erleiden, melden diesen dem BSI über ein Online-Formular im Melde- und Informationsportal (MIP). KRITIS und Bundesbehörden nutzen vorübergehend ihre bisherigen Meldewege." |
| "Kenntniserlangung", as the BSI reads it | BSI, page on the reporting duty | "der Zeitpunkt …, an dem eine Mitarbeiterin oder ein Mitarbeiter der Einrichtung (innerhalb der Arbeitszeit) Kenntnis über einen erheblichen Sicherheitsvorfall erlangt" |

"CERT-Bund" occurs nowhere in the BSIG. On the BSI's page on the reporting
duty it occurs once, in the site's navigation menu, next to the Nationales
IT-Lagezentrum.

**What the course said, and what it says now.**

| Module | It said | It says now |
|---|---|---|
| 4, slides and quiz | No deadline in hours "on purpose"; the duty is to report without delay "ab Kenntnisnahme"; quiz q3 asked when and answered "Unverzüglich, also ohne schuldhaftes Zögern" | The four stages of § 32 Abs. 1 in a table with their deadlines, the first two from the Kenntniserlangung (as the BSI reads it), the Abschlussmeldung from the Meldung; the Fortschrittsmeldung (Abs. 2); "frühestens ab Einrichtung des Meldewegs"; q3 asks for the 24 and 72 hours |
| 4, slides and quiz | The duty on "Organisationen, die ihm unterliegen (etwa Betreiber Kritischer Infrastrukturen)" | Besonders wichtige und wichtige Einrichtungen; the operators of critical facilities among the first (§ 28 Abs. 1 Nr. 1), with their additional information (§ 32 Abs. 3); the definition of § 2 Nr. 11 |
| 4, slides | "Auf Nachfrage des BSI können ergänzende Informationen oder ein abschließender Bericht erforderlich werden" | The Zwischenmeldung on request; the Abschlussmeldung in every case |
| 1, 3 and 4, slides, quizzes, READMEs | "Empfänger ist das BSI, über sein CERT-Bund"; CERT-Bund "nimmt Meldungen über Sicherheitsvorfälle entgegen"; "Merken Sie sich CERT-Bund als die Anlaufstelle"; the layer DER "einschließlich der Meldung an das BSI und CERT-Bund" | The joint reporting office of the BSI and the BBK (§ 32 Abs. 1), through the BSI-Portal, the MIP form before registration and the interim channels of KRITIS operators and federal bodies (the BSI's page); the BSI as competent authority, CSIRT and single point of contact (§ 5 Abs. 3 Nr. 5) |
| 4, slides and quiz | "Die Organisation muss vorab eine verantwortliche Person benannt haben" | Decide in advance who coordinates and submits; the contact data of § 33 Abs. 1 Nr. 2 |
| 2, slides | IT-Grundschutz "bildet die nachweisbare Grundlage gegenüber dem BSI im Rahmen des BSIG" | Prescribed to the federal administration (§ 44 Abs. 1); for besonders wichtige und wichtige Einrichtungen, a documented way to measures at the state of the art (§ 30 Abs. 1 and 2) |
| 1, slides | The module list: "Modul 2: die Verantwortung der Leitung", "Modul 4: die Meldung von Sicherheitsvorfällen an CERT-Bund"; "für jeden dieser Bausteine den Schutzbedarf" | The modules the course has; the Schutzbedarf of each Zielobjekt |
| Catalogue | Module 1: "CERT-Bund als CSIRT"; module 4: "zur Meldung an das BSI / CERT-Bund nach dem BSIG" | The BSI as authority and CSIRT under the BSIG; the reporting duty of § 32 BSIG with its four stages and the addressee |

In every quiz, question ids, kinds and correct options are unchanged
(checked by script against the previous version); five questions changed
their text, one in module 1, one in module 3 and three in module 4. The rest
of the course was read against the same texts and found to agree with them:
the procedure of BSI-Standard 200-2 (module 2), the ten layers and their split
into process and system modules, the three requirement levels (module 3).

**Guard.** `apps/web/test/training-follows-the-texts.test.ts` holds the course
and its four catalogue descriptions to these texts: nine rules (no deadline in
hours, the "Kenntnisnahme", a Frühwarnung or Vorwarnung, a final report on
request or under another name, an Abschlussmeldung counted from anything but
the Meldung, CERT-Bund as addressee, "Betreiber Kritischer Infrastrukturen", a
responsible person named in advance, IT-Grundschutz as the evidence owed under
the BSIG); module 4 must state the four stages with their deadlines, the
addressee and the Fortschrittsmeldung, and module 1 the BSI's roles, § 44 and
the modules the course has. With the previous text of the course, seven of the
rules and the three positive tests fail; the two rules that had nothing to
find there were tested on sentences written for the purpose. The files were
restored and checked by md5.




## Defect: the deviation table and the scope tree gave § 61 a « continuous (ex-ante) » supervision, said the act defers nothing but registration, cited the wrong article for its entry into force, and put the fines in § 65 Abs. 1 and 2 (fixed 2026-11-17)

<!-- meta: theme=statute,sanctions,registration,incident; type=law-misread,wrong-citation,overclaim,deadline-model,surface-inconsistency; date=2026-11-17; surfaces=data,mcp; guard=packages/regulatory-data/test/de-supervision-and-fines-follow-61-62-65.test.ts,packages/regulatory-data/test/de-entry-into-force-and-deferrals.test.ts -->

- **Primary texts read on 2026-11-17:**
  - §§ 28, 32, 33, 34, 39, 61, 62, 65 and 66 of the BSIG as it stands (« Zuletzt
    geändert durch Art. 8 G v. 22.10.2026 I Nr. 318 »), one page each at
    `https://www.gesetze-im-internet.de/bsig_2025/__N.html`, kept in
    `docs/research/eur-lex/de-bsig-2025-par-N.txt` (the converter reproduces
    the `-par-65.txt` already on file byte for byte; `-par-61.txt` and
    `-par-62.txt` are byte-identical to the web session's copies in #1250);
  - the whole BSIG as XML, `https://www.gesetze-im-internet.de/bsig_2025/xml.zip`
    (sha256 `9a98e9d09a08705f2c4b3479f4a618c254b2f42e8ecb6f892b8d395e5ddd9750`,
    66 paragraphs), searched for every sentence with « frühestens »,
    « spätestens », « erst … anzuwenden », « Inkrafttreten », « Übergang »,
    « weiter anzuwenden », « bis zum » followed by a date, or « Jahre » /
    « Monate nach »;
  - BGBl. 2025 I Nr. 301, the official PDF,
    `https://www.recht.bund.de/bgbl/1/2025/301/regelungstext.pdf` (68 pages,
    sha256 `674d68c367cf719b5af7753526168cce85a8fba1a7bae41b0291b77c3187bf93`),
    "Ausgegeben zu Bonn am 5. Dezember 2025". Artikel 30 is kept in
    `docs/research/eur-lex/de-nis2umsucg-2025-art-30.txt`. Every sentence
    quoted below from §§ 28, 32, 33, 34, 39, 61, 62 and 65 is also, word for
    word, in its Artikel 1, the BSIG as promulgated. § 66 is not: the 68 pages
    hold no « § 66 », no « Teil 9 » and no « Übergang », and the
    Inhaltsübersicht of Artikel 1 ends with « Teil 8 Bußgeldvorschriften § 65
    Bußgeldvorschriften », then the two Anlagen (found by the web session,
    checked here);
  - BGBl. 2026 I Nr. 66, the act of 11 March 2026 transposing Directive (EU)
    2022/2557, "ausgegeben zu Bonn am 16. März 2026"
    (`https://www.recht.bund.de/bgbl/1/2026/66/regelungstext.pdf?__blob=publicationFile&v=1`,
    22 pages, sha256
    `001a632dc4010d3377a4f8fada38582ccbc9c003b49eccff027ea5583ef9627f`), and
    BGBl. 2026 I Nr. 221, the act of 21 July 2026, "ausgegeben zu Bonn am 28.
    Juli 2026" (the same address with `221`, 11 pages, sha256
    `be483ae5386c79ef3257a0e5fce30e6ee2466947818987ba69f37c0eef308ee9`). Their
    articles amending the BSIG are kept in
    `docs/research/eur-lex/de-bgbl-2026-i-66-art-4.txt` and
    `de-bgbl-2026-i-221-art-9.txt`, extracted with `pdftotext -layout` (a line
    ending in a soft hyphen joins without it, a hard hyphen is kept). The
    § 66 that Artikel 9 Nr. 4 writes is word for word the consolidated § 66 on
    file.
- **The thirty articles of the NIS2UmsuCG**, by their headings in the PDF:
  1 the BSIG (« Gesetz über das Bundesamt für Sicherheit in der
  Informationstechnik und über die Sicherheit in der Informationstechnik von
  Einrichtungen »); then « Änderung » of: 2 BND-Gesetz; 3
  Sicherheitsüberprüfungsfeststellungsverordnung; 4
  Telekommunikation-Digitale-Dienste-Datenschutz-Gesetz; 5
  Gleichstellungsbeauftragtenwahlverordnung; 6 Zweites Gesetz zur Erhöhung der
  Sicherheit informationstechnischer Systeme; 7 BSI-Zertifizierungs- und
  -Anerkennungsverordnung; 8 BSI-Kritisverordnung; 9
  BSI-IT-Sicherheitskennzeichenverordnung; 10 De-Mail-Gesetz; 11
  E-Government-Gesetz; 12 Passdatenerfassungs- und Übermittlungsverordnung;
  13 Personalausweisverordnung; 14 Hinweisgeberschutzgesetz; 15
  Kassensicherungsverordnung; 16 Atomgesetz; 17 Energiewirtschaftsgesetz; 18
  Messstellenbetriebsgesetz; 19 Energiesicherungsgesetz; 20
  Wärmeplanungsgesetz; 21 Fünftes Buch Sozialgesetzbuch; 22 Digitale
  Gesundheitsanwendungen-Verordnung; 23 Verordnung zum
  Barrierefreiheitsstärkungsgesetz; 24 Elftes Buch Sozialgesetzbuch; 25
  Telekommunikationsgesetz; 26 Krankenhausstrukturfonds-Verordnung; 27
  Außenwirtschaftsverordnung; 28 Vertrauensdienstegesetz; 29
  « Außerkrafttreten »; 30 « Inkrafttreten ». No article amends the
  Kreditwesengesetz.
- **Why:** the web session read §§ 61, 62, 63 and 14 for its pages (#1250)
  and flagged two rows of the deviation table, then a third. The table is
  printed by the training slides and returned by the MCP scope-check tool.
  Reading the paragraphs behind them found the rest. The first version of
  this fix listed § 66 with the act's own deferrals and cited it as « § 66
  BSIG 2025 ». Reading the 2025 PDF, the web session found that § 66 came in
  2026, before this branch was merged.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The BSI can check a particularly important entity; the sentence sets no trigger | § 61 Abs. 5 Satz 1 | "Das Bundesamt kann bei besonders wichtigen Einrichtungen die Einhaltung der Anforderungen nach diesem Gesetz überprüfen." | verified 2026-11-17 |
| Fees only when the BSI acted on indications, so a check can come without them | § 61 Abs. 5 Satz 4 | "Für die Überprüfung erhebt das Bundesamt Gebühren und Auslagen bei der jeweiligen besonders wichtigen Einrichtung nur, sofern das Bundesamt aufgrund von Anhaltspunkten tätig geworden ist, die berechtigte Zweifel an der Einhaltung der Anforderungen nach § 30 Absatz 1 begründeten." | verified 2026-11-17 |
| Premises during the usual operating hours; Abs. 5 sets no time for producing documents | § 61 Abs. 5 Satz 3 | "das Betreten der Geschäfts- und Betriebsräume während der üblichen Betriebszeiten zu gestatten und auf Verlangen die in Betracht kommenden Aufzeichnungen, Schriftstücke und sonstigen Unterlagen in geeigneter Weise vorzulegen" | verified 2026-11-17 |
| Important entities: a check when facts justify the assumption of a breach | § 62 | "Rechtfertigen Tatsachen die Annahme, dass eine wichtige Einrichtung Verpflichtungen nach § 30 Absatz 1 Satz 1, § 32 Absatz 1 bis 3 und § 38 Absatz 3 nicht oder nicht richtig umsetzt, so kann das Bundesamt deren Einhaltung überprüfen und Maßnahmen nach § 61 treffen." | verified 2026-11-17 |
| Neither paragraph says « ex ante », « ex post », « laufend » or « jederzeit » | §§ 61, 62 | (searched in the text on file) | verified 2026-11-17 |
| Telecom and energy operators are out of §§ 61 and 62 (Satz 2 and 4 narrow the exit) | § 28 Abs. 5 Satz 1 | "Die §§ 30, 31, 32, 35, 36, 38, 39, 61 und 62 gelten nicht für besonders wichtige Einrichtungen und wichtige Einrichtungen, die 1. ein öffentliches Telekommunikationsnetz betreiben oder öffentlich zugängliche Telekommunikationsdienste erbringen oder 2. Energieversorgungsnetze, Energieanlagen oder digitale Energiedienste nach dem Energiewirtschaftsgesetz betreiben und den Regelungen der §§ 5c bis 5e des Energiewirtschaftsgesetzes unterliegen." | verified 2026-11-17 |
| Fines: the amounts are in Abs. 5, the turnover share above 500 million euros in Abs. 6 and 7; Abs. 1 and 2 list offences | § 65 Abs. 5 to 7 | "bei besonders wichtigen Einrichtungen nach § 28 Absatz 1 Satz 1 mit einer Geldbuße bis zu zehn Millionen Euro"; "mit einem Gesamtumsatz von mehr als 500 Millionen Euro … bis zu 2 Prozent des Gesamtumsatzes" (Abs. 6; Abs. 7: 1,4 Prozent) | verified 2026-11-17 |
| Entry into force: Artikel 30, the day after publication. Artikel 1 is the BSIG, Artikel 2 to 28 amend other acts (Artikel 23 the Verordnung zum Barrierefreiheitsstärkungsgesetz, Artikel 25 the TKG), Artikel 29 is the Außerkrafttreten | NIS2UmsuCG Artikel 30 | "Dieses Gesetz tritt am Tag nach der Verkündung in Kraft." | verified 2026-11-17 |
| The reporting duty starts with the reporting channel | § 32 Abs. 1 Satz 2 | "Die Verpflichtung nach Satz 1 gilt frühestens ab Einrichtung des Meldewegs." | verified 2026-11-17 |
| Registration within three months of counting as an entity | § 33 Abs. 1; § 34 Abs. 1 | "spätestens drei Monate, nachdem sie erstmals oder erneut als eine der vorgenannten Einrichtungen gelten" | verified 2026-11-17 |
| Evidence of operators of critical installations at the earliest three years after they first count as operators | § 39 Abs. 1 (Abs. 3 for former KRITIS operators) | "frühestens drei Jahre nachdem sie erstmals oder spätestens drei Jahre nachdem sie erneut als ein Betreiber einer kritischen Anlage gelten" | verified 2026-11-17 |
| The BSI's evidence orders: three years for the other particularly important entities, five for approved hospitals | § 61 Abs. 3 | "auch gegenüber anderen besonders wichtigen Einrichtungen frühestens drei Jahre nach Inkrafttreten dieses Gesetzes die Vorlage von Nachweisen"; "gegenüber zugelassenen Krankenhäusern … frühestens fünf Jahre nach Inkrafttreten dieses Gesetzes" | verified 2026-11-17 |
| Since 2026, some KRITIS provisions keep their earlier wording until an ordinance under the KRITIS-Dachgesetz | § 66 (« Anwendungsbestimmungen und Übergangsregelung »), in the wording of BGBl. 2026 I Nr. 221, Artikel 9 Nr. 4 | "§ 2 Nummer 22 und 24 sowie § 33 Absatz 2 und 5 sind erst anzuwenden, wenn eine Rechtsverordnung auf der Grundlage des § 4 Absatz 3 und § 5 Absatz 1 des KRITIS-Dachgesetzes in Kraft getreten ist. Bis zum Inkrafttreten dieser Rechtsverordnung sind § 2 Nummer 22 und 24 sowie § 33 Absatz 2 in der bis einschließlich 16. März 2026 geltenden Fassung sowie § 33 Absatz 5 in der bis einschließlich 28. Juli 2026 geltenden Fassung weiter anzuwenden." | verified 2026-11-17 |
| § 66 and Teil 9 are not in the 2025 text. The act of 11 March 2026 inserted them, with § 66 headed « Anwendungsbestimmungen und Übergangsregelungen »; the act of 21 July 2026 replaced § 66, headed « Anwendungsbestimmungen und Übergangsregelung ». Teil 9 is headed « Anwendungsbestimmungen; Übergangsregelungen » | BGBl. 2026 I Nr. 66, Artikel 4 Nr. 1 and 9; BGBl. 2026 I Nr. 221, Artikel 9 Nr. 4 | "Nach § 65 wird der folgende Teil 9 eingefügt"; "§ 66 wird durch den folgenden § 66 ersetzt" | verified 2026-11-17 |
| The same act of March 2026 exempts some operators from the evidence duty of § 39 | BGBl. 2026 I Nr. 66, Artikel 4 Nr. 6, now § 39 Abs. 4 | "Die Verpflichtung nach Absatz 1 Satz 1 gilt nicht für Betreiber kritischer Anlagen, die auf Grundlage von § 5 Absatz 7 des KRITIS-Dachgesetzes als solche bestimmt wurden." | verified 2026-11-17 |

| Surface | Read by | Said | Says now |
|---|---|---|---|
| Deviation `de-bsi-onsite-inspections` (`packages/regulatory-data/src/transpositions.ts`) | training slides, MCP scope-check | « BSI continuous (ex-ante) supervision of essential entities »; evidence « quickly »; § 62 « ex-post … triggered by specific compliance concerns », « régime ex post » | § 61 Abs. 5 with its fee rule, § 61 Abs. 1, the § 62 trigger, the § 28 Abs. 5 exit, both official headings; Articles 32 and 33 |
| Deviation `de-no-transitional-period` (same file) | training slides, MCP scope-check | « No transitional period — immediate enforcement at EIF »; « The only deferred deadline is the 3-month entity registration window »; « NIS2UmsuCG Artikel 23 (Inkrafttreten) + § 66 BSIG 2025 (Übergangsregelungen) » | Artikel 30 and the date; the deferrals of §§ 32, 33, 34, 39 and 61 Abs. 3, all in the 2025 text; § 66 as a 2026 addition, with both amending acts; the § 39 Abs. 4 exemption; no claim that the list is the act's whole |
| `scope/de.yaml`, verdicts | no runtime reader | « Ex-ante-Aufsicht durch § 61 BSIG », « EX-POST-Aufsicht (§ 62 BSIG) », fines in § 65 Abs. 1 and 2 without the threshold | § 61 Abs. 5, the § 62 trigger, § 65 Abs. 5 to 7 with the threshold |
| `scope/de.yaml`, calendar note `de_no_transitional_period` and the generation note | no runtime reader | « NIS2UmsuCG art. 25 », « Seule l'obligation de registration (§ 33 BSIG) a un délai de 3 mois » | as the deviation |

- **Left open:** « anderen besonders wichtigen Einrichtungen » in § 61
  Abs. 3 does not say other than which; the rows quote the words rather than
  choose. The § 28 numbering of `scope/de.yaml` stays the open item of its
  header. `countries/de.yaml` is the web session's file; the same calendar
  gloss there (« sans période transitoire ») was reported to it. The table
  « The act as it stands » above still lists Artikel 4 of BGBl. 2026 I Nr. 66
  as « not read » and concludes « None of them touches a fact the fiche
  states ». Read here, that article also inserts § 39 Abs. 4, an exemption
  from the evidence duty the fiche states. Both lines belong to the fiche's
  section and were reported to the web session.

## §§ 61 to 63 in full: the BSI may check a particularly important entity without a condition, on its premises in usual operating hours, and order evidence from the others three years after entry into force at the earliest; an important entity on facts (read 2026-11-17)

<!-- meta: theme=sanctions,governance; type=law-misread,overclaim,wrong-citation; date=2026-11-17; surfaces=marketing,ui,data; guard=apps/web/test/de-supervision-says-what-61-62-say.test.ts -->

- **Source read:** official consolidated text,
  https://www.gesetze-im-internet.de/bsig_2025/__61.html, `__62.html`,
  `__63.html` and `__14.html`.
- **Retrieved + read:** 2026-11-17, each paragraph in full. The four texts are
  kept as `docs/research/eur-lex/de-bsig-2025-par-61.txt`, `-par-62.txt`,
  `-par-63.txt` and `-par-14.txt`. They were extracted the way the § 65 file
  was: the same extraction, run on `__65.html` the same day, reproduces
  `de-bsig-2025-par-65.txt` byte for byte. Every quotation below is in them.
- **Why:** the same day, the EU pages stopped calling the supervision of
  essential entities "proactive" (eu.md, 2026-11-17). The German pages carried
  the national form of that claim, "laufende, anlasslose Aufsicht", on six
  German surfaces and the English page.

| Fact | Where | Verbatim (official, DE) |
|---|---|---|
| The check of a particularly important entity: the act sets no condition | § 61 Abs. 5 Satz 1 | "Das Bundesamt kann bei besonders wichtigen Einrichtungen die Einhaltung der Anforderungen nach diesem Gesetz überprüfen." |
| The premises in usual operating hours; records, information and support on request | § 61 Abs. 5 Satz 3 | "das Betreten der Geschäfts- und Betriebsräume während der üblichen Betriebszeiten zu gestatten und auf Verlangen die in Betracht kommenden Aufzeichnungen, Schriftstücke und sonstigen Unterlagen in geeigneter Weise vorzulegen, Auskunft zu erteilen und die erforderliche Unterstützung zu gewähren" |
| Fees only for a check made on indications | § 61 Abs. 5 Satz 4 | "Für die Überprüfung erhebt das Bundesamt Gebühren und Auslagen bei der jeweiligen besonders wichtigen Einrichtung nur, sofern das Bundesamt aufgrund von Anhaltspunkten tätig geworden ist, die berechtigte Zweifel an der Einhaltung der Anforderungen nach § 30 Absatz 1 begründeten." |
| Audits imposed on an individual entity | § 61 Abs. 1 | "Das Bundesamt kann gegenüber einzelnen besonders wichtigen Einrichtungen anordnen, Audits, Prüfungen oder Zertifizierungen von unabhängigen Stellen zur Prüfung der Erfüllung der Verpflichtungen nach § 30 Absatz 1 Satz 1, auch in Verbindung mit § 31 Absatz 1 und 2 Satz 1 und § 32 Absatz 1 bis 3 sowie § 38 Absatz 3 durchführen zu lassen." |
| Evidence from the others: three years at the earliest; approved hospitals five | § 61 Abs. 3 Satz 1 and 5 | "Das Bundesamt kann auch gegenüber anderen besonders wichtigen Einrichtungen frühestens drei Jahre nach Inkrafttreten dieses Gesetzes die Vorlage von Nachweisen über die Erfüllung einzelner oder aller der in Absatz 1 genannten Verpflichtungen anordnen."; "gegenüber zugelassenen Krankenhäusern nach § 108 des Fünften Buches Sozialgesetzbuch frühestens fünf Jahre nach Inkrafttreten dieses Gesetzes ..., soweit nicht durch Rechtsverordnung nach § 56 Absatz 6 ein früherer Zeitpunkt bestimmt wird" |
| Suspension and the ban on managers: the competent supervisory authority, as a last resort | § 61 Abs. 9 Satz 2 | "Die zuständige Aufsichtsbehörde kann, wenn ein Zusammenhang zwischen Durchsetzungsmaßnahme und Anordnung besteht, als letztes Mittel 1. die dieser Einrichtung erteilte Genehmigung nach dem jeweiligen Fachrecht vorübergehend ganz oder teilweise aussetzen und 2. unzuverlässigen Geschäftsleitungen die Ausübung der Tätigkeit, zu der sie berufen sind (§ 2 Nummer 13), vorübergehend untersagen." |
| An important entity: on facts, one paragraph | § 62 | "Rechtfertigen Tatsachen die Annahme, dass eine wichtige Einrichtung Verpflichtungen nach § 30 Absatz 1 Satz 1, § 32 Absatz 1 bis 3 und § 38 Absatz 3 nicht oder nicht richtig umsetzt, so kann das Bundesamt deren Einhaltung überprüfen und Maßnahmen nach § 61 treffen." |
| Penalty payments | § 63 | "Sofern das Bundesamt Zwangsgelder verhängt, beträgt deren Höhe abweichend von § 11 Absatz 3 des Verwaltungsvollstreckungsgesetzes bis zu 100 000 Euro." |
| § 14 is about products and their manufacturers | § 14 Abs. 1 and 2 | "auf dem Markt bereitgestellte oder zur Bereitstellung auf dem Markt vorgesehene informationstechnische Produkte und Systeme untersuchen"; "von Herstellern informationstechnischer Produkte und Systeme alle notwendigen Auskünfte ... verlangen" |

Counted in §§ 61 and 62: "laufend", "jederzeit", "ex ante" and "ex post",
none; "Anhaltspunkt", once, for the fees of Abs. 5 Satz 4. The act says the
BSI "kann" check and sets no programme, frequency or hour beyond the usual
operating hours. "Anlasslos", or "ohne Anlass", stays a fair word for § 61:
Abs. 5 sets no condition, and its Satz 4 foresees a check made without
indications. The entry into force, 6 December 2025, is the one this record
verified on 2026-11-05.

**What the surfaces said, and what they say now.**

| Surface | It said | It says now |
|---|---|---|
| `/de/faq`, the FAQ of `/de/wesentliche-wichtige-einrichtungen`, `/de/nis2-bussgelder` (answer and card), the German landing (two cards), the fiche (`lib/countries/germany.ts`), the German diagnostic (four verdicts) | « laufende, anlasslose Aufsicht durch das BSI (§ 61 BSIG) », « laufende Aufsicht (§ 61) » | « auch ohne Anlass überprüfen (§ 61 Abs. 5 BSIG) »; for an important entity, the condition of § 62 in its words where the page explains the difference |
| `/de/wesentliche-wichtige-einrichtungen`, the two cards | « Vor-Ort-Prüfungen, Sicherheitsaudits und Auskunftsverlangen sind jederzeit möglich »; for an important entity, « Nur anlassbezogene Aufsicht (§ 62 BSIG), ausgelöst durch konkrete Anhaltspunkte » | the premises during usual operating hours, records and information (Abs. 5); audits imposed on individual entities (Abs. 1); evidence from the others three years after 6 December 2025 at the earliest, approved hospitals five (Abs. 3); § 62 with the duties it names |
| `/en/eu/germany`, enforcement note (`lib/countries-seo.ts`) | "the BSI exercises continuous, ex-ante supervision under § 61 BSIG ... so plan your artefact set to be retrievable in hours, not weeks. Important entities face ex-post supervision only (§ 62), triggered by specific concerns" | the powers of Abs. 5, 1 and 3 with the date, the condition of § 62; § 38 split into its Abs. 1, 2 and 3 |
| `nis2-mappings/countries/de.yaml`, Articles 32 and 33 | the ban on managers given to the BSI under "§ 61 Abs. 6"; § 62 as "Abs. 1 bis Abs. 3", triggered by "plaintes"; § 63 as "Abs. 1 + Abs. 2"; § 14 filed under Article 32 as reaching NIS2 entities; checks "INOPINÉS" | the competent supervisory authority under Abs. 9; § 62 as one paragraph, quoted; § 63 with its EUR 100,000; § 14 out of Article 32; « § 61 ne mentionne aucun préavis » |
| Same file, the note on Teil 7 of the act | « § 61 régime EX ANTE pour besonders wichtige Einrichtungen ; § 62 régime EX POST pour wichtige Einrichtungen » | what each paragraph says; « ex ante et ex post » and « uniquement ex post » given as the directive's words (recital 122), which §§ 61 and 62 do not use |

The mapping's summaries reach no screen and no prompt: the citations print the
paragraph numbers only, and the prompt context reads the law, the authority
and the dates. The same file listed as « à corriger » tracker citations that
had since been corrected, and sent the reader four times to a reconciliation
file that was never in the repository; it now gives the tracker's citations
as read on main on 2026-11-17.

**Guard.** `apps/web/test/de-supervision-says-what-61-62-say.test.ts` first
finds in the paragraphs on file the twelve readings it relies on (§§ 61, 62,
63, 14, and § 29 Abs. 2) and the counts. It
then reads every source file of `apps/web/src` with its comments blanked: no
"laufende Aufsicht" and no "jederzeit" in one sentence with a check, a
supervision, an audit or a request for information. On the six German
surfaces, "ohne Anlass" and "§ 61 Abs. 5", never a bare "(§ 61)"; on the FAQ
and the entities page, § 62 in its words; on the entities page, the hours, the
audits of Abs. 1 and the date of Abs. 3. The English note may not say
"continuous", "ex ante", "ex post" or "hours, not weeks", and must give the
date and the condition of § 62. In the mapping, the Abs. 9 authority, no § 14
under Article 32, § 62 as one paragraph and its quotation found in the act,
and « ex ante » only between quotation marks, as the directive's word.
Mutation run: 22 planted errors (old wordings and plausible slips, put back
into the real files one at a time) all caught; three controls pass
(« jederzeit » in a sentence of its own, « Anhaltspunkten » for the fees of
Abs. 5 Satz 4, « (§ 61 Abs. 9) » cited with its paragraph). Each file was
restored by its bytes and checked by md5.

**Left open.**

- The fines page lists « Mitwirkungs- und Auskunftspflichten gegenüber dem BSI
  verletzt » under « § 61 / § 62 BSIG ». The fine is § 65 Abs. 2 Nr. 17, which
  names § 61 Abs. 5 Satz 3 alone, where Nr. 1 c) adds "jeweils auch in
  Verbindung mit § 62" for the orders of Abs. 3, 6, 7 and 8. Whether an
  important entity that refuses entry is fined is not settled by the text read.
- The rest of the BSIG is not on file: this section claims nothing about
  "ex ante" or "ex post" outside §§ 61 and 62.



## The German mapping's own account of the act: what it amends, what it repeals, when it applies (2026-11-17)
<!-- meta: theme=statute; type=wrong-citation,law-misread,overclaim; date=2026-11-17; surfaces=data; guard=packages/regulatory-data/test/de-mapping-follows-the-gazette.test.ts -->

- **Why:** reading the act's last Artikel, for the duties that start after 6
  December 2025, showed that `countries/de.yaml` described the act itself
  wrongly: the laws it amends, what it repeals, when it applies, its title.
- **Read on 2026-11-17, in full:**
  - BGBl. 2025 I Nr. 301, the 68 pages, sha256 `674d68c3…`, the seal of the
    Bundesamt für Justiz valid (`pdfsig`). Its table of Artikel and its
    Artikel 29 are now kept as
    `docs/research/eur-lex/de-nis2umsucg-2025-inhaltsuebersicht.txt` and
    `-art-29.txt`, from the PDF's text layer.
  - BGBl. 2026 I Nr. 66 (act of 11 March 2026, published 16 March 2026, 22
    pages, sha256 `001a632d…`, seal valid): Artikel 4, which amends the BSIG,
    Artikel 11 (entry into force), and § 5 of the KRITIS-Dachgesetz (its
    Artikel 1).
  - BGBl. 2026 I Nr. 221 (act of 21 July 2026, published 28 July 2026, 11
    pages, sha256 `be483ae5…`, seal valid): Artikel 9, which amends the BSIG,
    and Artikel 12 (entry into force).

| The mapping said | The gazette says | Where |
|---|---|---|
| « TKG (Telekommunikationsgesetz), Article 2 du NIS2UmsuCG », « EnWG, Article 4 », « AtG, Article 5 », « KWG, Article 6 », « Plusieurs autres lois sectorielles, Articles 7 à 22 » | Artikel 25, 17 and 16. Artikel 2 to 28 amend 27 texts. No Artikel amends the Kreditwesengesetz, which the BSIG names once, in § 28 Abs. 6 Nr. 1 (the DORA exemption) | table of Artikel |
| « Articles 23 à 25 : dispositions de mise en œuvre (entrée en vigueur 6 déc 2025, sans période transitoire) » | Artikel 23 to 25 amend the Verordnung zum Barrierefreiheitsstärkungsgesetz, the SGB XI and the TKG. Entry into force is Artikel 30: "Dieses Gesetz tritt am Tag nach der Verkündung in Kraft." | table of Artikel ; Artikel 30 |
| « L'absence de période transitoire formelle est une SPÉCIFICITÉ DE L'ALLEMAGNE », « entrée en vigueur immédiate », « une seule échéance de registration différée » | No general transitional period, but duties that start later: § 32 Abs. 1 ("Die Verpflichtung nach Satz 1 gilt frühestens ab Einrichtung des Meldewegs."), § 33 Abs. 1 and § 34 Abs. 1 (three months), § 39 Abs. 1 and 3 (proof at the earliest three years), § 61 Abs. 3 (three years, five for approved hospitals) | BSIG 2025 |
| the old BSIG « refondue intégralement par l'Article 1 » | Artikel 29: "Das BSI-Gesetz vom 14. August 2009 (BGBl. I S. 2821), das zuletzt durch Artikel 12 des Gesetzes vom 23. Juni 2021 (BGBl. I S. 1982) geändert worden ist, tritt am Tag nach der Verkündung dieses Gesetzes außer Kraft." Artikel 1 enacts a new act | Artikel 29 |
| Teil 9 and § 66 listed with the act of 2025 | The promulgated BSIG ends at § 65: the 68 pages hold 0 « § 66 », 0 « Teil 9 », 0 « Übergang ». Teil 9 and § 66 were inserted by Artikel 4 Nr. 1 and 9 of the act of 11 March 2026, in force on 17 March 2026 (Artikel 11 Abs. 1); § 66 was replaced by Artikel 9 Nr. 4 of the act of 21 July 2026, in force on 29 July 2026 (Artikel 12 Abs. 1) | Nr. 66 ; Nr. 221 |
| `full_name_de`: « NIS-2-Umsetzungs- und Cybersicherheitsstärkungsgesetz, Artikel 1 : Neufassung des Gesetzes über das Bundesamt … » | "Gesetz zur Umsetzung der NIS-2-Richtlinie und zur Regelung wesentlicher Grundzüge des Informationssicherheitsmanagements in der Bundesverwaltung"; Artikel 1: "Gesetz über das Bundesamt für Sicherheit in der Informationstechnik und über die Sicherheit in der Informationstechnik von Einrichtungen (BSI-Gesetz – BSIG)". "NIS2UmsuCG", "Cybersicherheitsstärkung" and "Neufassung" occur 0 times in the 68 pages | page 1 |
| « L'Allemagne arrive en 4ᵉ position dans le calendrier de transposition … parmi les rares États à avoir transposé en 2025 » | No source. The file now gives the dates, and art. 41(1) of the directive: "By 17 October 2024, Member States shall adopt and publish the measures necessary to comply with this Directive." | none |

The file keeps "NIS2UmsuCG" as the act's usual name, as the product and this
record do. This record's first section gives "(NIS2-Umsetzungs- und
Cybersicherheitsstärkungsgesetz)" inside the official citation: the act has no
such short title.

The section of 2026-11-14, "The act as it stands", called Artikel 4 of the
March act « not read » and concluded that none of the 2026 acts touched a fact
the fiche states. Both lines now say what that Artikel does. Its § 39 Abs. 4
exempts from the proof of § 39 Abs. 1 Satz 1 the operators determined under §
5 Abs. 7 of the KRITIS-Dachgesetz.

**The guard.** `packages/regulatory-data/test/de-mapping-follows-the-gazette.test.ts`
(new) first checks the texts on file: 30 Artikel, 2 to 28 each an
« Änderung », no Kreditwesengesetz, Artikel 29 and 30 as quoted, Teil 9
inserted after § 65 in March 2026 and § 66 replaced in July. It then holds the
mapping to them. `amends` is the table's Artikel 2 to 28, word for word and in
order. `abrogates` names the 2009 act and Artikel 29. The German name is the
act's title and Artikel 1's. The entry into force is 6 December 2025, by
Artikel 30. The notes give each deferred duty its paragraph. The calendar
dates both 2026 amendments by their own Artikel. Teil 9 names both acts. It
refuses « sans période transitoire », « pas de période transitoire » other than
« … générale », « entrée en vigueur immédiate », « une seule échéance »,
« § 66 BSIG 2025 », a § 66 without its 2026 act within 160 characters,
Articles 2 to 22, 7 to 22 or 23 to 25, and a rank among the transposing
States. Every German quotation must be found in a text on file. Mutation run:
22 planted errors, all caught; 2 controls pass.

**Left open.**

- `adoption_chronology` (Bundestag 13 November, Bundesrat 20 November 2025)
  and the population figures of the notes (about 29,500 entities, about 1,700
  under the old KRITIS regime) were not checked against a source. The figures
  were checked on 2026-11-20: see the next section.
- Whether a Land has yet determined an installation under § 5 Abs. 7 of the
  KRITIS-Dachgesetz, which would give § 39 Abs. 4 its first case, was not
  checked.



## The act's title, what its Artikel 1 does and the BSI's count, in what the product reads at run time (2026-11-20)
<!-- meta: theme=statute; type=wrong-citation,overclaim,fabrication; date=2026-11-20; surfaces=data,doc-gen,mcp,ui,docs; guard=packages/regulatory-data/test/de-mapping-follows-the-gazette.test.ts -->

- **Why:** the section above corrected the mapping's own account of the act.
  The files the product reads at run time kept the old one, and the figure of
  29,500 was still listed there as not checked.
- **Read on 2026-11-20:**
  - the texts on file in `docs/research/eur-lex/`: the act's table of Artikel,
    its Artikel 29 and 30, and §§ 8, 30, 31, 33, 39, 61, 65 and 66 of the BSIG;
  - the BSI's page « NIS-2-Pflichten »
    (https://www.bsi.bund.de/DE/Themen/Regulierte-Wirtschaft/NIS-2-regulierte-Unternehmen/NIS-2-Pflichten/nis-2-pflichten_node.html),
    whose sentence on the population is kept in
    `docs/research/eur-lex/de-bsi-nis-2-pflichten-2026-11-20-excerpt.txt`:
    « Für ca. 29.500 nach der NIS-2-Richtlinie "besonders wichtige" und
    "wichtige" Einrichtungen ergeben sich erstmals gesetzliche Pflichten. »

| What the product read | What the sources say | Where |
|---|---|---|
| The act's name: « NIS-2-Umsetzungs- und Cybersicherheitsstärkungsgesetz »; in English « Act on the Implementation of NIS 2 and the Strengthening of Cybersecurity », and the same in French, Italian and Portuguese | The title on the act's first page: "Gesetz zur Umsetzung der NIS-2-Richtlinie und zur Regelung wesentlicher Grundzüge des Informationssicherheitsmanagements in der Bundesverwaltung". The act has no short title; "NIS2UmsuCG" stays its usual name. | the legal frame spliced into every document generated under IT-Grundschutz (`doc-corpus/legal-frames.ts`); `lawName` in `transpositions.ts`, read by the MCP `scope_check` tool and the training component; `countries.ts`; `lawName` in five languages in `country-configs/transposition-references.ts`; `scope/de.yaml`; the header of `countries/de.yaml`; this record's first section; module 01 of the German course |
| Artikel 1 is a « Neufassung des BSI-Gesetzes », « re-enacts » it, « refond le BSIG », « RÉÉCRIT INTÉGRALEMENT le BSI-Gesetz »; the act is one « zur Änderung des BSI-Gesetzes », « amending the BSI Act » | Artikel 1 is a new act, « Gesetz über das Bundesamt für Sicherheit in der Informationstechnik und über die Sicherheit in der Informationstechnik von Einrichtungen (BSI-Gesetz – BSIG) », and Artikel 29 repeals the old one: "Das BSI-Gesetz vom 14. August 2009 (BGBl. I S. 2821), das zuletzt durch Artikel 12 des Gesetzes vom 23. Juni 2021 (BGBl. I S. 1982) geändert worden ist, tritt am Tag nach der Verkündung dieses Gesetzes außer Kraft." | the same files, `lawCitation` and the deviation `de-bsig-renumbering` |
| « entered into force March 2025 » | Artikel 30: "Dieses Gesetz tritt am Tag nach der Verkündung in Kraft." Published on 5 December 2025, so in force on 6 December 2025, as the same entry's `enforcementDate` already said. | `countries.ts` |
| « Population cible estimée par le BSI (rapport explicatif) : environ 29 500 entités allemandes en scope, réparties sur 18 secteurs », « ancien régime KRITIS (~1 700 entités) »; « ~29 500 entités allemandes en scope NIS2 (BSI rapport d'analyse d'impact 2024), réparties ~4 500-5 000 « besonders wichtige » + ~24 500 « wichtige » »; under § 28, « ~environ 4 500-5 000 » and « ~environ 24 500 entités attendues »; « ~30k entités NIS2 »; this record: « ~29,500 entities in scope » | The BSI counts the entities for which legal duties arise for the first time ("erstmals"), not every entity covered: those the former act already obliged are outside its figure. No source read gives the total, a split between the two categories or by sector, the number of operators under the former KRITIS rules, or a « rapport d'analyse d'impact 2024 ». | `countries/de.yaml` (law notes, art. 26 notes, § 28 summary, header), `scope/de.yaml` (header), this record's first section and its list of the BSI's pages |
| § 33: « once identified as in scope (essential or important), an entity must register with BSI within three months » (five languages); in the country rules, « within three months of being identified as in scope » | § 33 Abs. 1: "spätestens drei Monate, nachdem sie erstmals oder erneut als eine der vorgenannten Einrichtungen gelten oder Domain-Name-Registry-Dienste anbieten". No one identifies the entity: the period runs from the day it counts as one. A late registration is an offence, § 65 Abs. 2 Nr. 6: "entgegen § 33 Absatz 1 oder 2 Satz 1, […] eine Angabe nicht, nicht richtig, nicht vollständig oder nicht rechtzeitig übermittelt". | `transposition-references.ts`, first national requirement, which the documents built from templates print (`apps/core-api/src/lib/document-generator.ts`); `countries.ts` |
| « KRITIS obligations no longer live in the BSIG », « Operators of critical installations register under § 8 of the KRITIS-Dachgesetz instead (BSIG § 33 Abs. 2) », « BSIG 2025 runs from § 1 to § 66 » (five languages); in the country rules, « additional obligations under BSI-Gesetz Section 8a » | The BSIG keeps duties of operators of critical installations: § 31 "Besondere Anforderungen an die Risikomanagementmaßnahmen von Betreibern kritischer Anlagen" and § 39 "Nachweispflichten für Betreiber kritischer Anlagen". § 33 Abs. 2: "Die Registrierung von kritischen Anlagen erfolgt gemäß § 8 des KRITIS-Dachgesetzes." § 66, added in 2026, defers that sentence until an ordinance under § 4 Abs. 3 and § 5 Abs. 1 of the KRITIS-Dachgesetz is in force, and applies until then its wording valid up to 16 March 2026. The act of 2025 ended at § 65 (section above). What the entry says of §§ 8a and 8b and of § 8 holds. | `transposition-references.ts`, second national requirement, printed the same way; `countries.ts` |
| In the country rules: inspections « without prior notice for essential entities », « Mandatory use of BSI-certified or approved products for certain KRITIS sectors », « Entities must designate a security officer (IT-Sicherheitsbeauftragter) and report the designation to BSI » | § 61 Abs. 5: the BSI may check a particularly important entity, which lets it enter "die Geschäfts- und Betriebsräume während der üblichen Betriebszeiten"; the act says nothing of notice. § 30 Abs. 6: "Besonders wichtige Einrichtungen und wichtige Einrichtungen dürfen durch Rechtsverordnung nach § 56 Absatz 3 bestimmte IKT-Produkte, IKT-Dienste und IKT-Prozesse nur verwenden, wenn diese über eine Cybersicherheitszertifizierung gemäß europäischer Schemata nach Artikel 49 der Verordnung (EU) 2019/881 verfügen." No source read gives an entity a security officer to designate. | `countries.ts`, whose lines no surface shows for Germany: the document generator prints the national reference wherever one exists. They are corrected so that no one copies them. |
| Documents that cite « the OLD BSIG (typical examples: § 8a, § 8b, § 8c for KRITIS; § 32 for inspections; § 64 for fines; § 38 for the IT-Sicherheitsbeauftragter at federal administration) are now obsolete on a citation level » | §§ 32, 38 and 64 are paragraphs of the BSIG 2025: « § 32 Meldepflichten », « § 38 Umsetzungs-, Überwachungs- und Schulungspflicht für Geschäftsleitungen besonders wichtiger Einrichtungen und wichtiger Einrichtungen », « § 64 Zuwiderhandlungen durch Institutionen der sozialen Sicherung ». A document that cites them is not out of date for that reason. § 8c of the 2009 act is not on file, and is no longer named. | the deviation `de-bsig-renumbering` in `transpositions.ts`, read by the MCP `scope_check` tool and the training component |

Three texts no code reads said the same, and are corrected: the research note
`docs/research/national-competitive-gap-germany.md`, a comment in
`apps/ai-service/src/lib/native-doc-prompts.ts`, and the summary of § 33 in
`countries/de.yaml` (« dans les 3 MOIS suivant leur identification ou leur
re-identification comme entité en scope »; the mapping loads it, no surface
shows it).

**The guard.** `packages/regulatory-data/test/de-mapping-follows-the-gazette.test.ts`
now holds, besides the mapping, the legal frame for each classification, the
German transposition record, the country rules, the national reference, the
scope mapping, this record's first section and module 01 of the German course.
None may give the act a short title it does not carry, in any of the five
languages, or call Artikel 1 a new version or the act an amendment of the old
BSI Act. Where the act is named in full, the name is the title of the table on
file. The country rules give 6 December 2025 by Artikel 30, and no surface says
March 2025. The law notes quote the BSI's sentence, which must be found in a
text on file; every 29,500 in the mappings and the first section sits next to
« for the first time » and never next to « in scope »; no report, no split and
no « ~30k » is left. The two national requirements are checked in five languages
against §§ 31, 33, 39, 65 and 66 as kept on file, and the country rules against
§§ 30, 31, 33, 39, 61 and 65. The deviation `de-bsig-renumbering` may not
call §§ 32, 38 or 64 obsolete, and gives each its heading as kept on file.
Mutation run: 20 planted errors, one per surface and claim, all caught; 3
controls pass (the unchanged tree, with a
temporary copy of the BSI's sentence standing in for the excerpt, a wording
change elsewhere in a requirement, and a change in a history section).

**Left open.**

- The German web pages that spell the same title or the same re-enactment are
  corrected in a separate pull request: the landing page, the FAQ, the page on
  the two categories of entity, the country pages and the fines page, with
  `docs/research/authority-export-formats.md`.
- Module 01 of the German course reaches learners when the course is seeded
  again, which is the founder's decision.



## § 32 BSIG gives trust service providers no 24 hours: they report within the 72 hours of every entity (read 2026-11-19)
<!-- meta: theme=incident; type=law-misread,overclaim; date=2026-11-19; surfaces=data,ui,mcp; guard=packages/regulatory-data/test/tsp-24h-condition.test.ts -->

- **Why:** our data gave a German trust service provider 24 hours for the
  Meldung, the directive's figure (art. 23(4), the subparagraph after point
  (e)). The incident page showed it to every organisation registered in
  Germany (in German: « Als Vertrauensdiensteanbieter melden Sie binnen 24 h
  statt 72 h. »), and the MCP tool `incident_deadline_formats` returned it for
  Germany. Neither the BSIG nor the Vertrauensdienstegesetz gives it.
- **Read on 2026-11-19, in full:**
  - the BSIG as consolidated on gesetze-im-internet.de
    (https://www.gesetze-im-internet.de/bsig_2025/BJNR12D0B0025.html, « Stand:
    Zuletzt geändert durch Art. 8 G v. 22.10.2026 I Nr. 318 », HTML sha256
    `436bc1fa…`), and § 32 as kept in
    `docs/research/eur-lex/de-bsig-2025-par-32.txt`. Artikel 4 of BGBl. 2026 I
    Nr. 66 and Artikel 9 of BGBl. 2026 I Nr. 221, kept beside it, do not touch
    § 32;
  - the Vertrauensdienstegesetz as consolidated on the same site
    (https://www.gesetze-im-internet.de/vdg/BJNR274510017.html, « Stand:
    Zuletzt geändert durch Art. 15 Abs. 14 G v. 3.7.2026 I Nr. 199 »): no
    reporting period.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| Every particularly important and important entity reports | § 32 Abs. 1 Satz 1 | "Besonders wichtige Einrichtungen und wichtige Einrichtungen sind verpflichtet, folgende Informationen an eine vom Bundesamt und dem Bundesamt für Bevölkerungsschutz und Katastrophenhilfe eingerichtete gemeinsame Meldestelle zu melden:" | ✅ |
| The Meldung: 72 hours | § 32 Abs. 1 Nr. 2 | "unverzüglich, spätestens jedoch innerhalb von 72 Stunden nach Kenntniserlangung von einem erheblichen Sicherheitsvorfall, eine Meldung über diesen Sicherheitsvorfall" | ✅ |
| Trust service providers are such entities | § 28 Abs. 1 Nr. 2, Abs. 2 Nr. 1 | "qualifizierte Vertrauensdiensteanbieter, Top Level Domain Name Registries oder DNS-Diensteanbieter"; "Als wichtige Einrichtungen gelten 1. Vertrauensdiensteanbieter" | ✅ |
| No other period for them | the whole act | « Vertrauensdienst » stands 13 times: eight in the definitions of § 2, two in § 28, one each in § 30, § 37 and Anlage 1. None of them sets a period. « 24 Stunden » stands in § 32 (the frühe Erstmeldung of every entity), § 36 (the Bundesamt's acknowledgement) and § 50 (the domain registration data). | ✅ |

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| `incident-reporting.ts`, Germany | `trustServiceProviderNotificationHours: 24` | `null`, as for Lithuania (art. 18 sets no rule of its own) and Portugal (no 72-hour act to derogate from) |
| Incident page, organisation in Germany | the line « Als Vertrauensdiensteanbieter melden Sie binnen 24 h statt 72 h. » | no such line |
| MCP `incident_deadline_formats`, DE | `trust_service_provider_notification_hours: 24`, « Trust service providers notify within 24h instead of 72h (art. 23(4), subparagraph). » | `null`, « Trust service providers: no separate deadline in this national regime. » |

The German diagnostic gives trust service providers no step of their own,
which is right.

## Defect: the German pages gave the fines as « 10 Mio. € oder 2 % (der höhere Betrag) », gave late registration the first band, and stopped at 10 million euros (fixed 2026-11-18)
<!-- meta: theme=sanctions,registration; type=law-misread,overclaim,surface-inconsistency; date=2026-11-18; surfaces=marketing,ui,i18n; guard=apps/web/test/de-fines-say-what-section-65-says.test.tsx -->

The section of 2026-11-05 above read § 65 in full and wrote that the
percentage "is not 'the higher of the two' in the act's words". The pages were
not changed that day. On 2026-11-18 § 65 was fetched again from
gesetze-im-internet.de, byte for byte the archive of 2026-11-05, and the
provisions it refers to were read in full and kept as read:

- §§ 11, 16 and 17 BSIG, three of the four paragraphs whose orders § 65
  Abs. 2 Nr. 1 Buchst. a names: `docs/research/eur-lex/de-bsig-2025-par-11.txt`,
  `-par-16.txt` and `-par-17.txt`. The fourth, § 39, has been kept since
  2026-11-17 (`-par-39.txt`); the page fetched on 2026-11-18 gives the same
  file;
- §§ 17 and 30 of the Gesetz über Ordnungswidrigkeiten
  (https://www.gesetze-im-internet.de/owig_1968/__17.html and `__30.html`):
  `docs/research/eur-lex/de-owig-par-17.txt` and `de-owig-par-30.txt`.

| Fact | Where | Verbatim (official, DE) | Verdict |
|---|---|---|---|
| The third and fourth bands follow § 30 Abs. 2 Satz 3 OWiG | § 65 Abs. 5 Satz 2 BSIG | "In den Fällen des Satzes 1 Nummer 3 und 4 ist § 30 Absatz 2 Satz 3 des Gesetzes über Ordnungswidrigkeiten anzuwenden." | verified |
| For a fine on a legal person or an association of persons, the maximum of those bands is multiplied by ten | § 30 Abs. 2 Satz 2 and 3 OWiG | "Im Falle einer Ordnungswidrigkeit bestimmt sich das Höchstmaß der Geldbuße nach dem für die Ordnungswidrigkeit angedrohten Höchstmaß der Geldbuße. Verweist das Gesetz auf diese Vorschrift, so verzehnfacht sich das Höchstmaß der Geldbuße nach Satz 2 für die im Gesetz bezeichneten Tatbestände." | verified |
| § 30 OWiG fines associations of persons as well as legal persons | § 30 OWiG, heading and Abs. 1 Nr. 2 and 3 | "§ 30 Geldbuße gegen juristische Personen und Personenvereinigungen"; "2. als Vorstand eines nicht rechtsfähigen Vereins oder als Mitglied eines solchen Vorstandes, 3. als vertretungsberechtigter Gesellschafter einer rechtsfähigen Personengesellschaft," | verified |
| A maximum may be exceeded so that the fine exceeds the economic advantage, for a legal person too | § 17 Abs. 4 OWiG; § 30 Abs. 3 OWiG | "(4) Die Geldbuße soll den wirtschaftlichen Vorteil, den der Täter aus der Ordnungswidrigkeit gezogen hat, übersteigen. Reicht das gesetzliche Höchstmaß hierzu nicht aus, so kann es überschritten werden."; "(3) § 17 Abs. 4 und § 18 gelten entsprechend." | verified |
| What a fine is measured by | § 17 Abs. 3 OWiG | "(3) Grundlage für die Zumessung der Geldbuße sind die Bedeutung der Ordnungswidrigkeit und der Vorwurf, der den Täter trifft. Auch die wirtschaftlichen Verhältnisse des Täters kommen in Betracht; bei geringfügigen Ordnungswidrigkeiten bleiben sie jedoch in der Regel unberücksichtigt." | verified |
| Band 3 (2 million euros): four enforceable orders, each the Bundesamt's | § 65 Abs. 2 Nr. 1 Buchst. a; § 11 Abs. 6; § 16 Abs. 1 Satz 1 and Abs. 4; § 17 Satz 1; § 39 Abs. 1 Satz 5 | "1. einer vollziehbaren Anordnung nach a) § 11 Absatz 6, § 16 Absatz 1 Satz 1, auch in Verbindung mit Absatz 4, § 17 Satz 1 oder § 39 Absatz 1 Satz 5,"; "(6) Soweit es zur Wiederherstellung der Sicherheit oder Funktionsfähigkeit des informationstechnischen Systems erforderlich ist, kann das Bundesamt vom Hersteller des informationstechnischen Systems verlangen, an der Wiederherstellung der Sicherheit oder Funktionsfähigkeit mitzuwirken."; "(1) Zur Abwehr erheblicher Gefahren für die in Absatz 3 genannten Schutzgüter kann das Bundesamt anordnen, dass ein Anbieter von öffentlich zugänglichen Telekommunikationsdiensten [...]"; "Das Bundesamt kann in Einzelfällen [...] gegenüber dem jeweiligen Anbieter von digitalen Diensten [...] anordnen, dass dieser [...]"; "Das Bundesamt kann die Vorlage eines geeigneten Nachweises über die erfolgte Mängelbeseitigung verlangen." | verified |
| Band 4 (1 million euros): the evidence the operators of critical installations owe the Bundesamt | § 65 Abs. 1 and Abs. 2 Nr. 10; § 39 Abs. 1 Satz 1 | "(1) Ordnungswidrig handelt, wer entgegen § 39 Absatz 1 Satz 1 in Verbindung mit einer Rechtsverordnung nach § 56 Absatz 4 Satz 1 einen Nachweis nicht richtig oder nicht vollständig erbringt."; "10. entgegen § 39 Absatz 1 Satz 1 in Verbindung mit einer Rechtsverordnung nach § 56 Absatz 4 Satz 1 einen Nachweis nicht oder nicht rechtzeitig erbringt,"; "(1) Betreiber kritischer Anlagen haben die Umsetzung der Maßnahmen [...] dem Bundesamt durch Sicherheitsaudits, Prüfungen oder Zertifizierungen nachzuweisen." | verified |

Readings, not quotations:

- Against a legal person or an association of persons, band 3 reaches
  20 million euros and band 4 10 million euros. 10 million euros is the first
  band's maximum for a particularly important entity, not the act's, and any
  maximum may be exceeded under § 17 Abs. 4 OWiG: § 65 Abs. 9 sets aside
  § 17 Abs. 2 (the halving for negligence) and nothing else.
- Under the threshold the cap applies; above it the share replaces the cap.
  The result is the higher of the two amounts, which is why the old sentences
  gave the right figures. They did not say that the share opens only above
  500 million euros, and a reader below it could take « oder 2 % » as a second
  ceiling of their own.

| What a surface said | Where | What was read |
|---|---|---|
| « Bis zu 10 Mio. € oder 2 % des weltweiten Jahresumsatzes (der höhere Betrag) », « jeweils der höhere Betrag », « maßgeblich ist der höhere Betrag », « Zwei Obergrenzen » | `/de/faq`; `/de/nis2-bussgelder` (description, Open Graph, Twitter, FAQ, hero, section heading and intro, both cards, « Wie werden Bußgelder bemessen? »); the German landing (FAQ, fines block, both cards); the German fiche (FAQ, both fine tiers and their notes); `/de/vorfallsmeldung-bsi` (FAQ, list); `/de/wesentliche-wichtige-einrichtungen`; the IT-Grundschutz dashboard card, in its 22 languages | § 65 Abs. 5 Satz 1 Nr. 1, Abs. 6 and 7 (section of 2026-11-05). Every surface now gives the cap for breaches of the risk-management or reporting duties (§§ 30 and 32) and the share « bei mehr als 500 Mio. € Gesamtumsatz » |
| « gehört das Unternehmen zu einem Konzern, zählt der Konzernumsatz », « des vorangegangenen Geschäftsjahres » | `/de/nis2-bussgelder` (FAQ, « bemessen » block) | § 65 Abs. 8: the revenue of « das Unternehmen, dem die [...] Einrichtung angehört », in the business year before the authority's decision, and it may be estimated. The pages now say that |
| Late registration: « Bußgelder bis 10 Mio. € oder 2 % des weltweiten Jahresumsatzes (§ 65 BSIG) » | the German landing | § 65 Abs. 2 Nr. 6 with Abs. 5 Satz 1 Nr. 5 (rows of 2026-11-05): up to 500,000 euros. `/de/nis2-bussgelder` said « mit einem Bußgeld » and now gives the amount too |
| « Bußgelder bis 10 Mio. € vermeiden » | the German landing (description, Open Graph, Twitter, JSON-LD, a heading) | « Bußgelder nach § 65 BSIG vermeiden » |
| « EUR 10 million or 2% of global annual turnover (whichever is higher) », « from EUR 100,000 up to EUR 10 million or 2% of turnover », « The top band reaches EUR 10M or 2% » | Germany's English page (both summary fields, overview, FAQ); the Germany card of `/nis2-fines` | as above. The English FAQ, like `/de/nis2-bussgelder` (FAQ and section), now names the tenfold bands and § 17 Abs. 4 OWiG |

The fiche's fine tiers carry the threshold as data (`turnoverAboveEUR`), and the
German chrome renders it; a fiche in a language that has no words for it fails
the build instead of printing « oder 2 % ». The dashboard test
(`apps/web/test/grundschutz-dashboard.test.tsx`) read each key over a fixed
3,000 characters and accepted any « 2 % »; it now reads each key to the next
and pins the threshold and the paragraphs. The guard reads the eight archives,
the German pages with their comments blanked, the fiche as data and rendered,
the card in 22 languages, Germany's English page and its `/nis2-fines` card. A
sentence on Article 34 of the directive is not read: the directive does give
the higher of two amounts, as the floor of every Member State's maximum.

**The assessment of a fine (read and changed on 2026-11-19).** The list
« Bemessungsfaktoren » of `/de/nis2-bussgelder` and its sentence « setzt die
Behörde jedes Bußgeld wirksam, verhältnismäßig und abschreckend fest » were
left to read: whether §§ 61 to 64 BSIG carry criteria of the directive. They
do not. §§ 61 to 63 are on file since 2026-11-17. § 64 was fetched on
2026-11-19 from https://www.gesetze-im-internet.de/bsig_2025/__64.html (sha256
of the page `05e10de1787e6a39d7993373b7aab26d20e7f8b2ab784b96e79f173253e23115`)
and kept as `docs/research/eur-lex/de-bsig-2025-par-64.txt`, by an extraction
that gives the files of §§ 62, 63 and 65 byte for byte from their pages of the
same day. No paragraph from § 61 to § 65 names a criterion for assessing a
fine. § 61 Abs. 4 weighs the risk exposure, the size, and the likelihood and
severity of incidents, but to choose which entities must give evidence. § 64
sets a procedure for the institutions of social security. The page's six
circumstances are points (a) to (f) and (h) of Article 32(7) of the directive,
which applies to fines through Article 32(4)(i). « Wirksam, verhältnismäßig und
abschreckend » are the words of its Article 34(1). The directive is addressed
to the Member States (Article 46).

| Fact | Where | Verbatim (official, DE) | Verdict |
|---|---|---|---|
| § 64 is a rule of procedure for the institutions of social security | § 64 BSIG | "Bei Zuwiderhandlungen gegen eine in § 65 Absatz 1 bis 4 genannte Vorschrift, die von Institutionen der Sozialen Sicherung begangen werden, finden die Sätze 2 bis 4 Anwendung." | verified |
| The directive's list of circumstances | Directive, Art. 32(7), DE | "(7) Bei der Ergreifung von Durchsetzungsmaßnahmen gemäß Absatz 4 oder 5 müssen die zuständigen Behörden die Verteidigungsrechte einhalten und den Umständen des Einzelfalls Rechnung tragen und dabei zumindest Folgendes gebührend berücksichtigen:"; "h) Umfang der Zusammenarbeit der verantwortlichen natürlichen oder juristischen Personen mit den zuständigen Behörden." | verified |
| The fine is one of those measures | Directive, Art. 32(4)(i), DE | "i) gemäß einzelstaatlichem Recht zusätzlich zu jeglichen der unter den Buchstaben a bis h dieses Absatzes genannten Maßnahmen eine Geldbuße gemäß Artikel 34 zu verhängen" | verified |
| « wirksam, verhältnismäßig und abschreckend » | Directive, Art. 34(1), DE | "(1) Die Mitgliedstaaten stellen sicher, dass die Geldbußen, die gemäß dem vorliegenden Artikel gegen wesentliche und wichtige Einrichtungen in Bezug auf Verstöße gegen diese Richtlinie verhängt werden, unter Berücksichtigung der Umstände des Einzelfalls wirksam, verhältnismäßig und abschreckend sind." | verified |
| The directive's addressees | Directive, Art. 46, DE | "Diese Richtlinie ist an die Mitgliedstaaten gerichtet." | verified |

The page now says in its answer « Kriterien für die Bemessung nennt § 65 nicht.
Grundlage für die Zumessung einer Geldbuße sind nach § 17 Abs. 3 OWiG die
Bedeutung der Ordnungswidrigkeit und der Vorwurf, der den Täter trifft; auch
die wirtschaftlichen Verhältnisse des Täters kommen in Betracht. », and its
section lists the same three grounds after « Das Gesetz über
Ordnungswidrigkeiten nennt in § 17 Abs. 3 OWiG als Grundlage für die Zumessung
einer Geldbuße: ». The guard reads §§ 61 to 65 for any criterion, the
directive's sentences, and the page's answer, section and list.

Not read here: whether § 17 Abs. 3 OWiG governs as such a fine on a legal
person. § 30 Abs. 3 OWiG declares only § 17 Abs. 4 and § 18 applicable. The
page says what § 17 Abs. 3 says, not that it governs every fine.

## The German prompts and corpus read against the BSI's own texts: three prompts gave a proposal for increased protection, or a conditional analysis, as what the Baustein requires, and the corpus described a Grundschutz++ the BSI never announced (fixed 2026-11-19)

<!-- meta: theme=framework,documents; type=overclaim,fabrication,wrong-citation; date=2026-11-19; surfaces=prompt,data,docs; guard=apps/ai-service/test/de-prompts-follow-the-bsi.test.ts,packages/regulatory-data/test/de-corpus-follows-the-bsi.test.ts,apps/ai-service/test/de-prompt-anchor-parity.test.ts -->

**Why.** The measurement campaign of 2026-11-19 compared German generated
documents with our corpus and left two questions to read at the source: does
the BSI-Standard 200-3 ask for a risk analysis of every target object, and is
the corpus's « IT-Grundschutz++ (2026) » the version in force. Both were read in
the BSI's PDFs and pages, and so was every requirement the German prompts tie
to a Baustein. The corpus is a summary, so it could not settle either question.

**Sources.** Excerpts only, each with its URL and the SHA-256 of what was
downloaded, in `docs/research/eur-lex/`:

| Archive | What it holds | Read |
|---|---|---|
| `de-bsi-kompendium-2023-excerpt.txt` | the Kompendium page; the IT-Grundschutz-Kompendium, Edition 2023 (PDF `bf710b4e…`): the level headings and requirements of DER.4, ORP.4.A10 and ORP.4.A21 | 2026-11-19 |
| `de-bsi-standard-200-3-2017-excerpt.txt` | BSI-Standard 200-3, version 1.0, October 2017 (PDF `639a089d…`): title, version, § 1.2, § 1.3, chapters 2 and 3 | 2026-11-19 |
| `de-bsi-standard-200-4-excerpt.txt` | BSI-Standard 200-4 (PDF `eb59cc6b…`): title, methods, documentation structure, change history | 2026-11-19 |
| `de-bsi-grundschutz-plus-plus-2026-11-19.txt` | the BSI's pages on Grundschutz++, the BSI-Standards, the published IT-Grundschutz and KRITIS profiles and certified information security; the history line of the BSI-Standard 300-1 (PDF `64cc0733…`) | 2026-11-19 |

The BSI-Standard 200-2 (PDF `af0962c5…`, same download page) was read in full
for one term; the next section archives excerpts of it.

### Fact table

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The Kompendium in force is the Edition 2023 | Kompendium page | « Das IT-Grundschutz-Kompendium Edition 2023 ist seit dem 1. Februar 2023 verfügbar und löst damit die Edition 2022 ab. » | verified |
| Grundschutz++ will replace IT-Grundschutz, which stays applicable meanwhile | page « Grundschutz in der Informationssicherheit » | « Perspektivisch wird der neuentwickelte Grundschutz++ den IT-Grundschutz ablösen. Bis dahin bleibt der IT-Grundschutz in der mehrjährigen Übergangszeit anwendbar. » | verified |
| BSI-Standard 300-1 « Methodik Grundschutz++ », version 1.0 of 20 October 2026 | 300-1 PDF, history table | « 1.0 20.10.2026 S 13 Initiale Veröffentlichung der ersten anwendbaren Version » | verified |
| Grundschutz++ certifiable from 1 January 2027; IT-Grundschutz no longer after 30 November 2031 | Grundschutz++ page, Meilensteinplan (Stand Oktober 2026) | « 1. Januar 2027 Der GS++ ist zertifizierbar »; « 30. November 2031 Ende der Zertifizierbarkeit IT-Grundschutz Die Zertifizierbarkeit des IT-Grundschutz endet (fünf Jahre nach Veröffentlichung des GS++). » | verified |
| Its requirements are in the Anwenderkatalog of the Stand der Technik Bibliothek, which replaces the Kompendium; the 300-1 names no Baustein | Grundschutz++ page; 300-1 text | « Der Anwenderkatalog umfasst somit alle Grundschutz++ Anforderungen. »; « Sie löst das IT-Grundschutz-Kompendium ab. »; « Baustein » appears 0 times in the 300-1 | verified |
| No published IT-Grundschutz profile, KRITIS ones included, is for NIS-2 | the BSI's two profile lists | neither list contains « NIS » | verified on 2026-11-19 |
| The Standard-Absicherung leads to an ISO 27001 certificate on the basis of IT-Grundschutz, the Basis-Absicherung to an auditor's Testat | page « Zertifizierte Informationssicherheit » | « So kann die Umsetzung der Basis-Absicherung von einem Auditor durch ein Testat nachgewiesen werden. » … « Mit der Umsetzung der Standard-Absicherung, kann ein ISO 27001-Zertifikat auf Basis von IT-Grundschutz erreicht werden. » | verified |
| The 200-3 is « Risikoanalyse auf der Basis von IT-Grundschutz », version 1.0 of October 2017 | 200-3 PDF, title page and § 1.1 | « BSI-Standard 200-3 Risikoanalyse auf der Basis von IT-Grundschutz »; « Oktober 2017 1.0 ». The BSI-Standards page labels it « Risikomanagement » | verified |
| For normal protection needs, the BSI did the risk assessment when it wrote the Bausteine | 200-3 § 1.2 | « In der Vorgehensweise nach IT-Grundschutz wird bei der Erstellung der IT-Grundschutz-Bausteine implizit eine Risikobewertung für Bereiche mit normalem Schutzbedarf vom BSI durchgeführt. » | verified |
| An explicit risk analysis is due in certain cases | 200-3 § 1.3 | « In bestimmten Fällen muss jedoch explizit eine Risikoanalyse durchgeführt werden, beispielsweise wenn der betrachtete Informationsverbund Zielobjekte enthält, die • einen hohen oder sehr hohen Schutzbedarf in mindestens einem der drei Grundwerte Vertraulichkeit, Integrität oder Verfügbarkeit haben oder • mit den existierenden Bausteinen des IT-Grundschutzes nicht hinreichend abgebildet (modelliert) werden können oder • in Einsatzszenarien (Umgebung, Anwendung) betrieben werden, die im Rahmen des IT-Grundschutzes nicht vorgesehen sind. » | verified |
| The analysis starts from the protection needs and the 47 elementary threats | 200-3 chapters 2 and 3 | « Anschließend sollte eine Schutzbedarfsfeststellung gemäß Kapitel 8.2 der IT-Grundschutz-Methodik durchgeführt worden sein. »; « …in 47 elementare Gefährdungen überführt, die im IT-Grundschutz-Kompendium aufgelistet sind. » | verified |
| The 200-4 is « Business Continuity Management »; its methods include the BIA and the BC strategies; the Notfallvorsorgekonzept gathers the prevention documents | 200-4 PDF | « Hierzu gehören die Business-Impact-Analyse, die BCM-Risikoanalyse sowie Methoden, um Business-Continuity-Strategien (BC-Strategien), Lösungen und Notfallpläne zu entwickeln. »; « Außer der Leitlinie BCMS ist die Dokumentation zur Vorsorge im Notfallvorsorgekonzept zusammengefasst. » | verified |
| Three requirement levels | Kompendium, the section headings of each Baustein (DER.4 archived) | Basis: « Die folgenden Anforderungen MÜSSEN für diesen Baustein vorrangig erfüllt werden. » Standard: « Gemeinsam mit den Basis-Anforderungen entsprechen die folgenden Anforderungen dem Stand der Technik für diesen Baustein. Sie SOLLTEN grundsätzlich erfüllt werden. » Increased protection: « …exemplarische Vorschläge für Anforderungen … Die Vorschläge SOLLTEN bei erhöhtem Schutzbedarf in Betracht gezogen werden. Die konkrete Festlegung erfolgt im Rahmen einer individuellen Risikoanalyse. » | verified |
| DER.4 has no Basis requirement and two Standard ones; the emergency concept with its BIA, and the tests and exercises with their plan, are for increased protection | Kompendium, DER.4 | section 3.1 is empty; « DER.4.A1 Erstellung eines Notfallhandbuchs (S) »; « DER.4.A2 Integration von Notfallmanagement und Informationssicherheitsmanagement (S) »; « DER.4.A7 Erstellung eines Notfallkonzepts (H) … beispielsweise mit einer Business-Impact-Analyse (BIA) »; « DER.4.A10 Tests und Notfallübungen (H) … in einem Übungsplan dokumentiert » | verified |
| ORP.4 asks multi-factor authentication at Standard level for accounts with far-reaching privileges only | Kompendium, ORP.4 | « ORP.4.A10 Schutz von Benutzendenkennungen mit weitreichenden Berechtigungen (S) … Benutzendenkennungen mit weitreichenden Berechtigungen SOLLTEN mit einer Mehr-Faktor-Authentisierung … geschützt werden. »; « ORP.4.A21 Mehr-Faktor-Authentisierung (H) » | verified |
| The 200-2 of 2017 says « IT-Grundschutz-Check », never « Basis-Sicherheitscheck » | 200-2 PDF, whole text | 52 occurrences against 0 | verified (count) |

### What was wrong, and what changed

| Surface | Before | Now |
|---|---|---|
| German prompt `risk_assessment` | « …gemäß Baustein ISMS.1 «Sicherheitsmanagement» und dem BSI-Standard 200-3 (Risikoanalyse). Umfasse die Identifikation der Gefährdungen, die Bewertungsmethodik… »: a full risk analysis, as if the standard asked one of every target object | the standard's title, its § 1.2 and the three cases of § 1.3; « Stelle die explizite Risikoanalyse nach dem BSI-Standard 200-3 nicht als Pflicht für jedes Zielobjekt dar. »; the protection needs as the starting point and the elementary threats |
| German prompt `business_continuity_plan` | « Erstelle ein Notfallvorsorgekonzept (BCM) gemäß Baustein DER.4 «Notfallmanagement» (BSI) und dem BSI-Standard 200-4. Behandle die Business-Impact-Analyse (BIA), die Wiederanlaufstrategien, das Krisenmanagement und den Testkalender. »: requirements for increased protection, as what DER.4 requires | DER.4's levels: A1 and A2 Standard, no Basis requirement, A7 and A10 proposals that a risk analysis decides on, « stelle sie nicht als Basis- oder Standard-Anforderungen des Bausteins dar »; the 200-4 by its title, with its BC strategies |
| German prompt `mfa_secured_comms` | multi-factor authentication « gemäß Baustein ORP.4 », with no level | ORP.4.A10 (Standard) for privileged accounts, ORP.4.A21 (increased protection) otherwise, « stelle ihn nicht als allgemeine Pflicht des Bausteins dar » |
| Comment of the German prompt block | the corpus's methodology layers « describe IT-Grundschutz++ (2026) » | the BSI's facts above, and a note on levels |
| `frameworks/it-grundschutz.yaml` | `version: "IT-Grundschutz++ (2026 Modernisierung)"`, `version_date: 2026-01-01`; « allège les Anforderungen de jusqu'à 80 % », « système de points », « Kompendium 2026 »; a 2026 history event « allègement de 80 % des exigences » | `version: "IT-Grundschutz-Kompendium, Edition 2023, mit den BSI-Standards 200-1 bis 200-4"`, `version_date: 2023-02-01`; the history as the BSI's pages give it; the retired claims kept in YAML comments only |
| same file, BSI-Standard 200-3 | `title_de: "Risikomanagement"`, a scope « au-delà du Schutzbedarf NORMAL » | the document's title; § 1.2 and § 1.3 as the scope |
| same file, BSI-Standard 200-2 | « Basis-Sicherheitscheck » | « IT-Grundschutz-Check » |
| same file, example Bausteine and rationales | eleven examples the file's own Edition 2023 catalogue contradicts: two ids it does not have (OPS.2.1 « Outsourcing für Kunden », SYS.3.2 « Mobile Datenträger »), three it holds under another name (SYS.1.2.2 « Windows Server 2019 » is « Windows Server 2012 », APP.5.4 « Domino » is « Unified Communications und Collaboration (UCC) », NET.4.3 « Allgemeines Smartphone » is « Faxgeräte und Faxserver ») and six names that differ from the catalogue's; three rationales citing OPS.2.1, « DER.3.1 (Audits) » and a bare DER.2 | each one as the catalogue has it: OPS.2.3 « Nutzung von Outsourcing », SYS.4.5 « Wechseldatenträger », SYS.1.2.3 « Windows Server », APP.5.4 and NET.4.3 under their own names, SYS.3.1 « Laptops » with SYS.3.2.1 « Allgemeine Smartphones und Tablets », and the catalogue's names for the other six; DER.3.1 « Audits und Revisionen », DER.2.1 |
| `soft-law/de.yaml`, the Kompendium | id `bsi-it-grundschutz-kompendium-2026`, « édition 2026 », issued 2026-02-01; a Grundschutz++ « lancé le 1er janvier 2026 », « ~80 % plus mince »; a « Profil NIS-2 »; DAkkS-accredited bodies; a recognition under § 30 BSIG « via les Handreichungen » | id `bsi-it-grundschutz-kompendium-2023`, Edition 2023, issued 2023-02-01; the Grundschutz++ as the BSI dates it; certification as the BSI's page puts it; the three levels; the rest retired, recorded in a comment |
| `docs/research/authority-export-formats.md`, a comment of `authority-export.ts` | « BSI-Grundschutz ISMS.4 Lieferantenmanagement » given as a source | the Edition 2023 has no ISMS.4 (ISMS.1 is its only ISMS Baustein); OPS.2.3 named as the nearest; the German labels of the export marked as never checked against it |
| `docs/research/national-competitive-gap-germany.md`, two test comments | the Grundschutz++ claims | corrected |

The crosswalk hash recorded in the five opinion files (all pending review) is
recorded again, as each change to `it-grundschutz.yaml` has done.



### Not done

- The other German prompts stated no level; they do since the next section.
  Whether German documents should follow one Absicherung of the 200-2 (Basis-,
  Kern- or Standard-Absicherung) is a product decision, and so is whether the
  product moves to Grundschutz++ (certifiable from 1 January 2027,
  IT-Grundschutz until 30 November 2031). 
- `soft-law/de.yaml` also lists a « BSI-Kritisverordnung (BSI-KritisV) édition
  2026 ». Not read.
- Whether the BSI recognises IT-Grundschutz as a means of meeting § 30 BSIG:
  not verified, so removed from the field.
- The German labels of the BSI export preset have never been checked against a
  BSI text.

## The twelve other German prompts give the BSI's level of every requirement they rely on, and two anchors move to the texts that hold them (2026-11-19)

<!-- meta: theme=framework,documents; type=overclaim,wrong-citation; date=2026-11-19; surfaces=prompt,docs; guard=apps/ai-service/test/de-prompts-follow-the-bsi.test.ts,apps/ai-service/test/de-prompt-anchor-parity.test.ts -->

**Why.** The section above corrected three German prompts and left the twelve
others without levels, as a product question. Since 2026-11-19, each
requirement a prompt relies on carries the level the Kompendium prints for it
(Basis, Standard, erhöhter Schutzbedarf). Reading each of them in the
Kompendium's full text also showed two anchors pointing at texts that do not
say what the prompts made them say. 

**Sources.** The same downloads as above (same hashes), read again on
2026-11-19. Excerpts added in `docs/research/eur-lex/`:

| Archive | What was added |
|---|---|
| `de-bsi-kompendium-2023-excerpt.txt` | the requirement headings, each with its level, of ISMS.1, DER.2.1, CON.3, OPS.2.3, OPS.1.1.3, ORP.4, CON.1, ORP.2 and ORP.3, all of them in chapter order, and the cited ones of OPS.1.1.1 (A10, A20, A22, A23) and CON.6 (A1, A2); the sentences the prompts paraphrase |
| `de-bsi-standard-200-2-excerpt.txt` (new) | BSI-Standard 200-2 « IT-Grundschutz-Methodik », version 1.0, October 2017 (PDF `af0962c5…`): the title, the version history, the start of § 5.1, § 8.1 and § 8.2.1 |
| `de-bsi-standard-200-4-excerpt.txt` | chapter 7, the business impact analysis: the RTO and the RPO among its parameters |

The absences in the table were counted in the Kompendium's full text, kept
outside the repository, chapter by chapter and allowing for the PDF's visible
word breaks. The quotes below join those breaks; the archive keeps them.

### Fact table

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The Leitlinie describes the standing of information security, the security objectives, the strategy and the organisation; the method of risk analysis is not among its contents | ISMS.1.A3 « Erstellung einer Leitlinie zur Informationssicherheit (B) » | « Diese MUSS den Stellenwert der Informationssicherheit, die Sicherheitsziele, die wichtigsten Aspekte der Sicherheitsstrategie sowie die Organisationsstruktur für Informationssicherheit beschreiben. »; « Risiko » appears 0 times in the requirement | verified |
| The measures are derived from the objectives, the protection needs and the risk assessment in the security concept, a Standard requirement | ISMS.1.A10 « Erstellung eines Sicherheitskonzepts (S) » | « Im Sicherheitskonzept MÜSSEN aus den Sicherheitszielen der Institution, dem identifizierten Schutzbedarf und der Risikobewertung konkrete Sicherheitsmaßnahmen passend zum betrachteten Informationsverbund abgeleitet werden. » | verified |
| The management must be informed of the risks of missing measures; its reports carry prioritised proposals with their effort | ISMS.1.A1 (B); ISMS.1.A12 « Management-Berichte zur Informationssicherheit (S) » | « Insbesondere MUSS sich die Institutionsleitung über mögliche Risiken und Konsequenzen aufgrund fehlender Sicherheitsmaßnahmen informieren lassen. »; « Die Management-Berichte SOLLTEN klar priorisierte Maßnahmenvorschläge enthalten. Die Maßnahmenvorschläge SOLLTEN mit realistischen Abschätzungen zum erwarteten Umsetzungsaufwand versehen sein. » | verified |
| ISMS.1 builds on the 200-2 and never names the Strukturanalyse | ISMS.1, § 1.3 and the whole chapter | « Der Baustein baut auf den BSI-Standards 200-1 „Managementsysteme für Informationssicherheit“ und 200-2 „IT-Grundschutz-Methodik“ auf. »; « Strukturanalyse » appears 0 times in the chapter | verified (count) |
| The Strukturanalyse is chapter 8.1 of the 200-2, and gathers, component by component, what a security concept needs | 200-2 § 8.1 | « Die Strukturanalyse dient der Vorerhebung von Informationen, die für die weitere Vorgehensweise in der Erstellung eines Sicherheitskonzepts nach IT-Grundschutz benötigt werden. »; « (Geschäftsprozesse, Informationen, Anwendungen, IT- und ICS-Systeme, Räume, Kommunikationsnetze) » | verified |
| Three protection-need categories; the classification of information is § 5.1 | 200-2 § 8.2.1 and § 5.1 | « indem der Schutzbedarf in drei Kategorien unterteilt wird »: „normal“, „hoch“, „sehr hoch“; « 5.1 Klassifikation von Informationen » | verified |
| Disposal falls under two Basis requirements of CON.6 | CON.6 | « CON.6.A1 Regelung für die Löschung und Vernichtung von Informationen (B) »; « CON.6.A2 Ordnungsgemäßes Löschen und Vernichten von schützenswerten Betriebsmitteln und Informationen (B) » | verified |
| CON.3 takes the RPO from business continuity, in the backup concept (Standard), and names no RTO | CON.3.A6 « Entwicklung eines Datensicherungskonzepts (S) »; the whole chapter | « relevante Ergebnisse des Notfallmanagements/BCM, insbesondere die Recovery Point Objective (RPO) je IT-System oder Gruppe von IT-Systemen »; « RTO », « Recovery Time » and « Wiederanlauf » appear 0 times in the chapter | verified (count) |
| The backup plans state the order of restoration and how long backups are kept | CON.3.A4 « Erstellung von Datensicherungsplänen (B) » | « in welcher Reihenfolge IT-System und Anwendungen wiederhergestellt werden »; « wie lange Datensicherungen aufbewahrt werden » | verified |
| The 200-4 derives the RTO from the MTPD, and the backup cycle from the RPO | 200-4, chapter 7 | « Die Recovery Time Objective (RTO, deutsch: Geforderte Wiederanlaufzeit, WAZ) wird aus der MTPD abgeleitet »; « Diese Kenngröße dient auch dazu, um den notwendigen Datensicherungszyklus daraus abzuleiten. » | verified |
| OPS.1.1.3 asks that patches be assessed and prioritised promptly, and that a patch left out be documented; it has no scan, no disclosure and no deadline | OPS.1.1.3.A15 « Regelmäßige Aktualisierung von IT-Systemen und Software (B) »; the whole chapter | « Basierend auf dem Konzept für das Patch- und Änderungsmanagement MÜSSEN Patches zeitnah nach Veröffentlichung bewertet und entsprechend priorisiert werden. »; « Wenn ein Patch nicht eingespielt wird, MÜSSEN die Entscheidung und die Gründe dafür dokumentiert werden. »; « Scan », « Offenlegung », « Disclosure » and « Frist » appear 0 times in the chapter | verified (count) |
| The vulnerability inventory, with the date by which an update is installed, and the tests are Standard requirements of OPS.1.1.1; automated tests and penetration tests are for increased protection | OPS.1.1.1.A10 « Führen eines Schwachstelleninventars (S) », A20 « Prüfen auf Schwachstellen (S) », A22 « Automatisierte Tests auf Schwachstellen (H) », A23 « Durchführung von Penetrationstests (H) » | « Mindestens SOLLTE spezifiziert werden, • bis wann ein verfügbares Update, in dem die Schwachstelle behoben ist, zu installieren ist »; « Die IT-Komponenten SOLLTEN regelmäßig und anlassbezogen auf Schwachstellen getestet werden. » | verified |
| Neither Baustein asks for coordinated disclosure | OPS.1.1.3 and OPS.1.1.1; the whole Kompendium | « Offenlegung » and « Disclosure » appear 0 times in either chapter; the nine times the Kompendium says « Offenlegung », it describes a threat (the elementary threat G 0.19 and the threat sections of Bausteine) | verified (count) |
| The check of new staff, the CV included, is Standard; the additional security clearance, in high-security areas, is for increased protection | ORP.2.A7 « Überprüfung der Vertrauenswürdigkeit von Mitarbeitenden (S) »; ORP.2.A13 « Sicherheitsüberprüfung (H) » | « Neue Mitarbeitende SOLLTEN auf ihre Vertrauenswürdigkeit hin überprüft werden, bevor sie eingestellt werden. »; « Insbesondere SOLLTE sorgfältig geprüft werden, ob der vorgelegte Lebenslauf korrekt, plausibel und vollständig ist. »; « Im Hochsicherheitsbereich SOLLTE eine zusätzliche Sicherheitsüberprüfung zusätzlich zur grundlegenden Überprüfung der Vertrauenswürdigkeit von Mitarbeitenden durchgeführt werden. » | verified |
| ORP.3 sets no training cycle; the programme starts from a target-group analysis | ORP.3, the whole chapter; ORP.3.A4 (S) | « jährlich », « monatlich », « Turnus », « Intervall » and « mindestens » appear 0 times in the chapter, « regelmäßig » twice; « Dazu SOLLTE eine Zielgruppenanalyse durchgeführt werden. » | verified (count) |
| The cryptographic concept itself is a Standard requirement; the methods are checked at least once a year against the Krypto-Kataster | CON.1.A10 « Erstellung eines Kryptokonzepts (S) »; CON.1.A15 « Reaktion auf praktische Schwächung eines Kryptoverfahrens (S) » | « Die Institution SOLLTE mindestens jährlich anhand des Krypto-Katasters überprüfen, ob die eingesetzten kryptografischen Verfahren und die zugehörigen Parameter noch ausreichend sicher sind und keine bekannten Schwachstellen aufweisen. » | verified |
| Outsourcing: the risk view, the suitability with its conflicts of interest, and the contract's minimum are Basis; encryption at the provider and the vetting of its staff are for increased protection | OPS.2.3.A2, A3, A4 (B); A23 « Einsatz von Verschlüsselungen (H) »; A24 « Sicherheits- und Eignungsüberprüfung von Mitarbeitenden (H) » | « Es MUSS geprüft werden, ob potenzielle Interessenkonflikte vorliegen. »; « Diese Grundanforderungen MÜSSEN Aspekte der Informationssicherheit, einen Zustimmungsvorbehalt bei Weiterverlagerungen sowie ein Recht auf Prüfung, Revision und Audit beinhalten. »; « Mit externen Anbietenden von Outsourcing SOLLTE vertraglich vereinbart werden, dass die Vertrauenswürdigkeit des eingesetzten Personals geeignet überprüft wird. » | verified |
| The Edition 2023 has no OPS.2.3.A22 | OPS.2.3, the whole text | A21 is followed by A23; « OPS.2.3.A22 » appears 0 times, not even as « ENTFALLEN » | verified (count) |
| Incident notification takes the authorities' reporting duties into account, at Basis level | DER.2.1.A4 « Benachrichtigung betroffener Stellen bei Sicherheitsvorfällen (B) » | « Ebenso MÜSSEN die Meldepflichten für Behörden und regulierte Branchen berücksichtigt werden. » | verified |

### What was wrong, and what changed

| Prompt | Before | Now |
|---|---|---|
| `information_security_policy` | « Erstelle eine umfassende Informationssicherheitsleitlinie (ISMS-Leitlinie) gemäß Baustein ISMS.1 … Behandle die Methodik der Risikoanalyse, die Sicherheitsziele, … »: the risk method as content of the Leitlinie | the contents ISMS.1.A3 lists; A1 to A4 Basis, A10 and A11 Standard; the risk method belongs to the security concept (A10), to which the Leitlinie may refer |
| `vulnerability_management` | « …gemäß Baustein OPS.1.1.3 «Patch- und Änderungsmanagement» (BSI). Umfasse Scan-Zyklen, das Patchmanagement, die koordinierte Offenlegung von Schwachstellen und die Behebungsfristen. »: three things OPS.1.1.3 does not contain, under its name | OPS.1.1.3 (A1, A2, A3 and A15 Basis, with A15's two MUSS sentences) and OPS.1.1.1 (A10 and A20 Standard, A22 and A23 for increased protection); « Die Fristen und die Prüfzyklen legt die Institution fest. »; coordinated disclosure is « keine Anforderung dieser Bausteine » |
| `asset_management` | « …auf Grundlage der Strukturanalyse gemäß Baustein ISMS.1 «Sicherheitsmanagement» und dem BSI-Standard 200-2 »: a Strukturanalyse that ISMS.1 does not contain | the 200-2's § 8.1, § 8.2.1 and § 5.1; ISMS.1.A10 (Standard) as the concept the Strukturanalyse prepares; disposal under CON.6.A1 and A2 (Basis) |
| `backup_disaster_recovery` | « …gemäß Baustein CON.3 … Umfasse Sicherungspläne, Aufbewahrungsfristen, Wiederanlaufzeit (RTO), Wiederherstellungspunkt (RPO) und Testverfahren. »: an RTO under CON.3's name | CON.3's levels (A1, A2, A4, A5, A12, A14, A15 Basis; A6 Standard; A13 for increased protection); « Eine Wiederanlaufzeit (Recovery Time Objective, RTO) nennt der Baustein CON.3 nicht. »; RTO and RPO taken from business continuity, as the 200-4 derives them |
| `training_plan` | « Behandle … Schulungszyklen … » under ORP.3, with no level | A1 and A3 Basis; A4, A6, A7 and A8 Standard; A9 for increased protection; « Einen festen Turnus für Schulungen legt der Baustein nicht fest » |
| `hr_security` | the check before hiring and the awareness requirements under ORP.2, with no level | A1 to A5, A14 and A15 Basis; A7 Standard; A13 for increased protection; awareness under ORP.3 |
| `incident_response_plan`, `supply_chain_security`, `access_control`, `cryptography_encryption`, `third_party_risk_template`, `board_briefing_deck` | the Baustein's name, with no level | the level of every requirement they rely on, and the Kompendium's words where they paraphrase one (DER.2.1.A4; OPS.2.3.A3, A4, A23, A24; CON.1.A4, A15; ORP.4.A2, A3; ISMS.1.A1, A12) |
| the German citation rule | no level | what each level means, in the Kompendium's words; « Nenne die Stufe einer Anforderung nur, wenn dieser Prompt sie angibt, und stelle keine Anforderung bei erhöhtem Schutzbedarf als Basis- oder Standard-Anforderung dar. » |

**The guard.** `de-prompts-follow-the-bsi.test.ts` cuts each German template
into clauses. In a clause that names exactly one level, every requirement id
must have that level in the heading the archive holds (105 ids in 14
templates), and every id a template cites must get its level in that template;
DER.4.A1 and A2 are the exception, because the continuity plan states their
level before a colon and its own test pins that sentence. The test also checks
that the nine heading lists are complete (OPS.2.3.A22 aside), the quotes above,
and the two anchors. Thirteen changes were planted one at a time: the twelve
defects among them turned it red (a level changed in a prompt or in the
archive, a cited id left without its level, a heading dropped from the archive,
each old anchor put back, the level rule removed); a one-word rename in the
rule's opening clause, which keeps its meaning, did not.



### Not done

- Whether German documents should be written for one Absicherung of the 200-2
  (Basis-, Kern- or Standard-Absicherung) is still a product decision.
- For OPS.1.1.1 and CON.6, only the cited headings are archived.

## The IT-Grundschutz tree names its Schichten and Bausteine in the BSI's German, the only authoritative text (read 2026-11-21)

<!-- meta: theme=framework; type=i18n,test-pinned; date=2026-11-21; surfaces=data,ui,prompt,marketing,test; guard=packages/regulatory-data/test/it-grundschutz-titles-follow-the-bsi.test.ts -->

**What was wrong.** The assessment tree of an organisation on IT-Grundschutz
(`getFrameworkNativeStructure("it-grundschutz")`, built in
`packages/regulatory-data/src/nis2-mappings/loader.ts`) named every Schicht
and Baustein by the YAML's English first (`name_en ?? name_de`,
`label_en ?? label_de`). The German assessment screens therefore read
« Security management ». Since the generated documents receive the
organisation's assessment (E1, #1370), a German document's prompt also listed
« Security management (ISMS.1) » under instructions that write « Baustein
ISMS.1 «Sicherheitsmanagement» ». A test pinned the English (the ISMS title
had to contain « security », `framework-native-structure.test.ts`). The
mapping view of the Schichten (`buildItGrundschutzMappingView`) took
`label_en` too: the table of the German country page (/de/eu/germany) listed
« Security Management », « Organisation and Personnel », « Industrial IT
(OT/ICS) », and the objectives of the national citations
(`apps/core-api/src/lib/national-citations.ts`) carried the same English. The
multi-framework view took German as the row label, with our English beside
it.

| Fact | Source | Verbatim | Status |
|---|---|---|---|
| The BSI's English Kompendium is the 2022 edition, published as drafts | BSI, IT-Grundschutz page in English | "This is the English version of the Compendium 2022." "English versions are published only as drafts and may contain errors or differences to the German versions." | ✅ verified 2026-11-21 |
| Only the German version is a basis for certification | same page | "Thus, only the German version can be used as a basis for certification." | ✅ verified 2026-11-21 |
| The 111 `name_de` of `it-grundschutz.yaml` are the Edition 2023's Baustein names | IT-Grundschutz-Kompendium, Edition 2023 (PDF, sha256 `bf710b4e3cccf5792f71782b10ff014a39a49a04a6bcfa559e8210815e9a1050`) | each found as the heading « id name »; CON.11.1 « Geheimschutz VS-NUR FÜR DEN DIENSTGEBRAUCH (VS-NfD) » runs over a line break | ✅ verified 2026-11-21 |
| The 10 `label_de` are its Schichten | same PDF | « Sicherheitsmanagement », « Organisation und Personal », « Konzepte und Vorgehensweisen », « Betrieb », « Detektion und Reaktion », « Anwendungen », « IT-Systeme », « Industrielle IT », « Netze und Kommunikation », « Infrastruktur » | ✅ verified 2026-11-21 |

Sources, retrieved 2026-11-21:
- https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/it-grundschutz_node.html
- https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/IT-GS-Kompendium/IT_Grundschutz_Kompendium_Edition2023.pdf
  (read from a local copy kept outside the repository)

**What changed.** The tree takes `name_de` and `label_de`, and carries no
English edition (`titleI18n`). Under the rule of `native-node-i18n.ts`, a
reader in English, as in any language the BSI did not publish for the
Edition 2023, gets the German, never our English. The mapping view names each
Schicht by its `label_de` as well, so the country page and the national
citations follow; its row no longer carries a second title (`titleLocal`),
which nothing read. The groups of the maturity steering card
(`getFrameworkGroups`) take `label_de` too, with our English kept in
`labelLocal`, which no screen prints. The YAML keeps `name_en` and `label_en`. Two of the
latter are our own wording, not the BSI's (« Industrial IT (OT/ICS) »,
« Infrastructure (Physical) »).

The BSI's English Compendium 2022 is not taken as an English edition of the
tree: it is another edition than the tree's (2023), and the BSI calls it a
draft that may contain errors.

### Not done

- A remediation task generated before this change keeps the English name it
  was written with: `remediation-generator.ts` stores the leaf title in the
  task. Rewriting those rows is a data write, the founder's to decide.
- The multi-framework view still prints our English beside the German: a
  secondary line under each title, a tooltip labelled « English », its search
  and its export (`itGrundschutzName.en`, `derive-view.ts`). A reader can
  take that English for the BSI's. To remove or to label as our translation,
  in a separate change.

## Defect: the German pages ran the registration clock from the entry into force, gave the act a title it does not carry, and made the BSI's count of new entities a total (found and fixed 2026-11-20)

<!-- meta: theme=registration,statute,scoping; type=deadline-model,wrong-citation,overclaim,surface-inconsistency,test-pinned,status-error; date=2026-11-20; surfaces=marketing,test,docs; guard=apps/web/test/de-act-title-registration-and-count.test.ts,apps/web/test/de-registration-deadline-rolling.test.ts -->

Found while rewriting the em dashes of the German pages (#1337): each sentence
around a dash was read against § 33 BSIG, the act's first page and the BSI's
page, and each fact was then looked for on every surface, in every language.
On the web, the German pages, the German fiche, the English page on Germany
and the English fines page carry them.

| Surface | It said | The text | Now |
|---|---|---|---|
| `/de/bsi-registrierung` (description, answer, lead), `/de/nis2-pflichten`, the fiche's timeline (`lib/countries/germany.ts`), the English timeline (`/en/eu/germany`) | « innerhalb von drei Monaten nach Inkrafttreten registrieren (Frist: 6. März 2026) », « Innerhalb von drei Monaten nach Inkrafttreten (§ 33 BSIG) », « Registrierungsfrist beim BSI — drei Monate nach Inkrafttreten (§ 33 BSIG) », « three months after entry into force (§ 33 BSIG) » | § 33 Abs. 1 BSIG: « spätestens drei Monate, nachdem sie erstmals oder erneut als eine der vorgenannten Einrichtungen gelten ». Three months after the entry into force is 6 March 2026, the date of the entities already in scope on 6 December 2025 and of no one else (section on the rolling deadline, above) | the rule in the words of § 33 Abs. 1, and 6 March 2026 as the date of that cohort |
| The answer to « Bis wann muss ich mich beim BSI registrieren? » on `/de/faq`, `/de/wesentliche-wichtige-einrichtungen`, the landing `/de` and the fiche | « Bis zum 6. März 2026 (drei Monate nach Inkrafttreten, § 33 BSIG) für alle bereits am 6.12.2025 betroffenen Einrichtungen. » The cohort was named; an entity that came into scope later found no answer | the same | the answer leads with the rule, then gives the cohort's date |
| The landing's alert | « Die Registrierungsfrist beim BSI war der 6. März 2026 (§ 33 BSIG) » | the same | the rule of § 33 Abs. 1, then « Für die am 6. Dezember 2025 bereits betroffenen Einrichtungen war das der 6. März 2026 » |
| The landing's alert title; the kicker, title and closing words of its registration section; an example on `/de/wesentliche-wichtige-einrichtungen` | « NIS2UmsuCG in Kraft seit 6.12.2025; BSI-Registrierungsfrist (6.3.2026) verstrichen »; « § 33 BSIG · Frist 6. März 2026 verstrichen » over « BSI-Registrierung nachholen: Jede Woche zählt »; « hilft, die verstrichene BSI-Registrierung nachzuholen »; « Registrierungspflicht bis 6.3.2026 ». The sentences below named the cohort, the lines a reader scans first did not: an entity that came into scope later read that it was late | § 33 Abs. 1 BSIG, above | « BSI-Registrierung binnen drei Monaten ab Ihrem Stichtag », then the rule and the cohort's date; « § 33 BSIG · drei Monate ab Ihrem Stichtag » over « Noch nicht beim BSI registriert? Jede Woche zählt », the rule in the section's first sentence; « hilft bei der BSI-Registrierung, auch wenn sie verspätet erfolgt »; « Registrierung beim BSI spätestens drei Monate, nachdem es erstmals oder erneut betroffen ist (§ 33 Abs. 1) » |
| `/de/nis2-checkliste`, an answer | « diese Frist ist verstrichen und umgehend nachzuholen »: a deadline cannot be made up, a registration can | none, a matter of wording | « diese Frist ist verstrichen, eine verspätete Registrierung ist umgehend nachzuholen » |
| `/de/faq`, `/de/wesentliche-wichtige-einrichtungen`, the landing (an answer and the alert), the fiche (its law field and an answer), the English page (its law field, which its description, its hero and `llms.txt` print, its overview and an answer) | « NIS-2-Umsetzungs- und Cybersicherheitsstärkungsgesetz (NIS2UmsuCG) », in English « NIS2-Umsetzungs- und Cybersicherheitsstaerkungsgesetz » | BGBl. 2025 I Nr. 301, first page: « Gesetz zur Umsetzung der NIS-2-Richtlinie und zur Regelung wesentlicher Grundzüge des Informationssicherheitsmanagements in der Bundesverwaltung vom 2. Dezember 2025 ». Its 68 pages hold no « Cybersicherheitsstärkung » (section of 2026-11-17 on the mapping's account of the act) | the act's title, and NIS2UmsuCG as the name it usually goes by |
| `docs/research/authority-export-formats.md` | the same title, « in force March 2025 », after `packages/regulatory-data/src/countries.ts` | Artikel 30: « Dieses Gesetz tritt am Tag nach der Verkündung in Kraft. » Promulgated on 5 December 2025, in force on 6 December 2025 | the title, the gazette and the date |
| « Bin ich von NIS 2 betroffen? » on `/de/faq` and the landing (« Insgesamt rund 29.500 Einrichtungen »), the KRITIS answer on `/de/faq`, `/de/nis2-pflichten`, `/de/wesentliche-wichtige-einrichtungen`, the landing and the fiche (« NIS 2 weitet den Kreis auf rund 29.500 Einrichtungen aus »), the lead of `/de/wesentliche-wichtige-einrichtungen`, the English page (« expands scope from ~5,000 KRITIS operators to an estimated 30,000+ in-scope companies », « NIS2 widens coverage to roughly 30,000 entities ») | the BSI's figure as the total of the entities in scope, set against a count of KRITIS operators | the BSI's page « NIS-2-Pflichten », read on 2026-11-20: « Für ca. 29.500 nach der NIS-2-Richtlinie "besonders wichtige" und "wichtige" Einrichtungen ergeben sich erstmals gesetzliche Pflichten. » These are the entities with duties for the first time, not all the entities in scope. No source on file gives « ~5,000 KRITIS operators » | the BSI's figure as the BSI gives it, attributed to it; no count of KRITIS operators; « KRITIS-Betreiber gelten als besonders wichtige Einrichtungen (§ 28 Abs. 1 Nr. 1 BSIG) » |
| The sector card on manufacturing, in the fiche and on the English page | « Der Großteil der rund 29.500 neu erfassten Einrichtungen sind mittelständische Hersteller », « The bulk of the new ~30,000 in-scope entities are medium-sized manufacturers » | no source gives that share. Anlage 2 BSIG lists, among others, « Produktion, Herstellung und Handel mit chemischen Stoffen » (Nr. 3), food businesses « im Großhandel sowie in der industriellen Produktion und Verarbeitung » (Nr. 4.1.1), « Maschinenbau » (Nr. 5.4) and « Herstellung von Kraftwagen und Kraftwagenteilen » (Nr. 5.5) | what Anlage 2 lists, then the size rule the card already gave |
| The English page's overview | « Unlike France or Italy, Germany included no general transitional period: obligations bind from the day the law took effect » | France has no act in force (`countries-seo.ts`: `in_progress`); duties under § 32 Abs. 1, §§ 33 and 34 and § 39 start later (section of 2026-11-17 on the mapping's account of the act) | no comparison; « the duties of § 30 bind from the day the act took effect » |
| The English fines page (`/en/nis2-fines`, card on Germany) and a key fact of the English page, reported by the other session | « There is no transitional grace period: obligations apply from entry into force, with an estimated ~29,500 entities now in scope »; « NIS2 obligations bind from the entry into force of the NIS2UmsuCG » | as in the two rows above | « no general transitional period: the duties of § 30 BSIG apply from entry into force », then the BSI's figure as the BSI gives it |
| The four German answers on the act and the fiche's law field; the lead of `/de/wesentliche-wichtige-einrichtungen`; the English page's overview and its answer; the English fines page | « Artikel 1 erlässt das BSI-Gesetz neu (BSIG 2025) », « erlässt das BSIG 2025 neu »; « erlässt das BSI-Gesetz neu »; « fully re-enacts the BSI Act (BSIG 2025) », « pre-2025 paragraph citations (§ 8a, § 8b, § 32, § 64) are now obsolete »; « re-enacts the BSIG ». Read as a new edition of the act of 2009 | Artikel 1 is the « Gesetz über das Bundesamt für Sicherheit in der Informationstechnik und über die Sicherheit in der Informationstechnik von Einrichtungen (BSI-Gesetz – BSIG) »; Artikel 29: « Das BSI-Gesetz vom 14. August 2009 […] tritt am Tag nach der Verkündung dieses Gesetzes außer Kraft. » § 32 (Meldepflichten) and § 64 are paragraphs of the new act (`de-bsig-2025-inhalt.txt`) | « Sein Artikel 1 ist das neue BSI-Gesetz (BSIG 2025), sein Artikel 29 setzt das BSI-Gesetz von 2009 außer Kraft »; « ersetzt das BSI-Gesetz von 2009 durch ein neues (BSIG 2025) »; « its Article 1 enacts a new BSI Act (BSIG 2025), and its Article 29 repeals the BSI Act of 2009 », with § 8a and § 8b as the old act's citations; « replaces the BSI Act of 2009 with a new one, the BSIG 2025 » |
| The landing's alert, and the file's comments | « zu diesem Stichtag hatten sich laut BSI erst rund 11.500 von 29.500 Einrichtungen registriert; die Mehrheit ist damit säumig ». A comment gave the 11.500 to the BSI's « NIS-2 in Zahlen » and to trade reports; the file's header called 6 March 2026 a hard deadline for every entity | the BSI's page « NIS-2 in Zahlen », read on 2026-11-20, gives no count at 6 March 2026: « Bis zum 30.09.2026 haben sich dort insgesamt 20.141 Einrichtungen nach NIS-2 registriert. » Among them, « von den 6.837 bwE sind 1.447 KRITIS », operators regulated before, while the BSI's 29,500 count only the entities with duties for the first time: the two figures count different entities | « Bis zum 30. September 2026 hatten sich laut BSI insgesamt 20.141 Einrichtungen im BSI-Portal nach NIS-2 registriert. », set against no other figure; the header gives the rule of § 33 Abs. 1 |
| The fiche's label of the BSI's page | « BSI: NIS-2-Pflichten (§ 30, Registrierung, Meldungen, ~29.500 Einrichtungen) » | the BSI's sentence on the count, above | « ~29.500 erstmals verpflichtete Einrichtungen » |

- **The July guard** (`de-registration-deadline-rolling.test.ts`) read a bare
  « Frist 6. März 2026 » line by line and accepted « drei Monate » alone as
  its qualifier, so the registration page's description passed with
  « innerhalb von drei Monaten nach Inkrafttreten registrieren (Frist: 6. März
  2026) », which states the wrong rule. « Drei Monate » no longer qualifies a
  date by itself.
- **A phone test** (`apps/web/test/public-pages-fit-phones.test.tsx`)
  pinned the drafts' title, with its soft hyphen, in the landing's alert,
  and found the alert by the file's header comment, so it read most of the
  file. It now finds the element, and pins `wrap-anywhere` and the act's
  short name: four mutations, three caught and the control green. The
  nightly `tests/e2e/phone-layout.spec.ts` still measures `/de` at phone
  widths.
- **The guard** `apps/web/test/de-act-title-registration-and-count.test.ts`
  first checks the texts on file: the act's first page and its title, § 33,
  the BSI's two sentences. It then reads the code of every web source file,
  comments blanked, and every string of the English page on Germany: no
  surface gives the drafts' title, in either spelling or with its soft hyphen;
  a title given is given whole; three months after the entry into force is
  said only with the cohort it fits; 6 March 2026, in words or in figures,
  only for that cohort or beside the rule of § 33 Abs. 1; a deadline said to
  have passed, or a registration to catch up, only of that cohort or of a
  late registration; the five answers to « Bis wann » lead with the rule of § 33 Abs. 1;
  no German surface makes the BSI's figure a total or adds a count of KRITIS
  operators, and no web page gives that figure as anything but the entities
  with duties for the first time, sets a count against it or says most
  entities are late; the landing gives the registrations as the BSI counts
  them, at the BSI's date; a sentence on Germany
  that says its duties bind from the entry into force names § 30; no web
  page says the act re-enacts the BSI Act, and Artikel 1 and Artikel 29 are
  checked as stored; the English page compares Germany with no country
  whose act is not in force.
  The first mutation run found a hole in the guard itself: its sentence
  splitter cut « 6. März 2026 » after « 6. », so the date test had read no
  German date, and the landing's alert passed without its cohort. A German
  date is now read whole. The landing, rendered in Chromium after the fourth commit, showed two more: the date test let « verstrichen » qualify the date by itself, as the July guard did, and it read no date written in figures, so the alert's title « BSI-Registrierungsfrist (6.3.2026) verstrichen » passed both guards. Forty-six mutations in all, run one at a time with each file restored by md5: once the splitter was fixed, the guards caught 39 of 39, and the 7 controls stayed green (the cohort sentence that also says three months after the entry into force, another act whose name ends in -stärkungsgesetz, a count of inhabitants, an entity that re-enters the scope, a late registration called « säumig » with no majority, the cohort's date in figures, a passed deadline said of the cohort).
- **Sources read:** BGBl. 2025 I Nr. 301 as stored
  (`docs/research/eur-lex/de-nis2umsucg-2025-inhaltsuebersicht.txt` and
  `-art-30.txt`); §§ 28 and 33 and Anlage 2 of the BSIG as stored
  (`de-bsig-2025-par-28.txt`, `de-bsig-2025-par-33.txt`,
  `de-bsig-2025-anlage-2.txt`); the BSI's page « NIS-2-Pflichten », fetched on
  2026-11-20
  (https://www.bsi.bund.de/DE/Themen/Regulierte-Wirtschaft/NIS-2-regulierte-Unternehmen/NIS-2-Pflichten/nis-2-pflichten_node.html),
  whose two sentences on the count and on registration are stored as
  `docs/research/eur-lex/de-bsi-nis-2-pflichten-2026-11-20-excerpt.txt`;
  the BSI's page « NIS-2 in Zahlen », fetched on 2026-11-20
  (https://www.bsi.bund.de/DE/Themen/Regulierte-Wirtschaft/NIS-2-regulierte-Unternehmen/NIS-2-in-Zahlen/nis-2-in-zahlen.html),
  whose sentences on the registrations are stored as
  `docs/research/eur-lex/de-bsi-nis-2-in-zahlen-2026-11-20-excerpt.txt`; it
  announces its next update for 31 January 2027; § 65 Abs. 2 Nr. 6 and
  Abs. 5 Satz 1 Nr. 5 BSIG as stored (`de-bsig-2025-par-65.txt`), for the
  fine of up to 500.000 € the alert gives for a late registration.
- **Also checked:** the fiche's provenance note gives the government draft's
  « rund 29.850 betroffene Einrichtungen » and « jährlicher Erfüllungsaufwand
  ~2,3 Mrd. € ». The bill as introduced, BT-Drucksache 21/1501 of
  8 September 2025 (read on 2026-11-20 in the Bundestag's copy,
  https://dserver.bundestag.de/btd/21/015/2101501.pdf), says « Für die
  Wirtschaft erhöht sich der jährliche Erfüllungsaufwand um rund 2,3
  Milliarden Euro » (E.2) and counts « rund 29 850 Einrichtungen », of which
  « 25 157 (= 29 850 - 4 693) » new companies with a reporting duty. The
  draft's 29,850 are all the entities it expects in scope, the BSI's 29,500
  the entities with duties for the first time: the two sources differ, and
  the fiche gives each in its own words.



## The German prompts named the four BSI-Standards by number only, and Mistral gave the 200-4 titles of its own (found and fixed 2026-11-22)

<!-- meta: theme=framework,documents; type=fabrication; date=2026-11-22; surfaces=prompt; guard=apps/ai-service/test/de-prompts-follow-the-bsi.test.ts -->

**Why.** On 2026-11-22 the German documents Mistral writes were read as an
auditor reads them, generated through the production route for an invented
manufacturer classified as an important entity. Two documents of the same
organisation gave the BSI-Standard 200-4 two different titles, neither of them
its own: « BSI-Standard 200-4 — Auditierung und Revision im ISMS » in the
incident plan, « BSI-Standard 200-4: Krisenmanagement » in the policy, which
also gave the 200-3 the BSI page's label « Risikomanagement » where the
document itself is « Risikoanalyse auf der Basis von IT-Grundschutz ». The
preamble, the framing and the citation rule of the German prompts named the
four standards by number only; three templates gave a title to the standard
they rely on, the incident plan and the policy gave none.

**Sources**, the archives of the section of 2026-11-19 above:

| Standard | Title | Where |
|---|---|---|
| 200-1 | « Managementsysteme für Informationssicherheit » | the BSI's standards page (`de-bsi-grundschutz-plus-plus-2026-11-19.txt`: « BSI-Standard 200-1: Managementsysteme für Informationssicherheit ») and the Kompendium, ISMS.1, 1.3 (« BSI-Standards 200-1 „Managementsysteme für Informationssicherheit“ und 200-2 ») |
| 200-2 | « IT-Grundschutz-Methodik » | its title, `de-bsi-standard-200-2-excerpt.txt` |
| 200-3 | « Risikoanalyse auf der Basis von IT-Grundschutz » | its title, `de-bsi-standard-200-3-2017-excerpt.txt` |
| 200-4 | « Business Continuity Management » | its title page, `de-bsi-standard-200-4-excerpt.txt` |

### What changed

The German preamble names the four standards with these titles
(`BSI_STANDARD_TITLES` in `apps/ai-service/src/lib/native-doc-prompts.ts`), and
the citation rule adds « Nenne einen BSI-Standard mit dem Titel, den ihm dieser
Prompt gibt. »

**Measured** through the production route with Mistral, cases DE-irp and DE-isp
of `tools/golden-set/quality.mts`: before, the two titles above for the 200-4
and « Risikomanagement » for the 200-3; after, the fourteen mentions that give
a standard a title, in the two documents, each give its own.

### Guard

`apps/ai-service/test/de-prompts-follow-the-bsi.test.ts` reads each title in
its archive, checks that the preamble gives each standard its title, and that
every « 200-n «…» » in any German prompt is that standard's title. A mutation
(the 200-4 renamed « Krisenmanagement ») failed it.

### Left open

`frameworks/it-grundschutz.yaml` gives the 200-4 the title_de « Business
Continuity Management (BCM) »; no code reads that field (2026-11-22).

## Defect: the KRITIS deviation said §§ 8a and 8b had « migrated » to §§ 30, 31 and 39; the government's memorandum continues § 8a in § 39 and § 8b in § 40 (fixed 2026-12-03)

<!-- meta: theme=statute; type=law-misread; date=2026-12-03; surfaces=data,ui,mcp,doc-gen; guard=packages/regulatory-data/test/de-bsig-predecessors.test.ts,apps/web/test/de-old-bsig-citations.test.ts -->

- **Why:** Artikel 1 NIS2UmsuCG enacts a new BSI Act, and Artikel 29 repeals
  the act of 14 August 2009 from 6 December 2025
  (`docs/research/eur-lex/de-nis2umsucg-2025-art-29.txt`). The deviation
  `de-kritis-stacking` said « Pre-NIS2UmsuCG § 8a/§ 8b BSIG paragraphs have
  been migrated: § 30 (general risk management, all entities) + § 31
  (KRITIS-specific additions) + § 39 (KRITIS Nachweispflichten) ». The
  government's explanatory memorandum continues § 8a in § 39 (its Absatz 2 in
  § 30 Abs. 9) and § 8b in § 40, the national liaison office and central
  reporting point. The comment at the head of `nis2-mappings/countries/de.yaml`
  said the former §§ 8a and 8b were « refondues dans § 30/§ 31 ».
- **Already fixed on main, by #1357 (2026-11-22):** the deviation
  `de-bsig-renumbering`, which gave § 32, § 38 and § 64, paragraphs of the new
  act, as « typical examples » of the old one; the national requirement on
  critical installations, which opened with « KRITIS obligations no longer live
  in the BSIG » (it now keeps §§ 31 and 39 BSIG, registration under § 8 of the
  KRITIS-Dachgesetz through § 33 Abs. 2, and § 66 BSIG); and the English page
  for Germany, which now lists « (§ 8a, § 8b) ». Found again on 2026-11-20 by a
  session that ended before merging (#1367); #1454 carries only what was still
  wrong.
- **Now:**
  - `de-kritis-stacking` names the memorandum's pairs: § 39 continues the
    former § 8a, whose Absatz 2 continues in § 30 Abs. 9, and § 40 the former
    § 8b.
  - the comment at the head of `de.yaml` gives the same pairs.
  - two deviations (§ 61, § 65) lose notes about our own record (« Citation
    updated from old § 32 BSIG … », « … from old § 64 BSIG … »).
- **Source:** Deutscher Bundestag, Drucksache 21/1501 (Gesetzentwurf der
  Bundesregierung, 08.09.2025), Begründung zu Artikel 1,
  https://dserver.bundestag.de/btd/21/015/2101501.pdf, 194 pages, sha256
  `8c5915afbee24ade60b928d998007c02c7830196ce580699fe0ef6524cbafbeb`,
  retrieved 2026-11-20, read with `pdftotext -layout`. The passages are in
  `docs/research/eur-lex/de-drs-21-1501-begruendung-vorgaenger.txt` with their
  printed page (147 to 172). § 39 BSIG 2025: `de-bsig-2025-par-39.txt`.
- **Guard:** `packages/regulatory-data/test/de-bsig-predecessors.test.ts` reads
  the memorandum on file. In the German data it accepts only the « § X
  continues the former § Y » pairs the memorandum holds, in each language, and
  only former paragraphs it names. The KRITIS deviation must give § 39 → § 8a
  and § 40 → § 8b. The renumbering deviation must give no paragraph of the new
  act as an example of the old. The KRITIS requirement must keep §§ 31 and 39,
  § 33 Abs. 2 BSIG and the KRITIS-Dachgesetz in every language. Restoring the
  « migrated » sentence turns two tests red.
  `apps/web/test/de-old-bsig-citations.test.ts` reads every list of the old
  act's paragraphs in `apps/web/src` and accepts only paragraphs the memorandum
  names as former.

### Not done

- The act of 2009 itself (BGBl. I S. 2821, last amended in 2021) is not on
  file: the pairs rest on the memorandum, and for § 8a Absatz 3 also on § 39
  Abs. 3 of the new act.
