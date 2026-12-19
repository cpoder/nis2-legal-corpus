# European Union: who is in scope of NIS2, and in which class

Union-level provisions that decide whether an entity is covered by Directive
(EU) 2022/2555 (NIS2) and whether it is an essential or an important entity,
together with the SME definition the Directive borrows from Commission
Recommendation 2003/361/EC. The key `eu` stands for Union law. National
transpositions may depart from these rules (see the per-country files); for its
own country, a national file wins over this one. The last two sections record
the wording of Articles 20 and 21(2) that the auditor pack cites, in the
eleven languages the product ships.

Conventions for every table below:

- Quotes are the **English text as published in the Official Journal**, read in
  full on EUR-Lex on 2026-10-23 and cross-checked against the OJ PDF. They are
  verbatim. "…" marks an elision. Footnote call numbers printed after a cited
  act, such as "(5)", are left out. In Annex rows the dashes "—" are the
  Annex's own indent marks, and line breaks are collapsed.
- **Verdict**: `verified` means the quoted words were read in the official text.
  `refuted` means the official text contradicts the claim. `secondary` marks the
  Commission's SME User Guide, which by its own disclaimer has no legal force.
- The notes under each table are readings, not quotations.

## Sources read, edition in force, and how they were reached

<!-- meta: theme=statute,scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

| Field | Directive (EU) 2022/2555 (NIS 2 Directive) | Commission Recommendation 2003/361/EC |
|---|---|---|
| Official citation | Directive (EU) 2022/2555 of the European Parliament and of the Council of 14 December 2022, OJ L 333, 27.12.2022, pp. 80–152 | Commission Recommendation of 6 May 2003 concerning the definition of micro, small and medium-sized enterprises, notified under document number C(2003) 1422, OJ L 124, 20.5.2003, pp. 36–41 |
| CELEX / ELI | 32022L2555 / http://data.europa.eu/eli/dir/2022/2555/oj | 32003H0361 / http://data.europa.eu/eli/reco/2003/361/oj |
| Text read in full (HTML) | https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng | https://eur-lex.europa.eu/eli/reco/2003/361/oj/eng |
| OJ PDF used for the cross-check and the page numbers | https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32022L2555 (73 pages, L 333/80 to L 333/152) | https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32003H0361 (6 pages, L 124/36 to L 124/41) |
| Amending acts listed by EUR-Lex ("Modified by") | **None.** Only corrigenda 32022L2555R(01) to R(09). The one corrigendum covering English, R(04) (OJ L, 2023/90206, 22.12.2023, ELI http://data.europa.eu/eli/dir/2022/2555/corrigendum/2023-12-22/oj), changes Art. 19(1) "The Cooperation Group shall, on 17 January 2025" to "by 17 January 2025". It touches nothing quoted in this file. | **None.** Only corrigenda R(01) (FI, SV), R(02) (EL), R(03) (BG, CS, ET, GA, HR, LT, LV, HU, MT, PL, RO, SK, SL); none covers English. EUR-Lex records that it replaced Recommendation 96/280/EC from 01/01/2005. |
| Pending proposals listed by EUR-Lex ("Amendment proposed by") | 52025PC0837 (Digital Omnibus, COM(2025) 837): its Article 6 amends NIS2 Art. 23, adds Art. 23a and amends Art. 30, nothing on scope. 52026PC0013 (COM(2026) 13): rewrites Art. 2(2)(a)(iii) and Art. 3(1)(a) and (b), see the section "Pending, not law" below. | none listed |
| Document-information pages read | https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX:32022L2555 | https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX:32003H0361 |
| Retrieval date | 2026-10-23 | 2026-10-23 |

The English text quoted below is therefore the current text of every provision
used here: no amending act exists, and the only English corrigendum concerns
Art. 19(1).

> Access note: EUR-Lex answered every plain request, including `curl -sL` with a
> browser User-Agent, with **HTTP 202 and an AWS WAF JavaScript challenge** (a
> 2 035-byte page with no text). A headless chromium (Playwright 1.61.1, browser
> from `~/.cache/ms-playwright`) passes the challenge on the first navigation.
> The HTML was read through that browser; the OJ PDFs were downloaded through the
> same browser context (same cookies) and read with `pdftotext -layout`. A 202
> from EUR-Lex is a bot check, not an unavailable source.

## A. Article 2(1): the general size-cap rule

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

| Claim | Citation | Verbatim (EN, as published) | Verdict |
|---|---|---|---|
| The general rule covers entities of an Annex I or II type that are medium-sized or larger and active in the Union | Dir. Art. 2(1), first subpara., OJ L 333 p. 108 | "This Directive applies to public or private entities of a type referred to in Annex I or II which qualify as medium-sized enterprises under Article 2 of the Annex to Recommendation 2003/361/EC, or exceed the ceilings for medium-sized enterprises provided for in paragraph 1 of that Article, and which provide their services or carry out their activities within the Union." | verified |
| The Recommendation's public-body rule is switched off for NIS2 | Dir. Art. 2(1), second subpara., p. 108 | "Article 3(4) of the Annex to that Recommendation shall not apply for the purposes of this Directive." | verified |

Notes:

- Two conditions, both required: an Annex I or II type, and a size of at least
  medium. Small enterprises and microenterprises are outside the general rule and
  come in only through Art. 2(2) to 2(5).
- "Medium-sized" and "the ceilings" are the Recommendation's (section F),
  including its rules on how the figures are built. The second subparagraph
  disapplies only Art. 3(4) of the Recommendation's Annex: the partner and linked
  enterprise rules stay. Recital 16 (section G) speaks of Member States "applying
  Article 6(2) of the Annex", which confirms that aggregation applies.
- Without that subparagraph, an enterprise 25 % or more controlled by public
  bodies could not be an SME at all (Recommendation, Annex Art. 3(4), quoted in
  section F). With it, a publicly owned company is classified on its figures like
  any other.

## B. Article 2(2): in scope regardless of size

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

| Claim | Citation | Verbatim (EN, as published) | Verdict |
|---|---|---|---|
| The size-independent grounds of paragraph 2 reach only Annex I or II types | Dir. Art. 2(2), chapeau, p. 108 | "Regardless of their size, this Directive also applies to entities of a type referred to in Annex I or II, where:" | verified |
| Point (a) names exactly three groups of providers | Dir. Art. 2(2)(a), p. 108 | "(a) services are provided by: (i) providers of public electronic communications networks or of publicly available electronic communications services; (ii) trust service providers; (iii) top-level domain name registries and domain name system service providers;" | verified |
| Cloud computing, data centre, content delivery network and Internet Exchange Point providers are in scope regardless of size under Art. 2(2)(a) | Dir. Art. 2(2)(a), p. 108; Annex I, sector 8, p. 145 | Absent from point (a) quoted above. They are listed only in Annex I, sector 8: "— Internet Exchange Point providers" … "— Cloud computing service providers — Data centre service providers — Content delivery network providers" | **refuted** |
| Managed service providers and managed security service providers are in scope regardless of size | Dir. Art. 2(2)(a); Annex I, sector 9, p. 145 | Absent from point (a). Annex I, sector 9: "— Managed service providers — Managed security service providers" | **refuted** |
| Sole provider of an essential service | Dir. Art. 2(2)(b), p. 108 | "(b) the entity is the sole provider in a Member State of a service which is essential for the maintenance of critical societal or economic activities;" | verified |
| Disruption with significant impact on safety, security or health | Dir. Art. 2(2)(c), p. 108 | "(c) disruption of the service provided by the entity could have a significant impact on public safety, public security or public health;" | verified |
| Disruption inducing significant systemic risk | Dir. Art. 2(2)(d), p. 108 | "(d) disruption of the service provided by the entity could induce a significant systemic risk, in particular for sectors where such disruption could have a cross-border impact;" | verified |
| Entity critical at national or regional level | Dir. Art. 2(2)(e), p. 108 | "(e) the entity is critical because of its specific importance at national or regional level for the particular sector or type of service, or for other interdependent sectors in the Member State;" | verified |
| Public administration: central government always, regional level on a risk-based assessment | Dir. Art. 2(2)(f), p. 109 | "(f) the entity is a public administration entity: (i) of central government as defined by a Member State in accordance with national law; or (ii) at regional level as defined by a Member State in accordance with national law that, following a risk-based assessment, provides services the disruption of which could have a significant impact on critical societal or economic activities." | verified |

Notes:

- **Point (a) is a closed list of three groups**, and every one of them is an
  Annex I sector 8 type. Cloud computing, data centre, content delivery network
  and Internet Exchange Point providers sit in the same Annex I sector but **not**
  in point (a); managed (security) service providers are Annex I sector 9 and not
  in point (a) either. For all of them the size test of Art. 2(1) applies, unless
  a ground in points (b) to (e) applies or national law widens the list.
- At HEAD `b8d65cea` Reglyze treated cloud, data-centre and CDN providers as
  size-independent: `SPECIAL_CATEGORY_QUESTION_IDS` in
  `packages/regulatory-data/src/scoping.ts` listed `is_cloud_provider`,
  `is_data_centre` and `is_cdn_provider` under the comment "Per Article 2(2)(a)
  NIS2", and step 2 of the public scope checker
  (`apps/web/src/app/[locale]/tools/nis2-scope-checker/scope-checker-tool.tsx`)
  answered "essential" for them. The text above supports neither.
- Point (a)(ii) says "trust service providers", without "qualified": every trust
  service provider in the eIDAS sense (Art. 6(25)) is in scope at any size, trust
  services used exclusively within closed systems aside (recital 11, see the
  Exits section). The qualified / non-qualified split decides only the class
  (section D).
- Points (b) to (e) are criteria. Art. 3(1)(e), Art. 3(2) second sentence and
  Art. 3(5)(b) speak of entities "identified" by a Member State under them. A
  self-assessed "sole provider" answer is a pointer to the national authority's
  identification, not a classification.
- Point (f)(ii) is conditional (risk-based assessment, significant impact);
  point (f)(i) is not.

## C. Article 2(3), 2(4) and 2(5): critical entities, domain name registration, optional extensions

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

| Claim | Citation | Verbatim (EN, as published) | Verdict |
|---|---|---|---|
| Critical entities under the CER Directive are in scope at any size | Dir. Art. 2(3), p. 109 | "Regardless of their size, this Directive applies to entities identified as critical entities under Directive (EU) 2022/2557." | verified |
| Entities providing domain name registration services are in scope at any size | Dir. Art. 2(4), p. 109 | "Regardless of their size, this Directive applies to entities providing domain name registration services." | verified |
| Who counts as such an entity: registrars and their agents | Dir. Art. 6(22), p. 113 | "‘entity providing domain name registration services’ means a registrar or an agent acting on behalf of registrars, such as a privacy or proxy registration service provider or reseller;" | verified |
| Member States may extend the Directive to local public administration and to education institutions | Dir. Art. 2(5), p. 109 | "Member States may provide for this Directive to apply to: (a) public administration entities at local level; (b) education institutions, in particular where they carry out critical research activities." | verified |
| "Art. 2(5) lets Member States apply the Directive to other public administration entities" (wording of the brief) | Dir. Art. 2(5), p. 109 | as above | **incomplete**: point (a) is local public administration only, and point (b) adds education institutions |

Notes:

- Art. 2(3) and 2(4) do not carry the "of a type referred to in Annex I or II"
  condition of Art. 2(2).
- Entities providing domain name registration services are **not an Annex I or
  Annex II type** (neither Annex lists them, section E). Art. 3(3) lists them "as
  well as", not among, essential and important entities, and Art. 3(2) reaches
  only "entities of a type referred to in Annex I or II". Reading: a registrar or
  reseller that does nothing else is in scope but is neither essential nor
  important. Besides Art. 2(4) and the definitions in Art. 6(22) and 6(34), the
  articles that name it are Art. 3(3), 26, 27 and 28 (only Art. 3(3) is quoted
  here). A registrar that also runs authoritative DNS for third parties is a DNS
  service provider (Art. 6(20), section E) and therefore essential under
  Art. 3(1)(b).
- Local public administration is not an Annex I type either: Annex I sector 10
  lists central and regional entities only. Its class, where a Member State uses
  Art. 2(5)(a), is set by the transposing law.

## D. Article 3(1) and 3(2): essential versus important

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

| Claim | Citation | Verbatim (EN, as published) | Verdict |
|---|---|---|---|
| Essential entities are an exhaustive list | Dir. Art. 3(1), chapeau, p. 110 | "For the purposes of this Directive, the following entities shall be considered to be essential entities:" | verified |
| (a) Annex I types above the medium ceilings, i.e. large | Dir. Art. 3(1)(a), p. 110 | "(a) entities of a type referred to in Annex I which exceed the ceilings for medium-sized enterprises provided for in Article 2(1) of the Annex to Recommendation 2003/361/EC;" | verified |
| (b) Qualified trust service providers, TLD registries and DNS service providers, at any size | Dir. Art. 3(1)(b), p. 110 | "(b) qualified trust service providers and top-level domain name registries as well as DNS service providers, regardless of their size;" | verified |
| (c) Public electronic communications providers **only when they qualify as medium-sized** | Dir. Art. 3(1)(c), p. 110 | "(c) providers of public electronic communications networks or of publicly available electronic communications services which qualify as medium-sized enterprises under Article 2 of the Annex to Recommendation 2003/361/EC;" | verified |
| (d) Central-government public administration | Dir. Art. 3(1)(d), p. 110 | "(d) public administration entities referred to in Article 2(2), point (f)(i);" | verified |
| (e) Entities a Member State identifies as essential | Dir. Art. 3(1)(e), p. 110 | "(e) any other entities of a type referred to in Annex I or II that are identified by a Member State as essential entities pursuant to Article 2(2), points (b) to (e);" | verified |
| (f) Critical entities under the CER Directive | Dir. Art. 3(1)(f), p. 110 | "(f) entities identified as critical entities under Directive (EU) 2022/2557, referred to in Article 2(3) of this Directive;" | verified |
| (g) Former operators of essential services, if the Member State so provides | Dir. Art. 3(1)(g), p. 110 | "(g) if the Member State so provides, entities which that Member State identified before 16 January 2023 as operators of essential services in accordance with Directive (EU) 2016/1148 or national law." | verified |
| Every other in-scope Annex I or II entity is important | Dir. Art. 3(2), p. 110 | "For the purposes of this Directive, entities of a type referred to in Annex I or II which do not qualify as essential entities pursuant to paragraph 1 of this Article shall be considered to be important entities. This includes entities identified by Member States as important entities pursuant to Article 2(2), points (b) to (e)." | verified |
| Registrars are listed beside, not among, essential and important entities | Dir. Art. 3(3), p. 110 | "By 17 April 2025, Member States shall establish a list of essential and important entities as well as entities providing domain name registration services." | verified |
| Every public electronic communications provider is essential whatever its size | Dir. Art. 3(1)(c), 3(1)(a), 3(2) | Point (c) above requires that they "qualify as medium-sized enterprises"; point (a) covers them only when they "exceed the ceilings"; the rest fall under Art. 3(2). | **refuted** |
| Every trust service provider is essential | Dir. Art. 3(1)(b), 3(1)(a), 3(2) | Point (b) names "qualified trust service providers" only. | **refuted** |
| An Annex II entity becomes essential by size alone | Dir. Art. 3(1)(a) | Point (a) is limited to "entities of a type referred to in Annex I". | **refuted** |

Notes, as a ladder (a reading of the rows above):

| Entity | Micro or small | Medium | Large (exceeds the medium ceilings) | Basis |
|---|---|---|---|---|
| Annex I type, general rule | out, unless Art. 2(2)(b) to (f) or 2(3) | important | essential | Art. 2(1), 3(1)(a), 3(2) |
| Annex II type | out, unless Art. 2(2)(b) to (e) or 2(3) | important | important (essential only if identified, Art. 3(1)(e)) | Art. 2(1), 3(2) |
| Qualified trust service provider, TLD name registry, DNS service provider | essential | essential | essential | Art. 2(2)(a), 3(1)(b) |
| Non-qualified trust service provider | important | important | essential | Art. 2(2)(a)(ii), 3(1)(a), 3(2) |
| Public electronic communications provider | important | **essential** | essential | Art. 2(2)(a)(i), 3(1)(c), 3(1)(a), 3(2) |
| Cloud, data centre, CDN, IXP provider; MSP, MSSP | out | important | essential | Art. 2(1), 3(1)(a), 3(2) |
| Central-government public administration | essential | essential | essential | Art. 2(2)(f)(i), 3(1)(d) |
| Regional public administration meeting the Art. 2(2)(f)(ii) test | important | important | important under Art. 3(2); whether Art. 3(1)(a) can reach a regional entity above the ceilings is not settled by the text read here | Art. 2(2)(f)(ii), 3(2) |
| Critical entity under Directive (EU) 2022/2557 | essential | essential | essential | Art. 2(3), 3(1)(f) |
| Registrar or reseller only | in scope, neither class | same | same | Art. 2(4), 3(3) |

The public electronic communications row is the inverted ladder: the medium rung,
which makes an ordinary Annex I entity important, makes a telecoms provider
essential.

## E. Annexes I and II, and the definitions that decide the type

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

| Claim | Citation | Verbatim (EN, as published) | Verdict |
|---|---|---|---|
| Annex I, eleven sectors of high criticality | Annex I, title and sector column, pp. 143–146 | "SECTORS OF HIGH CRITICALITY": 1 "Energy", 2 "Transport", 3 "Banking", 4 "Financial market infrastructures", 5 "Health", 6 "Drinking water", 7 "Waste water", 8 "Digital infrastructure", 9 "ICT service management (business-to-business)", 10 "Public administration", 11 "Space" | verified |
| Sector 8, digital infrastructure: nine types | Annex I, point 8, p. 145 | "— Internet Exchange Point providers — DNS service providers, excluding operators of root name servers — TLD name registries — Cloud computing service providers — Data centre service providers — Content delivery network providers — Trust service providers — Providers of public electronic communications networks — Providers of publicly available electronic communications services" | verified |
| Sector 9, ICT service management (B2B): two types | Annex I, point 9, p. 145 | "— Managed service providers — Managed security service providers" | verified |
| Sector 10, public administration: central and regional only | Annex I, point 10, p. 146 | "— Public administration entities of central governments as defined by a Member State in accordance with national law — Public administration entities at regional level as defined by a Member State in accordance with national law" | verified |
| Critical medical devices and pharmaceutical manufacturing are Annex I (health), not Annex II | Annex I, point 5, p. 145 | "Entities manufacturing basic pharmaceutical products and pharmaceutical preparations referred to in section C division 21 of NACE Rev. 2" / "Entities manufacturing medical devices considered to be critical during a public health emergency (public health emergency critical devices list) within the meaning of Article 22 of Regulation (EU) 2022/123 of the European Parliament and of the Council" | verified |
| Annex II, seven other critical sectors | Annex II, title and sector column, pp. 148–149 | "OTHER CRITICAL SECTORS": 1 "Postal and courier services", 2 "Waste management", 3 "Manufacture, production and distribution of chemicals", 4 "Production, processing and distribution of food", 5 "Manufacturing", 6 "Digital providers", 7 "Research" | verified |
| Manufacturing: medical devices and IVDs other than the Annex I critical ones | Annex II, point 5(a), p. 148 | "Manufacture of medical devices and in vitro diagnostic medical devices": "Entities manufacturing medical devices as defined in Article 2, point (1), of Regulation (EU) 2017/745 of the European Parliament and of the Council, and entities manufacturing in vitro diagnostic medical devices as defined in Article 2, point (2), of Regulation (EU) 2017/746 of the European Parliament and of the Council with the exception of entities manufacturing medical devices referred to in Annex I, point 5, fifth indent, of this Directive" | verified |
| Manufacturing: NACE Rev. 2 divisions C26 to C30 | Annex II, point 5(b) to (f), p. 148 | (b) "Manufacture of computer, electronic and optical products": "Undertakings carrying out any of the economic activities referred to in section C division 26 of NACE Rev. 2"; (c) "Manufacture of electrical equipment": "… section C division 27 of NACE Rev. 2"; (d) "Manufacture of machinery and equipment n.e.c.": "… section C division 28 of NACE Rev. 2"; (e) "Manufacture of motor vehicles, trailers and semi-trailers": "… section C division 29 of NACE Rev. 2"; (f) "Manufacture of other transport equipment": "… section C division 30 of NACE Rev. 2" | verified |
| Digital providers: three types, all Annex II | Annex II, point 6, p. 149 | "— Providers of online marketplaces — Providers of online search engines — Providers of social networking services platforms" | verified |
| Research | Annex II, point 7, p. 149 | "Research organisations" | verified |
| Entities providing domain name registration services are an Annex I or II type | Annexes I and II, pp. 143–149 | Not listed in either Annex (compare sector 8 above). | **refuted** |
| Online marketplaces, search engines and social networks are digital infrastructure | Annex I, point 8; Annex II, point 6 | They are Annex II "Digital providers", not Annex I "Digital infrastructure". | **refuted** |

Definitions that decide whether an entity is of a given type (Art. 6):

| Claim | Citation | Verbatim (EN, as published) | Verdict |
|---|---|---|---|
| DNS service provider: public recursive or third-party authoritative resolution, root servers excluded | Art. 6(20), p. 113 | "‘DNS service provider’ means an entity that provides: (a) publicly available recursive domain name resolution services for internet end-users; or (b) authoritative domain name resolution services for third-party use, with the exception of root name servers;" | verified |
| TLD name registry: own-use TLDs excluded | Art. 6(21), p. 113 | "‘top-level domain name registry’ or ‘TLD name registry’ means an entity which has been delegated a specific TLD and is responsible for administering the TLD … but excluding situations where TLD names are used by a registry only for its own use;" | verified |
| Trust service provider and qualified trust service provider are the eIDAS notions | Art. 6(25) and 6(27), p. 113 | "‘trust service provider’ means a trust service provider as defined in Article 3, point (19), of Regulation (EU) No 910/2014;" / "‘qualified trust service provider’ means a qualified trust service provider as defined in Article 3, point (20), of Regulation (EU) No 910/2014;" | verified |
| Cloud computing service | Art. 6(30), p. 113 | "‘cloud computing service’ means a digital service that enables on-demand administration and broad remote access to a scalable and elastic pool of shareable computing resources, including where such resources are distributed across several locations;" | verified |
| Data centre service | Art. 6(31), p. 114 | "‘data centre service’ means a service that encompasses structures, or groups of structures, dedicated to the centralised accommodation, interconnection and operation of IT and network equipment providing data storage, processing and transport services together with all the facilities and infrastructures for power distribution and environmental control;" | verified |
| Content delivery network | Art. 6(32), p. 114 | "‘content delivery network’ means a network of geographically distributed servers for the purpose of ensuring high availability, accessibility or fast delivery of digital content and services to internet users on behalf of content and service providers;" | verified |
| Managed service provider | Art. 6(39), p. 114 | "‘managed service provider’ means an entity that provides services related to the installation, management, operation or maintenance of ICT products, networks, infrastructure, applications or any other network and information systems, via assistance or active administration carried out either on customers’ premises or remotely;" | verified |
| Managed security service provider | Art. 6(40), p. 114 | "‘managed security service provider’ means a managed service provider that carries out or provides assistance for activities relating to cybersecurity risk management;" | verified |
| Research organisation: educational institutions excluded | Art. 6(41), p. 114 | "‘research organisation’ means an entity which has as its primary goal to conduct applied research or experimental development with a view to exploiting the results of that research for commercial purposes, but which does not include educational institutions." | verified |

Notes:

- "Digital infrastructure" (Annex I, can be essential by size) and "Digital
  providers" (Annex II, at most important by size) are different sectors. A
  questionnaire that merges them misclassifies large marketplaces, search engines
  and social networks as essential.
- Manufacturing is Annex II and therefore never essential by size alone. Two
  manufacturing activities sit in Annex I instead: pharmaceutical manufacturing
  (NACE C21) and medical devices on the public health emergency critical devices
  list, which Annex II point 5(a) excludes by cross-reference to Annex I, point 5,
  fifth indent.
- An organisation running DNS for its own domains, or a recursive resolver for its
  own staff, is not a DNS service provider under Art. 6(20): the definition
  requires "publicly available" recursive resolution "for internet end-users", or
  authoritative resolution "for third-party use".

## F. Recommendation 2003/361/EC: the ceilings, and how the figures are built

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

| Claim | Citation | Verbatim (EN, as published) | Verdict |
|---|---|---|---|
| SME ceilings: headcount, and one of two financial ceilings ("and/or") | Rec. Annex Art. 2(1), OJ L 124 p. 39 | "The category of micro, small and medium-sized enterprises (SMEs) is made up of enterprises which employ fewer than 250 persons and which have an annual turnover not exceeding EUR 50 million, and/or an annual balance sheet total not exceeding EUR 43 million." | verified |
| Small enterprise ceilings | Rec. Annex Art. 2(2), p. 39 | "Within the SME category, a small enterprise is defined as an enterprise which employs fewer than 50 persons and whose annual turnover and/or annual balance sheet total does not exceed EUR 10 million." | verified |
| Microenterprise ceilings | Rec. Annex Art. 2(3), p. 39 | "Within the SME category, a microenterprise is defined as an enterprise which employs fewer than 10 persons and whose annual turnover and/or annual balance sheet total does not exceed EUR 2 million." | verified |
| A turnover above EUR 10 million on its own makes an enterprise medium-sized | Rec. Annex Art. 2(2), p. 39 | The small-enterprise test reads "annual turnover and/or annual balance sheet total does not exceed EUR 10 million": an enterprise under 50 persons whose balance sheet total stays at or under EUR 10 million is small whatever its turnover. | **refuted** |
| Public-body rule (disapplied for NIS2 by Dir. Art. 2(1), second subpara.) | Rec. Annex Art. 3(4), p. 40 | "Except in the cases set out in paragraph 2, second subparagraph, an enterprise cannot be considered an SME if 25 % or more of the capital or voting rights are directly or indirectly controlled, jointly or individually, by one or more public bodies." | verified |
| Which figures: latest approved accounts, annual basis, turnover net of VAT | Rec. Annex Art. 4(1), p. 40 | "The data to apply to the headcount of staff and the financial amounts are those relating to the latest approved accounting period and calculated on an annual basis. They are taken into account from the date of closure of the accounts. The amount selected for the turnover is calculated excluding value added tax (VAT) and other indirect taxes." | verified |
| Status changes only after the ceilings are crossed in **two consecutive accounting periods** | Rec. Annex Art. 4(2), p. 40 | "Where, at the date of closure of the accounts, an enterprise finds that, on an annual basis, it has exceeded or fallen below the headcount or financial ceilings stated in Article 2, this will not result in the loss or acquisition of the status of medium-sized, small or microenterprise unless those ceilings are exceeded over two consecutive accounting periods." | verified (the text says accounting periods, not years) |
| New enterprises: a bona fide estimate | Rec. Annex Art. 4(3), p. 40 | "In the case of newly established enterprises whose accounts have not yet been approved, the data to apply is to be derived from a bona fide estimate made in the course of the financial year." | verified |
| Headcount is counted in annual work units | Rec. Annex Art. 5, p. 40 | "The headcount corresponds to the number of annual work units (AWU), i.e. the number of persons who worked full-time within the enterprise in question or on its behalf during the entire reference year under consideration." … "Apprentices or students engaged in vocational training with an apprenticeship or vocational training contract are not included as staff. The duration of maternity or parental leaves is not counted." | verified |
| Autonomous enterprise: its own accounts only | Rec. Annex Art. 6(1), p. 40 | "In the case of an autonomous enterprise, the data, including the number of staff, are determined exclusively on the basis of the accounts of that enterprise." | verified |
| Partner enterprises aggregated pro rata, linked enterprises at 100 % | Rec. Annex Art. 6(2), second and third subparas., p. 41 | "To the data referred to in the first subparagraph are added the data of any partner enterprise of the enterprise in question situated immediately upstream or downstream from it. Aggregation is proportional to the percentage interest in the capital or voting rights (whichever is greater)." … "To the data referred to in the first and second subparagraph is added 100 % of the data of any enterprise, which is linked directly or indirectly to the enterprise in question, where the data were not already included through consolidation in the accounts." | verified |
| Partner from 25 %; linked from a majority of voting rights (first of four tests) | Rec. Annex Art. 3(2) and 3(3)(a), p. 39 | "an enterprise (upstream enterprise) holds, either solely or jointly with one or more linked enterprises within the meaning of paragraph 3, 25 % or more of the capital or voting rights of another enterprise (downstream enterprise)." / "(a) an enterprise has a majority of the shareholders' or members' voting rights in another enterprise;" | verified |

The Commission's own reading of the "and/or", **secondary source**: *User guide
to the SME Definition*, European Commission (DG GROW), Publications Office of the
European Union, 2020, PDF ISBN 978-92-79-69902-3, doi:10.2873/255862, retrieved
2026-10-23 from
https://ec.europa.eu/docsroom/documents/42921/attachments/1/translations/en/renditions/pdf
(the link serves the file from `webgate.ec.europa.eu/circabc-ewpp`; 60 pages,
read with `pdftotext`).

| Claim | Citation | Verbatim (EN) | Verdict |
|---|---|---|---|
| The guide has no legal force; the Recommendation is the sole authentic basis | User guide, inside cover (PDF p. 2) | "It does not have any legal force and does not bind the Commission in any way. Commission Recommendation 2003/361/EC, as published in the Official Journal of the European Union L 124, p. 36 of 20 May 2003, is the sole authentic basis for determining the conditions regarding qualification as an SME." | secondary, quoted accurately |
| Headcount ceiling mandatory; either financial ceiling suffices | User guide, p. 11 (PDF p. 13) | "Meeting the staff headcount criterion is mandatory in order to be considered an SME. However, an enterprise may choose to meet either the turnover or the balance sheet total ceiling. It does not need to satisfy both requirements and may exceed one of them without impact on its SME status." | secondary, quoted accurately |
| Headcount decides the category too | User guide, p. 12 (PDF p. 14) | "The staff headcount is a compulsory criterion for determining whether an enterprise can be considered an SME and, if so, in which category the SME falls. If an enterprise does not meet it, it cannot be considered an SME." | secondary, quoted accurately |

Notes:

- Thresholds on staff are strict ("fewer than"); thresholds on money are
  inclusive ("not exceeding", "does not exceed").
- The Recommendation defines the SME category (Art. 2(1)) and, within it, small
  (Art. 2(2)) and micro (Art. 2(3)) enterprises. "Medium-sized" is the SME
  category minus the small one. The boolean form is in the last section.
- A scoping questionnaire that asks only for the organisation's own headcount and
  turnover does not apply Art. 6(2): a 20-person subsidiary that is linked to a
  large group carries 100 % of the group's linked data. Recital 16 (section G)
  lets Member States take an entity's independence into account; that is a
  national choice, not a default.

## G. Recitals 7, 15, 16 and 28

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

| Claim | Citation | Verbatim (EN, as published), one sentence | Verdict |
|---|---|---|---|
| The size cap is the uniform scope criterion | Recital 7, OJ L 333 pp. 81–82 | "That criterion should consist of the application of a size-cap rule, whereby all entities which qualify as medium-sized enterprises under Article 2 of the Annex to Commission Recommendation 2003/361/EC, or exceed the ceilings for medium-sized enterprises provided for in paragraph 1 of that Article, and which operate within the sectors and provide the types of service or carry out the activities covered by this Directive fall within its scope." | verified |
| The two classes reflect criticality and size | Recital 15, p. 83 | "Entities falling within the scope of this Directive for the purpose of compliance with cybersecurity risk-management measures and reporting obligations should be classified into two categories, essential entities and important entities, reflecting the extent to which they are critical as regards their sector or the type of service they provide, as well as their size." | verified |
| Member States may weigh an entity's independence from its partner or linked enterprises | Recital 16, p. 83 | "In order to avoid entities that have partner enterprises or that are linked enterprises being considered to be essential or important entities where this would be disproportionate, Member States are able to take into account the degree of independence an entity enjoys in relation to its partner or linked enterprises when applying Article 6(2) of the Annex to Recommendation 2003/361/EC." | verified |
| DORA governs financial entities instead | Recital 28, p. 85 | "Member States should therefore not apply the provisions of this Directive on cybersecurity risk-management and reporting obligations, and supervision and enforcement, to financial entities covered by Regulation (EU) 2022/2554." | verified |

Notes: recital 7 has a second sentence, not quoted here, on small enterprises
and microenterprises that fulfil specific criteria indicating a key role.
Recitals 16 and 28 (here) and 8, 11 and 12 (Exits section) were not in the
brief; they bear directly on the size test, the DORA articulation and the exits.

## Exits and articulation with other Union acts

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

The provisions a prospect checks first, because they are the way out.

| Claim | Citation | Verbatim (EN, as published) | Verdict |
|---|---|---|---|
| Public administration in national security, public security, defence or law enforcement is outside the Directive | Dir. Art. 2(7), p. 109 | "This Directive does not apply to public administration entities that carry out their activities in the areas of national security, public security, defence or law enforcement, including the prevention, investigation, detection and prosecution of criminal offences." | verified |
| Member States may exempt entities in those areas, or serving only those administrations, from Art. 21 or 23, and if exclusively so, also from Art. 3 and 27 | Dir. Art. 2(8), p. 109 | "Member States may exempt specific entities which carry out activities in the areas of national security, public security, defence or law enforcement, … or which provide services exclusively to the public administration entities referred to in paragraph 7 of this Article, from the obligations laid down in Article 21 or 23 with regard to those activities or services." … "Where the entities carry out activities or provide services exclusively of the type referred to in this paragraph, Member States may decide also to exempt those entities from the obligations laid down in Articles 3 and 27." | verified |
| The two exits above never apply to a trust service provider | Dir. Art. 2(9), p. 109 | "Paragraphs 7 and 8 shall not apply where an entity acts as a trust service provider." | verified |
| Art. 2(7) reaches administrations whose activities are predominantly in those areas; regulators are not law enforcement | Recital 8, p. 82 | "The exclusion of public administration entities from the scope of this Directive should apply to entities whose activities are predominantly carried out in the areas of national security, public security, defence or law enforcement, including the prevention, investigation, detection and prosecution of criminal offences." … "For the purposes of this Directive, entities with regulatory competences are not considered to be carrying out activities in the area of law enforcement and are therefore not excluded on that ground from the scope of this Directive." | verified |
| Trust services used exclusively within closed systems are outside | Recital 11, p. 82 | "In line with the exclusion of certain specific services from Regulation (EU) No 910/2014, this Directive should not apply to the provision of trust services that are used exclusively within closed systems resulting from national law or from agreements between a defined set of participants." | verified |
| Postal and courier: transport not tied to a step of the postal chain is outside | Recital 12, p. 83 | "Transport services that are not undertaken in conjunction with one of those steps should be excluded from the scope of postal services." | verified |
| Entities exempted from DORA under its Art. 2(4) are outside NIS2 too | Dir. Art. 2(10), p. 109 | "This Directive does not apply to entities which Member States have exempted from the scope of Regulation (EU) 2022/2554 in accordance with Article 2(4) of that Regulation." | verified |
| National law may go further than the Directive, within Union law | Dir. Art. 5, p. 111 | "This Directive shall not preclude Member States from adopting or maintaining provisions ensuring a higher level of cybersecurity, provided that such provisions are consistent with Member States’ obligations laid down in Union law." | verified |
| Sector-specific Union acts with at least equivalent requirements displace NIS2's measures, reporting and supervision | Dir. Art. 4(1), p. 111 | "Where sector-specific Union legal acts require essential or important entities to adopt cybersecurity risk-management measures or to notify significant incidents and where those requirements are at least equivalent in effect to the obligations laid down in this Directive, the relevant provisions of this Directive, including the provisions on supervision and enforcement laid down in Chapter VII, shall not apply to such entities." | verified |
| Judiciary, parliaments and central banks are not public administration entities; four cumulative criteria | Dir. Art. 6(35), p. 114 | "‘public administration entity’ means an entity recognised as such in a Member State in accordance with national law, not including the judiciary, parliaments or central banks, which complies with the following criteria: (a) it is established for the purpose of meeting needs in the general interest and does not have an industrial or commercial character; (b) it has legal personality or is entitled by law to act on behalf of another entity with legal personality; (c) it is financed, for the most part, by the State, regional authorities or by other bodies governed by public law, is subject to management supervision by those authorities or bodies, or has an administrative, managerial or supervisory board, more than half of whose members are appointed by the State, regional authorities or by other bodies governed by public law; (d) it has the power to address to natural or legal persons administrative or regulatory decisions affecting their rights in the cross-border movement of persons, goods, services or capital;" | verified |
| Root name servers are not DNS service providers; own-use TLDs are not TLD registries; educational institutions are not research organisations | Dir. Art. 6(20), 6(21), 6(41) | See section E: "with the exception of root name servers" / "but excluding situations where TLD names are used by a registry only for its own use" / "but which does not include educational institutions" | verified |
| Exclusions inside Annex I: water, waste water, road authorities, space | Annex I, points 2(d) (p. 144), 6 and 7 (p. 145), 11 (p. 146) | "excluding distributors for which distribution of water for human consumption is a non-essential part of their general activity of distributing other commodities and goods" / "excluding undertakings for which collecting, disposing of or treating urban waste water, domestic waste water or industrial waste water is a non-essential part of their general activity" / "responsible for traffic management control, excluding public entities for which traffic management or the operation of intelligent transport systems is a non-essential part of their general activity" / "that support the provision of space-based services, excluding providers of public electronic communications networks" | verified |
| Exclusions inside Annex II: waste management as a side activity, food retail | Annex II, points 2 and 4, p. 148 | "excluding undertakings for whom waste management is not their principal economic activity" / "Food businesses as defined in Article 3, point (2), of Regulation (EC) No 178/2002 of the European Parliament and of the Council which are engaged in wholesale distribution and industrial production and processing" | verified |

Notes:

- Art. 2(9) is the trap inside the trap: a defence or law-enforcement body that
  also acts as a trust service provider stays in scope.
- Annex I points 3 (credit institutions) and 4 (operators of trading venues,
  central counterparties) name entities that may also be financial entities under
  Regulation (EU) 2022/2554. Where they are, recital 28 says the NIS2
  risk-management, reporting, supervision and enforcement provisions should not
  be applied to them, and Art. 4(1) is the operative rule. Which entities DORA
  covers is set by DORA itself, which was not read for this file. A classifier
  that returns "essential, NIS2 obligations" for a DORA-covered entity without
  saying so misleads.
- Art. 4(2), not quoted here, sets what counts as equivalent: risk-management
  measures at least equivalent in effect to Art. 21(1) and (2), or incident
  notification at least equivalent in effect to Art. 23(1) to (6) together with
  immediate access to the notifications for the CSIRTs, competent authorities or
  single points of contact.

## Pending, not law: COM(2026) 13 would rewrite Art. 2(2)(a)(iii) and Art. 3(1)(a) and (b)

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=docs; guard=none -->

Commission proposal for a Directive amending Directive (EU) 2022/2555 "as
regards simplification measures and alignment with the [Proposal for the
Cybersecurity Act 2]", COM(2026) 13 final, Strasbourg, 20.1.2026, procedure
2026/0012(COD), CELEX 52026PC0013,
https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026PC0013. On
2026-10-23 the EUR-Lex procedure page
(https://eur-lex.europa.eu/procedure/EN/2026_12) shows it as **"Ongoing"**, with
two steps listed (the Commission proposal, an opinion of the Economic and Social
Committee), and the Directive's own page lists no amending act. **Nothing in this
section is law. It must not feed any configuration.** It is recorded because a
fix to the scoping engine should know which of today's rules are under review.

| What the proposal would change | Citation | Verbatim (EN, proposal text) | Verdict |
|---|---|---|---|
| DNS service providers would leave the size-independent list; EU Digital Identity Wallet and European Business Wallet providers would join it | COM(2026) 13, Art. 1(1)(a) | "(i) point (iii) is replaced by the following: ‘(iii) ‘top-level domain name registries;’;" … "the following points (iv) and (v) are added: ‘(iv) providers of European Digital Identity Wallets as provided in in Regulation (EU) No 910/2014;" | verified as proposal text, not law |
| Annex I entities would be essential only above the small mid-cap ceilings; DNS providers would leave Art. 3(1)(b) | COM(2026) 13, Art. 1(2)(a)(i) | "‘(a) entities of a type referred to in Annex I which exceed the ceilings for small mid-cap enterprises;" / "‘(b) qualified trust service providers, providers of European Digital Identity Wallets, providers of European Business Wallets and top-level domain name registries, regardless of their size;’;" | verified as proposal text, not law |
| Stated intent for DNS | COM(2026) 13, recital 2 | "the general size-cap rule set out in Directive (EU) 2022/2555, whereby all entities which qualify as medium-sized enterprises under Article 2 of the Annex to Commission Recommendation 2003/361/EC, or exceed the ceilings for medium-sized enterprises provided for in paragraph 1 of that Article, fall within the scope of Directive (EU) 2022/2555, should be applied to Domain Name System service providers." | verified as proposal text, not law |

The proposal also inserts an Art. 2(3a) and an Art. 3(1)(h) on strategic dual-use
infrastructure, and its Annex amends Annex I points 1(a) (producers whose total
generation capacity does not exceed 1 MW excluded), 1(e) (hydrogen), 2(d)
(intelligent transport systems service providers), 5 (healthcare providers) and
8 (three new digital-infrastructure types: providers of European Digital Identity
Wallets, providers of European Business Wallets, and "Operators of submarine data
transmission infrastructure where they are not covered as another type of
entity"), and Annex II point 3 (chemicals). The small mid-cap ceilings come from
Commission Recommendation (EU) 2025/1099, which was not read for this file.

## Reading for a scoping engine

<!-- meta: theme=scoping; type=reference; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=none -->

Derived from the quotes above; each line names its article. Union law only:
apply the national file first where one exists.

**1. Size test (Recommendation, Annex Art. 2, with Art. 3 to 6).** Inputs: `S` =
staff in annual work units (Art. 5); `T` = annual turnover net of VAT (Art. 4(1));
`B` = annual balance sheet total; all from the latest approved accounts on an
annual basis (Art. 4(1)) or a bona fide estimate for a new enterprise (Art. 4(3));
own accounts only if autonomous (Art. 6(1)), otherwise plus partner data pro rata
and linked data at 100 % (Art. 6(2)); the public-body rule of Art. 3(4) disapplied
(Dir. Art. 2(1), second subpara.).

```
SME    = S < 250  AND (T <= 50 000 000 OR B <= 43 000 000)        Art. 2(1)
small  = S < 50   AND (T <= 10 000 000 OR B <= 10 000 000)        Art. 2(2)   (micro is a subset)
micro  = S < 10   AND (T <=  2 000 000 OR B <=  2 000 000)        Art. 2(3)
large  = NOT SME  = S >= 250 OR (T > 50 000 000 AND B > 43 000 000)
         ("exceed the ceilings for medium-sized enterprises", Dir. Art. 2(1), 3(1)(a))
medium = SME AND NOT small

Dir. Art. 2(1) size condition = medium OR large = NOT small
                              = S >= 50 OR (T > 10 000 000 AND B > 10 000 000)
```

A status changes only when the ceilings are crossed over two consecutive
accounting periods (Art. 4(2)). Worked cases: 30 AWU, T 12M, B 5M is small (out
of Art. 2(1)); 30 AWU, T 12M, B 11M is medium; 100 AWU, T 60M, B 30M is medium;
100 AWU, T 60M, B 45M is large; 260 AWU is large whatever the money.

**2. Size-independent types under Art. 2(2)(a), exhaustively:** (i) providers of
public electronic communications networks or of publicly available electronic
communications services; (ii) trust service providers, qualified or not
(trust services used exclusively within closed systems aside, recital 11);
(iii) top-level domain name registries and DNS service providers (Art. 6(20):
publicly available recursive resolution for internet end-users, or authoritative
resolution for third-party use; root name servers excepted). Nothing else.
Cloud computing, data centre, CDN and IXP providers, MSPs, MSSPs and the Annex II
digital providers are size-tested. The other size-independent grounds sit
outside point (a): Art. 2(2)(b) to (e) (identification by a Member State),
2(2)(f) (central government; regional on a risk-based assessment), 2(3) (CER
critical entities), 2(4) (domain name registration services), 2(5) (optional:
local public administration, education institutions).

**3. Essential entities under Art. 3(1), exhaustively:** (a) Annex I types that
exceed the medium ceilings, i.e. large (never Annex II by size); (b) qualified
trust service providers, TLD name registries and DNS service providers, at any
size; (c) public electronic communications providers that qualify as
medium-sized; (d) central-government public administration (Art. 2(2)(f)(i));
(e) Annex I or II types a Member State identifies as essential under Art. 2(2)(b)
to (e); (f) critical entities under Directive (EU) 2022/2557; (g) where the Member
State so provides, entities it identified before 16 January 2023 as operators of
essential services. Every other in-scope entity of an Annex I or II type is
important (Art. 3(2)). Entities providing domain name registration services and
nothing else are in scope but in neither class (Art. 2(4), 3(3)).

**4. The two inverted cases.** A **non-qualified trust service provider** is in
scope at any size (Art. 2(2)(a)(ii)); it is essential only when large, because
trust service providers are an Annex I type (Art. 3(1)(a)); otherwise it is
important (Art. 3(2)). A **micro or small public electronic communications
provider** is in scope (Art. 2(2)(a)(i)) and important (Art. 3(2)): Art. 3(1)(c)
makes the provider essential from the medium rung, and Art. 3(1)(a) keeps it
essential when large.

**5. What a classifier must ask to be exhaustive at Union level:** whether the
entity is linked to or a partner of other enterprises (Rec. Art. 6(2), recital 16);
for public administration, which level (central, regional, local) and whether it
is the judiciary, a parliament, a central bank or a national-security, defence or
law-enforcement body (Art. 6(35), 2(7), recital 8), and whether it acts as a
trust service provider (Art. 2(9)); for a trust service provider, whether its
services are used exclusively within closed systems (recital 11); for DNS, whether the service is public or for third parties
(Art. 6(20)); whether it is a DORA financial entity (Art. 4(1), 2(10), recital 28);
whether it has been identified as a CER critical entity (Art. 2(3)); whether it
provides domain name registration services (Art. 2(4)); and whether it is
"Digital infrastructure" (Annex I) or a "Digital provider" (Annex II).

## Defect: cloud, data-centre and CDN providers treated as size-independent, and the SME ceilings read with "and" (found 2026-10-22, fixed 2026-10-23)

<!-- meta: theme=scoping; type=scope-error,test-pinned; date=2026-10-23; surfaces=data,ui,marketing,prompt,mcp; guard=packages/regulatory-data/test/scoping.test.ts,apps/web/test/diagnostic-any-size-lists.test.ts -->

What the product asserted until the commits that carry this section. The first
two commits corrected the engine, the prompts, the MCP tool, the public scope
checker, the five national diagnostic widgets, the country pages and the
homepage FAQ; the market landings and feature pages (DE, FR, IT, PT, PL, BE),
the training courses (which need a reseed) and a handful of minor strings are
corrected in the follow-up pull request listed at the end of this section.

| Surface | What it said | What the text says |
|---|---|---|
| `packages/regulatory-data/src/scoping.ts` (`SPECIAL_CATEGORY_QUESTION_IDS`) | cloud computing, data centre and CDN providers "in scope regardless of size under Article 2(2)(a)" | Art. 2(2)(a) names public e-communications providers, trust service providers, TLD registries and DNS providers, and nobody else (section B) |
| same file, special-category branch | DNS, TLD **and public e-communications providers** "always essential under Article 3(1)" | Art. 3(1)(c): essential when they "qualify as medium-sized enterprises"; Art. 3(2): otherwise important (section D) |
| same file, `classifySize` | medium on turnover alone above EUR 10 M; large on turnover alone above EUR 50 M | Annex Art. 2: "annual turnover … and/or … balance sheet total"; one financial ceiling suffices, the headcount ceiling is mandatory (section F) |
| same file, order of checks | the size exit ran before the public-administration rule | Art. 2(2)(f): public administration regardless of size |
| `apps/ai-service/src/lib/auto-scoping-prompt.ts`, `packages/prompts/src/templates/classification.ts` | the same list and the same "and" | sections B, D, F |
| `/tools/nis2-scope-checker` (own classifier), diagnostic widgets DE, FR, IT, PT, PL, eight sentences in `countries-seo.ts`, the DE and PT localized fiches | "DNS, TLD, cloud, data centre, CDN, trust services: in scope regardless of size", answered "essential" | sections B and D |

Effect measured on 2026-10-23: of the 58 scoping assessments stored in
production, one verdict changes under the corrected engine (a 10-person Polish
ICT consultancy with a cloud flag, from important to out of scope). The
Slovenian sign-up of 2026-10-22 (5 staff, digital infrastructure) would have
been told "in scope, important" had it submitted.

Guards: the Recommendation matrix and the Article 2(2)(a) matrix in
`packages/regulatory-data/test/scoping.test.ts`; the five widgets' lists in
`apps/web/test/diagnostic-any-size-lists.test.ts`; the public checker's case
table in `apps/web/test/scope-checker-classify.test.ts`.

Corrected by the follow-up pull request #760
(`fix/scoping-copy-market-pages-and-training`, 2026-10-23): the market pages
and landings (DE, FR, IT, PT, PL, BE), `apps/web/src/lib/countries/italy.ts`
and `portugal.ts`, the country SEO fiches in `apps/web/src/lib/countries-seo.ts`
(worked cases re-sized or re-classed: a 120-person utility and a 150-person
distributor are important, not essential), the training courses (curriculum
CHANGELOG v1.20.1; reseed required), the Italian fine citation (art. 38 c. 9
lett. a)/b) on the pages, in `misure-acn.yaml` and in the in-app strings; the
accessory incapacity is c. 6 and the registration-failure bands c. 10-11), the
"Annex I (essential) / Annex II (important)" labels on the public checker page,
the country pages and the remediation prompt
`apps/ai-service/src/lib/remediation-prompt.ts`, and the minor in-app strings
listed above; the tests that carried the old wording are re-pinned.

Still open after #760 (declared, not forgotten):

- The five national diagnostic widgets
  (`apps/web/src/components/diagnostic/{de,fr,it,pt,pl}-config.ts`) ask for
  turnover but not for the balance sheet, so their lower bound is
  turnover-only: a 30-person company with EUR 12 M turnover and a EUR 5 M
  balance sheet is told it is medium. The missing input is disclosed only on
  the large branch. The public checker (`scope-checker-tool.tsx`) asks no
  balance sheet either, but since 2026-10-30 it runs the engine and, on every
  branch where a balance sheet would change its verdict, names the classes one
  could give: that company is told it is out of scope or important depending
  on its balance sheet.
- The national scope trees
  `packages/regulatory-data/src/nis2-mappings/scope/{de,fr,it,pt,be}.yaml`
  still encode the old lists; `getScope()` in the mappings loader is exercised
  by `packages/regulatory-data/test/nis2-mappings-loader.test.ts` only, no app
  calls it.
- Not modelled by the engine on any version: domain-name registrars (in
  scope, no class, Art. 2(4) and 3(3)), CER critical entities (Art. 2(3),
  3(1)(f)), linked and partner enterprise aggregation (Rec. Annex Art. 6(2)),
  the Polish MSSP rule (UKSC art. 5 ust. 1 pkt 3, kluczowy from small size,
  also unstated on the Polish page); the central/regional level of public
  administration is asked, not known.
- The stale `apps/web/src/lib/i18n/translations.ts.orig` and the
  `tools/es-i18n/chunks` extracts, read by nothing, still carry the old
  sentences.

## Court of Justice referral of Ireland, Spain, France and the Netherlands (8 July 2026)

<!-- meta: theme=statute; type=reference,status-error; date=2026-10-28; surfaces=data,marketing,ui,prompt; guard=packages/regulatory-data/test/nis2-transposition-status.test.ts -->

- **Source read:** European Commission, Shaping Europe's digital future,
  "Commission refers Ireland, Spain, France and the Netherlands to the Court of
  Justice for failing to transpose the rules on cybersecurity", publication
  08 July 2026, last update 9 July 2026.
  https://digital-strategy.ec.europa.eu/en/news/commission-refers-ireland-spain-france-and-netherlands-court-justice-failing-transpose-rules
- **Retrieved + read:** 2026-10-28 (page text extracted directly; quotes below
  are verbatim).

| Fact | Verbatim (official) | Status |
|---|---|---|
| The decision and the four Member States | "The European Commission has decided to refer Ireland, Spain, France and the Netherlands to the Court of Justice of the European Union for failing to notify measures transposing the NIS2 Directive on securing network and information systems (Directive (EU) 2022/2555) into national law." | ✅ |
| Why these four | "While most complied, Spain, France, Ireland and the Netherlands have yet to notify full transposition." | ✅ |
| What is asked of the Court | "The referrals include a request to the Court to impose financial sanctions, consisting of a lump sum and daily penalties until notification of complete transposition." | ✅ |
| The earlier steps | "The Commission sent letters of formal notice on 28 November 2024 and reasoned opinions on 7 May 2025." | ✅ |
| Case numbers | None on the page (no INFR reference per country). | n/a |

### What the product said until 2026-10-28

The tracker rows of the four countries said "directive deadline missed" (FR, ES,
IE) or "the Commission procedure is not verified as closed" (NL), and the France
and Spain country pages said "infringement procedure". Each was true when
written and stale for sixteen weeks: the referral is the step that changes what a
reader should expect, a judgment and financial penalties, and the weekly AI sweep
does not look for it. The four rows and both pages now cite it, and
`nis2-transposition-status.test.ts` fails if a row stops naming it.

The Netherlands was referred the day after its Eerste Kamer adopted the
Cyberbeveiligingswet (2026-07-07) and before the law commenced (2026-08-15).
The register, read later the same day (section below), shows the Commission
closed the Dutch case on 2026-10-01, so `infringementOpen` is false.

## NIS2 non-transposition infringement cases: the Commission's register, all member states (read 2026-10-28)

<!-- meta: theme=statute; type=reference,status-error; date=2026-10-28; surfaces=data; guard=packages/regulatory-data/test/nis2-transposition-status.test.ts -->

- **Source read:** European Commission, infringement decisions register,
  https://ec.europa.eu/implementing-eu-law/search-infringement-decisions/ ,
  through its JSON API (`POST /api/infringements` with
  `{"langCode":"EN","refId":"INFR(2024)0xxx"}`), one call per case, for the 24
  cases titled "Lack of transposition of Directive (EU) 2022/2555 on measures for
  a high common level of cybersecurity across the Union by <member state>".
- **Retrieved:** 2026-10-28. Belgium, Croatia and Italy have no such case.
- Every case opened with a formal notice on 27/11/2024; the reasoned opinions
  are dated 7/05/2025.

| Member state | Case | Status | Last decision |
|---|---|---|---|
| Austria | INFR(2024)0254 | closed | 1/10/2026 Closing of the case |
| Bulgaria | INFR(2024)0257 | closed | 1/10/2026 Closing of the case |
| Cyprus | INFR(2024)0259 | closed | 8/10/2025 Closing of the case |
| Czechia | INFR(2024)0261 | closed | 8/07/2026 Closing of the case |
| Denmark | INFR(2024)0265 | closed | 30/01/2026 Closing of the case |
| Estonia | INFR(2024)0267 | **open** | 7/05/2025 Reasoned opinion |
| Finland | INFR(2024)0272 | **open** | 7/05/2025 Reasoned opinion |
| France | INFR(2024)0274 | **open** | 8/07/2026 Referral to the Court of Justice (C-1089/26) |
| Germany | INFR(2024)0263 | **open** | 7/05/2025 Reasoned opinion |
| Greece | INFR(2024)0268 | closed | 12/02/2025 Closing of the case |
| Hungary | INFR(2024)0277 | closed | 1/10/2026 Closing of the case |
| Ireland | INFR(2024)0279 | **open** | 8/07/2026 Referral to the Court of Justice (C-1076/26) |
| Latvia | INFR(2024)0284 | closed | 30/01/2026 Closing of the case |
| Lithuania | INFR(2024)0280 | closed | 12/02/2025 Closing of the case |
| Luxembourg | INFR(2024)0282 | closed | 8/07/2026 Closing of the case |
| Malta | INFR(2024)0286 | closed | 8/10/2025 Closing of the case |
| Netherlands | INFR(2024)0288 | closed | 1/10/2026 Closing of the case |
| Poland | INFR(2024)0290 | closed | 1/10/2026 Closing of the case |
| Portugal | INFR(2024)0292 | **open** | 7/05/2025 Reasoned opinion |
| Romania | INFR(2024)0294 | closed | 8/10/2025 Closing of the case |
| Slovakia | INFR(2024)0300 | closed | 8/10/2025 Closing of the case |
| Slovenia | INFR(2024)0298 | closed | 30/01/2026 Closing of the case |
| Spain | INFR(2024)0270 | **open** | 8/07/2026 Referral to the Court of Justice (C-1080/26) |
| Sweden | INFR(2024)0296 | **open** | 7/05/2025 Reasoned opinion |

### What the tracker said until 2026-10-28

Seven rows disagreed with the register. Germany, Portugal, Sweden, Estonia and
Finland said no procedure was open, while each case is still active at the
reasoned-opinion stage, even where the national law has applied for months
(Germany since 2025-12-06, Portugal since 2026-04-03, Sweden since 2026-01-15,
Estonia since 2026-01-01). Austria and the Netherlands said a procedure was
open, while the Commission closed both cases on 2026-10-01; the Netherlands had
been referred to the Court of Justice on 2026-07-08 and the case was closed
after the Cyberbeveiligingswet applied. The tracker now carries the register's
status for every row, and the test pins it, with a clock: the snapshot must be
re-read within 90 days.

## Defect: three pages said "the class follows size, not the annex" (found and fixed 2026-10-29)

<!-- meta: theme=scoping; type=law-misread; date=2026-10-29; surfaces=marketing; guard=apps/web/test/country-greece-fiche.test.tsx -->

Found while writing the Greek fiches. The English chrome of every country
page (`apps/web/src/app/[locale]/eu/[country]/page.tsx`), the HowTo of the
scope checker (`apps/web/src/app/[locale]/tools/nis2-scope-checker/page.tsx`)
and the Austrian FAQ in `countries-seo.ts` said that the class, essential or
important, "follows size, not the annex". Section D above refutes the
reading: Art. 3(1)(a) is limited to "entities of a type referred to in Annex
I", so an Annex II entity is never essential by its size alone (row "An Annex
II entity becomes essential by size alone", refuted). The Greek law says the
same in its own words, art. 4 §1 α) of ν. 5160/2024 (greece.md, P0.2).

The sentence replaced one that equated Annex I with essential and Annex II
with important (#760); it corrected that error by overstating the opposite.
All three now say that the class depends on the annex and the size together,
and the guard fails on the old wording anywhere under `apps/web/src`.

## Articles 20 and 21(2) as the auditor pack cites them, in eleven languages (read 2026-10-29)

<!-- meta: theme=governance,supply-chain; type=reference; date=2026-10-29; surfaces=doc-gen; guard=apps/doc-gen/test/auditor-pack-locales.test.ts -->

The auditor pack (`apps/doc-gen/src/templates/auditor-pack.ts`) is three PDFs
an organisation hands to its management body and its auditor: a board report
anchored on Article 20(1), a gap assessment on Article 21(2), a supplier
register on Article 21(2)(d). It speaks the eleven product languages, and each
one uses the terms and the citation form of its own language version of the
Directive, not a translation of the English.

Source: the Official Journal PDF of each language version, OJ L 333,
27.12.2022, CELEX 32022L2555, at
`https://eur-lex.europa.eu/legal-content/<LANG>/TXT/PDF/?uri=CELEX:32022L2555`.
Article 20(1) is on page L 333/126, Article 20(2) and Article 21(1) to (4) on
L 333/127, in every version. EN, ES, PL, HR, EL and SL were downloaded on
2026-10-29 through the browser route of the access note above and read with
`pdftotext -layout`; DE, FR, IT, NL and PT are the extractions of the same PDFs
kept in `docs/research/eur-lex/`. The quotes are verbatim; "…" marks an
elision.

| Fact | Where | Verbatim (official, EN) | Verdict |
|---|---|---|---|
| The management bodies approve the measures and oversee them | Art. 20(1), p. 126 | "Member States shall ensure that the management bodies of essential and important entities approve the cybersecurity risk-management measures taken by those entities in order to comply with Article 21, oversee its implementation and can be held liable for infringements by the entities of that Article." | verified |
| Paragraph 2 is about training, not oversight | Art. 20(2), p. 127 | "Member States shall ensure that the members of the management bodies of essential and important entities are required to follow training, and shall encourage essential and important entities to offer similar training to their employees on a regular basis, …" | verified |
| Article 20 sets no frequency for the oversight | Art. 20 | the article has two paragraphs and neither names a period; "quarter" occurs nowhere in the Directive | verified (absence) |
| The title of Article 21 | Art. 21, p. 127 | "Cybersecurity risk-management measures" | verified |
| Point (d), the supplier register's anchor | Art. 21(2)(d), p. 127 | "(d) supply chain security, including security-related aspects concerning the relationships between each entity and its direct suppliers or service providers;" | verified |
| Point (f), the effectiveness assessment | Art. 21(2)(f), p. 127 | "(f) policies and procedures to assess the effectiveness of cybersecurity risk-management measures;" | verified |
| The Directive defines no tiers of suppliers | whole text | "classif" occurs twelve times, for classified information, the two classes of entity and classification schemes, never for suppliers | verified (absence) |

The same provisions in each language version, verbatim. The last column is how
the version cites a point of a paragraph of its own Article 21 (Art. 21(3)),
which is the form the pack uses for the article column of its tables.

| | Art. 20(1): who approves and oversees | Art. 21: title | Art. 21(2)(d) | Art. 21(2)(f) | A point, as the text cites it |
|---|---|---|---|---|---|
| en | "the management bodies of essential and important entities approve … oversee its implementation" | "Cybersecurity risk-management measures" | "supply chain security" | "policies and procedures to assess the effectiveness of cybersecurity risk-management measures" | "paragraph 2, point (d), of this Article" |
| fr | "les organes de direction des entités essentielles et importantes approuvent … supervisent sa mise en œuvre" | "Mesures de gestion des risques en matière de cybersécurité" | "la sécurité de la chaîne d'approvisionnement" | "des politiques et des procédures pour évaluer l'efficacité des mesures de gestion des risques en matière de cybersécurité" | "paragraphe 2, point d), du présent article" |
| it | "gli organi di gestione dei soggetti essenziali e importanti approvino … sovraintendano alla sua attuazione" | "Misure di gestione dei rischi di cibersicurezza" | "sicurezza della catena di approvvigionamento" | "strategie e procedure per valutare l'efficacia delle misure di gestione dei rischi di cibersicurezza" | "paragrafo 2, lettera d), del presente articolo" |
| de | "die Leitungsorgane wesentlicher und wichtiger Einrichtungen … billigen, ihre Umsetzung überwachen" | "Risikomanagementmaßnahmen im Bereich der Cybersicherheit" | "Sicherheit der Lieferkette" | "Konzepte und Verfahren zur Bewertung der Wirksamkeit von Risikomanagementmaßnahmen im Bereich der Cybersicherheit" | "Absatz 2 Buchstabe d des vorliegenden Artikels" |
| pt | "os órgãos de direção das entidades essenciais e importantes aprovam … supervisionam a sua aplicação" | "Medidas de gestão dos riscos de cibersegurança" | "Segurança da cadeia de abastecimento" | "Políticas e procedimentos para avaliar a eficácia das medidas de gestão dos riscos de cibersegurança" | "n.º 2, alínea d), do presente artigo" |
| nl | "de bestuursorganen van essentiële en belangrijke entiteiten … goedkeuren … toezien op de uitvoering ervan" | "Maatregelen voor het beheer van cyberbeveiligingsrisico's" | "de beveiliging van de toeleveringsketen" | "beleid en procedures om de effectiviteit van maatregelen voor het beheer van cyberbeveiligingsrisico's te beoordelen" | "lid 2, punt d), van dit artikel" |
| pl | "organy zarządzające podmiotów kluczowych i ważnych zatwierdzały … nadzorowały ich wdrażanie" | "Środki zarządzania ryzykiem w cyberbezpieczeństwie" | "bezpieczeństwo łańcucha dostaw" | "polityki i procedury służące ocenie skuteczności środków zarządzania ryzykiem w cyberbezpieczeństwie" | "ust. 2 lit. d) niniejszego artykułu" |
| es | "los órganos de dirección de las entidades esenciales e importantes aprueben … supervisen su puesta en práctica" | "Medidas para la gestión de riesgos de ciberseguridad" | "la seguridad de la cadena de suministro" | "las políticas y los procedimientos para evaluar la eficacia de las medidas para la gestión de riesgos de ciberseguridad" | "apartado 2, letra d), del presente artículo" |
| hr | "upravljačka tijela ključnih i važnih subjekata odobravaju … nadgledaju njegovu provedbu" | "Mjere upravljanja kibersigurnosnim rizicima" | "sigurnost lanca opskrbe" | "politike i postupke za procjenu djelotvornosti mjera upravljanja kibersigurnosnim rizicima" | "stavka 2. točke (d) ovog članka" |
| el | "η ανώτατη διοίκηση των βασικών και σημαντικών οντοτήτων εγκρίνει … επιβλέπει την εφαρμογή τους" | "Μέτρα διαχείρισης κινδύνων στον τομέα της κυβερνοασφάλειας" | "ασφάλεια της αλυσίδας εφοδιασμού" | "πολιτικές και διαδικασίες για την αξιολόγηση της αποτελεσματικότητας των μέτρων διαχείρισης κινδύνων στον τομέα της κυβερνοασφάλειας" | "παράγραφο 2 στοιχείο δ) του παρόντος άρθρου" |
| sl | "upravljalni organi bistvenih in pomembnih subjektov odobrijo … nadzorujejo njihovo izvajanje" | "Ukrepi za obvladovanje tveganj za kibernetsko varnost" | "varnost dobavne verige" | "politike in postopke za oceno učinkovitosti ukrepov za obvladovanje tveganj za kibernetsko varnost" | "odstavka 2, točka (d), tega člena"; and "s členom 22(1)" |

Readings, not quotations:

- The Greek version letters the points of Article 21(2) α) to ι), with στ) for
  (f), so the pack cites "στοιχείο στ)", never "στοιχείο f)". The Slovenian
  version writes a paragraph the English way ("členom 22(1)"), so the pack
  cites "člen 21(2)(d)".
- The Greek version says "η ανώτατη διοίκηση" where the Greek NIS2 law speaks
  of "όργανα διοίκησης" (greece.md). The pack cites the Directive, so it uses
  the Directive's term.
- The supplier tiers of the pack (critical, important, standard) are the
  organisation's own. The pack says so and never presents them as a
  classification under Article 21(2)(d).
- The training attestation and the effectiveness audit paraphrase Article
  20(2) and quote Article 21(2)(f), each in its language's own version
  (2026-10-29). Their English said more than the text until then: that the
  members of the management bodies follow training "regularly", where the
  English version puts "on a regular basis" on the employees' training only
  (the Polish version is the one that puts it on the members: "mieli obowiązek
  odbywać regularne szkolenia"), and that point (f) includes "regular testing
  and auditing", which no version says.

## Articles 20 and 21 in the PL, ES, HR, EL and SL versions: the OJ text is current (read 2026-10-29)

<!-- meta: theme=governance,supply-chain,sanctions; type=reference; date=2026-10-29; surfaces=data,ui,doc-gen; guard=packages/regulatory-data/test/nis2-catalogue-locales.test.ts -->

The NIS2 control catalogue (`packages/regulatory-data/src/controls.ts`) quotes
Articles 20 and 21 of these five versions verbatim: each parent name is a span
of its point of Article 21(2), each description opens with that point, and the
two Article 20 descriptions are the paragraphs. Source: the EUR-Lex HTML of
each version, `https://eur-lex.europa.eu/legal-content/<LANG>/TXT/HTML/?uri=CELEX:32022L2555`,
read on 2026-10-29 through the browser route of the access note above and kept
as plain text in `docs/research/eur-lex/nis2-{pl,es,hr,el,sl}.txt`. Two
retrievals made independently that day are byte-identical.

That page is the text as published in OJ L 333 of 27.12.2022, so it was read
against every corrigendum the document information page lists ("Corrected
by", 32022L2555R(01) to R(09)). The ones that cover one of the five versions:

| Corrigendum | Versions it covers | What it changes in the versions read here | Articles 20 and 21 |
|---|---|---|---|
| 32022L2555R(03), OJ L 239, 28.9.2023, p. 48 | SL | Art. 6(7): "incident velikih razsežnosti" becomes "kibernetski incident velikih razsežnosti" | untouched |
| 32022L2555R(05), OJ L, 2024/90349, 12.6.2024 | HR, MT, RO, SK, SL, SV | SL: Art. 34(4) and (5), "naložijo upravne globe v višini najmanj 10 000 000 EUR" (and 7 000 000) becomes "predpisana zgornja meja upravne globe najmanj 10 000 000 EUR"; HR: Art. 28(5), first sentence, "legitimnih tražitelja pristupa" becomes "zakonitih tražitelja pristupa" | untouched |
| 32022L2555R(09), OJ L, 2025/90884, 6.11.2025 | ET, PL | PL: recital 33, first subparagraph, last sentence (on-demand self-service of cloud computing resources) | untouched |

No corrigendum covers ES or EL.

Readings, not quotations:

- Articles 20 and 21 as published are the current text in all five versions,
  so the catalogue may quote them as they stand.
- The extracts are the OJ text and nothing else. For the provisions in the
  table, a reader of `nis2-sl.txt`, `nis2-hr.txt` or `nis2-pl.txt` takes the
  corrigendum's wording. The Slovenian one is substantive: as published,
  Art. 34(4) and (5) read as fines of at least EUR 10 million (7 million),
  and the corrigendum makes them a maximum of at least that amount, which is
  what the English text says ("administrative fines of a maximum of at least
  EUR 10 000 000"). No Reglyze surface quotes the uncorrected wording
  (searched 2026-10-29).
- A point of Article 21(2) is the object of "shall include at least the
  following", so the Polish, Croatian, Slovenian and Greek versions put some
  head nouns in the accusative ("politykę", "obsługę", "postupke",
  "postopke", "χειρισμό"). The catalogue's names put them back in the
  nominative, as a heading needs, and the guard maps each one back to the
  Directive's form before matching.

## Defect: the board report anchored oversight on the training paragraph, and called it quarterly (found and fixed 2026-10-29)

<!-- meta: theme=governance; type=wrong-citation,overclaim,test-pinned; date=2026-10-29; surfaces=doc-gen,test; guard=apps/doc-gen/test/auditor-pack-locales.test.ts -->

Found while writing the pack in nine more languages. The English and
Portuguese board reports, the only two that existed, carried:

- a subtitle pairing "Article 20(2)" with "Management body oversight"
  ("Artigo 20.º, n.º 2" with "Supervisão pelo órgão de direção");
- an introduction placing the report under "the management body's quarterly
  oversight obligation under Article 20(2)";
- a footnote that prepared the report "for the management body under NIS2
  Article 20(2)" for the "approval of risk-management measures and oversight
  of their implementation", and a gap-assessment footnote citing "Article
  20(2) board minutes";
- an introduction to the supplier register describing "the security
  classification under NIS2 Article 21(2)(d)".

Approval and oversight are Article 20(1); Article 20(2) is the training of the
members of the management body (first table above). No paragraph of Article
20 sets a cadence, so "quarterly" was a product convention stated as a legal
duty, and core-api reinforced it by labelling every board report's period
"Quarter" followed by the date, in English for six of the eleven languages.
The Directive
defines no supplier classification. `apps/doc-gen/test/auditor-pack.test.ts`
pinned the wrong paragraph twice (`toContain("Artigo 20.º, n.º 2")`, "renders
the Article 20(2) footnote in PT").

Every language now anchors the board report on Article 20(1), words no
cadence, and describes the supplier tiers as the organisation's own. The
period is the span of the compliance snapshots in the trend, worded by the
template. The guard fails on a citation of Article 20(2) in any language's
table, on a quarterly cadence in any of the eleven languages, and on a subtitle
that does not open on the pack's own provision in that language's citation
form.

## Five catalogue texts said more than the directive (corrected 2026-10-29)

<!-- meta: theme=governance,incident,supply-chain; type=overclaim; date=2026-10-29; surfaces=data,i18n; guard=packages/regulatory-data/test/nis2-catalogue-says-no-more.test.ts -->

The NIS2 control catalogue (`packages/regulatory-data/src/controls.ts`) holds
Reglyze-authored sub-control texts. Five of them stated more than the
directive, and their translations carried the error into every language.
The passages below were read in the extracts of `docs/research/eur-lex/`.

| Entry | What it said | What the directive says | Where |
|---|---|---|---|
| 20.1.a.4 | the management body reviews cybersecurity "at least quarterly" | no frequency: the members "are required to follow training" and approve and oversee the measures | Art. 20(1) and (2) |
| 21.2.b | "notification obligations under Articles 23 and 30" | Article 30 is "Voluntary notification of relevant information"; the obligations are Article 23's | Art. 23, Art. 30 |
| 21.2.b.4 | reports to "the competent authority and CSIRT", final report "within one month" | the entities submit "to the CSIRT or, where applicable, the competent authority"; early warning and notification "within 24 hours" / "72 hours of becoming aware", final report "not later than one month after the submission of the incident notification" | Art. 23(1), 23(4)(a), (b), (d) |
| 21.2.d.5 | "Participate in coordinated security risk assessments" | entities "are required to take into account the results of the coordinated security risk assessments of critical supply chains carried out in accordance with Article 22(1)" | Art. 21(3) |
| 21.2.g.2 (found 2026-10-29, the same day) | members of the management bodies undertake "regular" cybersecurity training | the members "are required to follow training"; "on a regular basis" qualifies the similar training entities are encouraged to offer their employees | Art. 20(2) |

The five entries now say what the directive says, in each language's
official terms:
- the review cadence is the organisation's to set (quarterly as common
  practice, never as a requirement);
- Article 30 is the voluntary notification;
- each deadline carries its anchor;
- Article 21(3) asks for the results to be taken into account.


## Article 34(4) and (5): the directive fixes how high the national maximum must at least be, not the fines (read 2026-11-05)

<!-- meta: theme=sanctions; type=reference; date=2026-11-05; surfaces=data,doc-gen,ui; guard=apps/core-api/test/document-fallback-sanctions.test.ts,packages/regulatory-data/test/article-34-maximum-of-at-least.test.ts -->

Read on 2026-11-05 in the English HTML edition
(`https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32022L2555`)
and in the Official Journal PDF, both through the browser route of the access
note above. Article 34 is on page L 333/139. The English text is current: no
amending act exists, and the one English corrigendum concerns Article 19(1)
(section "Sources read").

| Fact | Where | Verbatim (official, EN) | Verdict |
|---|---|---|---|
| Essential entities: the Member State provides a maximum, and the directive says how high it must at least be | Art. 34(4), p. 139 | "Member States shall ensure that where they infringe Article 21 or 23, essential entities are subject, in accordance with paragraphs 2 and 3 of this Article, to administrative fines of a maximum of at least EUR 10 000 000 or of a maximum of at least 2 % of the total worldwide annual turnover in the preceding financial year of the undertaking to which the essential entity belongs, whichever is higher." | verified |
| Important entities: the same rule, lower figures | Art. 34(5), p. 139 | "Member States shall ensure that where they infringe Article 21 or 23, important entities are subject, in accordance with paragraphs 2 and 3 of this Article, to administrative fines of a maximum of at least EUR 7 000 000 or of a maximum of at least 1,4 % of the total worldwide annual turnover in the preceding financial year of the undertaking to which the important entity belongs, whichever is higher." | verified |
| The fines sanction two articles, not non-compliance with the directive at large | Art. 34(4) and (5) | "where they infringe Article 21 or 23" | verified |
| What the management bodies answer for | Art. 20(1), p. 126 | "… can be held liable for infringements by the entities of that Article." (full sentence in the section "Articles 20 and 21(2) as the auditor pack cites them") | verified |

Readings, not quotations:

- The directive sets no fine and no ceiling. It obliges each Member State to
  provide a maximum, and fixes the level that maximum must at least reach. A
  national act may set a higher maximum, and may structure the fine
  differently below it: Slovenia's ZInfV-1 gives ranges with a cap in euros
  (`slovenia.md`), Croatia's act a percentage floor (`croatia.md`), Germany's
  § 65 BSIG six bands by offence (`germany.md`).
- "Up to EUR 10 000 000 or 2 %" is therefore a statement about one national
  act, true or false act by act. It is never a statement about the directive.
- Article 20(1) does not say "personal". What liability a member of the
  management body bears is national law.

The same words in the five other languages a reference line is written in,
each from its own language version (`docs/research/eur-lex/nis2-<lang>.txt`,
Article 34(4)). For Slovenian, see the corrigendum in the section "Articles 20
and 21 in the PL, ES, HR, EL and SL versions".

| Language | Verbatim, Art. 34(4) |
|---|---|
| FR | "des amendes administratives d’un montant maximal s’élevant à au moins 10 000 000 EUR ou à au moins 2 %" |
| IT | "sanzioni pecuniarie amministrative pari a un massimo di almeno 10 000 000 EUR o a un massimo di almeno il 2 %" |
| DE | "Geldbußen mit einem Höchstbetrag von mindestens 10 000 000 EUR oder mit einem Höchstbetrag von mindestens 2 %" |
| PT | "coimas num montante máximo não inferior a 10 000 000 EUR ou num montante máximo não inferior a 2 %" |
| HR | "upravnim novčanim kaznama u najvećem iznosu od najmanje 10 000 000 EUR ili u najvećem iznosu od najmanje 2 %" |

## Defect: the fallback documents printed the directive's figures as every country's fine, and two reference lines read Article 34 as a ceiling (found and fixed 2026-11-05)

<!-- meta: theme=sanctions,documents; type=law-misread,surface-inconsistency; date=2026-11-05; surfaces=doc-gen,data,ui,test; guard=apps/core-api/test/document-fallback-sanctions.test.ts,packages/regulatory-data/test/article-34-maximum-of-at-least.test.ts -->

Found while re-reading, for Bulgaria, the deterministic fallback
(`apps/core-api/src/lib/document-generator.ts`): the document an organisation
on the NIS2 substrate receives when AI generation fails. The sentences dated
from the first commit of the template (2026-04-05).

What it said, for every country:

- the information security policy, section 12: "Penalties for non-compliance
  with NIS2 may include administrative fines of up to EUR 10,000,000 or 2% of
  total worldwide annual turnover (for essential entities) or EUR 7,000,000 or
  1.4% (for important entities), whichever is higher.";
- the board briefing, section 2: "Significant fines: up to EUR 10M or 2% of
  worldwide turnover for essential entities.", and section 8, the same amounts
  under "Up to";
- the board briefing, twice: the "personal liability" of the management body
  "for oversight failures (Article 20)".

Why it was wrong:

- the figures are the level Article 34(4) and (5) require the NATIONAL maximum
  to reach at least (section above), not fines the directive sets. Printed as
  "up to", they were a claim about each national act, and the same document
  printed the act's own regime a few lines lower under "National
  Requirements". For Slovenia that regime is a range "not less than EUR 10,000
  and not more than EUR 10,000,000", under a sentence that said "whichever is
  higher";
- Article 34 sanctions infringements "of Article 21 or 23", not
  "non-compliance with NIS2";
- Article 20(1) says the management bodies "can be held liable for
  infringements by the entities" of Article 21, and does not say "personal".

The same reading, corrected in the same change, in two reference lines shown
in the product's national requirements panel:

- Croatia, six languages: "NIS 2 art. 34 caps the percentage but sets no
  minimum". Article 34 caps nothing. The line now says what the article
  requires, in each language's own words of the directive (table above).
  `croatia.md` carried the same wording ("sets only ceilings") and is
  corrected.
- Greece, six languages: "Beyond the directive's ceilings (€10m/2% essential,
  €7m/1.4% important)". The two ceilings are those of art. 26 §§4 and 5 of
  ν. 5160/2024, each "κατ' ανώτατο όριο" (`greece.md`), and the line now
  cites them there. No other reference line, in any language, pairs the
  directive with a ceiling (every string scanned 2026-11-05).

What the documents say now: the directive's rule as a requirement on Member
States, with both figures, then one sentence on whose amounts apply. That
sentence names the national act by its reviewed short name once the reference
says the directive is transposed ("ZInfV-1 (Uradni list RS, št. 40/2025) and
the texts adopted under it"), and otherwise "the national law that transposes
the directive in" the country. It never names a draft, and the template states
no national amount of its own.

Wording, same change: "under applicable Bulgaria law" and "Bulgaria employment
and data protection legislation" used the country's name as an adjective. The
sentences now say "the applicable law of Bulgaria", and "the Netherlands"
takes its article.

Not changed in that change: the fine calculator and the Slovenian country page
called the same figures "the directive's ceilings". A wider scan the same day
found more, on the two public pages about fines and in the data. They are the
defect recorded below, "the public fines pages read Article 34 as a ceiling".



## Articles 32 and 34 on enforcement: who is fined, what an authority must weigh, what a manager risks (read 2026-11-05)

<!-- meta: theme=sanctions,governance; type=reference; date=2026-11-05; surfaces=marketing,mcp,data; guard=apps/web/test/fines-pages-articles-32-34.test.ts,packages/regulatory-data/test/transpositions-fines-follow-the-record.test.ts -->

Read on 2026-11-05 in the Official Journal PDF (OJ L 333, 27.12.2022), reached
as the section above says. Each quotation is whole: a paragraph, a point or a
sentence, as printed.

| Fact | Where | Verbatim (official, EN) | Verdict |
|---|---|---|---|
| The fine is one enforcement power among others, and comes on top of them | Art. 32(4)(i), p. 136 | "impose, or request the imposition by the relevant bodies, courts or tribunals, in accordance with national law, of an administrative fine pursuant to Article 34 in addition to any of the measures referred to in points (a) to (h) of this paragraph." | verified |
| Same rule, in the article on fines | Art. 34(2), p. 139 | "Administrative fines shall be imposed in addition to any of the measures referred to in Article 32(4), points (a) to (h), Article 32(5) and Article 33(4), points (a) to (g)." | verified |
| Who is fined: the entity | Art. 34(1), p. 139 | "Member States shall ensure that the administrative fines imposed on essential and important entities pursuant to this Article in respect of infringements of this Directive are effective, proportionate and dissuasive, taking into account the circumstances of each individual case." | verified |
| What an authority must weigh: Article 34 lists nothing itself, it refers to Article 32(7) | Art. 34(3), p. 139 | "When deciding whether to impose an administrative fine and deciding on its amount in each individual case, due regard shall be given, as a minimum, to the elements provided for in Article 32(7)." | verified |
| The elements, as a minimum | Art. 32(7), p. 137 | "When taking any of the enforcement measures referred to in paragraph 4 or 5, the competent authorities shall comply with the rights of the defence and take account of the circumstances of each individual case and, as a minimum, take due account of: (a) the seriousness of the infringement and the importance of the provisions breached, the following, inter alia, constituting serious infringement in any event: (i) repeated violations; (ii) a failure to notify or remedy significant incidents; (iii) a failure to remedy deficiencies following binding instructions from competent authorities; (iv) the obstruction of audits or monitoring activities ordered by the competent authority following the finding of an infringement; (v) providing false or grossly inaccurate information in relation to cybersecurity risk-management measures or reporting obligations laid down in Articles 21 and 23; (b) the duration of the infringement; (c) any relevant previous infringements by the entity concerned; (d) any material or non-material damage caused, including any financial or economic loss, effects on other services and the number of users affected; (e) any intent or negligence on the part of the perpetrator of the infringement; (f) any measures taken by the entity to prevent or mitigate the material or non-material damage; (g) any adherence to approved codes of conduct or approved certification mechanisms; (h) the level of cooperation of the natural or legal persons held responsible with the competent authorities." | verified |
| The temporary prohibition from managerial functions: essential entities only, after a missed remedy deadline, through the relevant bodies or courts, until the remedy, never for a public administration entity | Art. 32(5), p. 136 | "Where enforcement measures adopted pursuant to paragraph 4, points (a) to (d) and (f), are ineffective, Member States shall ensure that their competent authorities have the power to establish a deadline by which the essential entity is requested to take the necessary action to remedy the deficiencies or to comply with the requirements of those authorities. If the requested action is not taken within the deadline set, Member States shall ensure that their competent authorities have the power to: (a) suspend temporarily, or request a certification or authorisation body, or a court or tribunal, in accordance with national law, to suspend temporarily a certification or authorisation concerning part or all of the relevant services provided or activities carried out by the essential entity; (b) request that the relevant bodies, courts or tribunals, in accordance with national law, prohibit temporarily any natural person who is responsible for discharging managerial responsibilities at chief executive officer or legal representative level in the essential entity from exercising managerial functions in that entity. Temporary suspensions or prohibitions imposed pursuant to this paragraph shall be applied only until the entity concerned takes the necessary action to remedy the deficiencies or comply with the requirements of the competent authority for which such enforcement measures were applied. The imposition of such temporary suspensions or prohibitions shall be subject to appropriate procedural safeguards in accordance with the general principles of Union law and the Charter, including the right to an effective remedy and to a fair trial, the presumption of innocence and the rights of the defence. The enforcement measures provided for in this paragraph shall not be applicable to public administration entities that are subject to this Directive." | verified |
| A natural person who represents or controls the entity can be held liable for breach of duty | Art. 32(6), pp. 136 and 137 | "Member States shall ensure that any natural person responsible for or acting as a legal representative of an essential entity on the basis of the power to represent it, the authority to take decisions on its behalf or the authority to exercise control of it has the power to ensure its compliance with this Directive. Member States shall ensure that it is possible to hold such natural persons liable for breach of their duties to ensure compliance with this Directive. As regards public administration entities, this paragraph shall be without prejudice to national law as regards the liability of public servants and elected or appointed officials." | verified |
| The same for important entities | Art. 33(5), p. 138 | "Article 32(6), (7) and (8) shall apply mutatis mutandis to the supervisory and enforcement measures provided for in this Article for important entities." | verified |
| Periodic penalty payments are an option for the Member State | Art. 34(6), p. 139 | "Member States may provide for the power to impose periodic penalty payments in order to compel an essential or important entity to cease an infringement of this Directive in accordance with a prior decision of the competent authority." | verified |
| Fines on public administration entities are for each Member State to decide | Art. 34(7), p. 139 | "Without prejudice to the powers of the competent authorities pursuant to Articles 32 and 33, each Member State may lay down the rules on whether and to what extent administrative fines may be imposed on public administration entities." | verified |
| "Undertaking" in Article 34(4) and (5) is the undertaking of competition law | Recital 130, p. 105 | "Where an administrative fine is imposed on an essential or important entity that is an undertaking, an undertaking should be understood to be an undertaking in accordance with Articles 101 and 102 TFEU for those purposes." | verified |
| Telling the recipients of the services | Art. 23(1), first subparagraph, second sentence, p. 128 | "Where appropriate, entities concerned shall notify, without undue delay, the recipients of their services of significant incidents that are likely to adversely affect the provision of those services." | verified |

Readings, not quotations:

- No provision of the directive puts an administrative fine on a member of a
  management body. Article 34 fines "essential and important entities".
  Whether a person can be fined is national law: Poland provides it
  (`poland.md`, art. 73a), Italy provides an accessory incapacity and no fine
  (`italy.md`, art. 38 c. 6).
- "Liable for damages" is not the directive's wording. Article 20(1) says
  liable "for infringements by the entities", Article 32(6) liable "for breach
  of their duties". Liability towards the company for damage is German law
  (`germany.md`, § 38 Abs. 2 BSIG).
- The elements an authority weighs are the eight of Article 32(7). Neither
  "financial benefits gained or losses avoided" nor "the financial situation
  of the entity" is one of them, and no element says that a compliance
  programme is "the single strongest mitigating factor".
- Because of recital 130, the turnover of Article 34(4) and (5) can be a
  group's. National acts word the base differently (`romania.md` and
  `sweden.md`, sections on the departures from the directive), so a page that
  says "the group's turnover counts" states a reading of the directive, not
  the law of every country.

## Defect: the public fines pages read Article 34 as a ceiling and fined directors under the directive (found and fixed 2026-11-05)

<!-- meta: theme=sanctions,governance; type=law-misread,surface-inconsistency; date=2026-11-05; surfaces=marketing,mcp,data,ui; guard=apps/web/test/fines-pages-articles-32-34.test.ts,packages/regulatory-data/test/transpositions-fines-follow-the-record.test.ts -->

Found while closing the previous defect: the scan that had covered the
reference lines was run again over the pages, the data and the record. The
two public pages on fines contradicted each other, and one of them
contradicted itself.

What the surfaces said:

- `/en/nis2-fines`: "The directive sets the ceilings", "The maximum amounts
  are harmonised", German fines "mirror the directive ceilings", France
  "follows the same NIS2 ceilings", and, as the answer to "How much are NIS2
  fines?", "NIS2 sets maximum fines of up to EUR 10 million". On directors:
  "Can company directors be personally fined under NIS2? Yes", "Supervisory
  authorities can hold directors personally liable for damages", and a list
  under "NIS2 Article 20 holds management personally accountable" that ended
  with "Fined individually in addition to organizational penalties". Among the
  triggers of a fine: "Failure to report incidents affecting supply chain
  partners", a duty the directive does not word, and "Failure to train
  management on cybersecurity risks", a duty of Article 20(2) that
  Article 34(4) and (5) do not sanction.
- `/en/tools/nis2-fine-calculator`: one answer said, correctly, "a maximum
  fine of at least", and the next "Each EU member state sets its own fine
  amounts within the directive's maximum limits"; lower down, "The NIS2
  Directive (EU 2022/2555) sets maximum fines that EU member states must
  apply for non-compliance". The page gave "Article 34, which lists the
  factors", then "the factors in Article 34(2) of the directive", and listed
  among them "Financial benefits gained or losses avoided through the
  non-compliance", "the financial situation of the entity" and a compliance
  programme as "the single strongest mitigating factor". On directors it
  answered "Not under the directive itself", the opposite of the other page,
  and then, in its own body, "Under Article 20, management can be held
  personally liable and temporarily banned from management positions": the
  prohibition is in Article 32(5)(b), not in Article 20.
- The calculator's note for a country with no act in force, the Slovenian
  country page and the Austrian one: "the directive's ceilings", "the main
  NIS2 penalty ceilings".
- The German country page ("seven severity tiers", "seven severity
  levels") and the deviation table read by the training slides and by the MCP
  scope-check tool ("7 severity tiers", "SEVEN levels of severity"), about
  § 65 BSIG, where `germany.md` holds six bands since 2026-07-26. The
  calculator had been corrected on 2026-10-29; these had not.
- The same deviation table, for Germany: "the non-bis-in-idem rule is not
  statutorily codified", served to assistants through the MCP tool.
  `germany.md` quotes § 65 Abs. 11 BSIG, which codifies it, and the fines page
  cited that paragraph. The entry came from a working note in the German
  mapping file, which called it a "lacune" on the strength of commentaries,
  not of the act.
- `romania.md` and `sweden.md`, in their lists of departures: "the
  directive's caps". Two Bulgarian mapping summaries: "the directive's
  ceiling". The Portuguese deviation entry: "Outcome on ceilings matches
  NIS2".
- On who is sanctioned, the same deviation table: for Italy, "individual
  administrative fines on members of the management body", "a Member-State
  option the directive permits" (`italy.md` holds since 2026-07-26 that the
  decree fines the entity); for France, "the directive's option for personal
  fines under art. 32(6)"; for Germany, "personal civil liability", without
  saying to whom. The Italian and German country pages said the same:
  "directors can be held personally liable for non-compliance".

Why it was wrong: the directive sets neither a fine nor a ceiling (section
"Article 34(4) and (5)" above), harmonises a minimum for the national maximum
and nothing else, fines the entity, and refers the weighing to Article 32(7)
(section above). The amounts differ by country, which the calculator page
itself said of Poland two paragraphs lower.

What they say now: each page states the directive's rule as a requirement on
Member States and the amounts as national maxima; the answer on directors is
the same on both pages; the factors are the elements of Article 32(7); the
German schedule has six bands everywhere; the deviation entry states
§ 65 Abs. 11; the record lines say "maxima at the level Art. 34(4) and (5)
require". The Italian entry and country page state the incapacity of art. 38
c. 6 and that the fines hit the entity; the French entry says what
Article 32(6) requires; the German ones say the liability of § 38 Abs. 2 is
owed to the entity, under company law, and that no fine sanctions § 38. In the list of triggers, three lines changed: the duty towards the
recipients of the services is worded as Article 23(1) words it, "where
appropriate"; staff training is cited as the measure of Article 21(2)(g), in
place of "Failure to train management", which Article 34(4) and (5) do not
sanction and which § 65 BSIG does not fine (`germany.md`); registration is
said to be fined "where the national act fines it", with § 65 Abs. 2 Nr. 6
BSIG as the example read.

Not changed here:

- The fines page's title, description and opening line keep "up to EUR 10M or
  2%" and "personal liability" as shorthand. They are search copy, and whether
  public copy cites fines at all is a decision that is still open.
- `/de/nis2-bussgelder` says "Zwei Obergrenzen nach § 65 BSIG" where the
  record has six bands. It attributes them to the German act, not to the
  directive, and was not re-read against the Bundesgesetzblatt today.
- The German mapping file now maps Article 35 to § 65 Abs. 11, its notes no
  longer speak of a gap, and its summary of § 65 Abs. 2 gives the bands as
  Abs. 5 sets them (`germany.md`, § 65 read in full). Whether another
  country's mapping file carries a note of the same kind was not checked.
- Whether a national act other than the German one fines a management body
  that does not train was not read. The page no longer says any does.
- "Personally accountable", said of the management body under Article 20, on
  the Article 20 training page, the MSP page, the Italian country page and in
  one fallback document. The directive's words are "approve", "oversee" and
  "can be held liable"; "personally" is not among them.
- The training curriculum (one quiz explanation says the amounts "are set out
  in Article 34") has its own versioned hash and opinion; it is left for a
  curriculum release.

## Defect: the training courses taught invented statutes, an invented fine and sanctions the directive does not contain (found and fixed 2026-11-05)

<!-- meta: theme=sanctions,governance,incident,statute; type=fabrication,law-misread,status-error,surface-inconsistency; date=2026-11-05; surfaces=marketing,ui,docs,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The courses under `marketing/training/` had never been read against the
directive or against the national records. On 2026-11-05 the three families an
organisation meets first were read line by line in their six languages
(English, French, German, Spanish, Italian, Portuguese): the lead magnet, which
is served without a login, Foundations (four modules) and Management Body
(four modules). The same day the corrections were carried into the six
languages, each sentence written from the official wording of that language.

### What the courses stated, and what the texts say

| The courses stated | Where | What the text says | Source |
|---|---|---|---|
| "The first significant NIS2 fine in Europe was EUR 850 000 against a German cloud provider in early 2026" | lead magnet, six languages | No NIS2 fine has been corroborated at an official source. The same sentence left the fines pages on 2026-07-27. | `germany.md` |
| France transposed by "loi n° 2024-1039 du 21 mai 2024" | lead magnet, Foundations 1, 2 and 4, Management Body 1 and 2, the manufacturing track | That number is a law on furnished tourist rentals. France has promulgated no transposition: a bill is before Parliament. | `france.md` |
| Portugal transposed by amending Decreto-Lei n.º 65/2021 | the same modules, and a whole paragraph of the Portuguese Foundations 1 | Decreto-Lei n.º 125/2025 approves a new regime in annex. It amends other laws, not Decreto-Lei n.º 65/2021. | `portugal.md` |
| Spain transposed by a "Real Decreto-ley NIS2" | Foundations 1 and 4 and Management Body 4 in Spanish, the country table in six languages | Spain has a draft only. The one decree-law on record is Real Decreto-ley 12/2018, the NIS1 act, which names INCIBE-CERT and CCN-CERT. | `spain.md` |
| "Each Member State has transposed it" | lead magnet, Foundations 1, Management Body 1 | The deadline was 17 October 2024 and several Member States missed it. | the tracker, `packages/regulatory-data/src/nis2-transposition-status.ts` |
| Fines "up to EUR 10M or 2 %" | the three families | Article 34(4) and (5): each Member State provides a maximum of at least that amount. The national act sets the amounts. | section "Article 34(4) and (5)" above |
| Individual administrative fines on directors "in France, Italy and Germany" | the three families, quizzes and course descriptions included | The directive fines the entity. Italy's decree carries an accessory incapacity and no fine on the person, Poland fines the head of the entity, Germany makes managers liable to their own company, Portugal makes the holders of management bodies answer for wilful misconduct or gross negligence. | `italy.md`, `poland.md`, `germany.md`, `portugal.md` |
| A ban from "executive roles in any in-scope entity in that Member State", decided by the regulator | the three families | Article 32(5)(b): essential entities only, once a deadline is missed, requested from the relevant bodies or courts, for the chief executive or the legal representative, in that entity, until the entity complies, with procedural safeguards. | section "Articles 32 and 34 on enforcement" above |
| "Publicity: your name on the regulator's enforcement page" | Foundations 2, Management Body 1, 2 and 4 | Article 32(4)(h): the authority may order the entity to make public aspects of the infringement. | same section |
| An enforcement history: "2026 fines", "the 2026 enforcement wave", "boards have been fined under Article 34", "the most frequent finding in 2026 enforcement actions in France, Italy and Germany" | Foundations 2, 3 and 4, Management Body 2, 3 and 4, the course descriptions | Nothing on record documents an enforcement action, and France has no act in force. | `germany.md`, `france.md` |
| "National regulators publish indicative thresholds (ACN: more than 25 % of users affected or more than 4 hours of downtime)" | Foundations 4, Management Body 4, the IT track | The same two figures were given to ACN in four languages, to the BSI in German and to INCIBE in Spanish. No record holds them. Austria and Slovakia do set thresholds of their own by regulation. | `austria.md`, `slovakia.md` |
| "National regulators state explicitly in their guidance that filing a notification is not an admission of liability" | Foundations 4, Management Body 4 | The directive says it itself, in Article 23(1). | below |
| Refusing to file brings "an aggravated finding for non-cooperation in most jurisdictions" | the same slides | Article 32(7)(a)(ii): a failure to notify a significant incident is a serious infringement in any event. | below |
| A group present in two Member States files in each "on the same clock", with no exception | Foundations 4 | Each act has its own deadlines, and Article 26(1)(b) puts a list of digital providers under the Member State of their main establishment. | below |

### Article 23(1), last sentence, in the six languages of the courses

Read on 2026-11-05 in the language versions of the Official Journal text
(OJ L 333, 27.12.2022) kept under `docs/research/eur-lex/`.

| Language | Verbatim |
|---|---|
| EN | "The mere act of notification shall not subject the notifying entity to increased liability." |
| FR | "Le simple fait de notifier un incident n’accroît pas la responsabilité de l’entité qui est à l’origine de la notification." |
| DE | "Mit der bloßen Meldung wird keine höhere Haftung der meldenden Einrichtung begründet." |
| ES | "El mero acto de notificar no elevará la responsabilidad de la entidad notificante." |
| IT | "La sola notifica non espone il soggetto che la effettua a una maggiore responsabilità." |
| PT | "A mera notificação não sujeita a entidade notificadora a responsabilidades acrescidas." |

### Article 32(7)(a): "in any event" is not in every language version

| Language | Verbatim |
|---|---|
| EN | "the seriousness of the infringement and the importance of the provisions breached, the following, inter alia, constituting serious infringement in any event: (i) repeated violations; (ii) a failure to notify or remedy significant incidents;" |
| IT | "la gravità della violazione e l'importanza delle disposizioni violate, essendo le violazioni seguenti, tra l'altro, da considerarsi gravi: i) le violazioni ripetute; ii) la mancata notifica di incidenti significativi o il mancato rimedio a tali incidenti;" |

The Italian version carries no equivalent of "in any event". The Italian
courses therefore say "da considerarsi gravi" and never "in ogni caso".

### Article 26(1): where an entity answers

| Fact | Where | Verbatim (official, EN) |
|---|---|---|
| The rule and its three exceptions | Art. 26(1) | "Entities falling within the scope of this Directive shall be considered to fall under the jurisdiction of the Member State in which they are established, except in the case of: (a) providers of public electronic communications networks or providers of publicly available electronic communications services, which shall be considered to fall under the jurisdiction of the Member State in which they provide their services; (b) DNS service providers, TLD name registries, entities providing domain name registration services, cloud computing service providers, data centre service providers, content delivery network providers, managed service providers, managed security service providers, as well as providers of online marketplaces, of online search engines or of social networking services platforms, which shall be considered to fall under the jurisdiction of the Member State in which they have their main establishment in the Union under paragraph 2; (c) public administration entities, which shall be considered to fall under the jurisdiction of the Member State which established them." |
| An entity established in several Member States | Recital 113 | "If the entity provides services or is established in more than one Member State, it should fall under the separate and concurrent jurisdiction of each of those Member States." |
| The main establishment of the providers of point (b), in three steps | Art. 26(2), OJ L 333 p. 131 | "For the purposes of this Directive, an entity as referred to in paragraph 1, point (b), shall be considered to have its main establishment in the Union in the Member State where the decisions related to the cybersecurity risk-management measures are predominantly taken. If such a Member State cannot be determined or if such decisions are not taken in the Union, the main establishment shall be considered to be in the Member State where cybersecurity operations are carried out. If such a Member State cannot be determined, the main establishment shall be considered to be in the Member State where the entity concerned has the establishment with the highest number of employees in the Union." |
| A provider of point (b) outside the Union: its representative decides | Art. 26(3), OJ L 333 p. 131 | "If an entity as referred to in paragraph 1, point (b), is not established in the Union, but offers services within the Union, it shall designate a representative in the Union. The representative shall be established in one of those Member States where the services are offered. Such an entity shall be considered to fall under the jurisdiction of the Member State where the representative is established. In the absence of a representative in the Union designated under this paragraph, any Member State in which the entity provides services may take legal actions against the entity for the infringement of this Directive." |
| The providers of point (b): one Member State only | Recital 114 | "only one Member State should have jurisdiction over those entities. Jurisdiction should be attributed to the Member State in which the entity concerned has its main establishment in the Union." |

The courses name three of the providers of point (b) and say they are "among
the exceptions". They do not list the others.

### Root cause

`marketing/training/AUTHORING.md` is the guide every author reads before
writing a course. Its paragraph on national examples gave the invented French
law number and a Portuguese decree "as amended" as the citations to follow. It
now sends authors to this directory and says that France has promulgated no
transposition.

### What this correction does not cover

- The quizzes and the course descriptions are database rows. The corrected
  files reach a learner only after the courses are seeded again.
- The IT track, the three sector tracks and the Portuguese national course
  were not read. They still carry an enforcement history or a ceiling reading.
  The guard lists them and refuses any new family in that state.

  > ⚠️ **Corrected on 2026-11-15, see « the IT and sector tracks stated an enforcement history and gave the directive's amounts as ceilings ».**
  > The guard's list of waiting families is empty since.
- Wording left as it was, because no text contradicts it and none was read to
  confirm it: "most national authorities expect at least annual refreshers".
- Terms left as they were: the Italian courses say "entità" where the Italian
  directive and the decree say "soggetti", and "preallerta" for the early
  warning. The German courses mix "Einheit" with the legal term "Einrichtung".
  New sentences use the legal term in German.



## Eight app sentences said more than the directive (corrected 2026-11-12)

<!-- meta: theme=sanctions,supply-chain,incident,governance; type=overclaim,surface-inconsistency; date=2026-11-12; surfaces=ui,marketing,i18n,doc-gen; guard=apps/web/test/app-sentences-say-what-the-law-says.test.ts -->

Interface sentences written once in English and translated as they stood, so
each was wrong in the 21 languages. The Lithuanian translation pass listed
them (PR #1084). The passages were read in `docs/research/eur-lex/nis2-en.txt`,
and, for the name of the early warning, in the twenty other language versions
beside it.

| Where | What it said | What the directive says | Article |
|---|---|---|---|
| Scoping wizard (`app.scoping.guidance.body2`, `body3`) | "potential penalties (up to 10M EUR or 2% of global turnover)", for every organisation | the two paragraphs quoted once, in the section of 2026-11-05 above: one for essential entities and one, with lower figures, for important entities, each setting how high the national maximum must at least be. One figure of two, and a floor shown as a ceiling. That section had corrected the same reading on other surfaces and not this one | Art. 34(4), 34(5) |
| Vendor risk dashboard (`app.vendorRisk.riskDashboard.subtitle`) | "Required artefact for NIS2 Article 21(2)(d) board review" | "supply chain security, including security-related aspects concerning the relationships between each entity and its direct suppliers or service providers": a measure, with no document and no review by a board required | Art. 21(2)(d) |
| Tabletop page (`app.tabletop.cadence.never`) | "{framework} recommends a quarterly cadence" | no rhythm of exercises for an entity; the one three-month rhythm of the text is the single point of contact's summary report to ENISA | Art. 23(9) |
| Tabletop page (`app.tabletop.cadence.bannerHint`) | "Compliance gap", "Auditors expect at least annual rehearsal" | nothing makes twelve months without an exercise a breach; the second sentence quoted nobody | none |
| Incident, first step (`app.incidents.detail.earlyWarningBody`, `earlyWarningBodyDetection`) | "Initial warning", under a title that said "Early Warning", in fifteen languages | "an early warning": "alerte précoce", "Frühwarnung", "wczesne ostrzeżenie", "ankstyvasis perspėjimas" in the versions read | Art. 23(4)(a) |
| Training page (`app.training.expiredHint.body`) | "{framework} requires that all members of the management body hold valid cybersecurity training", "schedule renewals" | the members "are required to follow training": no validity, no renewal | Art. 20(2) |
| Home page (`home.responsibility.you4`) | "NIS2 makes this accountability personal and non-delegable" | "Member States shall ensure that it is possible to hold such natural persons liable for breach of their duties", for essential entities and, mutatis mutandis, for important ones. Nothing on delegation: the eighteen "deleg…" of the text are the Commission's delegated acts | Art. 32(6), 33(5) |
| Portuguese tabletop, public page and PDF | "relógio do RJC art. 42.º (24h alerta inicial / 72h notificação)" | not the directive's but Portugal's act, misnamed: see `portugal.md`, RJC art. 42.º n.º 1 ("notificação inicial") and n.º 3 (its update, "Quando necessário") | RJC art. 42.º |

Each false clause was cut the same way in every language, so that no new
translation was needed; the early warning took the word of each language's own
step title. The country's dashboard and page still give its law's amounts, by
class.

Still open from the same list, each needing a rewritten sentence rather than a
cut: the tabletop page's two softer hints, which state Reglyze's own rhythm
without saying whose it is; the incidents list's "30d" label for the directive's
one month; and the Portuguese vocabulary for the early warning, split between
"alerta precoce" (the interface), "alerta rápido" (the directive's Portuguese
version) and "notificação inicial" (the RJC, for Portugal).

## Implementing Regulation (EU) 2024/2690: whom it binds, and what point 8 of its annex asks on staff awareness (read 2026-11-13)

<!-- meta: theme=governance,scoping; type=reference; date=2026-11-13; surfaces=marketing; guard=apps/web/test/staff-awareness-page-follows-the-texts.test.tsx -->

- **Source read on 2026-11-13:** Commission Implementing Regulation (EU)
  2024/2690 of 17 October 2024, Official Journal L series, 2024/2690,
  18.10.2024, CELEX 32024R2690, in English, French and Polish
  (`https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R2690`).
  Stored as `docs/research/eur-lex/implementing-regulation-2024-2690-{en,fr,pl}.txt`.
- **Read:** Articles 1 and 2, and point 8 of the annex, whole. **Not read:**
  the rest of the annex, and Article 3 beyond its first lines. Nothing below
  says what those parts contain.
- **The directive's two provisions** are quoted from
  `docs/research/eur-lex/nis2-en.txt`.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The regulation binds eleven kinds of provider, not every entity | Regulation, Article 1 | "This Regulation, with regard to DNS service providers, TLD name registries, cloud computing service providers, data centre service providers, content delivery network providers, managed service providers, managed security service providers, providers of online market places, of online search engines and of social networking services platforms, and trust service providers (the relevant entities) lays down the technical and the methodological requirements of the measures referred to in Article 21(2) of Directive (EU) 2022/2555" | ✅ |
| Who is made aware | Annex, point 8.1.1 | "the relevant entities shall ensure that their employees, including members of management bodies, as well as direct suppliers and service providers are aware of risks, are informed of the importance of cybersecurity and apply cyber hygiene practices." | ✅ |
| To whom the programme is offered | Annex, point 8.1.2 | "the relevant entities shall offer to their employees, including members of management bodies, as well as to direct suppliers and service providers where appropriate in accordance with point 5.1.4, an awareness raising programme" | ✅ |
| Repeated, and for new employees | Annex, point 8.1.2(a) | "be scheduled over time, so that the activities are repeated and cover new employees;" | ✅ |
| The four subjects | Annex, point 8.1.2(c) | "cover relevant cyber threats, the cybersecurity risk-management measures in place, contact points and resources for additional information and advice on cybersecurity matters, as well as cyber hygiene practices for users." | ✅ |
| Tested where appropriate, offered at planned intervals | Annex, point 8.1.3 | "The awareness raising programme shall, where appropriate, be tested in terms of effectiveness. The awareness raising programme shall be updated and offered at planned intervals taking into account changes in cyber hygiene practices, and the current threat landscape and risks posed to the relevant entities." | ✅ |
| The directive's measure is seven words | Directive, Article 21(2)(g) | "basic cyber hygiene practices and cybersecurity training;" | ✅ |
| It is the Member States that encourage staff training | Directive, Article 20(2) | "Member States shall ensure that the members of the management bodies of essential and important entities are required to follow training, and shall encourage essential and important entities to offer similar training to their employees on a regular basis" | ✅ |
| An authority may ask for evidence | Directive, Articles 32(2)(g) and 33(2)(f) | "requests for evidence of implementation of cybersecurity policies, such as the results of security audits carried out by a qualified auditor and the respective underlying evidence." | ✅ |

**What these texts do not contain.** No number of days after which a new
employee must be trained, no yearly interval, no list of evidence, no size of
a sample, and no topic beyond the four subjects of point 8.1.2(c). Point 8.2
of the annex is about another thing: the training of employees whose roles
require security skills.

## Defect: the staff awareness page quoted an Article 20(2) the directive does not contain, and reported inspections in four countries (found and fixed 2026-11-13)

<!-- meta: theme=governance; type=fabrication,law-misread,overclaim; date=2026-11-13; surfaces=marketing; guard=apps/web/test/staff-awareness-page-follows-the-texts.test.tsx -->

Found while reading the board-training page as rendered, the same night as
the correction of that page: the two pages are sisters, in English, French
and Polish, and neither had been read against a text.

`/nis2-staff-awareness-training` carried:

| Statement | Why it could not stay |
|---|---|
| Between quotation marks, attributed to Article 20(2): the members of the management bodies "are required to follow training and shall encourage essential and important entities to offer similar training to their employees" | The article begins with the words Member States shall ensure, and they are the subject of the encouragement. The cut made it a duty of the board, which the page then stated as such |
| "Across early NIS2 inspections in Germany, France, Italy and Portugal, a small number of mistakes account for most Article 21(2)(g) findings" | No such finding is on any record here, and France has no act in force |
| "Several national authorities, including ANSSI and BSI, flag onboarding gaps as the most common audit finding"; "the single most common audit finding"; "expected by mature supervisors"; "supervisory practice converges on the rhythm below"; "national guidance is converging" | Attributed to authorities or to their practice, with no source |
| "ENISA's implementing guidance and the Commission's Implementing Regulation (EU) 2024/2690 spell out" the measure for "every essential and important entity"; "ENISA's awareness syllabus" | The regulation binds eleven kinds of provider (Article 1). No ENISA document was read here, so none is cited |
| The baseline "must be delivered" within 30 days; "auditors typically pull a 5 to 10 person sample"; "coverage at 88% is acceptable" | Numbers that no text carries, stated as rules |

The page now says what the two texts say, in their own words in each
language, and marks the rest as what Reglyze recommends: who to train, the
seven topics, the rhythm, the evidence, the six mistakes. The quotation is the
directive's, word for word, and the test holds it against the stored texts.

**The same family** as the enforcement cases removed from the board-training
page the same night, and as the enforcement action removed from three
surfaces in July: a precise statement about what authorities do, with no
source, on a page that a search engine can quote back as one.

**Not read against a text yet:** `/nis2-training-records` and
`/nis2-training`, the other two pages of the training cluster.

## GDPR Article 5(1)(e): how long a record that names a person is kept (read 2026-11-13)

<!-- meta: theme=governance; type=reference; date=2026-11-13; surfaces=marketing; guard=apps/web/test/training-records-page-follows-the-texts.test.tsx -->

- **Source read on 2026-11-13:** Regulation (EU) 2016/679, CELEX 32016R0679,
  in English, French and Polish
  (`https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679`).
  Article 5(1)(e) only; the text is not stored in this repository.
- **Why it is here:** NIS2 sets no retention period for training records, a
  training record names a person, and a public page of ours stated periods of
  5 and 10 years as a standard (next section).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Storage limitation, English | GDPR, Article 5(1)(e) | "kept in a form which permits identification of data subjects for no longer than is necessary for the purposes for which the personal data are processed" | ✅ |
| Storage limitation, French | RGPD, article 5(1)(e) | "conservées sous une forme permettant l'identification des personnes concernées pendant une durée n'excédant pas celle nécessaire au regard des finalités pour lesquelles elles sont traitées" | ✅ |
| Storage limitation, Polish | RODO, art. 5(1)(e) | "przechowywane w formie umożliwiającej identyfikację osoby, której dane dotyczą, przez okres nie dłuższy, niż jest to niezbędne do celów, w których dane te są przetwarzane" | ✅ |
| No retention period for training records in the directive | Directive, Articles 20 and 21, read whole | no period, no register, no record format | ✅ (absence) |
| None in the regulation's point on awareness and training | Implementing Regulation (EU) 2024/2690, annex, point 8, read whole | no period | ✅ (absence) |
| Article 21(4) is about corrective measures | Directive, Article 21(4) | "Member States shall ensure that an entity that finds that it does not comply with the measures provided for in paragraph 2 takes, without undue delay, all necessary, appropriate and proportionate corrective measures." | ✅ |

**Not read:** any national rule on how long training records are kept, and
any limitation period for sanctions. The page sends the reader to their own
act for both.

## Defect: the training records page stated retention periods and cited three guidance documents that no source carries (found and fixed 2026-11-13)

<!-- meta: theme=governance; type=fabrication,wrong-citation,overclaim; date=2026-11-13; surfaces=marketing; guard=apps/web/test/training-records-page-follows-the-texts.test.tsx -->

The third page of the training cluster, in English, French and Polish, read
against the texts and against the product's own code the night its two
sisters were corrected.

| Statement | Why it could not stay |
|---|---|
| "Retention rules: 5 years (staff), 10+ years (management body)", with "five years [...] is the de facto standard across France, Germany, and Italy" and "an audit cycle is typically 3 years" | No text carries any of these periods. The directive sets none, and the GDPR asks for the opposite reasoning: no longer than necessary |
| "ANSSI's NIS2 implementation note, BSI's BSI-CS 134 reference, and ACN's D.lgs. 138/2024 application notes all list training records as a mandatory artifact for inspection" | Three documents cited by name. None was read, none is on record, and France has no act in force |
| "Article 21(4) requires organizations to demonstrate the proportionality and effectiveness of their measures" | Article 21(4) is about corrective measures (row above) |
| "From the first eighteen months of NIS2 inspections in the EU, a handful of record-level mistakes account for the bulk of findings"; "several early enforcement cases have flagged"; what "auditors prefer" and "specifically test" | No inspection finding is on record |

The page now says that no text asks for a register or sets a period, quotes
the GDPR's principle in each language, and sends the reader to their national
act.

**Outside this record.** The same page also misdescribed the product. That is
not a matter of law: it was corrected with the page, and the same test holds
it against the code.

**Left as it was:** the indexed title of the English page ends with "What
Auditors Export". Like "What Auditors Check" on the board-training page, a
title is a marketing decision.

## Defect: the training catalogue and the partner page credited authorities with requests, curricula and a role as "transpositions" (found and fixed 2026-11-13)

<!-- meta: theme=governance,supply-chain; type=fabrication,overclaim,surface-inconsistency; date=2026-11-13; surfaces=marketing; guard=apps/web/test/training-catalogue-and-partner-pages.test.tsx -->

The last two pages read the night the training cluster was corrected:
`/nis2-training` in its five languages (English, Polish, French, Italian,
German), and on `/nis2-msp` the one sentence that carried the same list of
four authorities, in four languages.

| Statement | Why it could not stay | Now |
|---|---|---|
| Partner page: "National authorities (ANSSI, BSI, ACN, CNCS) are now asking MSPs to produce per-client evidence on demand" | No record carries such a request | Article 21(2)(d), in each language's words: each client answers for the security of its relationships with "its direct suppliers or service providers", and the MSP is one |
| Catalogue: content aligned "against the directive text and national transpositions (ANSSI, BSI, ACN, CNCS)" | Four authorities listed as if they were acts | "from the directive's text and from the national acts on Reglyze's record" |
| Catalogue: a training "designed to satisfy NIS2 Article 20(2)" | A course cannot, where a national act reserves the training to a registered provider (`hungary.md`: "By a registered adult-education provider, with a certificate") | "written for" the two provisions, and the Hungarian case named |
| Catalogue: "curricula mandated by national regulators (e.g., ANSSI for OIVs/OSEs in France, BaFin/BSI for German finance)" | Nobody read such curricula | "a training that your national act or your sector's rules require" |
| Catalogue: "There is no NIS2 training certification authority" | True of the directive, said of every country | "The directive creates no certification of NIS2 training" |
| Catalogue: a board track on "who is personally liable and when"; Article 21(2) as "ten minimum cybersecurity hygiene measures" | Article 20(1): the members "can be held liable"; Article 21(2) lists cybersecurity risk-management measures | "what the management body risks"; the directive's term in each language |

## Cyber Resilience Act, Article 2: the products the regulation does not apply to (read 2026-11-14)

<!-- meta: theme=scoping; type=reference; date=2026-11-14; surfaces=data,marketing,i18n,ui; guard=apps/web/test/claims-with-a-source.test.ts -->

- **Source read on 2026-11-14:** Regulation (EU) 2024/2847 (Cyber
  Resilience Act), OJ L, 2024/2847, in English
  (`https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847`),
  reached with a browser: EUR-Lex answers `curl` with an empty 202. Article 2
  and recital 27; the text is not stored in this repository.
- **Why it is here:** the CRA scope checker, the CRA conformity page and the
  classifier put every civil-aviation product outside the regulation, under an
  "aviation-security law" (next section).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Medical devices, in vitro diagnostics, motor vehicles | Art. 2(2) | "This Regulation does not apply to products with digital elements to which the following Union legal acts apply: (a) Regulation (EU) 2017/745; (b) Regulation (EU) 2017/746; (c) Regulation (EU) 2019/2144." | ✅ |
| Civil aviation: certified products only | Art. 2(3) | "This Regulation does not apply to products with digital elements that have been certified in accordance with Regulation (EU) 2018/1139." | ✅ |
| What Regulation (EU) 2018/1139 is for | Recital 27 | "the principal objective of Regulation (EU) 2018/1139" […] "is to establish and maintain a high uniform level of civil aviation safety in the Union" | ✅ |
| Why certification is the test | Recital 27 | "The certification process under Regulation (EU) 2018/1139 ensures the level of assurance aimed for by this Regulation." | ✅ |
| Marine equipment (added to the scope checker 2026-12-12) | Art. 2(4) | "This Regulation does not apply to equipment that falls within the scope of Directive 2014/90/EU of the European Parliament and of the Council" | ✅ |
| Identical spare parts (added 2026-12-12) | Art. 2(6) | "This Regulation does not apply to spare parts that are made available on the market to replace identical components in products with digital elements and that are manufactured according to the same specifications as the components that they are intended to replace." | ✅ |
| National security and defence (added 2026-12-12) | Art. 2(7) | "This Regulation does not apply to products with digital elements developed or modified exclusively for national security or defence purposes or to products specifically designed to process classified information." | ✅ |
| Marine equipment | Art. 2(4) | "This Regulation does not apply to equipment that falls within the scope of Directive 2014/90/EU" | ✅ |
| National security and defence | Art. 2(7) | "This Regulation does not apply to products with digital elements developed or modified exclusively for national security or defence purposes or to products specifically designed to process classified information." | ✅ |

## Defect: the CRA pages put all civil aviation outside the CRA, under an "aviation-security law" (found and fixed 2026-11-14)

<!-- meta: theme=scoping; type=law-misread,scope-error; date=2026-11-14; surfaces=data,marketing,i18n,ui; guard=apps/web/test/claims-with-a-source.test.ts -->

Found by the audit of 2026-11-13 (M12) and read against Article 2 the next
day.

| Statement | Why it could not stay | Now |
|---|---|---|
| "Civil aviation (covered by aviation-security law)", on the CRA conformity page and in the reason the classifier returns; "Civil-aviation equipment" in the scope checker, in 22 languages, "covered by aviation-security law" | Regulation (EU) 2018/1139 is about civil aviation safety; aviation security is another body of law. And Article 2(3) excludes the products certified under that regulation, not all civil-aviation equipment: an uncertified product stays in scope | the certified product, Regulation (EU) 2018/1139 named, Article 2(3) cited |



## Cyber Resilience Act, Articles 28 and 32: who may use Module A, and who signs the declaration (read 2026-11-14)

<!-- meta: theme=scoping,documents; type=reference; date=2026-11-14; surfaces=data,marketing,i18n,ui,doc-gen; guard=apps/web/test/cra-pages-follow-the-regulation.test.ts,packages/regulatory-data/test/cra-conformity-follows-article-32.test.ts -->

- **Source read on 2026-11-14:** Regulation (EU) 2024/2847 (Cyber
  Resilience Act), OJ L, 2024/2847, 20.11.2024, in the Publications Office's
  XHTML of CELEX 32024R2847
  (`https://publications.europa.eu/resource/celex/32024R2847`, requested with
  `Accept: application/xhtml+xml` and `Accept-Language: eng`), because
  EUR-Lex answered nothing from about 16:05 UTC. The same articles were read in
  the 21 other languages the product speaks, for the translations. The text is
  not stored in this repository.
- **Why it is here:** the CRA landing, FAQ, home strip and scope checker said
  that about 90% of products may use Module A, that Reglyze issues the EU
  declaration of conformity and that a notified body is needed only for Class II
  and critical products; the logged-in screens and the EU declaration's point 7
  gave free and open-source software no route to Module A (next section).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Scope | Art. 2(1) | "This Regulation applies to products with digital elements made available on the market, the intended purpose or reasonably foreseeable use of which includes a direct or indirect logical or physical data connection to a device or network." | ✅ |
| Spare parts | Art. 2(6) | "This Regulation does not apply to spare parts that are made available on the market to replace identical components in products with digital elements and that are manufactured according to the same specifications as the components that they are intended to replace." | ✅ |
| Making available | Art. 3(22) | "‘making available on the market’ means the supply of a product with digital elements for distribution or use on the Union market in the course of a commercial activity, whether in return for payment or free of charge" | ✅ |
| Important products | Art. 7(1) | "Products with digital elements which have the core functionality of a product category set out in Annex III shall be considered to be important products with digital elements and shall be subject to the conformity assessment procedures referred to in Article 32(2) and (3)." | ✅ |
| Critical products | Art. 8(1) | "[…] to determine which products with digital elements that have the core functionality of a product category that is set out in Annex IV to this Regulation are to be required to obtain a European cybersecurity certificate at assurance level at least ‘substantial’ […]"; "Where no delegated acts as referred to in the first subparagraph of this paragraph have been adopted, products with digital elements which have the core functionality of a product category as set out in Annex IV shall be subject to the conformity assessment procedures referred to in Article 32(3)." | ✅ |
| Who draws up the declaration, and when | Art. 13(12) | "Where compliance […] has been demonstrated by that conformity assessment procedure, manufacturers shall draw up the EU declaration of conformity in accordance with Article 28 and affix the CE marking in accordance with Article 30." | ✅ |
| What the declaration states | Art. 28(1) | "The EU declaration of conformity shall be drawn up by manufacturers in accordance with Article 13(12) and state that the fulfilment of the applicable essential cybersecurity requirements set out in Annex I has been demonstrated." | ✅ |
| Who answers for it | Art. 28(4) | "By drawing up the EU declaration of conformity, the manufacturer shall assume responsibility for the compliance of the product with digital elements." | ✅ |
| CE marking | Art. 30(3) | "The CE marking shall be affixed before the product with digital elements is placed on the market." | ✅ |
| The four procedures | Art. 32(1) | "(a) the internal control procedure (based on module A) set out in Annex VIII; (b) the EU-type examination procedure (based on module B) set out in Annex VIII followed by conformity to EU-type based on internal production control (based on module C) set out in Annex VIII; (c) a conformity assessment based on full quality assurance (based on module H) set out in Annex VIII; or (d) where available and applicable, a European cybersecurity certification scheme pursuant to Article 27(9)." | ✅ |
| Class I | Art. 32(2) | "Where […] the manufacturer has not applied or has applied only in part harmonised standards, common specifications or European cybersecurity certification schemes at assurance level at least ‘substantial’ as referred to in Article 27, or where such harmonised standards, common specifications or European cybersecurity certification schemes do not exist, the product with digital elements concerned and the processes put in place by the manufacturer shall be submitted with regard to those essential cybersecurity requirements to either of the following procedures: (a) the EU-type examination procedure (based on module B) […] followed by conformity to EU-type based on internal production control (based on module C) […]; or (b) a conformity assessment based on full quality assurance (based on module H) set out in Annex VIII." | ✅ |
| Class II | Art. 32(3) | "(a) EU-type examination procedure (based on module B) […] followed by conformity to EU-type based on internal production control (based on module C) […]; (b) a conformity assessment based on full quality assurance (based on module H) […]; or (c) where available and applicable, a European cybersecurity certification scheme pursuant to Article 27(9) of this Regulation at assurance level at least ‘substantial’ pursuant to Regulation (EU) 2019/881." | ✅ |
| Critical | Art. 32(4) | "(a) a European cybersecurity certification scheme in accordance with Article 8(1); or (b) where the conditions in Article 8(1) are not met, any of the procedures referred to in paragraph 3 of this Article." | ✅ |
| Free and open-source software | Art. 32(5) | "Manufacturers of products with digital elements qualifying as free and open-source software, which fall under the categories set out in Annex III, shall be able to demonstrate conformity with the essential cybersecurity requirements set out in Annex I by using one of the procedures referred to in paragraph 1 of this Article, provided that the technical documentation referred to in Article 31 is made available to the public at the time of the placing on the market of those products." | ✅ |
| Entry into force, and when the reporting obligations apply | Art. 71 | "This Regulation shall enter into force on the twentieth day following that of its publication in the Official Journal of the European Union."; "This Regulation shall apply from 11 December 2027. However, Article 14 shall apply from 11 September 2026 and Chapter IV (Articles 35 to 51) shall apply from 11 June 2026." | ✅ |
| Point 7 of the declaration | Annex V, point 7 | "Where applicable, the name and number of the notified body, a description of the conformity assessment procedure performed and identification of the certificate issued" | ✅ |
| Module A | Annex VIII, Part I, point 1 | "Internal control is the conformity assessment procedure whereby the manufacturer fulfils the obligations set out in points 2, 3 and 4 of this Part, and ensures and declares on its sole responsibility that the products with digital elements satisfy all the essential cybersecurity requirements set out in Part I of Annex I and the manufacturer meets the essential cybersecurity requirements set out in Part II of Annex I." | ✅ |

## Defect: the CRA pages promised Module A to most products, said Reglyze issues the declaration and offered a review that does not exist (found and fixed 2026-11-14)

<!-- meta: theme=scoping,documents; type=law-misread,fabrication,overclaim,scope-error,i18n; date=2026-11-14; surfaces=data,marketing,i18n,ui,doc-gen; guard=apps/web/test/cra-pages-follow-the-regulation.test.ts,packages/regulatory-data/test/cra-conformity-follows-article-32.test.ts -->

Found by the audit of 2026-11-13 (M12) and read against the articles above the
next day. Each row held in all 22 languages unless it names some.

| Statement | Why it could not stay | Now |
|---|---|---|
| "About 90% of products, the 'default' class, qualify for Module A"; "most products self-certify under Module A" (FAQ, scope checker, home strip, landing, the logged-in subtitle) | The regulation gives no share. The 90% is an estimate published with the Commission's 2022 proposal (EPRS briefing, 2022: `https://www.europarl.europa.eu/RegData/etudes/BRIE/2022/739259/EPRS_BRI(2022)739259_EN.pdf`; CNECT and ENISA slides, 2023: `https://www.enisa.europa.eu/sites/default/files/all_files/3.%20Slides_CRA%20proposal_CNECT_RS_Jan2023.pdf`), and "most products are default" has only secondary sources. Module A is not the default product's alone either: Article 32(2) opens it to Class I on conditions, Article 32(5) to free and open-source software | the class decides, by Article 32, and no share is given |
| A notified body "only for 'important' Class II and 'critical' products"; "most 'important' Class I products can self-certify" (FAQ) | Article 32(2) sends a Class I product to Module B+C or H unless harmonised standards, common specifications or a European scheme at level ‘substantial’ were applied in full; a critical product takes the certificate a delegated act requires (Art. 8(1)), otherwise the Class II procedures (Art. 32(4)) | the answer class by class, Article 32(2) to (5) cited |
| Critical: "a notified body is required, and a European cybersecurity certificate (EUCC, assurance level 'substantial') may be mandated under a future delegated act" (scope checker, logged-in screens) | Article 8(1) names no scheme; Article 32(4) asks for the certificate a delegated act requires, otherwise the procedures of Article 32(3), where a European scheme can stand in for the notified body | the note of Article 32(4), no scheme named |
| "Reglyze issues it once every essential requirement is met" (FAQ); "issue your own EU Declaration of Conformity" | Article 28: the manufacturer draws up the declaration and assumes responsibility for the product's compliance, once the conformity assessment has demonstrated it (Art. 13(12)) | Reglyze prepares the declaration for the manufacturer's signature |
| Class II: "our verified-review add-on bridges you to a notified body"; critical: "the verified-review add-on handles the escalation" | Reglyze sells no such add-on: no price in `packages/shared/src/pricing/curve.ts` or `cra-curve.ts`, no route in `apps/core-api`, and no other page offers it | removed, with nothing in its place |
| "the AI generates your Annex VII technical documentation and EU Declaration of Conformity, in your language" (scope checker); "in your language" (landing) | The assembler writes both documents in English; only the PDF's chrome and the assessment's rationale follow a language (`apps/core-api/src/routes/cra-documents.routes.ts`) | "Reglyze assembles them from your answers", no language promised |
| Scope checker: "Does your product contain digital elements (software or firmware)?"; "Placed on the market or put into service in the EU"; FAQ: "any product with digital elements" | Article 2(1) asks for a data connection, direct or indirect, to a device or network; Article 3(22) defines making available on the market; Article 2 excludes medical and in vitro diagnostic devices, motor vehicles, certified civil aviation, marine equipment, identical spare parts, national security and defence | the question of Article 2(1), the definition of Article 3(22), the exclusions listed in the FAQ |
| Logged-in screens: "This class cannot self-certify under Module A: a notified body is required"; the EU declaration's point 7: notified body "required for important_1 products" | Article 32(5) opens Module A to free and open-source software in Annex III whose technical documentation is public; Article 32(2) needs no notified body for Class I where the standards were applied in full; Article 32(3) and (4) let a European scheme or certificate stand in for the notified body | the note, the route line and point 7 say what Article 32 opens to the class |
| Portuguese "entram em vigor", Dutch "worden van kracht", Croatian "stupaju na snagu", for 11 September 2026 | The regulation entered into force on the twentieth day after its publication of 20 November 2024 (Art. 71(1)); 11 September 2026 is when Article 14 applies (Art. 71(2)) | "passam a aplicar-se", "gaan gelden", "počinju se primjenjivati" |
| Polish "Produkt istotny", "Istotny" and "Istotne klasy I" for the important classes | "istotny" is the Polish text's word for the ‘substantial’ assurance level; the important products are "ważne produkty z elementami cyfrowymi" | "ważny", "ważne" |
| Greek "Μονάδα Α", "Κατηγορία I" | The Greek text says "ενότητα Α" for a module and "κλάση I" for a class | "ενότητα", "κλάση" |



## Cyber Resilience Act: the Official Journal text, now stored, and what the CRA guides rely on (read 2026-11-20)

<!-- meta: theme=scoping,documents; type=reference; date=2026-11-20; surfaces=marketing; guard=apps/web/test/cra-seo-pages-follow-the-regulation.test.tsx -->

- **Source read on 2026-11-20:** Regulation (EU) 2024/2847 (Cyber
  Resilience Act), OJ L, 2024/2847, 20.11.2024, in the Publications Office's
  XHTML of CELEX 32024R2847
  (`http://publications.europa.eu/resource/celex/32024R2847`, requested with
  `Accept: application/xhtml+xml` and `Accept-Language: eng`), which resolved
  to the manifestation
  `cellar/21b7d4eb-a6e2-11ef-85f0-01aa75ed71a1.0006.03/DOC_1` (sha256
  `fe0cca4a0caec50e7cf5a91432b94a19b211f86be8584fdba56372bdcea571ed`).
  EUR-Lex answers an automated client with an empty 202.
- **Stored:** reduced to one line per block at
  `docs/research/eur-lex/cra-2024-2847-en.txt` (sha256
  `0e985a1197f19c204148183c7b86800c1b6ae31dc3bf1ce9234d1a0ef950a049`), so
  that a test reads the regulation's own words. The sections of 2026-11-14
  above read the same text without storing it.
- **Corrigenda:** four exist. In English, R(01) on the title, R(02) on
  Article 64(10) ("paragraphs 2 to 9") and R(04) of 17 October 2025 on
  Article 67, where the new point of Directive (EU) 2020/1828 is numbered
  "72." instead of "69.". R(03) of 3 October 2025 exists in French only
  and corrects Annex I, Part I, point (2)(c) of the French text (« à ce
  leurs » becomes « à ce que leurs »). None touches a passage below.
- **Also read on 2026-11-20:** Annex V, point 3 in French and in German
  (manifestations `…0009.03/DOC_1` and `…0004.03/DOC_1` of the same work).
- **Why it is here:** the three CRA guides
  (`/en/cra/cra-self-assessment-module-a`,
  `/en/cra/cra-technical-documentation-annex-vii` and
  `/en/cra/cra-conformity-assessment`, written in
  `apps/web/src/lib/cra-seo.ts`) said more than the regulation and quoted
  words it does not hold (next section). Articles 2(1), 8(1), 28(4) and 32 are
  recorded above, on 2026-11-14.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| What a product with digital elements is | Art. 3(1) | "‘product with digital elements’ means a software or hardware product and its remote data processing solutions, including software or hardware components being placed on the market separately;" | ✅ |
| Remote data processing | Art. 3(2) | "‘remote data processing’ means data processing at a distance for which the software is designed and developed by the manufacturer, or under the responsibility of the manufacturer, and the absence of which would prevent the product with digital elements from performing one of its functions;" | ✅ |
| A cloud service outside a manufacturer's responsibility | Recital 12 | "[…] websites that do not support the functionality of a product with digital elements, or cloud services designed and developed outside the responsibility of a manufacturer of a product with digital elements do not fall within the scope of this Regulation." | ✅ |
| The risk assessment says whether and how each requirement applies | Art. 13(3) | "The cybersecurity risk assessment shall indicate whether and, if so in what manner, the security requirements set out in Part I, point (2), of Annex I are applicable to the relevant product with digital elements and how those requirements are implemented […]" | ✅ |
| Documents for an authority | Art. 13(22) | "Manufacturers shall, upon a reasoned request from a market surveillance authority, provide that authority, in a language which can be easily understood by that authority, with all the information and documentation, in paper or electronic form, necessary to demonstrate the conformity of the product with digital elements and of the processes put in place by the manufacturer with the essential cybersecurity requirements set out in Annex I." | ✅ |
| Harmonised standards | Art. 27(1) | "Products with digital elements and processes put in place by the manufacturer which are in conformity with harmonised standards or parts thereof, the references of which have been published in the Official Journal of the European Union, shall be presumed to be in conformity with the essential cybersecurity requirements set out in Annex I covered by those standards or parts thereof. The Commission shall, in accordance with Article 10(1) of Regulation (EU) No 1025/2012, request one or more European standardisation organisations to draft harmonised standards for the essential cybersecurity requirements set out in Annex I to this Regulation." | ✅ |
| A certificate in place of a third party | Art. 27(9) | "Furthermore, the issuance of a European cybersecurity certificate issued under such schemes, at least at assurance level ‘substantial’, eliminates the obligation of a manufacturer to carry out a third-party conformity assessment for the corresponding requirements, as set out in Article 32(2), points (a) and (b), and Article 32(3), points (a) and (b), of this Regulation." | ✅ |
| Accreditation, where applicable | Art. 42(2) | "[…] as well as, where applicable, by an accreditation certificate issued by a national accreditation body attesting that the conformity assessment body fulfils the requirements laid down in Article 39." | ✅ |
| A notification without accreditation | Art. 43(5) | "The body concerned may perform the activities of a notified body only where no objections are raised by the Commission or the other Member States within two weeks of a notification where an accreditation certificate is used or within two months of a notification where accreditation is not used." | ✅ |
| The scheme the critical categories already use | Recital 46 | "The categories of critical products with digital elements set out in an annex to this Regulation, due to their criticality, already widely use various forms of certification, and are also covered by the European Common Criteria-based cybersecurity certification scheme (EUCC) set out in Commission Implementing Regulation (EU) 2024/482 […]". Article 8 names no scheme. | ✅ |
| Automatic updates | Annex I, Part I, point (2)(c) | "ensure that vulnerabilities can be addressed through security updates, including, where applicable, through automatic security updates that are installed within an appropriate timeframe enabled as a default setting, with a clear and easy-to-use opt-out mechanism, through the notification of available updates to users, and the option to temporarily postpone them;" | ✅ |
| The software bill of materials | Annex I, Part II, point (1) | "identify and document vulnerabilities and components contained in products with digital elements, including by drawing up a software bill of materials in a commonly used and machine-readable format covering at the very least the top-level dependencies of the products;" | ✅ |
| The declaration's point 3, in English, French and German | Annex V, point 3 | "A statement that the EU declaration of conformity is issued under the sole responsibility of the provider"; « attestation certifiant que la déclaration UE de conformité est établie sous la seule responsabilité du fournisseur »; „eine Erklärung darüber, dass der Anbieter die alleinige Verantwortung für die Ausstellung der EU-Konformitätserklärung trägt“ | ✅ |
| The declaration's point 6 | Annex V, point 6 | "References to any relevant harmonised standards used or any other common specification or cybersecurity certification in relation to which conformity is declared" | ✅ |
| The risk assessment in the documentation | Annex VII, point 3 | "an assessment of the cybersecurity risks against which the product with digital elements is designed, developed, produced, delivered and maintained pursuant to Article 13, including how the essential cybersecurity requirements set out in Part I of Annex I are applicable;" | ✅ |
| Specifications other than harmonised standards | Annex VII, point 5 | "a list of the harmonised standards applied in full or in part the references of which have been published in the Official Journal of the European Union, common specifications as set out in Article 27 of this Regulation or European cybersecurity certification schemes adopted pursuant to Regulation (EU) 2019/881 pursuant to Article 27(8) of this Regulation, and, where those harmonised standards, common specifications or European cybersecurity certification schemes have not been applied, descriptions of the solutions adopted to meet the essential cybersecurity requirements set out in Parts I and II of Annex I, including a list of other relevant technical specifications applied." | ✅ |
| The bill of materials, on request | Annex VII, point 8 | "where applicable, the software bill of materials, further to a reasoned request from a market surveillance authority provided that it is necessary in order for that authority to be able to check compliance with the essential cybersecurity requirements set out in Annex I." | ✅ |
| The four modules' names | Annex VIII, Parts I to IV | "Conformity assessment procedure based on internal control (based on module A)"; "EU-type examination (based on module B)"; "Conformity to type based on internal production control (based on module C)"; "Conformity based on full quality assurance (based on module H)" | ✅ |
| Words the text does not hold | the whole text | "62443", "18031", "other technical solution", "sole responsibility of the manufacturer": none is found | ✅ |

## Defect: the CRA guides said more than the regulation, quoted words it does not hold and printed their bullets around a dash (found and fixed 2026-11-20)

<!-- meta: theme=scoping,documents; type=law-misread,overclaim,wrong-citation; date=2026-11-20; surfaces=marketing; guard=apps/web/test/cra-seo-pages-follow-the-regulation.test.tsx -->

Found while rewriting the guides' em dashes, and read against the text
above. The guides exist in English only.

| Statement | Why it could not stay | Now |
|---|---|---|
| The Act covers products with digital elements, "software or firmware that can connect to a device or network" | Article 3(1): "a software or hardware product and its remote data processing solutions"; Article 2(1) asks for a direct or indirect, logical or physical data connection to a device or network | the words of Articles 2(1) and 3(1) |
| Class II: "A notified body is always required for these", "self-assessment is off the table"; "Class II and critical products cannot self-assess" | Article 32(3)(c) also opens a European cybersecurity certification scheme at assurance level at least ‘substantial’, where one is available and applicable; Article 32(5) opens every procedure of Article 32(1), Module A included, to free and open-source software in Annex III whose technical documentation is public | a notified body unless such a scheme is available and applicable; a bullet for open-source software on both pages that list the classes |
| Critical: "A notified body is required, and a European cybersecurity certificate (EUCC, assurance level "substantial") may be mandated under a future delegated act"; critical products "always require a notified body" | Article 8(1) names no scheme and says "at least"; under Article 32(4) the certificate is the procedure where a delegated act requires one, otherwise the procedures of Article 32(3). Recital 46 notes that the EUCC covers these categories: which scheme a delegated act requires is that act's choice | "A European cybersecurity certificate at assurance level at least "substantial" where a Commission delegated act requires one (Article 8(1)); otherwise the procedures of Class II (Article 32(4))." |
| Class I: Module A where standards, common specifications or a certificate "fully cover the essential requirements" | Article 32(2) asks whether the manufacturer has applied harmonised standards, common specifications or a European scheme in full | "only where the manufacturer has applied in full …" |
| The declaration is issued "under the sole responsibility of the manufacturer"; Module A is "conformity assessment based on internal control" | Neither is the text's: Annex V, point 3 says "provider" (« fournisseur » in French, „Anbieter“ in German); Annex VIII, Part I is named "Conformity assessment procedure based on internal control", and its point 1 has the manufacturer "ensures and declares on its sole responsibility" | the words of Annex VIII, Part I |
| A standard not yet harmonised is cited in the documentation and the declaration as an "other technical solution"; "Today, IEC 62443-4-1, IEC 62443-4-2 and EN 18031" are the standards to assess against | The regulation uses neither term and names no standard: Annex VII, point 5 lists the "other relevant technical specifications applied", and Annex V, point 6 references harmonised standards, common specifications and certification | "The CRA names no standard"; the technical documentation lists the other specifications applied (Annex VII, point 5); the three standards are named as what the dossier Reglyze assembles lists |
| "The CRA lets an authority demand" the software bill of materials | Annex VII, point 8: "further to a reasoned request from a market surveillance authority provided that it is necessary in order for that authority to be able to check compliance" | the reasoned request and the need, as in Annex VII, point 8; Article 13(22) for the other documents |
| "The CRA's harmonised standards (developed by CEN/CENELEC) are still being finalised"; "None is yet cited as a CRA harmonised standard" | Statements of a moment, which a page cannot keep true. Article 27(1): the Commission requests "one or more European standardisation organisations", and the presumption follows the publication of a reference in the Official Journal | the rule of Article 27(1), with no statement of a moment |
| Default products are "the large majority of products", "the bulk of in-scope products", "the largest population of in-scope products" | The adopted text gives no share (2026-11-14, above) | no share |
| "an independent, accredited conformity-assessment body"; "an accredited third party" | Articles 42(2) and 43(5) let a body be notified without accreditation | "an independent conformity assessment body, notified under the CRA" |
| Every bullet printed with an em dash between its bold term and its text (`apps/web/src/app/[locale]/cra/cra-seo-article.tsx`) | No string a reader sees carries an em dash | the term, a colon, the text |



## DORA, Regulation (EU) 2022/2554: the provisions its crosswalk quotes (read 2026-11-14)

<!-- meta: theme=documents; type=reference; date=2026-11-14; surfaces=data,doc-gen; guard=packages/regulatory-data/test/dora-crosswalk-quotes.test.ts -->

- **Source read on 2026-11-14:** Regulation (EU) 2022/2554 of 14 December
  2022 on digital operational resilience for the financial sector (DORA),
  OJ L 333, 27.12.2022, p. 1, CELEX 32022R2554, and Directive (EU)
  2022/2555 (NIS2), OJ L 333, 27.12.2022, p. 80, CELEX 32022L2555, both in
  English, as the Publications Office serves them
  (`https://publications.europa.eu/resource/celex/<CELEX>`, XHTML, asked
  with `Accept-Language: eng`). EUR-Lex itself said it was "temporarily not
  fully available" that day.
- **What it is for:** each row of the DORA register prints, under "Overlap
  with NIS2", the `overlapArea` of an entry of the DORA crosswalk
  (`packages/regulatory-data/src/crosswalks-dora.ts`): words of the DORA
  provision the row cites, then words of the NIS2 provision the row is
  mapped to. Every passage there between “ and ” must be found, word for
  word, in that provision as recorded below.
  `packages/regulatory-data/test/dora-crosswalk-quotes.test.ts` reads this
  section and checks it.
- **How it is written:** one `### DORA Article …` or `### NIS2 Article …`
  heading per provision a row cites, then the provision as a quote: whole
  paragraphs, with their points run in. For a row that cites a whole
  article (Articles 7, 17, 18, 19, 20, 22, 23, 24, 25, 26, 27 and 30), the
  paragraphs its text quotes. The points of NIS2 Article 21(2) are quoted
  elsewhere in this file too; they are repeated here so that the test reads
  one place.

### DORA Article 5(2)

> 2. The management body of the financial entity shall define, approve,
> oversee and be responsible for the implementation of all arrangements
> related to the ICT risk management framework referred to in Article 6(1).
> For the purposes of the first subparagraph, the management body shall: (a)
> bear the ultimate responsibility for managing the financial entity’s ICT
> risk; (b) put in place policies that aim to ensure the maintenance of high
> standards of availability, authenticity, integrity and confidentiality, of
> data; (c) set clear roles and responsibilities for all ICT-related
> functions and establish appropriate governance arrangements to ensure
> effective and timely communication, cooperation and coordination among
> those functions; (d) bear the overall responsibility for setting and
> approving the digital operational resilience strategy as referred to in
> Article 6(8), including the determination of the appropriate risk
> tolerance level of ICT risk of the financial entity, as referred to in
> Article 6(8), point (b); (e) approve, oversee and periodically review the
> implementation of the financial entity’s ICT business continuity policy
> and ICT response and recovery plans, referred to, respectively, in Article
> 11(1) and (3), which may be adopted as a dedicated specific policy forming
> an integral part of the financial entity’s overall business continuity
> policy and response and recovery plan; (f) approve and periodically review
> the financial entity’s ICT internal audit plans, ICT audits and material
> modifications to them; (g) allocate and periodically review the
> appropriate budget to fulfil the financial entity’s digital operational
> resilience needs in respect of all types of resources, including relevant
> ICT security awareness programmes and digital operational resilience
> training referred to in Article 13(6), and ICT skills for all staff; (h)
> approve and periodically review the financial entity’s policy on
> arrangements regarding the use of ICT services provided by ICT third-party
> service providers; (i) put in place, at corporate level, reporting
> channels enabling it to be duly informed of the following: (i)
> arrangements concluded with ICT third-party service providers on the use
> of ICT services, (ii) any relevant planned material changes regarding the
> ICT third-party service providers, (iii) the potential impact of such
> changes on the critical or important functions subject to those
> arrangements, including a risk analysis summary to assess the impact of
> those changes, and at least major ICT-related incidents and their impact,
> as well as response, recovery and corrective measures.

### DORA Article 5(3)

> 3. Financial entities, other than microenterprises, shall establish a role
> in order to monitor the arrangements concluded with ICT third-party
> service providers on the use of ICT services, or shall designate a member
> of senior management as responsible for overseeing the related risk
> exposure and relevant documentation.

### DORA Article 5(4)

> 4. Members of the management body of the financial entity shall actively
> keep up to date with sufficient knowledge and skills to understand and
> assess ICT risk and its impact on the operations of the financial entity,
> including by following specific training on a regular basis, commensurate
> to the ICT risk being managed.

### DORA Article 6(1)

> 1. Financial entities shall have a sound, comprehensive and
> well-documented ICT risk management framework as part of their overall
> risk management system, which enables them to address ICT risk quickly,
> efficiently and comprehensively and to ensure a high level of digital
> operational resilience.

### DORA Article 6(2)

> 2. The ICT risk management framework shall include at least strategies,
> policies, procedures, ICT protocols and tools that are necessary to duly
> and adequately protect all information assets and ICT assets, including
> computer software, hardware, servers, as well as to protect all relevant
> physical components and infrastructures, such as premises, data centres
> and sensitive designated areas, to ensure that all information assets and
> ICT assets are adequately protected from risks including damage and
> unauthorised access or usage.

### DORA Article 6(4)

> 4. Financial entities, other than microenterprises, shall assign the
> responsibility for managing and overseeing ICT risk to a control function
> and ensure an appropriate level of independence of such control function
> in order to avoid conflicts of interest. Financial entities shall ensure
> appropriate segregation and independence of ICT risk management functions,
> control functions, and internal audit functions, according to the three
> lines of defence model, or an internal risk management and control model.

### DORA Article 6(8)

> 8. The ICT risk management framework shall include a digital operational
> resilience strategy setting out how the framework shall be implemented. To
> that end, the digital operational resilience strategy shall include
> methods to address ICT risk and attain specific ICT objectives, by: (a)
> explaining how the ICT risk management framework supports the financial
> entity’s business strategy and objectives; (b) establishing the risk
> tolerance level for ICT risk, in accordance with the risk appetite of the
> financial entity, and analysing the impact tolerance for ICT disruptions;
> (c) setting out clear information security objectives, including key
> performance indicators and key risk metrics; (d) explaining the ICT
> reference architecture and any changes needed to reach specific business
> objectives; (e) outlining the different mechanisms put in place to detect
> ICT-related incidents, prevent their impact and provide protection from
> it; (f) evidencing the current digital operational resilience situation on
> the basis of the number of major ICT-related incidents reported and the
> effectiveness of preventive measures; (g) implementing digital operational
> resilience testing, in accordance with Chapter IV of this Regulation; (h)
> outlining a communication strategy in the event of ICT-related incidents
> the disclosure of which is required in accordance with Article 14.

### DORA Article 7

> In order to address and manage ICT risk, financial entities shall use and
> maintain updated ICT systems, protocols and tools that are: (a)
> appropriate to the magnitude of operations supporting the conduct of their
> activities, in accordance with the proportionality principle as referred
> to in Article 4; (b) reliable; (c) equipped with sufficient capacity to
> accurately process the data necessary for the performance of activities
> and the timely provision of services, and to deal with peak orders,
> message or transaction volumes, as needed, including where new technology
> is introduced; (d) technologically resilient in order to adequately deal
> with additional information processing needs as required under stressed
> market conditions or other adverse situations.

### DORA Article 8(1)

> 1. As part of the ICT risk management framework referred to in Article
> 6(1), financial entities shall identify, classify and adequately document
> all ICT supported business functions, roles and responsibilities, the
> information assets and ICT assets supporting those functions, and their
> roles and dependencies in relation to ICT risk. Financial entities shall
> review as needed, and at least yearly, the adequacy of this classification
> and of any relevant documentation.

### DORA Article 8(2)

> 2. Financial entities shall, on a continuous basis, identify all sources
> of ICT risk, in particular the risk exposure to and from other financial
> entities, and assess cyber threats and ICT vulnerabilities relevant to
> their ICT supported business functions, information assets and ICT assets.
> Financial entities shall review on a regular basis, and at least yearly,
> the risk scenarios impacting them.

### DORA Article 8(4)

> 4. Financial entities shall identify all information assets and ICT
> assets, including those on remote sites, network resources and hardware
> equipment, and shall map those considered critical. They shall map the
> configuration of the information assets and ICT assets and the links and
> interdependencies between the different information assets and ICT assets.

### DORA Article 9(2)

> 2. Financial entities shall design, procure and implement ICT security
> policies, procedures, protocols and tools that aim to ensure the
> resilience, continuity and availability of ICT systems, in particular for
> those supporting critical or important functions, and to maintain high
> standards of availability, authenticity, integrity and confidentiality of
> data, whether at rest, in use or in transit.

### DORA Article 9(3)

> 3. In order to achieve the objectives referred to in paragraph 2,
> financial entities shall use ICT solutions and processes that are
> appropriate in accordance with Article 4. Those ICT solutions and
> processes shall: (a) ensure the security of the means of transfer of data;
> (b) minimise the risk of corruption or loss of data, unauthorised access
> and technical flaws that may hinder business activity; (c) prevent the
> lack of availability, the impairment of the authenticity and integrity,
> the breaches of confidentiality and the loss of data; (d) ensure that data
> is protected from risks arising from data management, including poor
> administration, processing-related risks and human error.

### DORA Article 9(4)(c)

> (c) implement policies that limit the physical or logical access to
> information assets and ICT assets to what is required for legitimate and
> approved functions and activities only, and establish to that end a set of
> policies, procedures and controls that address access rights and ensure a
> sound administration thereof;

### DORA Article 9(4)(d)

> (d) implement policies and protocols for strong authentication mechanisms,
> based on relevant standards and dedicated control systems, and protection
> measures of cryptographic keys whereby data is encrypted based on results
> of approved data classification and ICT risk assessment processes;

### DORA Article 9(4)(e)

> (e) implement documented policies, procedures and controls for ICT change
> management, including changes to software, hardware, firmware components,
> systems or security parameters, that are based on a risk assessment
> approach and are an integral part of the financial entity’s overall change
> management process, in order to ensure that all changes to ICT systems are
> recorded, tested, assessed, approved, implemented and verified in a
> controlled manner;

### DORA Article 9(4)(f)

> (f) have appropriate and comprehensive documented policies for patches and
> updates.

### DORA Article 10(1)

> 1. Financial entities shall have in place mechanisms to promptly detect
> anomalous activities, in accordance with Article 17, including ICT network
> performance issues and ICT-related incidents, and to identify potential
> material single points of failure. All detection mechanisms referred to in
> the first subparagraph shall be regularly tested in accordance with
> Article 25.

### DORA Article 10(2)

> 2. The detection mechanisms referred to in paragraph 1 shall enable
> multiple layers of control, define alert thresholds and criteria to
> trigger and initiate ICT-related incident response processes, including
> automatic alert mechanisms for relevant staff in charge of ICT-related
> incident response.

### DORA Article 10(3)

> 3. Financial entities shall devote sufficient resources and capabilities
> to monitor user activity, the occurrence of ICT anomalies and ICT-related
> incidents, in particular cyber-attacks.

### DORA Article 11(1)

> 1. As part of the ICT risk management framework referred to in Article
> 6(1) and based on the identification requirements set out in Article 8,
> financial entities shall put in place a comprehensive ICT business
> continuity policy, which may be adopted as a dedicated specific policy,
> forming an integral part of the overall business continuity policy of the
> financial entity.

### DORA Article 11(4)

> 4. Financial entities shall put in place, maintain and periodically test
> appropriate ICT business continuity plans, notably with regard to critical
> or important functions outsourced or contracted through arrangements with
> ICT third-party service providers.

### DORA Article 11(6)

> 6. As part of their comprehensive ICT risk management, financial entities
> shall: (a) test the ICT business continuity plans and the ICT response and
> recovery plans in relation to ICT systems supporting all functions at
> least yearly, as well as in the event of any substantive changes to ICT
> systems supporting critical or important functions; (b) test the crisis
> communication plans established in accordance with Article 14. For the
> purposes of the first subparagraph, point (a), financial entities, other
> than microenterprises, shall include in the testing plans scenarios of
> cyber-attacks and switchovers between the primary ICT infrastructure and
> the redundant capacity, backups and redundant facilities necessary to meet
> the obligations set out in Article 12. Financial entities shall regularly
> review their ICT business continuity policy and ICT response and recovery
> plans, taking into account the results of tests carried out in accordance
> with the first subparagraph and recommendations stemming from audit checks
> or supervisory reviews.

### DORA Article 12(1)

> 1. For the purpose of ensuring the restoration of ICT systems and data
> with minimum downtime, limited disruption and loss, as part of their ICT
> risk management framework, financial entities shall develop and document:
> (a) backup policies and procedures specifying the scope of the data that
> is subject to the backup and the minimum frequency of the backup, based on
> the criticality of information or the confidentiality level of the data;
> (b) restoration and recovery procedures and methods.

### DORA Article 12(2)

> 2. Financial entities shall set up backup systems that can be activated in
> accordance with the backup policies and procedures, as well as restoration
> and recovery procedures and methods. The activation of backup systems
> shall not jeopardise the security of the network and information systems
> or the availability, authenticity, integrity or confidentiality of data.
> Testing of the backup procedures and restoration and recovery procedures
> and methods shall be undertaken periodically.

### DORA Article 12(3)

> 3. When restoring backup data using own systems, financial entities shall
> use ICT systems that are physically and logically segregated from the
> source ICT system. The ICT systems shall be securely protected from any
> unauthorised access or ICT corruption and allow for the timely restoration
> of services making use of data and system backups as necessary. For
> central counterparties, the recovery plans shall enable the recovery of
> all transactions at the time of disruption to allow the central
> counterparty to continue to operate with certainty and to complete
> settlement on the scheduled date. Data reporting service providers shall
> additionally maintain adequate resources and have back-up and restoration
> facilities in place in order to offer and maintain their services at all
> times.

### DORA Article 13(1)

> 1. Financial entities shall have in place capabilities and staff to gather
> information on vulnerabilities and cyber threats, ICT-related incidents,
> in particular cyber-attacks, and analyse the impact they are likely to
> have on their digital operational resilience.

### DORA Article 13(2)

> 2. Financial entities shall put in place post ICT-related incident reviews
> after a major ICT-related incident disrupts their core activities,
> analysing the causes of disruption and identifying required improvements
> to the ICT operations or within the ICT business continuity policy
> referred to in Article 11. Financial entities, other than
> microenterprises, shall, upon request, communicate to the competent
> authorities, the changes that were implemented following post ICT-related
> incident reviews as referred to in the first subparagraph. The post
> ICT-related incident reviews referred to in the first subparagraph shall
> determine whether the established procedures were followed and the actions
> taken were effective, including in relation to the following: (a) the
> promptness in responding to security alerts and determining the impact of
> ICT-related incidents and their severity; (b) the quality and speed of
> performing a forensic analysis, where deemed appropriate; (c) the
> effectiveness of incident escalation within the financial entity; (d) the
> effectiveness of internal and external communication.

### DORA Article 13(3)

> 3. Lessons derived from the digital operational resilience testing carried
> out in accordance with Articles 26 and 27 and from real life ICT-related
> incidents, in particular cyber-attacks, along with challenges faced upon
> the activation of ICT business continuity plans and ICT response and
> recovery plans, together with relevant information exchanged with
> counterparts and assessed during supervisory reviews, shall be duly
> incorporated on a continuous basis into the ICT risk assessment process.
> Those findings shall form the basis for appropriate reviews of relevant
> components of the ICT risk management framework referred to in Article
> 6(1).

### DORA Article 13(6)

> 6. Financial entities shall develop ICT security awareness programmes and
> digital operational resilience training as compulsory modules in their
> staff training schemes. Those programmes and training shall be applicable
> to all employees and to senior management staff, and shall have a level of
> complexity commensurate to the remit of their functions. Where
> appropriate, financial entities shall also include ICT third-party service
> providers in their relevant training schemes in accordance with Article
> 30(2), point (i).

### DORA Article 14(1)

> 1. As part of the ICT risk management framework referred to in Article
> 6(1), financial entities shall have in place crisis communication plans
> enabling a responsible disclosure of, at least, major ICT-related
> incidents or vulnerabilities to clients and counterparts as well as to the
> public, as appropriate.

### DORA Article 14(2)

> 2. As part of the ICT risk management framework, financial entities shall
> implement communication policies for internal staff and for external
> stakeholders. Communication policies for staff shall take into account the
> need to differentiate between staff involved in ICT risk management, in
> particular the staff responsible for response and recovery, and staff that
> needs to be informed.

### DORA Article 17

> 1. Financial entities shall define, establish and implement an ICT-related
> incident management process to detect, manage and notify ICT-related
> incidents.
>
> 2. Financial entities shall record all ICT-related incidents and
> significant cyber threats. Financial entities shall establish appropriate
> procedures and processes to ensure a consistent and integrated monitoring,
> handling and follow-up of ICT-related incidents, to ensure that root
> causes are identified, documented and addressed in order to prevent the
> occurrence of such incidents.

### DORA Article 17(3)

> 3. The ICT-related incident management process referred to in paragraph 1
> shall: (a) put in place early warning indicators; (b) establish procedures
> to identify, track, log, categorise and classify ICT-related incidents
> according to their priority and severity and according to the criticality
> of the services impacted, in accordance with the criteria set out in
> Article 18(1); (c) assign roles and responsibilities that need to be
> activated for different ICT-related incident types and scenarios; (d) set
> out plans for communication to staff, external stakeholders and media in
> accordance with Article 14 and for notification to clients, for internal
> escalation procedures, including ICT-related customer complaints, as well
> as for the provision of information to financial entities that act as
> counterparts, as appropriate; (e) ensure that at least major ICT-related
> incidents are reported to relevant senior management and inform the
> management body of at least major ICT-related incidents, explaining the
> impact, response and additional controls to be established as a result of
> such ICT-related incidents; (f) establish ICT-related incident response
> procedures to mitigate impacts and ensure that services become operational
> and secure in a timely manner.

### DORA Article 18

> 1. Financial entities shall classify ICT-related incidents and shall
> determine their impact based on the following criteria: (a) the number
> and/or relevance of clients or financial counterparts affected and, where
> applicable, the amount or number of transactions affected by the
> ICT-related incident, and whether the ICT-related incident has caused
> reputational impact; (b) the duration of the ICT-related incident,
> including the service downtime; (c) the geographical spread with regard to
> the areas affected by the ICT-related incident, particularly if it affects
> more than two Member States; (d) the data losses that the ICT-related
> incident entails, in relation to availability, authenticity, integrity or
> confidentiality of data; (e) the criticality of the services affected,
> including the financial entity’s transactions and operations; (f) the
> economic impact, in particular direct and indirect costs and losses, of
> the ICT-related incident in both absolute and relative terms.
>
> 3. The ESAs shall, through the Joint Committee and in consultation with
> the ECB and ENISA, develop common draft regulatory technical standards
> further specifying the following: (a) the criteria set out in paragraph 1,
> including materiality thresholds for determining major ICT-related
> incidents or, as applicable, major operational or security payment-related
> incidents, that are subject to the reporting obligation laid down in
> Article 19(1); (b) the criteria to be applied by competent authorities for
> the purpose of assessing the relevance of major ICT-related incidents or,
> as applicable, major operational or security payment-related incidents, to
> relevant competent authorities in other Member States’, and the details of
> reports of major ICT-related incidents or, as applicable, major
> operational or security payment-related incidents, to be shared with other
> competent authorities pursuant to Article 19(6) and (7); (c) the criteria
> set out in paragraph 2 of this Article, including high materiality
> thresholds for determining significant cyber threats.

### DORA Article 19

> 1. Financial entities shall report major ICT-related incidents to the
> relevant competent authority as referred to in Article 46 in accordance
> with paragraph 4 of this Article. Where a financial entity is subject to
> supervision by more than one national competent authority referred to in
> Article 46, Member States shall designate a single competent authority as
> the relevant competent authority responsible for carrying out the
> functions and duties provided for in this Article. Credit institutions
> classified as significant, in accordance with Article 6(4) of Regulation
> (EU) No 1024/2013, shall report major ICT-related incidents to the
> relevant national competent authority designated in accordance with
> Article 4 of Directive 2013/36/EU, which shall immediately transmit that
> report to the ECB. For the purpose of the first subparagraph, financial
> entities shall produce, after collecting and analysing all relevant
> information, the initial notification and reports referred to in paragraph
> 4 of this Article using the templates referred to in Article 20 and submit
> them to the competent authority. In the event that a technical
> impossibility prevents the submission of the initial notification using
> the template, financial entities shall notify the competent authority
> about it via alternative means. The initial notification and reports
> referred to in paragraph 4 shall include all information necessary for the
> competent authority to determine the significance of the major ICT-related
> incident and assess possible cross-border impacts. Without prejudice to
> the reporting pursuant to the first subparagraph by the financial entity
> to the relevant competent authority, Member States may additionally
> determine that some or all financial entities shall also provide the
> initial notification and each report referred to in paragraph 4 of this
> Article using the templates referred to in Article 20 to the competent
> authorities or the computer security incident response teams (CSIRTs)
> designated or established in accordance with Directive (EU) 2022/2555.
>
> 4. Financial entities shall, within the time limits to be laid down in
> accordance with Article 20, first paragraph, point (a), point (ii), submit
> the following to the relevant competent authority: (a) an initial
> notification; (b) an intermediate report after the initial notification
> referred to in point (a), as soon as the status of the original incident
> has changed significantly or the handling of the major ICT-related
> incident has changed based on new information available, followed, as
> appropriate, by updated notifications every time a relevant status update
> is available, as well as upon a specific request of the competent
> authority; (c) a final report, when the root cause analysis has been
> completed, regardless of whether mitigation measures have already been
> implemented, and when the actual impact figures are available to replace
> estimates.

### DORA Article 20

> The ESAs, through the Joint Committee, and in consultation with ENISA and
> the ECB, shall develop: (a) common draft regulatory technical standards in
> order to: (i) establish the content of the reports for major ICT-related
> incidents in order to reflect the criteria laid down in Article 18(1) and
> incorporate further elements, such as details for establishing the
> relevance of the reporting for other Member States and whether it
> constitutes a major operational or security payment-related incident or
> not; (ii) determine the time limits for the initial notification and for
> each report referred to in Article 19(4); (iii) establish the content of
> the notification for significant cyber threats. When developing those
> draft regulatory technical standards, the ESAs shall take into account the
> size and the overall risk profile of the financial entity, and the nature,
> scale and complexity of its services, activities and operations, and in
> particular, with a view to ensuring that, for the purposes of this
> paragraph, point (a), point (ii), different time limits may reflect, as
> appropriate, specificities of financial sectors, without prejudice to
> maintaining a consistent approach to ICT-related incident reporting
> pursuant to this Regulation and to Directive (EU) 2022/2555. The ESAs
> shall, as applicable, provide justification when deviating from the
> approaches taken in the context of that Directive; (b) common draft
> implementing technical standards in order to establish the standard forms,
> templates and procedures for financial entities to report a major
> ICT-related incident and to notify a significant cyber threat. The ESAs
> shall submit the common draft regulatory technical standards referred to
> in the first paragraph, point (a), and the common draft implementing
> technical standards referred to in the first paragraph, point (b), to the
> Commission by 17 July 2024. Power is delegated to the Commission to
> supplement this Regulation by adopting the common regulatory technical
> standards referred to in the first paragraph, point (a), in accordance
> with Articles 10 to 14 of Regulations (EU) No 1093/2010, (EU) No 1094/2010
> and (EU) No 1095/2010. Power is conferred on the Commission to adopt the
> common implementing technical standards referred to in the first
> paragraph, point (b), in accordance with Article 15 of Regulations (EU) No
> 1093/2010, (EU) No 1094/2010 and (EU) No 1095/2010.

### DORA Article 22

> 1. Without prejudice to the technical input, advice or remedies and
> subsequent follow-up which may be provided, where applicable, in
> accordance with national law, by the CSIRTs under Directive (EU)
> 2022/2555, the competent authority shall, upon receipt of the initial
> notification and of each report as referred to in Article 19(4),
> acknowledge receipt and may, where feasible, provide in a timely manner
> relevant and proportionate feedback or high-level guidance to the
> financial entity, in particular by making available any relevant
> anonymised information and intelligence on similar threats, and may
> discuss remedies applied at the level of the financial entity and ways to
> minimise and mitigate adverse impact across the financial sector. Without
> prejudice to the supervisory feedback received, financial entities shall
> remain fully responsible for the handling and for consequences of the
> ICT-related incidents reported pursuant to Article 19(1).

### DORA Article 23

> The requirements laid down in this Chapter shall also apply to operational
> or security payment-related incidents and to major operational or security
> payment-related incidents, where they concern credit institutions, payment
> institutions, account information service providers, and electronic money
> institutions.

### DORA Article 24

> 1. For the purpose of assessing preparedness for handling ICT-related
> incidents, of identifying weaknesses, deficiencies and gaps in digital
> operational resilience, and of promptly implementing corrective measures,
> financial entities, other than microenterprises, shall, taking into
> account the criteria set out in Article 4(2), establish, maintain and
> review a sound and comprehensive digital operational resilience testing
> programme as an integral part of the ICT risk-management framework
> referred to in Article 6.
>
> 6. Financial entities, other than microenterprises, shall ensure, at least
> yearly, that appropriate tests are conducted on all ICT systems and
> applications supporting critical or important functions.

### DORA Article 25

> 1. The digital operational resilience testing programme referred to in
> Article 24 shall provide, in accordance with the criteria set out in
> Article 4(2), for the execution of appropriate tests, such as
> vulnerability assessments and scans, open source analyses, network
> security assessments, gap analyses, physical security reviews,
> questionnaires and scanning software solutions, source code reviews where
> feasible, scenario-based tests, compatibility testing, performance
> testing, end-to-end testing and penetration testing.

### DORA Article 26

> 1. Financial entities, other than entities referred to in Article 16(1),
> first subparagraph, and other than microenterprises, which are identified
> in accordance with paragraph 8, third subparagraph, of this Article, shall
> carry out at least every 3 years advanced testing by means of TLPT. Based
> on the risk profile of the financial entity and taking into account
> operational circumstances, the competent authority may, where necessary,
> request the financial entity to reduce or increase this frequency.
>
> 2. Each threat-led penetration test shall cover several or all critical or
> important functions of a financial entity, and shall be performed on live
> production systems supporting such functions. Financial entities shall
> identify all relevant underlying ICT systems, processes and technologies
> supporting critical or important functions and ICT services, including
> those supporting the critical or important functions which have been
> outsourced or contracted to ICT third-party service providers. Financial
> entities shall assess which critical or important functions need to be
> covered by the TLPT. The result of this assessment shall determine the
> precise scope of TLPT and shall be validated by the competent authorities.
>
> 8. Financial entities shall contract testers for the purposes of
> undertaking TLPT in accordance with Article 27. When financial entities
> use internal testers for the purposes of undertaking TLPT, they shall
> contract external testers every three tests. Credit institutions that are
> classified as significant in accordance with Article 6(4) of Regulation
> (EU) No 1024/2013, shall only use external testers in accordance with
> Article 27(1), points (a) to (e). Competent authorities shall identify
> financial entities that are required to perform TLPT taking into account
> the criteria set out in Article 4(2), based on an assessment of the
> following: (a) impact-related factors, in particular the extent to which
> the services provided and activities undertaken by the financial entity
> impact the financial sector; (b) possible financial stability concerns,
> including the systemic character of the financial entity at Union or
> national level, as applicable; (c) specific ICT risk profile, level of ICT
> maturity of the financial entity or technology features involved.

### DORA Article 27

> 1. Financial entities shall only use testers for the carrying out of TLPT,
> that: (a) are of the highest suitability and reputability; (b) possess
> technical and organisational capabilities and demonstrate specific
> expertise in threat intelligence, penetration testing and red team
> testing; (c) are certified by an accreditation body in a Member State or
> adhere to formal codes of conduct or ethical frameworks; (d) provide an
> independent assurance, or an audit report, in relation to the sound
> management of risks associated with the carrying out of TLPT, including
> the due protection of the financial entity’s confidential information and
> redress for the business risks of the financial entity; (e) are duly and
> fully covered by relevant professional indemnity insurances, including
> against risks of misconduct and negligence.

### DORA Article 28(1)

> 1. Financial entities shall manage ICT third-party risk as an integral
> component of ICT risk within their ICT risk management framework as
> referred to in Article 6(1), and in accordance with the following
> principles: (a) financial entities that have in place contractual
> arrangements for the use of ICT services to run their business operations
> shall, at all times, remain fully responsible for compliance with, and the
> discharge of, all obligations under this Regulation and applicable
> financial services law; (b) financial entities’ management of ICT
> third-party risk shall be implemented in light of the principle of
> proportionality, taking into account: (i) the nature, scale, complexity
> and importance of ICT-related dependencies, (ii) the risks arising from
> contractual arrangements on the use of ICT services concluded with ICT
> third-party service providers, taking into account the criticality or
> importance of the respective service, process or function, and the
> potential impact on the continuity and availability of financial services
> and activities, at individual and at group level.

### DORA Article 28(2)

> 2. As part of their ICT risk management framework, financial entities,
> other than entities referred to in Article 16(1), first subparagraph, and
> other than microenterprises, shall adopt, and regularly review, a strategy
> on ICT third-party risk, taking into account the multi-vendor strategy
> referred to in Article 6(9), where applicable. The strategy on ICT
> third-party risk shall include a policy on the use of ICT services
> supporting critical or important functions provided by ICT third-party
> service providers and shall apply on an individual basis and, where
> relevant, on a sub-consolidated and consolidated basis. The management
> body shall, on the basis of an assessment of the overall risk profile of
> the financial entity and the scale and complexity of the business
> services, regularly review the risks identified in respect to contractual
> arrangements on the use of ICT services supporting critical or important
> functions.

### DORA Article 28(4)

> 4. Before entering into a contractual arrangement on the use of ICT
> services, financial entities shall: (a) assess whether the contractual
> arrangement covers the use of ICT services supporting a critical or
> important function; (b) assess if supervisory conditions for contracting
> are met; (c) identify and assess all relevant risks in relation to the
> contractual arrangement, including the possibility that such contractual
> arrangement may contribute to reinforcing ICT concentration risk as
> referred to in Article 29; (d) undertake all due diligence on prospective
> ICT third-party service providers and ensure throughout the selection and
> assessment processes that the ICT third-party service provider is
> suitable; (e) identify and assess conflicts of interest that the
> contractual arrangement may cause.

### DORA Article 28(6)

> 6. In exercising access, inspection and audit rights over the ICT
> third-party service provider, financial entities shall, on the basis of a
> risk-based approach, pre-determine the frequency of audits and inspections
> as well as the areas to be audited through adhering to commonly accepted
> audit standards in line with any supervisory instruction on the use and
> incorporation of such audit standards. Where contractual arrangements
> concluded with ICT third-party service providers on the use of ICT
> services entail high technical complexity, the financial entity shall
> verify that auditors, whether internal or external, or a pool of auditors,
> possess appropriate skills and knowledge to effectively perform the
> relevant audits and assessments.

### DORA Article 28(7)

> 7. Financial entities shall ensure that contractual arrangements on the
> use of ICT services may be terminated in any of the following
> circumstances: (a) significant breach by the ICT third-party service
> provider of applicable laws, regulations or contractual terms; (b)
> circumstances identified throughout the monitoring of ICT third-party risk
> that are deemed capable of altering the performance of the functions
> provided through the contractual arrangement, including material changes
> that affect the arrangement or the situation of the ICT third-party
> service provider; (c) ICT third-party service provider’s evidenced
> weaknesses pertaining to its overall ICT risk management and in particular
> in the way it ensures the availability, authenticity, integrity and,
> confidentiality, of data, whether personal or otherwise sensitive data, or
> non-personal data; (d) where the competent authority can no longer
> effectively supervise the financial entity as a result of the conditions
> of, or circumstances related to, the respective contractual arrangement.

### DORA Article 28(8)

> 8. For ICT services supporting critical or important functions, financial
> entities shall put in place exit strategies. The exit strategies shall
> take into account risks that may emerge at the level of ICT third-party
> service providers, in particular a possible failure on their part, a
> deterioration of the quality of the ICT services provided, any business
> disruption due to inappropriate or failed provision of ICT services or any
> material risk arising in relation to the appropriate and continuous
> deployment of the respective ICT service, or the termination of
> contractual arrangements with ICT third-party service providers under any
> of the circumstances listed in paragraph 7. Financial entities shall
> ensure that they are able to exit contractual arrangements without: (a)
> disruption to their business activities, (b) limiting compliance with
> regulatory requirements, (c) detriment to the continuity and quality of
> services provided to clients. Exit plans shall be comprehensive,
> documented and, in accordance with the criteria set out in Article 4(2),
> shall be sufficiently tested and reviewed periodically. Financial entities
> shall identify alternative solutions and develop transition plans enabling
> them to remove the contracted ICT services and the relevant data from the
> ICT third-party service provider and to securely and integrally transfer
> them to alternative providers or reincorporate them in-house. Financial
> entities shall have appropriate contingency measures in place to maintain
> business continuity in the event of the circumstances referred to in the
> first subparagraph.

### DORA Article 30

> 2. The contractual arrangements on the use of ICT services shall include
> at least the following elements: (a) a clear and complete description of
> all functions and ICT services to be provided by the ICT third-party
> service provider, indicating whether subcontracting of an ICT service
> supporting a critical or important function, or material parts thereof, is
> permitted and, when that is the case, the conditions applying to such
> subcontracting; (b) the locations, namely the regions or countries, where
> the contracted or subcontracted functions and ICT services are to be
> provided and where data is to be processed, including the storage
> location, and the requirement for the ICT third-party service provider to
> notify the financial entity in advance if it envisages changing such
> locations; (c) provisions on availability, authenticity, integrity and
> confidentiality in relation to the protection of data, including personal
> data; (d) provisions on ensuring access, recovery and return in an easily
> accessible format of personal and non-personal data processed by the
> financial entity in the event of the insolvency, resolution or
> discontinuation of the business operations of the ICT third-party service
> provider, or in the event of the termination of the contractual
> arrangements; (e) service level descriptions, including updates and
> revisions thereof; (f) the obligation of the ICT third-party service
> provider to provide assistance to the financial entity at no additional
> cost, or at a cost that is determined ex-ante, when an ICT incident that
> is related to the ICT service provided to the financial entity occurs; (g)
> the obligation of the ICT third-party service provider to fully cooperate
> with the competent authorities and the resolution authorities of the
> financial entity, including persons appointed by them; (h) termination
> rights and related minimum notice periods for the termination of the
> contractual arrangements, in accordance with the expectations of competent
> authorities and resolution authorities; (i) the conditions for the
> participation of ICT third-party service providers in the financial
> entities’ ICT security awareness programmes and digital operational
> resilience training in accordance with Article 13(6).
>
> 3. The contractual arrangements on the use of ICT services supporting
> critical or important functions shall include, in addition to the elements
> referred to in paragraph 2, at least the following: (a) full service level
> descriptions, including updates and revisions thereof with precise
> quantitative and qualitative performance targets within the agreed service
> levels to allow effective monitoring by the financial entity of ICT
> services and enable appropriate corrective actions to be taken, without
> undue delay, when agreed service levels are not met; (b) notice periods
> and reporting obligations of the ICT third-party service provider to the
> financial entity, including notification of any development that might
> have a material impact on the ICT third-party service provider’s ability
> to effectively provide the ICT services supporting critical or important
> functions in line with agreed service levels; (c) requirements for the ICT
> third-party service provider to implement and test business contingency
> plans and to have in place ICT security measures, tools and policies that
> provide an appropriate level of security for the provision of services by
> the financial entity in line with its regulatory framework; (d) the
> obligation of the ICT third-party service provider to participate and
> fully cooperate in the financial entity’s TLPT as referred to in Articles
> 26 and 27; (e) the right to monitor, on an ongoing basis, the ICT
> third-party service provider’s performance, which entails the following:
> (i) unrestricted rights of access, inspection and audit by the financial
> entity, or an appointed third party, and by the competent authority, and
> the right to take copies of relevant documentation on-site if they are
> critical to the operations of the ICT third-party service provider, the
> effective exercise of which is not impeded or limited by other contractual
> arrangements or implementation policies; (ii) the right to agree on
> alternative assurance levels if other clients’ rights are affected; (iii)
> the obligation of the ICT third-party service provider to fully cooperate
> during the onsite inspections and audits performed by the competent
> authorities, the Lead Overseer, financial entity or an appointed third
> party; and (iv) the obligation to provide details on the scope, procedures
> to be followed and frequency of such inspections and audits; (f) exit
> strategies, in particular the establishment of a mandatory adequate
> transition period: (i) during which the ICT third-party service provider
> will continue providing the respective functions, or ICT services, with a
> view to reducing the risk of disruption at the financial entity or to
> ensure its effective resolution and restructuring; (ii) allowing the
> financial entity to migrate to another ICT third-party service provider or
> change to in-house solutions consistent with the complexity of the service
> provided. By way of derogation from point (e), the ICT third-party service
> provider and the financial entity that is a microenterprise may agree that
> the financial entity’s rights of access, inspection and audit can be
> delegated to an independent third party, appointed by the ICT third-party
> service provider, and that the financial entity is able to request
> information and assurance on the ICT third-party service provider’s
> performance from the third party at any time.

### NIS2 Article 20(1)

> 1. Member States shall ensure that the management bodies of essential and
> important entities approve the cybersecurity risk-management measures
> taken by those entities in order to comply with Article 21, oversee its
> implementation and can be held liable for infringements by the entities of
> that Article. The application of this paragraph shall be without prejudice
> to national law as regards the liability rules applicable to public
> institutions, as well as the liability of public servants and elected or
> appointed officials.

### NIS2 Article 20(2)

> 2. Member States shall ensure that the members of the management bodies of
> essential and important entities are required to follow training, and
> shall encourage essential and important entities to offer similar training
> to their employees on a regular basis, in order that they gain sufficient
> knowledge and skills to enable them to identify risks and assess
> cybersecurity risk-management practices and their impact on the services
> provided by the entity.

### NIS2 Article 21(2)(a)

> (a) policies on risk analysis and information system security;

### NIS2 Article 21(2)(b)

> (b) incident handling;

### NIS2 Article 21(2)(c)

> (c) business continuity, such as backup management and disaster recovery,
> and crisis management;

### NIS2 Article 21(2)(d)

> (d) supply chain security, including security-related aspects concerning
> the relationships between each entity and its direct suppliers or service
> providers;

### NIS2 Article 21(2)(e)

> (e) security in network and information systems acquisition, development
> and maintenance, including vulnerability handling and disclosure;

### NIS2 Article 21(2)(f)

> (f) policies and procedures to assess the effectiveness of cybersecurity
> risk-management measures;

### NIS2 Article 21(2)(g)

> (g) basic cyber hygiene practices and cybersecurity training;

### NIS2 Article 21(2)(h)

> (h) policies and procedures regarding the use of cryptography and, where
> appropriate, encryption;

### NIS2 Article 21(2)(i)

> (i) human resources security, access control policies and asset
> management;

### NIS2 Article 21(2)(j)

> (j) the use of multi-factor authentication or continuous authentication
> solutions, secured voice, video and text communications and secured
> emergency communication systems within the entity, where appropriate.

### NIS2 Article 23(1)

> 1. Each Member State shall ensure that essential and important entities
> notify, without undue delay, its CSIRT or, where applicable, its competent
> authority in accordance with paragraph 4 of any incident that has a
> significant impact on the provision of their services as referred to in
> paragraph 3 (significant incident). Where appropriate, entities concerned
> shall notify, without undue delay, the recipients of their services of
> significant incidents that are likely to adversely affect the provision of
> those services. Each Member State shall ensure that those entities report,
> inter alia, any information enabling the CSIRT or, where applicable, the
> competent authority to determine any cross-border impact of the incident.
> The mere act of notification shall not subject the notifying entity to
> increased liability. Where the entities concerned notify the competent
> authority of a significant incident under the first subparagraph, the
> Member State shall ensure that that competent authority forwards the
> notification to the CSIRT upon receipt. In the case of a cross-border or
> cross-sectoral significant incident, Member States shall ensure that their
> single points of contact are provided in due time with relevant
> information notified in accordance with paragraph 4.

### NIS2 Article 23(3)

> 3. An incident shall be considered to be significant if: (a) it has caused
> or is capable of causing severe operational disruption of the services or
> financial loss for the entity concerned; (b) it has affected or is capable
> of affecting other natural or legal persons by causing considerable
> material or non-material damage.

### NIS2 Article 23(4)

> 4. Member States shall ensure that, for the purpose of notification under
> paragraph 1, the entities concerned submit to the CSIRT or, where
> applicable, the competent authority: (a) without undue delay and in any
> event within 24 hours of becoming aware of the significant incident, an
> early warning, which, where applicable, shall indicate whether the
> significant incident is suspected of being caused by unlawful or malicious
> acts or could have a cross-border impact; (b) without undue delay and in
> any event within 72 hours of becoming aware of the significant incident,
> an incident notification, which, where applicable, shall update the
> information referred to in point (a) and indicate an initial assessment of
> the significant incident, including its severity and impact, as well as,
> where available, the indicators of compromise; (c) upon the request of a
> CSIRT or, where applicable, the competent authority, an intermediate
> report on relevant status updates; (d) a final report not later than one
> month after the submission of the incident notification under point (b),
> including the following: (i) a detailed description of the incident,
> including its severity and impact; (ii) the type of threat or root cause
> that is likely to have triggered the incident; (iii) applied and ongoing
> mitigation measures; (iv) where applicable, the cross-border impact of the
> incident; (e) in the event of an ongoing incident at the time of the
> submission of the final report referred to in point (d), Member States
> shall ensure that entities concerned provide a progress report at that
> time and a final report within one month of their handling of the
> incident. By way of derogation from the first subparagraph, point (b), a
> trust service provider shall, with regard to significant incidents that
> have an impact on the provision of its trust services, notify the CSIRT
> or, where applicable, the competent authority, without undue delay and in
> any event within 24 hours of becoming aware of the significant incident.

Which national texts keep the condition of the last sentence, and the
surfaces that had dropped it: "Defect: the country surfaces gave every trust
service provider 24 hours…", below.

### NIS2 Article 23(5)

> 5. The CSIRT or the competent authority shall provide, without undue delay
> and where possible within 24 hours of receiving the early warning referred
> to in paragraph 4, point (a), a response to the notifying entity,
> including initial feedback on the significant incident and, upon request
> of the entity, guidance or operational advice on the implementation of
> possible mitigation measures. Where the CSIRT is not the initial recipient
> of the notification referred to in paragraph 1, the guidance shall be
> provided by the competent authority in cooperation with the CSIRT. The
> CSIRT shall provide additional technical support if the entity concerned
> so requests. Where the significant incident is suspected to be of criminal
> nature, the CSIRT or the competent authority shall also provide guidance
> on reporting the significant incident to law enforcement authorities.

### NIS2 Article 23(11)

> 11. The Commission may adopt implementing acts further specifying the type
> of information, the format and the procedure of a notification submitted
> pursuant to paragraph 1 of this Article and to Article 30 and of a
> communication submitted pursuant to paragraph 2 of this Article. By 17
> October 2024, the Commission shall, with regard to DNS service providers,
> TLD name registries, cloud computing service providers, data centre
> service providers, content delivery network providers, managed service
> providers, managed security service providers, as well as providers of
> online marketplaces, of online search engines and of social networking
> services platforms, adopt implementing acts further specifying the cases
> in which an incident shall be considered to be significant as referred to
> in paragraph 3. The Commission may adopt such implementing acts with
> regard to other essential and important entities. The Commission shall
> exchange advice and cooperate with the Cooperation Group on the draft
> implementing acts referred to in the first and second subparagraphs of
> this paragraph in accordance with Article 14(4), point (e). Those
> implementing acts shall be adopted in accordance with the examination
> procedure referred to in Article 39(2).

## Defect: the DORA register described fourteen of its rows with another paragraph than the one they cite (found and fixed 2026-11-14)

<!-- meta: theme=documents; type=wrong-citation,overclaim,law-misread; date=2026-11-14; surfaces=data,doc-gen; guard=packages/regulatory-data/test/dora-crosswalk-quotes.test.ts -->

Found on rereading the DORA register against the Regulation, the day its
opening note was corrected: the note gave Part 1 to "DORA Article 8
(governance ...)", and its banner said the NIS2 evidence "satisfies these
DORA articles" (guard: `apps/doc-gen/test/claims-the-export-cannot-make.test.ts`).

Part 1 of the register prints, for each row, the crosswalk's `overlapArea`
(56 entries); the DOCX export of the multi-frame view prints the same
texts. Read against the provisions recorded in the previous section:

| Row | The text described | The provision is about |
|---|---|---|
| Art. 5(3), two rows | the board's duties: the resilience strategy, the risk tolerance, the ICT budget (Art. 5(2), points (d) and (g)) | a role that monitors the arrangements with ICT third-party service providers |
| Art. 6(8) | a yearly review of the framework by an independent auditor (Art. 6(5) and (6)) | the digital operational resilience strategy |
| Art. 8(4) | a yearly review of the risks (Art. 8(2)) | identifying and mapping all information assets and ICT assets |
| Art. 9(4)(f) | strong authentication and cryptographic keys (Art. 9(4)(d)) | policies for patches and updates |
| Art. 10(3) | the criteria that trigger detection and response (Art. 10(2)) | resources to monitor user activity, anomalies and incidents |
| Art. 11(1) | the continuity of critical functions and prompt recovery (Art. 11(2)) | the ICT business continuity policy, part of the overall one |
| Art. 11(4) | recovery time and recovery point objectives (Art. 12(6)) | continuity plans, notably for outsourced critical or important functions |
| Art. 13(3) | key performance and risk indicators (Art. 6(8), point (c)) | lessons from tests and incidents, fed into the risk assessment |
| Art. 23 | the voluntary notification of significant cyber threats (Art. 19(2)) | Chapter III also applies to payment-related incidents |
| Art. 28(4) | a strategy on ICT third-party risk (Art. 28(2)) | the checks before a contract: risks, due diligence, conflicts of interest |
| Art. 28(6) | the register of information (Art. 28(3), the register this document is) | how often, and where, the provider is audited |
| Art. 28(7) | ongoing monitoring with a yearly reassessment | the four cases in which a contract may be terminated |
| Art. 28(8) | due diligence before the contract (Art. 28(4), point (d)) | exit strategies |

Other statements the texts made and the provisions do not:

| Row | The text said | What the texts say |
|---|---|---|
| Art. 9(2), two rows | "including cryptographic measures"; "requires cryptographic policy" | Art. 9(2) does not name cryptography; Art. 9(4)(d) does |
| Art. 9(4)(d), three rows | strong authentication "for systems handling sensitive data", "with explicit reference to harmonised standards", "MFA-equivalent" | "based on relevant standards and dedicated control systems", with no such scope |
| Art. 13(6) | "going beyond the generic NIS2 Art. 20(2) board-only training requirement" | NIS2 Art. 20(2) also has Member States encourage training for employees, and Art. 21(2)(g) lists "cybersecurity training" |
| Art. 18 | "defines materiality thresholds" | the thresholds are left to regulatory technical standards (Art. 18(3)) |
| Art. 22 | "NIS2 has no symmetric feedback right" | NIS2 Art. 23(5): a response "including initial feedback on the significant incident", where possible within 24 hours of the early warning |
| Art. 26 | TLPT "for significant financial entities" | for the financial entities the competent authorities identify (Art. 26(8)) |
| Art. 11(6) | testing "after major ICT incidents" | at least yearly, and after substantive changes to the systems supporting critical or important functions |
| Art. 5(4) | "competence evidence" | not in the paragraph |

Twelve texts cited NIS2 points the directive does not have: "(b)(3)",
"(b)(4)", "(b)(5)" twice, "(d)(1)" twice, "(d)(2)", "(f)(1)", "(f)(2)",
"(f)(4)", "(a)(2)", "(j)(5)". Article 21(2) has points (a) to (j) and no
sub-points: the numbers were those of the product's own sub-controls
(`nis2.21.2.b.4`, "Incident notification"), printed as if they were the
directive's. Fifteen more cited "NIS2 (b)" or "NIS2 (e)" with no article.

**What changed.** Every text now opens with the DORA provision its row
cites, quotes it, and quotes the NIS2 provision the row is mapped to,
numbered as the directive numbers it. The keys (`doraArticle`,
`nis2ControlId`) and the coverage percentages are unchanged: saved
overrides reference the keys, and a percentage moves the scores a customer
sees. The Article 17(3) row now carries Chapter III's title as the Official
Journal prints it ("ICT-related incident management, classification and
reporting"; it said "ICT-related incident management"). The file's header
put NIS2 Article 4 in quotation marks in words the directive does not use;
it now quotes Article 4(1).

**The guard.** `packages/regulatory-data/test/dora-crosswalk-quotes.test.ts`
reads the previous section and checks, for each of the 56 entries, that
its text opens with the provision its row cites; that it quotes that
provision, and that every quoted passage is in it; that every NIS2
provision it names is recorded there, with its quoted passages in it; and
that no "(x)(n)" sub-point is cited. A paraphrase cannot pass: a text
without a quotation of its own provision fails.



## Defect: the IT and sector tracks stated an enforcement history and gave the directive's amounts as ceilings (fixed 2026-11-15)

<!-- meta: theme=sanctions,incident; type=fabrication,law-misread; date=2026-11-15; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The correction of 2026-11-05 (« Defect: the training courses taught invented
statutes, an invented fine and sanctions the directive does not contain »)
left five families as they were: the IT track, the energy, manufacturing and
water tracks and the Portuguese QNRCS course. The audit of 2026-11-13 listed
them again (M2). On 2026-11-15 every line the guard refuses was rewritten in
each language the course exists in: six for the IT and water tracks, five for
energy, four for manufacturing, Portuguese for QNRCS. The new sentences take
their terms from the directive's text in that language
(`docs/research/eur-lex/nis2-*.txt`).

| The courses stated | Where | Why it could not stay | Now |
|---|---|---|---|
| "Waiting for formal classification is the most common 2026 fine in this category" | IT track, module 1, quiz explanation | No NIS2 fine has been corroborated at an official source (section of 2026-11-05), so none is "the most common" | Article 23(4)(a) counts from awareness: an incident known on Friday at 22:47 and classified on Monday at 09:15 misses the 24-hour early warning by more than a day |
| "In 2026 enforcement actions, what is the MOST commonly flagged failure on Article 21(2)(c) backup management?"; "the single most-flagged finding" | IT track, module 2, quiz | No published enforcement record ranks findings | The question asks which backup weakness is real and which "rules" the directive does not contain. Identifiers, options and answer unchanged |
| "What is the SINGLE most-cited Article 21 finding in 2026 enforcement actions?"; "Letter (j) is the single most-cited 2026 finding" | IT track, module 3, quiz | Same | The question asks which finding belongs to point (j), the module's measure; the explanation gives point (j) as each language version words it |
| "This module is where the 2026 enforcement wave is concentrated" | IT track, module 4, slides | Same | "This module covers letters (d), (e) and (g) of Article 21(2)" |
| "the energy-sector incidents that have actually triggered NIS2 fines in 2025-2026 had longer mean-times-to-engage", the same for manufacturing ("mean-times-to-recover") and water | the three sector tracks, module 1, slides and quiz | No such incident is documented | The objection is answered without them: the second factor costs seconds, a laptop or a SCADA stack already compromised when the on-call is paged costs far more |
| "The energy-sector NIS2 incidents that have actually triggered fines or remediation orders in 2025-2026 share a pattern", the same for manufacturing; "the missed-filing pattern in 2025-2026 fines" | energy and manufacturing, module 5, slides; energy, module 5, quiz | Same | "Good detection does not meet the Article 23 deadlines on its own"; the quiz says why the playbook runs these actions in parallel |
| "Administrative fines up to €10M or 2% of global turnover (Essential)" | energy, module 4, slides | Article 34(4) sets a floor for the national maximum: a maximum of at least EUR 10 000 000 or 2 % of the total worldwide annual turnover, whichever is higher | Article 34(4) as each language version words it, with `<ComplianceCite article="34" />` |
| "the fine ceiling (€7M or 1.4% of global turnover, vs €10M/2% for Essential)" | manufacturing, module 1, slides | Article 34(5): a maximum of at least EUR 7 000 000 or 1.4 %, whichever is higher | the maximum "each Member State sets at no less than" these amounts |
| "o teto da coima: até 10 M€ ou 2 % [...] até 7 M€ ou 1,4 %", with no source | QNRCS course, module 1, quiz | Portugal does set these maxima, for the very serious offences, in RJC art. 61.º n.º 2 (`portugal.md`). Without its source the line read as the directive's amounts given as ceilings | the article is cited |

### The directive's words in the new sentences

| Language | Article 23(4)(a) | Article 34(4) |
|---|---|---|
| English | "within 24 hours of becoming aware of the significant incident, an early warning" | "a maximum of at least EUR 10 000 000 [...] whichever is higher" |
| French | "dans les 24 heures après avoir eu connaissance de l’incident important, une alerte précoce" | "d’un montant maximal s’élevant à au moins 10 000 000 EUR [...] le montant le plus élevé étant retenu" |
| German | "innerhalb von 24 Stunden nach Kenntnisnahme des erheblichen Sicherheitsvorfalls, eine Frühwarnung" | "Geldbußen mit einem Höchstbetrag von mindestens 10 000 000 EUR [...] je nachdem, welcher Betrag höher ist" |
| Spanish | "en el plazo de veinticuatro horas desde que se haya tenido constancia del incidente significativo, una alerta temprana" | "multas administrativas de un máximo de, al menos, 10 000 000 EUR [...] optándose por la de mayor cuantía" |
| Italian | "entro 24 ore da quando sono venuti a conoscenza dell'incidente significativo, un preallarme" | "pari a un massimo di almeno 10 000 000 EUR [...] se tale importo è superiore" |
| Portuguese | "no prazo de 24 horas depois de terem tomado conhecimento do incidente significativo, um alerta rápido" | not used: the Portuguese line cites the RJC |

### What this correction does not cover

- The quizzes are database rows. The corrected questions reach a learner only
  after the courses are seeded again, a production write; the seeders to run
  are listed in `marketing/training/CHANGELOG.md`, v1.26.0.
- The five families were corrected on what the guard refuses, then again the
  same day on wider patterns (next section). No course was read line by line
  against the texts, as the three families of 2026-11-05 were.
- Terms left as they were. For the early warning the sector tracks say
  "pré-alerte" (energy and water, French), "pre-aviso" (Spanish), "pre-allerta"
  (Italian) and "pré-alerta" (water, Portuguese); the IT track says
  "preallerta" in Italian and "alerta precoce" in Portuguese. The directive
  says alerte précoce, alerta temprana, preallarme and alerta rápido. The
  Portuguese IT track says "constato" for a finding. Only the new sentences
  use the directive's terms.
- No native reviewer has read the translations.

## Defect: the courses stated inspection statistics and lent national authorities readings no text carries (fixed 2026-11-15)

<!-- meta: theme=governance,sanctions,incident; type=fabrication,overclaim; date=2026-11-15; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The section above corrected what the guard's first patterns described. Read
again the same day on wider patterns, the courses showed the same class in
words those patterns did not list, in every translated family: the IT,
energy, manufacturing and water tracks, the Foundations, Management Body and
General Staff courses, and the lead magnet, which is served without a login.
Each line was rewritten in every language the course exists in. The national
courses in Dutch, Slovenian, Polish, Croatian and Greek were read for the same
class with their own vocabulary: every hit was a fine the national statute
sets, cited with its article, or a generic audit expectation.

| The courses stated | Where | Why it could not stay | Now |
|---|---|---|---|
| "the most-cited finding in 2026", "the patterns the inspector sees most often", "the most common Article 20 finding in early enforcement actions", "an auditor's most predictable challenge in 2026" | every translated family | No inspection or enforcement record ranks findings, and no NIS2 fine has been corroborated at an official source (section of 2026-11-05) | What the module recommends or what to avoid: "a crypto finding to avoid", "the gap to check first", "the challenge to expect from an auditor" |
| "Most national authorities expect at least annual refreshers"; "Most national regulators (including BSI for Germany) read this as at least annual refreshers", with INCIBE in Spanish and ACN in Italian | Foundations and Management Body, module 2; the lead magnet | Article 20(2): "the members of the management bodies of essential and important entities are required to follow training". It sets no frequency, and no authority's text was cited | "The article does not say how often; this course recommends an annual refresher" |
| "National regulators and the directive's recitals expect at least quarterly reporting to the management body for an SME" | Management Body, module 2, quiz | The directive sets no reporting frequency; no recital was cited | quarterly reporting is "the cadence this course recommends" |
| "National regulators (ANSSI, BSI) cite 24 hours as the floor in their published guidance" for removing a leaver's access | IT track, module 3 | No such guidance was cited | "24 hours is the target this module recommends; the directive sets no deadline for removing a leaver's access" |
| the 3-2-1 backup rule as "the SME baseline regulators read into (c)" | Foundations, module 3, quiz | No regulator's text was cited | "the SME baseline this course recommends for (c)" |
| just-in-time access as what "regulators read as 'least privilege' under letter (i)" | IT track, module 3, quiz | No reading was cited; point (i) names access control policies (table below) | "one way to implement the access control policies of letter (i)", in the words of each language version |
| "National regulators (ANSSI, BSI, ACN, ANSC) and ENISA read (g) consistently", four authorities named in each language | Foundations, module 3 | No such convergent reading was cited | "This course reads (g) as the following baseline" |
| "regulators expect updated facts at 72h" | water, module 5, quiz | Article 23(4)(b): the incident notification, "where applicable, shall update the information referred to in point (a)" | "Article 23(4)(b) asks for updated information at 72h" |
| "The most common 2026 trick" | General Staff, module 1 | No source was cited for the ranking | "A trick to know" |
| playbooks "that drive NIS2 reporting in 2025-2026"; a slide "most often printed" | the catalogue descriptions of the energy, manufacturing and water tracks | Nothing measures either | the playbooks "this module drills"; a table "made to be printed" |



### The directive's words for point (i)

| Language | Article 21(2)(i) |
|---|---|
| English | "human resources security, access control policies and asset management" |
| French | "la sécurité des ressources humaines, des politiques de contrôle d’accès et la gestion des actifs" |
| German | "Sicherheit des Personals, Konzepte für die Zugriffskontrolle und Management von Anlagen" |
| Spanish | "la seguridad de los recursos humanos, las políticas de control de acceso y la gestión de activos" |
| Italian | "sicurezza delle risorse umane, strategie di controllo dell'accesso e gestione degli attivi" |
| Portuguese | "Segurança dos recursos humanos, políticas seguidas em matéria de controlo do acesso e gestão de ativos" |

### What this correction does not cover

- The quizzes and the catalogue strings are database rows (section above).
- The courses still put their own paraphrases of Articles 20, 21 and 23
  between quotation marks. Among them the Article 20(2) duty given as
  "regular, documented" training: the article requires the members of the
  management bodies to follow training and encourages entities to offer
  similar training to their employees "on a regular basis"; it says nothing of
  documentation. That needs its own pass, with a guard that compares a
  quotation with the text.
- Dated norms ("the 2026 TLS minimum") and the technical accounts of public
  incidents (Industroyer, Triton) were not checked against their sources. A
  lead calls cyber hygiene "Article 21(2)(i)"; it is point (g).
- The guard would let some corrected sentences back in: a frequency claim
  with no inspection word, a claim about who was targeted, a reworded
  quotation (105 of the 904 lines removed).

## Defect: the water track tied the 24 and 72 hours to Article 23(1) and 23(2), and the courses named the early warning with words the directive does not use (fixed 2026-11-15)

<!-- meta: theme=incident; type=wrong-citation,fabrication,deadline-model,i18n; date=2026-11-15; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The two sections above left the early-warning terms as they were and did not
read the courses' citations of Article 23. Read on 2026-11-15, the incident
module of the water track (`sector-water-*/05-incident-playbooks`) cited, in
each of its six languages, a paragraph of Article 23 that says something else
for each of the first two stages. No other family cites Article 23(1) or 23(2)
for a stage: the guard's rules, run on the courses as they stood, found these
lines in the water track only.

Article 23, as the English version words it:

- 23(1): entities "notify, without undue delay, its CSIRT or, where
  applicable, its competent authority in accordance with paragraph 4 of any
  incident that has a significant impact on the provision of their services
  [...] The mere act of notification shall not subject the notifying entity to
  increased liability."
- 23(2): entities "communicate, without undue delay, to the recipients of
  their services that are potentially affected by a significant cyber threat
  any measures or remedies that those recipients are able to take in response
  to that threat."
- 23(4)(a): "without undue delay and in any event within 24 hours of becoming
  aware of the significant incident, an early warning, which, where
  applicable, shall indicate whether the significant incident is suspected of
  being caused by unlawful or malicious acts or could have a cross-border
  impact";
- 23(4)(b): "within 72 hours of becoming aware of the significant incident, an
  incident notification";
- 23(4)(d): "a final report not later than one month after the submission of
  the incident notification under point (b)".

| The courses stated | Where | Why it could not stay | Now |
|---|---|---|---|
| the 24-hour early warning "under Article 23(1)", in four places on the slides, the README's tables and the front matter; "When does the Article 23(1) 24-hour clock start?" and "Article 23(1) is on awareness" (quiz, q1) | water, module 5, six languages | 23(1) is the duty to notify and the sentence on liability; the 24 hours are 23(4)(a) | Article 23(4)(a). 23(1) stays where a slide says who receives the reports |
| the 72-hour notification "under Article 23(2)": the stage table, the front matter, the right answer of q3 | same | 23(2) is what entities tell the recipients of their services about a significant cyber threat; the 72 hours are 23(4)(b) | Article 23(4)(b) |
| the final report "at 1 month", "under Article 23(4)" | same | 23(4)(d) counts the month from the incident notification, not from awareness | Article 23(4)(d), "within one month of the notification" |
| "The portal mapping. Reglyze surfaces the per-country portal: CNCS (Portugal), ANSSI (France), BSI (Germany), ACN (Italy), INCIBE (Spain). The portal expects machine-readable fields at the 72-hour stage; the early warning at 24 hours is a free-text short notice", and the same sentence in the explanation of q3 | same; the Spanish slide listed INCIBE-CERT and CCN-CERT | No source was cited for the format of any of these channels. The directive sets what each stage contains; each Member State designates its CSIRT and its competent authority | "The national channel": the three reports go to the CSIRT or, where applicable, the competent authority the country designates (23(1)); the directive sets what each stage contains, not the channel's form; check before the first incident whether the country takes them through a portal, a form or e-mail |
| "Article 23(1) does not require facts; it requires the early warning" | same | 23(4)(a) asks the early warning to say, where applicable, whether the incident is suspected of being caused by unlawful or malicious acts or could have a cross-border impact | The answer to the objection names the two indications, and the sample early warning of the stage table carries them |
| "pré-alerte" (French: energy and water tracks); "pre-aviso" (Spanish: energy, manufacturing and water tracks); "pre-allerta" or "preallerta" (Italian: Foundations, Management Body, General Staff, IT track, lead magnet, energy, manufacturing and water tracks); "pré-alerta" and "alerta precoce" (Portuguese: Foundations, Management Body, General Staff, IT track, lead magnet, water track); "Vorwarnung" (German: the catalogue descriptions of the energy and water tracks) | every translated family that names the stage, and four seeders | 23(4)(a) in each language version (table « The directive's words in the new sentences », two sections above): alerte précoce, Frühwarnung, alerta temprana, preallarme, alerta rápido | The directive's word. In Spanish, Italian and Portuguese the noun changes gender: articles, participles and pronouns changed with it, and each changed occurrence was read in its sentence |

### What this correction does not cover

- The quizzes and the catalogue strings are database rows. The seeders to run
  are listed in `marketing/training/CHANGELOG.md`, v1.28.0; all of them are
  already in the list of v1.26.0.
- A national course keeps its act's word. The course on the Misure ACN says
  "pre-notifica", the word of D.Lgs. 138/2024, art. 25 (`italy.md`). The QNRCS
  course says "alerta precoce"; the RJC calls the 24-hour stage "notificação
  inicial" (art. 41.º n.º 1 a) and art. 42.º, `portugal.md`), and that course
  is read against the RJC in its own change. The ENS course (`foundations-ens`,
  module 4) spoke of hourly deadlines "del tipo aviso temprano, notificación
  intermedia e informe final"; it was read against the Spanish texts on
  2026-11-16 and corrected (`spain.md`, "Corrected on 2026-11-16: the ENS
  training course"): it now says "alerta temprana", the directive's word.
- The other cells of the stage table, what each report contains, were not
  compared word for word with points (b) and (d).
- No native reviewer has read the translations.



## Defect: the IT track taught a near miss as a significant incident and started the clock at the raw alert (fixed 2026-11-15)

<!-- meta: theme=incident,supply-chain; type=law-misread,deadline-model,wrong-citation,overclaim,i18n; date=2026-11-15; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The section « Defect: the IT and sector tracks stated an enforcement history
and gave the directive's amounts as ceilings » rewrote the lines its guard
refused. Read again on 2026-11-15 against the directive in each of its six
language versions (`docs/research/eur-lex/nis2-*.txt`) and against
Implementing Regulation (EU) 2024/2690
(`implementing-regulation-2024-2690-en.txt`), the IT track (`it-track-*`,
four modules, six languages) still taught its worked example, its clock and
its quotations wrongly, in every language.

The texts, as the English versions word them:

- Article 6(5): "'near miss' means an event that could have compromised the
  availability, authenticity, integrity or confidentiality of stored,
  transmitted or processed data or of the services offered by, or accessible
  via, network and information systems, but that was successfully prevented
  from materialising or that did not materialise".
- Article 23(3): "An incident shall be considered to be significant if: (a) it
  has caused or is capable of causing severe operational disruption of the
  services or financial loss for the entity concerned; (b) it has affected or
  is capable of affecting other natural or legal persons by causing
  considerable material or non-material damage."
- Article 23(4)(a): the entities submit "to the CSIRT or, where applicable,
  the competent authority" an early warning "within 24 hours of becoming aware
  of the significant incident".
- Article 30(1): notifications "can be submitted to the CSIRTs or, where
  applicable, the competent authorities, on a voluntary basis, by: (a)
  essential and important entities with regard to incidents, cyber threats and
  near misses".
- Implementing Regulation (EU) 2024/2690, recital 31: "The relevant entity is
  therefore to be regarded as having become 'aware' of the significant
  incident when, after such initial assessment, that entity has a reasonable
  degree of certainty that a significant incident has occurred." The
  Regulation applies to the providers its Article 1 lists (DNS, TLD
  registries, cloud computing, data centres, content delivery networks,
  managed and managed security services, online marketplaces, search engines,
  social networks, trust services). For another entity the recital is a
  reading of Article 23(4), not its rule.

| The course stated | Where | Why it could not stay | Now |
|---|---|---|---|
| A firewall change exposed an internal admin panel, no one exploited it, no data was lost and no service stopped. The course classed it P1, called the exposure "considerable damage" capable of affecting others and had the early warning filed within 24 hours of the 22:47 alert | module 1, slides 4 and 5, quiz q3 and q4, six languages | Nothing was compromised. Article 6(5) calls that event a near miss, which Article 30(1)(a) lets an entity notify voluntarily; Article 23(3) qualifies an incident | The on-call engineer checks the access logs, finds no access and reverts the rule at 23:30: a near miss, no early warning due, a voluntary notification possible. Slide 5 says that an access to the panel would have made it an incident for Article 23(3) to qualify. Quiz q3 asks about an attacker who logged in with the rights to change the production configuration |
| "The clock starts at awareness, not at classification", awareness being the raw SOC alert at 22:47; the right answer of q2 was the alert | module 1 slide 4 and quiz q2, module 4 slide 7 and quiz q9 | Article 23(4)(a) counts from becoming aware of the significant incident; recital 31 places that moment after a prompt initial assessment that gives a reasonable degree of certainty. Some national laws count from detection (Poland's: `INCIDENT_REPORTING_PL`, `deadlineAnchor: "detection"`) | The call-out quotes 23(4)(a) and recital 31 and names Poland as a law that counts from detection. In q2 the engineer assesses the alert at once, and the right answer is 23:30, when that assessment gave reasonable certainty. The MSP scenario counts from the entity's own assessment of the MSP's notification |
| The early warning to "the national CSIRT"; Article 23(3) as severe disruption "for us" or considerable damage to others | module 1 slide 4, quiz q6 | Article 23(1) and (4): the CSIRT or, where applicable, the competent authority. Point (a) of 23(3) also names financial loss for the entity, point (b) material or non-material damage | The words of each language version, both points in full |
| Quotations of the ten points of Article 21(2) in words their language version does not have (Italian (a): "Politiche sull'analisi del rischio e sulla sicurezza dei sistemi informatici", where the Italian version says "politiche di analisi dei rischi e di sicurezza dei sistemi informatici") | the "directive text" line of each point, modules 1 to 4, six languages | A quotation is the text | Each point word for word from its language version |
| Quotations of Article 21(3): the English blockquote left out "of this Article", the German one was a translation of its own ("Die Mitgliedstaaten sorgen dafür, dass die Einrichtungen bei der Bewertung"), and the quizzes quoted "the vulnerabilities specific to each direct supplier" in French, Portuguese, Spanish and Italian words their versions do not use | module 4, slide 3, quiz q1 and q4 | same | Word for word; the paragraph's second sentence (the coordinated risk assessments of Article 22(1)) is paraphrased without quotation marks |
| Article 21(3) as "the inherited-risk clause", a supplier's compromise "landing" a regulatory consequence on the entity, and point (d) "known as the Article 21(2)(d) cascade" | module 4, catalogue description | 21(3) has the entity take each direct supplier's vulnerabilities and practices into account when it chooses its measures. Neither paragraph speaks of inheritance or of a cascade | The paragraph's own duty. The sub-processor list is what shows who stands behind the direct suppliers |
| What "the regulator inspects", "the first thing an Article 20(2) inspection asks for", the letters "the auditor opens with", "the single most-asked follow-up" | every module, six languages, catalogue descriptions | No source states what an authority inspects first or most; supervision is Articles 32 and 33 | What the module recommends, what shows that a measure works, or a question to prepare for |
| Practices dated by a year: "the 2026 SME floor" (3-2-1-1-0), "no longer optional in 2026" (a public vulnerability-disclosure path), "anything > 2 is a 2026 red flag" (AdministratorAccess principals), plaintext SMTP no longer "appropriate" in 2026; oversight as "a board duty, not delegable" | modules 1 to 4 | No text sets these. Article 20(1) has the management bodies approve the measures and oversee their implementation, and does not use the word | What the module recommends and, for the providers of the Implementing Regulation, the annex point that sets the measure (4.1 tests of the continuity plans, 4.2 backups, 6.10.2 vulnerability disclosure, 11.2.2 b) access rights at the end of employment, 11.7 multi-factor authentication) |
| "the Task 5.2 brief"; a "GDPR consent" for the emergency call list | modules 2 and 3, catalogue descriptions | The brief is an internal work order the learner never sees. Consent is one of the six legal bases of Article 6 GDPR | Removed; "a documented GDPR legal basis" |
| "Reglyze surfaces the portal mapping for ANSSI / BSI / ACN / CNCS / INCIBE" | module 1 slide 4 | The incident page names an addressee only where a portal adapter (France, Italy, Belgium) or a country hint exists; for Germany it says "your national authority". What it does for every country is compute the deadlines from the country's configuration (`deadlineAnchor`, `notificationModel`) | "Reglyze computes these deadlines on the incident page, with your country's own rule where the national law sets one" |
| « incident significatif »; „Einheit“, „erheblicher Vorfall“ | French and German courses | The French version of Article 23(3) says « incident important »; the German version says „Einrichtung“ and „erheblicher Sicherheitsvorfall“ | The words of the language version |

### What this correction does not cover

- The quizzes and the catalogue descriptions are database rows. The twelve
  courses in production (English, French, Portuguese) need reseeding
  (`marketing/training/CHANGELOG.md`, v1.31.0). The German, Spanish and
  Italian courses have never been seeded.
- The modules' READMEs are their authors' notes. They still describe the
  modules in the old terms, and the guard does not read them.
- Words left for a later pass: German „Vorfall“ for an incident outside the
  defined terms, „Vorfallsbearbeitung“ for „Bewältigung von
  Sicherheitsvorfällen“ and „Kryptographie“ outside quotations; Italian
  "entità" where the Italian version says "soggetto".
- The Implementing Regulation is on file in English, French and Polish only.
  Its recital and annex points are paraphrased without quotation marks in the
  other languages.
- No native reviewer has read the translations.



## Defect: the incident modules started the 24 hours at any employee's awareness and sent the early warning to the national regulator (fixed 2026-11-15)

<!-- meta: theme=incident,governance; type=law-misread,deadline-model,wrong-citation,overclaim,i18n; date=2026-11-15; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

Read on 2026-11-15 against the directive in each of its six language versions
(`docs/research/eur-lex/nis2-*.txt`), the modules that teach the incident
clock in the translated courses taught the clock, the addressee and the
content of each stage wrongly, in every language: Foundations 4
(`foundations-*/04-incident-reporting-timing`), Management Body 4
(`management-body-*/04-art23-incident-governance`), the clock question of
Management Body 1 (q8) and General Staff 1
(`general-staff-*/01-phishing-social-engineering`).

The texts, as the English version words them:

- Article 23(1): "The mere act of notification shall not subject the
  notifying entity to increased liability."
- Article 23(4), points (a) to (e): the early warning "without undue delay and
  in any event within 24 hours of becoming aware of the significant incident
  [...] which, where applicable, shall indicate whether the significant
  incident is suspected of being caused by unlawful or malicious acts or could
  have a cross-border impact"; the incident notification "within 72 hours of
  becoming aware of the significant incident [...] which, where applicable,
  shall update the information referred to in point (a) and indicate an
  initial assessment of the significant incident, including its severity and
  impact, as well as, where available, the indicators of compromise"; "upon
  the request of a CSIRT or, where applicable, the competent authority, an
  intermediate report on relevant status updates"; "a final report not later
  than one month after the submission of the incident notification under
  point (b)", which includes "(iii) applied and ongoing mitigation measures";
  and "in the event of an ongoing incident at the time of the submission of
  the final report referred to in point (d), Member States shall ensure that
  entities concerned provide a progress report at that time and a final report
  within one month of their handling of the incident."
- Article 23(5): the CSIRT or the competent authority provides "a response to
  the notifying entity, including initial feedback on the significant incident
  and, upon request of the entity, guidance or operational advice on the
  implementation of possible mitigation measures."
- Article 23(6): "the CSIRT, the competent authority or the single point of
  contact shall inform, without undue delay, the other affected Member States
  and ENISA of the significant incident."
- Article 26(1): entities "shall be considered to fall under the jurisdiction
  of the Member State in which they are established", with the exceptions the
  paragraph lists.
- Article 20(1): the management bodies "approve the cybersecurity
  risk-management measures taken by those entities in order to comply with
  Article 21, oversee its implementation and can be held liable for
  infringements by the entities of that Article."
- Article 32(7)(a)(ii): "a failure to notify or remedy significant incidents"
  is among the infringements serious in any event.
- Recital 101: the reporting of incidents "which, based on an initial
  assessment carried out by the entity concerned, could cause severe
  operational disruption of the services or financial loss for that entity or
  affect other natural or legal persons by causing considerable material or
  non-material damage."
- Recital 102: "The early warning should only include the information
  necessary to make the CSIRT, or where applicable the competent authority,
  aware of the significant incident and allow the entity concerned to seek
  assistance, if required."
- Implementing Regulation (EU) 2024/2690, recital 31, for the providers it
  covers: awareness when the initial assessment gives "a reasonable degree of
  certainty that a significant incident has occurred" (section « Defect: the IT
  track taught a near miss as a significant incident and started the clock at
  the raw alert »).

| The course stated | Where | Why it could not stay | Now |
|---|---|---|---|
| The 24 hours run from the moment "a member of the entity becomes aware", "even at the helpdesk"; for staff, from the moment "anyone in the company becomes aware", "and you can be that moment" | Foundations 4 (failure modes, quiz q1), Management Body 4 (call-out, quiz q2), Management Body 1 (quiz q8), General Staff 1 (objectives, Article 23 slide, quiz q9) | Article 23(4)(a) counts from becoming aware of the significant incident, and recital 101 rests significance on an initial assessment by the entity. Some national laws count from detection (Poland's: `INCIDENT_REPORTING_PL`, `deadlineAnchor: "detection"`) | Both incident modules carry a call-out: a signal is assessed at once, a classification put off to a later meeting does not move the moment, some laws count from detection, and Reglyze applies the country's rule. The right answers of the four clock questions name the entity's awareness of the significant incident. Staff learn that their report starts the company's assessment |
| The early warning sent to "the national regulator" (General Staff 1), or to the national CSIRT, with the BSI named for Germany and the CNCS for Portugal (Foundations 4) | General Staff 1, Foundations 4 | Article 23(1) and (4): the CSIRT or, where applicable, the competent authority, which each Member State designates | The CSIRT or the competent authority; the channel table gives five Member States' channels |
| "Three deadlines from the moment of awareness" | Foundations 4 (key point, quiz q2), Management Body 4 (deadlines slide) | Point (d) counts the final report from the submission of the incident notification | The first two stages count from awareness of the significant incident, the final report from the notification |
| The early warning "MUST contain" a point of contact and "must NOT contain" a severity score or an admission of liability; the board's table repeated the point of contact | Foundations 4 (early-warning slide, quiz q3), Management Body 4 (table) | Point (a) asks, where applicable, two things; recital 102 limits the early warning to what the CSIRT needs to know and what the entity needs to seek assistance | What it indicates where applicable, and recital 102. What it does without: a root-cause analysis, a severity assessment (it comes with the 72-hour notification), a remediation roadmap, and an admission of liability, which a notification is not (Article 23(1)) |
| The 72-hour notification with the mitigation actions taken or under way | Foundations 4 (notification slide, quiz q6), Management Body 4 (table) | Point (b) asks for an update of the early warning, an initial assessment with severity and impact, and the indicators of compromise where available; the mitigation measures are in the final report, point (d)(iii) | The three contents of point (b). The mitigation measures and the root cause belong to the final report; the CSIRT or the competent authority may ask for an intermediate report meanwhile (point (c)) |
| A progress report the directive "allows" for an incident still ongoing at the month mark; « informe de progreso », "relazione di avanzamento", « relatório de progresso » | Foundations 4 (final-report slide), Management Body 4 (table) | Point (e) obliges the Member States to ensure that the entity provides one. The Spanish, Italian and Portuguese versions say « informe de situación », "relazione sui progressi" and « relatório intercalar » | The obligation, in each language version's word |
| The on-call team had to know the destination for the country of the registered office "and every other country where the incident has cross-border impact" | Foundations 4 (channel slide) | Article 26(1) places the entity under the jurisdiction of the Member State where it is established; under Article 23(6) the CSIRT, the competent authority or the single point of contact informs the other Member States affected | The entity notifies the channel of its own Member State, its early warning says whether there could be a cross-border impact, and the CSIRT, the competent authority or the single point of contact informs the others |
| Germany's channel as the BSI; Portugal's as the CNCS | Foundations 4 (channel table, quiz q8) | § 32 Abs. 1 Satz 1 BSIG: a joint reporting office of the BSI and the BBK, reached through the BSI portal (`germany.md`). RJC art. 40.º n.º 1: the competent cybersecurity authority, which is the GNS or ANACOM in their sectors (art. 15.º n.º 2), through the platform of art. 8.º n.º 7 (art. 40.º n.º 6) (`portugal.md`) | The joint reporting office of the BSI and the BBK, through the BSI portal; the competent cybersecurity authority (the CNCS, or the GNS or ANACOM in their sectors), through the CNCS's electronic platform |
| A Spanish SaaS asked to whom it submits « las notificaciones del artículo 23 » | Spanish Foundations 4, quiz q8 | Spain has not transposed the directive (`spain.md`); its NIS1 act, Real Decreto-ley 12/2018, applies | The question is about an Italian SaaS (CSIRT Italia, at the ACN); the explanation names Spain's NIS1 reference CSIRTs, INCIBE-CERT and CCN-CERT |
| Readings lent to the regulator: it fines the missed deadline "before they ever read your forensics", uses the early warning "not to build a case", "finds the response inadequate", "looks for first" the training register and reads the board's file first; a checklist that "materially reduced" the board's personal exposure; an Article 20(1) oversight duty that "kicks in at the moment of awareness" | Foundations 4, Management Body 4, General Staff 1 | No source states any of them. Article 23(1) says a notification adds no liability, Article 23(5) sets the response the entity receives, Article 32(7)(a)(ii) weighs a failure to notify, Article 20(1) has no starting moment | The texts themselves, and what the module recommends |
| "native-language portal templates for ANSSI, BSI, ACN, and CNCS", "portal-mapping templates for ANSSI, BSI, ACN, CNCS, and INCIBE", an "incident-governance log" template and scaffold; "an IR plan template that captures these five buckets" | Foundations 4 (evidence slide, and its English README), Management Body 4 | Portal adapters exist for France, Italy and Belgium only (`apps/core-api/src/lib/csirt/router.ts`), and no governance-log template exists. Reglyze drafts an incident response plan (`incident_response_plan`), but no one had checked that it covers the five kinds of evidence | What the incident page does: a timeline whose entries carry their author and time (`incident_timeline_events`), every status change appended to it, the detection and the awareness recorded (`detected_at`, `became_aware_at`), the deadlines computed with the country's rule, and the values for the authority's form prepared for France, Italy and Belgium. The test reads each piece of code these sentences rest on |
| „Einheit“ (42 times) and „erheblicher Vorfall“ (9); Italian "rapporto finale" (7) | German and Italian modules | The German version says „Einrichtung“ and „erheblicher Sicherheitsvorfall“, the Italian version "relazione finale" | The words of the language version |

### What this correction does not cover

- The quizzes and the catalogue descriptions are database rows. The courses in
  production need reseeding: Foundations 4 in the six languages, Management
  Body 1 and 4 and General Staff 1 in English, French and Portuguese
  (`marketing/training/CHANGELOG.md`, v1.32.0). The German, Spanish and
  Italian Management Body and General Staff courses have never been seeded.
- The modules' READMEs are their authors' notes, which no learner sees. The
  lines that stated something false were corrected: the portal templates in
  Foundations 4's English README, and the anchors of the clock and
  no-admission questions, which cited "national regulator guidance" or a
  "helpdesk procedure" in place of Article 23(4)(a), recital 101 and Article
  23(1). The guard does not read the READMEs.
- Left for the next passes: Management Body 1's q9 and Management Body 2's
  catalogue description (what an Article 20 review, or "a regulator",
  examines first), the sentence of the "silent at 72 hours" failure mode that
  the regulator "has nothing", Foundations 2 and 3 (what "a regulator"
  inspects first), the incident modules of the sector tracks, and the Italian
  "entità" where the Italian version says "soggetto".
- The national courses in Greek, Croatian and Polish
  (`foundations-{el,hr,pl}/04`) follow their own acts and were not read in this
  pass.
- The Implementing Regulation is on file in English, French and Polish only.
  Its recital 31 is paraphrased without quotation marks in the other
  languages.
- No native reviewer has read the translations.

## Defect: the water track started the 24 hours at the alarm and told learners what inspectors check (fixed 2026-11-15)

<!-- meta: theme=incident,supply-chain,sanctions; type=law-misread,deadline-model,fabrication,overclaim,wrong-citation,i18n; date=2026-11-15; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The water track (`sector-water-*`: SCADA in distribution networks, PLC
compensating controls, vendor remote access, physical security, incident
playbooks) was read on 2026-11-15 line by line, in its six languages, against
the directive's language versions (`docs/research/eur-lex/nis2-*.txt`) and
against Directive (EU) 2020/2184 on drinking water. The corrections earlier
that day had fixed its Article 23 citations and its words for the early
warning (« Defect: the water track tied the 24 and 72 hours to Article 23(1)
and 23(2) [...] ») and the inspection statistics the guard's patterns caught
(« Defect: the courses stated inspection statistics [...] »). The rest of what
it taught had not been read.

The texts, as the English version words them:

- Article 23(3): "An incident shall be considered to be significant if: (a)
  it has caused or is capable of causing severe operational disruption of the
  services or financial loss for the entity concerned; (b) it has affected or
  is capable of affecting other natural or legal persons by causing
  considerable material or non-material damage."
- Article 23(4)(a) and recital 101: the 24 hours run from becoming aware of the
  significant incident, and significance rests on an initial assessment by the
  entity (previous section).
- Article 21(2), opening words: the measures "shall be based on an all-hazards
  approach that aims to protect network and information systems and the
  physical environment of those systems from incidents".
- Article 25(1): "Member States shall, without imposing or discriminating in
  favour of the use of a particular type of technology, encourage the use of
  European and international standards and technical specifications relevant
  to the security of network and information systems."
- Article 34(5): important entities are subject "to administrative fines of a
  maximum of at least EUR 7 000 000 or of a maximum of at least 1,4 % of the
  total worldwide annual turnover in the preceding financial year of the
  undertaking to which the important entity belongs, whichever is higher."
- GDPR, Article 5(1)(e): personal data "kept in a form which permits
  identification of data subjects for no longer than is necessary for the
  purposes for which the personal data are processed" (section « GDPR Article
  5(1)(e): how long a record that names a person is kept »).
- Directive (EU) 2020/2184, Article 14 ("Remedial action and restrictions of
  use"): paragraph 3 has Member States ensure that a supply of water intended
  for human consumption which constitutes a potential danger to human health is
  prohibited or its use restricted; paragraph 5 says who decides (table below).

### Directive (EU) 2020/2184, Article 14(5), in the six language versions

Directive (EU) 2020/2184 of the European Parliament and of the Council of 16
December 2020 on the quality of water intended for human consumption (recast),
OJ L 435, 23.12.2020, p. 1. Read on 2026-11-15 from the Publications Office
(`https://publications.europa.eu/resource/celex/32020L2184`, one manifestation
per language; the EUR-Lex page refuses automated clients). The text is not
stored in this repository.

| Language | Title | Article 14(5) | Verified |
|---|---|---|---|
| English | Directive (EU) 2020/2184 [...] on the quality of water intended for human consumption (recast) | "The competent authorities or other relevant bodies shall decide what action under paragraph 3 is to be taken, bearing in mind the risks to human health which would be caused by an interruption of the supply or a restriction in the use of water intended for human consumption." | ✅ |
| French | Directive (UE) 2020/2184 [...] relative à la qualité des eaux destinées à la consommation humaine (refonte) | "Les autorités compétentes ou les autres instances pertinentes décident des mesures à prendre au titre du paragraphe 3, en tenant compte des risques que feraient courir à la santé humaine une interruption d’approvisionnement ou une restriction dans l’utilisation des eaux destinées à la consommation humaine." | ✅ |
| German | Richtlinie (EU) 2020/2184 [...] über die Qualität von Wasser für den menschlichen Gebrauch (Neufassung) | "Die zuständigen Behörden oder sonstigen maßgeblichen Stellen entscheiden, welche Maßnahme nach Absatz 3 getroffen werden muss, wobei auch die Risiken zu berücksichtigen sind, die für die menschliche Gesundheit durch eine Unterbrechung der Bereitstellung oder durch eine Einschränkung der Verwendung von Wasser für den menschlichen Gebrauch verursacht würden." | ✅ |
| Spanish | Directiva (UE) 2020/2184 [...] relativa a la calidad de las aguas destinadas al consumo humano (versión refundida) | "Las autoridades competentes u otros organismos pertinentes decidirán qué medidas adoptar de conformidad con el apartado 3, teniendo en cuenta los riesgos para la salud humana que se derivarían de una interrupción del suministro o de una restricción de la utilización de las aguas destinadas al consumo humano." | ✅ |
| Italian | Direttiva (UE) 2020/2184 [...] concernente la qualità delle acque destinate al consumo umano (rifusione) | "Le autorità o altri organi competenti decidono quali provvedimenti sono adottati a norma del paragrafo 3, tenendo presenti i rischi per la salute umana che sarebbero provocati da un’interruzione dell’approvvigionamento o da un uso limitato delle acque destinate al consumo umano." | ✅ |
| Portuguese | Diretiva (UE) 2020/2184 [...] relativa à qualidade da água destinada ao consumo humano (reformulação) | "As autoridades competentes ou outros organismos relevantes decidem qual das medidas previstas no n.º 3 deve ser tomada, tendo igualmente em conta os riscos para a saúde humana decorrentes da interrupção do abastecimento ou da restrição da utilização da água destinada ao consumo humano." | ✅ |

The Portuguese text prints "n.o 3" for "n.º 3".

### What the track said, and what it says now

| The course stated | Where | Why it could not stay | Now |
|---|---|---|---|
| "The 24-hour clock starts at 23:42", the minute of the HMI alarm (module 1 q4); "At 23:42 — awareness moment is the HMI alarm acknowledgement" (module 5 q1), and on module 5's timeline "24h clock starts here" at T+0; "Yes" to whether a broken seal found on a chlorine-dosing PLC cabinet is a significant incident, "The 24-hour clock starts at the moment the broken seal is discovered" (module 4 q7) | modules 1, 4 and 5 | Article 23(4)(a) counts from becoming aware of the significant incident, and recital 101 rests significance on an initial assessment carried out by the entity | The alarm at 23:42 is the detection; the on-call's check, which establishes at 23:47 that no one authorised the change, starts the 24 hours. A broken seal is a signal to assess at once, not yet an incident. Module 1 carries a call-out: an alarm is assessed at once, a classification put off to the morning does not move the moment, some national laws count from detection (Poland's), Reglyze applies the country's rule, and the incident page records both times (the product's `detected_at` and `became_aware_at`) |
| A "moment-of-awareness timestamp" that the logging spine produces (« horodatage de prise de connaissance », „Gewahrwerden-Zeitstempel“, « momento de toma de conocimiento », "timestamp di presa di conoscenza", « carimbo temporal de tomada de conhecimento ») | modules 1, 3, 4 and 5, slides and quizzes, 151 lines | Logs date a detection; awareness is what the entity's assessment concludes | The logs date each signal and the on-call's record the end of the assessment; module 5's timeline keeps both |
| What "an inspector", "the auditor" or "the regulator" looks for; standing remote access "that 80% of water-sector audits flag as the #1 finding"; "the audit story you can tell"; "the patch-or-die audit fallacy"; "audit-defensible" | every module, six languages. On the guard's patterns: 313 lines with an inspection word, 434 with "audit" outside an audit trail, 86 with "regulator" | No source states what an inspection of a water utility looks at; supervision is Articles 32 and 33 | What the module recommends, and the record the entity can show its management body and, if it asks, the competent authority. "Audit trail" stays: a record, not a reading |
| "IEC 62443 is not optional, even though NIS2 does not name it"; "the only published technical standard that operationalises this for SCADA is IEC 62443"; "CNCS, ANSSI, and BSI all reference it in sector guidance"; "the inspector's reference framework" | module 1, slides and q8 | Article 25(1) encourages European and international standards without imposing one. No guidance of the CNCS, the ANSSI or the BSI citing it is on file | A standard the module takes its zones and conduits from, one of those Article 25(1) encourages. q8's right answer: the directive imposes none |
| A "12-month retention floor" for SCADA logs; national authorities "have converged around 12 months as the audit floor for Essential entities" | module 1, slides and q6 | The directive sets no retention period, and no authority's position on it is on file | The module recommends twelve months: reconstructing an incident means reading back to when it began, and the final report, due one month after the notification, gives its root cause (Article 23(4)(d)) |
| "Article 21(2)(i) hygiene" | module 1 q6; module 4 q5 and q9 | Point (i) is human resources security, access control policies and asset management; basic cyber hygiene is point (g) | q6 and q5 rest on the module's recommendation and on the GDPR; q9 gives CCTV at the boundary as evidence that incident handling needs, point (b) |
| CCTV retention "≥ 30 days"; "The 30-day floor reflects what most data-protection authorities accept as a proportionate retention for security CCTV" | module 4, slides and q5 | GDPR Article 5(1)(e): no longer than necessary. No source sets 30 days or says what most authorities accept | Images kept no longer than their security purpose requires (GDPR Article 5(1)(e)), for a period taken from the data-protection authority's guidance on video surveillance and documented; the footage of an incident is kept as long as the incident requires |
| "Most PLCs in a distribution network are 8-15 years old" | module 2 | Nobody measured it | "Many PLCs in a distribution network run firmware the vendor will not patch in place" |
| "reactive supervision and the lower fine ceiling (€7M or 1.4%)", "the €7M / 1.4% ceiling" | module 1 q9 | Article 34(5) sets the floor of the national maximum | Fines whose maximum national law sets at no less than €7M or 1.4 % of worldwide turnover, whichever is higher (Article 34(5)) |
| Reglyze "logs your completion on the [Article 20(2)] training register and produces the board-facing summary the management body needs at the next quarterly oversight review" | module 5, last slide | The product has no such summary | "Reglyze logs your completion on the [Article 20(2)] training register." |
| A do-not-drink advisory authorised within the utility, by the management body's designate under the escalation policy: "Integrator and regulator are not part of the decision chain." The question asked for "the audit-defensible chain" | module 5 q9 | Article 14(5) of Directive (EU) 2020/2184: the competent authorities or other relevant bodies decide what action under paragraph 3 (a prohibition or a restriction of use) is to be taken | The water-quality lead and the operations manager recommend, and inform at once the authority or body that national drinking-water law tasks with deciding restrictions of use; the explanation quotes Article 14(5) in the language version's words; the wrong option names the NIS2 competent authority |
| Article 21(3) as "the inherited-risk principle" | module 3 | As in the IT track (« Defect: the IT track taught a near miss as a significant incident [...] ») | Each direct supplier's vulnerabilities and practices, taken into account |
| "ICS-CERT bulletins (CISA, ENISA, national CSIRT)" | module 2, slides and q5, in English, French, Italian and Portuguese | Not an addressee, but a Member State may designate several CSIRTs (Article 10(1)), and the guard refuses "the national CSIRT" without the competent authority | The vendors' advisories, ICS advisories such as CISA's, the European vulnerability database that ENISA maintains (Article 12(2)) and "your CSIRT's alerts" |
| Quotations of Article 21(2) and 21(3) in words no language version has | every module | The Official Journal | Each quotation is a passage of the point it cites (points (a) to (f) and (j), point (e) on two slides) or of paragraph 3 |
| An advisory for "CVE-2026-XXXXX", a number dated by a year in a worked example; the supplier assessment of Article 21(3) as a duty that "is non-delegable" | module 2, slides; module 3 q2 | A CVE number names a year of record, not the year of the course. The directive does not use the word | "an ICS advisory announces a new CVE"; "the assessment is yours to make, whatever the supplier says about itself" |
| The audience of module 5 "together carry the 24-hour [Article 23] clock when a sector incident triggers it" | module 5, first slide | Article 23(4)(a) | They run the reporting stages once the entity becomes aware of a significant incident |
| « incident significatif » (French, 13 lines); « toma de conocimiento » (Spanish, 33); « entità » (Italian, 14); « report finale » (Italian, 15) | French, Spanish and Italian courses | The language versions say « incident important », « desde que haya tenido constancia », « soggetto » and « relazione finale » | The words of the language version |

The 30 catalogue descriptions (`apps/core-api/scripts/seed-water-track-course.ts`)
said the same: "the Article 23 moment-of-awareness timestamp under (i)", "the
patch-or-die audit fallacy", "Article 21(3) inherited risk", "CCTV with 30-day
retention", the artefact set that points (a), (e) and (i) "demand", "the
Article 23 24-hour clock". They were
rewritten in the six languages. The modules' READMEs are their authors' notes,
which no learner sees; their descriptions, their "Articles cited" lines and the
rows that anchored the questions were corrected the same way, and their review
blocks were left as they were.

### What this correction does not cover

- The quizzes and the catalogue descriptions are database rows. The water
  courses in production, English, French and Portuguese (five courses each),
  need reseeding (`marketing/training/CHANGELOG.md`, v1.33.0). The German,
  Spanish and Italian water courses have never been seeded.
- The first module of the energy and manufacturing tracks still calls EUR 7M a
  fine ceiling in its quiz, in each of their languages. They wait for their own
  pass.
- The Italian course says "organo di amministrazione" where Article 20(1) of
  the Italian version says "organi di gestione", and the Portuguese course says
  "conselho" in places for the management body.
- "the 24-hour clock" remains as a name for the deadline: in a slide heading
  of module 1 ("when does the 24-hour clock start, in OT?", which the slide
  answers with the awareness of a significant incident), in module 5's
  subtitle and the teasers that announce it, and in two sentences of module 5
  ("without bottlenecks slowing the 24-hour clock", "the 24-hour clock
  slips"), where a stalled response misses the deadline.
- No native reviewer has read the translations.

## Defect: the General Staff track told staff what regulators and auditors find and stated the employer's disciplinary policy (fixed 2026-11-15)

<!-- meta: theme=governance,incident; type=fabrication,overclaim,law-misread,wrong-citation,i18n; date=2026-11-15; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The General Staff track (`general-staff-*`: phishing and social engineering;
passwords, MFA and shadow IT) is the course for staff outside IT. It was read
on 2026-11-15 line by line, in its six languages, against the directive's
language versions (`docs/research/eur-lex/nis2-*.txt`). The incident
sentences of its first module had been corrected earlier that day (« Defect:
the incident modules started the 24 hours at any employee's awareness [...] »);
the rest had not been read.

The texts, as the English version words them:

- Article 20(2): Member States "shall encourage essential and important
  entities to offer similar training to their employees on a regular basis".
  No article sets a duration or a period for that training.
- Article 21(2)(g): "basic cyber hygiene practices and cybersecurity
  training", one of the measures the entity takes.
- Recital 89: essential and important entities should "organise training for
  their staff and raise awareness concerning cyber threats, phishing or social
  engineering techniques".
- Article 21(2)(h): "policies and procedures regarding the use of
  cryptography and, where appropriate, encryption".
- Article 21(2)(i): "human resources security, access control policies and
  asset management".
- Article 21(2)(j): "the use of multi-factor authentication or continuous
  authentication solutions, [...] within the entity, where appropriate".
- Recital 49 counts "password changes" among the baseline practices of cyber
  hygiene policies, and sets no period.
- The directive does not contain the word "disciplinary" and sets no rule on
  where data is stored. Personal data sent outside the EU falls under Chapter
  V of the GDPR (transfers of personal data to third countries or
  international organisations).

The corrected slides quote points (g) and (i) whole, from each language
version; the guard compares each quotation with the point in
`docs/research/eur-lex/nis2-<locale>.txt`.

### What the track said, and what it says now

| The course stated | Where | Why it could not stay | Now |
|---|---|---|---|
| Point (g) "requires every employee to receive cyber-hygiene training"; "Most cyber-incidents in 2026 still start with a person" | module 1, the cover slide's key point | Point (g) lists a measure of the entity, recital 89 says that entities should train their staff, and Article 20(2) has Member States encourage it. No source counts where incidents start | Recital 89, and point (g) quoted from the language version |
| "That's 30 minutes of awareness training a year", "the regulator's expected baseline"; the training register as "the evidence the regulator looks for first" | module 2, the closing slide and its key point | No text sets a duration or a period, and none says what an authority looks for first | Part of the training that point (g) lists; the company decides when it is taken again; the register "shows that the training took place", as module 1 already said |
| "There is no penalty for honest reporting. There IS a penalty for hiding it for two days."; "no shame, no penalty, just speed"; "no consequences for honest reporting" | module 1, three slides | The employer sets its own disciplinary policy, and the directive says nothing of it | The course recommends no-blame, and that the company tell its staff so in writing; q8 says that the directive says nothing about disciplining staff |
| "Companies that succeed under [Article 23] tell their staff explicitly"; "The regulator does not forbid discipline" | module 1, slide 6 and q8 | Nothing measures which companies succeed, and "the regulator" is not who Article 23(1) names | Under Article 23 the company can only assess what it hears about, so a fast report is an asset |
| "the #1 way attackers get in", "the #1 attack pattern", "the costliest pattern in 2026", "the single biggest factor in incident impact", "the two most common patterns staff face", "the most common phishing tell", "the only realistic way", "Most companies in 2026 have a sanctioned AI tool", "most shadow IT happens because someone is trying to do their job" | both modules, slides and quizzes | Nobody measured them | What each pattern does: credential stuffing tries the passwords leaked by one site on other sites; BEC needs no link and no attachment; a click reported at once gives IT a head start |
| "The two patterns the auditor flags first"; "the regulator reads this as [...] finding"; "letter (i) finding"; "audit-flaggable"; "that's exactly what creates the audit finding" | module 2, slides and quizzes | No source says what an auditor or a regulator records | Why each pattern is a risk: company data out of IT's reach, outside the access control and the asset management that point (i) names |
| Point (h), cryptography, in the finding for a contract pasted into a free AI service | module 2, slide 5 and q7 | Nothing in the pattern concerns encryption | Outside the access control policies of point (i), with no data-processing agreement |
| "potential GDPR + NIS2 finding" for data stored outside the EU | module 2, slide 7 | The directive sets no rule on where data is stored | Chapter V of the GDPR for personal data, and a question to IT |
| Forced rotation as "a 2010 practice that current guidance (NIST, ANSSI, BSI, ENISA) explicitly does NOT recommend"; re-use as "the #1 enabler of credential-stuffing attacks" | module 2 q1 | No guidance was read at source, and recital 49 counts password changes among baseline practices | The course's own rule: change a password when there is a sign of compromise, since forced rotation pushes people to predictable variations |
| A payment request verified "on Teams / Slack / WhatsApp" | module 1, slide 5 | Module 2 calls a personal WhatsApp group used for work shadow IT | A number the learner already has, or the company's chat (Teams, Slack) |
| « sancionada » (Spanish and Portuguese) and « sanzionato » (Italian) for an approved AI tool | module 2, three lines in each | Both words also read as penalised | « aprobada », « approvato », « aprovada » |

On the guard's patterns the old text held, in each of the six languages, 16
lines with a rank or a share, 9 with a finding, 4 with an audit and 7 with
"the regulator" (5 and 6 in Spanish, whose slide 6 gave the finding to the
auditor), 4 that dated a claim to 2026, 3 stating the disciplinary policy, 2
on the companies that succeed, 2 with point (h), and one each for every
employee's training, the 30 minutes, the four agencies, "GDPR + NIS2" and
WhatsApp as a channel; the Spanish, Italian and Portuguese courses had 3 lines
each with the word for a penalised tool. That is 321 hits; 22 of the guard's
31 tests failed on the old text, among them the six quotation tests: the guard
found no quotation of Article 21(2) in the old slides, and no mention of
recital 89.

The catalogue descriptions (`apps/core-api/scripts/seed-general-staff-course.ts`)
carried none of it; the guard reads them too. The modules' READMEs are their
authors' notes, which no learner sees: their opening lines (a "30-minute
annual completion target") and their notes on no-blame and on AI tools were
rewritten the same way, and their review blocks were left as they were.

### What this correction does not cover

- The quizzes are database rows. The General Staff courses in production,
  English, French and Portuguese (two courses each), need reseeding
  (`marketing/training/CHANGELOG.md`, v1.34.0). The German, Spanish and
  Italian courses have never been seeded.
- Module 4 of the IT track keeps a table of eight anti-patterns with a column
  "The finding it invites", in each of the six languages. The IT track's rules
  do not catch it, and it waits for its own reading.
- Several German sentences the pass did not touch still read as translated
  word for word.
- No native reviewer has read the translations.

## Defect: the energy track sent incident reports to ENTSO-E and misread the Network Code on Cybersecurity (fixed 2026-11-15)

<!-- meta: theme=incident,scoping,supply-chain; type=law-misread,fabrication,wrong-citation,deadline-model,scope-error,overclaim,i18n; date=2026-11-15; surfaces=marketing,data,docs,test; guard=apps/web/test/training-follows-the-texts.test.ts,packages/regulatory-data/test/tabletop-scenarios.test.ts -->

The energy track (`sector-energy-*`: substation OT security, the smart-meter
supply chain, GPS time for protection relays, NIS2 and the network code on
cybersecurity, incident playbooks) was read on 2026-11-15 line by line, in its
five languages (it has no Portuguese course), against the directive's language
versions (`docs/research/eur-lex/nis2-*.txt`) and against Commission Delegated
Regulation (EU) 2024/1366. The energy scenarios of the tabletop library
(`packages/regulatory-data/src/tabletop-scenarios/energy-dso.ts`), their
opinion and the brief for their reviewers were read the same day: they taught
the same routing.

### Commission Delegated Regulation (EU) 2024/1366, as the English version words it

Commission Delegated Regulation (EU) 2024/1366 of 11 March 2024 supplementing
Regulation (EU) 2019/943 of the European Parliament and of the Council by
establishing a network code on sector-specific rules for cybersecurity aspects
of cross-border electricity flows, OJ L, 2024/1366, 24.5.2024
(`http://data.europa.eu/eli/reg_del/2024/1366/oj`). Read on 2026-11-15 from
EUR-Lex in the track's five languages
(`https://eur-lex.europa.eu/legal-content/<LANG>/TXT/HTML/?uri=CELEX:32024R1366`);
~~the text is not stored in this repository.~~ **Corrected on 2026-11-16:**
the five versions are stored as `docs/research/eur-lex/nccs-<locale>.txt`, as
fetched on 2026-11-15: the Italian one first (italy.md, last section), the
four others with the test that holds the track to the terms Article 3 defines
(`apps/web/test/energy-track-follows-the-network-code.test.ts`). The Commission
adopted it under
Article 59(2), point (e), of Regulation (EU) 2019/943. The track and this
section call it the NCCS.

- Entry into force: "This Regulation shall enter into force on the twentieth
  day following that of its publication in the Official Journal of the
  European Union", that is on 13 June 2024.
- Article 24(1): "Each competent authority shall identify, by using the ECII
  and high-impact and critical-impact thresholds included in the Union-wide
  cybersecurity risk assessment report pursuant to Article 19(3), point (b),
  the high-impact and critical-impact entities in its Member State that are
  involved in the Union-wide high-impact and critical-impact processes."
- Article 24(6): each competent authority notifies "to the entities on the list
  that they have been identified as a high-impact or critical-impact entity in
  its Member State", within nine months of being notified of the Union-wide
  cybersecurity risk assessment report "and in any case no later than 13 June
  2028". Under Article 48(3), the entities on a provisional list, notified by
  13 March 2025, "may voluntarily fulfil their obligations as laid down in this
  Regulation based on a precautionary principle".
- Article 38(3): "Each critical-impact and high-impact entity shall share
  relevant information related to a reportable cyber-attack with its CSIRTs
  and its competent authority without undue delay and no later than four hours
  of becoming aware that the incident is reportable."
- Article 38(4): information related to a cyber-attack is reportable "when the
  cyber-attack is assessed by the affected entity resulting in a criticality
  ranging from ‘high’ to ‘critical’ following the cyber-attack classification
  scale methodology pursuant to Article 37(8)".
- Article 38(8): "When a critical or high-impact entity notifies a significant
  incident pursuant to Article 23 of Directive (EU) 2022/2555 and the incident
  reporting under that Article contains relevant information as required under
  paragraph 3 of this Article, the reporting of the entity under Article 23(1)
  of that Directive shall constitute reporting of information under paragraph
  3 of this Article."
- Article 39(2): "If a cyber-attack has an effect on cross-border electricity
  flows, the single points of contact at entity level of affected
  critical-impact and high-impact entities shall cooperate to share
  information among them, coordinated by the competent authority of the Member
  State in which the cyber-attack was first reported."
- Articles 26 to 34 set risk management at entity level, the common
  electricity cybersecurity framework, the minimum and advanced controls
  (Article 29), their verification (Article 31), the cybersecurity management
  system (Article 32) and the controls in the supply chain (Article 33);
  Articles 37 to 39 set information sharing. No provision has an entity report
  a cyber-attack to the ENTSO for Electricity (ENTSO-E) or to a regional
  coordination centre.

The directive, as the English version words it:

- Article 45: "This Directive shall enter into force on the twentieth day
  following that of its publication in the Official Journal of the European
  Union", that is on 16 January 2023. Article 41(1): "By 17 October 2024,
  Member States shall adopt and publish the measures necessary to comply with
  this Directive. [...] They shall apply those measures from 18 October 2024."
- Article 3(1)(a): essential entities include "entities of a type referred to
  in Annex I which exceed the ceilings for medium-sized enterprises provided
  for in Article 2(1) of the Annex to Recommendation 2003/361/EC". Article
  3(2): "For the purposes of this Directive, entities of a type referred to in
  Annex I or II which do not qualify as essential entities pursuant to
  paragraph 1 of this Article shall be considered to be important entities."
- Articles 23(3), 23(4)(a) and 25(1), and recital 101, as the section on the
  water track quotes them (« Defect: the water track started the 24 hours at
  the alarm [...] »).

### What the track said, and what it says now

| The course stated | Where | Why it could not stay | Now |
|---|---|---|---|
| "NCCS reports additionally to the regional coordination centre and ENTSO-E for cross-border-impact incidents"; "File NCCS report to RCC + ENTSO-E + national CA (timeline per NCCS Art. 38)"; NCCS Article 38 as "reporting to the national competent authority, the regional coordination centre (RCC), and ENTSO-E"; the regulation called "the ENTSO-E Network Code on Cybersecurity" | every module, five languages: 79 lines name ENTSO-E outside module 4's directory name | Article 38(3): the entity's CSIRTs and its competent authority, within four hours, for an entity identified under Article 24; Article 38(8): an Article 23 notification that carries the information counts as the report. The Commission adopted the regulation | The network code on cybersecurity (NCCS), Commission Delegated Regulation (EU) 2024/1366; one incident record, from which the Article 23 notification carries the NCCS information when the DSO is an identified entity. ENTSO-E is named in one wrong option of module 4's quiz |
| "phased entry into force from 2024-2027"; "Phased entry, 2024-2027; impact assessment exercises start 2025; full operational obligations from 2027" | module 4, slides and quiz: 25 lines | In force since 13 June 2024. Identification is notified no later than 13 June 2028 (Article 24(6)); entities on the provisional list may apply the obligations voluntarily (Article 48(3)) | "In force since 13 June 2024", with Articles 24(6) and 48(3) |
| "NCCS Art. 24-29 produces a significance index per entity that drives HIE / CIE / out-of-scope designation"; "NCCS Art. 30-39" for the minimum and advanced controls; "The index inputs include peak load, cross-border flow contribution, and operational interdependency" | module 4, slides and quiz: 55 lines | Article 24 identifies the entities with the ECII. The controls are Article 29, and Article 33 in the supply chain; Articles 30 to 39 hold derogations, verification, the management system, the mapping matrix, procurement and information sharing | Article 24 and the ECII; Articles 29, 32 and 33 for the controls |
| An entity "designated" high-impact or critical-impact | module 4, slides and quiz: 39 lines | Article 24: the competent authority identifies the entity and notifies it | "identified" |
| NIS2 "in force since 17 October 2024" | module 4 and its quiz: 15 lines | Article 45 and Article 41(1) | In force since 16 January 2023; national measures applied from 18 October 2024 |
| "A DSO above the size threshold is in scope of NIS2 (Annex I energy → Essential entity)"; "an Annex I sector entity above the size threshold is Essential" | module 4: 10 lines | Article 3(1)(a) and 3(2) | Important when medium-sized, essential above the ceilings for medium-sized enterprises, as module 1's question 9 already said |
| "the cross-border-impact lens is engaged by default when load shedding is involved" | module 5, in English, French, Spanish and Italian: 12 lines | Article 39(2) concerns a cyber-attack with an effect on cross-border electricity flows, and Article 38 reporting concerns an identified entity | The NCCS track runs for an identified entity, its four hours counted once the attack is classified 'high' or 'critical' (Article 38(3) and (4)) |
| "The 24-hour clock starts at 03:14", the minute of the SCADA alarm (module 1 q4); "The 24h clock starts at 09:00", the minute of the vendor's notice (module 2 q6); "at the moment of awareness" of a pattern of GPS-loss alarms, "not at root-cause confirmation" (module 3 q5) | modules 1, 2 and 3, five languages | Article 23(4)(a) counts from becoming aware of the significant incident, and recital 101 rests significance on the entity's initial assessment | Each question gives the check and its time: 03:19, when no one had authorised the change; 09:40, when the head-end logs showed the exploit on the DSO's own meters; 14:20, when the space-weather feed and the receivers' logs ruled out a natural cause |
| What "the regulator", "an inspector" or "the auditor" looks for or accepts: "The substation-access pattern that survives audit", "Three audit failure modes", "The patterns an inspector looks for in DSO audits"; twelve months of logs as "the audit floor most regulators apply for Essential entities in energy", where "National authorities have converged" | every module. On the guard's patterns: 204 lines with an inspection word, 173 with "audit" outside a record or a clause, 169 with "the regulator" | No source states what an inspection of a DSO looks at; supervision is Articles 32 and 33, and no authority's position on retention is on file | What the module recommends. Twelve months of logs is the module's recommendation: the final report, due one month after the notification, gives the root cause (Article 23(4)(d)). The NCCS's own provisions stay: the competent authority may inspect the assets in the inventory (Article 26(8)), and a critical-impact entity demonstrates compliance through third-party audits (Article 31) |
| "IEC 62443 + IEC 62351 are not optional, even though NIS2 does not name them"; "the only published standards that operationalise this for substations"; "ANSSI, BSI, CNCS and ACN all reference them in energy-sector guidance. Treat them as the inspector's framework"; "the published energy-sector guidance from ANSSI, BSI, CNCS and ACN consistently maps Article 21(2)(a) + (e) artefacts onto the gateway zone" | modules 1 and 3: 20 lines on the standards; module 1: 15 lines naming the four authorities | Article 25(1) encourages European and international standards without imposing one; no such guidance is on file | Standards the module takes its zones, conduits and protocol security from, of the kind Article 25(1) encourages |
| "NIS2 reports to the national competent authority and CSIRT (CNCS in PT, ANSSI/CERT-FR in FR, BSI in DE, ACN/CSIRT-Italia in IT)" | module 4: 5 lines | Each Member State designates its CSIRTs and its competent authorities (Articles 8 and 10), and France has not yet adopted its transposition | The CSIRT or, where applicable, the competent authority (Article 23(1)) |
| "Field cases: documented multiple times against TSO substations in 2023-2025; documented at port maritime navigation systems in 2024" | module 3: 5 lines | No source names one | Removed |
| A worked example « comparable a Endesa, Iberdrola o Naturgy » (Spanish course) or „vergleichbar mit einem regionalen deutschen VNB (z. B. einem Stadtwerk wie der Netze BW)“ (German course) | module 1: 2 lines | The track's DSO is a composite, and real operators are not named as examples | The composite regional DSO |
| Article 21(3) as "inherited risk", "not transferred risk" | module 2: 30 lines | As in the IT track (« Defect: the IT track taught a near miss as a significant incident [...] ») | Each direct supplier's vulnerabilities and practices, taken into account when the measures are chosen |
| "Which regimes are we in scope of in 2026?"; "The DSO's likely posture in 2026"; the NCCS "2024-2027" | modules 2 and 4: 35 lines | A practice does not change with the calendar | Without the year |
| Quotations of Article 21(2) and 21(3): in English in the Italian and Spanish courses (9 quotations each), reworded inside quotation marks in the French and German ones, and paragraph 3 elided in the middle in all five | modules 1 to 3, slides and quizzes | The Official Journal | Each quotation is a passage of the point it cites, in the language version's words: points (a), (b), (d), (f) and (j), point (e) on two slides, and paragraph 3 whole |
| « incident significatif » (French, 8 lines); « toma de conocimiento » (Spanish, 27); « entità » (Italian, 18); « report finale » (Italian, 16); the 24 hours as a « compteur » or an « horloge » (French, 29), an « orologio » (Italian, 29), an „Uhr“ (German, 22), a « contador » or a « reloj » (Spanish, 26); „Linse“, a calque of "lens" (German, 7) | French, German, Spanish and Italian courses | The language versions say « incident important », « desde que haya tenido constancia », « soggetto », « relazione finale », and give the 24 hours as a period | The words of the language version. The German quiz's one „Einheiten“ named GPS receivers, not an entity; it says „Geräte“ now |

On the guard's patterns the old slides and quizzes held 1,112 hits; 49 of the
guard's 55 energy tests failed on the old text. Five of the six that held
name what the old text did not contain (the national CSIRT alone, "not
delegable", „erheblicher Vorfall“, a quotation in English in the French or in
the German course), and each failed on a mutation that adds it; the sixth
checks that the scan reads every file.

The 25 catalogue descriptions and module 4's five titles
(`apps/core-api/scripts/seed-energy-track-course.ts`) said the same: "NIS2 and
the ENTSO-E Network Code on Cybersecurity", "NIS2 (in force 17 October 2024)",
"phased entry 2024-2027", "the NCCS Art. 24-29 significance index"; 26 lines
on the guard's patterns. They were rewritten in the five languages. The
modules' READMEs are their authors' notes, which no learner sees; their
descriptions, their "Articles cited" lines, the rows that anchored the
questions and the notes to translators were corrected the same way, and their
review blocks were left as they were.

The tabletop library's five significant and severe energy scenarios ended with
an "ENTSO-E NCCS notification" drafted or submitted, and three of them briefed
"the regulator"; the library's header spoke of a "NIS2 / DORA / ENTSO-E NCCS
regulatory triple-stack" (DORA governs financial entities), and its opinion
called energy DSOs "NIS2 Annex I Essential — strictest regime". The scenarios
now share the NCCS information with the CSIRT and the competent authority
within four hours where the DSO is an identified entity, count the 24 hours
from the awareness that the assessment of the alert establishes, and bring in
the competent authority's coordination where cross-border electricity flows
are affected (Article 39(2)); the seven opinions carry the library's new hash. The brief for the reviewers
(`docs/research/tabletop-sme-review/energy-dso/README.md`) was corrected too.

### What this correction does not cover

- The quizzes and the catalogue descriptions are database rows. The energy
  courses in production, English and French (five courses each), need
  reseeding (`marketing/training/CHANGELOG.md`, v1.35.0). The German, Spanish
  and Italian energy courses have never been seeded.
- The first module of the manufacturing track still calls EUR 7M a fine
  ceiling in its quiz. It waits for its own pass.
- The German, Spanish and Italian courses keep English words of the trade
  ("root cause", "cleanup", "deadline", "filing") and sentences translated word
  for word; a pass on their vocabulary against EUR-Lex follows.
- The abbreviations HIE and CIE remain in the English and German slides of
  modules 4 and 5, after the full names.
- No native reviewer has read the translations.

## Defect: the manufacturing track read IEC 62443 and the Seveso rules into the directive (fixed 2026-11-16)

<!-- meta: theme=incident,scoping,supply-chain,framework,sanctions; type=law-misread,wrong-citation,fabrication,deadline-model,scope-error,overclaim,i18n,needs-check; date=2026-11-16; surfaces=marketing,data,docs,test; guard=apps/web/test/training-follows-the-texts.test.ts,packages/regulatory-data/test/tabletop-scenarios.test.ts -->

The manufacturing track (`sector-manufacturing-*`: OT/IT segmentation, process
safety and cybersecurity, supply-chain compromise, the IEC 62443 mapping
cookbook, incident playbooks) was read on 2026-11-15 and 2026-11-16 line by
line, in its four languages (English, German, Spanish, Italian; it has no
French or Portuguese course), against the directive's language versions
(`docs/research/eur-lex/nis2-*.txt`), against Directive 2012/18/EU (Seveso
III) and against the public tables of contents of IEC 62443-3-3 and
IEC 62443-2-1:2024. Its 20 courses have never been seeded in production. The
manufacturing scenarios of the tabletop library
(`packages/regulatory-data/src/tabletop-scenarios/manufacturing.ts`), their
opinion and the brief for their reviewers were read on 2026-11-16: they
carried the same Seveso and "regulator" claims.

### The directive, as the English version words it

Source: `docs/research/eur-lex/nis2-en.txt`.

- Annex II, point 5, "Manufacturing", lists six subsectors: medical devices
  and in vitro diagnostic medical devices; computer, electronic and optical
  products; electrical equipment; machinery and equipment n.e.c.; motor
  vehicles, trailers and semi-trailers; other transport equipment.
  Manufacturing at large is not in the annex.
- Article 3(2): "For the purposes of this Directive, entities of a type
  referred to in Annex I or II which do not qualify as essential entities
  pursuant to paragraph 1 of this Article shall be considered to be important
  entities." Article 3(1), point (a), reserves the essential class by size to
  the entities of Annex I: an Annex II manufacturer is important, however
  large.
- Article 6, point (1)(b), a network and information system: "any device or
  group of interconnected or related devices, one or more of which, pursuant
  to a programme, carry out automatic processing of digital data". A PLC, a
  safety PLC, a drive or a remote I/O module is such a device.
- Article 6, point (6): "‘incident’ means an event compromising the
  availability, authenticity, integrity or confidentiality of stored,
  transmitted or processed data or of the services offered by, or accessible
  via, network and information systems". The definition asks for no attack,
  and a vulnerability is not an event of that kind. It does not say on whose
  systems the event occurs.
- Article 23(1): entities notify "any incident that has a significant impact
  on the provision of their services as referred to in paragraph 3
  (significant incident)". The test is the effect on the entity's services.
  Read with Article 6, point (6), the text does not settle whether an incident
  at a supplier that stops an entity's services is an incident the entity
  notifies.
- Article 21(1), second subparagraph: "Taking into account the
  state-of-the-art and, where applicable, relevant European and international
  standards, as well as the cost of implementation, the measures referred to
  in the first subparagraph shall ensure a level of security of network and
  information systems appropriate to the risks posed." The directive sets no
  security level and names no standard.
- Article 21(2), point (e): "security in network and information systems
  acquisition, development and maintenance, including vulnerability handling
  and disclosure"; point (g): "basic cyber hygiene practices and cybersecurity
  training"; point (i): "human resources security, access control policies and
  asset management".
- Article 23(3): "An incident shall be considered to be significant if: (a) it
  has caused or is capable of causing severe operational disruption of the
  services or financial loss for the entity concerned; (b) it has affected or
  is capable of affecting other natural or legal persons by causing
  considerable material or non-material damage."
- Article 25(1): "In order to promote the convergent implementation of Article
  21(1) and (2), Member States shall, without imposing or discriminating in
  favour of the use of a particular type of technology, encourage the use of
  European and international standards and technical specifications relevant
  to the security of network and information systems."
- Article 30(1): notifications "can be submitted to the CSIRTs or, where
  applicable, the competent authorities, on a voluntary basis, by: (a)
  essential and important entities with regard to incidents, cyber threats and
  near misses".
- Article 33(1): "When provided with evidence, indication or information that
  an important entity allegedly does not comply with this Directive, in
  particular Articles 21 and 23 thereof, Member States shall ensure that the
  competent authorities take action, where necessary, through ex post
  supervisory measures." Article 32 is the supervision of essential entities.
- Article 34(5): important entities "are subject, in accordance with
  paragraphs 2 and 3 of this Article, to administrative fines of a maximum of
  at least EUR 7 000 000 or of a maximum of at least 1,4 % of the total
  worldwide annual turnover in the preceding financial year of the undertaking
  to which the important entity belongs, whichever is higher".

### Directive 2012/18/EU (Seveso III), as the English version words it

Directive 2012/18/EU of the European Parliament and of the Council of 4 July
2012 on the control of major-accident hazards involving dangerous substances,
amending and subsequently repealing Council Directive 96/82/EC, OJ L 197,
24.7.2012, p. 1. Read on 2026-11-15 from EUR-Lex in the track's four languages
(`https://eur-lex.europa.eu/legal-content/<LANG>/TXT/HTML/?uri=CELEX:32012L0018`);
the text is not stored in this repository.

- Article 3, point (13): "‘major accident’ means an occurrence such as a major
  emission, fire, or explosion resulting from uncontrolled developments in the
  course of the operation of any establishment covered by this Directive, and
  leading to serious danger to human health or the environment, immediate or
  delayed, inside or outside the establishment, and involving one or more
  dangerous substances".
- Article 16: "Member States shall ensure that, as soon as practicable
  following a major accident, the operator shall be required, using the most
  appropriate means to: (a) inform the competent authority".
- Article 12(1): for all upper-tier establishments, "the operator draws up an
  internal emergency plan for the measures to be taken inside the
  establishment". Article 12(7): "Member States shall ensure that emergency
  plans are put into effect without delay by the operator and, if necessary,
  by the competent authority designated for this purpose when a major accident
  occurs, or when an uncontrolled event occurs which by its nature could
  reasonably be expected to lead to a major accident." Annex IV, point 1(e),
  has the internal plan hold the "Arrangements for providing early warning of
  the incident to the authority responsible for setting the external emergency
  plan in motion".
- The German version says „so bald wie möglich nach einem schweren Unfall“,
  the Spanish «tan pronto como sea posible después de un accidente grave», the
  Italian «non appena possibile dopo che si è verificato un incidente
  rilevante». The Italian definition of a major accident says «di grande
  entità»; the Italian course paraphrases it, because « entità » is the word
  its guard reads as a wrong word for a NIS2 entity.
- The operator's duty to inform of Article 16 starts after a major accident.
  Short of one, the directive's rule is Article 12(7): at an upper-tier
  establishment, the emergency plan is put into effect when an uncontrolled
  event could reasonably be expected to lead to a major accident. What a
  national Seveso law adds is a matter of that law, which the track does not
  state.

### IEC 62443, from the publishers' public tables of contents

The standards are sold, not public. Two public documents were read on
2026-11-15: the table of contents of ISA-62443-3-3
(`https://www.isa.org/getmedia/4379f3a1-2687-4a0a-9d0f-20d743233c1b/ISA-62443-3-3_TOC.pdf`)
and the preview of IEC 62443-2-1:2024
(`https://cdn.standards.iteh.ai/samples/102021/ead9074305be4142a9125ad52d59f546/IEC-62443-2-1-2024.pdf`).
Neither is stored in this repository.

- IEC 62443-3-3 has seven foundational requirements and 51 system
  requirements. SR 1.1 is "Human user identification and authentication",
  SR 1.7 "Strength of password-based authentication", SR 1.13 "Access via
  untrusted networks", SR 5.1 "Network segmentation", SR 5.2 "Zone boundary
  protection", SR 5.4 "Application partitioning", SR 6.1 "Audit log
  accessibility", SR 7.3 "Control system backup", SR 7.4 "Control system
  recovery and reconstitution".
- IEC 62443-2-1:2024: "This second edition cancels and replaces the first
  edition published in 2010. This edition constitutes a technical revision.
  This edition includes the following significant technical changes with
  respect to the previous edition: a) revised requirement structure into SP
  elements (SPEs), b) revised requirements to eliminate duplication of an
  information security management system (ISMS), and c) defined a maturity
  model for evaluating requirements." Its requirements carry the prefixes ORG,
  CM, NET, COMP, DATA, USER, EVENT and AVAIL (ORG 1.4 "Security awareness
  training", ORG 1.6 "Supply chain security", ORG 2.1 "Security risk
  mitigation", USER 1.9 "Multifactor authentication (MFA)", EVENT 1.8 "Incident
  handling and response").
- Needs a check against the standard itself: that multifactor authentication
  is a requirement enhancement of SR 1.1 allocated to the higher security
  levels rests on secondary sources. The courses say "at the higher security
  levels" and send the learner to the security-level table in their copy.
  That SR 6.1 sets no retention period is read from its title and from the
  same sources.



### What the track said, and what it says now

Old text is quoted from the English course as it stood at commit `1db3cb71`;
the other three languages said the same. The counts are the lines the guard's
rules matched in that text, per language (en / de / es / it).

| Defect | Old text | Lines | Now |
|---|---|---|---|
| Cyber hygiene and training cited as point (i) | "your <ComplianceCite article="21" paragraph="2" letter="i" /> hygiene-training evidence" | 9 / 8 / 9 / 9 | Point (g); point (i) is cited for the controller inventory (asset management) |
| IEC 62443 imposed | "IEC 62443 is not optional, even though NIS2 does not name it"; "the only published standard that operationalises this for industrial automation" | 3 / 3 / 2 / 3 | Article 25(1): standards encouraged, none imposed; the track takes its zones and conduits from IEC 62443 |
| National authorities said to refer to IEC 62443 | "BSI in Germany, ANSSI in France, ACN in Italy, and the EU Cybersecurity Act all reference it in manufacturing-sector guidance" | 5 / 5 / 5 / 5 | "Whether your national law or your authority's sector guidance refers to it is a matter of their texts: check them" |
| What a regulator or an inspector inspects | "the regulator's first inspection question after an incident"; "The patterns an inspector looks for in manufacturing audits" | 36 / 36 / 36 / 36 | What the module recommends; Article 33 where supervision is meant |
| 'The regulator' | "You still owe the regulator visibility" | 16 / 14 / 14 / 31 | The CSIRT or the competent authority (Article 23(1)) |
| What an audit expects | "twelve months is the audit floor most regulators apply" | 47 / 49 / 47 / 45 | "The directive sets no retention period. This module recommends twelve months" (Article 23(4)(d)) |
| Article 21(3) as 'inherited risk' | "Article 21(3): inherited risk is not transferred risk" | 11 / 10 / 11 / 11 | Article 21(2)(d) and 21(3) quoted whole; "a clause does not take the risk away" |
| SR 1.7 taken for multifactor authentication | "62443-3-3 SR 1.7 (multi-factor authentication for human users)" | 7 / 6 / 7 / 7 | SR 1.1 and its requirement enhancements; SR 1.7 is the strength of password-based authentication |
| Clause numbers of IEC 62443-2-1 | "62443-2-1 §4.3.4.6 (incident response)" | 8 / 8 / 8 / 8 | The requirements of the 2024 edition, by their titles (EVENT 1.8 and the like) |
| A security level tied to a class of entity | "Mittelstand Important entity baseline — the inspector's reference"; "Essential entities (Annex I energy / water / health / CIP)" | 12 / 11 / 11 / 10 | "The directive sets no security level" (Article 21(1)); SL-2 is the track's working target |
| A retention period lent to SR 6.1 | "audit logs forwarded to a centralised system and retained 12 months at SL-2" | within the lines above | "The twelve months of retention are this track's recommendation (Module 1), not a figure of the standard" |
| A Seveso report for a cyber event | "a cyber event with potential SIS impact may also trigger reporting under SEVESO Directive 2012/18/EU and national functional-safety incident reporting (in DE: §19 StöV / 12. BImSchV; in FR: ICPE; in IT: D.lgs. 105/2015)"; "notify SEVESO authority (in DE: Bezirksregierung; in FR: DREAL via ICPE; in IT: Ministero dell'Ambiente via D.lgs. 105/2015)" | 18 / 18 / 19 / 17 | Article 16: the operator informs the competent authority after a major accident, under the national law that transposes it; short of one, the emergency plan of Article 12(7); no national authority is named |
| A vendor's vulnerability notice as a significant incident | "OEM CVD on the safety PLC firmware: critical, exploitable, exploitation in the wild \| Capability \| **Yes** if your fleet is exposed" | 4 / 3 / 4 / 4 | No early warning for a vulnerability (Article 6(6)); patch or mitigate under Article 21(2)(e); the 24 hours run from the check that finds the plant's own controllers exploited |
| The 24 hours started at the alert | "**Yes — 24h clock starts at the alert**"; "At 09:00 — the moment of awareness" | 5 (English rule) | From the awareness of a significant incident (Article 23(4)(a)): 03:19 not 03:14, 10:40 not 10:05, 09:40 not 09:00 |
| The amounts as a ceiling | "missed filings cost fines (up to €7M or 1.4% of global turnover for Important entities)" | 3 / 3 / 3 / 3 | The maximum each Member State sets at no less than those amounts (Article 34(5)) |
| Product functions that do not exist | "Reglyze's evidence-pack template ships with these eleven rows pre-populated"; "the manufacturing track ships them as defaults" | 3 / 2 / 3 / 2 | "You can record these KPIs and their reviews in Reglyze's effectiveness register" |
| Generalisations no source carries | "most Mittelstand plants do not have it"; "the #1 cause of missed 24h filings" | 8 / 7 / 8 / 8 | Removed |
| The national CSIRT alone as addressee | "it does not specify reporting to a national CSIRT" | 1 / 1 / 1 / 1 | "to the CSIRT or the competent authority" |

Other corrections, outside those rules:

- Supervision of an important entity was cited to Article 32 ("**<ComplianceCite
  article="32" />** supervision + sanctions"); it is Article 33, and the fines
  are Article 34.
- "Manufacturing is in scope of NIS2 under Annex II" stood for manufacturing
  at large; the courses now name point 5 and its subsectors.
- "Reglyze's management-body track (5 modules)" named a module that does not
  exist.
- "The Triton (Trisis) family of attacks targets the SIS engineering toolchain
  — not the SIS itself": Triton was written for a safety controller. The same
  quiz explanation carried a raw `<ComplianceCite>` tag, which a quiz does not
  render.
- Word rules, per language: German „Uhr“ for the 24 hours on 22 lines,
  „Einheit“ on 2, „Linse“ on 1; Spanish « toma de conocimiento » on 22 lines,
  « contador » or « reloj » on 22; Italian « entità » on 30 lines, « orologio »
  on 24, « report finale » or « rapporto finale » on 15. The Spanish course
  quoted the directive in English on 10 lines, the Italian one on 11; the
  German course reworded points (c) and (e) between quotation marks.
- The Spanish course and its five READMEs compared the example plant to a
  real carmaker's plant, by name. They no longer name a company.
- The seeder's catalogue
  (`apps/core-api/scripts/seed-manufacturing-track-course.ts`) carried the
  same claims on 15 of its 20 description lines; the 20 descriptions are
  rewritten. The 20 module READMEs and the three manufacturing entries of
  `apps/web/src/data/training-legal-opinion.json` say what the courses say.

### The tabletop scenarios

`packages/regulatory-data/src/tabletop-scenarios/manufacturing.ts`, eight
scenarios. Old text is quoted from commit `1db3cb71`.

- Triton-class attack on a safety instrumented system: the reaction "is
  currently in safe range", and the scenario still ended with "SEVESO competent
  authority notified", after a step "SEVESO competent-authority notification
  (national OSH regulator + civil protection)". No major accident has occurred
  at that point. The scenario now states Article 16 and Article 12(7), has the
  team decide whether the changed logic is an uncontrolled event that could
  reasonably be expected to lead to a major accident, and has it record its
  Seveso position: "no major accident so far: the Article 16 notification is
  due if one follows".
- IT-side ransomware with OT spillover risk: "most regulators consider Annex
  II manufacturing ransomware significant when production is at risk". The
  scenario now applies the two limbs of Article 23(3). It mapped the open
  remote-desktop session to "21(2)(j) access control"; access control policies
  are point (i).
- Robot trajectory tampering: "functional-safety regulatory engagement (BG /
  BAuA / national OSH regulator)" and "national functional-safety law
  (BetrSichV / EN ISO 10218)" named bodies and texts nobody had read for this
  purpose, and called a standard a law. The scenario now has the team decide,
  with its safety officer, what the national occupational-safety law asks.
- Tier-2 supplier ransomware: "Article 23 significance for the manufacturer
  (likely yes — substantial impact on production + supply-chain incident" and
  a drafted early warning. The text does not settle that question (Article
  23(1) and Article 6, point (6), above), so the scenario no longer answers
  it. If the manufacturer's own systems or data are compromised, the team
  assesses significance under Article 23(3) and counts the 24 hours from that
  finding. If not, it assesses under Article 23(3) whether the parts shortage
  is capable of causing severe operational disruption of its services or
  financial loss, checks what the national law and the CSIRT's guidance say
  about an incident at a supplier, and records its decision with its reasons;
  a voluntary notification is open in any case (Article 30(1)). A first
  rewrite answered the question the other way ("only if" the manufacturer's
  own systems are compromised); the review of the pull request withdrew it
  before the merge.
- MES and ERP integration outage: "no — not cyber, not significant for NIS2
  purposes". An outage is an incident whether or not an attack caused it; the
  scenario now has the team record why this one stays below the thresholds of
  Article 23(3).
- The file's header and the opinion
  (`packages/regulatory-data/opinions/tabletop-opinion-manufacturing.json`)
  spoke of a "€7M / 1.4% fine ceiling"; the opinion listed metallurgy and
  chemicals under Annex II manufacturing (chemicals are point 3 of the annex,
  basic metals are not in it).

### What is left

- The allocation of multifactor authentication to security levels in
  IEC 62443-3-3 needs a check against the standard (see above).
- Needs a check: what national laws and CSIRT guidance say about an incident
  at a supplier that stops an entity's services. From memory, and not read
  for this record: the first NIS directive, Directive (EU) 2016/1148, had the
  operator notify a significant impact due to an incident affecting a
  third-party digital service provider (its Article 16(5)).
- The vocabulary pass of the German, Spanish and Italian courses against the
  directive's language versions is a separate change.

## Defect: the German, Spanish and Italian courses named the directive's notions with other words than their language version (fixed 2026-11-16)

<!-- meta: theme=statute,incident,supply-chain,governance; type=i18n,surface-inconsistency,status-error,lead; date=2026-11-16; surfaces=marketing,data,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

After the track-by-track readings of 2026-11-15 and 2026-11-16, the slides and
quizzes of every German, Spanish and Italian course were measured word by word
against the language versions of the directive
(`docs/research/eur-lex/nis2-de.txt`, `nis2-es.txt`, `nis2-it.txt`): ten
course folders in German, nine in Spanish and nine in Italian, the national
course of each language included. A translated course that names a notion with
another word than the Official Journal sends the learner to a text, a national
act or an authority's form where that word does not appear. The counts below
are occurrences in the slides and quizzes before the change, measured with the
patterns of the guard; "+n" is the number found in the catalogue titles and
descriptions.

### The words, by language version

German (`nis2-de.txt`):

| The courses said | Occurrences | The German version says | Provision |
|---|---|---|---|
| „Einheit“, „Einheiten“ for an entity | 65 | „Einrichtung“ (the text has 515 „Einrichtung(en)“ and no „Einheit“) | Article 6, point 38 |
| „erheblicher Vorfall“, „Signifikanter Vorfall“ | 8 | „erheblicher Sicherheitsvorfall“ | Article 23(3) |
| „grundlegende Cyber-Hygiene-Praktiken und Cybersicherheitsschulung“, given as the wording of point (g) | 7 | „grundlegende Verfahren im Bereich der Cyberhygiene und Schulungen im Bereich der Cybersicherheit“ | Article 21(2)(g) |
| „das Produktions-Estate“ ("the production estate", word for word) | 2 | no provision: now „die Produktionsumgebung“ | |

The German national course (`foundations-it-grundschutz`) said „Einheit“ once;
the BSIG also says „Einrichtung“.

Spanish (`nis2-es.txt`):

| The courses said | Occurrences | The Spanish version says | Provision |
|---|---|---|---|
| « higiene cibernética » (« higiene cyber » in the catalogue) | 22 (+2) | « ciberhigiene » | Article 21(2)(g) |
| « autenticación multifactor » | 10 | « autenticación multifactorial » | Article 21(2)(j) |
| « continuidad del negocio », « continuidad de negocio » | 5 (+1) | « continuidad de las actividades » | Article 21(2)(c) |
| « formación de ciberseguridad », inside the wording of point (g) | 6 | « las prácticas básicas de ciberhigiene y formación en ciberseguridad » | Article 21(2)(g) |
| « toma de conocimiento » | 0 (+1) | « desde que se haya tenido constancia del incidente significativo » | Article 23(4)(a) |
| "awareness del órgano de dirección si es material" | 2 | no provision: an English word, now « información al órgano de dirección si es relevante » | |
| « el patrimonio de producción » ("the production estate", word for word) | 2 | no provision: now « el entorno de producción » | |

Italian (`nis2-it.txt`):

| The courses said | Occurrences | The Italian version says | Provision |
|---|---|---|---|
| « entità » for an entity | 248 (+5) | « soggetto » | Article 6, point 38 |
| « catena di fornitura » | 88 (+5) | « catena di approvvigionamento » | Article 21(2)(d) |
| point (d) named « supply chain » | 5 | « sicurezza della catena di approvvigionamento » | Article 21(2)(d) |
| « igiene cyber », « cyber-igiene » | 21 (+2) | « igiene informatica » | Article 21(2)(g) |
| « formazione di cybersecurity », inside the wording of point (g) | 7 | « pratiche di igiene informatica di base e formazione in materia di cibersicurezza » | Article 21(2)(g) |
| « trasposizione », « trasporre », « trasposta » | 13 | « Recepimento » (title of Article 41); the courses now write « recepimento », « recepire » | Article 41 |
| « presa di conoscenza » | 9 (+1) | « da quando sono venuti a conoscenza dell'incidente significativo » | Article 23(4)(a) |
| "awareness del consiglio se materiale" | 1 | no provision: an English word, now « informazione all'organo di gestione se rilevante » | |
| « sockel » (the German word, left by a translation) | 7 | no provision: now « una base comune » | |
| « l'estate di produzione » ("the production estate", word for word; « estate » is the Italian for summer) | 2 | no provision: now « l'ambiente di produzione » | |

Article 6, point 38, in the three versions: „Einrichtung“ eine natürliche
Person oder nach dem an ihrem Sitz geltenden nationalen Recht geschaffene und
anerkannte juristische Person; «entidad»: toda persona física o jurídica
constituida y reconocida como tal con arreglo al Derecho nacional de su lugar
de establecimiento; «soggetto»: una persona fisica o giuridica, costituita e
riconosciuta come tale conformemente al diritto nazionale applicabile nel suo
luogo di stabilimento. The Italian version writes « soggetto » or « soggetti »
466 times and « entità » five times (recital 4, a recital on ENISA's registry
and Article 3(4) among them), never as the defined term. The Italian decree,
D.Lgs. 138/2024, says « soggetto » too.

Recital 31 of Implementing Regulation (EU) 2024/2690, Italian version
(`docs/research/eur-lex/implementing-regulation-2024-2690-it.txt`, read on
EUR-Lex on 2026-11-16): « I termini per la notifica decorrono dal momento in cui
il soggetto viene a conoscenza di tali incidenti significativi. […] Il
soggetto pertinente è quindi da ritenersi «a conoscenza» dell'incidente
significativo se, dopo tale valutazione iniziale, è ragionevolmente certo che
si sia verificato un incidente significativo. » The Italian incident modules
now give the recital in these words.

One sentence was wrong in Italian only. The Management Body track's first
module defined the directive as « trasposta in tutti gli Stati membri »
(transposed in all Member States), where the five other languages say "across"
or "in" the Member States. France and Spain have a draft only (see the
sections on France and Spain in this directory). It now reads « recepita negli
Stati membri ».

### What stays, and why

- « entità finanziarie »: the Italian version of Regulation (EU) 2022/2554
  (DORA), read on EUR-Lex on 2026-11-16, says « entità finanziarie » 462 times
  and never « soggetti finanziari ». The four sentences of the Italian
  Foundations course that speak of DORA keep it.
- « entità giuridica », for the company of a group that is established in the
  Union, became « persona giuridica », the words of Article 6, point 38.
- „Einheit“ in Belgium's German CyFun course: a requirement is the unit that
  the CCB's self-assessment tool scores. It is not an entity.
- « organo di amministrazione »: the decree's term (D.Lgs. 138/2024, art. 23,
  c. 2, « Gli organi di amministrazione e gli organi direttivi »); the
  directive's Italian version says « organi di gestione ». Both stand.
- « supervisione », for the management body's duty: the texts have only a verb
  for it, « sovraintendano alla sua attuazione » in Article 20(1) and
  « sovrintendono all'implementazione degli obblighi » in the decree (D.Lgs.
  138/2024, art. 23, c. 1, lett. b)). The Italian version uses the noun three
  times, in recitals, for the tasks of the authorities, and no course gives it
  as the article's word. « Vigilanza », the heading of Chapter VII, is the task
  of the authorities and would have named the wrong actor.
- « presa di conoscenza » is rewritten with the directive's verb, and no rule
  refuses it. Neither the directive nor the decree has the phrase: both have
  only the verb (« venuti a conoscenza »), which it paraphrases without
  changing the notion. The Italian national course keeps it, outside
  quotation marks.
- Words of the trade are left: « cybersecurity » beside « cibersicurezza »,
  "awareness" for staff training in German and Italian (Spanish says
  « concienciación »), « supply-chain » as an adjective, „Cyber-Hygiene“ with a
  hyphen outside quotations, and the short forms („Vorfall“, « MFA »).
- Spanish « tener conocimiento » in the energy track renders Article 38(3) of
  Commission Delegated Regulation (EU) 2024/1366, another text.

### The guard

`apps/web/test/training-follows-the-texts.test.ts` holds 21 word rules (four
German, seven Spanish, ten Italian), each read over the slides and quizzes of
every course of the language, national course included, and over the catalogue
titles and descriptions of the language. Before this change, the word rules of
the guard read one track each.

### What is left

- The 24 hours called a clock („24-Stunden-Uhr“, « reloj de 24h », « l'orologio
  24 h »): a figure of speech that the English courses share. The energy and
  manufacturing tracks no longer use it in French and Italian; the IT, water,
  Foundations and Management Body tracks still do. Not harmonised here.
- The French and Portuguese courses were not part of this reading. One
  Portuguese catalogue description says « higiene cyber ».
- The module notes (README) of the three languages carry the same corrections,
  and one Italian note keeps « presa di conoscenza della NIS2 » in its general
  sense of getting to know the directive.
- Lead: the same words outside the courses have not been measured against the
  language versions. A separate reading.



## Defect: the Foundations modules and the public primer told boards what an auditor reads first, called two duties non-delegable and drew the two tiers by annex (fixed 2026-11-16)

<!-- meta: theme=scoping,governance,supply-chain,framework,statute; type=scope-error,fabrication,overclaim,law-misread,surface-inconsistency; date=2026-11-16; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The four Foundations modules (`foundations-*`: what NIS2 is, Article 20,
Article 21, incident reporting) and the public ten-minute primer
(`lead-magnet-*`) are the courses every learner starts with, and the primer is
served without an account. Module 4 had been read on 2026-11-15 (« Defect: the
incident modules started the 24 hours at any employee's awareness [...] »).
Modules 1 to 3 and the primer had not been read against the texts since they
were written. They were read on 2026-11-16, line by line, in their six
languages (English, French, German, Spanish, Italian, Portuguese), against the
language versions of the directive (`docs/research/eur-lex/nis2-*.txt`).

The texts, as the English version words them:

- Article 2(1): the directive "applies to public or private entities of a type
  referred to in Annex I or II which qualify as medium-sized enterprises [...]
  or exceed the ceilings for medium-sized enterprises [...], and which provide
  their services or carry out their activities within the Union".
- Article 3(1)(a): essential entities are "entities of a type referred to in
  Annex I which exceed the ceilings for medium-sized enterprises", with the
  cases of points (b) to (g). Article 3(2): entities of Annex I or II "which
  do not qualify as essential entities pursuant to paragraph 1 [...] shall be
  considered to be important entities".
- Article 20(1): the management bodies "approve the cybersecurity
  risk-management measures taken by those entities in order to comply with
  Article 21, oversee its implementation and can be held liable for
  infringements by the entities of that Article". The directive does not
  define the management body.
- Article 20(2): the members of the management bodies "are required to follow
  training", and Member States "shall encourage essential and important
  entities to offer similar training to their employees on a regular basis, in
  order that they gain sufficient knowledge and skills to enable them to
  identify risks and assess cybersecurity risk-management practices and their
  impact on the services provided by the entity".
- Article 32(2): the competent authority may subject an essential entity to,
  among other measures, "(e) requests for information necessary to assess the
  cybersecurity risk-management measures adopted by the entity concerned,
  including documented cybersecurity policies" and "(g) requests for evidence
  of implementation of cybersecurity policies, such as the results of security
  audits carried out by a qualified auditor and the respective underlying
  evidence". Article 33(2)(d) and (f) give the same two powers for important
  entities. No provision names a document that is requested first.
- Article 33(1): "When provided with evidence, indication or information that
  an important entity allegedly does not comply with this Directive, [...] the
  competent authorities take action, where necessary, through ex post
  supervisory measures". Recital 122: "essential entities should be subject to
  a comprehensive ex ante and ex post supervisory regime, while important
  entities should be subject to a light, ex post only, supervisory regime".
- Article 4(1): where sector-specific Union legal acts require measures or
  notifications at least equivalent in effect, "the relevant provisions of
  this Directive [...] shall not apply to such entities". Recital 28:
  Regulation (EU) 2022/2554 (DORA) "should be considered to be a
  sector-specific Union legal act in relation to this Directive with regard to
  financial entities".
- Article 42: "In Regulation (EU) No 910/2014, Article 19 is deleted with
  effect from 18 October 2024". Article 44: "Directive (EU) 2016/1148 is
  repealed with effect from 18 October 2024".
- Article 21(1), second subparagraph: the measures are set "Taking into
  account the state-of-the-art and, where applicable, relevant European and
  international standards". Article 25(1): Member States "encourage the use of
  European and international standards and technical specifications". No
  provision makes a certificate a proof of compliance.
- Article 21(2)(d) and 21(3): "supply chain security", and the entity takes
  into account "the overall quality of products and cybersecurity practices of
  their suppliers and service providers".

A source read for the counts: the Commission's impact assessment of the
proposal, SWD(2020) 345 final of 16 December 2020 (CELEX 52020SC0345). It says
that "In option 3, approx. 110,000 entities (i.e. medium and large) would be
covered under the NIS scope", and that the number of operators of essential
services stood at "15,519 based on the Member States' notifications until the
beginning of October 2020". The first figure is an estimate made in 2020 for
the preferred option of the proposal, not a count under the adopted text. The
second is mostly one Member State's: footnote 54 of the same document says
that "Overall, Member States have reported 15,676 identified OESs to the
Commission, 10,897 of which were identified by Finland". The courses give the
NIS1 count with that fact, so that the two figures are not read as the growth
in every country.

### What the modules said, and what they say now

The counts are lines of the slides and quizzes of the six languages before the
change, measured with the patterns of the guard.

| The modules said | Lines | The text | Now |
|---|---|---|---|
| "What an auditor looks for", "This is what an auditor inspects first", "the workforce layer auditors ask about first", "the three artefacts a regulator asks for under (e)", "the baseline policies [...] the auditor reads first", "MOST likely to be asked for first" | 108 naming an audit or an auditor, 102 "the regulator", 27 a "first", 30 an inspection | Article 32(2)(e) and (g), Article 33(2)(d) and (f): what the authority may request; no order, no first document | "The evidence to keep": the two powers, then "The directive lists no document and sets no order. This course recommends keeping five" |
| "Two non-delegable duties" | 17 | Article 20(1) | "Two duties of the management body itself"; the IT team, the CISO or a consultant can prepare the measures, approving and overseeing them stays with the body |
| "The training must be **regular** [...] It must be **documented**", "**proportionate** to the role" | 12 | Article 20(2): "on a regular basis" is said of the training offered to employees; no frequency, no format for the management body | The aim of the training in the article's words, then "this course recommends an annual refresher" and a dated record |
| "| Annex | I | II |" as the two tiers; "Most SMEs land in **Important**" | 6 | Article 3(1)(a), 3(2) | A "Who" row: Annex I entities above the ceilings for medium-sized enterprises and the cases of Article 3(1); every other entity in scope, "medium-sized Annex I entities included" |
| "**Proactive** [...] authority can audit you without cause", "**Reactive** [...] authority intervenes after an incident or complaint" | 24 | Recital 122, Article 32(2), Article 33(1) | "Ex ante and ex post" and "Ex post: when the authority has evidence, an indication or information that the entity may not comply" |
| "From ~10 000 to **~ 100 000+**", "tens of thousands of EU companies" | 18 | SWD(2020) 345 | "15 519 operators of essential services identified by the Member States under NIS1 (October 2020), most of them by a single Member State" and "about 110 000 entities in the Commission's 2020 estimate" |
| "It applies to your **legal entity established in the EU**" | 12 (one line in Foundations 1 and one in the primer, per language) | Article 2(1), Article 26 | "entities that provide their services or carry out their activities within the Union"; the representative of Article 26(3) in Foundations 1 |
| "DORA [...] is the *lex specialis*"; "NIS2 still applies to trust service providers, with overlap on incident reporting"; "the EU's 2024-2026 cyber stack" | 12 for the first | Article 4(1) and recital 28; Article 42 | DORA as "the sector-specific act for financial entities"; eIDAS with Article 42; the Cyber Resilience Act by its number |
| "The biggest cultural change in NIS2", "the single most common procedural trap", "the most common failure modes", "the worst possible move"; "Three layers of pain. The third is the one that actually kills the business" | 23 and 12 | no source | Removed; the primer names "Three costs" and where each comes from |
| A "Coverage" column ("70–85 %", "70–75 %") and "roughly 70–80 % of Article 21(2)" for an ISO 27001:2022 certificate | 6 | Article 21(1), Article 25(1) | Three columns; the sentence says that entities take standards into account and that a certificate is not, in the directive, a proof of compliance |
| "the way ANSSI, BSI, ACN, and ENISA read (g)", "Most national regulators (ANSSI, BSI, ACN) cite 48–72h critical / 7d high / 30d medium" | 24 | none read at source | Recitals 49 and 89 for the practices of point (g); the deadlines are "this course recommends" |
| "Article 21(2)(d) coverage out of the box"; "no one in Europe can issue" a NIS2 training certification | 6 and 6 | Article 21(2)(d); Article 20(2) | A register of suppliers, their criticality and their answers; "The directive provides for no certification of this training" |

Three smaller points. Foundations 3 gave "A 30-person Portuguese water
utility" as its example of a small entity in scope: thirty staff is below the
size threshold of Article 2(1), and the example is now a 60-person utility.
Foundations 1 said that "Germany's three-month registration window is the
single most common procedural trap": it now gives the rule, "within three
months of coming into scope (§ 33 Abs. 1 BSIG)" (see germany.md). The primer's
comparison table summed up NIS1 as "Vague" and "National discretion": it now
paraphrases, without quotation marks, what Directive (EU) 2016/1148 provided
(operators of essential services identified by each Member State, a
notification without undue delay); that directive was not read at source for
this record.

### The words of each language version

Rewriting a sentence, the modules took the words of their version:
"within the Union" and « au sein de l'Union » (Article 2(1)); „Schwellenwerte
für mittlere Unternehmen“, „nachträgliche Aufsichtsmaßnahmen“, „Nachweise,
Hinweise oder Informationen“ (Articles 3(1) and 33(1)); « a priori y a
posteriori » (recital 122 in Spanish, where the other versions keep ex ante
and ex post), « respondan por el incumplimiento » (Article 20(1));
« massimali per le medie imprese », « sovraintendano » (Articles 3(1) and
20(1)); « setores de importância crítica » (the title of Annex I in
Portuguese), « cadeia de abastecimento » (Article 21(2)(d)). The sector lists
of Foundations 1 and of the primer count eleven sectors in Annex I and seven
in Annex II, with the labels of each version.

### The guard

`apps/web/test/training-follows-the-texts.test.ts` holds the slides and
quizzes of the four modules and of the primer, in six languages, to seventeen
rules; refuses a reading lent to two national authorities or more in modules 1
to 3 and the primer; holds the READMEs and the catalogue descriptions to five
of the rules; and requires, in each language, the citations of Article 3(1)
and 3(2), the figures of SWD(2020) 345, and the aim of Article 20(2) word for
word as it stands in `docs/research/eur-lex/nis2-<l>.txt`. With the previous
text of the files, every one of these tests fails.

### What is left

- `foundations-nl` and `foundations-sl`, the same four modules in Dutch and
  Slovenian, were not read here.
- ~~The Management Body track (four modules, six languages) carries the same
  kind of sentence and is the next reading.~~ **Read on 2026-11-16:** see the
  next section.
- The primer calls the public scope checker the "Scoping Assistant" and gives
  it "two minutes". The product's pages name it otherwise and say two minutes
  too; the name was left.
- The French and Portuguese courses have not been measured word by word
  against their language versions (the Portuguese ones still say « cadeia de
  fornecimento » and « higiene cibernética » outside the primer; the French
  ones « hygiène cyber »).
- ~~Lead: Directive (EU) 2016/1148 is not in `docs/research/eur-lex/`. If a
  page or a course is to quote NIS1, fetch it first.~~ **Closed on
  2026-11-16:** the six language versions the courses are written in are on
  file as `docs/research/eur-lex/nis1-<l>.txt`, and what the courses say of
  the 2016 directive was read in them (next section).



## Defect: the Management Body track told boards what "the regulator inspects first", listed DORA among the certifications, and with Foundations 4 promised a "legal protection" to the entity that notifies in time (fixed 2026-11-16)

<!-- meta: theme=governance,incident,scoping,supply-chain,sanctions,statute; type=fabrication,overclaim,law-misread,scope-error,surface-inconsistency,i18n,reference; date=2026-11-16; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The Management Body track (`management-body-*`: orientation, Article 20,
Article 21, Article 23) is the course a board follows for the training of
Article 20(2). The previous section named it as the next reading. It was read
on 2026-11-16, line by line, in its six languages (English, French, German,
Spanish, Italian, Portuguese), against the language versions of the directive
(`docs/research/eur-lex/nis2-*.txt`). Its four modules retold the Foundations
modules for a board and carried the claims removed from them the same day.
Reading module 4 showed one more, which Foundations 4 carried too.

The provisions quoted in the previous section (Articles 2(1), 3, 20, 21(1),
21(3), 25, 32(2), 33 and recital 122, Article 4 and recital 28) are not
repeated here. Those read in addition, as the English version words them:

- Article 23(1), fourth subparagraph: "The mere act of notification shall not
  subject the notifying entity to increased liability." That is the whole of
  it. The sentence attaches nothing to the time of the notification and
  promises no protection against the consequences of the incident itself.
- Article 32(7)(a): when they take an enforcement measure, the competent
  authorities take due account of "the seriousness of the infringement and
  the importance of the provisions breached, the following, inter alia,
  constituting serious infringement in any event: (i) repeated violations;
  (ii) a failure to notify or remedy significant incidents".
- Article 32(5): where an essential entity has not acted "within the deadline
  set", the competent authorities have the power to "(a) suspend temporarily,
  or request a certification or authorisation body, or a court or tribunal,
  in accordance with national law, to suspend temporarily a certification or
  authorisation" and to "(b) request that the relevant bodies, courts or
  tribunals, in accordance with national law, prohibit temporarily any
  natural person who is responsible for discharging managerial
  responsibilities at chief executive officer or legal representative level
  in the essential entity from exercising managerial functions in that
  entity".
- Article 21(1), first subparagraph: entities "take appropriate and
  proportionate technical, operational and organisational measures to manage
  the risks posed to the security of network and information systems".
- Article 21(3): entities "take into account the vulnerabilities specific to
  each direct supplier and service provider and the overall quality of
  products and cybersecurity practices of their suppliers and service
  providers, including their secure development procedures".
- Article 32(6): "Member States shall ensure that any natural person
  responsible for or acting as a legal representative of an essential entity
  on the basis of the power to represent it, the authority to take decisions
  on its behalf or the authority to exercise control of it has the power to
  ensure its compliance with this Directive. Member States shall ensure that
  it is possible to hold such natural persons liable for breach of their
  duties to ensure compliance with this Directive." Article 33(5): "Article
  32(6), (7) and (8) shall apply mutatis mutandis to the supervisory and
  enforcement measures provided for in this Article for important entities."

### What the modules said, and what they say now

The counts are lines of the slides and quizzes of the track in its six
languages before the change (7 356 lines read), measured with the patterns of
the guard. A line can count under several patterns.

| The modules said | Lines | The text | Now |
|---|---|---|---|
| "the evidence trail the regulator inspects first", "Which artefact is the FIRST thing they will ask for?", "The five evidence artefacts an auditor looks for", "This is the first thing an auditor inspects", "Proportionality the way a regulator reads it" | 141 "the regulator", 60 an audit or an auditor, 60 a "first", 70 an inspection | Article 32(2)(e) and (g), Article 33(2)(d) and (f): what the authority may request; no order, no first document | "The evidence to keep": the two powers, then "The directive lists no document and sets no order. This course recommends keeping five records" |
| "It places direct, non-delegable duties on the management body", "**Two non-delegable duties.**", an approval that "**cannot be transferred** to the CISO, the IT team, or an external consultant" | 42 | Article 20(1) | "Two duties of the management body itself"; the CISO, the IT team or a consultant can prepare the work, approving and overseeing it stays with the body |
| A "legal test" of who sits in the body: "identify the people who can be sued personally, fined personally, or barred from holding management roles" | (one slide per language) | The directive does not define the management body | National law and the entity's statutes name it (§ 2 Nr. 13 BSIG, art. 23 of D.lgs. 138/2024); Article 32(5) gives the persons a ban can reach |
| "**Regular** — once is not enough", "**Documented**"; reports "quarterly minimum for an SME, monthly for higher-risk entities" | (same slide) | Article 20(2): "on a regular basis" is said of the training offered to employees; no frequency for the body, no reporting frequency | The aim of the training in the article's words; the refresher, the record and the reporting rhythm are "this course recommends" |
| "| Annex | I | II |" as the two tiers; "Most SMEs land in **Important**"; "**Proactive**" and "**Reactive**" supervision | 6 and 18 | Article 3(1)(a), 3(2); recital 122, Article 33(1) | The three rows of Foundations 1 (« who », « examples », « supervision »), word for word in each language |
| "It applies to your **EU legal entity**"; with 18 sectors "the chance you are now in scope quintupled"; authorities can "ban directors temporarily — administratively, without a criminal trial" | (module 1) | Article 2(1); Article 32(5) | "entities that provide their services or carry out their activities within the Union"; "From 7 to 18"; the powers of Article 32(5) as the article gives them |
| "Does ISO 27001:2022 reduce your Article 20 exposure?", a certificate that "clears roughly 70-80% of Article 21(2) on the technical-controls side" | 12 with a percentage | Article 21(1), Article 25(1); Article 32(2)(g) | "What an ISO 27001:2022 certificate is worth under NIS2": entities take standards into account, Member States encourage them, and the authority can request "the results of security audits carried out by a qualified auditor" |
| "Sectoral certifications (DORA for financial services, IEC 62443 for OT)" | 18 | Article 4(1), recital 28: Regulation (EU) 2022/2554 is a sector-specific Union legal act | "DORA is not a certification: it is the regulation that applies to financial entities in place of the matching provisions of NIS2 (Article 4)" |
| "**You inherit risk you did not create.**", "you may carry the regulatory consequence — even if the supplier is not in scope"; a "30-person SME" as the small entity | (module 3) | Article 21(2)(d) and 21(3); Article 2(1) | "A supplier's failure is your own risk" and "The measure is the entity's"; a 60-person SME |
| "Recognise the **legal protection** the directive provides", "The directive protects the timely filer; it punishes the silent one" (module 4 and Foundations 4, whose slide was titled "Legal protection: a declaration, not an admission") | 24 in the track, 18 in Foundations 4 | Article 23(1), fourth subparagraph; Article 32(7)(a)(ii) | "The mere act of notification does not subject the entity to increased liability (Article 23(1)); a failure to notify a significant incident counts as serious in any event (Article 32(7))", in the words of each version |

Smaller points of module 4. A refusal to file was "the worst possible move":
the sentence now says that it "protects no one". The board was told of "calls
with ANSSI, BSI, ACN, CNCS leadership": the line now speaks of who talks to
"the CSIRT or the competent authority". One quiz explanation said that "the
chair authorising the filing is itself Article 20(1) evidence"; Article 20(1)
is about the measures of Article 21, and the sentence now gives what the
module recommends. The French and Portuguese headings ranked the failure
modes (« les plus fréquents », « mais frequentes ») where the English one
said "Common": the six read "Three board-level failure modes".

The catalogue descriptions of the track (`seed-management-body-course.ts`, 24
of them) and the quiz maps of its READMEs repeated "the two non-delegable
duties", "the five evidence artefacts a regulator inspects first", "the legal
protection of timely filings", "when ISO 27001 / DORA / sectoral
certifications reduce Article 20 exposure" and "the personal exposure
individual directors carry under Article 20" (Article 20(1) lets the
management body be held liable, and leaves the how to national law). They
were rewritten with the modules.

### Two rules given narrower than the texts (review of the pull request)

The session that reviews the seeders read the change before it was merged and
pointed at two sentences. Both were checked in the texts and corrected in the
same change.

**Article 32(6).** Module 4 said: "In an Essential entity, those who represent
or control it must be able to ensure its compliance, and can be held liable
when they fail to", and its quiz that Member States "must make possible in
Essential entities (Article 32(6))" (12 lines citing Article 32(6) alone).
Article 33(5), quoted above, applies it to important entities. The slide now
reads "In an essential entity, and likewise in an important one", and the
slide and the quiz cite both articles. The ban of Article 32(5) is not among
the paragraphs that Article 33(5) carries over: it stays, in the directive,
a matter of essential entities.

**Italy.** Foundations 2 and modules 1 and 2 cited art. 38 c. 6 of D.lgs.
138/2024 for "an accessory incapacity to hold management functions", and went
on, in the next point, with the directive's ban, "For **Essential entities
only**". The decree (`docs/research/eur-lex/it-dlgs-138-2024.txt`): « Qualora
il soggetto non adempia nei termini stabiliti dalla diffida di cui
all'articolo 37, commi 6 e 7, l'Autorità nazionale competente NIS può
disporre nei confronti delle persone fisiche di cui al comma 5 del presente
articolo, ivi inclusi gli organi di amministrazione e gli organi direttivi
di cui all'articolo 23 dei soggetti essenziali e dei soggetti importanti,
nonché di quelle che svolgono funzioni dirigenziali a livello di
amministratore delegato o rappresentante legale di un soggetto essenziale o
importante, l'applicazione della sanzione amministrativa accessoria della
incapacità a svolgere funzioni dirigenziali all'interno del medesimo
soggetto. » Two differences from the directive: the authority orders the
incapacity itself, where Article 32(5)(b) has it "request that the relevant
bodies, courts or tribunals" do so, and important entities are within its
reach. An Italian important entity that read "Essential entities only" on the
slide read the contrary of its own law. The sentence on Italy now says that
the incapacity is one "which the authority (ACN) can order itself, in
important entities as in essential ones", in the six languages, and the
recap of module 1 gives the ban as "Essential only under the directive".

### The first NIS directive, read at source

The previous section left a lead: Directive (EU) 2016/1148 was not on file,
and the courses paraphrased it. Its six language versions were fetched from
EUR-Lex on 2026-11-16 (CELEX 32016L1148,
`https://eur-lex.europa.eu/legal-content/<LANG>/TXT/HTML/?uri=CELEX:32016L1148`)
and are on file as `docs/research/eur-lex/nis1-{en,fr,de,es,it,pt}.txt`. What
the courses say of it:

- "NIS1 asked for a notification 'without undue delay'" (module 1; the primer
  gives the same words). Article 14(3): "Member States shall ensure that
  operators of essential services notify, without undue delay, the competent
  authority or the CSIRT of incidents having a significant impact on the
  continuity of the essential services they provide." The other versions:
  « sans retard injustifié », „unverzüglich“, « sin dilación indebida »,
  « senza indebito ritardo », « sem demora injustificada ».
- "operators of essential services identified by the Member States"
  (Foundations 1, the primer). Article 5(1): "By 9 November 2018, for each
  sector and subsector referred to in Annex II, Member States shall identify
  the operators of essential services with an establishment on their
  territory."
- "From 7 to 18" sectors (module 1). Annex II of the 2016 directive numbers
  seven: Energy, Transport, Banking, Financial market infrastructures, Health
  sector, Drinking water supply and distribution, Digital Infrastructure.
  Its Annex III adds three types of digital services, which are not sectors.
- "NIS1 had no provision on" the management body (module 1). The words that
  Article 20 of the 2022 directive uses for it are absent from the 2016 text
  in English, French, Spanish and Portuguese. The German and Italian versions
  have them twice and once, in Annex II, for the managing bodies of airports
  and ports („Flughafenleitungsorgane“, „Leitungsorgane von Häfen“, « organi
  di gestione dei porti »): a type of entity, not a provision on governance.

### The guard

`apps/web/test/training-follows-the-texts.test.ts` holds the slides and
quizzes of the four modules, in six languages, to the nineteen rules of the
Foundations family and to three more (Article 21(3) as an "inherited risk", a
standard presented as imposed, DORA among the certifications). Two rules are
widened for the track: a question id may keep `not-delegable`, and a line may
name an audit when it cites Article 32 or 33, or when the audit is the one a
contract gives the entity over its supplier. A new rule refuses the promised
protection in every incident module and in the two families, and another
refuses Article 32(6) cited without Article 33(5). The READMEs and
the 24 catalogue descriptions are held to seven rules. Per language, the tests
require the three tier rows of module 1 to equal those of Foundations 1, and
find in the directive files the aim of Article 20(2) (module 2), the passage
of Article 32(2)(g) (module 3), the sentence of Article 23(1) (the two
incident modules and their quizzes), and in the files of the 2016 directive
what module 1 and the primer say of it; every line that cites art. 38 c. 6
of the Italian decree must say that the incapacity reaches important
entities, and the two passages of the decree are found in its file. With the
previous text of the files, 47 of the 432 tests fail.

A measurement made for this record is worth keeping as a method. The files of
a track are aligned line by line across its six languages, so a sentence that
a pattern catches in one language and misses in another shows at once. On the
old text of the track, "the regulator" caught 24 lines in English and none in
Spanish, where the courses had said « la autoridad »; "first" caught 20 lines
out of 60, because `\w` knows no accented letter and stopped at « examinées »,
« chiederà » and « pedirá »; "non-delegable" missed the Italian and Portuguese
plurals. Seven patterns were widened. A rule written from the English
sentence guards the English course.

### What is left

- ~~The native Italian course (`foundations-misure-acn`, module 2) teaches, on a
  slide and in its question 5, that an interdiction can reach the executives
  of essential entities « nei casi gravi e reiterati » and not those of
  important ones. Art. 38 c. 6, quoted above, makes the incapacity follow a
  warning that was not complied with in time, and applies it to both. It is
  the next correction; the course is published, so its quiz needs a reseed.~~
  **Corrected on 2026-11-16:** italy.md, « Defect: the native Italian course
  reserved the incapacity to hold management functions to essential entities
  [...] ». Module 1 of that course carried the same error and two others.
- The Italian courses name the management body « organo di amministrazione »
  201 times, the word of art. 23 of D.lgs. 138/2024 (see italy.md), and
  « organo di gestione » 44 times, the word of the directive's Italian
  version. The energy and manufacturing tracks use only the directive's
  word. The choice was left.
- `foundations-nl` and `foundations-sl` were not read.
- The French and Portuguese courses have not been measured word by word
  against their language versions.
- The other tracks were read before the per-language measurement existed. It
  can be run on each of them against the commit that preceded its reading.



## Defect: the French and Portuguese native courses gave examples of the two tiers by sector, and the French one a « proactive » and « réactive » supervision (fixed 2026-11-16)

<!-- meta: theme=scoping,sanctions; type=overclaim,scope-error,surface-inconsistency; date=2026-11-16; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

The native courses each have a slide that draws the two tiers. The Italian one
was corrected in italy.md and the Polish one in poland.md, each on its act.
Two more are recorded here because their source is the directive.

**The French course** (`marketing/training/foundations-recyf`, module 1).
France has promulgated no transposition act, so the course can only give the
directive on this point. It said « Surveillance \| **Proactive** — l'autorité
peut auditer sans motif préalable \| **Réactive** — l'autorité intervient
après un incident ou un signalement », gave « Hôpitaux, réseaux d'énergie,
banques » as essential and « Prestataires de services managés » as important,
and « La plupart des PME relèvent des **entités importantes** ». The French
version of the directive: recital 122, « un régime de supervision à part
entière, ex ante et ex post » and « un régime de supervision léger,
uniquement ex post »; Article 33(1), « Au vu d'éléments de preuve,
d'indications ou d'informations selon lesquels une entité importante ne
respecterait pas la présente directive ». A tier depends on the annex and on
the size (Article 3(1)(a), 3(2)), not on the sector alone: every example now
gives a size, and the sentence reads « Une entreprise de taille moyenne est
une entité **importante**, sauf si l'un des cas de l'article 3, paragraphe 1,
points b) à g), de la directive s'applique ». The rows are those of the
French Foundations 1.

**The Portuguese course** (`marketing/training/foundations-qnrcs`, module 1).
Its table was already sourced on the RJC (art. 6.º, 54.º and 55.º). Only its
examples went by sector, « Energia, água, transportes, saúde, banca » against
« MSP, fabrico de produtos críticos, postais, alimentar, investigação ». They
are now those of the Portuguese Foundations 1, each with its size.

The guard holds the three courses (Polish, French, Portuguese) to three rules
and requires the passages of the Polish act and of the directive's French
version in the two courses that give them. With the previous text of the five
files, 4 of the 456 tests fail.

What is left: the native courses of the other frameworks (CyFun in three
languages, ENS, EPAK, IT-Grundschutz, ZSIS) have a different slide for the
tiers and showed none of these sentences in a scan; ~~they have not been read
against their national acts.~~ **Corrected on 2026-11-16:** all but one had
been read against their national texts, or written from the verified lines of
their record: CyFun (belgium.md, 2026-10-29), EPAK (greece.md, 2026-10-29),
ZSIS (croatia.md, 2026-11-14 and 2026-11-15), IT-Grundschutz (germany.md,
2026-11-15). The Spanish ENS course is the one the records give as not read
against the Spanish texts (the section above on the words of the early
warning, 2026-11-15). Of the French course, only the slide corrected here was
read; the rest has no record of a reading, and the whole will need one on the
day France promulgates its act.



## Defect: two help texts of the scoping questionnaire let headcount decide the size alone and invented a jurisdiction rule (found and fixed 2026-11-16)

<!-- meta: theme=scoping; type=law-misread; date=2026-11-16; surfaces=data; guard=packages/regulatory-data/test/scoping-help-follows-the-texts.test.ts -->

The help texts of `packages/regulatory-data/src/scoping.ts` are served by the
public GET /api/scoping/questions. No screen showed them yet; the web app was
preparing to, in every language, when it read them against the texts.

**`employee_count`** said: "Headcount is the decisive ceiling: fewer than 50
is small, 50 to 249 is medium, 250 or more is large, whatever the financial
figures say." Only the last band is right. Annex Art. 2(1) and 2(2) of the
Recommendation (section F) make headcount a ceiling AND require one of the two
financial ceilings ("and/or"), and `classifyEnterpriseSize` applies exactly
that. 30 persons with EUR 15 million of turnover and EUR 12 million of balance
sheet total is medium (both financial figures above EUR 10 million), not
small; 100 persons with EUR 60 million and EUR 50 million is large (both above
the medium ceilings), not medium. The balance-sheet help of the same catalogue
already said it correctly. The new help states the three categories with the
Recommendation's figures and gives the first case as its example.

**`eu_member_state`** said: "For entities not established in the EU but
offering services within the EU, the jurisdiction is determined by the Member
State where services are primarily provided." "Primarily provided" is not in
the directive. Article 26 (rows above, under "Article 26(1): where an entity
answers") gives the place of establishment as the rule, with three
exceptions: point (a), the electronic communications providers, each Member
State where they provide their services; point (c), public administration
entities, the Member State that established them; point (b), eleven kinds of
digital providers, the Member State of their main establishment in the Union,
determined in three steps by paragraph 2. Only those of point (b) fall, when
outside the Union, under the Member State of the representative they must
designate (paragraph 3). The new help says all of it, and names the
eleven kinds.

Found by the web session the day it prepared to show these help texts. Its
search of the public surfaces in nine languages, and a search of the
repository, found neither claim anywhere else; a course quiz carries the size
claim as a wrong answer, marked false ("headcount alone decides",
`marketing/training/sector-water-en`, module 1). The question itself still reads
"In which EU Member State is your organisation primarily established?": its
help now says which Member State to answer with.

## Defect: the document prompt tied the supervisory regime to the sector's annex, and called the essential one « proactive » (found and fixed 2026-11-17)

<!-- meta: theme=scoping,sanctions; type=law-misread; date=2026-11-17; surfaces=prompt; guard=apps/ai-service/test/document-prompt-supervision-by-class.test.ts -->

Every document prompt on the NIS2 path, the one taken by the organisations
that have no native framework, gives the model an organisation context
(`apps/ai-service/src/lib/prompt-builder.ts`). Its sector line derived the
supervisory regime from the sector's annex: « This entity is subject to
proactive supervisory measures » for every Annex I sector, « reactive
(ex-post) supervisory measures » for every Annex II sector.

Read on 2026-11-17 in the official text on file
(`docs/research/eur-lex/nis2-en.txt`, OJ L 333, 27.12.2022):

| Fact | Where | Verbatim (official, EN) |
|---|---|---|
| The regime follows the class | Recital 122, p. 104 | "essential entities should be subject to a comprehensive ex ante and ex post supervisory regime, while important entities should be subject to a light, ex post only, supervisory regime" |
| « Reactive » is the recital's own word, for important entities | Recital 122, p. 104 | "the competent authorities should implement a reactive ex post approach to supervision and, hence, not have a general obligation to supervise those entities" |
| What starts the supervision of an important entity | Art. 33(1), p. 137 | "When provided with evidence, indication or information that an important entity allegedly does not comply with this Directive, in particular Articles 21 and 23 thereof, Member States shall ensure that the competent authorities take action, where necessary, through ex post supervisory measures." |
| Essential entities can be checked without such an indication | Art. 32(2)(a) and (b), p. 135 | "(a) on-site inspections and off-site supervision, including random checks conducted by trained professionals; (b) regular and targeted security audits carried out by an independent body or a competent authority;" |

« Proactive » is never a word of the directive's supervision. Its five
occurrences name the CSIRTs' scanning (recital 43, and twice Article 11(3)),
cyber hygiene (recital 49) and « a proactive approach to cyber threats »
(recital 105).

So the defect was the mapping, plus one word. A medium-sized Annex I entity
is important (Article 3(2)), the commonest case on this path. It was told a
« proactive » supervision, a word the directive never uses for supervision,
two lines above « Classification: important ». An Annex II entity that is
essential under Article 3(1) was told the reactive regime of important
entities.

The line now gives the regime of the class. For an essential entity: « As an
essential entity, it is subject to ex ante and ex post supervision (Article
32) ». For an important one: « As an important entity, it is subject to ex
post supervision only: the competent authority acts when provided with
evidence, indication or information that the entity may not comply (Article
33(1)) ». Out of scope, it gives no regime. The words « ex ante and ex post »
are recital 122's. Article 32 governs the supervision of essential entities,
and its paragraph 2 holds the powers quoted above. The trigger given for an
important entity is the one of Article 33(1), which names evidence,
indication or information of non-compliance, not an incident. The native
path is unchanged: its sector line names the sector alone.

The guard builds both prompts, document and section, for each annex in each
class. With the annex-based line restored, 6 of its 7 tests fail; the native
one passes either way, as it should.



## Defect: three English pages called the supervision of essential entities « proactive » (fixed 2026-11-17)

<!-- meta: theme=sanctions; type=law-misread; date=2026-11-17; surfaces=marketing,data; guard=apps/web/test/supervision-is-never-called-proactive.test.ts -->

The document prompts stopped calling the supervision of essential entities
« proactive » on 2026-11-17 (the section above), and so did the courses
(`marketing/training/CHANGELOG.md`). Three public pages still did. Their
sources are the rows of the section above: recital 122, Article 32(2)(a) and
(b), Article 33(1), and the five « proactive » of the directive, none of them
a supervision.

| Surface | Said | Says now |
|---|---|---|
| `/nis2-fines`, FAQ « What is the difference between essential and important entity fines? » | « proactive, ex-ante supervision: authorities can audit without prior suspicion »; for important entities « reactive, ex-post supervision: authorities act on evidence of a breach » | « a comprehensive ex ante and ex post supervisory regime (recital 122): random checks and regular security audits need no sign of a breach (Article 32(2)(a) and (b)) »; for important entities « a light, ex post only regime: the authority acts, where necessary, once given evidence, indication or information that the entity allegedly does not comply (Article 33(1)) » |
| `/tools/nis2-scope-checker`, the verdict for an essential entity | « You face proactive supervision » | « You face supervision ex ante and ex post (random checks and regular audits included, Article 32(2)) » |
| `/eu/austria`, the enforcement note and the managed-services example | « Essential entities face proactive (ex-ante) supervision while important entities are supervised ex-post on cause »; « It faces ex-post supervision » | the powers and the trigger of § 38 of the Austrian act, read in `austria.md`, section « Supervision: § 38 (read 2026-11-17) » |

The half on important entities was not false: « reactive » is the recital's
own word for them. It now names the trigger of Article 33(1), as the courses
and the prompts do, so that both halves are read in the same terms. The
fines page also said that essential entities can be audited « without prior
suspicion »: Article 32(2) says how, by random checks and regular audits, and
the page now cites them.

The guard reads every source file of the site, the strings of every
language included (`apps/web/src`, 697 files on 2026-11-17). It fails when
« proactive » or « reactive », in any language of the site, stands within 80
characters of a word for supervision in the same sentence. Its first run found
one more page: the Croatian fiche gave important entities a « nadzor pretežno
reaktivan », which the Croatian record replaces with the trigger of čl. 76
st. 1 ZKS (`croatia.md`, section « Supervision of ključni and važni subjects:
ZKS čl. 75 to 83 »).



## Defect: pages in five languages made every Annex II entity important, whatever its size (found and fixed 2026-11-17)

<!-- meta: theme=scoping; type=scope-error,surface-inconsistency; date=2026-11-17; surfaces=marketing,data; guard=apps/web/test/annex-ii-class-gives-its-size.test.ts -->

Article 2(1) brings an entity of an Annex II type into scope when it is a
medium-sized enterprise or exceeds the medium ceilings (section A), and
Article 3(2) makes important the entities of an Annex I or II type that are
not essential. A small Annex II entity is out, unless a route that ignores
size takes it in (Article 2(2) to 2(4)). On 2026-11-17 the Dutch, French and
Italian pages were found to make every entity of Annex II important, with no
size; their corrections are recorded in `netherlands.md`, `france.md` and
`italy.md`. A sweep of every language of the site then found the same claim
on these surfaces:

| Surface | Said | Says now |
|---|---|---|
| Swedish fiche, the important tier | « varje verksamhetsutövare enligt bilaga 2 till NIS 2-direktivet, oavsett storlek » | the size words of 1 kap. 4 § (`sweden.md`, the note under « The two classes ») |
| `/pt/diagnostico`, the two classes | « médias empresas no anexo I e todas no anexo II » | « médias empresas no anexo I e médias e grandes empresas no anexo II, art. 3.º n.º 1 e art. 6.º n.º 2 » |
| `/pt/diagnostico`, structured answer « Qual a diferença entre Entidade Essencial e Entidade Importante? » | « todas as organizações no anexo II »; essential entities « sujeitas a supervisão ex ante mais intensa » | « médias e grandes organizações no anexo II (art. 3.º n.º 1 e art. 6.º n.º 2) »; the measures of RJC art. 54.º n.º 1 for essential entities, the trigger of art. 55.º n.º 1 for important ones. The RJC never says « ex ante » (counted in `portugal.md`) |
| `/pt/entidades-essenciais-importantes`, « Como sei se a minha entidade é essencial ou importante? », text and structured answer | « qualquer empresa do anexo II são Entidades Importantes (art. 6.º n.º 2) » | « a média ou grande empresa do anexo II são Entidades Importantes (art. 3.º n.º 1 e art. 6.º n.º 2) » |
| `/tools/nis2-scope-checker`, the classes, text and structured answer | « organizations in Annex II » | « medium or large organizations in Annex II »; « medium-sized and large organizations in Annex II sectors » |
| `/en/eu/italy`, FAQ « Who are soggetti essenziali and soggetti importanti? » | « organisations in Annex II sectors » | « medium and large organisations in Annex II sectors (art. 3(2) and art. 6(3)) » |
| Course `foundations-sl`, module 1, the explanation of `q4-bistveni-subjekt` | « Vrste iz Priloge 2 so pomembni subjekti » | « Subjekti vrst iz Priloge 2, ki izpolnjujejo splošno merilo velikosti 6. člena, so pomembni subjekti »; the two questions before it teach that test |

The guard, `apps/web/test/annex-ii-class-gives-its-size.test.ts`, reads every
source file of the site (`apps/web/src/app`, the landings, the fiches,
`countries-seo.ts`, the dictionaries) and every course, in every language. It
reads each mention of Annex II (the directive's, or the national act's annex
that mirrors it) in a clause that names the important class, and the words
that name the Annex II entities, from the start of the clause, or the end of
an Annex I mention in it, to the end of the sentence. They must give a size,
unless the next sentence names Annex II entities with theirs. The size an
Annex I mention carries is not lent to them, and no clause may say « whatever
their size ». A fiche names a tier's class in `localName`, apart from its
criteria, so the criteria of each important tier are read with the class in
front.

Mutation runs: the old version of each of the 13 surfaces corrected on
2026-11-17 is caught, one at a time (the Swedish, French and Italian fiches;
two Italian, two French, two Portuguese and one Dutch page; the scope checker;
the English Italy page; the Slovenian quiz). Three controls pass: a class
whose size comes in the next sentence (the manufacturing courses), a class
that belongs to an Annex I clause, and the QNRCS Regulamento's own « Anexo
II », its risk matrix. Not read: « Annexes I and II » together, the
directive's own Article 3(2) wording, and the Det. ACN's « Allegato 2 », the
measures of essential entities, written in digits where the decree's annexes
are roman.



## Defect: the scope checker gave the ban on directors to Article 20 and the trust-service 24 hours to France (found and fixed 2026-11-17)
<!-- meta: theme=governance,incident; type=law-misread,wrong-citation; date=2026-11-17; surfaces=marketing,test; guard=apps/web/test/scope-checker-says-what-the-directive-says.test.ts -->

- **Why:** found on 2026-11-17 while reading the pages that pair the
  management body's liability with the temporary prohibition. #1097
  (2026-11-13) rewrote the FAQ answer of `/tools/nis2-scope-checker`, in its
  structured data, with Article 20(1) and Article 32(5)(b). The visible
  paragraph of the same page kept the older sentence: "Under Article 20,
  directors can be held personally liable and, in some Member States,
  temporarily banned from management functions". Reading the page's
  paragraph on incidents found two more claims.
- **Read on 2026-11-17:** the directive as filed
  (`docs/research/eur-lex/nis2-en.txt`): Article 20(1), Article 23(4),
  Article 32(5); Det. ACN 379907/2025, art. 3 c. 2, as filed
  (`docs/research/eur-lex/it-det-acn-379907-2025.txt`).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The management body's liability | Directive, Art. 20(1) | "approve the cybersecurity risk-management measures taken by those entities in order to comply with Article 21, oversee its implementation and can be held liable for infringements by the entities of that Article" | verified |
| When the prohibition becomes possible | Directive, Art. 32(5), first subparagraph | "If the requested action is not taken within the deadline set, Member States shall ensure that their competent authorities have the power to:" | verified |
| The temporary prohibition | Directive, Art. 32(5)(b) | "request that the relevant bodies, courts or tribunals, in accordance with national law, prohibit temporarily any natural person who is responsible for discharging managerial responsibilities at chief executive officer or legal representative level in the essential entity from exercising managerial functions in that entity" | verified |
| Not in public administration | Directive, Art. 32(5), last subparagraph | "The enforcement measures provided for in this paragraph shall not be applicable to public administration entities that are subject to this Directive." | verified |
| The trust service provider's 24 hours | Directive, Art. 23(4), second subparagraph | "By way of derogation from the first subparagraph, point (b), a trust service provider shall, with regard to significant incidents that have an impact on the provision of its trust services, notify the CSIRT or, where applicable, the competent authority, without undue delay and in any event within 24 hours of becoming aware of the significant incident." | verified |
| Italy's base significant incidents | Det. ACN 379907/2025, art. 3 c. 2 | "incidenti significativi di base descritti negli allegati 3 e 4" | verified |

| It said | The texts |
|---|---|
| "Under Article 20, directors can be held personally liable and, in some Member States, temporarily banned from management functions." | Article 20(1) makes the management body liable for the entity's infringements of Article 21. The prohibition is Article 32(5)(b), and every Member State gives its authorities that power ("Member States shall ensure"): in an essential entity that has not acted by the deadline set, the authority asks the relevant bodies, courts or tribunals to prohibit a person at chief executive officer or legal representative level from managerial functions. Article 32(5) does not reach public administration entities. |
| "Several transpositions add national specifics — [...] qualified trust providers in France face a tighter 24-hour intermediate window." | The 24 hours are the directive's, for every trust service provider, for the significant incidents that affect its trust services (Article 23(4), second subparagraph). They are not a French addition, and France's text is still a bill (`france.md`, section "PJL Résilience: adopted by the Assemblée nationale at first reading on 17 November 2026"). |
| "Italy benchmarks significance against ACN-published thresholds" | The ACN describes the base significant incidents in Allegati 3 and 4 of its Det. 379907/2025 (art. 3 c. 2). |

The page now gives each fact with its article, and the FAQ answer names the
public administration exclusion too. The rewritten sentences carry no long
dash.

**Same object elsewhere.** A search of every language on `main`
(`apps/web/src`, `apps/docs`, `marketing`, `packages/regulatory-data`,
`packages/prompts`, `apps/ai-service`, `apps/mcp`) for the ban tied to
Article 20, a personal liability, and the trust-service 24 hours tied to
France found the claim on this page and in one published post of
`marketing/linkedin-posts.md`, which was not edited then; the post was
removed from that file on 2026-11-19. Every other page or
course that pairs the two cites Article 20(1) for the liability and
Article 32(5) for the prohibition: the fines page, the fine calculator, the
Foundations and Management Body courses. The fines page's « personally
liable to their own company » is Germany's § 38 Abs. 2 BSIG, and says so.
The home page's « NIS2 makes this accountability personal »
(`home.responsibility.you4`, on the management body's final sign-off) names
no article and no ban; Article 20(1) puts the approval and the liability on
the management body itself. It stays. The France 24-hour sentence of the
English France page (`countries-seo.ts`) goes in #1269.



**The guard.** `apps/web/test/scope-checker-says-what-the-directive-says.test.ts`
(new) reads the directive on file (Article 20(1), Article 32(5)(b) and its
last subparagraph, Article 23(4) second subparagraph) and Det. ACN
379907/2025, then the page, sentence by sentence: no ban tied to Article 20,
no personal liability, no ban « in some Member States »; a sentence that
makes the body liable cites Article 20(1); a sentence on the prohibition
cites Article 32(5)(b), the essential entity and the public administration
exclusion; a sentence that gives a trust service provider 24 hours cites
Article 23(4) and names no country; a sentence on Italy's significant
incidents names Det. 379907/2025. Mutation run, each file restored by its
bytes: 10 caught (the page as on `main`; Article 20 and a personal liability
back; the liability without Article 20(1); the visible prohibition, then the
FAQ answer's, without the public administration exclusion; the prohibition
without the essential entity; the ban « in some Member States »; the 24 hours
given to France; Italy's thresholds back; the archive without Article 32(5)'s
last subparagraph), 2 controls pass (Article 20(2) on training added; trust
service providers in scope, with no 24 hours).

## Defect: the country surfaces gave every trust service provider 24 hours, where the national text gives them for the incidents that affect its trust services (found and fixed 2026-11-17)

<!-- meta: theme=incident; type=overclaim,surface-inconsistency; date=2026-11-17; surfaces=data,ui,marketing,test; guard=apps/web/test/trust-service-24-hours-keep-their-condition.test.ts,packages/regulatory-data/test/trust-service-24-hours-keep-their-condition-in-mappings.test.ts,apps/web/test/incident-tsp-derogation.test.ts-->

The last sentence of Article 23(4), quoted in "NIS2 Article 23(4)" above,
gives a trust service provider 24 hours instead of the 72 of point (b)
"with regard to significant incidents that have an impact on the provision of
its trust services". The reviews of the Greek and Belgian courses on
2026-11-17 found that condition dropped on their surfaces (`greece.md`,
"The Greek surfaces keep the conditions of the law and its decisions";
`belgium.md`, "Defect: the CyFun courses and the Belgian diagnostic gave
every trust service provider 24 hours…"). The same evening the other lane
read the national text of twenty Member States: twelve keep the condition,
eight give the 24 hours for every significant incident of the provider
(Bulgaria, Croatia, Denmark, Estonia, Latvia, Poland, Slovakia, Sweden; their
surfaces are right without it). In Czechia the whole of § 16(3)(a) concerns
an incident with a significant impact on the regulated service, which for a
trust service provider is the trust service: no change there. The French bill
keeps the condition too, in the Senat's text and in the one the Assemblee
nationale voted on (art. 17 b), last sentence, in the table below); France
has no act in force yet.

| Member State | Provision | Where the text is on file | The condition, word for word |
|---|---|---|---|
| Austria | NISG 2026 § 34 Abs. 2, second-to-last sentence | `docs/research/eur-lex/at-nisg-2026.txt` | "in Bezug auf erhebliche Cybersicherheitsvorfälle, die sich auf die Erbringung seiner Vertrauensdienste auswirken" |
| Cyprus | art. 35Β(4)(στ) | `cyprus.md` | "όσον αφορά σημαντικά περιστατικά που επηρεάζουν την παροχή των υπηρεσιών εμπιστοσύνης του" |
| Finland | § 11(6) | `finland.md` | "jos merkittävä poikkeama vaikuttaa sen luottamuspalvelujen tarjontaan" |
| Hungary | Korm. rendelet 418/2024, § 77(4) | `hungary.md` | "a bizalmi szolgáltatásai nyújtására hatást gyakorló kiberbiztonsági incidensekről" |
| Italy | D.Lgs. 138/2024, art. 25 c. 6 | `docs/research/eur-lex/it-dlgs-138-2024.txt` | "in relazione a incidenti significativi che abbiano un impatto sulla fornitura dei suoi servizi fiduciari" |
| Luxembourg | art. 14(4), last subparagraph | `luxembourg.md` | "les incidents importants qui ont un impact sur la fourniture de ses services de confiance" |
| Malta | art. 20(6) | `malta.md` | "with regard to significant incidents that have an impact on the provision of its trust services" |
| The Netherlands | art. 27 lid 2 Cbw | `netherlands.md` | "als dat incident gevolgen heeft voor de verlening van haar vertrouwensdienst" |
| Romania | OUG 155/2024, art. 15(8) | `romania.md` | "în ceea ce privește incidentele semnificative care afectează prestarea serviciilor sale de încredere" |
| Slovenia | ZInfV-1, Art. 30(2) | `slovenia.md` | "v zvezi s pomembnimi incidenti, ki vplivajo na zagotavljanje njegovih storitev" |
| France (bill) | art. 17 b), last sentence, in the Senat's text and the Assemblee nationale's; it names the entities of art. 8, 4° (qualified trust service providers) and art. 9, 3° (the other trust service providers, when they are not essential entities) | `docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt`, `docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt` | "l’incident important ayant un impact sur la fourniture de leurs services de confiance" |
| The directive, in French | Article 23(4), last sentence | `docs/research/eur-lex/nis2-fr.txt` | "les incidents importants qui ont un impact sur la fourniture de ses services de confiance" |

Belgium and Greece keep the condition too; their records hold the quotes.
The Slovenian act says "njegovih storitev", its services, where the directive
says its trust services; the surfaces follow the act.

| Surface | Said | Says now |
|---|---|---|
| English pages (`apps/web/src/lib/countries-seo.ts`), blocks of Cyprus, Finland, Hungary, Luxembourg, Malta, the Netherlands, Romania and Slovenia: 18 sentences | « Trust service providers notify within 24 hours. », « or 24 for trust service providers », « 24 hours for a trust service provider whose service is affected » and the like | the 24 hours for the significant incidents that affect the provision of its trust services (Malta: that have an impact on; Slovenia: its services; Hungary: the cybersecurity incidents) |
| French English page (`countries-seo.ts`, block of France, the note on digital and trust services) | « Qualified trust service providers (PSCo qualifies … timestamping) face a tighter 24-hour intermediate-notification window aligned with eIDAS, rather than the standard 72 hours. » | the 24 hours of the notification intermediaire for the significant incidents that have an impact on the provision of their trust services (art. 17 b)), and the providers the derogation names (art. 8, 4°, and art. 9, 3°), in both texts |
| Fiches (`apps/web/src/lib/countries/`): `cyprus.ts` (3, Greek), `finland.ts` (2, Finnish), `hungary.ts`, `luxembourg.ts` (French and German), `netherlands.ts`, `romania.ts` (2), `slovenia.ts` | the 24 hours without the incidents, or (`netherlands.ts`) « als de vertrouwensdienst wordt geraakt » | the condition in the words of each text |
| Pages: `de-at/vorfall-melden`, `fr-lu/notification-incident-ilr`, `nl-nl/incident-melden` | « über erhebliche Vorfälle, die sich auf seine Vertrauensdienste auswirken », « les incidents qui touchent ses services de confiance », « meldt onverwijld of, indien dat niet mogelijk is, binnen 24 uur » | the words of § 34 Abs. 2, of art. 14(4) and of art. 27 lid 2 Cbw |
| Slovenian diagnostic (`apps/web/src/components/diagnostic/sl-config.ts`), result for a trust service provider | « Kot ponudnik storitev zaupanja incident priglasite najpozneje v 24 urah po zaznavi » | « pomemben incident, ki vpliva na zagotavljanje vaših storitev » |
| Country mappings `at`, `cy`, `fi`, `hu`, `mt`, `ro`, `si.yaml` (document context and summaries) | « 24 hours for trust service providers » and the like | with the condition; the quote of § 11(6) in `fi.yaml` stopped before it and now quotes the sentence in full |
| `packages/regulatory-data/src/nis2-mappings/directive.yaml`, Article 23 | « Dérogation : un prestataire de services de confiance notifie sous 24h et non 72h. » and the derogation's own summary | the words of the French text of the directive |
| Courses `foundations-incident-reporting-timing-nl` and `-sl` (published) | the callouts' titles « Verlener van vertrouwensdiensten: 24 uur, niet 72 » and « Ponudnik storitev zaupanja: 24 ur, ne 72 », and the closing summaries | titles without hours; summaries with the condition. The callouts' text and the quizzes already carried it |

**Left as they are.** The Italian surfaces of this lane already carried the
condition (« Per gli incidenti che incidono sui suoi servizi fiduciari »); the
guard reads them. The incident page's string shared by every country
(`app.incidents.detail.conditionalStages.tspDerogation`) also showed for the
countries without the condition: it waited for a per-country scope of the
derogation in `incident-reporting.ts`, and got it on 2026-11-19 (« The
incident screen, 2026-11-19 », below). The other lane corrects its files
(`incident-reporting.ts`, `transposition-references.ts`, `transpositions.ts`,
`it.yaml`, `lu.yaml`, `nl.yaml`, the Greek and incident prompts) and records
its reading of the twenty texts in the country records.

**The guards.** One per package, so that neither reads the files of the
other. `apps/web/test/trust-service-24-hours-keep-their-condition.test.ts`
(new) checks each text above, word for word, where the repository holds it,
then reads the web strings and the native courses of ten Member States and
France (pages, fiche, English block, diagnostic, course). A clause that gives
a trust service provider 24 hours, in any form ("24-hour" and "24h"
included), names the incidents they concern, in English or in the country's
words; an abbreviation in prose (TSP, QTSP, PSCo) is read as the provider, an
identifier such as `fr-qtsp-24h-intermediate-notification` is not. A slide is read
line by line, so that a callout's title never borrows the condition of the
text under it, and a source string that ends its line ends its clause, so that
a sentence never runs on into the code after it.
`packages/regulatory-data/test/trust-service-24-hours-keep-their-condition-in-mappings.test.ts`
(new) reads the seven country mappings and `directive.yaml` the same way, key
by key, so that a quote never lends its condition to the summary that follows.
Each minimum is the number of clauses the guard reads today (45 on the web,
17 in the mappings). The first run found five clauses the search by line had
missed, spread over two lines (Cyprus, Hungary, Slovenia). The French note was
missed by the first search and the first guard alike, which read "24 hours"
and not "24-hour"; the other lane's correction of its reading of art. 9 led to
it. Mutation run, each file restored by its md5: 49 caught (every fix
undone one at a time, each read by the guard of its package), 3
controls pass (a sentence on trust service providers without hours, in a fiche
and in a mapping; a sentence without the condition in the Latvian block, out
of scope). Three abbreviations planted afterwards are caught too (QTSP and PSCo,
in an English block and in a mapping), and two more controls pass (the
identifier above; a PSCo without hours). A first run let the two callouts'
titles through, because a slide was read whole and the title borrowed the
condition of the text under it.

**Production.** The two modules are published. Only their slides and a
README change, and the learner route reads slides from the deployed files
at request time: nothing to reseed. The pages, fiches and diagnostic ship
with the deploy; the mappings reach the next generated document.



**The incident screen, 2026-11-19.** The incident page gave every country one
sentence: « If you are a trust service provider, you notify within {hours}h
instead of 72h. » It now gives one of three. The country's incident config
says, since the same day, which incidents the hours cover
(`trustServiceProviderDerogationScope`) and whether they also replace the early
warning (`trustServiceProviderReplacesEarlyWarning`), each value with its
reading in the country's record; core-api ships both with the incident, and
`apps/web/src/lib/incident-tsp-derogation.ts` chooses the sentence.

| The national text | The sentence | Member States (2026-11-19) |
|---|---|---|
| keeps the directive's condition | the hours for « the significant incidents that have an impact on the provision of your trust services » | thirteen, with Spain and every country on the directive's default |
| sets no condition | the hours for every significant incident | eight, Czechia and Poland among them |
| sets no condition and also derogates from the early warning (Uredba NN 135/2024, čl. 68) | the initial notification of every significant incident within the hours, with the date and time of awareness, in place of the early warning and of the 72-hour notification | Croatia |
| has no derogation | none | Germany, Lithuania, Portugal |

The conditional sentence takes the condition from each language version of
the directive held in `docs/research/eur-lex/`, « its » made « your ». The
Czech version says "které mají dopad na jím poskytované služby", the services
it provides, and the Czech sentence says the same. Croatia's sentence names the
early warning with each locale's own label for it
(`app.incidents.deadlines.early`), the word of the timeline above it. In
Hungarian it calls the initial notification « kezdeti bejelentés »: "első
bejelentés" is, as `apps/web/test/hu-generic-strings-keep-the-directives-words.test.ts`
records, the decree's word for the 24-hour act, and that guard refused the
first draft that used it.

`apps/web/test/incident-tsp-derogation.test.ts` reads the choice, the config
of each of the 27 Member States through it, the three sentences in the 22
locales (the condition against the 22 language versions), and the page.
Mutation run, each file restored by its md5: 11 caught, 2 controls pass. A
first run let through a condition added in the singular to the sentence for
every incident: the guard now looks for the provision of the trust services
itself, in a form that no number or case changes. The incident card's test
(`apps/web/test/incident-acts-card.test.tsx`) read the page for the test on
the hours that printed the old sentence; it now reads the page for the chosen
line, and the choice for its null (3 mutations, 3 caught).



## Defect: the fines of France, Germany, Belgium, Portugal and the directive were given without the rule their texts attach to them (fixed 2026-11-18)

<!-- meta: theme=sanctions; type=law-misread,wrong-citation,surface-inconsistency; date=2026-11-18; surfaces=ui,doc-gen,data; guard=packages/regulatory-data/test/fines-follow-the-texts.test.ts,apps/web/test/fr-de-diagnostic-fines-follow-the-texts.test.ts,apps/web/test/pt-diagnostic-fines-follow-the-rjc.test.ts -->

A maximum fine under NIS2 is an amount or a share of the worldwide turnover,
and the texts say which one applies. A sentence that gives the two figures
without that rule leaves the reader to guess. The pages lane is adding the
rule to the Belgian and French pages, the France card of `/nis2-fines` and
the CyFun and ReCyF cards (#1289). A sweep of the diagnostics, the legal
frames of generated documents, the e-mails and the regulatory data found the
same gap in sixteen surfaces for these four countries and the directive, and
two wrong articles on the way.

For Germany, the pages lane then found a second gap. The ten and seven
million euros were given as the Act's maximum, but they cap only one band of
six, the one that covers breaches of the risk-management and reporting
duties. For a legal person or an association of persons, two other bands go
up to twenty and ten million euros, and any maximum can be exceeded to take
away the benefit of the breach. Every German surface of this change now names the band. The frames of
generated documents, the transposition note and reference and the national
data also give the other bands. Three more surfaces had only this second gap:
the German scope engine, the transposition reference and the German national
data.

### What each text says

| Text | Archived copy | What it says |
|---|---|---|
| Directive (EU) 2022/2555, art. 34(4) and (5) | quoted in this file (rows « Art. 34(4), p. 139 » and « Art. 34(5), p. 139 ») | a maximum of at least the amount or the share, « whichever is higher » |
| France, Résilience bill, art. 37 I 1° and 2° | `docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt` and `docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt`, the text of the sitting of 10 November 2026 that the Assemblée nationale voted on | « le montant le plus élevé étant retenu », in both texts. Art. 36 is the commission's procedure on a referral, not the fines. |
| France, art. 37 I 3° (registries and registrars) | the same two | The Senate's text stops at « 7 millions d'euros ou 1,4 % du chiffre d'affaires annuel mondial total, hors taxes, de l'exercice précédent ». The text of the sitting adds « le montant le plus élevé étant retenu ». |
| France, art. 28 (obstruction of a control) | the same two | Senate: « dix millions d'euros ou 2 % du chiffre d'affaires annuel mondial [...], le montant le plus élevé étant retenu ». Sitting of 10 November: « les plafonds prévus à l'article 37 de la présente loi en cas de manquement aux obligations, aux prescriptions ou aux exigences pour lesquelles le contrôle est mené ». |
| France, art. 37 II and III (eIDAS and cybersecurity certification; the sum with the fine of art. 28) | the same two | II, in both: « ne peut excéder 10 millions d'euros [« dix millions » in the text of the sitting] ou 2 % du chiffre d'affaires annuel mondial total, hors taxes, de l'exercice précédent, le montant le plus élevé étant retenu ». II 2° fines a breach of Regulation 2019/881 or of « exigences mentionnées aux 4° et 5° de l'article 26 » in the Senate's text, of « dispositions mentionnées aux 2°, 4°, 5° et 6° de l'article 26 et [...] le présent chapitre » in the text of the sitting, whose II 1° also adds « ou aux obligations prévues au présent chapitre ». III, « Non modifiés » in the text of the sitting: where the commission « envisage de prononcer l'amende prévue à l'article 28 à l'encontre de la même personne, le montant cumulé des sanctions ne peut excéder le montant maximum de l'amende prévue au I ou au II du présent article ». |
| Belgium, act of 26 April 2024, art. 59, 4° and 5° | `docs/research/eur-lex/be-loi-nis2-2024-04-26-fr.txt` | « le montant le plus élevé étant retenu » |
| Portugal, RJC (Decreto-Lei n.º 125/2025), art. 61.º n.º 2 a) i) and b) i), art. 62.º n.º 2 a) i) and b) i) | `docs/research/eur-lex/pt-dl-125-2025.txt` | « consoante o montante que for mais elevado », in all four bands. Art. 79.º is « Violação de dados pessoais ». |
| Germany, § 65 BSIG, Abs. 5 to 9 | `docs/research/eur-lex/de-bsig-2025-par-65.txt` | No such clause, and six bands by breach (Abs. 5 Satz 1). The first band, « in den Fällen des Absatzes 2 Nummer 1 Buchstabe d, Nummer 2 bis 5 und 9 », covers the measures of § 30 Abs. 1 and their documentation, the reports of § 32, and the orders and duties to inform of § 35 and § 36 Abs. 2. It is capped at ten million euros for a particularly important entity and seven for an important one (Nr. 1 Buchst. a and b). Only an entity « mit einem Gesamtumsatz von mehr als 500 Millionen Euro » can be fined « bis zu 2 Prozent » (Abs. 6) or « bis zu 1,4 Prozent » (Abs. 7) « des Gesamtumsatzes », « abweichend von » that cap. The Gesamtumsatz is the worldwide turnover of its undertaking in the business year before the decision (Abs. 8). Up to that threshold the cap is the same, since 2 % of 500 million is 10 million and 1.4 % is 7, but the share never concerns an entity below it. The other bands are five, two and one million, 500 000 and 100 000 euros (Nr. 2 to 6), and « In den Fällen des Satzes 1 Nummer 3 und 4 ist § 30 Absatz 2 Satz 3 des Gesetzes über Ordnungswidrigkeiten anzuwenden » (Satz 2). § 17 Abs. 2 OWiG, which halves a maximum for negligence, does not apply to the first band or to Abs. 6 and 7 (Abs. 9). |
| Germany, § 30 OWiG, Abs. 2 and 3 | `docs/research/eur-lex/de-owig-par-30.txt`, from https://www.gesetze-im-internet.de/owig_1968/__30.html, retrieved 2026-11-18 | The fine on a legal person or an association of persons (« Geldbuße gegen juristische Personen und Personenvereinigungen »; Abs. 1 also names the nicht rechtsfähiger Verein and the rechtsfähige Personengesellschaft): « Im Falle einer Ordnungswidrigkeit bestimmt sich das Höchstmaß der Geldbuße nach dem für die Ordnungswidrigkeit angedrohten Höchstmaß der Geldbuße. Verweist das Gesetz auf diese Vorschrift, so verzehnfacht sich das Höchstmaß der Geldbuße nach Satz 2 für die im Gesetz bezeichneten Tatbestände. » § 65 Abs. 5 Satz 2 BSIG refers to it for bands 3 and 4, so two million euros become twenty and one million becomes ten. « § 17 Abs. 4 und § 18 gelten entsprechend. » (Abs. 3) |
| Germany, § 17 OWiG, Abs. 4 | `docs/research/eur-lex/de-owig-par-17.txt`, from https://www.gesetze-im-internet.de/owig_1968/__17.html, retrieved 2026-11-18 | « Die Geldbuße soll den wirtschaftlichen Vorteil, den der Täter aus der Ordnungswidrigkeit gezogen hat, übersteigen. Reicht das gesetzliche Höchstmaß hierzu nicht aus, so kann es überschritten werden. » |

### What the surfaces said, and say now

| Surface | Said | Says now |
|---|---|---|
| `apps/web/src/components/diagnostic/fr-config.ts`, verdicts `essential`, `important_large`, `important_medium` | « sanctions jusqu'à 10 M€ ou 2 % du CA mondial » (7 M€ ou 1,4 % for the important ones) | the same, then « , le montant le plus élevé étant retenu » |
| `apps/web/src/components/diagnostic/pt-config.ts`, verdicts `essential`, `important_large`, `important_medium` | « coimas até 10 M € ou 2 % do volume de negócios anual mundial (RJC, art. 61.º) » (7 M € ou 1,4 % for the important ones) | the same, then « , consoante o montante que for mais elevado (RJC, art. 61.º, n.º 2, alínea a)) », alínea b) for the important ones |
| `apps/web/src/components/diagnostic/de-config.ts`, the same three verdicts | « Bußgelder bis 10 Mio. EUR oder 2 % des weltweiten Jahresumsatzes (§ 65) » (7 Mio. EUR oder 1,4 %) | « und, für Verstöße gegen die Risikomanagement- oder die Meldepflichten (§§ 30 und 32), Bußgelder bis zu 10 Mio. EUR, bei mehr als 500 Mio. EUR Gesamtumsatz bis zu 2 % des Gesamtumsatzes (§ 65 Abs. 5 Satz 1 Nr. 1 und Abs. 6) »; 7 Mio. EUR, 1,4 % and Abs. 7 for the important ones |
| `packages/regulatory-data/src/doc-corpus/legal-frames.ts`, German frame, each class and no stated class | « für besonders wichtige Einrichtungen bis zu 10 Millionen Euro bzw. bis zu 2 Prozent des Gesamtumsatzes; daneben bestehen weitere Bußgeldbänder [...] je nach Verstoß », and « bzw. » in the other two | « für Verstöße gegen die Risikomanagement- oder die Meldepflichten (§§ 30 und 32 BSIG) bei besonders wichtigen Einrichtungen bis zu 10 Millionen Euro, bei einem Gesamtumsatz von mehr als 500 Millionen Euro bis zu 2 Prozent des Gesamtumsatzes (§ 65 Abs. 5 Satz 1 Nr. 1 Buchst. a und Abs. 6) », the same for an important entity (Buchst. b, Abs. 7), and both for an entity of no stated class. All three then give the other bands, « gegenüber einer juristischen Person oder Personenvereinigung verzehnfacht sich das Höchstmaß der Bänder von 2 Mio. und 1 Mio. Euro (§ 65 Abs. 5 Satz 2 BSIG, § 30 Abs. 2 Satz 3 OWiG) », and § 17 Abs. 4 OWiG |
| `packages/regulatory-data/src/nis2-mappings/scope/de.yaml`, the three verdicts that give a fine | « Höchstbußgeld: 10 Mio. €; bei mehr als 500 Mio. € weltweitem Gesamtumsatz bis zu 2 % des Gesamtumsatzes [...] » (7 Mio. € and 1,4 % for the important one) | « Bußgeld für Verstöße gegen die Risikomanagement- oder die Meldepflichten (§§ 30 und 32 BSIG): bis zu 10 Mio. € [...] », with the same threshold |
| same file, Portuguese frame, both classes | « até 10 milhões de euros ou 2 % do volume de negócios anual mundial » | the same, then « , consoante o montante que for mais elevado » |
| `packages/regulatory-data/src/country-configs/pt-deadlines.ts`, `no-coimas-end` | « (o montante mais elevado) » after the first of four bands only | « em cada caso consoante o montante que for mais elevado » after the four |
| `apps/core-api/src/jobs/pt-deadline-reminder.ts`, the reminder sent before 3 April 2027 | the four bands, no rule | « em cada caso, consoante o montante que for mais elevado » |
| `apps/core-api/src/jobs/qnrcs-publication-hook.ts`, the fine band of the publication e-mail, five locales | « essencial até €10M ou 2%, importante até €7M ou 1,4% » and its translations | the rule in each: « consoante o montante que for mais elevado », « le montant le plus élevé étant retenu », « si applica l'importo più elevato », « whichever is higher » |
| `packages/regulatory-data/src/nis2-mappings/scope/be.yaml`, essential and important verdicts | « Sanction maximale : 10 M€ ou 2 % du CA annuel mondial (art. 59, 5°). »; « Plafond sanctionnatoire réduit : €7M ou 1,4 % du CA. » | « Amende maximale : 10 M€ ou 2 % du chiffre d'affaires annuel mondial total, le montant le plus élevé étant retenu (art. 59, 5°). », the same with 7 M€, 1,4 % and 4° |
| `packages/regulatory-data/src/nis2-mappings/scope/fr.yaml`, essential and important verdicts and their bases | « (le plus élevé des deux) — art. 36 PJL » for the essential, no rule for the important, « PJL art. 36 » in both bases | « le montant le plus élevé étant retenu (art. 37, I, 1°, du projet de loi) », 2° for the important; the bases cite art. 37, I, 1° and 2° |
| `packages/regulatory-data/src/nis2-mappings/scope/pt.yaml`, essential and important verdicts and their bases | « consoante o que for mais elevado » for the essential; no rule, and the French word « plafond », for the important; « RJC art. 79.º » in both bases | « consoante o montante que for mais elevado (art. 61.º n.º 2 a) i)) », b) i) for the important; the bases cite art. 61.º n.º 2 |
| `packages/regulatory-data/src/nis2-mappings/countries/pt.yaml`, arts. 61.º and 62.º | the two bands of each, no rule | « em ambos os casos, consoante o montante que for mais elevado » |
| `packages/regulatory-data/src/nis2-mappings/countries/fr.yaml`, art. 37 I 3° | « ≤ 7 M€ OU 1,4 % du CA mondial annuel HT » | the same, and which of the two texts adds the rule |
| same file, art. 28 and the note on art. 34 | « à la même hauteur que les amendes NIS2 (≤ 10 M€ ou 2% CA) »; « (10 M€ / 2 %) » | the fine of each text |
| same file, art. 37 II + III + IV (found by a second sweep, clause by clause) | « Plafonds eIDAS (910/2014) et Cybersecurity Act (2019/881) : ≤ 10 M€ OU 2% (II). Non-cumul des sanctions au-delà du plafond le plus élevé (III). » | « Plafond du II, dans les deux textes : 10 M€ ou 2 % du chiffre d'affaires annuel mondial total, hors taxes, de l'exercice précédent, le montant le plus élevé étant retenu », whom 1° and 2° fine in each text, and III as « le montant cumulé ne peut excéder le maximum de l'amende du I ou du II », when the commission considers the fine of art. 28 too |
| `packages/regulatory-data/src/countries.ts`, Germany | « fines up to EUR 10 million or 2% of worldwide annual turnover for essential entities » | « For breaches of the risk-management or reporting duties (§§ 30 and 32 BSIG), the German transposition sets fines of up to EUR 10 million for particularly important entities and EUR 7 million for important ones, and above EUR 500 million of total turnover up to 2 % or 1.4 % of it [...]; other breaches have their own bands, two of which are multiplied by ten for a legal person or an association of persons [...] » |
| `packages/regulatory-data/src/transpositions.ts`, the German note and the Portuguese note | « Fines up to €10M / 2 %, graduated in six bands », and a description that gave the ten and seven million euros as the top of the six bands; « (€10M/2 % essential, €7M/1.4 % important — RJC art. 61.º n.º 2) » | « Six fine bands: up to €10M for risk management and reporting, 2 % of turnover only above €500M, two bands ×10 for a legal person or an association of persons », and a description that names the band's breaches, the twenty and ten million euros of the multiplied bands and § 17 Abs. 4 OWiG; « (up to €10M or 2 % for essential and €7M or 1.4 % for important entities, whichever is higher; RJC art. 61.º n.º 2) » |
| `packages/regulatory-data/src/transpositions.ts`, the French note on obstruction (`fr-control-obstruction-fine`) | « Standalone fine for control obstruction (10 M€ / 2 %) », and the Senate's cap as the only one, cited to the Senate's text | no amount in the title; the description quotes the cap of each text, and the citation names both |
| `packages/regulatory-data/src/country-configs/transposition-references.ts`, the German note on § 65, five languages | « GRADUATED into six bands [...] and then 10 M EUR for a besonders wichtige Einrichtung or 7 M [...]. The percentage route reaches 2% of total turnover for the former and 1.4% for the latter. » | the breaches of the 10 M / 7 M band (§§ 30 and 32, and §§ 35 and 36 Abs. 2), the ×10 of the 2 M and 1 M bands for a legal person or an association of persons, § 17 Abs. 4 OWiG, and the share « only above EUR 500 million of total turnover » (§ 65 Abs. 6 and 7) |
| `packages/regulatory-data/src/nis2-mappings/countries/de.yaml`, § 65 Abs. 2, 5, 6 and 7 and the note on art. 34 | « Ces plafonds s'appliquent si le seuil de chiffre d'affaires (500 M€) n'est pas atteint »; « C'est le plafond le plus élevé entre la valeur absolue (10 M€) et le pourcentage »; « (montant le plus élevé, applicable aux entités dont CA > 500 M€) » | the band's breaches; above 500 M€ of Gesamtumsatz the share replaces the cap « par dérogation » (Abs. 6 and 7), and the « montant le plus élevé », which § 65 does not say, is gone; the twenty and ten million euros of the multiplied bands |
| `packages/regulatory-data/src/nis2-mappings/directive.yaml`, art. 34 | the two ceilings, no rule | the same, then « ; dans les deux cas, le montant le plus élevé étant retenu » |

Read on the way and already right: the French frame of generated documents
(art. 37, with the rule), the Belgian frame in its four languages and the
national articles 37 I 1° and 2° of `countries/fr.yaml`.

### Guards

- `packages/regulatory-data/test/fines-follow-the-texts.test.ts` reads each
  text above in its archived copy (the directive in this file's quotes). It
  then checks the German and Portuguese frames for each class, the Portuguese
  deadline, and every verdict of the Belgian, French, Portuguese and German
  scope engines that names a fine. It also checks the national articles, the
  note on art. 34 in `countries/de.yaml`, the German country rules, the
  German, Portuguese and French transposition notes (the French one against
  both texts of the bill), the German transposition reference in its five
  languages and the directive's summary. No German verdict says
  « Höchstbußgeld ».
- `apps/web/test/fr-de-diagnostic-fines-follow-the-texts.test.ts` runs both
  diagnostics over every answer they offer. Every French verdict that names a
  fine gives the rule. Every German one gives the band's breaches, its cap,
  and the share above 500 million euros with its paragraphs. No German amount
  appears without the band's breaches, and no verdict offers an amount
  « oder » a share. The federal administration's verdict keeps saying that
  § 65 does not apply to it.
- `apps/web/test/pt-diagnostic-fines-follow-the-rjc.test.ts` runs the
  Portuguese diagnostic over every answer it offers. The essential and both
  important verdicts give the fine of their alínea with « consoante o montante
  que for mais elevado », and no verdict names an amount and a share without
  it. It reads art. 61.º n.º 2 a) i) and b) i) in the archived RJC.
- `packages/regulatory-data/test/de-supervision-and-fines-follow-61-62-65.test.ts`
  used to check for the threshold only after the word « Höchstbußgeld ». It
  now checks after any fine that gives a share of the turnover.
- `packages/regulatory-data/test/transpositions-fines-follow-the-record.test.ts`
  refused any « OWiG » in the German note. The cause was a record of
  2026-07-26 that put the percentages « via § 30 Abs. 2 Satz 2 OWiG ». The
  test now refuses that citation and accepts only the two references the
  texts make.
- `apps/core-api/test/pt-emails-fines-the-higher-amount.test.ts` renders the
  reminder and the publication e-mail in its five locales, without a
  database, and reads the four bands in the archived RJC.

Mutation runs: each hunk of the change, put back alone, is caught by its
guard. 54 hunks in the data (38, then 12 for « oder Personenvereinigung »,
3 for the French note on obstruction and 1 for art. 37 II + III + IV),
6 in the e-mails, 9 in the diagnostics (3 of them Portuguese).

### Not done

- The German frame keeps the dash after each bold label, as its other lines do.
- The German diagnostic and scope engine name the first band and its
  breaches, not the other five. The frames of generated documents, the
  transposition note and reference and the national data give them all.
- `countries/fr.yaml` and `countries/be.yaml` quote the acts in `text_local`
  up to the turnover, without the rule that follows. They are quotes, not
  statements of the fine.
- The German locale of the QNRCS publication e-mail is written in English
  throughout.
- `scope/fr.yaml` cites other articles of the bill (12, 14, 17, 28 to 30)
  that this change did not check against the two texts.
- The same sweep finds fines given without a rule for other Member States.
  Each needs its own text read in full, in its own change. The Austrian
  diagnostic (`de-at-config.ts`, « bis zu 10 Millionen Euro oder 2 Prozent
  des weltweiten Jahresumsatzes »), the Austrian data and the Austrian
  reference line are fixed in #1292, against §§ 45 and 46 NISG 2026. The
  Italian scope engine gave « €10M oppure 2 % » and cited art. 38 c. 5 and 6
  for the fines of c. 9. It is fixed in #1281, with the other Italian
  surfaces of the same defect. Greece, Slovenia, the Netherlands, Hungary
  and Slovakia, each read in full, are fixed in #1293 and recorded in the
  file of each country. Latvia (Art. 46(1) and (2): the share only above
  EUR 500 million of turnover) and Poland (art. 73 ust. 4 gives no rule for
  the important entity, where ust. 3 gives one for the essential) were read
  and the data follows each.
- The pages and the dashboards' cards belong to the pages lane: #1289 for
  Belgium and France, and a German change to come in the words of the
  diagnostic.

## Defect: the Belgian and French surfaces gave fine maxima without the higher of the two amounts (found and fixed 2026-11-18)

<!-- meta: theme=sanctions; type=surface-inconsistency; date=2026-11-18; surfaces=ui,i18n,marketing,data; guard=apps/web/test/dashboard-sanctions-cards-give-both-classes-the-higher-amount.test.ts,apps/web/test/be-fr-fines-say-the-higher-amount.test.ts -->

Two texts give each class of entity, as its maximum fine, the higher of a
fixed amount and a share of the turnover:

| Country | Text | The important entities' fine |
|---|---|---|
| Belgium | act of 26 April 2024, art. 59, 4° and 5° (official German version, `belgium.md`) | "500 bis 7.000.000 EUR oder 1,4 Prozent des gesamten weltweiten Jahresumsatzes [...], wobei der höhere Betrag maßgeblich ist" |
| France | the Résilience bill, art. 37, 1° and 2°, in the Senate's text and in the Assembly's of 10 November 2026 (`docs/research/eur-lex/fr-pjl-resilience-senat-tas24-078.txt`, `docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt`) | "ne peut excéder sept millions d’euros ou 1,4 % du chiffre d’affaires annuel mondial total, hors taxes, de l’exercice précédent [...], le montant le plus élevé étant retenu" (the Senate's text writes "7 millions") |

On 2026-11-18 the two countries' dashboards gave that rule on the essential
entities' line of their sanctions card and not on the important entities'
line, in each of their 22 languages:

| Card, important entities | Said | Says now |
|---|---|---|
| CyFun (`app.dashboard.cyfun.sanctions.importantBody`) | « Tot 7 M€ of 1,4% van de totale wereldwijde jaaromzet. Art. 59, 4°. » | « Tot 7 M€ of 1,4% van de totale wereldwijde jaaromzet (het hoogste van beide). Art. 59, 4°. » |
| ReCyF (`app.dashboard.recyf.sanctions.importantBody`) | « Jusqu'à 7 M€ ou 1,4 % du chiffre d'affaires annuel mondial. À confirmer à la promulgation. » | « Jusqu'à 7 M€ ou 1,4 % du chiffre d'affaires annuel mondial (le montant le plus élevé). À confirmer à la promulgation. » |

In the 21 other languages of each card, the reading now ends with the words
the essential line of the same card already used in that language, such as
« whichever is higher », « je nachdem, welcher Betrag höher ist » or « a
kettő közül a magasabb ». The other cards were read as well. QNRCS
(Portugal) gives the rule on both lines, as RJC art. 61.º n.º 2 a) i) and b)
i) do ("consoante o montante que for mais elevado", `portugal.md`); Misure
ACN (Italy) on both, as art. 38 c. 9 lett. a) and b) of D.Lgs. 138/2024 do
(`italy.md`); ENS (Spain) on both, as Article 34(4) and (5) of the directive
do. KSC (Poland) gives it to the essential entities only, as art. 73 ust. 3
and 4 do (`apps/web/test/pl-what-the-act-says.test.ts`). § 65 BSIG
(Germany) is not written that way: a cap, and above EUR 500 million of total
turnover a share of it (`germany.md`, « § 65 in full »), so the
IT-Grundschutz card is not part of this correction.

The pages gave the two amounts joined by « or » and nothing else, or gave the
rule to the essential entities and not to the important ones in the same
answer. Sixteen passages in ten files:

| Surface | Said | Says now |
|---|---|---|
| `/be/essentiele-belangrijke-entiteiten`, the answer on fines | « [...] of 2% van de totale wereldwijde jaaromzet, het hoogste bedrag is bepalend, [...] (art. 59, 5°). Voor belangrijke entiteiten is dat 500 euro tot 7 miljoen euro of 1,4% (art. 59, 4°). » | « [...] Voor belangrijke entiteiten is dat 500 euro tot 7 miljoen euro of 1,4%, en ook daar is het hoogste bedrag bepalend (art. 59, 4°). » |
| `/be/essentiele-belangrijke-entiteiten`, the list | « tot 10 miljoen euro of 2% van de wereldwijde jaaromzet voor essentiële entiteiten (art. 59, 5°); tot 7 miljoen euro of 1,4% voor belangrijke entiteiten (art. 59, 4°). » | « [...] (art. 59, 5°), tot 7 miljoen euro of 1,4% voor belangrijke entiteiten (art. 59, 4°), telkens het hoogste bedrag. » |
| `/be/incident-melding-ccb`, the list | « (tot 10 miljoen euro of 2% voor essentiële entiteiten, art. 59, 5°; tot 7 miljoen euro of 1,4% voor belangrijke entiteiten, art. 59, 4°) » | « (tot 10 miljoen euro of 2% voor essentiële entiteiten, art. 59, 5°, en tot 7 miljoen euro of 1,4% voor belangrijke entiteiten, art. 59, 4°, telkens het hoogste bedrag) » |
| `/fr-be/entites-essentielles-importantes`, the answer on fines | « [...] le montant le plus élevé étant retenu, [...] (art. 59, 5°). Pour les entités importantes, elle va de 500 euros à 7 millions d'euros ou 1,4 % (art. 59, 4°). » | « [...] Pour les entités importantes, elle va de 500 euros à 7 millions d'euros ou 1,4 %, le montant le plus élevé étant là aussi retenu (art. 59, 4°). » |
| `/fr-be/entites-essentielles-importantes`, the list | « jusqu'à 10 millions d'euros ou 2 % du chiffre d'affaires annuel mondial pour les entités essentielles (art. 59, 5°) ; jusqu'à 7 millions d'euros ou 1,4 % pour les entités importantes (art. 59, 4°). » | « [...] (art. 59, 5°), jusqu'à 7 millions d'euros ou 1,4 % pour les entités importantes (art. 59, 4°), le montant le plus élevé étant retenu dans les deux cas. » |
| `/fr-be/notification-incident-ccb`, the list | « (jusqu'à 10 millions d'euros ou 2 % pour les entités essentielles, art. 59, 5° ; jusqu'à 7 millions d'euros ou 1,4 % pour les entités importantes, art. 59, 4°) » | « ([...], art. 59, 5°, et jusqu'à 7 millions d'euros ou 1,4 % pour les entités importantes, art. 59, 4°, le montant le plus élevé étant retenu dans les deux cas) » |
| `/fr/entites-essentielles-importantes` and `/fr/faq`, the answer on sanctions; the French fiche, the same answer | « jusqu'à 10 M€ ou 2 % du chiffre d'affaires mondial pour les entités essentielles, 7 M€ ou 1,4 % pour les entités importantes. » | « [...] 7 M€ ou 1,4 % pour les entités importantes, le montant le plus élevé étant retenu dans les deux cas. » |
| `/fr/entites-essentielles-importantes`, the list | « jusqu'à 10 M€ ou 2 % du CA mondial (EE) ; 7 M€ ou 1,4 % (EI). » | « jusqu'à 10 M€ ou 2 % du CA mondial (EE), 7 M€ ou 1,4 % (EI), le montant le plus élevé étant retenu dans les deux cas. » |
| `/fr/notification-incident-anssi`, the list | « les amendes (10 M€ / 2 % pour les EE, 7 M€ / 1,4 % pour les EI) relèvent d'une commission des sanctions [...] » | « les amendes (10 M€ ou 2 % pour les EE, 7 M€ ou 1,4 % pour les EI, le montant le plus élevé étant retenu dans les deux cas) relèvent d'une commission des sanctions. Ces chiffres restent provisoires jusqu'à la promulgation. » |
| English page of Belgium (`countries-seo.ts`), the overview | « Fines mirror the directive: up to EUR 10M / 2% for essential and EUR 7M / 1.4% for important entities. » | « Fines mirror the directive: up to EUR 10M or 2% for essential and EUR 7M or 1.4% for important entities, whichever is higher in each case. » |
| English page of Belgium, the answer on fines | « [...] (whichever is higher); important entities up to EUR 7 million or 1.4%. » | « [...] (whichever is higher); important entities up to EUR 7 million or 1.4%, whichever is higher. » |
| English page of France, the enforcement paragraph | « administrative fines of up to EUR 10M or 2% of turnover. » | « administrative fines of up to EUR 10M or 2% of turnover, whichever is higher. » |
| English page of France, the answer on fines | « Administrative fines of up to EUR 10M or 2% of global annual turnover, imposed by the commission des sanctions » | « Administrative fines of up to EUR 10M or 2% of global annual turnover for an essential entity and EUR 7M or 1.4% for an important one, whichever is higher in each case, imposed by the commission des sanctions » |
| `/nis2-fines`, the France card | « (EUR 10M or 2%, EUR 7M or 1.4%) » | « (EUR 10M or 2%, EUR 7M or 1.4%, whichever is higher in each case) » |

The German-language Belgian page (`/de-be`) already said « jeweils der höhere
Betrag ».

The guards: `apps/web/test/dashboard-sanctions-cards-give-both-classes-the-higher-amount.test.ts`
finds every dashboard's sanctions lines by their keys and reads them in their
22 languages, the quoted national text and the reading after it. A line whose
text gives the rule says it in both; the Polish important entities' line says
it in neither; the German card is listed and not read; a new country's card
fails until its text's rule is written in the guard.
`apps/web/test/be-fr-fines-say-the-higher-amount.test.ts` reads the Belgian
pages in Dutch, French and German, the French pages, the Belgian diagnostic,
the two fiches, the two English pages and the France card of `/nis2-fines`,
code with its comments blanked. Each clause that gives 10 million with 2 %, or
7 million with 1.4 %, is cut at each amount, and each piece says the higher
one applies, unless a later piece says it of each (« telkens », « jeweils »,
« dans les deux cas », « in each case »). A clause on Article 34 of the
directive is the directive's floor and is not read. Each surface has a minimum
number of maxima read, measured that day.

Mutation runs, each file restored and checked by md5 afterwards. The
dashboards' guard caught 12 of 12: the rule removed from the quoted text of
each corrected card, from a reading, and from the quoted text of a locale
whose reading keeps its own; removed from the Italian, Portuguese and Spanish
cards; planted on the Polish line, in English and in Polish; a card the guard
does not list; a card missing a language. Four controls pass: a reworded
article reference, the Swedish « Som högst » (« at most ») on the Polish
line, a reworded provisional note, and the German card's essential line
without its clause, which the guard does not read. The pages guard caught 14
of 14: the rule removed from the Belgian answer and list, the French-Belgian
answer, the French FAQ and incident pages, the French fiche, the English
pages of both countries (twice each) and the France card of `/nis2-fines`;
« jeweils » removed from the German-language Belgian page, so that the rule
covers one class only; a fine sentence without it planted in the Belgian
diagnostic; the French FAQ page left with fewer maxima than its minimum.
Three controls pass: a clause on Article 34 of the directive, « in beide
gevallen » in place of « telkens », and « je nachdem, welcher Betrag höher
ist » in place of « der höhere Betrag ».

**Merged into the rewritten French sentences, 2026-11-19.** Before this
change reached main, the other lane rewrote the French sanctions sentences of
the same surfaces from both texts of the bill (art. 31, 33 and 37: the
ANSSI's warning or order first, then the commission des sanctions). The merge
keeps those sentences and gives the rule with their amounts: « 7 M€ ou 1,4 %
pour les entités importantes, le montant le plus élevé étant retenu dans les
deux cas » on the two French pages and in the French fiche, « 10 M€ ou 2 %
pour les EE, 7 M€ ou 1,4 % pour les EI, le montant le plus élevé étant retenu
dans les deux cas » on the incident page, and « EUR 7M or 1.4% for important
ones, whichever is higher in each case » twice on the English page of France.
The rows above quote the sentences as this change first wrote them.





## Defect: fines given as « amount or share » without saying which of the two applies (fixed 2026-11-19)

<!-- meta: theme=sanctions; type=law-misread,surface-inconsistency; date=2026-11-19; surfaces=ui,marketing,data,prompt; guard=apps/web/test/fines-say-which-amount-applies.test.tsx -->

Article 34(4) and (5) of the directive require each Member State to provide,
for an infringement of Article 21 or 23, fines "of a maximum of at least EUR
10 000 000 or of a maximum of at least 2 % of the total worldwide annual
turnover" for essential entities, and EUR 7 000 000 or 1,4 % for important
ones, "whichever is higher". Each language version says which of the two
amounts applies, in its own words. Of the acts the fiches cite, nine say it for both classes. Art. 73
ust. 4 of the Polish act gives the important entity's two amounts with no rule
between them, where ust. 3 says it for the essential one. The German act opens
the share only above EUR 500 million of total turnover (§ 65 Abs. 6 and 7
BSIG). The Slovenian act gives a band (Arts. 52(1) and 53(1) ZInfV-1).

Many surfaces gave the pair bare: « up to EUR 10M or 2% ». Read as two
ceilings, the lower of which applies, it gives an essential entity under EUR
500 million of turnover a maximum of 2 % of its turnover (EUR 400 000 at EUR 20
million) instead of EUR 10 million.

| Language version of Article 34(4) | Closing words | Archive |
|---|---|---|
| en | "whichever is higher" | `nis2-en.txt` |
| fr | "le montant le plus élevé étant retenu" | `nis2-fr.txt` |
| it | "se tale importo è superiore" | `nis2-it.txt` |
| pl | "przy czym zastosowanie ma kwota wyższa" | `nis2-pl.txt` |
| de | "je nachdem, welcher Betrag höher ist" | `nis2-de.txt` |
| nl | "afhankelijk van welk bedrag hoger is" | `nis2-nl.txt` |
| pt | "consoante o montante que for mais elevado" | `nis2-pt.txt` |
| es | "optándose por la de mayor cuantía" | `nis2-es.txt` |
| hr | "ovisno o tome koji je iznos veći" | `nis2-hr.txt` |
| el | "ανάλογα με το ποιο είναι υψηλότερο" | `nis2-el.txt` |

| Country | Provision | What it says | Read in |
|---|---|---|---|
| France | bill, art. 37 I, both texts | "le montant le plus élevé étant retenu", for each class | `fr-pjl-resilience-senat-tas24-078.txt`, `fr-pjl-resilience-an-seance-2026-11-10.txt` |
| Belgium | law of 26 April 2024, art. 59, 4° and 5° | "le montant le plus élevé étant retenu"; "afhankelijk van welk bedrag het hoogst is" | `be-loi-nis2-2024-04-26-fr.txt`, `be-wet-nis2-2024-04-26-nl.txt` |
| Luxembourg | art. 26(4) and (5) | "le montant le plus élevé étant retenu" | `luxembourg.md` |
| Austria | NISG 2026, § 45 Abs. 2 and 3 | "je nachdem, welcher Betrag höher ist" | `at-nisg-2026.txt` |
| Croatia | ZKS, čl. 101 and 102 | "ovisno o tome koji je iznos veći" | `hr-zks-nn-14-2024.txt` |
| Greece | ν. 5160/2024, άρθρο 26 §§ 4 and 5 | "ανάλογα με το ποιο είναι υψηλότερο" | `gr-n-5160-2024.txt` |
| Italy | D.Lgs. 138/2024, art. 38 c. 9 lett. a) and b) | "se tale importo è superiore" | `it-dlgs-138-2024.txt` |
| Netherlands | Cbw, art. 80 lid 3 and art. 87 lid 3 | "indien het laatstbedoelde bedrag hoger is" | `nl-cbw-stb-2026-187.txt` |
| Poland | art. 73 ust. 3 | "przy czym zastosowanie ma kwota wyższa", the essential entity only; ust. 4 has no rule | `pl-uksc-nowelizacja-dzu-2026-252.txt` |
| Portugal | RJC, art. 61.º n.º 2 and art. 62.º n.º 2, both classes in each | "consoante o montante que for mais elevado" | `pt-dl-125-2025.txt` |
| Germany | BSIG, § 65 Abs. 6 and 7 | the share only above EUR 500 million of total turnover (section of 2026-11-18 in `germany.md`) | |
| Slovenia | ZInfV-1, Arts. 52(1) and 53(1) | a band, « od 0,5 % do 2 % … vendar ne manj kot 10.000 eurov in ne več kot 10.000.000 eurov, odvisno od tega, kateri znesek je višji »; the act does not say how the closing words combine with the ceiling (`slovenia.md`, "Penalties") | `si-zinfv-1-2025.txt` |

| Surface | Said | Says now |
|---|---|---|
| The fines card of the country fiches (`localized-country-page.tsx`), 25 tiers of 10 countries in 8 languages | « jusqu'à 10 M€ ou 2 % du CA mondial » | the same, then the act's rule in the fiche's language, from a field of the tier (`higherOfTheTwo`); the Polish important entity unchanged; a language without the words fails the build |
| The Slovenian fiche: its card, its notes and its FAQ | « do 10 milijonov EUR » on the card; the bands without their closing words; a comment that the fine is « never more than EUR 10 million » | the act's band on the card (`bandText`), closing words included, in the notes and the FAQ; no single maximum |
| The English Slovenian page: fines cards, enforcement note, FAQ | « Up to EUR 10 million or 2% of total annual turnover, set in Slovenia as a band » | the band, with the act's closing words quoted |
| The software comparison page, 8 languages, its budget answer and its link to the fines page | « in most member states NIS2 fines go up to EUR 10M or 2% of worldwide turnover » | the rule in each language: « whichever is higher », « o, se superiore, al 2 % », « o, si es mayor, al 2 % »… |
| The fine calculator: French description, class cards, FAQ (important entity) | « National maximum of at least EUR 10M / 2% » | « … EUR 10M or 2% of turnover, whichever is higher » |
| The scope checker's two verdicts | « fines whose national maximum is at least EUR 10M or 2% of worldwide turnover » | the same, « whichever is higher » |
| The scope checker's page: its answer on penalties and its explanation of the two classes | the important entity's pair bare in the answer, both pairs in the explanation | the rule after each pair |
| The fines page (`/nis2-fines`): its description, its introduction and two answers | both pairs bare in the description and in the answer on the two classes, the essential entity's in the introduction, the important entity's in the answer on the amounts | the rule after each pair, or once after the two pairs of one sentence |
| The English country pages, the sentence on Article 34 under the fines cards | « at least EUR 10 million or 2% … and of at least EUR 7 million or 1.4% for important ones » | the same, « whichever is higher in each case » |
| NIS2 vs NIST CSF and NIS2 vs DORA (4 languages each), NIS2 vs ISO 27001 (table, FAQ, summary), the link at the foot of the three | the pair bare | the rule in each language |
| The board-training page, en, fr, pl | the pair bare | the rule |
| `/pt/registo-myciber` (banner, fines item), the `/pt` landing (banner, two cards), the Portuguese fiche's FAQ | the serious and very serious pairs bare | « Em ambos os casos » or « Em todos os casos, aplica-se o montante que for mais elevado » |
| `/pt/entidades-essenciais-importantes`, the maximum fine of each class | « Até 10 M€ ou 2 % do volume de negócios mundial » | the same, « consoante o montante que for mais elevado » |
| The Portuguese fiche, each tier's note on serious breaches (art. 62.º) | « de € 1 250 a € 5 000 000 ou 1 % », « de € 875 a € 3 500 000 ou 0,7 % », each after a very serious breach that gave the rule | the rule after each: art. 62.º n.º 2 gives it to both classes |
| `/de-at`, the Austrian fiche's FAQ, the English Austrian page (enforcement note, FAQ) | the important entity's pair bare | « je nachdem, welcher Betrag höher ist », « whichever is higher » |
| The English Dutch and Portuguese pages, the Dutch fiche's FAQ | the pair bare, or the rule for one class only | the rule for each class |
| The national mappings of Finland, Lithuania, Romania, Bulgaria, Sweden and Slovenia (`text_summary`) | the pair bare, or the Slovenian band as « at most EUR 10 million » | the rule, quoted in each `text_local`; for Slovenia the closing words |
| The training courses (`marketing/training`): 39 courses in 8 languages, and the authoring guide | 100 pairs with no rule, in 59 files: 70 in a quiz (answers, options, explanations), 30 in a deck, a README or the guide, its example « €10M / 2% » among them; « (je nach höher) » in the tables of two German courses | the rule after each pair, in the words of the directive's language version or of the national act; the guide asks every author for it. The Slovenian course is unchanged: it quotes the bands of Arts. 52(1) and 53(1) without their closing words, as `slovenia.md` decided for it |

**Guard:** `apps/web/test/fines-say-which-amount-applies.test.tsx` reads each
act's words in its archive and each language version's in the directive's;
checks every tier that gives a ceiling and a share (the rule or a threshold,
or the Polish important entity), and reads each tier's note sentence by
sentence; renders each fiche whose tiers carry the rule; reads the pages
above, the fines page outside its Italy card (whose rule comes before its
pairs, and which `it-fines-keep-the-higher-amount-and-the-public-administrations.test.ts`
reads) and the English pages of ten countries for every « amount or share »
pair; quotes the Slovenian bands; and pins the six mapping summaries. Germany
and Poland keep their own guards: § 65 BSIG opens the share only above a
turnover, and art. 73 ust. 4 gives the important entity no rule. A pair
passes when the rule closes its own sentence, or a later sentence that gives
no pair of its own (« Em ambos os casos, … »). A first version passed any
pair that a rule followed within 420 characters, so the rule of the next
class's sentence covered a pair that had none: the Portuguese notes passed it.
It reads every course the same way, each string of a quiz and each paragraph,
list item and table cell of a deck, so that the rule in the next cell does not
cover this one, and checks that the guide asks for the rule. Three mutation
runs removed or altered the rule in 56 places, one at a time (37 on the
pages, the fiches and the mappings, 19 in the courses), and the guard failed
on each; ten controls passed (the rule in other words, four times; an amount
with no share, twice; one rule after two pairs, twice; the rule in a later
sentence that gives no pair; a comment). The page controls of the first run
were run again on the final guard.

**Not done in this change,** and both done the same day, each in its
country's record:

- Cyprus, art. 43Α(5): `cyprus.md` and the mapping quoted it up to « η
  σημαντική οντότητα ». The paragraph ends on the rule, as (4) does. Both are
  now quoted to their end and archived (`cyprus.md`, « Art. 43Α(5): the
  important entity's fine ends on the same rule »).
- Finland, § 38: only the essential entity's sentence was quoted. § 38(2)
  gives the others the same rule. It is now quoted and archived
  (`finland.md`, « § 38(2): the others' fine closes on the same rule »).

**The prompt lines, found the same day.** The line read at every generation
for an organisation of Cyprus, Finland or Estonia gave the rule after the
essential entity's pair and left the important entity's bare. The Estonian
one read « up to EUR 10,000,000 or 2 % of the essential entity's own
worldwide annual turnover of the previous financial year, whichever is
higher, and up to EUR 7,000,000 or 1.4 % for an important entity (§ 18²(2),
§ 18³(2)) ». Each act gives the rule to both classes: art. 43Α(5) and § 38(2)
(archives above), and § 18³(2) of the Estonian act, which ends "olenevalt
sellest, kumb summa on suurem." (row of `estonia.md`). The three lines now
say it for both.

The guard reads every prompt line of the 25 countries that have a mapping:
23 pairs, each closed by its rule. It reads « the higher amount applying »,
the Luxembourg line's words, as the rule. Two lines give a pair with no rule
on purpose, and each must be found once: the Danish line that forbids
stating the directive's amounts as Danish law, and the Latvian line, whose
act opens the share only above EUR 500 million of turnover (Art. 46(1) and
(2), `latvia.md`). It also checks that `estonia.md` quotes § 18²(2) and
§ 18³(2) to their rule.

Mutations, one at a time, each file restored and checked by md5: the rule
removed from the Estonian, Cypriot, Finnish, Austrian and Romanian lines,
both Cypriot rules removed, the Danish line reworded, the Estonian record
cut before its rule. The guard failed on each (8 of 8). The rule in other
words (« the higher amount applying », « the higher of the two ») passed (2
of 2). Limit: a rule after the second pair of a sentence is read as closing
both, which is how the Luxembourg, Lithuanian, Maltese and Romanian lines
are written; so the first pair's rule, removed from a sentence that keeps
the second's, is not caught.



## Defect: the article on transpositions said the French bill had passed the Sénat alone, that Poland alone runs the incident clock from detection, gave § 33 BSIG without « oder erneut », and cited a Misure ACN measure by our catalogue's id (found and fixed 2026-11-20)

<!-- meta: theme=statute,incident,registration,supply-chain; type=status-error,overclaim,law-misread,wrong-citation; date=2026-11-20; surfaces=marketing,test,docs; guard=apps/web/test/transpositions-article-reads-the-texts.test.ts -->

Found while rewriting the em dashes of the article « NIS2 read in the official
gazettes » (`apps/web/src/lib/articles/nis2-transposition-divergences.ts`,
published on 2026-08-11 in six languages) and of the fiches of Italy, France,
Poland and Belgium: each sentence around a dash was read again against the
text it states. The Italian identifier was reported by the other session the
same day. Each paragraph of the article is also, word for word, in its
ratified source under `marketing/linkedin-2026-08-transpositions*.txt`
(`apps/web/test/articles-source-parity.test.ts`), so each correction is made
in both.

| Surface | It said | The text | Now |
|---|---|---|---|
| The French version, section on France, and its source | « Le projet de loi résilience a été adopté par le Sénat — texte n° 78 — et n'est pas encore promulgué. » | The Assemblée nationale adopted the bill at first reading on 17 November 2026, in a version different from the Sénat's (scrutin public n° 9916), and it is not promulgated. The French fiche (`apps/web/src/lib/countries/france.ts`) records both, from the Assemblée's dossier read on 2026-11-17 | « adopté par le Sénat (texte n° 78) puis, dans une autre rédaction, par l'Assemblée nationale en première lecture le 17 novembre 2026. Il n'est pas encore promulgué. » |
| The Polish version, section « Zegar incydentu », and its source | « To jedyny zweryfikowany przeze mnie kraj, który liczy w ten sposób »: Poland as the only country verified to run the 24 and 72 hours from detection | Slovenia, Art. 30(1) ZInfV-1: « v 24 urah po zaznavi pomembnega incidenta » (`slovenia.md`). Finland, § 11(2): « 24 tunnin kuluessa merkittävän poikkeaman havaitsemisesta » (`finland.md`). Both incident configs set `deadlineAnchor: "detection"` | « Tak samo liczą Słowenia i Finlandia » |
| The German version, section on Germany, and its source | « § 33 Abs. 1 BSIG gibt drei Monate ab dem Tag, an dem eine Einrichtung erstmals in den Anwendungsbereich fällt », then « wer das Stichtagsdatum für alle anzeigt, sagt der Hälfte seiner Kunden etwas Falsches, in beide Richtungen » | § 33 Abs. 1 BSIG: « spätestens drei Monate, nachdem sie erstmals oder erneut als eine der vorgenannten Einrichtungen gelten » (`docs/research/eur-lex/de-bsig-2025-par-33.txt`). No source gives a share of customers, and a fixed date errs one way: it tells an entity that comes into scope later that it is late | « erstmals oder erneut »; « sagt jeder Einrichtung, die erst später hinzukommt, sie habe die Frist versäumt » |
| All six versions, section on the supply chain, and their six sources | « (Misure ACN GV.SC-07.R1) » for the supplier's access to data and intellectual property, weighted by criticality | Det. ACN 379907/2025, Allegato 1 and Allegato 2, identical: misura GV.SC-07, punto 1: « è valutato e documentato il rischio associato alle forniture. A tal fine, sono valutati almeno: […] b) l'accesso del fornitore alla proprietà intellettuale e ai dati anche sulla base della loro criticità ». The Allegati number points and letters; « .R1 » is the id of Reglyze's control catalogue and appears in neither (`docs/research/eur-lex/it-det-acn-379907-2025-allegato-1.txt`, `-allegato-2.txt`) | « (Misure ACN, GV.SC-07, punto 1, lettera b) », in the Allegati's own words in every language |
| The article's call to action and its Polish and Croatian review banners; the articles index (six titles, three descriptions); the fiches of Italy, France, Poland and Belgium (statuses and source titles) | em dashes | none | colons, commas and parentheses; the French fiche names its framework « ReCyF (Référentiel Cyber France) », as the title page of version 2.5 does |

- **The guard** `apps/web/test/transpositions-article-reads-the-texts.test.ts`
  reads every string of the article in its six languages. Where the article
  says the Sénat adopted the bill, it must say the Assemblée nationale did
  too, while the French fiche records that vote. No paragraph about the
  detection clock may claim exclusivity while another country's incident
  config runs from detection, and each country the Polish paragraph names as
  counting the same way must have that config. A sentence that gives § 33
  with « erstmals » must say « erstmals oder erneut », as the stored § 33
  does. No web code (comments excluded) and no source of the article may
  give a Misure ACN id in the catalogue's « .Rn » form; the two stored
  Allegati carry none, and the measure the article cites is checked in both.
  The article, its sources, the articles index and the four fiches carry no
  em dash. A mutation run put each old wording, or a plausible slip, back one at a time, in the article, a source, a fiche, a stored Allegato and the build of the incident configs the web reads: the guard caught all 12, and stayed green on 3 controls (the catalogue's id in a comment, the two countries named in the other order, « the only » in a sentence that is not about the clock).
- **Sources read:** the French fiche and the Assemblée's text of the sitting
  of 10 November 2026 as stored
  (`docs/research/eur-lex/fr-pjl-resilience-an-seance-2026-11-10.txt`);
  Art. 30(1) ZInfV-1 and § 11(2) of the Finnish act as recorded in
  `slovenia.md` and `finland.md`; § 33 BSIG and the two Allegati as stored.
- **Not changed:** the article keeps its date of publication, 11 August
  2026; its `dateModified` is 20 November 2026. The Croatian and Polish
  review banners still say no native speaker has ratified those versions.

## Defect: the last public pages said more than the texts, on the Dutch threshold, the right of access and llms.txt (found and fixed 2026-11-20)

<!-- meta: theme=incident,governance; type=law-misread,overclaim,status-error,surface-inconsistency; date=2026-11-20; surfaces=marketing,test; guard=apps/web/test/public-pages-say-what-the-code-and-the-texts-say.test.tsx,apps/web/test/trust-service-24-hours-keep-their-condition.test.ts -->

Found while rewriting the em dashes of the last public pages: each sentence
around a dash was read against the text it describes. The Dutch threshold was
then looked for on every Dutch page.

| Surface | It said | The text | Now |
|---|---|---|---|
| `/nl-nl` (text and structured data), `/nl-nl/veelgestelde-vragen`, `/nl-nl/incident-melden` (text and structured data), `/nl-nl/msp-cyberbeveiliging-nederland` | the significant-incident threshold did not exist yet: « De drempel bestaat nog niet » (a heading), « Dat is nog niet vastgesteld », « Voor de meeste sectoren staat dat nog niet vast », « De vragen van uw klanten hebben nog geen gepubliceerd antwoord », and whoever names a Dutch threshold « leest iets voor wat er niet is » | art. 23 lid 1 Cbb: « Bij regeling van Onze Minister die het aangaat, na overleg met Onze Minister, kunnen de criteria worden vastgesteld op basis waarvan wordt bepaald of sprake is van een significant incident ». Three ministers have done so: the Cyberbeveiligingsregeling IenW (Stcrt. 2026, 24093), one article per sector or subsector from art. 15 to art. 28, art. 20 for instance: « Een incident is voor essentiële entiteiten en belangrijke entiteiten in de sector drinkwater significant: a. voor drinkwaterbedrijven [...] als aan 10.000 aansluitingen of meer voor een periode van zes uur of langer geen drinkwater geleverd kan worden »; the Cyberbeveiligingsregeling sector overheid (Stcrt. 2026, 27679), art. 6 « drempelwaarden meldplicht »; the Cyberbeveiligingsregeling voor de zorg (Stcrt. 2026, 28763), art. 2.2 « Criteria significante incidenten ». The NCSC: « De drempelwaarden voor een melding verschillen per sector. Deze zijn per departement uitgewerkt in ministeriële regelingen » (`netherlands.md`) | the threshold differs per sector; the three regulations are named as published, each with the thresholds for its sectors; the pages state no number and send the reader to the regulation of their sector |
| `/nl-nl`, `/nl-nl/veelgestelde-vragen`, `/nl-nl/incident-melden` (text and structured data) | « Alleen voor digitale infrastructuur geldt al een Europese uitvoeringsverordening », « Alleen waar Europese uitvoeringshandelingen dat al invullen [...] digitale infrastructuur [...] ligt de maatstaf vast » | Implementing Regulation (EU) 2024/2690, Art. 1: eleven categories, « DNS service providers, TLD name registries, cloud computing service providers, data centre service providers, content delivery network providers, managed service providers, managed security service providers, providers of online market places, of online search engines and of social networking services platforms, and trust service providers », for which it « further specifies the cases in which an incident shall be considered to be significant »; art. 4 Cbb names the same eleven. Internet exchange points and electronic communications, in the digital infrastructure sector of Annex I of the directive, are not among them; managed (security) services and the Annex II providers are. For those entities, art. 23 lid 2 Cbb lets the minister concerned set « naast de hiervoor bedoelde specificaties in uitvoeringshandelingen, aanvullende criteria », by regeling or, for a specific entity, by besluit. « Alleen » was wrong twice: these are not the only entities with a threshold, and theirs may be supplemented | « de elf digitale categorieën van Uitvoeringsverordening (EU) 2024/2690 », the words of the Dutch fiche (`lib/countries/netherlands.ts`), without « alleen », and the minister's power under art. 23 lid 2 Cbb, by both routes |
| `/nl-nl/veelgestelde-vragen`, `/nl-nl/incident-melden` | « Aanbieders van een vertrouwensdienst melden onverwijld of, als dat niet mogelijk is, binnen 24 uur » | art. 27 lid 2 Cbw: « als dat incident gevolgen heeft voor de verlening van haar vertrouwensdienst » | the condition, in the act's words |
| The guard of 2026-11-17 (section above) | read « verleners van vertrouwensdiensten » and « entiteit die een vertrouwensdienst aanbiedt » only, so the two sentences went unread | – | it reads « aanbieder » and « verlener », in the singular and the plural, and the English order « providers of trust services »; the Dutch diagnostic's « verlening van die dienst » counts as the condition it is |
| `/nl-nl/veelgestelde-vragen` | the act puts no duty of care on an external provider; « Andere landen kennen dat wel », Croatia being the example | čl. 35. st. 2. ZKS (NN 14/2024): « Za provedbu samoprocjene kibernetičke sigurnosti važni subjekti mogu koristiti i vanjskog davatelja takve usluge. » The Croatian act lets an important entity use an external provider for its self-assessment; the duty stays the entity's | what the Croatian act allows, and that the Dutch act has no comparable provision (the Cbw holds no « extern », « derde partij » or « uitbested ») |
| `/auto-scoping-bot` | « Under GDPR Article 15 you can also request a copy of any data we have captured about your organisation » | Regulation (EU) 2016/679, Art. 15(1): « The data subject shall have the right to obtain from the controller confirmation as to whether or not personal data concerning him or her are being processed »; Art. 15(3): « The controller shall provide a copy of the personal data undergoing processing. »; Art. 4(1): the data subject is « an identified or identifiable natural person ». An organisation has no such right | the right of the person whose personal data the pages held |
| `llms.txt` | the CRA: « most products self-certify under Module A » | Regulation (EU) 2024/2847 gives no share of products per class (« Defect: the CRA pages promised Module A to most products [...] », 2026-11-14, above) | the product's class decides the conformity assessment route (Art. 32) |
| `llms.txt` | the Article 20 training, « train and keep a record for the board, as the directive requires » | Art. 20(2): the members of the management bodies « are required to follow training »; Art. 20 asks for no record | the training of Art. 20(2); the record is what the product keeps |

- **Not verified, and not said:** whether the other ministers (Economische
  Zaken, Klimaat en Groene Groei, Landbouw, Financiën) have set thresholds.
  A title search of the official publications on 2026-11-20 found no other
  regulation under art. 23 Cbb, which proves nothing either way, so the pages
  say neither that the others have one nor that they lack one.
- **Sources read:** Regulation (EU) 2016/679 (GDPR), OJ L 119, 4.5.2016,
  p. 1, in English, Articles 4(1) and 15 read in full on 2026-11-20 from the
  Publications Office (`https://publications.europa.eu/resource/celex/32016R0679`);
  Implementing Regulation (EU) 2024/2690 in English as stored, and its
  Article 1 in Dutch from the same source (`.../celex/32024R2690`); the
  Cyberbeveiligingsbesluit (Stb. 2026, 189), article 23 and its explanatory
  note on article 23, read in full on 2026-11-20 in the official XML
  (`https://zoek.officielebekendmakingen.nl/stb-2026-189.xml`, sha256
  `fca2f201922bafccdb9b2baefdbd904ca5b75244e3f6f0e719335cc73a2d941c`); the
  three regulations in the official XML of the Staatscourant, the same day
  (`stcrt-2026-24093.xml`, published 2026-07-13, in force with the Cbw by its
  art. 29; `stcrt-2026-27679.xml`, published 2026-08-05;
  `stcrt-2026-28763.xml`, published 2026-08-14, in force the next day by its
  art. 4.1); the Cbw and the ZKS as stored. Stored from these readings, word
  for word: `docs/research/eur-lex/nl-cbb-stb-2026-189-art-23.txt` and the
  three excerpts `nl-regeling-{ienw,overheid,zorg}-stcrt-2026-*-excerpt.txt`
  (each regulation's threshold article and citation title). The GDPR and the
  Dutch version of the implementing regulation are not stored in this
  repository.



## Defect: national surfaces gave the management ban without the condition their acts attach to it (found and fixed 2026-11-19)

<!-- meta: theme=sanctions; type=law-misread,overclaim; date=2026-11-19; surfaces=data,prompt,ui,doc-gen,marketing,docs; guard=apps/web/test/management-ban-keeps-its-conditions.test.ts -->

Article 32(5) of the directive, read in `docs/research/eur-lex/nis2-en.txt`,
opens the temporary ban on a manager of an essential entity only at the end of
a sequence: "Where enforcement measures adopted pursuant to paragraph 4, points
(a) to (d) and (f), are ineffective, Member States shall ensure that their
competent authorities have the power to establish a deadline by which the
essential entity is requested to take the necessary action to remedy the
deficiencies or to comply with the requirements of those authorities. If the
requested action is not taken within the deadline set, Member States shall
ensure that their competent authorities have the power to:". Point (b) is the
ban. It lasts only as long as the deficiency: "Temporary suspensions or
prohibitions imposed pursuant to this paragraph shall be applied only until the
entity concerned takes the necessary action to remedy the deficiencies or
comply with the requirements of the competent authority for which such
enforcement measures were applied."

Every act read here keeps a condition. Most keep the directive's sequence;
Finland and Sweden set their own. Surfaces of ten countries gave the ban as a
power the authority holds at will, most often from a mapping row that quoted
the point of the ban without the sentence that opens it. A reader learnt that a
manager could be barred for a first breach.

| Country | The act's condition | What gave the ban without it | Record |
|---|---|---|---|
| Finland | § 32(1) of Kyberturvallisuuslaki 124/2025: a person who "on toistuvasti ja vakavasti rikkonut 10 §:ssä säädettyjä velvollisuuksia", after a warning and "kohtuullinen määräaika" to correct, "kuitenkin enintään viisi vuotta" | the fiche, two sentences of the English page, `fi.yaml` | `finland.md`, 2026-11-19 |
| Sweden | 4 kap. 6 § of SFS 2025:1506: an order "inte har följts", a serious breach, caused "uppsåtligen eller av grov oaktsamhet"; 7 §: the administrative court decides; 8 §: "lägst ett och högst tre år" | the national reference in its six languages, `se.yaml` (quoted up to « om ») | `sweden.md`, 2026-11-19 |
| Latvia | Art. 45(5): "Ja subjekts nepilda saskaņā ar šā panta pirmo daļu uzliktos tiesiskos pienākumus" | the fiche, the English page, `lv.yaml` | `latvia.md`, row of Art. 45(5) |
| Bulgaria | чл. 27к, ал. 2: "За непредприемане на действията, определени по реда на чл. 23", or of чл. 27и, ал. 1, т. 1 to 4 and т. 6 | the prompt line, `bg.yaml` | `bulgaria.md` |
| Slovenia | Art. 46(3) of ZInfV-1: the measures ordered "niso bili učinkoviti", a deadline, not met ("v določenem roku"); Art. 46(4): only until the entity complies | three sentences of the English page, `si.yaml`, module 2 of the Slovenian Foundations course | `slovenia.md`, 2026-11-19 |
| Malta | reg. 31(9) of S.L. 460.41: ineffective measures, then "a period not being less than fifteen (15) working days"; 31(10): "If the requested action is not taken within the stipulated period in sub-article (9)" | the English page | `malta.md`, 2026-11-19 |
| Denmark | § 23, stk. 1 of LOV nr 434: measures of § 22, nr. 1-4 that "vist sig at være utilstrækkelige", a deadline, "Er tiltagene ikke foretaget inden for den fastsatte frist"; stk. 2: only until the entity acts | the fiche, two sentences of the English page, the prompt line, the national reference in its six languages, `dk.yaml` | `denmark.md`, 2026-11-19 |
| Luxembourg | Art. 22(5) of the loi du 5 mai 2026: measures that "sont inefficaces", a deadline, "Si la mesure demandée n’est pas prise dans le délai imparti" | `lu.yaml` | `luxembourg.md`, 2026-11-19 |
| Slovakia | § 29j ods. 4 of zákon 69/2018: an operator of a critical essential service that "nesplní povinnosť podľa odseku 1 písm. a) alebo písm. b), ani v dodatočnej lehote určenej vo výzve úradu" | `sk.yaml` | `slovakia.md`, 2026-11-19 |
| France | art. 37 V of the bill, two texts: a last resort if the breach persists after a fine (Sénat), or once the measures of art. 25 and 31 prove ineffective (Assemblée nationale, 17 November 2026) | the English page's answer on sanctions; its overview already gave both | `france.md` |

**Who reads what.**

- The prompt lines (`document_context`) are read at every generation of a
  document for an organisation of the country. Bulgaria's said « The competent
  authority may ask a court or another state body for a temporary ban on a
  natural person exercising managerial functions in an essential entity, never
  in an administrative body (чл. 27к, ал. 2 and 4). ». Denmark's gave the ban
  with its exclusion only. Both now open on the condition. The Swedish and
  Slovak lines already gave theirs.
- The national references are shown in the national requirements panel, in the
  reader's language, and their English version is printed in the fallback
  documents. Sweden's and Denmark's now give the condition in their six
  languages. Those of Poland, Czechia, Slovakia, Bulgaria and France already
  did.
- The fiches, the English pages and the course are public.
- No runtime code reads a quote or a summary of a mapping: the citation line
  reads only the article numbers, and they are unchanged. The quotes now run to
  the end of their sentence, and the loader test holds each one to its record
  word for word.

**Already right, read and left as they are:** the fiches of Bulgaria, France,
Hungary, Italy and Sweden; the English pages of Italy, Luxembourg, Sweden,
Bulgaria, Slovakia and Hungary, and the overview of the French one. Italy's
English page says « the incapacity to hold management functions », words the
guard does not read; it gives its condition.

**Guard.** `apps/web/test/management-ban-keeps-its-conditions.test.ts`:

- reads each act's condition in its archive (the directive, Finland, Bulgaria,
  Slovenia, Slovakia) or in its record (Sweden, Latvia, Malta, Denmark,
  Luxembourg);
- checks that each of the nine mappings quotes its condition in an Art. 32
  entry whose summary says it, and that every summary of every mapping that
  names a ban on a manager states a condition;
- reads every prompt line of every country, the English national reference of
  every country and every string of the English country pages, sentence by
  sentence. A sentence that names a ban on a manager must state a condition:
  where, when, if, once, after or unless. « Until » does not count: it gives
  the end of the ban, not what opens it. The French answer on sanctions passed
  on « until » alone in a first version of the guard;
- lets six sentences through by name, each with its reason: three exclusions on
  the English pages, the Swedish list of the supervisor's tools, the first
  sentence of the French reference, and the Czech reference, whose condition is
  a relative clause. Each must still be found once;
- pins the Swedish and Danish references in their six languages, the three
  fiches, and the slide and quiz question of the Slovenian course.

Mutations, one at a time, each file restored and checked by md5; the national
references after a rebuild of the package, whose build the web tests read:

| Surface | Mutations caught | Controls green |
|---|---|---|
| Prompt lines (Denmark, Bulgaria, Sweden, Slovakia), summaries (Finland, Latvia), the Swedish quote cut back to « om » | 7 of 7 | 2 of 2: a summary and a prompt line reworded |
| English pages: Slovenia, Malta, Finland, Latvia, Denmark and France made bare; a new bare sentence on the Slovak page; an allowed sentence reworded away | 8 of 8 | 3 of 3: a sentence reworded with its condition, a new sentence with one, an exclusion renumbered |
| The Finnish, Latvian and Danish fiches, the Slovenian slide and quiz, the Maltese record's period | 6 of 6 | |
| National references: Denmark in English and in Danish, Sweden in French, Poland left with « until » alone | 4 of 4 | 1 of 1 |

**Open:**

- Malta: sub-article (9) opens on the measures imposed « pursuant to
  sub-article (6) », which L.N. 89 of 2026 deleted with (7) and (8). Which
  measures it now refers to is not settled (`malta.md`).
- The guard reads the English words ban, bar, prohibit and disqualify, and the
  pinned words of the other languages. A ban written in other words escapes the
  generic check.
- No native reviewer has read the new sentences.

After the deploy, the Slovenian course `foundations-art20-management-body-sl`,
published in production, is reseeded: its quiz is in the database.



## Defect: the incident documents of managed service providers and digital providers never gave the criteria Implementing Regulation (EU) 2024/2690 sets for them (found 2026-11-21, fixed 2026-11-22)

<!-- meta: theme=incident,documents; type=scope-error; date=2026-11-22; surfaces=data,prompt,doc-gen; guard=packages/regulatory-data/test/ir-2024-2690-is-official.test.ts,apps/ai-service/test/ir-2024-2690-incident-criteria.test.ts -->

- **Source read on 2026-11-22:** Commission Implementing Regulation (EU)
  2024/2690 of 17 October 2024, OJ L, 2024/2690, 18.10.2024, CELEX
  32024R2690: articles 3, 4, 10 to 13 and 16, recital 30 and the closing
  formula, in the 22 languages Reglyze writes documents in. Fetched from the
  Publications Office (`http://publications.europa.eu/resource/celex/32024R2690`,
  requested with `Accept: application/xhtml+xml` and `Accept-Language` set to
  the language's ISO 639-2 code), which answers with its XHTML of the
  Official Journal,
  `http://publications.europa.eu/resource/cellar/28f15de8-8ce9-11ef-a130-01aa75ed71a1.<manifestation>/DOC_1`.
  Fetched twice that night: the two downloads are the same, byte for byte
  (table below).
- **Stored** as `docs/research/eur-lex/implementing-regulation-2024-2690-<language>.txt`:
  one line per paragraph or point (the Journal sets each point out as a
  two-cell table row, kept on one line), a line `=== <heading>` before each
  article, superscript ordinals as printed (`3.º`), footnote calls as `(n)`.
  The 18 languages not on file were added. The English, French, Italian and
  Polish files already on file were kept: every line of articles 3 to 14 of
  the new conversion is found in them, word for word.
- **Article 16 does not say that the regulation is directly applicable.** It
  sets the entry into force, nothing else. "This Regulation shall be binding
  in its entirety and directly applicable in all Member States." is the
  closing formula, printed after the last article in the act's final part
  (`fnp_1`, class `oj-final`, in all 22 files); the stored texts print it
  under article 16's heading. Cite it as the regulation's words, never as
  « article 16 »: a wording proposed on 2026-11-22 did, and was corrected
  before it reached a prompt.
- **Corrigenda, checked on 2026-11-22.** The Publications Office has four
  (CELEX `32024R2690R(01)` to `32024R2690R(04)`, none numbered (05) or (06),
  in any of the 22 languages), each in one language, and none touches
  articles 3, 4 or 10 to 13:
  - Polish, OJ L 2025/90225 of 12.3.2025, annex point 9.2(c)(xi)
    (`http://data.europa.eu/eli/reg_impl/2024/2690/corrigendum/2025-03-12/oj`);
  - Swedish, OJ L 2025/90331 of 16.4.2025, the title of article 5
    (`http://data.europa.eu/eli/reg_impl/2024/2690/corrigendum/2025-04-16/oj`);
  - Dutch, OJ L 2026/90675 of 7.8.2026, annex point 9.2(c)(viii)
    (`http://data.europa.eu/eli/reg_impl/2024/2690/corrigendum/2026-08-07/oj`);
  - Dutch, OJ L 2026/90973 of 13.11.2026, the opening words of annex point
    5.1.4 (`http://data.europa.eu/eli/reg_impl/2024/2690/corrigendum/2026-11-13/oj`).

  The stored texts are the Journal as first published: the Swedish title of
  article 5 and those annex points read there as before correction, and
  nothing in the repository quotes them. Where the English article 3(1)(a)
  says "direct financial loss", the Polish says "stratę finansową" and the
  Swedish "en ekonomisk förlust", without the word "direct"; no corrigendum
  changes either, and the blocks quote each as printed (the Polish block, and
  the substrate in a Swedish document).

| Language | Manifestation | sha256 of the XHTML |
|---|---|---|
| bg | `0001.03` | `a2a1268a7220bd5af209b1d5b046e3c66b156c2916230169ac0b416ac5b55ab1` |
| cs | `0002.03` | `f5df9afff6a3db8117645cec306781381e09ef0cfeace95784455d591b26c734` |
| da | `0003.03` | `072d76bb587bfeafa23f6bd3137caa056de6bca9d173487dd3e9b43cbb37efa9` |
| de | `0004.03` | `04ba44ecbce9a803d893f4bd4cbfeb22935bb19b0145f963f1c8a9d5cc51d378` |
| el | `0005.03` | `0b95208d5a36490552818beaf20acbbe1c370014eb036586a9ec14fd1eac7807` |
| en | `0006.03` | `1d10f42c31a2b3c6b929b4696a04093ee1d84a298c0c0437a22f8718a9ffb3cd` |
| es | `0007.03` | `65a0fc429b7f6597185b8bbc476a44a9afde374e1add8bb34327aab99459cf6f` |
| et | `0008.03` | `bda7b1f822c343e36d08f4c4c74d5907990633825c6f8961d69f0a25bfb68abb` |
| fi | `0009.03` | `ee843587e186bd2bc16cf261e15a0e066c1f96638234790fbe6ae706367b9485` |
| fr | `0010.03` | `646e9e14ace9a1f96826b0c77c1c108092044ebecb1ca3fc305164923052e207` |
| hr | `0012.03` | `7a3ceefd4ca4adf264e1cbd5d0b7693403667570755515a7a2ebbe2befede436` |
| hu | `0013.03` | `d7cc7d62bb630937dd88afe4922bbeaf50db08940e2fc81cec221833b70fb5ad` |
| it | `0014.03` | `ffa2393e8f6b9ada8193fbd9c2f89b454e7873a7dd49d2eb3aca5ead0e487110` |
| lt | `0015.03` | `27867526057609cb62d8d7cc53872895a5cbc1bf67a17c0251a2f06fd3cf82e1` |
| lv | `0016.03` | `dd1e9c61edeb5ad1d4fad52d594f1dc9f5d01968b5caf045266de717516449e5` |
| nl | `0018.03` | `72d516b9caab787e5a9db5e9471518b7983df90642cfb14153078bbc4e21291c` |
| pl | `0019.03` | `2cacaa033e07bfe7723582cf6daac7e42a9292a3d030e884c1483c842d5c9023` |
| pt | `0020.03` | `eecd59eb51d0521270141db7ccfcf3e1421a0cf76d3d93fb7ac5cde68fe839ea` |
| ro | `0021.03` | `98739edf7d9e3b821572d871b8d5dbbbe741241191d03c1595a64e51022c307d` |
| sk | `0022.03` | `7ce2c936742b0ef604f4d0c9793cac1838d1b15d25e29759f4cf44471882b00c` |
| sl | `0023.03` | `4ae5ba93fbea6de28936871893e5b148d65f659cc3f8c3df26a495fa72ce94d9` |
| sv | `0024.03` | `1480aa6a61ad8d8e7688020179ab021928e7e619a96c370cdab07bb88824f595` |

**What the product did.** The regulation binds eleven types of entity
(Article 1, quoted in the section of 2026-11-13 above) and says when an
incident is significant for them. For all of them, Article 3(1), points (a) to
(g), of which "(a) the incident has caused or is capable of causing direct
financial loss for the relevant entity that exceeds EUR 500 000 or 5 % of the
relevant entity’s total annual turnover in the preceding financial year,
whichever is lower;", and Article 4 for recurring incidents. For each type,
one of Articles 5 to 14: for managed service providers and managed security
service providers, Article 10, which opens with "(a) a managed service or
managed security service is completely unavailable for more than 30
minutes;". No document prompt gave any of it, in any language
(`git grep 2690 apps/ai-service/src`: two lines of the remediation prompt, for
the Netherlands and Austria). The incident response plan of a managed service
provider said nothing of the criteria that make an incident significant for
it.

**What it does now.**

- `packages/regulatory-data/src/doc-corpus/ir-2024-2690.ts`, served on its own
  (`@reglyze/regulatory-data/ir-2024-2690`, server only), holds articles 3, 4
  and 10 to 13 and the closing formula in the 22 languages, generated from the
  stored texts. `packages/regulatory-data/test/ir-2024-2690-is-official.test.ts`
  finds every line in its language's text, each article in one piece, and the
  formula after the articles.
- `apps/ai-service/src/lib/ir-2024-2690-incident-criteria.ts` gives them to
  an organisation of a Member State whose sector the regulation binds whole
  (managed service and managed security service providers; online
  marketplaces, search engines and social networking platforms), classified
  essential or important:
  - on the NIS2 substrate, in its incident response plan, in full;
  - in Poland, in the incident response plan, after art. 11 ust. 4 UKSC
    (`docs/research/eur-lex/pl-uksc-nowelizacja-dzu-2026-252.txt`, lines
    971 to 974), which leaves out of the Council of Ministers' regulation
    the thresholds "dla podmiotów, dla których progi te określiła Komisja
    Europejska w akcie wykonawczym". The block's own words name a managed
    security service provider as the UKSC does (art. 2 pkt 4j, "dostawca
    usług zarządzanych w zakresie cyberbezpieczeństwa"); the quoted articles
    keep the regulation's term;
  - in Italy, inside the block of the ACN typologies
    (`apps/ai-service/src/lib/acn-incident-typologies.ts`), in the incident
    procedure and the continuity plan, where the notification now arises in
    a typology or in one of the regulation's cases: `italy.md`, « Defect: the
    Italian incident documents of managed service and digital providers said
    the notification arises « e SOLO » in the ACN typologies, without the
    cases of Implementing Regulation (EU) 2024/2690 ».

  A native document receives the articles without the two passages of
  article 3 that cite a directive (the reference to Article 23(3) of the NIS 2
  directive in paragraph 1, the definition of trade secrets in point (b)),
  each marked `[…]`, and the block makes this regulation the one exception to
  its framework's ban on European sources. The generation route gives the
  same lines to the quote restorer (`apps/ai-service/src/lib/official-quote-restorer.ts`).
  The section route of ai-service (`POST /api/generate/section`) receives
  nothing: no service calls it.

**Measured on 2026-11-22**, through the generation route run in-process with
the production model (Mistral Large 4), on invented organisations classified
important, incident response plan. A provision counts when the plan carries
it character for character.

- Without the block: 0 of the 21 provisions of articles 3, 4 and 10 in each
  of 6 plans (Czech, Hungarian and Polish managed service providers, 2
  each). No plan names the regulation, or says which services the
  organisation provides.
- Asked for « the articles below »: 21 of 21 in 6 of 8 Czech and Hungarian
  plans; the other two left out paragraphs 2 and 3 of article 3. In Polish,
  12 and 18 of 21: the model left out article 3(3), the user count article
  10 relies on, from both plans and article 4 from one.
- Asked for every provision in full, article 4 and paragraphs 2 and 3 of
  article 3 by name: every point of articles 3, 4 and 10 in each of 23
  plans of managed service providers (7 Czech, 11 Hungarian, 5 Polish). In
  some, the model put a paragraph number of its own before the words, or
  gave the opening words of article 3(1) or 3(3) in its own words before
  quoting the points. The digital providers' plans carry the 31 provisions
  of articles 3, 4 and 11 to 13 in each of 2 Polish plans, and 30 of them in
  each of 4 Czech and Hungarian plans (2 each).
- One word changed, in some plans: the Hungarian article 3(2) "nevében"
  became « nevükben », which agrees with its plural subject (3 Hungarian
  plans of 16), and a Czech point (d) ended « které číslo » for "který
  počet" (the 2 Czech digital plans). The quote restorer leaves both: a
  different word, not a slip of a letter.
- Which services the organisation provides. Told « the organization is a
  managed service provider or a managed security service provider », the
  model wrote one or both as a fact about the organisation in 6 plans of 7.
  Told that its data does not say which and never to say it, the Czech and
  Polish plans held (9 of 9) and the Hungarian ones wrote both in 4 of 9.
  Told also that article 10 sets the same criteria for both, the wording
  kept: 2 Czech plans of 2 and 3 Hungarian of 4 held. Given an English
  sentence to write instead, one Hungarian plan of 4 copied it untranslated
  (« managed services, managed security services vagy mindkettő ») and
  another still wrote both, so the managed service block gives no such
  sentence. The digital block gives one, with its three services: right in
  4 plans of 4, each in the plan's language. The Polish digital block, which
  gives none, left it open in 2 plans of 2.
- A Czech manufacturer's plan (2 draws) receives nothing and names nothing.

**Not given yet, and why.**

- Digital infrastructure: the regulation binds some of its entity types (DNS,
  TLD, cloud, data centres, content delivery networks, trust services) and
  not others (internet exchange points, electronic communications), and the
  organisation records no entity type yet.
- The other native frameworks. Each national text says how these entities
  stand and is read whole first. Read on 2026-11-22, not given yet:
  Portugal (Regulamento n.º 756/2026, art. 20.º, n.º 3, alínea a), names the
  regulation for the entities it covers), Germany (BSIG § 2 Nr. 11 and § 32
  Abs. 4; the regulation applies by its own force), Greece (n. 5160/2024,
  art. 15, par. 16). Not read yet: Belgium (the CCB's guidance), Croatia
  (Uredba, NN 135/2024), Spain (the bill). France: `france.md`, section « Not
  done, on purpose (2026-11-22) ».
- Norway: the regulation is Union law, and a Norwegian organisation receives
  none of it.

## Defect: the incident deadlines gave the 24 and 72 hours without the words the national texts put before them (found and fixed 2026-11-22)

<!-- meta: theme=incident; type=law-misread,test-pinned; date=2026-11-22; surfaces=data,mcp,test; guard=packages/regulatory-data/test/incident-labels-keep-without-delay.test.ts -->

Article 23(4) of the directive, read in `docs/research/eur-lex/nis2-en.txt`,
asks the entity to submit "without undue delay and in any event within 24
hours of becoming aware of the significant incident, an early warning", and
"without undue delay and in any event within 72 hours of becoming aware of the
significant incident, an incident notification". The hours are the latest a
notice may come. The duty is to notify without undue delay.

Most national acts keep the words, each in its own form, and some make them
stricter: « unverzüglich, spätestens jedoch » in Germany, « onverwijld of,
indien dat niet mogelijk is, » in the Netherlands, « niezwłocznie, nie później
niż » in Poland, « nemudoma, najpozneje pa » in Slovenia. The labels of the
incident deadlines (`reportDeadlines[].label` in
`packages/regulatory-data/src/country-configs/incident-reporting.ts`) gave the
hours alone: for the early warning and the notification of ten countries and
of the default configuration (Austria's German early warning excepted), and
for the notification of six countries whose early warning already had the
words. Counted language by language, 145 labels
lacked them. A reader learnt that the entity has 24 hours, where its law asks
it to act at once and gives it 24 hours at the most.

| Country | The act's words before the hours | Where | Labels changed | Record |
|---|---|---|---|---|
| The directive: the default configuration, France and Spain, whose acts are not adopted | "without undue delay and in any event within 24 hours"; « sans retard injustifié et en tout état de cause dans les 24 heures »; « sin demora indebida y, en cualquier caso, en el plazo de veinticuatro horas » | Art. 23(4)(a) and (b) | both | `docs/research/eur-lex/nis2-en.txt`, `nis2-fr.txt`, `nis2-es.txt` |
| Austria | « unverzüglich, in jedem Fall aber innerhalb von 24 Stunden nach Kenntnisnahme » | NISG 2026, § 34 Abs. 2 Z 1 and 2 | both | `docs/research/eur-lex/at-nisg-2026.txt` |
| Belgium | « sans retard injustifié et en tout état de cause dans les vingt-quatre heures »; « onverwijld en in elk geval binnen vierentwintig uur » | art. 35, § 1er, 1° and 2° | both | `docs/research/eur-lex/be-loi-nis2-2024-04-26-fr.txt`, `be-wet-nis2-2024-04-26-nl.txt` |
| Germany | « unverzüglich, spätestens jedoch innerhalb von 24 Stunden nach Kenntniserlangung » | BSIG, § 32 Abs. 1 Nr. 1 and 2 | both | `docs/research/eur-lex/de-bsig-2025-par-32.txt` |
| Denmark | « sendes uden unødigt ophold, og senest inden for 24 timer »; « sendes uden unødigt ophold, og under alle omstændigheder inden for 72 timer » | § 13, stk. 1, nr. 1 and 2 | notification | `denmark.md`, whose row of nr. 2 now quotes the whole sentence |
| Estonia | « viivitamata, kuid hiljemalt 24 tundi »; « viivitamata, kuid hiljemalt 72 tundi » | § 8(1) and (4¹) | notification | `estonia.md` |
| Greece | « χωρίς αδικαιολόγητη καθυστέρηση και σε κάθε περίπτωση εντός είκοσι τεσσάρων (24) ωρών », and the same words for trust service providers | ν. 5160/2024, άρθρο 16 παρ. 4 | both, and the trust-service derogation | `docs/research/eur-lex/gr-n-5160-2024.txt` |
| Italy | « senza ingiustificato ritardo, e comunque entro 24 ore » | D.Lgs. 138/2024, art. 25 c. 5 lett. a) and b) | both | `docs/research/eur-lex/it-dlgs-138-2024.txt`; `italy.md`, whose row of lett. b) now quotes the whole sentence |
| Latvia | « nekavējoties, bet ne vēlāk kā 24 stundu laikā »; « nekavējoties, bet ne vēlāk kā 72 stundu laikā » | art. 34(2) and (3) | notification | `latvia.md`, whose row of art. 34(3) now quotes the whole sentence |
| Luxembourg | « sans retard injustifié et en tout état de cause dans les vingt-quatre heures » | art. 14(4) 1° and 2° | both | `luxembourg.md` |
| Netherlands | « onverwijld of, indien dat niet mogelijk is, binnen 24 uur » | Cyberbeveiligingswet, art. 26 lid 1 and art. 27 lid 1 | both | `docs/research/eur-lex/nl-cbw-stb-2026-187.txt` |
| Poland | « niezwłocznie, nie później niż w ciągu 24 godzin od momentu jego wykrycia », and the same words for trust service providers | UKSC art. 11 ust. 1 pkt 4 and 4a, ust. 1a | both, and the trust-service derogation | `poland.md` |
| Sweden | 5 §: « så snart det kan ske, dock senast 24 timmar »; 6 §: « göra en incidentanmälan om den betydande incidenten så snart det kan ske » | 2 kap. 5 § and 6 § | notification | `sweden.md` |
| Slovenia | « nemudoma, najpozneje pa v 24 urah po zaznavi pomembnega incidenta » | ZInfV-1, 30. člen (1), 1. and 2. | notification | `docs/research/eur-lex/si-zinfv-1-2025.txt` |
| Slovakia | « bez zbytočného odkladu, avšak najneskôr do 24 hodín » | zákon č. 69/2018 Z. z., § 24 ods. 3 písm. a) and b) | notification | `docs/research/eur-lex/sk-zakon-69-2018-20260430.txt` |

In the law's own language the label now carries the law's words. In the
other languages it translates the law's form, not the directive's: Germany's
« unverzüglich, spätestens jedoch » is "without undue delay and at the latest
within", and the strict forms of Poland, Slovenia, Estonia and Latvia are
"without delay and at the latest". The labels of Czechia, Hungary, Romania,
Lithuania, Cyprus and Malta already carried such words in every language and
are not touched.

**Croatia.** čl. 66. st. 1. and 67. st. 1. of the Uredba o kibernetičkoj
sigurnosti write « bez odgode, a najkasnije u roku od » 24 and 72 hours. The
Croatian labels carry the words since #1413, whose own guard holds them
(`hr-incident-labels-keep-bez-odgode.test.ts`); this guard reads them with
every other configuration, Croatia no longer listed among the acts without
them.

**Denmark's bases.** The Danish bases of the two acts quote § 13, stk. 1 with
its comma, « uden unødigt ophold, og senest » and « uden unødigt ophold, og
under alle omstændigheder », as the official text writes it, and give trust
service providers the « uden unødigt ophold og senest inden for 24 timer » of
stk. 2, which they gave as « senest inden for 24 timer » alone.

**Belgium's names.** Art. 35, § 1er, 2° names the 72-hour act « une
notification d'incident » and « een incidentmelding ». The labels called it
« Notification » and « Kennisgeving »; they now use the act's names, and the
English, Italian and Portuguese labels translate them.

**Acts whose law has no such words, left as they are.** Bulgaria: чл. 23,
ал. 5, т. 1 and 2 give « до 24 часа » and « до 72 часа след установяването »,
where the Bulgarian text of the directive says « без ненужно забавяне и при
всички случаи » (`bulgaria.md`). Finland: § 11(2) gives the first notice in 24
hours and the follow-up in 72 hours without them; the « viipymättä » of
§ 11(1) is in the first notice's label (`finland.md`). Portugal: the 72-hour
act of art. 42.º n.º 3 is an update sent « Quando necessário » (`portugal.md`).
The guard lists these acts with their provisions, and fails if one of their
labels gains the words.

**Who reads what.** The one runtime reader of these labels is the public MCP
tool `incident_deadline_formats` (`apps/mcp/src/tools/incident-deadlines.ts`), which
returns each label in the caller's language. No code of the web app, of
core-api or of the AI service reads them: the prompts and the documents read
the notification model, which only Portugal, Cyprus and Lithuania declare, and
this change leaves it as it was. The module's header said that the incident
page read `reportDeadlines[]`; it is corrected. The web tests that compare the
country fiches with the configuration run green on the new labels.

**Pinned by a test.** `packages/regulatory-data/test/sk-incident-reporting.test.ts`
held the Slovak notification label to
`/^Oznámenie o závažnom kybernetickom bezpečnostnom incidente najneskôr do 72 hodín od jeho zistenia/`,
without the « bez zbytočného odkladu, avšak » of § 24 ods. 3 písm. b). It now
holds the act's words.

**Guard.** `packages/regulatory-data/test/incident-labels-keep-without-delay.test.ts`:

- for each law above, finds the law's sentence in its record, with the act
  named after the hours so that the article is read and not a recital, and
  finds the law's words in the label of the law's language;
- reads every 24-hour and 72-hour label of every configuration and of the
  default, in every language, for words of this kind, except the acts listed
  with their provision; a listed act whose label gains the words fails;
- four mutations fail it: the Belgian English early warning without its
  words, the Polish early warning without « niezwłocznie », the Bulgarian
  early warning given « Without undue delay », and the Danish record of nr. 2
  cut back to « under alle omstændigheder ».

**Not done.**

- The bases of the deadlines (`reportDeadlines[].basis`), which the MCP tool
  prints after each label, were not read for these words. On this change,
  108 of the 131 bases that name their hours do so without them, in twelve
  countries, most of them in the form "§ 13, stk. 1, nr. 1, of NIS 2-loven: at
  the latest 24 hours after …" beside a label that now has the words.
- The other surfaces that state the hours in their own sentences (the fiches,
  the English country pages, the courses, the prompt lines of the country
  files) were not read for these words here. The Polish course, for one,
  marks as a right answer « Wczesne ostrzeżenie w ciągu 24 godzin od
  wykrycia poważnego incydentu. » (question q2, option a, of
  `marketing/training/foundations-ksc/04-zglaszanie-incydentow/quiz.json`).

## Defect: the surfaces that word an incident act from its period gave the hours alone (found and fixed 2026-11-22)

<!-- meta: theme=incident; type=law-misread,surface-inconsistency; date=2026-11-22; surfaces=data,doc-gen,prompt,mcp; guard=packages/regulatory-data/test/incident-acts-without-delay.test.ts,apps/ai-service/test/incident-surfaces-keep-without-delay.test.ts -->

The section above gave the labels of the incident deadlines the words each law
puts before the 24 and 72 hours. The surfaces below do not print those labels:
they write each act from its period, and gave the hours alone.

| Surface | It said | It says |
|---|---|---|
| The fallback documents (`apps/core-api/src/lib/document-generator.ts`) of Portugal, Cyprus and Lithuania, whose incident configuration declares a notification model | "Within **24 hours** of concluding that there is, or may be, a significant incident" for the RJC's initial notification, whose label already said "without undue delay" | "Without undue delay and at the latest within **24 hours** …", read from the act's new `withoutDelay` field; Lithuania "Without delay"; the RJC's update of art. 42.º n.º 3 and every final report keep "Within" |
| The same documents for every other country, whose rows cite Article 23 of the directive | "Within **24 hours** of becoming aware of a significant incident (Article 23(4)(a))"; in the board pack, "**24 hours:** Early warning." | "Without undue delay and in any event within **24 hours** …"; "**Early warning:** without undue delay and in any event within 24 hours." |
| The tabletop facilitator (`apps/ai-service/src/lib/tabletop-prompt.ts`), NIS2 path | "- 24h: early warning … — art. 23(4)(a)"; "Trust service providers notify within 24h instead of 72h …" | the directive's words before each period, the trust service providers' 24 hours included |
| The tabletop facilitator of the eight native frameworks | "- 24h: early warning to ANSSI"; "Notification timeline: early warning 24h, notification 72h, final report 1 month." | "- without undue delay, at the latest 24h: early warning to ANSSI"; "without delay" for Poland and Croatia, their laws' « niezwłocznie » and « bez odgode »; Portugal's acts with the RJC's words |
| The incident draft (`apps/ai-service/src/routes/incident-draft.routes.ts`, the French and Italian adapters) | "within 24 hours of becoming aware of a significant incident"; "within 72 hours"; "within 1 month of the notification"; an example summary ending « notification dans les 24 heures » | the directive's words, « sans retard injustifié » in French and « senza ingiustificato ritardo » in Italian (art. 25 c. 5 D.Lgs. 138/2024); the final report "not later than one month after the submission of the incident notification" (art. 23(4)(d)); the example summary without a deadline |
| The remediation example (`apps/ai-service/src/lib/remediation-prompt.ts`, France) | « alerte précoce ≤ 24h (a), notification ≤ 72h (b) » | the French words of the two acts it letters: « alerte précoce sans retard injustifié et en tout état de cause dans les 24 heures après avoir eu connaissance de l'incident important (a), notification d'incident sans retard injustifié et en tout état de cause dans les 72 heures après avoir eu connaissance de l'incident important (b) » |
| The MCP tool `scope_check` (`apps/mcp/src/tools/scope-check.ts`) | "Incident duties preview: early warning within 24h, notification within 72h, final report within one month" | the directive's words and article, and that national laws can word and run the acts differently |

**The acts of a notification model.** RJC art. 42.º n.º 1 « sem demora
injustificada e até 24 horas após essa verificação » and art. 43.º n.º 1 « sem
demora injustificada e dentro do prazo de 24 horas após o fim do impacto »
(`portugal.md`); Cyprus art. 35Β(4)(α) and (β) « χωρίς αδικαιολόγητη
καθυστέρηση και σε κάθε περίπτωση εντός » six and 72 hours (`cyprus.md`);
Lithuania Art. 18(4)(1) and (2) « nedelsiant, bet ne vėliau kaip per » 24 and
72 hours (`lithuania.md`). These six acts carry `withoutDelay`. The update of
RJC art. 42.º n.º 3, sent « Quando necessário » within 72 hours, and every
final report carry none.

**The words of each native facilitator.** Each facilitator's `withoutDelay` is
held to the English label of its country's early warning, and of its
notification where the country has no notification model, as the section
above wrote them from the law: "without undue delay" for Italy, Germany
(« unverzüglich »), Portugal and Belgium, and for France and Spain, whose acts
are not adopted, from the directive; "without delay" for Poland and Croatia.

**Guards.**

- `packages/regulatory-data/test/incident-acts-without-delay.test.ts`: for each
  act of a notification model, the field and the words of its English label
  agree, the words come before the hours, and the RJC's update and every final
  report have none.
- `apps/ai-service/test/incident-surfaces-keep-without-delay.test.ts`: each
  native facilitator's words against its country's labels; its timeline and
  the turn's national block lead with them; Portugal's acts; the sentences of
  the NIS2 facilitator, the incident draft and the remediation example; and a
  sweep of every hour count of these prompts, in which each deadline of a
  series needs words of its own. Five mentions are listed with their reason:
  the 72 hours that a trust service provider's 24 replace, the report-type
  value « Alerte précoce (24 h) » of the French example, the « sous 24 h » of
  ReCyF control 20.1-EE (log supervision, not a notice), and the RJC's update
  in the methodology and in the turn.
- `apps/core-api/test/document-fallback-national-regime.test.ts` and
  `document-fallback-national-recipients.test.ts` hold the rows of Portugal,
  Cyprus, Lithuania and of the directive, and the policy's summary;
  `apps/mcp/test/tools.test.ts` holds the preview.
- Eleven mutations turn them red, each file restored to its md5.

**Not done.**

- The fallback documents of a country without a notification model cite the
  directive's article and now give its words. Eight of those countries write
  other words or another construction: "without delay" in Poland, Croatia,
  Slovenia, Finland (first notice), Estonia and Latvia, "as soon as possible"
  in Sweden; the Netherlands keep the directive's word and give the hours
  only where it cannot be met, « onverwijld of, indien dat niet mogelijk is,
  binnen 24 uur » (Cbw art. 26 lid 1; art. 27 lid 1 for the 72 hours), where
  the directive's Dutch text says « onverwijld en in elk geval binnen 24 uur »;
  Bulgaria and the Finnish follow-up notice give the hours alone. Their own
  words belong beside their own provision, as the notification model gives
  them to Portugal, Cyprus and Lithuania.
- The board pack's one-line summary "24-hour early warning, 72-hour
  notification, 1-month final report (Article 23)", the trust-service
  sentences of the MCP tool `incident_deadline_formats`, and the bases of the
  deadlines listed in the section above.

## Defect: the generation prompts gave the 24 and 72 hours without the words the national texts put before them (found and fixed 2026-11-22)

<!-- meta: theme=incident,documents; type=law-misread,deadline-model; date=2026-11-22; surfaces=data,prompt,ui,mcp,test; guard=packages/regulatory-data/test/country-context-clock-keeps-without-delay.test.ts,apps/ai-service/test/incident-clocks-keep-without-delay-prompts.test.ts,packages/regulatory-data/test/ro-incident-reporting.test.ts -->

The defect of the incident deadlines' labels (« the incident deadlines gave the
24 and 72 hours without the words the national texts put before them », same
day), in what a document generation reads. Article 23(4) of the directive asks
for the early warning and the incident notification "without undue delay and
in any event within" 24 and 72 hours of becoming aware of the significant
incident (`docs/research/eur-lex/nis2-en.txt`). The hours are the latest a
notice may come; the duty is to notify without undue delay. The prompts gave
the hours alone in four places:

- **The country lines** (`document_context` in
  `packages/regulatory-data/src/nis2-mappings/countries/<cc>.yaml`), which
  every substrate prompt prints as "National specifics"
  (`formatCountryPromptContext`, `formatCountryDocumentContext`): seventeen
  countries, for at least one act each (table below).
- **The legal frames** that a document prints verbatim
  (`packages/regulatory-data/src/doc-corpus/legal-frames.ts`), Germany's and
  Greece's. The Greek frame also ran the hours « από τη διαπίστωση » (from
  the finding), where άρθρο 16 παρ. 4 runs them « από τη στιγμή που
  αντιλήφθηκαν το σημαντικό περιστατικό »; it now says « από τη στιγμή που η
  οντότητα αντιλήφθηκε το σημαντικό περιστατικό ». The Belgian frames are left
  as they are: the words govern their whole sentence.
- **The native prompts** (`apps/ai-service/src/lib/native-doc-prompts.ts`):
  the Polish preamble and citation rule (« niezwłocznie, nie później niż w
  ciągu 24 godzin », art. 11 ust. 1 pkt 4 and 4a, ust. 1a of the UKSC), the
  Greek preamble and incident plan, the Italian continuity plan (« senza
  ingiustificato ritardo, e comunque entro 24 ore », art. 25 c. 5 of the
  D.Lgs. 138/2024). Once #1413 had given the Croatian prompts « bez odgode »,
  one mention was left: the preamble's gloss after its quotation of čl. 68 of
  the Uredba, « pa je prvi akt pružatelja usluga povjerenja početna obavijest
  u roku od 24 sata ». It now carries the article's « bez odgode, a
  najkasnije ».
- **The substrate's incident-plan task**
  (`apps/ai-service/src/lib/prompt-builder.ts`), which said "the 24h/72h/30d
  notification timeline". It now gives Article 23(4)'s words, and one month,
  not 30 days, for the final report (point (d)). A national notification
  regime still replaces the whole phrase (Cyprus).

| Country | Acts whose line now carries the words | The law's words | Record |
|---|---|---|---|
| Austria | Frühwarnung and Meldung, § 34 Abs. 2 Z 1 and 2 | « unverzüglich, in jedem Fall aber innerhalb von 24 Stunden nach Kenntnisnahme » | `docs/research/eur-lex/at-nisg-2026.txt` |
| Cyprus | κοινοποίηση περιστατικού, art. 35Β(4)(β) | « χωρίς αδικαιολόγητη καθυστέρηση και σε κάθε περίπτωση εντός εβδομήντα δύο (72) ωρών » | `cyprus.md` |
| Czechia | prvotní hlášení, § 16(1); oznámení, § 16(3)(a) | « bez zbytečného odkladu, nejpozději do 24 hodin po zjištění » | `czechia.md` |
| Denmark | hændelsesunderretning, § 13, stk. 1, nr. 2; trust service providers, stk. 2 | « uden unødigt ophold, og under alle omstændigheder inden for 72 timer »; « uden unødigt ophold og senest inden for 24 timer » | `denmark.md` |
| Estonia | intsidenditeade, § 8(4¹) | « viivitamata, kuid hiljemalt 72 tundi » | `estonia.md` |
| Finland | ensi-ilmoitus, § 11(1) and (2); a state body's two notices, Act 906/2019 § 18 d(1) and (2) | « viipymättä » (§ 11(1)); « viipymättä, viimeistään 24 tunnin kuluttua » | `finland.md`, `docs/research/eur-lex/fi-906-2019-public-administration.txt` |
| Greece | προειδοποίηση and κοινοποίηση περιστατικού, άρθρο 16 παρ. 4 α) and β) | « χωρίς αδικαιολόγητη καθυστέρηση και σε κάθε περίπτωση εντός είκοσι τεσσάρων (24) ωρών » | `docs/research/eur-lex/gr-n-5160-2024.txt` |
| Hungary | eseménybejelentés | « indokolatlan késedelem nélkül és minden esetben a kiberbiztonsági incidensről való tudomásszerzéstől számított 72 órán belül » | `hungary.md` |
| Lithuania | the notification, Art. 18(4)(2); a minor incident, the Plan's point 13.1 | « nedelsiant, bet ne vėliau kaip per 72 valandas » | `lithuania.md` |
| Luxembourg | notification préliminaire, notification d'incident and trust service providers, art. 14(4) | « sans retard injustifié et en tout état de cause dans les vingt-quatre heures » | `luxembourg.md` |
| Latvia | sākotnējais ziņojums, Art. 34(3) | « nekavējoties, bet ne vēlāk kā 72 stundu laikā » | `latvia.md` |
| Malta | early warning and incident notification | « without undue delay and in any event within twenty-four (24) hours » | `malta.md` |
| Netherlands | vroegtijdige waarschuwing, art. 26; melding, art. 27 | « onverwijld of, indien dat niet mogelijk is, binnen 24 uur » | `docs/research/eur-lex/nl-cbw-stb-2026-187.txt` |
| Romania | avertizare timpurie and raportare a incidentului, Art. 15(7)(a) and (b); trust service providers, Art. 15(8); information showing a cross-border impact, Art. 15(3) | « fără întârzieri nejustificate, dar nu mai târziu de 24 de ore »; « fără întârzieri nejustificate și, în orice caz, în termen de 24 de ore »; « fără întârzieri nejustificate, dar nu mai târziu de 6 ore » | `romania.md` |
| Sweden | upplysning, 2 kap. 5 §; incidentanmälan, 2 kap. 6 §; a state agency's upplysning, MCFFS 2026:7 4 § | « så snart det kan ske, dock senast 24 timmar »; « skyndsamt, dock senast 6 timmar » | `sweden.md` |
| Slovenia | zgodnje sporočilo and priglasitev incidenta, Art. 30(1); trust service providers, Art. 30(2) | « nemudoma, najpozneje pa v 24 urah po zaznavi » | `docs/research/eur-lex/si-zinfv-1-2025.txt` |
| Slovakia | včasné varovanie and oznámenie, § 24(3)(a) and (b) | « bez zbytočného odkladu, avšak najneskôr do 24 hodín » | `docs/research/eur-lex/sk-zakon-69-2018-20260430.txt` |

**Finland and Czechia, placed act by act.** In Finland the « viipymättä » of
§ 11(1) is the duty to notify; § 11(2) gives the first notice its 24 hours and
the follow-up its 72 hours without it. A first rerun gave « viipymättä » to the
follow-up, citing § 11(2); the line now sets each paragraph beside its part,
and the next rerun gives it to the first notice only. A Czech draft cited § 15
for the initial report; the line now names § 16(1) beside the act, and the
rerun cites it.

**Other hour counts.** Two national deadlines in hours had the same defect.
Romania's 6 hours for any information that lets DNSC establish a
cross-border impact (OUG Art. 15(3), « fără întârzieri nejustificate, dar nu
mai târziu de 6 ore ») were given without the words in the country line and
its national-only extension, and in the six languages of the incident
configuration (DNSC's description on the incident page's recipient card,
the early warning's label and basis, which the MCP tool returns) and of
the transposition reference. Each now carries them, in the form its
language already used for the 24 hours. A Swedish state agency's 6 hours
were said to be under förordningen (2022:524): the ordinance has the agency
report IT incidents to Försvarets radioanstalt « skyndsamt » (14 §), and
the 6 hours are MCFFS 2026:7 4 §, « skyndsamt, dock senast 6 timmar »
after the agency has identified the incident as reportable. The line now
says both.

**The authorities' answers.** Two lines give the deadline of the authority
that answers the entity, and carry their law's words too: NÚKIB says whether
the incident is significant « bez zbytečného odkladu, nejpozději do 24 hodin
po nahlášení » (Czechia, § 16(2)), and NKSC tells the entity that it has
reclassified an incident « nedelsdamas, bet ne vėliau kaip per 24 valandas »
(Lithuania, the Plan's point 21).

**Measured.** Mistral Large 4 through the production route
(`tools/golden-set/quality.mts`), one incident response or continuity plan per
country for Slovakia, Estonia, Romania, Slovenia, the Netherlands, Greece,
Czechia, Hungary, Cyprus, Poland and Italy, before and after: 4 of 35 mentions
of the 24 or 72 hours carried the law's words before, 22 of 34 after. Most of
the rest are table cells and restatements that a draft writes without them.
The Bulgarian plan, read apart, keeps the hours alone, as its law does.

**Left as they are.** Each mention without such words is listed in a guard
with its reason, and fails it if it gains them or disappears:

- the acts whose law gives the hours alone: Bulgaria's three (чл. 23, ал. 5,
  `bulgaria.md`); Estonia's § 8(1¹), « hiljemalt 24 tundi pärast »; Finland's
  follow-up (§ 11(2)) and its trust-service follow-up (§ 11(6)); Latvia's
  incident log (Regulation No. 397, point 47); in the Portuguese native prompt,
  the update of RJC art. 42.º n.º 3, sent « Quando necessário »
  (`portugal.md`); in the Croatian native prompts, the interim report, due in
  the time the CSIRT sets, « ne može biti kraći od 48 sati niti duži od sedam
  dana » (Uredba čl. 69), and what the recipients of čl. 85 were not told at
  first, « najkasnije u roku od 72 sata od slanja obavijesti » (st. 3.);
- what is not a deadline of the entity: the Austrian criterion « for more than
  24 hours », the Czech « within those 24 hours » of § 15(1), the hours of the
  Greek special response teams (άρθρο 10 παρ. 6), the Latvian remark on the
  starting point, the Italian rule « non calcolare mai le 72 ore a partire
  dalla pre-notifica », and the Polish « nigdy «T + 72 h + miesiąc» »;
- durations and criteria counted in hours: the Hungarian hours of training
  of the head and of the person responsible for security (17/2025. (VII.
  24.) EM rendelet), and the Lithuanian marker of a disruption of 2 hours or
  more (the national plan's point 9).

**Guards.**

- `packages/regulatory-data/test/country-context-clock-keeps-without-delay.test.ts`:
  for each act above, the law's words in its record and the act's sentence in
  the rendered lines, a quotation in that sentence being the record's text; a
  sweep of every hour count of every country's lines, « promptly » and « at
  once » counting for the Swedish « skyndsamt » and the Romanian « de
  îndată »; the German and Greek frames against BSIG § 32 and άρθρο 16
  παρ. 4. Nine mutations fail it: the Danish notification without its words,
  the Latvian log given them, the German frame without « unverzüglich », the
  Greek frame's notification without its words, the Czech record cut back,
  the Swedish 72 hours without « as soon as possible », a bare 24 hours for
  the Romanian trust service providers, the Romanian 6 hours without « without
  undue delay », a Swedish state agency's 6 hours without « promptly ».
- `packages/regulatory-data/test/ro-incident-reporting.test.ts`: the Romanian
  6 hours with their words in each of the six languages of the recipient
  card, the early warning's label and basis, and the transposition
  reference. One mutation fails it: the English recipient card without the
  words.
- `apps/ai-service/test/incident-clocks-keep-without-delay-prompts.test.ts`:
  the Polish, Greek, Italian and substrate prompts against the act, the law
  and the directive, the old wording gone; a sweep of every hour count of
  every native document prompt, base and language variants, and of every
  substrate document prompt, in which each deadline of a series needs words
  of its own. Its units read the Croatian « sata » (« 24 sata »), which they
  missed until the Croatian prompts were in this change's branch. Eight
  mutations fail it, among them a bare « 24 sata » and a bare « 12 sati » in
  the Croatian preamble.

**Not done.**

- The incident draft's methodology (the Article 23 timeline of
  `apps/ai-service/src/routes/incident-draft.routes.ts`) and the tabletop
  facilitator (`apps/ai-service/src/lib/tabletop-prompt.ts`) gave the hours
  alone. They are not document prompts, and the facilitator also reads the
  national notification model; the next change gave them the words (section
  « the surfaces that word an incident act from its period gave the hours
  alone », above).
- The web pages and courses that give the hours alone were not changed here:
  the Italian page and FAQ on the notification to the CSIRT Italia, the
  `nis2Start.basics.incident` strings, the Greek dashboard and its hints, the
  fourth quiz of the misure-acn course, the Romanian fiche
  (`apps/web/src/lib/countries/romania.ts`: the 24, 72 and 6 hours without
  « fără întârzieri nejustificate ») and the Swedish fiche (`sweden.ts`: a
  state agency's 6 hours without « skyndsamt »).

## Defect: the vendor questionnaire and the fallback documents gave Article 21(2)(j) without « where appropriate » (found and fixed 2026-11-22)

<!-- meta: theme=supply-chain,documents; type=overclaim,i18n; date=2026-11-22; surfaces=data,doc-gen,ui,marketing,test; guard=apps/doc-gen/test/vendor-questionnaire-keeps-the-conditions-of-article-21.test.ts,apps/core-api/test/document-fallback-article-21-2-j-keeps-its-condition.test.ts -->

Article 21(2)(j) of the directive, read in `docs/research/eur-lex/nis2-en.txt`,
asks for "(j) the use of multi-factor authentication or continuous
authentication solutions, secured voice, video and text communications and
secured emergency communication systems within the entity, where
appropriate." Every language version on file (`docs/research/eur-lex/nis2-<language>.txt`,
22 languages) keeps a condition in the point, at a place of its own:

- **At the end**, as in English: fr « selon les besoins », it « se del caso »,
  pt « se for caso disso », es « cuando proceda », hr « prema potrebi », el
  « κατά περίπτωση », sl « kadar je to primerno », ro « după caz », da « hvor
  det er relevant », bg « когато е целесъобразно ».
- **At the start of the point**: nl « wanneer gepast », pl « w stosownych
  przypadkach », cs « v příslušných případech », et « kui see on kohane », sk
  « v prípade potreby », fi « tarvittaessa », lv « attiecīgā gadījumā », lt
  « kai taikytina », hu « adott esetben ».
- **Swedish**, inside it: « j) användning inom entiteten, när så är lämpligt, av
  lösningar för multifaktorautentisering eller kontinuerlig autentisering, … ».
- **German**, on the emergency communication systems alone: « j) Verwendung von
  Lösungen zur Multi-Faktor-Authentifizierung oder kontinuierlichen
  Authentifizierung, gesicherte Sprach-, Video- und Textkommunikation sowie
  gegebenenfalls gesicherte Notfallkommunikationssysteme innerhalb der
  Einrichtung. » In the German version, authentication and secured
  communications carry no condition.

**The vendor questionnaire.** The NIS2 questionnaire that an organisation sends
its suppliers heads each section with a point of Article 21(2), in the
supplier's language (`apps/doc-gen/src/templates/vendor-questionnaire-nis2-art21-baseline.ts`).
The heading of point (h) kept its condition in all 22 languages. The heading
of point (j) had dropped it in all 22. In English it read « Article 21(2)(j):
multi-factor or continuous authentication, secured communications and secured
emergency communication systems »: a supplier read the three measures as
duties its customer has in every case. Each heading of point (j) now carries
the condition in its version's words, at its version's place: at the end, or
at the start, before the measures. The Swedish heading opens with « när så är
lämpligt », which its version puts before « av lösningar ». The German heading
follows its version: « … gesicherte Kommunikation und gegebenenfalls
gesicherte Notfallkommunikationssysteme ».

**The fallback documents.** The deterministic generator, used when AI
generation fails (`apps/core-api/src/lib/document-generator.ts`), cited point
(j) without its condition in three sentences of its own: the information
security policy required MFA « per NIS2 Article 21(2)(j) », the access control
policy satisfied point (j) « the use of multi-factor authentication (MFA),
secured voice, video, and text communications, and secured emergency
communication systems », and the MFA policy addressed « NIS2 Article 21(2)(j)
requirements for the use of » the three measures. All three now give the
condition in the directive's words. A fourth sentence already said « where
appropriate ».

**The catalogue's name, and the board deck.** The fallback's board deck
prints each point of Article 21(2) with the catalogue's name for it, under
« must implement measures addressing all ten control families ». The name of
point (j) is the whole point less its condition, so the board read the three
measures as duties in every case. The German name was worse: it was no span of
its point, as the catalogue's rule wants
(`packages/regulatory-data/src/controls.ts`, module header), but the point with
« gegebenenfalls » taken out of its middle (« … Textkommunikation sowie
gesicherte Notfallkommunikationssysteme »), so a German organisation lost the
one condition its version sets. The same words, without « gegebenenfalls »,
were in an answer explanation of the German training quiz on Article 21(2)(i)
and (j) (`marketing/training/it-track-de/03-art21-access-and-mfa/quiz.json`).

- The German name and the quiz now keep « gegebenenfalls » where the German
  version puts it. The German name is a span of its point again. It is shown
  wherever the catalogue names point (j) in German.
- The deck's item of point (j) adds the condition in the document's language,
  in its version's words, unless the name already carries it (German).
- Left as it is, on purpose: the risk assessment's appendix maps each point
  to the catalogue's name with no verb of duty, and headings and table rows
  only name the point. The names of the other 21 languages leave out a
  condition that opens or closes their point; carrying it in every name, so
  that every surface shows it, is a change of the catalogue left for a
  decision of its own.

**Guards.**

- `apps/doc-gen/test/vendor-questionnaire-keeps-the-conditions-of-article-21.test.ts`
  reads, for each of the 22 languages, a fragment of point (j) and one of point
  (h) in the archived version of that language, checks that the fragment holds
  the condition, that the questionnaire's heading carries it, and that the
  heading puts the condition of point (j) where the version does (start or
  end). The German heading is held to its version's scope. Three mutations
  went red: the French condition removed, the German condition moved back over
  both communications, and the Swedish one moved back to the end.
- `apps/core-api/test/document-fallback-article-21-2-j-keeps-its-condition.test.ts`
  renders the fallback's fifteen document types and holds every sentence of
  its own that cites point (j) to « where appropriate »; renders the board
  deck in each of the 22 languages and holds its item of point (j) to the
  condition of that language, read in its version; holds the German name to a
  span of the German point; and holds the risk assessment's appendix to the
  bare name. Four mutations went red: the information security policy's « per
  NIS2 Article 21(2)(j) » restored (1 test), the MFA policy's condition
  removed (2), the deck's condition removed (21: every language but German,
  whose name carries it), and « gegebenenfalls » taken out of the German name
  again (1).

## Implementing Regulation (EU) 2025/2392: the technical description of each important and critical product category (read 2026-12-11)

<!-- meta: theme=scoping; type=reference; date=2026-12-11; surfaces=data,ui; guard=packages/regulatory-data/test/cra-technical-descriptions.test.ts -->

- **Source read on 2026-12-11, in full:** Commission Implementing Regulation
  (EU) 2025/2392 of 28 November 2025 on the technical description of the
  categories of important and critical products with digital elements
  pursuant to Regulation (EU) 2024/2847, OJ L, 2025/2392, 1.12.2025,
  ELI `http://data.europa.eu/eli/reg_impl/2025/2392/oj`, English HTML read
  in a headless browser (EUR-Lex answers curl with an empty 202).
- **Stored:** one block per line at
  `docs/research/eur-lex/cra-ir-2025-2392-en.txt`.
- **Why it is here:** the CRA product page and the scope checker let a
  manufacturer pick a category from its Annex III or IV title alone, and this
  regulation, which says what falls in each category, was cited nowhere. The
  category fixes the conformity assessment procedure (CRA Article 32).

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Legal basis | Citation | "[…] and in particular Article 7(4) thereof," | ✅ |
| Entry into force | Art. 3 | "This Regulation shall enter into force on the twentieth day following that of its publication in the Official Journal of the European Union." Published 1.12.2025, so in force on 21.12.2025. | ✅ |
| Annex I describes Annex III | Art. 2(1) | "The technical description of the categories of products with digital elements under classes I and II listed in Annex III to Regulation (EU) 2024/2847 shall be as set out in Annex I to this Regulation." | ✅ |
| Annex II describes Annex IV | Art. 2(2) | "The technical description of the categories of products with digital elements listed in Annex IV to Regulation (EU) 2024/2847 shall be as set out in the Annex II to this Regulation." | ✅ |
| The core functionality decides | Recital 2 | "[…] the core functionality of a product with digital elements determines whether that product with digital elements meets the technical description of a category of important or critical products with digital elements and therefore the applicable conformity assessment procedures." | ✅ |
| An integrated component does not reclassify the whole | Recital 3 | "For example, integrating an embedded browser as a component of a news app for use in smartphones does not in itself render the news app subject to the conformity assessment procedure applicable to products with digital elements that have the core functionality of ‘standalone and embedded browsers’." | ✅ |
| Extra functions do not take a product out | Recital 4 | "The fact that a product with digital elements performs functions other than or additional to those detailed in the technical descriptions set out in this Regulation does not in itself mean that the product with digital elements does not have the core functionality of a product category […]" | ✅ |
| Able to perform is not core functionality | Recital 5 | "[…] SOAR software are generally not to be considered to meet the technical description of ‘security information and event management (SIEM) systems’." | ✅ |
| Examples are not exhaustive | Recital 7 | "Such examples are provided for illustrative purposes only and are not an exhaustive list." | ✅ |
| Counts | Annexes I and II | 19 Class I, 4 Class II, 3 critical categories, the same numbering as Annexes III and IV of the CRA | ✅ |
| Class II tamper-resistant chips | Annex I, Class II, points 3 and 4 | "[…] designed to provide protection of AVA_VAN level 2 or 3, as set out in the Common Criteria and the Common Evaluation Methodology." | ✅ |
| Secure elements | Annex II, point 3 | "Secure elements are designed to provide protection of at least AVA_VAN.4 […]" | ✅ |

Every paragraph of every description is in
`packages/regulatory-data/src/cra/technical-descriptions.ts`, and the guard
checks each against the stored text. The category labels in
`classification.ts` stay short forms of the CRA's own titles.

## Cyber Resilience Act, Article 32(2): Class I without a cited harmonised standard (read 2026-12-11)

<!-- meta: theme=scoping; type=law-misread; date=2026-12-11; surfaces=data,ui,marketing; guard=packages/regulatory-data/test/cra-classification.test.ts -->

- **Sources read on 2026-12-11:** Article 32(2) in the stored text
  `docs/research/eur-lex/cra-2024-2847-en.txt`; Commission Implementing
  Decision C(2026)7861 of 10.11.2026 amending Implementing Decision
  C(2025)618 on the standardisation request (PDF from the Commission's
  documents register, `C(2026)7861_0`); a EUR-Lex quick search, 2026
  legislation, for "harmonised standards" and "Regulation (EU) 2024/2847",
  which returned one document, Regulation (EU) 2026/1744 (Digital Omnibus
  on AI), and no Commission decision citing a standard.
- **Secondary, not relied on:** trackers of October 2026 report EN 40000-1-1
  and EN 40000-1-2 ratified with "no citation expected" for the CRA, and
  prEN 40000-1-3 (vulnerability handling) on a citation path. Not checked at
  CEN-CENELEC; the product names no EN 40000 part.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Class I without a standard goes to B+C or H | Art. 32(2) | "[…] or where such harmonised standards, common specifications or European cybersecurity certification schemes do not exist, the product with digital elements concerned and the processes put in place by the manufacturer shall be submitted with regard to those essential cybersecurity requirements to either of the following procedures: (a) the EU-type examination procedure (based on module B) […] followed by […] module C […]; or (b) a conformity assessment based on full quality assurance (based on module H)" | ✅ |
| The deadlines were moved | C(2026)7861, Art. 1 | "Annex I to Implementing Decision C(2025)618 is replaced by the text in the Annex to this Decision." Recital: deadlines "for 2026 for the finalisation of certain deliverables provided for in Annex I". | ✅ |
| No standard cited | EUR-Lex search, 2026 | no Commission implementing decision on harmonised standards under Regulation (EU) 2024/2847 | ✅ (dated: re-read before a release) |

**Defect fixed the same day.** For a Class I product the product page, the
product list and the conformity line showed "Self-assessment (Module A)"
as the route, while Article 32(2) sends such a product to Module B+C or H as
long as no harmonised standard, common specification or scheme at
'substantial' is applied in full, and none of the first is cited. The route
is now Module B+C, the Article 32(2) note stays, and a dated status line
(`CRA_HARMONISED_STANDARDS_STATUS`, `craScope.standardsStatus` in 22
languages) says why. Production held no Class I product (3 CRA products, all
default), so no stored row changed.


## Cyber Resilience Act: Article 14 notifications, the clocks and what each stage contains (read 2026-12-12)

<!-- meta: theme=incident; type=reference; date=2026-12-12; surfaces=data,ui; guard=packages/regulatory-data/test/cra-reporting.test.ts -->

- **Sources read on 2026-12-12:** Article 14 in full in the stored text
  `docs/research/eur-lex/cra-2024-2847-en.txt`; the Commission guidance
  C/2026/6013, section 9.1, points 209 to 221, in
  `docs/research/eur-lex/cra-guidance-c-2026-6013-en.txt`; ENISA's release of
  11 September 2026 launching the single reporting platform, stored at
  `docs/research/eur-lex/enisa-cra-srp-launch-2026-09-11.txt` with its raw
  sha256 and the portal address it links to; ENISA's SRP Glossary, the
  field-by-field description of the platform's form, stored on 2026-12-12 at
  `docs/research/eur-lex/enisa-cra-srp-glossary-2026-12-12.txt` with its raw
  sha256.
- **What the product does with it:** `packages/regulatory-data/src/cra/reporting.ts`
  computes the deadlines from the moment of awareness and holds every field of
  the platform's form, with the glossary's number, name, character limit and
  requirement at each stage; the CRA dashboard lays them out per product, flags
  what each stage still lacks, and copies each field as it stands on screen.
  Reglyze submits nothing; the manufacturer submits on the platform and records
  when. A test reads every field's limit and stage requirements from the stored
  glossary.

| Fact | Provision | Verbatim | Status |
|---|---|---|---|
| Vulnerability, early warning | Art. 14(2)(a) | "an early warning notification of an actively exploited vulnerability, without undue delay and in any event within 24 hours of the manufacturer becoming aware of it" | ✅ |
| Vulnerability, notification | Art. 14(2)(b) | "a vulnerability notification, without undue delay and in any event within 72 hours of the manufacturer becoming aware of the actively exploited vulnerability" | ✅ |
| Vulnerability, final report | Art. 14(2)(c) | "a final report, no later than 14 days after a corrective or mitigating measure is available" | ✅ |
| Incident, early warning content | Art. 14(4)(a) | "including at least whether the incident is suspected of being caused by unlawful or malicious acts" | ✅ |
| Incident, final report | Art. 14(4)(c) | "a final report, within one month after the submission of the incident notification under point (b)" | ✅ |
| Where it goes | Art. 14(7) | "using the electronic notification end-point of the CSIRT designated as coordinator of the Member State where the manufacturers have their main establishment in the Union" | ✅ |
| Applies to products already on the market, from 11 September 2026 | Guidance point 210 | "the obligation to comply with Article 14 applies from 11 September 2026 to all products with digital elements that fall within the scope of the CRA, including products with digital elements placed on the market before 11 December 2027" | ✅ |
| No retroactive reporting | Guidance point 217 | "the manufacturer is not required to report vulnerabilities of whose active exploitation it had already become aware before 11 September 2026" | ✅ |
| The platform is live | ENISA, 11 Sep 2026 | "has deployed the initial operating capability of the Single Reporting Platform (SRP)" | ✅ |
| The platform is a structured form, no API | ENISA SRP FAQ 15, stored at `docs/research/eur-lex/enisa-cra-srp-faq-2026-12-12.txt` | "no Application Programming Interface (API) will be provided at the initial release of the SRP, so notifications must be submitted through the platform interface" | ✅ |
| Field 7, every affected version | SRP Glossary, field 7 | "enter every affected version, release, build, model, or firmware revision" | ✅ |

- **A month, counted conservatively:** the product shows the incident's final
  report due the same day and hour of the following month; when that day does
  not exist, 21:00 UTC on the last day of the month, which is midnight in the
  Union's easternmost time zone. Under Regulation 1182/71 a period in months
  ends at the end of that day, so the date shown is never later than the legal
  one. The first version clamped on the UTC date and could show a day late
  (second-opinion review of 2026-12-12).
- **"Unless the relevant information has already been provided"** (14(2)(b)
  and (c), 14(4)(b) and (c)): the screen says so under the later stages and
  lets the manufacturer record the time the information was provided.
- **A measure available before awareness:** the 14 days of 14(2)(c) are
  counted from awareness. The Regulation does not address it; a deadline
  before the obligation arose could not be met.
- **Not verified:** ENISA says the platform moved to version 1.5 on
  1 December 2026 and that its documentation is being updated; the stored
  glossary may lag the form. The Article 14(10) implementing act on format, if
  adopted, would prevail. The platform itself (behind EU Login) was not seen.

## Cyber Resilience Act: the declaration of conformity follows the documentation and, for Class I, II and critical, the certificate (read 2026-12-11)

<!-- meta: theme=scoping; type=law-misread; date=2026-12-11; surfaces=data,ui,doc-gen; guard=packages/regulatory-data/test/cra-doc-assembly.test.ts -->

- **Sources read on 2026-12-11:** Articles 13(3), 13(4), 13(12), 31 and 32, Annex I
  Part I point (2) and Annex VIII Part III in the stored text
  `docs/research/eur-lex/cra-2024-2847-en.txt`; Commission guidance on the
  application of the CRA, C/2026/6013, OJ C, 17.11.2026, ELI
  `http://data.europa.eu/eli/C/2026/6013/oj`, read in a headless browser and
  stored at `docs/research/eur-lex/cra-guidance-c-2026-6013-en.txt` (sha256 fdaff655d5ec57e8…), sections 6 and 9.1.
- **Why it is here:** a second-opinion review of the CRA dossier found that a
  Class I, Class II or critical product got "Declaration of Conformity ready"
  as soon as the 19 requirements scored 3, with no certificate and with the
  risk assessment and test reports still "to complete".

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Documentation first, declaration after the procedure | Art. 13(12) | "Before placing a product with digital elements on the market, manufacturers shall draw up the technical documentation referred to in Article 31. They shall carry out the chosen conformity assessment procedures as referred to in Article 32 or have them carried out. Where compliance […] has been demonstrated by that conformity assessment procedure, manufacturers shall draw up the EU declaration of conformity […]" | ✅ |
| Under Module C the declaration follows the type certificate | Annex VIII, Part III, points 1 and 3 | "[…] ensures and declares that the products with digital elements concerned are in conformity with the type described in the EU-type examination certificate […]" | ✅ |
| The risk assessment says which Part I(2) requirements apply | Art. 13(3) | "The cybersecurity risk assessment shall indicate whether and, if so in what manner, the security requirements set out in Part I, point (2), of Annex I are applicable to the relevant product with digital elements […]" | ✅ |
| A requirement that does not apply is justified in the technical documentation | Art. 13(4) | "Where certain essential cybersecurity requirements are not applicable to the product with digital elements, the manufacturer shall include a clear justification to that effect in that technical documentation." | ✅ |
| Part I(2) is "where applicable" | Annex I, Part I, point (2) | "On the basis of the cybersecurity risk assessment referred to in Article 13(2) and where applicable, products with digital elements shall:" | ✅ |
| Class I and Module A | Guidance, point 149 | "[…] for an important product with digital elements of class I to be eligible for the internal control procedure, (i) all the applicable requirements of a relevant harmonised standard need to be applied; and (ii) the standard’s scope needs to cover at least all the cybersecurity risks associated to that product’s core functionality." | ✅ |
| Article 14 applies to products already on the market | Guidance, point 210 | "[…] the obligation to comply with Article 14 applies from 11 September 2026 to all products with digital elements that fall within the scope of the CRA, including products with digital elements placed on the market before 11 December 2027." | ✅ |
| Article 14 deadlines | Guidance, point 215 | "[…] within 24 hours of becoming aware […] within 72 hours of becoming aware […] within 14 days after a corrective or mitigating measure is available for actively exploited vulnerabilities, or within one month after the 72-hour notification for severe incidents." | ✅ |

**Defects fixed the same day.** The documents screen now says, for Class I,
Class II and critical products, that the draft declaration is signed only
after the notified body's certificate; the technical documentation opens
with what must still be supplied before signing (`craBeforeSigning`); the
declaration no longer asserts whether the Official Journal cites a
harmonised standard (a fact that changes without a release, in a document
kept ten years); a critical product's route reads "Module B+C or H" (Article
32(4) opens 32(3)); the iv.2 label carries "advanced security purposes" as
the Annex IV title does.

## Pay Transparency Directive, Article 10(2): the seven elements of a joint pay assessment (read 2026-12-17)

<!-- meta: theme=documents; type=law-misread; date=2026-12-17; surfaces=ui,doc-gen; guard=apps/core-api/test/pay-transparency-jpa-elements.test.ts -->

- **Source read on 2026-12-17:** Directive (EU) 2023/970 of the European
  Parliament and of the Council of 10 May 2023, OJ L 132, 17.5.2023, p. 21,
  Article 10, on EUR-Lex (CELEX 32023L0970, English), read in a headless
  browser and stored at `docs/research/eur-lex/pay-transparency-2023-970-en.txt`
  (sha256 684dfdf1f53e86b9…), lines 724 to 788.
- **Why it is here:** the joint pay assessment screen and the report it writes
  spoke of « six statutory elements », lettered the measures (e) and the review
  of the previous assessment (f), and left out point (e) altogether.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Point (e) | Art. 10(2)(e) | "the proportion of female and male workers who benefited from any improvement in pay following their return from maternity or paternity leave, parental leave or carers’ leave, if such improvement occurred in the relevant category of workers during the period in which the leave was taken;" | ✅ |
| Point (f) | Art. 10(2)(f) | "measures to address differences in pay if they are not justified on the basis of objective, gender-neutral criteria;" | ✅ |
| Point (g) | Art. 10(2)(g) | "an evaluation of the effectiveness of measures from previous joint pay assessments." | ✅ |
| When the assessment is due | Art. 10(1) | "[…] a joint pay assessment where all the following conditions are met: (a) the pay reporting demonstrates a difference in the average pay level between female and male workers of at least 5 % in any category of workers; (b) the employer has not justified such a difference in the average pay level on the basis of objective, gender-neutral criteria; (c) the employer has not remedied such an unjustified difference in the average pay level within six months of the date of submission of the pay reporting." | ✅ |

**Defects fixed the same day.** The screen and the report letter the measures
(f) and the review (g), and each category records point (e) as text, since
the pay file carries no leave data. Reports written before the fix keep their
old letters; a report written again from the screen carries the new ones.

**Same day, the documents in the organisation's language.** The pay gap
report called an unexplained gap of 5 % « the directive's Article 10
joint-pay-assessment trigger ». Article 10(1) sets three conditions together:
the 5 % difference, no justification on objective, gender-neutral criteria,
and no remedy within six months. The report now says so, in the 22 languages
it is written in (`apps/core-api/src/lib/pay-gap/report-i18n.ts`, guard
`apps/core-api/test/pay-gap-report-content.test.ts`), and so does the
prompt of the AI summary (`apps/ai-service/src/lib/pay-transparency-prompts.ts`),
which used the same words.
