# Portugal — legal sources (verified)

## DL 125/2025 — Regime Jurídico da Cibersegurança (RJC)

<!-- meta: theme=statute; type=reference; date=2026-07-26; surfaces=data,docs; guard=none -->

- **Official citation:** Decreto-Lei n.º 125/2025, de 4 de dezembro — Diário da
  República, 1.ª série, N.º 234, 04-12-2025, pp. 4–68.
- **Official URLs:**
  - Detail: https://diariodarepublica.pt/dr/detalhe/decreto-lei/125-2025-962603401
  - PDF (primary text): https://files.diariodarepublica.pt/1s/2025/12/23400/0000400068.pdf
- **Retrieved + read:** 2026-06-03 (PDF pages 1–5 + 62–65 read directly).

### Verified facts

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Transposes NIS2 | Art. 1.º(1) | "aprova o regime jurídico da cibersegurança, transpondo … a Diretiva (UE) 2022/2555 … e revoga a Diretiva (UE) 2016/1148 (Diretiva SRI 1)" | ✅ |
| **New regime in annex** (not an amendment of DL 65/2021) | Art. 2.º | "É aprovado, em anexo ao presente decreto-lei … o regime jurídico da cibersegurança." | ✅ |
| Amends OTHER laws — **not** DL 65/2021 | Art. 3.º–7.º | amends Lei 53/2008 (Segurança Interna), Lei 109/2009 (Cibercrime), Lei 16/2022 (Comunicações Eletrónicas) | ✅ |
| Authority = CNCS, reinforced | Preâmbulo | "o Centro Nacional de Cibersegurança (CNCS) reforça a sua função de autoridade nacional de cibersegurança" | ✅ |
| QNRCS = reference framework | Preâmbulo | "o Quadro Nacional de Referência para a Cibersegurança, que reunirá e permitirá a divulgação de normas, padrões e boas práticas" | ✅ |
| Entry into force = 120 days after publication (→ 2026-04-03) | (final provision) + public summary | "entra em vigor 120 dias após a sua publicação" (pub. 2025-12-04) | ✅ (date corroborated; pin the exact article on next read) |

### Corrections to internal data (official source wins)

`packages/regulatory-data/src/country-configs/transposition-references.ts`
(PT block) currently states two things the official text contradicts:

1. ❌ *"DL 125/2025 amends DL 65/2021 … entities inherit the reference framework"*
   → **Wrong.** DL 125/2025 **approves a new regime in annex** (Art. 2.º) and
   does not amend DL 65/2021. (`pt.yaml`, which treats the prior NIS1 regime as
   superseded/revoked, is correct.)
2. ❌ *registry named "Registo Nacional de Cibersegurança (RNC)"* → the regime
   uses **registration on the CNCS electronic platform** (`pt.yaml` flags that
   PT does NOT use "Registo Nacional"). Confirm the exact term + article on the
   next read of the regime body before rewording customer-facing copy.

→ Follow-up: align `transposition-references.ts` PT block to the official text
(remove "amends DL 65/2021"; correct the registry term). `pt.yaml` already
matches and needs no change.

### Still to pin (next `verify-legal-source` pass)

- Exact **Entrada em vigor** article number (regime body) for the 120-day rule.
- Exact **registration** article + the platform's official name.

## QNRCS — Quadro Nacional de Referência para a Cibersegurança (CNCS)

<!-- meta: theme=framework; type=reference; date=2026-07-26; surfaces=data; guard=none -->

PT **does** have a real, structured, assessable national framework (unlike NL —
see `netherlands.md`). The QNRCS is a NIST-CSF-shaped control catalogue, not a
mere "collection of standards."

- **Official source (primary, read directly):** CNCS, *Quadro Nacional de
  Referência para a Cibersegurança* (PDF, "QNRCS WEB v20200123", 158 pp.) —
  https://www.cncs.gov.pt/docs/cncs-qnrcs-2019.pdf (also cncs.gov.pt/pt/quadro-nacional/).
  Certification scheme: https://www.cncs.gov.pt/docs/esquema-de-certificao-qnrcs-1.pdf .
  **Aviso n.º 5146/2026/2, de 10 de março** (DR 2.ª série n.º 48) put the draft
  Regulamento to public consultation: « o qual foi submetido a consulta pública,
  nos termos do artigo 101.º do Código de Procedimento Administrativo, através do
  Aviso n.º 5146/2026/2, de 10 de março » (Regulamento n.º 756/2026, preamble,
  archived in `docs/research/eur-lex/pt-regulamento-756-2026.txt`). Until
  2026-11-19 this line called the Aviso an « updated certification notice ».
- **Retrieved + read:** 2026-06-07 (PDF pp. 1–10 read directly; structure + §4
  control list + Prefácio confirmed). CNCS HTML pages redirect-loop to WebFetch;
  the PDF is the reliable primary.

### Verified facts

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| QNRCS is a structured control framework | §4 (Apresentação) | objectives → categorias → subcategorias with IDs, e.g. "ID.GA-1 — Os dispositivos físicos, redes e sistemas de informação existentes na organização devem ser inventariados" | ✅ |
| Five security objectives (NIST-CSF-shaped) | Sumário Executivo (p10) | "Está estruturado num conjunto de medidas de segurança que traduzem cinco objetivos específicos: Identificar, Proteger, Detetar, Responder e Recuperar." (current CNCS web version adds **Gerir** → 6) | ✅ |
| Categories + subcategories per objective, w/ implementation+evidence examples | Sumário (p10) | "Os objetivos são divididos em categorias e subcategorias, sendo que para cada subcategoria este documento referencia um exemplo de implementação tecnológica, de implementação processual e de evidência" | ✅ |
| Three capability levels per measure | §4 / certification | "Inicial, Intermédio e Avançado" per measure; certification levels **Básico, Substancial, Avançado** | ✅ |
| **Adherence is VOLUNTARY** | Prefácio (p3) | "disponibilizando as bases para que qualquer entidade possa, de uma forma voluntária, cumprir os requisitos mínimos de segurança das redes e sistemas de informação" + "convidamos toda a comunidade a adotar este Quadro Nacional de Referência" | ✅ |
| 2019 doc aligns with NIS1 (Lei 46/2018) — superseded edition | Sumário (p10) | "Em alinhamento com a Lei n.º 46/2018 … transpondo a Diretiva (UE) 2016/1148" | ⚠️ old edition |
| QNRCS = the regime's reference instrument | DL 125/2025 Preâmbulo | "o Quadro Nacional de Referência para a Cibersegurança … funciona como instrumento nacional de referência para a identificação das normas, padrões e boas práticas" | ✅ |
| **RJC mandates minimum measures, graded by Conformity Level** | DL 125/2025 (público) | "Os Níveis de Conformidade constituem um sistema de classificação, graduado com os níveis básico, substancial e elevado, do qual resultam as medidas de cibersegurança mínimas que devem ser cumpridas pelas entidades abrangidas pelo Regime Jurídico da Cibersegurança." | ✅ |
| CNCS to publish implementing regs for QNRCS + minimum measures | DL 125/2025 | execution norms to be approved/published by CNCS "quanto ao funcionamento da plataforma eletrónica, Quadro Nacional de Referência para a Cibersegurança e medidas de cibersegurança mínimas" | ✅ |
| **SIX objectives, announced March 2026 (Gerir added)** | Regulamento n.º 756/2026, Anexo I, Sumário Executivo (DR p. 20). Until 2026-11-19 this cell gave as its source the Aviso n.º 5146/2026/2 (10-03-2026), which opened the public consultation on the draft Regulamento | "O QNRCS é constituído por controlos e medidas de cibersegurança das redes e sistemas de informação, nas suas diversas componentes, que visam cumprir seis objetivos: Gerir, Identificar, Proteger, Detetar, Responder e Recuperar."; "Gerir" = transverse (org context, risk mgmt, roles, policy, supervision) | ✅ for the six objectives; ⚠️ superseded for ids |

> ⛔ **The line above used to read "NIST-CSF-2.0-shaped", and that half-sentence cost three months of wrong citations.** It described the March announcement, before the catalogue existed. The catalogue published on 2026-06-22 as Anexo I do Regulamento n.º 756/2026 carries **Portuguese** ids — `GR.PP-1`, `PR.SD-5`, `RC.PR-2` — and the NIST references it prints are cross-reference metadata. Until 2026-10-03 the whole document surface cited the provisional NIST-shaped ids (`GV.PO-01`, `PR.DS-11`, `RC.RP-02`): **none of them exist in the QNRCS**. Read the section "QNRCS 2.ª versão" below for the ids in force, never this row.

> ⚠️ **Corrected on 2026-11-14, see "The fiche and the English page read again" (last section).** The rows on five objectives and on the levels "Básico, Substancial, Avançado" describe the 2019 edition, and the English page `/en/eu/portugal` still printed them as current until 2026-11-14. The second edition (Anexo I do Regulamento n.º 756/2026) has six objectives, and the conformity levels are básico, substancial and elevado (Regulamento art. 28.º n.º 2, Anexo III).

### Product implication (native vs substrate — CONFIRMED NATIVE)

The current internal model (PT = NIS2-substrate, "no native tree") is **wrong/outdated**. **PT IS a
native-framework country: the QNRCS is a real, structured, assessable framework
(6 objectives → categories → subcategory controls + capability levels), and it is
INTEGRATED with the binding RJC** — DL 125/2025 sets graded Conformity Levels
(básico/substancial/elevado) whose mandated *minimum measures* are expressed via
the QNRCS + CNCS implementing regs. So it is **not** a purely-voluntary overlay
(that framing was the 2019/NIS1 edition). PT is on par with BE CyFun / FR ReCyF —
authorable as a native assessment tree — and far beyond NL (which has none).

⇒ **PT should flip substrate → native (QNRCS tree)** — materially upgrading the
first paying customer (a Portuguese municipal utility). PT's `pt` locale
already exists, so PT-native needs **no new i18n** — just the QNRCS tree + the
1.A–1.H surface wiring.

### Still to pin (when authoring the QNRCS tree)

- The **current published QNRCS control set** (6 objectives → categories →
  subcategory IDs, e.g. GV.*/ID.*/PR.*/DE.*/RS.*/RC.*) from the latest CNCS
  edition — author from this, NOT the 2019 5-objective PDF read here.
- ~~The CNCS implementing regulation mapping **minimum measures per Conformity
  Level** (básico/substancial/elevado)~~ → **published 2026-06-22** as
  Regulamento n.º 756/2026 Annexes III/IV (see section below).
- ~~EIF: confirm the QNRCS execution norms' own publication/effect date~~ →
  **pinned**: Regulamento n.º 756/2026 published 2026-06-22, in force
  2026-06-23 (see section below).

## Regulamento n.º 756/2026 (CNCS) — RJC implementing regulation

<!-- meta: theme=framework; type=reference; date=2026-07-26; surfaces=data; guard=none -->

- **Official citation:** Regulamento n.º 756/2026 (Centro Nacional de
  Cibersegurança) — Diário da República, 2.ª série, n.º 118, 22-06-2026.
  In force the day after publication → **2026-06-23**.
- **Official URLs:**
  - Detail: https://diariodarepublica.pt/dr/detalhe/regulamento/756-2026-1134399056
  - PDF (primary text): https://files.diariodarepublica.pt/2s/2026/06/118000000/0003200120.pdf
- **Corroboration (tier 2/3):**
  - PLMJ note: https://www.plmj.com/pt/conhecimento/notas-informativas/Regulamento-do-Regime-Juridico-da-Ciberseguranca/34594/
  - CMS note: https://cms.law/pt/prt/news-information/regulamento-de-execucao-do-regime-juridico-da-ciberseguranca-regulamento-n.o-756-2026
  - ECO/Lusa on the CNCS "60 dias úteis" statement:
    https://eco.sapo.pt/2026/06/24/entidades-tem-60-dias-uteis-para-se-registarem-na-plataforma-myciber-no-ambito-da-ciberseguranca/
- **Retrieved + verified:** 2026-07-01 (against the official Diário da
  República texts of the Regulamento + DL 125/2025).

### Verified facts (three corrections to the repo's previous deadline model)

| Fact | Where | What the official text establishes | Status |
|---|---|---|---|
| **MyCiber registration window** — platform opened; entities already active on 2026-04-03 have **60 days from platform availability** (2026-06-22) to register + self-identify; prudent calendar-day reading closes **2026-08-21**. New entities: **30 days from starting activity**. | RJC art. 8.º n.º 1, both windows (corrected 2026-11-14: this cell read "Regulamento art. 8.º(1) (+ art. 8.º(2) for new entities)"; the Regulamento's own art. 8.º is the content of the form, see the last section) | The Regulamento approved the platform's rules (its art. 1.º n.º 1 a), RJC art. 8.º n.º 7); the windows are the decree's. The CNCS coordinator publicly said "60 dias úteis" (≈ mid-September 2026; ECO/Lusa 2026-06-24) but **no official end date is published**. Both readings have passed. | ✅ |
| **No blanket "no-coimas period"** — fines for non-deferred duties are **live since 2026-04-03** (essential: up to €10M or 2% worldwide turnover; important: €7M or 1.4%, art. 61.º). Entities can **request a fine waiver until 2027-04-03** (art. 65.º, 12 months from entry into force) and, except intent, CNCS must issue a **prior warning with a cure period** before proceedings (art. 66.º(5)). | DL 125/2025 arts. 61.º, 65.º, 66.º(5) | The repo's previous "no-fines period until 2027-04-01 (RJC art. 86.º)" model was wrong on the date, the article and the semantics (waiver-on-request, not automatic grace). | ✅ |
| **Security measures deferred 24 months from the Regulamento** — obligations of arts. 27.º-30.º + 33.º (measures, supply chain, residual risk, annual report) + their fines take effect **~2028-06-22**, NOT 2028-04-01. | DL art. 10.º n.º 2 (corrected 2026-11-14: this cell read "Regulamento art. 10.º(2)"; the Regulamento reserves the decree's rule in its art. 35.º n.º 1, and its own art. 10.º is the definitive registration) | Also: **QNRCS v2** published as **Annex I** of the Regulamento (6 objectives, built on international standards, NIST CSF 2.0 among them); risk matrix Annex II; minimum measures in Annex III by level, básico/substancial/elevado, for essential and important entities (Regulamento art. 28.º n.os 2 and 3, art. 30.º n.º 2), and in Annex IV by Grupo A or B for relevant public entities (art. 1.º n.º 1 i), art. 30.º n.º 3). (Corrected 2026-11-14: this cell read "NIST CSF 2.0-aligned" and graded both annexes básico/substancial/elevado; four surfaces had copied it, see the last section.) | ✅ |

### Superseded internal model (what changed in the repo, 2026-07-01)

The previous model in `packages/regulatory-data/src/country-configs/pt-deadlines.ts`
(and its copy mirrors + web surfaces) encoded:

1. ❌ *MyCiber registration: 20 dias úteis from EIF → deadline 2026-04-23,
   platform pending* → **superseded for registration** by RJC art. 8.º
   n.º 1 (60 days from platform availability → 2026-08-21 prudent; cited as
   "Regulamento art. 8.º(1)" until 2026-11-14).
   **Careful:** the 20-working-day duty that DID exist and expired on
   **2026-05-04** is a DIFFERENT obligation — communicating the
   **responsável de cibersegurança + 24/7 contact point** (arts. 31.º(4)/
   32.º(4) DL 125/2025). Pages describing THAT duty correctly keep
   "20 dias úteis".
2. ❌ *no-coimas until 2027-04-01 (art. 86.º)* → corrected to the art. 65.º
   fine-waiver-on-request window ending **2027-04-03** + art. 66.º(5) prior
   warning; fines for non-deferred duties live since 2026-04-03 (art. 61.º).
3. ❌ *full implementation 2028-04-01 (art. 87.º)* → corrected to
   **2028-06-22** per DL art. 10.º n.º 2 (24 months from the
   implementing regulation; cited as "Regulamento art. 10.º(2)" until
   2026-11-14), covering RJC arts. 27.º-30.º + 33.º.

Incident notification (24h/72h/final report) is live since 2026-04-03 and
NOT deferred — the repo already had this right (no change).

> Corrected 2026-10-28: the date and the absence of deferral were right; the
> "24h/72h/final report" shape was not. The RJC sets an initial notification at
> 24 h, an update at 72 h only when necessary, an end-of-impact notification
> 24 h after the impact ends, and a final report 30 working days after that
> notification. See "Incident notification under the RJC: five acts, not the
> directive's three" and "The RJC's incident regime in the product" below.

## Which QNRCS control anchors which generated document (decided 2026-10-03)

<!-- meta: theme=documents; type=wrong-citation,test-pinned; date=2026-10-03; surfaces=data,prompt,doc-gen,test; guard=packages/regulatory-data/test/pt-template-anchors.test.ts -->

Method and obligations: **ADR 0041 — a framework edition is reconciled on
every surface, or on none**.

The twenty Portuguese document cards and the prompts that generate them were
re-anchored on the catalogue in force on 2026-10-03. Several controls name the
document outright, which makes the choice the Regulamento's rather than ours;
six come from the NIST cross-references Anexo I itself publishes; the rest rest
on the official statement quoted beside each card in
`packages/regulatory-data/src/country-configs/doc-templates.ts`.

**A Portuguese reviewer should contest any single line of this table without
having to re-derive the rest.** That is why the statement is quoted, in
Portuguese, next to every one.

| document | control | why |
|---|---|---|
| Política de Segurança da Informação | `GR.PP-1` | "As Políticas para a gestão de Cibersegurança, incluindo a Política de Cibersegurança, são definidas…" |
| Procedimento de Gestão de Incidentes | `GR.PP-2` | "O Plano de Resposta a Incidentes é definido, comunicado, mantido e melhorado." |
| Plano de Recuperação de Negócio | `GR.PP-3` | "O Plano de Recuperação de Desastres é definido, comunicado, mantido e melhorado." Execution: `RC.PR-2/3/5/6`, communication `RC.CO-1`. |
| Plano de Continuidade de Negócio | `GR.CO-5` | "Os requisitos de resiliência necessários para suportar a prestação de serviços críticos são definidos." With `PR.RI-4`, `PR.RI-5`, `RC.PR-1`. **The QNRCS does not name a "plano de continuidade de negócio"**; do not invent a control for it. |
| Política de Segurança dos Recursos Humanos | `GR.FR-4` | "A cibersegurança é contemplada nos processos de gestão de recursos humanos." |
| Regulamento Interno de Utilização | `GR.FR-3` | "As funções, responsabilidades e autoridades … são definidas e comunicadas ao pessoal, fornecedores e partes interessadas." |
| Política de Segurança da Cadeia de Abastecimento | `GR.CA-1` | "As políticas e processos de gestão dos riscos da cadeia de abastecimento são identificados, estabelecidos, avaliados e geridos." |
| Política de Gestão de Fornecedores Relevantes | `GR.CA-4` | "Os fornecedores são periodicamente avaliados." With `GR.CA-5/6/9/10`. |
| Política de Gestão de Ativos | `ID.GA-1` | "Os equipamentos e os demais recursos físicos … são inventariados." With `ID.GA-2/5/7`. |
| Política de Gestão de Vulnerabilidades | `ID.AR-1` | "As vulnerabilidades dos ativos são identificadas e documentadas…" Published cross-reference: NIST `ID.RA-01` → `ID.AR-1`. |
| Política de Gestão de Patches | `ID.AR-7` | "processos para receber informação, analisar e responder a vulnerabilidades provenientes de fontes internas e externas." |
| Política de Gestão de Acessos Lógicos | `PR.GA-5` | "As permissões de acesso … são definidas numa política … menor privilégio e separação de funções." |
| Política de Segurança Física | `PR.GA-6` | "Os controlos de acesso físico a ativos da entidade são geridos, monitorizados e aplicados em função do risco." |
| Política de Formação e Sensibilização | `PR.FC-1` | "Todo o pessoal é sensibilizado e formado em matérias de cibersegurança." Published cross-reference: NIST `PR.AT-01` → `PR.FC-1`. |
| Política de Criptografia | `PR.SD-1` | "protege a confidencialidade, integridade e disponibilidade dos dados em repouso." Published: NIST `PR.DS-01` → `PR.SD-1`. With `PR.SD-2`. |
| Política de Segurança dos Dados (DLP) | `PR.SD-3` | "A entidade implementa proteções que evitem exfiltração de dados." The framework names data-loss prevention itself. |
| Política de Gestão de Cópias de Segurança | `PR.SD-5` | "São realizadas, mantidas e testadas cópias de segurança dos dados da entidade." |
| Política de Registo e Supervisão (Logging) | `PR.SP-2` | "Os logs de sistemas e o histórico de atividades são documentados, implementados e revistos…" Monitoring side `DE.MC-1` (published: NIST `DE.CM-01` → `DE.MC-1`). |
| Política de Segurança do Desenvolvimento | `PR.SP-4` | "É implementado um ciclo de vida de desenvolvimento seguro de software." Published: NIST `PR.PS-06` → `PR.SP-4`. |
| Procedimento de Notificação ao CNCS | `RS.NC-1` | "As partes interessadas internas e externas são notificadas dos incidentes." Published: NIST `RS.CO-02` → `RS.NC-1`. |

Three cards used to share `PR.AT-01` (human resources, training, the
acceptable-use rules). Only training sits on the training control now.

**Objectives with no primary card: Detetar and Recuperar.** Both are cited
inside the prompts where they belong, and forcing a primary card onto either
would put a document on a control that does not describe it. Three separate
tests used to demand that all six objectives be covered; all three passed
throughout the three months when every anchor was a revoked id, which is the
lesson: coverage of objectives measures nothing about anchors.

Enforced by `packages/regulatory-data/test/pt-template-anchors.test.ts`
(existence in the corpus, objective matches the anchor, decisions pinned by
name) and `apps/ai-service/test/pt-prompt-anchor-parity.test.ts` (the three
runtime blocks: preamble, type-keyed prompts, per-card overrides).

## QNRCS 2.ª versão — Anexo I do Regulamento n.º 756/2026 (INGESTED VERBATIM)

<!-- meta: theme=framework; type=reference; date=2026-07-26; surfaces=data; guard=none -->

- **What:** the OFFICIAL second version of the QNRCS, published as **Annex I**
  of Regulamento n.º 756/2026 (above). Replaces every provisional/NIST-proxy
  reading of the QNRCS in this repo.
- **Ingested where:** `packages/regulatory-data/src/nis2-mappings/frameworks/qnrcs.yaml`
  (tree + flat catalogue, `status: in_force`) +
  `packages/regulatory-data/src/nis2-mappings/qnrcs-conformity.ts` (Annex III
  dataset) + frozen provisional snapshot in
  `packages/regulatory-data/src/nis2-mappings/qnrcs-legacy.ts` (pre-publication
  assessments stay readable, pinned via `gap_assessments.framework_version`).
- **Source of extraction:** the official signed PDF
  (https://files.diariodarepublica.pt/2s/2026/06/118000000/0003200120.pdf,
  INCM-signed, 89 pp.), parsed directly (PyMuPDF) and cross-validated against
  an independent pdftotext extraction. **Retrieved + verified: 2026-07-02.**

### Verified facts

| Fact | Where | What the official text establishes | Status |
|---|---|---|---|
| **Structure: 6 objetivos → 22 categorias → 107 controlos** | Annex I §§4-9 (pp. 27-65 of the DR PDF) | Objetivos carry PORTUGUESE ids: **GR** (Gerir), ID, PR, DE, RS, RC. Categories GR.CO GR.GR GR.FR GR.PP GR.SP GR.CA / ID.GA ID.AR ID.MC / PR.GA PR.FC PR.SD PR.SP PR.RI / DE.MC DE.AE / RS.GI RS.AI RS.NC RS.MI / RC.PR RC.CO. Per-category counts: 6/5/4/3/3/10, 9/7/3, 7/2/5/4/5, 7/6, 5/4/2/2, 6/2 = **107**. | ✅ |
| **Each control = enunciado + Descrição + Referências** | Annex I, every control block | Cross-references cite NIST CSF 2.0, CyFun 2025, ISO/IEC 27001:2022, ISO/IEC 27002:2022, CIS CSC v8.1, NIST SP-800-53 Rev.5. Kept as METADATA (`cross_references`) — no NIS2 mapping is published anywhere in the Regulamento (`nis2_to_qnrcs: []` is deliberate). | ✅ |
| **Annex II: risk matrix is CNCS-produced** | Annex II (pp. 66-68) | Per-sector/subsector matrix values → each entity's conformity level. NOT computable offline → the entity DECLARES its level (MyCiber/CNCS); Reglyze never derives it. | ✅ |
| **Annex III: mandatory minimum measures per conformity level** | Annex III (pp. 69-85), art. 30.º | Tables "Medidas de Cibersegurança Mínimas para Entidades Essenciais e Importantes": **43 rows básico + 59 substancial + 51 elevado = 153 (control × level) rows**, each = control + Medida + Critério de Verificação. Levels CUMULATIVE (art. 30.º n.º 2) → mandated CONTROL sets **43 / 75 / 92** of 107 (15 controls mandated at no level). Conformity is binary per measure; no percentages. | ✅ |
| **RC.CO has exactly 2 controls** | Annex I §9.2 (p. 65) | The "RC.CO-4" string on that page is the **NIST CSF cross-reference** of control RC.CO-2 ("NIST CSF 2.0 — RC.CO-4"), not a QNRCS control id. | ✅ |

### Typographic findings in the official PDF (handled, documented)

- **Control-id irregularities normalised with note:** "GR. SP-1" printed with a
  stray space (→ GR.SP-1); heading separators inconsistent ("ID.MC-1-",
  "PR.SD-5 -", PR.GA-4 glued mid-line after the previous control's
  references); RC.PR-5 uses "Definição" instead of "Descrição".
- **Official typos kept VERBATIM (quoted text):** NIST references "GV.OV-O2"
  (GR.SP-2) and "GR.OV-3" (GR.SP-3) — malformed NIST ids in the official
  references; "panos de comunicação" (RC.CO-2 description, sic);
  "ciberresiliência" printed solid in RC.PR-4 vs "ciber-resiliência" elsewhere.
- **Two wrap-artifact repairs in Annex III extraction (documented in
  qnrcs-conformity.ts):** "tecn ologias" → "tecnologias" and "pósincidentes" →
  "pós-incidentes" (ID.MC-3 básico row; unhyphenated line wrap / soft-hyphen
  join, verified against the rendered page).

### Review state

- Tree structure, ids, counts, level membership: **verified 100%** (double
  extraction agreement + visual page checks) → ships live.
- Annex III measure/criterion TEXTS: extracted verbatim, visually spot-checked
  per level, but **review-pending** behind
  `QNRCS_ANNEX3_TEXTS_REVIEWED = false` until the native PT review
  (the customer's lead and the maintainer) signs them off.

## Follow-up executed — alignment of `transposition-references.ts` (2026-07-26)

<!-- meta: theme=statute; type=delivery; date=2026-07-26; surfaces=data; guard=none -->

The follow-up recorded higher up ("align `transposition-references.ts` PT block to
the official text") **had never been done**. It is done now, and the
reason for the delay deserves to be noted.

### Why it had not been done

The test `country-configs-transposition-references.test.ts` contained:

```ts
test("PT additionalNationalRequirements name the RNC registry", () => {
  expect(en).toMatch(/RNC/);
  expect(en).toMatch(/Registo Nacional de Cibersegurança/);
});
```

The test **demanded the false fact**. Anyone who applied the correction already
documented in this file saw CI turn red and, very
probably, reverted. The error was not only present
in the data: it was **protected by the test suite**.

Test rewritten to pin the MyCiber platform and to require the explicit negation
of the RNC. Rule adopted: **when the `docs/legal-sources` index contradicts a test,
the index wins and the test is rewritten.** A test that freezes a legal
fact is worth only what the fact is worth.

### What was corrected in the PT bullets

1. "DL 125/2025 amends DL 65/2021" → the decree **approves a new regime in
   annex** (art. 2.º) and amends **other laws** (art. 3.º to 7.º: Lei
   53/2008, Lei 109/2009, Lei 16/2022).
2. « Registo Nacional de Cibersegurança (RNC) » → **MyCiber** (myciber.gov.pt),
   with the windows of RJC art. 8.º n.º 1 (cited here as « Regulamento art. 8.º »
   until 2026-11-19; the Regulamento's art. 8.º is the content of the
   self-identification form): **60 days from the platform being
   made available on 22 June 2026**, that is a prudent closing on
   **21 August 2026**, and **30 days** for an entity that starts its activity
   afterwards.
3. "Four-month transitional period … to complete registration" → the 120 days
   and the registration window are **two distinct clocks**. The 120
   days led to entry into force on 3 April 2026; registration only
   opened on 22 June 2026. The four months were for preparing, not for
   registering.

⚠️ **21 August 2026 is less than a month away.** It is the only deadline of a country
covered by Reglyze that expires in the short term, and until now our data
announced a window closed since April.

## The tabletop prompt still cited the repealed law (found 2026-07-27)

<!-- meta: theme=statute; type=stale-statute,test-pinned; date=2026-07-27; surfaces=prompt,test; guard=apps/ai-service/test/tabletop-prompt.test.ts -->

`apps/ai-service/src/lib/tabletop-prompt.ts` maintained by hand, in its cached
methodology block, an "authority per country" table which gave for
Portugal:

```
| Portugal| CNCS (Centro Nacional de Cibersegurança) | Decreto-Lei 65/2021 alterado |
```

The transposition is **DL 125/2025 (RJC)**, verified higher up in this file,
and correctly named by the `TABLETOP_CONFIGS` config **ten lines further down
in the same file**. The cached block therefore contradicted the neighbouring config.

Aggravating factor: the test `includes the FR/IT/PT/DE transposition statutes` asserted
`toMatch(/Decreto-Lei 65\/2021/)`. That test already carried, three lines above,
the comment explaining that it had pinned a fabricated French law. The
pass that had corrected the French line had not looked at the next line.

The table is now **derived** from `getTranspositionReferencesConfig()` at
module load, so byte-identical from one request to the next (the block is
cached), but unable to diverge from the legal index. It covers the eight
configured countries instead of six: Poland and Croatia were missing although
they both have a tabletop config.

Also corrected in passing in the same block: `23(4)(a)-(d)` → `(a)-(e)`, and the
timeline that published only three of the five timed acts.

## The repealed law had survived in the remediation prompt (found 2026-07-27)

<!-- meta: theme=statute; type=stale-statute; date=2026-07-27; surfaces=prompt,test; guard=packages/regulatory-data/test/pt-repealed-statute-not-the-transposition.test.ts -->

After the tabletop correction that same morning, `remediation-prompt.ts` still
said, in its per-country vocabulary block:

> `- **PT — Portugal.** Competent authority: CNCS. Transposition: **Decreto-Lei
> n.º 65/2021 alterado para transpor a NIS2.**`

Wrong in two ways. DL 125/2025 **does not amend** the old NIS1 text: its
annex approves a new regime, the RJC, and its art. 9 **repeals** Lei
n.º 46/2018 and DL n.º 65/2021. Presenting the repealed text as the
transposition inverts the relationship.

Worth noting, and reassuring: the data layer was **correct everywhere
else**. `transposition-references.ts`, `regimes-interaction.yaml` and
`countries/pt.yaml` all say explicitly "ABROGÉES par DL 125/2025 art. 9"
and "ancien régime NIS1". Only the prompt had kept the old wording, which
confirms that the prompt layer is the last place where corrections
arrive.

Also corrected: `packages/prompts/test/templates.test.ts` carried a fixture
`legalReferences: ["Decreto-Lei 65/2021"]`. A fixture is not rendered to a
customer, but it serves as an example to whoever reads the test to understand the
expected shape, and it taught the wrong law.


## Legal-frame corpus of the generated documents (delivered 2026-08-25)

<!-- meta: theme=documents; type=delivery; date=2026-08-25; surfaces=data,prompt; guard=packages/regulatory-data/test/legal-frames.test.ts -->

Extension of the "validated skeleton" (see docs/legal-sources/italy.md, entry of
2026-08-25): the « Enquadramento Legal e Normativo » section of the documents generated for this country is
composed by `packages/regulatory-data/src/doc-corpus/legal-frames.ts` from
the verified facts of THIS index and inserted verbatim by ai-service (placeholder
`{{QUADRO_LEGALE}}`). Content of the block: DL 125/2025 (EIF 2026-04-03), QNRCS v2 (Anexo I Reg. 756/2026), MyCiber windows RJC art. 8.º n.º 1 (60/30 days), deferral of the measures and of their breaches DL art. 10.º n.º 2 (from 2028-06-22; both were cited to the Regulamento until 2026-11-19, see the section of that date), coimas art. 61.º + dispensa 65.º + advertência 66.º(5). Governance: article not verified → absent. Rule: any fact absent from
this index is ABSENT from the block; enriching means verifying here first.

## Scope and classification: RJC (annex to DL 125/2025) Arts. 3.º, 4.º, 6.º to 9.º and Anexos I to III, read in full (2026-10-23)

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing; guard=none -->

- **Official citation:** Decreto-Lei n.º 125/2025, de 4 de dezembro. The DRE
  detail page reads "Publicação: Diário da República n.º 234/2025, Série I de
  2025-12-04" and "Data de Publicação: 2025-12-04", with the status "Em vigor".
  The regime is the annex, "ANEXO (a que se refere o artigo 2.º) Regime jurídico
  da cibersegurança", whose articles restart at 1.º and whose text calls itself
  "o presente decreto-lei". Below, *RJC art.* is an article of that annex and
  *DL art.* an article of the decree-law itself.
- **Primary text read:** the PDF recorded at the top of this file,
  https://files.diariodarepublica.pt/1s/2025/12/23400/0000400068.pdf (65 pages),
  fetched with `curl` and a browser User-Agent and converted with `pdftotext`
  (reading order and `-layout`). PDF pages: DL art. 11.º p. 7; RJC art. 3.º
  pp. 12-14, art. 4.º p. 14, arts. 6.º and 7.º pp. 16-17, art. 8.º pp. 17-18,
  art. 9.º p. 18, art. 15.º p. 21, art. 35.º pp. 37-38; Anexo I pp. 61-63
  (sector 8 on p. 63), Anexo II p. 64, Anexo III p. 65.
- **Detail page:** https://diariodarepublica.pt/dr/detalhe/decreto-lei/125-2025-962603401
  answers `curl` with "JavaScript is required"; rendered with Playwright. Every
  quote below was checked against both its text and the PDF; it served to rejoin
  quotes that the PDF splits across page breaks. Its "Modificações" tab lists "MODIFICAÇÕES PRODUZIDAS (6
  associações)", the acts this decree-law amends or repeals, and no amendment of
  DL 125/2025 itself.
- **Retrieved and read:** 2026-10-23.

### Why this section exists

The Portuguese diagnostic (`apps/web/src/components/diagnostic/pt-config.ts`)
told a visitor that a "fornecedor DNS, registo TLD, fornecedor de serviços
cloud, centro de dados, CDN ou prestador de serviços de confiança" is covered
regardless of size and is an essential entity, citing "art. 4.º DL n.º
125/2025". RJC art. 4.º is the territorial rule. The size-independent list is
RJC art. 3.º n.º 2 and the essential list is RJC art. 6.º n.º 1: neither names
cloud, data-centre or CDN providers, and only a *qualified* trust service
provider is essential at any size.

### Fact table

| Fact | Article | Verbatim quote (Portuguese) | English gloss | Status |
|---|---|---|---|---|
| In force since 2026-04-03; no amendment recorded by DRE | DL art. 11.º; DRE, "Modificações" | "O presente decreto-lei entra em vigor 120 dias após a sua publicação." / DRE: "Revoga, a partir de 3 de abril de 2026, o Decreto-Lei n.º 65/2021, de 30 de julho" | In force 120 days after publication on 2025-12-04; DRE dates the decree's effects from 3 April 2026. This is the entry-into-force article left to pin in the first section of this file. | verified |
| General size test, private entities only | RJC art. 3.º n.º 1 | "O presente decreto-lei aplica-se às entidades privadas de um dos tipos que constam nos anexos i ou ii ao presente decreto-lei e do qual fazem parte integrante, que, respeitados os critérios de âmbito territorial fixados no artigo seguinte: a) Sejam qualificadas como médias empresas nos termos do artigo 2.º do anexo iii ao presente decreto-lei e do qual faz parte integrante, correspondentes ao previsto na Recomendação 2003/361/CE, da Comissão, de 6 de maio de 2003, ou que excedam os limiares relativos às médias empresas previstos no n.º 1 desse artigo; e b) Prestem os seus serviços ou exerçam as suas atividades na União Europeia." | Private entities of an Anexo I or II type that are medium-sized or larger under Anexo III art. 2.º and provide services or carry out activities in the EU. Public entities enter through n.º 2 to n.º 6. | verified |
| The thresholds, printed in the decree | Anexo III, art. 2.º n.º 1 to 3 | "A categoria das micro, pequenas e médias empresas (PME) é constituída por empresas que empregam menos de 250 pessoas e cujo volume de negócios anual não excede 50 milhões de euros ou cujo balanço total anual não excede 43 milhões de euros." / "Na categoria das PME, uma pequena empresa é definida como uma empresa que emprega menos de 50 pessoas e cujo volume de negócios anual ou balanço total anual não excede 10 milhões de euros." / "Na categoria das PME, uma microempresa é definida como uma empresa que emprega menos de 10 pessoas e cujo volume de negócios anual ou balanço total anual não excede 2 milhões de euros." | SME: fewer than 250 persons, and turnover not above EUR 50 M or balance sheet not above EUR 43 M. Small: fewer than 50 persons, and turnover or balance sheet not above EUR 10 M. Micro: fewer than 10 persons, and not above EUR 2 M. | verified |
| Anexo III stops at the size categories | Anexo III; every mention of Recommendation 2003/361/CE in the PDF | Anexo III has two articles, "Empresa" and "Categorias". | Nothing on partner or linked enterprises, and nothing on public-body control. The decree mentions the Recommendation six times, always through Anexo III: five times its art. 2.º, once (art. 7.º n.º 3 f)) the annex as a whole. The directive (Art. 2(1), second subparagraph) and the Italian decree (Art. 3 c. 3 and c. 4) both address these points; the Portuguese text does not. | verified (absence established by full-text search of the PDF) |
| **In scope at any size and of any nature: three groups of providers** | RJC art. 3.º n.º 2, alínea a) | "O presente decreto-lei aplica-se igualmente às entidades de um dos tipos que constam nos anexos i ou ii ao presente decreto-lei que, independentemente da sua natureza e dimensão e respeitados os critérios de âmbito territorial fixados no artigo seguinte, preencham pelo menos um dos seguintes requisitos: a) A entidade em causa seja: i) Fornecedor de redes públicas de comunicações eletrónicas ou prestador de serviços de comunicações eletrónicas acessíveis ao público; ii) Prestador de serviços de confiança; iii) Registo de nomes de domínio de topo, prestador de serviços de registo de nomes de domínio, e prestador de serviços de sistemas de nomes de domínio;" | Regardless of nature and size: providers of public e-communications networks or publicly available e-communications services; trust service providers, qualified or not; TLD registries, domain name registration service providers and DNS service providers. **Cloud, data-centre, CDN, IXP, MSP and MSSP providers are not listed.** | verified |
| In scope at any size on qualitative grounds | RJC art. 3.º n.º 2, alíneas b) to e) | "b) A entidade em causa seja o único prestador de um serviço que é essencial para a manutenção de atividades sociais ou económicas críticas, … c) Uma perturbação do serviço por si prestado possa afetar consideravelmente a segurança pública, a proteção pública ou a saúde pública; d) Uma perturbação do serviço por si prestado possa gerar riscos sistémicos consideráveis, … e) A entidade seja crítica devido à sua importância específica, a nível nacional ou regional, para o setor ou tipo de serviço em causa, ou para outros setores interdependentes." | Sole provider of an essential service; considerable impact on public security, safety or health; considerable systemic risk; specific national or regional importance. CNCS decides the class of such an entity (art. 6.º n.º 1 f) and n.º 3, art. 8.º n.º 3). | verified |
| Public administration, with no size condition, three financial supervisors excepted | RJC art. 3.º n.º 3 | "O presente decreto-lei aplica-se à Administração Pública, abrangendo: a) Os serviços da administração direta do Estado, central e periférica; b) Os serviços da administração direta das Regiões Autónomas, central e periférica; c) As entidades da administração indireta do Estado; d) As entidades da administração indireta das Regiões Autónomas; e) As entidades da administração autónoma; f) Os organismos e as entidades administrativas independentes, com exceção do Banco de Portugal, da Comissão do Mercado dos Valores Mobiliários e da Autoridade de Supervisão de Seguros e Fundos de Pensões." | State and regional direct and indirect administration, autonomous administration, independent bodies other than the Bank of Portugal, CMVM and ASF. | verified |
| Named state bodies | RJC art. 3.º n.º 4 | "O presente decreto-lei aplica-se às seguintes entidades: a) Provedoria de Justiça; b) Conselho Económico e Social; c) Serviços técnicos e administrativos da Presidência da República, da Assembleia da República, dos tribunais e das secretarias com competência para a tramitação de procedimentos, do Conselho Superior da Magistratura, do Conselho Superior dos Tribunais Administrativos e Fiscais e do Conselho Superior do Ministério Público, sem prejuízo do disposto no n.º 7." | Ombudsman, Economic and Social Council, and the technical and administrative services of the Presidency, Parliament, courts and judicial councils. | verified |
| Critical entities at any size | RJC art. 3.º n.º 5 | "O presente decreto-lei aplica-se às entidades que, independentemente da sua dimensão, sejam identificadas como entidades críticas nos termos do disposto da Diretiva (UE) 2022/2557, do Parlamento Europeu e o Conselho, de 14 de dezembro de 2022, relativa à resiliência das entidades críticas, sem prejuízo da alínea f) do n.º 3." | CER critical entities, at any size. | verified |
| Higher education | RJC art. 3.º n.º 6 | "O presente decreto-lei aplica-se às instituições de ensino superior." | Higher-education institutions, with no size condition and without distinguishing public from private. | verified |
| **Exits:** defence, police, intelligence, classified networks, and their exclusive private suppliers | RJC art. 3.º n.º 7 | "O presente decreto-lei não é aplicável: a) Ao Estado-Maior-General das Forças Armadas e dos ramos das Forças Armadas, no que respeita às redes e sistemas de informação diretamente relacionados com o seu comando e controlo; … c) Às entidades públicas com responsabilidades exclusivas em matéria de produção de informações, … f) Às entidades privadas que prestem serviços exclusivamente a uma ou mais entidades previstas nas alíneas anteriores e no que respeita a estas atividades." | Each exit is limited to the networks named (command and control, intelligence production, classified information). A private supplier is out only for its exclusive services to those bodies. | verified |
| The financial supervisors are covered only as authorities | RJC art. 3.º n.º 8; art. 15.º n.º 2, alínea b) | "Às entidades referidas na alínea b) do n.º 2 do artigo 15.º aplica-se o presente decreto-lei apenas no que respeita ao exercício das suas competências na qualidade de autoridades nacionais especiais de cibersegurança." / "Na qualidade de autoridades nacionais especiais de cibersegurança, no que respeita à matéria da resiliência operacional digital do setor financeiro: i) A Autoridade de Supervisão de Seguros e Fundos de Pensões; ii) A Comissão do Mercado de Valores Mobiliários; iii) O Banco de Portugal." | ASF, CMVM and the Bank of Portugal are special cybersecurity authorities for financial-sector digital operational resilience, and are covered only in that capacity. | verified |
| **Articulation with DORA:** without prejudice, and no chapter switched off | RJC art. 3.º n.º 9; art. 24.º n.º 7 | "O presente decreto-lei não prejudica o disposto no Regulamento (UE) 2022/2554, do Parlamento Europeu e do Conselho, de 14 de dezembro de 2022, relativo à resiliência operacional digital do setor financeiro." / "Os acordos referidos no n.º 4, quando celebrados por entidades essenciais e importantes abrangidas pelo Regulamento (UE) 2022/2554, do Parlamento Europeu e do Conselho, de 14 de dezembro de 2022, relativo à resiliência operacional digital do setor financeiro, são comunicados às respetivas autoridades nacionais especiais de cibersegurança." | The RJC is without prejudice to DORA and routes DORA entities' information-sharing agreements to the special authorities. Unlike Italy's Art. 3 c. 14 it switches off no chapter for banks or market infrastructures, which stay in Anexo I (sectors 3 and 4). The PDF cites Regulation (EU) 2022/2554 in these two provisions only; its subject, "resiliência operacional digital", appears once more, in art. 15.º n.º 2 b). | verified (absence established by full-text search of the PDF) |
| Territorial rule | RJC art. 4.º n.º 1 | "a) Tenham estabelecimento no território nacional; b) Tratando-se de empresas que oferecem redes públicas de comunicações eletrónicas ou prestam serviços de comunicações eletrónicas acessíveis ao público, disponibilizem os mesmos no território nacional; c) Tratando-se de prestadores de serviços de sistemas de nomes de domínio, registo de nomes de domínio de topo, entidades que prestam serviços de registo de nomes de domínio, prestadores de serviços de computação em nuvem, prestadores de serviços de centro de dados, aos fornecedores de redes de distribuição de conteúdos, prestadores de serviços geridos, aos prestadores de serviços de segurança geridos, bem como prestadores de serviços de mercados em linha, de motores de pesquisa em linha ou de plataformas de serviços de redes sociais: i) Tenham o seu estabelecimento principal no território nacional; ii) Não tendo estabelecimento na União Europeia, o seu representante tenha estabelecimento no território nacional." | Establishment in Portugal; e-communications providers where they provide the service; DNS, TLD, registrars, cloud, data centres, CDNs, MSPs, MSSPs, marketplaces, search engines and social networks by main establishment, or by their representative if established outside the EU. This is the article the diagnostic cited for size independence. | verified |
| **Essential entities: six heads** | RJC art. 6.º n.º 1 | "Para efeitos do presente decreto-lei, consideram-se entidades essenciais: a) As entidades de um dos tipos referidos no anexo i ao presente decreto-lei que excedam os limiares para as médias empresas previstos no artigo 2.º do anexo iii ao presente decreto-lei, correspondentes aos da Recomendação 2003/361/CE, da Comissão, de 6 de maio de 2003; b) Os prestadores de serviços de confiança qualificados e registo de nomes de domínio de topo, e os prestadores de serviços de sistemas de nomes de domínio, independentemente da sua dimensão; c) As empresas que oferecem redes públicas de comunicações eletrónicas ou serviços de comunicações eletrónicas acessíveis ao público que sejam consideradas médias empresas nos termos do artigo 2.º do anexo iii ao presente decreto-lei, correspondentes aos da Recomendação 2003/361/CE da Comissão, de 6 de maio de 2003; d) As entidades da Administração Pública que tenham como atribuições a prestação de serviços nas áreas do desenvolvimento, manutenção e gestão de infraestruturas de tecnologias de informação e comunicação ou aquelas que apresentem um grau particularmente elevado de integração digital na prestação dos seus serviços, e ainda a entidade pública responsável pela área da avaliação educativa; e) As entidades identificadas como entidades críticas nos termos da Diretiva (UE) 2022/2557, do Parlamento Europeu e o Conselho, de 14 de dezembro de 2022, relativa à resiliência das entidades críticas e que revoga a Diretiva 2008/114/CE do Conselho, independentemente da sua dimensão; f) Qualquer outra entidade de um dos tipos constantes dos anexos i ou ii ao presente decreto-lei, referida nas alíneas b) a e) do n.º 2 do artigo 3.º, que seja qualificada como entidade essencial com base no respetivo grau de exposição da entidade aos riscos, na dimensão da entidade e na probabilidade de ocorrência de incidentes e a sua gravidade, incluindo o seu impacto social e económico." | (a) Anexo I types above the medium-enterprise ceilings; (b) **qualified** trust service providers, TLD registries and DNS service providers, any size; (c) public e-communications providers that are medium-sized; (d) public administration entities whose remit is ICT infrastructure, or with a particularly high degree of digital integration, and the public body responsible for educational assessment; (e) CER critical entities, any size; (f) entities qualified as essential by CNCS under the qualitative grounds of art. 3.º n.º 2 b) to e). **Cloud, data-centre and CDN providers are essential only through (a), that is when large.** | verified |
| Important entities | RJC art. 6.º n.º 2 and n.º 3 | "Para efeitos do presente decreto-lei, são entidades importantes as entidades dos tipos referidos nos anexos i e ii ao presente decreto-lei que não sejam consideradas entidades essenciais ao abrigo do número anterior." / "Para efeitos do presente decreto-lei, são também entidades importantes as entidades de um dos tipos constantes nos anexos i ou ii ao presente decreto-lei, referidas nas alíneas b) a e) do n.º 2 do artigo 3.º, que justifiquem tal qualificação com base no respetivo grau de exposição da entidade aos riscos, na dimensão da entidade e na probabilidade de ocorrência de incidentes e a sua gravidade, incluindo o seu impacto social e económico." | Anexo I and II types that are not essential, plus the qualitatively identified entities CNCS qualifies as important. The residual class covers annex types only. | verified |
| Classes are assigned through the art. 8.º procedure | RJC art. 6.º n.º 4; art. 8.º n.º 1 to 3 | "A atribuição das qualificações de entidades essenciais e entidades importantes previstas nos números anteriores resulta dos mecanismos previstos no artigo 8.º" / "As entidades previstas no artigo 3.º identificam-se em plataforma eletrónica disponibilizada pelo CNCS, no prazo de 30 dias após o início da sua atividade ou, caso a entidade já se encontre em atividade aquando da entrada em vigor do presente decreto-lei, no prazo de 60 dias após a disponibilização da referida plataforma eletrónica, sendo responsáveis por manter essa informação devidamente atualizada." / "A qualificação das entidades pelo CNCS com base nos critérios previstos nas alíneas a) a c) e e) do n.º 1 e no n.º 2 do artigo 6.º, e ainda no artigo 7.º, resulta do mecanismo previsto no número anterior." / "A qualificação das entidades pelo CNCS com base nos critérios previstos nas alíneas d) e f) do n.º 1 e no n.º 3 do artigo 6.º, é comunicada com a antecedência mínima de 60 dias ao membro do Governo responsável pela área da cibersegurança e revista pelo menos de dois em dois anos." | Every art. 3.º entity self-identifies on the CNCS platform within 30 days of starting activity, or within 60 days of the platform's availability if already active at entry into force. The size-based and list-based classes (art. 6.º n.º 1 a) to c) and e), n.º 2, art. 7.º) follow from that self-identification. The discretionary ones (art. 6.º n.º 1 d) and f), n.º 3) are CNCS decisions, notified 60 days ahead to the minister, reasoned, after a prior hearing (n.º 4), reviewed at least every two years. | verified |
| A third class for public bodies: entidades públicas relevantes, Grupos A and B | RJC art. 7.º n.º 1 to 3 | "As entidades públicas que não sejam qualificadas como entidades essenciais ou importantes nos termos do artigo anterior, consideram-se entidades públicas relevantes, integrando-se em dois grupos" / Grupo A: "a) Os serviços da administração direta do Estado, central e periférica, com 250 ou mais trabalhadores no seu quadro de pessoal; … c) As entidades da administração indireta do Estado, com mais de 250 trabalhadores no seu quadro de pessoal; … f) As entidades públicas empresariais que excedam os limiares previstos no artigo 2.º do anexo iii ao presente decreto-lei, … g) As entidades administrativas independentes;" / Grupo B: "a) Os serviços da administração direta do Estado, central e periférica, que tenham entre 75 e 249 trabalhadores no seu quadro de pessoal; … f) As entidades públicas empresariais qualificadas como empresas médias nos termos do anexo iii ao presente decreto-lei," | Public entities that are neither essential nor important are *relevant public entities*: Grupo A from 250 workers (direct administration) or above 250 (indirect and autonomous administration), large public enterprises, independent administrative bodies and the art. 3.º n.º 4 bodies; Grupo B from 75 to 249 workers and medium public enterprises. | verified |
| Order of precedence when several classes apply | RJC art. 9.º n.º 1 | "Caso uma entidade se enquadre simultaneamente em mais do que uma qualificação, aplica-se o regime que resultar mais exigente para gerir os riscos que se colocam à segurança das redes e sistemas de informação, de acordo com a seguinte ordem: a) Entidades essenciais; b) Entidades importantes; c) Entidades públicas relevantes do Grupo A; d) Entidades públicas relevantes do Grupo B." | Essential, then important, then Grupo A, then Grupo B. | verified |
| Registrars: their own identification duty, and named apart from the three classes | RJC art. 8.º n.º 6; art. 35.º n.º 3 | "Os prestadores de serviços de registos de nomes de domínio devem identificar-se e comunicar a informação prevista no n.º 2 do artigo 35.º através da plataforma eletrónica disponibilizada pelo CNCS, no prazo de 30 dias após o início da sua atividade." / "As entidades essenciais, importantes, públicas relevantes e os prestadores de serviços de registos de nomes de domínio notificam o CNCS de qualquer alteração aos dados referidos nos números anteriores, no prazo de 30 dias úteis a contar da alteração." | Registrars identify themselves within 30 days of starting activity, and art. 35.º n.º 3 lists them next to, not inside, the essential, important and relevant public classes. Art. 36.º gives them the domain-registration database duty. | verified |
| Anexo I heading | Anexo I | "Setores de importância crítica" | Sectors of critical importance. | verified |
| **Anexo I, sector 8: nine types** | Anexo I, row "8. Infraestruturas digitais" (p. 63) | "Fornecedores de pontos de troca de tráfego" … "Prestadores de serviços de DNS, excluindo operadores de servidores de nomes raiz" … "Registos de nomes de TLD" … "Prestadores de serviços de computação em nuvem" … "Prestadores de serviços de centro de dados" … "Fornecedores de redes de distribuição de conteúdos" … "Prestadores de serviços de confiança" … "Fornecedores de redes públicas de comunicações eletrónicas" … "Prestadores de serviços de comunicações eletrónicas acessíveis ao público" | IXPs; DNS providers except root name server operators; TLD registries; cloud; data centres; CDNs; trust service providers; public e-communications networks; publicly available e-communications services. | verified |
| Anexo I, sector 9: managed services, separate from sector 8 | Anexo I, row "9. Gestão de serviços de tecnologias da informação ou comunicação (entre empresas)" (p. 63) | "Prestadores de serviços geridos" … "Prestadores de serviços de segurança geridos" | MSPs and MSSPs. | verified |
| Anexo II, sector 6: the directive's three digital providers, no registrars | Anexo II, row "6. Prestação de serviços digitais" (p. 64) | "Prestadores de serviço de mercados em linha" … "Prestadores de serviço de motores de pesquisa em linha" … "Prestadores de serviço de plataformas de serviços de redes sociais" | Online marketplaces, search engines, social networks. Registrars are a type in no Portuguese annex. | verified |
| Reading: the registrar is in scope at any size but in neither class | RJC art. 3.º n.º 2 (opening words and a) iii)); art. 6.º n.º 1 b) and n.º 2; art. 35.º n.º 3 | (no new quote; reading of the rows above) | Art. 3.º n.º 2 opens on "entidades de um dos tipos que constam nos anexos i ou ii" yet lists registrars, which no annex lists. Art. 6.º n.º 1 b) leaves them out of the essential list and art. 6.º n.º 2 covers annex types only, so on the letter a registrar is neither essential nor important. It carries the art. 8.º n.º 6, 35.º and 36.º duties. The directive treats registrars the same way (Art. 2(4), Art. 3(3)). | reading of verified texts |
| Reading: two gaps in art. 7.º | RJC art. 7.º n.º 2 and n.º 3 | (no new quote; reading of the row above) | Grupo A takes direct administration from "250 ou mais" workers but indirect and autonomous administration only from "mais de 250"; Grupo B is "entre 75 e 249". On the letter, an indirect or autonomous administration entity with exactly 250 workers, and any public entity under 75 workers, falls in neither group while art. 3.º n.º 3 keeps it in scope. The decree does not resolve this; CNCS practice was not checked. | reading of verified texts |

### What a classifier must answer (reading of the provisions above)

This table is a reading of the quoted provisions, not an additional source. It
assumes a private, autonomous enterprise meeting the art. 4.º territorial rule,
that is not a CER critical entity and that CNCS has not qualified under art. 3.º
n.º 2 b) to e), unless the row says otherwise. Sizes are those of Anexo III
art. 2.º; *large* means above the medium-enterprise ceilings.

| Entity | Micro or small | Medium | Large | Basis |
|---|---|---|---|---|
| Cloud computing, data-centre, CDN or IXP provider | Out | Important | Essential | art. 3.º n.º 1 a); art. 6.º n.º 1 a) and n.º 2 |
| MSP or MSSP (Anexo I sector 9) | Out | Important | Essential | art. 3.º n.º 1 a); art. 6.º n.º 1 a) and n.º 2 |
| DNS service provider (not a root name server operator) or TLD registry | Essential | Essential | Essential | art. 3.º n.º 2 a) iii); art. 6.º n.º 1 b) |
| Qualified trust service provider | Essential | Essential | Essential | art. 3.º n.º 2 a) ii); art. 6.º n.º 1 b) |
| Non-qualified trust service provider | Important | Important | Essential | art. 3.º n.º 2 a) ii); art. 6.º n.º 1 a) and n.º 2 |
| Public e-communications network or publicly available service | Important | **Essential** | Essential | art. 3.º n.º 2 a) i); art. 6.º n.º 1 a) and c), n.º 2 |
| Domain name registration service provider | In scope, neither essential nor important | same | same | art. 3.º n.º 2 a) iii); art. 8.º n.º 6; arts. 35.º and 36.º |
| CER critical entity, any sector | Essential | Essential | Essential | art. 3.º n.º 5; art. 6.º n.º 1 e) |
| Anexo I or II entity meeting art. 3.º n.º 2 b) to e) | In scope; essential or important as CNCS qualifies it | same | same | art. 6.º n.º 1 f) and n.º 3; art. 8.º n.º 3 and 4 |
| Credit institution or market infrastructure (Anexo I sectors 3 and 4) | Out | Important | Essential | art. 3.º n.º 1; art. 6.º; the RJC is without prejudice to DORA (art. 3.º n.º 9) |
| Public administration (art. 3.º n.º 3) or named body (n.º 4) | In scope at any size: essential if art. 6.º n.º 1 a), d), e) or f) applies; important if of an annex type and not essential (n.º 2); otherwise a relevant public entity, Grupo A or B (art. 7.º) | | | art. 3.º n.º 3 and 4; arts. 6.º, 7.º and 9.º |
| Higher-education institution | In scope (art. 3.º n.º 6). A public one follows the row above; for a private one that is neither essential nor important the decree states no class (art. 7.º covers public entities only) | | | art. 3.º n.º 6; arts. 6.º and 7.º |

### What this means for the product

- The essential-at-any-size branch holds exactly three types, and their
  Portuguese citation is **RJC art. 3.º, n.º 2, alínea a), subalíneas ii) and
  iii), with art. 6.º, n.º 1, alínea b)** (annex to DL 125/2025), the trust
  service provider being *qualificado*. The diagnostic's "art. 4.º" is the
  territorial rule; its "RJC art. 4.º + Diretiva NIS 2 art. 3.º" for large
  Anexo I entities should read RJC art. 6.º, n.º 1, alínea a).
- Size-independent heads the diagnostic did not ask about on 2026-10-23: public
  e-communications providers (essential from medium size), non-qualified trust
  service providers (important unless large), registrars (in scope, neither
  class), CER critical entities, the qualitative grounds of art. 3.º n.º 2 b)
  to e), public administration and named bodies (n.º 3, n.º 4) and higher
  education (n.º 6).
- Exits a classifier must offer: art. 3.º n.º 3 f) (Bank of Portugal, CMVM,
  ASF, except as authorities under n.º 8) and n.º 7 (defence, police,
  intelligence, classified networks, and their exclusive private suppliers),
  each limited to the networks it names. DORA is not an exit in Portugal.

### Not read, therefore not asserted

- Regulamento n.º 756/2026 (CNCS), the platform regulation of art. 8.º n.º 7,
  was not re-read for this section. Whether it details the qualification
  procedure, or settles the art. 7.º gaps, is not verified here. (Its arts. 1.º
  and 8.º to 11.º were read on 2026-11-14, see the last section of this file;
  the art. 7.º gaps were not looked for.)
- How CNCS treats group data (partner and linked enterprises) when sizing an
  entity: the decree is silent and no CNCS guidance was read.
- The class of a private higher-education institution that is neither essential
  nor important.
- Two citations earlier in this file attribute to the Regulamento rules that the
  decree itself carries: the 30-day and 60-day identification windows are RJC
  art. 8.º n.º 1 (quoted above), and the 24-month deferral is DL art. 10.º n.º 2,
  "O disposto nos n.os 1 e 2 do artigo 27.º, nos artigos 28.º a 30.º, no artigo
  33.º e nas alíneas b), c) e f) do n.º 1 do artigo 61.º do regime jurídico da
  cibersegurança, aprovado em anexo ao presente decreto-lei, produz efeitos 24
  meses após a publicação da regulamentação referida nos artigos 8.º, 14.º,
  26.º, 31.º, 32.º e 83.º do referido regime." Checked on 2026-11-14: the
  Regulamento restates neither (last section of this file).

## Governance and training: RJC arts. 25.º, 27.º n.º 1 f) and 31.º, DL art. 10.º n.º 2 (verified 2026-10-29)

<!-- meta: theme=governance; type=reference; date=2026-10-29; surfaces=data,doc-gen; guard=none -->

- **Primary text read:** the PDF of the Diário da República recorded at the top
  of this file, https://files.diariodarepublica.pt/1s/2025/12/23400/0000400068.pdf
  (65 pages, sha256 `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`;
  the file carries no digital signature), `pdftotext`. RJC art. 25.º is on PDF
  page 31, art. 27.º on page 32, art. 31.º on pages 34 and 35; DL art. 10.º on
  page 7.
- **Amendments:** the DRE page « Análise Jurídica - Modificações » of DL
  125/2025, rendered with Playwright on 2026-10-29,
  https://diariodarepublica.pt/dr/analise-juridica/modificacoes/decreto-lei/125-2025-962603401,
  reads « Em vigor » and « MODIFICAÇÕES PRODUZIDAS (6 associações) », the acts
  it changes; it lists no act that changes DL 125/2025.
- **Retrieved and read:** 2026-10-29.

The RJC does not copy art. 20(2) of the directive. The management bodies
**ensure** that cybersecurity training actions take place with a regular
periodicity (art. 25.º n.º 1 d)); the training of the holders of the top
management bodies is one of the security measures (art. 27.º n.º 1 f)), whose
effect is deferred (DL art. 10.º n.º 2). The three lists of offences (arts.
61.º to 63.º) do not name art. 25.º.

| Fact | Article | Verbatim quote (Portuguese) | English gloss | Status |
|---|---|---|---|---|
| The bodies' four duties; **(d) is the training duty**: they ensure that training actions take place, with a regular periodicity | RJC art. 25.º n.º 1 | "1 — Os órgãos de gestão, direção e administração das entidades essenciais e importantes: a) Aprovam as medidas de gestão dos riscos de cibersegurança, adotadas em conformidade com o artigo 27.º; b) Supervisionam a aplicação das medidas de gestão dos riscos de cibersegurança; c) Asseguram o cumprimento das medidas de supervisão e de execução, a que se refere o capítulo vi; d) Asseguram a realização, com uma periodicidade regular, de ações de formação em cibersegurança, de forma a promover uma cultura de gestão interna sobre práticas de gestão dos riscos de cibersegurança." | The management, direction and administration bodies of essential and important entities (a) approve the risk-management measures adopted under art. 27, (b) supervise their application, (c) ensure compliance with the supervision and enforcement measures of chapter VI, (d) ensure that cybersecurity training actions are carried out with a regular periodicity, to promote an internal management culture on cyber risk-management practices. | verified (DR, 1.ª série, n.º 234, 2025-12-04, 2026-10-29) |
| The holders' liability, and no delegation except to one of them | RJC art. 25.º n.os 2 and 3 | "2 — Os titulares dos órgãos de gestão, direção e administração podem responder por ação ou omissão, com dolo ou culpa grave, nos termos da legislação aplicável, pelas infrações previstas no presente decreto-lei. 3 — A responsabilidade e poderes necessários para o cumprimento das obrigações referidas no presente artigo não podem ser delegados, exceto num dos titulares dos órgãos de gestão, direção e administração." | The holders of these bodies may answer, for wilful or grossly negligent acts or omissions, for the infringements of the decree-law; the responsibility and powers for these obligations cannot be delegated, except to one of the holders of these bodies. | verified (DR, 1.ª série, n.º 234, 2025-12-04, 2026-10-29) |
| The training of the holders of the top management bodies, and of workers, is one of the cybersecurity measures | RJC art. 27.º n.º 1 f) | "f) Práticas básicas de ciber-higiene e formação em cibersegurança, incluindo os titulares de órgãos máximos de gestão e trabalhadores;" | Basic cyber-hygiene practices and cybersecurity training, including the holders of the top management bodies and workers. | verified (DR, 1.ª série, n.º 234, 2025-12-04, 2026-10-29) |
| ⚠️ **Deferred:** art. 27.º n.os 1 and 2 take effect 24 months after the publication of the regulations of arts. 8, 14, 26, 31, 32 and 83; art. 25.º is not in the list | DL art. 10.º n.º 2 | "2 — O disposto nos n.os 1 e 2 do artigo 27.º, nos artigos 28.º a 30.º, no artigo 33.º e nas alíneas b), c) e f) do n.º 1 do artigo 61.º do regime jurídico da cibersegurança, aprovado em anexo ao presente decreto-lei, produz efeitos 24 meses após a publicação da regulamentação referida nos artigos 8.º, 14.º, 26.º, 31.º, 32.º e 83.º do referido regime." | Art. 27(1) and (2), arts. 28 to 30, art. 33 and art. 61(1)(b), (c) and (f) of the RJC take effect 24 months after the publication of the regulations referred to in its arts. 8, 14, 26, 31, 32 and 83. The date is not computed here. | verified (DR, 1.ª série, n.º 234, 2025-12-04, 2026-10-29) |
| The cybersecurity officer proposes the training actions of art. 25.º n.º 1 d) | RJC art. 31.º n.º 2 d) | "d) Contribuir para a promoção de uma cultura de cibersegurança na entidade, propondo, nomeadamente, as ações de formação em cibersegurança previstas na alínea d) do n.º 1 do artigo 25.º;" | Contribute to a cybersecurity culture in the entity, in particular by proposing the training actions of art. 25(1)(d). | verified (DR, 1.ª série, n.º 234, 2025-12-04, 2026-10-29) |

**For a training record.** A Portuguese attestation cites art. 25.º, n.º 1,
alínea d), of the RJC, approved in the annex to Decreto-Lei n.º 125/2025. Its
words are that the bodies ensure that training actions take place with a
regular periodicity; they do not say that each member attends. The members
appear in art. 27.º n.º 1 f), "incluindo os titulares de órgãos máximos de
gestão", which DL art. 10.º n.º 2 defers. No provision read sets an interval, a duration, a certificate
or a provider.

## Incident notification under the RJC: five acts, not the directive's three (read 2026-10-28)

<!-- meta: theme=incident; type=deadline-model; date=2026-10-28; surfaces=marketing,ui,data; guard=apps/web/test/pt-incident-timeline.test.ts -->

- **Source read:** Decreto-Lei n.º 125/2025, Diário da República, 1.ª série,
  n.º 234, 04-12-2025, official PDF
  `https://files.diariodarepublica.pt/1s/2025/12/23400/0000400068.pdf`
  (SHA-256 `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`),
  arts. 40.º to 44.º and 7.º, 8.º, 25.º, 31.º to 33.º, 55.º, 61.º read in full.
- **Retrieved:** 2026-10-28.

| Fact | Article | Verbatim (official) | Status |
|---|---|---|---|
| Relevant public entities notify like essential and important ones | art. 40.º n.º 1 | "As entidades essenciais, importantes e públicas relevantes notificam qualquer incidente significativo à autoridade de cibersegurança competente." | verified |
| Initial notification: **24 hours** from the entity's conclusion | art. 42.º n.º 1 | "assim que a entidade essencial, importante ou pública relevante concluir que existe, ou possa vir a existir, um incidente significativo, sem demora injustificada e até 24 horas após essa verificação" | verified |
| The **72-hour** act is an update, **only when necessary** | art. 42.º n.º 3 | "Quando necessário, a entidade essencial, importante ou pública relevante envia à autoridade de cibersegurança competente uma atualização da notificação inicial até 72 horas após a verificação do incidente significativo" | verified |
| End of significant impact: **24 hours** after the impact ends | art. 43.º n.º 1 | "A notificação do fim de impacto significativo do incidente deve ser submetida à autoridade de cibersegurança competente, sem demora injustificada e dentro do prazo de 24 horas após o fim do impacto." | verified |
| Final report: **30 working days** from the end-of-impact notification | art. 44.º n.º 1 | "O relatório final deve ser submetido à autoridade de cibersegurança competente, no prazo de 30 dias úteis a contar da data da notificação do fim de impacto significativo do incidente." | verified |
| Still running at the final-report deadline: **weekly interim reports, on request** | art. 44.º n.º 3 | "deve apresentar relatório intercalar a autoridade de cibersegurança competente, a pedido destas entidades e com periodicidade semanal até ao momento da apresentação do relatório final" | verified |
| Resolved within **two hours** of detection: the end-of-impact notification only | art. 41.º n.º 2 | "Nos casos em que o incidente é resolvido nas duas horas após a sua deteção, as entidades referidas ficam apenas obrigadas ao envio da notificação do fim de impacto significativo." | verified |

**What the product said.** The incident configuration (`INCIDENT_REPORTING_PT`)
renders the directive's model: an "alerta precoce" at 24 hours, a mandatory
"notificação" at 72 hours, and a final report "within 1 month of
notification". A comment beside it already knew the final report runs 30
working days from the end of impact and deferred the fix. The public page
`/pt/notificacao-incidente-cncs` had the 30 working days right, but said the
end-of-impact notification has "no numeric deadline" (it has 24 hours),
presented the 72-hour update as mandatory, and described the directive's
progress report instead of art. 44.º n.º 3. The two-hour rule appeared nowhere.

**Relevant public entities (art. 7.º, 33.º, 55.º, 61.º), for the
public-administration page.** Grupos A and B are defined by the decree itself,
by headcount (Grupo A: direct administration of the State or the autonomous
regions from 250 workers, indirect and autonomous administration above 250,
public enterprises above the medium-enterprise ceilings, independent
administrative bodies, the bodies of art. 7.º n.º 2 h); Grupo B: 75 to 249
workers, medium public enterprises). Their security measures are set by CNCS
regulation in proportion to the group (art. 33.º n.º 1 and 2); their
supervision is the one of important entities (art. 33.º n.º 3, art. 55.º);
very serious offences carry EUR 16 000 to 4 000 000 (Grupo A) and EUR 8 000
to 350 000 (Grupo B) for a legal person (art. 61.º). The duties of arts. 25.º
(management body), 31.º (cybersecurity officer) and 32.º (permanent contact
point) are written for essential and important entities. The page
`/pt/administracao-publica-municipios` said the opposite on six points (groups
"by population", a threshold "to be fixed by CNCS regulation", Grupo A
"equivalent to essential entities, ex ante supervision", IPSS and foundations
in Grupo B, registration "within 20 working days (art. 8.º n.º 5)", the art. 21.º
and 39.º citations), and carried an unsourced municipality count ("308 em
Portugal continental + 11 nas Regiões Autónomas"), removed rather than
replaced since no official count was read.

## The RJC's incident regime in the product: acts, instants, readings (2026-10-28)

<!-- meta: theme=incident; type=deadline-model,test-pinned; date=2026-10-28; surfaces=data,ui,prompt,doc-gen,mcp,i18n,test; guard=packages/regulatory-data/test/pt-incident-notification-model.test.ts,apps/core-api/test/incident-acts-pt.test.ts,apps/core-api/test/incident-deadlines-regression.test.ts,packages/regulatory-data/test/legal-frames.test.ts -->

The section above records the five clocks of arts. 40.º to 44.º and the two
public pages they corrected. This one records what the product computed, what
it computes now, and the provisions the computation needs beyond the clocks.
Same official PDF, read on the same day:
https://files.diariodarepublica.pt/1s/2025/12/23400/0000400068.pdf, converted
with `pdftotext`; PDF pages: art. 2.º b) p. 9; art. 15.º p. 21; art. 40.º
n.º 1 p. 39; art. 40.º n.º 6, art. 41.º and the start of art. 42.º p. 40;
art. 42.º n.º 3 and art. 43.º p. 41; art. 44.º p. 42.

### The defect, and the test that held it

Every country's deadlines came from one engine,
`apps/core-api/src/lib/article23-deadlines.ts`: 24 h early warning, 72 h
notification, final report one month after the notification. Portugal went
through it like every other country, so a Portuguese entity, a municipality
among them, was shown a mandatory notification at 72 hours, no end-of-impact
notification at all, and a final report a month after a notification the RJC
does not require. `packages/regulatory-data/test/country-configs-incident-reporting.test.ts`
asserted 24 / 72 / 720 hours for every configuration, Portugal included, so the
error was pinned by a test. The configuration's own comment had called the
final report "a known approximation" since April, and quoted art. 44.º n.º 1 in
quotation marks with words that are not in the decree ("30 dias úteis após a
verificação da circunstância que pôs fim à situação de impacto significativo");
the decree counts from the date of the end-of-impact NOTIFICATION.

### Provisions the computation needs, beyond the five clocks

| Fact | Article | Verbatim (official) | What it means for the product | Status |
|---|---|---|---|---|
| Who receives | RJC art. 2.º b); art. 15.º n.º 2 a) | "«Autoridade de cibersegurança competente», o Centro Nacional de Cibersegurança (CNCS), ou, quando aplicável, a autoridade nacional setorial de cibersegurança competente nos termos da alínea a) do n.º 2 do artigo 15.º, sem prejuízo das reservas de competência exclusiva de entidades públicas com responsabilidades em matéria de investigação criminal, de produção de informações e de ciberdefesa;" / "i) O Gabinete Nacional de Segurança (GNS), no que respeita aos serviços de confiança nas transações eletrónicas no mercado interno; ii) A Autoridade Nacional de Comunicações (ANACOM), no que respeita à matéria das comunicações eletrónicas e dos serviços postais;" | The act labels say "the CNCS, or the GNS or ANACOM in their sectors". | verified |
| Channel | RJC art. 40.º n.º 6 | "As notificações devem ser submetidas na plataforma eletrónica referida no n.º 7 do artigo 8.º" | The entity files on the CNCS platform; Reglyze records the submission and sends nothing. | verified |
| The mandatory acts | RJC art. 41.º n.º 1 | "Por cada incidente sujeito a notificação obrigatória, as entidades essenciais, importantes e públicas relevantes submetem: a) Uma notificação inicial, nos termos do artigo 42.º; b) Uma notificação de fim do impacto significativo, nos termos do artigo 43.º; c) Um relatório final, nos termos dos artigos 44.º" | Three mandatory acts walk the step machine; the 72-hour update and the interim report are not in the list. | verified |
| An interim report can be requested | RJC art. 41.º n.º 3 | "Sem prejuízo do disposto no número anterior, as entidades essenciais, importantes e públicas relevantes podem ainda ser notificadas para apresentar um relatório intercalar, nos termos do artigo 44.º" | The interim report is a conditional stage with no clock until the authority asks. | verified |
| The final report needs both instants | RJC art. 44.º n.º 2 a) and b) | "a) Data e hora em que o incidente assumiu o impacto significativo; b) Data e hora em que o incidente perdeu o impacto significativo;" | Why the incident records the end of the significant impact. | verified |
| "Resolvido" is not "fim do impacto" | RJC art. 41.º n.º 2 read with art. 44.º n.º 3 | (the two quotes in the section above) | Art. 44.º n.º 3 has an incident still "em curso" after its significant impact ended, so the decree keeps resolution and end of impact apart. The two-hour relief is keyed on a separate resolution instant measured from detection, never inferred from the end of impact, which can come first and would grant the relief too often. | verified (reading) |
| No trust-service-provider derogation | RJC arts. 40.º to 44.º; full-text search of the PDF | (absence) | The directive gives trust service providers 24 hours instead of 72 (art. 23(4), subparagraph after point (e)). The RJC needs no such rule, since every entity's initial notification is already due within 24 hours, and has none: the PDF mentions "serviços de confiança" only in the definitions, the scope (art. 3.º), the essential-entity list (art. 6.º), art. 15.º and Anexo I. The configuration carries `null`, and the incident page and the MCP tool no longer say "24 h instead of 72 h" for Portugal. | verified (absence established by full-text search of the PDF) |

### What the product does with it

- **Data:** `INCIDENT_REPORTING_PT.notificationModel` in
  `packages/regulatory-data/src/country-configs/incident-reporting.ts` lists the
  four timed acts in order, each with what starts its clock (the awareness
  anchor, the end of impact, or the submission of another act), its period
  (hours, or working days of the Portuguese calendar), whether it is mandatory
  or sent only when necessary, and which acts remain due when the incident is
  resolved within two hours of detection. The interim report is the
  configuration's single conditional stage. A country without a
  `notificationModel` keeps the directive's clocks, computed by the same
  function with the same arguments as before.
- **Engine:** `apps/core-api/src/lib/incident-acts.ts` reads that model without
  knowing the country. The routes, the reminders, the MSP portfolio feed, the
  incident page, the MCP tool and the tabletop facilitator read the engine or
  the model, never a hard-coded 24 / 72 / 720.
- **Generated documents:** `describeNotificationModel` words the same model in
  Portuguese for the legal frame spliced into every Portuguese document
  (`packages/regulatory-data/src/doc-corpus/legal-frames.ts`) and for the
  QNRCS incident-plan prompt (`apps/ai-service/src/lib/native-doc-prompts.ts`),
  which until then only said "remit to the notification obligations" and let
  the model supply the directive's clocks. The deterministic template used
  when AI generation fails (`apps/core-api/src/lib/document-generator.ts`)
  builds its incident tables from the same model.
- **Record:** `incidents.impact_ended_at` and `incidents.resolved_at`
  (migration 0109), and the report type `end_of_impact`.
- **Readings chosen so that no date shown is later than the law allows:** hour
  periods run from the recorded instant (Código Civil art. 279.º b) and d),
  next section, would allow more); before the end-of-impact notification is
  submitted, the final report is shown as a ceiling computed as if that
  notification were sent at its own deadline, exactly as the engine already
  treats the directive's final report before the notification.

### Not read, therefore not asserted

- The CNCS technical instruction on the format and procedure of notification
  and the incident taxonomy (RJC art. 41.º n.º 4) was not read; nothing in the
  product depends on it.
- The "Aviso CNCS sobre notificação de incidentes graves" of 4 December 2025,
  recorded in `packages/regulatory-data/src/nis2-mappings/soft-law/pt.yaml` and
  referenced by `INCIDENT_REPORTING_PT.softLawRefs`, was not found. Its entry
  cites "RJC art. 32.º" for incident notification, and RJC art. 32.º is the
  *ponto de contacto permanente*; the notification articles are 40.º to 44.º.
  It stays a lead to check until someone reads the notice itself.

## Working days for the RJC final report: Código do Trabalho art. 234.º, Código Civil art. 279.º, CPA art. 87.º (read 2026-10-28)

<!-- meta: theme=incident; type=reference; date=2026-10-28; surfaces=data; guard=packages/regulatory-data/test/pt-working-days.test.ts -->

The RJC counts the final report in *dias úteis* (art. 44.º n.º 1) and does not
say how to count them. The three texts below do.

- **Código do Trabalho** (Lei n.º 7/2009, de 12 de fevereiro), art. 234.º
  "Feriados obrigatórios":
  - n.º 1 in the wording of **Lei n.º 8/2016, de 1 de abril**, art. 2.º,
    Diário da República, 1.ª série, N.º 64, 1 April 2016, p. 1112:
    https://files.diariodarepublica.pt/1s/2016/04/06400/0111201112.pdf (fetched
    with `curl`, read with `pdftotext`). Its art. 3.º: "A presente lei entra em
    vigor no dia seguinte ao da sua publicação."
  - n.º 2 and n.º 3, and the absence of any later change, read on the DRE
    consolidated version,
    https://diariodarepublica.pt/dr/legislacao-consolidada/lei/2009-34546475-73982045
    (rendered with Playwright). It records the article as "Alterado pelo/a Artigo 2.º do/a Lei
    n.º 8/2016 ... em vigor a partir de 2016-04-02" and, before that, by Lei
    n.º 23/2012, and lists no later change to this article. The page itself warns that the
    consolidated version "não tem valor legal".
- **Código Civil**, art. 279.º "Cômputo do termo", DRE consolidated version,
  https://diariodarepublica.pt/dr/legislacao-consolidada/decreto-lei/1966-34509075-49784875
  (rendered with Playwright; no change to the article recorded).
- **Código do Procedimento Administrativo** (Decreto-Lei n.º 4/2015, de 7 de
  janeiro), art. 87.º "Contagem dos prazos", Diário da República, 1.ª série,
  N.º 4, 7 January 2015, pp. 69 and 70 of
  https://files.dre.pt/1s/2015/01/00400/0005000087.pdf (the original
  publication; later amendments of the CPA were not checked for this article).
- **Retrieved and read:** 2026-10-28.

| Fact | Provision | Verbatim quote (Portuguese) | English gloss | Status |
|---|---|---|---|---|
| The thirteen national public holidays | Código do Trabalho art. 234.º n.º 1 (Lei n.º 8/2016, art. 2.º) | "São feriados obrigatórios os dias 1 de janeiro, de Sexta-Feira Santa, de Domingo de Páscoa, 25 de abril, 1 de maio, de Corpo de Deus, 10 de junho, 15 de agosto, 5 de outubro, 1 de novembro, 1, 8 e 25 de dezembro." | Ten fixed dates and three movable feasts: Good Friday, Easter Sunday and Corpus Christi. | verified |
| Good Friday may move locally | Código do Trabalho art. 234.º n.º 2 | "O feriado de Sexta-Feira Santa pode ser observado em outro dia com significado local no período da Páscoa." | A local observance; the national calendar keeps Good Friday. | verified (consolidated text) |
| A specific law may move a holiday to the Monday | Código do Trabalho art. 234.º n.º 3 | "Mediante legislação específica, determinados feriados obrigatórios podem ser observados na segunda-feira da semana subsequente." | No such law is encoded. One would require the calendar to be updated. | verified (consolidated text) |
| The day of the event is not counted | Código Civil art. 279.º b) | "Na contagem de qualquer prazo não se inclui o dia, nem a hora, se o prazo for de horas, em que ocorrer o evento a partir do qual o prazo começa a correr;" | The 30 working days start the day after the end-of-impact notification. | verified (consolidated text) |
| 24 hours is a one-day period | Código Civil art. 279.º d) | "É havido, respectivamente, como prazo de uma ou duas semanas o designado por oito ou quinze dias, sendo havido como prazo de um ou dois dias o designado por 24 ou 48 horas;" | Read with b), this could carry a 24-hour act to the end of the next day. The product keeps the recorded instant plus 24 hours, which is never later. | verified (consolidated text) |
| Administrative counting | CPA art. 87.º b), c), f), g) | "b) Não se inclui na contagem o dia em que ocorra o evento a partir do qual o prazo começa a correr; c) O prazo fixado suspende-se nos sábados, domingos e feriados; ... f) O termo do prazo que coincida com dia em que o serviço perante o qual deva ser praticado o ato não esteja aberto ao público, ou não funcione durante o período normal, transfere -se para o primeiro dia útil seguinte; g) Considera-se que o serviço não está aberto ao público quando for concedida tolerância de ponto, total ou parcial." | Same exclusion of the first day; Saturdays, Sundays and holidays are not counted. Where the CPA applies, a *tolerância de ponto* on the last day moves the end of the period later; the product does not apply that move. | verified (original publication) |

**What the product computes**
(`packages/regulatory-data/src/calendars/working-days.ts`):

- A working day is Monday to Friday and not one of the thirteen days of
  art. 234.º n.º 1.
- The movable feasts are the ecclesiastical computation, which the law names
  and does not define: Easter Sunday by the Gregorian computus, Good Friday two
  days before it, Corpus Christi sixty days after it (the Thursday after
  Trinity Sunday). Cross-check for 2026 against a government page, not the law:
  the Embassy of Portugal in Ankara lists "03/04/2026 Sexta-feira Santa" and
  "04/06/2026 Corpo de Deus"
  (https://ancara.embaixadaportugal.mne.gov.pt/pt/a-embaixada/calendario-de-feriados).
- The day of the notification is excluded and the period ends at 24:00 of the
  thirtieth working day. The calendar date is taken in the earliest of the two
  Portuguese time zones and the end of the day in the latest one to close
  (Atlantic/Azores and Europe/Lisbon), so an entity in the Azores and one on the
  mainland never see a later date than their own clock would give them.
- Counted as working days, so that the date shown is never later than the law
  allows: Carnival Tuesday, which art. 234.º n.º 1 does not list, municipal
  holidays, the regional holidays of the Azores and Madeira, and days of
  *tolerância de ponto*.

## Incident routing by sector: the GNS, ANACOM and the CNCS platform (read 2026-10-29)

<!-- meta: theme=incident; type=reference,surface-inconsistency; date=2026-10-29; surfaces=data,ui,mcp,doc-gen,prompt; guard=packages/regulatory-data/test/incident-recipients.test.ts,packages/regulatory-data/test/incident-recipient-reads.test.ts,apps/core-api/test/incident-recipients-routes.test.ts -->

The row "Who receives" of the section on the RJC's incident regime (art. 2.º b)
with art. 15.º n.º 2 a)) was recorded on 2026-10-28 and reached the act labels
only. The configuration had no sector authority, so every surface that names a
recipient named the CNCS, a postal operator included. Same official PDF
(https://files.diariodarepublica.pt/1s/2025/12/23400/0000400068.pdf), read again
on 2026-10-29 for what routing needs beyond the definition; PDF pages: art. 8.º
pp. 17-18; art. 15.º p. 21; art. 40.º pp. 39-40; Anexo I p. 63; Anexo II p. 64.

| Fact | Article | Verbatim (official) | What it means for the product | Status |
|---|---|---|---|---|
| The recipient is the competent cybersecurity authority | art. 40.º n.º 1 | "As entidades essenciais, importantes e públicas relevantes notificam qualquer incidente significativo à autoridade de cibersegurança competente." | Whoever art. 2.º b) designates for the entity's matter receives the notification: the CNCS, or the GNS or ANACOM in theirs. | verified |
| One channel, whichever authority receives | art. 40.º n.º 6; art. 8.º n.º 1 | "As notificações devem ser submetidas na plataforma eletrónica referida no n.º 7 do artigo 8.º" / "As entidades previstas no artigo 3.º identificam-se em plataforma eletrónica disponibilizada pelo CNCS" | A postal operator notifies ANACOM on the CNCS platform. The channel of every Portuguese recipient is the CNCS's; no URL of ANACOM or of the GNS is asserted. | verified |
| Notifying several authorities at once is a possibility, not a duty | art. 40.º n.º 7 | "Às entidades essenciais, importantes e públicas relevantes é assegurada a possibilidade de notificar um incidente, simultaneamente, à autoridade de cibersegurança competente, às autoridades especiais de cibersegurança, bem como às entidades previstas no n.º 5, através da plataforma prevista no n.º 7 do artigo 8.º, nos termos a definir por protocolo outorgado entre as referidas autoridades." | No parallel recipient is modelled: the special authorities of art. 15.º n.º 2 b) may be notified through the platform, and the decree does not require it. | verified |
| The postal sector is one entity type, all of it postal services | Anexo II, sector 1 | "Serviços postais e de estafeta" / "Prestadores de serviços postais na aceção da Lei n.º 17/2012, de 26 de abril, na sua redação atual, incluindo prestadores de serviços de estafeta" | ANACOM's "serviços postais" (art. 15.º n.º 2 a) ii)) cover the whole sector, so `postal_and_courier` routes to ANACOM automatically. | verified (reading) |
| Electronic communications and trust services are three of the nine digital-infrastructure entity types | Anexo I, sector 8 | "Prestadores de serviços de confiança" / "Fornecedores de redes públicas de comunicações eletrónicas" / "Prestadores de serviços de comunicações eletrónicas acessíveis ao público" (beside IXPs, DNS providers, TLD registries, cloud, data centres and CDNs) | An organisation records one sector and no entity type, so the GNS and ANACOM are conditional notes for `digital_infrastructure`, never a route. | verified |

What the product does with it: `INCIDENT_REPORTING_PT.sectorCompetentAuthorities`
carries three entries that `receivesNotification` (ANACOM for postal services,
automatic; ANACOM for electronic communications and the GNS for trust services,
both conditional), and `resolveIncidentRecipients` in
`packages/regulatory-data/src/country-configs/incident-recipients.ts` reads them
for the incident page and API, the reminder e-mail, the MSP feed, the document
template, the tabletop facilitator and the MCP tool. The national recipient's
legal basis is stated as art. 40.º n.º 1 and art. 2.º b), its channel as
art. 40.º n.º 6.

## The getting-started page still described the directive's model (fixed 2026-10-29)

<!-- meta: theme=incident; type=surface-inconsistency,deadline-model; date=2026-10-29; surfaces=marketing,i18n; guard=apps/web/test/nis2-start-incident-terms.test.ts -->

The correction of 2026-10-28 (arts. 41.º to 44.º, above) reached the incident
configuration and `/pt/notificacao-incidente-cncs`. It did not reach the
incident line of the NIS2 getting-started page, a page shared by every locale,
whose Portuguese text told a reader under the RJC: « alerta precoce em 24 h,
notificação completa em 72 h, relatório final em um mês ». That is the
directive's model, and not even its Portuguese wording: the Portuguese version
of art. 23(4)(a) says « alerta rápido » (EUR-Lex, read 2026-10-29).

The line now states the RJC's acts with the verbatim above:
- a « notificação inicial » up to 24 hours after the entity concludes that a
  significant incident exists or may exist;
- an update up to 72 hours, when necessary;
- the « notificação do fim de impacto significativo » within 24 hours of the
  end of the impact;
- the final report within 30 working days of that notification.

The same change gave the Italian, Polish, Croatian and Slovenian lines their
own statutes' terms. The languages read in several member states keep the
directive's terms.

## Defect: an association and a Brazilian body were named as Portugal's authority (found 2026-11-05)

<!-- meta: theme=governance; type=fabrication,surface-inconsistency; date=2026-11-05; surfaces=marketing,test; guard=apps/web/test/pt-authority-is-the-cncs.test.ts -->

- **The fact, already in this file** (first section, fact table): "o Centro
  Nacional de Cibersegurança (CNCS) reforça a sua função de autoridade nacional
  de cibersegurança" (Decreto-Lei n.º 125/2025, preâmbulo). The CNCS is
  Portugal's national cybersecurity authority.
- **What three public pages said**, in up to five languages (17 lines):
  - `/nis2-training`: content aligned with "national transpositions (ANSSI, BSI,
    ACN, APDC)", and a sentence about curricula that regulators impose, with the
    example "ANPD/APDC for Portuguese essential entities".
  - `/nis2-msp`: "National authorities (ANSSI, BSI, ACN, CNCS, APDC) are now
    asking MSPs to produce per-client evidence on demand", and the same list
    for the authorities "wired in from day one".
  - `/nis2-article-20-training`: "ANSSI in France, BSI in Germany, ACN in Italy,
    APDC in Portugal".
- **What those names are.** APDC is the Associação Portuguesa para o
  Desenvolvimento das Comunicações, a trade association. ANPD is Brazil's
  data-protection authority; nothing Portuguese bears that name.

**How it got there.** `docs/research/msp-interviews-2026-05.md` lists the APDC
member directory as a place to look for Portuguese interviewees. The acronym was
later copied into page copy beside ANSSI, BSI and ACN, as if it were their
Portuguese counterpart. No prompt, no service and no generated document carries
either name: the search covered `packages/prompts`, `packages/regulatory-data`,
every service and the training decks.

**Corrected.** The lists name the CNCS; the invented Portuguese example is
removed from the sentence about curricula, which keeps its two other examples.
`apps/web/test/pt-authority-is-the-cncs.test.ts` refuses ANPD anywhere on the
site and APDC anywhere it is not named as a member network. Run against the
pages as they stood, it lists the 17 lines.

**Left open.**

- The sentence about curricula keeps "ANSSI for OIVs/OSEs in France" and
  "BaFin/BSI for German finance" as examples of regulators that mandate a
  curriculum. Neither is recorded in this corpus.
- The claims those lists support ("are now asking MSPs to produce per-client
  evidence on demand", "have begun publishing inspection criteria") are
  marketing statements with no record here either.



## What the scope check says on public administration (2026-11-05)

<!-- meta: theme=scoping; type=reference; date=2026-11-05; surfaces=data,prompt; guard=packages/regulatory-data/test/national-size-tests.test.ts,apps/ai-service/test/auto-scoping-national-rules.test.ts -->

The engine read the directive's sentences. Art. 3.º n.º 3 puts every level in
scope with no size condition, and art. 7.º has a third class the engine does not
have. Each verdict now says that, and says what it stands for: essential at State
level, which can overstate, and important at regional and local level, where the
public-administration configuration gives a municipality Grupo A. Scoping a
Portuguese public body is the MyCiber procedure of art. 8.º, not this check.

## The public-administration configuration said what the page was corrected for (fixed 2026-11-05)

<!-- meta: theme=scoping; type=law-misread; date=2026-11-05; surfaces=data,ui; guard=packages/regulatory-data/test/public-admin-it-follows-the-decree.test.ts -->

The page `/pt/administracao-publica-municipios` was corrected earlier for putting
IPSS and foundations in Grupo B. The onboarding block `PUBLIC_ADMIN_PT` still said
it, with three other points, in five languages.

| It said | The decree says |
|---|---|
| An IPSS is a relevant public entity, Grupo B | Art. 7.º n.º 1 opens on "As entidades públicas". An IPSS is private |
| A municipality is Grupo A if larger, Grupo B if smaller | The groups go by workers: above 250, and 75 to 249 (art. 7.º n.º 2 and n.º 3). Below 75 no group is named |
| A public university is Grupo A, under art. 7.º and Anexo I | Higher education is in scope by art. 3.º n.º 6, and a public institution follows the rule for public administration |
| 308 municipalities, 14 universities, 14 polytechnics | No official count was read. Removed |
| A hospital is essential by Annex I and its size, large hospitals "comfortably" above 250 | Above the medium-enterprise ceilings a hospital is essential, a medium one important (art. 6.º), and only if neither is it a relevant public entity (art. 7.º) |
| The Tribunal de Contas and the IGF inspect NIS 2 evidence, and an IPSS signs as a relevant public entity | Nothing read says the first, and art. 7.º excludes the second. Removed |

The classification of these types is `threshold_dependent`, since the class comes
from the size rows and the art. 8.º procedure.

## Ten other surfaces still said what the public-administration page was corrected for (fixed 2026-11-05)

<!-- meta: theme=scoping; type=surface-inconsistency; date=2026-11-05; surfaces=marketing,ui; guard=apps/web/test/pt-article-7-every-page.test.ts -->

The corrected page is `/pt/administracao-publica-municipios`. The landing, the
quick diagnostic, the FAQ and the pages on classes, registration, QNRCS and hosting
went on saying: some IPSS are in Grupo B; the groups go by kind of body, with the
central State, the Armed Forces and municipalities in Grupo A; Grupo A is under ex
ante supervision; the operational duties are those of essential entities; and the
measures are those of art. 27.º. The class page also carried "308 + 11" municipalities.

Each now says what the rows of the section on relevant public entities say: art.
7.º is for public entities that are neither essential nor important, the groups go
by workers, supervision is the one of important entities, and the measures are the
ones CNCS sets per group.

## The Regulamento carries neither the registration windows nor the deferral, and RJC art. 28.º has no n.º 2 (read 2026-11-14)

<!-- meta: theme=registration,supply-chain; type=wrong-citation; date=2026-11-14; surfaces=data,ui,marketing; guard=apps/web/test/pt-public-pages-say-the-window-closed.test.ts -->

- **Primary texts read:** the two PDFs of the Diário da República recorded
  above, `pdftotext`. DL 125/2025, 1.ª série n.º 234, 2025-12-04: 65 pages,
  sha256 `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`,
  the file read on 2026-10-29; RJC art. 28.º is on PDF page 33. Regulamento
  n.º 756/2026, 2.ª série n.º 118, 2026-06-22: 89 pages, sha256
  `d842b56d73b59aa0d47023c80fa1b1f3fdee1912b211f17a350655fe758f50b3`, no
  digital signature; art. 1.º on page 2, arts. 8.º to 10.º on pages 6 to 8,
  arts. 34.º and 35.º on page 19.
- **Why:** the product cited "Regulamento n.º 756/2026, art. 8.º n.º 1" for the
  60-day window and "Regulamento n.º 756/2026, art. 10.º n.º 2" for the
  24-month deferral, and its registration kit announced a CNCS regulation on
  "relevant suppliers" under "RJC art. 28.º n.º 2". The note in the scope
  section above had flagged the first two as unchecked.

| Fact | Article | Official text | Consequence |
|---|---|---|---|
| The windows of the identification on the platform are the decree's | RJC art. 8.º n.º 1 | Quoted in the scope section above ("no prazo de 30 dias após o início da sua atividade ou, caso a entidade já se encontre em atividade aquando da entrada em vigor do presente decreto-lei, no prazo de 60 dias após a disponibilização da referida plataforma eletrónica"). The articles of the Regulamento contain neither "60 dias" nor "30 dias". | Cite "RJC, art. 8.º n.º 1" for the windows. |
| The Regulamento's art. 8.º is the content of the self-identification form | Regulamento art. 8.º n.os 1 and 2 | "A autoidentificação das entidades essenciais, importantes e públicas relevantes, com vista à sua qualificação, resulta do preenchimento de formulário(s) eletrónico(s) disponível(eis) na plataforma eletrónica, do(s) qual(is) devem constar os dados estritamente necessários à respetiva qualificação das entidades [...] designadamente: a) Nome da entidade em causa; b) Número de identificação fiscal; c) Se aplicável, o(s) setor(es) e subsetor(es) pertinentes [...]; d) Tipo de entidade [...]; e) Estabelecimento [...]; f) Endereço e dados de contacto atualizados, incluindo os endereços de correio eletrónico; e g) Se aplicável, uma lista dos Estados-Membros da União Europeia em que prestam serviços [...]; h) Número de trabalhadores [...]; i) Se aplicável, o volume de negócios anual ou balanço total anual; j) A adesão ao serviço público de notificações eletrónicas [...]". N.º 2 adds, for the digital-infrastructure and digital-service providers it names, the addresses of their establishments or representative, their contacts and the Member States where they provide services. | The form asks no list of suppliers. Citing the Regulamento's art. 8.º for which data the form asks is right. |
| What the Regulamento regulates | Regulamento art. 1.º n.º 1 | a) the platform, "nos termos do n.º 7 do artigo 8.º"; b) incident notifications, arts. 40.º n.º 6 and 45.º; c) communications, art. 83.º; d) the QNRCS, art. 14.º n.º 2; e) the risk matrix, arts. 20.º n.º 1 e) and 26.º n.º 5; f) residual risk, art. 29.º n.º 1; g) the minimum measures, art. 26.º n.º 5; h) the cybersecurity officer and the permanent contact point, arts. 31.º n.º 3 and 32.º n.º 3; i) the measures of relevant public entities, art. 33.º n.º 2. | It covers the six articles named by DL art. 10.º n.º 2 (8.º, 14.º, 26.º, 31.º, 32.º and 83.º): the deferred obligations take effect 24 months after its publication, 2028-06-22. |
| The 24-month deferral is the decree's, and the Regulamento reserves it | DL art. 10.º n.º 2; Regulamento art. 35.º n.º 1 | "O presente Regulamento produz efeitos na data da sua entrada em vigor, sem prejuízo do disposto no n.º 2 do artigo 10.º do Decreto-Lei n.º 125/2025, de 4 de dezembro." | Cite "DL 125/2025, art. 10.º n.º 2" for the deferral. |
| The Regulamento's art. 10.º is the definitive registration; its n.º 2 is about financial entities | Regulamento art. 10.º n.os 1 and 2 | "Após a notificação da qualificação das entidades, nos termos dos artigos anteriores, o registo provisório na plataforma eletrónica é consolidado em definitivo [...]" / "As entidades financeiras abrangidas simultaneamente pelo Regime Jurídico da Cibersegurança, pelo Regulamento (UE) 2022/2554 e pela Lei n.º 73/2025, de 23 de dezembro, após o seu registo e qualificação nos termos dos artigos anteriores, realizam as comunicações e notificações respeitantes à resiliência operacional digital do setor financeiro [...] às autoridades competentes designadas nos termos da legislação especial aplicável." | Not the deferral. |
| A hearing on the draft qualification follows the self-identification | Regulamento art. 9.º n.º 2 | "[...] as entidades são notificadas pela autoridade de cibersegurança competente, na plataforma eletrónica e por correio eletrónico, para se pronunciarem quanto ao projeto de decisão de qualificação, no prazo de 10 dias úteis [...]" | |
| Entry into force; the platform's availability is not dated by the text | Regulamento arts. 34.º and 5.º | "O presente Regulamento entra em vigor no dia seguinte após a sua publicação." Art. 5.º sets the platform's principles (Código do Procedimento Administrativo art. 14.º n.º 2, Portuguese and English) and no date. | In force 2026-06-23. Counting the 60 days from the publication, 2026-06-22, is the prudent reading kept above. |
| Supply chain: one paragraph, direct suppliers, no regulation announced, deferred | RJC art. 28.º; DL art. 10.º n.º 2 | "As medidas de cibersegurança relativas à segurança da cadeia de abastecimento, incluindo aspetos de segurança respeitantes às relações entre cada entidade e os respetivos fornecedores ou prestadores de serviços diretos, devem considerar, designadamente:" a) to e): each direct supplier's vulnerabilities, the overall cybersecurity quality of products, the suppliers' practices including secure development, the coordinated EU risk assessments of art. 22.º of Directive 2022/2555, the restrictions decided under RJC art. 18.º n.º 3. | The article has no numbered paragraphs, so no "n.º 2", and neither text uses "fornecedores relevantes". Its obligations take effect on 2028-06-22. |

## Not registering is a grave offence, not a very grave one, and the fines of the deferred measures are deferred with them (read 2026-11-14)

<!-- meta: theme=sanctions,registration; type=law-misread; date=2026-11-14; surfaces=ui,marketing; guard=apps/web/test/pt-public-pages-say-the-window-closed.test.ts -->

- **Primary text read:** DL 125/2025, the PDF of the section above (sha256
  `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`),
  `pdftotext`; the PDF page of each article is in the table.
- **Why:** the `/pt` landing told an entity that had not registered that it
  was exposed to "coimas até 10 M€ ou 2 % do volume de negócios mundial
  (art. 61.º RJC)". The MyCiber guide headed its deadline banner "Coimas até
  10 M€ ou 2 %" and cited "art. 56.º n.º 4" for a temporary ban of managers
  "para Entidades Essenciais". The diagnostic page still gave "registo no
  MyCiber em 20 dias úteis", "medidas mínimas do art. 27.º implementadas até 3
  de abril de 2027" and "plena conformidade até 3 de abril de 2028".

| Fact | Article (PDF page) | Official text |
|---|---|---|
| Failing the art. 8.º duties (identification on the platform) is a grave offence | RJC art. 62.º n.º 1 a) (p. 52) | "a) O incumprimento dos deveres previstos no artigo 8.º" |
| Its ceiling for an essential entity, legal person | RJC art. 62.º n.º 2 a) i) (p. 52) | "De € 1 250,00 a € 5 000 000,00 ou a 1 % do volume de negócios anual a nível mundial, no exercício financeiro anterior, da entidade essencial em causa, consoante o montante que for mais elevado" |
| Its ceiling for an important entity, legal person | RJC art. 62.º n.º 2 b) i) (p. 52) | "De € 875,00 a € 3 500 000,00 ou num montante máximo não inferior a 0,7 % do volume de negócios anual a nível mundial" |
| The very grave offences carry €10M / 2 % and €7M / 1.4 %; their list names incident notification, not art. 8.º | RJC art. 61.º n.º 1 j) and n.º 2 (p. 51) | "j) O incumprimento do dever de notificação nos termos dos artigos 40.º a 44.º"; "De € 2 000,00 a € 10 000 000,00 ou a 2 %"; "De € 1 250,00 a € 7 000 000,00 ou num montante máximo não inferior a 1,4 %" |
| The fines for the measures are deferred with the measures, to 2028-06-22 | DL art. 10.º n.º 2 (p. 7) | "O disposto nos n.os 1 e 2 do artigo 27.º, nos artigos 28.º a 30.º, no artigo 33.º e nas alíneas b), c) e f) do n.º 1 do artigo 61.º do regime jurídico da cibersegurança, aprovado em anexo ao presente decreto-lei, produz efeitos 24 meses após a publicação da regulamentação referida nos artigos 8.º, 14.º, 26.º, 31.º, 32.º e 83.º do referido regime." |
| The waiver on request covers grave and very grave fines | RJC art. 65.º (p. 53) | "a dispensa da aplicação de coimas referidas no n.º 2 do artigo 61.º e no n.º 2 do artigo 62.º, com fundamento na inexistência de um procedimento interno de adaptação dessas entidades ao novo regime jurídico, durante 12 meses a contar da entrada em vigor do presente decreto-lei" |
| A prior warning comes first, except in case of intent | RJC art. 66.º n.º 5 (p. 53) | "Exceto em caso de dolo, a instauração de processo de contraordenação depende de prévia advertência do agente, por parte da autoridade de cibersegurança competente, para cumprimento da obrigação omitida ou reintegração da proibição violada em prazo razoável." |
| Managers answer for intent or gross negligence, in essential and important entities | RJC art. 25.º n.º 2 (p. 31) | "Os titulares dos órgãos de gestão, direção e administração podem responder por ação ou omissão, com dolo ou culpa grave, nos termos da legislação aplicável, pelas infrações previstas no presente decreto-lei." |
| The temporary ban from office and the public-procurement ban are accessory sanctions, for any class | RJC art. 67.º b) and f) (p. 54) | "b) A proibição de participação em procedimentos de contratação pública, quando aplicável"; "f) A interdição temporária dos titulares dos órgãos de gestão, direção e administração, do exercício das respetivas funções." |
| Art. 56.º is the enforcement measures; its n.º 4 keeps public entities out of its n.º 2 | RJC art. 56.º n.º 4 (p. 48) | "As medidas referidas no n.º 2 não se aplicam às entidades públicas abrangidas pelo presente decreto-lei" |
| Supervision of an essential entity | RJC art. 54.º n.º 1 a) and b) (p. 46) | "a) Inspeções no local e a supervisão remota, incluindo controlos aleatórios efetuados por profissionais qualificados; b) Auditorias de segurança, regulares ou direcionadas" |
| Supervision of an important or public relevant entity is ex post | RJC art. 55.º n.º 1 (p. 46) | "Sempre que obtenha provas, indícios ou informações de que uma entidade importante ou pública relevante não está a cumprir o presente decreto-lei, a autoridade de cibersegurança competente aplica as medidas de supervisão ex post" |

- **The pages now say:** not registering is a grave offence, up to €5M or 1 %
  for an essential entity and €3.5M or 0.7 % for an important one (art.
  62.º), after a prior warning except in case of intent (art. 66.º n.º 5),
  with the waiver on request until 2027-04-03 (art. 65.º); managers answer
  under art. 25.º n.º 2 and the accessory sanctions are art. 67.º; the
  diagnostic's deadline box gives the registry's three dates (2026-08-21,
  2027-04-03, 2028-06-22).





## What the registration asks, who designates the two roles, and the nine letters of art. 27.º (read 2026-11-14)

<!-- meta: theme=registration,framework,incident,supply-chain,sanctions; type=law-misread,wrong-citation,stale-statute; date=2026-11-14; surfaces=ui,marketing; guard=apps/web/test/pt-public-pages-say-what-the-rjc-asks.test.ts -->

- **Primary texts read:** the two PDFs of the sections above, DL 125/2025
  (sha256 `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`)
  and Regulamento n.º 756/2026 (sha256
  `d842b56d73b59aa0d47023c80fa1b1f3fdee1912b211f17a350655fe758f50b3`),
  `pdftotext`; each quote below was found verbatim and its PDF page read from
  the page footer.
- **Why:** after batch 5d the public Portuguese pages still described a
  registration the texts do not ask for (a list of "fornecedores relevantes"
  under "art. 28.º n.º 2", the security officer's details in the
  self-identification form, a "self-qualification with justification"), cited
  the directive's letters as if they were the RJC's (MFA as "art. 27.º al.
  j)", "10 medidas"), based the fines on "art. 56.º" and DL 433/82, and
  described the QNRCS in its first edition (five functions, levels "Básico,
  Substancial, Avançado").

| Fact | Article (PDF page) | Official text |
|---|---|---|
| The self-identification is a form whose data the Regulamento lists, a) to j): no supplier, no security officer, no CAE | Regulamento art. 8.º n.º 1 (pp. 6-7) | "A autoidentificação das entidades essenciais, importantes e públicas relevantes, com vista à sua qualificação, resulta do preenchimento de formulário(s) eletrónico(s)"; the last item: "j) A adesão ao serviço público de notificações eletrónicas previsto no Decreto-Lei n.º 93/2017" |
| The authority qualifies the entity, after a hearing on a draft decision | Regulamento art. 9.º n.º 2 (p. 7) | "para se pronunciarem quanto ao projeto de decisão de qualificação, no prazo de 10 dias úteis" |
| The definitive registration may ask for the art. 35.º data the form lacks, such as IP ranges | Regulamento art. 10.º n.º 1 (p. 8); RJC art. 35.º n.º 1 c) (p. 37) | "a autoridade de cibersegurança competente notificar as entidades para a prestação das informações ou dados que não constem do formulário de autoidentificação e que sejam obrigatórios nos termos do artigo 35.º do Regime Jurídico da Cibersegurança"; "c) Endereço e dados de contacto atualizados, incluindo os endereços de correio eletrónico, as gamas de endereços IP e os números de telefone" |
| Essential and important entities designate a security officer, communicated within 20 working days of taking up the role | RJC art. 31.º n.os 1 and 3 (pp. 34-35) | "As entidades essenciais e importantes designam um responsável de cibersegurança para a gestão da cibersegurança e da segurança da informação"; "no prazo de 20 dias úteis a contar do início de funções, a pessoa designada para exercer as funções de responsável de cibersegurança" |
| The permanent contact point is available around the clock only during activation periods | RJC art. 32.º n.º 1 (p. 35) | "com uma disponibilidade contínua de 24 horas por dia e de sete dias por semana, limitada a períodos de ativação" |
| For entities already active, both deadlines run from the notification of the qualification | Regulamento arts. 14.º n.º 2 and 15.º n.º 2 (p. 10) | "nos casos previstos no n.º 4 do artigo 31.º do Regime Jurídico da Cibersegurança, o prazo conta-se a partir da notificação da qualificação da entidade, nos termos do n.º 5 do artigo 8.º do mesmo regime" (art. 15.º n.º 2: the same words for art. 32.º n.º 4) |
| Internet-facing assets are listed and communicated through the platform | Regulamento art. 32.º n.os 1 and 3 (p. 18) | "uma lista de todos os ativos, com base no seu inventário de ativos, que estejam diretamente acessíveis publicamente através da Internet"; first version "ou no prazo de seis meses após a mesma notificação consoante o que se vença primeiro" |
| Incident notifications go through a form of the platform; its deadline alerts do not replace the deadlines | Regulamento art. 20.º n.º 1 (p. 12) and art. 22.º n.º 4 (p. 13) | "submetem à autoridade de cibersegurança competente, através de formulário disponível na área reservada da plataforma eletrónica"; "A ausência ou impossibilidade de emissão automatizada de alertas não dispensa o cumprimento atempado pelas entidades das obrigações previstas no Regime Jurídico da Cibersegurança" |
| Four steps: initial notification at 24 h, an update at 72 h only when necessary, the end of impact at 24 h, the final report 30 working days after that notification | RJC arts. 42.º n.º 3, 43.º n.º 1 (p. 41) and 44.º n.º 1 (p. 42) | "Quando necessário, a entidade essencial, importante ou pública relevante envia à autoridade de cibersegurança competente uma atualização da notificação inicial até 72 horas"; "deve ser submetida à autoridade de cibersegurança competente, sem demora injustificada e dentro do prazo de 24 horas após o fim do impacto"; "no prazo de 30 dias úteis a contar da data da notificação do fim de impacto significativo do incidente" |
| Art. 27.º n.º 1 lists nine areas, a) to i): the directive's art. 21(2) letters less its first | RJC art. 27.º n.º 1 (p. 32) | "a) Tratamento de incidentes; b) Continuidade das atividades, como a gestão de cópias de segurança e a recuperação de desastres, e gestão de crises; c) Segurança da cadeia de abastecimento"; "e) Políticas e procedimentos para avaliar a eficácia das medidas de gestão dos riscos de cibersegurança"; i) is multi-factor authentication |
| The annual report counts every incident, not only the significant ones (deferred to 2028-06-22 with art. 30.º) | RJC art. 30.º n.º 1 b) (p. 34) | "b) Estatística trimestral de todos os incidentes, com indicação do número e do tipo dos incidentes" |
| Sectoral authorities sit beside the CNCS | RJC art. 15.º n.º 2 a) (p. 21) | "i) O Gabinete Nacional de Segurança (GNS), no que respeita aos serviços de confiança nas transações eletrónicas no mercado interno; ii) A Autoridade Nacional de Comunicações (ANACOM)" |
| Some public administration entities are essential; the others follow the measures the CNCS sets for their group | RJC art. 6.º n.º 1 d) (p. 16); art. 33.º n.º 1 (p. 36) | "d) As entidades da Administração Pública que tenham como atribuições a prestação de serviços nas áreas do desenvolvimento, manutenção e gestão de infraestruturas de tecnologias de informação e comunicação"; "As entidades públicas relevantes devem cumprir com as medidas de cibersegurança estabelecidas pelo CNCS nos termos do número seguinte" |
| The QNRCS is taken into account, in its second edition: six objectives; three conformity levels set by the risk matrix; certification is voluntary | RJC art. 14.º n.º 3 (p. 20); Regulamento Anexo I (p. 20), art. 28.º (p. 16), art. 27.º n.º 3 (p. 15) | "As entidades essenciais e importantes devem ter em conta o QNRCS no âmbito da adoção de medidas de cibersegurança previstas nos artigos 27.º e seguintes"; "que visam cumprir seis objetivos: Gerir, Identificar, Proteger, Detetar, Responder e Recuperar"; "podendo ser atribuído um de três níveis de conformidade: a) Básico; b) Substancial; c) Elevado"; "a) Esquema de Certificação da conformidade com o Quadro Nacional de Referência para a Cibersegurança (EC QNRCS)" |
| The light offences are about certification; prescription | RJC art. 63.º n.º 1 (p. 53); art. 69.º (p. 55) | "a) A utilização, pelas entidades, de marca de certificação da cibersegurança inválida, caducada ou revogada"; "O procedimento pelas contraordenações graves e muito graves extingue-se por efeito da prescrição logo que sobre a prática da contraordenação haja decorrido o prazo de cinco anos" |

Neither text names the AMA or the CEGER, which the diagnostic's public
administration verdict cited; neither uses "fornecedor relevante"; neither
requires an annual external audit (art. 54.º n.º 1 b) audits are a
supervision measure of the authority, for essential entities).

- **Product claims checked in the code:** the supplier module keeps a
  criticality, contract clauses, a review cadence and evidence of kind
  `contract` and `audit_report`, and sends questionnaire campaigns
  (`packages/db/src/schema/suppliers.ts`, `vendor-risk.ts`). Nothing in the
  code measures a "concentração de risco" across sub-suppliers: the FAQ no
  longer claims it.
- **The pages now say:** the MyCiber guide lists the registration in the
  Regulamento's order (self-identification, qualification, definitive
  registration, the two roles on their own forms, the asset list) and says the
  form asks no supplier list; the diagnostic's verdicts give the four incident
  steps, the two roles, the nine areas in effect from 2028-06-22, the
  supervision of art. 54.º instead of an "annual external audit", and for the
  public administration art. 6.º n.º 1 d) and art. 33.º instead of the AMA and
  the CEGER; the landing's demo cards and the QNRCS page cite the RJC's own
  letters; the landing's sanctions section, the diagnostic FAQ and the country
  fiche cite arts. 61.º, 62.º, 63.º, 67.º and 69.º; the fiche describes the
  QNRCS's second edition.



## The fiche and the English page read again (read 2026-11-14)

<!-- meta: theme=framework,scoping,registration,incident,sanctions,statute; type=law-misread,scope-error,deadline-model,overclaim,stale-statute,surface-inconsistency; date=2026-11-14; surfaces=data,ui,marketing,i18n,docs; guard=apps/web/test/pt-fiche-says-what-the-rjc-says.test.ts,apps/web/test/country-fiches-hold-their-dates.test.ts -->

- **Why:** the Portuguese fiche (`apps/web/src/lib/countries/portugal.ts`,
  rendered at `/pt/eu/portugal`) printed "next verification due after
  2026-10-01" and had last been read in July. Reading it again took in the
  English page of the same country (`/en/eu/portugal`, the `portugal` entry of
  `apps/web/src/lib/countries-seo.ts`), which none of the corrections above had
  searched, the QNRCS page (`/pt/qnrcs-conformidade`) and the cards that
  describe the QNRCS on two other `/pt` pages. The other session then found
  the same NIST sentence on surfaces the fiche does not feed (the diagnostic
  page, the tabletop pages, the QNRCS dashboard) and its source: the row
  "Security measures deferred 24 months" of the 2026-07-01 section above,
  now corrected in its cell.
- **Primary texts read:** the two PDFs of the sections above, DL 125/2025
  (sha256 `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`)
  and Regulamento n.º 756/2026 (sha256
  `d842b56d73b59aa0d47023c80fa1b1f3fdee1912b211f17a350655fe758f50b3`),
  `pdftotext`. Every quote below was found in that text once its page headers,
  line breaks and end-of-line hyphens were removed.
- **Status pages, rendered with Playwright on 2026-11-14:** the DRE page of DL
  125/2025 reads "Em vigor", and its "Modificações" tab lists "MODIFICAÇÕES
  PRODUZIDAS (6 associações)" and no act amending it; the page of Regulamento
  n.º 756/2026 reads "Em vigor", published 2026-06-22.
- **Press, tier 3:** ECO with the Lusa agency, 24 June 2026 (a Wednesday),
  https://eco.sapo.pt/2026/06/24/entidades-tem-60-dias-uteis-para-se-registarem-na-plataforma-myciber-no-ambito-da-ciberseguranca/ :
  "O coordenador do Centro Nacional de Cibersegurança (CNCS) disse esta
  quarta-feira à Lusa que as entidades têm 60 dias úteis para fazer registo e
  autoidentificação na plataforma MyCiber".
- **Not read again:** the CNCS's pages `/pt/diretiva-nis-2/` and
  `/pt/quadro-nacional/`. The site answered `curl` with a redirect loop, a
  headless browser with an HTTP error and a headed one with its DiamWall page
  (status 513). The wall was not worked around: the two sources keep their
  `accessedAt` of 2026-06-01.

| Fact | Article | Official text |
|---|---|---|
| What the Regulamento approves | Regulamento art. 1.º n.º 1 a) and d) | "As regras de funcionamento da plataforma eletrónica, nomeadamente quanto ao procedimento de auto-identificação e respetiva qualificação das entidades"; "O Quadro Nacional de Referência de Cibersegurança (QNRCS) que consta no Anexo I ao presente Regulamento" |
| Its QNRCS is the second version, built on international standards, with six objectives | Regulamento Anexo I, opening | "A segunda versão do Quadro Nacional de Referência para a Cibersegurança"; "com base em normas internacionais comummente utilizadas (NIST Cybersecurity Framework (CSF) 2.0; CyberFundamentals Framework; ISO/IEC 27001:2022; ISO/IEC 27002:2022; CIS Critical Security Controls Version 8.1 e NIST Special Publication 800-53 Rev.5)"; "seis objetivos: Gerir, Identificar, Proteger, Detetar, Responder e Recuperar" |
| What the QNRCS is, and the duty to take it into account | RJC art. 14.º n.os 1 and 3 | "O QNRCS é o instrumento nacional de referência para a identificação das normas, padrões e boas práticas existentes em matéria de gestão da cibersegurança e da segurança da informação."; "As entidades essenciais e importantes devem ter em conta o QNRCS no âmbito da adoção de medidas de cibersegurança previstas nos artigos 27.º e seguintes." |
| Certification is voluntary and gives a presumption; ISO/IEC 27001 counts when its scope is complete; the list is open | Regulamento art. 27.º n.os 1 and 3 | "podem beneficiar da presunção de cumprimento das medidas de cibersegurança previstas nos artigos 26.º a 28.º do mesmo regime jurídico e no artigo 30.º do presente Regulamento, quando apresentem à autoridade de cibersegurança competente um certificado emitido por um organismo de certificação devidamente acreditado"; "através da certificação em referenciais de cibersegurança na sua versão atualizada, nomeadamente"; "ISO/IEC 27001, quando o âmbito da certificação abrange integralmente os sistemas de informação e redes associadas aos serviços prestados pela entidade no âmbito do Regime Jurídico da Cibersegurança" |
| The level comes from sector, size and the risk matrix; Anexo III is for essential and important entities, Anexo IV for relevant public ones | Regulamento art. 28.º n.º 2; titles of Anexos III and IV | "Considerando o setor de atividade, a dimensão da entidade e a matriz de risco definida são determinados os níveis de conformidade e as medidas de cibersegurança mínimas e específicas a adotar que constam do anexo iii."; "Medidas de Cibersegurança Mínimas para Entidades Essenciais e Importantes"; "Medidas de Cibersegurança Mínimas para Entidades Públicas Relevantes" |
| The three levels; Anexo III's are cumulative; Anexo IV goes by group, Grupo A also applying Grupo B's measures | Regulamento art. 28.º n.º 3; art. 30.º n.os 1 to 3; art. 1.º n.º 1 i) | "podendo ser atribuído um de três níveis de conformidade"; "As entidades essenciais, importantes e públicas relevantes aplicam, pelo menos, as medidas de cibersegurança mínimas, aprovadas no presente Regulamento e constante dos anexos iii e iv"; "As entidades essenciais e importantes sujeitas aos níveis de conformidade substancial e elevado asseguram, ainda, a aplicação das medidas de cibersegurança mínimas dos níveis de conformidade respetivamente inferiores."; "As entidades públicas relevantes sujeitas às medidas de cibersegurança previstas para o Grupo A, nos termos definidos no Anexo IV do presente Regulamento, asseguram, igualmente, a aplicação das medidas de cibersegurança mínimas definidas para o Grupo B do mesmo anexo."; "As medidas de cibersegurança obrigatórias para as entidades públicas relevantes, consoante a sua qualificação como A ou B" |
| Important entities: the Annex types that are not essential, from the medium size, and designated ones | RJC art. 6.º n.os 2 and 3; art. 3.º n.º 1 a) | "são entidades importantes as entidades dos tipos referidos nos anexos i e ii ao presente decreto-lei que não sejam consideradas entidades essenciais ao abrigo do número anterior"; "são também entidades importantes as entidades de um dos tipos constantes nos anexos i ou ii ao presente decreto-lei, referidas nas alíneas b) a e) do n.º 2 do artigo 3.º" |
| Essential entities also include medium public e-communications companies and entities designated for their exposure | RJC art. 6.º n.º 1 c) and f) | "As empresas que oferecem redes públicas de comunicações eletrónicas ou serviços de comunicações eletrónicas acessíveis ao público que sejam consideradas médias empresas"; "Qualquer outra entidade de um dos tipos constantes dos anexos i ou ii ao presente decreto-lei, referida nas alíneas b) a e) do n.º 2 do artigo 3.º, que seja qualificada como entidade essencial com base no respetivo grau de exposição da entidade aos riscos" |
| Who supervises, and how | RJC art. 15.º n.º 2 a); art. 54.º n.º 1; art. 55.º n.º 1 | Quoted above, in the routing section and in the rows "Supervision of an essential entity" and "Supervision of an important or public relevant entity is ex post" |
| Qualification: by the competent authority, after a hearing | Regulamento art. 9.º n.os 2 and 4 | "as entidades são notificadas pela autoridade de cibersegurança competente, na plataforma eletrónica e por correio eletrónico, para se pronunciarem quanto ao projeto de decisão de qualificação, no prazo de 10 dias úteis"; "é proferida decisão final de qualificação, a notificar às entidades através da plataforma eletrónica" |
| The officer's 20 working days, counted from the qualification for entities already active | RJC art. 31.º n.º 4; Regulamento art. 14.º n.º 2 | "As entidades essenciais e importantes que tenham iniciado atividade antes da data de entrada em vigor do presente decreto-lei, efetuam a comunicação prevista no número anterior no prazo de 20 dias úteis a contar desta data."; "nos casos previstos no n.º 4 do artigo 31.º do Regime Jurídico da Cibersegurança, o prazo conta-se a partir da notificação da qualificação da entidade, nos termos do n.º 5 do artigo 8.º do mesmo regime" |
| Public administration: every level; the bodies that are neither essential nor important form two groups by headcount | RJC art. 3.º n.º 3; art. 7.º n.os 1 to 3 | "O presente decreto-lei aplica-se à Administração Pública, abrangendo"; "As entidades públicas que não sejam qualificadas como entidades essenciais ou importantes nos termos do artigo anterior, consideram-se entidades públicas relevantes, integrando-se em dois grupos"; for the autonomous administration, Grupo A "com mais de 250 trabalhadores no seu quadro de pessoal" and Grupo B "que tenham entre 75 e 249 trabalhadores no seu quadro de pessoal" |
| The NIS 1 regime is revoked | DL art. 9.º b) | "O regime jurídico da segurança do ciberespaço, aprovado pela Lei n.º 46/2018, de 13 de agosto" |
| The deferred offences | RJC art. 61.º n.º 1 b), c) and f); DL art. 10.º n.º 2 | "O incumprimento do dever de adoção das medidas de cibersegurança nos termos dos artigos 27.º a 29.º"; "O incumprimento dos deveres previstos no artigo 30.º"; "O incumprimento do dever de adoção das medidas de cibersegurança estabelecidas pelo CNCS nos termos do artigo 33.º" |
| Both maxima of the very serious offences apply whichever is higher | RJC art. 61.º n.º 2 a) i) and b) i) | "consoante o montante que for mais elevado", in both |

**What the product said, and what it says now.**

| Surface | It said | It says now |
|---|---|---|
| Fiche, national framework | "um certificado EC QNRCS ou ISO/IEC 27001 permite atestar o cumprimento das medidas do nível exigido" | A certificate from an accredited body gives the presumption (art. 27.º n.os 1 and 2); ISO/IEC 27001 when its scope covers the services in full (n.º 3). The decree's definition of the QNRCS and its "devem ter em conta" (art. 14.º n.os 1 and 3) |
| Fiche, 2026-06-22 | "disponibiliza a plataforma MyCiber e publica o QNRCS v2 (Anexo I, alinhado com o NIST CSF 2.0)", "medidas mínimas por nível básico/substancial/elevado (Anexos III e IV)" | Approves the platform's rules and the second version, built on international standards, NIST CSF 2.0 among them; Anexo III by level for essential and important entities, Anexo IV for relevant public entities |
| Fiche, registration window | "O CNCS referiu publicamente «60 dias úteis» (≈ meados de setembro de 2026), sem data oficial publicada" | The same prudent reading, the statement sourced to the Lusa dispatch (tier 3) and marked `conflicting` against the decree's "60 dias" |
| Fiche, classes | Essential: "Supervisão reforçada pelo CNCS"; important: "organizações dos setores do Anexo II", whatever their size | The heads of art. 6.º n.º 1 and the authority's inspections and audits (art. 54.º); the important class from the medium size (arts. 3.º n.º 1 and 6.º n.º 2), supervised ex post (art. 55.º) |
| Fiche, incidents | Body "CERT.PT (CNCS)", "Notificação de incidentes ao CNCS" | The competent authority, the CNCS or the sectoral one, on the platform (arts. 15.º n.º 2 a) and 40.º n.os 1 and 6), as the incident configuration has said since 2026-10-29 |
| Fiche, scope and officer | "O CNCS não publica um número total fixo de entidades abrangidas"; the officer communicated "ao CNCS" | How an entity is qualified (Regulamento art. 9.º); the competent authority; the article that revoked the NIS 1 regime |
| `/en/eu/portugal` | The QNRCS in "five functions (Identify, Protect, Detect, Respond, Recover) with a Basic / Substantial / Advanced certification scheme"; "Entities register and self-assess"; every município "essential or important" and appointing "a cybersecurity officer notified to the CNCS"; the officer "by 4 May 2026" for everyone; "The CNCS supervises compliance"; the fines as one graduated scale rising from the light ones | What the fiche says, in English: six objectives and the levels basic, substantial and high; identification, then qualification; a município is essential under art. 6.º n.º 1 d), and otherwise a relevant public entity in Grupo A or B (art. 7.º); the officer's days counted as the Regulamento counts them; the competent authority supervises; each class of offence with its article, the light ones about certification marks |
| `/pt/qnrcs-conformidade`, FAQ and its structured data | "entidades certificadas em ISO/IEC 27001 ou alinhadas com NIST CSF 2.0 poderão demonstrar conformidade equivalente, sujeito à interpretação do CNCS no Regulamento" | The presumption and the scope condition of art. 27.º; no alignment stands in for a certificate |
| `/pt/qnrcs-conformidade`, structure paragraph | "A 2.ª versão do QNRCS deriva estruturalmente do NIST Cybersecurity Framework 2.0" | It follows that framework's structure, one of the international standards the QNRCS rests on (Anexo I) |
| `/pt/diagnostico`, "O que é o QNRCS?" | "a norma técnica do CNCS prevista no art. 14.º do RJC, com base no NIST CSF 2.0 e a função adicional"; "O regulamento do CNCS ainda está em consulta pública", nearly five months after its publication | The decree's definition, the second version in Anexo I of the Regulamento in force since 23 June 2026, its six objectives, and the duty to take it into account (RJC art. 14.º n.os 1 and 3) |
| `/pt/tabletop/<scenario>`, regulatory references | "Funções QNRCS (proxy NIST CSF 2.0)", with labels keyed on NIST's GV ("Governar (Govern)") since the scenarios moved to GR on 2026-07-02, so the scenario that exercises Gerir printed a bare "GR" | "Objetivos QNRCS" and the six names of Anexo I, keyed on the scenarios' own id type, so an id without a label no longer compiles |
| QNRCS dashboard, signed in, every Portuguese organisation, 22 languages | "Macro-functions"; "Six NIST CSF 2.0 macro-functions, localised PT-PT" | "Objectives"; "The six objectives of the QNRCS (Regulamento n.º 756/2026, Annex I)", in each language |
| `/pt/qnrcs-conformidade`, opening paragraph; the QNRCS cards of `/pt/entidades-essenciais-importantes` and `/pt/registo-myciber` | "o quadro nacional português alinhado com o NIST Cybersecurity Framework 2.0"; "Quadro de referência nacional alinhado com NIST CSF 2.0" (first card); "O quadro de referência nacional alinhado com NIST CSF 2.0 que orienta a aplicação do art. 27.º RJC" (second) | The decree's definition (art. 14.º n.º 1); the second version, built on international standards, NIST CSF 2.0 among them (Anexo I) |

**Guard.** `apps/web/test/pt-fiche-says-what-the-rjc-says.test.ts` pins each
correction on the fiche, the English page, the five `/pt` pages and the QNRCS
dashboard's two keys in its 22 languages, and the absence of an em-dash in the
fiche and in the English entry. On the tabletop page it requires a label for
every id the scenarios use. Mutation-tested: 47 mutations, each bringing back
one of the sentences above, 47 caught, every file restored to its checksum. In
`apps/web/test/country-fiches-hold-their-dates.test.ts`, Portugal leaves the
list of late fiches, whose cap drops to three.

The fiche cites the Regulamento's art. 28.º whole, without its n.º 2. The
RJC's art. 28.º (supply chain) has no numbered paragraphs, and
`apps/web/test/pt-public-pages-say-what-the-rjc-asks.test.ts` refuses any
"28.º n.º 2" on a public Portuguese page since the registration kit cited one
(sections above).

**Left open.**

- The CNCS's two pages, not read again (above).
- The registration window: the decree counts 60 days from the platform's
  availability, which no text dates, and the CNCS's coordinator spoke of 60
  working days. The fiche keeps the prudent reading (2026-08-21) and says both.
- The English page's CSIRT row names "CERT.PT (operated by CNCS)" and links to
  the CNCS's NIS 2 page. The CNCS is the "Entidade que integra a equipa de
  resposta a incidentes de cibersegurança nacional" (RJC art. 15.º n.º 1 b)
  iv)); notifications go through the platform (art. 40.º n.º 6), which the row
  does not link.
- The em-dashes in the QNRCS page's titles and on the other `/pt` pages: the F8
  pass.
- The QNRCS dashboard's defensive branch, shown only when the framework's
  status cannot be read, still says the Regulamento is to be published
  (`app.dashboard.qnrcs.subtitle`, `provisionalBanner.body`,
  `controlsDrilldown.body`). The other session is changing the dashboard so
  that this chrome shows only when the server answers that the framework is
  not published, never on a failed request.
- `packages/regulatory-data/src/nis2-mappings/soft-law/pt.yaml` still describes
  the QNRCS as in public consultation and as the controls of RJC art. 31.º (the
  cybersecurity officer). Only tests read it: the one production call of
  `getSoftLaw`, on the Italian measures drill-down, asks for `IT`.
- Next reading: 2027-02-14, or sooner if the DRE records an act amending DL
  125/2025 or the Regulamento.

## Defect: the QNRCS course taught the directive's incident stages and the NIST CSF codes (found 2026-11-15)

<!-- meta: theme=incident,framework,governance,sanctions; type=deadline-model,wrong-citation,law-misread,fabrication,surface-inconsistency; date=2026-11-15; surfaces=marketing,data,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

- **Primary texts read:** the two PDFs of the sections above, DL 125/2025
  (sha256 `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`)
  and Regulamento n.º 756/2026 (sha256
  `d842b56d73b59aa0d47023c80fa1b1f3fdee1912b211f17a350655fe758f50b3`),
  `pdftotext`; the QNRCS v2 tree as the product assesses it
  (`packages/regulatory-data/src/nis2-mappings/frameworks/qnrcs.yaml`: six
  objectives, 22 categories, 107 controls).
- **Why:** the Portuguese national course (`marketing/training/foundations-qnrcs`,
  four modules, served to Portuguese organisations) was read against those
  texts after the translated courses' incident vocabulary was corrected. It
  still taught the directive's three stages ("alerta precoce em 24 horas,
  notificação em 72 horas e relatório final no prazo de cerca de um mês"),
  started every clock at the "tomada de conhecimento", and quoted art. 44.º
  n.º 1 as "30 dias úteis após a verificação da circunstância que pôs fim à
  situação de impacto significativo", words the decree does not contain. It
  sent every notification to "o CNCS, através do CERT.PT", cited art. 8.º n.º 7
  for the duty to notify and art. 44.º for the duty itself, gave thresholds to
  an "Aviso do CNCS de 4 de dezembro de 2025" (the lead of the section on the
  incident regime above, still unfound), a deadline of 4 May 2026 to the
  officer, the NIST CSF 2.0 codes (GV, GV.RR, PR.AA-03, RS.MA, RC.RP) for the
  QNRCS v2's own, "Básico, Substancial e Avançado" for the levels, the
  "operadores de serviços essenciais" of the revoked regime, the art. 67.º f)
  ban to essential entities only, and the fines for the measures of arts. 27.º
  to 29.º in the present tense.

| Fact | Article | Official text |
|---|---|---|
| Three acts for each notifiable incident | RJC art. 41.º n.º 1 | "a) Uma notificação inicial, nos termos do artigo 42.º; b) Uma notificação de fim do impacto significativo, nos termos do artigo 43.º; c) Um relatório final, nos termos dos artigos 44.º" |
| The initial notification's clock | RJC art. 42.º n.º 1 | "assim que a entidade essencial, importante ou pública relevante concluir que existe, ou possa vir a existir, um incidente significativo, sem demora injustificada e até 24 horas após essa verificação, salvo quando tal for incompatível com a mitigação ou a resolução do incidente" |
| The 72 hours are an update, when necessary | RJC art. 42.º n.º 3 | "Quando necessário, a entidade essencial, importante ou pública relevante envia à autoridade de cibersegurança competente uma atualização da notificação inicial até 72 horas após a verificação do incidente significativo" |
| The end of the significant impact | RJC art. 43.º n.º 1 | "sem demora injustificada e dentro do prazo de 24 horas após o fim do impacto" |
| The final report runs from the notification of that end | RJC art. 44.º n.º 1 | "no prazo de 30 dias úteis a contar da data da notificação do fim de impacto significativo do incidente" |
| Interim reports, weekly, on request, if the incident is still running when the final report falls due | RJC art. 44.º n.º 3 | "a pedido destas entidades e com periodicidade semanal até ao momento da apresentação do relatório final" |
| Resolved within two hours | RJC art. 41.º n.º 2 | "ficam apenas obrigadas ao envio da notificação do fim de impacto significativo" |
| Significant incident | RJC art. 2.º l) | "i) Cause, ou seja suscetível de causar, graves perturbações operacionais dos serviços ou perdas financeiras à entidade em causa; ii) Afete, ou seja suscetível de afetar, outras pessoas singulares ou coletivas, causando danos materiais ou imateriais consideráveis" |
| The parameters, and the thresholds that apply | RJC art. 40.º n.os 3 and 4 | "Número de utilizadores afetados pela perturbação do serviço"; "os parâmetros e limiares definidos, quando aplicável, por instrução técnica do CNCS e pelos atos de execução da Comissão" |
| The addressee | RJC art. 2.º b); art. 15.º n.º 2 a) | "o Centro Nacional de Cibersegurança (CNCS), ou, quando aplicável, a autoridade nacional setorial de cibersegurança competente"; the GNS for trust services, ANACOM for electronic communications and postal services |
| The channel; art. 8.º n.º 7 sets the platform's rules | RJC art. 40.º n.º 6; art. 8.º n.º 7 | "As notificações devem ser submetidas na plataforma eletrónica referida no n.º 7 do artigo 8.º"; "As regras de funcionamento da plataforma eletrónica referida no presente artigo são definidas através de regulamento a aprovar pelo CNCS." |
| The CERT.PT | RJC art. 22.º n.os 1 and 2 | "O «CERT.PT» é a equipa nacional de resposta a incidentes de cibersegurança."; "está integrado no CNCS" |
| The officer and the 20 working days | RJC art. 31.º n.os 1 and 3 | "um responsável de cibersegurança"; "no prazo de 20 dias úteis a contar do início de funções" |
| Training, without "their own" | RJC art. 25.º n.º 1 d) | "Asseguram a realização, com uma periodicidade regular, de ações de formação em cibersegurança" |
| Who the RJC reaches | RJC art. 4.º n.º 1 a) to c) | "Tenham estabelecimento no território nacional", with the providers of electronic communications and of digital services under their own rules |
| The QNRCS v2 and what it rests on | Regulamento n.º 756/2026, preamble | "com base em normas internacionais comummente utilizadas (NIST Cybersecurity Framework (CSF) 2.0; CyberFundamentals Framework; ISO/IEC 27001:2022; ISO/IEC 27002:2022; CIS Critical Security Controls Version 8.1 e NIST Special Publication 800-53 Rev.5)" |
| The three levels | Regulamento art. 28.º n.os 2 and 3; art. 30.º n.º 2 | "podendo ser atribuído um de três níveis de conformidade: a) Básico; b) Substancial; c) Elevado"; the substantial and high levels also apply "as medidas de cibersegurança mínimas dos níveis de conformidade respetivamente inferiores" |

The ban of art. 67.º f) for any class and the deferral of the measures' fines
to 2028-06-22 (DL art. 10.º n.º 2) are quoted in the sections above.

**What the course said, and what it says now.**

| Module | It said | It says now |
|---|---|---|
| 4, slides and quiz | Three phases: "alerta precoce" (24 h), "notificação" (72 h), "relatório final" ("cerca de 1 mês"), every clock from the "tomada de conhecimento" | The three acts with their own starting points (arts. 41.º to 44.º), the 72-hour update only when necessary, the interim report on request, the two-hour rule; the quiz asks for the acts and the initial clock |
| 4, slides | The misquote of art. 44.º n.º 1 | The decree's words, in quotation marks |
| 4, slides and quiz | "O destinatário é o CNCS, através do CERT.PT"; art. 8.º n.º 7; the "Aviso do CNCS de 4 de dezembro de 2025" and its thresholds | The competent authority (the CNCS, ANACOM, the GNS) on the platform (art. 40.º n.º 6); the CERT.PT as the national response team (art. 22.º); the parameters of art. 40.º n.º 3 and the thresholds that apply (n.º 4) |
| 1 and 2 | The officer "responsável pela cibersegurança", "prazo de referência: 4 de maio de 2026" | The responsável de cibersegurança, the 20 working days counted as RJC art. 31.º and Regulamento art. 14.º n.º 2 count them |
| 1 | Essential entities as "grandes organizações ... e operadores de serviços essenciais"; supervision "o CNCS pode verificar mesmo sem causa" | The heads of art. 6.º n.º 1; the important class from the medium size; the authority's measures of arts. 54.º and 55.º |
| 2 and 3, slides and quizzes | NIST CSF 2.0 codes: objective GV "Gerir (Governar)", categories GV.RR, GV.PO, GV.OV, PR.AT, PR.AA, PR.DS, PR.PS, PR.IR, ID.AM, ID.RA, DE.CM, RS.MA, RS.CO, RC.RP, subcategories such as PR.AA-03 | The QNRCS v2 codes and titles: GR, GR.FR, GR.PP, GR.SP, PR.FC, PR.GA, PR.SD, PR.SP, PR.RI, ID.GA, ID.AR, DE.MC, RS.GI, RS.NC, RC.PR, controls such as PR.GA-3 |
| 3 | "Básico, Substancial e Avançado", the certification scheme taken for the levels; "uma entidade essencial tende a um nível mais elevado"; a QNRCS that "deriva de uma base NIST CSF 2.0 localizada ... integrada no RJC" | The Regulamento's levels and what sets them (art. 28.º n.º 2); the QNRCS v2 in Anexo I, built on several international standards |
| 2, slides and quiz | The art. 67.º f) ban for essential entities only; the training "para si próprios"; the measures' fines in the present tense | The ban for any class; art. 25.º n.º 1 d) as written; the offences of arts. 31.º, 32.º and 40.º to 44.º since 2026-04-03, those of the measures from 2028-06-22 |
| Catalogue | Module 4: "ao CNCS / CERT.PT", "(24h/72h/30 dias)" | The three acts and the addressee |

In every quiz, the question ids, kinds and correct options are unchanged
(checked by script against the previous version); a distractor that was a
real sanction of art. 67.º (the publication of the decision) was replaced.

**Guard.** `apps/web/test/training-follows-the-texts.test.ts` holds the course
and its four catalogue descriptions to these texts: sixteen rules (the
directive's stage names, the "tomada de conhecimento", a mandatory 72 hours, a
month or a clock from the end of the impact, the CERT.PT as addressee, art. 8.º
n.º 7, art. 44.º for the duty, the unfound notice, the 4 May date, "responsável
pela cibersegurança", "Avançado", GV and "subcategoria", the NIST derivation,
the revoked class, the essential-only ban, the measures' fines without their
date); every code of the form GR.FR or PR.GA-3 in the course must exist in the
tree; module 4 must state the three acts and the quoted art. 44.º n.º 1.
Calibrated on the previous text, the rules hit 10, 6, 9, 5, 15, 8, 2, 4, 2, 9,
5, 34, 2, 1, 3 and 1 lines, and 95 codes were not in the tree; on the new
text, none. Mutation run: the previous text of the ten files made all
nineteen new checks fail; the files were restored and checked by md5. The
same change stops the enforcement-history rule from reading an act's number
("Regulamento n.º 756/2026") as a year: across every course, that lets through
one line, the module 1 quiz explanation that cites the Regulamento and says
the levels set no fine.

**Left open.**

- The course quotes the QNRCS v2 titles and rappels; the categories'
  descriptions in Anexo I were not compared line by line.
- The module titles keep "ao CNCS" (module 4) and "Os deveres dos órgãos de
  administração e direção" (module 2); the slides name the sectoral
  authorities and the RJC's three bodies.
- The em-dashes of the lines this change did not rewrite: the F8 pass.
- Next reading: with the CNCS's technical instruction on the format and the
  taxonomy of notifications (art. 41.º n.º 4), or 2027-02-14.



## Defect: the entities page glossed supervision as « proactiva / reactiva », and its small-business answer missed important entities and the 2028 date (fixed 2026-11-17)

<!-- meta: theme=sanctions,supply-chain; type=law-misread,surface-inconsistency; date=2026-11-17; surfaces=marketing; guard=apps/web/test/entities-pages-supervision.test.ts -->

- **Why:** the Italian twin of this page (`/it/soggetti-essenziali-importanti`)
  still glossed supervision as the Italian course did before 2026-11-16; this
  page is built from the same template.
- **Sources:** no new reading. The rows above, verified in the two PDFs: RJC
  art. 54.º n.º 1 and art. 55.º n.º 1 (section « Not registering is a grave
  offence … »), DL art. 10.º n.º 2 and RJC art. 28.º (section « The Regulamento
  carries neither the registration windows nor the deferral … »).

| Surface | Said | Now |
|---|---|---|
| `/pt/entidades-essenciais-importantes`, supervision of an essential entity | « Ex ante (proactiva — CNCS pode auditar a qualquer momento) » | inspections on site and remote supervision, random checks included, and regular or targeted security audits (art. 54.º n.º 1) |
| Same, of an important entity | « Ex post (reactiva — após incidente ou alerta) » | « Ex post » only when the authority obtains « provas, indícios ou informações » of non-compliance (art. 55.º n.º 1): an incident or an alert is one source among others |
| Same page, small-business answer (structured data and visible copy) | « se prestam serviços a uma entidade essencial, o art. 28.º obriga essa entidade a fazer gestão de risco da cadeia de fornecimento » | essential or important entities, from 22 June 2028 (DL art. 10.º n.º 2), as the page's own supplier section has said since 2026-11-14 |

The supplier section was corrected on 2026-11-14 and the answer below it was
not: the same fact, two places on one page, one of them read.

## Defect: the Portuguese tabletop exercises cited the RJC for what it does not say (fixed 2026-11-17)

<!-- meta: theme=incident,scoping,governance,sanctions; type=wrong-citation,law-misread,deadline-model,scope-error,fabrication,overclaim,test-pinned,i18n; date=2026-11-17; surfaces=data,marketing,doc-gen,test; guard=apps/web/test/pt-tabletop-follows-the-rjc.test.ts -->

- **Primary texts read:** DL 125/2025 with the RJC in its annex, in full
  (the PDF of the sections above, sha256
  `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`), now on
  file as its unmodified text layer, `docs/research/eur-lex/pt-dl-125-2025.txt`
  (`pdftotext`, md5 `612af42b7c6d423fb66a9c06836782a4`). Also read, not on
  file: Lei n.º 109/2009 (Lei do Cibercrime), arts. 4.º to 7.º, as published
  (Diário da República, 1.ª série, n.º 179, 15 September 2009); DL n.º 45/2019
  of 1 April (1.ª série, n.º 64), arts. 1.º and 39.º.
- **Why:** after the notification pages, the tabletop exercises: five
  scenarios (`packages/regulatory-data/src/tabletop-scenarios/pt/scenarios.ts`),
  shown at `/pt/tabletop/<slug>` and in each scenario's PDF, and the hub that
  presents them. The answer key is what a facilitator reads out as the right
  decision, so a wrong article there is taught to a whole team.

| Fact | Article | Official text |
|---|---|---|
| In scope whatever the size, among others | RJC art. 3.º n.º 2 c) | "Uma perturbação do serviço por si prestado possa afetar consideravelmente a segurança pública, a proteção pública ou a saúde pública" |
| Essential by qualification | RJC art. 6.º n.º 1 f) | "Qualquer outra entidade de um dos tipos constantes dos anexos i ou ii ao presente decreto-lei, referida nas alíneas b) a e) do n.º 2 do artigo 3.º, que seja qualificada como entidade essencial com base no respetivo grau de exposição da entidade aos riscos, na dimensão da entidade e na probabilidade de ocorrência de incidentes e a sua gravidade" |
| A public relevant entity, Grupo A | RJC art. 7.º n.º 1; n.º 2 e) | "As entidades públicas que não sejam qualificadas como entidades essenciais ou importantes nos termos do artigo anterior, consideram-se entidades públicas relevantes"; "As entidades da administração autónoma, com mais de 250 trabalhadores no seu quadro de pessoal" |
| The only « mais exigente » of the decree | RJC art. 9.º | "aplica-se o regime que resultar mais exigente", for an entity with more than one qualification |
| The management body approves and supervises; one delegation allowed | RJC art. 25.º n.º 1 a) and b); n.º 3 | the measures of art. 27.º; "não podem ser delegados, exceto num dos titulares dos órgãos de gestão, direção e administração". The article assigns no decision on an incident's significance |
| Measures proportionate, for both classes | RJC art. 26.º n.º 3 b) | "Ser proporcionais ao grau de exposição da entidade aos riscos, a dimensão da entidade e a probabilidade de ocorrência de incidentes e a sua gravidade, incluindo o seu impacto social e económico" |
| The effectiveness assessment; the corrective measures | RJC art. 27.º n.º 1 e); n.º 2 | "Políticas e procedimentos para avaliar a eficácia das medidas de gestão dos riscos de cibersegurança"; "todas as medidas de cibersegurança corretivas necessárias, adequadas e proporcionais". Effective 24 months after the regulations (DL art. 10.º n.º 2), 2028-06-22 |
| Art. 39.º is not that | RJC art. 39.º | "Comunicação de vulnerabilidades": the CERT.PT and its peers when a vulnerability affects several Member States |
| Public relevant entities: measures, supervision, enforcement | RJC art. 33.º n.os 1 to 3 | the measures the CNCS sets by regulation for their group; "As entidades públicas relevantes estão sujeitas às medidas de supervisão e de execução previstas nos artigos 55.º e 56.º, respetivamente." |
| Three classes notify alike | RJC art. 40.º n.º 1 | "As entidades essenciais, importantes e públicas relevantes notificam qualquer incidente significativo à autoridade de cibersegurança competente." |
| Other notification duties stand | RJC art. 40.º n.º 5 | "não dispensa o respeito pelas obrigações específicas de notificação de incidentes nos termos definidos pelas autoridades com competência para o efeito, nomeadamente o Ministério Público, a Polícia Judiciária, a CNPD" |
| Supervision of an essential entity | RJC art. 54.º n.º 1 a) and b) | "Inspeções no local e a supervisão remota, incluindo controlos aleatórios"; "Auditorias de segurança, regulares ou direcionadas" |
| Ex post: the important and the public relevant entity | RJC art. 55.º, title and n.º 1; n.º 2 g) | "Medidas de supervisão relativas a entidades importantes e públicas relevantes"; "Sempre que obtenha provas, indícios ou informações de que uma entidade importante ou pública relevante não está a cumprir o presente decreto-lei, a autoridade de cibersegurança competente aplica as medidas de supervisão ex post"; "Pedidos de apresentação das provas demonstrativas" |
| What art. 56.º n.º 4 does | RJC art. 56.º n.º 4 | "As medidas referidas no n.º 2 não se aplicam às entidades públicas abrangidas pelo presente decreto-lei", n.º 2 being the suspensions; nothing on notification or supervision |
| Personal data: one infringement, one fine | RJC art. 79.º n.os 1 to 3 | for an infringement of arts. 27.º to 29.º or 40.º to 43.º by an essential or important entity that may involve a personal data breach, the authority informs the CNPD; "No caso de a CNPD aplicar uma coima ... a autoridade de cibersegurança competente fica impedida de aplicar uma coima em resultado da prática da mesma infração"; the enforcement measures of art. 56.º n.º 1 a) to h) remain. It transposes NIS 2 art. 35 |
| Managed service providers | RJC Anexo I, 9 | "Gestão de serviços de tecnologias da informação ou comunicação (entre empresas)": "Prestadores de serviços geridos", "Prestadores de serviços de segurança geridos". Not in Anexo II |
| ANACOM's network-security rules stay | DL 125/2025 art. 8.º n.º 3 | "Mantêm-se em vigor, até à respetiva substituição ou revogação pelas entidades competentes, os regulamentos e atos adotados pela Autoridade Nacional de Comunicações, em matéria de segurança e de integridade das redes e serviços" |
| Unauthorised access is art. 6.º | DL 125/2025 art. 7.º (new art. 8.º-A of the Lei do Cibercrime); Lei n.º 109/2009 art. 6.º | "os crimes de acesso ilegítimo e de interceção ilegítima previstos, respetivamente, nos artigos 6.º e 7.º"; art. 4.º is "Dano relativo a programas ou outros dados informáticos" |
| ANEPC | DL n.º 45/2019 arts. 1.º and 39.º n.os 1 and 2 | "aprova a orgânica da Autoridade Nacional de Emergência e Proteção Civil (ANEPC)"; "A ANEPC sucede em todos os direitos, obrigações e atribuições da Autoridade Nacional de Proteção Civil" |

The national CSIRT's name (art. 22.º), the channel (art. 40.º n.º 6), the
addressee (art. 2.º b), art. 15.º n.º 2 a)), the parameters (art. 40.º n.º 3)
and the deadlines of arts. 41.º to 44.º are in the table of the QNRCS course
section above. Counted in the decree: "CERT.PT" 12 times, "CSIRT.PT" never;
"ex ante" never; "ex post" twice, both in art. 55.º; "proativa" twice, both
the CERT.PT scanning networks.

**What the surfaces said, and what they say now.**

| Surface | It said | It says now |
|---|---|---|
| Scenarios, hub, `/pt/notificacao-incidente-cncs` | « CSIRT.PT », « CSIRT Nacional » | the CERT.PT, integrated in the CNCS (art. 22.º) |
| Hub (keywords, « Para que serve? », « Documente o exercício »), `/pt/qnrcs-conformidade` | art. 39.º as the yearly effectiveness assessment: « O art. 39.º do RJC e o art. 21(2)(f) da NIS 2 obrigam à avaliação periódica da eficácia das medidas » | art. 27.º n.º 1 e), in the decree's words, which set no period, with its date of effect; gaps go to the corrective measures of art. 27.º n.º 2, not to a « plano de remediação » |
| `/pt/entidades-essenciais-importantes`, essential entity | « Os arts. 27.º e 39.º aplicam-se na sua versão mais exigente, com supervisão ex ante reforçada » | the same art. 27.º measures for both classes, proportionate (art. 26.º n.º 3 b)); the supervision differs (art. 54.º) |
| Scenarios, every answer key | the platform as « art. 8.º n.º 7 »; the 72-hour update as due in every case; no notification of the end of impact in four of five (the hospital alone had it) | the channel of art. 40.º n.º 6; the update « quando necessário » (art. 42.º n.º 3); the end of impact within 24 hours (art. 43.º n.º 1) in every key |
| Telecom scenario and its hub summary | the notification « ao CNCS »; « Critério principal: art. 40.º n.º 3 RJC, impacto substancial em dados pessoais »; CNCS and CNPD « coordenam-se ao abrigo do art. 35 NIS2 + art. 8.º RJC » | ANACOM, its competent authority; art. 2.º l) ii) weighed with the five parameters of art. 40.º n.º 3, none of which is personal data; art. 79.º; a prompt on ANACOM's rules kept by the decree's art. 8.º n.º 3 |
| Managed service provider scenario | « Anexo II do RJC (provedores de serviços geridos / MSP) »; « incidente importante »; « art. 4.º Lei do Cibercrime » and « interceção ilegítima »; « LGPD-PT/RGPD »; an important entity that « apenas escapa às inspeções proativas … nos termos do art. 33 NIS2 + art. 56.º RJC »; art. 25.º as the significance decision | Anexo I, sector 9, important as a medium enterprise (art. 6.º n.º 2); « incidente significativo »; art. 6.º, acesso ilegítimo; the GDPR and Lei n.º 58/2019; ex post on evidence (art. 55.º n.º 1) against the essential entity's random checks and audits (art. 54.º n.º 1); the record of who decided, for an authority that asks for « provas demonstrativas » (art. 55.º n.º 2 g)) |
| Water scenario | a municipal company of about 35 staff that « qualifica como entidade essencial »; the significance decision « (art. 25.º RJC — não delegável) »; « o registo MyCiber e o widget de pré-preenchimento de notificações » as the scenario's time-saver | in scope whatever its size through art. 3.º n.º 2 c) and essential by qualification (art. 6.º n.º 1 f)); the decision taken under the internal procedure the management body approved (art. 25.º n.º 1 a) and b)); the information already on the CNCS platform (art. 8.º n.º 1) and a template prepared in advance |
| Hospital scenario | « ANPC »; « ponto de contacto único » | ANEPC (DL n.º 45/2019); the ponto de contacto permanente, reachable 24/7 in the activation periods (art. 32.º) |
| Municipal scenario | filed under the sector « scada-platform », shown as « Plataforma SCADA / ICT »; « art. 56.º n.º 4 » for its notification and for an « supervisão ex post »; the significance as a « decisão do órgão de gestão », when art. 25.º n.º 1 names the management bodies of essential and important entities only; « CCDR e o ANSR/MAI »; « certidões de óbito, registo de eleitor » as a câmara's services | the generic sector; Grupo A under art. 7.º n.º 2 e); notification under art. 40.º n.º 1, supervision and enforcement under arts. 33.º n.º 3, 55.º and 56.º; the complaint to the Ministério Público or the PJ; urban planning, social services, water billing |
| `/it/tabletop` | « L'art. 24 c. 2 del DLgs 138/2024 e l'art. 21(2)(f) della NIS 2 obbligano alla valutazione periodica »; « piano di rientro dell'art. 24 c. 2 » | art. 24 c. 2 lett. f) in the decree's words; the corrective measures of art. 24 c. 4. D.Lgs. 138/2024 says neither « periodica » nor « piano di rientro » |

Three tests pinned the old reading: `apps/web/test/pt-tabletop.test.ts`
required « art. 39.º » on the hub (it now requires art. 27.º n.º 1 al. e) and
refuses art. 39.º); `packages/regulatory-data/test/tabletop-scenarios-pt.test.ts`
pinned the municipal scenario to « scada-platform »; and
`apps/web/test/app-sentences-say-what-the-law-says.test.ts` required
« Atualização de 72h ao CNCS » in the scenarios (it now requires the decree's
name, « atualização da notificação inicial »).

**Guard.** `apps/web/test/pt-tabletop-follows-the-rjc.test.ts` first finds,
in the decree on file, the 30 readings it relies on and the counts above. It
then reads the scenarios field by field, and the hub, the reader, the QNRCS,
entities and notification pages as prose, and refuses: CSIRT.PT; art. 39.º
next to an assessment or an exercise; art. 8.º n.º 7 as the channel; an action
that notifies without art. 40.º n.º 6 and art. 42.º n.º 1; a quotation of the
24-hour rule that is not the decree's; the 72-hour update as a rule without
« quando necessário »; an answer key without the end of impact; art. 40.º n.º 3
as a personal-data criterion; a telecom notifying the CNCS; « incidente
importante »; « ex ante », « mais exigente » outside art. 9.º, « ex post » away
from art. 55.º, « proativa » next to supervision, art. 56.º n.º 4 for
notification or supervision; an MSP in Anexo II; an entity under 50 staff
without art. 3.º n.º 2; « não delegável » and art. 25.º without its n.º 1 next
to the significance decision; non-bis-in-idem without art. 79.º; ANPC, ANSR,
LGPD; art. 4.º of the Lei do Cibercrime; pre-reform spellings. On the Italian
hub: lett. f) in the decree's words, c. 4, no « piano di rientro ». Mutation run: 28 planted errors (old wordings put back into the real files, one at a time) all caught; three controls pass (« mais exigente » under art. 9.º, a « análise proativa » by the CERT.PT, an inject that narrates the 72-hour update); each file restored by its bytes and checked by md5.

**Left open.**

- The PDF's subtitle named « art. 27.º al. f) e art. 39.º »: the template is
  corrected separately.
- The sector label « Plataforma SCADA / ICT » is what the hub shows for the
  telecom scenario, which the library files with digital infrastructure.
- Dashes in the metadata titles of both hubs and in the Italian scenario
  summaries.
- The Lei do Cibercrime as amended in 2021 and 2025 is not on file; the
  article numbers rest on the decree's own art. 7.º.
- A Portuguese domain expert has not reviewed the scenarios.



### Added later the same day: the hospital's class (read 2026-11-17)

The hospital scenario introduced its entity as « entidade essencial nos
termos do RJC (Anexo I, setor 5, saúde) »: a sector of Anexo I, and no size.
A sector of Anexo I makes an entity essential only above the medium size.

| Fact | Where | Verbatim |
|---|---|---|
| Essential: an entity of Anexo I above the medium-enterprise thresholds | RJC art. 6.º n.º 1 al. a) | "As entidades de um dos tipos referidos no anexo i ao presente decreto-lei que excedam os limiares para as médias empresas previstos no artigo 2.º do anexo iii ao presente decreto-lei, correspondentes aos da Recomendação 2003/361/CE, da Comissão, de 6 de maio de 2003" |
| Health is sector 5 of Anexo I | RJC anexo I | "5. Saúde" / "Prestadores de cuidados de saúde na aceção da alínea g) do artigo 3.º da Diretiva 2011/24/UE do Parlamento Europeu e do Conselho" |

The scenario's hospital has about 1,200 staff: the class was right, its
basis incomplete. The context now reads « entidade essencial nos termos do
art. 6.º n.º 1 al. a) do RJC (Anexo I, setor 5, saúde, acima dos limiares das
médias empresas) », in the form of the two other scenarios that give a basis
(al. f) for the water utility, n.º 1 for the telecom).

The guard (`apps/web/test/pt-tabletop-follows-the-rjc.test.ts`) reads al. a)
in the decree on file, then every scenario's context: an entity called
essential is given its alínea of art. 6.º n.º 1, and under al. a) its size.
Mutation run: the old sentence, and the new one without the size, are caught;
the water utility (al. f)) and the municipality « não tendo sido qualificada
como entidade essencial nem importante » pass.

## Defect: the remediation prompt, the MCP tracker and the cards named « CSIRT.PT », gave art. 43.º 72 hours, and cited articles for subjects not theirs (fixed 2026-11-17)

<!-- meta: theme=incident,documents,governance,sanctions; type=wrong-citation,law-misread,deadline-model,surface-inconsistency; date=2026-11-17; surfaces=prompt,mcp,doc-gen,data; guard=packages/regulatory-data/test/pt-surfaces-say-what-the-rjc-says.test.ts -->

- **Primary text read:** DL 125/2025, the PDF of the sections above (sha256
  `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`), split
  page by page with `pdftotext`, so each page below is the page that prints
  the quote. Its whole text layer is on file as
  `docs/research/eur-lex/pt-dl-125-2025.txt`, which the guard reads.
- **Why:** the web session found the directive's incident model and
  « CSIRT.PT » in the Portuguese tabletop scenarios. The same readings stood in
  the generation, MCP and data lane: the remediation prompt, the tracker the
  MCP serves, the document cards, the mapping files and the prompt library. A
  sweep of every RJC citation in that lane, by the subject of the cited
  article, found the others below.
- **Added the same day:** the web session found the public incident page
  giving the definition of a significant incident to art. 41.º (the types of
  notification), with a third criterion the decree does not have. The
  definition is art. 2.º al. l). In this lane the prompt library called the
  parameters of art. 40.º n.º 3 the definition or the criteria, and the basis
  the MCP serves with each significance verdict cited no article of the RJC.
- **Page fixed above:** the 2026-11-14 row on art. 56.º n.º 4 gave p. 47,
  where the article starts. Its n.º 2 and n.º 4 are printed on p. 48.

The incident acts and their clocks, the channel of art. 40.º n.º 6 and the
CERT.PT of art. 22.º are read in the sections above. This one adds:

| Fact | Article (PDF page) | Official text |
|---|---|---|
| The bodies may delegate, to one of their holders only | RJC art. 25.º n.º 3 (p. 31) | "não podem ser delegados, exceto num dos titulares dos órgãos de gestão, direção e administração" |
| The bodies ensure regular training | RJC art. 25.º n.º 1 d) (p. 31) | "Asseguram a realização, com uma periodicidade regular, de ações de formação em cibersegurança" |
| The measures rest on a systemic approach | RJC art. 26.º n.º 2 (p. 31) | "As medidas de cibersegurança adotadas devem basear-se numa abordagem sistémica" |
| The risk analysis | RJC art. 29.º n.º 1 (p. 33) | "As entidades essenciais e importantes devem realizar uma análise e gestão de riscos" |
| Art. 32.º is the permanent contact point | RJC art. 32.º (p. 35) | "Ponto de contacto permanente" (heading) |
| Art. 33.º is the measures of the relevant public entities | RJC art. 33.º (p. 36) | "Medidas de cibersegurança aplicáveis às entidades públicas relevantes" (heading) |
| The CERT.PT coordinates the disclosure of vulnerabilities | RJC art. 38.º n.º 1 (p. 39) | "O «CERT.PT» é a entidade coordenadora nacional para efeitos da divulgação coordenada de vulnerabilidades" |
| Art. 39.º is cross-border cooperation on a vulnerability | RJC art. 39.º (p. 39) | "o «CERT.PT» coopera com as suas congéneres, quer no âmbito da Rede Europeia de CSIRTs, quer no âmbito da UE-CyCLONe" |
| Art. 56.º is the enforcement measures; its n.º 2 suspensions reach essential entities | RJC art. 56.º (p. 47) and n.º 2 (p. 48) | "Medidas de execução" (heading); "Em caso de incumprimento, por qualquer entidade essencial," |
| Art. 2.º al. l) defines the significant incident, with two criteria | RJC art. 2.º l) (p. 9) | "«Incidente significativo», um incidente que: i) Cause, ou seja suscetível de causar, graves perturbações operacionais dos serviços ou perdas financeiras à entidade em causa; ii) Afete, ou seja suscetível de afetar, outras pessoas singulares ou coletivas, causando danos materiais ou imateriais consideráveis;" |
| Art. 40.º n.º 3 gives parameters to weigh, and n.º 4 adds those of the CNCS and of the Commission | RJC art. 40.º n.os 3 and 4 (p. 40) | "A fim de determinar se um incidente tem impacto significativo nos termos do n.º 1, as entidades em causa devem ter em consideração, designadamente, os seguintes parâmetros:"; "os parâmetros e limiares definidos, quando aplicável, por instrução técnica do CNCS e pelos atos de execução da Comissão" |

| Surface | Read in production | Said | Now |
|---|---|---|---|
| `apps/ai-service/src/lib/remediation-prompt.ts`, the PT line | yes, every Portuguese remediation request | authority « CNCS »; « CSIRT: CSIRT.PT »; « alerta precoce / notificação / relatório final », « portal CNCS » | the competent cybersecurity authority, the CNCS or the sectoral one (arts. 2.º b) and 15.º n.º 2 a)); the CERT.PT, integrated in the CNCS, receives no notification (arts. 22.º and 40.º n.º 1); the three acts of art. 41.º n.º 1, on the platform (art. 40.º n.º 6) |
| `packages/regulatory-data/src/transpositions.ts`, `pt-cncs-electronic-platform` | yes, served by the MCP (`scope-check`) | art. 8.º n.º 7 "mandates" the platform, where entities submit every notification "(initial 24h, fin-d'impact, final report, vulnerability disclosures)" | each duty with its article: identification (art. 8.º n.º 1), registration data (art. 35.º n.º 1), notifications (art. 40.º n.º 6), operating rules by CNCS regulation (art. 8.º n.º 7) |
| `apps/doc-gen/src/templates/pt-tabletop-scenario.ts`, report subtitle | yes, every Portuguese tabletop report | « art. 27.º al. f) e art. 39.º » | « art. 27.º n.º 1 al. e) » |
| `doc-templates.ts`, the PT incident card | its first article only, in the picker, unchanged | « art. 42.º n.º 1 RJC (alerta precoce 24h) », « art. 43.º n.º 1 RJC (notificação 72h) », « 30 dias úteis após fim de impacto » | art. 42.º n.º 1 (24 h), 42.º n.º 3 (update when necessary, 72 h), 43.º n.º 1 (24 h after the impact ends), 44.º n.º 1 (30 working days from the end-of-impact notification) |
| Same, three continuity and backup cards; the training card | same | « art. 33.º RJC (resiliência) »; « art. 32.º RJC (formação do órgão de gestão) » | art. 33.º removed; art. 25.º n.º 1 d) |
| `nis2-mappings/countries/pt.yaml` | no | the portal « (art. 8.º, n.º 7 RJC) »; no ban of managers for important entities, and the ban under art. 56.º n.º 4 | arts. 8.º n.º 1 and 40.º n.º 6; the ban is art. 67.º f), for any class, outside art. 56.º n.º 4 |
| `nis2-mappings/regimes-interaction.yaml` | no | « l'évaluation cyber RJC art. 31.º »; « la notification cyber RJC art. 32.º » | art. 29.º n.º 1; art. 40.º |
| `packages/prompts/src/templates/pt/documents.ts` | no (catalogue map, row 6) | the directive's incident model; management duties « obrigatória e não delegável »; « art. 56.º RJC (CVD nacional) », « CNCS-CVD per art. 56.º » | the acts and clocks above; art. 25.º n.º 3; art. 38.º, the CERT.PT |
| Same file, the incident plan and the notification procedure | no (catalogue map, row 6) | « incidente significativo per art. 40.º n.º 3 RJC »; « os critérios do art. 40.º n.º 3 RJC »; « Definição de "Incidente Significativo" (parâmetros do art. 40.º n.º 3 RJC …) »; « (24h → 72h → relatório final) » | the definition of art. 2.º al. l), its two criteria quoted, weighed with the parameters of art. 40.º n.º 3 and n.º 4; the acts and clocks of arts. 41.º to 44.º |
| `incident-reporting.ts`, `INCIDENT_REPORTING_PT`, basis of the significance verdict (5 languages) | yes, served by the MCP (`incident-deadlines`) | « Artigo 23.º, n.º 3, NIS 2; Decreto-Lei n.º 125/2025 (RJC) », no article of the RJC | RJC art. 2.º l) (definition) and art. 40.º n.os 3 and 4 (parameters to weigh) |
| `nis2-mappings/countries/pt.yaml`, the art. 40 note | no | « Parâmetros de impacto significativo (n.º 3) », no definition | the definition of art. 2.º al. l), quoted; n.os 3 and 4 as what to weigh |

- **Guard:** `packages/regulatory-data/test/pt-surfaces-say-what-the-rjc-says.test.ts`
  checks each quote above verbatim inside its article's span in the text on
  file. It then refuses, on nine surfaces, the readings replaced here.
  Put back one at a time into the real files, nine old wordings each make it
  fail. For the definition of a significant incident, seven changes each make
  it fail: three old wordings of the library put back, a quote of the
  definition altered in the library and in pt.yaml, the German basis without
  its article, and the new check disabled.
- **Each change reverted alone:** every changed hunk of these surfaces was
  reverted on its own and the guard run on it.
  - 28 of 32 hunks make it fail.
  - The four that do not are two comments and two precisions. Art. 40.º n.º 6
    itself sends notifications to « a plataforma eletrónica referida no n.º 7
    do artigo 8.º », so the old « art. 8.º n.º 7 » of pt.yaml and of the
    library was right; the new text adds n.º 1, where the platform is made
    available, and n.º 6.
  - A first run let three misreadings back in, and each now has a check:
    - art. 25.º n.º 1 al. d) glossed as « formação obrigatória do órgão de
      gestão ». The letter: « Asseguram a realização, com uma periodicidade
      regular, de ações de formação em cibersegurança ». The training that
      includes « os titulares de órgãos máximos de gestão » is art. 27.º n.º 1
      f);
    - arts. 40.º to 45.º glossed as « deteção, resposta, notificação ». They
      are the notifications, from 41.º « Tipos de notificações » to 45.º
      « Notificações voluntárias de informações pertinentes »;
    - art. 33.º listed alone on the disaster recovery card, where no gloss
      stands beside it. A card may now cite art. 33.º only if it names the
      relevant public entities, the subject of the article's heading.

## The Portuguese pages: a significant incident as the decree defines it, and the decree's spelling (2026-11-17)
<!-- meta: theme=incident,statute; type=law-misread,wrong-citation,i18n,surface-inconsistency; date=2026-11-17; surfaces=marketing,i18n,data; guard=apps/web/test/pt-significant-incident-is-the-decrees.test.ts,apps/web/test/pt-pages-spell-as-the-decree.test.ts -->

- **Why:** reading every Portuguese page for its spelling showed that
  /pt/notificacao-incidente-cncs gave a significant incident a third
  criterion and an article that does not define it.
- **Read on 2026-11-17:** the decree on file,
  `docs/research/eur-lex/pt-dl-125-2025.txt`: in the annex (the RJC),
  article 2.º, alínea l), and articles 30.º, 40.º and 41.º, in full; in the
  decree, article 10.º (Produção de efeitos).

### A significant incident

| The page said | The decree says | Where |
|---|---|---|
| « O art. 41.º do RJC + as orientações do CNCS definem o limiar » | Article 41.º is "Tipos de notificações". The definition is article 2.º, alínea l): "«Incidente significativo», um incidente que:" | RJC, art. 2.º and 41.º |
| three criteria, the third « Envolva dados pessoais protegidos (caso em que a notificação dupla à CNPD também se aplica nos termos do art. 33.º do RGPD) » | two: "i) Cause, ou seja suscetível de causar, graves perturbações operacionais dos serviços ou perdas financeiras à entidade em causa;" and "ii) Afete, ou seja suscetível de afetar, outras pessoas singulares ou coletivas, causando danos materiais ou imateriais consideráveis;". Personal data are not a criterion of their own: an incident that involves them is significant when it meets one of the two. Article 40.º, n.º 5, keeps the other notifications apart: "O cumprimento do disposto no presente decreto-lei não dispensa o respeito pelas obrigações específicas de notificação de incidentes nos termos definidos pelas autoridades com competência para o efeito, nomeadamente o Ministério Público, a Polícia Judiciária, a CNPD" | RJC, art. 2.º, l); art. 40.º, n.º 5 |
| « danos materiais ou morais consideráveis » | "danos materiais ou imateriais consideráveis" | RJC, art. 2.º, l), ii) |

A reader who took the page at its word would have notified the CNCS of every
personal-data breach as a significant incident. The page now gives the
definition and its two criteria word for word. It then gives what article
40.º, n.º 3, asks an entity to weigh ("designadamente": the users affected,
the users of the service, the duration, the severity of the disruption, the
economic and social impact), and the CNCS's technical instruction and the
Commission's implementing acts of n.º 4. It says that personal data make an
incident significant only through one of the two criteria (considerable
immaterial damage to the people concerned, for instance), and that the CNPD's
notification is a separate duty. The paragraph that follows on the page, on minor
incidents, stays: article 30.º, n.º 1, alínea b), asks the annual report for
"Estatística trimestral de todos os incidentes", and article 10.º, n.º 2, of
the decree defers article 30.º to the date the other pages give, 22 June 2028.
The tabletop answers (#1248) and module 4 of the course
foundations-qnrcs already cited article 2.º, alínea l). No other surface gave
a third criterion, « morais », or article 41.º as the definition.

### The spelling

The decree is written in the spelling of the 1990 Orthographic Agreement, as
every act of the Diário da República. Counted in the text on file:
"Diretiva" 61 times and "Directiva" never, "setor" 22 times and "sector" once,
"eletrónico" and its forms 55 times and "electrónico" never, "atividade(s)" 54
and "actividade" never, "afetar" and its forms 28 and "afectar" never. It
keeps the words whose consonant is pronounced in European Portuguese:
"secção" 6, "facto(s)" 10, "contacto(s)" 21, and never "seção", "fato",
"contato".

The Portuguese pages mixed both spellings: 102 older forms in 14 files, 41 of
them on the entities page, while the dictionaries already wrote « Setor »,
« eletrónica », « diretamente ». By word: « sector » 28, « sectores » 21,
« indirecta(s) » 10, « directamente » 5, « directo » 5,
« infra-estruturas » 4, « sectoriais » 4, « electrónica(s) » 4, and 21 others
(« detectadas », « eléctrica », « acto », « susceptível », « subsector »,
« actualizado », « actividade », « activos »…). All now take the decree's
form. The strings rewritten for it also lost their em dashes.

Not changed, by design:

- the ENS dashboard keys of `app/pt.ts`, which keep Spanish terms
  (« transposición de la Directiva », the sanctions paragraphs) in every
  locale, as each national dashboard keeps the language of its law;
- identifiers (`sector`, "sector-classification", "sector.energy"), the
  courses' slugs and their English track label (« Sector · Água »);
- « secção », « facto », « contacto ».

**The guards.**
`apps/web/test/pt-significant-incident-is-the-decrees.test.ts` (new) checks
the decree on file (the definition and its two criteria, article 41.º's
heading, article 40.º, n.º 5), then holds the page's list to it: two items,
each found word for word in the decree; article 2.º, alínea l), cited; no
« art. 41.º » near « limiar » or « significativo »; no « dados pessoais » in
the list, and the sentence saying they are not a criterion of their own; no
« morais ».
`apps/web/test/pt-pages-spell-as-the-decree.test.ts` (new) first checks that
the decree writes each current form more often than the older one, and keeps
« secção », « facto », « contacto ». It then reads the prose of every
Portuguese surface: JSX text and string literals that contain a space, read by
TypeScript's parser, the quizzes' values, the slides' bodies. It refuses 33
older forms and the three Brazilian ones. Mutation run: 20 planted errors
caught (twelve older forms and one Brazilian form in eleven files, the decree
rewritten in the older spelling, six on the significant incident: « morais »
back, a third criterion, article 41.º cited, a criterion paraphrased, article
41.º as the threshold, personal data made a criterion again), and 6 controls
pass (Spanish in an ENS key, older forms in a code comment, an identifier, an
English track label and a slug in a course's front matter, article 41.º cited
for the types of notification).

**Left open.**

- The em dashes of the strings not otherwise changed: 1 206 in the prose of
  54 Portuguese files (5 on the entities page, 186 in the application
  dictionary), left for a sweep of their own.



## 2026-11-19: the MyCiber kit qualifies as the RJC does

<!-- meta: theme=scoping,registration; type=law-misread,scope-error,i18n; date=2026-11-19; surfaces=data,ui; guard=packages/regulatory-data/test/pt-myciber-qualification-follows-the-rjc.test.ts,packages/regulatory-data/test/myciber-kit-cites-the-texts.test.ts,apps/core-api/test/pt-myciber-packet-builder.test.ts -->

The logged-in MyCiber kit (`/pt/conformidade/registo-myciber`) asks for the
entity's own reading of its qualification. The corrections of 2026-11-14
(guard `myciber-kit-cites-the-texts.test.ts`) put the essential and important
classes on art. 6.º. The kit still offered three answers, essential,
important or out of scope, and its hint promised essential entities
« stricter supervision + ex-ante audits ». DL 125/2025 was read again on
2026-11-19 from the PDF this file records
(`https://files.diariodarepublica.pt/1s/2025/12/23400/0000400068.pdf`, sha256
`9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`, the same
hash). Its text, from `pdftotext` in reading order, was already archived as
`docs/research/eur-lex/pt-dl-125-2025.txt`; the extraction of 2026-11-19 is
the same, byte for byte.

### Verbatim

| Where (RJC) | Official text |
|---|---|
| art. 7.º n.º 1 | "As entidades públicas que não sejam qualificadas como entidades essenciais ou importantes nos termos do artigo anterior, consideram-se entidades públicas relevantes, integrando-se em dois grupos para efeitos de aplicação de regimes específicos nos termos do presente decreto-lei e restante regulamentação emitida pelo CNCS." |
| art. 7.º n.º 2 a) and c), n.º 3 a) and f) | "a) Os serviços da administração direta do Estado, central e periférica, com 250 ou mais trabalhadores no seu quadro de pessoal"; "c) As entidades da administração indireta do Estado, com mais de 250 trabalhadores no seu quadro de pessoal"; "a) Os serviços da administração direta do Estado, central e periférica, que tenham entre 75 e 249 trabalhadores no seu quadro de pessoal"; "f) As entidades públicas empresariais qualificadas como empresas médias" |
| art. 9.º n.º 1 | "de acordo com a seguinte ordem: a) Entidades essenciais; b) Entidades importantes; c) Entidades públicas relevantes do Grupo A; d) Entidades públicas relevantes do Grupo B." |
| art. 8.º n.os 1 and 2 | "As entidades previstas no artigo 3.º identificam-se em plataforma eletrónica disponibilizada pelo CNCS"; "do n.º 1 e no n.º 2 do artigo 6.º, e ainda no artigo 7.º, resulta do mecanismo previsto no número anterior." |
| art. 6.º n.º 2 | "são entidades importantes as entidades dos tipos referidos nos anexos i e ii ao presente decreto-lei que não sejam consideradas entidades essenciais ao abrigo do número anterior." |
| art. 3.º n.os 1, 2, 5 and 6 | "aplica-se às entidades privadas de um dos tipos que constam nos anexos i ou ii [...] a) Sejam qualificadas como médias empresas"; "independentemente da sua natureza e dimensão"; "independentemente da sua dimensão, sejam identificadas como entidades críticas"; "aplica-se às instituições de ensino superior." |
| art. 54.º n.º 1 a) and b) | "a) Inspeções no local e a supervisão remota, incluindo controlos aleatórios efetuados por profissionais qualificados; b) Auditorias de segurança, regulares ou direcionadas" |
| art. 55.º n.º 1 | "Sempre que obtenha provas, indícios ou informações de que uma entidade importante ou pública relevante não está a cumprir o presente decreto-lei, a autoridade de cibersegurança competente aplica as medidas de supervisão ex post previstas nos números seguintes." |

The decree never says « ex ante ».

### What changed

`packages/regulatory-data/src/country-configs/myciber-registration.ts`, in
its five languages:

| Part of the kit | Said | Says now |
|---|---|---|
| The classification's answers | essential, important, out of scope | essential, important, relevant public entity of Grupo A, of Grupo B, out of scope: the order of art. 9.º n.º 1 |
| The section's description (shown on the page) | "essential, important or out of scope (RJC art. 6.º)" | "essential or important (RJC art. 6.º), relevant public entity of Grupo A or B (art. 7.º: a public entity that art. 6.º qualifies as neither), or out of scope" |
| The classification's hint (shown on the page) | "Essential entities face stricter supervision + ex-ante audits; important entities are supervised ex-post; out-of-scope entities are not registered with MyCiber." | the order of art. 9.º n.º 1; what the authority may subject an essential entity to (art. 54.º n.º 1); ex post supervision of an important or relevant public entity when the authority has evidence of non-compliance (art. 55.º n.º 1); no duty to self-identify outside art. 3.º (art. 8.º n.º 1) |
| The important answer's description | "Annex II sector + meets size thresholds OR Annex I sector + smaller-than-essential-threshold", which takes in the small Annex I entities that art. 3.º n.º 1 leaves out | the annex types that art. 6.º n.º 1 does not make essential (art. 6.º n.º 2): for a private entity from the medium size (art. 3.º n.º 1 a)), save the cases of art. 3.º n.º 2; and the entities of art. 6.º n.º 3 |
| The out-of-scope answer's description | "Below NIS2 thresholds and not in a designated sector" | not covered by art. 3.º, with an example that keeps its n.os 2, 5 and 6; no duty to self-identify (art. 8.º n.º 1) |
| The section's legal basis | arts. 6.º and 8.º n.º 2 RJC, art. 9.º of Regulamento n.º 756/2026 | adds arts. 7.º, 9.º n.º 1, 54.º and 55.º RJC |
| The German and Italian strings of the kit | « Einheit » (8 strings), « entità » (12 strings) | « Einrichtung » and « soggetto », the directive's terms in those languages |

The answers' descriptions are not sent to the page today: the packet carries
each answer's value and label. They were corrected so that a surface that
reads them later does not inherit the old text.

### Guard

- `packages/regulatory-data/test/pt-myciber-qualification-follows-the-rjc.test.ts`
  reads the archived decree (arts. 3.º, 6.º, 7.º, 8.º, 9.º, 54.º and 55.º, and
  no « ex ante »), then the kit in its five languages: the five answers in the
  order of art. 9.º n.º 1, the section's description and legal basis, the
  hint, the important and out-of-scope descriptions, and the directive's terms
  in every German and Italian string.
- `myciber-kit-cites-the-texts.test.ts` keeps art. 7.º out of the sector,
  essential and important texts, and pins the new legal basis.
- `apps/core-api/test/pt-myciber-packet-builder.test.ts` builds the packet
  the page receives in Portuguese and reads its five answers, its hint and the
  section's description.

Each hunk of the change, put back alone, fails the guards, save the comment
that lists the section ids: 15 of 16.



## The QNRCS prompts read against the Regulamento: the continuity plan, the backup policy, the policy's review, three category names (2026-11-19)

<!-- meta: theme=framework,documents,incident; type=law-misread,wrong-citation,surface-inconsistency; date=2026-11-19; surfaces=prompt,data; guard=apps/ai-service/test/pt-prompts-quote-the-regulamento.test.ts -->

- **Primary texts read:** Regulamento n.º 756/2026, the PDF of the sections
  above (https://files.diariodarepublica.pt/2s/2026/06/118000000/0003200120.pdf,
  retrieved again 2026-11-19, 89 pages, sha256
  `d842b56d73b59aa0d47023c80fa1b1f3fdee1912b211f17a350655fe758f50b3`, the
  same file as on 2026-11-14), archived as text in
  `docs/research/eur-lex/pt-regulamento-756-2026.txt`. Anexo III (PDF pages
  69 to 89) is also archived with its columns kept apart (`pdftotext -layout`)
  in `docs/research/eur-lex/pt-regulamento-756-2026-anexo-iii-layout.txt`:
  the first archive interleaves a table's three columns and joins words across
  them. In that file the básico table runs from line 16, the substancial from
  line 400 and the elevado from line 961. DL 125/2025
  (https://files.diariodarepublica.pt/1s/2025/12/23400/0000400068.pdf, sha256
  `9f6e95c33144fd70cbe1cac5377d374ba0fc7df8d06e51b07e123a11171b1108`, the
  file of the sections above), RJC art. 27.º on PDF page 32.
- **Why:** the T7 campaign of 2026-11-19 (an agent auditing the Portuguese
  prompts as of 2026-11-06) left five findings still true on main. Each was
  read here against the official text, not against `qnrcs.yaml`.

| Fact | Where (PDF page) | Verbatim (official) | What the prompts said | Status |
|---|---|---|---|---|
| The continuity control names the plan | Anexo I, GR.CO-5, Descrição (p. 29) | "A entidade define e implementa um Plano de Continuidade de Negócio que contém disposições quanto a redundâncias, planos e tempos de resposta para a recuperação dos serviços críticos e respetivos processos. De maneira a garantir que o Plano de Continuidade de Negócio responde às necessidades a entidade realiza testes ao mesmo." | "O QNRCS não nomeia um «plano de continuidade de negócio»: não inventes um controlo para ele." The PCN card's comment said the same. | verified |
| Backups are a control of their own, at every level | Anexo I, PR.SD-5 (p. 50); Anexo III, rows of the básico, substancial and elevado tables (pp. 72, 77, 83) | "São realizadas, mantidas e testadas cópias de segurança dos dados da entidade." / Descrição: "A entidade garante que as suas cópias de segurança são testadas e validadas regularmente, através da execução de planos de testes de restauro." | The backup policy card (PR.SD-5) had no prompt of its own: the type prompt made it "um Plano de Cópias de Segurança e Recuperação de Desastres conforme o controlo QNRCS GR.PP-3", the control of the PRN card beside it. | verified |
| What GR.CO-5 requires depends on the level: the plan from substancial, its tests at elevado | Anexo III, GR.CO-5 rows: básico (p. 69), substancial (p. 73), elevado (p. 79), read on the column-kept extraction | básico: "Os requisitos necessários para garantir o suporte de serviços críticos devem ser identificados e registados." substancial: "A entidade deve implementar mecanismos de redundância para garantir a disponibilidade dos serviços críticos." "A entidade deve definir, aprovar e implementar um Plano de Continuidade de Negócio contendo planos e tempos de resposta para a recuperação dos serviços críticos e respetivos processos." elevado: "O Plano de Continuidade de Negócios deve ser testado." | The first version of this change quoted only the Descrição and told the model « Cita GR.CO-5 como o controlo que exige o plano »: a básico entity would have read that GR.CO-5 requires a tested plan (a reviewer's finding, 2026-11-19). | verified |
| What PR.SD-5 requires depends on the level: regular copies on a separate system at básico; the formal policy, regular tests, redundancy and distinct sites at substancial | Anexo III, PR.SD-5 rows: básico (p. 72), substancial (p. 77), elevado (p. 83) | básico: "Devem ser realizadas regularmente cópias de segurança de dados críticos para garantir a continuidade de negócio." "A entidade deve armazenar as cópias de segurança num sistema distinto do dispositivo no qual os dados originais estão alojados." substancial: "Deve ser definida, aprovada e implementada uma Política de Cópias de Segurança que inclua regras internas formais para a realização das cópias de segurança." "A entidade deve verificar e testar regularmente a disponibilidade e integridade das cópias de segurança, de forma independente ao ambiente protegido." "Deve ser definido e implementado um esquema de redundância aplicado às cópias de segurança da entidade." "As cópias de segurança devem ser mantidas em locais distintos e protegidas segundo os mesmos mecanismos de segurança." elevado: "O processo de verificação das cópias de segurança deve ser implementado em conformidade com os restantes processos, políticas e planos em matéria de cibersegurança da entidade (nomeadamente, o Plano de Continuidade de Negócio e o Plano de Resposta a Incidentes)." "As cópias de segurança dos sistemas críticos, nomeadamente, de sistemas operativos, configurações e aplicações, devem ser separadas das cópias de segurança de informações críticas." | The first version of the backup override quoted the Descrição (« testadas e validadas regularmente, através da execução de planos de testes de restauro ») with no level. | verified |
| The deferred effect of RJC arts. 27.º n.os 1 and 2 and 28.º | DL 125/2025, art. 10.º n.º 2 | "O disposto nos n.os 1 e 2 do artigo 27.º, nos artigos 28.º a 30.º, no artigo 33.º e nas alíneas b), c) e f) do n.º 1 do artigo 61.º do regime jurídico da cibersegurança, aprovado em anexo ao presente decreto-lei, produz efeitos 24 meses após a publicação da regulamentação referida nos artigos 8.º, 14.º, 26.º, 31.º, 32.º e 83.º do referido regime." | Only the suppliers override said it; the backup policy and recovery plan overrides cited art. 27.º n.º 1 al. b) without it. | verified |
| The legal frame of every Portuguese document cited the registration windows and the deferral to the Regulamento | DL 125/2025, RJC art. 8.º n.º 1; DL art. 10.º n.º 2 (row above); the Regulamento's art. 8.º is the content of the form (section of 2026-11-14) | RJC art. 8.º n.º 1: "As entidades previstas no artigo 3.º identificam-se em plataforma eletrónica disponibilizada pelo CNCS, no prazo de 30 dias após o início da sua atividade ou, caso a entidade já se encontre em atividade aquando da entrada em vigor do presente decreto-lei, no prazo de 60 dias após a disponibilização da referida plataforma eletrónica, sendo responsáveis por manter essa informação devidamente atualizada." | `legal-frames.ts`, the whole « Enquadramento Legal e Normativo » section: "nos termos do artigo 8.º do Regulamento n.º 756/2026" for the windows, and "as obrigações dos artigos 27.º a 30.º e 33.º do RJC [...] produzem efeitos 24 meses após o Regulamento (artigo 10.º, n.º 2 — cerca de junho de 2028)": the article read as the Regulamento's, all of art. 27.º where the decree defers its n.os 1 and 2, and the deferred breaches of art. 61.º not named (a reviewer's finding, 2026-11-19). | verified |
| The backup policy is one of the policies GR.PP-1 lists | Anexo I, GR.PP-1, Descrição (p. 32) | "[...] as várias políticas que compõem o seu processo da gestão da cibersegurança, e que poderão ser nomeadamente: [...] i) Política de Cópias de Segurança." | Not cited. | verified |
| The disaster recovery plan has its own control, from the substantial level | Anexo I, GR.PP-3 (p. 33); Anexo III, substancial table (p. 74); absent from the básico table | "O Plano de Recuperação de Desastres é definido, comunicado, mantido e melhorado." | Unchanged: the PRN override keeps it. | verified |
| RJC continuity area | DL 125/2025, RJC art. 27.º n.º 1 al. b) (p. 32) | "b) Continuidade das atividades, como a gestão de cópias de segurança e a recuperação de desastres, e gestão de crises;" | The cards cite it; the new backup override quotes it. Its effect is deferred by DL art. 10.º n.º 2, as the legal frame of every Portuguese document says. | verified |
| GR.SP-2 is the review of the risk strategy, listed at the elevado level only | Anexo I, GR.SP-2 (p. 34); Anexo III, elevado table (p. 80), the only row that names it | "A estratégia de gestão de riscos de cibersegurança é regularmente revista e adaptada para garantir a cobertura dos requisitos e riscos organizacionais." | The security policy cited it for "o calendário de revisão (GR.SP-2)", for every Portuguese entity. | verified |
| What Anexo III asks of the security policy | Anexo III, básico table, GR.PP-1 (p. 69); the substancial row (p. 74) asks for a data classification policy; no elevado row | "A entidade deve definir, documentar e atualizar a Política de Cibersegurança aprovada pelos órgãos de gestão, direção e administração, que inclua a identificação e atribuição de funções e responsabilidades em cibersegurança. A entidade deve divulgar a política internamente." | The review period is the organisation's choice; neither row sets one. The prompt quoted the first sentence only; the internal distribution was added after review (2026-11-19). | verified |
| Category names | Anexo I, headings 4.6 (p. 34), 6.2 (p. 48), 6.3 (p. 49) | "GR.CA — Gestão do Risco na Cadeia de Abastecimento", "PR.FC — Formação e Sensibilização", "PR.SD — Segurança de Dados" | «Gestão de Risco da Cadeia de Abastecimento», «Sensibilização e Formação», «Segurança dos Dados» | verified |
| The four risk controls, each with its statement | Anexo I, ID.AR-3 to ID.AR-6 (pp. 42-43) | ID.AR-3 "As ameaças internas e externas são identificadas e documentadas com base na metodologia definida."; ID.AR-4 "São identificados e registados potenciais impactos e as respetivas probabilidades de ameaças."; ID.AR-5 "A entidade avalia os riscos identificados."; ID.AR-6 "A entidade garante que as respostas aos riscos são identificadas e priorizadas." | "ID.AR-3 a ID.AR-6" followed by three statements without ids (those of 3, 5 and 6): read in order, ID.AR-5's lands under ID.AR-4. | verified |
| The recipient of a notification | RJC art. 40.º n.º 1 (section "Who receives", above) | "As entidades essenciais, importantes e públicas relevantes notificam qualquer incidente significativo à autoridade de cibersegurança competente." | The incident plan prompt: "remete para as obrigações de notificação ao CNCS / CERT.PT enquanto CSIRT nacional", while the preamble already named the competent authority (CNCS, ANACOM or GNS). | verified |
| Two more malformed NIST references in Anexo I | GR.CO-3 references (p. 28); RC.PR-1 and RC.PR-3 references (pp. 63-64) | The NIST CSF 2.0 references print "GV.CO-03", "RC.PR-01" and "RC.PR-03" | Not used by the product. NIST CSF 2.0 has GV.OC and RC.RP, not GV.CO or RC.PR. Recorded with the typos listed in the 2026-07-02 section. | verified |

What changed (`apps/ai-service/src/lib/native-doc-prompts.ts`):

- `business_continuity_plan` quotes the two sentences of GR.CO-5's Descrição
  as the control's description, then what Anexo III requires at each level.
  At básico the plan and its tests, at substancial its tests, are given as the
  organisation's choices beyond the minimum.
- `PT_POLITICA_GESTAO_COPIAS_SEGURANCA` has its own override: a backup
  POLICY on PR.SD-5, with GR.PP-1 al. i) and RC.PR-3, that refers to the PRN
  instead of being one. It quotes PR.SD-5's rows at each level; at básico the
  formal policy and the regular tests are given as the organisation's choices
  beyond the minimum. The type prompt still serves a backup request made
  without a card.
- `information_security_policy` no longer anchors the review on GR.SP-2; it
  quotes the básico row of GR.PP-1 and presents the review period as the
  organisation's choice.
- `risk_assessment` gives ID.AR-3, ID.AR-4, ID.AR-5 and ID.AR-6 each with its
  statement.
- `incident_response_plan` names the competent authority of art. 40.º n.º 1.
- The three category names follow Anexo I; GR.CA-6 is quoted whole in the
  suppliers override.
- The preamble's prohibition names the 19 NIST CSF 2.0 categories that are not
  QNRCS ids. Seven were missing (GV.OC, GV.RM, ID.IM, PR.PS, PR.IR, RS.AN,
  RS.CO); the guard derives the list from the references Anexo I prints.
- `doc-templates.ts`: the PCN card's comment no longer says the QNRCS does
  not name the plan.
- `packages/regulatory-data/src/doc-corpus/legal-frames.ts`, the Portuguese
  frame: the windows cite RJC art. 8.º n.º 1, and name the Regulamento's
  art. 8.º as the content of the form; the deferral cites the decree's
  art. 10.º n.º 2 with the articles it lists (art. 27.º n.os 1 and 2,
  arts. 28.º to 30.º and 33.º, and the breaches of art. 61.º n.º 1 al. b), c)
  and f)), from 22 June 2028 instead of « cerca de junho ».
- `information_security_policy` quotes GR.PP-1's básico row whole, its
  internal distribution included.
- The backup policy, recovery plan and suppliers overrides give the deferred
  effect of RJC arts. 27.º and 28.º in one shared sentence
  (`PT_ART_27_EFFECT`). The three overrides address the model as você
  throughout; « remete », « Apresenta », « APRESENTA », « NÃO cites » and
  « NUNCA os rotules » were tu.

Not changed: the curated library `packages/prompts/src/templates/pt/` (not in
the generation path, `docs/reference/document-catalogue-map.md`), the frozen
provisional tree `qnrcs-legacy.ts`, and the DLP card's title « Política de
Segurança dos Dados (DLP) », which names our document, not a category.


Not done, for a change of its own (found by the reviewer, checked here on the
column-kept extraction): anchors already on main that no level of Anexo III
imposes, ID.AR-3 (first anchor of `risk_assessment`), GR.CA-4 (the suppliers
override) and RC.PR-2 (the backup type prompt); GR.CA-6, first anchor of
`third_party_risk_template`, is in the elevado table only. They are acceptable
framework anchors, but must not be presented as minimum measures. The PRN card
is anchored on GR.PP-3, whose statement says « Plano de Recuperação de
Desastres » and which Anexo III lists at substancial only.

## Defect: the six QNRCS objectives carried an English name the Regulamento does not give them (fixed 2026-11-21)

<!-- meta: theme=framework; type=i18n; date=2026-11-21; surfaces=data,ui; guard=packages/regulatory-data/test/native-headings-follow-their-texts.test.ts -->

- **Source read on 2026-11-21:** Regulamento n.º 756/2026, Anexo I, in the
  text on file, `docs/research/eur-lex/pt-regulamento-756-2026.txt`
  (provenance in the sections above): the sentence that lists the objectives
  (lines 920 and 921) and the heading of each objective's section (lines 1401,
  1870, 2207, 2636, 2843 and 3028).
- **Where it lived:** the titles of the six objectives in
  `frameworks/qnrcs.yaml`, since the reconciliation with the official v2 of
  2026-07-02. The assessment page prints them as the headings of a Portuguese
  assessment. The document prompts list leaves only and never carried them; the
  QNRCS dashboard prints its own Portuguese names (`QNRCS_FUNCTION_PT_PT_NAMES`).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Six objectives, named in Portuguese | Anexo I, lines 920 and 921 of the text on file | "… que visam cumprir seis objetivos: Gerir, Identificar, Proteger, Detetar, Responder e Recuperar." | verified |
| One section per objective, headed by its name alone | Anexo I, sections 4 to 9 | "4 — Gerir:", "5 — Identificar:", "6 — Proteger:", "7 — Detetar:", "8 — Responder:", "9 — Recuperar:" | verified |

**What was wrong.** Each objective was titled with the English name of the
NIST CSF function in brackets: « Gerir (Govern) », « Identificar (Identify) »,
and so on. The Regulamento gives no English name, and the page of a Portuguese
assessment printed ours.

**What changed.** Each title is the Regulamento's name alone, the same as its
`section`. The English names stay in `structure.functions` (`name_en`), which
no code reads. The Misure ACN keep « GOVERNO (GOVERN) »: the Allegati of Det.
ACN 379907/2025 write their functions that way
(`it-acn-function-names-are-the-annexes.test.ts`).

**Guard.** `packages/regulatory-data/test/native-headings-follow-their-texts.test.ts`
reads the six headings and the sentence from the text on file, and checks that
each objective of the tree is titled with its name, in the Regulamento's order.

## Defect: the QNRCS prompts named the ids they forbade, and an assessment on the provisional tree would have sent them as gaps (fixed 2026-11-21)

<!-- meta: theme=framework,documents; type=stale-statute,test-pinned; date=2026-11-21; surfaces=prompt,data,test; guard=apps/ai-service/test/pt-prompt-anchor-parity.test.ts,apps/ai-service/test/pt-prompts-quote-the-regulamento.test.ts,apps/core-api/test/document-assessment-context-loader.test.ts -->

- **Primary text read:** Regulamento n.º 756/2026, Anexo I, in the archive of
  the entry above (`docs/research/eur-lex/pt-regulamento-756-2026.txt`): the
  headings of its 22 categories, sections 4 to 9 (archive lines 1406 to
  3108), and the three controls the preamble now gives as examples (lines
  1617, 1879 and 2449).
- **Why:** the Portuguese documents regenerated on 2026-11-21 still held ids
  that are not QNRCS ids, fewer than before. The documents' assessment was
  not the cause (see the second defect below). The prompt was: the preamble
  listed the nineteen NIST CSF 2.0 categories of the provisional tree in order
  to forbid them, a choice a test pinned (« The prohibition must name them, or
  the model reaches for them again »), and named two of the 22 categories,
  as a range.


| Fact | Where | Verbatim (official) | What the prompt said | Status |
|---|---|---|---|---|
| The QNRCS has 22 categories, each headed with its code and its name | Anexo I, sections 4.1 to 9.2 | « 4.1 — GR.CO — Contexto Organizacional: » … « 9.2 — RC.CO — Comunicações » (two headings, 7.1 and 8.3, write a hyphen after the code) | « 22 categorias (GR.CO a RC.CO) »: two named, twenty for the model to guess | verified |
| A control's number has no leading zero | Anexo I, GR.PP-1, ID.GA-1, PR.SD-5 | « GR.PP-1 — As Políticas para a gestão de Cibersegurança… », « ID.GA-1 — Os equipamentos e os demais recursos físicos… » | Nothing; the rule now says it, with these three examples | verified |
| The NIST CSF 2.0 reference printed beside each control is correspondence metadata | Anexo I, under each control | « NIST CSF 2.0-RC.RP-06 » (under RC.PR-6) | Said so, after forbidding nineteen of those codes by name | verified |

**The measurement.** Mistral, through the production client
(`tools/llm-eval/providers.ts`, method `generate`), the production prompt of
`information_security_policy` for a fictitious Portuguese drinking-water
entity, temperature 0.4, six policies per arm, 24 calls in all (USD 0.18).
An id is any token of the shape `XX.XX` or `XX.XX-n`; it is outside the QNRCS
when `qnrcs.yaml` does not hold it.

| Arm | Preamble | Ids outside the QNRCS | Documents holding one | QNRCS citations |
|---|---|---|---|---|
| A | main: the nineteen NIST categories, named to forbid them | 13: DE.CM, PR.AT, PR.DS, RS.CO (9 occurrences, all from the list), DE.CO, ID.GV, PR.AC, PR.PT | 3 of 6 | 79 |
| B | a rule that says which ids are QNRCS, naming no other (run twice) | 4: GR.RM (made up from GV.RM), PR.PS | 2 of 12 | 103 in 12 |
| C | B, then the 22 categories with their names, read from the tree | 0 | 0 of 6 | 203 |

Arm A also gave a real category another subject: « PR.FC (controlo de acesso
e proteção de dados) », where PR.FC is « Formação e Sensibilização ». In arm
C each category cited matched its subject (read in one policy: GR.PP for the
policy, PR.GA for access, PR.SD for integrity, PR.RI for availability, GR.FR
for roles, PR.FC for training, ID.AR and GR.GR for risk).

**The second defect: an assessment on the provisional tree.** Since
2026-11-21 (#1370) a generated document receives the answers of the
organisation's latest assessment on its framework. A QNRCS assessment scored
on the provisional tree (`framework_version` « v1-provisional », from before
the Regulamento) holds the NIST categories that tree stood in with, and
they would have reached the prompt as the organisation's gaps, after a
preamble that admits Anexo I identifiers only.


What changed:

- `apps/ai-service/src/lib/native-doc-prompts.ts`: the preamble's
  prohibition is replaced by a rule: QNRCS identifiers are those of Anexo I
  only, written as Anexo I writes them (GR.PP-1, ID.GA-1, PR.SD-5); no other
  code of that shape is one; the NIST references are correspondence metadata
  and are not cited. The 22 categories follow, with their names, read from the
  tree (`QNRCS_ANEXO_I_CATEGORIES`). The recovery plan and suppliers overrides
  lose their « ⛔ NÃO cite » sentences (RC.RP-02, GV.SC-04, GV.SC-07). The
  prompt that ships is arm C's, byte for byte.
- `apps/core-api/src/lib/documents/assessment-context.ts`: a QNRCS assessment
  on the provisional tree grounds no document; a log line names the framework
  and the version.

Guards:

- `pt-prompt-anchor-parity.test.ts` strips nothing any more: every id-shaped
  token of the five Portuguese blocks, a prohibition included, must be a
  QNRCS id. The test that required the preamble to name six NIST categories
  now requires that the prompts name none, and the test of the stripping
  contract is gone.
- `pt-prompts-quote-the-regulamento.test.ts`: the preamble names none of the
  NIST categories Anexo I cites that are not QNRCS categories (it used to
  require all of them); its examples are controls of Anexo I as Anexo I
  writes them; it lists the 22 categories with the names their headings give
  them, read from the archive.
- `document-assessment-context-loader.test.ts`: an assessment on the
  provisional tree grounds no document; one on the tree in force does, its
  control named as Anexo I states it.
- Mutations, each restored to its md5, each failing: the old clause back in
  the preamble, a prohibition back in the suppliers override, « GR.PP-01 » in
  an override, the list dropped, the list's names lower-cased, an example
  written « GR.PP-01 », the E1 skip disabled.

Not changed: the Italian prompts still forbid by name (`RC.RP-02`,
`RC.CO-01` and others); whether they should follow is a measurement of its
own. ADR 0041 §3 records the amendment.

## 2026-11-21: the two roles of RJC arts. 31.º and 32.º, read in full and named in the Portuguese prompts

<!-- meta: theme=governance,documents,incident; type=reference; date=2026-11-21; surfaces=prompt,docs; guard=apps/ai-service/test/pt-prompts-name-the-rjc-roles.test.ts -->

- **Sources read:** RJC arts. 31.º and 32.º in full, art. 42.º n.º 2 and DL
  art. 10.º n.º 2, in `docs/research/eur-lex/pt-dl-125-2025.txt`, the
  unmodified text layer of the PDF recorded in the section of 2026-11-17 on
  the tabletop exercises (md5 `612af42b7c6d423fb66a9c06836782a4`,
  unchanged): lines 1616 to 1698 (PDF pages 34 to 36), 1919 to 1922 (page
  41) and 308 to 318 (page 7). Regulamento n.º 756/2026
  arts. 14.º and 15.º, in `docs/research/eur-lex/pt-regulamento-756-2026.txt`,
  lines 452 to 493 (page 10). Line numbers from `grep -n`.
- **Why:** no Portuguese prompt named either role, and none of the
  Portuguese drafts of the Mistral campaign of 2026-11-21 did, before or
  after that day's change to the generic output rules. Those rules keep the
  roles a law designates distinct from internal ones, and the model can do
  so only for the roles the prompt names (a reviewer's finding).

The section of 2026-11-14 above (« What the registration asks, who
designates the two roles ») already holds art. 31.º n.os 1 and 3, art. 32.º
n.º 1 and the deadlines of an entity already active (Regulamento arts. 14.º
n.º 2 and 15.º n.º 2). What the prompts now also rely on:

| Fact | Article (PDF page) | Official text |
|---|---|---|
| The officer sits on the management bodies or answers to them directly | RJC art. 31.º n.º 1 (p. 34) | "designam um responsável de cibersegurança para a gestão da cibersegurança e da segurança da informação, que seja titular dos órgãos de gestão, direção ou administração ou lhes responda organicamente e de forma direta" |
| The officer coordinates the contact point when not holding that function | RJC art. 31.º n.º 2 g) (p. 35) | "Coordenar as ações do ponto de contacto permanente, previstas no artigo 32.º, quando esta função não seja assegurada por si" |
| The officer's replacement is communicated without undue delay | RJC art. 31.º n.º 5 (p. 35) | "comunicam, sem demora injustificada, às autoridades de cibersegurança competentes, a substituição do responsável de cibersegurança" |
| In a business group, each company may have a contact element under a security officer common to the group | RJC art. 31.º n.º 7 (p. 35) | "Relativamente às entidades essenciais e importantes inseridas no mesmo grupo empresarial, pode cada empresa estabelecer um elemento que funcione como ponto de contacto para a cibersegurança sob coordenação de um responsável de segurança comum ao grupo" |
| The officer's functions may be held with other functions in the same entity | RJC art. 31.º n.º 8 (p. 35) | "O exercício das funções de responsável de cibersegurança é compatível com a acumulações de outras funções dentro da mesma entidade, sem prejuízo do disposto no presente artigo" (« a acumulações » as published) |
| Two of the officer's functions point to articles that take effect on 2028-06-22 | RJC art. 31.º n.º 2 e) and f) (p. 35); DL art. 10.º n.º 2 (p. 7) | "e) Assegurar a gestão de riscos prevista no artigo 29.º"; "f) Assegurar o cumprimento das obrigações referentes à elaboração do relatório anual nos termos do artigo 30.º"; "nos artigos 28.º a 30.º" |
| The contact point is one element or a team, communicated to the CNCS | RJC art. 32.º n.º 2 (p. 35) | "comunicam ao CNCS, pelo menos, um ponto de contacto permanente, que pode ser assegurado por um elemento ou uma equipa" |
| Among what it ensures: the operational and technical flows with the authority, and the receipt of its orders | RJC art. 32.º n.º 2 a) and d) (pp. 35 and 36) | "Os fluxos de informação de nível operacional e técnico com a autoridade de cibersegurança competente"; "A receção das orientações, recomendações, instruções técnicas e ordens emitidas pela autoridade de cibersegurança competente" |
| Its members and their contact means within 20 working days, any change at once, main and alternative means | RJC art. 32.º n.os 3, 5 and 6 (p. 36) | "no prazo de 20 dias úteis a contar do início de funções, a pessoa ou pessoas que compõem a equipa que asseguram as funções de ponto de contacto permanente, bem como os respetivos meios de contacto principal e alternativos"; "devem comunicar imediatamente à autoridade de cibersegurança competente qualquer alteração à informação prevista no n.º 3"; "dispõe de meios de contacto principais e alternativos" |
| Both communications go through a form of the platform | Regulamento arts. 14.º n.º 1 and 15.º n.º 1 (p. 10) | "através de formulário disponível na sua área reservada da plataforma eletrónica"; "através de formulário disponível na área reservada da plataforma eletrónica" |
| The contact point may be a third party | Regulamento art. 15.º n.º 3 a) (p. 10) | "Identificação da equipa ou entidade terceira que assume(m) a função de ponto de contacto permanente" |
| The initial notification names a representative of the entity when it is not the contact point; the contact point obtains information after a notification the entity or another one submitted | RJC art. 42.º n.º 2 a) (p. 41); art. 32.º n.º 2 a) ii) (p. 35) | "Nome, número de telefone e endereço de correio eletrónico de um representante da entidade, quando diferente do ponto de contacto permanente a que se refere o artigo 32.º, para efeito de um eventual contacto pela autoridade de cibersegurança competente"; "na sequência de notificação de incidentes com impacto significativo submetida pela mesma ou por outra entidade" |

**What the prompts now say.** `PT_RJC_ROLES_RULE`, in
`apps/ai-service/src/lib/native-doc-prompts.ts`, is one of the Portuguese
output rules, so every Portuguese document receives it: the two roles with
these names and one definition each; the officer with the condition of
n.º 1 quoted, an outside firm supporting the function, and its functions
compatible with others in the same entity (n.º 8, given without quotation
marks and in the singular: the published text reads « a acumulações »); the
contact point, a person, a team or an outside entity, available round the
clock in the activation periods only; the representative the initial
notification names when it is not the contact point; who submits the
notifications, and who takes in and triages events within the organisation,
as the organisation's own choices; the two communications, their deadlines
and the platform. The Regulamento's « entidade terceira » is given as « uma
entidade externa », as wide as its words (a company of the same group is
one, n.º 7): with the Regulamento's words, the model wrote the Italian
« entidade terza », and « um prestador externo » left the group company out
(measurement below).

**Not said, on purpose.** Whether an outside firm may hold the officer's
role: art. 31.º n.º 1 states a condition and does not say, so the prompt
quotes the condition and adds nothing. Who submits the incident
notifications: art. 42.º n.º 2 a) asks the initial notification for a
representative when it is not the contact point and says no more, and
art. 32.º mentions a notification once, as what the contact point obtains
information after. The officer's functions e) and f), which point to
articles that take effect on 2028-06-22. Art. 31.º n.º 7, a security
officer common to a business group: the organisation context does not say
whether the entity belongs to a group, and the model would present it to
every entity.

**The measurement.** Mistral Large 4, through the production route
(`tools/golden-set/quality.mts`, with the generic output rules of
2026-11-21), for an invented Portuguese organisation: an information
security policy and an incident management procedure, two drafts of each
for each of four versions of the rule, sixteen drafts in all. Every draft
named both roles with their articles and stated the condition of art. 31.º
n.º 1 and the activation limit of art. 32.º n.º 1; two drafts put them
within quotation marks, four passages, each the decree's words to the
letter, and the others stated them in their own sentence. None named a CISO
or an RSI. With the roles alone, one incident procedure of two had the
contact point send the notifications « nos termos do art. 32.º »; with the
sentence on art. 42.º, none of six. With « entidade terceira » in the rule,
four drafts of eight wrote the Italian « entidade terza », which the
Portuguese foreign-word gate did not flag that day; with « um prestador
externo », none of four; with « uma entidade externa » and the sentence on
n.º 8, none of four (no « esterna » either), and three of those four stated
n.º 8.

**Guard.** `apps/ai-service/test/pt-prompts-name-the-rjc-roles.test.ts`:
each quote of the rule is found in its own article of the archived DL, the
sentence on n.º 8 is the decree's in the singular, what the rule takes from
the Regulamento is found in its arts. 14.º and 15.º, the representative is
art. 42.º's and art. 32.º mentions a notification once, the rule never
writes « terceir… », no function deferred to 2028 is listed, and every
Portuguese document type receives the rule. Seven mutations, each restored
to its md5, each failing: a word of the officer's condition changed, the
activation limit dropped, the rule left out of the output rules, the annual
report added to the officer's functions, the sentence on art. 42.º dropped,
« uma entidade externa » turned back into « uma entidade terceira », the
sentence on n.º 8 dropped.

## Defect: the QNRCS prompts forbade any reference to a European directive above a legal frame that names Directive (EU) 2022/2555 (fixed 2026-11-27)

<!-- meta: theme=documents; type=surface-inconsistency; date=2026-11-27; surfaces=prompt,test; guard=apps/ai-service/test/native-prompts-oversight-and-directive-grounding.test.ts -->

- **Why:** found while fixing the same sentence in the Belgian prompts
  (`belgium.md`, same date), where a Dutch policy wrote the ban as a fact
  above a section 2 that names the directive. The QNRCS framing said « Não
  introduzas referências a diretivas europeias ou a outras fontes
  supranacionais » and its citation rule « Não cites fontes europeias ou
  supranacionais », while the legal frame the code writes in place of
  `{{QUADRO_LEGALE}}` says the decree-law approves the RJC « transpondo a
  Diretiva (UE) 2022/2555 ». No Portuguese document of this month's
  campaigns wrote the ban as a fact.

**What changed in the product.** « Não fundamentes nenhum requisito numa
diretiva europeia nem noutra fonte supranacional » and « Nunca cites uma
fonte europeia ou supranacional como fundamento de um requisito », in
`apps/ai-service/src/lib/native-doc-prompts.ts`.

**Measured.** Mistral Large 4, the golden set's two Portuguese cases, 3
draws each, 2026-11-27: no document writes the ban, before the change or
after it, and each names the directive once, in its legal frame.

**The guard.** `apps/ai-service/test/native-prompts-oversight-and-directive-grounding.test.ts`
(new): for every native framework whose legal frame names the directive, no
prompt forbids naming one, and the policy's and the incident plan's carry
the grounding rule. Mutations: each of the two Portuguese lines put back
fails the test.

**Delivered documents.** None carries the ban.


