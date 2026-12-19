# Spain — legal sources (verified)

## Real Decreto 311/2022 — Esquema Nacional de Seguridad (ENS)

<!-- meta: theme=framework; type=reference; date=2026-07-25; surfaces=data,docs; guard=none -->

- **Official citation:** Real Decreto 311/2022, de 3 de mayo, por el que se
  regula el Esquema Nacional de Seguridad — BOE-A-2022-7191.
- **Official URL (consolidated):** https://www.boe.es/buscar/act.php?id=BOE-A-2022-7191
- **Retrieved + read:** 2026-07-25 (consolidated BOE text read directly —
  Anexo II «Medidas de seguridad» and its applicability table, Anexo II
  2.4; until 2026-11-16 this line said « Anexo III », which is the
  audit annex).

> Scope note: the ENS is the Spanish public-sector security framework, in force
> and self-standing. It is **not** the NIS2 transposition — the Spanish
> transposition (anteproyecto de Ley de Coordinación y Gobernanza de la
> Ciberseguridad, LCGC) was still pending at the retrieval date. Reglyze uses
> the ENS as the ES native framework; that choice is unaffected, but customer
> copy must not present the ENS as "the NIS2 transposition".

### Verified facts — supply chain / external resources (`op.ext`)

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Supply-chain protection applies **only at category ALTA** | Anexo II 2.4 (table) + Anexo II §4.4.3 «Aplicación de la medida» | "Categoría BÁSICA: no aplica. — Categoría MEDIA: no aplica. — Categoría ALTA: op.ext.3." | ✅ |
| What `op.ext.3` actually requires | `op.ext.3.1`–`.3` | "Se analizará el impacto que puede tener sobre el sistema un incidente accidental o deliberado que tenga su origen en la cadena de suministro" / "Se estimará el riesgo sobre el sistema" / "Se tomarán medidas de contención" | ✅ |
| Continuity must account for critical external providers | `op.ext.3.r1.1`–`.r1.2` | "El plan de continuidad de la organización deberá tener en cuenta la dependencia de proveedores externos críticos" ; "Se deberán realizar pruebas o ejercicios de continuidad, incluyendo escenarios en los que falla un proveedor" | ✅ |
| **SBOM required** (reinforcement R3) | `op.ext.3.r3.1` | "Se mantendrá actualizado un registro formal que contenga los detalles y las relaciones de la cadena de suministro de los diversos componentes utilizados en la construcción de programas informáticos… Esta lista será proporcionada por el proveedor" | ✅ |
| **The nature of the information exchanged MUST be documented, per interconnection** — applies from category MEDIA | `op.ext.4.2` | "Para cada interconexión se documentará explícitamente: las características de la interfaz, los requisitos de seguridad y protección de datos y **la naturaleza de la información intercambiada**." | ✅ |
| Contracting + SLA and daily management of external resources apply from MEDIA | Anexo II 2.4 (table) | `op.ext.1` "Contratación y acuerdos de nivel de servicio", `op.ext.2` "Gestión diaria" — n.a. at BÁSICA, "aplica" at MEDIA and ALTA | ✅ |

### Why this matters to the product

`op.ext.4.2` is the ES anchor for the supplier `dataShared` field: Spain requires
the **nature of the information exchanged** to be documented explicitly, for each
interconnection, from category MEDIA up. Our previous internal reading ("ES: no
explicit requirement") was an artefact of indexing the ENS at title level only —
it is wrong.

Note the split: in Spain the data-exposure duty sits under **interconnection**
(`op.ext.4`), not under **supply chain** (`op.ext.3`). A crosswalk that only maps
`nis2.21.2.d` → `op.ext.3` will miss it.

### Corrections to internal data (official source wins)

`packages/regulatory-data/src/nis2-mappings/frameworks/ens.yaml` carries the 91
ENS measures as **titles only** (median 29 characters of text, 97 % stubs). No
requirement text, no per-category applicability, no reinforcements. Consequences:

1. ❌ We cannot tell an ES customer *what* `op.ext.3` demands, nor that it is
   **ALTA-only** — an SME on BÁSICA/MEDIA would be shown an obligation that does
   not apply to it.
2. ❌ `op.ext.4.2` (nature of information exchanged) is invisible to the
   crosswalk, so the ES supply-chain surface looks emptier than it is.
3. ❌ The R1/R2/R3 reinforcements (continuity, online flow protection, SBOM) are
   absent entirely.

→ Follow-up: enrich `ens.yaml` with requirement text + per-category
applicability (BÁSICA/MEDIA/ALTA) + reinforcements, at least for the `op.ext`
family, before any ES commercial claim.

### Still to pin (next `verify-legal-source` pass)

- The Spanish **NIS2 transposition** itself (LCGC) once published in the BOE —
  entry into force, competent authority, registration mechanism, and whether it
  layers supply-chain duties on top of the ENS.
- Whether `mp.sw.1.r5` (referenced by `op.ext.3.r3.1`) adds SBOM detail we
  should mirror.

## ⚠️ Ámbito de aplicación — the ENS does NOT apply to a private SME by default

<!-- meta: theme=scoping; type=scope-error; date=2026-07-25; surfaces=ui,data; guard=apps/web/test/ens-scope-notice.test.ts -->

- **Source read:** consolidated BOE text, art. 2 «Ámbito de aplicación».
- **Retrieved + read:** 2026-07-25.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Applies to the **whole public sector** | art. 2.1 | "El presente real decreto es de aplicación a todo el sector público, en los términos en que este se define por el artículo 2 de la Ley 40/2015…" | ✅ |
| Applies to classified-information systems | art. 2.2 | "…será de aplicación a los sistemas que tratan información clasificada…" | ✅ |
| **Private entities ONLY as public-sector contractors** | art. 2.3 | "Este real decreto también se aplica a los sistemas de información de las entidades del sector privado… **cuando, de acuerdo con la normativa aplicable y en virtud de una relación contractual, presten servicios o provean soluciones a las entidades del sector público** para el ejercicio por estas de sus competencias y potestades administrativas." | ✅ |
| Public contracts must carry ENS-conformity requirements | art. 2.3 al. 3 | "Los pliegos… contemplarán todos aquellos requisitos necesarios para asegurar la conformidad con el ENS… tales como la presentación de las correspondientes Declaraciones o Certificaciones de Conformidad con el ENS." | ✅ |

### Why this is a product risk, not a footnote

Spain has **no NIS 2 transposition in force** (the LCGC is still in parliamentary
proceedings as of the 2026-07-25 check — no BOE publication found). Reglyze
nonetheless routes every ES org to the ENS dashboard variant and the ENS native
assessment tree.

For a Spanish **private SME with no public contract**, that means being assessed
against a scheme that, by its own art. 2, does not apply to it — while the law
that WILL apply to it does not exist yet. Asserting ENS obligations to that
customer would be a false positive of the worst kind: an obligation invented for
someone who does not bear it.

The ENS remains the right frame for a Spanish **public-sector entity** or a
**supplier to one** — and for the latter it is commercially sharp, since public
tender documents must require an ENS conformity declaration or certification.

### Follow-up required

1. The ES surface must know whether the org is in the ENS scope (public sector,
   or contractor to the public sector) and say so honestly when it is not.
2. ES copy must never present the ENS as "the Spanish NIS 2 transposition".
3. Track the LCGC to BOE publication — that is the text that will actually bind
   private Spanish entities.


## Categoría del sistema y régimen de conformidad — lectura 2026-10-15

<!-- meta: theme=framework; type=reference; date=2026-10-15; surfaces=ui,marketing; guard=apps/web/test/es-diagnostic.test.ts -->

- **Source read:** consolidated BOE text of RD 311/2022, BOE-A-2022-7191,
  https://www.boe.es/buscar/act.php?id=BOE-A-2022-7191
- **Retrieved + read:** 2026-10-15 (art. 38.1, art. 40.2 and ANEXO I §§2-4;
  art. 2 was already read on 2026-07-25, see the section above).
- **Why now:** the ES diagnostic widget states a system's category and the
  conformity route that follows from it. Those are legal claims on a public
  marketing surface, and the ES page that already published them had never been
  checked against the source.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The five security dimensions | ANEXO I §2 «Dimensiones de la seguridad» | "Confidencialidad [C]", "Integridad [I]", "Trazabilidad [T]", "Autenticidad [A]", "Disponibilidad [D]" | ✅ |
| A dimension takes one of three levels, by the harm an incident would cause | ANEXO I §3 | nivel BAJO = "perjuicio limitado"; nivel MEDIO = "perjuicio grave"; nivel ALTO = "perjuicio muy grave". A dimension that is not affected takes no level. | ✅ |
| The category is the HIGHEST level any dimension reaches | ANEXO I §4 | "será de categoría ALTA si alguna de sus dimensiones de seguridad alcanza el nivel de seguridad ALTO" ; MEDIA "si alguna … alcanza el nivel de seguridad MEDIO" and none higher ; BÁSICA "si alguna … alcanza el nivel BAJO" and none higher | ✅ |
| Categorising the system does not change the levels of the other dimensions | ANEXO I §4.2 | the category is set by the driving dimension; the others keep their own level | ✅ |
| The category comes from the impact assessment, per ANEXO I | art. 40.2 | "valoración del impacto que tendría un incidente que afectase a la seguridad de la información o de los servicios" | ✅ |
| MEDIA and ALTA need a certification audit; BÁSICA only a self-assessment | art. 38.1 | "los sistemas de categoría MEDIA o ALTA precisarán de una auditoría para la certificación de su conformidad" ; "los sistemas de categoría BÁSICA solo requerirán de una autoevaluación para su declaración de la conformidad" | ✅ |

### What is deliberately NOT asserted

- **No audit periodicity.** art. 31 carries one, and the fetch of 2026-10-15
  returned it as a paraphrase ("at least every two years") rather than verbatim
  text. It is therefore absent from the widget copy, and
  `apps/web/test/es-diagnostic.test.ts` fails if a period appears there. Read
  art. 31 properly before any surface states it.
- **No size threshold.** The ENS has none: art. 2 keys scope to who you are,
  and the measures follow the levels of each system's dimensions and, for some
  of them, its category (ANEXO II 2.1 e) and 2.5 a); the category itself is
  ANEXO I §4; corrected 2026-11-16, see the last section). The ES widget is
  the only market questionnaire that asks neither headcount nor turnover, and a
  test pins that absence — importing the NIS2 widgets' size questions would
  invent a threshold the scheme does not have.
- **No NIS2 transposition.** Unchanged since the 2026-07-25 reading: the LCGC
  was in tramitación with no BOE publication. The out-of-scope verdict dates
  that statement to the day it was checked rather than predicting an entry into
  force.

### Where these facts are now published

`apps/web/src/components/diagnostic/es-config.ts` — the ES diagnostic widget on
/es/diagnostico. The page had explained a diagnostic it did not contain since it
shipped, and its button sent the visitor to /es/registro, whose own button sent
them back. 

## Legal-frame corpus of the generated documents (delivered 2026-08-25)

<!-- meta: theme=documents; type=delivery; date=2026-08-25; surfaces=data,prompt; guard=packages/regulatory-data/test/legal-frames.test.ts -->

Extension of the "validated skeleton" (see docs/legal-sources/italy.md, entry of
2026-08-25): the « Marco Legal y Normativo » section of the documents generated for this country is
composed by `packages/regulatory-data/src/doc-corpus/legal-frames.ts` from
the verified facts of THIS index and inserted verbatim by ai-service (placeholder
`{{QUADRO_LEGALE}}`). Content of the block: ENS only: RD 311/2022, ámbito art. 2, categories BÁSICA/MEDIA/ALTA; NIS2 transposition explicitly « pendiente » in the block, no NIS2 fact asserted. Rule: any fact absent from
this index is ABSENT from the block; enriching means verifying here first.

## The LCGC is an anteproyecto, the Cortes are dissolved, and Spain is before the Court of Justice (read 2026-10-28)

<!-- meta: theme=statute; type=reference; date=2026-10-28; surfaces=data,marketing,ui,prompt; guard=packages/regulatory-data/test/nis2-transposition-status.test.ts -->

- **Sources read, all on 2026-10-28 (page text extracted directly):**
  - La Moncloa, Referencia del Consejo de Ministros, 14 January 2025:
    https://www.lamoncloa.gob.es/consejodeministros/referencias/Paginas/2025/20250114-referencia-rueda-de-prensa-ministros.aspx
  - La Moncloa, Referencia del Consejo de Ministros, 17 March 2026 (Interior,
    Proyecto de Ley de Protección y Resiliencia de las Entidades Críticas):
    https://www.lamoncloa.gob.es/consejodeministros/referencias/Paginas/2026/20260317-referencia-rueda-de-prensa-ministros.aspx
  - BOE-A-2026-20742, Real Decreto 806/2026, «BOE» núm. 248, de 6 de octubre
    de 2026: https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-20742
  - Real Decreto-ley 12/2018, consolidated text ("Última actualización
    publicada el 30/03/2022"), art. 11:
    https://www.boe.es/buscar/act.php?id=BOE-A-2018-12257
  - Government answer to written question 184/28254 (Congreso, 17/09/2025):
    https://www.congreso.es/entradap/l15p/e8/e_0085940_n_000.pdf
  - European Commission referral of 2026-07-08 (see `eu.md`).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| First-round approval of the anteproyecto | Moncloa, 14/01/2025 | "El Consejo de Ministros ha aprobado el anteproyecto de Ley de Coordinación y Gobernanza de la Ciberseguridad a propuesta conjunta de los ministerios del Interior, de Defensa y para la Transformación Digital y de la Función Pública." | ✅ |
| A second round was still to come, after the reports | Moncloa, 14/01/2025 | "dar trámite administrativo de urgencia al anteproyecto, para que pueda ser aprobado por el Gobierno, en segunda vuelta, cuanto antes y dar de inmediato paso a su debate parlamentario" ; "junto al preceptivo dictamen del Consejo de Estado" | ✅ |
| It transposes NIS 2 | Moncloa, 14/01/2025 | "la futura ley incorporará al ordenamiento jurídico español la Directiva (UE) 2022/2555" | ✅ |
| Still with the Ministry of the Interior in March 2026 | Moncloa, 17/03/2026 | "la Ley de Coordinación y Gobernanza de la Ciberseguridad que tramita el Ministerio del Interior y cuyo anteproyecto fue aprobado por el Consejo de Ministros en enero" | ✅ ("en enero" = January 2025: no other approval was found) |
| The bill's authorities: a Centro Nacional de Ciberseguridad and three control authorities | Moncloa, 14/01/2025 | "crea el Centro Nacional de Ciberseguridad, órgano de contacto único con la Unión Europea adscrito a la Secretaría General de Presidencia del Gobierno" ; "autoridades de control encargadas de las funciones de supervisión y ejecución: el Ministerio del Interior, a través de la Oficina de Coordinación de Ciberseguridad de la Secretaría de Estado de Seguridad, el Ministerio de Defensa, a través del Centro Criptológico Nacional, y el Ministerio para la Transformación Digital y de la Función Pública, a través de la Secretaría de Estado de Telecomunicaciones e Infraestructuras Digitales y de Digitalización e Inteligencia Artificial" | ✅ |
| The Cortes are dissolved | RD 806/2026, art. 1 | "Quedan disueltos el Congreso de los Diputados y el Senado elegidos el día 23 de julio de 2023." | ✅ |
| Election date | RD 806/2026, art. 2 | "Se convocan elecciones a ambas Cámaras, que se celebrarán el domingo 29 de noviembre de 2026." | ✅ |
| The new chambers meet on 23 December | RD 806/2026, art. 5 | "las Cámaras resultantes se reunirán, en sesiones constitutivas, el día 23 de diciembre, a las diez horas" | ✅ |
| In force on publication, 6 October 2026 | RD 806/2026, disposición final única | "El presente real decreto entrará en vigor el mismo día de su publicación en el «Boletín Oficial del Estado»." | ✅ |
| The 2018 NIS law names INCIBE-CERT as the reference CSIRT for private entities | RDL 12/2018, art. 11 | INCIBE-CERT serves the operators "no incluidas en el ámbito subjetivo de aplicación" of Ley 40/2015, and the citizens and private-law entities | ✅ |

A search of congreso.es found no proyecto de ley for the LCGC, and none of the
Council's referencias read mentions a second-round approval. Neither absence is
asserted anywhere: the product says only what the 17 March 2026 referencia says.

The tracker row must be re-verified once the new chambers have met
(`nis2-transposition-status.test.ts` fails after 2026-12-23 until it is).

## Defect: a "partial transposition via Real Decreto-ley" and a bill "en tramitación parlamentaria" (found 2026-10-28)

<!-- meta: theme=statute; type=status-error; date=2026-10-28; surfaces=data,ui,prompt,marketing; guard=packages/regulatory-data/test/country-configs-transposition-references.test.ts -->

`TRANSPOSITION_REFERENCES_ES` (read by the national-requirements panel, the
public compliance page, the training and incidents pages, and the tabletop
prompt of ai-service) told customers:

- "Partial transposition in force via Real Decreto-ley (reported by consistent
  secondary sources; primary BOE identity pending verification by the weekly
  regulatory watch)", in five languages. No such act was found in the BOE, and
  the weekly watch is an AI sweep of a few official pages: it never verifies a
  gazette identity. A fact flagged "pending verification" sat in a
  customer-facing list for months.
- `lawCitation`: "en tramitación parlamentaria; entrada en vigor estimada en
  2026". The text never left the ministry as far as any official source shows,
  and an entry into force in 2026 is now impossible with the Cortes dissolved.

Both are replaced by the facts of the section above. The guard rejects the
Real Decreto-ley claim, "tramitación parlamentaria" and any estimated entry
into force in the ES entry.

> ⚠️ **Corrected on 2026-11-14, see "What applies in Spain today" (last
> section).** The same claim, with a number, had survived in the ENS
> dashboard's dictionary in 22 languages: "transposición parcial por RDL
> 7/2025". RDL 7/2025 is a decree-law on the electricity system, repealed by
> the Congress in July 2025.

## Defect: the Spain page said the directive already binds Spanish companies, and called Spain the slowest (found 2026-10-28)

<!-- meta: theme=statute; type=law-misread,fabrication; date=2026-10-28; surfaces=marketing; guard=apps/web/test/country-spain-fiche.test.ts -->

`/eu/spain` said "Spanish organizations are still subject to the EU directive's
principles — courts may apply direct effect", "Spanish organisations remain
subject to the directive's principles" and, in an FAQ, "the directive's
principles already apply". An untransposed directive creates no obligations for
a private company by itself; the page's own enforcement note already said that
direct effect runs against the State and that enforcement against private
entities awaits the Spanish law. The page now says the 2018 NIS law (Real
Decreto-ley 12/2018) is the regime in force.

It also said "Spain has the slowest NIS2 transposition among major EU
economies", with no source; France, a major economy, is at the same stage and
was referred to the Court on the same day. Replaced by the referral itself.

## INCIBE presented as Spain's NIS 2 competent authority (corrected 2026-10-28)

<!-- meta: theme=statute; type=law-misread,fabrication; date=2026-10-28; surfaces=marketing,ui; guard=apps/web/test/country-spain-fiche.test.ts -->

The bill's official summary (section above) creates a Centro Nacional de
Ciberseguridad and three control authorities: the Interior ministry through
the OCC, Defence through the CCN, and Digital Transformation "a través de la
Secretaría de Estado de Telecomunicaciones e Infraestructuras Digitales y de
Digitalización e Inteligencia Artificial", that is, through its two
secretariats of state, SETID and SEDIA. It does not name INCIBE, and the
Government's answer to written question 184/28254 lists the same three control
authorities. INCIBE-CERT is the reference CSIRT for private entities under the
2018 NIS law (RDL 12/2018, art. 11).

The product still names INCIBE as the competent authority on several surfaces:
the `/eu/spain` page ("INCIBE will be the primary competent authority", the
Competent Authority card, the meta description), `SPAIN_ES.authority` in the
national landing content, `primaryAuthorityName` in the country-config helpers,
and the ES diagnostic. Correcting one of them alone would make the surfaces
disagree (ADR 0041), so the correction is scheduled as one change across all of
them.

**Corrected on 2026-10-28, on every surface at once:**
- `/eu/spain` (`apps/web/src/lib/countries-seo.ts`): the Competent Authority
  card now names the three ministries (OCC, CCN, SETID, SEDIA) and links the
  Moncloa reference; the overview, a key fact and the FAQ say what the bill
  says and that INCIBE-CERT is the reference CSIRT for private entities.
- The `es` fiche (`apps/web/src/lib/countries/spain.ts`): `authority` and the
  registration note, same content in Spanish.
- Removed as unsourced: "INCIBE has published an extensive FAQ and
  preparatory guidance", "INCIBE's guidance helps Spanish organisations
  self-assess", "the draft aligns closely with the directive minimum, with
  some additions for critical infrastructure", and the claim that every
  Annex I energy or water operator is an essential entity (only above the
  medium-enterprise ceilings).
- The `primaryAuthorityName` helper and the ES diagnostic, listed above, do not
  name INCIBE as an authority (checked across line wraps); the incident
  configuration names INCIBE-CERT as the CSIRT, which is right.

## What applies in Spain today: incident deadlines and fines (read 2026-11-14)

<!-- meta: theme=incident,sanctions,statute; type=deadline-model,fabrication,overclaim,status-error,law-misread; date=2026-11-14; surfaces=data,ui,marketing,i18n,docs; guard=apps/web/test/es-what-the-law-says.test.ts,apps/web/test/country-fiches-hold-their-dates.test.ts -->

The `es` fiche was past its re-reading date (29 September 2026). It was read
again on 2026-11-14 against the consolidated texts, and every source it cites
was opened again that day. Spain has still not transposed the directive: the
Council of Ministers' references of 27 October, 3 and 10 November 2026 carry no
item on the LCGC, and the BOE summaries from 27 October to 14 November 2026
(seventeen issues; the BOE's API has none for the two Sundays) carry no act on
it. What applies today is the 2018 NIS regime and the ENS.

- **Sources read, all on 2026-11-14 (page text extracted directly):**
  - Real Decreto-ley 12/2018, consolidated ("Última actualización, publicada el
    30/03/2022"): https://www.boe.es/buscar/act.php?id=BOE-A-2018-12257
  - Real Decreto 43/2021, consolidated ("Última actualización, publicada el
    28/01/2021", its publication day):
    https://www.boe.es/buscar/act.php?id=BOE-A-2021-1192
  - Real Decreto 311/2022 (ENS), consolidated ("Última actualización, publicada
    el 06/11/2024"): https://www.boe.es/buscar/act.php?id=BOE-A-2022-7191
  - Real Decreto-ley 7/2025, consolidated:
    https://www.boe.es/buscar/act.php?id=BOE-A-2025-12857, and the act of its
    repeal: https://www.boe.es/buscar/doc.php?id=BOE-A-2025-15313
  - La Moncloa, references of the Council of Ministers of 14 January 2025,
    17 March 2026, 27 October, 3 and 10 November 2026.
  - Real Decreto 806/2026: https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-20742
  - Real Decreto 421/2004, which regulates the CCN, consolidated ("Última
    actualización, publicada el 19/03/2004", its publication day):
    https://www.boe.es/buscar/act.php?id=BOE-A-2004-5051
  - Ley 11/2002, reguladora del Centro Nacional de Inteligencia, consolidated
    ("Última actualización publicada el 15/06/2021"):
    https://www.boe.es/buscar/act.php?id=BOE-A-2002-8628
  - Directive (EU) 2022/2555, Spanish version (`docs/research/eur-lex/nis2-es.txt`).
  - INCIBE-CERT: https://www.incibe-cert.es/ answers with a 301 redirect to
    https://www.incibe.es/incibe-cert. CCN-CERT, https://www.ccn-cert.cni.es/,
    served a browser test to curl and to a headless browser on 2026-11-14,
    and its page to a headed one.

### The incident regime in force

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Operators of essential services notify the competent authority through the reference CSIRT | RDL 12/2018, art. 19.1 | "Los operadores de servicios esenciales notificarán a la autoridad competente, a través del CSIRT de referencia, los incidentes que puedan tener efectos perturbadores significativos en dichos servicios." | ✅ |
| So do digital service providers | RDL 12/2018, art. 19.2 | "Así mismo, los proveedores de servicios digitales notificarán a la autoridad competente, a través del CSIRT de referencia, los incidentes que tengan efectos perturbadores significativos en dichos servicios." | ✅ |
| The reference CSIRT: CCN-CERT for the public sector, INCIBE-CERT for the others | RDL 12/2018, art. 11.1.a) | "1.º El CCN-CERT, del Centro Criptológico Nacional, al que corresponde la comunidad de referencia constituida por las entidades del ámbito subjetivo de aplicación de la Ley 40/2015, de 1 de octubre." ; "2.º El INCIBE-CERT, del Instituto Nacional de Ciberseguridad de España, al que corresponde la comunidad de referencia constituida por aquellas entidades no incluidas en el ámbito subjetivo de aplicación de la Ley 40/2015, de 1 de octubre." | ✅ |
| Which incidents: critical, very high or high impact | RD 43/2021, art. 9.1 | "considerándose a tal efecto los incidentes con un nivel de impacto crítico, muy alto o alto" | ✅ |
| The deadlines are those of the annex | RD 43/2021, art. 10.3 | "Los umbrales temporales exigidos para dichas notificaciones serán los recogidos en el anexo de este real decreto." | ✅ |
| Digital service providers, unless EU implementing acts say otherwise | RD 43/2021, art. 10.5 | "Lo establecido en los apartados anteriores será de aplicación a los proveedores de servicios digitales en tanto que no se regule de modo diferente en los actos de ejecución previstos en el artículo 16.9 de la Directiva (UE) 2016/1148" | ✅ |
| How the windows count | RD 43/2021, anexo, apartado 6 | "Los tiempos reflejados en la tabla 3 para la «notificación intermedia» y la «notificación final» tienen como referencia el momento de remisión de la «notificación inicial». La «notificación inicial» tiene como referencia de tiempo el momento de tener conocimiento del incidente." | ✅ |
| Public-sector entities notify the CCN | RD 311/2022, art. 33.2 | "las entidades del sector público notificarán al CCN aquellos incidentes que tengan un impacto significativo en la seguridad de los sistemas de información concernidos, de acuerdo con la correspondiente Instrucción Técnica de Seguridad" | ✅ |
| The CCN organises the response around CCN-CERT | RD 311/2022, art. 33.1 | "El CCN articulará la respuesta a los incidentes de seguridad en torno a la estructura denominada CCN-CERT" | ✅ |
| Private-sector organisations that serve public entities notify INCIBE-CERT of every incident that affects them, and INCIBE-CERT informs CCN-CERT | RD 311/2022, art. 33.7 | "Las organizaciones del sector privado que presten servicios a las entidades públicas notificarán al INCIBE-CERT, ... los incidentes que les afecten a través de su equipo de respuesta a incidentes de seguridad informática, quien, ... lo pondrá inmediatamente en conocimiento del CCN-CERT." | ✅ |
| Measure op.exp.7 asks for the process, not for a recipient | RD 311/2022, anexo II, op.exp.7.1 | "Se dispondrá de un proceso integral para hacer frente a los incidentes que puedan tener un impacto en la seguridad del sistema, que incluya el informe de eventos de seguridad y debilidades, detallando los criterios de clasificación y el escalado de la notificación." | ✅ |
| Its reinforcement R1 (categories MEDIA and ALTA) names CCN-CERT only | RD 311/2022, anexo II, op.exp.7.r1.1 | "Se dispondrá de soluciones de ventanilla única para la notificación de incidentes al CCN-CERT" | ✅ |

Tabla 3 of the annex of RD 43/2021 ("Ventana temporal de reporte"), as printed:

| Nivel de peligrosidad o impacto | Notificación inicial | Notificación intermedia | Notificación final |
|---|---|---|---|
| CRÍTICO | Inmediata | 24/48 horas | 20 días |
| MUY ALTO | Inmediata | 72 horas | 40 días |
| ALTO | Inmediata | – | – |
| MEDIO | – | – | – |
| BAJO | – | – | – |

The bill's official summary sets no deadline: its section on the LCGC says the
entities "están obligadas a notificar los incidentes significativos" and
contains no "horas". The directive's three deadlines (art. 23.4 a, b and d:
"en el plazo de veinticuatro horas desde que se haya tenido constancia del
incidente significativo, una alerta temprana" ; 72 hours for the notification ;
"un informe final, a más tardar un mes después de presentar la notificación del
incidente") bind no Spanish entity until the act transposing them is in force.

### The fines in force

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Who answers | RDL 12/2018, art. 35 | "Serán responsables los operadores de servicios esenciales y los proveedores de servicios digitales comprendidos en el ámbito de aplicación de este real decreto-ley." | ✅ |
| The amounts | RDL 12/2018, art. 37.1 | "a) Por la comisión de infracciones muy graves, multa de 500.001 hasta 1.000.000 euros. b) Por la comisión de infracciones graves, multa de 100.001 hasta 500.000 euros. c) Por la comisión de infracciones leves, amonestación o multa hasta 100.000 euros." | ✅ |
| For public administrations, a resolution ordering corrective measures | RDL 12/2018, art. 40.1 | "el órgano sancionador dictará una resolución estableciendo las medidas que procede adoptar para que cesen o se corrijan los efectos de la infracción" | ✅ |

The directive's figures are not a Spanish fine. Art. 34.4 requires "multas
administrativas de un máximo de, al menos, 10 000 000 EUR o de un máximo de, al
menos, el 2 % del volumen de negocios anual total a nivel mundial ... optándose
por la de mayor cuantía", and art. 34.5 the same with 7 000 000 EUR and 1,4 %:
the floor of the national maximum the Spanish act will set. The bill's official
summary of 14 January 2025 gives no amount: its section on the LCGC contains
neither "multa" nor "sanci".

### The other facts the fiche now states

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The ENS binds the whole public sector and its contracted private suppliers | RD 311/2022, art. 2.1 and 2.3 | "El presente real decreto es de aplicación a todo el sector público" ; "Este real decreto también se aplica a los sistemas de información de las entidades del sector privado, ... cuando, de acuerdo con la normativa aplicable y en virtud de una relación contractual, presten servicios o provean soluciones a las entidades del sector público" | ✅ |
| In force on 5 May 2022, the day after its publication | RD 311/2022, disposición final tercera; BOE record | "Este real decreto entrará en vigor el día siguiente al de su publicación en el «Boletín Oficial del Estado»." ; "«BOE» núm. 106, de 04/05/2022" ; "Entrada en vigor: 05/05/2022" | ✅ |
| The CCN-STIC guides, 800 series | RD 311/2022, disposición adicional segunda | "el CCN, en el ejercicio de sus competencias, elaborará y difundirá las correspondientes guías de seguridad de las tecnologías de la información y la comunicación (guías CCN-STIC), particularmente de la serie 800" | ✅ |
| The bill's high-criticality sectors | Moncloa, 14/01/2025 | "sectores considerados de alta criticidad para el normal funcionamiento de la vida social y económica del país, como la energía, el transporte, banca y mercados financieros, sector sanitario, agua, infraestructuras digitales y servicios tecnológicos, entidades de la administración pública e industria nuclear" | ✅ |
| All the bill's summary says of essential entities | Moncloa, 14/01/2025 | "En las entidades esenciales (las más relevantes en función de su tamaño) el responsable de la seguridad de la información deberá obtener la condición de personal acreditado." | ✅ |
| Essential and important entities, in the directive | Directive, art. 3.1 a) and 3.2 | "entidades de alguno de los tipos mencionados en el anexo I que superen los límites máximos previstos en el artículo 2, apartado 1, del anexo de la Recomendación 2003/361/CE para las medianas empresas" ; "se considerarán entidades importantes todas las entidades de uno de los tipos mencionados en los anexos I o II que no puedan considerarse entidades esenciales con arreglo al apartado 1" | ✅ |
| Supervision of important entities, after the fact | Directive, art. 33.1 | "Cuando dispongan de pruebas, indicios o información de que una entidad importante presuntamente no cumple la presente Directiva ... a través de medidas de supervisión a posteriori" | ✅ |

### What the texts make of the CCN: "autoridad técnica" is a description, not a title

The product calls the CCN "la autoridad técnica" on the /es pages, the Spanish
landing, the `foundations-ens` course, `ens.yaml` and
`transposition-references.ts`. None of RD 311/2022, RDL 12/2018, RD 43/2021,
RD 421/2004 or Ley 11/2002 uses these words. What the texts give the CCN:

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Its director is the authority for the security of the Administration's systems that use cipher | RD 421/2004, art. 1 | "es la autoridad responsable de coordinar la acción de los diferentes organismos de la Administración que utilicen medios o procedimientos de cifra, garantizar la seguridad de las tecnologías de la información en ese ámbito" | ✅ |
| and the certification authority | RD 421/2004, art. 1 | "el Director del CCN es la autoridad de certificación de la seguridad de las tecnologías de la información y autoridad de certificación criptológica" | ✅ |
| It issues the standards and guides of the Administration's systems | RD 421/2004, art. 2.2 a) | "Elaborar y difundir normas, instrucciones, guías y recomendaciones para garantizar la seguridad de los sistemas de las tecnologías de la información y las comunicaciones de la Administración." | ✅ |
| Its director directs it as director of the CNI | Ley 11/2002, art. 9.2 f) | "Desempeñar las funciones de Autoridad Nacional de Inteligencia y Contrainteligencia y la dirección del Centro Criptológico Nacional." | ✅ |
| For public-sector operators and providers, the competent authority acts through the CCN | RDL 12/2018, art. 9.1 c) | "el Ministerio de Defensa, a través del Centro Criptológico Nacional" | ✅ |
| The reference CSIRTs are a separate list from the competent authorities | RDL 12/2018, arts. 9.1 and 11.1 | "Son autoridades competentes en materia de seguridad de las redes y sistemas de información las siguientes:" ; "Son equipos de respuesta a incidentes de seguridad informática (CSIRT) de referencia en materia de seguridad de las redes y sistemas de información, los siguientes:" | ✅ |
| Each entity sets its own controls of ENS compliance | RD 311/2022, art. 37 | "establecerán sus mecanismos de control para garantizar de forma real y efectiva el cumplimiento del ENS" | ✅ |
| Conformity is certified by audit, or declared after a self-assessment | RD 311/2022, art. 38.1 | "los sistemas de categoría MEDIA o ALTA precisarán de una auditoría para la certificación de su conformidad" ; "los sistemas de categoría BÁSICA solo requerirán de una autoevaluación para su declaración de la conformidad" | ✅ |
| The CCN may request the audit reports | RD 311/2022, art. 31.7 | "Los informes de auditoría podrán ser requeridos por los responsables de cada organización, con competencias sobre seguridad de las tecnologías de la información, y por el CCN." | ✅ |

**Verdict (2026-11-14).** "Autoridad técnica en materia de ciberseguridad del
sector público" describes what RD 421/2004 arts. 1 and 2 and RD 311/2022 (art.
30.3, art. 33.1, disposición adicional segunda) give the CCN, and the surfaces
keep it in that sense. It is not a statutory title, and no text has the CCN
supervise an entity's ENS conformity: each entity sets its own controls (art.
37) and conformity goes through audit or self-assessment (art. 38). A surface
may describe the CCN as issuing the CCN-STIC guides and organising incident
response around CCN-CERT; it may not say the CCN "oversees" or "supervises"
the ENS compliance of a company.

### Defects found in the product (main at 21cccf77)

1. **The fiche gave the directive's deadlines as Spain's** (deadline-model).
   With no `incident.summary`, the page printed "Notificación de incidentes:
   24 h (alerta temprana) / 72 h (notificación) / 1 mes (informe final), a
   INCIBE-CERT (CSIRT de referencia del sector privado; CCN-CERT para el
   sector público). Plazos 24h/72h/1 mes según la directiva NIS2, que la LCGC
   transpondrá; hasta entonces, la notificación de incidentes del ENS se
   dirige al CSIRT competente..". The deadlines in force are those of Tabla 3.
2. **The fiche gave the directive's floor as Spain's fines** (fabrication,
   overclaim). The card printed "entidad esencial: hasta 10 millones de euros
   o el 2 % del volumen de negocios mundial" and "entidad importante: hasta 7
   millones de euros o el 1,4 % ...", and the FAQ "El anteproyecto LCGC prevé,
   conforme a la directiva NIS2, hasta 10 millones de euros o el 2% ...". No
   source gives the bill's amounts, and the fines in force (RDL 12/2018, art.
   37) were mentioned nowhere.
3. **The ENS dashboard did the same, in 22 languages** (fabrication,
   status-error). Every Spanish organisation's dashboard read "Importes
   provisionales, a confirmar con la transposición (anteproyecto LCGC)",
   "Hasta 10 M EUR o 2 % ... Importes a confirmar con la transposición
   (anteproyecto LCGC)", and a legal basis naming a "transposición parcial por
   RDL 7/2025". RDL 7/2025 is "Real Decreto-ley 7/2025, de 24 de junio, por el
   que se aprueban medidas urgentes para el refuerzo del sistema eléctrico"
   (BOE-A-2025-12857). The directives its text cites are 2015/652, 2018/2001,
   2019/944 and 2023/2413; it never cites 2022/2555 and never mentions
   cybersecurity ("ciber" does not occur in it). The Congress repealed it ("Resolución de 22 de julio
   de 2025, del Congreso de los Diputados, por la que se ordena la publicación
   del Acuerdo de derogación del Real Decreto-ley 7/2025", BOE-A-2025-15313).
   The correction of 2026-10-28 removed the same claim from the national
   references; the dashboard's dictionary was not searched then.
4. **The tiers were attributed to the bill** (fabrication): "Prevista en el
   anteproyecto LCGC: grandes entidades de sectores de alta criticidad.
   Supervisión más proactiva y mayor techo de sanciones." and "entidades
   medianas y entidades de los demás sectores cubiertos". The bill's summary
   says only "las más relevantes en función de su tamaño". The tiers now cite
   the directive as the directive.
5. **RDL 12/2018 stretched to every company** (law-misread): "Para el resto,
   sigue vigente el régimen del RDL 12/2018 (NIS 1)". The decree-law binds
   operators of essential services and digital service providers (arts. 19
   and 35).
6. **Predictions and opinions**, removed: "Cuando se apruebe la LCGC, el ENS
   será la base técnica natural...", "El ENS es la mejor base para
   anticiparse a la LCGC.", "situarán a las grandes entidades en la categoría
   de esenciales bajo la LCGC", "a menudo en la categoría esencial o
   importante, y crecientemente...".
7. **Dates and sources**: the ENS came into force on 5 May 2022, not on 4 May,
   its publication day. The 17 October 2024 deadline cited the INCIBE-CERT
   home page; it now cites the Council's reference, which says the deadline
   passed, and the Commission's referral. INCIBE-CERT's address had moved.
8. **/es/notificacion-de-incidentes-incibe** said "Los plazos y el
   procedimiento concreto de notificación se rigen por las guías CCN-STIC y
   los procedimientos del CSIRT de referencia". The statutes fix them: ENS art.
   33.2 for the public sector, the annex of RD 43/2021 for operators of
   essential services.
9. **The page's title promised sanctions** ("..., autoridad, sanciones
   (2026)") once the card was gone. The house rule since 2026-10-30 gives a
   fiche that cites no fine a title without sanctions.
10. **The English page** (`/en/eu/spain`) said that telecom and ICT providers
    fall "often at the essential or important tier" and that manufacturers
    "increasingly face supply-chain compliance requests from larger
    customers". Neither had a source. It gave no fine in force: its fines
    rows say, rightly, that no NIS2 fine applies yet, and nothing said that
    RDL 12/2018 sets fines today.
11. **The ENS dashboard's incident card, in 22 languages** (law-misread). It
    read "On an incidente significativo, the entidades notify the competent
    CERT (CCN-CERT for the public sector, INCIBE-CERT for the private
    sector), per the ENS measure op.exp.7 (gestión de incidentes)." The
    recipients were right, the source was not: the duty is art. 33, the
    significance threshold is that of 33.2 (public sector), and 33.7 has a
    private provider notify every incident that affects it. op.exp.7 asks for
    the process and names CCN-CERT only in its reinforcement R1. Every
    language but Spanish and Portuguese also carried Spanish words ("the
    entidades", "les entidades", "la medida").
12. **The Spanish landing promised a watch the product does not keep**
    (overclaim). Under "Autoridad técnica: el CCN" it said "Reglyze mantiene
    su base de medidas alineada con esa capa, de modo que no tiene que seguir
    los cambios a mano", the layer being the CCN-STIC guides. No code follows
    the guides: the measures base, `ens.yaml`, is the Anexo II of RD 311/2022
    taken from the consolidated BOE text on 2026-06-13. The card now says so:
    "La base de medidas de Reglyze reproduce el Anexo II del RD 311/2022 tal
    como lo publica el BOE: 73 medidas en tres marcos."

**Corrected on 2026-11-14, on every surface at once:**
- `apps/web/src/lib/countries/spain.ts`: incident summary and body, the FAQ
  (fines in force, art. 34, notification), tiers, sectors, the ENS status and
  date, sources (RDL 12/2018, RD 43/2021 and the reference of 17 March 2026
  added), `fines: []`, `lastVerified` 2026-11-14 and `reverifyAfter`
  2026-12-23, the day the new chambers meet.
- `apps/web/src/app/[locale]/eu/[country]/page.tsx`: an `es` branch for a
  fiche without fines.
- `apps/web/src/app/es/notificacion-de-incidentes-incibe/page.tsx`: the
  deadline paragraph.
- `apps/web/src/lib/i18n/translations.ts` and the 22 generated dictionaries:
  `app.dashboard.ens.provisionalBanner.body`,
  `app.dashboard.ens.sanctions.{subtitle,essentialBody,importantBody,legalBasis}`
  and `app.dashboard.ens.incident.body`. The incident card now cites art.
  33.2 and 33.7 and keeps op.exp.7 for the process, in each language's own
  words, with its articles cited as the sanctions card beside it cites
  the directive's.
- `apps/web/src/components/landing/es-landing.tsx`: the sentence on the
  measures base.
- `apps/web/test/country-fiches-hold-their-dates.test.ts`: spain/es leaves the
  list of late fiches.
- `apps/web/src/lib/countries-seo.ts` (the English page): a key fact gives the
  RDL 12/2018 fines, the BOE text is among its sources, and the two sector
  lines say what Annex I points 8 and 9, Annex II points 4 and 5, Art. 2(1),
  3(2) and 21(2)(d) say.

**The guard**, `apps/web/test/es-what-the-law-says.test.ts`, pins each of
these. It was mutation-tested: 36 mutations, 0 survivors.

**Corrected on 2026-11-16: the ENS training course.** Module 4 of the ENS
foundations course (`marketing/training/foundations-ens/04-gestion-incidentes`),
written before this reading and not seeded in production, taught in its
slides, and as the right answer of its quiz (`q5-plazos`), that the hour
deadlines ("aviso temprano, notificación intermedia e informe final") come
from the LCGC and "no son Derecho vigente". The intermediate notification is
RD 43/2021's, in force for essential service operators, and the directive's
word is "alerta temprana". The module now gives ENS art. 33.2 and 33.7, the
annex of RD 43/2021 in the fiche's words, and the directive's three deadlines
as binding no Spanish entity yet, without naming the directive (a native
course does not). Module 1, read the same day, announced a module on « la
responsabilidad de la dirección » that the course does not have (module 2 is
the categorisation), and said the ENS « alcanza a toda su cadena de
suministro »; it now gives art. 2.3, the private entities that serve the
public sector « en virtud de una relación contractual ». The guard has a
block for both modules: seven mutations, all detected.

**Read against the decree's text the same day: what selects a measure.** The
consolidated BOE text of RD 311/2022 is now on file
(`docs/research/national/es/rd-311-2022-ens.txt`, last update published on
06/11/2024, with the sha256 of the page). Modules 1 to 3 taught that the
category of the system decides which measures of Annex II apply (« es esa
categoría la que decide qué medidas del Anexo II se aplican », module 2;
« La categoría del sistema decide qué medidas del Anexo II se aplican »,
module 3; the right answer of quiz question `q4-categoria-determina-medidas`).
The decree's table says otherwise: "La tercera columna indica si la medida se
exige atendiendo al nivel de seguridad de una o más dimensiones de seguridad,
o atendiendo a la categoría de seguridad del sistema" (Annex II, 2.5 a)). It
requires 45 of its 73 measures by the category and 28 by the level of one or
more dimensions: the continuity plan (op.cont.2), for one, only when
availability is at level ALTO, so not in a system that is ALTA through another
dimension. The modules also called
the three groups « marcos » and the third a « marco de protección », where the
decree has "Marco organizativo [org]", "Marco operacional [op]" and "Medidas de
protección [mp]" (Annex II, 1.2); listed « cifrado » in mp.info, which the
previous ENS (RD 3/2010) had and RD 311/2022 does not (its six mp.info
measures are datos personales, calificación de la información, firma
electrónica, sellos de tiempo, limpieza de documentos and copias de
seguridad); expected compensatory measures when a measure « no es aplicable
por razones técnicas », where art. 28.3 lets any measure be replaced by a
compensatory one justified in writing as protecting "igual o mejor" against
the risk; and said the risk analysis « determina qué medidas se aplican »,
where art. 28 makes the measures of Annex II minimums the security officer
may extend. Each module now says what the decree says, and module 2 adds the
Declaración de Aplicabilidad of art. 28.2 and the conformity rule of art.
38.1. The guard reads the decree's table on file and requires the course's
counts to equal it: seven more mutations, all detected.

**This record, corrected the same day.** Its opening lines and two rows of
the `op.ext` table placed the applicability table in « Anexo III ». Annex III
of RD 311/2022 is "Auditoría de la seguridad"; the table is in Annex II, 2.4.
The facts those rows state are the table's and are unchanged (read again
from the file: op.ext.1 and op.ext.2 "n.a." at BÁSICA, op.ext.3 only at ALTA).

**The same readings on the other Spanish surfaces, corrected the same day.**
The category deciding every measure, the « tres marcos » with a « marco de
protección », op.ext called « servicios externos » and « cifrado » in mp.info
(the last two as RD 3/2010 had them; RD 311/2022 names op.ext "Recursos
externos") were also on the public pages (`/es/medidas-de-seguridad-ens`,
`/es/quien-debe-cumplir-el-ens`, `/es/msp-ciberseguridad-espana`,
`/es/preguntas-frecuentes`, `/es/seguridad-del-hosting`,
`/es/simulacro-de-incidentes`), the landing (`es-landing.tsx`), the free
diagnostic (`es-config.ts`), the country fiche (`spain.ts`), four strings of
the ENS dashboard in the 22 languages, and the notes of the tree
(`ens.yaml`). Each now says what the decree says. The measures page also made
two product claims its code does not back: assessment questions « adaptadas
a su organización y a la categoría de sus sistemas » (the assessment adapts
nothing to the category; the documents read a declared category,
`apps/ai-service/src/lib/graded-level.ts`, and the page now says that), and a
free diagnostic showing « qué marcos requieren acción más urgente » (the
diagnostic gives the scope, the category and the conformity route, which the
page now says). The guard is the block « every Spanish surface » of
`apps/web/test/es-what-the-law-says.test.ts`: it reads the decree's table and
requires every count of the two rules on these surfaces to equal it, the
measures page's 15 families and its op.ext, op.cont, op.mon and mp.info
measures to be the table's, and the dashboard's strings to give, in every
language, three groups and both rules. Sixteen mutations, all detected.

**Left open:**
- The English page keeps four em-dashes, in its verdict lines and source
  labels, as every country's entry does (finding F8, for all countries at
  once).

**Reading again on 2026-12-23**, when the new chambers meet: read the
Council of Ministers' references since 10 November 2026 and the BOE summaries.
If the LCGC becomes a proyecto de ley, read its text for the deadlines, the
fines and the tiers before any surface states them.

## The Anexo II table as data, and what the generated documents say of it (delivered 2026-11-16)

<!-- meta: theme=documents,framework; type=law-misread,overclaim,surface-inconsistency; date=2026-11-16; surfaces=data,prompt; guard=packages/regulatory-data/test/ens-anexo-ii.test.ts,apps/ai-service/test/es-prompt-anchor-parity.test.ts,apps/ai-service/test/graded-level.test.ts -->

- **Source read:** the consolidated BOE text on file,
  `docs/research/national/es/rd-311-2022-ens.txt` (put on file the same day,
  see « Read against the decree's text the same day » above): Anexo I §4,
  Anexo II §1, §2.1, the table of §2.4, §2.5 a) to d), and the section of
  each of the 73 measures.
- **Read:** 2026-11-16, for the generated documents and the regulatory data,
  after the reading of the same day for the public surfaces and the course.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The table requires a measure by the level of one or more dimensions, or by the category of the system | Anexo II 2.5 a) | "La tercera columna indica si la medida se exige atendiendo al nivel de seguridad de una o más dimensiones de seguridad, o atendiendo a la categoría de seguridad del sistema." | ✅ |
| A measure is applied to the dimensions it names, at the level each one reaches | Anexo II 2.5 b) | "Para indicar que una determinada medida de seguridad se debe aplicar a una o varias dimensiones de seguridad, en algún nivel de seguridad determinado, se utiliza la voz «aplica»." | ✅ |
| «n.a.» is not exigible | Anexo II 2.5 c) | "«n.a.» significa «no aplica» a efectos de cumplimiento normativo, por lo que no es exigible, sin perjuicio de que su implantación en el sistema pudiera ser beneficioso técnicamente." | ✅ |
| Selection by the dimensions and their levels, and by the category for certain measures | Anexo II 2.1 e) | "de acuerdo con las dimensiones y sus niveles de seguridad y para determinadas medidas de seguridad, de acuerdo con la categoría de seguridad del sistema" | ✅ |
| The category gives the highest level reached, not the level of each dimension | Anexo I 4.1 and 4.2 | ALTA "si alguna de sus dimensiones de seguridad alcanza el nivel de seguridad ALTO"; the category "no implicará que se altere, por este hecho, el nivel de seguridad de las dimensiones de seguridad que no han influido en la determinación de la categoría" | ✅ |
| 73 measures: 45 by the category, 28 by one or more dimensions; 21 «n.a.» in the first level column (BAJO / BÁSICA) | Anexo II 2.4 (table), each measure's section | counted from the file, the two readings agreeing on all 73 rows | ✅ |

The 21 measures the table does not require of every system:

- **by the category, from MEDIA:** op.pl.5, op.exp.5, op.ext.1, op.ext.2,
  op.ext.4, mp.per.1, mp.com.4, mp.sw.1; **at ALTA only:** op.ext.3;
- **by the dimensions, from MEDIO:** op.acc.3 (C, I, T, A), op.cont.1 (D),
  mp.if.6 (D), mp.eq.2 (A), mp.si.1 (C), mp.si.2 (C, I), mp.info.2 (C),
  mp.s.4 (D); **at ALTO only:** op.cont.2, op.cont.3, op.cont.4 (D) and
  mp.info.4 (T).

So a BÁSICA system is spared all 21, and a MEDIA system op.ext.3, op.cont.2
to op.cont.4 and mp.info.4; an ALTA system is spared none by its category.
The measures the table selects by a dimension's level still depend on that
level, which the category does not give: in a MEDIA system the eight selected
from MEDIO, in an ALTA system all twelve.

**What was wrong.** This record had stated, on 2026-07-25, that op.ext.1 and
op.ext.2 are "n.a." at BÁSICA; nothing carried it further. `ens.yaml` recorded
a restriction for op.ext.3 and op.ext.4 only (`applies_to_categories`), and
`apps/ai-service/test/es-prompt-anchor-parity.test.ts` held those two to be
the only ones. The generation prompts read the category as the only axis: the
citation rule said « Las medidas del ENS están GRADUADAS por categoría del
sistema (BÁSICA / MEDIA / ALTA, Anexos II-III del RD 311/2022) », the
preamble's « ⛔ Algunas medidas solo son exigibles a partir de una
categoría » named op.ext.3 and op.ext.4 only, and twelve of the 21 were cited
as obligations in the templates whatever the system: op.ext.1 and op.ext.2
(supply chain, third parties), op.pl.5 and mp.per.1 (all four from MEDIA), the
continuity plan's op.cont.1 to op.cont.3 and the backup plan's op.cont.4 (by
availability, three of them at ALTO only), op.acc.3, mp.si.2, mp.info.2 and
mp.si.1. A system declared ALTA was told « presenta como obligatorias todas
las medidas que le corresponden, incluida op.ext.3 », the continuity plan
included, although ALTA means only that one dimension is at ALTO. The
« Marco Legal y Normativo » block put verbatim into the generated ENS
documents said that « los sistemas se categorizan en los niveles BÁSICA,
MEDIA y ALTA, que gradúan la aplicación de las medidas de los anexos del real
decreto »: the decree's levels are BAJO, MEDIO and ALTO, of the dimensions,
and the category selects only certain measures. The section of 2026-10-15
above said « ANEXO I keys the measures to the category of each system »; the
Anexo II keys 45 of them to it and 28 to the dimensions, and that line is
corrected in place.

**What changed.** The table is data:
`packages/regulatory-data/src/country-configs/ens-anexo-ii.ts`, the 73 rows
with their cells verbatim, and `ensMeasuresForCategory`. Its guard,
`packages/regulatory-data/test/ens-anexo-ii.test.ts`, reads the file on record
twice (the table, then each measure's own section), checks the dimensions
each section names after "Aplicación de la medida" against the row's
initials, and holds the ids to the leaves of `ens.yaml`, from which
`applies_to_categories` is removed. The « Categoría del sistema » section of
every ENS generation now names, from the table, what the declared category is
spared and what depends on a dimension's level, and states 2.5 a), c) and d);
each conditional measure the templates cite carries the table's condition
between brackets, and the anchor test derives the expected words from the
table. The block now says that each system falls in one of three categories
from the levels its dimensions reach (Anexo I §4), and quotes Anexo II 2.1 e)
for the selection of the measures, with the third column of the table
(2.5 a)).

**Not in this change.** The ENS assessment and its score still count the 73
measures whatever the category: the score of a BÁSICA system includes 21
measures the decree does not require of it (the follow-up named in
`ens.yaml`). The levels of the dimensions are not captured, only the
category, so a document presents the measures selected by a dimension's
level as conditioned on it. Documents generated before the deploy keep the
old block and citations until they are regenerated.


**Closed from the list left open above.** The document generator's
category-only framing and the « 3 marcos » of the prompts and the
transposition references are this change. The four AI prompts that called a
CSIRT the competent authority, or said the CCN oversees the ENS, were
corrected on 2026-11-15 (#1185): the remediation prompt gives for Spain the
authorities of RDL 12/2018, art. 9, by operator, and neither the facilitator
nor the inbound-questionnaire prompt says the CCN oversees the ENS (guard:
`apps/ai-service/test/spain-csirt-is-not-the-authority.test.ts`).

## Defect: the three ENS groups described themselves in words of ours, and the protection measures quoted a phrase Anexo II does not contain (fixed 2026-11-20)

<!-- meta: theme=framework; type=law-misread; date=2026-11-20; surfaces=data; guard=packages/regulatory-data/test/native-headings-follow-their-texts.test.ts -->

- **Source read on 2026-11-20:** Anexo II, apartado 1.2 of RD 311/2022, in the
  consolidated BOE text on file, `docs/research/national/es/rd-311-2022-ens.txt`.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The organisational framework | Anexo II 1.2.a) | "Marco organizativo [org]. Constituido por el conjunto de medidas relacionadas con la organización global de la seguridad." | verified |
| The operational framework | Anexo II 1.2.b) | "Marco operacional [op]. Formado por las medidas a tomar para proteger la operación del sistema como conjunto integral de componentes para un fin." | verified |
| The protection measures | Anexo II 1.2.c) | "Medidas de protección [mp]. Se centran en proteger activos concretos, según su naturaleza y la calidad exigida por el nivel de seguridad de las dimensiones afectadas." | verified |

**What was wrong.** The ENS tree, whose headings and reminders the assessment
page prints, titled the three groups with a long dash and words of ours
(« Marco organizativo [org] — política, normativa y procedimientos que
gobiernan la seguridad », « … según su naturaleza y calificación »). The
reminder of the protection measures read « centradas en proteger activos
concretos, según su naturaleza y la calificación de la información », a phrase
Anexo II does not contain where it defines the group.

**What changed.** Each title gives the group's name, then the decree's
definition after a colon. Each reminder names the apartado that holds the
group's measures (3, 4 or 5) and quotes apartado 1.2's definition between
« ». The reinforcements of op.ext.3 lost their dash.

**Also corrected (night audit of 2026-11-21).** The reminders of OP and MP
ended « Los refuerzos por categoría (básica/media/alta) se anotan en cada
medida del Anexo II » and « Refuerzos por categoría (básica/media/alta)
anotados por medida en el Anexo II ». The table of apartado 2.4 (« La
correspondencia entre los niveles de seguridad exigidos en cada dimensión y
las medidas de seguridad con sus refuerzos, es la que se indica en la tabla
siguiente ») selects 12 of the 33 op measures (op.pl.4, op.acc.1 to op.acc.6,
op.exp.8, op.cont.1 to op.cont.4) and 16 of the 36 mp measures by the level of
a dimension, not by category, and grades their reinforcements the same way.
Each reminder now gives both counts. The clause that keeps the corpus to the
BOE text says « refuerzos por categoría o por nivel ».

**Guard.** `packages/regulatory-data/test/native-headings-follow-their-texts.test.ts`
finds each title's definition and each quotation of the three reminders in
apartado 1.2 of the text on file, and refuses a long dash in any title,
section or reminder of the tree. It reads the counts of the OP and MP
reminders from `ENS_ANEXO_II_MEASURES`, the table as data, which
`ens-anexo-ii.test.ts` checks against the decree.

## Defect: the ENS templates asked for reinforcements as if every system owed them, and the corpus kept two claims this file had corrected (found 2026-11-21)

<!-- meta: theme=documents,framework; type=overclaim,law-misread,status-error,fabrication; date=2026-11-21; surfaces=prompt,data; guard=apps/ai-service/test/ens-reinforcements-carry-their-condition.test.ts,apps/ai-service/test/ens-prompt-carries-no-nis2-class.test.ts,apps/ai-service/test/es-prompt-anchor-parity.test.ts,packages/regulatory-data/test/country-configs-transposition-references.test.ts -->

- **Found by:** the night audit of 2026-11-21 (`framework-anchor-auditor`,
  read-only, on f6859d60b). Its report is not a source: each finding below was
  read again the same day in the decree on file,
  `docs/research/national/es/rd-311-2022-ens.txt`, and two of its counts were
  wrong (16 of the 36 mp measures are selected by a dimension's level, not 22;
  12 of the 33 op measures, not six).
- **Also read on 2026-11-21:** the MAGERIT page of the PAe,
  https://administracionelectronica.gob.es/documentacion/metodologias-guias/pae-magerit
- **And the two CCN-STIC guides the prompts cite by number**, downloaded the
  same day from the CCN-CERT's site in a browser (a plain fetch of their pages
  answers 403). CCN-STIC 807, mayo de 2022, NIPO 083-22-225-X:
  https://www.ccn-cert.cni.es/es/series-ccn-stic/800-guia-esquema-nacional-de-seguridad/513-ccn-stic-807-criptologia-de-empleo-en-el-ens/file?format=html
  (PDF, sha256 `a8f1a3e09e0fbf88299a3af05a1806433610039d9c556fe33d5900f7549b8faa`).
  CCN-STIC 817, abril de 2020, NIPO 785-18-022-8:
  https://www.ccn-cert.cni.es/es/series-ccn-stic/800-guia-esquema-nacional-de-seguridad/988-ccn-stic-817-gestion-de-ciberincidentes/file?format=html
  (PDF, sha256 `fd33ffa7afa92898baaa6f7a1e8915c20bd8e0c2a5f1314bac2a616093671797`).
  Their « Aviso legal » forbids reproducing them without the CCN's written
  authorisation, so they are not in the repository; the quotes below are
  short citations.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The table grades the reinforcements of a measure by column, as it grades the measure | Anexo II, op.pl.1, «Aplicación de la medida» | "Categoría BÁSICA: op.pl.1." ; "Categoría MEDIA: op.pl.1 + R1." ; "Categoría ALTA: op.pl.1 + R2." | ✅ |
| At BÁSICA the risk analysis is informal | Anexo II, op.pl.1 | "Se realizará un análisis de riesgos informal, realizado en lenguaje natural" ; "[op.pl.1.4] Identifique los principales riesgos residuales." | ✅ |
| Valuing the residual risk is R1; valuing and accepting it formally is R2 | Anexo II, op.pl.1 | "[op.pl.1.r1.4] Valore el riesgo residual." ; "[op.pl.1.r2.4] Valore y asuma formalmente el riesgo residual." | ✅ |
| Testing the backups is R1 of mp.info.6, from the MEDIO level of availability | Anexo II, mp.info.6 | "[mp.info.6.r1.1] Los procedimientos de copia de seguridad y restauración deben probarse regularmente." ; "Nivel MEDIO: mp.info.6+ R1." | ✅ |
| Urgent measures, investigation and preventing recurrence are R2 of op.exp.7, from MEDIA | Anexo II, op.exp.7 | "[op.exp.7.r2.1] Implantación de medidas urgentes, incluyendo la detención de servicios, el aislamiento del sistema afectado, la recogida de evidencias y protección de los registros" ; "Categoría MEDIA: op.exp.7+ R1 + R2." | ✅ |
| Algorithms authorised by the CCN are R1 of op.exp.10 (from MEDIA) and of mp.com.2 (from the MEDIO level of confidentiality) | Anexo II, op.exp.10 and mp.com.2 | "[op.exp.10.r1.1] Se emplearán algoritmos y parámetros autorizados por el CCN." ; "Categoría MEDIA: op.exp.10 + R1." ; "Nivel MEDIO: mp.com.2 + R1." | ✅ |
| op.exp.10 protects the keys; it says nothing of certificates | Anexo II, op.exp.10 | "[op.exp.10.1] Las claves criptográficas se protegerán durante todo su ciclo de vida: (1) generación, (2) transporte al punto de explotación, (3) custodia durante la explotación, (4) archivo posterior a su retirada de explotación activa y (5) destrucción final." ; "[op.exp.10.2] Los medios de generación estarán aislados de los medios de explotación." | ✅ |
| Every level of confidentiality requires encrypted VPNs outside the security domain | Anexo II, mp.com.2 | "[mp.com.2.1] Se emplearán redes privadas virtuales cifradas cuando la comunicación discurra por redes fuera del propio dominio de seguridad." | ✅ |
| The mp.com family has four measures | Anexo II, 5.4 | "5.4.1 Perímetro seguro [mp.com.1]." ; "5.4.2 Protección de la confidencialidad [mp.com.2]." ; "5.4.3 Protección de la integridad y de la autenticidad [mp.com.3]." ; "5.4.4 Separación de flujos de información en la red [mp.com.4]." | ✅ |
| A second factor is required at every level only from or through uncontrolled zones | Anexo II, op.acc.6 | "[op.acc.6.r8.1] Para el acceso desde o a través de zonas no controladas se requerirá un doble factor de autenticación: R2, R3 o R4." ; "Nivel BAJO: op.acc.6 + [R1 o R2 o R3 o R4] + R8 + R9." | ✅ |
| An external user may sign in with a password alone at BAJO | Anexo II, op.acc.5 | "[op.acc.5.r1.1] Se empleará una contraseña como mecanismo de autenticación." ; "Nivel BAJO: op.acc.5 + [R1 o R2 o R3 o R4]." ; "Nivel MEDIO: op.acc.5 + [R2 o R3 o R4] + R5." | ✅ |
| An internal user's password alone serves from controlled zones only | Anexo II, op.acc.6 | "[op.acc.6.r1.1] Se empleará una contraseña como mecanismo de autenticación cuando el acceso se realiza desde zonas controladas y sin atravesar zonas no controladas (véase refuerzo R8)." | ✅ |
| Remote access is R9 of op.acc.6, at every level: authorised, encrypted, disabled when not in constant use, logged | Anexo II, op.acc.6 | "Refuerzo R9-Acceso remoto (todos los niveles)." ; "[op.acc.6.r9.1] Será de aplicación la ITS de Interconexión de sistemas de información." ; "[op.acc.6.r9.2] El acceso remoto deberá considerar los siguientes aspectos:" ; "a) Ser autorizado por la autoridad correspondiente." ; "b) El tráfico deberá ser cifrado." ; "c) Si la utilización no se produce de manera constante, el acceso remoto deberá encontrarse inhabilitado y habilitarse únicamente cuando sea necesario." ; "d) Deberán recogerse registros de auditoría de este tipo de conexiones." ; "Nivel BAJO: op.acc.6 + [R1 o R2 o R3 o R4] + R8 + R9." | ✅ |
| The register of accesses is R5 of op.acc.5 and of op.acc.6, from the MEDIO level | Anexo II, op.acc.5 and op.acc.6 | "[op.acc.5.r5.1] Se registrarán los accesos con éxito y los fallidos." ; "[op.acc.6.r5.1] Se registrarán los accesos con éxito y los fallidos." ; "[op.acc.6.r5.2] Se informará al usuario del último acceso efectuado con su identidad." ; "Nivel MEDIO: op.acc.5 + [R2 o R3 o R4] + R5." ; "Nivel MEDIO: op.acc.6 + [R1 o R2 o R3 o R4] + R5 + R8 + R9." | ✅ |
| Renewing authentication at defined points and suspending unused credentials are R6 and R7 of op.acc.6, at ALTO only | Anexo II, op.acc.6 | "[op.acc.6.r6.1] Se definirán aquellos puntos en los que el sistema requerirá una renovación de la autenticación del usuario, mediante identificación singular, no bastando con la sesión establecida." ; "[op.acc.6.r7.1] Las credenciales se suspenderán tras un periodo definido de no utilización." ; "Nivel ALTO: op.acc.6 + [R1 o R2 o R3 o R4] + R5 + R6 + R7 + R8 + R9." | ✅ |
| The category follows from the impact on the dimensions; the risk decisions are a separate input | art. 40.2 ; art. 28.1 | "La determinación de la categoría de seguridad se efectuará en función de la valoración del impacto que tendría un incidente" ; "b) La categoría del sistema, según lo previsto en el artículo 40 y en el anexo I." ; "c) Las decisiones que se adopten para gestionar los riesgos identificados." | ✅ |
| The decree's scope has no essential or important entities | art. 2.1 and 2.3 | "es de aplicación a todo el sector público" ; "presten servicios o provean soluciones a las entidades del sector público" ; "entidades esenciales" occurs nowhere in the text | ✅ |
| Who notifies whom | art. 33.2 and 33.7 | "las entidades del sector público notificarán al CCN" ; "Las organizaciones del sector privado que presten servicios a las entidades públicas notificarán al INCIBE-CERT" | ✅ |
| MAGERIT is maintained by the SGAD, with the CCN's collaboration | PAe, MAGERIT page | "actualmente mantenida por la Secretaría General de Administración Digital (Ministerio de Asuntos Económicos y Transformación Digital) con la colaboración del Centro Criptológico Nacional ( CCN )" | ✅ |
| The CCN-STIC 807 presents the cryptographic mechanisms authorised in the ENS, and the decree names it by its title | CCN-STIC 807, cover and § 2 ; Anexo II, mp.info.4 | "Criptología de empleo en el Esquema Nacional de Seguridad" ; "Fecha de Edición: mayo de 2022" ; "El objeto de la presente guía es la presentación de los mecanismos criptográficos que han sido autorizados para su uso en el ENS" ; "[mp.info.4.r1.2] Se asignará una fecha y hora a un documento electrónico, conforme a lo establecido en la guía CCN-STIC Criptología de empleo en el ENS." | ✅ |
| The CCN-STIC 817 is written for the public sector, its notification methodology is to the CCN-CERT, and this edition answers RD 3/2010 | CCN-STIC 817, cover, § 1 and § 2 | "Esquema Nacional de Seguridad. Gestión de ciberincidentes" ; "Fecha de Edición: abril de 2020" ; "El propósito de esta Guía es ayudar al Sector Público al establecimiento de las capacidades de respuesta a ciberincidentes" ; "Una metodología de notificación al CCN-CERT, atendiendo al momento y a la tipología del ciberincidente." ; "respuesta al mandato recogido en el artículo 36 del Real Decreto 3/2010" | ✅ |

**What was wrong.** The section of 2026-11-16 above gave each conditional
measure its condition; the templates still asked for reinforcements by their
content, with nothing to say they were reinforcements, so each read as binding
on a BÁSICA system. The backup plan asked for « los procedimientos de prueba »
(R1 of mp.info.6); the risk analysis for « la metodología de valoración
(MAGERIT recomendada por el CCN) » and « los criterios de aceptación del riesgo
residual » (R1 and R2 of op.pl.1); the incident plan for « contención,
erradicación, recuperación y lecciones aprendidas » (R2 of op.exp.7); the
cryptography policy for « los algoritmos aprobados (guía CCN-STIC 807) » (R1 of
op.exp.10 and of mp.com.2); the secure-communications policy for « los
requisitos de autenticación multifactor » with no scope, and for the whole
mp.com family, which holds mp.com.4 («n.a.» at BÁSICA). The risk analysis also
gave « la categorización del sistema (básica/media/alta) como resultado », where
art. 40.2 and Anexo I derive the category from the levels of the dimensions.
The preamble wrote for « entidades esenciales e importantes », categories of
the directive the decree does not have, against the file's own « Zero
EU-directive reference », and sent the private sector as a whole to INCIBE-CERT,
where art. 33.7 names the private providers of public entities. No source on
file says the CCN « recommends » MAGERIT. In `ens.yaml`, the header still said
« transposición parcial RDL 7/2025 » and « en tramitación », and the scope note
had the LCGC « en tramitación parlamentaria »: the two claims corrected in
`transposition-references.ts` on 2026-10-28 (sections above).

**What changed.** A template that asks for a reinforcement names it as « el
refuerzo R1 «Pruebas de recuperación» de mp.info.6 », with the decree's title,
followed by the table's condition between brackets, in the words of
`ensReinforcementCondition` (`apps/ai-service/src/lib/graded-level.ts`), which
reads the first column of `ENS_ANEXO_II_MEASURES` that requires it by itself (a
reinforcement inside « [R1 o R2 o R3 o R4] » is a choice, not a requirement).
The preamble says a reinforcement between brackets binds only under its
condition, as a measure does. The risk analysis takes the category as its
input, asks at every category for the four identifications of op.pl.1 and the
risk decisions of art. 28.1 c), and gives MAGERIT as an example of a method,
maintained by the Secretaría General de Administración Digital with the CCN's
collaboration, as the PAe says. The secure-communications policy cites mp.com.4
with its condition and states op.acc.5 and op.acc.6 as the table does, with
every reinforcement the table adds to them and its condition: R8 and R9 of
op.acc.6 at every level, R5 of both from MEDIO, R6 and R7 of op.acc.6 at ALTO
(the first version named R8 only). The
preamble writes for the organisations within art. 2 and routes a notification
as art. 33 does. The header and the scope note of `ens.yaml` say what this file
says of the LCGC.

**Read in the generated documents.** Four documents (backup, risk analysis,
incident plan, cryptography policy) were generated on 2026-11-21 for an
invented organisation declared BÁSICA, through the real route with Mistral
Large 4, first with main's prompts, then with the corrections above. Main's
documents showed the defects in use: a section « Criterios de aceptación del
riesgo residual » and « Como resultado del análisis de riesgos, conforme al
Anexo I del RD 311/2022, el sistema se categoriza como BÁSICA »; a section
« Contención, erradicación y recuperación (op.exp.7) ». The corrected ones
named each reinforcement as not binding on the system. They showed three more
defects, fixed in this change too. The organisation context gave every prompt
« Classification: important », the directive's class, and the backup plans
wrote « Entidad importante (ámbito de aplicación del ENS) » (main) and
« Clasificación de la entidad: Importante »: `classificationLines` in
`apps/ai-service/src/lib/prompt-builder.ts` now leaves that line out of an ENS
prompt, document or section. The output rule on penalties named the class a
second time, « this organization is an IMPORTANT entity », in every ENS
document prompt: `penaltyRule` keeps its prohibitions for the ENS and names no
class. The risk analyses cited « CCN-STIC-803 » (main)
and « CCN-STIC-870 (análisis y gestión de riesgos) », numbers no prompt gives:
the citation rule now names the two guides it may cite by number, 807 for the
cryptographic algorithms and parameters and 817 for incidents, and any other as
the 800 series. The cryptography policy listed certificate management as an
« Obligación (op.exp.10) »: the template now says what op.exp.10 protects, the
keys, and leaves certificate management to the organisation. And the risk
analysis had MAGERIT « publicada por el CCN », hence the attribution above.

A third run, with those corrections, showed what a bracket after a
reinforcement can do: the cryptography policy said mp.com.2 « es exigible
cuando la confidencialidad alcanza el nivel MEDIO; al ser BAJO en este
sistema, no es obligatoria », the condition of its R1, where the table requires
the measure at every level. The secure-communications policy cited an
« mp.com.5 » (the family has four measures) and « los mecanismos criptográficos
recomendados en la CCN-STIC 817 ». Where a template bounds a reinforcement it
now says the measure binds every system (op.pl.1 and op.exp.7 « en toda
categoría »; mp.info.6, op.exp.10 and mp.com.2 « se exigen a todo sistema »),
and the secure-communications policy names the four mp.com measures by their
titles. A fourth run of the backup, cryptography and secure-communications
documents stated mp.info.6, op.exp.10 and mp.com.2 as binding and their
reinforcements as not, cited mp.com.1 to mp.com.4 only, the CCN-STIC 807 for
algorithms and the 817 for incidents; it gave mp.com.2 and mp.com.3 titles of
its own, hence the titles in the template. A fifth run of the
secure-communications policy cited the four measures by those titles.

**Read in the two guides.** Their covers give the titles the citation rule now
carries; the decree itself names the 807 by its title (mp.info.4.r1.2). The
807's object is the cryptographic mechanisms authorised in the ENS and the
strength each measure requires: the subject the rule gives it. The 817 is
written for the public sector, its notification methodology is to the CCN-CERT,
and its edition of April 2020 still answers RD 3/2010. Main's incident template
routed a private provider to INCIBE-CERT (art. 33.7) « conforme a la guía
CCN-STIC 817 », and this change's rule had given the 817 « la gestión y la
notificación de incidentes »: the plans generated for the invented
organisation, a private provider, wrote « Notificación al CSIRT (art. 33.7 del
RD 311/2022; CCN-STIC 817) », and its secure-communications policy had it
notify INCIBE-CERT under art. 33.7 « siguiendo los procedimientos de la
CCN-STIC 817 ». The rule and the template now give the 817 for typing and
handling incidents, which an organisation may adopt as the classification
criteria op.exp.7.1 asks for (« detallando los criterios de clasificación y el
escalado de la notificación »), with a notification methodology that is the
public sector's before the CCN-CERT; the route to INCIBE-CERT names no guide.
Two more runs with these corrections (incident plan and secure-communications
policy, then those two and the backup plan) took the 817's typing and
dangerousness as the organisation's classification criteria and notified
INCIBE-CERT « conforme al artículo 33.7 », naming no guide. One incident plan
also chose to follow the 817's notification methodology, « la metodología
prevista para las entidades del sector público ante el CCN-CERT, adaptada al
canal de INCIBE-CERT que corresponde a esta organización »: an organisation's
choice, stated as such. The decree itself sends a public entity's notification
to « la correspondiente Instrucción Técnica de Seguridad » (art. 33.2), not to
a guide.

**Guard.** `apps/ai-service/test/ens-reinforcements-carry-their-condition.test.ts`
finds every « refuerzo Rn «…» de <measure> » of the Spanish block, checks the
title against the measure's own section of the decree on file and the bracket
against the table, counts them (seven), and holds the preamble to art. 2 and
art. 33 and the risk analysis to art. 40.2, each quoted from the same file.
The same file holds the guide numbers to 807 and 817, each for its subject and
with its title, finds those titles and the 817's object quoted here, refuses
a guide in any sentence that routes a notification to INCIBE-CERT, and holds
MAGERIT to the PAe's attribution and certificate management out of op.exp.10,
whose requirements it quotes from the decree. It requires, wherever a template
bounds a reinforcement of a measure the table asks of every system, a sentence
saying so, and the four mp.com measures, read from the table and the decree, in
the secure-communications policy. `ens-prompt-carries-no-nis2-class.test.ts` builds an
ENS document prompt and an ENS section prompt and finds no class in them, and
finds it still in a NIS2 and an Italian prompt.
`es-prompt-anchor-parity.test.ts` now counts eighteen conditional citations
(mp.com.4 joined). `country-configs-transposition-references.test.ts` refuses
a decree-law 7/2025, a « transposición parcial » or a « tramitación
parlamentaria » anywhere in `ens.yaml`, comments included.

**Not in this change.** The backup plan keeps RTO and RPO,
which the decree does not name. The guards hold what the prompts say, not what
a model writes: a measure no template names can still be given a title of the
model's own, and each run above is one document per type. The reminders of the OP and MP groups in
`ens.yaml` still say « refuerzos por categoría »: the PR that rewrites those two
reminders corrects them. The score still counts the 73 measures whatever the
category (section of 2026-11-16).

