# Poland — NIS2 National Transposition Legal Sources

## Statute: Amendment to the National Cybersecurity System Act (ustawa o KSC)

<!-- meta: theme=statute; type=reference; date=2026-07-26; surfaces=data,docs; guard=none -->

| Field | Value |
|---|---|
| Official citation | Dz.U. 2026 poz. 252 (ustawa z dnia 23 stycznia 2026 r. o zmianie ustawy o krajowym systemie cyberbezpieczeństwa oraz niektórych innych ustaw) |
| Short name | KSC amendment (Dz.U. 2026 poz. 252) |
| Transposes | Directive (EU) 2022/2555 (NIS2) |
| Official URL (Sejm ELI) | https://api.sejm.gov.pl/eli/acts/DU/2026/252 |
| Retrieval date | 2026-06-07 |

### Fact table

| Fact | Source | Verbatim quote | Status |
|---|---|---|---|
| Entry into force = 2026-04-03 | Art. 49 (Sejm ELI text.pdf) | "Art. 49. Ustawa wchodzi w życie po upływie miesiąca od dnia ogłoszenia." | verified |

### Notes

- Signed by the President 2026-02-19; published in Dziennik Ustaw 2026-03-02 (Dz.U. 2026 poz. 252). Art. 49: "Ustawa wchodzi w życie po upływie miesiąca od dnia ogłoszenia" → one month after publication ⇒ **in force 2026-04-03**.
- Full statute text read from the Sejm ELI text endpoint (https://api.sejm.gov.pl/eli/acts/DU/2026/252/text.pdf) via pdftotext — bypasses the CAPTCHA on the dziennikustaw.gov.pl viewer.
- Tracker: stage = `in_force`; targetDate null (already in force).

## Supply chain — art. 8 and the high-risk-supplier regime (art. 67b–67c)

<!-- meta: theme=supply-chain; type=reference; date=2026-07-26; surfaces=data; guard=none -->

- **Source read:** Dz.U. 2026 poz. 252 (ustawa z dnia 23 stycznia 2026 r.), full
  text via the Sejm ELI endpoint https://api.sejm.gov.pl/eli/acts/DU/2026/252/text.pdf
  (pdftotext — bypasses the ISAP/dziennikustaw CAPTCHA).
- **Retrieved + read:** 2026-07-25 (art. 1 pkt 16 = new art. 8; pkt 76 =
  new rozdział 12a containing art. 67b–67c).

### Fact table

| Fact | Source | Verbatim quote | Status |
|---|---|---|---|
| Supply chain is art. 8 ust. 1 pkt 2 **lit. e** | art. 1 pkt 16 (new art. 8) | "bezpieczeństwo i ciągłość łańcucha dostaw produktów ICT, usług ICT i procesów ICT, od których zależy świadczenie usługi, z uwzględnieniem związków pomiędzy bezpośrednim dostawcą sprzętu lub oprogramowania a podmiotem kluczowym lub podmiotem ważnym" | verified |
| NIS2 art. 21(3) IS transposed, in art. 8 ust. 2 | art. 1 pkt 16 | "Wdrażając środki, o których mowa w ust. 1 pkt 2 lit. e, podmiot kluczowy lub podmiot ważny uwzględnia: 1) podatności związane z dostawcą sprzętu lub oprogramowania; 2) ogólną jakość produktów ICT, usług ICT i procesów ICT pochodzących od dostawcy…; 3) wyniki skoordynowanej oceny bezpieczeństwa przeprowadzonej przez Grupę Współpracy…; 4) wyniki postępowania, o którym mowa w art. 67b." | verified |
| **PL-specific: entities must factor in the high-risk-supplier proceeding** | art. 8 ust. 2 pkt 4 | "wyniki postępowania, o którym mowa w art. 67b" | verified |
| High-risk supplier = ministerial decision | art. 67b ust. 1 | "Minister właściwy do spraw informatyzacji, w celu ochrony bezpieczeństwa państwa lub bezpieczeństwa i porządku publicznego, może wszcząć … postępowanie w sprawie uznania dostawcy sprzętu lub oprogramowania … za dostawcę wysokiego ryzyka." | verified |
| Decision is immediately enforceable, no reconsideration | art. 67b ust. 18–19 | "Decyzja … podlega natychmiastowemu wykonaniu." / "Od decyzji … nie przysługuje wniosek o ponowne rozpatrzenie sprawy." | verified |
| **Hard withdrawal deadlines after a designation** | art. 67c ust. 1–2 | "1) nie wprowadzają do użytkowania typów produktów ICT… dostarczanych przez dostawcę wysokiego ryzyka; 2) wycofują z użytkowania … nie później niż w terminie 7 lat od dnia ogłoszenia decyzji … w Dzienniku Urzędowym … »Monitor Polski«" — 4 years for telecom operators (ust. 2) | verified |
| Public-procurement ban | art. 67c ust. 4 | entities subject to Prawo zamówień publicznych "nie mogą nabywać typów produktów ICT…" covered by the decision | verified |
| **No supplier register, no data-exposure duty in art. 8** | art. 8 (whole) | art. 8 requires supply-chain security + the ust. 2 factors; it does NOT mandate a supplier inventory nor documenting what data a supplier can access | verified (absence confirmed on the full article text) |

### Why this matters to the product

The high-risk-supplier regime is a **hard, dated, PL-specific obligation** on
every podmiot kluczowy/ważny: once a designation is published in Monitor Polski,
the covered ICT products/services/processes must not be newly deployed and must
be withdrawn within 7 years (4 for telecoms on Annex-3 critical functions), with
a procurement ban on top. Reglyze models none of this — `ksc.yaml` carries
`8.2.e` as a bare title. For an MSP selling in Poland this is the single most
concrete supply-chain duty to track per client.

### Corrections to internal data

`packages/regulatory-data/src/nis2-mappings/frameworks/ksc.yaml` has `8.2.e` as
a title only, and no representation of art. 8 ust. 2 (the 21(3) factors) nor of
art. 67b–67c. → enrich before any PL commercial claim on supply chain.

## Registration, supervision, sanctions, thresholds: Dz.U. 2026 poz. 252

<!-- meta: theme=registration,sanctions,scoping; type=reference; date=2026-07-26; surfaces=data; guard=none -->

- **Source read:** same official text, https://api.sejm.gov.pl/eli/acts/DU/2026/252/text.pdf
  (102 pages, `pdftotext -layout`).
- **Retrieved + read:** 2026-07-25 (art. 5, 6, 7c, 53, 73, 73a read verbatim).

### 1. Registration: art. 7c

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| **Registration deadline = 6 rolling months from the moment the entity meets the criteria** | art. 7c ust. 1 | "Podmiot kluczowy lub podmiot ważny składają wniosek o wpis do wykazu, **w terminie 6 miesięcy od dnia spełnienia przesłanek** uznania za podmiot kluczowy lub podmiot ważny." | ✅ |
| Change of data: **14 days** | art. 7c ust. 3 | "składają wniosek o zmianę wpisu w wykazie … **w terminie 14 dni od dnia ich zmiany**" | ✅ |
| Registration effective **upon filing** in the system | art. 7d ust. 1 | "Wpisu podmiotu do wykazu dokonuje się **z chwilą złożenia wniosku** w systemie teleinformatycznym" | ✅ |
| **Declaration by the manager under criminal liability** | art. 7c ust. 5 | "Świadomy **odpowiedzialności karnej** za złożenie fałszywego oświadczenia wynikającej z art. 233 § 6 … Kodeks karny oświadczam, że dane zawarte we wniosku są zgodne z prawdą." (excludes IP ranges and domain names) | ✅ |
| Failure to register within the deadline = **sanctionable** | art. 73 ust. 1a pkt 1 | "może nałożyć karę pieniężną na podmiot, który: 1) **w terminie, o którym mowa w art. 7c ust. 1, nie złożył wniosku o wpis do wykazu**" | ✅ |

⚠️ **This is a rolling deadline, not a calendar window.** An entity that
crosses the thresholds in September 2026 has until March 2027. See the
reconciliation further down.

### 2. Supervision: art. 53

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| **Kluczowy: preventive AND ex-post supervision. Ważny: ex-post only** | art. 53 ust. 3 | "sprawują nadzór o charakterze: 1) **prewencyjnym i następczym** nad podmiotami kluczowymi; 2) **następczym** nad podmiotami ważnymi, w szczególności w przypadku uzasadnionego podejrzenia…" | ✅ |
| Powers over kluczowe entities: on-site or remote inspections, **ad hoc ones included** (corrected 2026-11-16: this row said "including unannounced"; « doraźne » is ad hoc, see art. 59c in the last section. Ust. 17 applies ust. 2 to ważne entities too) | art. 53 ust. 2 pkt 1 | "prowadzić kontrole, **w tym doraźne**, w siedzibie podmiotu … lub zdalnie" | ✅ |
| May **impose an audit by decision** | art. 53 ust. 2 pkt 2 | "w drodze decyzji nałożyć na podmiot obowiązek przeprowadzania audytu, o którym mowa w art. 15 ust. 1b" | ✅ |
| May **commission a CSIRT** to assess the entity's information system | art. 53 ust. 2 pkt 3 | "zlecić CSIRT MON, CSIRT NASK, CSIRT GOV lub CSIRT sektorowemu, dokonanie oceny bezpieczeństwa systemu informacyjnego" | ✅ |
| May demand **evidence** of implementation of art. 8 | art. 53 ust. 2 pkt 6 | "wystąpić z wnioskiem o przedstawienie **dowodów realizacji** wymogów, o których mowa w art. 8 ust. 1" | ✅ |

### 3. Sanctions: art. 73 and 73a

**On the entity:**

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| Kluczowy: **€10 M or 2 % of turnover, whichever is HIGHER**, floor 20 000 zł | art. 73 ust. 3 | "nie może przekroczyć 10 000 000 euro … lub 2 % przychodów … **przy czym zastosowanie ma kwota wyższa**. Kara ta nie może być jednak **niższa niż 20 000 zł**." | ✅ |
| Ważny: **€7 M or 1.4 % of turnover**, floor 15 000 zł | art. 73 ust. 4 | "nie może przekroczyć 7 000 000 euro … lub 1,4 % przychodów … Kara ta nie może być jednak niższa niż **15 000 zł**." | ✅ |
| Activity < 12 months or zero turnover: flat-rate basis of assessment **€500 000** (kluczowy) / **€250 000** (ważny) | art. 73 ust. 3a and ust. 4 | "za podstawę wymiaru kary pieniężnej przyjmuje się równowartość kwoty 500 000 euro" / "…250 000 euro" | ✅ |
| **Aggravated sanction up to 100 000 000 zł** (~€23 M) in the event of a serious cyber threat to defence, State security, public order, life and health, or of a risk of serious pecuniary damage | art. 73 ust. 5 | "– organ właściwy do spraw cyberbezpieczeństwa **nakłada** karę w wysokości **do 100 000 000 zł**" (nakłada = imposes, not "may") | ✅ |

**On the manager personally:**

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| **Up to 300 % of their remuneration** | art. 73a ust. 4 | "może być wymierzona w kwocie nie większej niż **300 % otrzymywanego przez ukaranego wynagrodzenia** obliczanego według zasad obowiązujących przy ustalaniu ekwiwalentu pieniężnego za urlop" | ✅ |
| Manager of a public entity: cap **100 %** | art. 73a ust. 5 | "w kwocie nie większej niż **100 %** otrzymywanego przez ukaranego wynagrodzenia" | ✅ |
| **Can be combined with the entity's fine** | art. 73a ust. 3 | "**Niezależnie od** kary pieniężnej, o której mowa w art. 73 ust. 1, karę pieniężną można nałożyć również na kierownika" | ✅ |
| Triggering facts including **failure to register (art. 7c ust. 1 and 3)**, art. 8 (measures), **art. 8e (annual training)** and art. 8f (criminal record) | art. 73a ust. 1 pkt 1-5 | "nie wykonuje co najmniej jednego z obowiązków, o których mowa w art. 7b ust. 4, **art. 7c ust. 1, 3** … art. 8 … art. 8d … **art. 8e** … art. 8f ust. 1 lub 2" | ✅ |
| A **one-off** breach is enough | art. 73a ust. 2 | "którego zaniechanie … miało **charakter jednorazowy**" | ✅ |

### 4. Thresholds: art. 5 and 6

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| Kluczowy (general case, annex 1): **exceeds** the medium-sized enterprise thresholds of Reg. 651/2014/EU annex I art. 2 ust. 1 | art. 5 ust. 1 pkt 1 | "która **przewyższa** wymogi dla średniego przedsiębiorstwa określone w art. 2 ust. 1 załącznika I do rozporządzenia … 651/2014" | ✅ |
| ⚠️ **An MSSP is kluczowy from the SMALL enterprise level onwards** | art. 5 ust. 1 pkt 3 | "**dostawca usług zarządzanych w zakresie cyberbezpieczeństwa**, który co najmniej spełnia wymogi dla **małego albo średniego** przedsiębiorcy … lub je przewyższa" | ✅ |
| Electronic communications operator: kluczowy from the **medium** enterprise level onwards | art. 5 ust. 1 pkt 2 | "który co najmniej spełnia wymogi dla średniego przedsiębiorcy … lub je przewyższa" | ✅ |
| Kluczowy **regardless of size**: DNS, qualified trust service provider, podmiot krytyczny, public entity of annex 1 | art. 5 ust. 1 pkt 4 | "**niezależnie od wielkości podmiotu**: a) dostawca usług DNS, b) kwalifikowany dostawca usług zaufania …, c) podmiot krytyczny, d) podmiot publiczny …" | ✅ |
| Ważny: **meets** the medium-sized enterprise thresholds and is not kluczowy | art. 5 ust. 2 pkt 1-2 (corrected 2026-11-05: this row said art. 6) | "która **spełnia** wymogi dla średniego przedsiębiorcy … **oraz która nie jest podmiotem kluczowym**" | ✅ |

### Why this matters commercially (MSP)

Two facts combine to make Poland a distinctive MSP market:

1. **An MSSP is an ESSENTIAL entity from the small enterprise level onwards** (art. 5 ust. 1
   pkt 3), where the general regime requires exceeding the medium-sized
   enterprise thresholds. ~~A Polish MSP of 30 people is kluczowy~~ **Corrected
   2026-11-16:** a Polish managed SECURITY service provider of 30 people is
   kluczowy (the act lists the « dostawca usług zarządzanych » separately: see
   the last section of this file), hence subject to the
   **preventive** supervision of art. 53 ust. 3 pkt 1. This line added
   "unannounced inspections included" until 2026-11-16: the inspections of
   ust. 2 pkt 1 are « w tym doraźne », ad hoc ones included, and they reach
   important entities too (ust. 17).
2. Its clients must **declare it by name in the register** when they entrust it
   with the tasks of art. 8 and 11 (art. 7 ust. 2 pkt 16, already verified),
   with an update within 14 days.

The MSP is therefore both regulated and made visible to the regulator by its own
clients. This is a selling point, not an obstacle: it makes the MSP's compliance
enforceable and verifiable.

### Reconciliation of internal data (2026-07-25)

`transposition-references.ts` (`TRANSPOSITION_REFERENCES_PL`) stated in all
six locales:

> « Self-identification opened on **7 May 2026** with a statutory window running
> to **3 October 2026** — late registration is itself sanctionable. »

- **The sanctionable nature is correct** (art. 73 ust. 1a pkt 1), and it is
  even heavier than stated since the manager is personally exposed
  (art. 73a ust. 1 pkt 1).
- **The window is wrong in its nature.** Art. 7c ust. 1 sets a deadline of
  **6 rolling months from the day the entity meets the criteria**, not
  a common calendar window. 3 October 2026 is only the particular case
  of an entity that already met the criteria at entry into force
  (2026-04-03 + 6 months). An entity that crosses the thresholds in September 2026 has
  until March 2027.
- **7 May 2026 appears nowhere in the statute.** Possibly the opening date
  of the system teleinformatyczny, but that is not the rule of law
  and it was not sourced anywhere.

> ⚠️ **Corrected on 2026-11-05, see the last section of this file.** Both dates
> are the Minister's schedule under art. 33 ust. 3 and art. 34 ust. 3 of the
> amending act (komunikat of 8 April 2026, Dz. Urz. Min. Cyf. poz. 7): 7 May
> to 3 October 2026, for the entities already in scope on 3 April 2026. The
> date above was right and its basis was wrong: that cohort was never governed
> by the six months of art. 7c ust. 1, and six months after 3 April only
> happens to fall on the same day.
- **The 14-day deadline for changes was missing**, although it is
  the one that is triggered most often in practice.

Consequence had we not corrected it: we tell a prospect who comes on board in
November 2026 that they have already missed a sanctioned legal deadline. Corrected.

## Management training: art. 8e UKSC (verified 2026-10-29)

<!-- meta: theme=governance; type=reference; date=2026-10-29; surfaces=data,doc-gen; guard=none -->

- **Source read:** Dz.U. 2026 poz. 252, the signed PDF of the Dziennik Ustaw
  (`pdfsig`: "Signature Validation: Signature is Valid."),
  https://api.sejm.gov.pl/eli/acts/DU/2026/252/text.pdf, 102 pages, sha256
  `f1a027394e5fa8416c63367ec274ab4f3018605987df0ae64d3e0c97439fd374`, read with
  `pdftotext -layout`. Art. 1 pkt 17 inserts arts. 8a to 8j into the ustawa o
  krajowym systemie cyberbezpieczeństwa; art. 1 pkt 4 lit. f inserts art. 2
  pkt 8a. Two words split by the line-end hyphen of the layout (« waż-nego »,
  « finanso-wych ») are rejoined in the quotes.
- **Later amendments checked:** the Sejm ELI record of the act,
  https://api.sejm.gov.pl/eli/acts/DU/2018/1560, lists three amending acts after
  Dz.U. 2026 poz. 252, each read: poz. 815 (its art. 20 amends arts. 15, 26 and
  46), poz. 1003 (its art. 124 amends art. 26 ust. 3) and poz. 1206 (its art. 35
  amends załącznik nr 1). None touches arts. 2 pkt 8a, 8c to 8f, 8i or 73a. The
  last consolidated text, Dz.U. 2026 poz. 20, predates the NIS 2 amendment.
- **Retrieved and read:** 2026-10-29.

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| **The training provision is art. 8e, not art. 8c:** the manager, and the person entrusted with the manager's cybersecurity duties, are trained **once per calendar year**; the scope is set by reference; participation is documented | art. 8e ust. 1 to 3 | "Art. 8e. 1. Kierownik podmiotu kluczowego lub podmiotu ważnego oraz osoba, której powierzono obowiązki kierownika w zakresie cyberbezpieczeństwa, raz w roku kalendarzowym przechodzi szkolenie. 2. Zakres szkolenia obejmuje wykonywanie obowiązków, o których mowa w art. 7b ust. 4, art. 7c, art. 7f ust. 3, art. 8, art. 8d, art. 8f ust. 1 i 2, art. 9–12b, art. 14 i art. 15. 3. Udział w szkoleniu jest udokumentowany." | verified (Dz.U. 2026 poz. 252, 2026-10-29) |
| Who the "kierownik" is (the « 4) » after « zm. » is the gazette's footnote marker; the amending act's quotation marks are left out) | art. 2 pkt 8a | "8a) kierownik podmiotu kluczowego lub podmiotu ważnego – kierownik jednostki w rozumieniu art. 3 ust. 1 pkt 6 ustawy z dnia 29 września 1994 r. o rachunkowości (Dz. U. z 2023 r. poz. 120, z późn. zm.4)) kierujący podmiotem kluczowym lub podmiotem ważnym, a w przypadku podmiotu kluczowego lub podmiotu ważnego będącego jednostką sektora finansów publicznych – kierownik jednostki sektora finansów publicznych, o którym mowa w art. 53 ust. 1 ustawy z dnia 27 sierpnia 2009 r. o finansach publicznych (Dz. U. z 2025 r. poz. 1483, 1844 i 1846);" | verified (Dz.U. 2026 poz. 252, 2026-10-29) |
| Art. 8c is the manager's responsibility, art. 8e among the duties it covers; art. 8d pkt 4 is staff awareness, not training | art. 8c ust. 1; art. 8d pkt 4 | "Art. 8c. 1. Kierownik podmiotu kluczowego lub podmiotu ważnego ponosi odpowiedzialność za wykonywanie obowiązków w zakresie cyberbezpieczeństwa przez podmiot kluczowy lub podmiot ważny, o których mowa w art. 7b ust. 4, art. 7c, art. 7f ust. 3, art. 8, art. 8d, art. 8e, art. 8f ust. 1 i 2, art. 9–12b, art. 14 i art. 15." / "4) zapewnia, że personel podmiotu jest świadomy obowiązków z zakresu cyberbezpieczeństwa i zna wewnętrzne regulacje podmiotu w tym zakresie;" | verified (Dz.U. 2026 poz. 252, 2026-10-29) |
| Inverted articulation: the banking and market-infrastructure entities keep arts. 8c to 8f, art. 8e included | art. 8i ust. 2 | "2. Do podmiotów kluczowych lub podmiotów ważnych z sektora bankowości i infrastruktury rynków finansowych stosuje się odpowiednio przepisy art. 8c–8f, art. 12 ust. 7 oraz art. 31 ust. 1." | verified (Dz.U. 2026 poz. 252, 2026-10-29) |
| Failing art. 8e is a ground for a fine on the manager personally (the 300 % cap of art. 73a ust. 4 is in the sanctions section above) | art. 73a ust. 1 pkt 4 | "4) nie wykonuje obowiązku, o którym mowa w art. 8e," | verified (Dz.U. 2026 poz. 252, 2026-10-29) |

**For a training record.** A Polish attestation cites art. 8e ust. 1 to 3: it
names the manager and the person entrusted with the manager's duties, a
calendar-year cadence, a scope fixed by the articles listed in ust. 2, and
documented participation. The article names no provider, no certificate and no
duration. `pl.yaml` maps Art. 20 of the directive to arts. 8c, 8d and 8e; of the
three, only art. 8e speaks of training.

## Incident notification: art. 11 ust. 1 pkt 4 to 4c (verified 2026-07-26)

<!-- meta: theme=incident; type=law-misread,test-pinned; date=2026-07-26; surfaces=data,i18n,doc-gen,test; guard=apps/ai-service/test/native-prompt-csirt-routing.test.ts -->

- **Source read:** same official text Dz.U. 2026 poz. 252 (Sejm ELI, pdftotext).
- **Retrieved + read:** 2026-07-26.

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| Early warning: **24 h from DETECTION**, to the **SECTORAL CSIRT** | art. 11 ust. 1 pkt 4 | "zgłasza wczesne ostrzeżenie o incydencie poważnym niezwłocznie, nie później niż w ciągu **24 godzin od momentu jego wykrycia**, do **właściwego CSIRT sektorowego**" | ✅ |
| Notification: **72 h from detection**, to the sectoral CSIRT | art. 11 ust. 1 pkt 4a | "zgłasza incydent poważny … nie później niż w ciągu **72 godzin od momentu jego wykrycia**, do właściwego CSIRT sektorowego" | ✅ |
| **Intermediate report on request** of the sectoral CSIRT | art. 11 ust. 1 pkt 4b | "przekazuje, **na wniosek** właściwego CSIRT sektorowego, sprawozdanie okresowe z obsługi incydentu poważnego" | ✅ |
| Final report: **1 month from the 72 h notification** | art. 11 ust. 1 pkt 4c | "przekazuje … sprawozdanie końcowe … nie później niż w ciągu **miesiąca od dnia zgłoszenia, o którym mowa w pkt 4a**" | ✅ |
| ⚠️ **Second clock**: if an intermediate report was submitted, the final one runs from **the end of handling** | (continuation of art. 11) | "podmiot kluczowy lub podmiot ważny przekazuje właściwemu CSIRT sektorowemu sprawozdanie końcowe nie później niż w ciągu **miesiąca od zakończenia obsługi** incydentu poważnego" | ✅ |
| ⚠️ **Trust service providers: 24 h instead of 72 h**, for every serious incident: no condition on the provision of their trust services (read in full 2026-11-17) | art. 11 ust. 1a | "1a. **Dostawca usług zaufania** zgłasza incydent poważny niezwłocznie, nie później niż w ciągu **24 godzin** od momentu jego wykrycia do właściwego CSIRT sektorowego." | ✅ |
| Feedback from the sectoral CSIRT within **24 h** | (art. 11) | "CSIRT sektorowy nie później niż w ciągu **24 godzin** przekazuje podmiotowi zgłaszającemu wytyczne…" | ✅ |

### Three corrections made to `incident-reporting.ts` (PL)

The header of the PL block read: « 24h/72h timeline **verified 2026-06-29 against
CSIRT NASK guidance** ». That is the provenance of the error: a *guidance* is a
secondary source, and the statute says otherwise on two points.

1. **Wrong recipient.** All six locales said « to **CSIRT NASK** ». The statute
   addresses all four acts to the **właściwy CSIRT SEKTOROWY**. The national CSIRTs
   (NASK, GOV, MON) appear in pkt 5 for cooperation during
   handling and in the circulation of information: a different role.
2. **Wrong starting point in 5 locales out of 6.** The `pl` locale correctly
   said « od wykrycia ». The en/fr/it/de/pt locales said
   *awareness / prise de connaissance / consapevolezza / Kenntnisnahme /
   conhecimento*. A Polish reader saw the right rule, **an MSP reading in
   English saw the wrong one**: the opposite of what is needed on a market where
   sales go through MSPs.
3. **Two missing rules**: the 24 h derogation for trust service
   providers, and the second clock of the final report.

Also corrected in `transposition-references.ts`, whose bullet « Three
national-level CSIRTs … notifications flow to the competent CSIRT among NASK,
GOV, MON » **had been written by me on 2026-07-25** and repeated the same recipient
error.

### Modelling gap, left visible

`sprawozdanie okresowe` (pkt 4b) has no `stage` in
`IncidentReportDeadline`, exactly like the Croatian `privremeno izvješće`. The
type models only three acts, and `nis2BaselineDeadlines` hard-codes
24 / 72 / 720 h for **all eight countries**. Any national deviation on the
figures or on the anchor is therefore invisible to the engine and lives only in the
labels. That is the real design flaw behind these errors.

## Native UKSC template: delivered 2026-07-26

<!-- meta: theme=documents; type=delivery; date=2026-07-26; surfaces=doc-gen; guard=none -->

A native Polish incident report now exists
(`apps/doc-gen/src/templates/incident-uksc.ts`), on the same footing as the ANSSI and
ACN ones. Every citation it carries is taken from this file, not from a guidance
nor from a neighbouring template.

### What the directive-based outline could not express

| Point | NIS 2 Directive | UKSC |
|---|---|---|
| Recipient | national CSIRT | **CSIRT sektorowy** (art. 11 ust. 1 pkt 4, 4a, 4b, 4c) |
| Starting point | awareness | **detection** (« od momentu jego wykrycia ») |
| Number of acts | 3 | **4**: the `sprawozdanie okresowe` of pkt 4b has no equivalent |
| Final report | 1 month from the notification | 1 month from the 72 h notification, **or** 1 month from the end of handling if an intermediate report was submitted |
| Trust service providers | — | **24 h** instead of 72 h |

This is precisely why a generic template would have been the wrong choice:
it would have produced a three-act document, addressed to the wrong body, with
the wrong anchor.

### What is left empty rather than guessed

`sectoralCsirtName` is empty by default. We do not yet hold the sector →
sectoral CSIRT table, and filling it by guesswork would reproduce the addressing
error this work corrects. The template then names the obligation
(« właściwy CSIRT sektorowy ») without designating a wrong body.

Also left empty, for lack of corresponding fields in our incident
model: NIP, KRS, REGON, wykaz number, attack vector, root
cause. These are fields to be filled in, not facts to be invented.

### Correction of the client hint along the way

The text shown to a Polish client said "use **the generic report above**",
while no button was rendered for Poland. It also said to file with the
**CSIRT NASK**. Both were wrong; this is what the maintainer observed in a demo. The
hint now points to the sectoral CSIRT and to the detection anchor, and the
button exists.

## The prompt layer had the same error (found 2026-07-27)

<!-- meta: theme=incident,scoping; type=reference; date=2026-07-27; surfaces=data; guard=packages/regulatory-data/test/pl-sector-competent-authority.test.ts -->

Correcting the data, the i18n hint and the doc-gen template was not enough: the
same assertion also lived in the **LLM prompts**, which had not been
audited. Three locations, all in `apps/ai-service/src/lib/`:

| Location | What it said | Scope |
|---|---|---|
| `native-doc-prompts.ts`, KSC system preamble | « odsyłasz do właściwego CSIRT poziomu krajowego (CSIRT NASK / CSIRT GOV / CSIRT MON) » | **every** generated Polish document |
| `native-doc-prompts.ts`, `incident_response_plan` template | same wording | the incident response plan itself |
| `tabletop-prompt.ts`, `csirt: "CSIRT NASK"` | crisis exercise: "notify via CSIRT NASK" | every Polish tabletop |

A false fact in a preamble is worse than a false fact on a page: it is
reasserted at every generation, in the client's language, under the product's
signature. It is the same multiplier as the fabricated French statute found
earlier in this audit.

All three are corrected and backed by the verified data through
`apps/ai-service/test/native-prompt-csirt-routing.test.ts`, which reads
`getIncidentReportingConfig("PL")` rather than a hard-coded string: if the anchor or
the TSP deadline changes in the data, the test fails on the prompt. The guard was
verified by mutation (re-injecting the original sentence: 4 tests out of 6
fail).

Method note: the national CSIRTs are not forbidden words. They have a
real role in art. 11 ust. 1 **pkt 5** (cooperation in handling) and step in
for the sectoral CSIRT where none is established for the sector. What
is wrong is to designate them as the **recipient of the notification**. The test
is therefore contextual, not a vocabulary ban.

## `primaryCsirt` still carried NASK, and fed the public MCP

<!-- meta: theme=incident; type=law-misread; date=2026-07-27; surfaces=prompt; guard=apps/ai-service/test/native-prompt-csirt-routing.test.ts -->

The 2026-07-26 correction had dealt with `reportDeadlines`, the i18n hint and the
doc-gen template. The `primaryCsirt` field of the same file, however, still said:

```
name: "CSIRT NASK (Naukowa i Akademicka Sieć Komputerowa …)"
abbreviation: "CSIRT NASK"
authorityName.pl: "…właściwy dla sektora ogólnego i prywatnego na podstawie UKSC"
```

That is exactly the assertion refuted by art. 11 ust. 1 pkt 4/4a/4b/4c, in
six locales including Polish.

This field is not decorative. It feeds `apps/mcp/src/tools/incident-deadlines.ts`,
**the unauthenticated MCP tool**: an AI asked about the Polish NIS2 deadlines
received « Authority: CSIRT NASK ». It is the most public surface of the product.

The field now names the generic legal designation: « Właściwy CSIRT
sektorowy », with the mention that NASK/GOV/MON step in where no sectoral
CSIRT is constituted. We **still do not name** a specific sectoral
body: it depends on the sector, no sector → CSIRT table is verified, and
inferring it is precisely what produced the original error.

> ⚠️ **Corrected on 2026-11-14, see the section of that date at the end of this
> file.** The national CSIRTs do not stand in « where no sectoral CSIRT is
> constituted »: art. 44 of the amending act sends serious incidents to the
> competent CSIRT MON, CSIRT NASK or CSIRT GOV until the authority announces
> that the sectoral CSIRT has reached operational capacity (art. 42 ust. 2),
> except in a sector whose team was set up before 2025.

A test pinned it: `test("PL — primaryCsirt is CSIRT NASK …")`. Fifth
occurrence in this audit of a test that protected the fault.

Still open: `portalUrl` points to `https://incydent.cert.pl/`. The Polish
wording no longer claims that this portal serves "the general and private sector",
only that NASK operates it and that its relevance depends on the assigned sectoral
CSIRT. Settling it requires the sector → CSIRT table.

## Sector → competent authority (art. 41 and 41a UKSC), verified 2026-07-27

<!-- meta: theme=incident; type=law-misread,test-pinned; date=2026-07-27; surfaces=data,mcp,i18n,test; guard=apps/ai-service/test/native-prompt-csirt-routing.test.ts -->

Art. 11 addresses everything to the « właściwy CSIRT sektorowy », but **no sectoral
CSIRT is named in the statute**. The definition says so:

> « CSIRT sektorowy […] na poziomie sektora lub podsektora, **ustanowiony przez
> organ właściwy do spraw cyberbezpieczeństwa** dla danego sektora lub podsektora »

It is therefore the sector's competent authority that establishes it, and the Ministry
of Digital Affairs was still speaking in the future tense (« powstaną nowe zespoły CSIRT »). As
long as no sectoral CSIRT is constituted, the national CSIRTs step in.
**This confirms the 2026-07-26 correction**: naming NASK as the recipient
was wrong, and naming a specific sectoral body would have been just as wrong.

> ⚠️ **Corrected on 2026-11-14, see the section of that date at the end of this
> file.** The transition is art. 44 of the amending act: until the authority's
> notice that the sectoral CSIRT is operational, not until it is constituted.

What the statute does give, on the other hand, is the table of competent authorities.
Read in the two Dziennik Ustaw PDFs: base act **Dz.U. 2018 poz. 1560**
(art. 41 pkt 1-11) and amending act **Dz.U. 2026 poz. 252** (in force on
2026-04-03) which inserts pkt 1a and 9a-9l and adds art. 41a. The 2026 text
only inserts and amends: the base points remain.

| Sector | Competent authority | Basis |
|---|---|---|
| Energy | Minister właściwy do spraw energii | art. 41 pkt 1 (1a for nuclear) |
| Transport | Minister właściwy do spraw transportu | art. 41 pkt 2; ⚠️ waterborne transport excluded, pkt 3: ministers for maritime economy **and** inland navigation |
| Banking + market infrastructures | **Komisja Nadzoru Finansowego** | art. 41 pkt 4 |
| Health | Minister właściwy do spraw zdrowia | art. 41 pkt 5; ⚠️ art. 26 ust. 5 entities → Minister of Defence (pkt 6) |
| Drinking water | Minister właściwy do spraw gospodarki wodnej | art. 41 pkt 7 |
| Waste water | Minister właściwy do spraw gospodarki wodnej | art. 41 pkt 9a |
| Digital infrastructure | Minister właściwy do spraw informatyzacji | art. 41 pkt 8; ⚠️ electronic communications → **Prezes UKE**; art. 26 ust. 5 → Defence (pkt 9) |
| ICT service management | Minister właściwy do spraw informatyzacji | art. 41 pkt 9b |
| Space | Minister właściwy do spraw gospodarki | art. 41 pkt 9c |
| Chemicals | Minister właściwy do spraw gospodarki | art. 41 pkt 9d |
| Food | Minister właściwy do spraw rolnictwa | art. 41 pkt 9e |
| Manufacturing | Minister właściwy do spraw gospodarki | art. 41 pkt 9f; ⚠️ medical devices and IVD → **Health** (pkt 9g) |
| Postal services | **Prezes Urzędu Komunikacji Elektronicznej** | art. 41 pkt 9h |
| Waste management | Minister właściwy do spraw klimatu | art. 41 pkt 9i |
| Digital service providers | Minister właściwy do spraw informatyzacji | art. 41 pkt 9j |
| Research | Minister właściwy do spraw szkolnictwa wyższego i nauki | art. 41 pkt 9k; ⚠️ art. 26 ust. 5 pkt 1 → Defence (pkt 9l) |
| Public administration | Minister właściwy do spraw informatyzacji | art. 41a ust. 1; ⚠️ two exceptions: Defence (ust. 2), Public finances (ust. 3) |

Carried in the data layer: `sectorCompetentAuthorities` on `INCIDENT_REPORTING_PL`,
deliberately **distinct** from `sectorSpecificCsirts`, which stays empty since
no sectoral CSIRT is named. Guarded by
`packages/regulatory-data/test/pl-sector-competent-authority.test.ts`: exact
coverage of the 18 sectors, each exactly once, basis cited, no entry
carrying the word CSIRT, and the six sectors the statute splits must carry a
note spelling out the exception.

**What this makes it possible to tell a Polish client**, and what no competing tool
says: your competent authority is X; it is the one that designates your sectoral
CSIRT; as long as it has not done so, the notification goes to the national CSIRT.

## `apps/web` had never been reconciled (found 2026-08-14)

<!-- meta: theme=incident; type=law-misread,test-pinned; date=2026-08-14; surfaces=marketing,ui,i18n; guard=apps/web/test/pl-csirt-recipient.test.ts -->

The fact has been verified since 2026-07-26 (art. 11 ust. 1 pkt 4 above), and
the prompts, `incident-reporting.ts`, `transposition-references.ts` and the public
MCP were corrected. **The website, however, was not.** Noticed while looking for
why two Reglyze pages contradicted each other: the transpositions article published
on 2026-08-11 said « CSIRT sektorowy », `/pl/podmioty-kluczowe-wazne` said
« CSIRT NASK dla sektora ogólnego i prywatnego ».

The wrong recipient was still asserted on:

| Surface | Scope |
|---|---|
| `components/pl/pl-shell.tsx` | footer of **every** /pl page |
| `components/landing/pl-landing.tsx` | `/pl`, the most visited market page of the site |
| `app/pl/zgloszenie-incydentu-csirt` | the page dedicated to notification (body + JSON-LD FAQ) |
| `app/pl/podmioty-kluczowe-wazne` | obligation no. 3 |
| `app/pl/srodki-bezpieczenstwa-ksc` | body + JSON-LD FAQ |
| `app/pl/msp-cyberbezpieczenstwo-polska` | body + JSON-LD FAQ |
| `lib/countries/poland.ts` | PL country sheet (3 places) |
| `i18n.ts`, `app.dashboard.ksc.incident.{subtitle,body}` | **in-app dashboard, 10 locales** |

The last line is the most serious: it is the screen a paying Polish client
reads **while** declaring an incident, and it named « CSIRT poziomu
krajowego (CSIRT NASK / GOV / MON) ».

### What was corrected, and what was not

Corrected: the **assertion** of the recipient, everywhere, with the citation
`art. 11 ust. 1 pkt 4`. The two in-app keys are rewritten in all ten locales
and name the sectoral CSIRT + the start of the deadlines **from detection**.

Deliberately not corrected: the **title, slug and keywords** of
`/pl/zgloszenie-incydentu-csirt`, which target « zgłoszenie incydentu CSIRT
NASK ». It is a real Polish search term; rewriting it is an SEO trade-off
that belongs to the maintainer, not a legal correction. The body of the page is
now accurate, so a reader who arrives through this keyword reads the right rule.

The guard `apps/web/test/pl-csirt-recipient.test.ts` forbids the **assertion**,
not the term: naming CSIRT NASK remains correct for the incydent.cert.pl portal
it operates, for its cooperation role (pkt 5) and for the fallback case. It
itself found two surfaces the manual review had missed
(`srodki-bezpieczenstwa-ksc`, the MSP JSON-LD FAQ).


## Legal-frame corpus of the generated documents (delivered 2026-08-25)

<!-- meta: theme=documents; type=delivery; date=2026-08-25; surfaces=data,prompt; guard=packages/regulatory-data/test/legal-frames.test.ts -->

Extension of the "validated skeleton" (see docs/legal-sources/italy.md, entry of
2026-08-25): the « Ramy prawne i normatywne » section of the documents generated for this country is
composed by `packages/regulatory-data/src/doc-corpus/legal-frames.ts` from
the verified facts of THIS index and inserted verbatim by ai-service (placeholder
`{{QUADRO_LEGALE}}`). Content of the block: Ustawa KSC znowelizowana (Dz.U. 2026 poz. 252, EIF 2026-04-03): wykaz art. 7c-7d + sankcja art. 73 ust. 1a pkt 1, nadzór art. 53 by classification. Measures/notification: articles not verified → absent. Rule: any fact absent from
this index is ABSENT from the block; enriching = verifying here first.

## PL doc-audit campaign, round 1 (2026-09-08)

<!-- meta: theme=documents; type=reference; date=2026-09-08; surfaces=prompt,doc-gen; guard=none -->

Audit --deep (anchored on this index) of the 3 live PL documents in prod.
Tooling lesson: WITHOUT the index, the LLM auditor produced 5 false positives
« prior directive » (wykrycia→powzięcia, doubts about 7c ust. 5 / 7d ust. 1 /
53 ust. 2 although verified above); anchored, it CONFIRMS the real errors.

### Mapa liter art. 8 ust. 1 pkt 2 (verified, full text Dz.U. 2026 poz. 252, p. 14-15)

a) polityki szacowania ryzyka oraz bezpieczeństwa systemu informacyjnego, w tym
polityki tematyczne; b) bezpieczeństwo w procesie nabywania, rozwoju, utrzymania
i eksploatacji, w tym testowanie; c) bezpieczeństwo fizyczne i środowiskowe
uwzględniające kontrole dostępu; d) bezpieczeństwo zasobów ludzkich;
e) bezpieczeństwo i ciągłość łańcucha dostaw; f) plany ciągłości działania /
awaryjne / odtworzenia; g) monitorowanie w trybie ciągłym; h) polityki i
procedury oceny skuteczności; i) edukacja z zakresu cyberbezpieczeństwa dla
personelu; j) podstawowe zasady cyberhigieny; k) kryptografia, w tym
szyfrowanie; l) bezpieczne środki komunikacji elektronicznej + MFA w stosownych
przypadkach; m) zarządzanie aktywami; n) polityki kontroli dostępu.
Pkt of ust. 1: 1) szacowanie ryzyka; 2) środki lit. a-n; 3) zbieranie
informacji o cyberzagrożeniach i podatnościach; 4) zarządzanie incydentami;
5) środki zapobiegające (lit. a-d).

**Error found in prod**: the PSSI (Hydropol, TransLogis) mapped « łańcuch
dostaw » onto lit. i and « ocena skuteczności » onto lit. e. Generation rule
added (mapa liter in KSC_OUTPUT_CITATION_RULE): same class as the Italian mappa
lettere art. 24 c.2.

### Other round 1 findings
- Truncations + fictitious approval: documents of 27/07, from the era before the
  durable-generation fix → TO BE REGENERATED (not a defect of the current generator).
- NSC cited as normative basis: rule added (NSC = wytyczne).
- Sprawozdanie końcowe clocks + single definition of wykrycia: rules
  added (verbatim art. 11 above).

## Entities already in scope on 3 April 2026: art. 33 to 35 of the amending act and the Minister's schedule (verified 2026-11-05)

<!-- meta: theme=registration,sanctions; type=wrong-citation,deadline-model,surface-inconsistency,test-pinned; date=2026-11-05; surfaces=data,marketing,i18n,test,docs; guard=apps/web/test/pl-wykaz-deadline-rolling.test.ts -->

- **Sources read, all official:**
  - **Dz.U. 2026 poz. 252**, the PDF served by the Sejm's ELI API
    (`https://api.sejm.gov.pl/eli/acts/DU/2026/252/text.pdf`, pdftotext):
    transitional articles 33 to 35, and art. 16 and art. 46 ust. 4 of the UKSC
    as amended.
  - **Dziennik Urzędowy Ministra Cyfryzacji, 8 April 2026, poz. 7**: « Komunikat
    Ministra Cyfryzacji z dnia 08 kwietnia 2026 r. w sprawie harmonogramu
    złożenia wniosków o wpis do wykazu podmiotów kluczowych i podmiotów ważnych
    oraz rozpoczęcia korzystania z systemu teleinformatycznego przez podmioty
    kluczowe lub podmioty ważne » (`https://www.gov.pl/web/cyfryzacja/du-mc-poz-7`,
    PDF attachment, two pages).
  - **The journal's register itself** (`https://www.gov.pl/web/cyfryzacja/du-mc`,
    570 acts, read through its data endpoint): the 2026 volume holds 27
    positions, the last published on 6 October 2026, and **poz. 7 is its only
    komunikat**. No later position amends the schedule, which art. 34 ust. 5
    would have required.
  - The Ministry's page of 7 May 2026 opening self-registration
    (gov.pl/web/cyfryzacja, « uruchamiamy samorejestrację w Wykazie podmiotów
    kluczowych i podmiotów ważnych »). A ministry page, not a statute.
  - **The Sejm's own records** of the base act (`/eli/acts/DU/2018/1560`) and
    of the amending act (`/eli/acts/DU/2026/252`), for what has changed since:
    see « The UKSC was amended three times since » below.
- **Retrieved + read:** 2026-11-05.

| Fact | Provision | Verbatim | Status |
|---|---|---|---|
| Entities already in scope at entry into force register **by the Minister's schedule**, not by the six months of art. 7c ust. 1 | art. 33 ust. 3 of the amending act | "Podmioty, które z dniem wejścia w życie niniejszej ustawy spełniają przesłanki uznania ich za podmiot kluczowy albo za podmiot ważny, są obowiązane złożyć wniosek o wpis do wykazu podmiotów kluczowych i podmiotów ważnych zgodnie z harmonogramem określonym w art. 34 ust. 3 pkt 1." | ✅ |
| The Minister publishes that schedule in his official journal | art. 34 ust. 3 | "Minister właściwy do spraw informatyzacji ogłasza w swoim dzienniku urzędowym komunikat określający harmonogram: 1) złożenia wniosków o wpis do wykazu podmiotów kluczowych i podmiotów ważnych przez podmioty kluczowe lub podmioty ważne, które w dniu wejścia w życie niniejszej ustawy spełniają przesłanki uznania ich za podmiot kluczowy albo podmiot ważny;" | ✅ |
| The schedule: applications **from 7 May to 3 October 2026**, key and important entities alike, except those entered ex officio | komunikat, pkt 1 lit. a (lit. b says the same of the podmiot ważny) | "w terminie od dnia 7 maja 2026 r. do dnia 3 października 2026 r. – składanie wniosków o wpis do tego wykazu przez podmioty, które spełniają przesłanki uznania ich za podmiot kluczowy, z wyłączeniem podmiotów kluczowych wpisanych z urzędu," | ✅ |
| Use of the art. 46 system (S46) starts by **3 April 2027** | komunikat, pkt 2 lit. b (lit. a: from 8 April 2026 for the parties to earlier agreements) | "w terminie od dnia 12 czerwca 2026 r. do dnia 3 kwietnia 2027 r. – przez podmioty kluczowe i podmioty ważne niewymienione w lit. a." | ✅ |
| The schedule may be amended. It was not | art. 34 ust. 5 | "Komunikat, o którym mowa w ust. 3, może być zmieniany, jeżeli z powodów technicznych lub organizacyjnych niemożliwe jest dokonanie wpisów i rozpoczęcie korzystania z systemu teleinformatycznego" | ✅ (journal read 2026-11-05) |
| Former operators of essential services are entered **ex officio** | art. 34 ust. 2 | "Minister właściwy do spraw informatyzacji wpisuje, z urzędu, do wykazu podmiotów kluczowych i podmiotów ważnych operatorów usług kluczowych wpisanych przed dniem wejścia w życie niniejszej ustawy do wykazu operatorów usług kluczowych." | ✅ |
| The register is created within a month of entry into force | art. 34 ust. 1 | "Minister właściwy do spraw informatyzacji utworzy wykaz podmiotów kluczowych i podmiotów ważnych, w terminie miesiąca od dnia wejścia w życie niniejszej ustawy." | ✅ |
| Chapter 3 duties, the art. 8 measures among them: **12 months from entry into force** for entities already in scope, hence 3 April 2027 | art. 33 ust. 1 | "Podmioty, które z dniem wejścia w życie niniejszej ustawy spełniają przesłanki uznania ich za podmiot kluczowy albo za podmiot ważny, realizują obowiązki określone w rozdziale 3 ustawy zmienianej w art. 1, w brzmieniu nadanym niniejszą ustawą, w terminie 12 miesięcy od dnia wejścia w życie niniejszej ustawy." | ✅ |
| Chapter 3 is where art. 8 sits: the amending act retitles it (pkt 15), then rewrites art. 8 (pkt 16) and, as the chapter's last article, art. 16 (pkt 24) | art. 1 pkt 15 of the amending act | "tytuł rozdziału 3 otrzymuje brzmienie:" followed by „Obowiązki podmiotów kluczowych lub podmiotów ważnych” | ✅ |
| First audit of a key entity already in scope: 24 months from entry into force | art. 33 ust. 2 | "przeprowadzają pierwszy audyt, o którym mowa w art. 15 ust. 1 ustawy zmienianej w art. 1, w brzmieniu nadanym niniejszą ustawą, w terminie 24 miesięcy od dnia wejścia w życie niniejszej ustawy." | ✅ |
| For an entity that comes into scope later, the same 12 and 24 months run **from the day it meets the criteria** | art. 16 UKSC as amended | "kluczowy lub ważny realizuje obowiązki, o których mowa w niniejszym rozdziale, w terminie 12 miesięcy," ; "kluczowy zapewnia przeprowadzenie audytu po raz pierwszy w terminie 24 miesięcy" ; "– od dnia spełnienia przesłanek uznania za podmiot kluczowy lub podmiot ważny." | ✅ |
| Fines can first be imposed two years after entry into force | art. 35 | "Kary pieniężne, o których mowa w art. 73 ust. 1–4 oraz art. 73a–73c i art. 76b ustawy zmienianej w art. 1 w brzmieniu nadanym niniejszą ustawą mogą być po raz pierwszy nałożone po upływie 2 lat od dnia wejścia w życie ustawy." | ✅ |
| Where to file: the Wykaz KSC application, part of System S46, at wykaz-ksc.gov.pl | Ministry page of 7 May 2026 | "Wykaz KSC to aplikacja, będąca częścią Systemu S46, w której prowadzony jest Wykaz podmiotów kluczowych i podmiotów ważnych." | ✅ (ministry page) |
| The Ministry states the same window to the public | same page | "Termin złożenia wniosku: 7 maja – 3 października 2026 r." | ✅ (ministry page) |

### The UKSC was amended three times since, and none of it touches these facts

The Sejm's record of the base act lists three amending acts later than
Dz.U. 2026 poz. 252. Each article was read in the Dziennik Ustaw PDF. The
record of the amending act itself lists no act amending it (its references are
« Akty zmienione » and « Akty uznane za uchylone » only), so art. 33 to 35
stand as published.

| Act | What it changes in the UKSC | Verbatim | In force (Sejm record) |
|---|---|---|---|
| Dz.U. 2026 poz. 815, act of 29 May 2026 amending the crisis-management act, art. 20 | art. 15 ust. 7 pkt 2 and art. 26 ust. 3, 5 and 7 (references to critical infrastructure), and a new art. 46 ust. 1b on the S46 system | "w art. 46 po ust. 1a dodaje się ust. 1b w brzmieniu:" | 2026-07-04 |
| Dz.U. 2026 poz. 1003, act of 3 July 2026 on artificial-intelligence systems, art. 124 | a new task in art. 26 ust. 3 | "w art. 26 w ust. 3 w pkt 23 kropkę zastępuje się średnikiem i dodaje się pkt 24 w brzmieniu:" | 2026-10-28 |
| Dz.U. 2026 poz. 1206, act of 31 July 2026 amending the banking act, art. 35 | one entity type of the banking sector in annex 1 | "wyrazy „Oddział banku zagranicznego, o którym mowa w art. 4 ust. 1 pkt 20 ustawy z dnia 29 sierpnia 1997 r. – Prawo bankowe” zastępuje się wyrazami „Oddział z państwa trzeciego w rozumieniu art. 4 ust. 1 pkt 20a ustawy z dnia 29 sierpnia 1997 r. – Prawo bankowe”" | 2027-01-11 |

Art. 7c, 7d, 11, 16, 46 ust. 4, 73 and 73a are untouched. The product names no
branch of a foreign bank anywhere (grep, 2026-11-05), so the annex change of
January 2027 reaches no surface today.

### What this corrects

1. **The basis of the date, in this file.** The reconciliation of 2026-07-25
   above read 3 October 2026 as « 2026-04-03 + 6 months », an application of
   art. 7c ust. 1 to the entities already in scope, and wrote that 7 May 2026
   « appears nowhere in the statute ». Art. 33 ust. 3 takes that cohort out of
   art. 7c ust. 1 and sends it to a schedule, and both dates are that schedule.
   The transitional articles sit at the very end of an 86-page act and had not
   been read: the same lesson as Austria's § 24, read the whole text.
2. **The English country page had received none of the Polish corrections.**
   `apps/web/src/lib/countries-seo.ts` (`/en/eu/poland` and its line in
   llms.txt) still said, in six places, that entities « must apply for entry
   in the register (the S46 System) by 3 October 2026 », a month after that
   day, and still named CSIRT NASK as the recipient of incident notifications,
   which the section of 2026-07-26 above had corrected on the Polish surfaces
   and the one of 2026-08-14 on the website. The guard
   `pl-wykaz-deadline-rolling.test.ts` scanned « Polish surfaces only ».
   `transposition-dates-not-stale.test.ts` went red on 1 November because it
   reads prose against the calendar, and that red is what led here.
3. **The Polish fiche** (`apps/web/src/lib/countries/poland.ts`) said « termin
   upływa 3 października 2026 r. » in the present tense, carried the 12 months
   and the two years as single-source items marked needs-check, and pointed its
   registration link at the Ministry's home page. It now speaks of the window in
   the past tense, cites art. 33 ust. 1 and art. 35, and links
   `https://wykaz-ksc.gov.pl/`.
4. **The product's reference text** (`TRANSPOSITION_REFERENCES_PL`, six
   locales) called the registration « not a fixed calendar window ». True of
   art. 7c ust. 1, and misleading for an organisation that was in scope on
   3 April 2026 and has not registered: its window was fixed and has closed.
5. **The tracker row** carried « registration open 2026-05-07 with window to
   2026-10-03 » with no basis and no cohort.
6. **The wrong recipient had survived 2026-08-14 in wordings its guard did
   not know.** Corrected here: the FAQ of the `/pl` landing (« do właściwego
   CSIRT (CSIRT NASK dla sektora ogólnego i prywatnego, … ) ») and the
   description of `/pl/rejestracja` (« terminów zgłoszeń do CSIRT NASK »),
   with the English page. The sweep that found them found the same assertion
   on other Polish pages (hosting, tabletop, the FAQ page, the scope page, the
   Polish copy of the MSP and comparison pages): they are corrected in the
   change that follows this one, recorded in the next section, where the guard
   stops being a list of wordings.
7. **`ksc.yaml`** said « obowiązek od 2026-05-07 », the opening day of the
   Minister's window read as the start of a duty. No code reads that field.

### Left open

- ~~**Who is entered ex officio beyond the former operators of essential
  services.**~~ Closed the same day by the next section: art. 7a ust. 2 names
  four categories (telecommunications undertakings, trust service providers,
  public entities, critical entities) and art. 7b gives them six months from
  the summons to complete the entry.
- **CSIRT Cyfra.** Zarządzenie Nr 15 of 30 June 2026 (Dz. Urz. Min. Cyf. poz.
  20) establishes a sectoral CSIRT. The section on art. 41 above says no
  sectoral CSIRT was constituted in July. The order was seen in the journal's
  list, not read: which sectors it serves and since when is to be read before
  any surface names it.
- **Fine amounts on the English page** remain, as on the other older country
  pages: that is the founder's call, not a legal correction.

## The register and who stands around a notification: art. 7 and 7a to 7d (verified 2026-11-05)

<!-- meta: theme=registration,incident; type=law-misread,wrong-citation,overclaim,surface-inconsistency,test-pinned; date=2026-11-05; surfaces=data,marketing,test,docs; guard=apps/web/test/pl-csirt-recipient.test.ts -->

- **Source read:** Dz.U. 2026 poz. 252, art. 1 pkt 13 (new art. 7) and pkt 14
  (new art. 7a to 7m), https://api.sejm.gov.pl/eli/acts/DU/2026/252/text.pdf,
  `pdftotext -layout`. The three later amending acts listed in the previous
  section do not touch these articles.
- **Retrieved and read:** 2026-11-05. Every quotation below was checked
  mechanically as a substring of the official text.
- **Why it was read:** the sweep announced in the previous section. Correcting
  « CSIRT NASK » on the remaining Polish pages meant writing who does hold each
  role, and the first sentence written from memory, « wykaz prowadzony przez
  Ministra Cyfryzacji », turned out to be wrong too.

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| **The register is kept by the competent authority of each sector**, not by the Minister and not by a CSIRT | art. 7 ust. 4 | "Organ właściwy do spraw cyberbezpieczeństwa prowadzi wykaz w zakresie nadzorowanego sektora i w tym zakresie jest administratorem danych zawartych w wykazie." | verified |
| The Minister maintains the system the register is kept in, and is joint controller of its data | art. 7 ust. 6 and 7 | "Minister właściwy do spraw informatyzacji zapewnia rozwój lub utrzymanie systemu teleinformatycznego, o którym mowa w art. 46 ust. 1, za pomocą którego wykaz jest prowadzony." / "Minister właściwy do spraw informatyzacji jest współadministratorem danych, w tym danych osobowych, gromadzonych w wykazie." | verified |
| **An entity's entry names its competent authority, its sectoral CSIRT and its national CSIRT** | art. 7 ust. 2 pkt 20 to 22 | "20) wskazanie organu właściwego do spraw cyberbezpieczeństwa dla podmiotu kluczowego lub podmiotu ważnego; 21) wskazanie CSIRT sektorowego właściwego dla podmiotu kluczowego lub podmiotu ważnego; 22) wskazanie CSIRT MON, CSIRT NASK lub CSIRT GOV właściwego dla podmiotu kluczowego lub podmiotu ważnego;" | verified |
| Those data are not supplied by the entity: the Minister completes them | art. 7a ust. 1 | "Dane, o których mowa w art. 7 ust. 2 pkt 19–26, uzupełnia minister właściwy do spraw informatyzacji." | verified |
| **Who is entered ex officio:** four categories, from public registers | art. 7a ust. 2 | "W przypadku: 1) przedsiębiorców telekomunikacyjnych, 2) dostawców usług zaufania, 3) podmiotów publicznych, 4) podmiotów krytycznych – minister właściwy do spraw informatyzacji wpisuje do wykazu dane, o których mowa w art. 7 ust. 2 pkt 1–8 oraz pkt 19–26, dotyczące tych podmiotów" | verified |
| They are notified, then summoned to complete the entry within six months, under penalty | art. 7b ust. 1 and 2 | "Zawiadomienie o wpisie do wykazu z urzędu minister właściwy do spraw informatyzacji doręcza podmiotom kluczowym lub podmiotom ważnym." / "Minister właściwy do spraw informatyzacji wzywa podmioty kluczowe lub podmioty ważne, o których mowa w art. 7a ust. 2, do uzupełnienia brakujących danych w wykazie, w terminie 6 miesięcy od dnia doręczenia wezwania, pod rygorem nałożenia kary pieniężnej." | verified |
| They complete it through an application to change the entry | art. 7b ust. 4 | "Podmioty kluczowe lub podmioty ważne, o których mowa w art. 7a ust. 2, uzupełniają dane w wykazie, składając wniosek o zmianę wpisu w tym wykazie" | verified |
| The application is filed in the system (the article and its deadlines are in the section on art. 7c above) | art. 7c ust. 6 | "Wniosek składa się w systemie teleinformatycznym, o którym mowa w art. 46 ust. 1." | verified |
| An entity can obtain a certificate of its entry showing the data currently held on it | art. 7d ust. 6 | "Minister właściwy do spraw informatyzacji wydaje, na żądanie podmiotu wpisanego do wykazu, zaświadczenie o wpisie podmiotu do wykazu albo o zmianie tego wpisu wraz ze wskazaniem aktualnych danych zawartych w wykazie dotyczących podmiotu." | verified |

**What this lets us tell a Polish entity that asks « which CSIRT is mine? »:**
the statute does not make it guess. Its entry in the register carries the
answer (pkt 21 and 22), the Minister is the one who fills it in (art. 7a
ust. 1), and it can ask for a certificate of the entry (art. 7d ust. 6). The
dedicated incident page, the FAQ page and the English country page now say so.
It also settles a wording used above: a national CSIRT is « właściwy dla
podmiotu », competent for an entity, never for a « general and private
sector », a split that appears nowhere in these articles.

### What this corrects

1. **Thirty-five sentences on thirteen files named CSIRT NASK in a role it does
   not have**, after the corrections of 2026-08-14 and of the previous section.
   Most still made it the addressee of the notification (« złożenie w CSIRT
   NASK », « zgłoszenie do CSIRT NASK », « dla sektora prywatnego i ogólnego
   właściwy jest CSIRT NASK »). The others had never been looked at because
   they are not about incidents: NASK as the body one registers with
   (`nis2-vs-nist-csf`), as « krajowy CSIRT » in a comparison table
   (`nis2-vs-dora`), as a supervisory authority publishing inspection criteria
   (`nis2-article-20-training`) or asking MSPs for evidence (`nis2-msp`), and as
   the author of guidance on training records (`nis2-training-records`). Files:
   the four `/pl` pages `bezpieczenstwo-hostingu`, `cwiczenia-tabletop`,
   `czesto-zadawane-pytania`, `podmioty-kluczowe-wazne`, and the Polish copy of
   `nis2-msp`, `reglyze-vs-drata`, `reglyze-vs-sprinto`, `reglyze-vs-bastione`,
   `best-nis2-compliance-software`, `nis2-vs-dora`, `nis2-vs-nist-csf`,
   `nis2-article-20-training`, `nis2-training-records`.
2. **Three pages still sold the native Polish report as « na mapie drogowej ».**
   It was delivered on 2026-07-26 (section « Native UKSC template » above) and
   `incidents.routes.ts` routes Polish organisations to it. The MSP
   page and the two comparison pages now say what the product does: a native
   report in the UKSC layout, addressed to the właściwy CSIRT sektorowy, filed
   by the operator.
3. **On the training-records page the Polish clause cited « krajowe wytyczne w
   Polsce (ustawa o KSC / CSIRT NASK) »**, a guidance document nobody had read.
   It now cites the statute, which says it outright: art. 8e ust. 1 and 3,
   verified on 2026-10-29 above (« raz w roku kalendarzowym przechodzi
   szkolenie », « Udział w szkoleniu jest udokumentowany. »).
4. **`pl.yaml` cited art. 7b for the application for entry.** Art. 7b is the
   notice to entities entered ex officio; the application, its six months and
   the fourteen days for a change are art. 7c ust. 1 to 3, as the section of
   2026-07-25 above already had it. The same block said the register is « tenu
   par le ministre » and attributed arts. 7a and following to art. 1 pkt 13
   (they are pkt 14). No surface printed it: no control carries directive
   article 3 and the prompt context does not list this block, so it is
   corrected before anything reads it. The entry now lists art. 7, 7b and 7c
   with what each one says.

### The guard no longer knows wordings, it knows roles

`apps/web/test/pl-csirt-recipient.test.ts` was a list of banned phrases written
from the sentences found on 2026-08-14. Every one of the thirty-five sentences
above got past it, because each said the same thing in other words. The list
is kept and extended, since it also reads the translation tables of the sixteen
other languages. A second layer now parses the Polish and English sources and
requires that **every sentence naming NASK put it in a role the statute gives
it**: cooperation during handling (art. 11 ust. 1 pkt 5), the fallback where no
sectoral CSIRT is established, the national CSIRT the register names for the
entity (art. 7 ust. 2 pkt 22), or the operator of the portal. Anything else
fails whatever its wording. Run against the pages as they stood on `main`, it
lists the thirty-five sentences; run against the corrected pages, it passes.

Kept on purpose, each listed in the test with its reason: the title, the h1
and the JSON-LD headline of `/pl/zgloszenie-incydentu-csirt` (the decision of
2026-08-14 stands: a search phrase, the founder's call), the sentence of the
transpositions article that admits the error, and the placeholder of the
training-provider field.

### Left open

- **The in-app incident card** (`app.dashboard.ksc.incident.body`, eighteen
  locales) says who the addressee is and not where an entity reads which one is
  its own. The sentence on the register entry belongs there too; it is a change
  to eighteen languages and was not made here.
- **Three guidance documents on the training-records page**, in every language:
  « ANSSI's NIS2 implementation note », « BSI's BSI-CS 134 reference » and
  « ACN's D.lgs. 138/2024 application notes » are said to list training records
  as a mandatory artifact for inspection. None is recorded in this folder. To
  be read at the source or removed; the national provisions on training that
  were read (art. 8e here, and the sections « For a training record » of the
  other country files) are the sourced replacement.
- **« APDC »** is named as a national authority, next to ANSSI, BSI, ACN and
  CNCS, on four pages (`compliance`, `nis2-training`,
  `nis2-article-20-training`, `nis2-msp`). `portugal.md` does not know that
  name. To be checked against the Portuguese record.
- **CSIRT Cyfra** is still unread (see the previous section).

## The fallback template named the Minister as a recipient (corrected 2026-11-05)

<!-- meta: theme=incident; type=surface-inconsistency; date=2026-11-05; surfaces=data,doc-gen,ui; guard=packages/regulatory-data/test/incident-authority-receives.test.ts,apps/core-api/test/document-fallback-national-recipients.test.ts,apps/web/test/incidents-page.test.tsx -->

Art. 11 ust. 1 pkt 4 and 4a send the early warning and the notification "do
właściwego CSIRT sektorowego" (section "Incident notification", above). The
template used when AI generation fails printed the reference's competent
authority next to it, "MC / CSIRT sektorowy", sent the final report "to MC"
and said that significant incidents "must be reported to" the Minister. No
Polish organisation received that text: an organisation on the KSC framework
gets no fallback document at all. The incident page did name the Minister for
a moment, while its list of recipients loaded.

Since 2026-11-05 the incident configuration says that the competent authority
receives no report (`competentAuthorityReceives: false`), the template names
the sectoral CSIRT alone, and the page asks the resolver before its list
loads.

## Defect: the publication date was shown as the entry into force (found 2026-11-05)

<!-- meta: theme=statute; type=status-error,surface-inconsistency; date=2026-11-05; surfaces=data,marketing,test; guard=apps/web/test/country-in-force-date.test.ts -->

Found by reading production after the deploy of the two sections above, not by
a test.

- **The fact, already in this file** (first section, fact table): published in
  Dziennik Ustaw on 2026-03-02, in force 2026-04-03. Re-read the same day in the
  official PDF (https://api.sejm.gov.pl/eli/acts/DU/2026/252/text.pdf): the
  journal's header "Warszawa, dnia 2 marca 2026 r. Poz. 252" and "Art. 49.
  Ustawa wchodzi w życie po upływie miesiąca od dnia ogłoszenia."
- **What two surfaces said:**
  - /llms-full.txt, the summary written for answer engines: "transposed (Act of
    23 January 2026 […], published as Dz.U. 2026 poz. 252, in force 2026-03-02)".
  - /en/eu/poland, under the name of the law: "Adopted / in force: 2026-03-02".
    The same page said "in force from 3 April 2026" in its own prose, twice.
- **What was right:** /pl/eu/poland ("Obowiązuje od: 2026-04-03"), which reads
  another field, the mapping file `pl.yaml` (`law.entry_into_force`), the
  transposition references (`enforcementDate`) and the tracker row.

**Cause.** `COUNTRIES_SEO.<country>.transpositionDate` had no stated meaning.
The code reads it as the day the obligations commence
(`effectiveTranspositionStatus` promotes `adopted` to `transposed` on that
date), and nineteen of the twenty-one dated country records carried their
entry into force there.
Poland's and Croatia's carried the publication date of their gazette, and the
label on the page, "Adopted / in force", let one date mean two things. A
publication date is neither.

**Corrected.**

1. Poland's `transpositionDate` is 2026-04-03; Croatia's is 2024-02-15
   (docs/legal-sources/croatia.md, section of the same day). The field's meaning
   is written on the type.
2. The page prints a line derived from the status instead of the two-way label:
   "In force since: 2026-04-03"; "Published, in force from: …" for a law with a
   deferred start; "Not in force yet" where nothing is adopted (France and Spain
   showed "Adopted / in force: TBD").
3. `apps/web/test/country-in-force-date.test.ts` compares the date of EVERY
   country record with the two places that hold the entry into force
   (`law.entry_into_force` of the mapping file, `enforcementDate` of the
   references), checks that the two agree, and reads the status line of each
   country block of /llms-full.txt. Run against the previous data, it fails on
   poland and croatia and on nothing else. A dated record that neither source
   can confirm fails too, so a new country cannot join unchecked.

**Why no test had caught it.** Three families of country tests already compared
this field with the day the obligations apply, each for the countries it was
written for (CZ, MT, CY, RO; SE, DK, FI, EE, SK; LV), and one of them said "as
on every page". None did it for every page.

**Left open, closed on 2026-11-05.** `de.yaml` kept Germany's entry into force
under `law.adoption_chronology`, where the loader does not read it: the German
prompt context therefore had no "Entry into force" line (the date was right
everywhere it is printed; the guard checked Germany against the references).
Moving it is a change to a prompt input, and was done with the German prompts
compared before and after: see the section of that date in `germany.md`.

## What the scope check says on public administration (2026-11-05)

<!-- meta: theme=scoping; type=scope-error; date=2026-11-05; surfaces=data,prompt; guard=packages/regulatory-data/test/national-size-tests.test.ts,apps/ai-service/test/auto-scoping-national-rules.test.ts -->

This file named "public entity of annex 1" and did not read the annex. Read on
2026-11-05 in Dz.U. 2026 poz. 252, through the Sejm ELI endpoint.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Who a public entity is | art. 2 pkt 11b | "11b) podmiot publiczny – podmiot wskazany w załączniku nr 1 lub 2 do ustawy w sektorze podmioty publiczne;" | ✅ |
| The voivodeship | Annex 1, public entities, point 2 | "2) w odniesieniu do samorządu województwa: jednostki budżetowe oraz zakłady budżetowe z wyłączeniem:" | ✅ |
| The district | Annex 1, public entities, point 3 | "3) w odniesieniu do samorządu powiatu: starostwo powiatowe" | ✅ |
| The municipality, with a headcount | Annex 1, public entities, point 4 | "4) w odniesieniu do samorządu gminy: urząd gminy, jeżeli zatrudnia na dzień 1 stycznia danego roku w przeliczeniu na pełny wymiar czasu pracy na podstawie umowy o pracę co najmniej 50 osób" | ✅ |
| The rest of local government is important | art. 5 ust. 2 pkt 8 | "8) podmiot publiczny, który nie jest podmiotem kluczowym oraz jest samorządową jednostką budżetową, samorządowym zakładem budżetowym, samorządową instytucją kultury albo spółką wykonującą zadania o charakterze użyteczności publicznej" | ✅ |

| Level stated | Verdict | Basis |
|---|---|---|
| Central, or not stated | essential, whatever the size | art. 5 ust. 1 pkt 4 lit. d |
| Regional | essential, the exclusions of point 2 not being modelled | Annex 1, point 2 |
| Local, 50 full-time staff or more | essential | Annex 1, point 4 |
| Local, fewer | important, a public task on information systems being assumed | art. 5 ust. 2 pkt 8 |

**Open.** A district office of fewer than 50 staff reads as a municipal office: the
inputs do not tell them apart, and the verdict understates. Its sentence says so.
The exclusions of point 2 of Annex 1 are not modelled.

## Who supervises, where incidents go, the final report, the measures regulation and the fines (verified 2026-11-14)

<!-- meta: theme=governance,registration,incident,framework,sanctions; type=law-misread,overclaim,status-error,surface-inconsistency,test-pinned; date=2026-11-14; surfaces=data,prompt,doc-gen,ui,marketing,mcp,i18n,test,docs; guard=apps/web/test/pl-what-the-act-says.test.ts,apps/web/test/country-poland-fiche.test.ts,apps/ai-service/test/native-prompt-csirt-routing.test.ts,apps/doc-gen/test/incident-uksc.test.ts,packages/regulatory-data/test/country-configs-incident-reporting.test.ts -->

- **Sources read:**
  - the unified text of the UKSC that the Kancelaria Sejmu publishes after the
    NIS 2 amendment (« U »),
    https://api.sejm.gov.pl/eli/acts/DU/2018/1560/text/U/D20181560Lj.pdf,
    179 pages, sha256
    `e67d488cf269f9bcecc21c6d4db778054257fa2281290b8d0e2ca08ca0a69ab4`. Its ELI
    record, https://api.sejm.gov.pl/eli/acts/DU/2018/1560, dates the last
    change 2026-11-09. A unified text informs, it does not bind: every
    quotation below that the amending act wrote was also found, word for word,
    in the amending act;
  - the amending act as published, Dz.U. 2026 poz. 252,
    https://api.sejm.gov.pl/eli/acts/DU/2026/252/text/O/D20260252.pdf,
    102 pages, sha256
    `f1a027394e5fa8416c63367ec274ab4f3018605987df0ae64d3e0c97439fd374`, the
    file the sections above read. Its own articles 32, 35, 42 and 44 are in no
    text of the UKSC.

  Both were read with `pdftotext -layout`.
- **Later amendments checked:** the ELI record lists three acts amending the
  UKSC after poz. 252: poz. 815 (in force 2026-07-04; arts. 15, 26 and 46,
  with a new art. 46 ust. 1b), poz. 1003 (2026-10-28; art. 26 ust. 3) and
  poz. 1206 (2027-01-11; annex 1). None touches arts. 2 pkt 8a, 8 to 8e, 11,
  12b, 12c, 41, 41a, 73 or 73a. The ELI record of poz. 252 lists no act
  amending it.
- **Retrieved and read:** 2026-11-14. Every quotation below was checked
  mechanically as a substring of the official text, once the page furniture
  (« ©Kancelaria Sejmu s. N/179 », the running head of the Dziennik Ustaw) is
  removed, the line-end hyphens rejoined and the whitespace normalised. The
  text layer prints « niepóźniej » and « niedłużej »; the quotations read
  « nie później » and « nie dłużej ».
- **Why it was read:** the audit of 2026-11-13 found the Polish country fiche
  past its re-verification date (finding M3). Re-verifying it meant checking
  each claim of every Polish surface against the act, not only the fiche's.

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| **Each sector has its own competent authority**: the energy minister for energy, the KNF for banking, the Prezes UKE for electronic communications, and so on (the whole table is in the section of 2026-07-27 above) | art. 41, intro and pkt 1, 4 and 8a | "Organami właściwymi do spraw cyberbezpieczeństwa są:" … "dla sektora energii – minister właściwy do spraw energii" … "dla sektora bankowego i infrastruktury rynków finansowych – Komisja Nadzoru Finansowego" … "dla podsektora komunikacji elektronicznej, z wyłączeniem podmiotów, o których mowa w art. 26 ust. 5 pkt 1 – Prezes Urzędu Komunikacji Elektronicznej" | verified (U; pkt 8a also in poz. 252) |
| The minister for informatization supervises the public-entities sector, the entities of the Minister of National Defence excepted | art. 41a ust. 1 | "Organem właściwym do spraw cyberbezpieczeństwa w sektorze podmiotów publicznych, z wyłączeniem podmiotów podległych Ministrowi Obrony Narodowej lub przez niego nadzorowanych oraz urzędu obsługującego tego ministra, jest minister właściwy do spraw informatyzacji." | verified (U and poz. 252) |
| **Detailed requirements for the management system are a power of the Council of Ministers, not an announced regulation** | art. 8a | "Rada Ministrów może określić, w drodze rozporządzenia, odrębnie dla danego rodzaju działalności wykonywanej przez podmioty kluczowe lub podmioty ważne, szczegółowe wymagania dla systemu zarządzania bezpieczeństwem informacji" | verified (U and poz. 252) |
| The providers listed in art. 8b ust. 1, managed service providers and managed security service providers among them, apply the measures of Commission Implementing Regulation (EU) 2024/2690 | art. 8b ust. 1 | "dostawcy usług zarządzanych, dostawcy usług zarządzanych w zakresie cyberbezpieczeństwa" … "stosują, w ramach systemu, o którym mowa w art. 8 ust. 1, środki zarządzania ryzykiem określone w rozporządzeniu wykonawczym Komisji (UE) 2024/2690" | verified (U and poz. 252) |
| **The thresholds of a serious incident are a regulation the Council of Ministers shall make** | art. 11 ust. 4 | "Rada Ministrów określi, w drodze rozporządzenia, progi uznania incydentu za poważny według rodzaju zdarzenia w poszczególnych sektorach i podsektorach określonych w załącznikach nr 1 i 2 do ustawy" | verified (U and poz. 252) |
| Until it does, the former thresholds stay in force, for twelve months at most | amending act, art. 32 | "Dotychczasowe przepisy wykonawcze wydane na podstawie: 1) art. 11 ust. 4 ustawy zmienianej w art. 1, zachowują moc do dnia wejścia w życie przepisów wykonawczych wydanych na podstawie art. 11 ust. 4 ustawy zmienianej w art. 1, w brzmieniu nadanym niniejszą ustawą," … "– jednak nie dłużej niż przez 12 miesięcy od dnia wejścia w życie niniejszej ustawy oraz mogą być zmieniane na podstawie tych przepisów." | verified (poz. 252) |
| The manager decides on the information security management system (art. 2 pkt 8a, 8c ust. 1, 8e and 73a are quoted in the section of 2026-10-29 above) | art. 8d pkt 1 | "podejmuje decyzje w zakresie przygotowania, wdrażania, stosowania, przeglądu i nadzoru systemu zarządzania bezpieczeństwem informacji w podmiocie" | verified (U and poz. 252) |
| **Every act of a serious incident goes to the competent sectoral CSIRT**: the early warning in 24 hours and the notification in 72 hours, both from detection, the periodic report on request, the final report a month from the notification | art. 11 ust. 1 pkt 4, 4a, 4b and 4c | "4) zgłasza wczesne ostrzeżenie o incydencie poważnym niezwłocznie, nie później niż w ciągu 24 godzin od momentu jego wykrycia, do właściwego CSIRT sektorowego;" … "4a) zgłasza incydent poważny niezwłocznie, nie później niż w ciągu 72 godzin od momentu jego wykrycia, do właściwego CSIRT sektorowego;" … "4b) przekazuje, na wniosek właściwego CSIRT sektorowego, sprawozdanie okresowe z obsługi incydentu poważnego;" … "4c) przekazuje właściwemu CSIRT sektorowemu sprawozdanie końcowe z obsługi incydentu poważnego, nie później niż w ciągu miesiąca od dnia zgłoszenia, o którym mowa w pkt 4a;" | verified (U and poz. 252) |
| The national CSIRTs cooperate in handling | art. 11 ust. 1 pkt 5 | "5) współdziała podczas obsługi incydentu poważnego i incydentu krytycznego z właściwym CSIRT MON, CSIRT NASK, CSIRT GOV lub CSIRT sektorowym, przekazując niezbędne dane, w tym dane osobowe;" | verified (U and poz. 252) |
| The acts, the progress report included, travel through the system of art. 46 ust. 1, which supports the reporting and handling of incidents | art. 11 ust. 2; art. 46 ust. 1 pkt 3 | "oraz sprawozdanie z postępu obsługi incydentu poważnego, o którym mowa w art. 12b ust. 1, są przekazywane za pomocą systemu teleinformatycznego, o którym mowa w art. 46 ust. 1." … "Minister właściwy do spraw informatyzacji zapewnia rozwój lub utrzymanie systemu teleinformatycznego wspierającego: 1) współpracę podmiotów wchodzących w skład krajowego systemu cyberbezpieczeństwa; 2) generowanie i przekazywanie rekomendacji dotyczących działań podnoszących poziom cyberbezpieczeństwa; 3) zgłaszanie i obsługę incydentów;" | verified (U; art. 11 ust. 2 also in poz. 252) |
| **The second final-report clock is handling not ended by the deadline of pkt 4c**: a progress report, then the final report a month from the end of handling | art. 12b ust. 1 and 2 | "W przypadku gdy obsługa incydentu poważnego nie zakończyła się w terminie składania sprawozdania końcowego, o którym mowa w art. 11 ust. 1 pkt 4c, podmiot kluczowy lub podmiot ważny przekazuje właściwemu CSIRT sektorowemu sprawozdanie z postępu obsługi tego incydentu." / "W przypadku gdy obsługa incydentu poważnego nie zakończyła się w terminie składania sprawozdania końcowego, o którym mowa w art. 11 ust. 1 pkt 4c, podmiot kluczowy lub podmiot ważny przekazuje właściwemu CSIRT sektorowemu sprawozdanie końcowe nie później niż w ciągu miesiąca od zakończenia obsługi incydentu poważnego." | verified (U and poz. 252) |
| **An important entity that is a public entity files neither the early warning nor the periodic, progress or final report**; the notification of pkt 4a stays | art. 12c | "Do podmiotu ważnego będącego podmiotem publicznym stosuje się przepisy art. 11 i art. 12, z wyjątkiem przepisów o przekazywaniu wczesnego ostrzeżenia, sprawozdania okresowego, sprawozdania z postępu obsługi incydentu i sprawozdania końcowego." | verified (U and poz. 252) |
| The higher of the two amounts applies to an essential entity. **Art. 73 ust. 4 has no such words for an important entity** | art. 73 ust. 3 and 4 | "przy czym zastosowanie ma kwota wyższa. Kara ta nie może być jednak niższa niż 20 000 zł." / "1,4 % przychodów osiągniętych przez podmiot ważny z działalności gospodarczej w roku obrotowym poprzedzającym wymierzenie kary. Kara ta nie może być jednak niższa niż 15 000 zł." | verified (U and poz. 252) |
| The aggravated fine, up to PLN 100 million, applies to either kind of entity | art. 73 ust. 5 | "Jeżeli podmiot kluczowy albo podmiot ważny narusza przepisy ustawy, powodując:" … "nakłada karę w wysokości do 100 000 000 zł" | verified (U and poz. 252) |
| **Two years pass before the fines of art. 73 ust. 1 to 4, 73a to 73c and 76b can first be imposed.** The fine of art. 73 ust. 5 is not in the list | amending act, art. 35 | "Kary pieniężne, o których mowa w art. 73 ust. 1–4 oraz art. 73a–73c i art. 76b ustawy zmienianej w art. 1 w brzmieniu nadanym niniejszą ustawą mogą być po raz pierwszy nałożone po upływie 2 lat od dnia wejścia w życie ustawy." | verified (poz. 252) |
| Each authority sets up its sectoral CSIRT within 18 months and announces in its own official journal that the CSIRT has reached operational capacity; the information is also published on the websites listed in ust. 3 | amending act, art. 42 ust. 1 to 3 | "Organ właściwy do spraw cyberbezpieczeństwa ustanawia CSIRT sektorowy w terminie 18 miesięcy od dnia wejścia w życie niniejszej ustawy." / "Organ właściwy do spraw cyberbezpieczeństwa ogłasza komunikat o osiągnięciu przez CSIRT sektorowy zdolności operacyjnej w swoim dzienniku urzędowym." / "Informacja o osiągnięciu zdolności operacyjnej przez CSIRT sektorowy jest również publikowana na stronach internetowych:" | verified (poz. 252) |
| **Until that notice, serious incidents go to the competent CSIRT MON, CSIRT NASK or CSIRT GOV** | amending act, art. 44 ust. 1 | "Do dnia wydania komunikatu, o którym mowa w art. 42 ust. 2, przez organ właściwy do spraw cyberbezpieczeństwa, o osiągnięciu przez właściwy CSIRT sektorowy zdolności operacyjnej, podmioty kluczowe lub podmioty ważne zgłaszają incydenty poważne zgodnie z art. 11–12b ustawy zmienianej w art. 1 w brzmieniu nadanym niniejszą ustawą do właściwego CSIRT MON, CSIRT NASK lub CSIRT GOV." | verified (poz. 252) |
| From the day after the notice is published, to the sectoral CSIRT | amending act, art. 44 ust. 2 | "Podmiot kluczowy lub podmiot ważny zgłaszają incydenty poważne zgodnie z art. 11–12b ustawy zmienianej w art. 1 w brzmieniu nadanym niniejszą ustawą do CSIRT sektorowego od dnia następującego po dniu opublikowania komunikatu o osiągnięciu przez właściwy CSIRT sektorowy zdolności operacyjnej." | verified (poz. 252) |
| Neither rule applies to a sector whose cybersecurity team was set up before 2025 | amending act, art. 44 ust. 3 | "Przepisów ust. 1 i 2 nie stosuje się w przypadku, gdy sektorowy zespół cyberbezpieczeństwa dla danego sektora został powołany przed 2025 r." | verified (poz. 252) |

### What the act says, read together

**Who supervises.** The authority the act gives the entity's sector (art. 41)
and, for public entities, the minister for informatization (art. 41a). The act
names that minister by department, « minister właściwy do spraw
informatyzacji », and gives it some sectors only (art. 41 pkt 8, 9b and 9j)
and the public entities. No ministry supervises every entity.

**Where incidents go.** To the competent sectoral CSIRT (art. 11 ust. 1 pkt 4
to 4c), through the system of art. 46 ust. 1 (art. 11 ust. 2). The amending
act adds a transition. Each authority sets up its sectoral CSIRT within
18 months of the act's entry into force, 3 April 2026, and announces in its
official journal when that CSIRT is operational (art. 42). Until then, serious
incidents go to the competent CSIRT MON, CSIRT NASK or CSIRT GOV (art. 44
ust. 1); from the day after, to the sectoral CSIRT (ust. 2); and neither rule
applies where a sector's team was set up before 2025 (ust. 3). Which CSIRTs are
competent for an entity, its entry in the register says (art. 7 ust. 2 pkt 21
and 22, section of 2026-11-05 above). The surfaces say « co do zasady », « as a
rule », because of ust. 3, and they name no sector whose notice has been
published.

**The final report.** A month from the 72-hour notification (pkt 4c), not from
detection. If handling has not ended by that deadline, the entity files a
progress report and then the final report a month from the end of handling
(art. 12b). The periodic report of pkt 4b is filed when the CSIRT asks for it
and starts no clock. An important entity that is a public entity files the
notification and none of the other four acts (art. 12c).

**The measures.** Art. 8 sets the information security management system.
Art. 8a lets the Council of Ministers set detailed requirements for it by
regulation, and the ELI record of the UKSC, read on 2026-11-14, lists eleven
implementing acts, none of them under art. 8a: the only one of 2026 is
resolution no. 92 of the Council of Ministers of 10 March 2026 on the
Cybersecurity Strategy (M.P. 2026 poz. 309). The providers of art. 8b ust. 1
apply, within that system, the risk-management measures of Implementing
Regulation (EU) 2024/2690. The thresholds of a serious incident are another
matter: art. 11 ust. 4 says the Council of Ministers « określi » (shall set)
them, and the former ones stay in force until it does, for twelve months at
most (art. 32 of the amending act).

**The fines.** Up to €10 million or 2 % of the revenue of the preceding
financial year, the higher of the two, for an essential entity (art. 73 ust. 3);
up to €7 million or 1.4 %, without those words, for an important entity
(ust. 4); up to PLN 100 million for either, in the cases of ust. 5. Art. 35 of
the amending act lets the fines of art. 73 ust. 1 to 4, 73a to 73c and 76b be
imposed for the first time two years after its entry into force; the fine of
ust. 5 is not in that list.

### What this corrects

1. **One authority for every entity.** The Polish pages, the diagnostic, the
   landing, the fiche (its acronym was « MC »), the English country page, the
   framework table of the marketing pages, the course and its quizzes, and the
   data (`pl.yaml`, `ksc.yaml`, `transposition-references.ts`) named the
   Minister Cyfryzacji as the competent authority of every entity, for
   registration and for supervision. They now name the authority of the
   entity's sector (art. 41 and 41a). The fiche's acronym reads « art. 41 i 41a
   UKSC », as the Dutch fiche's reads « art. 15 Cbw ».
2. **A regulation announced to detail the requirements**: « Szczegółowe
   wymagania doprecyzuje przyszłe rozporządzenie wykonawcze » and its variants,
   on three Polish pages, the landing, the fiche, the English page, the four
   course modules and `ksc.yaml`. Art. 8a is a power, and none is listed. The
   sentences that announced a regulation for the thresholds of a serious
   incident were right in substance; they now cite art. 11 ust. 4.
3. **« Whichever is higher » for an important entity**, on the fiche, and
   « Fines mirror the directive », on the English page.
4. **Every fine postponed two years**, on the fiche and the English page. The
   in-app card's legal basis now cites art. 73a beside art. 73 ust. 1 to 4, in
   its 22 languages.
5. **The national CSIRTs as recipients « only where no sectoral CSIRT has been
   established »**, in the PL data labels that the incident screens and the
   public MCP tool read (six languages), the tabletop facilitator, two Polish
   pages, the English page and the in-app KSC card (22 languages). Art. 44 ties
   the transition to the authority's notice, not to the CSIRT's existence, and
   leaves out the sectors whose team predates 2025. Thirteen sentences that
   already tied it to the notice now say « co do zasady, każdy w swoim
   zakresie » and cite art. 44, and so does the recipient's name that the
   public MCP tool and the fallback documents print.
6. **« nie do CSIRT NASK, CSIRT GOV ani CSIRT MON »** (not to CSIRT NASK, CSIRT
   GOV or CSIRT MON), in the KSC document prompt and in the incident PDF the
   entity files, and the same words in the hint under the report button of a
   Polish incident, in 22 languages. While art. 44 ust. 1 applies, these are
   the recipients.
7. **A second final-report clock started by the periodic report** (pkt 4b), in
   the document prompt, the PDF, the PL data labels (six languages) and the
   legal basis of the two conditional stages that the public MCP tool and the
   fallback documents print, « Art. 11 ust. 1 pkt 4b UKSC, and the second clock
   of the final report », given for both. Art. 12b starts the clock when
   handling has not ended by the deadline of pkt 4c, and the progress stage now
   cites it. The label of the periodic stage also let « the CSIRT or competent
   authority » ask for the report, the directive's words: pkt 4b gives the
   request to the CSIRT alone.
8. **The final report counted from detection**, on the in-app KSC card
   (22 languages): « Terminy biegną OD WYKRYCIA: wczesne ostrzeżenie 24 h,
   zgłoszenie 72 h, sprawozdanie końcowe 1 miesiąc ». The pages that listed
   « sprawozdanie końcowe w ciągu 1 miesiąca » after two « od wykrycia » now
   say the month runs from the notification.
9. **Nothing on art. 12c.** The PDF, on each act concerned, the document prompt,
   the Polish incident page, the fiche, the English page and course module 4
   now say it.
10. **« Ten etap nie występuje w art. 23 ust. 4 dyrektywy NIS 2 »**, in the
    PDF's periodic-report stage: a statement about the directive, unsourced,
    in a document that cites the Polish act. Removed.
11. **The course seed** described module 1 with « rola Ministra Cyfryzacji »,
    module 2 without an article, and module 4 with « do właściwego CSIRT (CSIRT
    NASK) ». The three descriptions now say what the slides say.
12. Em-dashes left the Polish strings touched here.

Six tests protected the faults: `country-poland-fiche.test.ts` pinned the
acronym « MC », and core-api's `document-fallback-national-recipients.test.ts`
pinned « MC may conduct supervisory activities » in the fallback documents;
`incident-uksc.test.ts` pinned « nie do CSIRT NASK, CSIRT GOV
ani CSIRT MON » and the periodic-report clock;
`native-prompt-csirt-routing.test.ts`,
`country-configs-incident-reporting.test.ts` and `pl-csirt-recipient.test.ts`
described the national CSIRTs as recipients only where no sectoral CSIRT
exists. They now describe and assert what the act says.

### The guard

`apps/web/test/pl-what-the-act-says.test.ts` reads, sentence by sentence, the
Polish pages, the Polish sentences of three multi-country files, the in-app
KSC strings and the Polish incident hint in their 22 languages, the course and
its seed, the KSC document prompt, the tabletop facilitator, the incident PDF,
the PL incident data with its conditional stages, and `ksc.yaml`. Each false claim above has a rule, and
each correction that must stay has a positive check (art. 44, 12b, 12c, the
module 2 articles). Twenty-five mutations, each a false sentence put back or
a citation taken out, are all caught, each by the rule written for it. The
first run exposed a gap: a false sentence appended after code merged with the
code before it, and a « sektor » anywhere in that code excused it. Source
files are now also cut at string literals and blank lines. A true sentence on
the thresholds regulation that cites art. 11 ust. 4 passes; the same sentence
without the article fails.

### Checked and left

- The title of course module 2, « Obowiązki organów zarządzających i
  kierownictwa ». The act's term is « kierownik podmiotu » (art. 2 pkt 8a),
  which the slides teach. Left as a title.
- `pl.yaml`, the entry on the register data (art. 7 ust. 2 pkt 20 to 22): it
  says what the act says.
- The in-app sanctions card reads « całkowitego rocznego przychodu » (total
  annual revenue), where art. 73 ust. 3 and 4 count the revenue of the
  financial year before the fine. The figures are right; the wording of the
  base is left for a pass on the card.

### Left open

- Which sectors had a sectoral cybersecurity team before 2025 (art. 44 ust. 3),
  and whether any authority has published its notice under art. 42 ust. 2: not
  checked. The surfaces say « co do zasady » and name no sector, and the
  document prompt tells the model not to assume a notice and to leave a
  visible placeholder when the recipient is unknown.
- Art. 12b ust. 1 gives the progress report no date of its own. The surfaces
  place it at the final report's deadline.
- incydent.cert.pl and the system of art. 46 ust. 1: art. 11 ust. 2 sends every
  act through that system, and the surfaces still name incydent.cert.pl as the
  portal. Settling it needs the minister's own publication on the system.
- The incident PDF has no report type of its own for the progress report
  (`UkscReportType`); it describes it under the final report's stage. A report
  type of its own is a feature, not a correction.
- The fallback documents now name « the sector authority (art. 41 UKSC) » where
  they named « MC », and one sentence opens with it in lower case. Naming the
  authority of the organisation's own sector, which `sectorCompetentAuthorities`
  already carries, is a change to the document generator, not made here.
- Art. 12c is stated, not modelled: whether the incident timers count an early
  warning and a final report for an important public entity was not checked
  here.
- The tabletop facilitator has no Polish notification model; its generic line
  tells the team to notify the authority « via » the CSIRT. Not corrected here.



## Defect: the Polish incident plans and policies said nothing to the users of the service, and named no channel for the reports: art. 9 ust. 1 and 4, art. 11 ust. 2 to 2b and art. 31 read in full (fixed 2026-11-22)

<!-- meta: theme=incident,documents; type=law-misread; date=2026-11-22; surfaces=prompt; guard=apps/ai-service/test/pl-prompts-tell-the-users-of-the-service.test.ts -->

- **Sources read:** Dz.U. 2026 poz. 252 in
  `docs/research/eur-lex/pl-uksc-nowelizacja-dzu-2026-252.txt` (md5
  `3a3f908c10e9ce506a0d8cf07e172366`, unchanged):
  - art. 9 as worded by art. 1 pkt 18, lines 870 to 887 (page 18);
  - art. 11 ust. 2 as worded by art. 1 pkt 19 lit. c, and ust. 2a and 2b
    as inserted by lit. d, lines 956 to 968 (page 20);
  - art. 12c as inserted by art. 1 pkt 21, lines 1039 to 1041 (page 21);
  - art. 13 ust. 2 as worded by art. 1 pkt 22, lines 1053 to 1055 (page 22);
  - art. 31 as worded by art. 1 pkt 33, lines 1454 to 1462 (page 30);
  - art. 46 ust. 4 as added by art. 1 pkt 53 lit. e, lines 2175 to 2177
    (page 45);
  - art. 34 ust. 3 of the amending act, lines 3875 to 3881 (page 80);
  - art. 44 ust. 1 of the amending act, lines 3962 to 3965 (page 81).
- **Why:** no Polish template (`apps/ai-service/src/lib/native-doc-prompts.ts`)
  named a duty towards the users of the service, or the channel of the
  reports to the CSIRT. In the Polish drafts generated through the production
  route on 2026-11-21 and 22 (Mistral Large 4), none of 20 incident response
  plans and 20 information security policies said a word to the users, none
  named the channel, and two plans left an e-mail address of the CSIRT open
  as that channel (« [DO UZUPEŁNIENIA: platforma zgłoszeniowa / adres e-mail
  CSIRT] »).

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| Every key and important entity gives the users of its service access to knowledge to understand cyber threats and protect themselves, in particular on its website | art. 9 ust. 1 pkt 2 | "2) zapewnia użytkownikowi usługi dostępu do wiedzy pozwalającej na zrozumienie cyberzagrożeń i stosowanie skutecznych sposobów zabezpieczania się przed tymi zagrożeniami w zakresie związanym ze świadczonymi usługami, w szczególności przez udostępnianie informacji na ten temat na swojej stronie internetowej;" | ✅ |
| A link on its website to the authority or to a CSIRT meets that duty | art. 9 ust. 4 | "4. Obowiązek, o którym mowa w ust. 1 pkt 2, może być zrealizowany przez zamieszczenie na stronie internetowej podmiotu hiperłącza do stron internetowych organu właściwego do spraw cyberbezpieczeństwa, CSIRT MON, CSIRT NASK, CSIRT GOV lub CSIRT sektorowego." | ✅ |
| It gives the users a way to report a cyber threat, an incident or a vulnerability | art. 9 ust. 1 pkt 3 | "3) zapewnia użytkownikowi usługi możliwość zgłoszenia cyberzagrożenia, incydentu lub podatności związanych ze świadczoną usługą;" | ✅ |
| Once entered in the register, it starts using the ICT system of art. 46 ust. 1 | art. 9 ust. 1 pkt 4 | "4) po uzyskaniu wpisu podmiotu do wykazu rozpoczyna korzystanie z systemu teleinformatycznego, o którym mowa w art. 46 ust. 1." | ✅ |
| The early warning, the notification and the periodic, final and progress reports go through that system | art. 11 ust. 2 | "2. Wczesne ostrzeżenie, o którym mowa w ust. 1 pkt 4, zgłoszenie, o którym mowa w ust. 1 pkt 4a, sprawozdanie okresowe, o którym mowa w ust. 1 pkt 4b, sprawozdanie końcowe, o którym mowa w ust. 1 pkt 4c, oraz sprawozdanie z postępu obsługi incydentu poważnego, o którym mowa w art. 12b ust. 1, są przekazywane za pomocą systemu teleinformatycznego, o którym mowa w art. 46 ust. 1." | ✅ |
| A serious cyber threat: the users it may affect are told of the preventive measures they can take, and of the threat itself unless that raises the risk | art. 11 ust. 2a | "2a. W przypadku zaistnienia poważnego cyberzagrożenia podmiot kluczowy lub podmiot ważny informuje użytkowników swoich usług, na których takie cyberzagrożenie może mieć wpływ, o możliwych środkach zapobiegawczych, które użytkownicy ci mogą podjąć. Podmiot kluczowy lub podmiot ważny informuje tych użytkowników o samym poważnym cyberzagrożeniu, jeżeli nie spowoduje to zwiększenia poziomu ryzyka dla bezpieczeństwa systemów informacyjnych." | ✅ |
| A serious incident: the users are told of it if it adversely affects the provision of the services | art. 11 ust. 2b | "2b. Podmiot kluczowy lub podmiot ważny informuje użytkowników swoich usług o incydencie poważnym, jeżeli ma on niekorzystny wpływ na świadczenie tych usług." | ✅ |
| An important entity that is a public entity is spared the early warning and the reports, not ust. 2a and 2b | art. 12c | "Art. 12c. Do podmiotu ważnego będącego podmiotem publicznym stosuje się przepisy art. 11 i art. 12, z wyjątkiem przepisów o przekazywaniu wczesnego ostrzeżenia, sprawozdania okresowego, sprawozdania z postępu obsługi incydentu i sprawozdania końcowego." | ✅ |
| Information an entity gives of its own accord goes through the same system, or by other available means of communication when it cannot go electronically | art. 13 ust. 2 | "2. Informacje, o których mowa w ust. 1, są przekazywane w postaci elektronicznej za pomocą systemu teleinformatycznego, o którym mowa w art. 46 ust. 1, a w przypadku braku możliwości przekazania w postaci elektronicznej przy użyciu innych dostępnych środków komunikacji." | ✅ |
| When the system cannot carry them, the reports of art. 11 and the information of art. 13 go the way CSIRT MON, CSIRT NASK, CSIRT GOV and the sectoral CSIRTs set | art. 31 ust. 1 | "1. CSIRT MON, CSIRT NASK, CSIRT GOV oraz CSIRT sektorowe określą sposób przekazywania informacji i zgłoszeń, o których mowa w art. 11 i art. 13, w przypadku braku możliwości przekazania ich za pomocą systemu teleinformatycznego, o którym mowa w art. 46 ust. 1." | ✅ |
| Those CSIRTs publish how the reports of art. 11, art. 13 and art. 30 ust. 1 are made, on the Public Information Bulletin page of the Minister of National Defence, NASK, the ABW or the competent authority | art. 31 ust. 3 | "3. Komunikat zawierający informacje o sposobie dokonywania zgłoszeń, o których mowa odpowiednio w art. 11, art. 13 i art. 30 ust. 1, CSIRT MON, CSIRT NASK, CSIRT GOV oraz CSIRT sektorowe publikują odpowiednio na stronie podmiotowej Biuletynu Informacji Publicznej Ministra Obrony Narodowej, Naukowej i Akademickiej Sieci Komputerowej – Państwowego Instytutu Badawczego, Agencji Bezpieczeństwa Wewnętrznego lub organu właściwego do spraw cyberbezpieczeństwa." | ✅ |
| Key and important entities use the system within 12 months of meeting the criteria | art. 46 ust. 4 | "4. Podmioty kluczowe lub podmioty ważne, korzystają z systemu teleinformatycznego w zakresie, o którym mowa w ust. 1, w terminie 12 miesięcy od dnia spełnienia przesłanek uznania za podmiot kluczowy lub podmiot ważny." | ✅ |
| For the entities that met the criteria on the day the amending act entered into force, the minister announces the schedule of their applications to the register and of their start on the system | art. 34 ust. 3 of the amending act | "3. Minister właściwy do spraw informatyzacji ogłasza w swoim dzienniku urzędowym komunikat określający harmonogram: 1) złożenia wniosków o wpis do wykazu podmiotów kluczowych i podmiotów ważnych przez podmioty kluczowe lub podmioty ważne, które w dniu wejścia w życie niniejszej ustawy spełniają przesłanki uznania ich za podmiot kluczowy albo podmiot ważny; 2) rozpoczęcia korzystania przez podmioty, o których mowa w pkt 1, z systemu teleinformatycznego, o którym mowa w art. 46 ust. 1 ustawy zmienianej w art. 1, w brzmieniu nadanym niniejszą ustawą." | ✅ |
| Until the sectoral CSIRT is announced operational, serious incidents go to CSIRT MON, NASK or GOV under arts. 11 to 12b, channel included | art. 44 ust. 1 of the amending act | "1. Do dnia wydania komunikatu, o którym mowa w art. 42 ust. 2, przez organ właściwy do spraw cyberbezpieczeństwa, o osiągnięciu przez właściwy CSIRT sektorowy zdolności operacyjnej, podmioty kluczowe lub podmioty ważne zgłaszają incydenty poważne zgodnie z art. 11–12b ustawy zmienianej w art. 1 w brzmieniu nadanym niniejszą ustawą do właściwego CSIRT MON, CSIRT NASK lub CSIRT GOV." | ✅ |

- **No time for the users.** Art. 11 ust. 2a and 2b set none, where art. 11
  ust. 1 pkt 4, 4a and 4c count the reports to the CSIRT in hours and in a
  month. A plan that sets one presents it as the entity's own decision.
- **A fallback, never in place of the system.** Art. 11 ust. 2 alone reads
  as « the system or nothing ». Art. 31 ust. 1 has the CSIRTs set the way a
  report goes when the system cannot carry it, and ust. 3 has them publish
  it. An entity starts using the system once entered in the register (art. 9
  ust. 1 pkt 4), within 12 months of meeting the criteria (art. 46 ust. 4),
  or on the minister's schedule for the entities that met them on the day
  the amending act entered into force (art. 34 ust. 3 of that act), so a
  report it makes before then goes the way of art. 31 ust. 1 too. An e-mail
  address is a defect when a plan gives it in place of the system, not when
  it is the way a CSIRT has set. The prompt gives no date for the start on
  the system: how the 12 months and the schedule combine is not read here.
- **What the prompts say now.** The incident response plan template gives
  art. 11 ust. 2, 2a and 2b, art. 9 ust. 1 pkt 3 and 4 and art. 31 ust. 1
  whole, in the act's words, and asks for them word for word with their
  conditions. It says that the act sets no time for the users' information,
  that art. 9 ust. 1 pkt 3 covers the reports of the users of the service,
  and that the way of art. 31 ust. 1 is the fallback, also before the entity
  uses the system, from the competent CSIRT's communique (ust. 3). Where the
  plan does not know that way or the users' channel, it writes a
  placeholder. The information security
  policy template gives art. 9 ust. 1 pkt 2 and 3 and ust. 4. Both texts are
  `PL_UKSC_IRP_USERS_AND_CHANNEL` and `PL_UKSC_ISP_USERS` in
  `native-doc-prompts.ts`, Polish only.
- **Art. 11 ust. 2 is given whole.** A first version listed the reports in
  other words before the quoted predicate (« są przekazywane za pomocą
  systemu teleinformatycznego, o którym mowa w art. 46 ust. 1 »): two plans
  of three printed that list inside the quotation marks, as « dosłowne
  brzmienie » of art. 11 ust. 2, which it is not.
- **Guard:** `apps/ai-service/test/pl-prompts-tell-the-users-of-the-service.test.ts`
  reads each quote in this file's archive, whole where the unit is quoted
  whole, under the number it is cited to, and checks that ust. 2a and 2b
  still name no time and that art. 31 ust. 3 still covers the reports of
  art. 11.

- **Measured** on 2026-11-22 through the generation route run in-process
  with the production model (Mistral Large 4), for an invented Polish
  manufacturer classified important. A quotation counts when it is found
  in the act character for character.

| Prompt | Documents | What they carried |
|---|---|---|
| Before | 20 plans, 20 policies | no duty to the users, no channel; 2 plans leave « adres e-mail CSIRT » open as the channel, in place of the system |
| The reports listed in other words before the quoted predicate of art. 11 ust. 2 | 3 plans, 3 policies | ust. 2a and 2b whole, conditions kept, in the 3 plans; no e-mail address in place of the system; 2 plans print the list inside the quotation marks as the « dosłowne brzmienie » of art. 11 ust. 2. Policies: pkt 3, ust. 4 and the website in the 3 |
| Art. 11 ust. 2 whole | 3 plans | 11 quotations of 11 found in the act; ust. 2, 2a and 2b whole in the 3; one plan cites art. 9 ust. 1 pkt 3 for the staff's own reports |
| Art. 9 ust. 1 pkt 3 said to cover the users' reports | 6 plans | 22 quotations of 22 found in the act; ust. 2, 2a, 2b and pkt 3 whole in the 6; no e-mail address in place of the system, and no fallback either; 4 set a time for the users, each as the entity's own decision after « Ustawa nie określa terminu »; none applies pkt 3 to the staff |
| Art. 31 ust. 1 whole, its way as the fallback « także zanim podmiot rozpocznie korzystanie z systemu » | 6 plans | the fallback, with its placeholder, in the 6, and no e-mail address in place of the system; art. 31 ust. 1 in its exact words in 3; 4 write « korzystanie z systemem », a wrong case; one gives the users' reports an address it made up |
| « zanim podmiot zacznie korzystać z systemu », and a placeholder for the users' channel (the text now) | 6 plans | 22 quotations of 22 found in the act; ust. 2a, 2b and pkt 3 whole in the 6; ust. 2 and art. 31 ust. 1 whole in 4, in accurate other words outside quotation marks in 2; the fallback with its placeholder in the 6; the users' channel placeholder in the 6; no address, no « z systemem »; one sets a time for the users, as the entity's own decision; none applies pkt 3 to the staff |

**Not done, on purpose.** Art. 13 (information an entity may pass to a CSIRT
of its own accord) is in no prompt. Other documents could carry these duties
too, the vulnerability management policy the users' reports of a
vulnerability (art. 9 ust. 1 pkt 3), the business continuity plan the
information of ust. 2b, and no prompt of another country has been checked
for the same omission. No prompt gives the date an entity starts on the
system: the minister's schedule of art. 34 ust. 3 of the amending act has
not been read.

## The native Polish course drew the two tiers by sector and called supervision « proaktywny » and « reaktywny »: art. 5 and art. 53 read in full (2026-11-16)

<!-- meta: theme=scoping,sanctions; type=law-misread,scope-error,overclaim,reference; date=2026-11-16; surfaces=marketing,test; guard=apps/web/test/training-follows-the-texts.test.ts -->

- **Why:** the reading of the native Italian course (italy.md) showed that the
  native courses kept the tiers slide the six-language Foundations 1 had lost.
  `marketing/training/foundations-ksc`, module 1, carried it in Polish.
- **Source read on 2026-11-16:** the official text of Dz.U. 2026 poz. 252,
  https://api.sejm.gov.pl/eli/acts/DU/2026/252/text.pdf (102 pages,
  `pdftotext -layout`), now on file as
  `docs/research/eur-lex/pl-uksc-nowelizacja-dzu-2026-252.txt`. Art. 5 and
  art. 53 were read in full, annexes 1 and 2 for the types used as examples.

Facts added to those of the sections above:

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| The inspections, audits and requests of ust. 2 apply to important entities too; what differs is the character of the supervision (ust. 3) | art. 53 ust. 17 | "Organ właściwy do spraw cyberbezpieczeństwa sprawując nadzór w stosunku do podmiotu ważnego stosuje przepisy ust. 2, 4, 5 pkt 1–5 i 7–8 oraz ust. 6–8 i 12–16." | ✅ |
| The measures of ust. 9 (suspension of a concession, of a permit or of the activity; ban on managerial functions for the head of the entity) are for key entities only, and not for public entities | art. 53 ust. 9 pkt 6, ust. 10, ust. 17 | "zakazać pełnienia w podmiocie kluczowym funkcji zarządczych przez kierownika podmiotu do czasu usunięcia uchybień lub zaprzestania naruszeń"; ust. 17 does not list ust. 9 | ✅ |
| An entity of annex 2 is important from the medium size upwards, whatever its size above it | art. 5 ust. 2 pkt 2 | "wskazana w załączniku nr 2 do ustawy, która spełnia wymogi dla średniego przedsiębiorcy [...] lub przewyższa te wymogi oraz która nie jest podmiotem kluczowym" | ✅ |
| Annex 1 lists two types under « Zarządzanie usługami ICT »: the managed service provider and the managed security service provider. Only the second is key from the small enterprise level | annex 1; art. 5 ust. 1 pkt 3 | "Dostawca usług zarządzanych" and "Dostawca usług zarządzanych w zakresie cyberbezpieczeństwa" | ✅ |

What the course said, and what it says now:

| The course said | The act | Now |
|---|---|---|
| « Nadzór \| bardziej proaktywny \| zasadniczo reaktywny (po incydencie lub przesłance) » | art. 53 ust. 3 | « prewencyjny i następczy » and « następczy, w szczególności w przypadku uzasadnionego podejrzenia naruszenia ustawy » |
| « Kto \| duże organizacje w sektorach o wysokiej krytyczności \| organizacje średniej wielkości oraz podmioty z pozostałych objętych sektorów » | art. 5 ust. 1 and 2 | A row « Kto (art. 5) » with the general rule of each annex and the cases of ust. 1 pkt 2 to 4 |
| « Przykłady \| energia, woda, transport, ochrona zdrowia, bankowość \| dostawcy usług zarządzanych, produkcja, usługi pocztowe, sektor spożywczy » | annexes 1 and 2 with art. 5 | A large and a medium-sized entity of the same type, a DNS provider of any size, a machinery manufacturer, a postal operator |
| « Większość MŚP trafia do **podmiotów ważnych** » | art. 5 ust. 2 | « Średni przedsiębiorca z załącznika nr 1 lub 2 jest **podmiotem ważnym**, chyba że zachodzi jeden z przypadków art. 5 ust. 1 » |

**Correction of a summary of this file.** The section « Registration,
supervision, sanctions, thresholds » says, under "Why this matters
commercially", that "A Polish MSP of 30 people is kluczowy". The row above it
is right and the summary is not: art. 5 ust. 1 pkt 3 names the « dostawca
usług zarządzanych w zakresie cyberbezpieczeństwa ». A managed service
provider that is not a security provider follows the general rule of annex 1:
key above the medium size, important at medium size, outside below it. The
sentence is corrected in place.



## Defect: the scoping engine could not apply art. 5 ust. 1 pkt 3, and the transposition reference misstated it (fixed 2026-11-16)

<!-- meta: theme=scoping,statute; type=scope-error,law-misread,surface-inconsistency; date=2026-11-16; surfaces=data,prompt,doc-gen,mcp,test; guard=packages/regulatory-data/test/poland-managed-security-provider.test.ts -->

The previous section corrected the course and this file's summary. The same
point was wrong in the product itself, in two opposite ways.

- **The engine could not apply the rule.** `determineScopingResult`
  (`packages/regulatory-data/src/scoping.ts`) size-tested every provider of the
  ICT service management sector, because the questionnaire did not ask whether
  it provides security services. Run on main on 2026-11-16: a Polish provider
  of that sector with 30 staff came out `out_of_scope`, one with 120 staff
  `important`. Art. 5 ust. 1 pkt 3 makes a security provider a podmiot kluczowy
  in both cases. The AI scoping prompt carried the directive's reading (its
  rule R3) with no Polish sentence, and the MCP `scope_check` tool had no input
  for it.
- **The transposition reference said the opposite.**
  `country-configs/transposition-references.ts` said, in six languages, "A
  30-person Polish MSP is therefore an essential entity". That holds for the
  « dostawca usług zarządzanych w zakresie cyberbezpieczeństwa » only. The act
  defines the « dostawca usług zarządzanych » apart, and that one follows the
  general rule of annex 1.
- **Two texts hid art. 53 ust. 17.** The same reference listed the
  inspections, the audit ordered by decision and the CSIRT assessment for
  essential entities only, and the Polish legal frame of generated documents
  (`doc-corpus/legal-frames.ts`) gave an important entity one sentence on ex
  post supervision. Ust. 17 applies ust. 2 to important entities too (previous
  section).

Read for this change, beside the act (previous section):

| Fact | Provision | Verbatim | Status |
|---|---|---|---|
| The SME category, to which art. 5 ust. 1 pkt 1 to 3 all point | Regulation (EU) No 651/2014, Annex I, Article 2(1) | "The category of micro, small and medium-sized enterprises (‘SMEs’) is made up of enterprises which employ fewer than 250 persons and which have an annual turnover not exceeding EUR 50 million, and/or an annual balance sheet total not exceeding EUR 43 million." | ✅ |
| The small enterprise | Annex I, Article 2(2) | "Within the SME category, a small enterprise is defined as an enterprise which employs fewer than 50 persons and whose annual turnover and/or annual balance sheet total does not exceed EUR 10 million." | ✅ |
| The micro-enterprise | Annex I, Article 2(3) | "Within the SME category, a micro-enterprise is defined as an enterprise which employs fewer than 10 persons and whose annual turnover and/or annual balance sheet total does not exceed EUR 2 million." Polish version: « W kategorii MŚP mikroprzedsiębiorstwo definiuje się jako przedsiębiorstwo, które zatrudnia mniej niż 10 pracowników i którego roczny obrót lub roczna suma bilansowa nie przekracza 2 milionów EUR. » | ✅ |
| The security provider, as the act defines it | art. 2 of the act (definitions) | "która świadczy usługi polegające na realizacji lub wsparciu dla realizacji działań związanych z zarządzaniem ryzykiem w cyberbezpieczeństwie, w tym obsługę incydentów, testów bezpieczeństwa, audytów systemów informacyjnych, doradztwo" | ✅ |
| An ad hoc inspection, not an unannounced one | art. 53 ust. 2 pkt 1; art. 59c ust. 2 to 4 | "prowadzić kontrole, w tym doraźne, w siedzibie podmiotu, miejscu wykonywania działalności gospodarczej lub zdalnie"; "Kontrola doraźna [...] może być zarządzona w szczególności w razie potrzeby" (ust. 2); "prowadzi się zgodnie z przepisami dotyczącymi kontroli na zasadach ogólnych" (ust. 3); "może być prowadzona także wtedy, gdy nie było możliwości wcześniejszego powiadomienia podmiotu kontrolowanego o terminie przeprowadzenia kontroli" (ust. 4) | ✅ |
| The measures reserved to key entities: their condition and their end | art. 53 ust. 9 and 10 | "w przypadku gdy podmiot kluczowy nie zastosował się do nakazu, o którym mowa w ust. 5 pkt 1, lub postanowień decyzji, o której mowa w ust. 5 pkt 2–8, może: 1) wstrzymać udzieloną temu podmiotowi koncesję albo ograniczyć jej zakres do czasu usunięcia uchybień lub zaprzestania naruszeń [...] 6) zakazać pełnienia w podmiocie kluczowym funkcji zarządczych przez kierownika podmiotu do czasu usunięcia uchybień lub zaprzestania naruszeń"; "Środków, o których mowa w ust. 9, nie stosuje się do podmiotów publicznych." | ✅ |

- **Source read on 2026-11-16:** Regulation (EU) No 651/2014 in its English
  and Polish versions, from the Publications Office
  (`https://publications.europa.eu/resource/celex/32014R0651`, `Accept-Language`
  `eng` and `pol`). Not stored in this repository.

**Small or above, so not a micro-enterprise: a reading, not the text.** Art. 5
ust. 1 pkt 3 says "co najmniej spełnia wymogi dla małego albo średniego
przedsiębiorcy określone w art. 2 ust. 1 załącznika I". Article 2(1) is the
paragraph on the whole SME category; the small enterprise is Article 2(2) and
the micro-enterprise Article 2(3). Points 1 and 2 of the same paragraph cite
Article 2(1) too and set their threshold by the word (« średniego »), so the
act uses "art. 2 ust. 1" as its pointer to the annex's definitions. Read on
paragraph 1 alone, pkt 3 would let a micro-enterprise in and empty the words
« małego albo ». Where the act means micro-enterprises too it writes them out:
"będący mikro-, małym lub średnim przedsiębiorcą" (art. 5 ust. 2 pkt 3). So
the engine starts the class at the small enterprise: 10 persons or more, or a
turnover and a balance sheet total both above EUR 2 million. No reading by a
Polish authority was found or looked for.

**Three points corrected when this change was reviewed, before it shipped.**

- **« Doraźne » is ad hoc, not unannounced.** The reference had said
  "unannounced on-site or remote inspections" since July, as two lines of this
  file did. Art. 59c has an ad hoc inspection ordered when the case or its
  urgency calls for it, "in particular when needed" to check a report, a
  remedy or the execution of a decision (ust. 1 and 2), and run under the
  general rules on inspections (ust. 3). It may go without prior notice only
  where notifying was not possible, and the report must say why (ust. 4). The
  six sentences now say "ad hoc ones included" (« y compris ponctuels »,
  « anche straordinarie », „auch anlassbezogene“, « incluindo as pontuais »).
- **The definition is of whoever provides services.** A first draft said
  "whoever carries out or supports activities related to cybersecurity risk
  management", which would take in an organisation's own security team. The
  act says « która świadczy usługi polegające na realizacji lub wsparciu dla
  realizacji działań ».
- **Ust. 9 has a condition and an end.** The suspensions and the ban on
  managerial functions are open where a key entity has not complied with an
  order or a decision, and last until the breach is remedied. The sentence
  gave them with neither.

The French and German sentences take the names of the directive's own
language versions (`docs/research/eur-lex/nis2-fr.txt`, `nis2-de.txt`):
« fournisseur de services de sécurité gérés », « fournisseur de services
gérés », « responsabilités dirigeantes », „Leitungsaufgaben“.

What the product does now:

- The questionnaire asks Polish organisations whether they provide managed
  security services (`is_managed_security_service_provider`, `countries:
  ["PL"]`), with the act's own list in the help text. A yes brings the ICT
  service management sector in, whatever the primary sector.
- The engine classes a Polish security provider that is at least a small
  enterprise as essential, on art. 5 ust. 1 pkt 3. A micro-enterprise is told
  that the point starts at the small enterprise, and the general rule decides.
  A provider that answers no follows the general rule, as before.
- The AI scoping prompt states the rule in its Polish sentence, and
  `apps/ai-service/test/auto-scoping-national-rules.test.ts` holds it to the
  engine. The MCP tool takes `managed_security_service_provider`.
- The transposition reference names the security provider, gives the other
  provider's rule, and says which powers of art. 53 reach both classes (ust. 2
  with ust. 17) and which are for essential entities only (ust. 9).
- The legal frame of a Polish important entity adds the sentence on ust. 2 and
  ust. 17. Documents generated before this change keep the text they were
  delivered with.

What is left:

- ~~The public Polish diagnostic still offers one option for both providers
  (`apps/web/src/components/diagnostic/pl-config.ts`); it follows in a change
  of the web lane.~~ **Closed on 2026-11-16:** the widget asks the ICT
  service management sector « Czy świadczycie usługi zarządzane w zakresie
  cyberbezpieczeństwa? », with the definition of art. 2 pkt 4j in its help,
  and applies art. 5 ust. 1 pkt 3 as the engine does: key from the small
  enterprise, the general size rule for a micro-enterprise. The two are run
  on the same figures, on each side of every threshold, in
  `apps/web/test/pl-diagnostic.test.ts`. The two Polish pages that answer
  the question name the exception: `/pl/podmioty-kluczowe-wazne` where it
  says small enterprises are usually not covered, and
  `/pl/msp-cyberbezpieczenstwo-polska` where it said that a medium or larger
  provider is covered. The verdict also names art. 8g, the information a key
  provider of incident handling makes available on its website.
- ~~The questionnaire's questions are sent in English to every interface
  language (`GET /api/scoping/questions`, rendered as sent by
  `apps/web/src/app/(dashboard)/scoping/page.tsx`). Not specific to this
  question.~~ **Closed on 2026-11-16:** the wizard words each question from
  the interface dictionary, in its 22 languages
  (`apps/web/src/lib/scoping-question-copy.ts`). The Polish wording of this
  question uses the act's term, the other languages the term of Article 6(40)
  of the directive in their own version.
- ~~Romania's medium MSSP (OUG Art. 5(4), romania.md) can now be asked for with
  the same question. Its size test is left open, so it is not applied here.~~
  Applied the same day with the same question, the gap of its size test read
  as medium and flagged for every organisation in it (romania.md, last
  section).
- Art. 5 ust. 1 pkt 4 lit. j) makes the provider of domain name registration
  services key whatever its size. The questionnaire does not ask about it.



## Defect: the fiche, the entities page, the diagnostic and the English page tied the supervision of important entities to an incident (fixed 2026-11-17)

<!-- meta: theme=sanctions; type=law-misread,surface-inconsistency; date=2026-11-17; surfaces=marketing; guard=apps/web/test/supervision-follows-the-act-pl-be.test.ts -->

- **Why:** the native course stopped saying « Nadzór zasadniczo reaktywny (po
  incydencie lub przesłance) » on 2026-11-16 (section « The native Polish
  course drew the two tiers by sector … » above). The fiche kept the same
  words, and the entities page and the diagnostic said « kontrola następuje
  po incydencie albo po sygnale o naruszeniu obowiązków ».
- **Source:** no new reading. Art. 53 ust. 3 and ust. 17 of the text on file,
  `docs/research/eur-lex/pl-uksc-nowelizacja-dzu-2026-252.txt`, already quoted
  in the sections above; the guard reads that file.

| Fact | Article | Verbatim | Status |
|---|---|---|---|
| Key entities: supervision both preventive and subsequent. Important entities: subsequent, in particular on a justified suspicion of a possible breach | art. 53 ust. 3 | "1) prewencyjnym i następczym nad podmiotami kluczowymi; 2) następczym nad podmiotami ważnymi, w szczególności w przypadku uzasadnionego podejrzenia, że zachodzi możliwość naruszenia przepisów ustawy." | ✅ |
| The measures of ust. 2 (inspections, ad hoc ones included; an audit imposed by decision; an assessment by a CSIRT; a request for evidence) apply to important entities too | art. 53 ust. 17 | "Organ właściwy do spraw cyberbezpieczeństwa sprawując nadzór w stosunku do podmiotu ważnego stosuje przepisy ust. 2, 4, 5 pkt 1–5 i 7–8 oraz ust. 6–8 i 12–16." | ✅ |
| A serious incident is one ground, next to a breach of the act, for an audit imposed by decision; through ust. 17 this holds for important entities too | art. 53 ust. 2 pkt 2 | "2) w drodze decyzji nałożyć na podmiot obowiązek przeprowadzania audytu, o którym mowa w art. 15 ust. 1b, w szczególności w sytuacji wystąpienia poważnego incydentu lub naruszenia przepisów ustawy;" | ✅ |

What it corrects:

| Surface | Said | Now |
|---|---|---|
| Fiche (`apps/web/src/lib/countries/poland.ts`), both classes and the paragraph on high-criticality sectors | « Nadzór bardziej proaktywny », « Nadzór zasadniczo reaktywny (po incydencie lub przesłance) », « z bardziej proaktywnym nadzorem » | art. 53 ust. 3 pkt 1 and pkt 2, in their words |
| `/pl/podmioty-kluczowe-wazne`: class cards, section « Różnica w nadzorze », both answers in the structured data and the visible copy | « Nadzór proaktywny (ex ante) », « Nadzór reaktywny (ex post): kontrola następuje po incydencie albo po sygnale o naruszeniu obowiązków » | art. 53 ust. 3; ust. 2 with ust. 17 |
| Diagnostic results (`apps/web/src/components/diagnostic/pl-config.ts`), five results and three reasonings | « nadzór proaktywny (ex ante) », « nadzór ex ante », « nadzór jest reaktywny (ex post): kontrola następuje po incydencie lub sygnale o naruszeniu obowiązków », « przy lżejszym reżimie nadzoru: kontrola jest następstwem incydentu » | the same |
| English page on Poland (`apps/web/src/lib/countries-seo.ts`) | « more proactive supervision », « faces reactive supervision triggered by incidents » | « preventive and ex post supervision (art. 53 ust. 3 pkt 1) », « supervised ex post, in particular where there is a justified suspicion that the act may be breached (art. 53 ust. 3 pkt 2) » |

The act's "w szczególności" matters: the suspicion is the main case of
subsequent supervision, not its only one. "Proaktywny" and "reaktywny" appear
nowhere in the act. Art. 53 does name incidents, never as what opens the
supervision of an important entity: a serious incident is one ground, next to
a breach of the act, for an audit imposed by decision (ust. 2 pkt 2), a
measure ust. 17 extends to important entities. The removed sentences made an
incident what triggers an inspection; the act names a justified suspicion of
a breach (ust. 3 pkt 2).

## Defect: six KSC headings and eight prompt quotations did not carry the words of art. 8 ust. 1 (fixed 2026-11-20)

<!-- meta: theme=framework,documents; type=law-misread; date=2026-11-20; surfaces=data,prompt; guard=packages/regulatory-data/test/native-headings-follow-their-texts.test.ts,apps/ai-service/test/pl-prompts-quote-the-act.test.ts -->

- **Source read on 2026-11-20:** art. 8 ust. 1 as Dz.U. 2026 poz. 252 (art. 1
  pkt 16) words it, in the text on file,
  `docs/research/eur-lex/pl-uksc-nowelizacja-dzu-2026-252.txt` (provenance in
  the sections above).
- **Where it lived:** the KSC tree (`frameworks/ksc.yaml`), whose headings and
  reminders the assessment page prints, and the KSC document prompts
  (`apps/ai-service/src/lib/native-doc-prompts.ts`), which give each
  provision's words in parentheses and call them "the verbatim statutory
  catalogue".

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Immediate action on a vulnerability includes restricting incoming traffic, with no condition | art. 8 ust. 1 pkt 5 lit. d | "niezwłoczne podejmowanie działań po dostrzeżeniu podatności lub cyberzagrożeń, w tym również czasowe ograniczenie ruchu sieciowego przychodzącego do infrastruktury podmiotu kluczowego lub podmiotu ważnego" | verified |
| Cryptography | art. 8 ust. 1 pkt 2 lit. k | "polityki i procedury stosowania kryptografii, w tym w stosownych przypadkach szyfrowania" | verified |
| Secure communication, in two settings | art. 8 ust. 1 pkt 2 lit. l | "stosowanie bezpiecznych środków komunikacji elektronicznej w ramach krajowego systemu cyberbezpieczeństwa oraz wewnątrz podmiotu, uwzględniających uwierzytelnianie wieloskładnikowe w stosownych przypadkach" | verified |
| Recovery plans, for an event that caused losses beyond the entity's own means | art. 8 ust. 1 pkt 2 lit. f | "planów awaryjnych oraz planów odtworzenia działalności umożliwiających odtworzenie systemu informacyjnego po zdarzeniu, które spowodowało straty przekraczające zdolności podmiotu do odbudowy za pomocą własnych środków" | verified |

**What was wrong.**

- The heading of lit. d read « w tym — w razie potrzeby — czasowe ograniczenie
  ruchu sieciowego przychodzącego ». « W razie potrzeby » (where necessary) is
  a condition the act does not write; it writes « w tym również ».
- Four other headings (pkt 1, pkt 2, lit. f, lit. k) joined their words with
  long dashes the act does not have; three of them also put the act's words in
  another form.
- The heading of lit. l left out « w ramach krajowego systemu
  cyberbezpieczeństwa oraz wewnątrz podmiotu », the two settings in which the
  act requires secure communication.
- Eight prompt quotations were not the act's words: lit. k with the same two
  dashes; lit. l without « w ramach krajowego systemu cyberbezpieczeństwa oraz
  wewnątrz podmiotu »; the two quotations of lit. f reworded (« po zdarzeniu
  przekraczającym zdolności odbudowy własnymi środkami »); pkt 1, pkt 5 and
  lit. i (twice) in another case or shortened.
- Three reminders (pkt 1, pkt 2, lit. e) joined clauses with a long dash, pkt
  2's where the act writes a comma (« skutki społeczne i gospodarcze, w
  szczególności »).

**What changed.** Each heading carries the act's words, those of pkt 1 and
pkt 2 after a colon. Each prompt quotation is the act's text, and leaves words
out only where it says so with « […] ». The reminders take the act's comma, and
the elliptical dash of lit. e's becomes the Polish en dash.

**Guard.** `packages/regulatory-data/test/native-headings-follow-their-texts.test.ts`
reads art. 8 ust. 1 from the text on file and checks that the six headings
carry its words, that neither the act nor the heading of lit. d says « w razie
potrzeby », and that no title, section or reminder of the tree holds a long
dash. `apps/ai-service/test/pl-prompts-quote-the-act.test.ts` reads every
runtime string of the KSC configuration and finds each quotation of art. 8
ust. 1 in the act, run by run between the « […] ».

## Defect: the Polish prompts named no role of the UKSC, and drafts gave the manager's decisions to art. 8 ust. 1: arts. 8c to 8f, 9 and 73a ust. 1 pkt 6 read in full (fixed 2026-11-22)

<!-- meta: theme=governance,documents; type=wrong-citation; date=2026-11-22; surfaces=prompt; guard=apps/ai-service/test/pl-prompts-name-the-uksc-roles.test.ts -->

- **Sources read:**
  - Dz.U. 2026 poz. 252 in
    `docs/research/eur-lex/pl-uksc-nowelizacja-dzu-2026-252.txt` (md5
    `3a3f908c10e9ce506a0d8cf07e172366`, unchanged):
    - art. 2 pkt 8a as inserted by art. 1 pkt 4 lit. f, lines 134 to 139
      (page 3);
    - art. 7 ust. 2 pkt 11 as worded by art. 1 pkt 13, line 388 (page 8);
    - arts. 8c to 8f as inserted by art. 1 pkt 17, lines 769 to 799 (page 16);
    - art. 9 as worded by art. 1 pkt 18, lines 870 to 887 (page 18);
    - art. 73a ust. 1 pkt 6 as inserted by art. 1 pkt 83, lines 3344 to 3347
      (page 69).

    Line numbers from `grep -n`.
  - Regulation (EU) No 651/2014, Annex I, art. 2, in its Polish version
    (CELEX 32014R0651, read on EUR-Lex on 2026-11-16), in
    `docs/research/eur-lex/sme-definition-pl.txt`: the definition to which
    art. 9 ust. 2 refers.
  - The bill's explanatory memorandum, Sejm print 1955 (10th term, government
    bill of 2025-11-07), the attachment `1955-uzasadnienie.docx` of
    https://api.sejm.gov.pl/sejm/term10/prints/1955 (sha256
    `4de730a31c445060c37e22b94ea28c7db94c942b2a625db4af8ca3f96631ed23`),
    retrieved 2026-11-22; its text extracted paragraph by paragraph, the
    passage on art. 9 is paragraph 414 of 1936. The act's Sejm record
    (https://api.sejm.gov.pl/eli/acts/DU/2026/252) links this print.
  - Already on file: the section « Management training: art. 8e UKSC »
    (2026-10-29) holds art. 2 pkt 8a, art. 8c ust. 1, art. 8d pkt 4, art. 8e
    and art. 8i ust. 2, read in the signed PDF; « Sanctions: art. 73 and
    73a » holds art. 73a ust. 1 pkt 1 to 5 and ust. 2 to 5.
- **Defect:** no Polish prompt named the manager with an article, nor the
  contact persons at all, and the Polish frame anchors every requirement in
  art. 8 ust. 1. The three Polish drafts of the Mistral campaign of
  2026-11-21 gave the manager's decisions or approval « zgodnie z art. 8
  ust. 1 » (one of them « art. 8 ust. 1 pkt 2 lit. a »); the act puts them
  in art. 8d pkt 1. None of the three named the contact persons of art. 9.

| Fact | Article (page) | Official text |
|---|---|---|
| The manager: the head of the unit under the Accounting Act, and for a unit of the public finance sector the head that the Public Finance Act names | art. 2 pkt 8a (p. 3) | "kierownik podmiotu kluczowego lub podmiotu ważnego – kierownik jednostki w rozumieniu art. 3 ust. 1 pkt 6 ustawy z dnia 29 września 1994 r. o rachunkowości […] kierujący podmiotem kluczowym lub podmiotem ważnym, a w przypadku podmiotu kluczowego lub podmiotu ważnego będącego jednostką sektora finansów publicznych – kierownik jednostki sektora finansów publicznych, o którym mowa w art. 53 ust. 1 ustawy z dnia 27 sierpnia 2009 r. o finansach publicznych […]" |
| The manager answers for the duties even when some or all of them are entrusted to another person | art. 8c ust. 3 (p. 16) | "Kierownik podmiotu kluczowego lub podmiotu ważnego ponosi odpowiedzialność także wtedy, gdy niektóre z obowiązków albo wszystkie obowiązki zostały powierzone innej osobie za jej zgodą." |
| A collective body with no one indicated: all its members answer | art. 8c ust. 2 (p. 16) | "W przypadku gdy kierownikiem podmiotu kluczowego lub podmiotu ważnego jest organ wieloosobowy i nie została wskazana osoba odpowiedzialna, odpowiedzialność ponoszą wszyscy członkowie tego organu." |
| The manager's decisions on the information security management system, and the other four duties | art. 8d pkt 1 to 5 (p. 16) | "1) podejmuje decyzje w zakresie przygotowania, wdrażania, stosowania, przeglądu i nadzoru systemu zarządzania bezpieczeństwem informacji w podmiocie; 2) planuje adekwatne środki finansowe na realizację obowiązków z zakresu cyberbezpieczeństwa; 3) przydziela zadania z zakresu cyberbezpieczeństwa w tym podmiocie i nadzoruje ich wykonanie; 4) zapewnia, że personel podmiotu jest świadomy obowiązków z zakresu cyberbezpieczeństwa i zna wewnętrzne regulacje podmiotu w tym zakresie; 5) zapewnia zgodność działania tego podmiotu z przepisami prawa oraz z wewnętrznymi regulacjami podmiotu." |
| Criminal-record information before the tasks of art. 8 or art. 11; the manager admits the person once it is received | art. 8f ust. 1 (p. 16) | "Przed rozpoczęciem realizacji zadań, o których mowa w art. 8 lub art. 11, osoba, która ma te zadania realizować, przedstawia podmiotowi kluczowemu lub podmiotowi ważnemu informację o osobie z Krajowego Rejestru Karnego stwierdzającą niekaralność za przestępstwa przeciwko ochronie informacji. Kierownik podmiotu kluczowego lub podmiotu ważnego dopuszcza osobę do realizacji zadań, o których mowa w art. 8 lub art. 11, po otrzymaniu informacji, o której mowa w zdaniu pierwszym." |
| The information is asked again on a reasonable suspicion of a conviction | art. 8f ust. 2 (p. 16) | "Podmiot kluczowy lub podmiot ważny wzywa osobę realizującą zadania, o których mowa w art. 8 lub art. 11, do ponownego przedstawienia informacji o osobie z Krajowego Rejestru Karnego, jeżeli poweźmie uzasadnione podejrzenie, że osoba ta została skazana za przestępstwo przeciwko ochronie informacji." |
| At least two contact persons | art. 9 ust. 1 pkt 1 (p. 18) | "Podmiot kluczowy lub podmiot ważny: 1) wyznacza co najmniej dwie osoby odpowiedzialne za utrzymywanie kontaktów z podmiotami krajowego systemu cyberbezpieczeństwa;" |
| A micro or small entrepreneur: at least one, for contacts with other key or important entities | art. 9 ust. 2 (p. 18) | "Podmiot kluczowy lub podmiot ważny będący mikro- lub małym przedsiębiorcą, o którym mowa w art. 2 ust. 1 załącznika I do rozporządzenia 651/2014/UE, wyznacza co najmniej jedną osobę odpowiedzialną za utrzymywanie kontaktów z innymi podmiotami kluczowymi lub podmiotami ważnymi." |
| The definition art. 9 ust. 2 refers to: the whole SME category | Reg. 651/2014, Annex I, art. 2 ust. 1 (`sme-definition-pl.txt`) | "Do kategorii mikroprzedsiębiorstw oraz małych i średnich przedsiębiorstw („MŚP”) należą przedsiębiorstwa, które zatrudniają mniej niż 250 pracowników i których roczny obrót nie przekracza 50 milionów EUR, lub roczna suma bilansowa nie przekracza 43 milionów EUR." |
| A small enterprise, whose ceilings the block uses | Reg. 651/2014, Annex I, art. 2 ust. 2 | "W kategorii MŚP małe przedsiębiorstwo definiuje się jako przedsiębiorstwo, które zatrudnia mniej niż 50 pracowników i którego roczny obrót lub roczna suma bilansowa nie przekracza 10 milionów EUR." |
| A micro enterprise | Reg. 651/2014, Annex I, art. 2 ust. 3 | "W kategorii MŚP mikroprzedsiębiorstwo definiuje się jako przedsiębiorstwo, które zatrudnia mniej niż 10 pracowników i którego roczny obrót lub roczna suma bilansowa nie przekracza 2 milionów EUR." |
| An important entity that is a public entity: at least one, in the same words | art. 9 ust. 3 (p. 18) | "Podmiot ważny będący podmiotem publicznym wyznacza co najmniej jedną osobę odpowiedzialną za utrzymywanie kontaktów z innymi podmiotami kluczowymi lub podmiotami ważnymi." |
| The two numbers are alternatives: two, « albo » one for a micro or small entrepreneur | art. 73a ust. 1 pkt 6 (p. 69) | "Karze pieniężnej może podlegać kierownik podmiotu kluczowego lub podmiotu ważnego, który: […] 6) nie wyznaczył co najmniej dwóch osób do kontaktu z podmiotami kluczowymi lub podmiotami ważnymi, albo w przypadku kierowania mikro- lub małym przedsiębiorcą, o którym mowa w art. 2 ust. 1 załącznika I do rozporządzenia 651/2014/UE, co najmniej jednej osoby do kontaktu z podmiotami krajowego systemu cyberbezpieczeństwa," |
| The register holds the contact persons' data | art. 7 ust. 2 pkt 11 (p. 8) | "dane osób do kontaktu z podmiotami z krajowego systemu cyberbezpieczeństwa zawierające: imię i nazwisko, numer telefonu służbowego oraz adres służbowej poczty elektronicznej" |
| Why two, and why one for a micro or small entrepreneur | Sejm print 1955, explanatory memorandum, paragraph 414 | "Podmioty kluczowe i podmioty ważne muszą również wyznaczyć dwie osoby do kontaktów z innymi podmiotami krajowego systemu cyberbezpieczeństwa. To rozwiązanie wynika z dotychczasowych doświadczeń w ramach krajowego systemu cyberbezpieczeństwa. Dotychczasowy obowiązek wyznaczenia jednej osoby do kontaktu sprawiał, że w przypadku gdy osoba ta przebywała na zwolnieniu lekarskim lub z innych powodów była nieobecna w pracy, zespoły CSIRT miały trudności ze skontaktowaniem się z podmiotami, w których wystąpił incydent. Dwie osoby mają zagwarantować, że zawsze będzie można nawiązać kontakt. Podmiot będący mikroprzedsiębiorcą lub małym przedsiębiorcą wyznaczy jedną osobę, ponieważ obowiązek wyznaczenia dwóch osób mógłby być zbyt dużym obciążeniem." |

**The act names the contacts in three ways.** Art. 9 ust. 1 pkt 1 and art. 7
ust. 2 pkt 11 speak of contacts with the entities of the national
cybersecurity system. Art. 9 ust. 2 and 3 speak of contacts with other key or
important entities. Art. 73a ust. 1 pkt 6 gives the two persons the second
wording and the one person the first. The number is consistent across the
three provisions: two, or one for a micro or small entrepreneur, never one
more. Art. 73a ust. 1 pkt 6 joins the two with « albo », and the memorandum
gives the one person « ponieważ obowiązek wyznaczenia dwóch osób mógłby być
zbyt dużym obciążeniem ». The rule quotes each paragraph of art. 9 in its own
words and states the number; it does not choose between the wordings of the
contacts.

**What the prompts now say.** `PL_UKSC_ROLES_RULE`, in
`apps/ai-service/src/lib/native-doc-prompts.ts`, is one of the Polish output
rules, so every Polish document receives it, and so does the Polish
remediation methodology, which embeds the output rules. It names two roles,
each with one definition and its own articles:
- the manager, defined by both limbs of art. 2 pkt 8a: the head of the unit
  under the Accounting Act and, for a unit of the public finance sector, the
  head that art. 53 ust. 1 of the Public Finance Act names. The prompt does
  not say whether an organisation is such a unit, so it gets both. Then
  art. 8c ust. 1 to 3, the five duties of art. 8d, the yearly training of
  art. 8e for the manager and for the person entrusted with the manager's
  duties, and the criminal-record information of art. 8f; five passages are
  quoted;
- the contact persons of art. 9: at least two (ust. 1 pkt 1), or at least
  one for a micro or small entrepreneur (ust. 2), each paragraph quoted. The
  one person replaces the two and is not one more. The document gives only
  the paragraph that the organisation's size selects.

Which paragraph that is, the code decides, not the model.
`apps/ai-service/src/lib/ksc-contact-persons.ts` computes it from the
headcount and turnover with the scoping's own classifier
(`classifyEnterpriseSize`), and the prompt builder adds the result to every
document generated under the Polish framework:
- 50 persons or more: ust. 1 pkt 1, two persons;
- fewer than 50 and a turnover of at most EUR 10 million: ust. 2, one person;
- fewer than 50 and a turnover above EUR 10 million: ust. 1 pkt 1. The
  balance sheet is never sent, and the classifier counts a missing one as
  above every ceiling, which can only overstate the size;
- fewer than 50 and no turnover (production sends a missing turnover as 0):
  both paragraphs, with their condition.

The block places the size status in art. 9 ust. 2, the paragraph that
refers to the definition of a micro or small entrepreneur, and says that
status rests on the data it was given (« według tych danych »). Two prompts
carry the rule without the block: the remediation methodology
(`apps/ai-service/src/lib/remediation-prompt.ts`) and the section prompt
(`buildSectionPrompt`), whose route, `POST /api/generate/section`, has no
caller; core-api calls `/api/generate/document` and
`/api/generate/bia-parameters` only. The rule therefore says what a prompt
without the block gives: both paragraphs, with their condition.

**The ceilings are those of a small enterprise, not of the SME category.**
Art. 9 ust. 2, like art. 73a ust. 1 pkt 6, refers to « art. 2 ust. 1
załącznika I do rozporządzenia 651/2014/UE ». That paragraph defines the
whole SME category, up to 250 persons; the small enterprise is defined in
art. 2 ust. 2 (fewer than 50 persons, a turnover or balance sheet of at most
EUR 10 million) and the micro enterprise in ust. 3. The words « mikro- lub
małym przedsiębiorcą » select those two, so the block uses the ceilings of
ust. 2. A reader who follows the reference to ust. 1 alone would find 250
persons; that is the category, not the micro or small entrepreneur.

**Not said, on purpose, and what that leaves.**
- Art. 9 ust. 3: at least one person for an important entity that is a
  public entity. The prompt does not say whether an organisation is one, and
  the block does not apply the paragraph: such an entity of 50 persons or
  more is given the two persons of ust. 1 pkt 1. That is more than ust. 3
  asks, never less, but the document then gives that entity the wrong
  paragraph.
- A missing headcount. Production sends it as 50 (`buildAiGenBody` in
  core-api), so the block gives the two persons of ust. 1 pkt 1 to an
  organisation whose size is not known: again the stricter paragraph, and
  the block says it rests on the data given.
  
- The reference of art. 9 ust. 2 to Regulation 651/2014. The Polish prompts
  cite no European source, so the rule keeps the paragraph's own words,
  « mikro- lub małym przedsiębiorcą ».
- Who the contact persons are, staff or not, and whether they send the
  notifications of art. 11: art. 9 says neither.
- Art. 73a ust. 1 pkt 6 itself, a fine on the manager. The Polish prompts do
  not cite art. 73a, and the rule only needs the number it confirms.
- The transition of art. 33 ust. 1 of the amending act. It gives an entity
  already in scope 12 months from 2026-04-03 for the duties of chapter 3, and
  is recorded in the section on art. 33 to 35 (2026-11-05). It is not a
  matter of roles.

**The measurement.** Mistral Large 4, through the production route
(`tools/golden-set/quality.mts`), for two invented Polish organisations: a
medium one (140 persons, EUR 32 million) and a small one (28 persons,
EUR 4.5 million), added to the bench for this. Information security
policies and incident response plans, in seven versions of the change,
forty-two drafts in all: sixteen for the medium organisation, twenty-six
for the small one.
- The three drafts of 2026-11-21, without the rule, are described above.
- With the rule, every draft cited art. 2 pkt 8a and art. 8d pkt 1 for the
  manager, and none gave the manager's decisions to art. 8 ust. 1 (the
  four sentences that come closest are described below).
- Every draft named the contact persons of art. 9. None cited Regulation
  651/2014.
- Once the rule gave both limbs of art. 2 pkt 8a, four policies of five
  defined the manager by the Accounting Act, and none of the ten drafts
  gave the public-finance limb to these companies.
- The medium organisation got the two persons of ust. 1 pkt 1 in all
  sixteen of its drafts.
- The small organisation:
  - with the paragraph left to the model, one draft of two added the one
    person to the two;
  - with the sentence that the one replaces the two, one draft of four gave
    the two of ust. 1 pkt 1;
  - with the paragraph computed in code, twenty drafts of twenty gave the
    one person of ust. 2 and nothing else.
- Where the size thresholds go, with the paragraph computed in code:
  - one small draft of eight put them in art. 9 ust. 1 pkt 1, which has
    none;
  - once the block placed the size status in art. 9 ust. 2, one small draft
    of six still wrote « poniżej progów art. 9 ust. 1 UKSC »;
  - once the small block named them as the thresholds of a small
    entrepreneur within the meaning of art. 9 ust. 2, none of the six small
    drafts that followed placed them in art. 9 ust. 1.

  The search takes any size word in the same sentence as art. 9 ust. 1, not
  only next to « pkt 1 »; run again on every draft, it finds nothing else.
- Four sentences put an art. 8 ust. 1 citation next to the manager. One
  follows the manager's supervision of the corrective actions after an
  incident (pkt 4), and one the approval of the policy « jako dokument
  określający sposób realizacji środków zarządzania ryzykiem w rozumieniu
  art. 8 ust. 1 pkt 2 UKSC ». Two read « pisemnej zgody kierownika podmiotu
  z uzasadnieniem wynikającym z szacowania ryzyka (art. 8 ust. 1 pkt 1
  UKSC) ». In each, the citation anchors what precedes it: the handling of
  the incident, the measures, the risk assessment. A strict reader could
  take the last two as giving the consent to pkt 1.
- Every policy gave the yearly training of art. 8e and the criminal-record
  information of art. 8f. Once the block was added, six incident plans of
  fourteen left out art. 8f or art. 8e, or both (art. 8f in five, art. 8e
  in three); none of the seven plans written with the rule before it did. The rule asks a document to name the roles, not to restate every
  duty, but art. 8f covers the persons who handle incidents (art. 11): the
  incident plan's template could ask for it. Not done here.

**Guard.** `apps/ai-service/test/pl-prompts-name-the-uksc-roles.test.ts`:
- reads each quote in its own article of the archived act;
- reads both limbs of art. 2 pkt 8a in the act and in the rule;
- reads the words the rule gives without quotation marks in arts. 8c to 8f;
- reads both paragraphs of art. 9, and the « albo » of art. 73a ust. 1
  pkt 6 behind the sentence that the one person replaces the two;
- checks that no role is anchored in art. 8 ust. 1, that the roles cite no
  European source, and that every Polish document type receives the rule;
- checks the paragraph the computed block gives for nine pairs of headcount
  and turnover, the limits of 50 persons and EUR 10 million among them;
  that the block places the size status in art. 9 ust. 2 and, for a small
  entity, says whose thresholds those are; and that a status it states
  rests on the data it was given;
- checks that the remediation methodology carries the rule without the
  block, and that the rule then gives both paragraphs with their condition;
- checks that no other framework receives the block.

Twenty-one mutations, each restored to its md5, each failing it. In the
rule: a word of the art. 8d quote and one of the art. 8f quote changed, the
rule left out of the output rules, the training sentence dropped, the
art. 8d citation moved to art. 8c, an art. 8 ust. 1 anchor given to the
manager, « dwie » turned into « trzy », the sentence that the one person
replaces the two dropped, the pointer to the computed block dropped, the
instruction for a prompt without the block dropped, Regulation 651/2014
added, the public-finance limb of art. 2 pkt 8a dropped. In the block: a
small entity sent to the two persons, a missing turnover read as a small
one, 50 persons no longer enough, the size status taken out of art. 9
ust. 2, the words « zastępuje dwie » dropped, « według tych danych » dropped
for 50 persons or more, the small entrepreneur's thresholds no longer named.
In the wiring: the block left out of the document prompt, given to every
framework.
