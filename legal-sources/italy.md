# Italy — legal sources (verified)

## DLgs 138/2024 (decreto NIS) + Misure ACN

<!-- meta: theme=statute,framework; type=reference; date=2026-07-15; surfaces=data,docs; guard=none -->

- **Statute:** Decreto Legislativo 4 settembre 2024, n. 138 ("decreto NIS"),
  trasposizione della Direttiva (UE) 2022/2555 (NIS2). Autorità nazionale
  competente: **Agenzia per la Cybersicurezza Nazionale (ACN)**.
- **Official title** (Gazzetta Ufficiale, Serie generale n. 230 of 01/10/2024,
  24G00155; the issue is on file at `docs/research/eur-lex/it-dlgs-138-2024.txt`,
  lines 87-92 and 321-325, re-read 2026-11-20): « Recepimento della direttiva (UE)
  2022/2555, relativa a misure per un livello comune elevato di cibersicurezza
  nell’Unione, recante modifica del regolamento (UE) n. 910/2014 e della
  direttiva (UE) 2018/1972 e che abroga la direttiva (UE) 2016/1148 ». The
  annexes of the same issue are printed under another heading, the draft's:
  « SCHEMA DI DECRETO LEGISLATIVO DI RECEPIMENTO DELLA NIS2 », then « Attuazione
  della direttiva (UE) 2022/2555, relativa a misure per un livello comune
  elevato di sicurezza informatica nell'Unione » (lines 3132-3134, again at
  3311, 3395 and 3431). That heading is not the decree's title (defect of
  2026-11-20, at the end of this record).

## Determinazione ACN n. 379907/2025 — «specifiche di base»

<!-- meta: theme=framework; type=reference; date=2026-07-15; surfaces=data; guard=none -->

The Italian native control catalog (`misure-acn.yaml` → `objectives:`) is the
**misure di sicurezza di base** that ACN adopts under art. 31 / art. 40 c. 5 of
the decreto NIS, not a NIS2 crosswalk. They are structured per the **Framework
Nazionale per la Cybersecurity e la Data Protection — edizione 2025** (the
Italian adaptation of NIST CSF 2.0: 6 funzioni GV/ID/PR/DE/RS/RC).

- **Official citation:** Determinazione del Direttore generale dell'ACN
  n. 379907 del 19 dicembre 2025 (data di protocollo; firma digitale e riunione del Tavolo NIS: 18-12-2025; pubblicata 24-12-2025, **applicabile dal
  15 gennaio 2026**), che stabilisce le specifiche di base per gli obblighi degli
  **artt. 23, 24, 25, 29 e 32** del decreto NIS. Abroga e sostituisce la
  precedente n. 164179/2025.
- **Official URLs:**
  - ACN — Modalità e specifiche di base: https://www.acn.gov.it/portale/en/nis/modalita-specifiche-base
  - Allegato 1 (soggetti **importanti**), XLSX: https://www.acn.gov.it/portale/documents/d/guest/modalita-e-specifiche-di-base-nis-soggetti-importanti
  - Allegato 2 (soggetti **essenziali**), XLSX: https://www.acn.gov.it/portale/documents/d/guest/modalita-e-specifiche-di-base-nis-soggetti-essenziali
  - Determinazione (PDF firmato): https://www.acn.gov.it/portale/documents/d/guest/detacn_obblighi_2511-v3_signed
  - Allegati 1 and 2 as PDF, « parte integrante » of the determination (art. 2); the PDFs carry no signature of their own, the determination does (CAdES, 18-12-2025): https://www.acn.gov.it/portale/documents/d/guest/allegato-1-v2 and https://www.acn.gov.it/portale/documents/d/guest/allegato-2-v2 (Allegati 3 and 4: `allegato-3-v2`, `allegato-4-v2`)
- **Archived copies (provenance):**
  `packages/regulatory-data/src/nis2-mappings/frameworks/sources/misure-acn/{importanti,essenziali}.xlsx`;
  the text of the two PDF Allegati, `docs/research/eur-lex/it-det-acn-379907-2025-allegato-1.txt`
  and `-allegato-2.txt` (`pdftotext -layout`, poppler 24.02.0; PDF sha256
  `260acba9d8f948bb97e977ee71b7dd77cdac93ba2b74d0d42e5da81ceb8f3afb` and
  `c8466e38fe5347bb0a6f612b6f15c9b4dbdb4ee4a8ee56a8652ab0134ac3fb2b`, 13 and 16 pages, retrieved 2026-11-17).
  The determination itself, `docs/research/eur-lex/it-det-acn-379907-2025.txt`:
  `pdftotext -layout` (poppler 24.02.0) of the signed PDF
  `detacn_obblighi_2511-v3_signed` (5 pages, sha256
  `dfb9d02bb11de75bc14f913d768eeece1e4f5ca7ef9d72ff939bf445c3979127`, retrieved
  2026-11-22), identical to the copy archived on 2026-11-17 once trailing
  spaces are set aside (section « Telco operators » below).
- **Retrieved:** 2026-06-05 (official ACN portal); the PDF Allegati 2026-11-17.

### Verified facts

| Fact | Source | Detail | Status |
|---|---|---|---|
| Instrument | Determinazione ACN | n. 379907 del 19-12-2025 (protocollo; firma 18-12) | ✅ |
| Applicability | ACN | applicabile dal 15-01-2026; abroga n. 164179/2025 | ✅ |
| Articoli coperti | Determinazione | artt. 23, 24, 25, 29, 32 DLgs 138/2024 | ✅ |
| **Allegato 2 (essenziali)** | XLSX | **43 misure / 116 requisiti** | ✅ |
| **Allegato 1 (importanti)** | XLSX | **37 misure / 87 requisiti** (subset of essenziali) | ✅ |
| Struttura | XLSX cols | Funzione → Categoria → Codice (misura) → Punto/Requisito | ✅ |
| Function headings (the XLSX « Funzione » column holds the code only) | PDF Allegati 1 and 2 | « 1. GOVERNO (GOVERN) », « 2. IDENTIFICAZIONE (IDENTIFY) », « 3. PROTEZIONE (PROTECT) », « 4. RILEVAMENTO (DETECT) », « 5. RISPOSTA (RESPOND) », « 6. RIPRISTINO (RECOVER) » | ✅ |
| Base tecnica | Determinazione «Visto» | Framework Nazionale Cybersecurity & Data Protection ed. 2025 (NIST CSF 2.0) | ✅ |

### How this maps into the product

- `objectives:` in `misure-acn.yaml` is **generated** from the two XLSX by
  `packages/regulatory-data/scripts/gen-misure-acn-objectives.py` (re-run after
  any annex update; idempotent). Requisito text is the authority's **verbatim
  Italian** — do not hand-edit the generated block.
- Tier maps to the shared `applicable_to` mechanism: **EE** = soggetto
  essenziale, **EI** = soggetto importante. The national gap assessment renders
  this as an arbitrary-depth tree and scores only the leaves (requisiti),
  filtered by the org's entity classification — same engine as ReCyF.
- The 1 requisito whose wording differs between the two annexes (PR.AA-01 punto 3)
  is emitted as two tier-specific leaves (`…-EE` / `…-EI`).

### Backup — misura PR.DS-11 (verified 2026-09-04, MSP-A review round 7)

Verified against the PDF Allegati (Allegato 1 pp. 8, 12; Allegato 2 p. 10; this line said « signed PDFs » until 2026-11-17, but only the determination is signed):

| Fact | Article/Measure | Verbatim | Status |
|---|---|---|---|
| Backup measure sits under **Sicurezza dei dati (PR.DS)**, funzione PROTEZIONE (PROTECT) — NOT under a «Continuità operativa» category (no such measure category exists; continuity plans are ID.IM-04 via ambito h of GV.PO-01) | All. 1 §3.3.3 / All. 2 §3.3.3 | «PR.DS-11: I backup dei dati sono creati, protetti, mantenuti e verificati.» | ✅ |
| Only technology-adjacent base requirement (both annexes): periodic backups per the ID.IM-04 plans + **offline** copies for sistemi rilevanti. **Offsite is NOT a base requirement**; neither are immutability/WORM/air-gap or any named technology | All. 1 PR.DS-11 punto 1 | «…sono effettuati periodicamente i backup dei dati e delle configurazioni e, per almeno i sistemi informativi e di rete rilevanti, sono anche conservate copie di backup offline.» | ✅ |
| The backup POLICY itself is mandated by GV.PO-01 punto 1 lettera **l) «sicurezza dei dati»** (Tabella 1 maps ambito l → PR.DS-01 punti 1-2, PR.DS-02 punto 1, PR.DS-11 punto 1) | All. 1 Appendice Tabella 1 | ambito «l) Sicurezza dei dati.» → «PR.DS-11: punto 1.» | ✅ |
| **Essenziali only** (All. 2 adds requisiti 3-5): physical protection or encryption of backups + **periodic restore tests** for sistemi rilevanti. For **importanti**, restore tests are an internal best practice, not a base requirement | All. 2 PR.DS-11 punti 3-4 | «…è verificata periodicamente l'utilizzabilità dei backup effettuati mediante test di ripristino.» | ✅ |
| Recovery execution is RC.RP-01 (part of the RS.MA-01 incident plan), the only RC measure in Allegato 1 | All. 1 §6.1.1 | «RC.RP-01: La parte del piano di risposta agli incidenti relativa al ripristino viene eseguita una volta avviata dal processo di risposta agli incidenti.» | ✅ |

Consequence for generated documents: cite backup obligations as «Determinazione
ACN 379907/2025, Allegato 1 (soggetti importanti) / Allegato 2 (soggetti
essenziali), misura PR.DS-11 — categoria Sicurezza dei dati (PR.DS)»; frame
3-2-1-1-0, offsite distance, immutability/WORM/air-gap, and (for importanti)
restore-test cadences as internal implementation choices that exceed the base
requirement — same pattern as the MFA risk-based rule.

## Allegati 3–4 — Incidenti significativi di base (IS-1…IS-4)

<!-- meta: theme=incident; type=reference; date=2026-11-21; surfaces=data,prompt; guard=packages/regulatory-data/test/it-incident-significance-is-official.test.ts -->

- **Annexes in force (Det. ACN 379907/2025, art. 2 c. 3; retrieved 2026-11-21 from the ACN page « Modalità e specifiche di base »):**
  - Allegato 3 (soggetti **importanti**): https://www.acn.gov.it/portale/documents/d/guest/allegato-3-v2 (PDF of 19-12-2025, one page, sha256 `d05b0038c68c5565edc22b3f6c9337d13ea81b7872c9487d584c030b80c8a8ca`)
  - Allegato 4 (soggetti **essenziali**): https://www.acn.gov.it/portale/documents/d/guest/allegato-4-v2 (PDF of 19-12-2025, one page, sha256 `0ab43835eda90600cd9331e8526790149e85160fe47244ec45e4f93376c8939c`)
  - Text on file: `docs/research/eur-lex/it-det-acn-379907-2025-allegato-3.txt` and `-allegato-4.txt` (`pdftotext -layout`, poppler 24.02.0).
  - ACN reading guide, « Linee Guida NIS, Specifiche di base, Guida alla lettura », version 2.0.1 of March 2026: https://www.acn.gov.it/portale/documents/d/guest/guida-alla-lettura-specifiche-di-base (26 pages, sha256 `5f901f10b02ef1821fe2c0330d1ea8ed5824379fb03d6c24981177906117aae5`), text on file in `docs/research/eur-lex/it-acn-linee-guida-specifiche-di-base-guida-lettura-v2.0.1.txt`.
- **Superseded:** the annexes of Det. ACN 164179/2025 (PDFs of 14-04-2025), read here on 2026-07-13:
  - Allegato 3 (soggetti **importanti**): https://www.acn.gov.it/portale/documents/d/guest/detacn_nis_specifiche_2025_164179_allegato3
  - Allegato 4 (soggetti **essenziali**): https://www.acn.gov.it/portale/documents/d/guest/detacn_nis_specifiche_2025_164179_allegato4
  - The note recorded here on 2026-07-13 said to re-verify if ACN republished the
    annexes under the 379907 determination. It had: the 379907 annexes are dated
    19-12-2025 and change IS-2 (below). Nothing read them again until 2026-11-21.

### Verified facts

| Fact | Source | Detail | Status |
|---|---|---|---|
| IS are **typologies**, not severity tiers | Allegati 3–4 | one row per evidence type, no gravity ordering | ✅ |
| **Importanti = IS-1..IS-3 only** | Allegato 3 | table has exactly three rows | ✅ |
| **Essenziali = IS-1..IS-4** | Allegato 4 | table has four rows; IS-4 exists ONLY here | ✅ |
| IS-1 | verbatim | «perdita di riservatezza, verso l'esterno, di dati digitali di sua proprietà o sui quali esercita il controllo, anche parziale» | ✅ |
| IS-2 | verbatim | «perdita di integrità, con impatto verso l'esterno, di dati digitali di sua proprietà o sui quali esercita il controllo, anche parziale». Det. 379907 added « digitali »: the 164179 annex read « di dati di sua proprietà » (corrected here and in the product on 2026-11-21) | ✅ |
| IS-3 | verbatim | «violazione dei livelli di servizio attesi dei suoi servizi e/o delle sue attività, sulla base dei livelli di servizio atteso (SL) definiti ai sensi della misura DE.CM-01». Allegato 3 reads « (SL) stabiliti ai sensi », Allegato 4 and the reading guide's common table « (SL) definiti ai sensi », in both determinations; same meaning, the product carries « definiti » | ✅ |
| IS-4 (essenziali only) | verbatim | «accesso, non autorizzato o con abuso dei privilegi concessi, a dati digitali di sua proprietà o sui quali esercita il controllo, anche parziale» (anche sulla base dei parametri quali-quantitativi ex DE.CM-01) | ✅ |

| The base significant incidents are what entities notify to the CSIRT Italia | Guida alla lettura v2.0.1, § 2 | « le tipologie di incidenti significativi di base (per brevità indicati anche come incidenti significativi) che i medesimi soggetti sono tenuti a notificare al CSRIT Italia per l’assolvimento degli obblighi di cui all’articolo 25 del decreto » (« CSRIT » sic) | ✅ |
| Accidental incidents are notified too | Guida alla lettura v2.0.1, § 3.1 | « gli incidenti oggetto di notifica ricomprendono anche quelli dovuti ad eventi di natura accidentale – e dunque non solo intenzionale – come, ad esempio, il fault o il malfunzionamento dei sistemi, anche generati a causa di un errore umano, che hanno impatto, ad esempio, sulla disponibilità dei sistemi » | ✅ |
| The definition of « incidente » is art. 2 **c. 1** lett. t) | GU, art. 2 c. 1 lett. t) | « «incidente»: un evento che compromette la disponibilità, l’autenticità, l’integrità o la riservatezza di dati conservati, trasmessi o elaborati o dei servizi offerti dai sistemi informativi e di rete o accessibili attraverso di essi ». The guide's footnote 31 says « articolo 2, comma 2, lettera t) »: the decree has no comma 2 of definitions; cite the GU | ✅ |

### Correction applied (2026-11-21)

- `packages/regulatory-data/src/country-configs/incident-reporting.ts`: IS-2 says « dati digitali » (and « digital data », « données numériques », « digitalen Daten », « dados digitais ») instead of the 164179 text.
- The Italian incident procedure (`incident_response_plan`, misure-acn) receives the typologies block the continuity plan had since 2026-07-13 (`apps/ai-service/src/lib/acn-incident-typologies.ts`). Its instruction asked for « i parametri dell'art. 25 c. 4 » without giving them, and Mistral Large 4 wrote, for an essential entity, that under art. 25 c. 4 an incident is significant when it « determina o può determinare un impatto rilevante sui servizi essenziali o su un numero rilevante di utenti », and, for an important entity, named IS-1 to IS-3 without their text and defined an incident by malicious actions.
- The block now quotes art. 2 c. 1 lett. t), art. 25 c. 4, the FAQ ISB.G.4 (« When the 24 hours start », below) and the guide's § 3.1, from `packages/regulatory-data/src/doc-corpus/it-incident-significance.ts`, and names the recipient the decree names, the CSIRT Italia (art. 25 c. 1), where it said « notifica ad ACN ».
- Each typology goes to the prompt between quotes, in the words of the entity's own annex (`acnTypologyAnnexText`): « (SL) stabiliti ai sensi » in IS-3 for an important entity (Allegato 3), « (SL) definiti ai sensi » for an essential one (Allegato 4), and without the scope note « Previsto dal solo Allegato 4 (soggetti essenziali). » that our IS-4 entry carries and no annex prints. Before that, one essential-entity draft in three quoted the note as part of IS-4, and every important-entity draft quoted IS-3 with Allegato 4's word.
- Guard: `packages/regulatory-data/test/it-incident-significance-is-official.test.ts` reads every one of these texts back in its source on file (the annexes, the decree, this record for the FAQ, the guide).

### Correction applied (2026-07-13)

`packages/regulatory-data/src/country-configs/incident-reporting.ts` previously
described IS-1..IS-4 as invented severity tiers ("moderate incident",
"low-severity incident", "significant incident, important entity"). Corrected to
the official typology definitions above + per-level applicability (IS-4
essential-only). Trigger: MSP-A/Client-A customer memo, confirmed against the
official annexes.

### Still to pin (next pass)
- Categoria nodes currently display their CSF code (e.g. `GV.OC`); the official
  Italian category titles from the Framework Nazionale ed. 2025 could enrich them
  in a later pass without changing ids.

### Entity classification vs ACN annexes (trap, 2026-07-15)

The **essenziale / importante** qualification rests on **art. 6 of D.Lgs 138/2024**: c. 1 and 2 for essential entities, c. 3 for important ones, « i soggetti di cui all’articolo 3 che non sono considerati essenziali ai sensi dei commi 1 e 2 del presente articolo ». **Allegato I / Allegato II** of the decree list the SECTORS: an entity of an Allegato I sector is essential only under a condition of art. 6 c. 1 or 2 (for instance above the medium-enterprise ceilings), otherwise important. The full reading is the section « Scope and classification … read in full (2026-10-23) » below. Corrected 2026-11-17: this line said the qualification « follows from Allegato I / Allegato II », the PCO prompt turned that into « Allegato I (soggetti essenziali) o Allegato II (soggetti importanti) », and the PCO gate's message repeated it to the model on every regeneration (`apps/ai-service/test/it-prompt-requirements-verbatim.test.ts` now guards the prompt). **Allegato 3 / Allegato 4** belong to the **Determinazione ACN 379907** and concern ONLY the typologies of base significant incident (IS-1..IS-4; Allegato 3 = importanti, Allegato 4 = essenziali). NEVER attribute Allegato 3/4 to the decree or to the entity class. MSP-A/Client-A bug: the PCO cover page cited « Soggetto Importante (Allegato 3, DLgs 138/2024) », wrong on both counts. Guarded by the rule `pco-wrong-classification-annex` (pco-consistency.ts + doc-audit).

## Verification sweep — article→subject map of D.Lgs 138/2024 (2026-07-15)

<!-- meta: theme=statute; type=reference; date=2026-07-15; surfaces=docs; guard=none -->

`verify-legal-source` sweep of the load-bearing IT citations (rendered to customers in the generated docs), verified against the official ACN sources (FAQ NIS acn.gov.it) and the structure of the Gazzetta Ufficiale (GU 2024-10-01, 24G00155). **No new error found** beyond the day's annex fix (see previous section).

| Fact | Article | Verification | Status |
|---|---|---|---|
| Responsibility of management bodies / governance | art. 23 (Capo IV) | ACN FAQ « organi di amministrazione »; formazione non delegabile | ✅ |
| Misure di sicurezza (10 domains) | art. 24 (Capo IV) | ACN FAQ « misure di sicurezza » | ✅ |
| Notifica di incidente (24h pre-allarme / 72h notifica / 1 mese relazione) | art. 25 (Capo IV) | ACN FAQ « notifica incidenti »; transposes NIS2 art. 23(4) | ✅ |
| Sanzioni | art. 38 (Capo V) | ACN FAQ « sanzioni »; the code asserts NO IT-specific amount (no error possible) | ✅ |
| Registrazione / aggiornamento annuale | art. 7 (Capo I) | Gazzetta: art. 7 in Capo I Disposizioni generali; art. 7 c. 1: « Dal 1° gennaio al 28 febbraio » (GU re-read on 2026-10-23); the 1 mag–30 giu window is that of art. 30 (aggiornamento annuale), not of art. 7; `acn-registration.ts` already applies 1 January–28 February | ✅ |

Sources: ACN FAQ NIS (https://www.acn.gov.it/portale/faq/nis/), Gazzetta Ufficiale GU 2024-10-01 24G00155 (https://www.gazzettaufficiale.it/eli/id/2024/10/01/24G00155/SG). NIS2 amounts (essenziali EUR 10M/2%, importanti EUR 7M/1.4%): in directive.yaml + the IT locale of a DE deviation, correctly attributed; the IT block asserts no autonomous IT ceiling. Retrieved 2026-07-15.

Note: sweep TARGETED at the load-bearing citations, not an exhaustive line-by-line re-read of every string.

### Registration: the calendar and the portal (read 2026-11-05)

- **Sources read:** D.lgs. 138/2024 arts. 7, 30 and 38 (`docs/research/eur-lex/it-dlgs-138-2024.txt`); Determinazione ACN 314287/2026, signed on 20 October 2026, in application from 25 October 2026, which "aggiorna e sostituisce la Determinazione ACN n. 127437 del 13 aprile 2026" (art. 24), https://www.acn.gov.it/portale/documents/d/guest/detacn_piattaforma_314287-2026_signeddg; ACN, "Registrazione", https://www.acn.gov.it/portale/nis/registrazione. Retrieved 2026-11-05.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The subject registers first, from 1 January to 28 February | art. 7 c. 1 | "Dal 1° gennaio al 28 febbraio di ogni anno successivo alla data di entrata in vigore del presente decreto, i soggetti di cui all’articolo 3, si registrano o aggiornano la propria registrazione sulla piattaforma digitale" | ✅ |
| The list follows, by 31 March | art. 7 c. 2 | "Entro il 31 marzo di ogni anno successivo alla data di entrata in vigore del presente decreto, l’Autorità nazionale competente NIS, redige" | ✅ |
| The communication goes to subjects already registered | art. 7 c. 3 | "l’Autorità nazionale competente NIS comunica ai soggetti registrati di cui al comma 2: a) l’inserimento nell’elenco dei soggetti essenziali o importanti" | ✅ |
| Second window, 15 April to 31 May | art. 7 c. 4 | "Dal 15 aprile al 31 maggio di ogni anno successivo alla data di entrata in vigore del presente decreto, tramite la piattaforma digitale di cui al comma 1, i soggetti che hanno ricevuto la comunicazione di cui al comma 3, lettere a) e b), forniscono o aggiornano almeno le informazioni seguenti" | ✅ |
| Third window, 1 May to 30 June, for the list of activities | art. 30 c. 1 | "dal 1° maggio al 30 giugno di ogni anno a partire dalla ricezione della prima comunicazione di cui all’articolo 7, comma 3, lettera a), i soggetti essenziali e i soggetti importanti comunicano e aggiornano, tramite la piattaforma digitale di cui all’articolo 7, comma 1, un elenco delle proprie attività e dei propri servizi" | ✅ |
| The fourteen days are for a change, and run from it | art. 7 c. 7 | "qualsiasi modifica delle informazioni trasmesse ai sensi del presente articolo tempestivamente e, in ogni caso, entro quattordici giorni dalla data della modifica" | ✅ |
| A listed subject with no change does not redeclare | Det. 314287/2026, art. 11 c. 1 | "I soggetti già presenti nell’elenco dei soggetti NIS non procedono a tale adempimento esclusivamente nel caso in cui non siano intervenute modifiche" | ✅ |
| Late declarations | Det. 314287/2026, art. 11 c. 8 | "Le dichiarazioni sottomesse o modificate oltre i termini di cui al comma 1 sono considerate tardive" ; "Le dichiarazioni tardive sottomesse entro il primo settembre sono trattate ai fini della registrazione nell’annualità di riferimento." | ✅ |
| Late registration: 30 days for the annual update | Det. 314287/2026, art. 16 c. 11 | "in caso di registrazione tardiva, il termine per completare l’aggiornamento annuale è fissato in 30 giorni dalla ricezione della comunicazione di cui all’articolo 7, comma 3, lettera a)" | ✅ |
| A subject ACN identifies: 30 days, or the next window | Det. 314287/2026, art. 13 c. 2 | "procedono alla registrazione entro 30 giorni dalla ricezione della notifica. Qualora la notifica sia ricevuta successivamente al 31 luglio, i soggetti procedono alla registrazione dal 1° gennaio al 28 febbraio dell’anno solare seguente." | ✅ |
| Referente CSIRT by 31 December | Det. 314287/2026, art. 7 c. 1 | "entro il 31 dicembre dell’anno in cui il soggetto NIS è stato inserito" | ✅ |
| Failing to register is a violation | art. 38 c. 10 lett. a) | "mancata registrazione, comunicazione o aggiornamento delle informazioni ai sensi dell’articolo 7, commi 1, 3, 4, 5 e 7" | ✅ |
| The portal | ACN, "Registrazione" | "Dal primo gennaio di ogni anno si potrà avviare la registrazione tramite il Portale dei servizi." The link is https://portale.acn.gov.it/ | ✅ |

**What the surfaces said.** `/it/registrazione-piattaforma-acn`, its title included, the diagnostic, the landing, the FAQ and four other Italian pages said a subject has 14 days to register from ACN's communication. The decree has no such term. The communication comes after the registration, and the fourteen days of art. 7 c. 7 are for a change. The same pages put the annual update on 1 May to 30 June under art. 7 c. 1, which is the third window, for the list of activities, under art. 30 c. 1. The reminder e-mails said the same. `it.yaml` had the calendar right all along. The legal frame of the document corpus (`packages/regulatory-data/src/doc-corpus/it-quadro-legale.ts`) was not wrong but short: it gave only the window of art. 30 c. 1, « registrazione sulla piattaforma digitale ACN e comunicazione/aggiornamento annuale dell'elenco delle attività e dei servizi nella finestra dal 1° maggio al 30 giugno », which a quick reader applies to registration, and it left out the fourteen days of art. 7 c. 7. A measurement session's judge flagged it on 2026-11-17 (four alerts on four documents). Since then the frame gives the four steps of this table in the decree's order, each with its comma (`packages/regulatory-data/test/it-registration-calendar.test.ts` reads each phrase inside the comma it cites).

**The host.** `servizi.acn.gov.it`, in about 45 places, answers NXDOMAIN on public resolvers (Cloudflare DNS, 2026-11-05). `portale.acn.gov.it` answers, and ACN links it.

**The determination.** Det. 314287/2026 replaced n. 127437 of 13 April 2026, itself an update of n. 379887 of 19 December 2025 (recitals and art. 24). Our configuration called the act "n. 127437 del 18 dicembre 2025", a number and a date of two different acts. Every citation now names n. 314287. The internal id `det-127437-2026` stays, because stored scores read it.

## Sanctions — D.Lgs 138/2024, art. 38 (verified 2026-07-26)

<!-- meta: theme=sanctions; type=reference; date=2026-07-26; surfaces=data; guard=none -->

- **Source read:** Gazzetta Ufficiale, text of art. 38,
  https://www.gazzettaufficiale.it/atto/serie_generale/caricaArticolo?art.codiceRedazionale=24G00155&art.idArticolo=38&art.dataPubblicazioneGazzetta=2024-10-01
  (GU Serie generale n. 230 of 01/10/2024, 24G00155)
- **Retrieved + read:** 2026-07-26

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Soggetti essenziali, public administrations excluded: up to **EUR 10 M or 2 % of worldwide annual turnover, whichever is higher**, with a minimum of one twentieth of the maximum (quote completed 2026-11-17) | art. 38 c. 9 lett. a) | "per i soggetti essenziali, escluse le pubbliche amministrazioni, con sanzioni amministrative pecuniarie fino a un massimo di euro 10.000.000 o del 2% del totale del fatturato annuo su scala mondiale per l'esercizio precedente del soggetto, calcolato secondo le modalità previste della raccomandazione 2003/361/CE della Commissione, del 6 maggio 2003, se tale importo è superiore, il cui minimo è fissato nella misura di un ventesimo del massimo edittale" | ✅ |
| Soggetti importanti, public administrations excluded: up to **EUR 7 M or 1.4 %, whichever is higher**, with a minimum of one thirtieth of the maximum (quote completed 2026-11-17) | art. 38 c. 9 lett. b) | "per i soggetti importanti, escluse le pubbliche amministrazioni, con sanzioni amministrative pecuniarie fino a un massimo di euro 7.000.000 o dell'1,4% del totale del fatturato annuo su scala mondiale per l'esercizio precedente del soggetto, calcolato secondo le modalità previste della raccomandazione 2003/361/CE, se tale importo è superiore, il cui minimo è fissato nella misura di un trentesimo del massimo edittale" | ✅ |
| ⚠️ **Failure to register: a SEPARATE and much lower band**, up to **0.1 %** of turnover (essenziali) and **0.07 %** (importanti) | art. 38 c. 10-11 | "fino a un massimo dello **0,1%** del totale del fatturato annuo" / "fino a un massimo dello **0,07%**" | ⚠️ partial: the band is right, but c. 13 governs a missing or late registration (section « Defect: … comma 13 », 2026-11-17) |
| ⚠️ **NO individual financial penalty on executives** | art. 38 c. 9 and 11 | the fines of commi 9 and 11 hit the **soggetto**, not natural persons | ✅ (absence confirmed on the article) |
| The sanction aimed at natural persons is an **incapacity to hold management functions**, of an **accessory** nature | art. 38 c. 6 | "l'Autorità nazionale competente NIS può disporre nei confronti delle **persone fisiche** di cui al comma 5 … l'applicazione della **sanzione amministrativa accessoria della incapacità a svolgere funzioni dirigenziali** all'interno del medesimo soggetto" | ✅ |

### Re-read 2026-10-14 — same article, three more facts

<!-- meta: theme=sanctions; type=reference; date=2026-10-14; surfaces=data,docs; guard=live:lintSanctionTier -->

Re-read in the Gazzetta, same URL and same codice redazionale (24G00155), because
a board presentation generated on 14/10/2026 for a **soggetto importante**
announced the essenziali ceiling (« EUR 7.000.000 oppure il
**2%** »), under a heading that said « per i soggetti importanti », and stated twice that financial
penalties can hit natural persons, members of the administrative body included.
Both statements are false. What this adds to the table above:

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Exact title of the article | art. 38 | « Sanzioni amministrative » | ✅ |
| **Minimum** of the range: one **twentieth** of the maximum for the essenziali, one **thirtieth** for the importanti | art. 38 c. 9 | a range, not a bare ceiling | ✅ |
| Public administrations of Allegato III (and certain soggetti of Allegato IV): **EUR 25 000 to 125 000** if essenziali, **reduced by one third** if importanti | art. 38 c. 9 | distinct band, no percentage of turnover | ✅ |
| The incapacity of art. 38 c. 6 is **conditional** on non-compliance with the diffida | art. 38 c. 6 | « Qualora il soggetto non adempia nei termini stabiliti dalla **diffida di cui all'articolo 37, commi 6 e 7** » | ✅ |
| ⚠️ Internal tension in the decree on the scope of the persons covered | art. 38 c. 5 vs c. 6 | c. 5 opens with « Qualsiasi persona fisica responsabile di un **soggetto essenziale** », c. 6 names « dei soggetti essenziali **e dei soggetti importanti** » | ⏳ noted, not settled: do not state in a document that the incapacity applies, or does not apply, to an importante. (2026-11-16: the product now states the words of c. 6, which names both classes; see the last section of this file) |

Guarded in production since 14/10/2026 by `lintSanctionTier`
(`packages/shared/src/legal-citation-lint.ts`): the other class's figure and
any financial penalty aimed at a natural person trigger the corrective
generation pass, like the citation and allegato rules. Since 21/11/2026 it
runs for Italian organisations only: its figures and its corrections are this
article.

### Correction made to `transposition-references.ts` (IT)

The bullet stated: « the Italian transposition explicitly authorises ACN to
impose **individual fines** on members of the management body, **in addition to**
entity-level fines. The directive permits this; Italy has exercised the option. »

This is false in the same way as in France:
- it is not a **fine** but an **incapacity to hold management
  functions** (c. 6), and it is qualified as **accessory**;
- it is therefore not **on top of** the entity's fine, it is accessory to a
  principal sanction and aims at the natural persons of comma 5.

**It was the same text, word for word, as the French bullet.** Written by
analogy between countries, not by reading the two texts. Both are now
corrected from their respective source.

### Why the 2026-07-15 sweep had not seen it

That sweep concluded, for art. 38: "the code asserts NO IT-specific amount (no error possible)".
The conclusion was **correct on the amounts**: the IT block indeed asserts no
autonomous ceiling. But the faulty bullet carries **no figure**: it asserts a
*mechanism*. A check centred on numbers lets it through by construction.

To keep for the method: also check the qualitative statements
("who sanctions", "what kind of sanction", "cumulation or sequence"), not
only the amounts and the dates. They are the ones that propagate by copy-paste
between countries.

## ⏳ To verify — art. 30 and art. 32 D.lgs 138/2024 (noted 2026-07-27)

<!-- meta: theme=scoping,registration; type=needs-check; date=2026-07-27; surfaces=data,docs; guard=none -->

`packages/regulatory-data/src/country-configs/acn-registration.ts` relies on
two articles that **this index does not cover**:

| Statement in the config | Article | Status |
|---|---|---|
| Normative basis cited for a registration step | art. 30 DLgs 138/2024 | ⏳ needs-check |
| « Allegato II sector + size thresholds OR Allegato I + smaller-than-essential. Subject to **ex-post supervision per art. 32** » | art. 32 DLgs 138/2024 | ⏳ needs-check |

Ex post supervision of the soggetti importanti is **plausible**: it mirrors
art. 33 of the directive, which distinguishes the ex ante supervision of
essential entities from the ex post supervision of important entities. But
plausible is not verified, and it is precisely reasoning by analogy that
produced most of the errors corrected on 2026-07-27.

**Retrieval attempts, to save the next person's time:**

- `normattiva.it/uri-res/N2Ls?urn:nir:stato:decreto.legislativo:2024-09-04;138`
  answers **200 but returns ANOTHER text**: a European delegation law whose
  art. 31 is titled « Procedure per l'esercizio delle deleghe legislative »
  and whose art. 32 is titled « Principi e criteri direttivi generali di delega ». The
  `!vig=` variant gives the same result.
  ⚠️ **Do not read the articles of that document as if they were those of D.lgs
  138/2024**: the numbers coincide, the content has nothing to do with it. It is
  the perfect trap for fabricating a citation.
- `gazzettaufficiale.it/eli/id/2024/10/01/24G00155/sg` answers 200 but renders
  only 799 characters (JS cover page).

Lead for the next pass: the known publication reference is the
**Gazzetta Ufficiale, Serie generale, n. 230 of 1 October 2024**; aim for the
Serie generale PDF rather than the ELI page, or check the decree's signature
date before rebuilding a URN.

**Nothing is wrongly asserted in the meantime**: the two articles serve only as
`basis` strings and as a classification description; no deadline and no
authority depends on them.

> ✅ **Resolved on 2026-08-25**, see the sweep below: art. 30 confirmed
> (annual elencazione/categorisation, the cited basis was correct); art. 32
> = « Previsioni settoriali specifiche », the mention « ex-post supervision per
> art. 32 » was FALSE (number copied from the directive) and was corrected to
> art. 36 c. 2 in `acn-registration.ts`.

## Verified map artt. 29–37 — D.Lgs 138/2024 (verified 2026-08-25)

<!-- meta: theme=statute,sanctions; type=reference; date=2026-08-25; surfaces=data,docs,prompt; guard=it-preamble-article-map -->

**Trigger:** MSP-A report (Reviewer-A, mail 2026-08-25): a PSSI
generated for Client-A cited « Art. 29, DLgs 138/2024 — Poteri di vigilanza e
supervisione dell'ACN sui soggetti importanti ». Citation HALLUCINATED by the
model (the number exists nowhere in our data); the partner was right about
art. 29.

- **Source read:** Gazzetta Ufficiale, text article by article (GU Serie
  generale n. 230 of 01/10/2024, 24G00155), URLs
  `gazzettaufficiale.it/atto/serie_generale/caricaArticolo?art.versione=1&art.idGruppo=<capo>&art.flagTipoArticolo=0&art.codiceRedazionale=24G00155&art.idArticolo=<n>&art.idSottoArticolo=1&art.idSottoArticolo1=10&art.dataPubblicazioneGazzetta=2024-10-01&art.progressivo=0`.
  ⚠️ The **`art.idGruppo` parameter (Capo number) is mandatory**: without
  it the page renders the stub « Gazzetta in fase di caricamento ». The exact
  links are obtained from the table of contents `atto/vediMenuHTML?...` (Playwright
  script: scratchpad `fetch-articles-menu.mjs`).
- **Retrieved + read:** 2026-08-25

| Article | Official rubrica (verbatim) | Status |
|---|---|---|
| art. 24 | « Obblighi in materia di misure di gestione dei rischi per la sicurezza informatica »; c. 1: « misure tecniche, operative e organizzative adeguate e **proporzionate**, secondo le modalità e i termini di cui agli articoli 30, 31 e 32 » (read on 2026-08-25: the proportionality of the measures can therefore legitimately cite art. 24, in addition to art. 31) | ✅ |
| art. 29 | « Banca dei dati di registrazione dei nomi di dominio » | ✅ |
| art. 30 | « Elencazione, caratterizzazione e categorizzazione delle attività e dei servizi » (annual window « dal 1° maggio al 30 giugno di ogni anno », via the piattaforma of art. 7) | ✅ |
| art. 31 | « Proporzionalità e gradualità degli obblighi » (c. 2 = ACN sets graduated terms/modalities/timing, NOT about vigilanza) | ✅ |
| art. 32 | « Previsioni settoriali specifiche » | ✅ |
| art. 33 | « Coordinamento con la disciplina del perimetro di sicurezza nazionale cibernetica » | ✅ |
| art. 34 | « Principi generali per lo svolgimento delle attività di vigilanza ed esecuzione » (c. 1: covers essenziali AND importanti) | ✅ |
| art. 35 | « Monitoraggio, analisi e supporto » | ✅ |
| art. 36 | « Verifiche e ispezioni »; **c. 2 verbatim: « Nei confronti dei soggetti importanti, i poteri di verifica e ispettivi si applicano unicamente qualora l'Autorità nazionale competente NIS acquisisca o riceva elementi di prova, indicazioni o informazioni che suggeriscano possibili violazioni del presente decreto. »** | ✅ |
| art. 37 | « Misure di esecuzione » | ✅ |
| art. 38 | « Sanzioni » (already verified 2026-07-26, section supra) | ✅ |

**The load-bearing fact**: the ex ante / ex post distinction between essenziali
and importanti does NOT live in separate articles as in the directive
(art. 32/33 NIS2): the decree has a unified Capo V (artt. 34-38) and the
ex post restriction for the importanti is **art. 36, comma 2**. Any citation
« vigilanza ex ante art. 31 c. 2 » or « ex post art. 32/34 » is a directive
number or an approximation pasted onto the decree.

**Corrections made (2026-08-25):**
- `acn-registration.ts`: essenziale « ex ante art. 31 c. 2 » → art. 36 c. 1;
  importante « ex post art. 32 » → art. 36 c. 2 (5 locales each time).
- `tabletop-scenarios/it/scenarios.ts`: « vigilanza ex post art. 34 » →
  art. 36, comma 2.
- `packages/prompts/src/templates/it/documents.ts` (IT_PREAMBLE): added the
  verified article map + the rule "cite ONLY an article number anchored in the prompt; when in doubt, name the provision WITHOUT a number". This is the
  guard-rail against the error class reported by MSP-A (number hallucinated at
  generation, invisible in our data).

## « Quadro Legale » corpus of the generated documents (delivered 2026-08-25)

<!-- meta: theme=documents; type=delivery; date=2026-08-25; surfaces=data,prompt; guard=packages/regulatory-data/test/it-quadro-legale.test.ts -->

"Validated skeleton, generated flesh" (maintainer's go 2026-08-25): the
« Quadro Legale e Normativo » section of the generated misure-acn documents is NO LONGER
written by the model. `packages/regulatory-data/src/doc-corpus/it-quadro-legale.ts`
composes a verbatim block from the verified facts of THIS index (rubriche
artt. 23-38, sanctions c. 9-11, art. 30 window, Det. 379907/2025, entry into
force 16/10/2024); the prompt makes the model emit a placeholder
(`{{QUADRO_LEGALE}}`) and ai-service (`lib/legal-frame.ts`) inserts the block,
with a fallback if the model ignores the contract. PCO excluded for now
(9-section contract + dedicated gates). Any change to a legal fact must
go through this index and THEN through the corpus module, never the other way round.

## Correction — the Framework Nazionale ed. 2025 DOES HAVE the GV function (2026-08-25)

<!-- meta: theme=framework; type=reference; date=2026-08-25; surfaces=data,docs,prompt; guard=packages/regulatory-data/test/country-configs-doc-templates.test.ts -->

The pin "no Govern: the Framework ed. 2025 predates NIST CSF 2.0" repeated
in doc-templates, IT prompts, i18n and 5 test files was a FALSE
PREMISE: the Determinazione ACN 379907/2025 (section supra) explicitly
rests on the Framework Nazionale ed. 2025 "Italian adaptation of NIST CSF 2.0",
and `misure-acn.yaml`, generated verbatim from the official XLSX, opens with
`GV — Governare` (GV.OC, GV.PO, GV.SC…, 76 occurrences). (2026-11-17: the
code GV is the XLSX's, the word « Governare » was not; the Allegati title the
function « 1. GOVERNO (GOVERN) », see the defect section of that date.) External witness:
Reviewer-A (MSP-A) cites GV.PO-01 in his report of 25/08.

**Corrections:** PSSI → GV/GV.PO-01 (ID.GV-01 does not exist in CSF 2.0),
catena approvvigionamento → GV/GV.SC-01, fornitori critici → GV/GV.SC-04
(doc-templates + prompt bundle, parity tested); i18n label `qnrcs.GV`
(« Governare »); footnote picker "5 functions without Govern" corrected in 10
locales; misure-acn runtime preamble « 6 funzioni »; `ItAcnFunctionId` +
`MISURE_ACN_FUNCTION_IDS` extended. **Remaining (follow-up):** the crosswalk view of the
Misure ACN dashboard still models 5 functions (a display choice,
the native assessment tree already scores GV); extending it to GV is a separate
piece of work.

## Art. 23 verbatim + MSP-A review « final remarks on PSSI » (2026-08-27)

<!-- meta: theme=governance,documents; type=reference; date=2026-10-29; surfaces=data,prompt,doc-gen; guard=packages/shared/src/legal-citation-lint.test.ts -->

**Trigger:** mail from Reviewer-A (MSP-A) of 27/08: 9 remarks on the
Client-A PSSI. Verification of art. 23 read in the Gazzetta (fetch-articles-menu script,
retrieved 2026-08-27) + ACN requisiti in misure-acn.yaml (verbatim XLSX).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| **Art. 23 contains ONLY commi 1, 2, 3**: « comma 4 » does not exist | art. 23 | structure read in full | ✅ |
| Approval of the implementation modalities | art. 23 c. 1 lett. a) | "approvano le modalità di implementazione delle misure di gestione dei rischi" | ✅ |
| Sovrintendenza + responsibility | art. 23 c. 1 lett. b)-c) | "sovrintendono all'implementazione" / "sono responsabili delle violazioni" | ✅ |
| Training of the bodies: **« sono tenuti a seguire una formazione »**, WITHOUT « non delegabile », WITHOUT a frequency | art. 23 c. 2 lett. a) | "2. Gli organi di amministrazione e gli organi direttivi dei soggetti essenziali e dei soggetti importanti: a) sono tenuti a seguire una formazione in materia di sicurezza informatica;" | verified (GU Serie Generale n. 230 del 1-10-2024, 2026-10-29) |
| Employee training: promoted, « periodica » (not annual); the purpose clause (« per favorire … ») is part of this letter | art. 23 c. 2 lett. b) | "b) promuovono l’offerta periodica di una formazione coerente a quella di cui alla lettera a) ai loro dipendenti, per favorire l’acquisizione di conoscenze e competenze sufficienti al fine di individuare i rischi e valutare le pratiche di gestione dei rischi per la sicurezza informatica e il loro impatto sulle attività del soggetto e sui servizi offerti." | verified (GU Serie Generale n. 230 del 1-10-2024, 2026-10-29) |
| Informativa on incidents to the bodies | art. 23 c. 3 | "sono informati su base periodica o, se opportuno, tempestivamente" | ✅ |
| PR.AT-01: a documented training plan that includes the bodies, approved by them, and a register of the employees trained, **without an annual frequency**; the same three requirements for important (Allegato 1) and essential (Allegato 2) entities | Determinazione ACN n. 379907/2025, Allegati 1 and 2, PR.AT-01, requisiti 1 to 3 | "È definito, attuato, aggiornato e documentato un piano di formazione in materia di sicurezza informatica del personale, ivi inclusi gli organi di amministrazione e direttivi, che comprende almeno: a) la pianificazione delle attività di formazione previste con l’indicazione dei contenuti della formazione fornita; b) le eventuali modalità di verifica dell'acquisizione dei contenuti." / "Il piano di formazione di cui al punto 1 è approvato dagli organi di amministrazione e direttivi." / "È mantenuto un registro aggiornato recante l'elenco dei dipendenti che hanno ricevuto la formazione di cui al punto 1, i relativi contenuti e l'elenco delle verifiche svolte laddove previste." | verified (ACN, official XLSX of both annexes, 2026-10-29) |
| Who the « organi di amministrazione e direttivi » are, for ACN | Determinazione ACN n. 379907/2025, art. 1, lett. i) | "i) “organi di amministrazione e direttivi”, gli organi di amministrazione e direttivi di cui all’articolo 23 del decreto NIS, ivi incluso, laddove presente, il consiglio di amministrazione dei soggetti NIS;" | verified (ACN, signed PDF, 2026-10-29) |
| Punto di contatto NIS + sostituto + Referente CSIRT + sostituti in the security organisation | misure-acn.yaml GV.RR-02.R3 (art. 7 c. 6 decreto) | "sono inclusi il punto di contatto e il suo sostituto, il referente CSIRT e gli eventuali suoi sostituti" | ✅ |

Re-read 2026-10-29. Art. 23 in the Gazzetta Ufficiale, Serie Generale n. 230
del 1-10-2024, https://www.gazzettaufficiale.it/eli/gu/2024/10/01/230/sg/pdf
(88 pages, sha256 `056dfbb1ddd34c163585250ae5631270ed8d27ce16ac5b30576cff4e88169e36`),
and on Normattiva,
https://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:decreto.legislativo:2024-09-04;138~art23,
which shows art. 23 « Testo in vigore dal: 16-10-2024 », version 1, with the
same words (Normattiva prints straight apostrophes, the Gazzetta typographic
ones; the quotes follow the Gazzetta). ACN:
https://www.acn.gov.it/portale/documents/d/guest/modalita-e-specifiche-di-base-nis-soggetti-importanti
(sha256 `ce695c2f8ed5fb424767749cc1f2d62b5243f877b839f11b74e3f6a9abb80e67`),
https://www.acn.gov.it/portale/documents/d/guest/modalita-e-specifiche-di-base-nis-soggetti-essenziali
(sha256 `79534e97dd7d2160f2ffa497b4d7c22c155aa639448ba9f8ef3bf8d065c169c3`) and
the signed determination,
https://www.acn.gov.it/portale/documents/d/guest/detacn_obblighi_2511-v3_signed
(sha256 `dfb9d02bb11de75bc14f913d768eeece1e4f5ca7ef9d72ff939bf445c3979127`).

**For a training record (2026-10-29).** Art. 23 c. 2 lett. a) is the provision
an Italian attestation cites. It binds the « organi » of essential and
important entities to follow training, and sets no frequency, certificate,
provider or duration. Chapter IV, art. 23 included, does not apply to the
entities of Allegato I sectors 3 and 4, which DORA governs (art. 3 c. 14, in
the scope section of 2026-10-23).

**Corrections applied (2026-08-27):** « formazione non delegabile » removed
from 6 places (IT_PREAMBLE, PSSI + formazione prompts, board deck, Quadro
Legale corpus, tabletop); the concept (personal participation) is kept
without attributing to the decree a wording it does not contain; the line « ✅
formazione non delegabile » of the 2026-07-15 sweep supra is SUPERSEDED by
this entry (the ACN FAQ paraphrased, the decree says « sono tenuti a seguire »).
New generic rules for ALL countries (prompt-builder): BOZZA status without an
invented approval date; explicit distinction between cited-regulatory-requirement and
« frequenza interna adottata dall'organizzazione » (dates computed from
the generation date = internal milestones, never ACN deadlines). Lint:
ceiling of art. 23 commas ≤ 3 (live gate + doc-audit); doc-audit
`claimed-approval` (generated document that claims to be already approved, with a date).
Roles: RSI ≠ Punto di contatto NIS ≠ Referente CSIRT (combined only if
formally designated); rule added to the misure-acn prompt.

### Addendum MSP-A review — 2nd pass (2026-08-27, after regeneration)

<!-- meta: theme=governance; type=reference; date=2026-08-27; surfaces=prompt; guard=none -->

The PSSI regenerated by MSP-A validates the pipeline: 8 points out of 9 resolved,
point 8 (roles) « substantial improvement » but the RSI sheet still said
« mantiene i rapporti con ACN e CSIRT Italia ». Corrections (wordings
suggested by the partner, adopted): (1) the RSI « supporta e coordina …
il Punto di contatto NIS e il Referente CSIRT, senza sostituirsi alle funzioni
formalmente attribuite a tali ruoli »; (2) the scope of CdA approval:
art. 23 c. 1 lett. a) covers the modalità di implementazione, NOT every
subordinate operational document: the rule « OGNI politica e piano → CdA »
of 25/08 over-corrected, replaced by the distinction policies/plans
(→ CdA) vs operational documents (→ internal responsibilities). Both
classes are generic → rules added to the prompt-builder for the 9 countries
(institutional roles ≠ internal security role; top-governance approval
reserved for the documents the law assigns to it).

### Addendum MSP-A review — 3rd pass: risk-based MFA (2026-08-27)

<!-- meta: theme=framework; type=reference; date=2026-08-27; surfaces=prompt; guard=none -->

Politica accessi logici: the MFA matrix (§8.1) was presented as « in
compliance with the PR function » whereas **PR.AA-03 is risk-based**;
verbatim misure-acn.yaml: PR.AA-03.R1 « le modalità di autenticazione …
sono commisurate al rischio »; PR.AA-03.R2 MFA « per almeno i sistemi …
rilevanti, in accordo agli esiti della valutazione del rischio di cui alla
misura ID.RA-05 ». Correction: introductory wording suggested by the
partner adopted in the misure-acn prompt (anchoring PR.AA-03 + ID.RA-05,
more restrictive choices = scelte organizzative interne) + GENERIC rule for
9 countries in prompt-builder: a control made risk-based by the framework
is NEVER presented as a prescribed matrix/calendar; it is the organisation's
implementation approach derived from its own risk analysis.

### Addendum MSP-A review — 5th pass: Politica Asset (2026-08-30)

<!-- meta: theme=governance,documents; type=reference; date=2026-08-30; surfaces=data,prompt; guard=none -->

The partner confirms that the requirement/internal-choice distinction is « repeatedly »
present in the document: the product loop works. 4 corrections:
(1) a SINGLE definition of the RSI (« funzione organizzativa », internal or
outsourced by formal appointment, never again « ruolo interno » in the
definitions and « esternalizzabile » in the body) + generic rule for 9 countries
"one definition per role, reused everywhere; never invent a designation chain";
(2)-(3) chain of NIS roles adopted on the partner's
indication: CdA = governance; **Punto di contatto NIS istituito on the
Piattaforma designates the Referente CSIRT** (✅ verified 2026-11-17 in Det.
ACN 314287/2026, the platform determination under art. 7 c. 6 that replaced
n. 127437/2026: art. 7 c. 1, « Il referente CSIRT è una persona fisica
designata dal punto di contatto, tramite la dedicata procedura telematica resa
disponibile dal Portale ACN »; see the section « Defect: the Italian legal frame
named no recipient for a notification » below); incident notifications =
Referente CSIRT, not the Punto di contatto, save the exception of its art. 4
c. 9; (4) art. 30 requalified as « riferimento normativo
correlato » in the asset anchor of doc-templates (the specific basis is
art. 24 c. 2 lett. i + ID.AM).

### Addendum MSP-A review — 6th pass: ACN category codes (2026-09-01)

<!-- meta: theme=framework; type=reference; date=2026-09-01; surfaces=data,prompt,doc-gen; guard=packages/regulatory-data/test/legal-frames.test.ts -->

Politica di Crittografia: the document cited a category « **PR.CR
(Crittografia)** », which does NOT EXIST. The catalogue of the Specifiche ACN is CLOSED at
18 categories (GV.OC/GV.PO/GV.RM/GV.RR/GV.SC, ID.AM/ID.IM/ID.RA,
PR.AA/PR.AT/PR.DS/PR.IR/PR.PS, DE.CM, RS.CO/RS.MA, RC.CO/RC.RP, derived from
misure-acn.yaml, verbatim from the official XLSX); crittografia falls under
**PR.DS** (PR.DS-01 dati at rest, PR.DS-02 in transito). Sources: « Guida
alla lettura Specifiche di base » (PDF 09/01/2026, provided by the partner;
art. 24 c. 2 lett. h → PR.DS-01/02) + our yaml. Corrections: live gate
(`validCategoryCodes` in the lint, list↔yaml parity test), doc-audit
copy, catalogue pinned in the misure-acn prompt, --deep rubric
extended to invented taxonomy codes. Generic class noted: any
closed-catalogue framework (CyFun, QNRCS, ENS, ZSIS, KSC) can receive the
same gate at the pace of the verified lists.

### Addendum MSP-A review — 8th pass: Politica di Gestione delle Vulnerabilità (2026-09-07)

<!-- meta: theme=framework; type=reference; date=2026-09-07; surfaces=prompt,doc-gen,corpus; guard=packages/regulatory-data/test/it-quadro-legale.test.ts -->

Report from Reviewer-A (mail 07/09 15:04 UTC), 6 points, all verified against
local official sources before correction:

| Fact | Source | Verbatim / detail | Status |
|---|---|---|---|
| Categoria vulnerabilità | misure-acn.yaml (XLSX ufficiali) | sezione «g) Gestione delle vulnerabilità» carries ID.RA-01 and ID.RA-08 | ✅ |
| Base importanti | Allegato 1 | ID.RA-01.R1 [EE, EI]: «Le informazioni di cui al punto 1 della misura ID.RA-08 sono utilizzate per identificare eventuali vulnerabilità»; R2 (VA/PT periodici) and R3 (relazioni) = [EE] only | ✅ |
| ID.RA-08 punti | Allegato 1/2 | punti 1-4 [EE, EI] (canali CSIRT Italia/CERT/ISAC ; pronta risoluzione o rischio accettato ex ID.RA-06 ; piano di gestione ; approvazione organi) ; punto 5 (canali fornitori software critico) = [EE] | ✅ |
| Annual review of policies = REQUISITO | Allegato 1/2 | GV.PO-02.R1 [EE, EI]: «riesaminate e, se opportuno, aggiornate periodicamente e comunque almeno con cadenza annuale, nonché qualora si verifichino evoluzioni del contesto normativo…, incidenti significativi, variazioni organizzative o mutamenti dell'esposizione»; R3 (registro esiti) = [EE] | ✅ |
| «Monitoraggio continuo» ≠ obbligo ACN | Allegato 1/2 | DE.CM-01 = sezione «o) Monitoraggio degli eventi di sicurezza» (rilevare incidenti); ID.RA-08.R1 = monitoraggio delle FONTI (canali CSIRT/CERT/ISAC). Continuous monitoring of vulnerabilities is a scelta operativa interna | ✅ |
| Art. 24 c.2 lettere | GU (docs/research/eur-lex/it-dlgs-138-2024.txt, p. 19-20) | d) «sicurezza della catena di approvvigionamento, ivi compresi gli aspetti… diretti fornitori» ; e) «sicurezza dell'acquisizione, dello sviluppo e della manutenzione…, ivi comprese la gestione e la divulgazione delle vulnerabilità» ; h) «politiche e procedure relative all'uso della crittografia e, ove opportuno, della cifratura» | ✅ |
| Det. vigente (Reviewer-A's point 1) | acn.gov.it (verified 04/09, re-confirmed) | n. 379907 IS the determinazione in force; the doc was correct on the number. [Corrected 08/09: the official date is 19-12-2025 (protocol, ACN Atti generali register); 18-12 = Tavolo + firma; Reviewer-A was right on this micro-point, round 9.] Answer: self-identifying citation at the first occurrence (no. + date + applicability + abrogation 164179) in the it-quadro-legale corpus + citation rule | ✅ |

Class error corrected as GENERIC (9 countries, prompt-builder): the rule
« internal-choice » cited « annual risk-assessment reviews » as an example of
internal choice → the model labelled « scelta organizzativa interna » a
review cadence that GV.PO-02 IMPOSES. New rule: before labelling a
review cadence as an internal choice, check whether a misura named in the
prompt imposes it; only a cadence STRICTER than the obligation is an internal
choice. IT corrections: 3 bullets of MISURE_ACN_OUTPUT_CITATION_RULE (GV.PO-02,
mappa lettere art. 24 c.2, anchoring ID.RA-01/ID.RA-08 + monitoraggio rule),
vulnerability_management override, template 15 requisiti 3/6.

### Addendum MSP-A review — 9th pass (1/2): date of Det. 379907 (2026-09-08)

<!-- meta: theme=statute; type=reference; date=2026-09-08; surfaces=data,prompt; guard=packages/regulatory-data/test/it-quadro-legale.test.ts -->

Reviewer-A's micro-point (mail 08/09) VERIFIED AND CONFIRMED: the official
citation is «Determinazione del Direttore generale dell'ACN **n. 379907
del 19 dicembre 2025**» (Atti generali register, acn.gov.it/portale/en/
amministrazione-trasparente/atti-generali, consulted 08/09/2026). The signed
PDF (detacn_obblighi_2511-v3_signed) reads: «SENTITO il Tavolo per
l'attuazione della disciplina NIS nella riunione del 18 dicembre 2025»;
«Roma, data del protocollo»; digital signature Bruno Frattasi 18.12.2025
18:27:31; 18/12 is the firma/Tavolo date, 19/12 the protocol date
that is authoritative. Art. 9 c.1 verbatim: «La presente determinazione
**aggiorna e sostituisce** la determinazione ACN n. 164179 del 14 aprile
2025» (not «abroga»); art. 9 c.3: «si applica a decorrere dal 15 gennaio
2026». Corrected in it-quadro-legale.ts, the native-doc-prompts citation rule
and the entries supra.

### Addendum MSP-A review — 9th pass (2/2): inter-document consistency VDR ↔ Backup (2026-09-08)

<!-- meta: theme=documents; type=reference; date=2026-09-08; surfaces=prompt,doc-gen; guard=packages/shared/src/legal-citation-lint.test.ts -->

Report from Reviewer-A (new thread 08/09, VDR «Metodologia e registro di
valutazione dei rischi» generated that same morning, cross-read with the Politica
Backup): (1) the VDR cited «Allegato 2» ~15 times for Client-A (importante →
Allegato 1), NO hardcode in the templates, the model chose on its own;
(2) Plan R-01 set «test di ripristino trimestrali», which the policy
redefines as a mensile/trimestrale/semestrale matrix; (3) RPO/RTO and
retention presented as «derivati dalla valutazione del rischio» whereas
the VDR does not contain them; (4) incomplete asset→backup-class mappatura
(firewall/switch/VPN/hypervisor/auth/sistema di backup configurations).
Fixes: deterministic gate `lintAllegatoClassification` (shared, wired
into the corrective pass of generate.routes with the org classification;
explanatory windows naming the two excluded classes) + prompt rule
SELEZIONE DELL'ALLEGATO; CATENA DOCUMENTALE rules (IT + generic 9 countries):
the VDR states the esigenza and REFERS (RINVIA) to the policy for the parameter, a
policy never assigns a numeric value to the risk analysis,
retention justified by business/audit/conservation; asset→class matrix
required in the backup template. NB: the offline doc-audit copy does not yet
carry the allegato check (it lacks the org classification); to be added if
doc-audit receives a classification parameter.

## Scope and classification: D.Lgs. 138/2024 Art. 3, Art. 4, Art. 6 and Allegati I to IV, read in full (2026-10-23)

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing; guard=none -->

- **Official citation:** Decreto legislativo 4 settembre 2024, n. 138, Gazzetta
  Ufficiale della Repubblica italiana, Serie Generale n. 230 del 1° ottobre 2024,
  codice redazionale 24G00155. The GU act page states "Entrata in vigore del
  provvedimento: 16/10/2024".
- **Primary text read:** the full issue PDF of GU Serie Generale n. 230 (88 PDF
  pages), https://www.gazzettaufficiale.it/eli/gu/2024/10/01/230/sg/pdf, linked
  from the ELI page https://www.gazzettaufficiale.it/eli/id/2024/10/01/24G00155/sg.
  Fetched with `curl` and a browser User-Agent, converted with `pdftotext`:
  reading order for the articles, `-layout` for the annex tables, because
  reading order detaches the sector labels from their rows. Printed GU pages:
  Art. 3 pp. 7-8, Art. 4 p. 8, Art. 6 p. 9, Art. 40 pp. 28-30 (c. 4 to c. 6 on
  p. 29), Allegato I
  pp. 32-35 (sector 8 on pp. 34-35), Allegato II pp. 36-37, Allegato III p. 38,
  Allegato IV p. 39.
- **Consolidated text checked:** normattiva,
  https://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:decreto.legislativo:2024-09-04;138
  and its article endpoint (`/atto/caricaArticolo?...&art.idGruppo=<capo>&art.idArticolo=<n>`;
  the annexes are `art.idGruppo=7&art.flagTipoArticolo=<1 to 4>&art.idArticolo=1`).
  Art. 3, Art. 4, Art. 6, Allegato I and Allegato II each show "Testo in vigore
  dal: 16-10-2024" and version 1. Every paragraph of Art. 3, Art. 4 and Art. 6
  on normattiva is found verbatim in the GU PDF (compared programmatically), and
  the Allegato I and II rows quoted below read the same in both.
  The act page carries an "aggiornamenti all'atto" entry that is hidden
  (`d-none`): normattiva records no amendment of the decree. On this date the
  URN above returned this decree; the 2026-07-27 note earlier in this file had
  it return another act. The GU act page renders its "Avviso di rettifica" and
  "Errata corrige" tab inactive (`class="ghost"`).
- **Other texts read, for the glosses:** Recommendation 2003/361/CE, Italian
  text, EUR-Lex CELEX 32003H0361; Directive (EU) 2022/2555, English text, EUR-Lex
  CELEX 32022L2555. Both rendered with Playwright, because `curl` receives an
  empty HTTP 202 from EUR-Lex.
- **Retrieved and read:** 2026-10-23.

### Why this section exists

The Italian diagnostic (`apps/web/src/components/diagnostic/it-config.ts`) told
a visitor that a "fornitore DNS, IXP, registro TLD, fornitore di servizi cloud,
data centre, CDN o prestatore di servizi fiduciari qualificati" is in scope
regardless of size and is an essential entity, citing "Allegato I DLgs 138/2024
+ art. 2(2)(a) Direttiva NIS 2". Allegato I does list cloud, data-centre, CDN
and IXP providers, but being listed only makes an entity a *type*: Art. 3 c. 2
applies the size test to every Allegato I and II type, and the size-independent
heads are Art. 3 c. 5 to c. 10. Cloud, data-centre, CDN and IXP providers appear
in none of them, nor in the essential list of Art. 6 c. 1.

### Fact table

| Fact | Article | Verbatim quote (Italian) | English gloss | Status |
|---|---|---|---|---|
| What is in scope: the types of four annexes, under Italian jurisdiction | Art. 3 c. 1 | "Nell’ambito di applicazione del presente decreto rientrano i soggetti pubblici e privati delle tipologie di cui agli allegati I, II, III e IV, che costituiscono parte integrante del presente decreto, che sono sottoposti alla giurisdizione nazionale ai sensi dell’articolo 5." | Public and private entities of the types in Annexes I to IV that fall under Italian jurisdiction under Art. 5. | verified |
| General size test: above the small-enterprise ceilings | Art. 3 c. 2 | "Il presente decreto si applica ai soggetti delle tipologie di cui all’allegato I e II, che superano i massimali per le piccole imprese ai sensi dell’articolo 2, paragrafo 2, dell’allegato alla raccomandazione 2003/361/CE." | Annex I and II types are in scope only when they exceed the small-enterprise ceilings of Recommendation 2003/361/EC. | verified |
| The ceilings referred to | Recommendation 2003/361/CE, Annex, Art. 2(1) and (2) (EUR-Lex, IT) | "La categoria delle microimprese delle piccole imprese e delle medie imprese (PMI) è costituita da imprese che occupano meno di 250 persone, il cui fatturato annuo non supera i 50 milioni di EUR oppure il cui totale di bilancio annuo non supera i 43 milioni di EUR." / "Nella categoria delle PMI si definisce piccola impresa un'impresa che occupa meno di 50 persone e realizza un fatturato annuo o un totale di bilancio annuo non superiori a 10 milioni di EUR." | SME: fewer than 250 persons, and turnover not above EUR 50 M or balance sheet not above EUR 43 M. Small: fewer than 50 persons, and turnover or balance sheet not above EUR 10 M. | verified |
| Public-body control does not stop an entity being an SME | Art. 3 c. 3; Recommendation, Annex, Art. 3(4) | "L’articolo 3, paragrafo 4, dell’allegato alla raccomandazione 2003/361/CE della Commissione, del 6 maggio 2003, non si applica ai fini del presente decreto." / Recommendation: "un'impresa non può essere considerata PMI se almeno il 25 % del suo capitale o dei suoi diritti di voto è controllato direttamente o indirettamente da uno o più organismi collettivi pubblici o enti pubblici, a titolo individuale o congiuntamente." | The rule that an enterprise 25 % or more controlled by public bodies cannot be an SME is switched off: a publicly controlled company can be small, and then fail the c. 2 test. | verified |
| Partner and linked enterprises are aggregated, with a safeguard ACN applies | Art. 3 c. 4 and c. 12; Recommendation, Annex, Art. 6(2) | "Per determinare se un soggetto è da considerarsi una media o grande impresa ai sensi dell’articolo 2 dell’allegato della raccomandazione 2003/361/CE, si applica l’articolo 6, paragrafo 2, del medesimo allegato, salvo che ciò non sia proporzionato, tenuto anche conto dell’indipendenza del soggetto dalle sue imprese collegate in termini di sistemi informativi e di rete che utilizza nella fornitura dei suoi servizi e in termini di servizi che fornisce." / "L’Autorità nazionale competente NIS applica la clausola di salvaguardia di cui al comma 4, secondo i criteri per la determinazione individuati con le modalità di cui all’articolo 40, comma 1." / Recommendation: "si aggiunge il 100 % dei dati relativi alle eventuali imprese direttamente o indirettamente collegate all'impresa in questione" | Size is computed with the Recommendation's Art. 6(2) aggregation (partner enterprises pro rata, linked enterprises at 100 %), unless that is disproportionate given the entity's independence from its linked enterprises in systems and services. ACN applies the safeguard, on criteria set by Prime Ministerial decree (Art. 40 c. 1). | verified |
| **In scope at any size: five heads** | Art. 3 c. 5 | "Il presente decreto si applica, indipendentemente dalle loro dimensioni, anche: a) ai soggetti che sono identificati come soggetti critici ai sensi del decreto legislativo, che recepisce la direttiva (UE) 2022/2557 del Parlamento europeo e del Consiglio, del 14 dicembre 2022; b) ai fornitori di reti pubbliche di comunicazione elettronica o di servizi di comunicazione elettronica accessibili al pubblico; c) ai prestatori di servizi fiduciari; d) ai gestori di registri dei nomi di dominio di primo livello e fornitori di servizi di sistema dei nomi di dominio; e) ai fornitori di servizi di registrazione dei nomi di dominio." | Regardless of size: (a) critical entities under the CER transposition; (b) providers of public e-communications networks or publicly available e-communications services; (c) trust service providers, qualified or not; (d) TLD registries and DNS service providers; (e) domain name registration service providers. **Cloud, data-centre, CDN, IXP, MSP and MSSP providers are not listed.** | verified |
| Public administrations of Allegato III, at any size | Art. 3 c. 6 | "Il presente decreto si applica, altresì, anche indipendentemente dalle loro dimensioni, alle pubbliche amministrazioni di cui all’articolo 1, comma 3, della legge 31 dicembre 2009, n. 196, ricomprese nelle categorie elencate nell’allegato III." | Public administrations within Art. 1 c. 3 of Law 196/2009 (the annual ISTAT list, per the official note to Art. 3) that fall in an Allegato III category, at any size. | verified |
| More public-administration categories can be added by decree | Art. 3 c. 7 | "con uno o più decreti del Presidente del Consiglio dei ministri adottati secondo le modalità di cui all’articolo 40, comma 2, possono essere individuate ulteriori categorie di pubbliche amministrazioni a cui si applica il presente decreto al fine di adeguare l’elenco di categorie di cui all’allegato III." | Further categories may be added by Prime Ministerial decree (DPCM). Whether any DPCM has done so was not checked (see the open items below). | verified (the power) |
| Allegato IV types at any size, but only once identified | Art. 3 c. 8 | "Il presente decreto si applica, altresì, indipendentemente dalle loro dimensioni, anche ai soggetti delle tipologie di cui all’allegato IV, individuati secondo le procedure di cui al comma 13." | Allegato IV types are in scope at any size once identified under c. 13. | verified |
| Any Annex I to IV entity at any size, once identified on qualitative grounds | Art. 3 c. 9 | "Il presente decreto si applica, altresì, anche ai soggetti dei settori o delle tipologie di cui agli allegati I, II, III e IV, indipendentemente dalle loro dimensioni, individuati secondo le procedure di cui al comma 13, qualora: a) il soggetto sia identificato prima della data di entrata in vigore del presente decreto come operatore di servizi essenziali ai sensi del decreto legislativo 18 maggio 2018, n. 65; b) il soggetto sia l’unico fornitore nazionale di un servizio che è essenziale per il mantenimento di attività sociali o economiche fondamentali; c) una perturbazione del servizio fornito dal soggetto potrebbe avere un impatto significativo sulla sicurezza pubblica, l’incolumità pubblica o la salute pubblica; d) una perturbazione del servizio fornito dal soggetto potrebbe comportare un rischio sistemico significativo, in particolare per i settori nei quali tale perturbazione potrebbe avere un impatto transfrontaliero; e) il soggetto sia critico in ragione della sua particolare importanza a livello nazionale o regionale per quel particolare settore o tipo di servizio o per altri settori indipendenti nel territorio dello Stato; f) il soggetto sia considerato critico ai sensi del presente decreto quale elemento sistemico della catena di approvvigionamento, anche digitale, di uno o più soggetti considerati essenziali o importanti." | Identified entities, at any size, where: (a) it was a NIS1 operator of essential services under D.Lgs. 65/2018; (b) it is the sole national provider of an essential service; (c) disruption could significantly affect public security, safety or health; (d) disruption could cause significant systemic risk; (e) it is critical at national or regional level (the Italian text reads "indipendenti" where Directive Art. 2(2)(e) reads "interdependent"); (f) it is a systemic element of the supply chain, digital included, of essential or important entities. (b) to (e) reproduce Directive Art. 2(2)(b) to (e); (a) and (f) are not in Directive Art. 2(2). | verified |
| Linked enterprises of an essential or important entity, at any size | Art. 3 c. 10 | "Il presente decreto si applica, infine, indipendentemente dalle sue dimensioni, all’impresa collegata ad un soggetto essenziale o importante, se soddisfa almeno uno dei seguenti criteri: a) adotta decisioni o esercita una influenza dominante sulle decisioni relative alle misure di gestione del rischio per la sicurezza informatica di un soggetto importante o essenziale; b) detiene o gestisce sistemi informativi e di rete da cui dipende la fornitura dei servizi del soggetto importante o essenziale; c) effettua operazioni di sicurezza informatica del soggetto importante o essenziale; d) fornisce servizi TIC o di sicurezza, anche gestiti, al soggetto importante o essenziale." | An enterprise linked to an essential or important entity is in scope at any size if it takes or dominates that entity's cyber risk-management decisions, holds or runs the systems its services depend on, performs its security operations, or supplies it ICT or security services, managed ones included. The test is "impresa collegata", not any supplier. Directive Art. 2 has no such paragraph. | verified |
| Who identifies the c. 8 and c. 9 entities | Art. 3 c. 13; Art. 40 c. 4 lett. b) | "I soggetti di cui ai commi 8 e 9 sono individuati dall’Autorità nazionale competente NIS, su proposta delle Autorità di settore, secondo le modalità di cui all’articolo 40, comma 4. L’Autorità nazionale competente NIS notifica a tali soggetti la loro individuazione ai fini della registrazione di cui all’articolo 7, comma 1." / "sono individuati i soggetti ai quali si applica il presente decreto ai sensi dell’articolo 3, commi 8 e 9." | ACN identifies them by determination, on the sector authorities' proposal, and notifies them so that they register. c. 13 names commi 8 and 9 only: no identification step is written for c. 10. | verified |
| Those identifications, and the list of essential and important entities, are not published | Art. 40 c. 5 lett. a); Art. 40 c. 6 lett. b) | "ai sensi degli articoli 3 e 6, è stabilito l’elenco dei soggetti essenziali e dei soggetti importanti di cui all’articolo 7, comma 2;" / "Sono esclusi dall’accesso e non sono soggetti a pubblicazione: … b) le determinazioni di cui al comma 4, lettera b), e al comma 5, lettera a);" | ACN sets the list of essential and important entities by determination; that determination and the c. 8 and c. 9 identifications are excluded from access and publication. | verified |
| **Articulation with DORA:** banking and market infrastructures keep the classification but lose Art. 17 and Chapters IV and V | Art. 3 c. 14 | "Le disposizioni di cui all’articolo 17 e ai Capi IV e V del presente decreto non si applicano ai soggetti identificati come essenziali o importanti dei settori 3 e 4 di cui all’allegato I, ai quali si applica la disciplina di cui al regolamento (UE) 2022/2554." | For essential or important entities of Allegato I sectors 3 (banking) and 4 (financial market infrastructures), Art. 17 (information-sharing arrangements), Chapter IV (risk management and incident notification) and Chapter V (monitoring, supervision, enforcement) do not apply; DORA does. | verified |
| DORA-exempted entities are out | Art. 3 c. 15 | "Il presente decreto non si applica, ai sensi dell’articolo 2, comma 10, della direttiva, ai soggetti esentati dall’ambito di applicazione del regolamento (UE) 2022/2554." | Entities exempted from DORA are outside the decree. | verified |
| **Exit:** four public bodies are outside the public-administration heads; constitutional bodies escape Chapter V | Art. 4 c. 2 | "I soggetti di cui all’articolo 3, commi 6 e 7, non ricomprendono il Parlamento italiano, l’Autorità giudiziaria, la Banca d’Italia e l’Unità di informazione finanziaria per l’Italia di cui all’articolo 6 del decreto legislativo 21 novembre 2007, n. 231. Agli Organi costituzionali e di rilievo costituzionale non si applicano le previsioni di cui al capo V." | Parliament, the judiciary, the Bank of Italy and the Financial Intelligence Unit are not among the c. 6 and c. 7 administrations. Constitutional bodies, which head the Allegato III list, stay in scope but outside Chapter V. | verified |
| **Exit:** security, defence, law enforcement, intelligence, and ACN itself | Art. 4 c. 3 | "Il presente decreto non si applica agli enti, organi e articolazioni della pubblica amministrazione che operano nei settori della pubblica sicurezza, della difesa nazionale, o dell’attività di contrasto, … nonché agli organismi di informazione per la sicurezza di cui alla legge 3 agosto 2007, n. 124, all’Agenzia per la cybersicurezza nazionale" | Public bodies working in public security, national defence or law enforcement, the intelligence agencies and ACN are outside the decree. | verified |
| **Partial exit** by decree for entities working exclusively for those bodies; trust service providers can never be excluded | Art. 4 c. 4 and c. 6 | "sono individuati i soggetti che svolgono attività o forniscono servizi in via esclusiva per gli enti, organi e articolazioni della pubblica amministrazione di cui al comma 3, nonché in materia di protezione civile. A tali soggetti, nell’espletamento di tali attività o servizi, non si applicano gli obblighi di cui al capo IV e le previsioni di cui al capo V." / "Non possono altresì essere esclusi i soggetti che agiscono in qualità di prestatore di servizi fiduciari." | Entities a DPCM identifies as working exclusively for those bodies, or in civil protection, are relieved of Chapters IV and V for those activities only. A trust service provider cannot be excluded this way. | verified |
| **Essential entities: five heads** | Art. 6 c. 1 | "Ai fini del presente decreto, sono considerati soggetti essenziali: a) i soggetti di cui all’allegato I che superano i massimali per le medie imprese di cui all’articolo 2, paragrafo 1, dell’allegato della raccomandazione 2003/361/CE; b) indipendentemente dalle loro dimensioni, i soggetti identificati come soggetti critici ai sensi del decreto legislativo che recepisce la direttiva (UE) 2022/2557; c) i fornitori di reti pubbliche di comunicazione elettronica e i fornitori di servizi di comunicazione elettronica accessibili al pubblico di cui all’articolo 3, comma 5, lettera b), che si considerano medie imprese ai sensi dell’articolo 2 dell’allegato alla raccomandazione 2003/361/CE; d) indipendentemente dalle loro dimensioni, i prestatori di servizi fiduciari qualificati e i gestori di registri dei nomi di dominio di primo livello, nonché i prestatori di servizi di sistema dei nomi di dominio di cui all’articolo 3, comma 5, lettere c) e d); e) indipendentemente dalle loro dimensioni, le pubbliche amministrazioni centrali di cui all’allegato III, comma 1, lettera a)." | (a) Allegato I types above the medium-enterprise ceilings; (b) CER critical entities, any size; (c) public e-communications providers that are medium-sized; (d) **qualified** trust service providers, TLD registries and DNS service providers, any size; (e) the central administrations of Allegato III c. 1 lett. a), any size. **Cloud, data-centre, CDN and IXP providers are essential only through (a), that is when large.** | verified |
| ACN can make any c. 6, 8, 9 or 10 entity essential, at any size | Art. 6 c. 2 | "Fermo restando quanto previsto dal comma 1, l’Autorità nazionale competente NIS individua, secondo le modalità di cui all’articolo 40, comma 5, i soggetti di cui all’articolo 3, commi 6, 8, 9 e 10, che, indipendentemente dalle loro dimensioni, sono considerati essenziali." | Designation as essential is open for public administrations (c. 6), Allegato IV entities (c. 8), qualitatively identified entities (c. 9) and linked enterprises (c. 10). Art. 6 c. 2 names commi 6, 8, 9 and 10 of Art. 3; it does not name c. 5. | verified |
| Important entities: the residual class | Art. 6 c. 3 | "Ai fini del presente decreto, sono considerati soggetti importanti i soggetti di cui all’articolo 3 che non sono considerati essenziali ai sensi dei commi 1 e 2 del presente articolo." | Every entity in scope under Art. 3 that is not essential under c. 1 or c. 2 is important. Directive Art. 3(2) limits the residual class to Annex I and II types and Art. 3(3) lists registrars apart; the Italian residual class takes every Art. 3 entity, registrars included. | verified |
| Allegato I heading, as printed | Allegato I | "Settori ad altra criticità" | Printed "altra" (other) in the GU issue and on normattiva; Art. 3 c. 1 calls these sectors "altamente critici". Quote it as printed. | verified |
| **Allegato I, sector 8: nine types** | Allegato I, row "8. Infrastrutture digitali" | "Fornitori di punti di interscambio internet" … "Fornitori di servizi di sistema dei nomi di dominio (domain name system – DNS), esclusi gli operatori dei server dei nomi radice" … "Gestori di registri dei nomi di dominio di primo livello (top level domain – TLD)" … "Fornitori di servizi di cloud computing" … "Fornitori di servizi di data center" … "Fornitori di reti di distribuzione dei contenuti (content delivery network)" … "Prestatori di servizi fiduciari" … "Fornitori di reti pubbliche di comunicazione elettronica" … "Fornitori di servizi di comunicazione elettronica accessibili al pubblico" | IXPs; DNS providers except root name server operators; TLD registries; cloud; data centres; CDNs; trust service providers; public e-communications networks; publicly available e-communications services. | verified |
| Allegato I, sector 9: managed services, separate from sector 8 | Allegato I, row "9. Gestione dei servizi TIC (business-to-business)" | "Fornitori di servizi gestiti" … "Fornitori di servizi di sicurezza gestiti" | MSPs and MSSPs. | verified |
| Allegato II, sector 6 adds registrars to the directive's three digital providers | Allegato II, row "6. Fornitori di servizi digitali"; Directive (EU) 2022/2555, Annex II, row 6 (EUR-Lex, EN) | "Fornitori di mercati online" … "Fornitori di motori di ricerca online" … "Fornitori di piattaforme di social network" … "Fornitori di servizi di registrazione dei nomi di dominio" / Directive: "Providers of online marketplaces" … "Providers of online search engines" … "Providers of social networking services platforms" | Italy makes domain name registration service providers an Allegato II type; the directive's Annex II does not list them (it reaches them through Art. 2(4)). | verified |
| Allegato III: the public-administration categories | Allegato III c. 1 | "a) amministrazioni centrali: 1) gli Organi costituzionali e di rilievo costituzionale; 2) la Presidenza del Consiglio dei ministri e i Ministeri; 3) le Agenzie fiscali; 4) le Autorità amministrative indipendenti; b) amministrazioni regionali: 1. le Regioni e le Province autonome. c) amministrazioni locali 1. le Città metropolitane; 2. i Comuni con popolazione superiore a 100.000 abitanti; 3. i Comuni capoluoghi di regione; 4. le Aziende sanitarie locali. d) altri soggetti pubblici: 1. gli Enti di regolazione dell’attività economica; 2. gli Enti produttori di servizi economici; 3. gli Enti a struttura associativa; 4. gli Enti produttori di servizi assistenziali, ricreativi e culturali; 5. gli Enti e le Istituzioni di ricerca; 6. gli Istituti zooprofilattici sperimentali." | Central (essential at any size, Art. 6 c. 1 lett. e)): constitutional bodies, Presidency of the Council and ministries, tax agencies, independent authorities. Regional: regions and autonomous provinces. Local: metropolitan cities, municipalities above 100,000 inhabitants, regional capitals, local health authorities. Other public bodies: the six classes listed. **A municipality of 100,000 inhabitants or fewer that is not a regional capital is not listed.** | verified |
| Allegato IV: four further types | Allegato IV | "1. Soggetti che forniscono servizi di trasporto pubblico locale. 2. Istituti di istruzione che svolgono attività di ricerca. 3. Soggetti che svolgono attività di interesse culturale. 4. Società in house, società partecipate e società a controllo pubblico, come definite nel decreto legislativo 19 agosto 2016, n. 175." | Local public transport; education institutions that carry out research; entities of cultural interest; in-house, participated and publicly controlled companies. In scope only once identified (c. 8, c. 13). | verified |
| For comparison: what the directive makes size-independent, and essential at any size | Directive (EU) 2022/2555, Art. 2(2)(a), Art. 2(3), Art. 2(4), Art. 3(1)(b) (EUR-Lex, EN) | "(i) providers of public electronic communications networks or of publicly available electronic communications services; (ii) trust service providers; (iii) top-level domain name registries and domain name system service providers;" / "Regardless of their size, this Directive applies to entities identified as critical entities under Directive (EU) 2022/2557." / "Regardless of their size, this Directive applies to entities providing domain name registration services." / "qualified trust service providers and top-level domain name registries as well as DNS service providers, regardless of their size;" | Art. 3 c. 5 of the decree gathers Directive Art. 2(2)(a), 2(3) and 2(4) in a single list; Art. 6 c. 1 lett. b) and d) follow Directive Art. 3(1)(f) and (b). | verified |

### What a classifier must answer (reading of the provisions above)

This table is a reading of the quoted provisions, not an additional source. It
assumes an autonomous enterprise under Italian jurisdiction (Art. 5) that ACN
has not identified under c. 8 or c. 9, that is not a CER critical entity, and
that c. 10 does not catch, unless the row says otherwise. *Small* means not
above the small-enterprise ceilings (Art. 3 c. 2), *large* means above the
medium-enterprise ceilings (Art. 6 c. 1 lett. a)), *medium* is in between.

| Entity | Small or micro | Medium | Large | Basis |
|---|---|---|---|---|
| Cloud computing, data-centre, CDN or IXP provider | Out | Important | Essential | Art. 3 c. 2; Art. 6 c. 1 lett. a) and c. 3 |
| MSP or MSSP (Allegato I sector 9) | Out | Important | Essential | Art. 3 c. 2; Art. 6 c. 1 lett. a) and c. 3 |
| DNS service provider (not a root name server operator) or TLD registry | Essential | Essential | Essential | Art. 3 c. 5 lett. d); Art. 6 c. 1 lett. d) |
| Qualified trust service provider | Essential | Essential | Essential | Art. 3 c. 5 lett. c); Art. 6 c. 1 lett. d) |
| Non-qualified trust service provider | Important | Important | Essential | Art. 3 c. 5 lett. c); Art. 6 c. 1 lett. a) and c. 3 |
| Public e-communications network or publicly available service | Important | **Essential** | Essential | Art. 3 c. 5 lett. b); Art. 6 c. 1 lett. a) and c), c. 3 |
| Domain name registration service provider | Important | Important | Important | Art. 3 c. 5 lett. e); Art. 6 c. 3 (an Allegato II type, so Art. 6 c. 1 lett. a) cannot reach it) |
| CER critical entity, any sector | Essential | Essential | Essential | Art. 3 c. 5 lett. a); Art. 6 c. 1 lett. b) |
| Credit institution or market infrastructure (Allegato I sectors 3 and 4) | Out | Important | Essential | Art. 3 c. 2; Art. 6; then Art. 3 c. 14 switches off Art. 17 and Chapters IV and V in favour of DORA |
| Central administration of Allegato III c. 1 lett. a), other than the Art. 4 c. 2 bodies | Essential at any size | | | Art. 3 c. 6; Art. 6 c. 1 lett. e); Art. 4 c. 2 and c. 3 |
| Other Allegato III administration | Important at any size, unless ACN designates it essential | | | Art. 3 c. 6; Art. 6 c. 2 and c. 3 |
| Allegato IV type | Out until identified; then important at any size, unless designated essential | | | Art. 3 c. 8 and c. 13; Art. 6 c. 2 and c. 3 |
| Any Annex I to IV entity identified under c. 9 | Important at any size, unless designated essential | | | Art. 3 c. 9 and c. 13; Art. 6 c. 2 and c. 3 |
| Enterprise linked to an essential or important entity meeting a c. 10 criterion | Important at any size, unless designated essential | | | Art. 3 c. 10; Art. 6 c. 2 and c. 3 |

ACN designations under Art. 6 c. 2 and identifications under Art. 3 c. 13 are
not published (Art. 40 c. 6), so a questionnaire can ask whether the visitor has
been notified, never look it up.

### What this means for the product

- The essential-at-any-size branch holds exactly three types, and their Italian
  citation is **Art. 3 c. 5 lett. c) and d) with Art. 6 c. 1 lett. d) D.Lgs.
  138/2024**, the trust service provider being *qualificato*.
- Size-independent heads the diagnostic did not ask about on 2026-10-23: public
  e-communications providers (c. 5 lett. b), essential from medium size),
  non-qualified trust service providers (c. 5 lett. c), important unless
  large), registrars (c. 5 lett. e), important), CER critical entities (c. 5
  lett. a)), public administrations (c. 6), identified entities (c. 8, c. 9)
  and linked enterprises (c. 10).
- Exits a classifier must offer: Art. 4 c. 2 (Parliament, judiciary, Banca
  d'Italia, UIF), Art. 4 c. 3 (security, defence, law enforcement, intelligence,
  ACN) and Art. 3 c. 15 (DORA-exempted entities). A municipality that
  Allegato III does not list is outside Art. 3 c. 6, though it can still be
  caught as an Allegato I or II type, or by a c. 7 decree. Art. 3 c. 14 is not
  an exit but changes the regime for banks and market infrastructures.

### Not read, therefore not asserted

- Any DPCM adopted under Art. 3 c. 7 or Art. 40 c. 2 (further public-administration
  categories, further identification criteria), or under Art. 40 c. 1 lett. a)
  (the safeguard-clause criteria of Art. 3 c. 4). Whether such decrees exist and
  change the lists above was not checked.
- The ACN determinations under Art. 40 c. 4 lett. b) and c. 5 lett. a). By
  Art. 40 c. 6 they are not public, so no individual identification or
  designation can be verified from a public source.

## Incident stages as art. 25 D.lgs. 138/2024 names them (verified 2026-10-28)

<!-- meta: theme=incident; type=reference,wrong-citation; date=2026-10-28; surfaces=data,ui,prompt; guard=packages/regulatory-data/test/incident-stage-names-statutes.test.ts -->

Read on Normattiva, `https://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:decreto.legislativo:2024-09-04;138~art25`,
retrieved 2026-10-28. The product called the 24-hour stage "Pre-allarme", the
Italian wording of the directive; the decree says "pre-notifica", sends every
stage to CSIRT Italia, and asks for a progress report every month.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Recipient: CSIRT Italia | art. 25, c. 5 | "i soggetti interessati trasmettono al CSIRT Italia:" | ✅ |
| 24 h: "pre-notifica" | art. 25, c. 5, lett. a) | "senza ingiustificato ritardo, e comunque entro 24 ore da quando sono venuti a conoscenza dell'incidente significativo, una pre-notifica" | ✅ |
| 72 h: "notifica dell'incidente" | art. 25, c. 5, lett. b) | "senza ingiustificato ritardo, e comunque entro 72 ore da quando sono venuti a conoscenza dell'incidente significativo, una notifica dell'incidente" (until 2026-11-22 the quote began at « entro 72 ore ») | ✅ |
| On request: "relazione intermedia" | art. 25, c. 5, lett. c) | "su richiesta del CSIRT Italia, una relazione intermedia sui pertinenti aggiornamenti della situazione" | ✅ |
| One month: "relazione finale" | art. 25, c. 5, lett. d) | "una relazione finale entro un mese dalla trasmissione della notifica dell'incidente di cui alla lettera b)" | ✅ |
| Still running: a MONTHLY progress report | art. 25, c. 5, lett. e) | "in caso di incidente in corso al momento della trasmissione della relazione finale di cui alla lettera d), una relazione mensile sui progressi e una relazione finale entro un mese dalla conclusione della gestione dell'incidente" | ✅ |

What the product does with it (2026-10-28): the IT incident config, the ACN
adapter, the incident draft prompt and the Italian fiche use "pre-notifica"
and name CSIRT Italia. The monthly cadence is stated in the progress label; the
engine still models one progress report, so monthly reminders are not sent.

## Defect: every Italian Article 23 control cited art. 26, the voluntary notification (fixed 2026-11-19)

<!-- meta: theme=incident; type=wrong-citation; date=2026-11-19; surfaces=data,ui,doc-gen,prompt; guard=packages/regulatory-data/test/art23-citations-name-the-entity-duty.test.ts -->

- **Why:** the one-line citation of the Article 23 controls read « DLgs
  138/2024 (decreto NIS) art. 25, 26 » for every organisation registered in
  Italy, in the assessment report, its export, the compliance view and the
  control lines of the generation prompt. Art. 26 opens a voluntary
  notification and imposes nothing.
- **Read on 2026-11-19, in full:** art. 25 and 26 in
  `docs/research/eur-lex/it-dlgs-138-2024.txt`.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| Voluntary notifications to the CSIRT Italia | art. 26, c. 1 | « possono essere trasmesse, su base volontaria, notifiche al CSIRT Italia » | verified |
| A voluntary notification imposes nothing | art. 26, c. 3 | « la notifica volontaria di cui al comma 1 non può avere l'effetto di imporre al soggetto notificante alcun obbligo a cui non sarebbe stato sottoposto se non avesse effettuato tale notifica » | verified |
| The CSIRT Italia answers the notifier | art. 25, c. 7 | « il CSIRT Italia fornisce una risposta al soggetto notificante, comprensiva di un riscontro iniziale sull'incidente significativo » | verified |

**What changed** (`countries/it.yaml`): art. 26 (commi 1 a 3) and art. 25
c. 7 carry `cite: false` and stay in the mapping. The citation reads « DLgs
138/2024 (decreto NIS) art. 25 », art. 25 being cited through its other
entries.



## The ACN incident PDF missed the 2026-10-28 correction (fixed 2026-10-29)

<!-- meta: theme=incident; type=surface-inconsistency,deadline-model; date=2026-10-29; surfaces=doc-gen,prompt,marketing; guard=apps/doc-gen/test/incident-forms-statute-terms.test.ts -->

The section above corrected the data, the adapter, the prompt and the fiche.
It did not reach the document an entity actually hands CSIRT Italia: doc-gen's
ACN incident form (`apps/doc-gen/src/templates/incident-acn.ts`) still headed
the 24-hour stage "Preallarme di incidente significativo", ran both clocks
"dalla rilevazione" (from detection, where art. 25, c. 5, lett. a) and b) run
them "da quando sono venuti a conoscenza dell'incidente significativo"), and
its cover read "NIS2 Art. 23 — Preallarme ACN" over an English "ACN Incident
Report". The tabletop prompt and the Italian getting-started line also said
"preallarme".

Now, with the verbatim of the table above:

- the form says "Pre-notifica", runs both clocks from awareness and prints
  that instant under its own label (core-api sends `becameAwareAt`, falling
  back to the detection time as the deadlines do);
- it cites art. 25, comma 5, lett. a), b) and d) of the decree, with the
  directive in parentheses;
- the final report runs "entro un mese dalla trasmissione della notifica
  dell'incidente di cui alla lettera b)" and names the monthly progress report
  of lett. e);
- the cover is the stage's own title over "Incidente significativo (articolo
  25 del D.lgs. 138/2024)".

The guard renders each stage through the real route.

## The normative-anchor token reached delivered documents (found and fixed 2026-11-05)

<!-- meta: theme=documents; type=surface-inconsistency; date=2026-11-05; surfaces=data,prompt,test; guard=apps/ai-service/test/template-token-never-delivered.test.ts -->

Not a legal fact: a defect in how a verified block reaches the document. It
is recorded here because this file is where the corpus of the generated
Italian documents is described (sections of 2026-08-25 and after), and because
the block concerned is the one that carries the measures of the Determinazione
ACN.

Since 2026-09-08 the « Ancoraggio normativo (Misure ACN) » section of five
document types is computed from the official catalogue, not written by the
model (`packages/regulatory-data/src/doc-corpus/it-normative-anchors.ts`). The
prompt asks the model for a section whose only content is the token
`{{ANCORAGGIO_NORMATIVO}}`, and the service puts the block in its place.

What was found: delivered documents in which the section the model wrote
still read `{{ANCORAGGIO_NORMATIVO}}`, while the verified block sat in a
second, unnumbered section of the same name inserted near the top.

Two defects, each harmless without the other:

1. The function that inserts a block (`apps/ai-service/src/lib/legal-frame.ts`)
   looked for the legal-frame token `{{QUADRO_LEGALE}}` whatever block it was
   given. The anchor went through it with a token of its own, so it never
   took the first path and always landed through the fallback on the heading.
2. The anchor's heading pattern did not accept a numbered heading, which the
   patterns of the legal frames all did. The model numbers its headings
   ("## 3. Ancoraggio Normativo (Misure ACN)"), the fallback missed, the block
   was appended after the first section and the token stayed where it was.

The only trace was an information-level log line
(`generate.document.normative_anchor_fallback_splice`), emitted for every
anchored document whether it went well or not. The on-demand audit
(`tools/doc-audit`) did not look for generation tokens.

Now:

- each block names the token it replaces (`placeholder`, on the legal frames
  and on the anchor) and the insertion reads it from the block, so a block
  cannot be inserted with another's token;
- the anchor's pattern accepts a numbered heading;
- a token still present when the document leaves the service is reported as
  an error with its name, in the log and to the error tracker. It is not yet
  a reason to refuse the document: the generation is not failed on it;
- `tools/doc-audit` flags a generation token as a high finding.

The guard drives the real route with the model replaced: for each of the five
anchored types under each of the three headings found, and for every
framework and document type with a model that returns every token it was
asked for. Before the correction it fails on the 15 anchored cases with the
raw token in the returned document.



## The sentence on individual fines had survived on three surfaces (found and fixed 2026-11-05)

<!-- meta: theme=sanctions,governance; type=law-misread,surface-inconsistency; date=2026-11-05; surfaces=data,mcp,marketing; guard=apps/web/test/fines-pages-articles-32-34.test.ts,packages/regulatory-data/test/transpositions-fines-follow-the-record.test.ts -->

The correction of 2026-07-26 above removed "ACN may impose individual fines on
members of the management body" from the reference line. The same statement
was still served from three other places, none of which that correction read:

- the deviation table (`packages/regulatory-data/src/transpositions.ts`,
  entry `it-individual-fines`), which the training slides print and which the
  MCP scope-check tool returns: "Italian transposition explicitly authorises
  the regulator (ACN) to impose individual administrative fines on members of
  the management body. As with France, this is a Member-State option the
  directive permits and Italy has exercised.";
- the English country page, twice: "Italy explicitly authorises individual
  administrative fines on members of the management body (Capo VI)" and, as
  the answer on sanctions, "ACN can additionally impose individual
  administrative fines on members of the management body.";
- the comment that heads the Italian reference in
  `transposition-references.ts`.

Why it was wrong: the rows of art. 38 above. Commi 9 and 11 fine the soggetto;
comma 6 aims at natural persons an accessory incapacity to hold management
functions, conditional on a diffida not complied with. The directive gives no
"option" to fine a person either (`eu.md`, "Articles 32 and 34 on
enforcement").

What they say now: the entry keeps its id and states the incapacity of
art. 38 c. 6 and that the fines hit the entity; the country page says the
same in both places. Neither says whether the incapacity reaches a soggetto
importante, which the row on the tension between commi 5 and 6 leaves open.
(They do since 2026-11-16, in the words of comma 6: the data in the section
« Defect: the data left open whether the incapacity of art. 38 c. 6 reaches
important entities », the country page in the section after it.)



## Defect: three surfaces gave ACN a threshold of users and hours for a significant incident (found and fixed 2026-11-05)

<!-- meta: theme=incident; type=fabrication,surface-inconsistency; date=2026-11-05; surfaces=marketing,data,doc-gen,ui,mcp; guard=packages/regulatory-data/test/it-significant-incidents-are-types.test.ts -->

ACN defines the basic significant incidents by type of evidence: the four rows
of the section "Allegati 3–4" above, IS-1 to IS-3 for important entities and
IS-1 to IS-4 for essential ones. The annexes carry no percentage of users and
no number of hours.

Three surfaces stated a threshold all the same, each next to a correct
description of the four types:

| Surface | What it stated | Who read it |
|---|---|---|
| `packages/regulatory-data/src/country-configs/transposition-references.ts`, the national requirements of Italy, in English, French, Italian, German and Portuguese | "ACN publishes quantitative thresholds (e.g. > 25% of users affected, > 4 hours of downtime on a critical service) that operationalise the Article 23 'significant incident' trigger" | the national requirements panel of the application, and the fallback documents of Italian organisations, which print the list |
| `packages/regulatory-data/src/transpositions.ts`, deviation row `it-acn-thresholds` | "ACN publishes indicative thresholds for what counts as a significant incident" with the same two figures, cited as "ACN, soglie di significatività" | the MCP scope check and the national block of the training slides |
| `apps/web/src/lib/countries-seo.ts`, the public English page on Italy | the same sentence, with the advice to "benchmark your incident-classification logic against those published soglie di significativita" | anyone |

No ACN text on record carries those figures. The training courses gave the
same two figures to ACN in four languages, to the BSI in German and to INCIBE
in Spanish (`eu.md`, the defect section on the training courses), which is how
the invention was noticed.

The harm is specific: an entity that believes in a threshold does not notify
an incident below it, and IS-1 has no size at all. A loss of confidentiality
towards the outside is notifiable whatever the number of users.

Corrected the same day: the entry is removed from the national requirements,
where the entry on IS-1 to IS-4 already says what applies; the deviation row
becomes `it-acn-incident-types` and describes the four types and who each
applies to; the public page describes them as well.



## What the scope check says on public administration (2026-11-05)

<!-- meta: theme=scoping; type=scope-error; date=2026-11-05; surfaces=data,prompt; guard=packages/regulatory-data/test/national-size-tests.test.ts,apps/ai-service/test/auto-scoping-national-rules.test.ts -->

The class of each level did not change. The sentences were the directive's. A
regional body is now said to be in scope under art. 3 c. 6 and Allegato III c. 1
lett. b, and a local one under Allegato III c. 1 lett. c, a listed body being
assumed because the inputs do not say. A municipality that is not listed is
outside art. 3 c. 6, so the local verdict can overstate.

## The public-administration configuration said otherwise (fixed 2026-11-05)

<!-- meta: theme=scoping; type=wrong-citation,law-misread; date=2026-11-05; surfaces=data,ui; guard=packages/regulatory-data/test/public-admin-it-follows-the-decree.test.ts -->

The onboarding form for a public body reads `PUBLIC_ADMIN_IT`
(`packages/regulatory-data/src/country-configs/public-admin.ts`). Read against
the rows above, it was wrong on five points, in five languages.

| It said | The decree says |
|---|---|
| "art. 3 c. 8" brings public administration into scope | Art. 3 c. 6, with Allegato III. Art. 3 c. 8 is Allegato IV, once identified |
| Comuni come in above a population threshold "set by ACN determinazione" | Allegato III c. 1 lett. c) writes it: above 100,000 inhabitants, or a regional capital. ACN sets nothing |
| Every region is essential | A region is important unless ACN identifies it as essential (Art. 6 c. 2 and c. 3). Only the central administrations of lett. a) are essential by the decree (Art. 6 c. 1 lett. e)) |
| Provinces, metropolitan cities and universities are `public_relevant_a` | That class is Portuguese. It does not exist in the decree. An ordinary provincia is not listed; a metropolitan city is, as important; a university falls under Allegato IV n. 2, once identified |
| An ASL or an AO is essential because of the health sector | Allegato III c. 1 lett. c) n. 4 lists the Aziende sanitarie locali, as important unless designated. Allegato III does not name the aziende ospedaliere |

Two sentences had no source and are gone: that NIS 2 evidence is "increasingly
part of the Corte's programmed controls", and that ANAC "increasingly inspects"
cybersecurity posture.

**Open.** The configuration's identifier notes (codice IPA, codice fiscale) and
the sentences on the Portale Servizi are not read against an official source in
this file. An azienda ospedaliera is assessed on the health sector of Allegato
I, whose row this file does not quote.

## The Italian fiche read again: an entry into force two days late, and a sentence on persons the correction of 5 November had not reached (2026-11-14)

<!-- meta: theme=statute,sanctions,registration; type=status-error,law-misread,surface-inconsistency; date=2026-11-14; surfaces=marketing; guard=apps/web/test/country-italy-fiche.test.ts -->

- **Why:** the Italian fiche (`apps/web/src/lib/countries/italy.ts`) printed
  "Ultima verifica: 2026-06-01" and a next reading due after 2026-09-01 (audit
  of 2026-11-13, finding M3).
- **Sources read on 2026-11-14 (02:51 to 02:55 UTC):**
  - the act's page in the Gazzetta Ufficiale,
    https://www.gazzettaufficiale.it/eli/id/2024/10/01/24G00155/sg ;
  - ACN, https://www.acn.gov.it/portale/en/nis/la-normativa (and its Italian
    version), `/obblighi`, `/modalita-specifiche-base` ;
  - https://www.csirt.gov.it (answers).

### What the fiche said, and what the sources say

| The fiche said | The source says | Verbatim |
|---|---|---|
| "In vigore dal 18 ottobre 2024", three times, and `inForce: 2024-10-18` | 16 October 2024 | Gazzetta: "(GU Serie Generale n.230 del 01-10-2024)", "Entrata in vigore del provvedimento: 16/10/2024". ACN: "16 October 2024: entry into force". |
| "L'ACN può inoltre sanzionare individualmente i membri degli organi di gestione", inside the note on the amounts of the fines, and "L'ACN può sanzionare anche i membri degli organi di gestione" | the fines hit the soggetto ; a person may get an accessory incapacity | the rows of art. 38 above (c. 9, c. 11 and c. 6), read in the Gazzetta on 2026-07-26 and 2026-10-14 |
| the first registration window "si è svolta dal 1° dicembre 2024 al 28 febbraio 2025" | ACN's pages give the yearly window and no opening date of the first one | "Every year, from 1 January to 28 February, all public and private entities to which the legislation applies must register" |

Every other surface already said 16 October: the tracker row, the
transposition entry, the English page, the Italian landing and the
diagnostic. The fiche alone was two days late, and it is the page that prints
a date of verification.

The sentence on persons is the one the section of 2026-11-05 above corrected
on three surfaces. That correction searched the English sentence. The Italian
fiche said the same thing in Italian and was not read.

The fiche and the English page now give the close of the first window (28
February 2025) and the yearly windows of the decree: registration from 1
January to 28 February (art. 7 c. 1), update from 15 April to 31 May (art. 7
c. 4), list of activities and services from 1 May to 30 June (art. 30 c. 1).

### Confirmed unchanged

| Fact on the fiche | ACN, read that day |
|---|---|
| Basic incident notification about nine months after the list of April 2025 | "Within 9 months of receiving notice of their inclusion on the national NIS list […] The deadline for reporting was January 2026." |
| Basic security measures about eighteen months after | "Within 18 months of receiving notice of their inclusion on the national list of NIS entities […] The deadline for implementantation is October 2026." |
| The determination in force for the basic specifications | "ACN Resolution No. 379907/2025" |
| The yearly update | "NIS entities must update their information annually between 15 April and 31 May." |

**Seen.** ACN's English page still names Decision No. 127437/2026 for the
platform ; its Italian page names "Determinazione ACN 314287/2026", which the
section on the platform above already records as the act in force. The English
page also lists No. 127434/2026 (deadlines for 2026) and No. 155238/2026
(categorisation of activities and services).

### Due again

After 2027-02-14.

## Defect: the native Italian course reserved the incapacity to hold management functions to essential entities, drew the two tiers by annex and called supervision « proattiva » and « reattiva » (fixed 2026-11-16)

<!-- meta: theme=sanctions,scoping,governance; type=law-misread,scope-error,overclaim,surface-inconsistency; date=2026-11-16; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

- **Why:** the review of the Management Body track (eu.md, « Defect: the
  Management Body track told boards what "the regulator inspects first" [...] »)
  showed that art. 38 c. 6 reaches important entities. Searching the courses
  for that fact, and not for one sentence, led to the native Italian course
  (`marketing/training/foundations-misure-acn`, four modules, published),
  whose modules 1 and 2 taught the contrary.
- **Source read on 2026-11-16:** the decree as published in the Gazzetta
  Ufficiale, on file as `docs/research/eur-lex/it-dlgs-138-2024.txt`: art. 6,
  art. 23 and art. 34 to 38, each read in full.

| The course said | Citation | Original wording | Now |
|---|---|---|---|
| « Misure interdittive (dirigenti) \| Possibili nei casi gravi reiterati \| No » (module 1, table); « Nei casi gravi e reiterati, per i soggetti essenziali sono possibili **misure interdittive** a carico dei dirigenti » (module 2, slide 6); question 5 asked which consequence « può colpire i dirigenti dei soggetti ESSENZIALI nei casi gravi e reiterati, ma non quelli dei soggetti importanti » | art. 38 c. 6 | "Qualora il soggetto non adempia nei termini stabiliti dalla diffida di cui all'articolo 37, commi 6 e 7, l'Autorità nazionale competente NIS può disporre nei confronti delle persone fisiche di cui al comma 5 del presente articolo, ivi inclusi gli organi di amministrazione e gli organi direttivi di cui all'articolo 23 dei soggetti essenziali e dei soggetti importanti, nonché di quelle che svolgono funzioni dirigenziali a livello di amministratore delegato o rappresentante legale di un soggetto essenziale o importante, l'applicazione della sanzione amministrativa accessoria della incapacità a svolgere funzioni dirigenziali all'interno del medesimo soggetto." | The condition is the warning not complied with in time, and both tiers are named. Question 5 keeps its id and its correct option and asks when the authority can order the incapacity, and for whom |
| (the same lines: what is reserved to essential entities) | art. 38 c. 4 | "sospendere temporaneamente un certificato o un'autorizzazione relativi a una parte o alla totalità dei servizi o delle attività pertinenti svolti dal soggetto essenziale" | The sentence under the table and the explanation of question 5 give the suspension as what art. 38 reserves to essential entities |
| « Allegato \| I (+ III, IV) \| II (+ III, IV) » as the two tiers; « La maggior parte delle PMI rientra tra i **soggetti importanti** »; « MSP » as an example of an important entity | art. 6 c. 1 lett. a), c. 3; Allegato I, sector 9 | "i soggetti di cui all'allegato I che superano i massimali per le medie imprese"; "sono considerati soggetti importanti i soggetti di cui all'articolo 3 che non sono considerati essenziali"; "Fornitori di servizi gestiti" | A row « Chi (art. 6) » with the cases of c. 1 and 2; « Una media impresa è un soggetto **importante**, salvo che ricorra uno dei casi dell'art. 6, commi 1 e 2 »; the examples of the six-language Foundations 1 |
| « **Proattiva** — l'ACN può verificare anche senza causa » and « **Reattiva** — l'ACN interviene dopo un incidente o una segnalazione » | art. 36 c. 1 lett. b), c. 2; art. 37 c. 3 lett. a) | "ispezioni in loco e a distanza, compresi controlli casuali"; "Nei confronti dei soggetti importanti, i poteri di verifica e ispettivi si applicano unicamente qualora l'Autorità nazionale competente NIS acquisisca o riceva elementi di prova, indicazioni o informazioni che suggeriscano possibili violazioni del presente decreto"; "non può prescrivere l'esecuzione periodica di audit di sicurezza ai soggetti importanti" | The row gives both paragraphs of art. 36 and the rule on periodic audits; question 3 of module 1 follows |
| « **La responsabilità non è delegabile per intero al reparto IT.** »; « l'organo deve poter dimostrare di aver approvato, supervisionato e compreso le misure » | art. 23 c. 1 | "a) approvano le modalità di implementazione delle misure di gestione dei rischi per la sicurezza informatica [...]; b) sovrintendono all'implementazione degli obblighi di cui al presente capo e di cui all'articolo 7; c) sono responsabili delle violazioni di cui al presente decreto" | The slide gives the three letters, the training of c. 2 and the information of c. 3; keeping the trace of what the body approved is « Questo corso raccomanda » |
| « **Due livelli. Stesse misure di base.** » | ACN determination n. 379907/2025, Allegati 1 and 2 (verified in the first section of this file) | 37 measures and 87 requirements for important entities, 43 and 116 for essential ones | « Stessi obblighi. Requisiti, vigilanza e sanzioni graduati. » |

The catalogue description of module 3 promised « gli artefatti che un ispettore
esamina ». The module says nothing of the kind, and no source says what an
inspector examines: the description now lists what the module contains.

### Three words that were not the decree's (review of the pull request)

The session that reviews the seeders read the change against the same file of
the decree and pointed at three wordings. Each was checked, then corrected.

- **« perimetro »** for the scope (« Chi è nel perimetro », « Lei è nel
  perimetro », and the new row). In the decree the word occurs 30 times and
  always names the « perimetro di sicurezza nazionale cibernetica », a
  separate regime (decree-law n. 105 of 2019; art. 33, « Coordinamento con la
  disciplina del perimetro di sicurezza nazionale cibernetica »). The scope
  is « ambito di applicazione » (17 occurrences; 45 in the directive's
  Italian version, where « perimetro » does not occur). An entity that is in
  the national perimeter reads the word as that regime. The course now says
  « ambito di applicazione ».
- **What the bodies oversee.** The rewritten slide said "the obligations of
  the decree". Art. 23 c. 1 lett. b): « sovrintendono all'implementazione
  degli obblighi di cui al presente capo e di cui all'articolo 7 », that is
  chapter IV (risk management and incident notification) and the
  registration.
- **« servizi pubblici di comunicazione elettronica »** in the new row. Art. 6
  c. 1 lett. c): « i fornitori di reti pubbliche di comunicazione elettronica
  e i fornitori di servizi di comunicazione elettronica accessibili al
  pubblico ». The same row of the six-language Italian Foundations 1 and
  Management Body 1 takes the words of the directive's Italian version.

Two additions from the same reading: the incapacity of art. 38 c. 6 also
names « quelle che svolgono funzioni dirigenziali a livello di amministratore
delegato o rappresentante legale », and the ceiling is the Recommendation's
« totale di bilancio ».

### The guard

`apps/web/test/training-follows-the-texts.test.ts` holds the slides and
quizzes of the four modules to ten rules (the sentences above, and two rules
of the Foundations family), requires that modules 1 and 2 give eight passages
found in the decree's file, both tiers on the slide and in the question that
teach art. 38 c. 6, and holds the four catalogue descriptions. With the
previous text of the seven files, 9 of the 445 tests fail.

### What is left

- Modules 3 and 4 follow the ACN determinations (n. 379907/2025 for the
  measures, the determination on incident notification). They were not read
  against those texts for this change.
- Slide 5 of module 1 (the three scope filters, art. 3 and 5) was not re-read.
- ~~The nine native Foundations courses of the other frameworks were written
  the same way and have not been read against their national acts.~~
  **Corrected on 2026-11-16:** that sentence was written without opening the
  other records. Three courses did carry the same slide on the two tiers, the
  Polish, the French and the Portuguese one (poland.md and eu.md, same day).
  The others do not, and most had been read against their national texts, or
  written from the verified lines of their record, before: CyFun in its three
  languages (belgium.md, 2026-10-29), the Greek course (greece.md,
  2026-10-29), the Croatian one (croatia.md, 2026-11-14 and 2026-11-15),
  IT-Grundschutz (germany.md, 2026-11-15), and the Portuguese course itself
  (portugal.md, 2026-11-15). The records show no such reading for two: the
  Spanish ENS course (eu.md says so on 2026-11-15) and the French ReCyF
  course beyond the slide corrected on 2026-11-16.
- ~~The six-language Italian courses say « perimetro » for the scope on 108
  lines of the slides and quizzes of 33 files (« nel perimetro » 48 times).
  It belongs to the Italian vocabulary pass, with « organo di
  amministrazione » and « organo di gestione » (eu.md).~~ **Closed on
  2026-11-16:** the lines were read one by one (next section). The word named
  the scope on 72 lines of 25 files, READMEs included, and names another
  perimeter on the 73 others. The choice between « organo di
  amministrazione » and « organo di gestione » is still open.



## Defect: the Italian courses called the scope of NIS2 « perimetro », the name of another regime in Italian law (fixed 2026-11-16)

<!-- meta: theme=scoping; type=i18n,surface-inconsistency; date=2026-11-16; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

- **Why:** the previous section corrected the word in the native Italian
  course and left the six-language courses. Their Italian versions
  (`marketing/training/*-it`, eight folders, 90 files: slides, quizzes,
  READMEs) were read on 2026-11-16, every line that carries the word.
- **Sources:** the directive's Italian version, on file as
  `docs/research/eur-lex/nis2-it.txt`, and the decree,
  `docs/research/eur-lex/it-dlgs-138-2024.txt`.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The scope of the directive is « ambito di applicazione » | Directive (EU) 2022/2555, Italian version, Article 2 (heading), 45 occurrences in the text | "Articolo 2 Ambito di applicazione"; "rientrano nell'ambito di applicazione della presente direttiva" | ✅ |
| The directive's Italian version does not use « perimetro » | the same file | 0 occurrences | ✅ |
| The decree has the same word for its scope | D.lgs. 138/2024, art. 3 (heading), 17 occurrences | "Art. 3. Ambito di applicazione" | ✅ |
| In the decree « perimetro » is the national cybersecurity perimeter, a separate regime | D.lgs. 138/2024, 30 occurrences: 14 in full, 16 in the short name of decree-law n. 105 of 2019 | "perimetro di sicurezza nazionale cibernetica"; "decreto-legge perimetro" | ✅ |
| What is on the perimeter's list is outside the decree; the entity's other systems stay under it | D.lgs. 138/2024, art. 33 c. 1 lett. b) | "alle reti, ai sistemi informativi e ai servizi informatici inseriti nell'elenco di cui all'articolo 1, comma 2, lettera b), del decreto-legge n. 105 del 2019, non si applicano le disposizioni di cui al presente decreto. Restano fermi gli obblighi del presente decreto per i sistemi informativi e di rete diversi da quelli di cui al primo periodo" | ✅ |
| The network code on cybersecurity has perimeters of its own, under that name | Delegated Regulation (EU) 2024/1366, Italian version, Article 3 points 6 and 27, Article 26(4)(c)(iv); fetched from EUR-Lex on 2026-11-15, on file as `docs/research/eur-lex/nccs-it.txt` | "«perimetro di alto impatto»: il perimetro definito da un soggetto elencato all'articolo 2, paragrafo 1, che contiene tutti gli asset ad alto impatto, nel quale l'accesso agli risorse può essere controllato e che definisce l'ambito di applicazione dei controlli minimi di cibersicurezza"; "definisce i perimetri ad alto impatto e a impatto critico" | ✅ |

The two regimes meet in art. 33 of the decree, and there the word says the
opposite of what the courses meant. For an entity under both, the networks
and systems on the perimeter's list are those the NIS decree does not apply
to. A course that asks « Siamo nel perimetro? » to mean "does NIS2 apply to
us" uses the name of one regime for the scope of the other.

The word was on 145 lines of 42 files. It named the scope on 72 of them (36
in slides, 29 in quizzes, 7 in READMEs; 79 occurrences): 19 in Foundations,
21 in the primer, 15 in the Management Body track, 4 in the IT track, 7 in
the energy track, 1 in manufacturing, 5 in water.

| The courses said | Now |
|---|---|
| « Chi è nel perimetro » (Foundations 1, slide 5), « Siamo nel perimetro? Tre filtri che il consiglio deve passare » (Management Body 1) | « Chi rientra nell'ambito di applicazione », « Rientriamo nell'ambito di applicazione? » |
| « soggetti nel perimetro », « un cliente nel perimetro », « Essere stati fuori perimetro con la NIS1 » | « soggetti che rientrano nell'ambito di applicazione », « un cliente che rientra nell'ambito di applicazione », « Essere stati fuori dall'ambito di applicazione della NIS1 » |
| « Definire il perimetro » as the first step of the primer's path, and in the four options of its question | « Verificare l'ambito di applicazione »: an entity does not define the scope of the directive, it checks whether it falls within it |
| « in perimetro al di sopra della soglia dimensionale » (energy and water, module 1) | « nell'ambito di applicazione al di sopra della soglia dimensionale » |
| « nel vostro perimetro NIS2 » in three slide headings, where the English says "your NIS2 footprint" | « nel vostro footprint NIS2 », the loanword the Italian water track already had |
| Two lines of the IT track on what a measure covers: « è nel perimetro », « sono nel perimetro ma non pietre angolari » | « rientra nell'ambito della misura », « rientrano nell'ambito dell'MFA ma non sono pietre angolari » |

Two catalogue descriptions of the energy track
(`apps/core-api/scripts/seed-energy-track-course.ts`) had the word: « come OT
in perimetro » is now « come OT soggetta alle misure », and « Enuncia il
perimetro e il calendario di ciascun regime » is « Enuncia l'ambito di
applicazione e il calendario di ciascun regime ».

What stays, on 73 lines: the word where it names another perimeter and says
which. The four physical perimeters of the water track (« perimetro 1 »,
« recinzione perimetrale »), a network perimeter, the extent of a restore
test, of a token, of a certificate, of a measure (« nel perimetro di questa
misura »), and the « perimetri ad alto impatto e a impatto critico » of the
energy track. Those are the words of the network code on cybersecurity: its
Italian version defines the two perimeters in Article 3 (last row of the
table) and, there, even says that each "defines the scope" of its controls
with « ambito di applicazione ».

### The guard

`apps/web/test/training-follows-the-texts.test.ts`, three tests. One rule
reads every line of the eight Italian folders and of the seeders: the word
qualified by « NIS2 », or used alone after « nel », « in », « fuori » and
after the verbs the courses had. A complement that says which perimeter (« del
logging », « di sottostazione », « ad alto impatto », a number) is left alone.
A second test requires « ambito di applicazione » in eight files that draw
the scope, and reads in the two source files that the directive never has
« perimetro », that both texts head their scope article « Ambito di
applicazione », and the passage of art. 33. It also reads the two definitions
of the network code and requires its words in energy module 4. With the
previous text of the 26 files, 2 of the 459 tests fail, and the first lists
the 72 lines. With the previous text of the seeder alone, 1 fails and lists
the two descriptions.

### What is left

- The choice between « organo di amministrazione » (art. 23 of the decree)
  and « organo di gestione » (the directive's Italian version) in the same
  courses (eu.md).



## Defect: the data left open whether the incapacity of art. 38 c. 6 reaches important entities, glossed « accessoria », and called the national perimeter an overlay (fixed 2026-11-16)

<!-- meta: theme=sanctions,scoping; type=law-misread,surface-inconsistency; date=2026-11-16; surfaces=data,mcp,ui,test; guard=packages/regulatory-data/test/italy-incapacity-and-perimeter.test.ts -->

- **Why:** the native Italian course was corrected this morning (two sections
  above) to teach that art. 38 c. 6 names important entities. The same fact
  was looked for in the data the product serves, not in the courses alone.
- **Source read on 2026-11-16:** the decree on file
  (`docs/research/eur-lex/it-dlgs-138-2024.txt`): art. 33, art. 37 commi 6
  and 7, art. 38 commi 4 to 7, each read in full. Article 32(5)(b) of the
  directive in its English, French, Italian, German and Portuguese versions
  (`docs/research/eur-lex/nis2-*.txt`), for the names of the roles.

| The data said | Where | The decree | Now |
|---|---|---|---|
| "the incapacity to hold management functions within the same entity, which ACN may order where the entity does not comply with a formal notice [...]. This is the route of NIS2 art. 32(5)(b)" | `transpositions.ts`, `it-individual-fines` (served by the MCP `scope_check` tool and by the course slides) | art. 38 c. 6: "può disporre nei confronti delle persone fisiche di cui al comma 5 del presente articolo, ivi inclusi gli organi di amministrazione e gli organi direttivi di cui all'articolo 23 dei soggetti essenziali e dei soggetti importanti, nonché di quelle che svolgono funzioni dirigenziali a livello di amministratore delegato o rappresentante legale di un soggetto essenziale o importante, l'applicazione della sanzione amministrativa accessoria della incapacità a svolgere funzioni dirigenziali all'interno del medesimo soggetto. Tale sospensione temporanea è applicata finché il soggetto interessato non adotta le misure necessarie a porre rimedio alle carenze o a conformarsi alle diffide" | The entry names both classes, says that ACN orders it itself and that it is temporary, and says where the decree departs from the directive: Article 32(5)(b) has the measure for essential entities only and has the authority ask the competent bodies or courts for it |
| "It is expressly ACCESSORY, so it attaches to a principal sanction rather than standing on its own", in five languages | `country-configs/transposition-references.ts` (shown in the app, given in English to the document generator) | The decree calls it « sanzione amministrativa accessoria » and gives one condition: « Qualora il soggetto non adempia nei termini stabiliti dalla diffida di cui all'articolo 37, commi 6 e 7 ». It says nothing of a principal sanction | The five sentences give the decree's word, the condition, the persons named, and the end of the measure. The gloss is gone |
| "Perimetro di Sicurezza Nazionale Cibernetica overlay: a sectoral cybersecurity perimeter predates NIS 2 and may pull additional controls on top of the directive baseline [...]. Entities should check whether they appear in the perimeter's annexed list", in five languages | the same file | art. 33 c. 1: "a) gli obblighi di gestione del rischio per la sicurezza informatica e di notifica di incidente previsti dal decreto-legge 21 settembre 2019, n. 105 [...] sono considerati almeno equivalenti a quelli previsti dal presente decreto; b) alle reti, ai sistemi informativi e ai servizi informatici inseriti nell'elenco di cui all'articolo 1, comma 2, lettera b), del decreto-legge n. 105 del 2019, non si applicano le disposizioni di cui al presente decreto. Restano fermi gli obblighi del presente decreto per i sistemi informativi e di rete diversi da quelli di cui al primo periodo; c) i soggetti di cui all'articolo 1, comma 2-bis, del decreto-legge n. 105 del 2019, non sono sottoposti agli obblighi di notifica di cui all'articolo 25 del presente decreto per gli incidenti riconducibili a una notifica effettuata ai sensi dell'articolo 1, comma 3, del medesimo decreto-legge" | The five sentences give letters a), b) and c). Not an overlay: for the listed networks, systems and services the decree does not apply at all, and it applies to the others |
| "i sistemi inseriti nell'elenco PSNC sono esonerati da alcune obbligazioni materiali NIS2" | `nis2-mappings/scope/it.yaml`, help of the first question (no caller at runtime) | art. 33 c. 1 lett. b), above | The help gives letter b) and letter a) |

**The tension between commi 5 and 6 stays in the text.** Comma 5 opens with
« Qualsiasi persona fisica responsabile di un soggetto essenziale », and
comma 6 refers to « le persone fisiche di cui al comma 5 » before naming the
bodies of both classes. The product states the words of comma 6, in their
order: the natural persons of comma 5 first, then the two inclusions (a first
draft started at the bodies, which gave two inclusions for the whole list;
corrected when the change was reviewed). It does not say how ACN or a court
reads the two commi together, and no decision was looked for.

Letter c) of art. 33 is given as the decree writes it, a duty that does not
apply (« non sono sottoposti agli obblighi di notifica di cui all'articolo
25 [...] per gli incidenti riconducibili a una notifica effettuata ai sensi
dell'articolo 1, comma 3 »), not as its effect ("not notified again").

**The names of the roles** in the French, German and Portuguese sentences are
those of the directive's own language versions for Article 32(5)(b):
« responsabilités dirigeantes à un niveau de directeur général ou de
représentant légal », „Leitungsaufgaben auf Geschäftsführungs- bzw.
Vorstandsebene oder Ebene des rechtlichen Vertreters“ (the recital's words),
« funções de gestão a nível de diretor executivo ou de representante legal ».
The Italian sentence takes the decree's.

### What is left

- The decree-law n. 105 of 2019 is not on file. What the product says of the
  perimeter is therefore limited to what art. 33 of the decree says of it.
- Four instructions of the Italian curated prompt library name the perimeter
  (`packages/prompts/src/templates/it/documents.ts`, among them « cumulativi,
  non sostituibili » for the two sets of obligations, which letter a) and
  letter b) do not say). Nothing in the generation path reads that library
  (`docs/reference/document-catalogue-map.md`, place 6), so they reach no
  generated document, and the instructions that do generate
  (`apps/ai-service/src/lib/native-doc-prompts.ts`) never name the perimeter:
  checked on 2026-11-16. They are left for the day that library is wired or
  removed.
- ~~`nis2-mappings/regimes-interaction.yaml`, which the scope file points to,
  was not read against art. 33 for this change.~~ **Read and corrected the
  same day.** Its entry `psnc-it` gave the perimeter a « PRÉSOMPTION DE
  CONFORMITÉ », a single audit, a « notification SIMPLIFIÉE » under « art. 32
  du DLgs », about 150 registered soggetti and five duties of the decree-law
  (self-assessment, incident notification on its own deadlines, specific
  audits, accredited suppliers, prior notice of critical purchases as an
  extended « golden power »): none of it is in art. 33, and the decree-law is
  not on file. The
  entry now quotes letters a) to d) of art. 33 c. 1 (letter d): information on
  these soggetti « possono essere escluse dagli obblighi di comunicazione di
  cui all'articolo 22 »), says the decree-law is not on file, and its relation
  is `partial_carve_out`, a value added to the file's taxonomy. The art. 33
  entry of `countries/it.yaml` read « esonerati dagli obblighi DLgs (lett. b)
  e c) »: letter b) is about the listed systems and letter c) about the
  notification of art. 25, and it now gives the four letters apart. Neither
  file reaches a customer: no application code calls `getRegimesInteraction`,
  and the generation prompt takes from the country file its law, authority,
  dates, CSIRT and `document_context`, not the article descriptions (checked
  on 2026-11-16, `formatCountryPromptContext` in `nis2-mappings/loader.ts`).
  The same guard holds both.

## Defect: the fiche gave important entities the essential entities' registration band, and did not say whom comma 6 names (fixed 2026-11-16)

<!-- meta: theme=sanctions,registration; type=law-misread,surface-inconsistency; date=2026-11-16; surfaces=marketing; guard=apps/web/test/country-italy-fiche.test.ts -->

- **Why:** once the data said whom comma 6 names (section above), the two
  surfaces that state the fines to visitors were read again against art. 38:
  the Italian fiche (`apps/web/src/lib/countries/italy.ts`) and the public
  English page on Italy (`apps/web/src/lib/countries-seo.ts`).
- **Source read on 2026-11-16:** the decree on file
  (`docs/research/eur-lex/it-dlgs-138-2024.txt`), art. 38 commi 5, 6, 9, 10
  and 11, each in full.

| The surface said | Where | The decree | Now |
|---|---|---|---|
| « La mancata registrazione entro il termine è sanzionata a parte (fino allo 0,1% del fatturato, art. 38 commi 10-11) », on the row of the soggetti importanti | fiche, `fines` | comma 11: "a) per i soggetti essenziali, con sanzioni amministrative pecuniarie fino a un massimo dello 0,1% del totale del fatturato annuo su scala mondiale" … "b) per i soggetti importanti, con sanzioni amministrative pecuniarie fino a un massimo dello 0,07% del totale del fatturato annuo su scala mondiale" | each row gives its own class's band: 0,1 % for the essential entities, 0,07 % for the important ones |
| « La mancata registrazione entro il termine è sanzionata separatamente, fino allo 0,1% del fatturato. » | fiche, FAQ « Quali sono le sanzioni in Italia? » | the same two letters | both bands, each with its class; the English page gives them too, as 0.1 % and 0.07 % |
| « nei confronti delle persone fisiche l'ACN può disporre, in via accessoria, l'incapacità a svolgere funzioni dirigenziali all'interno del medesimo soggetto (art. 38, comma 6) », on the row of the essential entities and in the FAQ; « Against a natural person, ACN can order an accessory sanction », on the English page | fiche, English page | comma 6: "nei confronti delle persone fisiche di cui al comma 5 del presente articolo, ivi inclusi gli organi di amministrazione e gli organi direttivi di cui all’articolo 23 dei soggetti essenziali" … "e dei soggetti importanti, nonché di quelle che svolgono funzioni dirigenziali a livello di amministratore delegato o rappresentante legale di un soggetto essenziale o importante, l’applicazione della sanzione amministrativa accessoria della incapacità a svolgere funzioni dirigenziali all’interno del medesimo soggetto" | the condition (the diffida not complied with), the persons in the order of comma 6, the decree's « sanzione amministrativa accessoria » in place of « in via accessoria », and, in the FAQ and on the English page, the end of the measure; the row of the important entities says that comma 6 reaches their bodies |

The data the product serves already gave both bands
(`packages/regulatory-data/src/country-configs/transposition-references.ts`,
the Italian legal frame of the document generator
`packages/regulatory-data/src/doc-corpus/it-quadro-legale.ts`), and so did
the table of art. 38 at the top of this file: the fiche alone put the
essential entities' figure on the row of the important ones. Its
`lastVerified` stays 2026-11-14: the rest of the fiche was not read again.

The guard reads comma 11 in the stored decree and takes both figures from
it, then requires each row, the FAQ and the English page to give them to
the right class, and comma 6's persons in the words above. Nine mutations,
all detected.

## Defect: the legal frame of the Italian documents cited the registration band at comma 10, and no surface stated comma 13 (fixed 2026-11-17)

<!-- meta: theme=sanctions,registration; type=wrong-citation,law-misread; date=2026-11-17; surfaces=doc-gen,data,docs,marketing; guard=apps/web/test/country-italy-fiche.test.ts,packages/regulatory-data/test/it-registration-sanction-surfaces.test.ts,packages/regulatory-data/test/it-quadro-legale.test.ts -->

- **Why:** found while building a reference set for measuring generated
  documents: the legal frame spliced into every Italian document for a
  soggetto essenziale cited « (art. 38 c. 10) » for the 0,1 % band, while the
  row of the soggetti importanti cited c. 11.
- **Source read on 2026-11-17:** the decree on file
  (`docs/research/eur-lex/it-dlgs-138-2024.txt`, GU Serie generale n. 230 of
  01/10/2024), art. 38 commi 8 to 14, each in full.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Comma 10 **lists the violations**; it states no amount | art. 38 c. 10 | « Con le sanzioni amministrative pecuniarie di cui al comma 11 sono punite le seguenti violazioni: a) mancata registrazione, comunicazione o aggiornamento delle informazioni ai sensi dell'articolo 7, commi 1, 3, 4, 5 e 7; … » (lett. a) to f): registration, ACN's procedures, the art. 30 list, certification schemes and the domain-name database and sectoral rules, collaboration with ACN, collaboration with CSIRT Italia) | ✅ |
| The amounts are in comma 11: **0,1 %** for the essenziali, **0,07 %** for the importanti, the minimums of comma 9 still applying | art. 38 c. 11 lett. a) and b) | « Le violazioni di cui al comma 10, fermi restando i minimi edittali di cui al comma 9, sono punite: a) per i soggetti essenziali, … fino a un massimo dello 0,1% … b) per i soggetti importanti, … fino a un massimo dello 0,07% » | ✅ |
| ⚠️ **A missing or late registration is not confined to that band** | art. 38 c. 13 | « In caso di mancata o tardiva registrazione di cui all'articolo 7, sono comunque contestate tutte le violazioni previste dai commi 8 e 10 del presente articolo, e si applica la sanzione prevista per la violazione più grave aumentata fino al triplo. » | ✅ |
| Repetition raises the sanction **up to** double or triple, not by a fixed factor | art. 38 c. 12 | « la sanzione prevista per la violazione è aumentata fino al doppio » / « si applica la sanzione prevista per la violazione più grave aumentata fino al triplo » | ✅ |

What it corrects:

| Surface | Said | Now |
|---|---|---|
| Legal frame of the Italian documents, essenziali (`packages/regulatory-data/src/doc-corpus/it-quadro-legale.ts`) | « fino a un massimo dello 0,1% del fatturato (art. 38 c. 10) » | the band cited at c. 11 lett. a), the violations at c. 10, then comma 13 |
| Same, importanti | « fino a un massimo dello 0,07% del fatturato (art. 38 c. 11) » | c. 11 lett. b), the violations at c. 10, then comma 13 |
| Both rows | « il mancato adempimento degli obblighi di registrazione è sanzionato in una fascia separata » and nothing more | the sentence keeps the band and adds comma 13 close to its words, without reading anything into it |
| Mapping of the decree (`packages/regulatory-data/src/nis2-mappings/countries/it.yaml`) | commi 8, 9, 10-11, 12, 14 and 15; comma 13 absent; comma 12 « sanzione raddoppiata », « triplicata » | comma 13 added with its text; comma 12 « aumentata fino al doppio », « fino al triplo » |
| The table of the section « Sanctions — D.Lgs 138/2024, art. 38 » | « Failure to register: a SEPARATE and much lower band » | marked partial |
| Both rows of the legal frame, the band | « fino a un massimo dello 0,1% » without the opening of comma 11 | « fermi restando i minimi edittali di cui al comma 9 », as comma 11 opens; nothing is computed from it |
| The note on Italy served in five languages (`packages/regulatory-data/src/country-configs/transposition-references.ts`, read by the national-requirements panel and the core-api document generator) | « failing to register sits in its own far lower band, capped at 0.1% … (commi 10-11) », the same in French, Italian, German and Portuguese | the violations of comma 10 and the band of comma 11 with its proviso, then comma 13; « far lower » gone in all five languages |
| The ACN framework (`packages/regulatory-data/src/nis2-mappings/frameworks/misure-acn.yaml`, `sanctions_exposure`) | « bande separate e più basse per la mancata registrazione »; « L'ACN è l'autorità sanzionatoria (art. 38 c. 7) »; « il procedimento sanzionatorio segue le norme generali del DPR 28 dicembre 2000, n. 445 » | the band then comma 13; ACN is the competent authority at art. 10 c. 1 (« L'Agenzia per la cybersicurezza nazionale è l'Autorità nazionale competente NIS ») and its sanctioning powers are named at art. 38 c. 1, while comma 7 is the liability of public employees; the decree cites no DPR 445/2000, only art. 8-bis of L. 689/1981 for repetition (c. 12 and c. 15 lett. b)) |

The session that owns the web surfaces read art. 38 in full on the same day and found the note on Italy and the ACN framework block; `packages/regulatory-data/test/it-registration-sanction-surfaces.test.ts` now holds both.

The public surfaces, corrected the same day by the web change that followed this one:

| Surface | Said | Now |
|---|---|---|
| Italian fiche (`apps/web/src/lib/countries/italy.ts`), both `fines` rows | « La mancata registrazione entro il termine è sanzionata a parte (fino allo 0,1% del fatturato, art. 38 commi 10-11) », 0,07 % on the row of the importanti | the band with « fermi restando i minimi edittali di cui al comma 9 », then comma 13 in its own words |
| Same fiche, FAQ « Quali sono le sanzioni in Italia? » | « La mancata registrazione entro il termine è sanzionata separatamente, fino allo 0,1% del fatturato per i soggetti essenziali e allo 0,07% per i soggetti importanti (commi 10 e 11) » | as the rows |
| English page on Italy (`apps/web/src/lib/countries-seo.ts`) | "Failing to register is fined in its own band, up to 0.1% of turnover for soggetti essenziali and 0.07% for soggetti importanti (art. 38 c. 10 and 11)" | the band, "without prejudice to the minimum amounts of comma 9", then comma 13 |
| `/it/registrazione-piattaforma-acn`, « Sanzioni amministrative » | « la mancata registrazione, comunicazione o aggiornamento è una violazione sanzionata dal decreto (art. 38 c. 10 lett. a) DLgs 138/2024) » | both bands, the proviso, then comma 13 |

The fiche's « sanzionata a parte » described exactly the late registration that comma 13 governs. Guard: `apps/web/test/country-italy-fiche.test.ts` finds each expected phrase in the decree on file first, then on each surface; it reads the page through TypeScript's parser, so a sentence left in a comment does not count.

**One word of English.** « Contestare » a violation, in Italian administrative law, is the authority formally charging the offender (L. 689/1981, art. 14, « contestazione e notificazione »). In English « to contest » is what the offender does: dispute it. The English page renders « sono comunque contestate » as "are charged in any case".

The same read of the registration page found two more errors; they have their own section below.

Why the earlier reads missed it: the read of 2026-07-26 took the amounts,
the read of 2026-11-16 took commi 5, 6, 9, 10 and 11. Both looked for the
figures, and comma 13 carries none: it changes how the figures combine.
The method note of the sanctions section already said it (« cumulation or sequence »); the
guard now reads the decree on file instead of our summary of it.

## Defect: the ACN registration page and the entities page gave the bodies' liability, the inspections and the supply-chain duty to essential entities only (fixed 2026-11-17)

<!-- meta: theme=governance,registration,supply-chain,sanctions; type=law-misread,surface-inconsistency; date=2026-11-17; surfaces=marketing; guard=apps/web/test/country-italy-fiche.test.ts,apps/web/test/entities-pages-supervision.test.ts -->

- **Why:** found while reading the registration page's list « Rischi del mancato adempimento » for comma 13 (section above), then the whole entities page.
- **Source read on 2026-11-17:** the decree on file, artt. 23, 24, 36 and 37 c. 3, each in full.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The management bodies of essential **and important** entities oversee the obligations of chapter IV and of art. 7, and answer for the violations | art. 23 c. 1 lett. b) and c) | « Gli organi di amministrazione e gli organi direttivi dei soggetti essenziali e dei soggetti importanti: … b) sovrintendono all'implementazione degli obblighi di cui al presente capo e di cui all'articolo 7; c) sono responsabili delle violazioni di cui al presente decreto. » | ✅ |
| Important entities are inspected only on evidence of a possible violation | art. 36 c. 2 | « Nei confronti dei soggetti importanti, i poteri di verifica e ispettivi si applicano unicamente qualora l'Autorità nazionale competente NIS acquisisca o riceva elementi di prova, indicazioni o informazioni che suggeriscano possibili violazioni del presente decreto. » | ✅ |
| No periodic audit can be prescribed to important entities | art. 37 c. 3 lett. a) | « L'Autorità nazionale competente NIS non può prescrivere l'esecuzione periodica di audit di sicurezza ai soggetti importanti » | ✅ |
| The measures of art. 24, supply-chain security among them, bind essential **and important** entities | art. 24 c. 1 and c. 2 lett. d) | « I soggetti essenziali e i soggetti importanti adottano misure tecniche, operative e organizzative adeguate e proporzionate … »; « d) sicurezza della catena di approvvigionamento, ivi compresi gli aspetti relativi alla sicurezza riguardanti i rapporti tra ciascun soggetto e i suoi diretti fornitori o fornitori di servizi » | ✅ |

What it corrects:

| Surface | Said | Now |
|---|---|---|
| `/it/registrazione-piattaforma-acn`, « Responsabilità degli organi direttivi » | « per i Soggetti Essenziali, la violazione degli obblighi può comportare la responsabilità degli organi di amministrazione e direttivi (art. 23 + art. 38 DLgs) » | both classes, with what they oversee, art. 23 c. 1 lett. b) and c) |
| Same page, « Vigilanza più intensa » | « per i Soggetti Essenziali l'ACN può avviare ispezioni, audit e imporre misure correttive ex ante » | inspections of every entity in scope, of important ones only on evidence (art. 36 c. 1-2), and no periodic audit for them (art. 37 c. 3 lett. a)); « ex ante » is not a word of the decree |
| `/it/soggetti-essenziali-importanti`, supervision of each class | « Ex ante (proattiva — l'ACN può ispezionare in qualsiasi momento) », « Ex post (reattiva — dopo un incidente o una segnalazione) » | art. 36 c. 1-2 and art. 37 c. 3 lett. a), as the course has said since 2026-11-16 |
| Same page, supply-chain callout and small-business answer (structured data and visible copy) | « Fornitore rilevante di un soggetto essenziale », « obbliga i soggetti essenziali », « se erogano servizi a un soggetto essenziale » | essential or important entities (art. 24 c. 1) |

The corrections of 2026-11-16 (the incapacity of comma 6 reaches the bodies of important entities too; no « vigilanza reattiva, dopo un incidente o una segnalazione ») had reached the fiche, the course and the data, not these two pages: a correction reaches every surface that states the fact, or it is not finished.

## Defect: the Italian legal frame named no recipient for a notification, and the document instructions tied its channel to the wrong acts (found and fixed 2026-11-17)

<!-- meta: theme=incident; type=wrong-citation,law-misread; date=2026-11-17; surfaces=doc-gen,data,prompt,ui; guard=packages/regulatory-data/test/it-notification-recipient-channel.test.ts -->

Read on 2026-11-17: the decree on file (`docs/research/eur-lex/it-dlgs-138-2024.txt`);
Det. ACN 314287/2026 and Det. ACN 379907/2025 as published on acn.gov.it
(`https://www.acn.gov.it/portale/documents/d/guest/detacn_piattaforma_314287-2026_signeddg`,
`https://www.acn.gov.it/portale/documents/d/guest/detacn_obblighi_2511-v3_signed`,
text layer of the signed PDFs); the CSIRT Italia reporting portal
(`https://segnalazioni.acn.gov.it/`, where `https://www.csirt.gov.it/segnalazione`
redirects and the « Segnala un incidente informatico » button of acn.gov.it
points); the ACN FAQ « Misure di sicurezza e notifica di incidenti »
(`https://www.acn.gov.it/portale/faq/nis/misure-di-sicurezza-e-notifica-di-incidenti`).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Every notification goes to the CSIRT Italia | D.lgs. 138/2024, art. 25 c. 5 | « i soggetti interessati trasmettono al CSIRT Italia: » | ✅ |
| 24 and 72 hours, from awareness | art. 25 c. 5 lett. a) and b) | « senza ingiustificato ritardo, e comunque entro 24 ore da quando sono venuti a conoscenza dell'incidente significativo, una pre-notifica » ; « senza ingiustificato ritardo, e comunque entro 72 ore da quando sono venuti a conoscenza dell'incidente significativo, una notifica dell'incidente » | ✅ |
| The final report's month runs from the notification | art. 25 c. 5 lett. d) | « una relazione finale entro un mese dalla trasmissione della notifica dell'incidente di cui alla lettera b) » | ✅ |
| « Senza indebito ritardo » is the trust service providers' formula | art. 25 c. 6 | « un prestatore di servizi fiduciari […] provvede alla notifica di cui alla medesima lettera, senza indebito ritardo e comunque entro 24 ore » | ✅ |
| Who notifies | Det. 314287/2026, art. 7 c. 2 | « Il referente CSIRT ha il compito di interloquire con lo CSIRT Italia, di cui all'articolo 2, comma 1, lettera i) del decreto NIS, ed effettuare le notifiche di cui agli articoli 25 e 26 del medesimo decreto per conto del soggetto NIS. » | ✅ |
| Substitutes | Det. 314287/2026, art. 7 c. 4 | « I sostituti referente CSIRT, ove designati, supportano il referente CSIRT nell'esercizio delle funzioni di cui al comma 2 e possono svolgerle per suo conto. » | ✅ |
| The contact point only as the exception | Det. 314287/2026, art. 4 c. 9 | « In via eccezionale, in caso di indisponibilità del referente CSIRT e dei suoi sostituti, il punto di contatto può effettuare, le notifiche di cui agli articoli 25 e 26 del medesimo decreto per conto del soggetto NIS. » | ✅ |
| Who designates the referente | Det. 314287/2026, art. 7 c. 1 | « Il referente CSIRT è una persona fisica designata dal punto di contatto, tramite la dedicata procedura telematica resa disponibile dal Portale ACN, entro il 31 dicembre dell'anno in cui il soggetto NIS è stato inserito […] nell'elenco dei soggetti NIS. » | ✅ |
| « Piattaforma digitale » is the registration platform | Det. 314287/2026, art. 1 c. 1 lett. p) | « "piattaforma digitale", la piattaforma digitale di cui all'articolo 7, comma 1, del decreto NIS, accessibile tramite il Portale ACN per l'erogazione dei Servizi NIS » | ✅ |
| The named services handle no notification | Det. 314287/2026, art. 1 c. 1 lett. l), m), n), qq) | « Servizio NIS/Dichiarazione », « Servizio NIS/Aggiornamento annuale informazioni », « Servizio NIS/Aggiornamento continuo informazioni », « Servizio NIS/Categorizzazione » | ✅ |
| The « Portale ACN » is the ACN's Portale dei servizi | Det. 314287/2026, art. 1 c. 1 lett. f) | « "Portale ACN", il Portale dei servizi tramite il quale sono accessibili i servizi che l'Agenzia per la cybersicurezza nazionale mette a disposizione dei suoi interlocutori e dei soggetti, pubblici e privati, che rientrano nell'ambito di applicazione della disciplina cyber o con i quali l'Agenzia deve interagire ai sensi della stessa » | ✅ |
| Login to the portal | Det. 314287/2026, art. 8 c. 1 | « Gli utenti si autenticano sul Portale ACN tramite CIE, SPID personale, CNS o eIDAS. » | ✅ |
| The channel | CSIRT Italia reporting portal | « Per le notifiche di incidente relative al Decreto Legge 4 settembre 2024, n.138 (NIS2) bisogna effettuare l'accesso al Portale dei Servizi ACN e procedere con la compilazione della maschera dedicata. » (the page says « Decreto Legge »; the act is the decreto legislativo) | ✅ |
| When the duty to notify base incidents starts | Det. 379907/2025, art. 3 c. 2 | « Il termine per l'adempimento dell'obbligo di notifica degli incidenti significativi di base descritti negli allegati 3 e 4 è fissato in nove mesi dalla ricezione, da parte del soggetto NIS, della comunicazione di inserimento nell'elenco dei soggetti NIS. » | ✅ |
| Entities first listed in 2026 | Det. 127434/2026, art. 1 c. 2 (the ACN FAQ, ISB.G.3, says the same) | « Per i soggetti inseriti nell'elenco dei soggetti NIS nel corso dell'anno solare 2026 ai sensi dell'articolo 7, comma 3, lettera a), del decreto NIS, il termine per l'adempimento dell'obbligo di notifica degli incidenti significativi, descritti negli allegati 3 e 4 della Determinazione ACN n. 379907 del 19 dicembre 2025, decorre dal 1° gennaio 2027. » | ✅ (the act on file since 2026-11-17, see its section) |

None of the three acts gives a notification channel. The decree names the
recipient, the determination names who notifies, and the channel comes from
the CSIRT Italia's own reporting portal.

What the product said. Every Italian document on the native path carries a
fixed legal frame (`packages/regulatory-data/src/doc-corpus/it-quadro-legale.ts`).
Its notification line read « notifica preliminare entro 24 ore e notifica entro
72 ore, entrambe decorrenti dalla conoscenza dell'incidente, relazione finale
entro un mese, tramite la piattaforma digitale ACN ». It named no recipient. It
said « notifica preliminare » where the decree, and the rest of the product
since the section of 2026-10-28 above, say « pre-notifica ». It left the month
of the final report without its start, and dropped the intermediate and monthly
reports. And it sent the notification « tramite la piattaforma digitale ACN »,
the determination's name for the art. 7 c. 1 registration platform, which no
text gives as the notification channel. The continuity-plan instruction
(`apps/ai-service/src/lib/native-doc-prompts.ts`) said « notifica preliminare »,
« relazione finale entro 1 mese » and « notifica ad ACN ». The curated prompt
library (`packages/prompts/src/templates/it/documents.ts`, outside the
generation path: `docs/reference/document-catalogue-map.md`, #6) tied the
channel to art. 7 of the decree and to Det. 314287/2026 « modalità piattaforma ».
It also called IS-1 to IS-4 a severity classification, when they are typologies
(section « Allegati 3–4 » above). And it gave « senza indebito ritardo e in ogni
caso entro » as « la formula esatta DLgs », a formula the decree uses only in
art. 25 c. 6.

The same facts stood wrong on six more surfaces:

- the incident-response-plan instruction, which is live
  (`native-doc-prompts.ts`), asked for a « Tassonomia di Severità allineata alla
  classificazione ACN »: the only ACN codes are the IS typologies;
- the transposition data (`nis2-mappings/countries/it.yaml`) gave as
  `notification_portal` « Piattaforma digitale ACN ai sensi dell'art. 7 DLgs
  138/2024 », and its notes said the same;
- the note shown to the operator by the ACN adapter
  (`apps/core-api/src/lib/csirt/acn-it.ts`) and its copy in the incident draft
  route (`apps/ai-service/src/routes/incident-draft.routes.ts`) gave two of the
  four ways to log in (« SPID o CIE »), and both labelled the final report
  « Relazione finale (1 mese) », without the month's start;
- the same route told the model to write « pre-allarme », the directive's word.
  It named neither the recipient nor who notifies, and introduced the person
  generating the draft as the « Punto di contatto NIS »;
- the ACN incident PDF (`apps/doc-gen/src/templates/incident-acn.ts`) headed the
  generating user's details « Punto di contatto operativo », a role the
  determination does not give them;
- the Italian incident configuration's comment
  (`country-configs/incident-reporting.ts`) still called IS-1 to IS-4 a
  « national severity supplement ».

What was already right: the incident configuration and the ACN adapter route
NIS notifications to the Portale Servizi (`portale.acn.gov.it`). The reporting
portal's sentence above is now their source.

The frame's line now says: to the CSIRT Italia; the five acts of c. 5, in the
decree's words; the referente CSIRT or a substitute (Det. 314287/2026 art. 7),
with the contact point as the exception (art. 4 c. 9); and the channel the
reporting portal names. The continuity-plan instruction uses the decree's
words and recipient. The library no longer anchors the channel on art. 7 or
on the determination, calls IS-1 to IS-4 typologies, and quotes the decree's
formula. The incident-response-plan instruction asks for the organisation's own severity
scale and says the IS codes are typologies. The transposition data names the
recipient, the notifier and the channel. The operator's note, in the adapter and
in the route, gives the four ways to log in (art. 8 c. 1) and who notifies, and
the final report reads « Relazione finale (un mese dalla notifica) », as the
PDF's heading already did. The
route gives the model « pre-notifica », the recipient and the notifier. The PDF
heads the block « Chi effettua la notifica » and states the rule, without giving
the generating user a role. The configuration's comment gives the channel's
source.

The guard builds the frame for both classes, and reads every decree phrase the
line uses inside art. 25 c. 5 of the decree on file. On the seven other
surfaces it refuses any sentence tying notification to art. 7 of the decree, « notifica
preliminare », « notifica ad ACN », the misquoted formula, and a severity scale
read into the ACN codes. It checks the recipient, the notifier and the four ways
to log in where each is stated. The adapter's field labels (« Nome e cognome del
Punto di contatto NIS », …) are left as they are: they stand for the labels of
the live form, which sits behind the login and has not been read
(`docs/research/csirt-prewarm/acn-it/README.md`, « labels-to-diff »).



## Defect: the Italian public surfaces sent the notification to the ACN through the registration platform, gave it to the contact point, and cited letters the decree does not have (fixed 2026-11-17)

<!-- meta: theme=incident,scoping,framework; type=law-misread,wrong-citation,overclaim,surface-inconsistency; date=2026-11-17; surfaces=marketing,ui,i18n,data; guard=apps/web/test/it-incident-notification-follows-the-texts.test.ts -->

- **Why:** the section « Defect: the Italian legal frame named no recipient for a notification » corrected the documents' legal frame, the instructions, the data and the ACN adapter. The same facts stood wrong on the surfaces it does not reach: the page `/it/notifica-incidente-csirt-italia`, the diagnostic's structured data, the registration page, the `/it` landing, the fiche, module 4 of the published course « Fondamenti Misure ACN », the login warning of the incident screen and the five tabletop scenarios. It is the third art. 25 correction that stopped at the surfaces it was made on (sections of 2026-10-28 and 2026-10-29). The correction of 2026-10-23 (« no art. 3 c. 2 lett. j ») had reached the landing and the entities page, not the tabletop scenario nor its summary.
- **Sources read on 2026-11-17:** the decree on file, artt. 2, 3, 6, 14, 24, 25 and 26 in full, and allegato III; Det. ACN 314287/2026, now on file (`docs/research/eur-lex/it-det-acn-314287-2026.txt`, text layer of the signed PDF at https://www.acn.gov.it/portale/documents/d/guest/detacn_piattaforma_314287-2026_signeddg), artt. 1, 4, 7 and 8; the ACN FAQ « Misure di sicurezza e notifica di incidenti » (`https://www.acn.gov.it/portale/faq/nis/misure-di-sicurezza-e-notifica-di-incidenti`), ISB.G.3, ISB.G.4 and MSB.3; directive (EU) 2022/2555, art. 2 par. 5 and art. 21 par. 2, in the 22 language versions on file.
- The stages of art. 25 c. 5 are quoted in « Incident stages as art. 25 D.lgs. 138/2024 names them »; the referente, its substitutes, the contact point, the login and the channel in the section on the legal frame; art. 3 c. 2 and c. 6, allegato III and art. 6 in the scope section of 2026-10-23. The rows below are the ones those sections lack.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The CSIRT Italia operates within the ACN | art. 2 c. 1 lett. i) | "«CSIRT Italia»: il Gruppo nazionale di risposta agli incidenti di sicurezza informatica ai sensi dell’articolo 15, comma 1, operante all’interno dell’Agenzia per la cybersicurezza nazionale" | ✅ |
| When an incident is significant: two criteria, none on personal data | art. 25 c. 4 | "Un incidente è considerato significativo se: a) ha causato o è in grado di causare una grave perturbazione operativa dei servizi o perdite finanziarie per il soggetto interessato; b) ha avuto ripercussioni o è idoneo a provocare ripercussioni su altre persone fisiche o giuridiche causando perdite materiali o immateriali considerevoli." | ✅ |
| When the 24 hours start, in the ACN's reading | ACN FAQ, ISB.G.4 | "il termine per la trasmissione della pre-notifica decorre dal momento in cui il soggetto dispone, a valle di un’analisi anche sommaria, degli elementi oggettivi dai quali si evince che si è verificata una delle fattispecie così come definite negli allegati 3, per i soggetti importanti, e 4, per i soggetti essenziali, della Determinazione ACN 379907 del 19 dicembre 2025." | ✅ (FAQ) |
| IS-1 to IS-4 are types of significant incident, not a severity scale | ACN FAQ, ISB.G.5 (« Perché si chiamano incidenti significativi “di base” e come sono strutturati? ») | "Ogni incidente significativo è identificato da un codice identificativo e dalla descrizione di ciascuna tipologia di incidente. In particolare: le prime due fattispecie (IS-1 e IS-2) sono relative, rispettivamente, alle violazioni in termini di riservatezza e di integrità dei servizi e delle attività del soggetto NIS" | ✅ (FAQ) |
| The CSIRT answers the pre-notification | art. 25 c. 7 | "senza ingiustificato ritardo e ove possibile entro 24 ore dal ricevimento della pre-notifica di cui al comma 5, lettera a), il CSIRT Italia fornisce una risposta al soggetto notificante, comprensiva di un riscontro iniziale sull’incidente significativo" | ✅ |
| A criminal suspicion brings guidance on a second report | art. 25 c. 8 | "Qualora si sospetti che l’incidente significativo abbia carattere criminale, il CSIRT Italia fornisce al soggetto notificante anche orientamenti sulla segnalazione dell’incidente significativo, all’organo centrale del Ministero dell’interno per la sicurezza e per la regolarità dei servizi di telecomunicazione" | ✅ |
| Informing the recipients of the services | art. 25 c. 9 | "Sentito il CSIRT Italia, se ritenuto opportuno e qualora possibile, i soggetti essenziali e i soggetti importanti comunicano, senza ingiustificato ritardo, ai destinatari dei loro servizi gli incidenti significativi che possono ripercuotersi negativamente sulla fornitura di tali servizi." | ✅ |
| Other incidents may be notified, on a voluntary basis | art. 26 c. 1 lett. a) | "possono essere trasmesse, su base volontaria, notifiche al CSIRT Italia da parte dei: a) soggetti essenziali e soggetti importanti, per quanto riguarda gli incidenti diversi da quelli di cui all’articolo 25, comma 1, le minacce informatiche e i quasi-incidenti" | ✅ |
| Incident handling carries the notification procedures | art. 24 c. 2 lett. b) | "gestione degli incidenti, ivi incluse le procedure e gli strumenti per eseguire le notifiche di cui agli articoli 25 e 26" | ✅ |
| Business continuity carries backup, recovery and crisis management | art. 24 c. 2 lett. c) | "continuità operativa, ivi inclusa la gestione di backup, il ripristino in caso di disastro, ove applicabile, e gestione delle crisi" | ✅ |
| Cryptography; access control and assets; multi-factor authentication | art. 24 c. 2 lett. h), i), l) | "h) politiche e procedure relative all’uso della crittografia e, ove opportuno, della cifratura; i) sicurezza e affidabilità del personale, politiche di controllo dell’accesso e gestione dei beni e degli assetti; l) uso di soluzioni di autenticazione a più fattori" | ✅ (the list runs a) to i), then l): no j), no k)) |
| Cooperation with the Garante on personal-data breaches | art. 14 c. 2 lett. a) | "l’Autorità nazionale competente NIS coopera con il Garante per la protezione dei dati personali, ai sensi" […] "nei casi di incidenti che comportano violazioni di dati personali" | ✅ (the comma is cut by a page break in the two-column text) |
| One pecuniary fine for one conduct | art. 14 c. 2 lett. c) | "l’Autorità nazionale competente NIS non procede all’irrogazione delle sanzioni amministrative pecuniarie ai sensi dell’articolo 38 per una violazione di cui alla lettera b) del presente comma, imputabile al medesimo comportamento. L’Autorità nazionale competente NIS può tuttavia esercitare i poteri di esecuzione di cui all’articolo 37" | ✅ |
| Measures: the two cohorts | Det. 379907/2025, art. 3 c. 1; Det. 127434/2026, art. 1 c. 1 and 3 (the ACN FAQ, MSB.3, says the same) | "Il termine per l’adozione delle misure di sicurezza di base di cui agli allegati 1 e 2 è fissato in diciotto mesi dalla ricezione, da parte del soggetto NIS della comunicazione di inserimento nell’elenco dei soggetti NIS." (379907); "Per i soggetti inseriti nell’elenco dei soggetti NIS nel corso dell’anno solare 2026 [...] il termine per l’adozione delle misure di sicurezza, di cui agli allegati 1 e 2 della Determinazione ACN n. 379907 del 19 dicembre 2025, scade il 31 luglio 2027." (127434, c. 1); the 2025 cohort keeps the eighteen months (c. 3) | ✅ (both acts on file) |
| A provider of electronic communications services is in allegato I, sector 8 | D.Lgs. 138/2024, allegato I (the two-column layout of the file separates the sector's number from its rows) | "8. Infrastrutture digitali"; "Fornitori di servizi di comunicazione elettronica accessibili al pubblico" | ✅ |
| Local administrations are a Member State's option | Directive (EU) 2022/2555, art. 2 par. 5 lett. a) | "Gli Stati membri possono prevedere che la presente direttiva si applichi a: a) enti della pubblica amministrazione a livello locale" | ✅ |

What the product said:

| Surface | Said | Now |
|---|---|---|
| `/mcp` (public tool list) and `llms.txt` | the incident tool returns « the national severity vocabulary — including Italy's ACN IS-1..IS-4 typologies »; « authority and national severity vocabulary » | « the national incident vocabulary », the IS codes as « types of incident, not a severity scale » (ACN FAQ) |
| `/it/notifica-incidente-csirt-italia`: description, structured data, hero, stages, double notification | « all'ACN / CSIRT Italia » | « al CSIRT Italia, che opera all'interno dell'ACN » (art. 25 c. 5; art. 2 c. 1 lett. i)) |
| Same page, intermediate report | « Su richiesta dell'ACN (se l'incidente è in corso) »; « Quando l'ACN lo richiede, o quando l'incidente è ancora in corso » | « Solo su richiesta del CSIRT Italia » (lett. c)); the monthly progress reports of lett. e) under the final report |
| Same page, pre-notification | « Deve indicare la natura preliminare dell'incidente, se vi è sospetto di atto doloso e l'impatto iniziale stimato » | lett. a): where possible, illegitimate or malicious acts and a cross-border impact; the initial assessment, gravity and impact belong to the 72-hour notification (lett. b)) |
| Same page, significance | a third criterion, « Coinvolge dati personali »; minor incidents « devono essere registrati internamente » under art. 24 c. 2 lett. b) | the two criteria of c. 4 in the decree's words, then allegati 3 and 4 of Det. 379907/2025 and FAQ ISB.G.4; voluntary notification (art. 26 c. 1 lett. a)); lett. b) as the procedures that notifying needs |
| Same page, channel | « La notifica all'ACN tramite la piattaforma digitale (art. 7 DLgs) è il canale unico per gli incidenti; il CSIRT Italia viene coinvolto automaticamente negli incidenti che riguardano infrastrutture critiche o che possono avere dimensione transfrontaliera » | section « Chi effettua la notifica, e dove »: the dedicated form of the Portale dei servizi ACN; the referente CSIRT (Det. 314287/2026 art. 7 c. 2), its substitutes (c. 3 and 4), the contact point only as the exception (art. 4 c. 9); designation by 31 December (art. 7 c. 1); the four logins (art. 8 c. 1); the CSIRT's reply (art. 25 c. 7) |
| Same page, criminal side | a complaint to the Polizia Postale « senza esonerare dalla notifica NIS 2 all'ACN » | art. 25 c. 8, then « Questa segnalazione non sostituisce la notifica al CSIRT Italia. » |
| Same page, start of the duty | the 2026 cohort only, with « la buona pratica di registrare internamente gli incidenti » until then | both cohorts (FAQ ISB.G.3) |
| Same page, « Come Reglyze aiuta » | « permette di allegare le evidenze »; the final report « pronto da copiare sulla piattaforma digitale dell'ACN »; « è la registrazione della piattaforma ACN che vale come prova di adempimento » | no evidence upload, which the incident screen does not offer; the fields to copy into the form of the Portale dei servizi ACN; the referente CSIRT sends, and the notification's identifier is recorded in Reglyze afterwards |
| `/it/diagnosi`, structured data « Cos'è la piattaforma ACN e quando mi devo registrare? » | « La piattaforma digitale ACN (portale.acn.gov.it) prevista dall'art. 7 DLgs 138/2024 è il punto unico di registrazione, comunicazione con l'autorità competente e notifica degli incidenti » | the Portale dei servizi ACN gives access to the art. 7 platform; the referente CSIRT notifies the CSIRT Italia from the same portal, with the dedicated form; the four logins |
| `/it/registrazione-piattaforma-acn`, the « HowTo » structured data and the closing call to action | « si autentichi con SPID / CIE »; « la registrazione con SPID / CIE » | « CIE, SPID personale, CNS o eIDAS » (Det. 314287/2026 art. 8 c. 1) |
| `/it` landing, the incident card and the paid plan's features | a card titled « Notifica ACN » that « Pre-compila i dati richiesti dalla piattaforma ACN »; « Notifica incidenti ACN (24h / 72h / relazione finale) » | « Notifica al CSIRT Italia »: the fields to copy into the notification form of the Portale dei servizi ACN; « Notifica incidenti al CSIRT Italia (24 h, 72 h, relazione finale) ». The generated procedure keeps its product name, « notifica ACN » |
| Fiche `/it/eu/italy` (deadlines and the answer « Da quando si applicano gli obblighi NIS2 in Italia? ») | every term from « il consolidamento dell'elenco dei soggetti NIS (aprile 2025) »: notification « circa 9 mesi dopo », measures « circa 18 mesi dopo (intorno a ottobre 2026) » | from the communication of listing, per cohort: nine and eighteen months for 2025; 1 January 2027 and 31 July 2027 for entities first listed in 2026 (FAQ ISB.G.3 and MSB.3, now a source of the fiche) |
| Course « Fondamenti Misure ACN », module 4 (published), slides and quiz | « danni considerevoli »; an intermediate report « su richiesta dell'ACN » when the incident is still in progress; « tramite la piattaforma digitale dell'Agenzia »; contact point and referente: « sono loro a gestire la notifica »; recipients informed « su richiesta dell'ACN » | « perdite materiali o immateriali considerevoli »; lett. c) and e); the dedicated form of the Portale dei servizi ACN; the referente CSIRT or a substitute, the contact point only as the exception; c. 9 in its words |
| Incident screen, CSIRT tab, login warning (22 languages) | « Sono richieste credenziali SPID o CIE », « Configurale dalla pagina di onboarding ACN » | the four means of art. 8 c. 1; the notification is sent by the referente CSIRT or a substitute |
| Tabletop scenarios (`packages/regulatory-data/src/tabletop-scenarios/it/scenarios.ts`): roles and channel | the CSIRT calls the hospital's « punto di contatto »; « Il punto di contatto unico con il CSIRT Italia è disponibile 24/7? Ha credenziali valide sulla piattaforma ACN »; « tramite piattaforma ACN » nine times and « tramite la piattaforma ACN » three times | the referente CSIRT and its substitutes, the four logins, « tramite il Portale dei servizi ACN » |
| Same file, hint on a two-hour incident | « (Suggerimento: art. 25 c. 8 DLgs.) » | art. 25 c. 1 and c. 4: c. 8 is the criminal suspicion |
| Same file, telecom scenario (data exfiltration) | « Allegato I — comunicazioni elettroniche »; « coordinamento tra le autorità per evitare il ne bis in idem in materia di sanzioni »; an expected action « Il CSIRT Italia e il Garante si coordinano ai sensi dell'art. 35 NIS2 », the hint « (Suggerimento: art. 35 NIS2.) » and the reference « art. 35 NIS2 (coordinamento CSIRT Italia / Garante Privacy) » | allegato I, infrastrutture digitali, provider of publicly available electronic communications services; the decree, not the directive: the ACN cooperates with the Garante (art. 14 c. 2 lett. a)) and, when the Garante fines the same conduct, imposes no second pecuniary fine but keeps the powers of art. 37 (lett. c)). Art. 35 of the directive stays among the scenario's directive articles, where it belongs |
| Same file, comune scenario | a comune of « circa 75.000 abitanti » in scope by « art. 3 c. 2 lett. j », « le amministrazioni pubbliche centrali e regionali, nonché gli enti locali con funzioni essenziali »; « l'art. 3 c. 2 estende l'ambito soggettivo […] includendo le PA centrali e locali tra i soggetti essenziali » | about 120,000 inhabitants, in scope through art. 3 c. 6 and allegato III (comuni over 100,000); important unless the ACN identifies it as essential (art. 6 c. 2 and 3); local administrations as the option of art. 2 par. 5 lett. a) of the directive |
| Same file, references of four scenarios | art. 24 c. 2 lett. g) for cryptography, h) for access control, i) for authentication, b) for continuity, f) for hygiene and training | h), i), l), c), g) |
| `/it/tabletop`, summary of the comune scenario | « (art. 3 c. 2 lett. j) DLgs) » | « Comune con più di 100.000 abitanti, amministrazione locale dell'allegato III (art. 3 c. 6 DLgs) » |
| `/it/misure-acn-conformita`, the `/it` landing and the ACN dashboard (22 languages): macro-area subtitles | technical measures « lett. a/b/e/f/g/h/i/l », on the dashboard « a/b/e/f/g/h/i/j »; detection and response « lett. c (rilevazione) + art. 25 (… 30gg) »; resilience « lett. c (…) + lett. h (backup) » | technical a/e/f/g/h/i/l; detection and response lett. b) and art. 25 (24 h, 72 h, one month); resilience lett. c). On the dashboard, the words in brackets are those of art. 21 par. 2 b) and c) of the directive in each language (`docs/research/eur-lex/nis2-<lang>.txt`) |



The guard reads the decree and the determination on file and checks the quotes it relies on, then reads each surface through the TypeScript parser: no « all'ACN » as the recipient, no « ACN / CSIRT Italia », no intermediate report tied to an incident in progress or to the ACN, no contact point as the sender, no « SPID o CIE » alone, no « lett. j », each art. 24 c. 2 letter next to its own subject, both cohorts where a start date is given, and no IS code, nor the vocabulary of the MCP incident tool, called a severity scale.

## Defect: the deviation table called the notification channel « the CSIRT-Italia portal » and gave it the single point of contact's name (fixed 2026-11-17)

<!-- meta: theme=incident; type=law-misread,surface-inconsistency; date=2026-11-17; surfaces=data,mcp; guard=packages/regulatory-data/test/it-notification-recipient-channel.test.ts -->

- **Found by** the web session on 2026-11-17, after the section « the Italian
  legal frame named no recipient for a notification » had corrected eight
  surfaces. The deviation table (`packages/regulatory-data/src/transpositions.ts`,
  row `it-csirt-italia`, printed by the training slides and returned by the
  MCP scope-check tool) still said: « Notifications under Article 23 are
  filed to CSIRT-Italia (operated by ACN), not directly to ACN. The single
  point of contact across ACN's regulatory and CSIRT functions is the
  CSIRT-Italia portal — the same 24h / 72h / 1-month clock applies. »
- **Read in `docs/research/eur-lex/it-dlgs-138-2024.txt` on 2026-11-17:**

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The decree confirms the ACN in three roles, the single point of contact and the CSIRT Italia among them | D.lgs. 138/2024 art. 1 c. 2 lett. c) | "2) Punto di contatto unico NIS, assicurando il raccordo nazionale e transfrontaliero; 3) Gruppo di intervento nazionale per la sicurezza informatica in caso di incidente in ambito nazionale (CSIRT Italia)" | verified 2026-11-17 |
| The single point of contact is the ACN in a role, not a portal | art. 2 c. 1 lett. e) | "«Punto di contatto unico NIS»: l’Agenzia per la cybersicurezza nazionale, quale Punto di contatto unico NIS di cui all’articolo 10, comma 2" | verified 2026-11-17 |
| Notifications go to the CSIRT Italia | art. 25 c. 5 | "Ai fini della notifica di cui al comma 1, i soggetti interessati trasmettono al CSIRT Italia" | verified 2026-11-17 |
| The channel is the ACN's services portal | the CSIRT Italia's reporting page, quoted in the section named above | « bisogna effettuare l'accesso al Portale dei Servizi ACN e procedere con la compilazione della maschera dedicata » | verified 2026-11-17 |

- **The row now says** that entities transmit to the CSIRT Italia, a role
  the decree confirms for the ACN; that the CSIRT Italia's page sends them to
  the Portale dei Servizi ACN; the five acts of art. 25 c. 5 with their
  clocks (lett. e) only when the incident is still ongoing at the final
  report); and that the single point of contact is the ACN's liaison role,
  not the notification channel. « Not directly to ACN » is gone: the CSIRT
  Italia is the ACN in one of its roles, and the portal is the ACN's.

## Defect: the live Italian instruction withheld from the contact point the notifications art. 4 c. 9 lets it make (found and fixed 2026-11-17)

<!-- meta: theme=incident,governance; type=law-misread,surface-inconsistency; date=2026-11-17; surfaces=prompt; guard=packages/regulatory-data/test/it-notification-recipient-channel.test.ts -->

Read on 2026-11-17: Det. ACN 314287/2026 on file (`docs/research/eur-lex/it-det-acn-314287-2026.txt`), art. 4 and art. 7 in full.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The referente CSIRT notifies | Det. 314287/2026, art. 7 c. 2 | « Il referente CSIRT ha il compito di interloquire con lo CSIRT Italia, […] ed effettuare le notifiche di cui agli articoli 25 e 26 del medesimo decreto per conto del soggetto NIS. » | ✅ |
| Its substitutes may do it for the referente | art. 7 c. 4 | « I sostituti referente CSIRT, ove designati, supportano il referente CSIRT nell'esercizio delle funzioni di cui al comma 2 e possono svolgerle per suo conto. » | ✅ |
| The contact point, by exception | art. 4 c. 9 | « In via eccezionale, in caso di indisponibilità del referente CSIRT e dei suoi sostituti, il punto di contatto può effettuare, le notifiche di cui agli articoli 25 e 26 del medesimo decreto per conto del soggetto NIS. » | ✅ |

The section on the notification's recipient and channel, above, put the exception into the legal frame, the curated library, the transposition data, the incident draft and the ACN incident PDF. It did not reach the roles line that the live instruction gives every Italian document (`apps/ai-service/src/lib/native-doc-prompts.ts`). That line said « NON attribuire le notifiche di incidente al Punto di contatto né presentare i due ruoli come alternativamente responsabili della stessa attività ». A document generated with both stated the exception in its spliced frame and withheld it in its own text.

The line now says that the referente CSIRT notifies, directly or through the substitutes it may have (art. 7 c. 2 and c. 4), and that the contact point may do so only in via eccezionale, when the referente and its substitutes are unavailable (art. 4 c. 9). It forbids presenting the contact point as the ordinary notifier, and stating its exclusion without the exception. The rest of the line is unchanged: the RSI as an organisational function, and roles cumulated with it only by formal designation.

The guard now reads art. 4 c. 9 and art. 7 c. 4 in the determination on file and checks that the roles line states both. On every surface it reads, it refuses a sentence that withholds notifications from the contact point without the exception. Put back alone, the old line fails two of its tests.



## Defect: the Italian documents and the ACN catalogue named the six functions with words the Allegati do not contain (fixed 2026-11-17)

<!-- meta: theme=framework,documents; type=wrong-citation,surface-inconsistency,test-pinned; date=2026-11-17; surfaces=prompt,data,ui,test,docs; guard=packages/regulatory-data/test/it-acn-function-names-are-the-annexes.test.ts -->

Read on 2026-11-17: Det. ACN 379907/2025 (the signed PDF, `detacn_obblighi_2511-v3_signed`);
its PDF Allegati 1 and 2 (`allegato-1-v2`, `allegato-2-v2`, text archived, provenance at the
top of this file); the two XLSX annexes on file; the core of the Framework
Nazionale ed. 2025 v2.1 (`FNCDP_-_Edizione_2025_v2.1_-_Core.tsv`, cybersecurityframework.it).
The question came from the golden-set measurement, which found the PR function written three
ways in the repository: « Proteggere », « PROTEZIONE » (this file, backup section) and « Proteggi ».

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The measures are organised in functions, after the Framework nazionale | Det. 379907/2025, art. 1 c. 1 lett. j) | « sviluppate in accordo al Framework nazionale e organizzate in funzioni, categorie, sottocategorie e requisiti » | ✅ |
| The Allegati are part of the act | Det. 379907/2025, art. 2 c. 1 | « le specifiche di base di cui agli allegati 1, 2, 3 e 4, facenti parte integrante della presente determinazione » | ✅ |
| Each Allegato titles a function in Italian, then in English | Allegato 1 and Allegato 2, the six function headings | « 1. GOVERNO (GOVERN) », « 2. IDENTIFICAZIONE (IDENTIFY) », « 3. PROTEZIONE (PROTECT) », « 4. RILEVAMENTO (DETECT) », « 5. RISPOSTA (RESPOND) », « 6. RIPRISTINO (RECOVER) » | ✅ |
| A category carries its Italian name, then its code | Allegato 1, § 1.1 | « 1.1. Contesto organizzativo (GV.OC): … » | ✅ |
| The XLSX annexes carry the code only | both XLSX, column « Funzione » | « GV », « ID », « PR », « DE », « RS », « RC » | ✅ |
| The Framework core names the function in English only | FNCDP 2025 v2.1, Core | « PROTECT (PR): Sono adottate misure di protezione per gestire i rischi di cybersecurity dell'organizzazione. » | ✅ |

So « PROTEZIONE », the word of the backup section above, was the Allegati's. The others were
not, and neither was the English-only reading (« PROTECT (PR) ») first given in answer, from
the Framework core, before the Allegati themselves were read.

What the surfaces said, production readers first:

| Surface | Said | Read in production |
|---|---|---|
| `apps/ai-service/src/lib/native-doc-prompts.ts`, the instruction that generates every Italian document: 16 citations « funzione Misure ACN «…» » | « Governare », « Identificare », « Proteggere », « Rispondere » | yes |
| `misure-acn.yaml`, the six function nodes of the assessment tree, written by `gen-misure-acn-objectives.py` | « GV — Governare » … « RC — Ripristinare » | yes: core-api serves each node's title to the Italian assessment (`native-tree.ts`, `frameworkControlTitle`) |
| same file, `expected_base.primary_framework.functions[].name_it`, and `apps/web/src/lib/misure-acn-shape-check.ts` (`MISURE_ACN_FUNCTION_IT_IT_NAMES`), which compares it | « Governare », « Identifica », « Proteggi », « Rileva », « Rispondi », « Ripristina » | the shape check |
| `apps/ai-service/src/lib/derived-prompts/acn-normative.ts`, `ACN_FUNCTION_NAMES`, described as « the six function names the Allegati use, verbatim » | « Governare » … « Ripristinare » | no, tests only |
| The curated library, `packages/prompts/src/templates/it/` (20 citations, `ITACN_FUNCTION_NAMES_IT`) | « Proteggi », « Identifica », « Rileva », « Rispondi », « Governare », « Proteggere » | no |
| `.claude/agents/framework-anchor-auditor.md`, the lesson it teaches every audit | « the Allegati say Governare, Identificare, Proteggere, … » | the auditor agent |

**Why it lasted.** The XLSX, from which the catalogue is generated « verbatim », has no
function names, so the names came from elsewhere. The generator's comment points to
`expected_base`, which held other forms (« Identifica », « Proteggi »…); neither set is in
the Allegati. The 2026-10-02 fix compared the prompts with the catalogue, not with the
Allegati, and called the catalogue's words verbatim. Tests then pinned them
(`it-prompt-anchor-parity`, `it-templates`, `framework-native-structure`, and the web shape
check's fixture).

**What changed.** Every surface above now carries the heading the Allegati print: the
prompts and the catalogue titles the whole heading (« funzione Misure ACN «PROTEZIONE
(PROTECT)» », « PR — PROTEZIONE (PROTECT) »), the maps that hold an Italian word its Italian
word (« PROTEZIONE »). Comments that explain an earlier fix keep their quotes. The five-
function wording left in two comments and two messages of the shape check, and in two
comments of the library's types (one of which also called the 2025 edition CSF 1.1-shaped
and gave « ID.GV-01 » as an example), now says six.

**Guard.** `packages/regulatory-data/test/it-acn-function-names-are-the-annexes.test.ts`
reads the six headings from the archived text of both Allegati, pairing each with the code
of the first category under it, and pins them. It checks the tree titles, `expected_base`,
the generator, the ACN derivation, the library's maps and citations, the web shape check,
and every citation of the live prompts. It then reads what those files say without their
comments (the TypeScript strings through the compiler, so a template line that starts with
« # » or « * » is still read; the YAML values through the parser) and refuses an old word
standing as a function name: after « funzione », after a code (« PR — », « "PR": »,
« **GV** »), before a bracketed code or English name, or alone as a value
(« it: "Identifica" »). Each change of this fix was then reverted alone, 71 hunks against the branch base: the guard
fails on all 49 that touch a function name in code or data. The 22 it lets through are
comments (20) and the shape check's two developer messages that now say six functions instead
of five.

**Not done here.** The public pages, the picker strings, `TemplatePicker.tsx` and the
foundations-misure-acn course name the functions too (« 5 macro-funzioni: Identifica,
Proteggi… », « Proteggere (Protect) »); a separate change corrects them and adds them to the
guard's list. The Italian NIST CSF 2.0 profile
(`apps/doc-gen/src/templates/nist-csf-profile.ts`) translates the NIST function names
(« PROTEGGERE »); it does not cite the Allegati, and aligning it on their words is a
separate choice.

**Since 2026-11-20.** The catalogue titles each function with the heading alone
(« PROTEZIONE (PROTECT) »). The assessment page and the multi-framework views print the id
beside the title, so « PR — PROTEZIONE (PROTECT) » read « PR PR — PROTEZIONE (PROTECT) ».
The guard pins the new form; `native-headings-follow-their-texts.test.ts` refuses a long dash
in any title or section of a native tree. The eighteen categories, which the XLSX gives by
code only and the tree titled with it (« GV.OC GV.OC »), take the names both Allegati print
in their headings (« 1.1. Contesto organizzativo (GV.OC): »; RC.CO in Allegato 2 only); the
same test reads them there.

## The Italian pages, template picker, tabletop reader and course: the six functions as the annexes title them (2026-11-17)
<!-- meta: theme=framework; type=stale-statute,law-misread,surface-inconsistency,test-pinned; date=2026-11-17; surfaces=marketing,ui,i18n,data,test; guard=apps/web/test/it-acn-functions-are-the-annexes.test.ts -->

- **Why:** checking the names of the Misure ACN functions against the
  annexes showed that the public pages, the in-app template picker, the
  tabletop reader and two published course modules used verbs the annexes
  never write, and that /it/misure-acn-conformita counted five functions
  without Govern.
- **Read on 2026-11-17:** Allegati 1 (soggetti importanti) and 2 (soggetti
  essenziali) of the Determinazione ACN n. 379907/2025, as published on
  acn.gov.it (`allegato-1-v2`, `allegato-2-v2`), filed as text at
  `docs/research/eur-lex/it-det-acn-379907-2025-allegato-1.txt` and
  `-allegato-2.txt` (`pdftotext -layout`): the six function headings and the
  categories under each, in both annexes.

Both annexes title the functions "1. GOVERNO (GOVERN)", "2. IDENTIFICAZIONE
(IDENTIFY)", "3. PROTEZIONE (PROTECT)", "4. RILEVAMENTO (DETECT)", "5.
RISPOSTA (RESPOND)", "6. RIPRISTINO (RECOVER)". GOVERNO holds five categories
(GV.OC, GV.RM, GV.RR, GV.PO, GV.SC); RIPRISTINO holds RC.RP in both annexes
and RC.CO in Allegato 2 only. Neither annex writes « Governare »,
« Identifica », « Proteggi », « Rileva », « Rispondi », « Ripristina » or
their infinitives.

| Surface | It said | The annexes |
|---|---|---|
| /it/misure-acn-conformita, text and metadata | « 5 macro-funzioni », « Identifica, Proteggi, Rileva, Rispondi, Ripristina », « senza la funzione "Governa" », because the Framework Nazionale ed. 2025 « precede il NIST CSF 2.0 »; governance « dentro la funzione Identifica » | six functions, the first GOVERNO (GOVERN) |
| the same page, its function cards | five cards, each mapped to articles of DLgs 138/2024 (« Copre art. 23 (organi direttivi) + art. 24 c. 1 ») | six cards, each listing its categories as the annexes title them |
| template picker, Italian labels and footnote | « Governare, Identifica, Proteggi, Rileva, Rispondi, Ripristina » | « Governo, Identificazione, Protezione, Rilevamento, Risposta, Ripristino » |
| tabletop reader | « Identificare (Identify) » to « Recuperare (Recover) », no GV | « Identificazione (Identify) » to « Ripristino (Recover) », and « Governo (Govern) » |
| /it/notifica-incidente-csirt-italia | « Le funzioni Rileva (DE) e Rispondi (RS) » | « Rilevamento (DE) », « Risposta (RS) » |
| course foundations-misure-acn, modules 2 and 3 (published) | « Governare, Identificare, Proteggere, Rilevare, Rispondere, Ripristinare »; GV called a « categoria » | the annexes' names; GV is a function, GV.PO (« Politica ») its category |

All now take the annexes' names. Three of the five Italian tabletop scenarios
put a decision to the organo di amministrazione (art. 23, comma 1, DLgs
138/2024: who qualifies the incident as significant) but did not list GV,
because a test forbade it on the premise that injects never exercise
governance. GV.RR-02 punto 1 has the organi di amministrazione e direttivi
approve the security organisation, GV.PO-01 punto 3 the policies: the three
scenarios now list GV, and the test now requires it of any scenario that
cites art. 23.

Not changed, by design:

- the five operational areas of the dashboard (governance, misure tecniche,
  rilevazione e risposta, resilienza, fornitori), Reglyze's own grouping,
  presented as such; the landing's heading now says « della dashboard »;
- « Governare il rischio » in module 1 and in other Italian courses, a verb
  for the management body's duty, not a function name;
- the picker labels in the other locales (Govern, Gouverner, Steuern…),
  translations of the annexes' English names;
- the Romanian framework's own names (« Guvernare », « Identificare »,
  « Recuperare »).

**The guard.** `apps/web/test/it-acn-functions-are-the-annexes.test.ts`
(new) first checks the annexes on file: both carry the same six headings, in
order, and none of the verbs; every category sits under its function's code;
RC.CO is in Allegato 2 only. It then takes the names from the headings and
holds the surfaces to them: the six cards of /it/misure-acn-conformita, each
with its title, its English name and its categories; the headings listed on
that page; the tabletop reader's labels; the notification page; the
picker's Italian labels and footnote; modules 2 and 3 of the course. Last,
it reads every Italian surface whole (pages, landing, FAQ, dictionaries,
courses, tabletop data, comments included) for a verb used as a function
name or a count of five functions. Mutation run: 18 planted errors caught (a
verb back in place of a name on ten surfaces, five of them in the course, and
in a code comment; a category missing from a card; the headings misquoted; a
count of five functions on the page and on the landing; « pre-2.0 » back; an
annex heading turned into a verb; the two annexes made to differ), and 4
controls pass (a verb in ordinary prose, an imperative to the reader, the
English names, the Romanian names outside the Italian surfaces). Each file
was restored by its bytes and checked by md5.



## The course foundations-misure-acn: the requirements as the annexes write them, and whom they bind (2026-11-17)
<!-- meta: theme=framework; type=overclaim,wrong-citation,law-misread,surface-inconsistency; date=2026-11-17; surfaces=marketing,test; guard=apps/web/test/it-acn-course-follows-the-annexes.test.ts -->

- **Why:** the correction of the Italian prompts (#1252) found generated
  documents that misread PR.DS-11, gave PR.DS-01 and PR.DS-02 more than
  their punto 1, cited the catalogue's ids, and presented to important
  entities requirements only Allegato 2 contains. Modules 2 and 3 of the
  course teach the same measures: read against the annexes, line by line.
- **Read on 2026-11-17:** Allegati 1 and 2 of the Determinazione ACN
  n. 379907/2025 in full, as filed (`docs/research/eur-lex/it-det-acn-379907-2025-allegato-{1,2}.txt`),
  parsed into measures and their numbered points: 37 measures and 87 points
  in Allegato 1, 43 and 116 in Allegato 2. Allegato 2 holds every point of
  Allegato 1 word for word and adds 6 measures (ID.AM-03, PR.AT-02, PR.PS-01,
  PR.PS-03, PR.IR-03, RC.CO-03) and 19 points in shared measures. The
  annexes' own tables call the points "requisiti" ("Tabella 2: Requisiti di
  cui al punto 2 della misura ID.RA-06", listed as "misura: punto n"). Also
  D.Lgs. 138/2024, artt. 23, 34 and 38, as filed (`it-dlgs-138-2024.txt`).

| The course said | The annexes and the decree |
|---|---|
| « PR.AA-03.R2 », « ID.RA-06.R2 » as requirement ids | the annexes cite a measure and its point: "di cui alla misura GV.SC-01, punto 1, lettera b)". The ".Rn" ids are the keys of Reglyze's catalogue |
| Allegato 2's additional requirements « marcati «EE» » | two documents, one per tier, with no mark; « EE » is the catalogue's applicability tag |
| essential-only examples: « test di penetrazione, conservazione centralizzata dei log » | neither annex has a penetration test. Logs are PR.PS-04, punto 2, in both annexes: "in modo sicuro e possibilmente centralizzato" |
| PR.DS-01 / PR.DS-02: « cifratura dei dati a riposo e in transito » | punto 1 of each: the data on "dispositivi portatili" and "supporti removibili"; the data sent "da e verso l'esterno del soggetto NIS"; for at least the relevant systems, per the risk assessment, save documented reasons |
| PR.DS-11: backups « e test di ripristino » | restore tests are punto 4, Allegato 2 only |
| RC.CO-03 among the examples, unmarked | Allegato 2 only |
| « requisiti non attuati per motivate ragioni tecniche richiedono misure compensative » (ID.RA-06.R2) | ID.RA-06, punto 2: the requirements of tabella 2, not attuati "per motivate e documentate ragioni normative o tecniche"; compensating measures "ove applicabile", described in the treatment plan with the residual risk |
| « senza la firma del vertice, la misura non è soddisfatta » | an approval, not a signature: eight points in each annex (GV.RR-02 p. 1, GV.PO-01 p. 3, ID.RA-05 p. 3, ID.RA-06 p. 3, ID.RA-08 p. 4, ID.IM-04 p. 4, PR.AT-01 p. 2, RS.MA-01 p. 2) |
| GV.RR-02: « punto di contatto e referente CSIRT individuati »; GV.RM-03: risk management « parte integrante dei processi aziendali » | GV.RR-02, punto 3: they belong to the security organisation, with their substitutes; GV.RM-03, punto 1: a risk-management plan "nell'ambito dei processi di gestione del rischio del soggetto NIS" |
| PR.AT-01 « include il personale direttivo »; the organs train « per acquisire conoscenze e competenze sufficienti » | PR.AT-01, punto 1: "ivi inclusi gli organi di amministrazione e direttivi". Art. 23 c. 2 lett. a): the organs "sono tenuti a seguire una formazione"; the purpose clause belongs to lett. b), the employees' training |
| GV.RR-04: « l'affidabilità ... è valutata e documentata » | punti 1 and 2: identified "previa valutazione dell'esperienza, capacità e affidabilità", and "deve fornire idonea garanzia del pieno rispetto della normativa in materia di sicurezza informatica" |
| the training register as « prova utile in sede di vigilanza ACN » (modules 1, 2 and 4) and the quiz result as « prova dell'adempimento » | no text says what a record is worth in an inspection. PR.AT-01, punto 3, asks for the register |
| « La proporzionalità (art. 34, comma 6) tiene conto del comportamento del soggetto, anche post-incidente » | art. 34 c. 6 lists what the authority weighs when it exercises its powers, among them the measures taken to prevent or mitigate the damage (lett. f) and the level of cooperation (lett. h) |
| fines « fino a 10 mln € o 2 % » with no link to art. 23 | art. 38 c. 8 lett. a) names the obligations art. 23 imposes on the organs among the violations fined under c. 9; public administrations have amounts of their own (c. 9 lett. c) and d)) |
| « categoria **GV** » | GV is a function |

Every line now says what the annexes say, in their notation (« PR.AA-03,
punto 2 »), with « Allegato 2 » or « soggetti essenziali » on each line that
cites what only Allegato 2 contains.

Not changed, by design: the catalogue (`misure-acn.yaml`) keeps its ".Rn"
ids and its EE/EI tags, its own keys; the prompts (#1252) and the course do
not show them.

**The guard.** `apps/web/test/it-acn-course-follows-the-annexes.test.ts`
(new) parses both annexes into measures and points and checks the parse (37
and 87, 43 and 116, Allegato 1 contained in Allegato 2 word for word, the 6
measures and 19 points that only Allegato 2 has, the eight approvals). It
then reads every line of the four modules, wrong quiz options excepted:
every measure code exists; every « punto n » exists in the measure it
follows; a measure or point that only Allegato 2 contains is marked on its
line; a quotation attributed to measures is in each of them, word for word;
the figures the course gives (37 and 87, 43 and 116, 6 and 19, the eight
approvals, the sixteen policy areas of GV.PO-01) are the parse's; and the
notation and claims of the table are gone. Mutation run: 22 planted errors
caught (the catalogue id, the « EE » mark, a penetration test, centralised
logs, five or six functions, GV as a category, a signature, a record's worth,
« personale direttivo », restore tests for all, compensating measures for any
requirement, PR.DS-01 and PR.DS-02 widened, RC.CO-03 unmarked, a point that
does not exist, an Allegato 2 point unmarked, a measure that does not exist,
a quotation given to a measure without it, a misquoted title, a wrong count,
an approval left out, fifteen policy areas, an approval removed from
Allegato 1), and 3 controls pass (a false statement in a wrong quiz option,
an Allegato 2 measure marked in prose, « punto di contatto » next to a
measure). Each file was restored by its bytes and checked by md5.



## The Italy fiches: pharmaceutical manufacturing is in Allegato I, and the decree has no « referente per la sicurezza » (2026-11-17)
<!-- meta: theme=scoping; type=scope-error,fabrication,surface-inconsistency; date=2026-11-17; surfaces=marketing,test; guard=apps/web/test/it-fiche-sectors-follow-the-decree.test.ts -->

- **Why:** found while auditing the course: module 1 had been aligned with
  art. 6 on 2026-11-16, the fiches' sector cards had not.
- **Read on 2026-11-17:** D.Lgs. 138/2024 as filed: art. 3 c. 1, 2 and 6,
  art. 6, art. 7 c. 1, Allegati I to IV.

| Fiche | It said | D.Lgs. 138/2024 |
|---|---|---|
| `lib/countries/italy.ts` and the English entry of `countries-seo.ts`, manufacturing card | automotive, machinery, food « e farmaceutica » fall « nell'Allegato II come soggetti importanti » | Allegato I, sector Sanità: "Soggetti che fabbricano prodotti farmaceutici di base e preparati farmaceutici di cui alla sezione C, divisione 21, della NACE Rev. 2". Above the ceilings for medium-sized enterprises such an entity is essential (art. 6 c. 1 lett. a)). Vehicles, machinery and food are in Allegato II, important as a rule (art. 6 c. 3) |
| the same, public-administration card | regional bodies, comuni and health authorities « spesso » essential or important, « con un referente per la sicurezza individuato »; in English, « a designated referente per la sicurezza who is personally accountable » | art. 3 c. 6: the decree applies, "anche indipendentemente dalle loro dimensioni", to the administrations of the categories of Allegato III. Central administrations are essential (art. 6 c. 1 lett. e)); the others important unless ACN identifies them as essential (art. 6 c. 2 and 3). The decree has no « referente per la sicurezza » and makes nobody personally accountable; each entity gives "la designazione di un punto di contatto" (art. 7 c. 1 lett. c)) |

The scoping engine already files NACE C21 under health, Allegato I
(`packages/regulatory-data/src/sectors.ts`). Not changed:
/it/soggetti-essenziali-importanti lists « Industria chimica e farmaceutica »
among the examples of important entities, under a description that gives the
size (a medium-sized manufacturer of Allegato I is important).

**The guard.** `apps/web/test/it-fiche-sectors-follow-the-decree.test.ts`
(new) checks the decree on file (the pharmaceutical entry between the
headings of Allegati I and II; vehicles, machinery and food in Allegato II; no
« referente per la sicurezza »; the punto di contatto of art. 7 c. 1 lett. c))
and holds both fiches to it. Mutation run: 6 planted errors caught
(pharmaceuticals back in Allegato II in each language, the old sentence, the
referente, « personally accountable », the decree made to name a referente),
and 1 control passes (another Allegato II sector on the card).

## The Italian tabletop scenarios: each entity's class under art. 6, and art. 23 as written (2026-11-17)
<!-- meta: theme=scoping,governance,incident; type=scope-error,law-misread,wrong-citation; date=2026-11-17; surfaces=data,ui,test; guard=packages/regulatory-data/test/it-tabletop-follows-the-decree.test.ts -->

- **Why:** #1252 found the Italian prompts equating Allegato I with
  essential entities and Allegato II with important ones. The five Italian
  tabletop scenarios (published on /it/tabletop and run in the app) were read
  against the decree for the same equation, and for every article they cite.
- **Read on 2026-11-17:** D.Lgs. 138/2024 as filed
  (`docs/research/eur-lex/it-dlgs-138-2024.txt`): art. 3 c. 2 and 3, art. 6,
  art. 23, artt. 34 and 36, Allegati I to III. Det. ACN 379907/2025,
  RS.MA-01, in both Allegati.

| Scenario | It said | The decree |
|---|---|---|
| Water utility (`it-acquedotto-supply-chain-mfa`) | a municipal company of « circa 40 dipendenti » « qualificata come soggetto essenziale ai sensi del DLgs 138/2024 (Allegato I — acque potabili) » | by size, an Allegato I entity is essential only above the ceilings for medium-sized enterprises (art. 6 c. 1 lett. a)); otherwise it is important (art. 6 c. 3). Art. 3 c. 3: "L'articolo 3, paragrafo 4, dell'allegato alla raccomandazione 2003/361/CE [...] non si applica ai fini del presente decreto", so a company a municipality owns is sized on its own figures. The company is now a medium-sized enterprise (40 employees, turnover and balance sheet above 10 million euro) and important |
| Managed service provider (`it-minaccia-interna-offboarding`) | « si classifica nell'Allegato II del DLgs (fornitori di servizi gestiti / MSP) » | Allegato I, sector "Gestione dei servizi TIC (business-to-business)": "Fornitori di servizi gestiti". As a medium-sized enterprise it is important (art. 6 c. 3), as the scenario said |
| Hospital, water utility, managed service provider | art. 23 c. 1 cited for a « decisione formale » of the organ on whether the incident is significant, to « verbalizzare » it, and for the organ informed « nei tempi necessari per la validazione » | art. 23 c. 1: the organs approve the measures (lett. a)), oversee the obligations (lett. b)) and answer for violations (lett. c)); they "sono informati su base periodica o, se opportuno, tempestivamente, degli incidenti e delle notifiche" (c. 3). No provision gives them that decision. The incident plan states "ruoli e [...] responsabilità" (RS.MA-01, punto 1, lettera a)), and the organs approve it (punto 2) |
| Managed service provider | « vigilanza ex post (art. 34 DLgs) », in a discussion question and in the references | art. 34 sets the general principles of supervision. The rule that the ACN inspects an important entity only on evidence of a possible violation is art. 36 c. 2 |
| Telecom operator, municipality (`it-esfiltrazione-doppia-notifica`, `it-ddos-comune-pa`) | the DPO and the organ « per riunione congiunta — decisione formale di doppia notifica (NIS2 + GDPR) verbalizzata »; « Come si documenta la decisione dell'organo di amministrazione per qualificare l'incidente come significativo »; « documentare la decisione dell'organo di amministrazione » | no article cited, the same premise. The incident plan states "ruoli e [...] responsabilità" (RS.MA-01, punto 1, lettera a)) and "le modalità di comunicazione interna, anche con riguardo al coinvolgimento degli organi di amministrazione e direttivi" (lettera d)); it is reviewed "qualora si verifichino incidenti significativi, integrando le relative lezioni apprese" (punto 3). The organ is informed (art. 23 c. 3) |
| Telecom operator, hospital | « soggetto essenziale ai sensi del DLgs 138/2024, allegato I » | the same class, with its ground: art. 6 c. 1 lett. a) for the hospital (about 1,100 employees), lett. a) and c) for an operator that is at least a medium-sized enterprise |

The scenarios now give each class with its ground in art. 6, have the organ
informed under art. 23 c. 3, leave the qualification of an incident and the
decision to notify to the incident plan (RS.MA-01), and cite art. 36 c. 2 for
the supervision of an important entity. Each scenario's list of decree
articles gained the ones its text now cites; the telecom and municipal
scenarios, which now cite art. 23 c. 3 and RS.MA-01, list GV (and RS for the
municipality).

**The guard.** `packages/regulatory-data/test/it-tabletop-follows-the-decree.test.ts`
(new) checks the decree on file first: art. 6 c. 1 lett. a) and c. 3; art. 3
c. 3; managed service providers in Allegato I and not in Allegato II; art. 23
c. 1 with no decision on an incident and c. 3 with the information; art. 36
c. 2, not art. 34, for an important entity. It then reads every string of the
five scenarios, sentence by sentence: a sentence that ties a class to an
annex cites art. 6; an entity sized below 250 employees is essential only on
another ground (art. 6 c. 1 lett. b) to e), or c. 2); no managed service
provider in Allegato II; art. 23 c. 1 never cited for a decision on, or the
information about, an incident; no sentence gives the organ the decision on
an incident (« decisione dell'organo », « decisione formale », the organ that
decides, qualifies or validates); a sentence that has the organ informed cites
art. 23 c. 3; art. 34 never cited for supervision. Mutation run: 19 planted errors caught (the water
company essential by its annex, or by its size while citing art. 6; the
managed service provider back in Allegato II, twice; the organ's « decisione
formale » and its being informed under art. 23 c. 1, four times; the
telecom and municipal sentences back, three times, and the organ made to
qualify the incident; art. 34 for supervision, twice; the telecom operator
essential by its annex; an informed organ without art. 23 c. 3; and three in
the decree on file: art. 23 c. 1 made to decide on incidents, managed service
providers taken out of Allegato I, the public-control rule made to apply),
and 5 controls pass (the essential class named with no annex, art. 23
c. 1 cited for approving the measures, « art. 34 GDPR » next to supervision,
the organ's involvement as the plan words it, a hospital of 900 employees).
Each file was restored by its bytes and checked by md5.

## 2026-11-17: the classes and the supervision of the remaining Italian pages, read against art. 3, 6 and 34 to 37 of D.Lgs. 138/2024

<!-- meta: theme=scoping,sanctions; type=scope-error,surface-inconsistency,law-misread; date=2026-11-17; surfaces=ui,marketing,data; guard=apps/web/test/it-scope-and-supervision-follow-the-decree.test.ts -->

- **Why:** the same day, the Dutch and French scope pages were corrected for
  making every entity of Annex II important, with no size (`netherlands.md`,
  `france.md`). The Italian surfaces were swept for the same claim. They were
  also swept for the supervision words that the section « Defect: the ACN
  registration page and the entities page gave the bodies' liability, the
  inspections and the supply-chain duty to essential entities only » had
  taken out of two pages. « ex ante » and « ex post » were still on the
  landing, on `/it/diagnosi` and in one exercise, and the fiche said
  « Vigilanza rafforzata ».
- **Source read on 2026-11-17:** the decree on file
  (`docs/research/eur-lex/it-dlgs-138-2024.txt`), art. 3 c. 1 and 2, art. 6,
  art. 34 c. 7 and artt. 35 to 37, each in full.

| Fact | Where | Verbatim (official) |
|---|---|---|
| The entities of Allegati I and II are in scope above the small-enterprise thresholds | art. 3 c. 2 | "Il presente decreto si applica ai soggetti delle tipologie di cui all’allegato I e II, che superano i massimali per le piccole imprese ai sensi dell’articolo 2, paragrafo 2, dell’allegato alla raccomandazione 2003/361/CE." |
| Essential: Allegato I above the medium-enterprise thresholds | art. 6 c. 1 lett. a) | "i soggetti di cui all’allegato I che superano i massimali per le medie imprese di cui all’articolo 2, paragrafo 1, dell’allegato della raccomandazione 2003/361/CE" |
| Important: the rest of art. 3 | art. 6 c. 3 | "Ai fini del presente decreto, sono considerati soggetti importanti i soggetti di cui all’articolo 3 che non sono considerati essenziali ai sensi dei commi 1 e 2 del presente articolo." |
| Monitoring of every entity in scope: reports, audits, scans | art. 35 c. 2 and c. 3 lett. b) and c) | "L’Autorità nazionale competente NIS monitora l’attuazione degli obblighi di cui al presente decreto da parte dei soggetti che rientrano nell’ambito di applicazione di cui all’articolo 3" / "b) richiedere ai soggetti l’esecuzione, periodica o mirata, di audit sulla sicurezza, in particolare in caso di incidente significativo o di violazione del presente decreto da parte del soggetto; c) richiedere ai soggetti l’esecuzione di scansioni di sicurezza" |
| Verifications and inspections | art. 36 c. 1 lett. b) | "b) ispezioni in loco e a distanza, compresi controlli casuali;" |
| Important entities: only on evidence | art. 36 c. 2 | "Nei confronti dei soggetti importanti, i poteri di verifica e ispettivi si applicano unicamente qualora l’Autorità nazionale competente NIS acquisisca o riceva elementi di prova, indicazioni o informazioni che suggeriscano possibili violazioni del presente decreto." |
| Enforcement: audits ordered, never periodic ones for an important entity | art. 37 c. 3 lett. a) | "può intimare ai soggetti: a) di eseguire, su base periodica o mirata, audit sulla sicurezza" / "L’Autorità nazionale competente NIS non può prescrivere l’esecuzione periodica di audit di sicurezza ai soggetti importanti" |
| Audits and scans by independent bodies, at the entity's cost | art. 34 c. 7 | "Gli audit sulla sicurezza, periodici e mirati, nonché le scansioni di sicurezza di cui agli articoli 35 e 37, sono svolti da organismi indipendenti" / "I costi di tali audit sulla sicurezza e di tali scansioni di sicurezza sono a carico del soggetto sottoposto ad audit, salvo in casi debitamente giustificati in cui l’Autorità nazionale competente NIS decida altrimenti" |
| The words the pages gave the decree | full-text search of the decree on file | « ex ante », « ex post », « vigilanza rafforzata », « più intensa »: 0 occurrences each. The directive's Italian text has « ex ante ed ex post » and « solo ex post » (recital 122; « ex ante » 3 times, « ex post » 8 times) |

What it corrects:

| Surface | Said | Now |
|---|---|---|
| `/it/diagnosi`, answer on the two classes (structured data) | « tutte le organizzazioni nell'allegato II »; « vigilanza ex ante più intensa », « vigilanza ex post » | « le medie e grandi organizzazioni dell'allegato II (art. 3 c. 2, art. 6 c. 3) »; verifications and inspections, random checks included (art. 36 c. 1), and for important entities only on evidence of possible violations (art. 36 c. 2) |
| `/it/diagnosi`, visible text | « medie imprese nell'allegato I, tutte nell'allegato II » | « medie imprese dell'allegato I, medie e grandi imprese dell'allegato II » |
| `/it/soggetti-essenziali-importanti`, answer « essenziale o importante » (structured data and visible text) | « ogni impresa dell'allegato II sono Soggetti Importanti »; « il si entra in ambito » | « la media o grande impresa dell'allegato II »; « si entra in ambito », with art. 3 c. 2 |
| The fiche: the important tier, and the answer « Chi sono i soggetti essenziali e i soggetti importanti? » | « soggetti nei settori dell'Allegato II », « organizzazioni dei settori dell'Allegato II » | « di medie o grandi dimensioni », « medie o grandi » |
| The fiche: the supervision of each tier | « Vigilanza rafforzata da parte dell'ACN »; nothing for important entities | art. 35 and art. 36 c. 1 for essential entities; art. 35, art. 37 c. 3 lett. a) and art. 36 c. 2 for important ones |
| The landing, the two sanction cards | « Vigilanza ex ante più intensa. », « Vigilanza ex post. » | « Verifiche e ispezioni, compresi controlli casuali (art. 36 c. 1); audit periodici o mirati (artt. 35 e 37). »; « Verifiche e ispezioni solo su elementi che suggeriscano possibili violazioni (art. 36 c. 2); audit e scansioni su richiesta dell'ACN (art. 35), ma nessun audit periodico imposto (art. 37 c. 3 lett. a)). » |
| `/it/soggetti-essenziali-importanti`, « Vigilanza » of each class | « Verifiche e ispezioni in loco e a distanza, compresi controlli casuali; audit di sicurezza periodici possono essere prescritti (artt. 36 e 37) »; « Verifiche e ispezioni unicamente se l'ACN acquisisce o riceve elementi che suggeriscono possibili violazioni; nessun audit periodico può essere prescritto (art. 36 c. 2 e art. 37 c. 3 lett. a)) » | each line opens with « Rendicontazioni, audit e scansioni di sicurezza su richiesta dell'ACN (art. 35) », then art. 36 c. 1 or c. 2 and art. 37 c. 3 lett. a) |
| Exercise `it-minaccia-interna-offboarding`, context | « è soggetto a verifiche e ispezioni unicamente ex post ai sensi dell'art. 36, comma 2 » (the article was corrected on 2026-08-25, the words were not) | the condition of art. 36 c. 2 in its own words |

The rewritten strings lose their em dashes (11).

Art. 35 c. 2 names every entity in scope. A line on the important entities
that gives art. 36 c. 2 alone reads as if nothing reached them without
evidence, so each class's line opens with art. 35. Art. 35 c. 3 lett. b) lets
the ACN *request* periodic or targeted audits of every entity; art. 37 c. 3
lett. a) forbids it to *prescribe* periodic ones to important entities, in
enforcement. The important entities' lines therefore give art. 35's audits
with no adjective. The entities page's two lines, written the same day (the
section on the registration page and the entities page above), had the same
gap.

**Guard:** `apps/web/test/it-scope-and-supervision-follow-the-decree.test.ts`
reads the decree on file first: the passages above, and none of the four
words. Then it reads every Italian surface of the decree: the pages under
`/it`, the landing, the fiche, the exercises.
- An Allegato II never gives a class without the size.
- Supervision is never « ex ante », « ex post », « rafforzata » or « più
  intensa ».
- The fiche and the two pages give the important entities their condition.
- The important entities' line gives art. 35 with art. 36 c. 2, on the
  fiche, the landing card and the entities page; the essential entities' line
  gives it with art. 36 c. 1, on the fiche and the entities page.

The Determinazione's « Allegato 1 » and « Allegato 2 » are other annexes,
written in digits, and are not read.

Mutation run: the base version of each of the five files is caught. One
control passes: the MSP page's « la propria classificazione allegato I /
allegato II, le proprie soglie di dipendenti e fatturato ». Each file was
restored by its bytes and checked by md5. A second run took art. 35 out of
each of the five lines above: each is caught. The landing's card for
essential entities, outside the list, passes.

**Left open.**

- The diagnostic widget (`it-config.ts`) and `acn-registration.ts` (another
  lane) still said « vigilanza ex ante » / « ex post ». They were flagged with
  these readings the same day; the section « the Italian surfaces called the
  ACN's supervision "ex ante" and "ex post" » below records their correction.
- The Italian courses on the directive (foundations-it, management-body-it,
  and the energy, manufacturing and water sector courses) say « vigilanza ex
  ante ed ex post » or « ex post », citing articles 32 and 33 and, once,
  recital 122. Those are the directive's own words, in courses on the
  directive, and are left as they are.

## Det. ACN n. 127434/2026: the terms of the entities first listed in 2026, read in full (2026-11-17)
<!-- meta: theme=registration,framework,incident; type=reference; date=2026-11-17; surfaces=ui,data,docs; guard=apps/web/test/it-diagnostic-cohort-terms.test.ts -->

- **Official citation:** Determinazione del Direttore generale dell'ACN
  n. 127434 del 13 aprile 2026, « di cui all'articolo 31, commi 1 e 2, del
  decreto legislativo 4 settembre 2024, n. 138, adottata secondo le modalità
  di cui all'articolo 40, comma 5, lettera l), che stabilisce i termini per
  l'adempimento agli obblighi di cui agli articoli 23, 24, 25, 29 e 32 del
  decreto medesimo per i soggetti inseriti per la prima volta nell'elenco
  nell'anno solare 2026 ». Digitally signed by the Director General on
  13/04/2026, « data del protocollo »; the Tavolo per l'attuazione della
  disciplina NIS was heard on 9 April 2026.
- **Official URLs:** the act (PDF, 3 pages):
  https://www.acn.gov.it/portale/documents/d/guest/detacn_misuresicurezza-v4_post ;
  the ACN's register of general acts, which lists it under the title above:
  https://www.acn.gov.it/portale/atti-generali (« Data Ultimo Aggiornamento
  11 Novembre 2026 »).
- **Archived copy (provenance):** `docs/research/eur-lex/it-det-acn-127434-2026.txt`
  (`pdftotext -layout`, poppler 24.02.0; PDF sha256
  `84709af41c8e017885d007fffc57d333b77f02d6416552028839ad6b364bd20a`, text
  sha256 `de0a66e5ae9cf9061e5b58ffbb27c3f5bb8b88a6ae92b69f1d950cdbf1166810`).
- **Retrieved and read in full:** 2026-11-17. Until then the two dates rested
  on the ACN FAQ alone (MSB.3, ISB.G.3), and `misure-acn.yaml` cited a `/tmp`
  copy that is on no disk any more.

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| Measures, entities first listed in 2026 | art. 1 c. 1 | « Per i soggetti inseriti nell'elenco dei soggetti NIS nel corso dell'anno solare 2026 ai sensi dell'articolo 7, comma 3, lettera a), del decreto NIS, il termine per l'adozione delle misure di sicurezza, di cui agli allegati 1 e 2 della Determinazione ACN n. 379907 del 19 dicembre 2025, scade il 31 luglio 2027. » | ✅ |
| Notification, the same entities | art. 1 c. 2 | « [...] il termine per l'adempimento dell'obbligo di notifica degli incidenti significativi, descritti negli allegati 3 e 4 della Determinazione ACN n. 379907 del 19 dicembre 2025, decorre dal 1° gennaio 2027. » | ✅ |
| Entities listed in 2025 keep their terms | art. 1 c. 3 | « Per i soggetti inseriti nell'elenco dei soggetti NIS nel corso dell'anno solare 2025, che permangono nell'elenco dei soggetti NIS 2026 ai sensi dell'articolo 7, comma 3, lettera b), del decreto NIS, rimangono fermi i termini di cui all'articolo 3 della Determinazione ACN n. 379907 del 19 dicembre 2025. » Those are eighteen months for the measures (art. 3 c. 1) and nine for the notification (c. 2), « dalla ricezione, da parte del soggetto NIS, della comunicazione di inserimento » | ✅ |
| Domain name registries and registrars first listed in 2026 | art. 2 c. 1 and 2 | « [...] adempiono a quanto previsto dal medesimo articolo entro il 31 luglio 2027. » The article is art. 4 of Det. 379907/2025: within eighteen months they comply with art. 29 c. 1 and 2 of the decree and adopt and publish the policies and procedures of its c. 3. Those listed in 2025 that remain on the list keep the terms of Det. 379907/2025 (c. 2: « rimangono fermi i termini di cui alla predetta determinazione ») | ✅ |
| Application | art. 5 c. 1 and 2 | « La presente determinazione si applica a decorrere dal 30 aprile 2026. » For anything it does not provide, the decree and Det. 379907/2025 apply (c. 1) | ✅ |
| Why a second act | recitals | « ATTESO che il 31 dicembre 2025 si è conclusa la fase di prima applicazione di cui all'articolo 42, comma 1, lettera c) »; Det. 379907/2025 had been adopted « in fase di prima applicazione » (its art. 2 c. 1) | ✅ |
| Entities first listed from 2027 | none | The act binds the 2026 cohort only. The register, updated on 11 November 2026, lists no later act under art. 31 c. 1 and 2: its latest determination is n. 314287 of 20 October 2026, on the platform. The FAQ answers know two cohorts, 2025 and 2026 | ⏳ due again |

The act says it is published on the websites of the ACN and of the sector
authorities, and communicated in the Gazzetta Ufficiale (art. 4); that
communication was not looked for.

### Due again

When the register shows a new determination under art. 31 c. 1 and 2 of the
decree, and in any case after 2027-02-28, the close of the 2027 registration
window.

## Defect: the Italian diagnostic gave the 2026 cohort's deadlines to every entity, and cited Det. 379907/2025 for one of them (fixed 2026-11-17)
<!-- meta: theme=registration,framework,incident; type=deadline-model,wrong-citation; date=2026-11-17; surfaces=ui,data,test; guard=apps/web/test/it-diagnostic-cohort-terms.test.ts -->

- **Why:** the act was found in the ACN's register while the corpus of the
  golden set's judge was being assembled. It was read in full (section above),
  then every surface that gives its dates was read against it.

| Surface | It said | The acts |
|---|---|---|
| Diagnostic (`apps/web/src/components/diagnostic/it-config.ts`), important entity, large and medium | « Pianificare l'implementazione delle 10 misure dell'art. 24 c. 2, termine 31 luglio 2027 » and « Predisporre il canale di notifica incidenti, decorre dal 1° gennaio 2027 », with no cohort | both dates bind the entities first listed in 2026 (Det. 127434/2026, art. 1 c. 1 and 2); those listed in 2025 keep eighteen and nine months from the communication of listing (art. 1 c. 3; Det. 379907/2025, art. 3) |
| The same, essential entity of a special category | the 31 July 2027 « per la coorte 2026 (Det. ACN 379907/2025) » | the date is Det. 127434/2026, art. 1 c. 1; Det. 379907/2025 sets the eighteen months of the 2025 cohort |
| The same, the notice to an entity that has not received the communication of listing | « Dalla comunicazione di inserimento nell'elenco decorrono i termini operativi: misure tecniche entro 31 luglio 2027, capacità di notifica dal 1° gennaio 2027 » | an entity registering from now on is listed in 2027 at the earliest, and no act sets that cohort's terms (section above) |
| The same, both notices | « misure tecniche » | the date binds « le misure di sicurezza, di cui agli allegati 1 e 2 » (art. 1 c. 1), which include the duties of the management bodies (Det. 379907/2025, art. 2 c. 2) |
| Soft-law entry `acn-det-127434-2026` (`incident-reporting.ts`, shown in the incident panel) | « Fixes the 2026-cohort enforcement deadlines », linked to the ACN's index page | deadlines to comply, not to enforce; the act's own URL; the 2025 cohort and the application date added, in five languages |
| `misure-acn.yaml`, `det-127434-2026` (read by the Misure ACN drilldown, a public page whose note is this entry's `notes`) | `publication_date: 2026`, `effective_date: 2026` « in vigore dalla pubblicazione », and a note explaining the act by a « finestra 18-mesi/9-mesi » the act does not mention | signed on 13 April 2026, applies from 30 April 2026 (art. 5 c. 2); the act's own premise is the end of the first-application phase. The note now speaks to the page's reader (both cohorts, no act yet for 2027); the provenance went to a YAML comment |
| Soft-law corpus, `acn-det-127434-2026` (`soft-law/it.yaml`; its title is shown in the drilldown) | issued on 9 January 2026; basis « DLgs 138/2024 art. 7 c. 8 + art. 24 c. 4 », « publiée en Gazzetta Ufficiale »; the ACN's index page for URL; « Élimine l'ambiguïté éventuelle sur les délais calculés à partir de la communication d'inscription » | signed on 13 April 2026; adopted under art. 31 c. 1 and 2, as art. 40 c. 5 lett. l) provides; published on the websites of the ACN and of the sector authorities, with a communication in the Gazzetta Ufficiale (art. 4); the terms counted from the communication remain, for the 2025 cohort (art. 1 c. 3) |
| Soft-law corpus, `acn-det-379907-2025` | basis « art. 24 c. 4 + art. 40 c. 5 »; art. 25 « utilisation produits TIC », art. 29 « information-sharing », art. 32 « notification d'incidents »; NIS2 art. 29 among the articles it clarifies | adopted under art. 31 c. 1 and 2 (the ACN's register); in the decree art. 25 is the notification of incidents, art. 29 the database of domain name registration data (NIS2 art. 28) and art. 32 the sector-specific provisions; applies from 15 January 2026 (its art. 9 c. 3) |
| `misure-acn.yaml`, `det-379907-2025` | `effective_date: 2025-12-19`, « atto regolatorio in vigore dalla pubblicazione » | « La presente determinazione si applica a decorrere dal 15 gennaio 2026 » (art. 9 c. 3), as the section on the act above records |
| The catalogue's title for `det-127434-2026`, the soft-law chip's label, the mapping note of `countries/it.yaml`, the Italian prompt library (three places) | « soggetti 2026 »; « (Det. ACN 127434/2026 — soggetti 2026 cohort) », an English word in an Italian prompt | the entities listed in 2025 are also in the 2026 list (art. 1 c. 3: « che permangono nell'elenco dei soggetti NIS 2026 »), so « soggetti 2026 » names both cohorts; the act's own title says « per i soggetti inseriti per la prima volta nell'elenco nell'anno solare 2026 » |

The dates themselves were right. Every step of the diagnostic that gives a
term now names the cohort it binds, with its act and article; an important
entity is pointed to Allegato 1 of Det. 379907/2025, an essential one to
Allegato 2 (its art. 2 c. 2). The notices to an entity not yet listed, or not
sure, say that the dates of Det. 127434/2026 do not apply to an entity listed
from 2027 and that setting its terms falls to the ACN (art. 31 c. 2 of the
decree), and to whom the two dates apply. The two
Italian mapping notes that gave the dates now say « per la prima volta » and
cite the article. The soft-law corpus gives both acts their date, their basis
and their own URL, and the catalogue gives Det. 379907/2025 its application
date. Wherever this repository said « soggetti 2026 » for the act, it now says
« inseriti per la prima volta nell'elenco nel 2026 ». The Italian web pages and
the dashboard's label for the act are corrected in their own PR.

A native review of the strings, made against the archived acts, asked for
these precisions, all applied. The sentence on 2027 said « i termini sono
stabiliti da una nuova determinazione dell'ACN », which reads as if that act
existed; it now says only what the acts give: « le date della Det. ACN
127434/2026 non si applicano, e spetta all'ACN fissarne i termini (art. 31
c. 2) », where art. 31 c. 2 reads « L'Autorità nazionale competente NIS
stabilisce termini, modalità, specifiche e tempi graduali di implementazione ».
Whether the eighteen months of Det. 379907/2025, art. 3 c. 1, written without
a cohort, bind an entity listed from 2027 is left open on purpose: Det.
127434/2026 ties that determination to the first-application phase, which its
preamble calls concluded, but no act says so of art. 3. The notification step
names the duty in the act's words (« il termine per l'adempimento dell'obbligo
di notifica »), so that it is not read as the channel's deadline, and the
notice says which of the eighteen and nine months is which. In the clarifies,
« runs from 1 January 2027 » and its French, German and Portuguese
equivalents read as a countdown starting that day; they now say that the duty
applies from that date. The catalogue's terms take the act's words
(« descritti negli allegati 3 e 4 », « adempiono a quanto previsto dall'art.
4 », « fornitori di servizi di registrazione dei nomi di dominio », « per la
prima volta ») and add the domain-name entities listed in 2025 (art. 2 c. 2).

**The guard.** `apps/web/test/it-diagnostic-cohort-terms.test.ts` (new) checks
the acts on file first: the two dates and the 2026 cohort, the 2025 cohort
kept, the application date, no later cohort, and the eighteen and nine months
of Det. 379907/2025. It then runs the diagnostic on four in-scope paths
(essential of a special category, essential, important large and medium) with
each answer on the communication of listing: after each date the next
citation is Det. 127434/2026 and the clause names the 2026 cohort; the 2025
cohort's terms follow, with Det. 379907/2025; the right allegato; the sentence
on 2027 in every notice; no « misure tecniche », no « coorte ». It holds the
incident panel's soft-law entry (URL, label, dates, cohort, application, in
five languages), the catalogue's entries (dates, URL, cohort, none of the old
wording, and the application date of Det. 379907/2025), the soft-law corpus
entries of both acts (date, basis, URL, cohort, the 2025 terms kept, the
decree's articles), the mapping note and the Italian prompt library (no
« cohort », no « soggetti 2026 »). Mutation run: each planted error fails
it, one at a time, among them the diagnostic put back as it was, a step
without its cohort, the 2027 date given to Det. 379907/2025, the 2025 cohort
dropped, a notice without its sentence on 2027, Allegato 2 for an important
entity, the soft-law entry, the corpus and the catalogue put back, and the act
on file made to bind 2027, and the public note carrying a repository path or
losing the 2025 cohort (20 in all); four controls elsewhere in the same files
pass.
Each file was restored by its bytes and checked by md5.

## Defect: the Italian surfaces called the ACN's supervision « ex ante » and « ex post », and narrowed art. 37 c. 3 lett. a) (fixed 2026-11-17)
<!-- meta: theme=statute,sanctions; type=law-misread,surface-inconsistency; date=2026-11-17; surfaces=ui,data,doc-gen,prompt,test; guard=packages/regulatory-data/test/it-supervision-follows-the-decree.test.ts -->

- **Read on 2026-11-17:** D.Lgs. 138/2024 as filed, artt. 34 to 37; the
  directive's art. 32(2) and 33(2) in English, French, German and Portuguese,
  for the registration sheet's other languages.

| Surface | It said | D.Lgs. 138/2024 |
|---|---|---|
| Diagnostic, essential and important verdicts | « vigilanza ex ante » for an essential entity, « La vigilanza è ex post » for an important one | the decree never says « ex ante » or « ex post » (those are the words of recital 122 of the directive). Art. 35 c. 3, for every entity: the ACN may request « una rendicontazione », « l'esecuzione, periodica o mirata, di audit sulla sicurezza » and « l'esecuzione di scansioni di sicurezza ». Art. 36 c. 1: « verifiche della documentazione e delle informazioni trasmesse » and « ispezioni in loco e a distanza, compresi controlli casuali »; c. 2: for important entities only when the ACN « acquisisca o riceva elementi di prova, indicazioni o informazioni che suggeriscano possibili violazioni » |
| The same, essential entity, next steps | « Predisporsi all'audit esterno periodico (art. 36 DLgs 138/2024) » | art. 36 gives verifications and inspections; audits are art. 35 c. 3 lett. b) (requested) and art. 37 c. 3 lett. a) (ordered), and the decree does not say « esterno » |
| ACN registration sheet, important entity, five languages | the ACN's powers apply « only ex post » | the three articles; audits and scans in the words of each language's version of the directive (art. 32(2)(b) and (d)) |
| Legal frame of every Italian document (`doc-corpus/it-quadro-legale.ts`) | for an important entity, art. 36 c. 2 alone | art. 35 for every entity, art. 36 c. 2, and art. 37 c. 3 lett. a): « L'Autorità nazionale competente NIS non può prescrivere l'esecuzione periodica di audit di sicurezza ai soggetti importanti » |
| Mapping files (`countries/it.yaml`, `scope/it.yaml`) and the prompt map | « supervisione ex ante / ex post »; art. 37 c. 3 lett. a) narrowed to « solo audit puntuali post-incidente o post-violazione » | art. 37 c. 3: the ACN « può intimare ai soggetti: a) di eseguire, su base periodica o mirata, audit sulla sicurezza, in particolare in caso di incidente significativo o di violazione », and bars only periodic audits for an important entity |

A review of the Italian strings asked for four precisions, applied in the
same PR: in art. 36 c. 1 the verifications bear on the documentation (lett.
a)) and « in loco e a distanza » qualifies the inspections (lett. b)); in
Portuguese « verificações de segurança » are the directive's scans, so art. 36
takes « controlos e inspeções »; art. 37 c. 3 lett. a) is quoted in its own
construction; and the prompt map says that the request of art. 35 belongs to
monitoring and the order of art. 37 to enforcement, so that a document citing
both attributes each to its article. The notes of `countries/it.yaml` also
lost the French space before colons and semicolons (35 lines of Italian text;
the file's French comments keep theirs).

**The guard.** `packages/regulatory-data/test/it-supervision-follows-the-decree.test.ts`
(new) checks the decree on file (art. 35 c. 3, art. 36 c. 1 and 2, art. 37
c. 3 lett. a), no « ex ante » or « ex post »), then the diagnostic, the
registration sheet in five languages (with the directive's words for audits
and scans in each), the frame of an essential and of an important entity, the
two mapping files and their spacing, and the prompt map. Mutation run: each
of the six sources put back as it was fails it (6 of 6), and so does each of
the six review precisions undone one at a time (« audit esterno periodico »,
« verifiche e ispezioni in loco », « verificações e inspeções », the art. 37
summary, « Vigilanza : », the prompt's half-sentence); a French comment's
spacing changed passes. Each file was restored by its bytes and checked by md5.

## Defect: the Italian pages gave the deadlines of the entities first listed in 2026 to every entity (found and fixed 2026-11-17)
<!-- meta: theme=framework,incident; type=deadline-model,surface-inconsistency,i18n; date=2026-11-17; surfaces=marketing,ui,i18n,test; guard=apps/web/test/it-2026-cohort-dates-carry-their-condition.test.ts -->

- **Why:** found by the work on #1270, which reads the determination for the
  diagnostic. Det. ACN 127434/2026 sets fixed dates for the entities first
  listed in 2026 only. The 2026 list also holds the entities listed in 2025,
  so a page that gave those dates « per la coorte 2026 », or with no
  condition, told an entity listed in 2025 that it had until 31 luglio 2027.
- **Read on 2026-11-17, in full:** Det. ACN 127434/2026. Its citation, its
  URLs, the copy on file and the verbatim of art. 1, 2 and 5 are in the
  section « Det. ACN n. 127434/2026: the terms of the entities first listed
  in 2026, read in full (2026-11-17) » above, read the same day by the other
  lane for #1270. With it, art. 3 of Det. ACN 379907/2025 and art. 7 c. 3 of
  D.Lgs. 138/2024, both on file:

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The terms the entities listed in 2025 keep | Det. 379907/2025, art. 3 | "Il termine per l’adozione delle misure di sicurezza di base di cui agli allegati 1 e 2 è fissato in diciotto mesi dalla ricezione, da parte del soggetto NIS della comunicazione di inserimento nell’elenco dei soggetti NIS." (c. 1); "Il termine per l’adempimento dell’obbligo di notifica degli incidenti significativi di base descritti negli allegati 3 e 4 è fissato in nove mesi dalla ricezione [...]" (c. 2) | verified |
| Inclusion and permanence | D.Lgs. 138/2024, art. 7 c. 3 | "a) l’inserimento nell’elenco dei soggetti essenziali o importanti; b) la permanenza nell’elenco dei soggetti essenziali o importanti;" | verified |

| Surface | Said | Says now |
|---|---|---|
| `/it/diagnosi`, FAQ (structured data) | « Quali sono i termini operativi per la coorte 2026? »: « Per la coorte 2026 [...] l'implementazione delle misure tecniche di base dell'art. 24 c. 2 deve essere completata entro il 31 luglio 2027; la capacità di notifica incidenti decorre dal 1° gennaio 2027 » | both groups: the entities first listed in 2026 with art. 1 c. 1 and 2; those listed in 2025 with art. 3 of Det. 379907/2025 (eighteen months for the measures, nine for the duty to notify, from the communication of inclusion), which art. 1 c. 3 keeps |
| `/it/diagnosi`, warning box and « Termini critici » | « Per la coorte 2026, la capacità di notifica incidenti decorre dal 1° gennaio 2027 e le misure tecniche di base vanno implementate entro il 31 luglio 2027 »; « Termini critici (coorte 2026) » | the same two groups; the registration window cites art. 7 c. 1 |
| `/it/misure-acn-conformita`, « Entro quando bisogna adottare le Misure ACN? » (structured data and page) | « Per la coorte di soggetti inseriti nel 2026 [...] I termini decorrono dalla comunicazione individuale di inserimento nell'elenco »: the dates of the entities listed in 2026 and the rule of those listed in 2025 in one answer | each group with its own rule |
| `/it/misure-acn-conformita`, list of determinations | « Det. ACN 127434/2026 — termini per la coorte 2026 » | « termini per i soggetti inseriti per la prima volta nell'elenco nel 2026 », and art. 1 c. 3 |
| `/it` landing, banner and closing paragraph | « Termini operativi DLgs 138/2024 — coorte 2026 »; « cosa deve fare per implementare le 10 misure dell'art. 24 c. 2 entro il 31 luglio 2027 » | both groups in the banner; the closing paragraph gives the date with the entities it binds |
| Italian FAQ (`apps/web/src/lib/faq/it-faq.ts`) | « 127434/2026 (termini coorte 2026) » | « 127434/2026 (termini per i soggetti inseriti per la prima volta nel 2026) » |
| The Misure ACN dashboard's label for the determination, every locale | « Det. 127434/2026 — termini cohort 2026 (entro 31 luglio 2027) »: « cohort » in English inside the Italian label (« coorte » in Italian and Dutch), the date translated in Polish, Lithuanian and Hungarian | « Det. 127434/2026: termini per i soggetti inseriti per la prima volta nell'elenco nel 2026 (misure entro il 31 luglio 2027) », the same Italian label in every locale, as for the other determinations (the dashboard renders it with `lang="it-IT"`) |

The rewritten sentences also name the object as the act does: the security
measures of Allegati 1 and 2 of Det. 379907/2025, which specify the
obligations of artt. 23 and 24, where the pages said « le 10 misure dell'art.
24 c. 2 »; and the duty to notify, where they said « capacità di notifica ».
No rewritten string carries a long dash.

Already right, and read by the guard too: the Italian fiche
(`apps/web/src/lib/countries/italy.ts`) and
`/it/notifica-incidente-csirt-italia`, which gave both groups from the ACN's
FAQ (ISB.G.3, MSB.3).

**The guard.** `apps/web/test/it-2026-cohort-dates-carry-their-condition.test.ts`
(new) reads the acts on file first: Det. 127434/2026 (the title, art. 1 c. 1
to 3, art. 5 c. 2), Det. 379907/2025 (art. 3 c. 1 and 2), D.Lgs. 138/2024
(art. 7 c. 3 lett. a) and b)). It then reads every page under `/it`, the
landing, the Italian FAQ and the fiche, sentence by sentence: a sentence
that gives 31 luglio 2027 or 1° gennaio 2027 names the entities included in
2026; a surface that gives one of them gives the rule of the entities listed
in 2025 (nine months for the duty to notify, eighteen for the measures); no
surface says « coorte 2026 ». The dashboard's label is the same Italian label
in every locale, with no « cohort » and no long dash. Mutation run: 14 caught
(the base version of six files: both pages, the landing, the FAQ, the Italian
and the English dictionaries; the warning box without its entities; the
measures' answer given to every entity; « coorte 2026 » back in the FAQ; the
landing's banner without the 2025 rule; the Polish label back; the fiche's
notification date without its entities; a new sentence with the date and no
condition; art. 1 c. 3 dropped from the act on file), and 2 controls pass (an
unrelated « 21 gennaio 2027 »; the condition in the act's own words). Each
file was restored by its bytes and checked by md5.

Since #1270 the guard also reads the Italian diagnostic
(`apps/web/src/components/diagnostic/it-config.ts`), for « coorte 2026 »,
which fails it anywhere in the file, comments included. Its dates come from
constants that the
result texts interpolate, which a rule reading the source sentence by
sentence cannot see: a result text with the measures' date and no entities
passes this guard, and fails the other lane's
`apps/web/test/it-diagnostic-cohort-terms.test.ts`, which reads the texts
as the diagnostic renders them.

The dates are read with the code comments blanked: a comment is not a
surface, so it neither gives a date nor lends a sentence its condition.
« coorte 2026 » is still refused in a comment. Mutation run, each file
restored by its md5: before the change, a condition moved into a JSX
comment excused the notice of `/it/diagnosi`, and a bare date in a `//`
comment failed the guard; after it, the first is caught and the second
passes, and the guard still catches the notice without its condition and
« coorte 2026 » in visible text and in a block comment.


**Left open, then closed by the other lane.** The diagnostic's result texts
(`apps/web/src/components/diagnostic/it-config.ts`), the Italian document
prompts and the regulatory data (`countries/it.yaml`, the soft-law entry, the
incident configuration) gave the same dates. They belong to the other lane,
which corrected them in #1270: « Defect: the Italian diagnostic gave the 2026
cohort's deadlines to every entity, and cited Det. 379907/2025 for one of
them (fixed 2026-11-17) » above.

## Defect: /it/diagnosi put public administrations in allegato I, and the Italian pages said « abbracciato » for in scope (found and fixed 2026-11-17)
<!-- meta: theme=scoping; type=law-misread,i18n; date=2026-11-17; surfaces=marketing,ui,i18n,test; guard=apps/web/test/it-public-administrations-and-scope-words.test.ts -->

- **Why:** found on 2026-11-17 while reading the diagnostic strings of #1270
  against the decree. `/it/diagnosi` said, in its HowTo (structured data),
  « Il DLgs 138/2024 abbraccia gli allegati I e II — incluse le pubbliche
  amministrazioni centrali nell'allegato I », and in its list of criteria
  « allegato I (alta criticità — incluse le pubbliche amministrazioni
  centrali) ». That is the directive's layout (Annex I, sector 10). The
  Italian decree names no public administration in its allegato I and gives
  them their own allegato III. The pages also said « abbracciato »
  (« embraced ») for « in scope », twelve times, in the page title among
  other places; the decree's word is « rientrano » (art. 3 c. 1).
- **Read on 2026-11-17:** D.Lgs. 138/2024 as filed
  (`docs/research/eur-lex/it-dlgs-138-2024.txt`): art. 3 c. 1 and 6, art. 6
  c. 1 lett. e), art. 24 c. 2 lett. d), allegato I in full. The same facts
  are recorded in the section "Scope and classification: D.Lgs. 138/2024
  Art. 3, Art. 4, Art. 6 and Allegati I to IV, read in full (2026-10-23)".

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Who is in scope, in the decree's words | art. 3 c. 1 | "Nell’ambito di applicazione del presente decreto rientrano i soggetti pubblici e privati delle tipologie di cui agli allegati I, II, III e IV" | verified |
| Public administrations have allegato III | art. 3 c. 1 | "Gli allegati III e IV descrivono, rispettivamente, le categorie di pubbliche amministrazioni e le ulteriori tipologie di soggetto a cui si applica il presente decreto." | verified |
| At any size | art. 3 c. 6 | "Il presente decreto si applica, altresì, anche indipendentemente dalle loro dimensioni, alle pubbliche amministrazioni di cui all’articolo 1, comma 3, della legge 31 dicembre 2009, n. 196, ricomprese nelle categorie elencate nell’allegato III." | verified |
| The central ones are essential | art. 6 c. 1 lett. e) | "indipendentemente dalle loro dimensioni, le pubbliche amministrazioni centrali di cui all’allegato III, comma 1, lettera a)" | verified |
| Allegato I names none | allegato I, in full | no "pubblica amministrazione" and no "pubbliche amministrazioni" between its title and allegato II | verified (absence) |
| The supply chain | art. 24 c. 2 lett. d) | "sicurezza della catena di approvvigionamento, ivi compresi gli aspetti relativi alla sicurezza riguardanti i rapporti tra ciascun soggetto e i suoi diretti fornitori o fornitori di servizi" | verified |

| Surface | Said | Says now |
|---|---|---|
| `/it/diagnosi`, HowTo step « Individui il settore » (structured data) | « Il DLgs 138/2024 abbraccia gli allegati I e II — incluse le pubbliche amministrazioni centrali nell'allegato I. » | the entities of the sectors of allegati I and II, then « Le pubbliche amministrazioni sono elencate per categorie nell'allegato III e rientrano nell'ambito a prescindere dalla dimensione (art. 3 c. 1 e 6). » |
| `/it/diagnosi`, criterion « Settore » | « allegato I (alta criticità — incluse le pubbliche amministrazioni centrali) » | allegati I and II, then the same sentence on allegato III (art. 3 c. 6) |
| `/it/diagnosi`: title (page, Open Graph, Twitter card), the FAQ question on suppliers (structured data and page), special categories, classification paragraph, closing paragraph | « La sua impresa è abbracciata? », « sono abbracciato? », « sono abbracciati », « Se è abbracciato », « se è abbracciato » | « rientra nell'ambito? », « rientro nell'ambito? », « rientrano nell'ambito », « se rientra nell'ambito »; the classification paragraph takes #1263's text word for word, so the two merge cleanly |
| `/it/faq`, link to the entities page | « Allegato I/II, criterio dimensionale e PA centrali — chi è abbracciato dal decreto NIS » | « Allegati I e II, criterio dimensionale, pubbliche amministrazioni dell'allegato III: chi rientra nell'ambito del decreto NIS » |
| `/it` landing, card « Fornitori PA » | « Anche se non direttamente abbracciato, art. 24 c. 2 lett. d) impone gestione catena di approvvigionamento. » (the decree binds the NIS entity, not its supplier) | « Anche se non rientra direttamente nell'ambito, i suoi clienti NIS devono curare la sicurezza della catena di approvvigionamento, compresi i rapporti con i diretti fornitori (art. 24 c. 2 lett. d)). » |
| `/it` landing, closing paragraph | « se è abbracciato » | « se rientra nell'ambito » |
| Every Italian page, the landing, the Italian FAQ and the Italian dictionary (22 lines) | « pre-compila », « pre-compilato », « pre-compilazione » | « precompila », « precompilato », « precompilazione » |

No rewritten string carries a long dash: three paragraphs that took
« precompila » lost theirs (the landing's update package, its ten measures,
the ACN package page).

**The guard.** `apps/web/test/it-public-administrations-and-scope-words.test.ts`
(new) reads the decree on file (art. 3 c. 1 and 6, art. 6 c. 1 lett. e),
allegato I from its title to allegato II), then every page under `/it`, the
landing, the Italian FAQ and the Italian dictionary: no surface places
public administrations inside allegato I, `/it/diagnosi` gives them allegato
III with art. 3, and no surface says « abbracci… » or « pre-compil… ».
Mutation run, each file restored by its bytes: 12 caught (`/it/diagnosi`,
`/it/faq`, the landing and the dictionary as on `main`; the HowTo putting
them back in allegato I; the criterion putting them inside allegato I's
brackets; `/it/diagnosi` without allegato III in both places; « abbracciato »
in a new FAQ sentence; « pre-compila » back on the landing and in the
dictionary; the archive's art. 3 c. 6 pointing to allegato I; the archive's
allegato I with a public-administration sector), 2 controls pass (the
central administrations of allegato III called essential under art. 6 c. 1
lett. e); public administrations named next to allegato II).

**Left open, then closed.** The diagnostic's result texts
(`apps/web/src/components/diagnostic/it-config.ts`, the other lane) said
« abbracciata » five times; its owner was told on 2026-11-17 and changed them
in #1270. Since then the guard reads the file: « è abbracciata da » put back
in a result text fails it.

## Defect: the Italian PSSI mapped the sixteen ambiti of GV.PO-01 onto measures from memory (fixed 2026-11-18)
<!-- meta: theme=framework,documents; type=wrong-citation,scope-error; date=2026-11-18; surfaces=prompt,data,doc-gen; guard=packages/regulatory-data/test/it-acn-policy-areas.test.ts -->

**Why.** The PSSI prompt asks for a « Gerarchia Documentale » mapped on the
sixteen ambiti of GV.PO-01 punto 1, and the model added a column of ACN
measures for each ambito. Nothing in the prompt said which measures those
are. Golden-set T3 (18 PSSI generated through the production route,
2026-11-18):

- 12 gave « j) sicurezza fisica » PR.IR alone. Tabella 1 gives it PR.AA-06
  punto 1, in both Allegati.
- 5 of the 12 written for important entities put RC.CO under h) or p). The
  category exists only in Allegato 2 (RC.CO-03, soggetti essenziali).
- In the one read row by row (IT-A, draw 2), other rows strayed the same
  way: PR.DS-11 and RC.RP under h), PR.AT under c), PR.DS-02 under n).

**Sources read.**

- Allegati 1 and 2 of Det. ACN 379907/2025 as PDF (`allegato-1-v2`,
  `allegato-2-v2`, linked from https://www.acn.gov.it/portale/nis/modalita-specifiche-base),
  fetched again on 2026-11-18. Same SHA-256 as the copies recorded above
  (`260acba9…`, `c8466e38…`), same text as the archive
  `docs/research/eur-lex/it-det-acn-379907-2025-allegato-{1,2}.txt`. Tabella 1
  is in the « Appendice »: Allegato 1 p. 12, Allegato 2 p. 15.
- The two workbooks
  (`modalita-e-specifiche-di-base-nis-soggetti-{importanti,essenziali}`),
  fetched the same day: same SHA-256 as the archived
  `frameworks/sources/misure-acn/{importanti,essenziali}.xlsx`
  (`ce695c2f…`, `79534e97…`).

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The ambiti's policies include at least the requisiti of tabella 1 | All. 1 and 2, GV.PO-01 punto 2 | « Per gli ambiti di cui al punto 1 sono incluse almeno le politiche in relazione ai requisiti indicati nella tabella 1 in appendice al presente allegato. » | ✅ |
| j) is PR.AA-06 punto 1, in both Allegati | Tabella 1 | « j) Sicurezza fisica PR.AA-06: punto 1. » | ✅ |
| The ambito is set per requisito: PR.IR-01 punti 1 e 2 are in i), punto 3 in n) | All. 1 Tabella 1 | « PR.IR-01: punti 1 e 2. » (under i); « n) Protezione delle reti e delle comunicazioni. PR.IR-01: punto 3. » | ✅ |
| Allegato 2 adds PR.IR-03 punto 1 to n) and RC.CO-03 punto 1 to p) | All. 2 Tabella 1 | « PR.IR-03: punto 1. », « RC.CO-03: punto 1. » | ✅ |
| 73 of Allegato 1's 87 requisiti, and 96 of Allegato 2's 116, are in an ambito | Tabella 1, counted | the others are the procedures « nel rispetto delle politiche di cui alla misura GV.PO-01 » | ✅ |
| The workbooks' « Ambiti politiche » column is tabella 1, requisito by requisito, in both annexes | XLSX column G against the PDF | none differs | ✅ |
| Three labels differ from GV.PO-01 punto 1. The workbooks drop « informatiche » from h). Tabella 1 of Allegato 1 words p) « Gestione degli incidenti, ivi inclusi la risposta e ripristino. ». Punto 1 and tabella 1 of Allegato 2 say « risposta agli incidenti e ripristino ». The product names the ambiti with punto 1's words. | All. 1 p. 12; XLSX column G | | ✅ |

**What changed.**

- The catalogue keeps the ambito of each requisito. The generator
  (`gen-misure-acn-objectives.py`) writes `policy_area`, the ambito's letter,
  on every requisito the workbook assigns one. The loader exposes it as
  `policyArea`. A measure's `section` stays the ambito of its first row, so
  PR.IR-01 still shows i) where it is displayed.
- The PSSI prompt, and a regenerated section of it, receive tabella 1 of the
  entity's own Allegato (`apps/ai-service/src/lib/acn-policy-areas.ts`).
  - The rows are read from the catalogue and filtered by class, with the
    annexes' « punto » numbering.
  - The rule is that each ambito lists the measures tabella 1 assigns it and
    no other.
  - For an important entity, the block adds that measures found only in
    Allegato 2 are not requirements of the entity. It names none of them: a
    measure named to the model reaches the document, and the bench scores an
    essential-only measure cited for an important entity.

**Guards.**

- `packages/regulatory-data/test/it-acn-policy-areas.test.ts` reads tabella 1
  in both archived Allegati and checks the catalogue against it:
  - entry by entry, each requisito under exactly one ambito and nothing else;
  - group by group, each label centred on its rows as the layout prints them,
    so a requisito moved to the next ambito moves the centre.
  - It fails on each of four mutations: PR.IR-01 punto 3 put in i), GV.SC-01
    moved to d), PR.AA-06 left without an ambito, RC.CO-03 given to important
    entities. On main, `policy_area` does not exist.
- `apps/ai-service/test/document-prompt-acn-policy-areas.test.ts` builds the
  prompts that run:
  - the PSSI receives its own Allegato's table, whole and as a regenerated
    section;
  - no other Italian document and no other framework receives it;
  - the ambiti are named in GV.PO-01 punto 1's words, as both Allegati print
    them.
  - It fails when either call site is removed, or the classes are swapped.

**Not done.**

- No gate reads the delivered PSSI's mapping. Whether the table is enough is
  for a new draw to measure. Running one is the maintainer's decision, for its cost.
- `derived-prompts/acn-normative.ts`, which only its tests call, still names
  a measure's ambito through `section`. Done on 2026-11-22: see the entry
  on the anchor block's « sezioni », below.

## The frame's sanctions row, the sanctions of every framed document, and the PSSI's sixteen areas (2026-11-17)

<!-- meta: theme=sanctions,documents; type=law-misread,surface-inconsistency; date=2026-11-17; surfaces=doc-gen,prompt,ui,data; guard=packages/regulatory-data/test/it-quadro-legale.test.ts,packages/regulatory-data/test/it-fine-the-higher-amount.test.ts,apps/web/test/it-diagnostic-sanctions-follow-art-38.test.ts -->

- **Sources read on 2026-11-17:** the decree as published,
  `docs/research/eur-lex/it-dlgs-138-2024.txt` (GU Serie generale n. 230 of
  01/10/2024), art. 38 commi 9 and 11; the ACN catalogue
  `packages/regulatory-data/src/nis2-mappings/frameworks/misure-acn.yaml`,
  generated from the authority's XLSX, misura GV.PO-01, punto 1.
- **Why:** the review of the golden-set T1 rerun counted three defects that
  came from our inputs, not from the models:
  1. the frame's « Sanzioni » row said « fino a euro 10.000.000 o al 2% » (and
     7.000.000 or 1,4 %): two amounts read as an alternative, where the decree
     gives the higher of the two;
  2. Sonnet wrote « la presente Politica non riporta importi né percentuali »
     in 8 PSSI of 9, in documents whose frame gives the ceilings. The frame
     instruction allows a legal reference outside the frame « SOLO se
     espressamente indicato in questo prompt », the PSSI prompt names
     « Conformità e Sanzioni (art. 38 DLgs 138/2024) » without amounts, and the
     model never sees the frame, which is spliced in after generation;
  3. the PSSI prompt asked for the policies to be mapped on « i sedici ambiti
     di GV.PO-01, punto 1 » without listing them. The lists the models wrote
     from memory were wrong in 6 PSSI of 9 for Mistral Large 4 and 1 of 9 for
     Sonnet: areas missing (b, d, j or o), areas added.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The ceiling is the higher of the two amounts | art. 38 c. 9 lett. a) and b) | "se tale importo è superiore" | ✅ |
| Its minimum | art. 38 c. 9 lett. a) and b) | "il cui minimo è fissato nella misura di un ventesimo del massimo edittale"; "… di un trentesimo del massimo edittale" | ✅ |
| Letters a) and b) exclude public administrations | art. 38 c. 9 lett. a) and b) | "escluse le pubbliche amministrazioni" | ✅ |
| Public administrations, and some public soggetti of Allegato IV, that are essential: EUR 25 000 to 125 000 | art. 38 c. 9 lett. c) | "per le pubbliche amministrazioni di cui all'allegato III, nonché per i soggetti rientranti fra le tipologie di cui all'allegato IV, punto 1, partecipati o sottoposti a controllo pubblico, e punto 4, laddove individuati secondo le modalità di cui all'articolo 40, comma 4, che sono soggetti essenziali, con sanzioni amministrative pecuniarie da euro 25.000 a euro 125.000" | ✅ |
| … a third lower when they are important | art. 38 c. 9 lett. d) | "le sanzioni amministrative pecuniarie di cui alla lettera c) sono ridotte di un terzo" | ✅ |
| The same for the violations of comma 10: EUR 10 000 to 50 000, a third lower when important | art. 38 c. 11 lett. c) and d) | "da euro 10.000 a euro 50.000"; "le sanzioni amministrative pecuniarie di cui alla lettera c) sono ridotte di un terzo" | ✅ |
| Commi 5 and 6 are about natural persons, not the fines of comma 9 | art. 38 c. 5 and 6 | "Qualsiasi persona fisica responsabile di un soggetto essenziale [...] assicura il rispetto delle disposizioni di cui al presente decreto"; "l'applicazione della sanzione amministrativa accessoria della incapacità a svolgere funzioni dirigenziali" | ✅ |
| The sixteen areas the policies must cover, the same in both annexes | Det. ACN 379907/2025, Allegati 1 and 2, misura GV.PO-01, punto 1 (catalogue: GV.PO-01.R1, applicable to EE and EI) | "Sono adottate e documentate politiche di sicurezza informatica per almeno i seguenti ambiti: a) gestione del rischio; […] p) risposta agli incidenti e ripristino." | ✅ |

On 2026-11-18 a review of the public pages found the same reading of art. 38
in three more surfaces: the Italian diagnostic, the reference line on
sanctions and the two sanction bands of the ACN catalogue. The diagnostic
classes a central public administration as essential (art. 6 c. 1 lett.
e)) and told it the amounts of letter a), which excludes it.

A sweep of the fines of four other Member States, the same day, then found
the same reading in the scope engine's essential and important verdicts and
in a note of the national data. The verdicts' bases also cited comma 5, on
the natural persons responsible for an essential entity, and comma 6, on the
accessory incapacity, for the fines of comma 9.

The « SENZA importi né percentuali » of
`packages/prompts/src/templates/it/documents.ts` (l. 92) did not reach the
models: nothing on the generation path reads that library
(`docs/reference/document-catalogue-map.md`, row 6). It is left as it is.

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| The frame's « Sanzioni » row, both classes (`it-quadro-legale.ts`) | « fino a euro 10.000.000 o al 2% », no minimum, nothing on public administrations | the decree's words: « fino a un massimo di [...], se tale importo è superiore, il cui minimo è fissato [...] », « escluse le pubbliche amministrazioni », and the ranges of letters c) and d) of commi 9 and 11 |
| The frame instruction of every Italian document that receives the frame (`native-doc-prompts.ts`) | nothing on sanctions | a document that speaks of sanctions refers to the « Quadro Legale e Normativo » section, without repeating amounts or percentages and without writing that it gives none |
| The PSSI prompt | « elenca i sedici ambiti » | the sixteen areas quoted in full after « GV.PO-01, punto 1 », checked word for word against the catalogue by `apps/ai-service/test/it-prompt-requirements-verbatim.test.ts` |
| The Italian diagnostic's verdicts that name art. 38 (`apps/web/src/components/diagnostic/it-config.ts`) | « sanzioni fino a 10 M € o 2 % del fatturato mondiale » (essential) and « fino a 7 M € o 1,4 % » (important); a central public administration was told the first | the higher amount and its minimum for each class; a central public administration is told « da 25.000 a 125.000 € » (lett. c)). Guard: `apps/web/test/it-diagnostic-sanctions-follow-art-38.test.ts`, which runs every sector, category and size |
| The reference line on sanctions (`transposition-references.ts`), in five languages. The national requirements panel shows it; the document generator of core-api copies its English into the documents it writes | « 10 M EUR or 2% … 7 M EUR or 1.4% » | the higher amount and the minimum for each class, the public administrations left out, and their amounts under commi 9 and 11. Guard: `packages/regulatory-data/test/it-fine-the-higher-amount.test.ts` |
| The two sanction bands of `misure-acn.yaml` (no surface renders them) | `applies_to` named allegato III, the public administrations, for the amounts of letters a) and b); no minimum | the minimum in `basis`; the public administrations left out, with the letter that governs them. Same guard |
| The scope engine's essential and important verdicts and their bases (`scope/it.yaml`) | « Sanzione massima : €10M oppure 2 % del fatturato annuo mondiale. »; « la sanzione amministrativa è ridotta : €7M oppure 1,4 % del fatturato. »; bases « art. 38 c. 5 (sanzioni essenziali) » and « art. 38 c. 6 » | the diagnostic's words: « Sanzioni amministrative pecuniarie fino a 10 M € o al 2 % del fatturato annuo mondiale dell'esercizio precedente, se tale importo è superiore, il cui minimo è un ventesimo del massimo edittale (art. 38 c. 9 lett. a)) », the same with 7 M €, 1,4 %, a thirtieth and lett. b) for the important one; the bases cite c. 9 lett. a) and b). Same guard |
| The note on the two classes in `countries/it.yaml` | « Massimo sanzione pecuniaria: essenziali 10M€/2%, importanti 7M€/1,4% » | « (art. 38 c. 9 lett. a) e b), escluse le pubbliche amministrazioni): essenziali 10M€ o 2%, importanti 7M€ o 1,4%, se tale importo è superiore ». Same guard |

## Defect: the Italian surfaces gave the fines of art. 38 c. 9 without the higher amount, and without the band of the public administrations (found and fixed 2026-11-18)
<!-- meta: theme=sanctions,registration; type=law-misread,scope-error,surface-inconsistency; date=2026-11-18; surfaces=marketing,ui,i18n,docs,test; guard=apps/web/test/it-fines-keep-the-higher-amount-and-the-public-administrations.test.ts -->

- **Why:** the other lane pointed at the fiche's FAQ, whose answer to
  « Quali sono le sanzioni in Italia? » gave « Fino a 10 milioni di euro o il
  2% del fatturato mondiale » with neither the rule that decides between the
  two amounts nor the exclusion of the public administrations. A search of
  every Italian surface of the web lane for the amounts of art. 38 c. 9 and
  c. 11 found the rest, and the guard's first run found two more.
- **Read on 2026-11-18, in full:** art. 38 of D.Lgs. 138/2024 and its
  allegato IV, in the decree as filed
  (`docs/research/eur-lex/it-dlgs-138-2024.txt`, GU Serie generale n. 230 of
  1 October 2024). The section « Sanctions — D.Lgs 138/2024, art. 38
  (verified 2026-07-26) » above quoted lett. a) and b) up to the amounts; the
  other lane completes both quotes in its section « The frame's sanctions
  row, the sanctions of every framed document, and the PSSI's sixteen
  areas ».

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Soggetti essenziali: the higher of the two amounts, public administrations excluded, a minimum of a twentieth | art. 38 c. 9 lett. a) | "per i soggetti essenziali, escluse le pubbliche amministrazioni, con sanzioni amministrative pecuniarie fino a un massimo di euro 10.000.000 o del 2% del totale del fatturato annuo su scala mondiale per l'esercizio precedente del soggetto, calcolato secondo le modalità previste della raccomandazione 2003/361/CE della Commissione, del 6 maggio 2003, se tale importo è superiore, il cui minimo è fissato nella misura di un ventesimo del massimo edittale" | verified |
| Soggetti importanti: the same, a minimum of a thirtieth | art. 38 c. 9 lett. b) | "per i soggetti importanti, escluse le pubbliche amministrazioni, con sanzioni amministrative pecuniarie fino a un massimo di euro 7.000.000 o dell'1,4% del totale del fatturato annuo su scala mondiale per l'esercizio precedente del soggetto, calcolato secondo le modalità previste della raccomandazione 2003/361/CE, se tale importo è superiore, il cui minimo è fissato nella misura di un trentesimo del massimo edittale" | verified |
| The public administrations, and some publicly owned or controlled entities, when essential | art. 38 c. 9 lett. c) | "per le pubbliche amministrazioni di cui all'allegato III, nonché per i soggetti rientranti fra le tipologie di cui all'allegato IV, punto 1, partecipati o sottoposti a controllo pubblico, e punto 4, laddove individuati secondo le modalità di cui all'articolo 40, comma 4, che sono soggetti essenziali, con sanzioni amministrative pecuniarie da euro 25.000 a euro 125.000" | verified |
| The same, when important | art. 38 c. 9 lett. d) | "[...] che sono soggetti importanti, le sanzioni amministrative pecuniarie di cui alla lettera c) sono ridotte di un terzo" | verified |
| The same entities, for the violations of comma 10 | art. 38 c. 11 lett. c) and d) | "[...] che sono soggetti essenziali, con sanzioni amministrative pecuniarie da euro 10.000 a euro 50.000"; when important, "le sanzioni amministrative pecuniarie di cui alla lettera c) sono ridotte di un terzo" | verified |
| Allegato IV, points 1 and 4 | allegato IV | "1. Soggetti che forniscono servizi di trasporto pubblico locale." / "4. Società in house, società partecipate e società a controllo pubblico, come definite nel decreto legislativo 19 agosto 2016, n. 175." | verified |

| Surface | Said | Says now |
|---|---|---|
| Fiche, FAQ « Quali sono le sanzioni in Italia? » (`apps/web/src/lib/countries/italy.ts`) | « Fino a 10 milioni di euro o il 2% del fatturato mondiale per i soggetti essenziali, e 7 milioni o l'1,4% per i soggetti importanti (art. 38 D.Lgs 138/2024) » | both maxima « se tale importo è superiore », with their minimum; the public administrations excluded, with their bands under lett. c) and d), and under comma 11 lett. c) and d) |
| Fiche, the notes of its two rows (the record the page does not show) | the higher amount, no exclusion | the exclusion, and the bands of lett. c) or d) and of comma 11 |
| English page (`countries-seo.ts`, Italy): `finesEssential`, `finesImportant` and the FAQ | « Up to EUR 10 million or 2% of global annual turnover »; the FAQ as the fiche's | « whichever is higher », the letter, and the public administrations' band; the FAQ as the fiche's now |
| `/it/diagnosi`, the answer on the two classes (structured data) | named the central administrations of allegato III among the soggetti essenziali, then « L'ACN può sottoporli [...] a sanzioni fino a 10 M € o 2 % del fatturato mondiale »; « 7 M € o 1,4 % » for the important ones | « se tale importo è superiore » for both classes, and the public administrations' band beside each |
| `/it/diagnosi`, « Quali sanzioni sono previste? » | the higher amount for the essential entities only, nothing on public administrations | the higher amount for both classes, and the bands of lett. c) and d) |
| `/it/soggetti-essenziali-importanti`, the two classes' ceilings | « Fino a 10 M€ o 2 % del fatturato annuo mondiale », « Fino a 7 M€ o 1,4 % del fatturato annuo mondiale » | « se tale importo è superiore », the letter, and the public administrations' band |
| `/it/registrazione-piattaforma-acn`, the risks | the bands of comma 11 for essential and important entities | and the public administrations' band (comma 11 lett. c) and d)) |
| `/it` landing, the paragraph on deadlines, and the two sanction cards | « Sanzioni fino a 10 M € o 2 % del fatturato mondiale per i Soggetti Essenziali »; the cards gave the higher amount, no public administrations | « se tale importo è superiore » in the paragraph; the public administrations' band in the paragraph and in each card |
| `/nis2-fines`, the Italy card (English) | « (€10M/2% for soggetti essenziali, €7M/1.4% for soggetti importanti) » | « whichever is higher », and the public administrations' band |
| Course `foundations-misure-acn`: module 1 (table, and the explanation of `q3-essenziali-importanti`) and module 2 | the table's « Chi » row puts the central public administrations among the essential entities, and its « Tetto sanzione » row gave them « 10 mln € o 2 % [...] (il maggiore) »; the explanation « 10 mln € / 2 % vs 7 mln € / 1,4 % »; module 2 « le pubbliche amministrazioni hanno importi propri (comma 9, lettere c e d) », without the amounts | the bands of lett. c) and d) in the table and in module 2; the explanation with the higher amount and the bands |
| Misure ACN dashboard card, 22 locales | the « Soggetti essenziali » card, « Fino a 10 M€ o al 2% del fatturato annuo totale a livello mondiale (il valore maggiore) », highlighted for an organisation classified essential, a public administration included | a line of its own under the two classes: the public administrations' bands under lett. c) and d), in every locale (`app.dashboard.misureAcn.sanctions.publicAdministrations`) |

**The guard.** `apps/web/test/it-fines-keep-the-higher-amount-and-the-public-administrations.test.ts`
(new) checks the decree as stored, word for word, then reads the Italian
surfaces of the web lane: the fiche, the English page's block, every file
under `/it`, the landing, the fines page's Italy card, the Italian FAQ and the
Misure ACN course, code with its comments blanked. A clause that gives the
amount and the share of turnover of lett. a) or b) says that the higher one
applies. A string of the source, or a line of a slide, that gives them also
gives the band of lett. c), unless it is about Article 34 of the directive;
one that gives the bands of comma 11 gives the public administrations' one.
The dashboard card is read in its 22 locales. Each minimum is the number of
amounts the guard reads today. Its first run found the landing's two sanction
cards, where the amount and the rule sit on separate lines of JSX that the
search by line had read apart. Mutation run, each file restored by its md5:
25 caught (every fix undone one at a time, the card's line removed in
every locale and in one, and three forms planted: « 10.000.000 di euro », a
sentence of its own with « 7 milioni o 1,4 % », and « €7M » cut from its
« whichever is higher »), 3 controls pass (a clause on the directive's
floor without the public administrations' band, the German block without the
higher amount, and the card's code comment).

**Learners.** The slides are read from the deployed files. The explanation of
`q3-essenziali-importanti` is in the database, in the published course
`foundations-decreto-nis-misure-acn-it` (module 1): it is reseeded after the
deploy.

**Left open.**
- Closed by the other lane: its files carried the same defect, the
  documentary corpus (`it-quadro-legale.ts`), the diagnostic's results
  (`it-config.ts`) and the Italian reference (`transposition-references.ts`).
  Its owner corrected them in its own change, recorded above in « The frame's
  sanctions row, the sanctions of every framed document, and the PSSI's
  sixteen areas », with its own guards
  (`apps/web/test/it-diagnostic-sanctions-follow-art-38.test.ts`,
  `packages/regulatory-data/test/it-fine-the-higher-amount.test.ts`); this
  guard does not read them.
- The fiche's fines card renders « fino a 10 M€ o 2 % del fatturato
  mondiale » from `ceilingEUR` and `turnoverPct`, the same way for every
  country, without the rule between the two amounts. The rule differs by
  country (Poland's art. 73 ust. 4 has none for important entities), so the
  card needs it country by country.
- Germany's English block gives « Up to EUR 10 million or 2% of global annual
  turnover »; § 65(6) and (7) BSIG apply the share of turnover to an entity
  whose total turnover exceeds EUR 500 million.

## ACN determinations: the dates the ACN gives them (2026-11-18)

<!-- meta: theme=statute,registration; type=wrong-citation,surface-inconsistency; date=2026-11-18; surfaces=data,ui; guard=packages/regulatory-data/test/it-acn-determination-dates.test.ts -->

- **Sources read:**
  - the ACN's list of its general acts, « Amministrazione trasparente, Atti
    generali », https://www.acn.gov.it/portale/amministrazione-trasparente/atti-generali
    (retrieved 2026-11-17; the page says « Data Ultimo Aggiornamento 11
    Novembre 2026 »), archived as
    `docs/research/eur-lex/it-acn-atti-generali-2026-11-17.txt`;
  - Det. 155238/2026 in full, https://www.acn.gov.it/portale/documents/d/guest/detacn_categorizzazione_260409-v8_signed
    (PDF, 4 pages, sha256 7db5fd25e9020f68a8417eed2035d9cfa89f4a7f2b5b97b2ed978392c2dc4d2d,
    retrieved 2026-11-18), text archived as `docs/research/eur-lex/it-det-acn-155238-2026.txt`;
  - Det. 127434/2026, the PDF read in full on 2026-11-17 (sha256 84709af4…,
    section above), text archived as `docs/research/eur-lex/it-det-acn-127434-2026.txt`.
- **Why:** the drilldown of the Italian dashboard shows each determination's
  number, date, publication date and the date it applies from. It called Det.
  155238/2026 « del 9 aprile 2026 », published and in force that day. The
  soft-law corpus gave it 15 February 2026, gave Det. 127434/2026 9 January
  2026 and Det. 136118/2025 20 November 2025. None of these dates is one the
  ACN gives.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Det. 155238 is dated 20 April 2026 | ACN, Atti generali | « Determinazione del Direttore generale dell’ACN n. 155238 del 20 aprile 2026 » | ✅ |
| 9 April 2026 is the day the Tavolo NIS was heard, not the act's date | Det. 155238/2026, recitals | « SENTITO il Tavolo per l’attuazione della disciplina NIS di cui all’articolo 12 del decreto NIS nella riunione del 9 aprile 2026 » | ✅ |
| The act carries no date of its own; it was signed on 13 April 2026 | Det. 155238/2026, closing lines | « Roma, data di protocollazione »; « Firmato digitalmente da: Bruno Frattasi Data: 13/04/2026 12:10:57 » | ✅ |
| It applies from 1 May 2026 | Det. 155238/2026, art. 8 c. 2 | « La presente determinazione si applica a decorrere dal 1° maggio 2026. » | ✅ |
| It is published on the ACN's site and the sector authorities', with a communication in the Gazzetta Ufficiale | Det. 155238/2026, art. 7 c. 1 | « è pubblicata sul sito web dell’Agenzia per la cybersicurezza nazionale e sui siti web istituzionali delle Autorità di settore NIS e ne sarà data, altresì, comunicazione tramite pubblicazione nella Gazzetta Ufficiale » | ✅ |
| Four categories, ten macro-areas, two models by type of entity | Det. 155238/2026, art. 2 cc. 1 to 4 | « Il modello reca dieci macro-aree »; Allegato 1 for « le tipologie di soggetto di cui ai numeri 1, 2, 5, 6, 7 e 10, dell’allegato I, ai numeri 1, 2, 3, 4 e 5, dell’allegato II, nonché al numero 1 dell’allegato IV »; Allegato 2 for the others; « impatto alto; impatto medio; impatto basso; impatto minimo » | ✅ |
| The entity may depart from the pre-assigned category, keeping its assessment | Det. 155238/2026, art. 3 c. 3 | « possono indicare una categoria di rilevanza [...] diversa da quella pre-assegnata [...] In tal caso, i soggetti NIS conservano la documentazione recante tale valutazione » | ✅ |
| Activities under the national cyber security perimeter are « impatto alto » | Det. 155238/2026, art. 5 c. 1 | « è attribuita la categoria di rilevanza “impatto alto” » | ✅ |
| Det. 127434 is dated 13 April 2026 and applies from 30 April 2026 | ACN, Atti generali; Det. 127434/2026, art. 5 c. 2 | « n. 127434 del 13 aprile 2026 »; « La presente determinazione si applica a decorrere dal 30 aprile 2026. » | ✅ |
| Det. 136118 is dated 10 April 2025 | ACN, Atti generali | « n. 136118 del 10 aprile 2025 » | ✅ |
| Det. 112335/2026 is not in the list of general acts | ACN, Atti generali | (absent) | its date stays the year |

### What changed in the product

The catalogue and soft-law dates of Det. 127434 (2026-04-13, applies from
2026-04-30) were set by the section « Det. ACN n. 127434/2026: the terms of the
entities first listed in 2026, read in full » above; the guard of this
section now reads them against the ACN's list as well.

| Surface | Before | Now |
|---|---|---|
| `misure-acn.yaml`, Det. 155238 | « del 9 aprile 2026 », published 2026-04-09, « in vigore dalla pubblicazione » | « del 20 aprile 2026 », 2026-04-20, applies from 2026-05-01 |
| `soft-law/it.yaml` | 155238: 2026-02-15; 136118: 2025-11-20 | 2026-04-20; 2025-04-10 |
| `soft-law/it.yaml`, Det. 155238 | « publiée en Gazzetta Ufficiale »; ten macro-areas « sectorielles (Allegati I+II du DLgs) »; « Chaque soggetto reçoit sa catégorie après l'inscription au registre » | art. 7 and art. 2 as written; the entity lists and categorises each activity and service itself (art. 3) |

## The Italian soft-law corpus names only acts the ACN lists (2026-11-18)

<!-- meta: theme=framework,statute; type=fabrication,status-error; date=2026-11-18; surfaces=data; guard=packages/regulatory-data/test/it-soft-law-names-acts-the-acn-lists.test.ts -->

- **Sources read:**
  - the ACN's page « La normativa », https://www.acn.gov.it/portale/nis/la-normativa
    (retrieved 2026-11-18, HTML sha256 68c61050b230ebae89f57c9739f3430548dd2a06208d8fa5262d44ef2573c51d),
    archived as `docs/research/eur-lex/it-acn-la-normativa-2026-11-18.txt`;
  - Det. 301868/2026 in full, https://www.acn.gov.it/portale/documents/d/guest/determina_cvd-pdf_signed
    (PDF, 18 pages, sha256 b632da48593829d006ece4fc727e753d3cb2c4f3d92e02541f35ec2bae4c5cfe,
    retrieved 2026-11-18), text archived as `docs/research/eur-lex/it-det-acn-301868-2026.txt`;
  - Det. 112335/2026 in full, https://www.acn.gov.it/portale/documents/d/guest/2026_112335_detacn_comptavolo_signed
    (PDF, 3 pages, a scan with its own OCR, sha256 9c5280697c8a30ec10568196cb36aad42db5532612efe9cd732078e1f791c597,
    retrieved 2026-11-18). Not archived: it names the members of the Tavolo;
  - the decree on file, art. 16;
  - the two addresses the soft-law corpus gave, on 2026-11-18:
    `https://www.acn.gov.it/portale/nis/comunicazioni` and
    `https://www.acn.gov.it/portale/divulgazione/quaderni` both answer
    « Errore 404 Pagina non trovata », while the ACN's other pages answer 200
    to the same client; a search restricted to acn.gov.it finds no document
    by either name.
- **Why:** Det. 112335/2026 is the one act the ACN's list of general acts does
  not date (section above). Its legislation page, read for that date, also
  lists an act our data still awaited; and two entries of our soft-law corpus
  carry no act number and have no counterpart at the ACN.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The ACN lists eight determinations adopted under the decree | « La normativa », « Principali provvedimenti attuativi » | 112335/2026; 276206 « del 16 luglio 2025 »; 314287/2026; 301868 « del 06 ottobre 2026 »; 136118 « del 10 aprile 2025 »; 379907/2025; 127434/2026; 155238/2026 | ✅ |
| The national CVD policy is adopted, by Det. 301868 of 6 October 2026 | « La normativa » | « Determinazione ACN 301868 del 06 ottobre 2026 - Politica nazionale di divulgazione coordinata delle vulnerabilità » | ✅ |
| Its basis and procedure | Det. 301868/2026, recitals and art. 1 | « VISTO l’articolo 16, comma 4, del decreto NIS »; « ACQUISITA l’intesa del Ministero della giustizia con comunicazione prot. n. 1031/25-60/2/6 del 31 ottobre 2025 »; « SENTITO il Tavolo per l’attuazione della disciplina NIS nella riunione del 18 dicembre 2025 » | ✅ |
| It is published on the ACN's site; the act leaves its own date blank | Det. 301868/2026, art. 2 c. 1; closing line | « La politica nazionale di cui all’articolo 1 è pubblicata sul sito istituzionale dell’Agenzia per la cybersicurezza nazionale »; « Roma, » | ✅ |
| Its tasks attach to roles: CSIRT Italia, who reports, the manufacturer or provider | Det. 301868/2026, allegato 1, par. 2.1 to 2.3 | « Il Fabbricante o Fornitore: coopera con il CSIRT Italia nell'esecuzione delle analisi tecniche della vulnerabilità segnalata » | ✅ |
| CSIRT Italia coordinates, on request of a party; a report may be anonymous | DLgs 138/2024, art. 16 cc. 1 and 3 | « agisce da intermediario di fiducia agevolando, se necessario, l’interazione tra la persona fisica o giuridica che segnala la vulnerabilità e il fabbricante o fornitore […] su richiesta di una delle parti »; « possono segnalare in forma anonima, qualora lo richiedano » | ✅ |
| Det. 112335/2026 carries no date, and the ACN gives it none | Det. 112335/2026, closing line; « La normativa » | « Roma, data di protocollazione »; « Determinazione ACN 112335/2026 - Composizione del Tavolo per l’attuazione della disciplina NIS » | the year only |
| Det. 112335/2026 says nothing on when it applies | Det. 112335/2026, artt. 1 to 3 | (« Aggiornamento », « Composizione del Tavolo », « Invarianza della spesa ») | ✅ |
| The corpus's « Comunicazione ACN » of 2025-10-15 and « Quaderno ACN » of 2025-11-05 | acn.gov.it | « Errore 404 Pagina non trovata » at both addresses; no document by either name | ⛔ never published |

### What changed in the product

No screen read the two entries or the fields below. They are data that the
next reader, human or agent, takes as a source.

| File | Before | Now |
|---|---|---|
| `soft-law/it.yaml` | a « Comunicazione ACN sul calendario applicativo del DLgs 138/2024 » of 2025-10-15, weighed « binding_interpretation », and a « Quaderno ACN » « Cybersicurezza per le PMI » of 2025-11-05 | removed, with a comment that says why; the counts give 5 entries; « Comunicazioni, Quaderni » and « Quaderno ACN » replaced by the forms the ACN uses (« La normativa »; FAQ, Vademecum, Guida alla lettura) |
| `misure-acn.yaml`, Det. 112335 | `effective_date: 2026  # in vigore dalla pubblicazione (data esatta da confermare …)` | the year, with what the act and the ACN give |
| `misure-acn.yaml`, `publication_signals` | the CVD policy among the acts awaited | removed: adopted by Det. 301868/2026 |
| `countries/it.yaml`, art. 16 | « L'ACN adotta una politica nazionale CVD con Determinazione ex art. 40 c. 5 » | the decree's words, the act, its procedure, and whom it binds |

`packages/regulatory-data/test/it-soft-law-names-acts-the-acn-lists.test.ts`
reads the page on file. Every soft-law entry must name, by its number, an act
the ACN lists, and so must every determination of the catalogue. Det. 112335
keeps its year, with no « in vigore dalla pubblicazione ». No act awaited is
the CVD policy. The mapping's art. 16 names Det. 301868, its procedure and
whom it binds, and the test reads each of these in the act on file. On the
data as it was, 5 of its 9 tests fail: 2 for the corpus, 2 for the catalogue,
1 for the mapping. Each file was restored by its bytes and checked by md5.

### Not done here

- Det. 301868/2026 is in neither the Misure ACN catalogue nor the dashboard,
  which shows the ACN's acts that bind NIS entities and the two « Tavolo »
  acts. Adding it is a catalogue entry plus the dashboard's list of other acts,
  with its label in 23 languages: a product decision.
- What the ACN publishes for SMEs and NIS entities (the « Vademecum per i
  soggetti NIS », the PMI guides for executives, IT staff and employees) was
  found, not read. The product cites none of it.
- The catalogue says Det. 112335/2026 was adopted under « art. 40 comma 5 »;
  the act itself cites art. 12 only (« costituito ai sensi dell’articolo 12 del
  decreto »), and « La normativa » files it among the determinations adopted
  « sentito il Tavolo ». Left as is.

## Defect: the gates' corrections told the model « solo ex post » and « the registration band » (fixed 2026-11-18)

<!-- meta: theme=sanctions,documents; type=law-misread; date=2026-11-18; surfaces=doc-gen; guard=packages/shared/src/legal-citation-lint-corrections.test.ts -->

- **Why:** the bench reading of golden-set T3 (18 PSSI generated through the
  production route on 2026-11-18) found the citation gate's own words in two
  delivered PSSI: « per i soggetti importanti solo ex post, art. 36 c. 2 »,
  the correction of the vigilance rule, came back as « sono effettuate solo
  ex post (art. 36 c. 2) ». The corrective pass of `generate.routes.ts` sends
  every finding's `detail` to the model, so each one is document text. Every
  correction of `packages/shared/src/legal-citation-lint.ts` was read again.
- **Sources read on 2026-11-18:** the decree on file
  (`docs/research/eur-lex/it-dlgs-138-2024.txt`): the rubrics of arts. 23 and
  29 to 38, art. 30 c. 1, art. 36 c. 2, and art. 38 commi 6, 9, 10, 11 and 13,
  each in full; the ACN's titles of PR.DS-01 and PR.DS-02 in
  `misure-acn.yaml`.

| The gate said | Rule | The text | Now |
|---|---|---|---|
| « art. 36 verifiche e ispezioni — per i soggetti importanti solo ex post, art. 36 c. 2 » | vigilance | art. 36 c. 2: « Nei confronti dei soggetti importanti, i poteri di verifica e ispettivi si applicano unicamente qualora l'Autorità nazionale competente NIS acquisisca o riceva elementi di prova, indicazioni o informazioni che suggeriscano possibili violazioni del presente decreto. » « Ex post » is the directive's word (art. 33), not the decree's | the condition in the decree's words, and arts. 34 to 37 each with its rubric (art. 35 « Monitoraggio, analisi e supporto » and art. 37 « Misure di esecuzione » were missing) |
| « EUR 7.000.000 or 1,4% of total worldwide annual turnover (0,07% for the registration band) », and the same with 10.000.000, 2 % and 0,1 % | penalty tier | c. 9 lett. a) and b): « … se tale importo è superiore, il cui minimo è fissato nella misura di un ventesimo » (un trentesimo) « del massimo edittale », public administrations excluded; c. 11: the violations of c. 10, « fermi restando i minimi edittali di cui al comma 9 »; c. 13: « In caso di mancata o tardiva registrazione di cui all'articolo 7, sono comunque contestate tutte le violazioni previste dai commi 8 e 10 … aumentata fino al triplo » | the higher of the two amounts, the minimum, the exclusion of public administrations, the c. 10 violations with registration « among them », and c. 13: what the Italian legal frame of the documents already says (`it-quadro-legale.ts`) |
| « what comma 6 provides against the persons of comma 5 » | sanction on natural persons | c. 6 names, beyond the persons of c. 5 (« responsabile di un soggetto essenziale »), « gli organi di amministrazione e gli organi direttivi di cui all'articolo 23 dei soggetti essenziali e dei soggetti importanti, nonché … amministratore delegato o rappresentante legale di un soggetto essenziale o importante »; the authority « può disporre »; « Tale sospensione temporanea » | those persons, « may order », a temporary suspension |
| « il coordinamento con il perimetro di sicurezza nazionale cibernetica » | perimeter | rubric of art. 33: « Coordinamento con la disciplina del perimetro di sicurezza nazionale cibernetica » | the rubric |
| « l'elencazione, caratterizzazione e categorizzazione annuale … (finestra 1° maggio – 30 giugno) » | annual list | rubric of art. 30, and c. 1: « dal 1° maggio al 30 giugno di ogni anno a partire dalla ricezione della prima comunicazione di cui all'articolo 7, comma 3, lettera a) » | the rubric, the window and its start |
| « PR.DS-01 dati at rest » | category codes | PR.DS-01: « dati a riposo (data-at-rest) »; PR.DS-02: « dati in transito (data-in-transit) » | the ACN's words |

The two templates that frame each correction lost their em-dashes.

**The guard.** `packages/shared/src/legal-citation-lint-corrections.test.ts`
(new) raises each finding on a sentence written for it and reads its
correction against the decree on file: the rubrics of the articles it names,
art. 36 c. 2 and art. 30 c. 1 word for word, art. 38 commi 6, 9, 10, 11 and
13, and no em-dash, « ex post » or « at rest » in any correction. Run on the
texts before this change, 9 of its 14 tests fail.

**Not done.** The PCO gate's findings (`pco-consistency.ts`) are diagnostic
English and were not reworded. The allegato gate's text changes in an open
pull request of its own (the significance annexes).

In the same change, the citation gate reads a citation's topic in the
citation's own clause: T3's five findings of this gate were all false, each a
topic of another line or clause (`legal-citation-lint.ts`, `topicScope`).
That is calibration, not law, and is recorded there.

## Defect: the Misure ACN dashboard called its five groups « macro-aree » and credited them to Det. 379907/2025 and Det. 314287/2026 (fixed 2026-11-18)
<!-- meta: theme=framework,registration; type=wrong-citation,overclaim,i18n; date=2026-11-18; surfaces=ui,marketing,i18n,test; guard=apps/web/test/it-dashboard-areas-are-reglyzes.test.ts -->

- **Why:** the other lane, archiving Det. ACN 155238/2026 for its own change,
  pointed out that the ACN defines « macro-area » and that its categorisation
  model has ten of them, while the Misure ACN dashboard, the `/it` landing and
  its FAQ gave that name to Reglyze's five groups of Determinazioni.
- **Read on 2026-11-18, in full:** Det. ACN 155238/2026
  (`docs/research/eur-lex/it-det-acn-155238-2026.txt`, the same bytes as the
  other lane's archive: PDF sha256
  7db5fd25e9020f68a8417eed2035d9cfa89f4a7f2b5b97b2ed978392c2dc4d2d, from
  https://www.acn.gov.it/portale/documents/d/guest/detacn_categorizzazione_260409-v8_signed,
  signed on 13/04/2026), Det. ACN 379907/2025 with its allegati 1 and 2, and
  Det. ACN 314287/2026, as filed in `docs/research/eur-lex/`.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| What a macro-area is | Det. 155238/2026, art. 1 c. 1 lett. m) | "“macro-area”, un insieme di attività e servizi omogenei, ivi inclusa la categoria di rilevanza pre-assegnata" | verified |
| The model has ten | Det. 155238/2026, art. 2 c. 1 | "Il modello reca dieci macro-aree per le quali sono indicate la denominazione, la descrizione nonché la categoria di rilevanza pre-assegnata." | verified |
| Two sets, by type of entity | Det. 155238/2026, art. 2 cc. 2 and 3 | "Le macro-aree di cui all’allegato 1 si applicano ai soggetti NIS riconducibili alle tipologie di soggetto di cui ai numeri 1, 2, 5, 6, 7 e 10, dell’allegato I, ai numeri 1, 2, 3, 4 e 5, dell’allegato II, nonché al numero 1 dell’allegato IV del decreto NIS." / "Le macro-aree di cui all’allegato 2 si applicano a tutti i soggetti NIS che non sono riconducibili alle tipologie di soggetto di cui al comma 2." | verified |
| What the entity does with them | Det. 155238/2026, art. 3 cc. 1 and 2 | "[...] i soggetti NIS provvedono all’elencazione e alla categorizzazione di tutte le attività svolte e dei servizi erogati, internamente ed esternamente, suddivisi nelle macro-aree di cui al modello di categorizzazione." / "Per ogni attività o servizio, il soggetto NIS indica: a) la macro-area corrispondente; b) la denominazione e la descrizione dell’attività o del servizio; c) la categoria di rilevanza." | verified |
| From when | Det. 155238/2026, art. 8 c. 2 | "La presente determinazione si applica a decorrere dal 1° maggio 2026." | verified |
| How Det. 379907/2025 organises its base measures | Det. 379907/2025, art. 1 c. 1 lett. j); allegato 1 | "“misure di sicurezza di base”, specifiche di base per gli obblighi di cui agli articoli 23 e 24 del decreto NIS, sviluppate in accordo al Framework nazionale e organizzate in funzioni, categorie, sottocategorie e requisiti"; the allegato's six functions: "GOVERNO (GOVERN)", "IDENTIFICAZIONE (IDENTIFY)", "PROTEZIONE (PROTECT)", "RILEVAMENTO (DETECT)", "RISPOSTA (RESPOND)", "RIPRISTINO (RECOVER)" | verified |
| The word in the acts the dashboard cited | Det. 379907/2025, allegati 1 and 2; Det. 314287/2026 | "macro-area" occurs in none of them | verified (counted in the archives) |

The five areas (governance, protezione tecnica, rilevazione e risposta,
resilienza, fornitori) are Reglyze's own way of grouping the Determinazioni it
indexes. No act of the ACN sets them, and they are not the six functions of
Det. 379907/2025 either.

| Surface | Said | Says now |
|---|---|---|
| Dashboard, section title, 22 locales (`app.dashboard.misureAcn.areas.sectionTitle`) | « Macro-aree (Misure ACN) », « Macro-areas (Misure ACN) », « Makrobereiche (Misure ACN) », « Macro-domaines (Misure ACN) » | « Aree operative », « Operational areas », « Arbeitsbereiche », « Operationele gebieden », « Επιχειρησιακοί τομείς »… |
| Dashboard, its subtitle (`areas.sectionSubtitle`) | « Cinque macro-aree operative ancorate alla lettura italiana del DLgs 138/2024 — governance, protezione tecnica, rilevazione + risposta, resilienza, gestione fornitori (per Det. 314287/2026). » | « Cinque aree in cui Reglyze raggruppa le Determinazioni indicizzate. Non sono le dieci macro-aree del modello di categorizzazione dell'ACN (Det. 155238/2026), in cui i soggetti NIS elencano e categorizzano attività e servizi (art. 30 DLgs 138/2024). » Every locale keeps the Italian term « macro-aree » |
| Dashboard, the banner (`partialBanner.body`) | « La struttura mostrata qui è ancorata alle 5 macro-aree operative della Det. 379907/2025 (allegati 1+2) e della Det. 314287/2026 (piattaforma + fornitori rilevanti). Le corrispondenze agli obblighi NIS 2 sono autorevoli » (« authoritative », « verbindlich », « font autorité ») | « Le cinque aree mostrate qui sono un raggruppamento di Reglyze delle Determinazioni indicizzate, non una struttura fissata dall'ACN. » The claim of authority is gone in every locale |
| Dashboard, the other acts (`other.subtitle`) | « Atti regolatori dell'ACN che non si mappano direttamente sulle 5 macro-aree operative ma che incidono sul quadro istituzionale e sulla condivisione delle informazioni di cibersicurezza. », in Italian in the English locale and half in Italian in the French and German ones | what the four acts do, in each locale's language: « Atti dell'ACN che non stabiliscono misure di sicurezza: la composizione e il funzionamento del Tavolo per l'attuazione della disciplina NIS, la notifica degli accordi di condivisione delle informazioni e le categorie di rilevanza di attività e servizi. » |
| Template picker (`app.documents.itTemplatePicker.subtitle`) | « {count} modelli IT-IT curati allineati alle macro-aree Misure ACN e agli articoli del DLgs 138/2024. » | « {count} modelli IT-IT curati, ciascuno collegato a una delle sei funzioni delle Misure ACN (Det. ACN 379907/2025) e agli articoli del DLgs 138/2024. » Each of the 20 Italian templates carries one function |
| `/it` landing: heading, paragraph, `aria-label` | « Le 5 macro-aree della dashboard Misure ACN »; « raggruppa la vostra postura italiana in 5 macro-aree operative, ancorate alla Det. ACN 379907/2025 (atto operativo principale) e alle altre Determinazioni indicizzate »; « Misure ACN — macro-aree » | « Le 5 aree operative della dashboard Misure ACN »; « raggruppa le Determinazioni indicizzate in 5 aree operative scelte da Reglyze, a partire dalla Det. ACN 379907/2025 (atto operativo principale). Non sono le dieci macro-aree del modello di categorizzazione dell'ACN (Det. 155238/2026), in cui i soggetti NIS elencano e categorizzano attività e servizi. »; « Misure ACN: aree operative » |
| `/it` landing, the price list | « Dashboard Misure ACN (5 macro-aree) » | « Dashboard Misure ACN (5 aree operative) » |
| `/it` FAQ (`apps/web/src/lib/faq/it-faq.ts`) | « La dashboard Misure ACN raggruppa la postura in 5 macro-aree operative, ancorate alle Determinazioni ACN indicizzate: Det. 379907/2025 (atto operativo principale), 127434/2026 […] e 155238/2026. » | « Reglyze indicizza le Determinazioni ACN, tra cui […] la 155238/2026, e la dashboard Misure ACN le raggruppa in 5 aree operative. Queste aree sono un raggruppamento di Reglyze, non le dieci macro-aree del modello di categorizzazione della Det. 155238/2026. » To stay within the 80 words `it-faq.test.ts` allows, the answer now ends « il contenuto si aggiorna automaticamente per tutti i clienti, senza costi aggiuntivi »: « e senza dover aggiornare la piattaforma » and « Un monitoraggio normativo continuo sorveglia le pubblicazioni ufficiali » are cut |
| The area page, an unknown id (`/it/dashboard/misure/[id]`) | « Macro-area non trovata » | « Area non trovata » |
| Code comments: the dashboard, its drill-down configuration, the dashboard variant, `/it/misure-acn-conformita` | the areas as the ACN's « macro-aree » of Det. 379907/2025 and Det. 314287/2026 | the areas as Reglyze's grouping, with the act that defines the ACN's macro-aree; the identifiers (`MISURE_ACN_MACRO_AREAS`, `MisureAcnMacroAreaId`) are kept |

Kept as it is: `/it/registrazione-piattaforma-acn` lists, among what the
platform asks, « livello di impatto (alto / medio / basso / minimo per Det. ACN
155238/2026), macro-area di attività ». That is the ACN's own term, in the
sentence that cites its act.

**The guard.** `apps/web/test/it-dashboard-areas-are-reglyzes.test.ts` (new)
first checks the archives: lett. m) and « dieci » word for word in Det.
155238/2026, and no « macro-area » in Det. 379907/2025, its two allegati or
Det. 314287/2026. It then reads every key of the dashboard and of the template
picker in the 22 locales, and the Italian surfaces (the landing, the FAQ,
every file under `/it`) as code with its comments blanked, sentence by
sentence, through inline markup such as `<strong>`. A sentence that holds the
word for macro-area, in any of the 22 languages, cites Det. 155238/2026 and
neither Det. 379907/2025 nor Det. 314287/2026; an identifier such as
`MisureAcnMacroAreaId` is not a word. Each locale's subtitle names Reglyze, the
term « macro-aree », Det. 155238/2026, art. 30 and the number ten in the
locale's words. Each banner names Reglyze, cites neither act and claims no
authority, in the 22 languages' words for it. The picker cites Det. ACN
379907/2025. No rewritten value carries an em dash. Every Italian count of the
ACN's macro-aree is the decree's. Mutation run, each file restored by its
md5: 23 caught (the old Italian subtitle, the old English title, the old
Polish banner, the Dutch and Greek words planted in a subtitle and a title,
the German « verbindlich » put back, the old picker in Italian and German,
the English other-acts line back in Italian, « di Reglyze » removed from the
Italian banner and Reglyze from the French subtitle, « cinque » for « dieci »,
an em dash in the Italian title, the landing's heading, paragraph, price list
and `aria-label`, the FAQ's « macro-aree » and the removal of its sentence,
the area page's title, the archive given eleven macro-aree, a macro-area
sentence joined to the one on Det. 379907/2025, and a macro-area tied to Det.
379907/2025 inside a `<strong>` on the registration page), 4 controls pass (a
sentence on the ACN's own macro-aree of Det. 155238/2026, the Greek word in
the sentence on that act, « macro-aree » in a code comment, the FAQ
reworded).

**Left open.**
- The other lane's files: the comment of `misure-acn.yaml` at lines 1350 and
  1351, and the « Macro-area principale » field of the ACN registration helper
  (`acn-registration.ts`, lines 559 to 570). Its owner corrects them in its
  own change, after its archive of Det. 155238/2026 is on main.
- `app.documents.itTemplatePicker.footnote`: the Italian says the function
  names are those of the allegati 1 and 2 of Det. 379907/2025; the other 21
  locales still say « Macro-function labels follow the Italian Framework
  Nazionale ed. 2025 (6 functions, incl. Govern) ».
- Em dashes in strings this change does not rewrite: the landing's « Misure
  ACN — Determinazioni indicizzate » and its badge « Parziale — pubblicazione
  progressiva », and the area page's title `${title} — Misure ACN`.
- The supplier area's subtitle (`areas.fornitori.subtitle`) still ends « per
  Det. 314287/2026 ». Whether that act sets what the area lists was not read
  for this change.

## Defect: the supplier prompts asked for EU decisions restricting suppliers, which the decree does not have; three Italian prompts named AgID where the ACN is the source; the access-control card carried an English note (fixed 2026-11-19)
<!-- meta: theme=supply-chain,documents,incident; type=fabrication,stale-statute,i18n,wrong-citation; date=2026-11-19; surfaces=prompt,doc-gen,data,docs; guard=apps/ai-service/test/it-supplier-prompts-follow-the-decree.test.ts,packages/regulatory-data/test/it-cards-cite-the-decree-in-italian.test.ts -->

**Why.** Golden-set T7 read Italian documents against the files that write
them, and flagged three things: an English note in the access-control
policy's legal basis, the anchor of the notification card, and « Decisioni UE
di restrizione/esclusione » in the critical-suppliers prompt. Each was checked
against the file read at generation (`docs/reference/document-catalogue-map.md`).
The third reaches further than flagged: the supply-chain prompt, which every
Italian supply-chain policy receives, said the same thing in other words.

**Sources read.**

- DLgs 138/2024, the archive on file (`docs/research/eur-lex/it-dlgs-138-2024.txt`):
  art. 24 c. 2 lett. l), art. 24 c. 3, and every use of « restrizione » and
  « esclusione » in the decree.
- Det. ACN 379907/2025, as the framework holds it (`misure-acn.yaml`):
  RS.MA-01 punto 1 and RS.CO-02 punti 1 and 2.
- ACN, « Qualificazione del cloud della PA: al via la gestione ACN »,
  19 January 2023,
  https://www.acn.gov.it/portale/w/qualificazione-del-cloud-della-pa-al-via-la-gestione-acn,
  retrieved 2026-11-19 with a visible Chromium. The same notice under
  `/notizie/contenuti/` answers 403 to curl and to Chromium, headless or not.
  The page's text (`innerText`) has sha256
  `e071aab8fccb20ed4f7228c691ad733e4a916ab4757fcbd720c3bdc09be46c1a`.
- ACN, « Linee guida funzioni crittografiche »,
  https://www.acn.gov.it/portale/crittografia/linee-guida-funzioni-crittografiche,
  retrieved 2026-11-19 with a visible Chromium. Page text sha256
  `6911966d9539b9540601256c6f97204ba30ce7fe8244c26e346f07a3f1be0288`.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The entity takes account of the coordinated assessments of the Cooperation Group, and the decree says no more on EU-level supplier risk | art. 24 c. 3, second sentence | "Per la medesima finalità i soggetti tengono altresì conto dei risultati delle valutazioni coordinate dei rischi per la sicurezza delle catene di approvvigionamento critiche effettuate dal Gruppo di cooperazione NIS." | ✅ |
| The decree restricts or excludes no supplier | the whole decree | « esclusione » appears four times, never about a supplier; « restrizione » never | ✅ |
| Letter l) is multi-factor or continuous authentication, with protected communications | art. 24 c. 2 lett. l) | "uso di soluzioni di autenticazione a più fattori o di autenticazione continua, di comunicazioni vocali, video e testuali protette, e di sistemi di comunicazione di emergenza protetti da parte del soggetto al proprio interno, ove opportuno" | ✅ |
| The plan for the notification to the CSIRT Italia is RS.MA-01 punto 1 | Det. 379907/2025, RS.MA-01 punto 1 | "È definito, attuato, aggiornato e documentato un piano per la gestione degli incidenti di sicurezza informatica e la notifica al CSIRT Italia, in accordo a quanto previsto dall’articolo 25 del decreto NIS, che comprende almeno: …" | ✅ |
| RS.CO-02 informs the recipients of the services and the public | RS.CO-02 punti 1 and 2 | "… procedure per comunicare … a) ai destinatari dei propri servizi, gli incidenti significativi …"; "Sono documentate e adottate procedure per informare il pubblico sugli incidenti occorsi, qualora intimato dall’Agenzia …" | ✅ |
| The ACN runs the qualification of cloud services for the PA since 19 January 2023 | ACN notice of 19 January 2023 | "Il nuovo percorso di qualificazione del cloud per la Pubblica Amministrazione è gestito dall’Agenzia per la cybersicurezza nazionale, a partire dal 19 gennaio 2023." | ✅ |
| The national series on cryptographic algorithms is the ACN's « Linee Guida Funzioni Crittografiche »: introduction, hash functions, MACs, password storage (with the Garante), block ciphers and modes, stream ciphers, authenticated encryption, digital signatures, TLS | ACN page « Linee guida funzioni crittografiche » | "I documenti della serie “Linee Guida Funzioni Crittografiche” forniscono le indicazioni per orientarsi tra gli algoritmi crittografici" | ✅ |
| The ACN's informative document on the quantum threat is « Crittografia post-quantum e quantistica »; the page says such documents, unlike the series, inform rather than prescribe | same page | "A differenza delle "Linee Guida Funzioni crittografiche", questi documenti non si concentrano su singole primitive crittografiche, ma hanno lo scopo di informare e sensibilizzare" | ✅ |
| An AgID qualification counted, at the lowest level only, until 18 January 2024 | same notice | "Fino al 18 gennaio 2024, i fornitori in possesso di qualifica “AgID” in corso di validità potranno beneficiare del livello di qualificazione corrispondente al trattamento di dati e ai servizi di natura ordinaria (QC1\QI1)" | ✅ |

**What changed.**

| Surface | Said | Says now |
|---|---|---|
| `apps/ai-service/src/lib/native-doc-prompts.ts`, Italian supply-chain prompt (every Italian supply-chain policy) | « Articolazione con le Valutazioni Coordinate del Rischio dell’Unione (art. 24 c. 3) e con le decisioni di restrizione o esclusione » | the results of the Cooperation Group's coordinated assessments, in the words of art. 24 c. 3, and nothing else |
| same file, critical-suppliers prompt (chosen in the picker) | « … e con le Decisioni UE di restrizione/esclusione »; « Qualificazione AgID Cloud » | the same correction; « qualificazione ACN dei servizi cloud per la PA » |
| same file, cryptography prompt (every Italian cryptography policy) | « Riferisci alle linee guida AgID sugli standard tecnici per la sicurezza informatica e al rapporto ENISA «Algorithms, Key Sizes and Parameters» per la parametrizzazione aggiornata » | the ACN series « Linee Guida Funzioni Crittografiche » and its document « Crittografia post-quantum e quantistica », as the Agency's technical guidance, not as obligations, without dates or versions |
| `packages/regulatory-data/src/country-configs/doc-templates.ts`, access-control card, printed verbatim under « Base giuridica specifica » | « art. 24 c. 2 lett. l) DLgs 138/2024 (MFA — note IT lettering) » | « … (autenticazione a più fattori o continua) » |
| same file, the notification card's anchor | RS.CO-02 | RS.MA-01. Nothing reads it today: the card does not generate, and `derived-prompts/acn-normative.ts` is not wired |
| `packages/prompts/src/templates/it/documents.ts`, the curated library, which nothing reads at generation | the same four, plus « (Direttiva di esecuzione Consiglio UE) » | the same corrections |

The organisation's own « Procedura di Restrizione o Esclusione » of a supplier
stays in the supply-chain prompt: it is the organisation's decision, not an
EU one.



**Guards.**

- `apps/ai-service/test/it-supplier-prompts-follow-the-decree.test.ts`:
  - reads art. 24 c. 3 in the archive;
  - checks that the decree restricts or excludes no supplier;
  - builds both supplier prompts that run;
  - sweeps every misure-acn prompt and the curated library.
- `packages/regulatory-data/test/it-cards-cite-the-decree-in-italian.test.ts`:
  - no Italian or Portuguese citation carries English;
  - the access-control line is checked against letter l) and in the
    delivered frame;
  - the notification anchor is checked against RS.MA-01 punto 1 and RS.CO-02
    as the framework holds them.

**Not done.**

- The delivered documents are not repaired. The English note sits in a
  verbatim block and could be replaced in place. The EU-decision passages are
  the model's prose. Both are a decision for the product owner.
- ENISA in the other Italian documents comes from the model, not from a
  prompt. Whether the framing should say so explicitly is for a measurement
  to decide.

## Defect: the template picker's footnote credited the function names to the Framework Nazionale in every language but Italian (fixed 2026-11-19)

<!-- meta: theme=framework; type=surface-inconsistency; date=2026-11-19; surfaces=ui,i18n,test; guard=apps/web/test/it-acn-functions-are-the-annexes.test.ts -->

- **Why:** the section of 2026-11-17 corrected the Italian footnote of the
  in-app template picker (« I nomi delle funzioni sono quelli degli allegati
  1 e 2 della Determinazione ACN 379907/2025 (6 funzioni: Governo, … ) »)
  and kept the labels of the other languages, translations of the English
  names the annexes give ("1. GOVERNO (GOVERN)" to "6. RIPRISTINO
  (RECOVER)"). In the 21 other languages the footnote still credited the
  labels to another text, in English « Macro-function labels follow the
  Italian Framework Nazionale ed. 2025 (6 functions, incl. Govern) ». The
  Greek footnote also listed six names, the last « Αποκατάσταση », where the
  Greek picker shows « Ανάκαμψη ».
- **Now:** each footnote says the names are those of Annexes 1 and 2 of
  Det. ACN 379907/2025 (in English, the ones the annexes give in English;
  elsewhere, their translation), and lists the six labels the picker shows
  in that language, in the annexes' order. Its second sentence, on legal
  review before submission to the piattaforma ACN, is unchanged.
- **Guard:** `apps/web/test/it-acn-functions-are-the-annexes.test.ts`, a new
  test that reads the dictionary module, so that a value written on the
  key's own line (Greek and Dutch) is read too: in each of the 22 languages,
  Det. 379907/2025, the six labels the picker shows in that language, in
  order, and no « Framework Nazionale ».

## Telco operators: art. 6 c. 2 of Det. 379907/2025, and the day it applies from (2026-11-22)

<!-- meta: theme=incident,statute; type=scope-error,law-misread; date=2026-11-22; surfaces=prompt,data,ui,marketing,mcp,doc-gen; guard=packages/regulatory-data/test/it-incident-significance-is-official.test.ts,apps/ai-service/test/document-prompt-acn-typologies.test.ts,packages/regulatory-data/test/it-acn-determination-dates.test.ts -->

- **Source read:** Det. ACN 379907/2025 in full, the signed PDF
  https://www.acn.gov.it/portale/documents/d/guest/detacn_obblighi_2511-v3_signed
  (5 pages, sha256 `dfb9d02bb11de75bc14f913d768eeece1e4f5ca7ef9d72ff939bf445c3979127`,
  retrieved 2026-11-22). Its `pdftotext -layout` (poppler 24.02.0) is identical,
  trailing spaces aside, to `docs/research/eur-lex/it-det-acn-379907-2025.txt`,
  which was archived on 2026-11-17 without a record of where it came from.
- **Why:** A review of the Italian incident block (2026-11-21) noted
  that a list of forbidden criteria would forbid what this determination imposes
  on telco operators. Reading the determination for its art. 6 showed that the
  product gave that article to no one, and that it said the determination was
  « in force » from a date the text gives as the date it applies from.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Who the telco operators are | art. 1 c. 1 lett. s) | « “operatori telco”, i soggetti NIS che forniscono reti pubbliche di comunicazione elettronica o servizi di comunicazioni elettroniche accessibili al pubblico ai sensi del decreto legislativo 1° agosto 2003, n. 259, ad un numero di utenti pari o superiore, anche alternativamente: 1) all’1% della base di utenti nazionale, calcolato sulla base dei dati pubblicati dall’Osservatorio trimestrale delle comunicazioni a cura dell’Autorità per le garanzie nelle comunicazioni; 2) a un milione » | ✅ |
| Five cases their expected service level makes baseline significant incidents, at least | art. 6 c. 2 | « Ai fini dell’obbligo di notifica di cui all’articolo 25, nella definizione del livello di servizio atteso di cui agli allegati 3 e 4, gli operatori telco considerano come incidenti significativi di base almeno i seguenti casi: a) durata superiore ad un’ora e percentuale degli utenti colpiti superiore al quindici per cento del totale degli utenti nazionali del servizio interessato; [...] e) durata superiore ad otto ore e percentuale degli utenti colpiti superiore all’uno per cento del totale degli utenti nazionali del servizio interessato. » (b) two hours and 10 %, c) four hours and 5 %, d) six hours and 2 %) | ✅ |
| The article is headed as a transitional regime, with no end set | art. 6, heading; arts 6 and 9 | « (Regime transitorio per gli operatori telco) »; no date or term in either article | ✅ |
| It applies from 15 January 2026 | art. 9 c. 3, under the heading « Entrata in vigore e disposizioni transitorie » | « La presente determinazione si applica a decorrere dal 15 gennaio 2026. » | ✅ |
| Telco providers are entities of the digital-infrastructure sector | DLgs 138/2024, Allegato I, « 8. Infrastrutture digitali » | « Fornitori di reti pubbliche di comunicazione elettronica »; « Fornitori di servizi di comunicazione elettronica accessibili al pubblico » | ✅ |

The comma is a floor, not a threshold. It names cases the operator's service
level must make significant; an incident outside them is still significant when
it falls under a typology, and IS-1 has no size at all. The section of
2026-11-05 above stays true: the annexes carry no figure, and the invented
« > 25 % of users, > 4 hours » is not these.

The product records an organisation's sector, not its sub-sector, and the
digital-infrastructure sector also holds cloud, data-centre and DNS providers.
So the comma goes with the condition of lett. s) to every Italian organisation
of that sector, and a document states it as conditional.

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| Italian incident block, incident procedure and continuity plan (`apps/ai-service/src/lib/acn-incident-typologies.ts`) | art. 6 c. 2 given to no organisation | lett. s) and art. 6 c. 2 verbatim, right after the typologies, for an organisation of the digital-infrastructure sector; the route puts back a slipped word in them. Any other sector: the block it had, word for word |
| Basis of the typologies (`incident-reporting.ts`, read by the MCP incident-deadlines tool) | « in vigore dal 15 gennaio 2026 », in five languages | « si applica a decorrere dal 15 gennaio 2026, art. 9 c. 3 », in five languages |
| National requirement on IS-1..IS-4 (`transposition-references.ts`: assessment page, fallback documents) | « è in vigore dal 15 gennaio 2026 », in five languages | applies from (art. 9 c. 3), and telco operators count at least the five cases of art. 6 c. 2 |
| Deviation `it-acn-incident-types` (`transpositions.ts`: MCP scope check, training) | « not by a number of users or hours », for every entity | the same, and, in ACN's determination, telco operators as the one case with figures, a) to e) given as a range |
| Public page on Italy (`apps/web/src/lib/countries-seo.ts`) | the same sentence | the same addition |

**Not said here, on purpose.** Regulation (EU) 2024/2690 applies in Italy by
its own force and sets figures of its own for the entities it covers: cloud,
data-centre and DNS providers among them, in sector 8 like the telcos, and
managed service and managed security service providers. So the deviation and
the public page say that telco operators are the one case with figures in
ACN's determination, not in Italian law, and a sweeping test refuses the
unrestricted sentence. The regulation's own cases reach the Italian surfaces
in a change of their own.

## Defect: the Italian incident documents of managed service and digital providers said the notification arises « e SOLO » in the ACN typologies, without the cases of Implementing Regulation (EU) 2024/2690 (fixed 2026-11-22)

<!-- meta: theme=incident,documents; type=scope-error; date=2026-11-22; surfaces=prompt,doc-gen; guard=apps/ai-service/test/ir-2024-2690-incident-criteria.test.ts,apps/ai-service/test/document-prompt-acn-typologies.test.ts -->

- **Sources read:** the Italian text of Implementing Regulation (EU)
  2024/2690 (`docs/research/eur-lex/implementing-regulation-2024-2690-it.txt`;
  where it comes from, and its corrigenda, in `eu.md`, « Defect: the incident
  documents of managed service providers and digital providers never gave the
  criteria Implementing Regulation (EU) 2024/2690 sets for them »); article 5
  of Directive (EU) 2022/2555 (`nis2-it.txt`); DLgs 138/2024, art. 25
  (`it-dlgs-138-2024.txt`); Det. ACN 379907/2025 with its four annexes, the
  four ACN determinations of 2026 archived beside it, the ACN reading guide
  v2.0.1 and the ACN pages archived on 2026-11-17 and
  2026-11-18 (`it-*.txt`). No ACN text names the regulation (« 2690 »: no
  occurrence in any of them), and neither they nor the decree set apart the
  entities it binds.
- **Why:** the Italian incident block told every organisation that the
  notification to the CSIRT Italia arises when an incident is one of the ACN
  typologies « — e SOLO in queste », and forbade any threshold of « impatto
  economico ». For a managed service provider or a digital provider, that
  excluded the cases the regulation sets for it, a direct financial loss
  above EUR 500 000 among them.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The notification covers every incident significant under c. 4 | DLgs 138/2024, art. 25 c. 1 | "I soggetti essenziali e i soggetti importanti notificano, senza ingiustificato ritardo, al CSIRT Italia ogni incidente che, ai sensi del comma 4, ha un impatto significativo sulla fornitura dei loro servizi" | ✅ |
| The typologies are the baseline specification of those incidents | Det. ACN 379907/2025, art. 1 c. 1 lett. k) | "“incidenti significativi di base”, le specifiche di base che descrivono gli incidenti significativi di cui all’articolo 25 del decreto NIS" | ✅ |
| The regulation says when an incident is significant for the entities it lists | Implementing Regulation (EU) 2024/2690, art. 3 par. 1 | "Un incidente è considerato significativo ai fini dell’articolo 23, paragrafo 3, della direttiva (UE) 2022/2555 per quanto riguarda i soggetti pertinenti se sono soddisfatti uno o più dei criteri seguenti" | ✅ |
| Its criteria are exhaustive, without prejudice to article 5 of the directive | Implementing Regulation (EU) 2024/2690, recital 30 | "I criteri fissati nel presente regolamento dovrebbero inoltre essere considerati esaustivi, fatto salvo l’articolo 5 della direttiva (UE) 2022/2555." | ✅ |
| Article 5: a Member State may keep provisions of a higher level | Directive (EU) 2022/2555, art. 5 | "La presente direttiva non impedisce agli Stati membri di adottare o mantenere disposizioni che garantiscano un livello più elevato di cibersicurezza, a condizione che tali disposizioni siano coerenti con gli obblighi degli Stati membri stabiliti dal diritto dell’Unione." | ✅ |
| It applies by its own force | Implementing Regulation (EU) 2024/2690, closing formula | "Il presente regolamento è obbligatorio in tutti i suoi elementi e direttamente applicabile in ciascuno degli Stati membri." | ✅ |
| The 24 hours of the pre-notification run from awareness of the significant incident | DLgs 138/2024, art. 25 c. 5 lett. a) | "senza ingiustificato ritardo, e comunque entro 24 ore da quando sono venuti a conoscenza dell’incidente significativo, una pre-notifica" | ✅ |

Read: for an entity the regulation binds, its cases make an incident
significant by their own force, and the typologies, which the determination
gives every NIS entity, stay: the recital keeps the national provisions that
article 5 allows. Either source makes the incident one to notify, and neither
excludes the other. The deadlines stay those of art. 25 c. 5.

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| Italian incident block, incident procedure and continuity plan (`apps/ai-service/src/lib/acn-incident-typologies.ts`, its source in `ir-2024-2690-incident-criteria.ts`) | « — e SOLO in queste » for every organisation, no threshold of « impatto economico », and the regulation named nowhere | For an organisation of `ict_service_management` or `digital_providers`, essential or important: the notification arises in a typology « oppure quando ricorre uno dei casi del regolamento di esecuzione (UE) 2024/2690 riportati più sotto », and the two sources « si applicano insieme e nessuna esclude l'altra »; the ban on internal thresholds says that the regulation's are not internal; articles 3, 4 and 10, or 11, 12 and 13, quoted in full after the typologies, without the two passages that cite a directive (marked « […] »), as the one exception to the ban on European sources; which of its services the organisation provides is left open, with the reason; the route puts back a word slipped in them. Any other sector: the block it had, word for word |
| Italian continuity plan (`apps/ai-service/src/lib/native-doc-prompts.ts`) | the notification arises « ESCLUSIVAMENTE quando l'incidente rientra in una delle tipologie di incidente significativo di base ACN applicabili al soggetto (elencate nel contesto) », and a « bassa » incident may be notifiable « se rientra in una tipologia applicabile » | the notification arises « nei casi indicati nel contesto alla voce » that heads the block, « detti con le parole di quella voce », and a « bassa » incident may be notifiable; for these two sectors the block adds that every sentence on when the obligation arises names both sources |

**Measured** on 2026-11-22 through the generation route run in-process with
the production model (Mistral Large 4), invented organisations classified
important. A provision counts when the plan carries it word for word, the
apostrophe aside (below).

| Prompt | Plans | What they carry |
|---|---|---|
| Before: the block without the regulation | incident procedure: 2 managed service providers, 2 digital providers | 0 of 21 and 0 of 31 provisions in each; no plan names the regulation |
| This change | incident procedure: 6 managed service providers (2 with the final wording), 2 digital providers | 21 of 21 and 31 of 31 in each; each says the notification arises in a typology or in one of the regulation's cases |
| This change | incident procedure: 2 manufacturers | nothing given, nothing named |
| The continuity plan's sentence as it was | continuity plan: 2 managed service providers | 21 of 21, and 20 of 21; one plan says « esclusivamente » the typologies, then « altresì » the regulation's cases |
| That sentence bounding « ESCLUSIVAMENTE » to the cases under the block's heading | continuity plan: 4 managed service providers, 2 digital providers, 2 manufacturers | 21 of 21 and 31 of 31 in each, nothing for the manufacturers; 4 plans of 6 still say « esclusivamente » the typologies: the heading's own name says « Tipologie » |
| The sentence as it is now | continuity plan: 4 managed service providers, 2 digital providers, 2 manufacturers | 31 of 31 in the digital plans, 21 of 21 in one managed-service plan and 20 of 21 in three; nothing for the manufacturers. In the 6 plans, every sentence on when the obligation arises names both sources, and none bounds it to the typologies; one manufacturer's plan says « esclusivamente » the typologies, as its block does |

- **The apostrophe.** In 14 of the 22 plans of the two sectors, the model
  writes the straight apostrophe throughout, quotations included: there the
  provisions are found once ’ and ' count as one sign. The restorer leaves an
  apostrophe as written (`official-quote-restorer.test.ts`, « a copy written
  with typographic apostrophes is still a copy »).
- **A word left out.** Art. 10 b) loses its second « di » (« di un servizio
  gestito o un servizio di sicurezza gestito ») in 4 continuity plans of 10,
  and in none of the 6 incident procedures. The restorer puts back a word
  changed, not a word left out.
- **What else the plans say.** None cites Directive (EU) 2022/2555 or
  (EU) 2016/943, and the « […] » stay. No managed-service plan says which of
  the two services the organisation provides; the digital plans write the
  sentence given. The 24-hour pre-notification of art. 25 c. 5 is in all 32
  plans, and some add that the regulation says when an incident is
  significant, not the deadlines.
- **The continuity plan contradicted itself.** Its Italian prompt said that
  the obligation arises « ESCLUSIVAMENTE quando l'incidente rientra in una
  delle tipologie di incidente significativo di base ACN applicabili al
  soggetto ». Told « ESCLUSIVAMENTE » the cases under the block's heading,
  the plans still wrote « esclusivamente » the typologies. The sentence now
  says neither: the obligation arises in the cases under that heading, in
  the heading's words, and, for these two sectors only, the block asks every
  sentence on when the obligation arises to name both sources. A
  manufacturer's block still says « — e SOLO in queste ».
- **When the 24 hours run, for the regulation's cases** (after review, the
  same day). The block gives ACN's reading of when the 24 hours of the
  pre-notification run (FAQ ISB.G.4, « When the 24 hours start », above),
  which names « le fattispecie così come definite negli allegati 3, per i
  soggetti importanti, e 4, per i soggetti essenziali ». Given that reading
  alone, one managed service provider's incident procedure of six applied it
  to « le fattispecie di cui sopra », the article of the regulation it had
  just quoted, and one digital provider's continuity plan of two to « una
  delle fattispecie di incidente significativo ». For these two sectors the
  same line now says that this reading concerns the typologies, and that for
  the regulation's cases the 24 hours run as art. 25 c. 5 lett. a) provides,
  quoted. In the same review: « Elencale testualmente », right after the
  regulation's clause and its « le nomina entrambe », could be read as « list
  both sources »; for these two sectors it says « Elenca testualmente le
  tipologie ». A manufacturer's block is the one it had. Measured the same
  way on 8 plans (incident procedure and continuity plan, two of each, for
  each sector): each gives ACN's reading for the typologies and art. 25 c. 5
  lett. a) for the regulation's cases, all 8 quote the decree's words, and
  none applies ACN's reading to the regulation's cases. Each still carries
  every provision of the regulation (21 of 21, 31 of 31) and the three
  typologies word for word, and says that the notification arises in a
  typology « oppure » in one of the regulation's cases.

**Not changed here.** The public page on Italy
(`apps/web/src/lib/countries-seo.ts`) and the deviation `it-acn-incident-types`
(`transpositions.ts`) said, as above, that telco operators are the one case
with figures in ACN's determination, which stays true, and neither said that
the regulation's cases apply to the entities it binds: corrected in the next
section. Cloud,
data-centre and DNS providers, which it binds too, share the
digital-infrastructure sector with the telcos, and the organisation records
no entity type: they receive the telco comma, not the regulation's articles
(`eu.md`, « Not given yet, and why »). The section route
(`POST /api/generate/section`) has no caller and receives neither block.

## Defect: the Italy page and the deviation on ACN's incident types told every entity to classify on the four types alone, without the cases of Implementing Regulation (EU) 2024/2690 (fixed 2026-11-22)

<!-- meta: theme=incident; type=scope-error,surface-inconsistency; date=2026-11-22; surfaces=marketing,mcp,data,doc-gen; guard=packages/regulatory-data/test/it-ir-2024-2690-on-public-surfaces.test.ts,packages/regulatory-data/test/it-significant-incidents-are-types.test.ts -->

- **Sources read:** articles 1 and 3 of the regulation in the five languages
  of these surfaces (`docs/research/eur-lex/implementing-regulation-2024-2690-{en,fr,it,de,pt}.txt`);
  the reading is the one of the section above.
- **Why:** the public Italy page said « build your incident-classification
  logic on those four types », and the deviation `it-acn-incident-types`, which
  the MCP scope check and the training slides read, « Build the incident
  classification on these types ». Both are true of ACN's determination. The
  national requirement on the four types, printed in English in the documents
  core-api writes when the AI service is unavailable, and shown in the reader's
  language on the assessments page, gave the types and
  ACN's telco floor in five languages, and nothing of the regulation. An entity
  of its article 1 that classified on the four types alone would not notify a
  case the regulation makes significant. Since the section above, the incident
  documents of managed service and digital providers give both sources: the
  page said less than the documents.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The entities the regulation covers | Implementing Regulation (EU) 2024/2690, art. 1 | "per quanto riguarda i fornitori di servizi DNS, i registri dei nomi di dominio di primo livello, i fornitori di servizi di cloud computing, i fornitori di servizi di data center, i fornitori di reti di distribuzione dei contenuti, i fornitori di servizi gestiti, i fornitori di servizi di sicurezza gestiti, i fornitori di mercati online, di motori di ricerca online e di piattaforme di servizi di social network e i prestatori di servizi fiduciari (Testo rilevante ai fini del SEE) LA COMMISSIONE EUROPEA, visto il trattato sul funzionamento dell’Unione europea, vista la direttiva (UE) 2022/2555 del Parlamento europeo e del Consiglio, del 14 dicembre 2022, relativa a misure per un livello comune elevato di cibersicurezza nell’Unione, recante modifica del regolamento (UE) n. 910/2014 e della direttiva (UE) 2018/1972 e che abroga la direttiva (UE) 2016/1148 (direttiva NIS 2) (1), in particolare l’articolo 21, paragrafo 5, primo comma, e l’articolo 23, paragrafo 11, secondo comma, considerando quanto segue: (1) Per quanto riguarda i fornitori di servizi DNS, i registri dei nomi di dominio di primo livello, i fornitori di servizi di cloud computing, i fornitori di servizi di data center, i fornitori di reti di distribuzione dei contenuti, i fornitori di servizi gestiti, i fornitori di servizi di sicurezza gestiti, i fornitori di mercati online, di motori di ricerca online e di piattaforme di servizi di social network e i prestatori di servizi fiduciari di cui all’articolo 3 della direttiva (UE) 2022/2555 (i soggetti pertinenti)" | ✅ |
| A direct financial loss above EUR 500 000, or 5 % of the turnover if that is lower, makes an incident significant | Implementing Regulation (EU) 2024/2690, art. 3 par. 1 lett. a) | "l’incidente ha causato o è in grado di causare al soggetto pertinente una perdita finanziaria diretta superiore a 500 000 EUR o, se tale importo è inferiore, al 5 % del suo fatturato totale annuo dell’esercizio precedente" | ✅ |
| The cases of each entity type are in articles 5 to 14 | Implementing Regulation (EU) 2024/2690, art. 3 par. 1 lett. g) | "l’incidente soddisfa uno o più criteri di cui agli articoli da 5 a 14." | ✅ |
| Each of them gives the cases of the type of entity named at its start | Implementing Regulation (EU) 2024/2690, art. 10 (so are articles 5 to 9 and 11 to 14) | "Per quanto riguarda i fornitori di servizi gestiti e i fornitori di servizi di sicurezza gestiti, un incidente è considerato significativo a norma dell’articolo 3, paragrafo 1, lettera g), se soddisfa uno o più dei criteri seguenti:" | ✅ |

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| Public Italy page (`apps/web/src/lib/countries-seo.ts`, English) | the four types, then ACN's telco floor | after the four types: for the entities of the regulation, named as its article 1 names them, the regulation applies directly beside the four types, in the cases of its articles 3 and 4 and of the article for the entity's type (one of articles 5 to 14), with the example of art. 3(1)(a), an incident that has caused or is capable of causing a direct financial loss above EUR 500 000 or 5 % of the turnover, whichever is lower; then ACN's telco floor, unchanged |
| Deviation `it-acn-incident-types` (`packages/regulatory-data/src/transpositions.ts`) | « Build the incident classification on these types. », then the telco floor | the same addition, in the third person |
| National requirement on the four types (`packages/regulatory-data/src/country-configs/transposition-references.ts`), en, fr, it, de, pt | the types, the dates, the telco floor | the same addition in each language, with the entity names and the figure in that language's text of the regulation |
| Note on art. 23 of the Italian mapping (`packages/regulatory-data/src/nis2-mappings/countries/it.yaml`), which no surface reads | « uno schema 4-livelli IS-1..IS-4 », the reading of the types as a severity scale | four types, not a severity scale, IS-4 for essential entities only, and the regulation's cases for the entities it covers, so that no one copies the old wording |

The guard reads each entity name, the figure and the words « has caused or is
capable of causing » back in the archived text of the regulation in each
language, and checks the order on the page: the four
types, then the regulation, then ACN's telco floor. In each language it also
checks that a surface, and the note of the mapping, name articles 3 and 4 and
the article for the entity's type, never « articles 3 to 14 »: art. 3(1)(g)
refers to articles 5 to 14 together, but each gives the cases of one type of
entity, and « 3 to 14 » would give an entity the other types' cases too
(caught in review, 2026-11-22). The guard on the four
types (`it-significant-incidents-are-types.test.ts`) passes unchanged: ACN
still defines its incidents « not by a number of users or hours », and telco
operators are still the one case with figures in ACN's texts.

**Not changed.** The incident screen: the choice between a significant and a
non-significant incident follows art. 25 of the decree, and the four types
are a supplement to it, so an entity of the regulation can already record
one of its cases as significant. The ACN form field of the typology
(`apps/core-api/src/lib/csirt/acn-it.ts`). The curated prompt library
(`packages/prompts/src/templates/it/documents.ts`), which nothing in the
generation path reads (`docs/reference/document-catalogue-map.md`).

## Defect: the Italian prompts quoted art. 24 c. 2 in their own words, and the MFA policy made the emergency communication systems a duty of every entity (found and fixed 2026-11-22)

<!-- meta: theme=documents; type=wrong-citation,overclaim; date=2026-11-22; surfaces=prompt,doc-gen; guard=apps/ai-service/test/it-prompt-quotes-art-24-in-the-gazette-words.test.ts -->

**Why.** Every Italian document prompt listed the ten letters of art. 24 c. 2
DLgs 138/2024 under « Mappa VERIFICATA delle lettere dell'art. 24 c. 2 DLgs
138/2024 (Gazzetta Ufficiale) », each as a summary of ours. A model reads what
a prompt gives as the decree as the decree's words. Three drafts of the
quality bench, written by Mistral Large 4 through the production route, quoted
the summary of letter c) between « » as the decree's text (« continuità
operativa, gestione dei backup, ripristino e gestione delle crisi »).

The summary of letter l) also left out « ove opportuno », and the MFA template
called letter l) « decimo obbligo del decreto ». The six Italian MFA policies
Mistral drafted presented protected emergency communication systems as a duty
under the decree, one of them for « i soggetti importanti ». The measure that
requires them is in Allegato 2 only. A review of the fix found the same loss in
the template's « la cifratura dei dati in transito », its summary of PR.DS-02
punto 1: the measure covers the transmission of data to and from outside the
entity, under the risk assessment and its documented exceptions.

**Sources read on 2026-11-22.**

- DLgs 138/2024, art. 24 c. 2, in the Gazzetta's text archived in the
  repository, `docs/research/eur-lex/it-dlgs-138-2024.txt`.
- Det. ACN 379907/2025: art. 2 c. 2 (`docs/research/eur-lex/it-det-acn-379907-2025.txt`),
  Allegato 1 and Allegato 2 (`it-det-acn-379907-2025-allegato-1.txt`,
  `it-det-acn-379907-2025-allegato-2.txt`, same folder).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Letter c) | DLgs 138/2024, art. 24 c. 2 lett. c) | « continuità operativa, ivi inclusa la gestione di backup, il ripristino in caso di disastro, ove applicabile, e gestione delle crisi » | ✅ |
| Letter h) | art. 24 c. 2 lett. h) | « politiche e procedure relative all’uso della crittografia e, ove opportuno, della cifratura » | ✅ |
| Letter l) | art. 24 c. 2 lett. l) | « uso di soluzioni di autenticazione a più fattori o di autenticazione continua, di comunicazioni vocali, video e testuali protette, e di sistemi di comunicazione di emergenza protetti da parte del soggetto al proprio interno, ove opportuno » | ✅ |
| Which annex binds which class | Det. 379907/2025, art. 2 c. 2 | « Le misure di sicurezza di base, a carico degli organi di amministrazione e direttivi e in materia di misure di gestione dei rischi per la sicurezza informatica, sono stabiliti: a) per i soggetti importanti, nell’allegato 1; b) per i soggetti essenziali, nell’allegato 2. » | ✅ |
| PR.IR-03 punto 1 is in Allegato 2, not in Allegato 1 | Allegato 2, 3.5.2 (l. 543 to 546); no PR.IR-03 in Allegato 1 | « In accordo agli esiti della valutazione del rischio di cui alla misura ID.RA-05, sono utilizzati sistemi di comunicazione di emergenza protetti. » | ✅ |
| PR.DS-02 punto 1 is in both annexes | Allegato 1, 3.3.2 (l. 375); Allegato 2, 3.3.2 (l. 451) | « Per almeno i sistemi informativi e di rete rilevanti, ivi inclusi quelli di comunicazione vocale, video e testuale, in accordo agli esiti della valutazione del rischio di cui alla misura ID.RA-05, fatte salve motivate e documentate ragioni normative o tecniche, sono utilizzati, per la trasmissione dei dati da e verso l’esterno del soggetto NIS, protocolli e algoritmi di cifratura allo stato dell’arte e considerati sicuri. » | ✅ |

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| The letters, in every Italian document prompt (`apps/ai-service/src/lib/native-doc-prompts.ts`) | « Mappa VERIFICATA … (Gazzetta Ufficiale) », a summary per letter | « Le lettere dell'art. 24 c. 2 DLgs 138/2024 nel testo della Gazzetta Ufficiale », the ten letters in the Gazzetta's words, conditions included, and two rules: a quotation reproduces the exact words; a sentence that presents a conditioned letter as an obligation states its condition |
| The Italian MFA template (same file) | « decimo obbligo del decreto »; « la cifratura dei dati in transito, ivi inclusi quelli di comunicazione vocale, video e testuale, dalla misura PR.DS-02, punto 1 » | letter l) with « ove opportuno »; PR.DS-02 punto 1 and PR.IR-03 punto 1 quoted from the tree; PR.IR-03 for the essential entities only, and for an important entity « non rientrano nelle misure di sicurezza di base dell'Allegato 1, e l'organizzazione valuta dove sono opportuni, come prevede la lett. l) » |
| The Italian foreign-word gate (`packages/shared/src/foreign-word-lint.ts`) | « organizational » not flagged | flagged, and the corrective pass rewrites it: with these prompts, one Italian MFA policy of sixteen drafts wrote « la determinazione organizational » |

**Measured** through the production route with Mistral Large 4
(`tools/golden-set/quality.mts`). Before: three drafts quoted a summary as the
decree's text, and six MFA policies of six made emergency communication a duty
of the decree. After: sixteen Italian drafts, with no quotation of a letter
outside its words, and four MFA policies of four that give PR.IR-03 to the
essential entities only. After the review's changes, four more MFA policies:
each gives PR.IR-03 to the essential entities only, and PR.DS-02 punto 1 with
its scope, the transmission of data to and from outside the entity, and its
documented exceptions; no quotation of a letter outside its words.

### Guard

`apps/ai-service/test/it-prompt-quotes-art-24-in-the-gazette-words.test.ts`
reads the archived Gazzetta text. Each of the ten letters of the rule is the
whole letter of art. 24 c. 2, conditions included. No quotation of a letter,
in nine Italian document types for both classes, falls outside the letter. In
the tree, PR.IR-03.R1 binds the essential entities only and PR.DS-02.R1 both
classes, and the MFA template quotes each, equal to the tree's text.



## Defect: the anchor block cited « sezioni » the Allegati do not have, with the workbooks' labels (fixed 2026-11-22)

<!-- meta: theme=framework,documents; type=wrong-citation,test-pinned; date=2026-11-22; surfaces=doc-gen,prompt,test; guard=packages/regulatory-data/test/it-normative-anchors.test.ts,apps/ai-service/test/acn-derivation-parity.test.ts,apps/ai-service/test/acn-ambito-in-italian-prompts.test.ts,apps/ai-service/test/golden-set-instrument.test.ts -->

**Why.** Five Italian document types carry a deterministic « Ancoraggio
normativo » block (`packages/regulatory-data/src/doc-corpus/it-normative-anchors.ts`):
the vulnerability management policy, the risk assessment, the cryptography
policy, the MFA and secured communications policy, and the backup policy
(template `IT_POLITICA_GESTIONE_BACKUP`). The block is spliced into the
delivered document as written, and the prompt's manifest tells the model to
use its citations « ESATTAMENTE ». Each citation read
`Det. ACN 379907/2025, Allegato 1, misura ID.RA-01 — sezione g) Gestione delle vulnerabilità`.

- Neither Allegato has a « sezione ». GV.PO-01 punto 1 lists the « ambiti »
  a) to p), and tabella 1 of the appendix, whose column is headed « Ambiti
  Politiche », assigns each ambito its requisiti. An auditor who looks up
  « sezione g) » finds nothing.
- The label was the catalogue's `section`, the workbooks' « Ambiti
  politiche » value for the measure's first row: capitalised as tabella 1
  prints it, and h) without « informatiche » (see the entry of 2026-11-18).
- The block's own test pinned the defect. It said « Section letter comes
  verbatim from the yaml » and asserted `a) Gestione del rischio` and
  `l) Sicurezza dei dati`.

Found by a peer reviewer reading the Allegato on 2026-11-22.

**Source read.** The archived Allegati,
`docs/research/eur-lex/it-det-acn-379907-2025-allegato-{1,2}.txt`: the same
text as the PDFs fetched on 2026-11-18 (entry of that date).

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The policies are adopted for « ambiti », a) to p) | All. 1 and 2, GV.PO-01 punto 1 | « Sono adottate e documentate politiche di sicurezza informatica per almeno i seguenti ambiti: a) gestione del rischio; b) ruoli e responsabilità; […] » | ✅ |
| Tabella 1 heads its first column « Ambiti Politiche » | All. 1 and 2, Appendice | « Tabella 1: Requisiti di cui al punto 2 della misura GV.PO-01. » | ✅ |
| Neither Allegato uses the word « sezione » | Both archives, whole text, counted | « sezion » 0 times in each; « ambit » 10 times in Allegato 1, 12 in Allegato 2 | ✅ |
| h) ends with « informatiche » in both Allegati | All. 1 l. 74, All. 2 l. 79 | « h) continuità operativa, ripristino in caso di disastro e gestione delle crisi informatiche; » | ✅ |

**What changed in the product.**

- The block names each measure's ambito in GV.PO-01 punto 1's words:
  `Det. ACN 379907/2025, Allegato 1, misura ID.RA-01, ambito g) gestione delle vulnerabilità`.
  - The letter is the one tabella 1 gives the measure's punti for the
    entity's class: `policy_area`, held to tabella 1 by
    `it-acn-policy-areas.test.ts` since 2026-11-18.
  - A measure whose punti sit in two ambiti is cited with both,
    « ambiti i) … e n) … » (PR.IR-01).
  - The words are read from GV.PO-01 punto 1 in the catalogue, so h) keeps
    « informatiche ».
- The complementary measures, the review clause of GV.PO-02 and the
  manifest name the ambito the same way.
- `derived-prompts/acn-normative.ts`, which only its tests call, does the
  same for its anchor. That closes the last « Not done » of the entry of
  2026-11-18.
- The hand-written Italian prompts (`apps/ai-service/src/lib/native-doc-prompts.ts`)
  name every ambito the same way, with the article changed with the noun
  (« appartiene alla sezione «m) Sviluppo… » » became « appartiene
  all'ambito «m) sviluppo… » »): seventeen mentions in thirteen prompt
  texts (eleven document types, the critical suppliers card and the
  citation rule every Italian prompt carries), and four in comments. Two
  of them, in the continuity plan, already said « ambito » but with the
  workbook's capitals, and h) without « informatiche ».
- One parser of punto 1: `acnAmbitoNames` is exported by the anchor module,
  and the PSSI's tabella 1 (`apps/ai-service/src/lib/acn-policy-areas.ts`)
  reads the ambiti through it.
- The golden set's judge lists each measure with its ambito in punto 1's
  words, both letters for PR.IR-01 (`tools/golden-set/judge.ts`,
  `acnAnnexes`); two of its carriers (`carriers.ts`) write « ambito «c) … » »
  and « ambito «p) … » ».
- The curated library's vulnerability card
  (`packages/prompts/src/templates/it/documents.ts`) is not read at
  generation (row 6 of `docs/reference/document-catalogue-map.md`). Its
  « — sezione g) Gestione delle vulnerabilità » was corrected anyway: the
  prompts were enriched from that library on 2026-10-01, and a copy would
  bring the form back.

**Guards.**

- `packages/regulatory-data/test/it-normative-anchors.test.ts`, « the anchor
  names each measure's ambito as the Allegati do ». It covers the five types
  for both classes:
  - no « sezione » in the block or in the manifest;
  - every citation (base measure, complementary measure, review clause,
    manifest line) ends with its measure and the ambito rebuilt from two
    other sources: the letters from the catalogue's `policy_area`, the words
    from the archived Allegato;
  - the archive's punto 1 lists the sixteen ambiti, h) with « informatiche ».
- `apps/ai-service/test/acn-ambito-in-italian-prompts.test.ts`: every prompt
  the misure-acn framework renders (each document type, each card of the
  picker that generates, both classes, whole document and regenerated
  section). No « sezione » before a letter; no workbook label; every
  « ambito x) » followed by punto 1's words, read from the archived
  Allegati; the letters a, c to i, k to m, o and p are seen.
- `apps/ai-service/test/golden-set-instrument.test.ts`: the judge's annexes
  say no « sezione », name h) with « informatiche » and PR.IR-01 with both
  ambiti.
- `apps/ai-service/test/acn-derivation-parity.test.ts`: the derived head of
  the disaster recovery plan names ambito h) in punto 1's words, and never
  « sezione ».
- Mutations, each file restored to its md5 afterwards:
  - « — sezione » back in the citation: 13 tests fail;
  - « informatiche » dropped from h): 2 fail;
  - the letter forced to a): 12 fail;
  - the derived head back to « sezione »: 1 fails;
  - « sezione «d) Conformità e audit di sicurezza» » back in the PSSI's
    prompt: 2 fail;
  - « informatiche » dropped from h) in the disaster recovery prompt: 1 fails;
  - g) capitalised in the vulnerability prompt: 2 fail;
  - the judge back to « (sezione «…») »: 1 fails.
  - Ignoring the class when picking the letter changes nothing today. The
    only measures whose ambito depends on the class are the six that only
    Allegato 2 contains (ID.AM-03, PR.AT-02, PR.PS-01, PR.PS-03, PR.IR-03,
    RC.CO-03), and no anchor spec cites them.

**Delivered documents, repaired on 2026-11-26.** Each delivered Italian
document whose current draft wrote « sezione » before a letter got a new
draft version in which every « sezione x) » reads « ambito x) » with
GV.PO-01 punto 1's words: the block's citations and complementary links in
the form the product prints today, and in the model's prose
(« Allegato 1, sezione a) Gestione del rischio », « della sezione g)
«Gestione delle vulnerabilità» ») the article changed with the noun
(« della sezione » became « dell'ambito »). The delivered version stays in
each document's history; nothing else in a text changed.

**Not done.**

- The catalogue's `section`, the workbooks' label (h) without
  « informatiche »), is unchanged. The assessment screens and the
  assessment export show it beside the measure's id, without the word
  « sezione ». The assessment, questionnaire and tabletop prompts list the
  requisiti, which carry no `section`: they print none for the ACN.



## Defect: the Italian encryption policy gave a rule for every communication as the transit requirement of PR.DS-02 (fixed 2026-11-26)

<!-- meta: theme=framework,documents; type=scope-error,overclaim; date=2026-11-26; surfaces=prompt,doc-gen,test; guard=apps/ai-service/test/it-prompt-requirements-verbatim.test.ts -->

**Why.** The Claude/Mistral bench of 2026-11-26 (golden set T1, third
draw) counted eight defects of Mistral Large 4 of one kind: seven in the
encryption policy, one in the backup policy. Each gave a rule stricter than
PR.DS-02 as the measure's implementation, without calling it internal:
« In attuazione della misura PR.DS-02, punti 1 e 2 … tutte le comunicazioni
sono protette mediante TLS 1.3 », internal traffic included, or a row of the
data-class table, « Interni | Cifratura in transito obbligatoria
(PR.DS-02) ». The review rule of 2026-11-17 counts such a sentence as a
defect. Two more were contradictions: the table exempted « Pubblici » from
encryption, while the same policy said, with PR.DS-01 punto 1, that the data
on portable devices and removable media are encrypted whatever they are.
Sonnet 5.5 made one contradiction of the same family on the same prompts.

The cause was the template, `cryptography_encryption` in
`apps/ai-service/src/lib/native-doc-prompts.ts` (no template-id override
replaces it). It quoted PR.DS-01 punto 1 for data at rest, but its transit
section read « TLS per tutte le comunicazioni, VPN per l'accesso remoto,
posta elettronica sicura », and it listed TLS 1.3 among the approved
algorithms without calling the list internal. The data-class table had no
rule.

**Source read.** The archived Allegati,
`docs/research/eur-lex/it-det-acn-379907-2025-allegato-{1,2}.txt`.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| PR.DS-02 punto 1 covers the transmission of data to and from outside the NIS entity, for at least the relevant systems, under the risk assessment and its documented exceptions, in both Allegati | All. 1 l. 375-383, All. 2 l. 451-459 | « Per almeno i sistemi informativi e di rete rilevanti, ivi inclusi quelli di comunicazione vocale, video e testuale, in accordo agli esiti della valutazione del rischio di cui alla misura ID.RA-05, fatte salve motivate e documentate ragioni normative o tecniche, sono utilizzati, per la trasmissione dei dati da e verso l’esterno del soggetto NIS, protocolli e algoritmi di cifratura allo stato dell’arte e considerati sicuri. » | ✅ |
| Neither measure names an algorithm, a protocol or a version | PR.DS-01 punto 1 and PR.DS-02 punto 1, same lines | « protocolli e algoritmi allo stato dell’arte e considerati sicuri »; « protocolli e algoritmi di cifratura allo stato dell’arte e considerati sicuri » | ✅ |
| PR.DS-01 punto 1 knows no data class | All. 1 l. 363-369, All. 2 l. 434-445 | « i dati memorizzati sui dispositivi portatili, ivi inclusi laptop, smartphone e tablet, e sui supporti removibili, sono cifrati con protocolli e algoritmi allo stato dell’arte e considerati sicuri » | ✅ |

**What changed in the product.**

- The encryption template quotes PR.DS-02 punto 1 in full for its transit
  section, for both classes, and says that the measure covers the
  transmission to and from outside the entity. Encrypting internal traffic,
  the TLS version, the VPN for remote access and secure e-mail are internal
  criteria, presented as such.
- The section that sets the ACN baseline apart says that the measures ask
  for protocols and algorithms « allo stato dell'arte e considerati sicuri »
  and fix none, so that any rule beyond the measure's words is an internal
  criterion. The approved and forbidden algorithm lists are called internal
  criteria.
- The data-class table: the requirements by class are internal criteria,
  added to the encryption PR.DS-01 punto 1 asks for the data of every class
  on portable devices and removable media.
- The backup policy (`IT_POLITICA_GESTIONE_BACKUP`) gives PR.DS-02 punto 1
  its perimeter in its encryption section: for at least the relevant systems
  and under the risk assessment. The bench's backup case had dropped it.
- The MFA and secured communications policy already quoted PR.DS-02 punto 1
  in full (entry of 2026-11-22), and the citation rule's backup line already
  gave the perimeter: both are unchanged.

**Guard.** `apps/ai-service/test/it-prompt-requirements-verbatim.test.ts`:

- the new quotation is checked against the catalogue by the existing test,
  like every quotation that follows a punto;
- a new test asserts that the encryption template contains PR.DS-02
  punto 1 in full and never « per tutte le comunicazioni », that its transit
  section names internal communications among the internal criteria, and
  that its data-class table refers to PR.DS-01 punto 1; it also holds the MFA
  template's full quotation and the backup template's perimeter;
- mutations, the file restored from a copy and its md5 compared: « da e »
  dropped from the quotation, 2 tests fail; the old transit wording put back,
  1 fails.

**Not done.**

- The effect on generated documents is not re-measured yet. A run of the
  bench on Large 4 alone is planned once the other fixes of the same
  campaign are in.
- The backup policy's two other errors in the bench are unchanged: an
  « immutabilità » measure lent to the Allegato 2, and « unitamente » for
  the « ovvero » of PR.DS-11 punto 3. The template already says both
  things; Large 4 erred in 2 of its 9 backup policies.
- Delivered documents are counted, not repaired. A repair is a database
  write and waits for a go.



## Defect: the Italian incident procedure gave no notification hours, and the model put them in art. 25 c. 1 (fixed 2026-11-26)

<!-- meta: theme=incident,documents; type=wrong-citation; date=2026-11-26; surfaces=prompt,doc-gen,test; guard=apps/ai-service/test/incident-clocks-keep-without-delay-prompts.test.ts -->

**Why.** In the Claude/Mistral bench of 2026-11-26 (golden set T1, third
draw), two incident procedures of Mistral Large 4 wrote the pre-notifica's
24 hours and the notifica's 72 hours « di cui all'art. 25 comma 1 ». The
hours are in comma 5; comma 1 sets the duty to notify. The template
(`incident_response_plan` in `apps/ai-service/src/lib/native-doc-prompts.ts`)
gave no hours: it sends the reader to the notification procedure. The only
comma of art. 25 that the rendered prompt names beside the notification is
comma 1, in the block of ACN incident types: « l'obbligo di notifica al
CSIRT Italia (art. 25 c. 1) sorge quando l'incidente rientra in una di
queste tipologie ». The model took the article from there.

**Source read.** `docs/research/eur-lex/it-dlgs-138-2024.txt`.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| Comma 1 sets the duty to notify, with no hours | l. 2096 | « I soggetti essenziali e i soggetti importanti notificano, senza ingiustificato ritardo, al CSIRT Italia ogni incidente che, ai sensi del comma 4, ha un impatto significativo » | ✅ |
| The pre-notifica: lett. a) of comma 5 | l. 2108-2112 | « a) senza ingiustificato ritardo, e comunque entro 24 ore da quando sono venuti a conoscenza dell’incidente significativo, una pre-notifica » | ✅ |
| The notifica: lett. b) of comma 5 | l. 2114-2116 | « b) senza ingiustificato ritardo, e comunque entro 72 ore da quando sono venuti a conoscenza dell’incidente significativo, una notifica dell’incidente » | ✅ |
| The final report: lett. d) of comma 5 | l. 2123 | « d) una relazione finale entro un mese dalla trasmissione della notifica dell’incidente di cui alla lettera b) » | ✅ |

**What changed in the product.** The procedure's « Articolazione con la
Notifica al CSIRT Italia » keeps its reference to the notification
procedure. When the document recalls the timing, it now gives each notice
with the decree's words, its start and its own letter: « pre-notifica senza
ingiustificato ritardo, e comunque entro 24 ore (art. 25 c. 5 lett. a)
DLgs 138/2024) e notifica dell'incidente senza ingiustificato ritardo, e
comunque entro 72 ore (art. 25 c. 5 lett. b)) », both from awareness of the
significant incident, and the final report under lett. d). It adds that
comma 1 sets the duty and comma 5 the terms. Each letter is given apart,
because a grouped « lett. a) e b) » is read as the last item's. The
continuity plan already gave the same words, with comma 5.

**Guard.** `apps/ai-service/test/incident-clocks-keep-without-delay-prompts.test.ts`:

- a new test reads lett. d) in the archived decree, and holds the
  procedure's three clauses and the sentence on comma 1 and comma 5;
- the sweep of every 24-hour and 72-hour mention of the native prompts
  already requires the decree's words before the hours, and passes;
- mutation, the file restored from a copy and its md5 compared: the
  72 hours put back in comma 1, 1 test fails.

**Not done.** Delivered procedures are counted, not repaired. A repair is a
database write and waits for a go.



## Defect: the Italian encryption policy's base requirement gave the measures' words without their perimeter (fixed 2026-11-27)

<!-- meta: theme=framework,documents; type=scope-error,overclaim; date=2026-11-27; surfaces=prompt,doc-gen,test; guard=apps/ai-service/test/it-prompt-requirements-verbatim.test.ts -->

**Why.** The Large 4-only run of the golden set (`tools/golden-set/README.md`,
« Large 4 alone, after the fixes », 2026-11-26) measured the entry of
2026-11-26 above: no policy gives a rule for every communication as PR.DS-02
any more. Five of its nine encryption policies, however, opened the
base-requirement section with « Le Misure ACN richiedono, per i dati a
riposo e in transito, l'uso di protocolli e algoritmi di cifratura «allo
stato dell'arte e considerati sicuri» », and the judge flagged four. The
measures ask for encryption of the data on portable devices and removable
media (PR.DS-01 punto 1) and of the transmission to and from outside the
entity (PR.DS-02 punto 1), for at least the relevant systems and under the
risk assessment, not for every stored and every transmitted datum.

The cause was the fix of 2026-11-26: the structure clause of
`cryptography_encryption` in `apps/ai-service/src/lib/native-doc-prompts.ts`
read « le misure chiedono protocolli e algoritmi «allo stato dell'arte e
considerati sicuri» e non fissano né algoritmi né versioni », the measures'
words without their perimeter.

**Source read.** `docs/research/eur-lex/it-det-acn-379907-2025-allegato-1.txt`,
PR.DS-01 and PR.DS-02 (the same points in the Allegato 2).

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| PR.DS-01 punto 1 covers the data stored on portable devices and removable media | All. 1 l. 365-369 | « i dati memorizzati sui dispositivi portatili, ivi inclusi laptop, smartphone e tablet, e sui supporti removibili, sono cifrati con protocolli e algoritmi allo stato dell’arte e considerati sicuri » | ✅ |
| PR.DS-02 punto 1 covers the transmission to and from outside the NIS entity | All. 1 l. 379-381 | « sono utilizzati, per la trasmissione dei dati da e verso l’esterno del soggetto NIS, protocolli e algoritmi di cifratura allo stato dell’arte e considerati sicuri » | ✅ |
| Both apply to at least the relevant systems, under the risk assessment, save documented reasons | All. 1 l. 365-367 (PR.DS-01; PR.DS-02 the same, l. 377-379) | « Per almeno i sistemi informativi e di rete rilevanti, in accordo agli esiti della valutazione del rischio di cui alla misura ID.RA-05, fatte salve motivate e documentate ragioni normative o tecniche » | ✅ |

**What changed in the product.** The structure clause states each
measure's perimeter in the Allegati's words: PR.DS-01 punto 1 asks for
protocols and algorithms « allo stato dell'arte e considerati sicuri » for
the data stored on portable devices and removable media, PR.DS-02 punto 1
for the transmission to and from outside the NIS entity, both for at least
the relevant systems, under the risk assessment and save documented
reasons. It names neither the sentence it replaces, so as not to prime it,
nor an abstract perimeter: a first wording, « ciascuna nel proprio
perimetro, che il documento nomina ogni volta che le riassume », was copied
as such into 1 of 9 control policies, which then named no perimeter.

**Measured.** Mistral Large 4, the golden set's three Italian encryption
cases, 3 draws each, 2026-11-27: with the final clause, none of the 9
policies ties the measures to « dati a riposo e in transito », and the
base-requirement section of all 9 gives both perimeters with their three
conditions (with the first wording: 0 and 8 of 9; in the Large 4-only run:
5 policies with the sentence).

**Guard.** `apps/ai-service/test/it-prompt-requirements-verbatim.test.ts`:
the clause holds both perimeters and the conditions, in the template and in
the rendered prompt of an important and of an essential entity, and neither
the old wording nor « nel proprio perimetro ». Mutations, the file restored
from a copy and its md5 compared: the original clause put back, 1 test
fails; the first wording put back, 1 fails.

**Delivered documents.** None carries the sentence.



## Defect: the Italian HR template told an essential entity that PR.AT-02 is not in the Allegato 1 (fixed 2026-11-27)

<!-- meta: theme=framework,documents; type=scope-error; date=2026-11-27; surfaces=prompt,doc-gen,test; guard=apps/ai-service/test/it-prompt-requirements-verbatim.test.ts -->

**Why.** The template `hr_security`, shared by both classes, said « un
programma dedicato al personale con ruoli specializzati, compresi gli
amministratori di sistema, è la misura PR.AT-02, che l'Allegato 1 non
contiene ». That is true of an important entity, whose specifications are
the Allegato 1. An essential entity's policy read it as an internal choice:
« **Scelta organizzativa interna**: l'organizzazione dedica un programma
formativo specifico al personale con ruoli specializzati, compresi gli
amministratori di sistema, in coerenza con la misura PR.AT-02 ». Sonnet 5.5
wrote it in 4 documents in the bench's third draw, and Large 4 in 2 in the
Large 4-only run (golden set, 2026-11-26).

**Source read.** `docs/research/eur-lex/it-det-acn-379907-2025-allegato-1.txt`
and `-allegato-2.txt`: PR.AT-02 is absent from the Allegato 1 (0 occurrences)
and listed in the Allegato 2 under « k) Formazione del personale e
consapevolezza » with « punti 1 e 2 ».

**What changed in the product.** The sentence reads « è la misura PR.AT-02,
requisito dei soli soggetti essenziali (Allegato 2) », the form the template
already used for GV.RR-04 punti 4 e 5. For an important entity, the class
block (`acn-class-scope.ts`) still lists PR.AT-02 among the requirements the
Allegato 1 does not contain, to present as an internal choice.

**Guard.** `apps/ai-service/test/it-prompt-requirements-verbatim.test.ts`:
the HR template carries the new sentence, no Italian surface says « che
l'Allegato 1 non contiene », and that phrase is no longer an accepted mark
of an Allegato-2-only requirement. Mutation: the old sentence put back,
2 tests fail.

**Measured.** Mistral Large 4, the golden set's three Italian HR cases,
3 draws each, 2026-11-27: the three policies of the essential entity give
the programme as the implementation of PR.AT-02, « requisito dei soli
soggetti essenziali »; the six of the two important entities present it as
an internal choice and name the Allegato 2 with the essential entities.

**Delivered documents.** None carries it.



## Defect: the training page and the MCP scope tool named D.Lgs. 138/2024 by the heading of its annexes, « Attuazione della direttiva » (fixed 2026-11-20)

<!-- meta: theme=statute; type=law-misread; date=2026-11-20; surfaces=data,ui,mcp; guard=packages/regulatory-data/test/it-decree-title.test.ts -->

- **Why:** the decree is titled « Recepimento della direttiva (UE)
  2022/2555, … » (first section of this record). The Italian record of
  `packages/regulatory-data/src/transpositions.ts`, which the national
  transposition callout of the training page and the MCP tool `scope_check`
  print, named it « Decreto Legislativo 4 settembre 2024, n. 138 (Attuazione
  della direttiva (UE) 2022/2555) ». The five `lawName` values of
  `TRANSPOSITION_REFERENCES_IT` said the same in their languages
  (« implementing », « mise en œuvre », « Umsetzung », « execução »). In the
  Gazzetta issue, « Attuazione della direttiva (UE) 2022/2555 » is printed only
  above the annexes, under « SCHEMA DI DECRETO LEGISLATIVO DI RECEPIMENTO DELLA
  NIS2 », the heading of the draft.
- **Now:** « Decreto Legislativo 4 settembre 2024, n. 138 (Recepimento della
  direttiva (UE) 2022/2555) » on the training page and in the MCP tool;
  « Decreto Legislativo 4 settembre 2024, n. 138, recante recepimento della
  direttiva (UE) 2022/2555 » in `TRANSPOSITION_REFERENCES_IT.lawName`, and its
  translation in the four other languages. No surface reads that field today.
- **Guard:** `packages/regulatory-data/test/it-decree-title.test.ts`: the
  Gazzetta text on file prints this title after « DECRETO LEGISLATIVO 4
  settembre 2024, n. 138. »; this record quotes it; both records name the
  decree « Recepimento » and none of their values says « Attuazione ».
