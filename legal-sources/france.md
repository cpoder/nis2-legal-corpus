# France — legal sources (provisional)

## PJL Résilience / ReCyF v2.5

<!-- meta: theme=statute,framework; type=reference; date=2026-07-25; surfaces=data,docs; guard=none -->

> **Status: provisional.** France has **not yet promulgated** its NIS2
> transposition. The *Projet de loi relatif à la résilience des infrastructures
> critiques et au renforcement de la cybersécurité* (PJL Résilience) is adopted
> by the Sénat but not in force; the **ReCyF v2.5 (17 March 2026)** is an ANSSI
> **working draft** published on MesServicesCyber, to be fixed by a *décret en
> Conseil d'État* after promulgation. Every ReCyF fact below is provisional and
> must be re-verified against the final decree.

- **Legal basis:** PJL Résilience, Titre II, art. 14 (al. 5-6) — mandates a
  décret en Conseil d'État fixing the security objectives + the ReCyF
  référentiel, *adapted to entities by exposure, size and incident
  likelihood/severity* (recyf.yaml `legal_basis`).
- **Authority:** ANSSI — drafting / modification / publication of the ReCyF.
- **Official sources:**
  - ReCyF v2.5 working draft — ANSSI / MesServicesCyber (retrieved 2026-03-17;
    summarised in `nis2-mappings/frameworks/recyf.yaml`; not verbatim: the
    titles of its measures are summaries, some of them wrong, see the section
    of 2026-11-19 at the end of this file).
  - PJL Résilience — Sénat dossier législatif (Légifrance, on promulgation).
- **Retrieved:** 2026-06-03 (ANSSI working draft; bill not yet in the JO).

### Applicability model (ADR 0034)

ReCyF v2.5 differentiates objectives along **one** per-line dimension — the
**EI/EE proportionality** — which is exactly what Reglyze's entity-applicability
engine resolves (`scope.proportionality`, recyf.yaml ll. 88-93):

| Line | Applies to | Modelled as |
|---|---|---|
| Objectives 1-15 | EI **and** EE | `applicable_to: ["EI","EE"]` |
| Objectives 16-20 (the part « Objectifs de sécurité applicables aux entités essentielles », p. 30) | EE only | `applicable_to: ["EE"]` |
| Sub-controls `X.Y-EE` within 1-15 | EE only (2nd-level proportionality) | `applicable_to: ["EE"]` |

The engine reads this via `getFrameworkLineApplicability("recyf")` →
`LineApplicability.classification`; objective-level applicability drives the
derived gap-assessment rows (`isLineApplicable`, ADR 0034 §2).

### OIV / SecNumCloud / collectivités are **not** per-objective conditionals in v2.5

ADR 0034 §3 anticipated conditional regime flags (`oiv`,
`criticalCloudOutsourcing`, `publicBody`). **ReCyF v2.5 does not map them to
specific objectives** — so the `applicability.requires` dimension stays **empty**
for ReCyF until the application decree details any conditional objective. The
authoritative scope (recyf.yaml ll. 72-93):

| Regime | ReCyF v2.5 treatment | Source |
|---|---|---|
| **OIV** (non-SIIV systems) | Follow ReCyF like EE/EI — **no** per-objective filter | art. L. 1332-2 code de la défense (`scope.applies_to`) |
| **SIIV** | **Excluded** from ReCyF — separate cumulative regime, specific requirements of the Prime Minister | art. 16 PJL (`scope.exclusions`) |
| **Critical cloud / datacenter / CDN / MSP…** | **Out of ReCyF scope** — sectoral regime under Règlement (UE) 2024/2690 (not a SecNumCloud per-objective filter) | art. 14 al. 8 PJL (`authority.sectoral_complement_basis`) |
| **Administrations / collectivités / EPA** | **In scope**, follow ReCyF normally — no per-objective filter | art. 8 7° + art. 14 al. 1 (`scope.applies_to`) |

> Marking any objective `requires: ["oiv" | "criticalCloudOutsourcing" |
> "publicBody"]` would be **unsourced**: ReCyF v2.5 has no such per-objective
> conditional. The flags remain captured per-org at scoping (migration 0060) and
> the engine supports `requires`, but **no ReCyF line gates on them yet**.
> Revisit when the *décret en Conseil d'État* (or a SIIV-specific annex) is
> published.

**Not done, on purpose (2026-11-22): the significant-incident criteria of
Implementing Regulation (EU) 2024/2690.** The incident documents of managed
service providers, managed security service providers and digital providers
quote the regulation's articles 3, 4 and 10 to 13 on the NIS2 substrate, in
Italy and in Poland (`eu.md`, "Defect: the incident documents of managed
service providers and digital providers never gave the criteria Implementing
Regulation (EU) 2024/2690 sets for them"). French documents do not: the French
text that says how these entities stand is still a bill. The Assemblée's text
of 2026-11-10 (`docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt`)
has it as the last paragraph of its article 13: "Par dérogation aux sixième et
septième alinéas de l’article 14, les entités essentielles ou importantes
assujetties à un acte d’exécution pris en application de la directive (UE)
2022/2555", which then "mettent en œuvre les exigences prévues par ces actes".
The Senate's text (`fr-pjl-resilience-senat-tas24-078.txt`) has no such
paragraph. The row of the table above and `recyf.yaml`
(`sectoral_complement_basis`, `scope.exclusions`) cite it as "art. 14 al. 8
PJL": that citation is to be settled against the promulgated law, and the
French documents given the criteria then.

**Corrected 2026-11-16: the three questions promised what this section calls
unsourced.** The scoping questionnaire asks French organisations three
questions that record these flags (`oiv`, `critical_cloud_outsourcing`,
`public_body`, `packages/regulatory-data/src/scoping.ts`). Their help texts
said "Enables the ReCyF requirements specific to the OIV regime", "recourse to
a critical cloud service triggers the SecNumCloud qualification requirements"
and "enables the associated requirements". None of the three is true of the
product, and none has a source: no framework line requires a flag, the scope
result never reads the answers, and the working version of the ReCyF attaches
no objective to them. The first one also cited art. L. 1332-6-1 of the code
de la défense, which was not read when the sentence was written and which the
bill rewrites; the citation is gone with the sentence. The help was not
rendered by the wizard, so nobody read these sentences on screen; they were
found the day the web app prepared to show them. Each help now says that the
answer is kept with the profile, does not change the scope result and changes
none of the requirements shown today.
`packages/regulatory-data/test/french-profile-questions-promise-nothing.test.ts`
holds the help to the frameworks: the day a line requires one of the flags,
it fails until the help says so.



### Still to pin (next pass)

- Final ReCyF version (post-decree) — re-verify the objective list +
  proportionality, and whether the decree introduces any regime-conditional
  objectives (then add sourced `applicability.requires` blocks here + in
  recyf.yaml).
- PJL Résilience promulgation date + JO reference (currently a Sénat-adopted
  draft).
- `country-configs/transposition-references.ts` FR block vs `countries/fr.yaml` —
  confirm the provisional EIF / law-name alignment.

## PJL Résilience — legislative status as of 2026-07-25

<!-- meta: theme=statute; type=reference; date=2026-07-25; surfaces=data; guard=none -->

- **Source read:** official legislative dossier of the Assemblée nationale,
  https://www.assemblee-nationale.fr/dyn/17/dossiers/DLR5L17N50731
- **Retrieved + read:** 2026-07-25.

### Verified chronology

| Date | Stage |
|---|---|
| 2024-10-15 | Tabled in the Sénat, accelerated procedure engaged |
| 2025-03-12 | **Adopted by the Sénat** (texte n° 78) |
| 2025-03-13 | Transmitted to the Assemblée nationale |
| 2025-09-10 | Report + text of the special committee adopted |
| — | **No first-reading vote in the Assemblée** |
| — | No commission mixte paritaire |
| — | No promulgation |

### Correction made to our data

Our files announced a promulgation "**expected mid-2026**", shown to the
customer through the provisional chrome (`publication_signals.estimated_window` of
`recyf.yaml`, read and rendered by `provisional-framework-chrome`). We are at the end
of July 2026: **that estimate has lapsed without coming true**, and the text
has not even been voted on at first reading.

It has been **withdrawn, not pushed back**. Announcing a new date without a
parliamentary act would be an invention. The files now carry the verified
stage (`legislative_stage` + `legislative_stage_verified_at`), which the
regulatory watch can disseminate.

### Consequence for ReCyF

ReCyF v2.5 (17 March 2026) remains a **working document**. The implementing
decree of art. 14 (TITRE II) can only come after promulgation, so no
`in_force` switch is foreseeable at this stage.

### Watch target

- AN dossier: https://www.assemblee-nationale.fr/dyn/17/dossiers/DLR5L17N50731
- Sénat dossier: https://www.senat.fr/dossier-legislatif/pjl24-033.html
- ReCyF (versioned PDF, the name carries date + version):
  https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf

## PJL Résilience — legislative status re-verified 2026-10-24

<!-- meta: theme=statute; type=reference,surface-inconsistency; date=2026-10-24; surfaces=marketing,data; guard=apps/web/test/transposition-dates-not-stale.test.ts -->

- **Source read:** official legislative dossier of the Assemblée nationale,
  https://www.assemblee-nationale.fr/dyn/17/dossiers/DLR5L17N50731
- **Retrieved + read:** 2026-10-24.

### What the dossier shows

| Date | Stage |
|---|---|
| 2025-09-10 | Text of the special committee deposited (n° 1779-A0) |
| 2025-09-16 | Commission text put online ("Mise en ligne : mardi 16 septembre 2025 à 18h40"), the dossier's most recent entry |
| — | No séance publique date at the Assemblée nationale |
| — | No first-reading vote, no commission mixte paritaire, no promulgation |

Unchanged since the 2026-07-25 reading: the text is stalled at the special
committee stage. Secondary sources report that the text was taken off the
agenda of 7 and 9 October 2026; the dossier does not record it, so it is not
asserted here. No date can be announced.

### Defect found on the way

The July correction had reached the data files (`recyf.yaml`, `scope/fr.yaml`)
and the date fields of the France page, but not two sentences of its prose:
`countries-seo.ts` still told visitors the law was "awaiting promulgation,
expected mid-2026" on 2026-10-24, and the tracker row still said "projected
July 2026". Both rewritten to the verified stage with no date. The same scan
found the Netherlands page still "expecting" in Q3 2026 an entry into force
that happened on 15 August 2026. The guard now reads prose: a forward-looking
word followed by a period that has ended fails the test, whatever the
country's status.

## Obligations — texte n° 78 adopted by the Sénat (art. 14 to 16)

<!-- meta: theme=scoping,governance; type=reference; date=2026-07-25; surfaces=data; guard=none -->

- **Source read:** https://www.senat.fr/leg/tas24-078.pdf (75 p., pdftotext -layout)
- **Retrieved + read:** 2026-07-25 (art. 14, 15, 16 read in full).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| France states **4 objectives**, not the 10 letters of art. 21(2) | art. 14, 1° to 4° | "1° Prévoir que les organes de direction approuvent et supervisent… ; 2° Assurer la protection des réseaux et systèmes d'information, y compris en cas de recours à la sous-traitance ; 3° Mettre en place des outils et des procédures pour assurer la défense… et gérer les incidents ; 4° Garantir la résilience des activités." | ✅ |
| Governance AND training in the same 1° | art. 14, 1° | "…leurs membres ainsi que **les personnes exposées aux risques** devant être formés à la cybersécurité" | ✅ |
| **Training broader than NIS 2 art. 20(2)** | art. 14, 1° | the directive targets the management body; France adds « les personnes exposées aux risques » | ✅ |
| The decree sets the objectives AND **the conditions for producing the référentiel**: it does not adopt it | art. 14, last paragraph | "Un décret en Conseil d'État fixe les objectifs… Ce décret **détermine également les conditions d'élaboration, de modification et de publication d'un référentiel** d'exigences techniques et organisationnelles…" | ✅ |
| **ReCyF = presumption of conformity, not an obligation** | art. 15 al. 1 | "Les personnes… qui mettent en œuvre les exigences du référentiel… **ou qui mettent en œuvre tout autre référentiel reconnu comme équivalent** par l'autorité… **peuvent s'en prévaloir** auprès de celle-ci lors d'un contrôle… le cas échéant au moyen d'un **label de confiance** approuvé par elle." | ✅ |
| Otherwise, **reversed burden of proof** | art. 15 al. 2 | "Dans le cas contraire, ces personnes sont tenues de **démontrer** que les mesures qu'elles mettent en œuvre permettent de se conformer à ces objectifs." | ✅ |
| OIVs apply the référentiel + specific requirements of the Prime Minister | art. 16 | "Ces opérateurs mettent en œuvre sur leurs systèmes d'information d'importance vitale les exigences du référentiel mentionné à l'article 14… ainsi que les exigences spécifiques… fixées par le Premier ministre." | ✅ |

### French structure = THREE tiers

`loi` (4 objectives) → `décret en Conseil d'État` (detailed objectives + conditions
for drafting the référentiel) → `référentiel` (ReCyF, technical and
organisational requirements). **Neither the decree nor the final référentiel exists**: the law
is not promulgated.

### What it is worth commercially

Art. 15 is the best product argument of the French file: implementing
ReCyF, or a référentiel recognised as equivalent, ISO/CEI 27001:2022 being
explicitly accepted by ANSSI (ReCyF v2.5 p. 8), makes it possible to **rely on it
during an inspection**. Without that, the entity must demonstrate its conformity by
itself. It is a reversal of the burden of proof, not a comfort.

### State of our data

The `countries/fr.yaml` mapping was **verified as conforming** on these points: the
4 synthetic categories, the reference to the référentiel and the art. 15 mechanism
were already described correctly there. A single nuance corrected: the decree
does not adopt the référentiel, it sets the conditions for drafting it.

## Sanctions — texte n° 78, art. 37

<!-- meta: theme=sanctions; type=reference; date=2026-07-25; surfaces=data; guard=none -->

- **Source read:** https://www.senat.fr/leg/tas24-078.pdf (`pdftotext -layout`)
- **Retrieved + read:** 2026-07-26 (art. 37, I to VII read in full).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| It is the **commission des sanctions** that imposes it, not ANSSI | art. 37 I | "la **commission des sanctions** peut prononcer" | ✅ |
| Essential entities: **€10 M or 2 % of worldwide annual turnover excluding taxes, whichever is higher** | art. 37 I 1° | "ne peut excéder 10 millions d'euros ou 2 % du chiffre d'affaires annuel mondial, hors taxes, de l'exercice précédent **de l'entreprise à laquelle l'entité essentielle appartient**, le montant le plus élevé étant retenu" | ✅ |
| Important entities: **€7 M or 1.4 %**, whichever is higher | art. 37 I 2° | "ne peut excéder 7 millions d'euros ou 1,4 % du chiffre d'affaires annuel mondial total, hors taxes…" | ✅ |
| ⚠️ **The base is the turnover of the GROUP**, not of the entity | art. 37 I 1° | "de l'entreprise à laquelle l'entité essentielle appartient" | ✅ |
| **Public bodies are excluded from the fine** | art. 37 I 1° and 2° | "à l'exception des administrations de l'État et de ses établissements publics administratifs, des collectivités territoriales, de leurs groupements et de leurs établissements publics administratifs" | ✅ |
| ⚠️ **No cumulation with a GDPR fine from the CNIL** | art. 37 I, last paragraph | "Si les manquements relevés constituent également une violation du règlement (UE) n° 2016/679 … donnant lieu à une amende administrative prononcée par la **Commission nationale de l'informatique et des libertés** …, la commission des sanctions **ne peut prononcer de sanction sous forme d'amende administrative**." | ✅ |
| ⚠️ **The sanction on the director is a BAN ON EXERCISING MANAGEMENT RESPONSIBILITIES, not a fine** | art. 37 V | "La commission des sanctions peut, **en dernier recours**, **si le manquement persiste après que l'amende administrative** prévue au I ou au II du présent article **a été prononcée**, **interdire à toute personne physique exerçant les fonctions de dirigeant** dans l'entité essentielle **d'exercer des responsabilités dirigeantes dans cette entité**, jusqu'à ce que l'entité essentielle ait remédié au manquement. Ces dispositions **ne s'appliquent pas aux administrations**." | ✅ |
| Publication of the sanction possible, at the entity's expense | art. 37 VI | "elle peut exiger que l'entité concernée communique au public, par tout moyen adapté et **à ses frais**, le manquement constaté" | ✅ |

### Three corrections made to `transposition-references.ts` (FR)

**1. "Individual administrative fines on directors": FALSE.**

The bullet asserted, in the five locales: "the French transposition
explicitly authorises **ANSSI** to impose **individual fines** on members of the
management body, **on top of** the company-level fine".

Three errors in one sentence:
- it is not a **fine** but a **ban on exercising management
  responsibilities** (art. 37 V);
- it is not **on top of** the entity's fine but **after** it, as a last
  resort and on condition that the breach **persists**;
- it is not **ANSSI** that imposes it but the **commission des sanctions**.

⚠️ **The same bullet, word for word, exists for Italy.** The wording is
obviously templated across countries. D.lgs 138/2024 may genuinely have
exercised the option of art. 32(5) NIS 2, but after what was just found on the
French side, the Italian version must be verified in the Gazzetta before being
kept. Not done to date.

**2. "SecNumCloud qualification … is the recognised baseline for NIS 2
compliance": UNSOURCED.**

Search of the full text n° 78: **zero occurrences of "SecNumCloud"**.
The qualification exists and ANSSI promotes it, but it is not a NIS 2
compliance baseline instituted by the transposition. The bullet presented it as
an additional national requirement. Removed.

**3. "Scope extension to collectivités territoriales": HALF TRUE.**

The collectivités are indeed covered by the obligations, but art. 37 I
**explicitly excludes them from the scope of the administrative fine** (like the
State administrations and their EPAs), and art. 37 V excludes the
administrations from the ban on exercising management responsibilities. The bullet
only said the half that burdens, not the half that lightens. Reworded.

### And the substantive point

All these bullets were written **in the present indicative**, as
obligations in force. The text is not promulgated: it has not even been voted on
at first reading in the Assemblée. A French SME reading the "national
context" card could believe these rules enforceable today. The bullets are
now explicitly conditional and dated to the parliamentary stage.

## Defect: every French Article 20 control cited art. 37, whose V bars only the managers of an essential entity (fixed 2026-11-19)

<!-- meta: theme=governance,sanctions; type=wrong-citation,scope-error; date=2026-11-19; surfaces=data,ui,doc-gen,prompt; guard=packages/regulatory-data/test/fr-art20-cites-art14-alone.test.ts -->

- **Primary texts.** The Sénat's texte n° 78 and the text of the Assemblée's
  sitting of 10 November 2026, on file since 2026-11-16 (section on the French
  native course below): `docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt`
  (sha256 `77b69ff72b3c02a64baaccce22a2c7f1729112ddebc956213e883d9b75b9edb2`)
  and `fr-pjl-resilience-an-seance-2026-11-10.txt` (sha256
  `cee9513cde62da90d5b75117558291cd83d61bad280e22aea80f86edbc02bef1`). Art. 14
  and art. 37 V read in full in both, and every sentence of either text that
  holds « responsab ».
- **Why.** The one-line citation of a control prints every national article of
  the mapping that does not carry `cite: false` (germany.md and belgium.md,
  same day).

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The ban bars the managers of an essential entity | art. 37 V, both texts | « interdire à toute personne physique exerçant les fonctions de dirigeant dans l'entité essentielle d'exercer des responsabilités dirigeantes dans cette entité » | ✅ verified |
| Never in an administration | art. 37 V | Sénat: « Ces dispositions ne s'appliquent pas aux administrations. »; Assemblée: « Le présent V ne s'applique pas aux administrations. » | ✅ verified |
| The condition differs between the texts | art. 37 V | Sénat: « en dernier recours, si le manquement persiste après que l'amende administrative prévue au I ou au II du présent article a été prononcée »; Assemblée: « si les mesures d'exécution prévues aux articles 25 et 31 sont inefficaces » | ✅ verified |
| No sentence makes the management bodies liable for the entity's infringements | both texts | the only sentence that ties a responsibility to a manager or a management body is that of art. 37 V | ✅ verified |

**What was wrong.** The citation of every Article 20 control of every French
organisation read « PJL Résilience (Sénat texte n° 78) art. 14, 37 »: in the
assessment report, its export, the compliance view and the control lines of
the generation prompt. It reads « art. 14 ». Art. 37 stays in the mapping with
`cite: false`, and its summary now gives the Assemblée's condition. The notes
called art. 37 V the implicit form of the managers' personal liability
(directive art. 32(6)) and sent the reader to
`/tmp/transpositions-reconciliation-fr.md`, a file the repository does not
hold.



**The guard.** `packages/regulatory-data/test/fr-art20-cites-art14-alone.test.ts`
reads art. 37 V in both texts, counts the sentences that tie a responsibility
to a manager or a management body (one in each text), then checks the
citation, the `cite: false` of art. 37, every Article 20 quote against the
Sénat's text, and the notes. Mutation run, each file restored from the commit by its bytes: 3 caught (art. 37 cited again; the notes calling art. 37 V the managers' implicit liability; the Assemblée archive's art. 37 V without « essentielle »).

**Read by the other lane the same day.** The French pages, the landing, the
FAQ, the France fiche, the English page on France, the app's French
dictionary and the French courses (Foundations, Management Body, lead magnet,
ReCyF, IT, water, energy), on `main`. None presents a liability of the
management bodies as a rule of the French bill: the pages and the fiche give
only the ban of art. 37 V; the courses attribute the liability to art. 20 of
the directive, with German, Polish and Italian examples; the ReCyF course
gives the bill only art. 14, 1°. The CyFun course's « sont responsables de la
violation de l'article 30 » is the Belgian law's art. 31 § 1er. Nothing to
correct.

## 🔴 Fabricated legal citation — « Loi n° 2024-1039 » (found and purged 2026-07-26)

<!-- meta: theme=statute; type=fabrication,test-pinned; date=2026-07-26; surfaces=data,prompt,doc-gen,marketing,test; guard=apps/ai-service/test/tabletop-prompt.test.ts -->

The ANSSI incident report template, that is **the PDF a French customer
sends to the regulator after an incident**, cited as legal basis:

> « Article 23(4)(a) Directive (UE) 2022/2555 — **Loi n° 2024-1039 du 21 mai 2024** »
> « conformément à **l'article 13 de la loi n° 2024-1039** du 21 mai 2024 portant
> transposition de la directive NIS2 »

**This law has nothing to do with cybersecurity.** Verification on Légifrance:
the **LOI n° 2024-1039 du 19 novembre 2024** aims « à renforcer les outils de
régulation des **meublés de tourisme** à l'échelle locale ». The date of 21 May
2024 is also false, and the « l'article 13 » invoked is invented.

Reminder of the context: France **has promulgated no transposition** of NIS 2
(see the "PJL Résilience — legislative status" section above). No French
transposition law could therefore exist to be cited.

### Where it had spread

| Surface | Effect |
|---|---|
| `apps/doc-gen/src/templates/incident-anssi.ts` | The **three** report headers (alert, notification, final report): the document handed to ANSSI |
| `apps/ai-service/src/routes/incident-draft.routes.ts` | Incident-draft writing prompt → **every generated draft** repeated it |
| `apps/ai-service/src/lib/remediation-prompt.ts` | Remediation prompt → same on the action plans |
| `apps/ai-service/src/lib/tabletop-prompt.ts` | Methodology table of the crisis exercises |
| 4 public `[locale]` pages (vs-sprinto, vs-drata, vs-dataguard, nis2-msp) | **Sales argument**: "our templates cite Loi n° 2024-1039", in 4 to 6 languages |
| `nis2-article-20-training` | Public SEO page, 3 languages |
| 2 tests | **Locked in** the fabrication: `expect(STATIC_METHODOLOGY).toMatch(/Loi n° 2024-1039/)` |

It is the widest propagation found in the whole audit: from a template
to the LLM prompts, then to the public marketing, then frozen by tests.

### What replaced the citation

The template now cites **Directive (EU) 2022/2555** and says explicitly
that no French transposition is promulgated, with the verified parliamentary
stage. The LLM prompts carry a negative instruction: "Ne JAMAIS citer
une loi française de transposition NIS 2 : elle n'existe pas."

The final report also carries the day's anchoring correction: "1 mois à compter de la
**remise de la notification**", not from awareness.

### Why it was the worst defect of the session

The other errors misled the customer. This one misled them **in front of their
regulator**: an incident report invoking a law on seasonal rentals
discredits itself at ANSSI's first reading. And the public sales
argument made it a strength.

Final check: **zero occurrences** of `2024-1039` remaining in
`packages/` and `apps/`, apart from the comment that documents the removal.


## Legal-frame corpus of the generated documents (delivered 2026-08-25)

<!-- meta: theme=documents; type=delivery; date=2026-08-25; surfaces=data,prompt; guard=packages/regulatory-data/test/legal-frames.test.ts -->

Extension of the "validated skeleton" (see docs/legal-sources/italy.md, entry of
2026-08-25): the « Cadre légal et normatif » section of the documents generated for this country is
composed by `packages/regulatory-data/src/doc-corpus/legal-frames.ts` from
the verified facts of THIS index and inserted verbatim by ai-service (placeholder
`{{QUADRO_LEGALE}}`). Content of the block: assumed PROVISIONAL: a "law not promulgated" banner at the top of the block; art. 14 (4 objectives), art. 15 (ReCyF presumption / reversed burden), art. 37 (commission des sanctions, no cumulation with the CNIL, ban on exercising management responsibilities). To be realigned at promulgation. Rule: any fact absent from
this index is ABSENT from the block; enriching means verifying here first.

## Defect: nine French pages still promised the loi Résilience for "été 2026" (found 2026-10-28)

<!-- meta: theme=statute; type=status-error,surface-inconsistency; date=2026-10-28; surfaces=marketing; guard=apps/web/test/transposition-dates-not-stale.test.ts -->

- **Source re-read:** Assemblée nationale, dossier législatif DLR5L17N50731,
  retrieved 2026-10-28. Last step: "Texte de la commission, n° 1779-A0",
  10 September 2025. No séance publique, no vote, no promulgation.

On 2026-10-24 the English page and the tracker stopped forecasting a date. On
2026-10-28, five weeks after summer ended, nine French surfaces still said the
law was "attendue courant été 2026", one of them in the meta description of
`/fr/faq` that search engines show: `/fr/faq`, `/fr/entites-essentielles-importantes`
(FAQ, notice and a timeline item headed "Été 2026"),
`/fr/notification-incident-anssi`, `/fr/diagnostic`, `/fr/msp-cybersecurite-france`,
`/fr/mesures-recyf-conformite`, `/fr/tabletop`, and the native fiche
(`lib/countries/france.ts`, fixed with the referral change).

The guard of 2026-10-24 read the prose of `COUNTRIES_SEO`, which is English;
the French pages are hand-written TSX it never saw. Its French counterpart reads
the source of every page under `src/app/fr` and fails on a forward word
("attendue", "prévue", "sera"...) followed by a period that has ended. It found
`/fr/tabletop`, which a grep had missed because the sentence breaks across two
lines, and it fails again when "attendue courant été 2026" is put back.

The pages now say that no date can be announced, and the FAQ answers carry the
Court of Justice referral of 8 July 2026 (see `eu.md`).

## Incident stages as the French version of the directive names them (verified 2026-10-29)

<!-- meta: theme=incident; type=law-misread,deadline-model; date=2026-10-29; surfaces=doc-gen; guard=apps/doc-gen/test/incident-forms-statute-terms.test.ts -->

- **Source:** the French version of Directive (EU) 2022/2555 on EUR-Lex,
  `https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32022L2555`,
  retrieved 2026-10-29 with headless Chromium (a plain fetch returned an empty
  page).
- **Legislative status re-read the same day** on the Assemblée nationale's
  dossier DLR5L17N50731. Its last step is the special committee's text of
  2025-09-10. There has been no plenary vote and no promulgation.
- **Consequence:** France has no transposition, so the ANSSI incident form
  follows the directive, and must use the directive's French terms.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The notion is "incident important" | art. 23, par. 1 | "tout incident ayant un impact important sur leur fourniture des services visés au paragraphe 3 (ci-après dénommé «incident important»)" | ✅ |
| 24 h, from awareness: "alerte précoce" | art. 23, par. 4, point a) | "sans retard injustifié et en tout état de cause dans les 24 heures après avoir eu connaissance de l’incident important, une alerte précoce" | ✅ |
| 72 h, from awareness: "notification d'incident" | art. 23, par. 4, point b) | "sans retard injustifié et en tout état de cause dans les 72 heures après avoir eu connaissance de l’incident important, une notification d’incident qui, le cas échéant, met à jour les informations visées au point a) et fournit une évaluation initiale de l’incident important, y compris de sa gravité et de son impact, ainsi que des indicateurs de compromission, lorsqu’ils sont disponibles" | ✅ |
| On request: "rapport intermédiaire" | art. 23, par. 4, point c) | "à la demande d’un CSIRT ou, selon le cas, de l’autorité compétente, un rapport intermédiaire sur les mises à jour pertinentes de la situation" | ✅ |
| One month from the notification: "rapport final" | art. 23, par. 4, point d) | "un rapport final au plus tard un mois après la présentation de la notification d’incident visée au point b)" | ✅ |
| Still running: "rapport d'avancement" | art. 23, par. 4, point e) | "en cas d’incident en cours au moment de la présentation du rapport final visé au point d), les États membres veillent à ce que les entités concernées fournissent à ce moment-là un rapport d’avancement puis un rapport final dans un délai d’un mois à compter du traitement de l’incident." | ✅ |

### What was wrong until 2026-10-29

The ANSSI form (`apps/doc-gen/src/templates/incident-anssi.ts`) headed its
three stages "Alerte préliminaire d'incident significatif", "Notification
d'incident significatif" and "Rapport final d'incident significatif". The
note under the early warning ran the 72 hours "à compter de la détection".
The cover read "NIS2 Art. 23 — Alerte préliminaire ANSSI" over an English
"ANSSI Incident Report".

### What it says now

- **Stage names:** "Alerte précoce d'incident important", "Notification
  d'incident important" and "Rapport final d'incident important".
- **Clocks:** both run from awareness. The form prints that instant under its
  own label, from the `becameAwareAt` core-api sends.
- **Final report:** its contents and the progress report of point e) are
  stated in the directive's words.
- **Cover:** "Incident important (article 23 de la directive (UE) 2022/2555)".

The Italian rendering of the French regime on the ReCyF dashboard ("un
preallarme") is the directive's Italian wording, which is right for France,
and is left as it is.

## Public administration in the bill, read in the committee's text (2026-11-05)

<!-- meta: theme=scoping; type=law-misread; date=2026-11-05; surfaces=data,ui,marketing; guard=packages/regulatory-data/test/public-admin-fr-follows-the-bill.test.ts -->

- **Source read:** Assemblée nationale, texte de la commission spéciale n° 1779,
  registered on 10 September 2025,
  https://www.assemblee-nationale.fr/dyn/17/textes/l17b1779_texte-adopte-commission.pdf
  (`pdftotext -layout`), retrieved 2026-11-05, arts. 8 to 10. The Sénat's text
  n° 78 was read the same day for the differences.
- **Status:** the bill is not adopted, and every row is the committee's text. It
  can change in plenary. Nothing here is law.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Essential: régions, départements, communes above 30 000 inhabitants | art. 8, 7°, b) | "b) Les régions, les départements, les communes d’une population supérieure à 30 000 habitants, ainsi que leurs établissements publics administratifs dont les activités s’inscrivent dans un des secteurs d’activité hautement critiques ou critiques ;" | ✅ |
| Essential: the three larger groupings | art. 8, 7°, e) | "e) Les communautés urbaines, les communautés d’agglomération et les métropoles ainsi que leurs établissements publics administratifs dont les activités s’inscrivent dans un des secteurs d’activité hautement critiques ou critiques ;" | ✅ |
| Essential: public hospitals, added by the committee | art. 8, 7°, g bis) | "g) bis (nouveau) Les établissements publics de santé au sens de l’article L. 6141-1 du code de la santé publique ;" | ✅ |
| Essential: social and medico-social establishments, added by the committee | art. 8, 7°, g ter) | "g) ter (nouveau) Les établissements et services sociaux et médico-sociaux au sens de l’article L. 312-1 du code de l’action sociale et des familles ;" | ✅ |
| Essential: a research establishment, if designated | art. 8, 10° | "10° Les établissements d’enseignement menant des activités de recherche, désignés par arrêté du Premier ministre dans des conditions précisées par décret en Conseil d’État, qui remplissent l’un des critères mentionnés à l’article 10 de la présente loi." | ✅ |
| Article 9 applies to what is not essential | art. 9, opening words | "Sont des entités importantes, lorsqu’ils ne sont pas des entités essentielles :" | ✅ |
| Important: communautés de communes | art. 9, 4° | "4° Les communautés de communes et leurs établissements publics administratifs dont les activités s’inscrivent dans un des secteurs d’activité hautement critiques ou critiques ;" | ✅ |
| Important: research establishments, with an exemption by arrêté | art. 9, 5° | "5° Les établissements d’enseignement menant des activités de recherche. Le Premier ministre désigne par arrêté les établissements qui, compte tenu du faible impact économique et social de leur activité, ne sont pas soumis à la présente loi, dans des conditions précisées par décret en Conseil d’État ;" | ✅ |
| Public hospitals are listed in article 9 as well | art. 9, 6° bis | "6° bis (nouveau) Les établissements publics de santé au sens de l’article L. 6141-1 du code de la santé publique ;" | ✅ |
| Designation at any size | art. 10, I | "le Premier ministre, après avis des ministres compétents pour les secteurs d’activité mentionnés à l’article 7, peut désigner par arrêté comme entité essentielle ou comme entité importante une entité exerçant une activité relevant d’un secteur d’activité hautement critique ou critique, quelle que soit sa taille" | ✅ |

The threshold is in the bill, at 30 000 inhabitants. It is not left to a decree,
and pages saying it was unknown were wrong about the text. A commune of 30 000
inhabitants or fewer appears in neither article; art. 10 can still reach it.

**Reading, not text.** Art. 8 lists public hospitals with no condition, and art. 9
lists them too, for those that are not essential. Read together, the row of art. 9
has nothing left to catch. We class a public hospital as essential on art. 8 and
keep this open until the plenary text.

**The Sénat's text differs on two points.** Its art. 8, 7°, e) keeps only the
communautés d'agglomération "comprenant au moins une commune de plus de 30 000
habitants", and its art. 9, 4° takes the others. It has no g bis), g ter), 6° bis or
6° ter.

**What the configuration said, in five languages:**

| It said | The committee's text says |
|---|---|
| Communes above a threshold "set by décret", which "may differ by service type" | More than 30 000 inhabitants, written in art. 8, 7°, b) |
| A hospital is essential by Annex I and its size | Art. 8, 7°, g bis) names it, with no size |
| A university comes in by the research and education classification, or the public-administration extension | Important under art. 9, 5°, essential if designated under art. 8, 10° |
| "~34 800 communes", 101 départements, 18 régions, "~70 public universities + ~100 grandes écoles" | No official count was read. Removed |
| The Cour des comptes, the CRTC and the IGAS inspect NIS 2 evidence | Nothing read says so. Removed |

The class page, the French fiche and the quick diagnostic said the threshold
depended on the promulgated text, and the diagnostic called local bodies important.
Each now gives the committee's text as what it is.


## PJL Résilience: public sitting of 9 and 10 November 2026, vote on the whole bill announced for 17 November (read 2026-11-14)

<!-- meta: theme=statute; type=reference,status-error; date=2026-11-14; surfaces=marketing,data,ui; guard=apps/web/test/country-france-fiche.test.ts -->

- **Sources read on 2026-11-14 (02:27 UTC):**
  - the legislative file of the Assemblée nationale,
    https://www.assemblee-nationale.fr/dyn/17/dossiers/DLR5L17N50731 ;
  - the document it links under "Texte résultant des délibérations de
    l'Assemblée nationale",
    https://www.assemblee-nationale.fr/dyn/17/montage/seance/l17b1779_montage-seance.pdf
    (76 pages, Direction de la séance, Division des lois, dated "10 novembre
    2026").
- **Authority of the second document:** it says of itself "Le présent document
  est établi à titre provisoire. Seule la « petite loi », publiée
  ultérieurement, a valeur de texte authentique." It is the source of the DATE
  of the vote and of the state of the text after the sitting. It is not an
  adopted text.

### What the two documents show

| Date | Stage | Verbatim |
|---|---|---|
| 2026-11-09 | Public sitting at the Assemblée nationale | "Discussion en séance publique", "Lundi 9 novembre 2026" (legislative file) |
| 2026-11-10 | End of the examination of the articles | "Texte résultant des délibérations de l'Assemblée nationale à l'issue de la séance du 10 novembre 2026" |
| 2026-11-17 | Vote on the whole bill, announced | "(Le vote sur l'ensemble du projet de loi aura lieu le mardi 17 novembre 2026)" |
| — | No text adopted by the Assemblée nationale on the file, no commission mixte paritaire, no promulgation | |

The text of the sitting carries articles marked "(nouveau)" and margin notes
naming the amendments adopted: it is not the text the Sénat adopted on 12 March
2025.

### What the text of the sitting says on the facts the product states

| Fact | Where | Verbatim |
|---|---|---|
| State administrations, regions, departments and communes above 30,000 inhabitants are essential entities | art. 8, 7°, a) and b) | "7° Les administrations suivantes : a) Les administrations de l'État et leurs établissements publics administratifs, à l'exception des administrations de l'État qui exercent leurs activités dans les domaines de la sécurité publique, de la défense, de la sécurité nationale, de la répression pénale et des missions diplomatiques et consulaires françaises […] b) Les régions, les départements et les communes d'une population supérieure à 30 000 habitants ainsi que leurs établissements publics administratifs dont les activités s'inscrivent dans un des secteurs d'activité hautement critiques ou critiques ;" |
| Fine on an essential entity | art. 37 | "une amende administrative dont le montant, proportionné à la gravité du manquement, ne peut excéder dix millions d'euros ou 2 % du chiffre d'affaires annuel mondial, hors taxes, de l'exercice précédent de l'entreprise à laquelle la personne concernée appartient, le montant le plus élevé étant retenu ;" |
| Fine on an important entity | art. 37 | "ne peut excéder sept millions d'euros ou 1,4 % du chiffre d'affaires annuel mondial total, hors taxes, de l'exercice précédent de l'entreprise à laquelle la personne concernée appartient, le montant le plus élevé étant retenu ;" |

The three hold as in the committee's text the product cited. One wording
differs: point b) reads "les régions, les départements et les communes d'une
population supérieure à 30 000 habitants" where the committee's text had a
comma after "départements" (that text was fetched again and compared on
2026-11-14; the document of the sitting carries no margin note on the point).
The product said of régions and départements "with no population condition",
a reading of the comma. Its sentence now quotes the point as the text of the
sitting writes it, in the five languages, and reads nothing into it. The
administrations
of the State and the local authorities are excepted from both fines ("à
l'exception des administrations de l'État et de ses établissements publics
administratifs, des collectivités territoriales, de leurs groupements et de
leurs établissements publics administratifs").

### One class the sitting changed: public health establishments

In the committee's text, public health establishments "au sens de l'article
L. 6141-1 du code de la santé publique" stood in art. 8, 7°, g bis) (essential)
and again in art. 9, 6° bis) (important when not essential), with no size test.
The section of 2026-11-05 above classed every public hospital essential on
art. 8 and kept the point open "until the plenary text". The sitting closes it:
both articles now carry a size test.

| Class | Where | Verbatim |
|---|---|---|
| Essential above a size threshold | art. 8, 7°, g bis) | "g bis) (nouveau) Les établissements publics de santé ainsi que les établissements et services sociaux et médico-sociaux publics délivrant des prestations de soins qui emploient au moins 250 personnes ou dont les produits d'exploitation excèdent 50 millions d'euros et le total du bilan annuel excède 43 millions d'euros ;" (margin: amendment n° 191 and identical) |
| Important below it | art. 9, 6° bis) | "6° bis (nouveau) Les établissements publics de santé ainsi que les établissements et services sociaux et médico-sociaux publics délivrant des prestations de soins qui emploient au moins 50 personnes ou dont les produits d'exploitation et le total du bilan annuel excèdent chacun 10 millions d'euros ;" (margin: amendment n° 192 and identical) |
| Private non-profit health establishments, essential above the same threshold | art. 8, 11° | "11° (nouveau) Les établissements de santé privés d'intérêt collectif ainsi que les établissements et services sociaux et médico-sociaux gérés par des organismes de droit privé à but non lucratif et délivrant des prestations de soins qui emploient au moins 250 personnes ou dont les produits d'exploitation excèdent 50 millions d'euros et le total du bilan annuel excède 43 millions d'euros." (margin: amendment n° 191 and identical) |
| Private non-profit health establishments, important on the same test | art. 9, 6° ter) | "6° ter (nouveau) Les établissements de santé privés d'intérêt collectif ainsi que les établissements et services sociaux et médico-sociaux gérés par des organismes de droit privé à but non lucratif qui délivrent des prestations de soins et qui emploient au moins 50 personnes ou dont les produits d'exploitation et le total du bilan annuel excèdent chacun 10 millions d'euros ;" |

**Where the change comes from, read the same day.** Amendments n° 191 (art. 8,
https://www.assemblee-nationale.fr/dyn/17/amendements/1779/AN/191) and n° 192
(art. 9, https://www.assemblee-nationale.fr/dyn/17/amendements/1779/AN/192),
each shown on its page as "Examiné par : Assemblée nationale (séance publique)
Adopté (lundi 9 novembre 2026)". N° 191 replaces the words "au sens de l'article
L. 6141-1 du code de la santé publique" at the end of g bis) with the size
test, deletes g ter) and adds the 11°; n° 192 does the same in art. 9, 6° bis)
and 6° ter).

**How the sentence reads.** In "Les établissements publics de santé ainsi que
les établissements et services sociaux et médico-sociaux publics délivrant des
prestations de soins qui emploient au moins 250 personnes", the size clause
could be taken to qualify the last noun only. The stated purpose of the
amendment settles it: "Ce secteur est soumis aux critères de taille pour
déterminer si l'entité est régulée, et si elle est essentielle ou importante aux
termes du a) du 1. et du 2. de l'article 3 de la directive", and the amendment
"utilise la notion de produits d'exploitation en lieu et place de celle de
chiffre d'affaires", because a public health establishment has no turnover. The
size test applies to the public health establishments themselves. A reading,
then, backed by the author's stated purpose, of a text that is not adopted.

`PUBLIC_ADMIN_FR` (the list of French public bodies an organisation picks its
type from) classed a public hospital essential whatever its size, on the
committee's text. The entry `fr-centre-hospitalier` is now
`threshold_dependent`, its description gives both thresholds in five languages
as what the bill provides, with "nothing applies before the law is
promulgated", and the regime note says hospitals are essential above a
threshold only. No code reads that class to tell an organisation what it is:
the form shows the note, the description and the legal basis. The other classes
of that block (communes, régions and départements, universities) read the same
in both texts and keep their wording. Art. 8, 11° and art. 9, 6° ter) concern
private non-profit establishments, which are not public bodies: the list has no
entry for them, and this reading did not test how the general scope check
classes them.

**Seen and not used.** Art. 8, 6° of the text of the sitting reads "Les
fournisseurs de services de système de noms de domaine et les éditeurs de
logiciels", with a margin note naming amendment n° 135 and identical ones. No
surface of the product states it. The text is provisional: read the adopted
text before stating it anywhere.

### What the product said, and what it says now

Until 2026-11-14 the French fiche, `/fr/faq`,
`/fr/entites-essentielles-importantes`, the English page for France, the
tracker row, the transposition entry and the national requirements panel said
that nothing had happened at the Assemblée nationale since the committee's text
of 10 September 2025: "aucune séance publique n'a eu lieu depuis", "has been
stalled at the Assemblee nationale", "AUCUN vote en première lecture à
l'Assemblée à ce jour (état vérifié le 28 octobre 2026)". That was what the
file showed on 28 October, and it stopped being so on 9 November. Nothing said
it had gone stale: the fiche printed "Dernière vérification : 2026-06-01 ·
prochaine re-vérification prévue après 2026-09-01" (audit of 2026-11-13,
finding M3).

They now say: examined in public sitting on 9 and 10 November 2026, vote on the
whole bill on Tuesday 17 November 2026, neither adopted nor promulgated, no
promulgation date. The stage of the tracker row stays `draft`.

### Also read the same day, unchanged

- ANSSI, MesServicesCyber, the NIS 2 space
  (https://messervices.cyber.gouv.fr/nis2): pre-registration is offered
  ("Pré-enregistrer mon entité", "Accédez dès à présent au service de
  pré-enregistrement en ligne"); the ReCyF is "une version de travail du
  Référentiel Cyber France (ReCyF) qui a pour vocation de devenir le socle de
  la réglementation cyber française", and the file offered is still
  `20260317_NIS_V2_ReCyF_v2.5.pdf`.
- Not read that day: cyber.gouv.fr and vie-publique.fr, which refuse an
  automated reading. Their dates on the fiche are unchanged.

### Due again

After the vote of 17 November 2026: the fiche carries `reverifyAfter:
2026-11-17`. Read the legislative file again for the text adopted and for what
follows it. `apps/ai-service/src/lib/remediation-prompt.ts` says the bill "has
had no first-reading vote in the Assemblée nationale": true until that vote.

## Defect: the French native course taught the ReCyF as obligations in force and sent the learner to a « transposition nationale en vigueur » (fixed 2026-11-16)

<!-- meta: theme=statute,framework,incident,governance; type=status-error,overclaim,law-misread,scope-error,surface-inconsistency,reference; date=2026-11-16; surfaces=marketing,data,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

- **Why:** of the national courses, two had no reading on record (eu.md,
  correction of 2026-11-16). The Spanish one is not in the catalogue. The
  French one, `marketing/training/foundations-recyf`, is: four modules,
  published, served to French organisations. It was read on 2026-11-16, every
  line of its slides and quizzes.
- **Sources read on 2026-11-16, each now on file under
  `docs/research/eur-lex/`:**
  - the text the Sénat adopted on 12 March 2025, n° 78,
    https://www.senat.fr/leg/tas24-078.pdf (sha256
    `79cae53a6fe3608148aee2d4a81bb4ee76cac37d63f297bde9d8982420b46bf1`,
    `pdftotext -layout`): articles 14 to 17 read in full;
    `fr-pjl-resilience-senat-tas24-078.txt`;
  - the text of the Assemblée nationale's sitting of 10 November 2026,
    https://www.assemblee-nationale.fr/dyn/17/montage/seance/l17b1779_montage-seance.pdf
    (sha256 `1a78db992685999a6b120e07c201d7b8160c71bea4ff08c20aec6169f3fa608f`,
    76 pages), which says of itself "Seule la « petite loi », publiée
    ultérieurement, a valeur de texte authentique": articles 14, 15 and 17
    compared with the Sénat's, sentence by sentence;
    `fr-pjl-resilience-an-seance-2026-11-10.txt`;
  - the ANSSI's page, https://messervices.cyber.gouv.fr/nis2, fetched at
    12:51 UTC (sha256 of the HTML
    `6031427b0f6c72bcea75db014024ad048cf3e8be7f3cf422145a6e74e5957e29`); its
    visible text and its links to the référentiel are stored as
    `fr-anssi-messervicescyber-nis2-2026-11-16.txt`.
- **Also read:** the directive's French version (`nis2-fr.txt`, Articles 20,
  21 and 23) and the ReCyF v2.5 as `recyf.yaml` mirrors it (152 measures).
  The PDF of the référentiel is not on file.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The ANSSI publishes the ReCyF as a working version | the ANSSI's page | "l'ANSSI a décidé de rendre publique une version de travail du Référentiel Cyber France (ReCyF) qui a pour vocation de devenir le socle de la réglementation cyber française" | ✅ |
| Its version and date | the link the page offers | "/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf" | ✅ |
| A decree sets the objectives and the conditions for drafting the référentiel | art. 14, both texts | "Un décret en Conseil d'État fixe les objectifs auxquels doivent se conformer les personnes mentionnées au premier alinéa"; "d'élaboration, de modification et de publication d'un référentiel d'exigences techniques et organisationnelles" | ✅ |
| The référentiel is one way of showing conformity | art. 15, both texts | "tout autre référentiel reconnu comme équivalent par l'autorité nationale de sécurité des systèmes d'information peuvent s'en prévaloir" | ✅ |
| Whoever follows none must demonstrate | art. 15, both texts | "Dans le cas contraire, ces personnes sont tenues de démontrer que les mesures qu'elles mettent en œuvre permettent de se conformer à ces objectifs." | ✅ |
| The management body approves and supervises; its members and the persons exposed to risks are trained | art. 14, 1° | Sénat: "1° Prévoir que les organes de direction approuvent et supervisent les mesures de pilotage de la sécurité des réseaux et systèmes d'information, leurs membres ainsi que les personnes exposées aux risques devant être formés à la cybersécurité". Assemblée: "Les membres de ces organes ainsi que les personnes exposées aux risques doivent être formés à la cybersécurité en fonction de leur degré d'exposition au risque et aux enjeux de souveraineté numérique" | ✅ |
| Incidents are notified to the ANSSI, under that name | art. 17, both texts | "notifient sans retard injustifié à l'autorité nationale de sécurité des systèmes d'information tout incident ayant un impact important sur la fourniture de leurs services" | ✅ |
| The bill names the first two stages differently from the directive | art. 17, both texts | "une notification initiale" (24 hours), "une notification intermédiaire" (72 hours); Sénat: "Au plus tard un mois après la notification intermédiaire mentionnée au b, un rapport final, sous réserve que l'incident soit traité" | ✅ |
| The bill is still moving | arts. 14, 15, 17, Assemblée | a new "Article 14 bis (nouveau)"; a label under which entities "sont présumées conformes à ces mêmes objectifs jusqu'à preuve du contraire"; "pertes financières significatives pour la personne concernée" | ✅ read, not taught |

The facts of the sections above still hold and are not repeated: no act is
promulgated, the vote on the whole bill is announced for 17 November 2026,
objectives 16 to 20 of the référentiel are for essential entities only.

### What the course said, and what it says now

The counts are lines of the eight slides and quizzes before the change, on
the guard's patterns. A line can count under several.

| The course said | Lines | The texts | Now |
|---|---|---|---|
| "il fixe un socle de mesures que les entités essentielles et importantes doivent mettre en œuvre, sous le contrôle de l'ANSSI"; four "familles d'obligations"; a wrong quiz answer "Un cadre volontaire, comparable à l'ISO 27001, sans portée réglementaire." | 9 | No act is promulgated; the ANSSI calls it a working version; art. 15 makes it one way of showing conformity | "une version de travail : au 16 novembre 2026, cette loi n'est pas promulguée"; a callout "Un moyen de démontrer, pas le seul" with the words of art. 15 |
| "Le cadre réglementaire national précise le périmètre et les délais ; reportez-vous à sa version en vigueur"; "Les **délais légaux précis** (en heures et en jours) sont fixés par la transposition nationale en vigueur" | 4 | There is none | The stages and deadlines of Article 23(4) of the directive, then: the French act is not promulgated, and the bill has the same deadlines |
| "Un incident est significatif, par exemple, lorsqu'il :"; "**Alerte initiale**" | 11 and 6 | The directive's French version: « incident important », « alerte précoce », « notification d'incident »; the bill: « notification initiale », « notification intermédiaire » | The directive's words in the table, the bill's two names in the callout |
| "domaine 12", "domaines → sous-domaines → mesures" | 46 | The référentiel has twenty « objectifs » | « objectif », « section », « mesure », with the titles of `recyf.yaml` |
| "ReCyF est piloté par le risque, pas par une liste figée"; objective 16 in the first family of every entity; 16.2 to 16.4, 20.2, 8.4 and 12.7 cited with no mark | 10 citations | Objectives 16 to 20 and the measures marked « EE » are for essential entities only | "Un socle de mesures pour tous, une approche par les risques pour les entités essentielles"; each such measure says « EE » on its line |
| "Une responsabilité qui ne se délègue pas"; "la direction doit pouvoir démontrer qu'elle a défini les rôles, validé la PSSI et suivi l'application des mesures"; "preuve utile en cas de contrôle de l'ANSSI" | 10 | No text on file says so; the duty to demonstrate is that of art. 15 | What art. 14, 1° of the bill says of the management body; the training record is "ce cours recommande" |
| "Le point de contact est l'ANSSI (CERT-FR)"; the ANSSI "anime le CERT-FR" | 11 | No text on file gives the CERT-FR a role | « l'autorité nationale de sécurité des systèmes d'information », the ANSSI (art. 17) |
| "Lorsqu'une mesure n'est pas applicable pour des raisons techniques justifiées, des **mesures compensatoires** documentées sont attendues (par ex. 8.4)" | (module 3) | 8.4 is one measure, of essential entities: a compensation when multi-factor authentication is not in place for remote access | That, and no general rule |

The scope slide of module 1 now carries the sector, size and criticality
lines of the French Foundations 1, which are the directive's, and says that
the French list of entities will be the law's.

The four catalogue descriptions
(`apps/core-api/scripts/seed-foundations-native-course.ts`) promised "ce que
ReCyF attend concrètement", "les preuves attendues" and incidents "selon le
ReCyF et l'ANSSI / CERT-FR". They now list what the modules contain.

The course keeps the rule of the national courses: it does not name the
directive by its number or acronym (`apps/web/test/training-native-courses.test.ts`).
It says "la directive" where no French act exists to cite.

### The guard

`apps/web/test/training-follows-the-texts.test.ts`, ten tests: seven rules on
the sentences above; one test that reads the tracker's stage for France, the
two texts of the bill, the ANSSI's page and the directive, and requires in
both texts of the bill every passage the course quotes from it; one that
reads `recyf.yaml` and requires every measure the course cites to exist and,
when it is for essential entities only, to say so on the line. With the
previous text of the nine files, 9 of the 469 tests fail.

The day the tracker moves France out of `draft`, the second test fails: the
course is then rewritten on the promulgated act.

### What is left

- The vote of 17 November 2026 and what follows it. Article numbers are those
  of the two texts read; the act may renumber them.
- The titles of the objectives and measures are those of `recyf.yaml`. The
  PDF of the ReCyF v2.5 was not put on file and not compared for this change.
- The Spanish ENS course (`foundations-ens`), not in the catalogue, has no
  reading against the Spanish texts.



## 2026-11-17: the tiers and the supervision of the French pages, read against art. 9 and 29 of the text of the sitting of 10 November 2026

<!-- meta: theme=scoping,sanctions; type=scope-error,law-misread,surface-inconsistency; date=2026-11-17; surfaces=ui,marketing; guard=apps/web/test/fr-bill-scope-sentences.test.ts,apps/web/test/fr-supervision-follows-the-bill.test.ts -->

The French fiche (`apps/web/src/lib/countries/france.ts`, its two tiers),
`/fr/faq` (« Suis-je une entité essentielle ou importante ? ») and
`/fr/entites-essentielles-importantes` (the answer « Quelle est la différence
entre entité essentielle et entité importante ? » and the two cards) were read
on 2026-11-17 against the text of the sitting of 10 November 2026
(`docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt`), the text
the Assemblée nationale voted on. In the quotes below, the private-use glyphs
the PDF's text carries before some items and the document's margin notes
(« Commenté [...] ») are left out.

### An Annex II sector made an entity important with no size

The tier of important entities said « entités des secteurs de l'annexe II »,
with the size of Annex I in the same sentence and none for Annex II, on the
fiche, in both answers and on the card.

| Fact | Where | Verbatim |
|---|---|---|
| Important, when not essential: the companies of a highly critical or critical sector from 50 persons, or more than €10M of turnover and of balance sheet | art. 9, opening words and 1° | "Sont des entités importantes, lorsqu’ils ne sont pas des entités essentielles :" / "1° Les entreprises, [...] qui relèvent d’un type d’entités appartenant à un des secteurs d’activité hautement critiques ou critiques et qui emploient au moins 50 personnes ou dont le chiffre d’affaires et le total du bilan annuel excèdent chacun 10 millions d’euros ;" |

The four sentences now say « moyennes ou grandes » for Annex II. The guard
(`fr-bill-scope-sentences.test.ts`) reads art. 9, 1° in the archived text, then
every sentence of the three surfaces about the entities of an annex: the size
must be there. The base version of each file fails it, and so does the card
alone. The French diagnostic (`fr-config.ts`) used the same formula in two
lines, with verdicts that were right (one line is reached only for a large
company, the other only for a medium one); that lane made both precise in
#1258.

### The supervision of the two classes

The fiche gave essential entities « une supervision a priori par l'ANSSI »
and important ones « Supervision a posteriori »; the two pages said the same,
and the card of important entities added « (sur incident ou signalement) ».

| Fact | Where | Verbatim |
|---|---|---|
| The forms of the control | art. 29, 1°, 2° and 3° | "1° Des inspections sur place et des contrôles à distance ; 2° Des audits de sécurité réguliers et ciblés réalisés par l’autorité nationale de sécurité des systèmes d’information ;" / "3° Des scans de sécurité ;" |
| Audits by a qualified provider the entity chooses, or tests by a body the ANSSI designates | art. 29, 2° bis (amdts n° 233 and 246) | "2° bis Des audits de sécurité réguliers et ciblés réalisés par un prestataire de service qualifié par l’autorité nationale de sécurité des systèmes d’information que la personne contrôlée choisit ou des essais et des analyses réalisés par un organisme indépendant désigné par cette autorité ;" |
| The limit for important entities | art. 29, paragraph after 5° | "À l’égard des entités importantes, les mesures mentionnées aux 1° à 4° du présent article ne sont mises en œuvre que lorsque l’autorité nationale de sécurité des systèmes d’information dispose d’éléments de preuve, d’indications ou d’informations selon lesquels l’entité ne respecte pas les obligations qui lui incombent en application du présent titre. Les audits de sécurité mentionnés aux 2° et 2° bis réalisés à leur égard sont des audits ciblés." |
| An audit on a significant incident, outside that limit | art. 29, 5° (amdts n° 233 and 246) | "5° (nouveau) Des audits réalisés par un prestataire de service qualifié par l’autorité nationale de sécurité des systèmes d’information, que la personne contrôlée choisit, en cas d’incident important ou de violation des obligations mentionnées au même article 26." |
| Who pays for it | art. 29, last paragraph | "Le coût des mesures mentionnées aux 1°, 2°, 3° et 4° est à la charge de l’autorité nationale de sécurité des systèmes d’information. Celui des mesures mentionnées aux 2° bis et 5° est à la charge de la personne contrôlée sauf, lorsque les circonstances l’exigent, si l’autorité nationale de sécurité des systèmes d’information en décide autrement." |
| The words the pages gave the text | full-text search of the archived text | none of « a priori », « a posteriori », « ex ante », « ex post »: 0 occurrences each; the chapter is « De la supervision ». The directive's French text (`nis2-fr.txt`) has « ex ante » 3 times and « ex post » 8 times, recital 122 among them: "les entités essentielles devraient être soumises à un régime de supervision à part entière, ex ante et ex post, tandis que les entités importantes devraient pour leur part être soumises à un régime de supervision léger, uniquement ex post" |

So an important entity is inspected, audited or scanned only on evidence,
indications or information of a breach; on a significant incident, the
control can also take the form of an audit by a qualified provider it
chooses, as a rule at its own cost. The limit names 1° to 4°, which takes in
2° bis: the next sentence makes the audits of 2° and 2° bis on important
entities targeted ones. The ANSSI bears the cost of 1° to 4°; the controlled
person bears that of 2° bis and 5°, unless the ANSSI decides otherwise. The
pages' « a priori » and « a posteriori » paraphrased the directive's « ex ante »
and « ex post »; the bill takes neither. The directive's Article 33(1) names no
incident (`eu.md`, section « Defect: the document prompt tied the supervisory
regime to the sector's annex »); the bill's 5° does, and its limit names 1° to
4° only. The text is a bill and may change.

| Surface | Said | Says now |
|---|---|---|
| fiche, essential entities | « Soumises à une supervision a priori par l'ANSSI. » | « L'ANSSI peut les inspecter sur place ou à distance, les auditer de manière régulière et ciblée et procéder à des scans de sécurité (art. 29 du projet). » |
| fiche, important entities | « Supervision a posteriori. » | « Inspections, audits et scans de l'ANSSI seulement au vu d'éléments de preuve, d'indications ou d'informations d'un manquement ; un incident important peut aussi donner lieu à un audit par un prestataire qualifié que l'entité choisit (art. 29 du projet). » |
| `/fr/faq`, `/fr/entites-essentielles-importantes` (answer and both cards) | « supervision a priori », « supervision a posteriori », « (sur incident ou signalement) » | the same two statements, in each page's own sentence |

The guard (`fr-supervision-follows-the-bill.test.ts`) reads art. 29 in the
archived text, then the fiche and every page under `/fr`: no class is given a
control « a priori » or « a posteriori », no « sur incident ou signalement »,
and the condition of important entities is on the fiche, in both answers and
on the card. Mutation run: the base version of each of the three files, the
card alone, and a fiche that drops 5° for « après un incident » are caught; a
sentence that says « a priori » about something other than supervision passes.

The French diagnostic (`fr-config.ts`) says « supervision a priori » and
« supervision a posteriori » in six lines; it is another lane's file and was
flagged to it the same day.

## PJL Résilience: adopted by the Assemblée nationale at first reading on 17 November 2026 (read 2026-11-17)

<!-- meta: theme=statute,scoping; type=reference,status-error; date=2026-11-17; surfaces=marketing,data,ui; guard=apps/web/test/country-france-fiche.test.ts -->

- **Sources read on 2026-11-17 (16:40 UTC):**
  - the public vote on the whole bill, https://www.assemblee-nationale.fr/dyn/17/scrutins/9916 ;
  - the legislative file, https://www.assemblee-nationale.fr/dyn/17/dossiers/DLR5L17N50731 ;
  - art. 45 of the Constitution, on the Conseil constitutionnel's site
    (https://www.conseil-constitutionnel.fr/le-bloc-de-constitutionnalite/texte-integral-de-la-constitution-du-4-octobre-1958-en-vigueur).

### What they show

| Fact | Where | Verbatim or count |
|---|---|---|
| The vote | scrutin public n° 9916, première séance du mardi 17 novembre 2026 | "Scrutin public n°9916 sur l'ensemble du projet de loi relatif à la résilience des infrastructures critiques et au renforcement de la cybersécurité (première lecture)." |
| For, against, abstentions | the same page | 464 for, 64 against, 16 abstentions; 544 voting, 528 votes cast, absolute majority 265: "L'Assemblée nationale a adopté" |
| The accelerated procedure | legislative file | "Le Gouvernement a engagé la procédure accélérée sur ce texte le mardi 15 octobre 2024" |
| What follows, with that procedure | Constitution, art. 45, al. 2 | "si le Gouvernement a décidé d'engager la procédure accélérée sans que les Conférences des présidents s'y soient conjointement opposées, après une seule lecture par chacune d'entre elles, le Premier ministre [...] [a] la faculté de provoquer la réunion d'une commission mixte paritaire chargée de proposer un texte sur les dispositions restant en discussion." |
| What the file shows next | legislative file | the steps listed end with the first reading at the Assemblée nationale; no commission mixte paritaire is listed yet (read at 16:40 UTC on the day of the vote) |
| Software publishers, essential with no size test | art. 8, 6°, text of the sitting of 10 November 2026 | "6° Les fournisseurs de services de système de noms de domaine et les éditeurs de logiciels ;" (the margin note: "amdts n° 135 et id. (n° 188, n° 197, n° 213 et n° 311)") |
| The same item in the Sénat's text | art. 8, 6°, T.A. n° 78 of 12 March 2025 | "6° Les fournisseurs de services de système de noms de domaine ;" |

The vote bore on the text resulting from the sitting of 10 November 2026
(section above), which carries articles marked "(nouveau)" and the amendments
adopted: the two assemblies have adopted different texts. Nothing is final, no
promulgation date can be given, and the "petite loi" of the Assemblée is the
authentic text of what it adopted once published.

Art. 8, 6° is the one place the text names software publishers. The text
defines no "éditeur de logiciels" (art. 1 has no such entry), and no later
article narrows 6°: the only cross-reference to art. 8 by number is to its
4°, for the 24-hour notification of qualified trust service providers. Read
as it stands, a software publisher of any size would be an essential entity.
The directive names no software publishers: Annex I, point 8 lists nine
types of digital infrastructure and point 9 two of ICT service management;
Annex II, point 6 lists three digital providers (docs/legal-sources/eu.md,
rows "Sector 8", "Sector 9" and "Digital providers").
Whether it survives depends on the commission mixte paritaire.

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| French fiche: the dated step of 17 November | « Vote de l'Assemblée nationale sur l'ensemble du projet de loi Résilience, annoncé [...] » | « Adoption du projet de loi Résilience par l'Assemblée nationale en première lecture, dans une version différente de celle du Sénat. Ce vote n'est pas la promulgation. », sourced to the public vote |
| French fiche, /fr/faq, /fr/entites-essentielles-importantes: « La directive NIS 2 est-elle transposée en France ? » | « [...] vote sur l'ensemble du texte le mardi 17 novembre 2026. La loi n'est ni adoptée ni promulguée [...] » | adopted at first reading by the Assemblée, in a different version; not final; the two assemblies still have to decide on the provisions in dispute; no promulgation date |
| French fiche, public sector | « Le projet de loi n'est pas adopté : l'Assemblée nationale vote sur l'ensemble du texte le mardi 17 novembre 2026. » | « Le projet de loi n'est pas définitif : l'Assemblée nationale l'a adopté en première lecture le 17 novembre 2026, dans une version différente de celle du Sénat. », the quote of art. 8, 7° now named as the text the vote bore on |
| English page, tracker row | "is to vote on the whole bill on 17 November 2026" | adopted at first reading on 17 November 2026, in a different version; not final |
| Fiche dates | read 2026-11-14, due 2026-11-17 | read 2026-11-17, due 2026-12-01: the convening of a commission mixte paritaire first |
| French fiche (sector card), /fr/faq, /fr/entites-essentielles-importantes, English page | nothing on software publishers | one sentence: the text the Assemblée voted on lists software publishers among essential entities, with no size condition (art. 8, 6°); the Sénat's did not; the final text may differ |

The national requirements panel (`transposition-references.ts`) said the
Assemblée "votes on the whole bill on 17 November 2026" until #1264, deployed
the same day, which gives the vote and the stage that follows.

## Defect: the pages opened the ANSSI's procedure with a « mise en demeure » and gave the ban on directors to the ANSSI (found and fixed 2026-11-17)

<!-- meta: theme=sanctions,incident,scoping,framework; type=law-misread,fabrication,surface-inconsistency; date=2026-11-17; surfaces=ui,marketing; guard=apps/web/test/fr-enforcement-pages-follow-both-texts.test.ts -->

Read on 2026-11-17, in full where quoted, in both texts on file: the Sénat's
(T.A. n° 78 of 12 March 2025, `docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt`)
and the text of the sitting of 10 November 2026, which the Assemblée nationale
adopted on 17 November 2026 (`fr-pjl-resilience-an-seance-2026-11-10.txt`);
and the ANSSI's NIS 2 page on MesServicesCyber as archived on 2026-11-16
(`fr-anssi-messervicescyber-nis2-2026-11-16.txt`). The margin notes of the
Assemblée's document are left out of the quotes. The other lane found four
errors in the English page's enforcement note the same day; the French pages
carried the same « mise en demeure », and the sweep that followed found the
rest below.

### What the two texts say

| Fact | Where | Verbatim |
|---|---|---|
| After a control, the ANSSI's measures: a warning or one of four injunctions | art. 31, both texts | "1° Prononcer un avertissement à son encontre ;" / "2° Lui enjoindre de prendre les mesures nécessaires pour éviter un incident ou y remédier et d’en rendre compte dans un délai qu’elle détermine ;" / [...] / "5° Lui enjoindre de mettre en œuvre, dans un délai qu’elle détermine, les recommandations formulées à la suite d’un audit de sécurité." |
| The daily penalty | art. 31, both texts | "dont le montant ne peut excéder 5 000 euros par jour de retard" |
| Compliance in time ends the procedure | art. 33, both texts | "Lorsque la personne contrôlée fournit des éléments montrant qu’elle s’est mise en conformité avec la mesure d’exécution notifiée en application de l’article 31 dans le délai imparti, l’autorité nationale de sécurité des systèmes d’information constate qu’il n’y a pas lieu de poursuivre la procédure et en informe la personne contrôlée." |
| Otherwise, the commission des sanctions | art. 33, both texts | "Dans le cas contraire, l’autorité nationale de sécurité des systèmes d’information notifie à la personne contrôlée les griefs retenus à son encontre et saisit la commission des sanctions mentionnée à l’article L. 1332-15 du code de la défense." |
| « Mise en demeure », counted in each whole text (« mise », « met », « mettre », « mis ») | both texts | Sénat: 10, 8 in title I and 2 in art. 42, none in art. 31 to 37. Assemblée: 15, 8 in title I, 5 in art. 37 ter and 2 in art. 42. |
| The ban on directors: the commission, an essential entity, the Sénat's condition | art. 37 V, Sénat | "La commission des sanctions peut, en dernier recours, si le manquement persiste après que l’amende administrative prévue au I ou au II du présent article a été prononcée, interdire à toute personne physique exerçant les fonctions de dirigeant dans l’entité essentielle d’exercer des responsabilités dirigeantes dans cette entité, jusqu’à ce que l’entité essentielle ait remédié au manquement. Ces dispositions ne s’appliquent pas aux administrations." |
| The Assemblée's condition | art. 37 V, Assemblée | "La commission des sanctions peut, si les mesures d’exécution prévues aux articles 25 et 31 sont inefficaces, interdire à toute personne physique exerçant les fonctions de dirigeant dans l’entité essentielle d’exercer des responsabilités dirigeantes dans cette entité, jusqu’à ce que l’entité essentielle ait remédié au manquement. Le présent V ne s’applique pas aux administrations." |
| « Administrations » is the bill's word for the public bodies of art. 8, 7° | art. 8, 7°, both texts | "7° Les administrations suivantes :", then a) the State's administrations and b) to g) the regions, departments, communes and the other local bodies |
| Local authorities in breach: a remediation plan | art. 37 I, Assemblée only | "En cas de manquement aux obligations prévues au présent titre, la commission des sanctions enjoint à la collectivité territoriale concernée de mettre en place, en bénéficiant de l’expertise de l’autorité nationale de sécurité des systèmes d’information, un plan de remédiation dans un délai de trois mois à compter de la constatation du manquement." |
| A public body's head: the ANSSI's formal notice, then the Cour des comptes | art. 37 ter, Assemblée only | "elle met en demeure l’autorité dirigeante de l’organisme d’y remédier"; the new art. L. 131-14-1 of the code des juridictions financières |
| Incidents are notified to the ANSSI | art. 17, opening paragraph, both texts (numbered I in the Assemblée's text only) | "Les personnes mentionnées à l’article 14 notifient sans retard injustifié à l’autorité nationale de sécurité des systèmes d’information tout incident ayant un impact important sur la fourniture de leurs services." |
| The GDPR notification through the ANSSI | art. 17 V, Assemblée only | "La notification ainsi adressée est réputée effectuée à la Commission nationale de l’informatique et des libertés à la date de sa réception par l’autorité nationale de sécurité des systèmes d’information." |
| The 24 hours for the intermediate notification go to the providers of art. 8, 4° and art. 9, 3° | art. 17, b), both texts (II b) in the Assemblée's, whose art. 17 alone is divided into I to VI) | "Par dérogation, les entités mentionnées au 4° de l’article 8 et au 3° de l’article 9 procèdent à cette notification sans retard injustifié et au plus tard [dans les] vingt-quatre heures après avoir eu connaissance de l’incident important ayant un impact sur la fourniture de leurs services de confiance" ("dans les" in the Sénat's text only) |
| Which trust service providers | art. 8, 4°; art. 9, 3° | "4° Les prestataires de services de confiance qualifiés ;" / Sénat: "3° Les prestataires de services de confiance qui ne sont pas des entités essentielles ;", Assemblée: "Sont des entités importantes, lorsqu’ils ne sont pas des entités essentielles : [...] 3° Les prestataires de services de confiance ;" |
| A provider that is not qualified is essential when large | art. 7 I, 8°; art. 8, 1°; art. 7 III, both texts | "8° De l’infrastructure numérique ;" among the highly critical sectors; "1° Les entreprises relevant d’un type d’entités appartenant à un des secteurs d’activité hautement critiques qui emploient au moins 250 personnes ou dont le chiffre d’affaires annuel excède 50 millions d’euros et dont le total du bilan annuel excède 43 millions d’euros" (the Sénat's words; the Assemblée inserts the L. 1333-2 exception); a decree lists the types of entities of each sector (art. 7 III), and Annex I of the directive lists trust service providers under digital infrastructure. By the letter of art. 17, b), such a provider, named neither in art. 8, 4° nor in art. 9, 3°, keeps 72 hours, where Art. 23(4), second subparagraph, of the directive gives every trust service provider 24. |
| The sector condition is on the établissements publics administratifs | art. 8, 7° b) | Sénat: "b) Les régions, les départements, les communes d’une population supérieure à 30 000 habitants, leurs établissements publics administratifs dont les activités s’inscrivent dans un des secteurs d’activité hautement critiques ou critiques ;" Assemblée: "b) Les régions, les départements et les communes d’une population supérieure à 30 000 habitants ainsi que leurs établissements publics administratifs dont les activités s’inscrivent dans un des secteurs d’activité hautement critiques ou critiques ;" |
| Operators of vital importance | art. 8, 8° | Sénat: "8° Les opérateurs d’importance vitale en tant qu’ils exercent une activité qualifiée de service essentiel en application du second alinéa du 1° du I de l’article L. 1332-2 du code de la défense ;" the Assemblée adds "à l’exception des opérateurs d’importance vitale dont tout ou partie des activités sont soumises à autorisation au titre de l’article L. 1333-2 du code de la défense pour ces seules activités" |
| Their vital-importance information systems | art. 16 | Sénat: "Ces opérateurs mettent en œuvre sur leurs systèmes d’information d’importance vitale les exigences du référentiel mentionné à l’article 14 de la présente loi ainsi que les exigences spécifiques à ces systèmes d’information fixées par le Premier ministre." The Assemblée adds "ou tout autre référentiel reconnu comme équivalent par l’autorité nationale de sécurité des systèmes d’information" and says "définies" for "fixées". |
| The referential | art. 14, both texts | "Un décret en Conseil d’État fixe les objectifs auxquels doivent se conformer les personnes mentionnées au premier alinéa [...]" / "Ce décret détermine également les conditions d’élaboration, de modification et de publication d’un référentiel d’exigences techniques et organisationnelles [...]"; certified products: "Ce référentiel peut prescrire" (Sénat), "Il peut à cette fin prescrire" (Assemblée) "le recours à des produits, des services ou des processus certifiés au titre du règlement (UE) n° 2019/881 [...]" |
| Relying on the referential or an equivalent one | art. 15, both texts | "tout autre référentiel reconnu comme équivalent par l’autorité nationale de sécurité des systèmes d’information"; the Sénat adds "le cas échéant au moyen d’un label de confiance approuvé par elle" |
| The trust-label presumption | art. 15, Assemblée only | "Lorsque ces personnes bénéficient d’un label de confiance approuvé par l’autorité nationale de sécurité des systèmes d’information, elles sont présumées conformes à ces mêmes objectifs jusqu’à preuve du contraire." |
| Qualified providers to show the objectives are met | art. 14, Assemblée only | "Les personnes mentionnées au même premier alinéa peuvent se prévaloir auprès de l’autorité nationale de sécurité des systèmes d’information, lors d’un contrôle, du recours à des prestataires de services qualifiés pour démontrer leur respect de tout ou partie des objectifs mentionnés au sixième alinéa, dans des conditions fixées par décret en Conseil d’État." |
| Names neither text uses | both texts | "PASSI", "SecNumCloud", "PRIS", "FranceConnect", « incident significatif »: 0 each. « Incident important »: 7 (Sénat), 10 (Assemblée). |
| What the ANSSI's NIS 2 space offers | ANSSI page, archived 2026-11-16 | "Débuter le test", "Pré-enregistrer mon entité", "Déclarer un incident"; "FranceConnect": 0 |

### What changed in the product

| Surface | Said | Says now |
|---|---|---|
| French fiche, note on the essential entities' fine | the commission des sanctions fines, not the ANSSI | the same, with art. 37 I, and the ban on a director, by the commission, under art. 37 V |
| French fiche, note on the important entities' fine | « En amont, l'ANSSI peut prononcer mise en demeure, injonction et astreinte (jusqu'à 5 000 €/jour) ; une interdiction temporaire de diriger est possible en dernier recours. » | « L'interdiction d'exercer de l'art. 37 V ne vise pas les entités importantes. » |
| French fiche « Quelles sanctions sont prévues ? », /fr/faq, /fr/entites-essentielles-importantes | « L'ANSSI instruit et ordonne (mise en demeure, injonction, astreinte jusqu'à 5 000 €/jour) » / « l'ANSSI peut prononcer mise en demeure, injonction et astreinte » | art. 31 (a warning or an injunction, the penalty), art. 33 (compliance in time ends the procedure; otherwise the commission), art. 37 V with each text's condition |
| French fiche, public-sector card | the scope only | adds the exclusion from fines (art. 37 I, both texts), the remediation plan (art. 37 I) and art. 37 ter (the Assemblée's text) |
| French fiche, note on the OIV; /fr/entites-essentielles-importantes, public-sector item | « le texte issu de la séance du 10 novembre 2026 » | « le texte du Sénat [...] celui que l'Assemblée nationale a adopté le 17 novembre 2026 » (art. 8, 7° b) is the same in both) |
| /fr/notification-incident-anssi, « En cas de manquement » | « l'ANSSI peut prononcer mise en demeure, injonction et astreinte » | art. 31 and 37; a new item on the GDPR notification through the ANSSI (art. 17 V, the Assemblée's text, not the Sénat's) |
| /fr/securite-hebergement | « Un incident significatif peut déclencher deux obligations de notification : au CERT-FR (NIS 2) et, le cas échéant, à la CNIL » | « incident important au sens de NIS 2 », « à l'ANSSI » (art. 17, opening paragraph), and art. 17 V |
| English page, enforcement note | "first a written warning (mise en demeure), then an injonction"; "An entity that takes corrective action between warning and order generally avoids the fine"; "As a last resort, ANSSI can temporarily ban a director"; "Registration, notifications and audit submissions all flow through MesServicesCyber, which requires FranceConnect Pro authentication" | art. 31, 33, 37 I and V, the public bodies (art. 37 I and 37 ter), and what the ANSSI's NIS 2 space offers today |
| English page, FAQ on sanctions | "ANSSI can also temporarily ban directors from management functions as a last resort" | the ban by the commission, for essential entities, under art. 37 V; the GDPR non-cumulation (art. 37 I); obstruction (art. 28) |
| English page, local government (scope and FAQ) | "municipalities above 30,000 inhabitants and their etablissements publics administratifs" | the EPAs "whose activities fall in a highly critical or critical sector (art. 8, 7° b))" |
| English page, OIV (scope and scenario) | "automatically" essential; "BOTH the national ReCyF framework AND specific Premier ministre instructions: two parallel regimes" | essential "for their activities qualified as essential services (art. 8, 8°)"; the art. 14 referential and the Prime Minister's specific requirements on their SIIV (art. 16) |
| English page, trust services | "Qualified trust service providers (PSCo qualifies) face a tighter 24-hour intermediate-notification window aligned with eIDAS" | qualified providers essential at any size (art. 8, 4°), the others essential when large (art. 7 I, 8°, and art. 8, 1°) and important otherwise (art. 9, 3°); the 24 hours for the providers of art. 8, 4° and art. 9, 3° (art. 17, b)), which by the letter leaves out a large provider that is not qualified, where Art. 23(4) of the directive covers every trust service provider |
| English page, FAQ « What is ReCyF? » | "an existing ANSSI qualification (PASSI, SecNumCloud, PRIS, etc.) [...] three coexisting routes" | art. 14 and 15 of both texts, and the Assemblée's trust label and qualified providers |
| Fine calculator, France line (English, every locale) | "after ANSSI's graduated warnings and orders" | "once the entity has not complied in time with the warning or order ANSSI notified to it (art. 31 and 33)" |

The rewritten strings carry no em dash.

### Guard

`apps/web/test/fr-enforcement-pages-follow-both-texts.test.ts` reads both texts
and the ANSSI page first: every quote above that it relies on, the place of each
« mise en demeure » in art. 31 to 37, and the names neither text uses. Then it
reads every French surface of the bill (the fiche and every page under `/fr`),
the English France page and the France line of the fine calculator. A claim
and its article are read in the same sentence:

- no « mise en demeure » or "formal notice" outside art. 37 ter (a letter from
  the European Commission is let through);
- the ban on directors is never the ANSSI's, never an « interdiction
  temporaire de diriger », always cited to art. 37 V, and the fiche says it does
  not reach important entities;
- a surface that gives the penalty gives the warning and art. 31;
- no "between warning and order", no audit submissions or FranceConnect, and no
  PASSI, SecNumCloud or PRIS on the English page;
- the établissements publics administratifs of a collectivité always carry
  their sector condition;
- the calculator's France line cites art. 31 and 33;
- the incident and hosting pages give art. 17 V as the Assemblée's;
- on the English page, a provider that is not qualified is never made
  important without art. 8, 1°, the 24 hours always cite art. 8, 4° and art. 9,
  3°, and « every trust service provider » is the directive's;
- a roman paragraph of art. 17 is cited only in a sentence that names the
  Assemblée's text.

Mutation runs: the base version of each of the seven files is caught (the
fiche: 3 tests, /fr/faq 2, /fr/entites-essentielles-importantes 2,
/fr/notification-incident-anssi 3, /fr/securite-hebergement 1, the English page
5, the calculator 1). Six targeted changes are caught: the ANSSI banning a
director, a PASSI route, an EPA without its sector, a « mise en demeure » on the
incident page, FranceConnect on /fr/faq, the ban without art. 37 V in the
English FAQ (the first version of the guard, which read 450 characters around
the claim, let this one through: the next sentence cited art. 37 V). Two
controls pass: the European Commission's letter of formal notice, and art. 37
ter's formal notice written in English. After review, five more: the first
version of the English trust-services sentence (every provider important unless
qualified, the 24 hours for every provider, « art. 17 II b) ») fails both new
tests; a provider made important without art. 8, 1°, the 24 hours without the
two groups, « every provider » given to the bill, and « art. 17 I » on the
hosting page without the Assemblée are each caught.

### Left open

- Handled by the other lane in #1265, not here: the FranceConnect Pro sentence
  of `transpositions.ts` (the archived page names no FranceConnect), the
  SecNumCloud and MonEspaceNIS2 lines of `countries.ts`, and the notes of
  `nis2-mappings/countries/fr.yaml` and `nis2-mappings/scope/fr.yaml` that let
  an entity rely « indistinctement » on the ANSSI's qualifications or on the
  European certifications. In the Sénat's text, qualified providers appear in
  art. 16 only, for the operators' vital-importance systems; the Assemblée's
  text adds art. 14 (qualified providers to show the objectives are met) and a
  priority for providers holding an ANSSI qualification when outsourcing ICT
  services.
- « Incident significatif » on /fr/faq (1), /fr/notification-incident-anssi
  (6) and the fiche (1): both texts, and the French version of the directive,
  say « incident important ». Done the same day, in the next section.

## Defect: the French pages said « incident significatif », a word neither the directive in French nor the bill uses (found and fixed 2026-11-17)

<!-- meta: theme=incident; type=i18n,surface-inconsistency; date=2026-11-17; surfaces=ui,marketing; guard=apps/web/test/fr-incident-important-follows-the-texts.test.ts -->

The ANSSI incident form took the directive's French words on 2026-10-29 (the
section "Incident stages as the French version of the directive names them"
above): « incident important ». The French surfaces kept « incident
significatif » 17 times, ten of them on the incident page, which asked « Qu'est-ce
qu'un incident « significatif » ? » and gave the first stage « Sans délai ».

| Fact | Where | Verbatim or count |
|---|---|---|
| The term | directive, French version, art. 23(1) | "(ci-après dénommé «incident important»)"; « incident important » 25 times, « incidents importants » 15, « incident significatif » 0 |
| The same term in the bill | art. 17, both texts | "Un incident est considéré comme important si" (Sénat), "s’il" (Assemblée); « incident significatif »: 0 in each text |
| The criteria | directive, art. 23(3) | "a) il a causé ou est susceptible de causer une perturbation opérationnelle grave des services ou des pertes financières pour l’entité concernée; b) il a affecté ou est susceptible d’affecter d’autres personnes physiques ou morales en causant des dommages matériels, corporels ou moraux considérables." The Assemblée's art. 17 says "des pertes financières significatives". |
| The 24 hours | directive, art. 23(4)(a); bill, art. 17, a) | "sans retard injustifié et en tout état de cause dans les 24 heures après avoir eu connaissance de l’incident important, une alerte précoce"; the bill: "Sans retard injustifié et au plus tard [dans les] vingt-quatre heures [...], une notification initiale" |
| Where to report | the ANSSI's NIS 2 page, archived 2026-11-16 | "Faire une déclaration d'incident au CERT-FR"; the bill: "notifient [...] à l’autorité nationale de sécurité des systèmes d’information" (art. 17, opening paragraph; « I » in the Assemblée's text only). « Au CERT-FR » stays on the pages. |

Belgium is another matter: its law of 26 April 2024 says « incident
significatif », and the `/fr-be` pages and the Belgian CyFun course keep it.

### What changed

| Surface | Said | Says now |
|---|---|---|
| `/fr/notification-incident-anssi`: description, keyword, first stage, the question and its two answers (structured data and the page), the opening paragraph | « incident significatif », « Qu'est-ce qu'un incident « significatif » ? », « Sans délai », « des dommages importants » | « incident important », the question with « important », « Sans retard injustifié », the criteria in the directive's words with art. 23(3) |
| `/fr/faq` and the French fiche, the answer on registration | « Les incidents significatifs se notifient au CERT-FR » | « Les incidents importants » |
| `/fr/tabletop`, twice | « incident est « significatif » », « incident significatif » | « important » |
| `/nis2-msp` and `/nis2-article-20-training`, their French strings | « incident significatif » (three times) | « incident important » |
| The app's French strings: the severity choice of the incident form, the counter of open incidents, the guidance, the notice (both clock anchors), the deadline alert's title, the deadlines subtitle | « Significatif », « Significatifs (ouverts) », « incidents significatifs » (four strings), « Incident significatif — Échéances {framework} activées » | « Important », « Importants (ouverts) », « incidents importants », « Incident important : échéances {framework} activées » |

The rewritten strings carry no em dash. The Italian strings of `/nis2-msp` keep
« incidente significativo », the directive's Italian word.

The app's generic French strings follow the directive's French version: its
early-warning text already quoted « l'incident important »
(`apps/web/test/incident-step-anchor.test.ts`). The hint shown to an
organisation registered in Belgium keeps « incidents significatifs », the word
of its law. Left alone: « impact significatif », a national notion in the
Portuguese, Czech and Spanish strings, and the severity scale of the exercises
(léger, significatif, sévère), which is not the legal classification.

### Guard

`apps/web/test/fr-incident-important-follows-the-texts.test.ts` reads the
French version of the directive and both texts of the bill (« incident
important » present, « incident significatif » absent, the definition, the
24 hours « sans retard injustifié »), then the fiche, every page under `/fr` and
the two shared pages: no « incident significatif » anywhere, and the incident
page defines the term in the directive's words. It then reads seven strings of
the app's French dictionary: « important », never « significatif », and no em
dash; the Belgian hint keeps « significatifs ». The base version of each of the
six files is caught, and so is « un incident est « significatif » » alone on
`/fr/tabletop` (the first version of the guard missed that form).

### Left open

- The stage names: the bill calls the 24-hour step « notification initiale »
  (art. 17, a)), where the pages and the ANSSI form use the directive's
  « alerte précoce ». Until promulgation the pages follow the directive; the
  final text decides.

## PJL Résilience, art. 17: trust service providers notify within 24 hours the incidents that affect their trust services (read 2026-11-17)

<!-- meta: theme=incident; type=law-misread,wrong-citation; date=2026-11-17; surfaces=data,prompt; guard=packages/regulatory-data/test/tsp-24h-condition.test.ts -->

- **Sources read on 2026-11-17:** the two texts archived in the repository,
  which the guard reads:
  - the Sénat's, T.A. n° 78 of 12 March 2025,
    `docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt`;
  - the Assemblée nationale's, the text resulting from its sitting of
    10 November 2026, which it adopted at first reading on 17 November 2026
    (section above), `docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt`.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The intermediate notification: 72 hours | art. 17, b) (Sénat); art. 17, II, b) (Assemblée) | Sénat: "Sans retard injustifié et au plus tard dans les soixante-douze heures après avoir eu connaissance de l’incident important, une notification intermédiaire"; Assemblée: "Sans retard injustifié et au plus tard soixante-douze heures après avoir eu connaissance de l’incident important, une notification intermédiaire" | ✅ |
| The derogation: 24 hours, for the incidents that affect the provision of their trust services | the same b), last sentence | Sénat: "Par dérogation, les entités mentionnées au 4° de l’article 8 et au 3° de l’article 9 procèdent à cette notification sans retard injustifié et au plus tard dans les vingt-quatre heures après avoir eu connaissance de l’incident important ayant un impact sur la fourniture de leurs services de confiance"; Assemblée: the same sentence, with "au plus tard vingt-quatre heures" | ✅ |
| Art. 8, 4°: qualified providers, among the essential entities | art. 8, both texts | "Sont des entités essentielles :" … "4° Les prestataires de services de confiance qualifiés" | ✅ |
| Art. 9, 3°: the providers that are not essential entities, among the important ones | art. 9 | Sénat: "Sont des entités importantes :" … "3° Les prestataires de services de confiance qui ne sont pas des entités essentielles"; Assemblée: "Sont des entités importantes, lorsqu’ils ne sont pas des entités essentielles :" … "3° Les prestataires de services de confiance" | ✅ |

The two texts name the same two kinds of provider: the Sénat writes the
condition of art. 9, 3° into the item, the Assemblée into the opening words of
art. 9. Read on the item alone, the Assemblée's 3° seems to name every
provider; it does not.

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| `transpositions.ts`, the French deviation on the 24 hours | the 24 hours for qualified providers only, as a tightening "required because eIDAS itself imposes 24-hour reporting", under "art. 17 al. 1 b)" | both kinds of provider, art. 8 4° and art. 9 3°; the condition in the bill's words; no rationale the bill does not give; "art. 17 b)" (Sénat) and "art. 17 II b)" (Assemblée) |
| The incident-draft prompt (the French and Italian adapters) | "Trust service providers notify within 24 hours instead of 72" | the significant incidents that have an impact on the provision of their trust services |

The same day, the same condition went into the data of the twelve other
countries whose text keeps it (`packages/regulatory-data/test/tsp-24h-condition.test.ts`
lists them and the eight whose text drops it, with their rows in
`docs/legal-sources/<country>.md`).

## The French prompts read against the ReCyF v2.5 PDF: four said what it does not say, and three other prompts gave it a name it does not have (fixed 2026-11-19)

<!-- meta: theme=framework,documents; type=wrong-citation,overclaim,scope-error,surface-inconsistency; date=2026-11-19; surfaces=prompt,data,doc-gen,docs; guard=apps/ai-service/test/fr-prompts-follow-recyf-v2-5.test.ts,apps/ai-service/test/fr-prompt-anchor-parity.test.ts -->

**Why.** A measurement campaign compared the French documents with our corpus
and found anchors the corpus contradicts. The corpus is a summary, so each
finding was read again in the référentiel itself before any change.

**Source read.**
- ANSSI, « RECYF : Référentiel Cyber France (ReCyF) », version de travail 2.5
  du 17/03/2026,
  https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf,
  retrieved 2026-11-19, PDF SHA-256
  `cf2ddcc7f55ea45843e65abebd86a0f93bd01f4c1fca990a48eb5543cc12be94`. The
  text is archived in
  `docs/research/eur-lex/fr-anssi-recyf-v2.5-2026-03-17.txt`.
- The objective 13 measures agree word for word with the ANSSI's NIS 2 page,
  archived on 2026-11-16 (`fr-anssi-messervicescyber-nis2-2026-11-16.txt`).

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The document is the « Référentiel Cyber France », a working version. It never says « Référentiel d'Exigences de Cybersécurité » | title page; running footer | "RECYF : RÉFÉRENTIEL CYBER FRANCE (ReCyF) Version 2.5 du 17/03/2026", "VERSION DE TRAVAIL"; the footer reads "RÉFÉRENTIEL DE CYBERSÉCURITÉ FRANCE" | ✅ |
| Patching is objective 5, for important and essential entities | objective 5, statement | "Ces entités définissent et mettent en œuvre un processus de maintien en condition opérationnelle et de sécurité de leurs systèmes d’information visant à appliquer les correctifs de sécurité liés à des vulnérabilités affectant ces systèmes" | ✅ |
| Objective 18 binds essential entities only, and is the attack surface and secure configuration, with no word of patches | objective 18, statement | "Les entités [essentielles] limitent la surface d'attaque des composants de leurs systèmes d’information" | ✅ |
| Objective 13 asks backups of every entity, and the continuity and recovery plans of the essential ones only | objective 13, statement | "Les entités [importantes ou essentielles] mettent en œuvre des mécanismes de sauvegarde et de restauration opérationnels et les testent au minimum une fois par an." "Les entités [essentielles] définissent et maintiennent à jour des plans de continuité et de reprise d’activité" | ✅ |
| 13.4 says « point de rétablissement des données (PRD) »; the glossary gives RPO as its English, and « point de reprise » is nowhere | 13.4-EE; glossary | "la durée maximale d’interruption admissible (DMIA) et le point de rétablissement des données (PRD)"; "En anglais: Recovery point objective (RPO) Source : ISO 22300:2025, 3.1.57" | ✅ |
| 13.6 is both plans; 13.7 is what their measures are identified from | 13.6-EE, 13.7-EE | "un plan de continuité d’activité (PCA) et un plan de reprise d’activité (PRA) adaptés aux scénarios de crises d’origine cyber"; "L’identification de ces mesures de continuité s’appuie notamment" | ✅ |
| Objective 4 names the leaders among the users to make aware, and has no check before hiring | objective 4, statement and 4.1 to 4.5 | "sensibiliser leurs utilisateurs, en particulier les dirigeants de l’entité, à la sécurité numérique" | ✅ |
| Crisis management is objective 14, and its procedure binds every entity | 14.1-EI/EE | "une procédure de gestion de crises en cas d’incident de sécurité sur ses systèmes d’information nécessitant le passage en mode crise" | ✅ |
| Objective 12 binds both classes; of its seven means of compliance, only 12.3 is expected of an important entity. 12.6 is numbered EI/EE, but its EI column reads « Non » (PDF page 25, checked on the rendered page) | objective 12, statement; 12.1-EE to 12.7-EE | "Les entités [importantes ou essentielles] mettent en œuvre une organisation, des processus et des outils adaptés pour se préparer et réagir à des événements de sécurité"; 12.3-EI/EE: "L’entité s’assure de la définition et de la mise en œuvre des mécanismes permettant d’analyser et de qualifier les événements remontés et d’identifier les incidents potentiels ou avérés." | ✅ |
| 2.B.4 is the yearly review of the PSSI | 2.B.4-EI/EE | "La PSSI est au minimum revue annuellement et mise à jour lorsque nécessaire" | ✅ |
| 2.B.5 asks every entity for four policies, encryption and accounts among them | 2.B.5-EI/EE | "des politiques de sécurité en matière : • D’usage du chiffrement ; • De contrôle d’accès physique et logique ; • De revue de l’application des mesures de sécurité mises en œuvre ; • De gestion des comptes." | ✅ |
| The map of the information systems is a « cartographie » | 5.A.1-EI/EE | "L’entité élabore et maintient à jour au moins une cartographie de ses systèmes d’information" | ✅ |
| Patches: 5.B.4 for every entity, on exposed resources and workstations; the procedure (5.B.1) and every resource (5.B.5) for essential entities only | 5.B.4-EI/EE, 5.B.1-EE, 5.B.5-EE | "sans retard injustifié : l’application effective des correctifs de sécurité après la réalisation des actions précédentes sur les ressources exposées à des systèmes d’information tiers"; "L’entité planifie et installe sur l’ensemble de ses ressources, y compris celles non exposées à des systèmes d’information tiers, les correctifs de sécurité." | ✅ |
| No measure of objective 7 names encryption: 7.B.3 is the filtering rules, 7.B.4 the firewalls. Encryption is in 2.B.5, 8.1, 8.5-EE, 19.10-EE and 19.11-EE | 7.B.3-EI/EE, 7.B.4-EI/EE, 8.1-EI/EE, 19.10-EE | "les règles de filtrage pour n’autoriser que les communications identifiées"; "L’entité filtre par un ou plusieurs pares-feux dédiés à cet usage"; 8.1: "au moyen de mécanismes de chiffrement conformes aux recommandations de l’autorité nationale de sécurité des systèmes d’information"; 19.10: "Les communications associées à des actions d’administration sont protégées par des mécanismes de chiffrement et d’authentification" | ✅ |
| Multi-factor authentication is required only for remote access, of essential entities; every entity needs at least one secret | 8.3-EE, 10.B.1-EI/EE | "le mécanisme d’authentification est multifacteur et repose sur au moins un facteur de connaissance"; "un mécanisme d'authentification impliquant au moins un élément secret" | ✅ |
| Administration from dedicated accounts, for every entity | 11.A.1-EI/EE | "Les actions d'administration sont effectuées exclusivement à partir de comptes d'administration et les comptes d'administration sont utilisés exclusivement pour les actions d'administration." | ✅ |
| Back-up means of communication in a crisis, for essential entities | 14.10-EE | "L’entité s’assure de la disponibilité de moyens de communication de secours, si possible, sécurisés en temps de crise" | ✅ |

**What changed.**

| Surface | Before | After |
|---|---|---|
| `native-doc-prompts.ts`, vulnerability policy | « conforme à l'objectif ReCyF 18 » [EE only] | objective 5, for every entity; objective 18 as the essential entities' addition (the yearly configuration review) |
| same, continuity plan | « conforme à l'objectif ReCyF 13 », no split | the plans bind essential entities only; for an important entity, tested backups, and the PCA said to be voluntary; crisis management under objective 14 |
| same, recovery plan | « le point de reprise (RPO) au sens du sous-contrôle 13.4 » | « le point de rétablissement des données (PRD) » |
| same, HR policy | « le contrôle pré-embauche » under objective 4 | objective 4's measures (charter, awareness of every user and of the leaders, training of the digital functions, arrivals and departures, contract clauses for an essential entity); a check before hiring is an internal measure, not a requirement of the référentiel |
| `tabletop-prompt.ts`, `inbound-questionnaire-prompt.ts`, `vendor-questionnaire-prompt.ts` | « Référentiel d'Exigences de Cybersécurité » | « Référentiel Cyber France », working version 2.5 of 17 March 2026, not yet in force |
| `recyf.yaml`, 13.4, 13.6 and 13.7 | « point de reprise (RPO) »; PCA under 13.6, PRA under 13.7 | the PDF's words; 13.6 both plans, 13.7 the identification of the measures |
| doc-gen, French vendor questionnaire, heading of 13.6 | « Plan de continuité d'activité (PCA) » | « Plans de continuité et de reprise d'activité (PCA et PRA) » |
| same, incident response plan | objective 12, with no word of whom its measures are expected of | objective 12 binds both classes; of its seven means, only 12.3-EI/EE is expected of an important entity, quoted; 12.1, 12.2, 12.4, 12.5, 12.6 and 12.7 are named as an essential entity's, and as good practice for an important one |
| same, access control | objective 10 alone | the account-management policy of 2.B.5; administration under objective 11, 11.A.1 quoted; the yearly reviews of accounts (10.A.6) and of rights (10.C.4) |
| same, MFA and secure communications | « les exigences d'authentification multifacteur (MFA) » under objectives 10 and 8, with no word of whom the référentiel asks it of | MFA required only for an essential entity's remote access (8.3-EE); 10.B.1 asks every entity for at least one secret; the back-up means of communication of 14.10-EE, quoted, an essential entity's |
| same, asset management | objective 1 alone | the « cartographie » of 5.A.1, quoted, under that name |
| same, encryption policy | objective 7, « couvrant explicitement les sous-contrôles 7.B.3 «Chiffrement des communications vers et depuis l'Internet» et 7.B.4 «Recours à des dispositifs cryptographiques recommandés» » | objective 2 and the « D'usage du chiffrement » policy of 2.B.5; objective 8 (8.1 for every entity; 8.5-EE, 19.10-EE and 19.11-EE for an essential one); objective 7 given no encryption requirement |
| same, security policy | « le calendrier de révision », with no measure | 2.B.4, quoted |
| same, vulnerability policy | objective 5 for every entity (the first commit of this change) | 5.B.4 for every entity, in the text's terms; 5.B.1-EE and 5.B.5-EE named as an essential entity's |
| same, citation rule | objectives only; the essential-only rule covered objectives 16 to 20 | a measure may be cited by its id when the prompt gives it; the rule also covers a measure the prompt says is an essential entity's |

**Not changed, and why.**
- The training plan's « sensibilisation des dirigeants »: objective 4 names
  the leaders. The campaign's reading, that it belongs to objective 2, is not
  the text's.
- 2.B.2, which the campaign proposed for encryption, is the PSSI's minimum
  contents ("L’organisation de la gouvernance de la sécurité numérique"…); the
  encryption policy is one of 2.B.5's four. The other anchors it proposed
  (objective 11, 14.10, 5.A.1, 2.B.5) are added, with 2.B.4 for the yearly
  review (tables above).





Documents generated before this change keep their wording until they are
regenerated.

**Not done.**
- The corpus diverges from the PDF beyond objective 13. Three examples:
  - 12.2-EE: the corpus says « communication aux destinataires et autorités »;
    the PDF says tools to collect the reports of employees, customers and
    suppliers.
  - 12.6: the corpus says « remontée et centralisation des événements »; the
    PDF says keeping technical records as evidence.
  - 12.7-EE: the corpus says « stockage hors-ligne des sauvegardes »; the PDF
    says protecting the records of incident analyses.

  The doc-gen vendor questionnaire copies the corpus's 12.2 heading. Every
  measure needs comparing with the PDF, in a change of its own.
- The PDF contradicts itself in two rows: 12.6-EI/EE has « Non | Oui » in its
  columns, and 14.5-EE has « Oui | Oui ». The corpus follows the columns in
  both, as in the other 150 rows: 12.6 is not asked of an important entity,
  and 14.5 is, although objective 14's statement gives the « retours
  d'expérience » to essential entities only. The prompts follow the columns
  for 12.6, and say so.
- The corpus gives wrong titles to measures the prompts now cite, and three
  other surfaces copy them:
  - `recyf.yaml`: 2.B.2 « Politique de chiffrement » (the PSSI's contents);
    2.B.4 « Politique de revue de l'application des mesures de sécurité » and
    2.B.5 « Revue annuelle des politiques », where the PDF has 2.B.4 as the
    yearly review and 2.B.5 as the four policies; 5.A.1 « Inventaire des
    composants matériels et logiciels » (a cartographie); 7.B.2 to 7.B.5
    « Filtrage en profondeur », « Chiffrement des communications vers et depuis
    l'Internet », « Recours à des dispositifs cryptographiques recommandés »,
    « Désactivation des protocoles non sécurisés », where the PDF has the
    communications between sub-systems, the filtering rules, the firewalls and
    the yearly review of the rules; 10.C.2 « Authentification multifacteur (MFA)
    lorsque techniquement possible », which is least privilege ("l’entité n'attribue les droits d'accès qu’aux seules ressources nécessaires");
    11.A.4-EE « MFA obligatoire pour les administrateurs (EE) », which is the
    use of an administration account ("Un compte d'administration est utilisé exclusivement pour se connecter aux ressources que ce compte administre"). No measure of objectives
    10 and 11 requires multi-factor authentication; 10.B.1 gives it as one
    example of an acceptable mechanism.
  - doc-gen, `vendor-questionnaire-recyf-baseline.ts`: the labels of 2.B.2,
    2.B.4, 5.A.1, 7.B.4 and 11.A.4, copied from the corpus.
  - the French course, module 3 (`marketing/training/foundations-recyf/03-mesures-de-securite/`):
    slide 6 gives 10.C.2 and 11.A.4 as multi-factor authentication and 7.B.3
    and 7.B.4 as encryption, and the quiz asks which measure carries MFA, with
    10.C.2 and 11.A.4 as answers. The course is seeded into the database
    (`apps/core-api/scripts/seed-foundations-native-course.ts`): a correction
    reaches learners only by reseeding it.
  - the documentation score credits the encryption policy for group 7.B (« Filtrage
    et chiffrement » in the map's comment), which is the filtering of
    communications. Changing it moves scores.

  

  They go into the change of their own announced above, with every measure of
  the corpus compared with the PDF.

## Every ReCyF measure, group and rappel read against the v2.5 PDF: 127 of 152 titles had words their row does not have (fixed 2026-11-19)

<!-- meta: theme=framework,documents; type=wrong-citation,overclaim,surface-inconsistency; date=2026-11-19; surfaces=data,doc-gen,ui,marketing,docs; guard=packages/regulatory-data/test/recyf-follows-the-v2-5-text.test.ts,apps/core-api/test/vendor-questionnaire-native-templates.test.ts,apps/web/test/training-recyf-cites-the-tree.test.ts -->

**Why.** The section above found the corpus wrong beyond objective 13, and
three surfaces copying it. This change reads each of the PDF's 152 measures,
its 14 group headings and its 20 rappels.

**Source read.** The same PDF (SHA-256 `cf2ddcc7…cc12be94`) and its archived
text. The guard splits the text into its 152 rows the way a reader of the
table does: the id sits on its row's middle line, a row cut by a page break
goes on with a line that does not start a sentence, and the id's line carries
the two « attendu » columns (EI, EE). No row is left unplaced.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| An objective is the obligation; a measure is a means of compliance the ANSSI proposes, not mandatory | « Présentation du document », p. 3 | "L’objectif de sécurité est l’obligation fixée par le décret pris en application de l’article 14 du PJL à laquelle doit se conformer l’entité." "Ces moyens acceptables de conformité ne sont pas d’application obligatoire (sauf cas particuliers prévus à l’article 16 du PJL) mais permettent aux entités qui décideraient de les appliquer de pouvoir se prévaloir de leur mise en œuvre pour démontrer leur atteinte des objectifs de sécurité." | ✅ |
| Objectives 16 to 20 bind essential entities only; each measure says whom it concerns | same | "les objectifs 16 à 20 ne sont applicables qu’aux EE"; "il est précisé pour chaque Moyen acceptable de conformité s’il concerne les EE et/ou les EI" | ✅ |
| The groups are named by the headings above their first measure, among them 7.A, 7.B, 10.B, 10.C and 11.B | objectives 7, 10 and 11 | "CLOISONNEMENT", "FILTRAGE DES COMMUNICATIONS", "AUTHENTIFICATION", "DROITS D’ACCES", "SECURITE DES ANNUAIRES" | ✅ |
| Objective 12's rappel is one sentence, with no word of the notification | objective 12, rappel | "Les entités [importantes ou essentielles] mettent en œuvre une organisation, des processus et des outils adaptés pour se préparer et réagir à des événements de sécurité susceptibles d’affecter la réalisation de leurs activités ou la fourniture de leurs services." | ✅ |
| 4.3-EE is the contract clauses, 4.4 the arrivals, departures and changes of function, 4.5 the training of the digital functions | 4.3-EE, 4.4-EI/EE, 4.5-EI/EE | "L’entité prévoit des clauses de sécurité dans ses contrats de travail"; "un processus de gestion des arrivées, des départs et des changements de fonction"; "pour les fonctions assumant des responsabilités dans le domaine du numérique, un programme de formations dédiées à la sécurité numérique" | ✅ |
| 2.C.3 is the alternative measures of an entity that applies the référentiel without being bound by it; the follow-up of the action plan is 2.C.2 | 2.C.3-EI/EE, 2.C.2-EI/EE | "Lorsque l’entité n’est pas tenue de mettre en œuvre le référentiel mais qu’elle décide de l’appliquer pour démontrer sa conformité aux objectifs de sécurité"; "L’entité établit, met en œuvre et suit dans la durée un plan d’action" | ✅ |
| 14.2 is a printed list of the people to mobilise | 14.2-EI/EE | "une liste imprimée des personnes mobilisables dans la gestion de la crise sur les sujets relatifs à la sécurité numérique ainsi que leurs coordonnées" | ✅ |
| 20.2-EE is the improvement of supervision; collecting the events is 20.4-EE | 20.2-EE, 20.4-EE | "une démarche d’amélioration continue de son activité de supervision de sécurité"; "l’entité collecte les données de supervision et les évènements de sécurité utiles à la détection des scénarios principaux de menaces" | ✅ |
| The ANSSI's correspondence table lists objective 7 under art. 21.2.h, although neither objective 7's rappel nor any of its measures mentions encryption | « Correspondance mesures NIS 2 – mesures nationales », p. 45; objective 7 | "Art. 21.2.h : des politiques et des procédures relatives à l’utilisation de la cryptographie et, le cas échéant, du chiffrement", against objectives 2, 7 and 8 | ✅ |

**What changed.**

| Surface | Before | After |
|---|---|---|
| `recyf.yaml`, measure titles | 150 of 152 differed from their row, and 127 had words the row does not have. Among them: 10.C.2 « Authentification multifacteur (MFA) lorsque techniquement possible » and 10.B.1 « Attribution des droits d'accès selon le moindre privilège » (the two groups had swapped); 4.5 « Révocation des accès au départ ou en cas de mobilité »; 12.7-EE « Stockage hors-ligne des sauvegardes en cas d'incident (EE) »; 20.2-EE « Dispositif de détection (sondes réseau, EDR, etc.) » | each title written from its row's words |
| same, group titles | 12 of 14 differed from the headings, and 5 named another subject: 7.A « Documentation d'architecture », 7.B « Filtrage et chiffrement », 10.B « Gestion des droits » and 10.C « Authentification » (swapped), 11.B « Traçabilité et bastions » | the headings |
| same, rappels, which the assessment shows as the ANSSI's text | 17 of 20 were summaries; objective 12's added « Articulation avec art. 17 PJL (notification incidents importants à l'ANSSI dans les 24h/72h/1mois). » | the PDF's text, one line per paragraph or list item |
| doc-gen, `vendor-questionnaire-recyf-baseline.ts` | ten questions tagged by the old titles: detection under 20.2-EE, the contractual notice to customers under 12.2-EE, changes of subcontractors under 3.A.2, the KPIs under 2.B.4, patches under 5.B.2, the anti-malware solution under 9.1, encryption under 2.B.2 and 7.B.4, arrivals and departures under 4.5, MFA under 11.A.4-EE; headings copied from the corpus | 20.4-EE, 3.B.1, 3.A.1, 2.B.5, 5.B.4, 9.6, 2.B.5 (twice), 4.4 and 8.3-EE; each heading is « Mesure <id> : » and the tree's title. Two more questions asked for what their measure does not say: a review of the risk analysis « au moins une fois par an » under 16.2-EE, where 16.4-EE says « au minimum tous les trois ans », and yearly tests of the continuity and recovery plans under 13.6-EE, which sets no test (15.3-EE tests them, at the frequency the entity's programme sets, 15.4-EE). They now sit under 16.4-EE and 15.3-EE and ask what those say, and the intro says that a precision a question adds to its measure (a frequency, a delay, a technique) is the customer's. The vendor's residual-risk score does not read the tag (`derive-score.ts`), so no score moves |
| the French course (`marketing/training/foundations-recyf/`), four modules | MFA answered by 10.C.2 and 11.A.4; 2.B.5 as the yearly review; 2.A.3 as delegations; 2.C.3 as the follow-up of the plan; 4.3 as training; 12.6 as the reporting of events; 12.7 as offline backups; 14.2 as teams with identified skills; 20.2 as the detection system; 7.B as filtering and encryption, 10.C as authentication; a measure called « l'exigence concrète » | each measure cited with its row's content and its class; MFA is 8.3-EE, with 8.4-EE when it cannot be done, and 10.B.1 asks every entity for at least one secret; a measure is a « moyen acceptable de conformité », and module 1 says what the PDF says of objectives and measures |
| `documentation-scoring.ts`, comments | 5.A « Inventaire des SI », 5.B « Maintenance et patch management », 7.B « Filtrage et chiffrement » | the headings; the 7.B credit is described as open (below) |

**Guard.**
- `packages/regulatory-data/test/recyf-follows-the-v2-5-text.test.ts` splits
  the archived text into its rows and checks that the tree has the 152
  measures in the PDF's order, that each one's applicability is its columns
  (the two contradictory rows named), that each title's words are in its row
  and fit no other measure of its objective, that a measure a title cites is
  named in the row, that each group's title is the heading above its first
  measure, that each objective's title is its heading, and that each rappel is
  the PDF's, word for word and list item for list item.
- `apps/core-api/test/vendor-questionnaire-native-templates.test.ts`: each
  heading of the French template is « Mesure <id> : » and the tree's title,
  one for each measure the questions use.
- `apps/web/test/training-recyf-cites-the-tree.test.ts`: every measure, group
  and objective the course cites exists; a title in « » after one is the
  tree's; a measure asked of essential entities only is cited with its class,
  and « EE » after a measure marks such a measure; each cited measure shares a
  word with its title in the same line or quiz string. On the course as it
  was, 5 of its 10 tests fail (22 measures given another one's content, 5
  titles, 2 front-matter titles, 2 essential-only measures without their
  class).

What no guard checks: which words a phrase such as « sans délai » governs.
The first rewrite of 5.B.4 read « Installation des correctifs sans délai »,
where the row puts « sans délai » on « les actions visant à l'installation des
correctifs » (testing, deployment, rollback) and « sans retard injustifié » on
their effective application; every word was in the row, so the title guard
passed, and a second reading of the PDF caught it. The title, the
questionnaire heading and the course now follow the row. Nor does any guard
see a qualifier the title drops: 16.4-EE read « au minimum tous les trois ans,
et après incident ou évolution majeure », where the row says « au minimum tous
les trois ans et en tant que de besoin, notamment en cas d'incident de
sécurité ou d'évolutions majeures du contexte métier, technique ou
organisationnel », so the two cases became the only triggers; and 15.3-EE read
« La stratégie teste » where the row says « vise à tester ». Every word left
was in the row. Both titles, their questionnaire headings and the 16.4
question now keep the qualifier.

**Closed from the list left open above.** The corpus is compared with the PDF
row by row (first item), and the wrong titles and the three surfaces that
copied them are corrected (third item), with the two exceptions below.

**Not done.**
- The course is corrected in its source; learners see it once it is seeded
  again (`apps/core-api/scripts/seed-foundations-native-course.ts`).
- The documentation score still credits the encryption policy to group 7.B.
  No measure of 7.B mentions encryption, which is in 2.B.5, 8.1, 8.5-EE and
  19.10-EE to 19.12-EE; the ANSSI's correspondence table does list objective 7
  under art. 21.2.h. Moving the credit moves scores.
- Reglyze's own ReCyF self-assessment (`infra/scripts/self-compliance/recyf/`)
  was written against the old titles: its notes for 2.B.2 to 2.B.4 describe
  the encryption, access-control and effectiveness policies, which the PDF
  puts under 2.B.5. Its scores need the same reading.
- The two rows where a column contradicts the identifier stay as the section
  above leaves them, and the ANSSI's own change-tracking document says why:
  « Suivi des modifications ReCyF v2.4 vers v2.5 », in struck and underlined
  form, 48 pages watermarked « VERSION DE TRAVAIL », PDF created 2026-03-18,
  SHA-256 45e81085e45cfb1431168ca7cf435e82e1e060d1e38ba86c35dd0ff703f49581,
  https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_Suivi%20des%20modifications%20ReCyF%20v2.4%20vers%20v2.5-vfinale.pdf,
  retrieved 2026-11-19 and read on the page images. Between v2.4 and v2.5 it
  changes three « attendu d'une EI » cells and renames no identifier:
  - 14.5-EE (page 28): « Non » struck, « Oui » inserted. The measure's text
    and objective 14's statement do not change.
  - 12.6-EI/EE (page 26): « Oui » struck, « Non » inserted. Its text changes
    too: « produits » and « dans le cadre de la gestion des incidents » are
    struck and « dont elle dispose » inserted, so the entity keeps « les
    relevés techniques dont elle dispose »; « hors ligne » is struck from the
    second sentence.
  - 11.A.5-EI/EE (page 23): « Non » struck, « Oui » inserted, so this column
    now agrees with its identifier.

  The two contradictions are therefore the ANSSI's last written decisions,
  not slips left from v2.4, and the corpus keeps following the columns: 14.5
  for both classes, 12.6 for essential entities only. Objective 14's second
  paragraph still reserves the « retours d'expérience » to essential entities
  ("Les [entités essentielles] mettent en œuvre des retours d’expérience"…);
  for an important entity, 14.5 can serve as a means of the first paragraph,
  preparing for and responding to crises. Only the ANSSI, or the final
  version, can confirm that reading.





## 2026-11-19: the ANSSI's controls (art. 29) and the designation (art. 10) in both texts

<!-- meta: theme=scoping,sanctions; type=law-misread,wrong-citation,surface-inconsistency; date=2026-11-19; surfaces=ui,data; guard=apps/web/test/fr-diagnostic-supervision.test.ts,packages/regulatory-data/test/fr-controls-follow-both-texts.test.ts -->

The section of 2026-11-17 on « the supervision of the two classes » read art. 29
in the text of the sitting of 10 November 2026 only, and the French diagnostic
(`apps/web/src/components/diagnostic/fr-config.ts`) was written from it
(#1258). Read on 2026-11-19 against the Sénat's text as well (T.A. n° 78 of
12 March 2025, `docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt`),
art. 29 differs in three places, and the diagnostic gave the Assemblée's
version as « the bill's ». In the quotes, the page numbers and the private-use
glyphs of the PDFs are left out.

### Article 29 in the two texts

| Fact | Sénat (T.A. n° 78) | Assemblée nationale (sitting of 10 November 2026) |
|---|---|---|
| 1° to 4° | "1° Inspections sur place et contrôles à distance ;" / "2° Audits de sécurité réguliers et ciblés réalisés par l’autorité nationale de sécurité des systèmes d’information ;" / "3° Scans de sécurité ;" / "4° Audits en cas d’incident important ou d’une violation des obligations mentionnées à l’article 26." | the same four forms, each opened by an article (« Des inspections », « Des audits »...); its 4° names the ANSSI as the auditor |
| 2° bis | "2° bis (nouveau) Audits de sécurité réguliers et ciblés réalisés par un organisme indépendant désigné par l’autorité nationale de sécurité des systèmes d’information ;" | "2° bis Des audits de sécurité réguliers et ciblés réalisés par un prestataire de service qualifié par l’autorité nationale de sécurité des systèmes d’information que la personne contrôlée choisit ou des essais et des analyses réalisés par un organisme indépendant désigné par cette autorité ;" |
| 5° | none: the list ends at 4° | "5° (nouveau) Des audits réalisés par un prestataire de service qualifié par l’autorité nationale de sécurité des systèmes d’information, que la personne contrôlée choisit, en cas d’incident important ou de violation des obligations mentionnées au même article 26." |
| Important entities | no such paragraph. « importante » occurs nowhere in the chapter « De la supervision » before its section 3, the sanctions | "À l’égard des entités importantes, les mesures mentionnées aux 1° à 4° du présent article ne sont mises en œuvre que lorsque l’autorité nationale de sécurité des systèmes d’information dispose d’éléments de preuve, d’indications ou d’informations selon lesquels l’entité ne respecte pas les obligations qui lui incombent en application du présent titre." |
| Who pays | "Celui des mesures mentionnées au 2° bis est à la charge de la personne contrôlée sauf, lorsque les circonstances l’exigent, si l’autorité nationale de sécurité des systèmes d’information en décide autrement." | "Celui des mesures mentionnées aux 2° bis et 5° est à la charge de la personne contrôlée sauf, lorsque les circonstances l’exigent, si l’autorité nationale de sécurité des systèmes d’information en décide autrement." |

So in both texts the ANSSI may inspect, audit and scan, and the entity pays
for the audits of 2° bis unless the ANSSI decides otherwise. Who carries out
those audits differs: an independent body the ANSSI designates in the
Sénat's text, a provider it has qualified and the entity chooses in the
Assemblée's. Only the Assemblée's text limits the controls of an important
entity to the cases where the ANSSI holds evidence, indications or
information of a breach, as Article 33(1) of the directive does, and only it
has the audit of 5° after a significant incident. Art. 31 (the measures that
follow a control) names neither class in either text, and the power of art. 33
to suspend a certification or an authorisation is, in both, for essential
entities (the Assemblée's text adds the persons that art. L. 1333-2 of the code
de la défense keeps out of that class).

### The designation, read in the same two texts

The French scope tree (`packages/regulatory-data/src/nis2-mappings/scope/fr.yaml`)
has the ANSSI designate entities « via PJL art. 9 ». Neither text says so.

| Fact | Where | Verbatim |
|---|---|---|
| Who designates an entity, whatever its size | art. 10 in the Sénat's text; art. 10, I, in the Assemblée's, whose new II lets the Premier ministre exempt some persons from obligations of art. 14 and 17 | Sénat: "Outre les entités mentionnées aux articles 8 et 9, le Premier ministre peut désigner par arrêté comme entité essentielle ou comme entité importante une entité exerçant une activité relevant d’un secteur d’activité hautement critique ou critique, quelle que soit sa taille, sous réserve de justifier cette désignation au regard de l’un des critères suivants :". The Assemblée's text adds, after « le Premier ministre », "après avis des ministres compétents pour les secteurs d’activité mentionnés à l’article 7" |
| Operators of electronic communications are essential from a size | art. 8, 3°, both texts | "3° Les opérateurs de communications électroniques qui emploient au moins 50 personnes ou dont le chiffre d’affaires annuel et le total du bilan annuel excèdent chacun 10 millions d’euros ;" |

### What changed

| Surface | Said | Says now |
|---|---|---|
| `fr-config.ts`, the three verdicts of an essential entity | « réalisés par elle ou, en principe à vos frais, par un prestataire qu'elle a qualifié et que vous choisissez (art. 29 du projet) » | « réalisés par elle ou, en principe à vos frais, par un tiers : un organisme indépendant qu'elle désigne selon le texte du Sénat, un prestataire qu'elle a qualifié et que vous choisissez selon celui de l'Assemblée nationale (art. 29 du projet) » |
| `fr-config.ts`, the two verdicts of an important entity | « L'ANSSI ne procéderait à des inspections, audits ou scans de sécurité qu'au vu d'éléments de preuve, d'indications ou d'informations d'un manquement ; [...] (art. 29 du projet). » | « Selon le texte de l'Assemblée nationale, l'ANSSI ne procéderait [...] en principe à vos frais. Le texte du Sénat ne pose pas cette condition : l'ANSSI pourrait vous contrôler sous les mêmes formes qu'une entité essentielle (art. 29 du projet). » |
| `fr-config.ts`, the reasoning of a large company of an Annex II sector | « inspections, audits et scans de l'ANSSI seulement au vu d'éléments de preuve [...] (art. 29 du projet) » | the same, opened by « selon le texte de l'Assemblée nationale » and closed by « le texte du Sénat ne pose pas cette condition » |
| `countries/fr.yaml`, directive art. 32, national art. 29 | the Sénat's 2° bis only, « 1° à 4° » | both 2° bis, the Assemblée's 5°, and who pays |
| `countries/fr.yaml`, directive art. 33 | « Le PJL ne distingue pas formellement [...], mais la supervision des entités importantes est en pratique EX POST » | national art. 29, with the Assemblée's paragraph quoted and the Sénat's text without it; art. 31 « ne distingue pas les deux catégories, dans aucun des deux textes »; the note gives the condition of art. 29 as the Assemblée's |
| `scope/fr.yaml` | five kinds of reference that do not match the two texts: the thresholds « PJL art. 7 », the designation « par l'ANSSI » at art. 9, operators of electronic communications with no size, the directive's points f), c) and d) for trust services, registries and DNS, and « ex ante » / « ex post » | a warning at the head of the file, as `scope/de.yaml` has. No production code reads the tree (`getScope()` has no caller outside its tests; `docs/ORIENTATION.md`), so its text is left as it was |

### Guard

`apps/web/test/fr-diagnostic-supervision.test.ts` now reads art. 29 in both
archives: the Sénat's 2° bis by an independent body, no 5°, and no
« importante » in its chapter on supervision before the sanctions; the
Assemblée's 2° bis, 5° and condition. Then it runs the widget over every answer
it offers: each sentence that gives the condition or a provider the entity
chooses names the Assemblée's text, and its verdict names the Sénat's.
`packages/regulatory-data/test/fr-controls-follow-both-texts.test.ts` reads the
same quotes and art. 8, 3°, and art. 10 of both texts, then the national
mapping of directive art. 32 and 33 and the warning of the scope tree.

### Left open

- The pages lane: the fiche (`apps/web/src/lib/countries/france.ts`, the tier
  of important entities), `/fr/faq` and `/fr/entites-essentielles-importantes`
  (the answer and the card) give the Assemblée's condition and provider as the
  bill's. Their owner was told on 2026-11-19.
- The scope tree keeps its wrong references until something reads it.

## 2026-11-19: the fiche and two pages gave the Assemblée's limit on the controls of important entities as the bill's

<!-- meta: theme=sanctions; type=status-error,law-misread,test-pinned; date=2026-11-19; surfaces=ui,marketing; guard=apps/web/test/fr-supervision-follows-the-bill.test.ts -->

The section of 2026-11-17 on the tiers and the supervision of the French pages
read art. 29 in the text of the sitting of 10 November 2026 alone. The fiche
(`apps/web/src/lib/countries/france.ts`, its two tiers), `/fr/faq`
(« Suis-je une entité essentielle ou importante ? ») and
`/fr/entites-essentielles-importantes` (the answer « Quelle est la différence
entre entité essentielle et entité importante ? » and the two cards) then gave
that text's limit on the controls of important entities as « du projet », and
the guard pinned it so. The bill has two texts, and the Senate's has no such
limit. Both were read again on 2026-11-19, in
`docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt` and
`docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt`. The
section « 2026-11-19: the ANSSI's controls (art. 29) and the designation
(art. 10) in both texts » records the same reading for the diagnostic and the
mappings. The private-use glyphs the PDFs' text carries before some items are
left out of the quotes.

| Fact | Where | Verbatim |
|---|---|---|
| The Senate's 2° bis: audits by a body the ANSSI designates, at the inspected entity's expense | Senate's text, art. 29, 2° bis and last paragraph | "2° bis (nouveau) Audits de sécurité réguliers et ciblés réalisés par un organisme indépendant désigné par l’autorité nationale de sécurité des systèmes d’information ;" / "Celui des mesures mentionnées au 2° bis est à la charge de la personne contrôlée sauf, lorsque les circonstances l’exigent, si l’autorité nationale de sécurité des systèmes d’information en décide autrement." |
| The Senate's art. 29 ends on its 4°: no 5°, and no word on important entities | Senate's text, art. 29, 4° | "4° Audits en cas d’incident important ou d’une violation des obligations mentionnées à l’article 26." |
| The Senate's chapter on supervision first names important entities in art. 37, on fines | Senate's text, chapter III, art. 37 | "2° À l’encontre des entités importantes, à l’exception des administrations de l’État et de ses établissements publics administratifs, [...]" |
| The Assemblée's limit | text of the sitting, art. 29, paragraph after 5° | "À l’égard des entités importantes, les mesures mentionnées aux 1° à 4° du présent article ne sont mises en œuvre que lorsque l’autorité nationale de sécurité des systèmes d’information dispose d’éléments de preuve, d’indications ou d’informations selon lesquels l’entité ne respecte pas les obligations qui lui incombent en application du présent titre." |
| The Assemblée's 5°, outside the limit | text of the sitting, art. 29, 5° | "5° (nouveau) Des audits réalisés par un prestataire de service qualifié par l’autorité nationale de sécurité des systèmes d’information, que la personne contrôlée choisit, en cas d’incident important ou de violation des obligations mentionnées au même article 26." |

| Surface | Said | Says now |
|---|---|---|
| The fiche, essential entities | « … procéder à des scans de sécurité (art. 29 du projet). » | « … (art. 29 du projet, dans le texte du Sénat comme dans celui de l'Assemblée nationale). » |
| The fiche, important entities | « Inspections, audits et scans de l'ANSSI seulement au vu d'éléments de preuve, d'indications ou d'informations d'un manquement ; un incident important peut aussi donner lieu à un audit par un prestataire qualifié que l'entité choisit (art. 29 du projet). » | « Le texte du Sénat ne distingue pas les deux catégories pour ces contrôles (art. 29). Dans celui sur lequel l'Assemblée nationale a voté le 17 novembre 2026, inspections, audits et scans de l'ANSSI ne les visent qu'au vu d'éléments de preuve, […] (art. 29). » |
| `/fr/faq`, the answer | « … contrôlées seulement au vu d'éléments de preuve, […], ou par un audit en cas d'incident important (art. 29 du projet). » | the Senate's text first, then the Assemblée's limit and its 5°, each named |
| `/fr/entites-essentielles-importantes`, the answer | « ces contrôles ne les visent qu'au vu d'éléments de preuve, […] (art. 29 du projet) » | the same split as on `/fr/faq` |
| `/fr/entites-essentielles-importantes`, the two cards | « (art. 29 du projet) » on both; « Contrôles seulement au vu d'éléments de preuve, […] » | essential: both texts named; important: « Dans le texte de l'Assemblée nationale, contrôles seulement au vu […] (art. 29). Le texte du Sénat ne fait pas cette distinction. » |

Arts. 8, 1° and 9, 1° give companies the same size criteria in both texts
(essential: from 250 persons, or a turnover above 50 million euros and a
balance sheet above 43 million euros, in a highly critical sector; important:
from 50 persons, or a turnover and a balance sheet each above 10 million
euros), so the tiers' definitions stand.

The other articles of the bill that these surfaces cite were read in both
texts on the same day: art. 8, 14, 17, 25, 31, 33 and 37. Each sentence that
cites them holds in both, or names the text that says it. Both texts give the
warning, the orders and the daily penalty of at most 5 000 euros (art. 31),
the end of the procedure or the referral to the commission des sanctions
(art. 33), the fines and the exclusion of public bodies from them (art. 37 I
and II), the ban on directors of an essential entity in art. 37 V, and the
regions, departments and municipalities above 30 000 inhabitants as essential
entities (art. 8, 7°, b)). The software publishers (art. 8, 6°), the GDPR
notification through the ANSSI (art. 17 V), the two conditions of the ban,
and the levers that only the Assemblée's text adds were already given to the
text that has them.

### Guard

`apps/web/test/fr-supervision-follows-the-bill.test.ts`, which read the text
of the sitting alone, now reads chapter III and art. 29 in both archives: the
Senate's 2° bis, 4° and cost paragraph, and no important entity in its art. 29
nor before its art. 37; the Assemblée's limit and 5°, and no important entity
before its art. 37 outside art. 29. It then reads every French surface of the
bill (the fiche and every page under `/fr`): each of the four statements of the
limit must name the Assemblée nationale in the 200 characters before it, and
the Senate's text within 400 characters of it. A mutation run made ten
changes, one at a time: each surface back to its old text, the Assemblée's
name or the Senate's sentence removed from the card, a new statement of the
limit with no text named, « le projet » for the Senate's text, and the Senate's
archive made to name important entities in its art. 29. The guard failed on
each; two unrelated edits passed.

## Defect: the ReCyF called « non obligatoire par défaut », objectives 16 to 20 named « Sécurité avancée », objective 5 under Protection and an ISO 27001 means for objective 17 (fixed 2026-11-20)

<!-- meta: theme=framework; type=fabrication,overclaim,wrong-citation,surface-inconsistency,i18n,test-pinned; date=2026-11-20; surfaces=data,ui,marketing,i18n,docs,test; guard=apps/web/test/recyf-surfaces-follow-the-v25.test.ts -->

**Why.** The section of 2026-11-19 read the ReCyF's measures, groups and
rappels. The surfaces that describe the référentiel as a whole had not been
read against it: the page `/fr/mesures-recyf-conformite`, the answer « Qu'est-ce
que le ReCyF et est-il obligatoire ? » on `/fr/faq`, on
`/fr/entites-essentielles-importantes` and in the fiche
(`apps/web/src/lib/countries/france.ts`), the fiche's description and
structure, the diagnostic's next step for essential entities, the data
(`recyf.yaml`, `soft-law/fr.yaml`) and the dashboard. They were read on
2026-11-20.

**Source read.** The same PDF (SHA-256 `cf2ddcc7…cc12be94`) and its archived
text, `docs/research/eur-lex/fr-anssi-recyf-v2.5-2026-03-17.txt`. A line's
page is the number printed under the next running footer. The table p. 44 is
in the text: its rows in the PDF's order, each pillar's name on the middle
line of its rows. The image of the page shows the same cells, objective 5
inside Gouvernance: it is printed last in that cell, after 16 and 17, and the
cell's lower border runs under its row, so the order of the rows alone does
not place it.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The objectives are the obligation the décret fixes | « Présentation du document », p. 3 | "L’objectif de sécurité est l’obligation fixée par le décret pris en application de l’article 14 du PJL à laquelle doit se conformer l’entité."; "Son atteinte est obligatoire." | ✅ |
| The acceptable means are optional, save art. 16 of the bill, and serve as a defence in a control | same | "Ces moyens acceptables de conformité ne sont pas d’application obligatoire (sauf cas particuliers prévus à l’article 16 du PJL) mais permettent aux entités qui décideraient de les appliquer de pouvoir se prévaloir de leur mise en œuvre pour démontrer leur atteinte des objectifs de sécurité." | ✅ |
| Proportionality: objectives 16 to 20 for essential entities only, and each means says whom it concerns | same | "En application du principe de proportionnalité, les objectifs 16 à 20 ne sont applicables qu’aux EE."; "il est précisé pour chaque Moyen acceptable de conformité s’il concerne les EE et/ou les EI." | ✅ |
| Two parts, titled by whom they apply to | p. 7 and p. 30 | "OBJECTIFS DE SECURITE APPLICABLES AUX ENTITÉS IMPORTANTES ET ESSENTIELLES"; "OBJECTIFS DE SECURITE APPLICABLES AUX ENTITÉS ESSENTIELLES" | ✅ |
| Four pillars, objective 5 in Gouvernance | « Répartition des objectifs dans le modèle Gouvernance / Protection / Défense / Résilience », p. 44 | Gouvernance: 1, 2, 3, 4, 16, 17, 5; Protection: 6 to 11, 18, 19; Défense: 12, 20; Résilience: 13, 14, 15 | ✅ |
| A certified ISO/CEI 27001:2022 SMSI is an acceptable means for objective 2, on the certified systems | objective 2, p. 8 | "… (SMSI) certifié conforme aux exigences prévues dans la norme ISO/CEI 27001:2022 pour démontrer le respect de cet objectif sur les systèmes d’information couverts par la certification." | ✅ |
| and for objective 16, on the certified systems, beside a PACS | objective 16, p. 30 | "… pour démontrer le respect de cet objectif par les systèmes d’information couverts par la certification."; "… du recours à une prestation d’accompagnement et de conseil en sécurité (PACS), qualifiée par l’Agence nationale de sécurité des systèmes d’information …" | ✅ |
| Objective 17's only acceptable means is a PASSI audit | objective 17, p. 32 | "Les entités essentielles peuvent se prévaloir lors d’un contrôle du recours à une prestation d’audit en sécurité des systèmes d’information (PASSI), qualifiée par l’Agence nationale de la sécurité des systèmes d’information …" | ✅ |
| « 27001 » appears nowhere else | the whole text | two occurrences, in objectives 2 and 16 | ✅ |

**What changed.**

| Surface | Said | Says now |
|---|---|---|
| `/fr/mesures-recyf-conformite`, title, description, hero, caveat, FAQ | « 20 objectifs en 4 domaines (… sécurité avancée EE) »; « non obligatoire par défaut mais opposable »; « Une vingtaine… quatre domaines… surtout des entités essentielles »; « cartographié avec ISO/IEC 27001 » | 20 objectives and their acceptable means; the objectives an obligation once the décret is made, the means optional save art. 16 of the bill; no final version before the transposition is voted and a consultation held, as the fiche says, and the ANSSI's « susceptible d'ajustements » quoted from MesServicesCyber |
| same, the list of objectives | four « domaines »: Gouvernance 1-5, Protection 6-11, « Défense-résilience » 12-15, « Sécurité avancée » 16-20 « attendus surtout des entités essentielles »; the titles of 10 and 18 cut short | the four pillars of p. 44, the data's whole titles, objectives 16 to 20 marked « entités essentielles » |
| same, ISO and proportionality | « cartographié avec ISO/IEC 27001 »; an effort proportioned « à la taille, à la maturité et aux ressources » | a certified SMSI for objectives 2 and 16 on the certified systems, a PASSI for 17; proportionality as p. 3 gives it |
| `/fr/faq`, `/fr/entites-essentielles-importantes`, the fiche's FAQ | « … non obligatoire par défaut, mais … » | the obligation and the means as p. 3 gives them |
| The fiche, description and structure | « Non obligatoire par défaut, il est opposable »; « Une vingtaine d'objectifs … un principe de proportionnalité adaptant l'effort attendu à la maturité et aux ressources de l'entité » | the obligation and the means; 20 objectives in four pillars, 16 to 20 for essential entities only, each means saying whom it concerns |
| The diagnostic, essential entities | « (y compris la sécurité avancée, objectifs 16-20) » | « y compris les objectifs 16 à 20, qui ne s'appliquent qu'aux entités essentielles » |
| `recyf.yaml`, the block of 16 to 20, and the dashboard's constant (`apps/web/src/lib/recyf-shape-check.ts`) | « Sécurité avancée EE » | the part's title, « Objectifs de sécurité applicables aux entités essentielles » |
| `recyf.yaml`, objective 5 | Protection, in `pillar` and in `pillar_model` | Gouvernance |
| `recyf.yaml`, objective 17 | `iso_27001_2022_acceptable: true`, with a basis quoted as the ANSSI's that the PDF does not contain, and an entry in `iso_correspondences`, so the public table of the country pages showed it in its ISO 27001 column and the assessment showed the hint | no flag, no entry; a comment names the PASSI |
| `recyf.yaml`, objective 16 | the quote stopped at « de cet objectif. », dropping « par les systèmes d’information couverts par la certification »; the public basis gave no scope; « p. 30-31 » | the whole sentence; the public basis names the certified systems, as objective 2's does; p. 30 |
| `soft-law/fr.yaml`, summary | « Structure en 4 blocs (Gouvernance 1-5 / Protection 6-11 / Défense et résilience 12-15 / Sécurité avancée EE 16-20) » | 20 objectives in four pillars (p. 44), 1 to 15 for important and essential entities, 16 to 20 for essential entities only (p. 3) |
| The dashboard's « EE only » line, 22 languages | « … (entités essentielles), sécurité avancée. » and its translations | the line ends with its parenthesis, or with the word that closes the sentence in its language (Estonian « kohta ») |
| `packages/regulatory-data/test/acceptable-means.test.ts`, `framework-native-structure.test.ts` | expected objectives 2, 16 and 17 | 2 and 16 |
| `tests/integration/national-objective-scores.spec.ts`, the native tree served by the API | « means on 2/16/17 » | 2 and 16 |
| ADR 0035, its description of the product | « ReCyF objectives 2/16/17 → ISO 27001:2022 SMSI / PACS qualifié » | 2 and 16, PACS for 16, with the date of the change |
| Reglyze's own ReCyF self-assessment (`infra/scripts/self-compliance/recyf/scores.json`), the reason objectives 16 to 20 are not scored | « Objectifs « Sécurité avancée EE » — réservés aux entités essentielles (proportionnalité, art. 14 PJL) » | the part's title (p. 30) and the proportionality of p. 3 |
| This file, « Applicability model » | « Objectives 16-20 («Sécurité avancée EE») » | the part's title |

**Not changed, and why.**

- The dashboard keeps its four blocks, three of them for objectives 1 to 15
  under Gouvernance, Protection and « Défense-résilience »: a view by
  applicability, which the comments of `recyf.yaml` now call Reglyze's. Its
  section subtitle says, in 22 languages, that the block names are proper
  names of the ReCyF; the ReCyF has two pillars there, Défense (12, 20) and
  Résilience (13 to 15). Rewriting that sentence needs a native reading in
  each language, so it is left for its own change.
- « liste les mesures recommandées par l’ANSSI pour atteindre les objectifs de
  sécurité fixés par NIS 2 » is the ANSSI's own sentence on MesServicesCyber
  (`docs/research/eur-lex/fr-anssi-messervicescyber-nis2-2026-11-16.txt`,
  l. 63-64). The pages now define the ReCyF as p. 3 does, but that sentence is
  not contradicted, and the guard does not ban it.
- The French course (`marketing/training/foundations-recyf/`) already said
  « 20 objectifs de sécurité, répartis en quatre volets : gouvernance,
  protection, défense, résilience », with objectives 16 to 20 for essential
  entities only (corrected on 2026-11-16). The guard now reads it.
- The product documentation (`apps/docs/content/*/gap-assessment.mdx`) already
  said "mandatory security objectives … plus recommended measures … a
  recognised way to demonstrate compliance", which p. 3 supports.

### Guard

`apps/web/test/recyf-surfaces-follow-the-v25.test.ts` reads the archive before
each surface: the sentences of p. 3 and their page; the two part titles, their
pages (7 and 30) and the objectives under each; the table p. 44, whose pillars
it derives from the position of their names, and its titles; and each
objective's section, to find which acceptable means name ISO/CEI 27001 (those
of 2 and 16, under « MOYENS ACCEPTABLES DE CONFORMITE », with the certified
systems) and objective 17's PASSI. It then holds the data to the archive
(`pillar_model` and each `pillar`, every title, the objectives for essential
entities only, the block of 16 to 20 and the dashboard's constant, the public
table's ISO column with the page and the scope of each basis, the quotes of
objectives 2 and 16 word for word), the page's list and its FAQ sentence to
the table, and the four answers to the obligation. It sweeps every source
that names the ReCyF under `apps/*/src`, `packages/*/src`, the courses
(`marketing/training`) and Reglyze's self-assessments
(`infra/scripts/self-compliance`), comments aside, for seven phrases the text
contradicts, and the dashboard line in every language. A mutation run put 23
defects back one at a time: each surface's old
text, objective 5's pillar in either field, objective 17's ISO entry, its flag
or its applicability, a title cut short in the page or in the data, the EE
mark, the FAQ sentence, the fragment in the French line and in the Dutch one,
the scope or the page of a basis, the cut quote, the diagnostic, the
soft-law summary and the self-assessment's reason. The guard failed on each,
and passed before and after.

## Defect: French incident plans gave no notification delay, and ruled out the CERT-FR that the ANSSI's page names (found and fixed 2026-11-22)

<!-- meta: theme=incident,documents; type=deadline-model,overclaim; date=2026-11-22; surfaces=prompt,doc-gen; guard=packages/regulatory-data/test/fr-incident-notification-follows-article-17.test.ts,apps/ai-service/test/fr-prompt-anchor-parity.test.ts -->

**Why.** On 2026-11-22 the documents Mistral writes for French entities were
read as an auditor reads them, generated through the production route for an
invented manufacturer classified as an important entity. The incident plan's
notification step said: « Morvanel Composites SAS notifie l'ANSSI via le
portail MesServicesCyber, qui constitue le canal de notification. Le
correspondant notification ANSSI effectue la déclaration dans les délais
réglementaires applicables. » No delay, no starting point, no criterion of an
important incident. Both causes were ours:

- the legal frame spliced into every French document
  (`packages/regulatory-data/src/doc-corpus/legal-frames.ts`) stated art. 14,
  15 and 37 of the bill, and not art. 17;
- the incident-plan prompt gave no delay and allowed no legal reference it did
  not give. It also told the model that this portal « est le canal de
  notification, et non le CERT-FR ».

**Sources read on 2026-11-22.**

- Art. 17, whole, in the two texts of the bill archived in the repository: the
  Sénat's, T.A. n° 78, `docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt`,
  and the Assemblée's, `docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt`.
  The bill is not promulgated (section of 2026-11-17 above).
- The ANSSI's page https://messervices.cyber.gouv.fr/nis2: its text, archived on
  2026-11-16 (`docs/research/eur-lex/fr-anssi-messervicescyber-nis2-2026-11-16.txt`),
  read again in full; its HTML, downloaded on 2026-11-22 for the targets of its
  links (`docs/research/eur-lex/fr-anssi-messervicescyber-nis2-links-2026-11-22.txt`).

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| Who notifies whom, and what | art. 17, first paragraph (« I » in the Assemblée's text only) | « Les personnes mentionnées à l’article 14 notifient sans retard injustifié à l’autorité nationale de sécurité des systèmes d’information tout incident ayant un impact important sur la fourniture de leurs services. » | ✅ both texts |
| The criteria of an important incident | art. 17, 1° and 2° | « 1° Il a causé ou est susceptible de causer une perturbation opérationnelle grave des services ou des pertes financières pour la personne concernée ; 2° Il a affecté ou est susceptible d’affecter d’autres personnes physiques ou morales en causant des dommages matériels, corporels ou moraux considérables. » The Assemblée writes « des pertes financières significatives ». | ✅ |
| a) the initial notification | art. 17, a) | « Sans retard injustifié et au plus tard dans les vingt-quatre heures après avoir eu connaissance de l’incident important, une notification initiale qui, le cas échéant indique si l’incident important est susceptible d’avoir été causé par des actes illicites ou malveillants ou s’il pourrait avoir un impact en dehors du territoire national » (the Assemblée: « au plus tard vingt-quatre heures ») | ✅ |
| b) the intermediate notification | art. 17, b) | « Sans retard injustifié et au plus tard dans les soixante-douze heures après avoir eu connaissance de l’incident important, une notification intermédiaire qui, le cas échéant, met à jour les informations mentionnées au a, et fournit une évaluation initiale de l’incident important, y compris de sa gravité et de son impact, ainsi que des indicateurs de compromission lorsqu’ils sont disponibles. » (the Assemblée: « au plus tard soixante-douze heures », and « qui met à jour les informations mentionnées au a du présent II », without « le cas échéant ».) The 24 hours of the trust service providers: section of 2026-11-17 above. | ✅ |
| c) the report on request | art. 17, c) | « À la demande de l’autorité nationale de sécurité des systèmes d’information, un rapport sur les mises à jour pertinentes de la situation » | ✅ both texts |
| d) and e) one month | art. 17, d) and e) | « Au plus tard un mois après la notification intermédiaire mentionnée au b, un rapport final, sous réserve que l’incident soit traité » ; « Dans le cas contraire, un rapport d’avancement, au plus tard un mois après la notification intermédiaire mentionnée au même b, devant être complété par un rapport final dans un délai d’un mois après le traitement de l’incident. » (the Assemblée: « mentionnée au b du présent II » in d); « qui doit être complété […] à compter du traitement » in e)) | ✅ |
| The recipients of the services | art. 17 (Sénat); art. 17 III (Assemblée) | Sénat: « Le cas échéant, les entités essentielles et importantes notifient sans retard injustifié : – les incidents importants ayant un impact direct sur les destinataires de leurs services » ; the Assemblée names them as the addressees: « …notifient sans retard injustifié aux destinataires de leurs services : 1° Les incidents importants ayant un impact direct sur les destinataires de leurs services » | ✅ |
| A decree sets the procedure, and the criteria for appraising an incident | last paragraph of art. 17 (« VI » in the Assemblée's text) | « Un décret en Conseil d’État fixe les modalités d’application du présent article. Il précise notamment la procédure applicable et les critères d’appréciation des caractères importants et critiques des incidents et vulnérabilités. » (the Assemblée: « détermine », and « du caractère important et critique des incidents et des vulnérabilités ») | ✅ both texts, the sentence in art. 17 |
| The ANSSI's page, part « La déclaration d’incidents » | text archived 2026-11-16 | « Les entités concernées par NIS2 devront, par ailleurs, signaler à l’ANSSI leurs incidents de sécurité ayant un impact important et fournir des rapports concernant l’évolution de la situation. », then the link « Déclarer un incident » | ✅ |
| The ANSSI's page, part « Réagir à un incident » | same | « Agissez et signalez à l'ANSSI vos incidents de sécurité et sollicitez une assistance. », resource « Faire une déclaration d'incident au CERT-FR » | ✅ |
| Where the two links lead | HTML of the page, 2026-11-22 | « Déclarer un incident » → `https://club.ssi.gouv.fr/#/declarations` ; « Faire une déclaration d'incident au CERT-FR » → `https://club.ssi.gouv.fr/#/declaration-incident` | ✅ the targets; the site behind them, a JavaScript application, was not opened |

« Et non le CERT-FR » said the opposite of the ANSSI's own page: one of its two
incident links is « Faire une déclaration d'incident au CERT-FR », and both lead
to the same site.

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| The legal frame of every French document | art. 14, 15 and 37 | a bullet on art. 17: the criteria, a) to e) in the Sénat's words with « l'ANSSI » for the authority, the Assemblée's « significatives », the trust service providers' 24 hours, the recipients, the decree and the two things it will set (the procedure, the criteria for appraising important and critical incidents) |
| The French incident-plan prompt | « …ainsi que la notification à l'ANSSI via le portail MesServicesCyber, qui est le canal de notification, et non le CERT-FR. » | the five notifications, in order, « avec leurs délais et leur point de départ tels qu'ils sont écrits ici », presented as the steps of the bill, adopted by the Sénat and then, in a different version, by the Assemblée nationale at first reading on 17 November 2026, and not yet final, whose procedure and criteria for appraising an important incident a decree will set; the criteria of the 1° and the 2°, which the qualification of measure 12.3-EI/EE applies; the two links as the page labels them |

The frame and the prompt read the same constants (`legal-frames.ts`):
`FR_BILL_IMPORTANT_INCIDENT`, `FR_BILL_INCIDENT_NOTIFICATIONS`, and for the
bill's stage `FR_BILL_STAGE`, whose reading date the frame's status line also
reads. Their comment lists where they depart from the Sénat's words:
« l'ANSSI » for the authority; « l'entité concernée » for « la personne
concernée », which a French reader takes for the GDPR's data subject; the 1°
and the 2° joined in one sentence; a comma after « le cas échéant » in a), as
the Assemblée has it; and the trust service providers named, for « les
entités mentionnées au 4° de l'article 8 et au 3° de l'article 9 ».

**Corrected in review, before merge.** The first version of the prompt
presented the steps as those of « le texte adopté, en attente de
promulgation », and the plan measured that morning copied the words. Wrong:
two different texts are adopted, and the next step is a commission mixte
paritaire (section of 2026-11-17 above; `countries-seo.ts` was corrected for
« awaiting promulgation » then). That version also stopped the decree at « la
procédure applicable », and paraphrased « mentionnées au a », « mentionnée au
b » and « mentionnée au même b » in b), d) and e). The citation rule's « au
sens du texte adopté », which did not say which text, became « au sens du
projet de loi « Résilience » », and the frame's heading « Obligations prévues
par le texte adopté » became « Obligations prévues par le projet de loi ».

**Measured** through the production route with Mistral, case FR-irp of
`tools/golden-set/quality.mts`. Before: « dans les délais réglementaires
applicables », and no delay anywhere. After, with the review's corrections: a
section « Notification des incidents importants à l'ANSSI » that opens on the
bill's stage (« adopté par le Sénat puis, dans une version différente, par
l'Assemblée nationale en première lecture le 17 novembre 2026. Ce texte n'est
pas encore définitif ; un décret en Conseil d'État en fixera la procédure et
les critères d'appréciation du caractère important des incidents »), gives
the starting point of the delays, then the five steps with their delays as the
text writes them, and the two links; the criteria among the definitions. The
legal section of both FR-irp and FR-isp carries the decree's whole second
sentence, and neither document says « en attente de promulgation ».

### Guard

- `packages/regulatory-data/test/fr-incident-notification-follows-article-17.test.ts`
  reads art. 17 in both archives: sixteen facts, each in our words, held by the
  Sénat's text exactly and by the Assemblée's in its own words where they
  differ; the providers of art. 8, 4° and art. 9, 3°; the recipients and the
  decree. It then reads the frame of an important and of an essential entity,
  for two document types, and checks that the frame's status line and
  `FR_BILL_STAGE` give the same reading date and that neither calls the bill
  final. In the frame of three document types, it refuses « en attente de
  promulgation » and a « texte adopté » that does not name its chamber.
- `apps/ai-service/test/fr-prompt-anchor-parity.test.ts` reads the rendered
  incident-plan prompt: the five steps and the criteria, the same as the
  frame's; the bill's stage and the decree's criteria; the three labels, each
  found in the archived page; the CERT-FR only inside the ANSSI's own label.
  In every string of the French configuration, it refuses « en attente de
  promulgation » and a « texte adopté » that does not name its chamber (« par
  le Sénat » or « par l'Assemblée nationale »).

A mutation run, one change at a time: 72 hours made 48 in the steps (three
tests failed); the old sentence put back in the prompt (two failed). After the
review: « en attente de promulgation » back in the prompt (two failed) or in
`FR_BILL_STAGE` (one); « au sens du texte adopté » back in the citation rule
(one); the decree cut back to the procedure (two); b) paraphrased again
(three).

### Left open

- The French pages and the incident module use the directive's stage names
  (« alerte précoce », « notification d'incident »), the documents now the
  bill's (« notification initiale », « notification intermédiaire »). The
  section of 2026-11-17 leaves the choice to the final text; until then a
  reader meets both.
- A comment in `packages/regulatory-data/src/country-configs/incident-reporting.ts`
  says the ANSSI directs entities to MesServicesCyber « exclusively (FranceConnect
  Pro auth) ». The page shows no « FranceConnect » (2026-11-16), and its
  incident links lead to club.ssi.gouv.fr.

## Defect: French backup plans tied a backup's retention to accounting and tax law (found and fixed 2026-11-22)

<!-- meta: theme=documents; type=overclaim; date=2026-11-22; surfaces=prompt,doc-gen; guard=apps/ai-service/test/it-prompt-quotes-art-24-in-the-gazette-words.test.ts -->

**Why.** The rule on the document chain, which every document prompt carries,
ended « Justify retention periods by business, audit or records-retention
obligations, not by the risk analysis. » A model turns an invitation into a
claim. Through the production route, all six French backup plans Mistral Large
4 drafted tied a backup's retention to accounting or tax law, with durations
no prompt gives: « 12 mois | Obligations comptables, fiscales et d'archivage »,
« 7 ans (obligation de conservation comptable et fiscale) ».

**Sources.** None: the correction removes a tie the prompt invited, and
asserts no retention period. The prompts give no duration and name no
accounting or tax provision, and a backup is a copy kept to restore a system,
not the archive of the records it holds. The correction does not replace the
tie with another duration, and this section asserts no accounting or tax
period.

### What changed in the product

| Surface | Before | Now |
|---|---|---|
| The document-chain rule, in every document prompt (`apps/ai-service/src/lib/prompt-builder.ts`) | « Justify retention periods by business, audit or records-retention obligations, not by the risk analysis. » | « Backup retention periods are internal organizational choices, justified by the organization's restore and audit needs, not by the risk analysis. » It names backups only: every document type and every country gets the rule, and a law can set another retention period, such as the logs a Czech entity keeps for at least 18 months (`czechia.md`, vyhláška 409/2025 § 22(5)(c)) |
| The French backup plan, ReCyF (`apps/ai-service/src/lib/native-doc-prompts.ts`) | nothing on retention | ends « La durée de conservation des sauvegardes est un choix interne de l'organisation, motivé par ses besoins de restauration et d'audit : une sauvegarde n'est pas l'archive légale des documents qu'elle contient. » |
| The Italian rule on the document chain (same file) | « Le retention si giustificano con esigenze di business, audit o obblighi di conservazione documentale, non con l'analisi dei rischi. » | « Le durate di conservazione dei backup sono scelte interne dell'organizzazione, motivate dalle sue esigenze di ripristino e di audit, non dall'analisi dei rischi. » |

**Measured** through the production route with Mistral Large 4, case FR-backup
of `tools/golden-set/quality.mts`. Before: six plans of six tied the retention
to accounting or tax law. With the generic rule alone: two of six still put
accounting or tax data beside a duration (« 7 ans (contraintes comptables et
fiscales applicables à l'activité manufacturière) »). With the French sentence:
none of six. With the rule narrowed to backups, in review: none of four, and
each plan says the backup is not the legal archive.

### Guard

`apps/ai-service/test/it-prompt-quotes-art-24-in-the-gazette-words.test.ts`:
the rule, and no records-retention invitation, in the French, Italian, German
and Polish backup-plan prompts; in three Czech prompts, the rule and no
retention period other than a backup's called a choice; the French sentence in
the French backup plan; the Italian sentence in the Italian one.



## 2026-12-14: the text of the commission mixte paritaire, read against both first readings; citations realigned

<!-- meta: theme=statute,incident,sanctions,governance; type=stale-statute; date=2026-12-14; surfaces=data,prompt,doc-gen,mcp; guard=packages/regulatory-data/test/fr-incident-notification-follows-article-17.test.ts -->

**Source.** Texte élaboré par la commission mixte paritaire (accord), Sénat
n° 267 (2026-2027) = Assemblée nationale n° 3611, enregistré le 10 décembre
2026: https://www.senat.fr/leg/pjl26-267.html (report n° 266,
https://www.senat.fr/rap/l26-266/l26-266.html). Retrieved 2026-12-14 and
archived as `docs/research/eur-lex/fr-pjl-resilience-cmp-2026-12-10.txt`
(provenance and sha256 in its header). The CMP text gives only the articles
that remained in discussion; an article it omits was adopted in the same
terms by both chambers. The stage is not changed here: the Assemblée votes on
14 December, the Sénat on 15 December, and nothing is promulgated.

**What the CMP text keeps and drops, on the articles the product cites**
(compared word by word with the Sénat's texte n° 78 and the text of the
Assemblée's sitting of 10 November 2026):

| Article | CMP text | Was |
|---|---|---|
| 8 | Same lists; 6° names the DNS service providers only | The Assemblée's 6° added « et les éditeurs de logiciels » |
| 12 | Decree « pris après avis de la CNIL »; no « après avis des ministres », no « L'État identifie et sensibilise » | Assemblée additions dropped |
| 13 | Unchanged | |
| 14 | The Sénat's four objectives; 1° keeps the training of the members of the management bodies and of the persons exposed to risks; the decree may prescribe products, services or processes certified « au titre d'un schéma européen de certification de cybersécurité »; the référentiel is « mentionné au sixième alinéa »; the last paragraph keeps the reliance on qualified service providers | The Assemblée's additions on non-technical supplier risk, sovereignty, source code, supply-chain policy reviewed yearly, vulnerability disclosure policy, OSINT, portability and « solutions techniques immunes » are dropped |
| 14 bis | « (Supprimé) » | The Assemblée's priority to qualified providers taxed in France |
| 15 | The label's presumption of conformity « jusqu'à preuve du contraire » and the equivalence decree are kept | The Assemblée's wording |
| 16 | The open-source and SME sentence on certification is dropped | Assemblée addition |
| 16 bis | « (Supprimé) » | The Sénat's ban on imposing encryption-weakening devices |
| 17 | The Assemblée's wording: « pertes financières significatives », « au plus tard vingt-quatre heures », I to VI, notice « aux destinataires de leurs services » (III), « vulnérabilité critique » (the Assemblée wrote « importante »), information of the public on identity-theft and phishing risks; the decree « détermine » | The single GDPR window of the Assemblée's 17 V is dropped: V is ANSSI informing the CNIL |
| 20 | Unchanged | |
| 28 | The obstruction fine is capped at « les plafonds prévus à l'article 37 » (Assemblée) | The Sénat's own cap of ten million euros or 2 % |
| 31 | Time to comply at least one month, at most twelve months, extendable | |
| 36 | 1° bis « (Supprimé) » | The Assemblée's ministry representative |
| 37 | I: the same caps (10 M€ or 2 %, 7 M€ or 1,4 %), public bodies excepted; III (new): fines of art. 28 and 37 capped together; IV bis (new): a remediation plan within three months for the entities of art. 8, 7° and 10°, art. 9, 4° to 6° bis and 7°, and administrations designated under art. 10; V: the director ban « si les mesures d'exécution prévues aux articles 25 et 31 sont inefficaces » (Assemblée); VI: publication of the breach at the entity's expense; VII: criteria | The Assemblée's 37 I plan presented to the deliberative assembly is replaced by IV bis; the Sénat's last-resort condition for the ban is not kept |
| 37 ter | « (Supprimé) » | The Assemblée's Cour des comptes fine on public managers |
| 40, 62, 63 | Overseas application rewritten; Title IV in force the day after promulgation, sociétés de financement from 1 January 2028; 63 « (Supprimé) » | |

**Realigned on 2026-12-14** (branch `fix/fr-pjl-cmp-citations`): the legal
frame spliced into French documents and the incident-plan prompt that reads
it (art. 15, 17 and 37 now in the CMP text's words; no « texte de
l'Assemblée nationale ajoute »; no art. 37 ter); the ten `text_local` quotes
of `countries/fr.yaml`, each found word for word in the archive, and its art.
16 bis entry removed; the law short name of `countries/fr.yaml` and
`scope/fr.yaml`, which every French citation prints; the French deviations
of `transpositions.ts` (MCP scope check, training): director ban, local
bodies, registration, enforcement steps, how compliance is shown,
obstruction fine; the art. 16 bis deviation removed.

**Left for the stage update after the Sénat's vote:** `FR_BILL_STAGE` and
every sentence that says who adopted what; the national requirements panel
of `transposition-references.ts` (five languages, which still describes the
Assemblée's 17 V window and 37 ter among « what the Assemblée's text adds »);
the French fiche and pages of `apps/web` that set the two texts side by side;
the public-sector cards of `public-admin.ts`, which cite the text of the
sitting of 10 November 2026 (their points, art. 8, 7° b) and g bis), 8, 10°,
9, 5° and 6° bis, read the same in the CMP text).

## 2026-12-15: final adoption of the text of the commission mixte paritaire, awaiting promulgation

<!-- meta: theme=statute,incident,sanctions,governance; type=stale-statute; date=2026-12-15; surfaces=data,prompt,doc-gen,ui,marketing,mcp; guard=packages/regulatory-data/test/fr-bill-stage-is-one-fact.test.ts -->

**Sources.** Assemblée nationale, scrutin public n° 10427 of 14 December 2026
on the conclusions of the CMP (T.A. n° 406): 292 voting, 230 for, 58 against,
4 abstentions,
https://www.assemblee-nationale.fr/dyn/17/scrutins/10427. Sénat, scrutin
public n° 263 of 15 December 2026: 344 voting, 342 for, 1 against, 1
abstention, https://www.senat.fr/scrutin-public/2026/scr2026-263.html. The
Sénat's legislative file (https://www.senat.fr/dossier-legislatif/pjl24-033.html)
and its « loi en clair » page say « Adopté définitivement ». All read on
2026-12-15.

**Amendments.** The Sénat adopted the text with seven government amendments in
a single vote (Règlement du Sénat, art. 42, al. 12): n° 1 on art. 16, alinéa 8
(OIV wording), n° 2 and 3 on art. 40, n° 4 on art. 45 bis (Banque de France,
central securities depositories), n° 5 and 6 on art. 56, n° 7 on art. 47. None
changes an article the product cites (8, 9, 10, 14, 15, 17, 28, 29, 31, 33,
37), so the archive of 2026-12-10 remains the text the citations quote.

**Stage.** Adopted is not promulgated. The President of the Republic
promulgates within fifteen days of transmission (Constitution, art. 10), a
period a referral to the Conseil constitutionnel suspends (art. 61): no
promulgation date can be announced, and the tracker keeps the stage
« draft ». `FR_BILL_STAGE` now reads « adopté définitivement par le Parlement
le 15 décembre 2026 et en attente de promulgation »
(`FR_BILL_FINAL_ADOPTION`), and the yaml stages, the tracker row, the
transposition entry, the remediation prompt, the ANSSI incident template of
doc-gen (which still said no first-reading vote had taken place) and the French
fiche date the final vote.

**Done on 2026-12-15, the items left above:** the national requirements panel
in five languages (17 V is now the ANSSI informing the CNIL; local bodies under
37 IV bis, 37 ter deleted; art. 31 with its twelve-month ceiling; the ban on
the Assemblée's condition, the Sénat's last resort not retained); the
public-sector cards of `public-admin.ts`, which now cite the CMP text; the
French fiche, /fr/faq, /fr/entites-essentielles-importantes,
/fr/notification-incident-anssi, /fr/securite-hebergement, the French
diagnostic and the English France page, which no longer set the two first
readings side by side (art. 29: the Assemblée's limit for important entities
and its 5° are in the final text, and its 2° bis names both a qualified
provider the entity chooses and, for tests and analyses, an independent body
the ANSSI designates; software publishers are no longer named in art. 8, 6°).
The guards were rewritten on the archive of the CMP text.

