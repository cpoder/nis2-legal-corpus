# Luxembourg — legal sources (verified)

## Statute: loi du 5 mai 2026 concernant des mesures destinées à assurer un niveau élevé de cybersécurité

<!-- meta: theme=statute,registration; type=reference; date=2026-10-28; surfaces=data,ui,marketing,mcp; guard=packages/regulatory-data/test/nis2-transposition-status.test.ts,packages/regulatory-data/test/country-configs-transposition-references.test.ts -->

| Field | Value |
|---|---|
| Official citation (Art. 32) | « loi du 5 mai 2026 concernant des mesures destinées à assurer un niveau élevé de cybersécurité » |
| Publication | Journal officiel du Grand-Duché de Luxembourg, Mémorial A n° 225 du 6 mai 2026 (doc. parl. 8364) |
| ELI | https://legilux.public.lu/eli/etat/leg/loi/2026/05/05/a225/jo |
| Gazette PDF | https://data.legilux.public.lu/filestore/eli/etat/leg/loi/2026/05/05/a225/jo/fr/pdfa/eli-etat-leg-loi-2026-05-05-a225-jo-fr-pdfa.pdf |
| Signature of the PDF | `pdfsig`: "Signer Certificate Common Name: Ministère d'Etat - Service central de législation", "Signing Time: May 06 2026 16:45:41", "Signature Validation: Signature is Valid." It also reports "Not total document signed" (signed ranges [0 - 302329], [321275 - 322281]). SHA-256 of the file read: 41e06544e136a43a7101572945e69945f802202c17c5aa7d8b077edbfe119502 |
| Language | French. The Legilux metadata lists FRA as the language of the act; no German or Luxembourgish version was found |
| Retrieved and read | 2026-10-28: Arts. 1 to 32 in full, Annexes I and II in full |

The act's title has no "commun". The directive's title does ("niveau élevé commun
de cybersécurité"); the Luxembourg act, in its heading and in its own citation
clause, does not. Cite it as Art. 32 prescribes.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Transposes NIS 2 | visa | "Vu la directive (UE) 2022/2555 du Parlement européen et du Conseil du 14 décembre 2022 […]" ; footer: "Doc. parl. 8364 ; Dir. (UE) 2022/2555 ; législature 2023-2028." | verified |
| No entry-into-force clause | Arts. 1 to 32 | none of the 32 articles sets a date or a delay; Art. 32 is the citation clause | verified (read in full) |
| Default rule: fourth day after publication | Art. 4, loi du 23 décembre 2016 concernant le Journal officiel du Grand-Duché de Luxembourg (Mémorial A n° 309 du 28 décembre 2016) | "Les actes législatifs et réglementaires publiés au Journal officiel sont obligatoires, dans toute l’étendue du Grand-Duché de Luxembourg, le quatrième jour qui suit le jour de leur publication au Journal officiel, à moins qu’un autre délai n’ait été fixé dans l’acte." | verified |
| So: in force 2026-05-10 | publication 2026-05-06 + 4 days | Legilux RDF metadata of the act: `jolux:publicationDate` 2026-05-06, `jolux:dateEntryInForce` 2026-05-10, `jolux:inForceStatus` in-force | verified |
| The authority agrees | ILR, page "NIS 2" (FR and EN) | "Cette loi de transposition est entrée en vigueur le 10 mai 2026 et a abrogé notamment […]" / "This transposition law came into force on 10 May 2026 […]" | verified |
| Repeals the NIS 1 law | Art. 30 | "La loi du 28 mai 2019 portant transposition de la directive (UE) 2016/1148 […] est abrogée." | verified |
| Repeals Arts. 42-43 of the electronic communications law | Art. 31 | "Les articles 42 et 43 de la loi du 17 décembre 2021 sur les réseaux et les services de communications électroniques sont abrogés." | verified |
| Amends the HCPN law | Art. 29 | rewrites GOVCERT.LU's missions (Art. 3(1quater) of the loi modifiée du 23 juillet 2016) and inserts the national cybersecurity strategy (Art. 9bis) and the national cyber crisis plan (Art. 9ter) | verified |
| Name used by the authority | ILR pages | "(ci-après, la "loi NIS 2")" / "(hereinafter the ‘NIS 2 Act’)" | verified |

## Scope and classification: the directive's size test, by reference

<!-- meta: theme=scoping; type=reference; date=2026-10-29; surfaces=data,ui,marketing; guard=apps/web/test/lu-diagnostic.test.ts -->

The size test is the directive's, applied by reference to Recommendation
2003/361/CE. Nothing national departs from it, unlike Slovenia's cumulative test:
the deterministic scoping engine therefore needs no Luxembourg rule.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Medium-sized or larger entities of Annexes I and II | Art. 1(1) | "La présente loi s’applique aux entités publiques ou privées d’un type visé à l’annexe I ou II qui constituent des entreprises moyennes en vertu de l’article 2 de l’annexe de la recommandation 2003/361/CE […] ou qui dépassent les plafonds prévus au paragraphe 1er dudit article, et qui fournissent leurs services ou exercent leurs activités au sein de l’Union européenne." | verified |
| Public-body rule of the Recommendation disapplied | Art. 1(1), second subpara. | "L’article 3, paragraphe 4, de l’annexe de ladite recommandation ne s’applique pas aux fins de la présente loi." | verified |
| Size-independent cases | Art. 1(2) | "La présente loi s’applique également aux entités d’un type visé à l’annexe I ou II, quelle que soit leur taille, dans les cas suivants :" (1° e-communications, trust services, TLD registries and DNS; 2° sole provider in Luxembourg; 3° to 5° impact and criticality; 6° public administration) | verified |
| Sole provider, national wording | Art. 1(2) 2° | "l’entité est, au Grand-Duché de Luxembourg, le seul prestataire d’un service qui est essentiel au maintien d’activités sociétales ou économiques critiques" | verified |
| Domain registration services | Art. 1(4) | "La présente loi s’applique aux entités fournissant des services d’enregistrement de noms de domaine, quelle que soit leur taille." | verified |
| Sectoral EU acts with equivalent effect | Art. 1(8) | "[…] lorsque ces exigences ont un effet au moins équivalent à celui des obligations prévues par la présente loi, les dispositions pertinentes de la présente loi, y compris celles relatives à la supervision et à l’exécution prévues au chapitre 6, ne sont pas applicables auxdites entités." | verified |
| Essential: large Annex I entities | Art. 11(1) 1° | "les entités d’un type visé à l’annexe I qui dépassent les plafonds applicables aux moyennes entreprises prévus à l’article 2, paragraphe 1er, de l’annexe de la recommandation 2003/361/CE […]" | verified |
| Essential regardless of size | Art. 11(1) 2° | "les prestataires de services de confiance qualifiés et les registres de noms de domaine de premier niveau ainsi que les fournisseurs de services DNS, quelle que soit leur taille ;" | verified |
| Essential: medium-sized public e-communications providers | Art. 11(1) 3° | "les fournisseurs de réseaux de communications électroniques publics ou de services de communications électroniques accessibles au public qui constituent des moyennes entreprises en vertu de l’article 2 de l’annexe de la recommandation 2003/361/CE de la Commission des Communautés européennes du 6 mai 2003 concernant la définition des micro, petites et moyennes entreprises ;" | verified (gazette PDF, 2026-10-29) |
| Essential: public administration entities | Art. 11(1) 4° | "les entités de l’administration publique visées à l’article 1er, paragraphe 2, point 6° ;" | verified (gazette PDF, 2026-10-29) |
| Essential: entities the authority identifies as such | Art. 11(1) 5° | "toute autre entité d’un type visé à l’annexe I ou II qui est identifiée par le biais d’une décision de l’autorité compétente en tant qu’entité essentielle en vertu de l’article 1er, paragraphe 2, points 2° à 5° ;" | verified (gazette PDF, 2026-10-29) |
| Essential: critical entities | Art. 11(1) 6° | "les entités recensées en tant qu’entités critiques en vertu de la loi du 5 mai 2026 sur la résilience des entités critiques, visées à l’article 1er, paragraphe 3 ;" | verified (gazette PDF, 2026-10-29) |
| Public administration in scope at any size, with no level named | Art. 1(2) 6° | "l’entité est une entité de l’administration publique telle que définie à l’article 2, point 34°." | verified (gazette PDF, 2026-10-29) |
| The definition: three exclusions, four cumulative criteria | Art. 2, 34° | "« entité de l’administration publique » : toute entité, à l’exclusion des cours et tribunaux, de la Chambre des députés et de la Banque centrale du Luxembourg, qui satisfait aux critères suivants :" a) "elle a été créée pour satisfaire des besoins d’intérêt général et n’a pas de caractère industriel ou commercial ;" b) "elle est dotée de la personnalité juridique ou est juridiquement habilitée à agir pour le compte d’une autre entité dotée de la personnalité juridique ;" c) "elle est financée majoritairement par l’État, les autorités régionales ou d’autres organismes de droit public, sa gestion est soumise à un contrôle de la part de ces autorités ou organismes, ou son organe d’administration, de direction ou de surveillance est composé de membres dont plus de la moitié sont désignés par l’État, les autorités régionales ou d’autres organismes de droit public ;" d) "elle a le pouvoir d’adresser à des personnes physiques ou morales des décisions administratives ou réglementaires affectant leurs droits en matière de mouvements transfrontières des personnes, des biens, des services ou des capitaux ;" | verified (gazette PDF, 2026-10-29) |
| Reading: every public administration entity is essential, whatever its level | Art. 1(2) 6° and Art. 11(1) 4°, against Dir. Art. 2(2)(f) as quoted in `eu.md` | (no new quote; reading of the quoted texts) | The directive’s size-independent case covers central government and, on a risk-based assessment, the regional level. The Luxembourg act names no level: an entity that meets the four criteria of Art. 2, 34° is in scope at any size and essential. Whether a given commune or communal body meets criteria a) to d) is not settled by the act’s text, so a self-check can say what follows from meeting them, not that they are met. | reading of verified texts |
| Former operators of essential services stay essential | Art. 11(1) 7° | "les entités que les autorités compétentes ont identifiées avant l’entrée en vigueur de la présente loi comme des opérateurs de services essentiels conformément à la loi du 28 mai 2019 […]" | verified |
| ... with a later cut-off than the directive's option | Dir. Art. 3(1)(g), quoted in `eu.md`: "if the Member State so provides, entities which that Member State identified before 16 January 2023 as operators of essential services […]" | Luxembourg uses the option and moves the cut-off to the act's entry into force (2026-05-10) | verified (both texts read) |
| Everyone else in the annexes is important | Art. 11(2) | "Aux fins de la présente loi, les entités d’un type visé à l’annexe I ou II qui ne constituent pas des entités essentielles en vertu du paragraphe 1er du présent article sont considérées comme des entités importantes." | verified |

## Authorities, single point of contact and CSIRTs

<!-- meta: theme=statute,incident; type=reference; date=2026-10-28; surfaces=data,ui,marketing,mcp,prompt; guard=packages/regulatory-data/test/country-configs-incident-reporting.test.ts -->

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The ILR is the competent authority | Art. 3, first subpara. | "L’Institut luxembourgeois de régulation est l’autorité compétente chargée de la cybersécurité dans le cadre de la présente loi et des tâches de supervision et d’exécution visées au chapitre 6 pour les secteurs visés aux annexes I et II et les entités critiques telles que visées par la loi du 5 mai 2026 sur la résilience des entités critiques." | verified |
| The CSSF, by derogation: banking and financial market infrastructures | Art. 3, second subpara., first sentence | "Par dérogation à l’alinéa 1er, la Commission de surveillance du secteur financier est l’autorité compétente […] pour le secteur bancaire et le secteur des infrastructures des marchés financiers, figurant aux points 3° et 4° du tableau de l’annexe I." | verified |
| The CSSF also: digital infrastructure and ICT service management, for the activities it supervises | Art. 3, second subpara., second sentence | "Elle est par ailleurs l’autorité compétente pour le secteur des infrastructures numériques et le secteur de la gestion des services TIC, figurant aux points 8° et 9° du tableau de l’annexe I, en ce qui concerne les activités qui tombent sous la surveillance de la Commission de surveillance du secteur financier." | verified |
| Annex I numbering behind those points | Annex I | 3. Secteur bancaire; 4. Infrastructures des marchés financiers; 8. Infrastructure numérique; 9. Gestion des services TIC (interentreprises) | verified |
| Single point of contact: HCPN | Art. 5 | "Le Haut-Commissariat à la Protection nationale constitue le point de contact unique […]" | verified |
| Cyber crisis authority: HCPN | Art. 6 | "Le Haut-Commissariat à la Protection nationale est l’autorité compétente chargée de la gestion des incidents de cybersécurité majeurs et des crises, ci-après « autorité de gestion des crises cyber » […]" | verified |
| CSIRT for the State, public establishments and critical entities: GOVCERT.LU | Art. 7(1), first subpara. | "Le Haut-Commissariat à la Protection nationale, dans sa fonction de GOVCERT.LU, constitue le centre de réponse aux incidents de sécurité informatique, ci-après « CSIRT », pour les administrations et services de l’État, les établissements publics et les entités critiques en vertu de la loi du 5 mai 2026 sur la résilience des entités critiques." | verified |
| CSIRT for every other case: CIRCL | Art. 7(1), second subpara. | "Le CIRCL constitue le CSIRT pour tous les autres cas, pour lesquels le Haut-Commissariat à la Protection nationale, dans sa fonction de GOVCERT.LU, n’est pas compétent." | verified |
| Who CIRCL is | Art. 2, 41° | "« CIRCL » : Computer Incident Response Center Luxembourg, opéré par le groupement d’intérêt économique Luxembourg House of Cybersecurity" | verified |
| CIRCL describes its own remit | circl.lu home page | "CIRCL is the CERT (Computer Emergency Response Team/Computer Security Incident Response Team) for the private sector, communes and non-governmental entities in Luxembourg." | verified |
| CIRCL coordinates vulnerability disclosure | Art. 9 | "Le CIRCL est le coordinateur aux fins de la divulgation coordonnée des vulnérabilités." | verified |
| Notifications reach the CSIRT through the authority | Art. 10(2) | "Les informations et notifications relatives aux incidents importants et aux incidents, aux cybermenaces et aux incidents évités notifiées à l’autorité compétente en application des articles 14 et 20, sont transmises au CSIRT concerné et au point de contact unique." | verified |

> Acronym collision, for anyone writing a guard or a page. The HCPN also acts as
> Luxembourg's "Agence Nationale de la Sécurité des Systèmes d’Information
> (“ANSSI”)" (CSSF press release 26/19 of 2026-09-28, quoted below). That is
> not the French ANSSI and it plays no part in the NIS 2 notification path, so
> the product never names it for Luxembourg: a Luxembourg surface naming "ANSSI"
> would read as the French authority and trip the authority-leak guard.

## Registration: self-registration with the competent authority

<!-- meta: theme=registration; type=reference; date=2026-10-28; surfaces=data,ui,marketing; guard=packages/regulatory-data/test/country-configs-transposition-references.test.ts -->

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Two months from entry into force, so 2026-07-10 | Art. 11(4), first subpara. | "[…] communiquent aux autorités compétentes, dans un délai de deux mois à compter de l’entrée en vigueur de la présente loi, au moins les informations suivantes :" | verified |
| What is filed | Art. 11(4) 1° to 5° | name; "l’adresse et les coordonnées actualisées, y compris les adresses électroniques, les plages d’IP et les numéros de téléphone ;" sector and sub-sector; member states served; "la taille de l’entité et, le cas échéant, celle du groupe d’entités auquel l’entité concernée appartient." | verified |
| Changes within two weeks | Art. 11(4), second subpara. | "Les entités visées au paragraphe 3 notifient sans tarder toute modification des informations qu’elles ont communiquées conformément à l’alinéa 1er du présent paragraphe et, en tout état de cause, dans un délai de deux semaines à compter de la date de la modification." | verified |
| Self-registration mechanisms; designation confirmed by the authority | Art. 11(4), third subpara. | "Les autorités compétentes mettent en place des mécanismes nationaux permettant aux entités de s’enregistrer elles-mêmes. L’autorité compétente concernée confirme à ces entités concernées leur désignation en tant qu’entité essentielle ou importante." | verified |
| The ILR's deadline | ILR, "Auto-enregistrement" (FR) | "L’auto-enregistrement auprès de l’autorité compétente est une obligation légale devant être accomplie dans un délai de deux mois à compter de l’entrée en vigueur de la loi NIS 2, soit au plus tard le 10 juillet 2026." | verified |
| Not registering exempts from nothing | ILR, "Auto-enregistrement" (FR) | "L’absence d’auto-enregistrement ne dispense pas une entité de ses obligations au titre de la loi NIS 2." | verified |
| The form | ILR, "Auto-enregistrement" (FR) | "L’auto-enregistrement officiel NIS 2 s’effectue via ce formulaire: Auto-enregistrement des entités importantes et essentielles" → https://guichet.ilr.lu/portal/rest/start/NISS_EE231?lang=fr (English: `?lang=en`) | verified (page read; the form itself was not submitted) |
| The ILR's simulator does not register | ILR, "Auto-enregistrement" (FR) | "Cette simulation ne permet pas de s’auto-enregistrer." | verified |
| SERIMA account after self-registration | ILR, "SERIMA" (EN) | "Entities that will be affected by NIS2 will be given an account, which will be made available to them by the Institute after both the entry into force of NIS2 and their self-registration." | verified |
| Digital-infrastructure providers: a separate list, dated as in the directive | Art. 17(1) | DNS, TLD, registrars, cloud, data centres, CDN, MSP, MSSP, marketplaces, search engines and social networks "soumettent les informations suivantes à l’autorité compétente au plus tard le 17 janvier 2025 :" (a date already past when the act was adopted; recorded as written) | verified |
| ... and changes within three months | Art. 17(2) | "[…] dans un délai de trois mois à compter de la date de la modification." | verified |

Retrieved 2026-10-28: https://www.ilr.lu/secteurs-activites/niss/auto-enregistrement/
and https://www.ilr.lu/en/sectors/niss/self-registration/. Missing the
registration is sanctioned under Art. 25 (below), not Art. 26.

## Risk-management measures, the annual deliverables, and why there is no national baseline

<!-- meta: theme=framework,governance,supply-chain; type=reference; date=2026-10-29; surfaces=data,ui,marketing,prompt; guard=packages/regulatory-data/test/country-configs-transposition-references.test.ts -->

**Readiness verdict (2026-10-28): SUBSTRATE.** The act is in force, but no
national technical baseline is adopted. Art. 12(2) lists ten measures in general
terms and leaves the risk-analysis framework and the notification of measures to
an ILR regulation or circular; the ILR consulted on two draft
regulations in July and August 2026, and on 2026-10-28 the ILR's NIS pages listed
neither as adopted. So a Luxembourg entity runs the NIS 2 substrate, as the Netherlands and
Austria do. Revisit when an ILR regulation under Art. 12(1) or 12(3) is published.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The duty | Art. 12(1), first subpara. | "Les entités essentielles et importantes prennent les mesures techniques, opérationnelles et organisationnelles appropriées et proportionnées pour gérer les risques qui menacent la sécurité des réseaux et des systèmes d’information […]" | verified |
| The risk framework may be set by the authority | Art. 12(1), third subpara. | "Afin d’identifier les risques, les entités essentielles et importantes utilisent un cadre d’analyse de risques approprié pouvant être précisé par l’autorité compétente concernée par voie de règlement ou de circulaire." | verified |
| All-hazards, ten measures | Art. 12(2) 1° to 10° | "Les mesures visées au paragraphe 1er sont fondées sur une approche « tous risques » […]", from "les politiques relatives à l’analyse des risques et à la sécurité des systèmes d’information ;" to "l’utilisation de solutions d’authentification à plusieurs facteurs ou d’authentification continue, de communications vocales, vidéo et textuelles sécurisées et de systèmes sécurisés de communication d’urgence au sein de l’entité, selon les besoins." | verified |
| Supply chain | Art. 12(2) 4° | "la sécurité de la chaîne d’approvisionnement, y compris les aspects liés à la sécurité concernant les relations entre chaque entité et ses fournisseurs ou prestataires de services directs ;" | verified |
| **Essential entities NOTIFY their measures** (national) | Art. 12(3) | "Les mesures prises par les entités essentielles sur base des paragraphes 1er et 2 sont notifiées à l’autorité compétente. Les modalités de cette notification, le format et le délai, sont déterminées par l’autorité compétente concernée par voie de règlement ou de circulaire." | verified |
| Corrective measures without undue delay | Art. 12(5) | "[…] lorsqu’une entité constate qu’elle ne se conforme pas aux mesures prévues au paragraphe 2, elle prenne, sans retard injustifié, toutes les mesures correctives nécessaires appropriées et proportionnées." | verified |
| Management bodies | Art. 13(1) | "Les organes de direction des entités essentielles et importantes approuvent les mesures de gestion des risques en matière de cybersécurité prises par ces entités afin de se conformer à l’article 12, supervisent leur mise en œuvre et peuvent être tenus responsables de la violation dudit article par ces entités." | verified |
| Training: the members of the management bodies **regularly**, and the entities offer similar training to their staff regularly; no certificate, provider, duration or interval | Art. 13(2) | "(2) Les membres des organes de direction des entités essentielles et importantes sont tenus de suivre régulièrement une formation et les entités essentielles et importantes offrent régulièrement une formation similaire aux membres de leur personnel afin que ceux-ci acquièrent des connaissances et des compétences suffisantes pour déterminer les risques et évaluer les pratiques de gestion des risques en matière de cybersécurité et leur impact sur les services fournis par l’entité." | verified (Mémorial A n° 225, 2026-10-29) |
| ⚠️ **Exit:** Arts. 12 to 15 and chapter 6 do not apply to the intelligence service, the defence services and the army | Art. 1(6) | "(6) Les articles 12, 13, 14 et 15 ainsi que le chapitre 6 ne s’appliquent pas : 1° au Service de renseignement de l’État visé par la loi modifiée du 5 juillet 2016 portant réorganisation du Service de renseignement de l’État ; 2° aux services du ministre ayant la Défense dans ses attributions ; 3° à l’Armée luxembourgeoise visée par la loi modifiée du 7 août 2023 sur l’organisation de l’Armée luxembourgeoise." | verified (Mémorial A n° 225, 2026-10-29) |
| What the ILR expects every year from essential entities | ILR, "Security Measures" (EN) | "Essential entities are subject to ex ante and ex post supervision and must submit annually […]: Their description of the measures in place […] An analysis of the main cyber risk scenarios […] A multi-annual action plan […]" | verified |
| Important entities do not file them | same page | "Important entities are subject to ex post supervision and are exempt from the regular submission of these deliverables, unless there is evidence, indications, or information suggesting that they are not complying with the NIS 2 Act." | verified |
| The scenario analysis is not the risk analysis | same page, note 2 | "It does not exempt the entity from conducting its own risk analysis, in accordance with Article 12 of the NIS 2 Act, to identify and address all risks affecting the security of its networks and information systems." | verified |
| Deadlines live in the regulations | same page, note 1 | "Deadlines and other technical details regarding deliverables are specified in the ILR regulations." | verified |
| Two draft regulations consulted | ILR news, 2026-07-07 | "L’Institut informe les parties intéressées qu’il a lancé deux consultations publiques portant sur :" (draft regulation "ILR/N26/X du DD-MM-YYYY" on the notification of the security measures of essential entities; draft regulation on incident notification modalities and criteria) "Les deux consultations s’étendent jusqu’au 6 août 2026." | verified |
| Extended to 2026-08-31, templates published | ILR news, 2026-08-03 | "[…] l’Institut luxembourgeois de régulation a décidé de prolonger la date initiale du 6 août 2026 jusqu’au 31 août 2026 !" ; "Les modèles sont proposés à titre de référence, pour accompagner les entités concernées dans leur préparation. Les échéances et les modalités techniques applicables sont précisées par les règlements de l’ILR." | verified |
| Consultation CP/N26/1 closed, draft still undated | ILR consultation page | opening 06/07/2026, closing 31/08/2026, status "Closed"; "le projet de règlement ILR/N26/X du DD-MM-YYYY portant sur la notification des mesures de sécurité prises par les entités essentielles." | verified |
| No adopted NIS 2 regulation in sight | ILR pages "Security Measures", "Incident notification" and the NISS legal-framework list, 2026-10-28 | the "legal framework" blocks of the NISS pages list only three sanction decisions taken under 2022 and 2023 regulations; no NIS 2 regulation is listed | verified as to what was shown (the list is rendered by script; absence read, not proven) |

Art. 13(2) and Art. 1(6) and (8) re-read 2026-10-29 in the signed Mémorial
A n° 225 (the PDF of the statute section, same sha256). `lu.yaml` quotes Art.
13(2) up to « aux membres de leur personnel » and marks the rest: « Les membres
des organes de direction des entités essentielles et importantes sont tenus de
suivre régulièrement une formation et les entités essentielles et importantes
offrent régulièrement une formation similaire aux membres de leur personnel […] ».
Art. 1(8) sets aside the relevant provisions where a sector-specific Union act
imposes measures of at least equivalent effect: « (8) Lorsque des actes juridiques sectoriels de l’Union européenne imposent à des entités essentielles ou importantes d’adopter des mesures de gestion des risques en matière de cybersécurité ou de notifier des incidents importants, et lorsque ces exigences ont un effet au moins équivalent à celui des obligations prévues par la présente loi, les dispositions pertinentes de la présente loi, y compris celles relatives à la supervision et à l’exécution prévues au chapitre 6, ne sont pas applicables auxdites entités. […] »

Retrieved 2026-10-28: https://www.ilr.lu/en/sectors/niss/security-measures/,
https://www.ilr.lu/en/actualite/consultations-publiques-concernant-les-projets-de-reglements-mesures-de-securite-notification-dincidents/,
https://www.ilr.lu/en/actualite/prolongation-consultations-publiques-livrables-mesures-de-securite/,
https://www.ilr.lu/en/consultations/cp-n26-1-consultation-concernant-les-mesures-de-securite/.
The four templates ("Modèle NIS 2 - Description des mesures en place", "...
Analyse des principaux scénarios de risques cyber", "... Plan d'action
pluriannuel", "... Liste des dépendances", all dated 2026-08-03) were seen
listed, not opened.

## Incident notification: to the competent authority, through SERIMA

<!-- meta: theme=incident; type=reference; date=2026-10-28; surfaces=data,ui,marketing,prompt,mcp; guard=packages/regulatory-data/test/country-configs-incident-reporting.test.ts,apps/web/test/authority-report-hints.test.ts -->

The Luxembourg particularity: the entity notifies the **competent authority**
(the ILR, or the CSSF within its remit), never the CSIRT directly. The authority
forwards to the CSIRT and to the single point of contact. Filing with CIRCL is
the mistake to prevent. The clocks run from awareness ("après avoir eu
connaissance").

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Recipient: the competent authority | Art. 14(1), first subpara. | "Les entités essentielles et importantes notifient, sans retard injustifié, à l’autorité compétente concernée, conformément au paragraphe 4, tout incident ayant un impact important sur leur fourniture des services visé au paragraphe 3, ci-après « incident important »." | verified |
| The authority forwards | Art. 14(1), second subpara. | "L’autorité compétente transmet la notification au CSIRT concerné et au point de contact unique dès qu’elle la reçoit." | verified |
| Notifying adds no liability | Art. 14(1) | "Le simple fait de notifier un incident n’accroît pas la responsabilité de l’entité qui est à l’origine de la notification." | verified |
| Recipients of the services | Art. 14(1) | "Le cas échéant, les entités concernées notifient, sans retard injustifié, aux destinataires de leurs services les incidents importants susceptibles de nuire à la fourniture de ces services." | verified |
| Significant incident, two criteria | Art. 14(3) | "il a causé ou est susceptible de causer une perturbation opérationnelle grave des services ou des pertes financières pour l’entité concernée ;" / "il a affecté ou est susceptible d’affecter d’autres personnes physiques ou morales en causant des dommages matériels, corporels ou moraux considérables." | verified |
| Parameters may be set by the authority | Art. 14(3), last subpara. | "L’autorité compétente concernée peut préciser, par voie de règlement ou de circulaire, les paramètres et les modalités des notifications des incidents ayant un impact important sur leur fourniture des services." | verified |
| 24 h: notification préliminaire, from awareness | Art. 14(4) 1° | "sans retard injustifié et en tout état de cause dans les vingt-quatre heures après avoir eu connaissance de l’incident important, une notification préliminaire qui, le cas échéant, indique si l’on suspecte l’incident important d’avoir été causé par des actes illicites ou malveillants ou s’il pourrait avoir un impact transfrontière ;" | verified |
| 72 h: notification d'incident | Art. 14(4) 2° | "sans retard injustifié et en tout état de cause dans les soixante-douze heures après avoir eu connaissance de l’incident important, une notification d’incident qui, le cas échéant, met à jour les informations visées au point 1° et fournit une évaluation initiale de l’incident important, y compris de sa gravité et de son impact, ainsi que des indicateurs de compromission, lorsqu’ils sont disponibles ;" | verified |
| Intermediate report on request only | Art. 14(4) 3° | "à la demande d’un CSIRT ou, selon le cas, de l’autorité compétente, un rapport intermédiaire sur les mises à jour pertinentes de la situation ;" | verified |
| Final report one month after the 72 h notification | Art. 14(4) 4° | "un rapport final au plus tard un mois après la présentation de la notification d’incident visée au point 2°, comprenant les éléments suivants :" (description, threat or root cause, mitigation, cross-border impact) | verified |
| Incident still running: progress report, then final report one month after handling | Art. 14(4) 5° | "en cas d’incident en cours au moment de la présentation du rapport final visé au point 4°, les entités concernées fournissent à ce moment-là un rapport d’avancement puis un rapport final dans un délai d’un mois à compter de la gestion de l’incident." | verified |
| Trust service providers: 24 h instead of 72 h | Art. 14(4), last subpara. | "Par dérogation à l’alinéa 1er, point 2°, un prestataire de services de confiance notifie à l’autorité compétente les incidents importants qui ont un impact sur la fourniture de ses services de confiance, sans retard injustifié et en tout état de cause dans les vingt-quatre heures après avoir eu connaissance de l’incident important." | verified |
| The authority answers within 24 h if possible | Art. 14(5) | "L’autorité compétente fournit, sans retard injustifié et si possible dans les vingt-quatre heures suivant la réception de la notification préliminaire visée au paragraphe 4, point 1°, une réponse à l’entité émettrice de la notification […]" | verified |
| Voluntary notification by anyone, to the ILR | Art. 20(1) 2° | "à l’Institut luxembourgeois de régulation par les entités autres que celles visées au point 1°, indépendamment du fait qu’elles relèvent ou non du champ d’application de la présente loi, en ce qui concerne les incidents importants, les cybermenaces ou les incidents évités." | verified |
| The channel: SERIMA | ILR, "NIS 2" (FR) | "Pour la notification d’incidents, nous vous invitons à utiliser SERIMA." → https://serima.lu/notification | verified |
| The ILR's reading of the 24 h | ILR, "Incident notification" (EN) | "Are you an essential or important entity under NIS 2 operating in one of the sectors supervised by the Institute? You must report incidents to the Institute within the first 24 hours." | verified |
| Help: the CSIRT, after or beside the notification | same page | "Do you need help resolving an incident? You can contact your CSIRT or access our Operational Guidance For Incident Handling." | verified |
| SERIMA: open without an account, three languages | ILR, "SERIMA" (EN) | "The incident notification module is accessible to everyone. It can be used by both registered users and those who do not yet have an account." / "The Luxembourgish portal is available in French, German, and English." | verified |
| SERIMA also receives the security measures | same page | "This platform is available to entities subject to security obligations. It allows them to notify the Institute of their security measures and incidents." | verified |
| Joint rulebooks under Art. 14(5) (HCPN/GOVCERT.LU, CIRCL, CSSF, ILR), 2026-09-28 | CSSF press release 26/19 | "The rulebooks were developed in the context of Article 14(5) of the Loi du 5 mai 2026 concernant des mesures destinées à assurer un niveau élevé de cybersécurité (“NIS2 Act”)." / "These rulebooks do not address the legal obligations to be fulfilled by the concerned entities (e.g., file a complaint, notification of incidents to the CSSF, the ILR, and the Commission Nationale pour la Protection des Données (CNPD), etc.)." | verified |

Vocabulary to keep on every surface: "notification préliminaire" (24 h),
"notification d'incident" (72 h), "rapport intermédiaire", "rapport final",
"rapport d'avancement", "incident important". For the entity's 24-hour step the
act says "notification préliminaire"; it uses "alerte précoce" only once, for the
CSIRTs' own mechanism ("activer le mécanisme d’alerte précoce", Art. 8(2) 2°).

The ILR's incident page adds that "an extension of up to one month may be
requested" for the final report. That is the authority's guidance, not the act;
the product states Art. 14(4) 4° and 5° and nothing more.

Retrieved 2026-10-28: https://www.ilr.lu/en/sectors/niss/incident-notification/,
https://www.ilr.lu/en/sectors/niss/serima/,
https://www.cssf.lu/fr/2026/09/guide-operationnel-pour-la-gestion-des-incidents/.

## Supervision and penalties: maxima, never typical amounts

<!-- meta: theme=sanctions,governance; type=reference; date=2026-10-28; surfaces=data,ui,marketing; guard=packages/regulatory-data/test/country-configs-transposition-references.test.ts -->

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| Essential entities: full supervisory powers | Art. 22(2) | "Les autorités compétentes, lorsqu’elles accomplissent leurs tâches de supervision à l’égard d’entités essentielles, ont le pouvoir de soumettre ces entités à :" (inspections, audits, scans, requests for information and evidence) | verified |
| Important entities: ex post | Art. 23(1) | "Au vu d’éléments de preuve, d’indications ou d’informations selon lesquels une entité importante ne respecterait pas la présente loi, et notamment ses articles 12 et 14, les autorités compétentes prennent des mesures, le cas échéant, dans le cadre de mesures de contrôle ex post." | verified |
| Temporary ban on managers of an essential entity, through the courts | Art. 22(5) 2° | "de demander au président du Tribunal d’arrondissement de Luxembourg statuant comme en matière de référé d’interdire temporairement à toute personne physique exerçant des responsabilités dirigeantes à un niveau de directeur général ou de représentant légal dans l’entité essentielle d’exercer des responsabilités dirigeantes dans cette entité." | verified |
| Personal responsibility of managers | Art. 22(6) | "Ces personnes physiques peuvent être tenues responsables des manquements à leur devoir de veiller au respect de la présente loi." | verified |
| Registration, governance and register duties: up to EUR 250,000 | Art. 25(1) | "Lorsque l’autorité compétente concernée constate une violation des obligations prévues par les articles 11, paragraphe 4, 13, paragraphes 1er et 2, 15, 17, paragraphes 1er, alinéa 1er, et 2, et 18, paragraphes 1er à 6 […]" ; 3°: "une amende administrative, dont le montant est proportionné à la gravité du manquement, à la situation de l’intéressé, à l’ampleur du dommage et aux avantages qui en sont tirés sans pouvoir excéder 250 000 euros." | verified |
| Appeal | Art. 25(4) | "Contre les décisions visées au paragraphe 3 un recours en réformation est ouvert devant le tribunal administratif." | verified |
| Essential entities, Arts. 12 and 14(1)-(4): maximum EUR 10,000,000 or 2 % | Art. 26(4) | "Lorsqu’elles violent l’article 12 ou 14, paragraphes 1er à 4, les entités essentielles sont soumises, conformément aux paragraphes 2 et 3, à des amendes administratives d’un montant maximal s’élevant à 10 000 000 EUR ou à 2 % du chiffre d’affaires annuel mondial total de l’exercice précédent de l’entreprise à laquelle l’entité essentielle appartient, le montant le plus élevé étant retenu." | verified |
| Important entities: maximum EUR 7,000,000 or 1.4 % | Art. 26(5) | "Lorsqu’elles violent l’article 12 ou 14, paragraphes 1er à 4, les entités importantes sont soumises, conformément aux paragraphes 2 et 3, à des amendes administratives d’un montant maximal s’élevant à 7 000 000 EUR ou à 1,4 % du chiffre d’affaires annuel mondial total de l’exercice précédent de l’entreprise à laquelle l’entité importante appartient, le montant le plus élevé étant retenu." | verified |
| Periodic penalty: at most EUR 1,250 a day, EUR 25,000 in total | Art. 26(7) | "Les autorités compétentes ont le pouvoir d’assortir leur décision de sanction d’une astreinte pour contraindre une entité essentielle ou importante à mettre un terme à une violation de la présente loi." / "Le montant de l’astreinte par jour à raison du manquement constaté ne peut être supérieur à 1 250 euros, sans que le montant total imposé à raison du manquement constaté ne puisse dépasser 25 000 euros." | verified |

## EU infringement procedure INFR(2024)0282: closed

<!-- meta: theme=statute; type=reference; date=2026-10-28; surfaces=data,ui,marketing,mcp; guard=packages/regulatory-data/test/nis2-transposition-status.test.ts -->

The Commission's infringement decisions register, read case by case on
2026-10-28 through its JSON API and recorded in `docs/legal-sources/eu.md`:
"Luxembourg | INFR(2024)0282 | closed | 8/07/2026 Closing of the case".

Re-read for this file the same day, the record itself (POST
`https://ec.europa.eu/implementing-eu-law/search-infringement-decisions/api/infringements`,
body `{"langCode":"EN","refId":"INFR(2024)0282"}`, one record returned):

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The case | Commission register, INFR(2024)0282, `title` | "Lack of transposition of Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union by Luxembourg" | verified |
| Its type | same record, `caseType` | "Non-communication of transposition measures for directives" | verified |
| Formal notice | same record, `decisions` | "27/11/2024" "Formal notice Art. 258-260(3) TFEU" | verified |
| Reasoned opinion | same record, `decisions` | "7/05/2025" "Reasoned opinion Art. 258-260(3) TFEU" (memo `inf_25_982`) | verified |
| Closed | same record, `decisions` and `activeInfringementCase` | "8/07/2026" "Closing of the case"; `activeInfringementCase`: "No" | verified |

The fiches say the Commission closed the procedure on 8 July 2026, which is
what the register says; they do not say why.

## The ILR's plain-language size test joins its criteria with « ou »

<!-- meta: theme=scoping; type=reference; date=2026-10-28; surfaces=docs,marketing; guard=none -->

The act applies the directive's size test by reference to Recommendation
2003/361/CE (Art. 1(1), above). The ILR's self-registration page explains it in
its own words, and those words do not say what the Recommendation says.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The ILR's explanation of "medium-sized" | ILR, "Auto-enregistrement" (FR), https://www.ilr.lu/secteurs-activites/niss/auto-enregistrement/ | "Une entité est considérée comme moyenne si elle a un effectif d’au moins 50 et pas plus de 249 personnes, ou si elle a un chiffre d’affaires annuel entre 10 millions € et 50 millions €, ou si le total du bilan annuel est entre 10 millions € et 43 millions €." | verified (read 2026-10-28) |
| The same, in the ILR's English version | ILR, "Self-registration" (EN), https://www.ilr.lu/en/sectors/niss/self-registration/ | "An entity is considered medium-sized if it has at least 50 and no more than 249 employees, or if it has an annual turnover of between €10 million and €50 million, or if its annual balance sheet total is between €10 million and €43 million." | verified (read 2026-10-28) |

Read literally, the sentence makes medium-sized an enterprise of 30 persons with
a turnover of EUR 20 million and a balance sheet total of EUR 8 million. The
Recommendation makes it small: "a small enterprise is defined as an enterprise
which employs fewer than 50 persons and whose annual turnover and/or annual
balance sheet total does not exceed EUR 10 million" (Annex Art. 2(2), verified in
`eu.md` §F, where "a turnover above EUR 10 million on its own makes an enterprise
medium-sized" is recorded as refuted). In the other direction, an enterprise of
300 persons with a turnover of EUR 40 million is "moyenne" for the sentence and
large for the Recommendation ("fewer than 250 persons", Annex Art. 2(1)), which
for an Annex I type is the difference between important and essential (Art.
11(1) 1°).

The act refers to the Recommendation, not to the ILR's page. The product
therefore keeps the Recommendation (the deterministic scoping engine, unchanged
for Luxembourg) and the `/fr-lu` pages quote neither set of figures: they send
the reader to the Recommendation. Not a product defect; recorded so that nobody
"aligns" the scoping engine or a page on the ILR's sentence.

## Correction: the CSSF's remit was read to its first sentence only

<!-- meta: theme=statute,scoping; type=law-misread; date=2026-10-28; surfaces=data,docs; guard=packages/regulatory-data/test/country-configs-incident-reporting.test.ts -->

The first version of this file and the tracker row written the same morning gave
the CSSF "banking and financial market infrastructures" and stopped there. Art. 3
has a second sentence: the CSSF is also the competent authority for digital
infrastructure and ICT service management "en ce qui concerne les activités qui
tombent sous la surveillance de la Commission de surveillance du secteur
financier". A hosting or managed-service provider supervised by the CSSF reading
the first version would have taken the ILR for its authority. Both are completed;
the incident-reporting test now pins the CSSF on the four Annex I sectors and the
activity condition on the last two.

## The CSSF as the recipient, in the product (2026-10-29)

<!-- meta: theme=incident; type=surface-inconsistency; date=2026-10-29; surfaces=data,ui,mcp,doc-gen,prompt; guard=packages/regulatory-data/test/incident-recipients.test.ts,apps/core-api/test/incident-reminders-recipient.test.ts -->

The configuration has named the CSSF on its four Annex I sectors since
2026-10-28 (`sectorCompetentAuthorities`), as the competent authority. Art. 14(1)
has the entity notify "l'autorité compétente concernée", so for those sectors the
CSSF is also the recipient, and nothing read it that way: a bank's incident page,
reminder e-mail and documents named the ILR through SERIMA.

Since 2026-10-29 each entry says it receives the notification
(`receivesNotification`), and `resolveIncidentRecipients` applies it. Banking and
financial market infrastructures route to the CSSF automatically. Digital
infrastructure and ICT service management show the CSSF as a condition to check,
because Art. 3 gives it only "les activités qui tombent sous la surveillance de la
Commission de surveillance du secteur financier", which an organisation does not
record. The CSSF's own channel is still not asserted (see "Open items"): the
surfaces say that no channel is verified and never offer a bank SERIMA, which is
the ILR's. The entries were re-read against the Art. 3 rows above and stand as
they were.

## Open items: not read in a primary source

<!-- meta: theme=registration,incident,framework; type=lead; date=2026-10-28; surfaces=docs; guard=none -->

Nothing below feeds a configuration. Each is left out of the product until read.

- **The CSSF's own channel** for registering and notifying under the NIS 2 act,
  for the entities in its remit. The CSSF site's search for "NIS2" returned two
  results on 2026-10-28, neither a procedure. The product names the CSSF as the
  competent authority for its remit (Art. 3) and asserts no channel.
- **The text of the two ILR draft regulations** (CP/N26/1 on the notification of
  measures, CP/N26/2 on incident notification): the consultation PDFs were not
  opened. No deadline, format or significance threshold from them is asserted.
- **The four ILR templates** of 2026-08-03: listed, not opened.
- **Whether CSSF-supervised entities use the ILR self-registration form.** Not
  asserted either way.
- **The ILR's FAQ and "scope and field of application" pages**: not read.
- **Any count of entities in scope**: none asserted.

## The quotes behind lu.yaml, each read in the Mémorial A n° 225 (2026-10-29)

<!-- meta: theme=statute,incident,framework,sanctions; type=reference; date=2026-10-29; surfaces=prompt,data; guard=packages/regulatory-data/test/nis2-mappings-loader.test.ts -->

`lu.yaml` carries a `text_local` quote for each article it maps, and the
loader test now requires every one of them to be in this record word for
word, as for SI, AT and GR. Fourteen of the twenty-six already were, once
the straight and typographic apostrophes and the two forms of the ellipsis
are read as one. The nine below were not: each part was read in the signed
Mémorial A n° 225 du 6 mai 2026 (the same PDF as above) and is recorded here
as `lu.yaml` quotes it, the ellipses marking what the quote leaves out.

One quote was wrong, not just missing: the Art. 14(4) quote joined points 3°
and 4° and dropped the « 4° » between them. It now reads as the act does.

| What | Where | Verbatim (official) | Status |
|---|---|---|---|
| Supply-chain risk assessments to take into account | Art. 12, paragraphe 4 | « les entités soient tenues de prendre en compte les résultats des évaluations coordonnées des risques pour la sécurité des chaînes d’approvisionnement critiques […] » | verified |
| Incident notification | Art. 14, paragraphe 1er | « Les entités essentielles et importantes notifient, sans retard injustifié, à l’autorité compétente concernée, conformément au paragraphe 4, tout incident ayant un impact important sur leur fourniture des services visé au paragraphe 3, ci-après « incident important ». […] L’autorité compétente transmet la notification au CSIRT concerné et au point de contact unique dès qu’elle la reçoit. » | verified |
| Incident notification | Art. 14, paragraphe 4, points 1° et 2° | « sans retard injustifié et en tout état de cause dans les vingt-quatre heures après avoir eu connaissance de l’incident important, une notification préliminaire […] sans retard injustifié et en tout état de cause dans les soixante-douze heures après avoir eu connaissance de l’incident important, une notification d’incident » | verified |
| Incident notification | Art. 14, paragraphe 4, points 3° à 5° | « à la demande d’un CSIRT ou, selon le cas, de l’autorité compétente, un rapport intermédiaire sur les mises à jour pertinentes de la situation ; 4° un rapport final au plus tard un mois après la présentation de la notification d’incident visée au point 2° » | verified |
| Certification schemes the authority may prescribe | Art. 15 | « Afin de démontrer la conformité à certaines exigences visées à l’article 12, l’autorité compétente peut prescrire, par voie de règlement […] » | verified |
| Jurisdiction | Art. 16 | « Les entités relevant du champ d’application de la présente loi sont considérées comme relevant de la compétence du Grand-Duché de Luxembourg lorsqu’elles y sont établies, à l’exception des cas suivants : » | verified |
| Domain-name registration data: access requests answered within 72 hours | Art. 18 | « répondent sans retard injustifié et, en tout état de cause, dans un délai de soixante-douze heures après réception de toute demande d’accès. » | verified |
| Supervision of essential entities: effective, proportionate, dissuasive | Art. 22 | « Les mesures de supervision ou d’exécution imposées aux entités essentielles à l’égard des obligations prévues par la présente loi doivent être effectives, proportionnées et dissuasives, compte tenu des circonstances de chaque cas. » | verified |
| No double fine with the GDPR for the same conduct | Art. 24 | « les autorités compétentes n’imposent pas d’amende administrative au titre de l’article 26 pour une violation visée au paragraphe 1er et découlant du même comportement que celui qui a fait l’objet d’une amende administrative au titre de l’article 58, paragraphe 2, point i), du règlement (UE) 2016/679 […] » | verified |

The six `document_context` lines of `lu.yaml` (2026-10-29) restate only
facts of this file: the incident section (Art. 14(1), (3) and (4), SERIMA),
the registration section (Art. 11(4), the ILR's deadline), the measures
section (Art. 12, the ILR's annual deliverables), Art. 13 and the penalties
section (Art. 25(1), 26(4), (5) and (7)).

## What the scope check says on public administration (2026-11-05)

<!-- meta: theme=scoping; type=scope-error; date=2026-11-05; surfaces=data,prompt; guard=packages/regulatory-data/test/national-size-tests.test.ts,apps/ai-service/test/auto-scoping-national-rules.test.ts -->

The engine gave a regional or local entity the class important, where this file
reads every public administration entity as essential. It now gives that class at
every level, with the sentence that the text does not settle whether a given
commune meets the criteria. The quick diagnostic already routed every level to the
central reading for that reason.

## Art. 22(5): the ban opens only after ineffective measures and a missed deadline (read 2026-11-19)

<!-- meta: theme=sanctions; type=law-misread; date=2026-11-19; surfaces=data; guard=apps/web/test/management-ban-keeps-its-conditions.test.ts,packages/regulatory-data/test/nis2-mappings-loader.test.ts -->

Read in the Mémorial A n° 225 of 6 May 2026 (the gazette PDF named at the top
of this file), page A 225 - 16 and 17, Art. 22(5) whole.

| Fact | Where | Verbatim (official) | Status |
|---|---|---|---|
| The condition: measures of paragraph 4 ineffective, a deadline, the deadline missed | Art. 22(5), first and second sentences | "Lorsque les mesures d’exécution adoptées en vertu du paragraphe 4, points 1° à 4° et point 6°, sont inefficaces, les autorités compétentes peuvent fixer un délai dans lequel l’entité essentielle est invitée à prendre les mesures nécessaires pour pallier les insuffisances ou satisfaire aux exigences de ces autorités. Si la mesure demandée n’est pas prise dans le délai imparti, les autorités compétentes ont le pouvoir :" | verified |
| Only until the entity complies | Art. 22(5), after 2° | "Les suspensions ou interdictions temporaires imposées au titre du présent paragraphe sont uniquement appliquées jusqu’à ce que l’entité concernée prenne les mesures nécessaires pour remédier aux insuffisances ou se conformer aux exigences de l’autorité compétente à l’origine de l’application de ces mesures d’exécution." | verified |
| Never public administration | Art. 22(5), last sentence | "Les mesures d’exécution prévues au présent paragraphe ne peuvent pas être appliquées aux entités de l’administration publique qui relèvent de la présente loi." | verified |

What changed the same day: the summary of `lu.yaml` for Art. 22 said the
suspension and the ban « is sought from the président du Tribunal
d'arrondissement de Luxembourg (Art. 22(5)) », with no condition. Art. 22(5)
now has its own entry, which quotes the condition and says it. The English
page already said « if its earlier measures have not worked ».
