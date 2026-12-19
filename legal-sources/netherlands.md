# Netherlands — legal sources (verified)

## Cyberbeveiligingswet (Cbw) — NIS2 transposition (wetsvoorstel 36.764)

<!-- meta: theme=statute,framework; type=reference; date=2026-06-07; surfaces=data,docs; guard=none -->

- **Official citation:** Cyberbeveiligingswet, Kamerstukdossier 36 764 — implements
  Directive (EU) 2022/2555 (NIS2). **Not yet in force** as of the retrieval date.
- **Status (2026-06-07):** Passed the **Tweede Kamer on 2026-04-15** (together with
  the Wet weerbaarheid kritieke entiteiten / CER). Now before the **Eerste Kamer**
  (committees DIGI + J&V reported 2026-06-02, awaiting government response).
  Government target: Cbw + Wwke + lower regulations **in force simultaneously in
  Q2 2026**. NL missed the NIS2 deadline of **2024-10-17** (transposition delayed).
- **Official URLs:**
  - Eerste Kamer dossier: https://www.eerstekamer.nl/wetsvoorstel/36764_cyberbeveiligingswet
  - Tweede Kamer dossier: https://www.tweedekamer.nl/kamerstukken/wetsvoorstellen/detail?qry=wetsvoorstel%3A36764&cfg=wetsvoorsteldetails
  - Rijksoverheid (Tweede Kamer vote, 2026-04-15): https://www.rijksoverheid.nl/actueel/nieuws/2026/04/15/tweede-kamer-stemt-in-met-wetsvoorstellen-cyberbeveiligingswet-en-wet-weerbaarheid-kritieke-entiteiten
  - NCSC — zorgplicht: https://www.ncsc.nl/cyberbeveiligingswet-nis2/zorgplicht
  - RDI — FAQ Cyberbeveiligingswet: https://www.rdi.nl/onderwerpen/cyberbeveiligingswet/veelgestelde-vragen
- **Retrieved + read:** 2026-06-07 (NCSC zorgplicht page read directly via fetch;
  status corroborated across Eerste Kamer + Tweede Kamer + Rijksoverheid pages).

### Verified facts

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Transposes NIS2 | Cbw (title) | "Regels ter implementatie van Richtlijn (EU) 2022/2555 … (Cyberbeveiligingswet)" | ✅ |
| Passed Tweede Kamer 2026-04-15 | Rijksoverheid news | "Tweede Kamer stemt in met wetsvoorstellen Cyberbeveiligingswet en Wet weerbaarheid kritieke entiteiten" (15-04-2026) | ✅ |
| Not yet in force; target Q2 2026 | Rijksoverheid / Eerste Kamer | government aims for Cbw + Wwke + lagere regelgeving in force "gelijktijdig" in Q2 2026; still before Eerste Kamer | ⏳ target, not final |
| **Zorgplicht is RISK-BASED, not a prescriptive national framework** | NCSC — zorgplicht | "Organisaties zijn zelf verantwoordelijk voor het vaststellen welke maatregelen passend zijn. Risicomanagement vormt hierbij de basis." | ✅ |
| Measures = the 10 NIS2 Art. 21(2) measures (verbatim NIS2, no national reframing) | NCSC — zorgplicht | risicoanalyse · incidentenbehandeling · bedrijfscontinuïteit · beveiliging toeleveringsketen · cyberhygiëne en opleiding · beveiliging netwerk- en informatiesystemen · personeel/toegangsbeleid/assetbeheer · multifactor-authenticatie · cryptografiebeleid · beoordeling effectiviteit | ✅ |
| **No mandated national technical baseline** — guidance only | NCSC; BZK mapping | NCSC refers to "de basisprincipes van digitale weerbaarheid"; BZK published a mapping of NIS2 measures to **NEN-EN-ISO/IEC 27002**; **BIO** (Baseline Informatieveiligheid Overheid) is referenced as "in lijn" but applies to **government**, not all NIS2 entities | ✅ |
| Supervisor (toezichthouder) | RDI FAQ | Rijksinspectie Digitale Infrastructuur (RDI) supervises a set of sectors; sectoral supervisors for others; Min. J&V system responsibility | ✅ |
| CSIRT + registration | NCSC FAQ | NCSC is both national CSIRT and sectoral CSIRT for designated sectors; entities **register with NCSC** (national register); significant incidents reported **within 24h** to CSIRT + supervisor | ✅ |

### DECISIVE conclusion — NL is a NIS2-SUBSTRATE country, NOT native-framework

NL does **not** designate a single mandated national technical security
baseline/framework for NIS2 entities — unlike **FR ReCyF**, **IT Misure ACN**,
**DE IT-Grundschutz**, **BE CyberFundamentals (CyFun)**. The Cyberbeveiligingswet
enacts the NIS2 Article 21(2) measures as a **risk-based duty of care (zorgplicht)**
that each organisation operationalises itself; the state provides *guidance* and a
*mapping to ISO/IEC 27002*, and BIO covers government only.

**Product implication (the question this verification was opened for):** there is
**no real native framework to author a native assessment tree from**, and the
native-framework-supremacy invariant forbids fabricating/crosswalking one. So **NL must stay on the NIS2 substrate**
(like PT) — the correct NL support is: NIS2-substrate assessment + **NL-law
citations (Cyberbeveiligingswet)** + **Dutch (`nl`) i18n** + NL CSIRT/authority
routing (**NCSC** registration/CSIRT, **RDI** supervisor). It is **NOT** a native
tree. Contrast **BE**, which *does* have a real native framework (CyFun) and can go
fully native.

### Still to pin (next `verify-legal-source` pass, once enacted)

- Exact **entry-into-force** date + article once the Cbw is published in the
  **Staatsblad** (currently only a Q2-2026 target; read the gazette PDF then).
- Exact statutory **article numbers** for the zorgplicht (Art. 21-equivalent),
  the registration duty, and the 24h/72h/1-month incident-reporting timeline,
  from the enacted text (the page sources above are official guidance, not the
  gazette body).
- Confirm the **full list of RDI-supervised sectors** vs sectoral supervisors.

---

## UPDATE 2026-07-27: the act is adopted, published, and enters into force on 15 August 2026

<!-- meta: theme=statute,incident,registration; type=reference,status-error; date=2026-07-27; surfaces=data,ui,marketing; guard=apps/web/test/transposition-status-truthfulness.test.ts -->

The section above dated from 2026-06-07 and left three points "still to pin".
Two are now settled at the source; the text has moved a great deal since.

### Official chronology

| Step | Date | Source |
|---|---|---|
| Adoption by the Tweede Kamer | 2026-04-15 | Rijksoverheid |
| **Adoption by the Eerste Kamer** | **2026-07-07** | eerstekamer.nl, « aangenomen na stemming bij zitten en opstaan » (19 groups in favour, FVD against) |
| Signature | 2026-07-08 | « Gegeven te 's-Gravenhage, 8 juli 2026 — Willem-Alexander / De Minister van Justitie en Veiligheid, D.M. van Weel » |
| **Publication in the Staatsblad** | **2026-07-10** | **Stb. 2026, 187**, « Uitgegeven de tiende juli 2026 » |

⚠️ The Eerste Kamer dossier page still showed an **empty** Staatsblad section
on 2026-07-27: it is not up to date. The publication is established by the
Staatsblad itself, not by the parliamentary dossier.

### The three instruments, not to be confused

| Number | Type | Content |
|---|---|---|
| **Stb. 2026, 187** | Wet | **Cyberbeveiligingswet (Cbw)**: transposes Directive (EU) 2022/2555 |
| Stb. 2026, 188 | Wet | Wet weerbaarheid kritieke entiteiten: transposes Directive **2022/2557 (CER)**, a separate text |
| **Stb. 2026, 189** | AMvB | **Cyberbeveiligingsbesluit (Cbb)**: implementing measures **and the setting of the entry-into-force date** |

### Verified facts (verbatim)

| Fact | Where | Verbatim (Dutch) | Status |
|---|---|---|---|
| ⚠️ **The act itself sets NO date** | art. 107 Cbw | "Deze wet treedt in werking op **een bij koninklijk besluit te bepalen tijdstip**, dat voor de verschillende artikelen of onderdelen daarvan verschillend kan worden vastgesteld." | ✅ |
| ⚠️ **Entry into force: 15 August 2026**, set by the AMvB | art. 35 Cbb (Stb. 2026, 189) | "De Cyberbeveiligingswet en dit besluit **treden in werking met ingang van 15 augustus 2026**." | ✅ |
| Acknowledged derogation from the « vaste verandermomenten » | explanatory memorandum to the Cbb | "Hierbij wordt **afgeweken van de vaste verandermomenten en de minimuminvoeringstermijn**, omdat de Cbw en het Cbb strekken [tot implementatie]" | ✅ |
| Short title | art. 108 Cbw | "Deze wet wordt aangehaald als: **Cyberbeveiligingswet**." | ✅ |
| National register of entities | art. 43 Cbw | "Artikel 43 (**nationaal register van entiteiten**)" ; "Het nationale register, genoemd in artikel 43, komt **uiterlijk één maand na de inwerkingtreding van artikel 43** tot stand." | ✅ |
| **Anchor = becoming aware**, not detection | art. 25 et seq. Cbw | "binnen **24 uur nadat zij kennis heeft gekregen** van het significante incident" ; "binnen **72 uur nadat zij kennis heeft gekregen**" | ✅ |
| ⚠️ **Two recipients**: the CSIRT AND the competent authority | art. 25 et seq. Cbw | "een melding in bij **haar CSIRT en haar bevoegde autoriteit**" | ✅ |
| Derogation for trust service providers: 24 h | art. 25 et seq. Cbw | "entiteit die een **vertrouwensdienst** aanbiedt onverwijld of, indien dat niet mogelijk is, **binnen 24 uur** … een melding" | ✅ |

### Product consequence (corrected on 2026-07-27)

`countries-seo.ts` carried `transpositionStatus: "in_progress"` with
`transpositionDate: "2026-Q3"`. Both were wrong on 27 July:

- **`in_progress`** although the act had passed both chambers, been signed by the
  King and published in the Staatsblad. The correct state is `adopted` (adopted, in
  force at a future date), the status introduced for Austria.
- **`2026-Q3`** although the exact date is set at **15 August 2026**. A vague
  quarter was hiding a deadline **19 days** away at the time of the correction.

Corrected to `adopted` / `2026-08-15`. The Netherlands is the second case of the
`adopted` status, which confirms that it was not an Austrian exception.

### Still to pin

- The exact article numbers of the zorgplicht (art. 21 equivalent) and of the
  notification regime, read in the body of the Cbw rather than inferred from the
  section headings.
- The full list of the sectors supervised by the RDI vs the sectoral supervisors,
  now readable in the **Cyberbeveiligingsbesluit**.
- The conclusion "NL is a NIS2-SUBSTRATE country, NOT native-framework" of the
  2026-06-07 section remains valid and must be **re-verified against the Cbb**,
  which is the text liable to introduce a technical baseline if one were to exist.

---

## CORRECTION 2026-07-29: "NIS2 substrate, no national framework" was misleading

<!-- meta: theme=statute,framework; type=reference,law-misread; date=2026-07-29; surfaces=data,docs,marketing; guard=none -->

The 2026-06-07 section concludes in bold: **"NL is a NIS2-SUBSTRATE country, NOT
native-framework"**, with the product implication that there would be **"no real
native framework to author a native assessment tree from"**.

That conclusion was drawn **before** the publication of the Cyberbeveiligingsbesluit
(Cbb, Stb. 2026, 189, published on 10 July 2026). The "Still to pin" section of
2026-07-27 explicitly asked for it to be re-verified against that text. Done on
2026-07-29, by reading the official Staatsblad PDF. **It must be corrected.**

### What the Cbb actually contains

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The measures ARE elaborated in national law | Cbb, **Hoofdstuk 4 « Zorgplicht », art. 5 to 19** | one article per theme: beleid beveiliging · risicomanagement · incidentenbehandeling · bedrijfscontinuïteit · **beveiliging van de toeleveringsketen** · verwerven/ontwikkelen/onderhouden · cyberhygiëne en opleiding · cryptografie · personeel · toegangsbeleid · beheer van assets · attenderingen en dreigingsinformatie · evaluatie · nadere regels | ✅ |
| Concrete and auditable obligations, not open principles | art. 10 Cbb | « De entiteit **legt dat beleid schriftelijk vast en past dat beleid aantoonbaar toe** [...] **toetst** of haar rechtstreekse leveranciers [...] voldoen aan de beveiligingseisen [...] **controleert dit periodiek**. » | ✅ |
| Legal status of these measures: a floor | Nota van toelichting Cbb | « deze maatregelen **het minimumniveau vormen** en passend en evenredig toegepast moeten worden, afhankelijk van de risicoanalyse van de betreffende entiteit » ; « de open norm uit de Cbw blijft leidend » | ✅ |
| Training of directors imposed, with a certificate | Cbb, **Hoofdstuk 5 « Training », art. 20-22** | doel van de training · eisen aan de training · **eisen aan het certificaat** | ✅ |
| NO normative reference to a technical standard | body of the Cbb | **zero occurrences** of « ISO/IEC 27001 », « ISO/IEC 27002 », « NEN » in the text | ✅ |
| The BIO remains reserved to the public administration | Nota van toelichting | « In de ministeriële regeling onder de Cbw **voor de sector overheid** zullen de specifieke bepalingen uit de BIO worden opgenomen » | ✅ |
| Relationship to the ISO standards: comparison, not incorporation | Nota van toelichting | « De verplichtingen ten aanzien van de zorgplicht in het Cbb **gaan in grote lijnen niet verder dan** reeds bestaande verplichtingen van genoemde ISO-standaarden en de BIO » | ✅ |

### Correct wording

Neither "a CyFun-style national framework" nor "nothing national". Both extremes are wrong:

- **There is no** catalogue of controls, no assurance levels, no thresholds and no
  certification scheme. Nothing equivalent to CyFun (BE), ZSIS (HR), ReCyF (FR) or
  the misure ACN (IT). On this point the 7 June 2026 section was right.
- **There is** a national elaboration of the measures in law: fifteen articles in
  chapter 4, qualified as a minimum by the explanatory memorandum, plus a chapter on
  the training of directors. Telling a Dutch entity that it only has a general
  best-efforts obligation is false.

### Product implication, revised

The implication "NL must stay on the NIS2 substrate (like PT) [...] It is NOT a native
tree" underestimated the work. There is a national structure on which to align the
assessment: articles 5 to 19 of the Cbb. Lighter than a tree with thresholds, but it
is not a mere layer of citations on top of the NIS2 substrate.

### Scope of the reading

Read: the complete official structure (chapters and article headings) and the full
text of chapter 4, extracted from the Staatsblad PDF `stb-2026-189.pdf`. **Not read
article by article**: chapters 6 to 10 (meldingen, register, authorities, personal
data, final provisions). The facts of the 27 July 2026 section on the incident
deadlines remain those of the Cbw, not of the Cbb.

---

## Reading of chapters 6 to 10 of the Cbb: 2026-07-29

<!-- meta: theme=incident,registration,governance; type=reference,needs-check; date=2026-07-29; surfaces=data,ui,marketing; guard=none -->

Completes the partial reading of the same day, which stopped at chapter 5. Source:
official PDF `stb-2026-189` from the Staatsblad.

### Verified facts

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| ⚠️ **The significant-incident criteria ARE NOT in the decree** | art. 23 Cbb | « kunnen de criteria worden vastgesteld **bij regeling van Onze Minister die het aangaat** [...] waarbij onderscheid kan worden gemaakt tussen sectoren, subsectoren, soorten entiteiten en entiteiten »; possibility of setting them **by individual decision** for a given entity | ✅ |
| The entities of the EU implementing acts on significant incidents: the minister may ADD criteria to the EU ones, by regulation, or by decision for a specific entity (corrected 2026-11-20, see below) | art. 23 lid 2 Cbb | « Ten aanzien van de entiteiten waarvoor in uitvoeringshandelingen op grond van artikel 23, elfde lid, van de NIS2-richtlijn nader is gespecificeerd in welke gevallen een incident bij die entiteiten als significant wordt beschouwd, kunnen bij regeling van Onze Minister die het aangaat, na overleg met Onze Minister, naast de hiervoor bedoelde specificaties in uitvoeringshandelingen, aanvullende criteria worden vastgesteld [...]. In plaats van de vaststelling van die aanvullende criteria bij regeling kan Onze Minister die het aangaat, na overleg met Onze Minister, die aanvullende criteria ten aanzien van specifieke entiteiten vaststellen bij besluit. » | ✅ |
| Early warning: 4 NL fields on top of the legal base | art. 24 Cbb | a. « het **vermoedelijke tijdstip van de aanvang** » · b. nature + perceptible consequences (if possible) · c. « een **prognose van de hersteltijd** » (if possible) · d. measures taken or planned (if possible) | ✅ |
| Filing via a single ministerial reporting point | art. 25 Cbb | « wordt gedaan bij een hiervoor door Onze Minister ingericht **meldpunt** » | ✅ |
| Register: self-classification + KvK number | art. 27 Cbb | a. « de vermelding of zij de registratie doet als **essentiële entiteit, belangrijke entiteit of entiteit die domeinnaamregistratiediensten verleent** » · b. « het nummer, bedoeld in **artikel 9, onderdeel a, van de Handelsregisterwet 2007** », or foreign equivalent | ✅ |
| ⚠️ **The competent authorities are NOT designated by the decree** | art. 28 Cbb | « **kunnen** de autoriteiten, bedoeld in artikel 51, tweede lid, onderdeel i, van de wet, **worden aangewezen** » by ministerial order | ✅ |
| Retention of personal data: 60 months | art. 29 Cbb | « doch uiterlijk binnen **60 maanden** na de eerste verwerking verwijderd »; register: 60 months after the last confirmation of accuracy | ✅ |
| Financial entities: double reporting DORA + CSIRT | art. 30 Cbb | the notification under art. 19 of the DORA Regulation is made « **tevens** bij het [...] aangewezen CSIRT voor de sectoren bankwezen en infrastructuur voor de financiële markt » | ✅ |
| The Drinkwaterbesluit is amended | art. 33 Cbb | art. 15 becomes « Toezicht door de eigenaar en **risicobeoordeling en risicobeheer** van het watervoorzieningssysteem » | ✅ |
| Repeal of the NIS1 decree | art. 34 Cbb | « Het **Besluit beveiliging netwerk- en informatiesystemen wordt ingetrokken**. » | ✅ |

**Corrected 2026-11-20.** Art. 23 lid 2 re-read in the official XML
(https://zoek.officielebekendmakingen.nl/stb-2026-189.xml, sha256
`fca2f201922bafccdb9b2baefdbd904ca5b75244e3f6f0e719335cc73a2d941c`). The row
above said « Exception: digital infrastructure », with a paraphrase. Wrong twice.
The lid names no sector: it covers the entities for which the implementing acts
of art. 23(11) of the directive specify when an incident is significant, which
Implementing Regulation (EU) 2024/2690 does for the eleven categories that art. 4
Cbb lists (DNS, TLD registries, cloud, data centres, content delivery networks,
managed services, managed security services, online marketplaces, search
engines, social networks, trust services). That leaves out the internet exchange
points and the electronic-communications providers of the digital-infrastructure
sector, and takes in the managed (security) service providers and the digital
providers of bijlage 2. And the lid is no exception: the EU criteria apply to
those entities, and the minister may add criteria to them.

### The two open questions REMAIN open after reading the decree

The 2026-06-07 section listed "confirm the full list of RDI-supervised sectors" as
still to pin, "now readable in the Cyberbeveiligingsbesluit". **That is false: the Cbb
does not designate them**, it empowers a ministerial order to do so (art. 28).

Likewise, the significant-incident threshold, the datum that starts the 24 h clock and
would feed the product directly, **does not yet exist in Dutch law** for most sectors.
On 15 August 2026, the obligation to notify enters into force without the threshold
being published, except for digital infrastructure.

**Product consequence**: do not encode an NL incident threshold or NL authority routing
until the ministerial orders have been published. Both entries remain `needs-check`, and
that is the reason this section carries that type despite the verified facts next to them.

**Corrected 2026-11-20.** The threshold paragraph above was already false for the
sectors of the Cyberbeveiligingsregeling IenW when it was written: that
regulation, which sets the significance criteria of its sectors in arts. 15 to
28, was published on 2026-07-13 (Stcrt. 2026, 24093). By 2026-08-15 two more had
been published: the Cyberbeveiligingsregeling sector overheid (art. 6) and the
Cyberbeveiligingsregeling voor de zorg (art. 2.2). All three are in force from
that day, so in those sectors the obligation to notify did not start without its
threshold. The exception was not "digital infrastructure" either (correction
above). Verbatim in the section « 2026-11-20: the significance criteria of three
ministerial regulations, read ». The product still states no Dutch figure.

---

## CORRECTION 2026-07-30: the competent authorities ARE designated, by art. 15 Cbw

<!-- meta: theme=statute,governance; type=reference,law-misread; date=2026-07-30; surfaces=data,ui,marketing; guard=none -->

The 2026-07-29 section concludes that "the competent authorities are NOT designated
by the decree" on the ground that art. 28 Cbb empowers a ministerial order to do so.
**That is false, and the claim was published the same day on eight surfaces**, including
production pages. Cause: the Staatsblad PDF had lost the tables at extraction, so
the art. 15 table was invisible. The **official XML** (`stb-2026-187.xml`, 317 KB
versus 226 KB for the PDF) contains them.

Art. 28 Cbb concerns the authorities of art. **51, tweede lid, onderdeel i**, which
is a narrow subset. It says nothing about the general regime.

### Verified fact: art. 15 Cbw, verbatim

« De bevoegde autoriteit is voor de entiteiten in de sectoren en subsectoren,
genoemd in bijlage 1 en bijlage 2 van deze wet: »

| Bevoegde autoriteit | Sector (subsector) |
|---|---|
| Minister van **Binnenlandse Zaken en Koninkrijksrelaties** | overheid — centrale overheden ; decentrale overheden, **uitgezonderd de waterschappen** |
| Minister van **Economische Zaken** | digitale infrastructuur · beheer van ICT-diensten (B2B) · ruimtevaart · post- en koeriersdiensten · vervaardiging (informaticaproducten en elektronische/optische producten ; elektrische apparatuur ; machines n.e.g. ; motorvoertuigen, aanhangers en opleggers ; andere transportmiddelen) · digitale aanbieders |
| Minister van **Financiën** | bankwezen · infrastructuur voor de financiële markt |
| Minister van **Infrastructuur en Waterstaat** | vervoer (lucht, spoor, water, weg) · drinkwater · afvalwater · afvalstoffenbeheer · vervaardiging, productie en distributie van chemische stoffen · overheid — decentrale overheden **alleen voor de waterschappen** |
| Minister van **Klimaat en Groene Groei** | energie (elektriciteit, stadsverwarming en -koeling, aardolie, aardgas, waterstof) |
| Minister van **Landbouw, Visserij, Voedselzekerheid en Natuur** | productie, verwerking en distributie van levensmiddelen |
| Minister van **Volksgezondheid, Welzijn en Sport** | gezondheidszorg · vervaardiging van medische hulpmiddelen en medische hulpmiddelen voor in-vitrodiagnostiek |

- **art. 15 lid 2**: the Minister of Economic Affairs is the competent authority for
  the entities that provide domain name registration services.
- **art. 15 lid 3**: the Minister of Education, Culture and Science is the competent
  authority for the higher education institutions designated under art. 11.

### Consequence: « overheid » is a sector, and public-admin is unblocked

The table names an **overheid** sector with the sub-sectors *centrale
overheden* and *decentrale overheden*, and it splits the latter: the
**waterschappen** fall under Infrastructuur en Waterstaat, everything else under BZK.
The absence note of `public-admin.ts` invoked art. 28 Cbb and the absence of
annexes; both grounds fall away. What remains to be found is the Dutch **signatory
roles**, which appear nowhere in the act.

### The RDI does NOT appear in this table

The 2026-06-07 section said, based on an RDI FAQ, that the RDI "supervises a set
of sectors". The art. 15 table does not name it: it designates ministers only. The
RDI most likely acts **under** a minister (Economische Zaken for digital
infrastructure), but that link has not been read. **Do not write "your supervisor
is the RDI" without having verified it.**

### Method lesson, to remember

The Staatsblad PDF **loses the tables**. Two false claims came out of it on
29 July 2026: "no readable sector list" and "no authority designated". For any
Dutch text, **read the XML** (`.xml` on zoek.officielebekendmakingen.nl), not
the PDF.

---

## 2026-07-30: who signs for a Dutch public entity (last `public-admin` blocker)

<!-- meta: theme=governance,scoping,registration; type=reference,wrong-citation; date=2026-07-30; surfaces=data,ui,doc-gen; guard=packages/regulatory-data/test/country-configs-public-admin.test.ts -->

`public-admin.ts` kept NL absent for **one** remaining reason: `signatoryRoles`.
The module comment said, rightly, that a guessed signatory role would be
worse than nothing: "a wrong signatory role is a document a public body
files with the wrong person's name on it".

This was not an unknown: the three Dutch organic acts each name explicitly, in a
dedicated article, the person who represents the local authority **in en buiten
rechte**. They had to be read.

### Source

Official consolidated text, `wetten.overheid.nl` (Basis Wetten Bestand, official
publication of the Dutch government). Retrieved on **2026-07-30**.

Method note: `WebFetch` **truncates** these pages (they weigh 1.9 to 2.8 MB) and
returns « artikel niet gevonden » although the article is indeed there. The form
`curl -sSL "https://wetten.overheid.nl/jci1.3:c:<BWBR>&artikel=<n>"` followed by
local extraction works. The 404 on `/0/xml` does not mean absent: it is the
wrong URL form. Same family of error as the Staatsblad PDF/XML above.

### Verified facts (verbatim)

| fact | article | verbatim | status |
|---|---|---|---|
| The mayor represents the municipality | Gemeentewet art. 171 lid 1 (BWBR0005416) | « De burgemeester vertegenwoordigt de gemeente in en buiten rechte. » | verified |
| …and may delegate that representation | Gemeentewet art. 171 lid 2 | « De burgemeester kan de in het eerste lid bedoelde vertegenwoordiging opdragen aan een door hem aan te wijzen persoon. » | verified |
| The King's Commissioner represents the province | Provinciewet art. 176 lid 1 (BWBR0005645) | « De commissaris vertegenwoordigt de provincie in en buiten rechte. » | verified |
| …and may delegate | Provinciewet art. 176 lid 2 | « De commissaris kan de in het eerste lid bedoelde vertegenwoordiging opdragen aan een door hem aan te wijzen persoon. » | verified |
| The chair represents the waterschap; delegation requires the consent of the executive board | Waterschapswet art. 95 (BWBR0005108) | « De voorzitter vertegenwoordigt het waterschap in en buiten rechte. Indien de voorzitter aan een ander machtiging verleent tot vertegenwoordiging, behoeft deze machtiging de instemming van het dagelijks bestuur. » | verified |
| The chair **signs** all documents issued by the two bodies | Waterschapswet art. 94 lid 4 | « Hij ondertekent alle stukken welke van het algemeen en het dagelijks bestuur uitgaan. » | verified |
| The legal title is `voorzitter`, **not** `dijkgraaf` | Waterschapswet, full text | 0 occurrences of « dijkgraaf » / « watergraaf » in BWBR0005108 | verified (negative) |

Art. 94 lid 4 is the most useful of the seven: it is a **signature** clause,
not merely a representation clause. It is exactly the field this module fills.

### Audit chamber: mandatory at all three tiers

| fact | article | verbatim | status |
|---|---|---|---|
| Municipal audit chamber mandatory | Gemeentewet art. 81a | « De raad stelt een rekenkamer in. » | verified |
| Provincial audit chamber mandatory | Provinciewet art. 79a | « Provinciale staten stellen een rekenkamer in. » | verified |
| Waterschap audit chamber mandatory | Waterschapswet art. 51aa | « Het algemeen bestuur stelt een rekenkamer in. » | verified |
| Preventive financial supervision of the province over the municipality | Gemeentewet art. 203 lid 1 | the budget « behoeven de goedkeuring van gedeputeerde staten » when it is not structurally balanced | verified |
| The national Court of Audit audits **only** the State | Grondwet art. 76 (BWBR0001840) | « De Algemene Rekenkamer is belast met het onderzoek van de ontvangsten en uitgaven van het Rijk. » | verified |

⚠️ Consequence not to miss: the **Algemene Rekenkamer does not audit** the
municipalities, provinces and waterschappen. Its constitutional mandate stops at the
Rijk. Writing "your supreme auditor is the Algemene Rekenkamer" to a Dutch
municipality would be false. For local authorities, the body is the local
`rekenkamer`, plus the province's toezicht interbestuurlijk (art. 203).

Drift note: the provincial article was art. 79p in our implicit notes; it is
**[Vervallen per 01-01-2023]**. The live one is **79a**.

### Identifier: the KvK also covers the ministries

| fact | article | verbatim | status |
|---|---|---|---|
| Legal persons governed by public law are entered in the handelsregister; in place of the State, it is the **ministries** and their designated departments that are entered | Handelsregisterwet 2007 art. 6 lid 1 onder c (BWBR0021777) | « een publiekrechtelijke rechtspersoon, met dien verstande dat in plaats van de Staat de ministeries, bedoeld in artikel 2.1, eerste lid, van de Comptabiliteitswet 2016 en de dienstonderdelen van een ministerie die overeenkomstig artikel 2.20 van de Comptabiliteitswet 2016 zijn aangewezen worden ingeschreven. » | verified |

A useful and non-obvious coincidence: the unit of registration in the register
(ministry + designated `dienstonderdeel`) is **exactly** the unit of scope
adopted by art. 8 lid 1 onder g Cbw (« de ministeries, met inbegrip van de
daartoe behorende dienstonderdelen »). The KvK-nummer therefore identifies a
Dutch public entity in scope without ambiguity, at every tier.
This is consistent with `org-identifiers.ts` (NL → KvK, then BTW).

### The MANAGEMENT BODY is named by the Cbw itself: art. 24 lid 12

This section first concluded that the central tier (ministries, `dienstonderdelen`,
ZBO) remained unverifiable, for lack of an equivalent of art. 171 Gemeentewet for
the State. **False, and for a reason that should have been obvious**: it is not
in the organic acts that one has to look, it is in the Cbw. **Art. 24
(governance)** lists, tier by tier, what counts as « het bestuur ».

It is the same trap as the PDF/XML: looking for the answer in the wrong source.

Verbatim, art. 24 lid 12 Cbw (Stb. 2026, 187):

> 12. Indien de essentiële entiteit een overheidsinstantie is, wordt voor de
> toepassing van dit artikel als het bestuur aangemerkt: a. bij ministeries: de
> minister; b. bij zelfstandige bestuursorganen van de centrale overheid: het
> zelfstandige bestuursorgaan; c. bij provincies: gedeputeerde staten; d. bij
> gemeenten: het college van burgemeester en wethouders; e. bij waterschappen:
> het dagelijks bestuur; f. bij gemeenschappelijke regelingen: het dagelijks
> bestuur van het openbaar lichaam, het bestuur van de bedrijfsvoerings-
> organisatie onderscheidenlijk het gemeenschappelijk orgaan.

⚠️ **Article number**: it is art. **24**, not art. 21. Lid 13 says
« indien artikel 21 niet van toepassing is », which rules out being in art. 21.
Verified by going back up to the heading: `Artikel 24 (governance)`. Art. 21 is the
`zorgplicht` (the measures), art. 24 their approval + the competence of the
directors. The published `/nl-nl` pages already cite art. 24 correctly.

### The two roles are DISTINCT: do not confuse them in the product

| | who | source | used for |
|---|---|---|---|
| **management body** (collegiate) | college van B&W / gedeputeerde staten / dagelijks bestuur / de minister / the ZBO | art. 24 lid 12 Cbw | approving the measures (art. 24 lid 1), carrying the competence + the certificate (lid 2-4) |
| **legal representative** (person) | burgemeester / commissaris / voorzitter | Gemeentewet 171, Provinciewet 176, Waterschapswet 95 | **signing** a filing, a notification, correspondence with an authority |

The approval block of a management report falls under art. 24 lid 12.
The signature at the bottom of a filing falls under the organic act. Putting the
college in a "signatory" box would be as wrong as putting the mayor in a
"management body" box.

### Classification: local authorities are ESSENTIAL by operation of law

`Artikel 8 (essentiële entiteit van rechtswege)`: « 1. De volgende entiteiten
zijn essentiële entiteiten: (…) g. de ministeries, met inbegrip van de daartoe
behorende dienstonderdelen (…) en zelfstandige bestuursorganen van de centrale
overheid (…) ; h. provincies, gemeenten en waterschappen, alsmede openbare
lichamen, gemeenschappelijke organen en bedrijfsvoeringsorganisaties als bedoeld
in artikel 8, eerste, tweede, onderscheidenlijk derde lid, van de Wet
gemeenschappelijke regelingen, voor zover deze (…) kwalificeren als
overheidsinstantie ».

Onder g **and** h are in the **same** art. 8 lid 1: municipalities, provinces and
waterschappen are **essential by operation of law**, on the same footing as the
ministries. No size threshold, no `threshold_dependent`. This is a clear difference
from the private regime, and a direct commercial argument: a Dutch municipality of
12 000 inhabitants is an essential entity.

### Competent authority per tier (art. 15 Cbw, verbatim from the table)

| tier | authority |
|---|---|
| centrale overheden | Onze Minister van Binnenlandse Zaken en Koninkrijksrelaties |
| decentrale overheden, **uitgezonderd de waterschappen** | Onze Minister van Binnenlandse Zaken en Koninkrijksrelaties |
| decentrale overheden, **alleen voor wat betreft de waterschappen** | Onze Minister van Infrastructuur en Waterstaat |

A waterschap therefore does **not** have the same supervisor as a municipality. It is
the only Dutch sub-sector split between two ministers.

### Bijlage 1: the list of forms, verbatim

> Overheid — Centrale overheden : – Ministeries met inbegrip van de daartoe
> behorende dienstonderdelen doch met uitzondering van de inlichtingen- en
> veiligheidsdiensten, bedoeld in de Wet op de inlichtingen- en veiligheids-
> diensten 2017 – Zelfstandige bestuursorganen, voor zover zij kwalificeren als
> overheidsinstantie. Decentrale overheden : – Provincies – Gemeenten –
> Waterschappen – Openbare lichamen, gemeenschappelijke organen en
> bedrijfsvoeringsorganisaties als bedoeld in artikel 8, eerste, tweede,
> onderscheidenlijk derde lid, van de Wet gemeenschappelijke regelingen, voor
> zover deze (…) kwalificeren als overheidsinstantie.

The **inter-municipal cooperation bodies (Wgr)** are therefore in scope by name.
Commercially, it is the most interesting line of the six: these are the pooled IT
services between municipalities, the public MSP profile.

Product decision: `PUBLIC_ADMIN_NL` ships **six** `entityTypes`, each backed by a
verbatim citation: gemeente, provincie, waterschap, ministerie, ZBO, Wgr
cooperation. No blocker left.

---

## 2026-07-30: Cbb art. 10, the only RECURRING supplier obligation in the corpus

<!-- meta: theme=supply-chain; type=reference; date=2026-07-30; surfaces=data,ui,i18n; guard=apps/core-api/test/supplier-risk-factor-nl-verification.test.ts -->

`supplier-risk-factors.ts` carried NL with `factors: []` and
`documentationDuty: true`. The second half was right, the first was a
hole: art. 10 of the Cbb (Stb. 2026, 189) imposes something that **no other
transposition in the corpus imposes**.

### Verified facts (verbatim, Stb. 2026, 189)

| fact | article | verbatim | status |
|---|---|---|---|
| Supply chain security policy, written down and demonstrably applied | Cbb art. 10 lid 1 | « De essentiële entiteit of belangrijke entiteit heeft vastgesteld beleid over de beveiliging van de toeleveringsketen. (…) De entiteit legt dat beleid schriftelijk vast en past dat beleid aantoonbaar toe. » | verified |
| **Verification** that the DIRECT suppliers meet the entity's security requirements, and **periodic check** | Cbb art. 10 lid 2 | « De essentiële entiteit of belangrijke entiteit toetst of haar rechtstreekse leveranciers en rechtstreekse dienstverleners, bedoeld in het eerste lid, voldoen aan de beveiligingseisen, bedoeld in artikel 7, vijfde lid. De entiteit controleert dit periodiek. » | verified |

### What it is not

It is **not** a data-exposure obligation. IT (GV.SC-07.R1(b)), PT (GR.CA-7)
and ES (op.ext.4.2) require documenting *what the supplier has access to*.
The Cbb asks for nothing of the kind. Requiring `dataShared` from a Dutch
operator would be inventing an obligation, which is why the field has its own
key (`complianceVerification`) rather than reusing `dataExposure`.

### Two sentences, hence two conditions

Art. 10 lid 2 contains two distinct obligations, and the second is the one
that counts:

1. **toetst**: verify that the direct suppliers meet the entity's art. 7 lid 5
   requirements.
2. **controleert dit periodiek**: do it again. A one-off verification when the
   relationship starts satisfies the first and fails the second.

No interval is set by the decree. Do not invent one: the product records the
cadence chosen by the entity (`suppliers.review_cadence_months`), it does not
prescribe a duration. The `periodic: true` marker on the factor is a boolean for
that precise reason, and not a number of months.

### Where it lands in the product

The supplier register already had the columns: `last_reviewed_at` (the
verification) and `review_cadence_months` (the periodicity, which the reminder
cron already reads). **No migration.** The Dutch duty is satisfied with the
"Mark as reviewed" button plus a non-zero cadence.

⚠️ Trap avoided, worth knowing. The evaluator in `suppliers.routes.ts` returned
`documented: false` for any unknown key, and an undocumented factor imposes
a risk floor of 50. Adding the factor without teaching the key to the
evaluator would have put **all** Dutch suppliers at a risk of 50
permanently, with no field able to lift it. The `switch` now has
an exhaustiveness guard (`const unhandled: never`) that turns that omission into
a compile error.

Deliberate choice: an **overdue** check remains `documented: true`. The question
asked is "is a periodic verification in place", not "is it up to date"; the
reminder cron already chases `next_review_due_at`, and flipping that boolean
would punish the same failure twice.

---

## 2026-10-29: the act in force, read again for the Dutch fiche: stages, CSIRTs, register, fines, supervisors

<!-- meta: theme=statute,incident,registration,sanctions,governance,scoping; type=reference,law-misread,status-error,surface-inconsistency,overclaim; date=2026-10-29; surfaces=data,ui,marketing; guard=apps/web/test/country-netherlands-fiche.test.tsx -->

Opened to build the Dutch fiche (`/nl/eu/netherlands`) and to check the English
page (`/en/eu/netherlands`, entry `netherlands` of `apps/web/src/lib/countries-seo.ts`)
against the act. The sections above settle the commencement, the art. 15 table
and the public bodies. They did not carry the incident articles, the CSIRT, the
fines or the supervisors, and their "Still to pin" lists asked for exactly those.

### Sources read (retrieved 2026-10-29)

| Text | Official publication | Read |
|---|---|---|
| Cyberbeveiligingswet | Stb. 2026, 187, official XML `stb-2026-187.xml`; consolidated text BWBR0052872 on wetten.overheid.nl, one version, valid from 2026-08-15 | the whole act, article by article |
| Cyberbeveiligingsbesluit | Stb. 2026, 189, official XML; consolidated text BWBR0052875, one version, valid from 2026-08-15 | arts. 1 to 36, and the explanatory notes on arts. 2, 25 and 27 |
| Cyberbeveiligingsregeling voor de zorg | Stcrt. 2026, 28763 (12 August 2026), amended by Stcrt. 2026, 35238 (22 September 2026); consolidated text BWBR0053034, version valid from 2026-10-06 | the CSIRT article and its explanatory notes |
| Cyberbeveiligingsregeling IenW | Stcrt. 2026, 24093 (3 July 2026) | arts. 3 and 29 |
| Cyberbeveiligingsregeling sector overheid | Stcrt. 2026, 27679 (3 July 2026) | its explanatory note on the CSIRT |
| Designations of supervisors under art. 68 Cbw | Stcrt. 2026, 25628 (EZK), 22079 (KGG), 24155 (IenW), 25479 (LVVN), 27674 (BZK, sector overheid) | in full |
| Samenwerkingsprotocol inzake toezicht Cbw en Wwke | Stcrt. 2026, 29343 | the definitions |
| NCSC pages `registreren`, `meldplicht`, `toezicht-op-de-cyberbeveiligingswet-nis2-hoe-zit-dat`, and the PDF « Doorverwijsboom Cyberbeveiligingswet 2026 » (dated 18-8-2026) | ncsc.nl | in full |

Has the official source moved on since 2026-07-30? The act and the decree have
not: one consolidated version each, valid from 2026-08-15. What moved is the
layer below them: the supervisors were designated, three ministerial
regulations were published, and the health sector got its own CSIRT on
2026-10-06.

### Incident reporting: the articles, the stage names, the clocks

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| Early warning, 24 h from awareness, to both recipients | art. 26 lid 1 Cbw | « een vroegtijdige waarschuwing over het significante incident aan haar CSIRT en haar bevoegde autoriteit. Dit doet zij onverwijld of, indien dat niet mogelijk is, binnen 24 uur nadat zij kennis heeft gekregen van het significante incident. » | verified |
| Notification, 72 h | art. 27 lid 1 Cbw | « binnen 72 uur nadat zij kennis heeft gekregen van het significante incident een melding in bij haar CSIRT en haar bevoegde autoriteit » | verified |
| Trust services: the notification at 24 h | art. 27 lid 2 Cbw | « die een vertrouwensdienst aanbiedt onverwijld of, indien dat niet mogelijk is, binnen 24 uur nadat zij kennis heeft gekregen van het significante incident een melding van het significante incident in bij haar CSIRT en haar bevoegde autoriteit als dat incident gevolgen heeft voor de verlening van haar vertrouwensdienst » | verified |
| Interim report, on request only | art. 28 Cbw | « op verzoek van haar CSIRT of haar bevoegde autoriteit een tussentijds verslag in over relevante updates van de situatie » | verified |
| Final report, one month after the notification | art. 29 lid 1 Cbw | « uiterlijk één maand na de melding, bedoeld in artikel 27, eerste lid, een eindverslag in bij haar CSIRT en haar bevoegde autoriteit » | verified |
| Incident still running: a progress report, then the final report | art. 29 lid 2 Cbw | « in plaats van een eindverslag een voortgangsverslag in [...] Zij dient een eindverslag in binnen één maand nadat het incident is afgehandeld. » | verified |
| One reporting point for every report | art. 25 Cbb | « De melding, bedoeld in artikel 25, eerste lid, van de wet, wordt gedaan bij een hiervoor door Onze Minister ingericht meldpunt. » | verified |
| That point is MijnNCSC, and one report reaches both recipients | NCSC, meldplicht | « Je meldt via het centrale meldpunt op MijnNCSC. Met één melding bereik je in één keer je sectorale CSIRT en de toezichthouder. » ; « Je melding gaat automatisch naar je sectorale CSIRT en naar de toezichthouder. Je hoeft ze dus niet apart te informeren. » | verified |
| The thresholds are sectoral | NCSC, meldplicht (art. 23 Cbb is the power) | « De drempelwaarden voor een melding verschillen per sector. Deze zijn per departement uitgewerkt in ministeriële regelingen. » | verified |

The stage names are the act's own: **vroegtijdige waarschuwing** (art. 26),
**melding** (art. 27), **eindverslag** (art. 29). The directive's Dutch word for
the second stage, « incidentmelding », is not the Cbw's. The section of
2026-07-27 cited "art. 25 et seq."; the exact articles are 26, 27 and 29, and
art. 25 is the duty itself.

### The CSIRT depends on the sector

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| "Onze Minister" in the act | art. 1 Cbw | « Onze Minister: Onze Minister van Justitie en Veiligheid » | verified |
| The CSIRT is designated by AMvB | art. 16 lid 1 Cbw | « Bij of krachtens algemene maatregel van bestuur wordt het CSIRT aangewezen voor elke essentiële entiteit en belangrijke entiteit. » | verified |
| The default CSIRT is the Minister of J&V | art. 2 lid 1 Cbb | « Onze Minister wordt voor essentiële entiteiten en belangrijke entiteiten aangewezen als het CSIRT, bedoeld in artikel 16, eerste lid, van de wet. » | verified |
| ...whose CSIRT tasks the NCSC performs | Nota van toelichting Cbb, on art. 2 lid 1 | « De taken die de Minister van Justitie en Veiligheid als CSIRT op grond van de Cbw moet verrichten zullen in de praktijk worden uitgevoerd door het NCSC. » | verified |
| A minister may designate another CSIRT by regulation | art. 2 lid 2 Cbb | « kan in afwijking van het eerste lid voor essentiële entiteiten en belangrijke entiteiten uit specifieke sectoren en subsectoren, voor specifieke soorten entiteiten en voor specifieke entiteiten een ander dan Onze Minister worden aangewezen als het CSIRT » | verified |
| Health and medical devices: Z-CERT, since 2026-10-06 | art. 1a.1 Cyberbeveiligingsregeling voor de zorg, inserted by Stcrt. 2026, 35238 | « Stichting Z-CERT is het CSIRT voor de sector Gezondheidszorg en de subsector Vervaardiging van medische hulpmiddelen en medische hulpmiddelen voor in-vitrodiagnostiek. » | verified |
| Waterschappen: CERT-WM, since 2026-08-15 | art. 3 Cyberbeveiligingsregeling IenW; art. 29 brings it into force with the Cbw | « In afwijking van artikel 2, eerste lid, van het besluit wordt als CSIRT voor de waterschappen aangewezen: de dienst CERT-WM die is ondergebracht bij het openbaar lichaam Het Waterschapshuis » | verified |
| Municipalities: no other CSIRT designated, the NCSC serves them until at least the end of 2026 | NCSC, Doorverwijsboom, note ** | « Het NCSC zal de CSIRT-dienstverlening voor gemeenten en gemeenschappelijke regelingen tot in elk geval eind 2026 leveren. Besluitvorming over het beleggen van de CSIRT-taken vanaf begin 2027 loopt momenteel. » | verified |
| Higher education: not settled | NCSC, Doorverwijsboom | row « Onderwijs, Hbo- en wo-instellingen »: « ntb » for the CSIRT and for the supervisor | verified (open) |

Between 2026-08-15 and 2026-10-05 the health sector's CSIRT was still the
Minister of J&V: the regulation of 12 August 2026 says « In afwachting van de
formele overlegprocedure met de Algemene Rekenkamer wordt in deze regeling
Z-CERT nog niet aangewezen als CSIRT ». The explanatory note of the Cbb
announced in July an intention to designate the IBD (VNG Realisatie) for
municipalities and SURFcert for higher education. Neither designation was
found in the Staatscourant on 2026-10-29.

### Registration

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The register belongs to the Minister of J&V | art. 43 lid 1 Cbw | « beheert Onze Minister een nationaal register van essentiële entiteiten, belangrijke entiteiten en entiteiten die domeinnaamregistratiediensten verlenen » | verified |
| Changes within two weeks | art. 44 lid 2 Cbw | « melden Onze Minister onverwijld of in elk geval binnen twee weken na de datum van de wijziging, elke wijziging van de informatie » | verified |
| The NCSC keeps it on the Minister's behalf | Nota van toelichting Cbb | « zich dienen te registreren bij het NCSC die namens de Minister van Justitie en Veiligheid het nationale register zal beheren » | verified |
| Where and how | NCSC, registreren | « Registreer je dan in het nationaal entiteitenregister op MijnNCSC. » ; « Voor eHerkenning heb je betrouwbaarheidsniveau EH2+ nodig » ; login with eHerkenning or Single Sign On Rijk | verified |
| From when | NCSC, registreren | « Op 15 augustus 2026 is de Cyberbeveiligingswet (Cbw) in werking getreden. Vanaf deze datum moeten organisaties die onder de Cbw vallen verplicht geregistreerd zijn op mijn.ncsc.nl. » | verified |
| Public bodies give their Register van Overheidsorganisaties code | art. 27 lid 2 Cbb | « In afwijking van het eerste lid, onderdeel b, verstrekt een overheidsinstantie, indien zij geregistreerd staat in het Register van Overheidsorganisaties, de identificatiecode waarmee zij geregistreerd staat in het Register van Overheidsorganisaties. » | verified |

The act sets no deadline for the first registration: the date above is the
NCSC's reading. Art. 98 (« uiterlijk één maand na de inwerkingtreding van
artikel 43 ») binds the State to set the register up; it is not a period
granted to the entity.

### Who is essential, who is important

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| Essential by operation of law, the private part | art. 8 lid 1, onderdelen a tot en met f, Cbw | « a. gekwalificeerde verleners van vertrouwensdiensten; b. aanbieders van registers voor topleveldomeinnamen; c. DNS-dienstverleners; d. aanbieders van openbare elektronische communicatienetwerken, die in aanmerking komen als middelgrote onderneming [...]; e. aanbieders van openbare elektronische communicatiediensten, die in aanmerking komen als middelgrote onderneming [...]; f. andere entiteiten, genoemd in bijlage 1 van deze wet, die de in artikel 2, eerste lid, van de bijlage bij Aanbeveling 2003/361/EG bedoelde drempel voor middelgrote ondernemingen overschrijden » | verified |
| ...and critical entities | art. 8 lid 1, onderdeel i, Cbw | « kritieke entiteiten als bedoeld in artikel 6, eerste lid, van de Wet weerbaarheid kritieke entiteiten » | verified |
| The sectors of bijlage 1 | Cbw, bijlage 1 (table « Sector / Subsector / Soort entiteit ») | Energie; Vervoer; Bankwezen; Infrastructuur voor de financiële markt; Gezondheidszorg; Drinkwater; Afvalwater; Digitale infrastructuur; Beheer van ICT-diensten (business-to-business); Overheid; Ruimtevaart | verified |
| The sectors of bijlage 2 | Cbw, bijlage 2 | Post- en koeriersdiensten; Afvalstoffenbeheer; Vervaardiging, productie en distributie van chemische stoffen; Productie, verwerking en distributie van levensmiddelen; Vervaardiging; Digitale aanbieders; Onderzoek | verified |
| Energy, electricity: grid operators and suppliers | Cbw, bijlage 1, Energie, Elektriciteit | « Elektriciteitsbedrijven als bedoeld in artikel 2, onderdeel 57, van Richtlijn (EU) 2019/944, die de functie verrichten van «levering» [...] » ; « Distributiesysteembeheerders [...] » ; « Transmissiesysteembeheerders [...] » | verified |
| Transport over water: the entity types | Cbw, bijlage 1, Vervoer, Water | « Bedrijven voor vervoer over water (binnenvaart, kust- en zeevervoer) van passagiers en vracht [...] » ; « Beheerders van havens [...] » ; « Exploitanten van verkeersbegeleidingssystemen (VBS) [...] » | verified |
| Digital infrastructure: the entity types | Cbw, bijlage 1, Digitale infrastructuur | « Aanbieders van internetknooppunten », « DNS-dienstverleners », « Register voor topleveldomeinnamen », « Aanbieders van cloudcomputingdiensten », « Aanbieders van datacentrumdiensten », « Aanbieders van netwerken voor de levering van inhoud », « Verleners van vertrouwensdiensten », « Aanbieders van openbare elektronische communicatienetwerken », « Aanbieders van openbare elektronische communicatiediensten » | verified |
| Important by operation of law | art. 12 lid 1 Cbw | « a. entiteiten, genoemd in bijlage 1 van deze wet, niet zijnde een essentiële entiteit, die in aanmerking komen als middelgrote onderneming [...]; b. entiteiten, genoemd in bijlage 2 van deze wet, niet zijnde een essentiële entiteit, die in aanmerking komen als middelgrote onderneming [...] of de in het eerste lid van laatstgenoemd artikel vastgestelde drempels voor middelgrote ondernemingen overschrijden »; c. and d. providers of public electronic communications networks and services, and e. trust service providers, « die in aanmerking komen als kleine of micro-onderneming » | verified |
| Designation | arts. 9, 10, 11 and 13 Cbw | essential on criteria, a former operator of an essential service, a higher-education institution: each « bij regeling of besluit » of the minister concerned | verified |
| Higher education: the duty of care starts later | art. 97 Cbw | « Het bepaalde bij of krachtens de artikelen 21 en 24 is van toepassing op de op grond van artikel 11 aangewezen essentiële entiteit en de op grond van artikel 13 aangewezen belangrijke entiteit vanaf 36 maanden na de aanwijzing. » | verified |
| Bodies outside the act | art. 5 lid 1 Cbw | « Deze wet, met uitzondering van artikel 96, is niet van toepassing op: a. het Ministerie van Defensie; b. de inlichtingen- en veiligheidsdiensten [...]; c. het openbaar ministerie; d. de politie; e. de veiligheidsregio’s [...] » | verified |
| The duty of care | art. 21 lid 1 Cbw | « De essentiële entiteit of belangrijke entiteit neemt passende en evenredige technische, operationele en organisatorische maatregelen om de risico’s voor de beveiliging van de netwerk- en informatiesystemen, die zij voor haar werkzaamheden of voor het verlenen van haar diensten gebruikt, te beheersen. »; lid 3 lists the ten measures, onderdelen a to j | verified |
| The minimum the decree imposes | art. 5 Cbb | « Ter uitvoering van artikel 21 van de wet neemt de essentiële entiteit of belangrijke entiteit ten minste de maatregelen, bedoeld in de artikelen 6 tot en met 18. » | verified |
| The digital entities follow the EU implementing act instead | art. 4 Cbb | « Gelet op artikel 1 van de Uitvoeringsverordening (EU) 2024/2690 zijn de artikelen 6 tot en met 18 niet van toepassing op de volgende essentiële entiteiten en belangrijke entiteiten: » DNS-dienstverleners, registers voor topleveldomeinnamen, cloudcomputingdiensten, datacentrumdiensten, netwerken voor de levering van inhoud, beheerde diensten, beheerde beveiligingsdiensten, onlinemarktplaatsen, onlinezoekmachines, platforms voor socialenetwerkdiensten, verleners van vertrouwensdiensten | verified |

Art. 4 Cbb was not in the record. The section of 2026-07-29 read chapter 4 as
the national elaboration for every entity; for the eleven digital categories
of art. 4, the binding catalogue is the Annex of Implementing Regulation (EU)
2024/2690 instead.

### Fines

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| Essential entity | art. 80 lid 3 Cbw | « a. in geval van overtreding van het bepaalde bij of krachtens de artikelen 21, 21a en 25 tot en met 30 [...]: € 10.000.000,– of 2% van de totale wereldwijde jaaromzet in het voorgaande boekjaar van de onderneming waartoe de essentiële entiteit behoort, indien het laatstbedoelde bedrag hoger is; b. in geval van een andere overtreding: € 1.000.000,–. » | verified |
| Important entity | art. 87 lid 3 Cbw | « € 7.000.000,– of 1,4% van de totale wereldwijde jaaromzet in het voorgaande boekjaar van de onderneming waartoe de belangrijke entiteit behoort, indien het laatstbedoelde bedrag hoger is; b. in geval van een andere overtreding: € 1.000.000,–. » | verified |
| Domain-name registration services | art. 91 lid 2 Cbw | « De boete, bedoeld in het eerste lid, bedraagt ten hoogste € 1.000.000,–. » | verified |
| A member of the board, for the training duty | art. 93 Cbw | a fine on « een lid van het bestuur » for breach of art. 24 lid 2 to 6: « De boete, bedoeld in het eerste lid, bedraagt ten hoogste € 25.000,–. » | verified |
| Public bodies: arts. 76 to 78 excluded, not the fines | art. 79 Cbw | « De artikelen 76, 77 en 78 zijn niet van toepassing op overheidsinstanties. » | verified |

### Governance, and the old law

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The board approves the measures | art. 24 lid 1 Cbw | « De maatregelen, bedoeld in artikel 21, behoeven de goedkeuring van het bestuur van de essentiële entiteit of belangrijke entiteit. » | verified |
| What each board member must be able to do | art. 24 lid 2 Cbw | « Ieder lid van het bestuur van een essentiële entiteit of belangrijke entiteit beschikt over kennis en vaardigheden om: a. risico’s voor de beveiliging van netwerk- en informatiesystemen te kunnen identificeren; b. risicobeheersmaatregelen op het gebied van cyberbeveiliging te kunnen beoordelen; en c. de gevolgen van de risico’s en risicobeheersmaatregelen voor de diensten die door de entiteit worden verleend te kunnen beoordelen. » | verified (wetten.overheid.nl, BWBR0052872, read 2026-10-29) |
| Two years for every board member | art. 24 lid 3 Cbw | « Ieder lid van het bestuur van een essentiële entiteit of belangrijke entiteit voldoet binnen twee jaar na de inwerkingtreding van het tweede lid aan het bepaalde in het tweede lid. Indien een lid na de inwerkingtreding van het tweede lid wordt benoemd, voldoet dit lid binnen twee jaar na diens benoeming aan het bepaalde in het tweede lid. » | verified |
| Kept up to date | art. 24 lid 4 Cbw | « Ieder lid van het bestuur van een essentiële entiteit of belangrijke entiteit houdt de kennis en vaardigheden, bedoeld in het tweede lid, aantoonbaar actueel. » | verified |
| A certificate, for every board member | art. 24 lid 5 Cbw | « 5. Met het oog op het aantonen van de kennis en vaardigheden bezit ieder lid van het bestuur van een essentiële entiteit of belangrijke entiteit een certificaat, waaruit de deelname blijkt aan een training die de onderwerpen, bedoeld in het tweede lid, behandelt. » | verified (Stb. 2026, 187, 2026-10-29) |
| Rules on the training and the certificate, duration and level included, may be set by AMvB | art. 24 lid 6 Cbw | « 6. Bij of krachtens algemene maatregel van bestuur kunnen regels worden gesteld over de training en het certificaat, bedoeld in het vijfde lid, waaronder de duur en het niveau van de training. » | verified (Stb. 2026, 187, 2026-10-29) |
| A legal person on the board: the duty falls on the natural persons who sit for it | art. 24 lid 7 Cbw | « 7. Indien een rechtspersoon het bestuur of een lid van het bestuur van een essentiële entiteit of belangrijke entiteit is, is het bepaalde bij of krachtens het tweede tot en met zesde lid van overeenkomstige toepassing op de natuurlijke persoon of natuurlijke personen die namens die rechtspersoon zitting heeft of hebben in het bestuur van de essentiële entiteit of belangrijke entiteit. » | verified (Stb. 2026, 187, 2026-10-29) |
| One-tier board: the executive directors only; art. 105 will add arts. 44a and 291a Boek 2 BW once parts of the Wet bestuur en toezicht rechtspersonen enter into force | art. 24 lid 8 Cbw; art. 105 Cbw | « 8. Indien de essentiële entiteit of belangrijke entiteit toepassing heeft gegeven aan de artikelen 129a of 239a van Boek 2 van het Burgerlijk Wetboek, is het bepaalde bij of krachtens het eerste tot en met zesde lid uitsluitend van toepassing op de uitvoerende bestuurders van die essentiële entiteit of belangrijke entiteit. » / « Het achtste lid komt te luiden: 8. Indien de essentiële entiteit of belangrijke entiteit toepassing heeft gegeven aan de artikelen 44a, 129a, 239a of 291a van Boek 2 van het Burgerlijk Wetboek, is het bepaalde bij of krachtens het eerste tot en met zesde lid uitsluitend van toepassing op de uitvoerende bestuurders van die essentiële entiteit of belangrijke entiteit. » | verified (Stb. 2026, 187, 2026-10-29) |
| ⚠️ **Exit:** art. 24 does not apply where art. 21 does not apply | art. 24 lid 13 Cbw | « 13. Dit artikel is niet van toepassing op een essentiële entiteit of belangrijke entiteit indien artikel 21 niet van toepassing is op die entiteit. » | verified (Stb. 2026, 187, 2026-10-29) |
| ...and art. 21 does not apply where a sector-specific Union act imposes at least equivalent measures | art. 22 lid 1 Cbw | « 1. Indien sectorspecifieke rechtshandelingen van de Europese Unie voorschrijven dat een essentiële entiteit of belangrijke entiteit risicobeheersmaatregelen op het gebied van cyberbeveiliging neemt en indien deze verplichtingen ten minste gelijkwaardig zijn aan de verplichtingen, bedoeld in artikel 21, is artikel 21 niet van toepassing op die entiteit. » | verified (Stb. 2026, 187, 2026-10-29) |
| Cbb: the purpose of the training | art. 20 Cbb | « De training, bedoeld in artikel 24, vijfde lid, van de wet, stelt het lid van het bestuur van de essentiële entiteit of belangrijke entiteit in staat om risico’s voor de beveiliging van netwerk- en informatiesystemen te kunnen identificeren en de gevolgen daarvan voor de diensten die door de entiteit worden verleend te kunnen beoordelen. Ook stelt de training het lid van het bestuur van de entiteit in staat om risicobeheersmaatregelen op het gebied van cyberbeveiliging en de gevolgen daarvan voor de diensten die door de entiteit worden verleend te kunnen beoordelen. » | verified (Stb. 2026, 189, 2026-10-29) |
| Cbb: the training treats at least three risk topics and the ten measures of art. 21 lid 3 Cbw | art. 21 Cbb | « 1. Ten behoeve van het verkrijgen van kennis en vaardigheden om risico’s voor de beveiliging van netwerk- en informatiesystemen te kunnen identificeren als bedoeld in artikel 24, tweede lid, onderdeel a, van de wet en de gevolgen van deze risico’s te kunnen beoordelen, bedoeld in artikel 24, tweede lid, onderdeel c, van de wet, behandelt de training, bedoeld in artikel 24, vijfde lid, van de wet, daartoe in ieder geval de volgende onderwerpen: a. de soorten risico’s voor netwerk- en informatiesystemen; b. risicomanagementprocessen; en c. risicobeoordelingsmethodiek. 2. Ten behoeve van het verkrijgen van kennis en vaardigheden om risicobeheersmaatregelen op het gebied van cyberbeveiliging als bedoeld in artikel 24, tweede lid, onderdeel b, van de wet en de gevolgen van risicobeheersmaatregelen te kunnen beoordelen, bedoeld in artikel 24, tweede lid, onderdeel c, van de wet, behandelt de training, bedoeld in artikel 24, vijfde lid, van de wet, in ieder geval de onderwerpen, genoemd in artikel 21, derde lid, onderdelen a tot en met j, van de wet. » | verified (Stb. 2026, 189, 2026-10-29) |
| **Cbb: what the certificate contains, at least, and its language** | art. 22 Cbb | « 1. Het certificaat van de training, bedoeld in artikel 24, vijfde lid, van de wet, bevat in ieder geval: a. de naam van het lid van het bestuur van de essentiële entiteit of belangrijke entiteit; b. de datum of data waarop de training is gevolgd; c. de behandelde onderwerpen in de training; en d. de naam van de aanbieder van de training. 2. Het certificaat van de training, bedoeld in artikel 24, vijfde lid, van de wet, is opgesteld in de Nederlandse taal of de Engelse taal. » | verified (Stb. 2026, 189, 2026-10-29) |
| The certificate is required for the lid 5 training only; the training may be given in any language | Nota van toelichting, on art. 22 Cbb | « Hierbij dient te worden opgemerkt dat dit certificaat uitsluitend verplicht is in het kader van de verplichte training van artikel 24, vijfde lid, Cbw. Een certificaat met de in het Cbb opgenomen vereisten is niet verplicht voor het aantoonbaar actueel houden van de kennis en vaardigheden als bedoeld in artikel 24, vierde lid, Cbw. Leden van bestuur kunnen dat ook op andere wijze aantonen. Artikel 22, tweede lid, Cbb bevat het vereiste dat het certificaat is opgesteld in de Nederlandse of Engelse taal. Dit vereiste is noodzakelijk voor efficiënt en effectief toezicht op de verplichting voor bestuursleden om de training te volgen. Dit vereiste geldt alleen voor het certificaat en niet voor de taal van de training. De training mag in iedere taal worden gegeven. » | verified (Stb. 2026, 189, 2026-10-29) |
| The Wbni is repealed | art. 106 Cbw | « De Wet beveiliging netwerk- en informatiesystemen wordt ingetrokken. » | verified |
| A report made under the Wbni counts as an early warning | art. 95 lid 2 Cbw | the earlier report « wordt [...] aangemerkt als een vroegtijdige waarschuwing van een significant incident als bedoeld in artikel 26 » | verified |

Art. 24 Cbw and chapter 5 of the Cbb re-read 2026-10-29 in the official
publications, https://zoek.officielebekendmakingen.nl/stb-2026-187.html
(sha256 `2ca4b77bde18b018b1fa07bd6ca79af7fe2f312feb05c9a13973b7276b8e129e`) and
https://zoek.officielebekendmakingen.nl/stb-2026-189.html (sha256
`cbac302ce875e0c00efa1acd8823f1894151ab2297e8e9dc4c2c3a4a706591e8`).
wetten.overheid.nl, BWBR0052872 and BWBR0052875, « Geldend van 15-08-2026 t/m
heden », « Geen andere versie om mee te vergelijken », carries the same words.

**What a Dutch certificate is (2026-10-29).** Art. 22 Cbb asks four things of
the certificate of art. 24 lid 5, at least: the board member's name, the date
or dates on which the training was followed, the topics treated, and the name
of the provider of the training; and it is drawn up in Dutch or English.
Neither art. 24 Cbw nor arts. 20 to 22 Cbb say who may issue it, accredit a
provider, or set a duration or a level, although art. 24 lid 6 allows rules on
the last two. The training must treat at least the topics of art. 21 Cbb. A
document that lacks one of the four items, or is in another language, does not
meet art. 22 Cbb. Keeping the knowledge up to date (lid 4) needs no such
certificate (Nota van toelichting).

Art. 35 Cbb brings the whole act into force on 2026-08-15, art. 24 lid 2
included, so the two years of lid 3 end on **2028-08-15**. That date is
computed from two verbatim facts; no official page read states it.

### Supervisors: the RDI and three others, designated under art. 68

Art. 68 lid 1 Cbw: supervision lies with « de bij besluit van de bevoegde
autoriteit aangewezen ambtenaren ». The designations, from the Staatscourant:

| Competent authority (art. 15 Cbw) | Supervisor designated | Source |
|---|---|---|
| Economische Zaken (the decision is signed « Economische Zaken en Klimaat ») | « de ambtenaren met de functiebenamingen inspecteur, senior inspecteur, coördinerend/specialistisch inspecteur en inspecteur/medewerker toezicht van de Rijksinspectie Digitale Infrastructuur » | Stcrt. 2026, 25628, art. 1 |
| Klimaat en Groene Groei (energy) | the same RDI officials | Stcrt. 2026, 22079, art. 1 |
| Binnenlandse Zaken en Koninkrijksrelaties, sector overheid « met uitzondering van de waterschappen » | the same RDI officials, with a mandate to enforce | Stcrt. 2026, 27674, arts. 2 and 3 |
| Infrastructuur en Waterstaat, the waterschappen included | « De ambtenaren van de Inspectie Leefomgeving en Transport »; for bottled drinking water, the NVWA | Stcrt. 2026, 24155, arts. 1 and 2 |
| Landbouw, Visserij, Voedselzekerheid en Natuur (food) | « de ambtenaren van de Nederlandse Voedsel- en Warenautoriteit » | Stcrt. 2026, 25479, art. 1 |
| Volksgezondheid (health) | « Met het toezicht op de naleving van deze regeling worden ambtenaren van de IGJ belast. » | Cyberbeveiligingsregeling voor de zorg, explanatory note, section 5 |

The protocol between the supervisors names the four together: « Cbw-toezichthouder:
ambtenaren van de IGJ, ILT, NVWA en RDI, die op grond van artikel 68 van de Cbw
door een in artikel 15 van de Cbw genoemde minister, zijn belast met het
toezicht » (Stcrt. 2026, 29343, art. 1, onder e). For banking and the financial
market infrastructure, the NCSC's referral tree names DNB and the AFM, with the
note « Voor organisaties in de sectoren bankwezen en infrastructuur financiële
markt gelden al Europese regels voor digitale operationele weerbaarheid
(verordening DORA). DNB en AFM houden hierop toezicht. »

The warning of 2026-07-30 (« Do not write "your supervisor is the RDI" without
having verified it ») is now answered. The RDI supervises for the sectors of
Economische Zaken, Klimaat en Groene Groei and BZK (the waterschappen
excepted); it does not supervise transport, water, food, health or finance.
**The minister is the competent authority, the inspectorate is the supervisor,
and the NCSC is neither**: it is the CSIRT of most sectors and the registration
and reporting point.

### What the English page said

`countries-seo.ts`, entry `netherlands`, as found on 2026-10-29:

| Said | Contradicted by | Type |
|---|---|---|
| competent authority « Nationaal Cyber Security Centrum (NCSC-NL) », in the card, three FAQ answers, a key fact and the enforcement note | art. 15 Cbw (a minister per sector); the NCSC is the CSIRT and keeps the register (art. 2 Cbb and its explanatory note) | law-misread |
| « The NCSC-NL [...] receive all incident notifications » | arts. 26, 27 and 29 Cbw: the CSIRT AND the competent authority; Z-CERT and CERT-WM are CSIRTs too | law-misread |
| key deadline « Set by koninklijk besluit », undated, next to `transpositionDate: "2026-08-15"` | art. 35 Cbb | surface-inconsistency |
| « is transposing », « Implementation has been delayed », « formal enforcement is pending », « once the Dutch law takes effect in Q3 2026 », « ahead of the Cbw entering into force » | in force since 2026-08-15 | status-error |
| « the NCSC-NL's first supervisory priority » | the NCSC supervises nothing (the art. 68 designations above) | law-misread |
| `notificationUrl` and an official source at `https://www.ncsc.nl/melding-doen` | HTTP 404 on 2026-10-29; the reporting page is `/cyberbeveiligingswet-nis2/meldplicht` | surface-inconsistency |
| « A 300-employee logistics operator at the Port of Rotterdam: Likely in scope » | bijlage 1 lists the transport entity types (over water: transport companies, port managing bodies, VTS operators); a logistics business that is none of them does not come into scope through transport | overclaim |

Corrected on 2026-10-29, with the Dutch fiche. The English template also wrote
« registration with {competent authority} » for every substrate country, which
is false for the Netherlands (the NCSC holds the registration); the entry now
names its registration body separately.

### Found while reading, not corrected here

- `packages/regulatory-data/src/countries.ts`, entry NL: `transpositionStatus: "in_progress"`,
  the NCSC as competent authority, « Entities must register with the relevant
  sector-specific supervisory authority » and « ACM for telecoms, RIVM for
  health ». Each is contradicted above.
- `TRANSPOSITION_REFERENCES_NL.competentAuthority.authorityName` and
  `INCIDENT_REPORTING_NL.primaryCsirt.authorityName`, in `fr`, `it`, `de` and
  `pt`: still say the sector authorities are not designated and cite art. 28
  Cbb, the misreading corrected on 2026-07-30. Only `en` and `nl` were corrected.
- `INCIDENT_REPORTING_NL`: the early warning's basis cites art. 27 (it is
  art. 26); its header comment says the significance threshold does not exist
  yet, while the zorg, IenW and overheid regulations now set sectoral
  thresholds; the sector CSIRTs Z-CERT and CERT-WM are not modelled.
- `apps/ai-service/src/lib/remediation-prompt.ts`: « domain-specific supervisors
  coordinated by RDI ». The designations above give the RDI no coordinating role.
- `org-identifiers.ts` takes the KvK number as the identifier of a Dutch public
  body. For registration, art. 27 lid 2 Cbb asks a body listed in the Register
  van Overheidsorganisaties for that register's code instead.

## Defect: the Dutch Article 23 citation printed two articles of the decree under the act's name, and art. 27 twice (fixed 2026-11-19)

<!-- meta: theme=incident; type=wrong-citation; date=2026-11-19; surfaces=data,ui,doc-gen,prompt; guard=packages/regulatory-data/test/art23-citations-name-the-entity-duty.test.ts -->

- **Why:** the one-line citation of the Article 23 controls read
  « Cyberbeveiligingswet (Stb. 2026, 187) art. 25-27, 27, 28, 29, 24, 25 », in
  the assessment report, its export, the compliance view and the control lines
  of the generation prompt. The last two numbers are art. 24 and 25 of the
  Cyberbeveiligingsbesluit (Stb. 2026, 189), recorded in « Reading of chapters
  6 to 10 of the Cbb » and in the section of 2026-10-29: the four Dutch fields
  of the early warning, and the single reporting point. Under the act's name
  they read as the act's art. 24, which the Article 20 mapping cites for the
  management bodies, and as its art. 25 a second time. Art. 27 came twice: in
  the range, and as the entry for trust service providers.
- **What changed** (`countries/nl.yaml`): the two decree entries carry
  `cite: false`, as the decree's articles of the Article 21 mapping already
  did; so does the trust-service entry of art. 27, already in the range. The
  citation reads « Cyberbeveiligingswet (Stb. 2026, 187) art. 25-27, 28, 29 ».
  Every entry stays in the mapping.
- **Guard:** for every country, no Article 20, 21 or 23 citation prints an
  article twice, a range included, and none prints an entry that names the
  Dutch decree.


## The Foundations course in Dutch (delivered 2026-10-29)

<!-- meta: theme=statute,scoping,registration,incident,governance,sanctions,supply-chain; type=delivery; date=2026-10-29; surfaces=ui; guard=apps/web/test/nl-training-course.test.ts,apps/core-api/test/training-nl-course.test.ts -->

`marketing/training/foundations-nl/`: four modules in Dutch, seeded with
`framework_key` NULL and locale `nl` by
`apps/core-api/scripts/seed-foundations-course.ts --locale nl`. The
Netherlands is a substrate country (no catalogue, no levels, no certification:
"CORRECTION 2026-07-29"), so the course is the generic Foundations family (the
four topic directories of `foundations-en/`) written in Dutch, with this file's
facts in place of the other countries' examples. Because it teaches Dutch law,
the catalogue offers it to Dutch organisations only (`substrateCourseCountry`
in `packages/regulatory-data/src/native-content.ts`). It is not Belgium's
CyFun course (`foundations-cyfun/`, also in Dutch, framework `cyfun`): a
Belgian organisation is never offered this course, nor a Dutch one CyFun's.
Every legal fact of the course rests on a line of this file, and the guard
asserts each key fact twice, on the slide and as its verbatim line here.

| Module | What it teaches | Sections of this file that carry it |
|---|---|---|
| 1. The Cbw and the Cbb | the titles, Stb. 2026, 187 and 189, issued 2026-07-10, art. 107 (no date in the act), art. 35 Cbb (in force 2026-08-15), the repeals (art. 106 Cbw, art. 34 Cbb); the sectors of bijlagen 1 and 2, art. 5 lid 1; essential and important by operation of law (arts. 8 and 12), designation (arts. 9 to 11 and 13), the municipality of 12 000 inhabitants, the logistics firm that transport does not bring into scope; the minister per sector (art. 15); the supervisors (art. 68); the CSIRTs (art. 16, art. 2 Cbb, Z-CERT, CERT-WM, the NCSC for municipalities until at least the end of 2026); the register on MijnNCSC (arts. 43 and 44, art. 27 Cbb); the fines (arts. 79, 80, 87, 91, 93) | "UPDATE 2026-07-27", "CORRECTION 2026-07-30" (art. 15), "Classification: local authorities are ESSENTIAL by operation of law", "Reading of chapters 6 to 10 of the Cbb" (art. 27 Cbb), and in "2026-10-29: the act in force": "The CSIRT depends on the sector", "Registration", "Who is essential, who is important", "Fines", "Governance, and the old law", "Supervisors", "What the English page said" |
| 2. The bestuur | art. 24 lid 1 to 5 (approval, the three limbs of lid 2 verbatim, two years, kept up to date, a certificate), chapter 5 Cbb (arts. 20 to 22); 2028-08-15, marked computed; the bestuur of a public body (lid 12) against its legal representative (Gemeentewet art. 171, Provinciewet art. 176, Waterschapswet art. 95); the fine of art. 93 | "Governance, and the old law", "What the Cbb actually contains", "The MANAGEMENT BODY is named by the Cbw itself: art. 24 lid 12", "Verified facts (verbatim)" of 2026-07-30, "Fines" |
| 3. The zorgplicht | art. 21 lid 1 verbatim, the ten measures of lid 3 as the NCSC lists them; art. 5 Cbb and the explanatory note (a minimum, the open norm leads); the themes of chapter 4; the eleven digital categories of art. 4 Cbb and the Annex of Implementing Regulation (EU) 2024/2690; art. 10 Cbb, two sentences, no interval; no catalogue, no levels, no certification, no ISO or NEN reference, the BIO for the sector overheid | "Cyberbeveiligingswet (Cbw)" (the NCSC's list), "What the Cbb actually contains", "Correct wording", "Who is essential, who is important" (arts. 21, 5 and 4), "2026-07-30: Cbb art. 10" |
| 4. The meldplicht | the recipients (« aan » in art. 26, « bij » in arts. 27 and 29) and the one reporting point (art. 25 Cbb, MijnNCSC); the stages under the act's own names and their clocks (arts. 26 to 29), trust services at 24 h (art. 27 lid 2); « incidentmelding » is not the Cbw's word; the fields art. 24 Cbb adds to the early warning; the sectoral thresholds (art. 23 Cbb, the NCSC) and art. 23 lid 2 for digital infrastructure; the CSIRT per sector; the double DORA report (art. 30 Cbb); the fines | "Incident reporting: the articles, the stage names, the clocks", "The CSIRT depends on the sector", "Reading of chapters 6 to 10 of the Cbb", "Fines" |

What the course leaves out, and why:

- **The thresholds themselves.** The course says where they are (a ministerial
  regulation per sector, three of which it names, and the EU implementing
  regulation for the eleven digital categories of art. 4 Cbb) and quotes no
  figure: each figure belongs to the regulation of its sector, read on
  2026-11-20 (section « the significance criteria of three ministerial
  regulations, read »), and the product states none. Until 2026-11-20 this
  line said that this file did not read those regulations and that most
  sectors had no threshold on 2026-07-29.
- **A deadline for the first registration.** The act sets none
  ("Registration"); the course gives 2026-08-15 as the NCSC's reading, in the
  NCSC's name.
- **What arts. 21a and 30 Cbw contain**, and **arts. 76 to 78**: not read in
  this file. The course cites art. 21a and art. 30 only as articles art. 80
  lid 3 names, and quotes art. 79 as it stands.
- **The content of the early warning under the act itself**: not quoted here.
  The course gives the four fields of art. 24 Cbb as what the warning « also »
  contains.
- **The size thresholds of Recommendation 2003/361/EC**: not quoted in this
  file. The course says « middelgrote onderneming » without numbers, and its
  worked example states the size class, not a headcount.
- **Who imposes the fines**, the board member's fine of art. 93 included: the
  course says the act sets the fine, and names no imposing authority.
- **Higher education** (arts. 11, 13 and 97; CSIRT and supervisor « ntb »)
  and the **IBD and SURFcert** designations announced in July and not found on
  2026-10-29: the course names art. 15 lid 3 only, and the NCSC for
  municipalities until at least the end of 2026.
- **Art. 95 lid 2** (a report made under the Wbni counts as an early warning):
  transitional, not in a course that outlives it.

2028-08-15 is computed from art. 24 lid 3 and art. 35 Cbb
("Governance, and the old law") and the course says so. The review blocks of
the four modules are unticked: the course ships `review_status='unreviewed'`
until a nl-NL native reviewer signs it off.

## What the scope check says on public administration (2026-11-05)

<!-- meta: theme=scoping; type=scope-error; date=2026-11-05; surfaces=data,prompt; guard=packages/regulatory-data/test/national-size-tests.test.ts,apps/ai-service/test/auto-scoping-national-rules.test.ts -->

The engine gave a province and a municipality the class important, on the
directive's sentences, while this file and the public-administration configuration
gave essential. Art. 8 lid 1 onder g en h settles it: all three levels are essential
by operation of law, with no size test.

## Generated documents named the wrong authority (fixed 2026-11-05)

<!-- meta: theme=statute,incident; type=law-misread; date=2026-11-05; surfaces=data,prompt; guard=packages/regulatory-data/test/nis2-mappings-loader.test.ts -->

A Dutch document was told "Competent authority: Min. J&V" and "National CSIRT:
NCSC", the two lines `formatCountryPromptContext` prints for a country. Art. 15 Cbw
makes a minister competent per sector, and the Minister of Justice and Security is
not one of them. Z-CERT and CERT-WM are CSIRTs too. The correct sentences were in
the national reference and on the fiche, and neither reaches the document prompt.

`nl.yaml` now has a `document_context`, every fact from the section of 2026-10-29:
the sector ministers, the CSIRTs, the two recipients, the act's stage names, the
register, the Cbb minimum, the board's certificate, the fines. Its first line no
longer names one authority.

Stored documents keep what they said. A Dutch organisation that regenerates gets
the corrected text.


## 2026-11-17: the scope pages read against art. 8, art. 12 and the annexes

<!-- meta: theme=scoping; type=scope-error,status-error,wrong-citation,surface-inconsistency; date=2026-11-17; surfaces=ui,marketing; guard=apps/web/test/nl-nl-scope-follows-the-act.test.ts -->

`/nl-nl/wie-valt-eronder` was written on 2026-07-29 and was not opened again
when the act was read in full on 2026-10-29. The diagnostic written that day
has every category below; the page did not. Read on 2026-11-17 against the
official XML of Stb. 2026, 187 (`zoek.officielebekendmakingen.nl/stb-2026-187.xml`,
arts. 8 and 12 and both annexes):

| The page said | The act | Now |
|---|---|---|
| « die bijlagen hebben wij niet in de brontekst kunnen lezen », and listed no sector | bijlage 1 and bijlage 2, column « Sector »: the rows "The sectors of bijlage 1" and "2" of the section of 2026-10-29, verified again the same day (11 and 7 sectors) | the page lists both, in the act's words; the entity types under each stay in the annexes |
| art. 8 as four cards: a to c, d and e, f, g | art. 8 lid 1 also has h, "provincies, gemeenten en waterschappen, alsmede openbare lichamen, gemeenschappelijke organen en bedrijfsvoeringsorganisaties [...] van de Wet gemeenschappelijke regelingen", and i, "kritieke entiteiten als bedoeld in artikel 6, eerste lid, van de Wet weerbaarheid kritieke entiteiten" | two cards added, h and i |
| art. 12: a to d, « Let op de laatste twee » | art. 12 lid 1 e: "verleners van vertrouwensdiensten, genoemd in bijlage 1 van deze wet, die in aanmerking komen als kleine of micro-onderneming [...], niet zijnde een essentiële entiteit" | e added, « Let op de laatste drie » |
| « Belangrijke entiteiten zijn de categorieën van art. 12, waaronder [...] entiteiten uit bijlage 2. » | art. 12 lid 1 b: bijlage 2 entities "die in aanmerking komen als middelgrote onderneming [...] of de [...] drempels voor middelgrote ondernemingen overschrijden" | the size is in the sentence |
| the medium-enterprise threshold « van art. 2, eerste lid, van diezelfde bijlage », that is bijlage 1 of the act | art. 8 lid 1 f: "de in artikel 2, eerste lid, van de bijlage bij Aanbeveling 2003/361/EG bedoelde drempel" | cited to the Recommendation |
| « Drie categorieën zijn essentiële entiteit van rechtswege zonder enige omvangtoets » (a to c), and small providers important under « c en d » | no size test for g, h and i either; small providers important under c, d and e | the answer names the public bodies, the critical entities and the trust service providers |

`/nl-nl/veelgestelde-vragen` gave the same short list in its answer to « Wij zijn
klein. Vallen wij erbuiten? », and now gives the whole one.

The guard reads the claim, not one sentence: every Dutch surface of the Cbw
(the `nl-nl` and `nl` pages, their shell, the diagnostic, the fiche) is swept
for an annex given a class without the size, a short list of the small
providers made important, a short list of what has no size test, and the
threshold cited to anything but the Recommendation. Mutation run: 10 planted
errors caught, among them the base version of each page, and 2 controls pass
(an annex named twice with the size on the second mention; a minister's
designation, which has no size test).

The national reference `transposition-references.ts` carries the same two
short lists in six languages (« twee vallen »: art. 8 a to c, art. 12 c and d);
it is another lane's file and was flagged to it the same day.

## The fines line of the document context: the important entity's rule, and what the bands fine (corrected 2026-11-18)

<!-- meta: theme=sanctions; type=law-misread; date=2026-11-18; surfaces=data,prompt; guard=packages/regulatory-data/test/fines-gr-si-nl-hu-follow-the-texts.test.ts -->

The line on fines of `countries/nl.yaml`, which goes into the prompt of every
Dutch document, gave the essential entity's band "whichever is higher" and the
important entity's as "EUR 7 000 000 or 1.4 %", without it. It said
"EUR 1 000 000 for another breach" without saying which breaches the first
bands fine, and "for the training duty" of the board member's fine, which is
wider. "Fines" (2026-10-29) quotes art. 80 lid 3 and the end of art. 87 lid 3.

Text read in full: the official XML of Stb. 2026, 187,
https://zoek.officielebekendmakingen.nl/stb-2026-187.xml (sha256
`424619949014a2935cc55f7334c2562ef886bbf5a15961af64a70d476824a344`, retrieved
2026-11-18), archived as plain text in
`docs/research/eur-lex/nl-cbw-stb-2026-187.txt`: the text of the XML's
elements from the act's body on, each block element (artikel, kop, lid, al,
li and the like) on its own line, runs of spaces collapsed.

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The first band fines a breach of arts. 21, 21a and 25 to 30, and of the EU acts it names where they are directly applicable | art. 80 lid 3, onder a; art. 87 lid 3, onder a | « in geval van overtreding van het bepaalde bij of krachtens de artikelen 21, 21a en 25 tot en met 30 en het bepaalde in de op grond van de artikelen 21, vijfde lid, en 23, elfde lid, van de NIS2-richtlijn vastgestelde uitvoeringshandelingen en de op grond van artikel 24, tweede lid, van de NIS2-richtlijn vastgestelde gedelegeerde handelingen, voor zover in die uitvoeringshandelingen of gedelegeerde handelingen is bepaald dat deze verbindend zijn en rechtstreeks toepasselijk zijn in elke lidstaat van de Europese Unie: » | verified |
| Important entity: EUR 7 000 000 or 1.4 %, the latter if it is higher | art. 87 lid 3, onder a | « € 7.000.000,– of 1,4% van de totale wereldwijde jaaromzet in het voorgaande boekjaar van de onderneming waartoe de belangrijke entiteit behoort, indien het laatstbedoelde bedrag hoger is; » | verified |
| What those articles are | arts. 21, 21a, 25 to 30, headings | « (zorgplicht) », « (weren producten en diensten van leveranciers) », « (meldplicht significante incidenten) », « (vroegtijdige waarschuwing) », « (melding, update en initiële beoordeling) », « (tussentijds verslag) », « (voortgangsverslag en eindverslag) », « (informeren van ontvangers van diensten) » | verified |
| The board member's fine: art. 24 lid 2 to 6, and the duty to cooperate with the supervisor | art. 93 lid 1 | « a. overtreding van het bepaalde bij of krachtens artikel 24, tweede tot en met zesde lid; b. overtreding van artikel 5:20, eerste lid, van de Algemene wet bestuursrecht. » | verified |
| Art. 24 lid 2 to 6: knowledge and skills, kept current, a training certificate | art. 24 lid 2, 4, 5 | « Ieder lid van het bestuur van een essentiële entiteit of belangrijke entiteit beschikt over kennis en vaardigheden om: »; « houdt de kennis en vaardigheden, bedoeld in het tweede lid, aantoonbaar actueel »; « een certificaat, waaruit de deelname blijkt aan een training » | verified |

| Surface | Said | Now |
|---|---|---|
| `countries/nl.yaml`, `document_context`, the line on fines | "EUR 7 000 000 or 1.4 % for an important entity (art. 87 lid 3)"; "EUR 1 000 000 for another breach"; "EUR 25 000 on a member of the bestuur for the training duty (art. 93)" | the breaches of the first band; "whichever is higher" for both classes, with "onder a" and "onder b"; the board member's fine for art. 24 lid 2 to 6 or for not cooperating with the supervisor |

## 2026-11-20: the significance criteria of three ministerial regulations, read

<!-- meta: theme=incident; type=reference,status-error,scope-error; date=2026-11-20; surfaces=data,docs; guard=packages/regulatory-data/test/nl-incident-threshold-notes.test.ts -->

The note of `countries/nl.yaml` on art. 23 said, in capitals, that the threshold
of the significant incident « n'existe pas encore pour la plupart des secteurs »,
and that only digital infrastructure had a published measure. The section of
2026-07-29 above said the same. Both were wrong. Three ministerial regulations
set the criteria, the first of them published before that section was written.
And the entities of art. 23 lid 2 are the eleven digital categories of art. 4
Cbb, not the digital-infrastructure sector. Found on 2026-11-20 by the review of
the Dutch public pages.

### Sources read (retrieved 2026-11-20, official XML)

| Text | Official publication | sha256 of the XML | Read |
|---|---|---|---|
| Cyberbeveiligingsregeling IenW | Stcrt. 2026, 24093, regeling of 3 July 2026, published 2026-07-13 | `38c46701fbd70ecd6a7a65985510485c7fb9c605cd3485c5b008e55fc5d556ba` | arts. 2, 14, 15, 20, 28, 29 and 30, and the titles of arts. 1 to 30 |
| Cyberbeveiligingsregeling sector overheid | Stcrt. 2026, 27679, regeling of 3 July 2026, published 2026-08-05 | `906712c166a2896d0b4e8af306c287315a4f9eae5ac9b0dc4f9b0fa90ec75432` | arts. 2, 6, 7 and 8 |
| Cyberbeveiligingsregeling voor de zorg | Stcrt. 2026, 28763, regeling of 12 August 2026, published 2026-08-14 | `95fed0cbb1eae5db2c461f114bf755bf079263fa2f78cabb4bd37c1288faa782` | arts. 1.2, 2.2, 4.1 and 4.2 |
| Its amendment | Stcrt. 2026, 35238, regeling of 22 September 2026, published 2026-10-05 | `3e78e90ac1c7602d28b2612096b49aa649b88fd1a3389af4223461223c97f3d0` | the operative part in full: a definition and chapter 1A (the CSIRT); art. 2.2 is untouched |
| Besluit ontheffing zorgplicht en meldplicht Cbw sector overheid | Stcrt. 2026, 29204, besluit of 27 October 2026, published 2026-11-02 | `b7701072ed886c52768bf2fa3b3a775b8aef68598737d6efbd1968a33faf1e21` | in full |

Each text is at `https://zoek.officielebekendmakingen.nl/<id>.xml`, the
publication dates are the repository's `dcterms:available`.

Other ministries: the repository's SRU interface (`repository.overheid.nl/sru`),
Staatscourant and Staatsblad, titles since 2026-06-01 containing
« Cyberbeveiligingsregeling », « Cyberbeveiligingswet » or
« Cyberbeveiligingsbesluit »: no other text sets significance criteria (the
rest designate supervisors, mandate officials, or carry the Council of State's
advice). A title search proves nothing about a text titled otherwise, so the
product says neither that the other sectors have criteria nor that they lack
them.

### Verified facts (verbatim)

| Fact | Where | Verbatim | Status |
|---|---|---|---|
| The power to set the criteria | art. 23 lid 1 Cbb | « Bij regeling van Onze Minister die het aangaat, na overleg met Onze Minister, kunnen de criteria worden vastgesteld op basis waarvan wordt bepaald of sprake is van een significant incident als bedoeld in artikel 25, tweede lid, van de wet, waarbij onderscheid kan worden gemaakt tussen sectoren, subsectoren, soorten entiteiten en entiteiten. » | verified |
| IenW: the sectors it covers | art. 2 lid 1 and 3 Cyberbeveiligingsregeling IenW | lid 1: « Deze regeling is van toepassing op alle essentiële entiteiten en belangrijke entiteiten in de volgende sectoren dan wel subsectoren: » vervoer (lucht, spoor, water, weg), drinkwater, afvalwater, afvalstoffenbeheer, vervaardiging, productie en distributie van chemische stoffen, overheid (waterschappen); lid 3 adds the sector onderzoek, « voor zover de soort entiteit, genoemd in bijlage 2 bij de wet, betrekking heeft op de sectoren vervoer, drinkwater, afvalwater, afvalstoffenbeheer, onderzoek, nucleair, keren en beheren, chemie en meteorologie » | verified |
| IenW: one article per sector or subsector | arts. 15 to 28, headings | from « (Significante incidenten sector vervoer, subsector vervoer door de lucht) » (art. 15) to « (Significante incidenten sector overheid, subsector waterschappen) » (art. 28), with drinkwater (art. 20), afvalwater (art. 21), afvalstoffenbeheer (art. 22), nucleair (art. 23), keren en beheren (art. 24), chemische stoffen (art. 25), meteorologie (art. 26) and onderzoek (art. 27) | verified |
| IenW: planned maintenance is not a significant incident | art. 14 | « Geplande dienstonderbrekingen en geplande gevolgen van geplande onderhoudswerkzaamheden die door of namens de belangrijke entiteit of essentiële entiteit worden uitgevoerd, worden niet als significante incidenten beschouwd. » | verified |
| IenW: one criterion, as an example of their form | art. 20, onder a | « voor drinkwaterbedrijven als bedoeld in artikel 1, eerste lid, van de Drinkwaterwet, als aan 10.000 aansluitingen of meer voor een periode van zes uur of langer geen drinkwater geleverd kan worden » | verified |
| IenW: in force with the act | art. 29 | « Deze regeling treedt in werking op het tijdstip waarop de Cyberbeveiligingswet in werking treedt. » | verified |
| Overheid: whom it covers | art. 2 | « Deze regeling is van toepassing op essentiële entiteiten in de sector overheid, bedoeld in bijlage 1 bij de wet, met uitzondering van de waterschappen. » | verified |
| Overheid: the thresholds, central and decentral | art. 6 lid 1 and 2 | « Een incident in de subsector centrale overheden is een significant incident als het leidt of kan leiden tot: a. uitval van de dienstverlening van de essentiële entiteit van ten minste vier uur; [...] » ; « Een incident in de subsector decentrale overheden is een significant incident als het leidt of kan leiden tot: a. uitval van de dienstverlening van de essentiële entiteit voor ten minste vier uur; b. financiële gevolgen die niet kunnen worden opgevangen in de begroting; of c. de ernstige verwonding of de dood van ten minste één natuurlijke persoon. » | verified |
| Overheid: in force with the act | art. 7 | « [...] en die wet in werking treedt, treedt deze regeling op hetzelfde tijdstip in werking. » | verified |
| Zorg: whom it covers | art. 1.2 | « Deze regeling is van toepassing op de sector Gezondheidszorg en de subsector Vervaardiging van medische hulpmiddelen en medische hulpmiddelen voor in-vitrodiagnostiek, bedoeld in bijlage 1 en bijlage 2 van de wet. » | verified |
| Zorg: the criteria | art. 2.2 lid 1 | « Van een significant incident in de zin van artikel 25, tweede lid, onderdeel a van de wet, is sprake indien als gevolg van het incident: a. een kritisch bedrijfsproces langer dan vier uur gedeeltelijk of geheel stil ligt; [...] » | verified |
| Zorg: in force the day after its publication of 2026-08-14 | art. 4.1 | « Deze regeling treedt in werking met ingang van de dag na de datum van uitgifte van de Staatscourant waarin zij wordt geplaatst. » | verified |
| Four investigation services are exempted from the duty of care and the duty to report, back to 2026-08-15 | Stcrt. 2026, 29204, arts. 1 and 2 | « Van de verplichtingen in de artikelen 21, en 25 tot en met 30, van de Cyberbeveiligingswet, zijn ontheven: a. Het Ministerie van Financiën, voor zover het gaat om de activiteiten van de directie Fiscale Inlichtingen- en Opsporingsdienst; [...] » (b: the IOD of the ILT, c: the IOD of the NVWA, d: the directie Opsporing of the Nederlandse Arbeidsinspectie) ; « [...] en werkt terug tot en met 15 augustus 2026. » | verified |

The exemption covers those four services of four ministries, and nothing else
they do: « de verplichtingen blijven onverkort gelden voor de andere
activiteiten die deze ministeries uitvoeren » (explanatory note). Recorded here
because it lifts the duty to report.

### Surfaces

| Surface | Said | Now |
|---|---|---|
| `countries/nl.yaml`, art. 23 entry, `notes` (the loader carries it; no screen and no prompt reads it) | « LE SEUIL DE L'INCIDENT IMPORTANT N'EXISTE PAS ENCORE pour la plupart des secteurs » ; « Seules les entités couvertes [...] infrastructure numérique [...] disposent d'une mesure publiée » ; « L'obligation de notifier entre donc en vigueur avant le seuil » | the three regulations with their articles, the eleven categories, and the limit of the search |
| This file, section of 2026-07-29 | « does not yet exist in Dutch law for most sectors », « except for digital infrastructure » | kept, followed by a dated correction |
| This file, the Foundations course section | « this file does not read the thresholds of the sector regulations » | points here |
| Foundations course NL, module 04, slide 6 | where the thresholds are, no regulation named | names the three regulations, quotes no figure |




The Dutch public pages said the same (« De drempel bestaat nog niet », « Dat is
nog niet vastgesteld »). They are corrected by the public-pages change of the
same day.
