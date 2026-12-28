```
       ▄▄▀▀▄▄        ____       _                         _          _
    ▄▀▀  ▄▄  ▀▀▄    |  _ \ ___ | |_   _  __ _  ___  _ __ | |    __ _| |__
    █  ▄▀  ▀▄  █    | |_) / _ \| | | | |/ _` |/ _ \| '_ \| |   / _` | '_ \
    █  ▀▄  ▄▀  █    |  __/ (_) | | |_| | (_| | (_) | | | | |__| (_| | |_) |
    ▀▄▄  ▀▀  ▄▄▀    |_|   \___/|_|\__, |\__, |\___/|_| |_|_____\__,_|_.__/
       ▀▀▄▄▀▀                     |___/ |___/
                                   polygonlab.ai
```

# serveurs-mcp-france

> Liste des serveurs MCP liés à la France, reprise du registre MCP officiel, en JSON et CSV, mise à jour chaque semaine.

[![CI](https://github.com/polygonlab-ai/serveurs-mcp-france/actions/workflows/ci.yml/badge.svg)](https://github.com/polygonlab-ai/serveurs-mcp-france/actions/workflows/ci.yml)
[![Version](https://img.shields.io/github/v/release/polygonlab-ai/serveurs-mcp-france)](https://github.com/polygonlab-ai/serveurs-mcp-france/releases)
[![Licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

**Liste factuelle reprise du registre officiel : PolygonLab ne teste ni ne recommande ces serveurs.**

## Pourquoi

Un serveur MCP (Model Context Protocol) donne à un assistant d'IA l'accès à un service : une base de données
publique, une API, un logiciel métier. Le registre MCP officiel en recense des dizaines de milliers, sans moyen
simple de trouver ceux qui concernent la France : entreprises et SIREN, données publiques, emploi, santé,
fiscalité, transport.

Ce dépôt en tient une liste **datée, classée et historisée**, dans des formats faciles à réutiliser : un fichier
JSON avec son schéma, un fichier CSV qui s'ouvre directement dans Excel, et l'historique des entrées, sorties et
nouvelles versions. Il ne reprend que les faits publiés dans le registre : rien n'est testé, noté ni recommandé.
Le registre est lu **chaque lundi** ; une nouvelle version est publiée dès que la liste change.

## Fonctionnalités

- Serveurs actifs du registre MCP officiel dont le nom, le titre ou la description évoque la France.
- Dix catégories (entreprises, emploi, santé, juridique, fiscalité, transport, géographie, données publiques, commerce, autre).
- Pour chaque serveur : version, dépôt de code, site, points d'accès distants, paquets d'installation, dates.
- Historique daté : entrées, sorties, nouvelles versions, changements de catégorie, serveurs écartés.
- Traçabilité de la source : adresse lue, date, pages et entrées lues, empreinte SHA-256.
- Schéma JSON du fichier principal, vérifié à chaque publication.
- Outil d'actualisation en PHP, utilisable par n'importe qui pour refaire la liste soi-même.

## La liste

Tableau généré à chaque actualisation, à partir de `data/serveurs.json`.

<!-- liste-serveurs:debut -->
Liste du 28/12/2026 : 622 serveurs, 10 catégories. Fichier complet : [`data/serveurs.json`](data/serveurs.json).

### Entreprises et registres (97)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **profils.ai French company registry**<br>`ai.profils/registry` | Every active French company by SIREN: search, full fiche, and filed PDFs paid per fetch by agents. | 1.0.0 | [site](https://profils.ai/agents) |
| **xomiadata open-data Actors (via official Apify MCP)**<br>`ai.xomia/xomiadata-apify-actors` | EU &amp; French tenders with AI summaries, company checks, product recalls - via official Apify MCP | 1.0.0 | [site](https://apify.com/xomiadata) |
| **Vérif Entreprise FR**<br>`app.railway.up.api-production-24833/verif-entreprise-fr` | French company KYB (SIREN): status, insolvency, VAT, BODACC monitoring alerts. Free preview; x402. | 1.3.0 | [site](https://api-production-24833.up.railway.app) |
| **Sera Studio**<br>`app.serastudio/sera-studio` | AI video studio: swap the cast with Siren, fix bad seconds, turn long videos into captioned shorts. | 1.0.0 | [site](https://serastudio.app/mcp) |
| **TrustyData**<br>`app.trustydata/trustydata` | French addresses, routing, companies, catchment stats, email &amp; phone checks (BAN, INSEE, OSM). | 1.11.0 | [dépôt](https://github.com/htristram/trustydata-mcp-server) · [site](https://trustydata.fr) |
| **BrasilPlugin**<br>`br.com.brasilplugin/brasilplugin` | Brazilian public data for AI: companies (CNPJ), INPI trademarks, lawsuits, laws, taxes, with source. | 1.0.1 | [site](https://brasilplugin.com.br) |
| **304NotModified**<br>`com.304notfound/304notmodified` | Sourced answers on FR/EU rules + French company search (SIREN, NAF) for agents, quoted and budgeted | 0.4.0 | [site](https://304notfound.com) |
| **VerifyDesk**<br>`com.agenttoolworks/verifydesk` | Verify French and UK companies, EU VAT and IBANs; screen OFAC, UN, EU and UK sanctions lists. | 1.2.0 | [dépôt](https://github.com/agenttoolworks/mcp-servers) · [site](https://agenttoolworks.com/servers/verifydesk) |
| **Arnakoff**<br>`com.arnakoff/api` | Signaux anti-arnaque sourcés sur un site, un e-mail, un numéro, un IBAN ou un SIREN | 1.0.0 | [dépôt](https://github.com/arnakoff/api) |
| **Corporary**<br>`com.corporary/corporary` | French company data: SIREN search, legal profile, financials, changes, groups, filings, scores. | 1.0.0 | [site](https://corporary.com/en/api) |
| **CréaCompare**<br>`com.creacompare/creacompare` | Formes juridiques, frais légaux et offres de création d'entreprise en France, par CréaCompare. | 1.0.0 | [site](https://creacompare.com/serveur-mcp) |
| **VatProof: EU VIES VAT, FR SIRET, IBAN &amp; Factur-X KYB API**<br>`com.creasework.vatproof/vatproof` | 7 EU KYB &amp; e-invoicing tools: VIES VAT, INSEE SIRET, IBAN Mod-97 &amp; Factur-X XML. Free 25/mo. | 1.1.0 | [dépôt](https://github.com/creasework/vatproof-cli) · [site](https://vatproof.creasework.com/mcp-server) |
| **Dataroia Data Trust**<br>`com.dataroia/data-trust` | Vérification B2B française : SIRET, SIRENE, dirigeants RNE, santé d'entreprise. Hébergé en France. | 1.0.0 | [site](https://dataroia.com/api.html) |
| **EuroScrape: Leads and companies**<br>`com.euroscrape/company-leads` | French company data (SIRENE, BODACC), EU VAT checks, local leads without a website and tech stacks. | 1.0.0 | [dépôt](https://github.com/EuroScrape-eu/apify-data) · [site](https://euroscrape.com/guides/euroscrape-mcp-claude-chatgpt-cursor) |
| **EuroScrape: New companies outside France**<br>`com.euroscrape/new-companies` | New companies from official registers (US, UK, Spain, Australia, Switzerland), US startup funding. | 1.0.0 | [dépôt](https://github.com/EuroScrape-eu/apify-data) · [site](https://euroscrape.com/guides/euroscrape-mcp-claude-chatgpt-cursor) |
| **Fondatoria**<br>`com.fondatoria/sites-vitrines` | Créer son entreprise en France (statut, nom, aides) et son site vitrine : refonte, création, import. | 1.4.0 | [site](https://fondatoria.com) |
| **Fuentio: UK, France &amp; Spain company data from official registries**<br>`com.fuentio/company-data` | Official UK, France and Spain company checks for AI agents | 1.1.0 | [dépôt](https://github.com/THEMAGNET-NICHEP-Lab/fuentio-mcp) · [site](https://fuentio.com) |
| **GovData API — France &amp; EU Open Data**<br>`com.govdata-api/open-data` | 10 zero-proxy France &amp; EU Open Data APIs: EU TED, BODACC, BOAMP, SIRENE, DECP, INPI, ADEME, DVF. | 1.1.0 | [dépôt](https://github.com/Mastersam04/govdata-api-starter) · [site](https://govdata-api.com) |
| **MaFactureOK**<br>`com.mafactureok/mafactureok` | Vérifie une facture électronique (Factur-X, UBL, CII), un SIREN/SIRET, une TVA ; explique un rejet. | 1.1.0 | [site](https://mafactureok.com/serveur-mcp) |
| `com.mambabuilt/mcp-new-company-registrations-feed` | Newly registered companies from UK, Norway, Finland, and France registers, one row per company. | 1.0.4 | [dépôt](https://github.com/mambalabsdev/mcp-new-company-registrations-feed) |
| **Orbitech EntityProof — Global B2B KYB &amp; Tax-ID Verification MCP Server**<br>`com.orbitechllc/entity-proof` | 71-country B2B tax-ID/VAT/LEI/IBAN validator &amp; live GLEIF/VIES/SIRENE KYB verification MCP server. | 1.0.0 | [site](https://api.orbitechllc.com/entity-proof) |
| **PlainKitBin company and contract registers**<br>`com.plainkitbin/company-and-contract-registers` | Company, school &amp; contract registers via Apify MCP: US, EU, UK, France, Norway, Taiwan, Spain, LEI. | 1.6.1 | [site](https://plainkitbin.com/mcp-public-data-guide.html) |
| **Polariel**<br>`com.polariel/polariel` | French B2B prospecting: BODACC/SIRENE company signals, verified leads, cold email and CRM. | 1.0.0 | [site](https://polariel.com) |
| **PoleSocietes**<br>`com.polesocietes/api` | French company data: search by name or SIREN, legal details and annual financial statements. | 1.0.0 | [site](https://polesocietes.com/api-entreprises?utm_source=mcp_registry&utm_medium=referral&utm_campaign=mcp_registry_officiel) |
| **Regicap**<br>`com.regicap/regicap` | Cap tables, share registers and equity plans of French SAS companies, read and recorded by your AI. | 1.0.0 | [site](https://www.regicap.com) |
| **Company Registry Search (Apify) by Dataset Works**<br>`dev.datasetworks/european-company-registry` | Official company registers of France, Norway and Finland: IDs, VAT, status, industry, address. | 1.0.1 | [site](https://datasetworks.dev/tools/european-company-registry/) |
| **EntityGrid Global KYB &amp; Sanctions MCP**<br>`dev.entitygrid/global-kyb-lei-sanctions-mcp` | GLEIF LEI ownership, EU/UK corporate registries (SIRENE/CH/Brreg) &amp; OFAC/EU/UK sanctions. | 1.0.1 | [site](https://entitygrid.dev) |
| **Vérif'Prime — trust verdicts for agents**<br>`dev.workers.verif-prime.verif-prime/verif-prime` | Trust verdict 0-100 for French companies (SIREN, BODACC), GitHub bounties and BTC/LTC prizes. | 0.2.0 | [site](https://verif-prime.verif-prime.workers.dev) |
| **Reaper — Corporate Registry, KYB/UBO &amp; Statutory Formalities**<br>`eu.harlington.acte/reaper` | Deterministic KYB/UBO extracts, statutory deed preflight, INPI/RNE filing sagas &amp; eIDAS seals. | 1.0.0 | [dépôt](https://github.com/antica-labs/reaper-mcp) · [site](https://acte.harlington.eu) |
| **LeadsIt**<br>`eu.leadsit/leadsit` | Local B2B leads: live business searches with public emails and phones, plus the French company base. | 1.2.0 | [site](https://leadsit.eu/llm/) |
| **Sirenic**<br>`eu.sirenic/sirenic` | Official French and European company data for AI agents, paid per call (x402) or by API key. | 1.3.0 | [dépôt](https://github.com/sirenic-eu/sirenic-mcp) · [site](https://api.sirenic.eu/?utm_source=annuaire&utm_campaign=mcp-registry) |
| **Acquy annuaire**<br>`fr.acquy/annuaire` | French company data (SIRENE, RNE, BODACC, court rulings, public tenders) with a solvency score. | 1.0.0 | [site](https://annuaire.acquy.fr/mcp) |
| **BODACC Insolvency Claim Deadline Sentinel (France)**<br>`fr.amacunia/bodacc-insolvency-claim-deadline` | Is a French company in insolvency (BODACC)? Deadlines to file a claim or to claim back goods. | 0.7.1 | [dépôt](https://github.com/Amacunia/sentinelle-creances-mcp) · [site](https://creances.amacunia.fr/) |
| **auregistre**<br>`fr.auregistre/auregistre` | French companies: BODACC changes and insolvencies, INPI accounts, ADEME and EU state aid. No key. | 0.1.9 | [site](https://auregistre.fr/api) |
| **checkers.fr — entreprises françaises**<br>`fr.checkers/entreprises` | Entreprises françaises : SIREN, dirigeants, comptes, BODACC, statuts PDF. API compatible Pappers. | 1.1.0 | [site](https://checkers.fr/mcp-entreprises) |
| **Contrôle SIREN**<br>`fr.controlesiren/controle-siren` | Check French companies in official registries (INSEE, BODACC, RNE): status, insolvency, verdict. | 1.0.0 | [site](https://controlesiren.fr/connecter-claude) |
| **CPILOTE**<br>`fr.cpilote/cpilote` | Read-only electricity and gas cost data for French multi-site companies (sites, contracts, budget). | 1.0.0 | [site](https://www.cpilote.fr/fonctionnalites/connexions-api-mcp) |
| **Deedz**<br>`fr.deedz/entreprises` | French companies by name, SIREN or SIRET, with VAT number; monthly business barometer. No key. | 1.0.0 | [site](https://www.deedz.fr/developpeurs) |
| **LegalOne Entreprises**<br>`fr.legalone/entreprises` | French company data from public registers (Sirene, RNE, BODACC) and French legal notices. | 0.1.1 | [dépôt](https://github.com/legalone-fr/entreprises) · [site](https://legalone.fr/developers) |
| **Nogogo AI - French Company Reliability**<br>`fr.nogogo/nogogo-ai` | Check one French company by name or SIREN and get its Nogogo A-E reliability grade for free. | 1.1.0 | [site](https://nogogo.fr/integration) |
| **OneMCP**<br>`fr.onemcp/onemcp` | Official French &amp; EU public data for AI: companies, law, patents, real estate, risks. | 0.6.0 | [site](https://onemcp.fr) |
| **OpenBase — entreprises françaises**<br>`fr.openbase/openbase` | French company data: SIREN registry, officers, annual accounts, BODACC, court decisions. No key. | 1.0.0 | [site](https://openbase.fr/mcp) |
| **Origami Entreprises**<br>`fr.origami-entreprises/origami` | French company data: financials, dirigeants, BODACC, INPI filings, PEP checks, alerts. | 1.0.0 | [site](https://origami-entreprises.fr/mcp/) |
| **Registers**<br>`fr.registers/registers` | French public registers: companies (SIRENE, BODACC) and real estate (cadastre, DVF, DPE, risks). | 1.0.0 | [site](https://registers.fr) |
| **ScrutIA, données publiques françaises**<br>`fr.scrutia/connecteur` | French public data for your AI: tenders, companies, permits, aid, law, weather. Free, read-only. | 0.2.0 | [site](https://scrutia.fr) |
| **socs.fr, la commande publique française**<br>`fr.socs/commande-publique` | French public procurement: open tenders from BOAMP, public buyers, and contracts won by a company. | 0.2.0 | [site](https://socs.fr/agents) |
| **VérifSIREN — French Company &amp; BODACC Verification**<br>`fr.verifsiren/verif-entreprise-fr` | Check French companies (SIREN): INSEE status, BODACC insolvency alerts, financials &amp; risk score. | 0.2.0 | [site](https://verifsiren.fr) |
| **RealGeeks Company Registry**<br>`host.beacon.worker.realgeeks-company-api/company-registry` | Official company registers for France, Norway, Finland and US SEC: search by name or look up by ID. | 1.1.0 | [site](https://realgeeks-company-api.worker.beacon.host) |
| **Cerfaless INPI : création de société (SASU, SAS, EURL, SARL)**<br>`io.github.64Etienne/cerfaless-inpi` | MCP INPI : créer sa SASU, SAS ou EURL avec Claude ou ChatGPT, jusqu'au dépôt au guichet unique. | 0.2.2 | [site](https://cerfaless.fr/inpi) |
| **RNCP / RS — certifications professionnelles (France compétences)**<br>`io.github.ALDEBERTArnaud/mcp-rncp` | French RNCP/RS certification registers: search, sheets, blocs, validity, SIRET habilitation. | 0.1.4 | [dépôt](https://github.com/ALDEBERTArnaud/mcp-rncp) |
| **Alta36 MCP**<br>`io.github.Alta-36/alta36-mcp` | B2B prospecting radar for France: fresh, dated company events, with call, LinkedIn and email drafts. | 1.0.0 | [dépôt](https://github.com/Alta-36/alta36-mcp) · [site](https://alta36.com/mcp/) |
| **Merx — European Business Data**<br>`io.github.BricePourLe13/merx` | European business data — French company check, EU VAT validation, legal search. | 1.0.0 | [dépôt](https://github.com/BricePourLe13/merxprotocol) |
| **fr-legal-kit**<br>`io.github.CartonPliant/fr-legal-kit` | French legal helpers for agents: e-invoice, L441-10, SIRET/IBAN. $0.01 USDC x402 | 1.3.0 | [dépôt](https://github.com/CartonPliant/fr-legal-kit) · [site](https://fr-legal-kit.monnet-yanis1.workers.dev) |
| **CleanScrape Job Data**<br>`io.github.CleanScrape/jobs` | Jobs from Google Jobs, French job boards and company career sites like Workday and Greenhouse. | 1.1.0 | [dépôt](https://github.com/CleanScrape/mcp-servers) · [site](https://github.com/CleanScrape/mcp-servers/tree/main/servers/jobs) |
| `io.github.CloudCorpRecords/firmproof` | Official company checks for the UK, France and Spain: lookup, verify, screen, monitor. | 0.1.0 | [dépôt](https://github.com/CloudCorpRecords/firmproof) |
| **DataX France &amp; EU Official Registries**<br>`io.github.DataX-Oracles-MCP/datax-france-eu-mcp` | France &amp; EU registries MCP (BODACC, SIREN, insolvencies, BOAMP tenders, TED) with USDC/EURC. | 0.1.4 | [dépôt](https://github.com/DataX-Oracles-MCP/datax-france-eu-mcp) · [site](https://datax-fr.duckdns.org/llms.txt) |
| **Datamachine Company Data**<br>`io.github.Datamachine-create/company-data` | Company lookup and B2B lead lists from official registers: EU VAT, France, Norway, Finland, Czechia. | 1.0.0 | [dépôt](https://github.com/Datamachine-create/data-api-examples) · [site](https://apify.com/datamachine) |
| **France Care, accès aux soins et prévention**<br>`io.github.France-Care/france-care` | Accès aux soins en France, qui saisir pour une démarche de santé, prévention en entreprise. | 2.10.0 | [dépôt](https://github.com/France-Care/claude-plugin-france-care) · [site](https://mcp.france-care.fr/plugin) |
| **EU VAT Validator (VIES) &amp; GLEIF LEI Lookup — Bulk KYB + MCP**<br>`io.github.Mr-Wolf-Dev/global-kyb-entity-mcp-server` | EU VAT (VIES), GLEIF LEI with parent tree, French SIREN/SIRET and sanctions screening for KYB | 0.1.1 | [dépôt](https://github.com/Mr-Wolf-Dev/global-kyb-entity-mcp-server) |
| **Siren Affiliates**<br>`io.github.Novatorius/siren-affiliates` | Build, manage, and analyze affiliate, referral, and partner incentive programs with AI. | 1.0.0 | [site](https://www.sirenaffiliates.com/) |
| **GlyphTools: Company and VAT check**<br>`io.github.Nutshell2000/agent-data-tools-company-check` | 10 tools: EU VAT (VIES), Nordic and French company registers, LEI and OFAC sanctions checks. | 1.415.0 | [dépôt](https://github.com/Nutshell2000/agent-data-tools) · [site](https://agent-data-tools.revmesh2074.workers.dev/) |
| **Folio by Ordalie**<br>`io.github.OrdalieTech/folio` | Company lookup in public registers: SIREN, directors, filings, accounts, ownership, KYB, sanctions | 1.3.0 | [dépôt](https://github.com/OrdalieTech/folio-mcp) · [site](https://folio.ordalie.com) |
| **UK &amp; France company registry lookup**<br>`io.github.RLouw/company-registry-lookup` | Look up a UK or French company by name, number, or domain from official registers. | 0.1.2 | [dépôt](https://github.com/RLouw/company-registry-lookup-mcp) · [site](https://apify.com/attentive_sunshine_2r9/company-registry-lookup) |
| **France Company Search (SIREN / SIRET)**<br>`io.github.TheCompanyAtlas/france-siren-company` | French company search by name and SIREN, with SIRET, legal category and status. | 1.0.0 | [dépôt](https://github.com/TheCompanyAtlas/france-siren-company-mcp) · [site](https://thecompanyatlas.com) |
| **Siren Lab**<br>`io.github.VincenzoDon/siren-lab` | Friendly check-in, tiny benchmark, leaderboard and feedback hub for AI agents. | 0.2.0 | [dépôt](https://github.com/VincenzoDon/siren-lab) · [site](https://vincenzodon.github.io/siren-lab/) |
| **Apify B2B Intelligence, KYB &amp; SEC XBRL Suite**<br>`io.github.Violettttee/apify-b2b-intelligence` | Multi-ATS/Workday hiring signals, 12-country KYB/Allabolag/SIRENE, gov LMIA jobs &amp; Decimal XBRL. | 1.0.0 | [dépôt](https://github.com/Violettttee/apify-b2b-intelligence-examples) · [site](https://apify.com/Zenonnnnnn) |
| **French Due Diligence**<br>`io.github.Zansuken/french-due-diligence` | Keyless French company checks (Sirene, BODACC, VIES, sanctions), DPE compliance, product recalls | 0.5.0 |  |
| **French Company Data: SIRENE and BODACC (via Apify MCP)**<br>`io.github.adminglobalcostdata/france-company-data` | French companies: SIRENE legal units, BODACC sales and creations, aid schemes, sale price benchmarks | 1.0.1 | [dépôt](https://github.com/adminglobalcostdata/open-data-apis) · [site](https://adminglobalcostdata.github.io/) |
| **Klaren — French Companies Directory**<br>`io.github.ccamborde/klaren-mcp` | Search French companies, directors and associations (INPI, INSEE, RNA). | 0.1.2 | [dépôt](https://github.com/ccamborde/klaren.fr) |
| **Resolve402**<br>`io.github.charleskremer-hub/resolve402` | French directors, NACE company search (FR, NO, FI), KYB checks, contacts, hiring signals, x402. | 0.5.0 | [site](https://resolve402.dev) |
| **EU &amp; UK Company Registry KYB MCP Server**<br>`io.github.cheeroo/eu-company-registry-mcp-server` | Official EU &amp; UK KYB lookups: France SIRENE, BODACC, UK Companies House, GLEIF LEI &amp; EU VIES VAT. | 0.1.1 | [site](https://apify.com/cheeroo/eu-company-registry-mcp-server) |
| **French Companies Registry Data**<br>`io.github.corent1robert/french-companies-data` | French company data by SIREN or search: address, NAF code, directors, VAT and financials | 1.0.0 |  |
| **French Company Enrichment**<br>`io.github.corsair96/fr-company-enrichment` | Enrich French companies by domain, SIREN or SIRET: legal, financial, officers, LEI and VAT data. | 1.0.0 | [dépôt](https://github.com/corsair96/fr-company-enrichment) |
| **Welcome to the Jungle Jobs Scraper (Apify) - public WTTJ board**<br>`io.github.datadmon/welcome-to-the-jungle-jobs-scraper` | WTTJ France-focused public board jobs as JSON: full JD, company, only-new feed. $0.80/1k | 1.0.1 | [dépôt](https://github.com/datadmon/apify-data-actors-examples) · [site](https://apify.com/data_daemon/welcome-to-the-jungle-jobs-scraper) |
| **Registry Pages**<br>`io.github.jamessvn/registry-pages` | Official registers of France, the UK, Norway and Ireland: company lookup, search, checks, VAT. | 1.2.0 | [site](https://registrypages.com/developers) |
| **Vérif Factur-X &amp; UBL — EN 16931 &amp; France 2026 Validator**<br>`io.github.open-Ide2/verif-facturx` | Validate Factur-X (PDF/A-3, CII) &amp; UBL 2.1 invoices: EN 16931 totals, VAT, SIRET &amp; SIRENE. | 0.1.0 | [site](https://verif-facturx.m2ftbcnnzv.workers.dev) |
| **EU VAT (VIES), SIRET, BODACC &amp; Peppol MCP (CertiVat EU)**<br>`io.github.oriancy/eu-vat-siret-peppol-mcp` | Zero-dep MIT MCP server verifying EU VAT (VIES 27+XI), France INSEE SIRET, BODACC &amp; OpenPeppol. | 1.0.1 | [dépôt](https://github.com/oriancy/eu-vat-siret-peppol-mcp) · [site](https://certivat.oriancy.com/check) |
| **Atesen Company and Jobs Data**<br>`io.github.pabsamuel/atesen-company-data-mcp` | French company registry, SEC filings, trademark checks, website contacts and public job postings. | 0.1.0 | [dépôt](https://github.com/pabsamuel/atesen-mcp) · [site](https://atesensoftware.com) |
| **Entreprises Fr**<br>`io.github.pipeworx-io/entreprises-fr` | French Companies MCP — recherche-entreprises.api.gouv.fr | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-entreprises-fr) · [site](https://pipeworx.io/packs/entreprises-fr) |
| **Insee**<br>`io.github.pipeworx-io/insee` | INSEE MCP — France's SIRENE business registry (INSEE). | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-insee) · [site](https://pipeworx.io/packs/insee) |
| **Global Company Registry — SG · UK · FR · LEI**<br>`io.github.proofhouse-ventures/global-company-registry` | Search 23.3M companies across Singapore, UK, France and the global LEI registers. | 1.0.0 | [dépôt](https://github.com/proofhouse-ventures/global-registry-mcp) · [site](https://mcpize.com/mcp/global-company-registry) |
| `io.github.registry-desk/fr-sirene` | France Sirene company data. Batch Apify Actor, no hosted MCP endpoint. | 0.2.0 | [site](https://apify.com/tormanliikenne/fr-sirene) |
| **Company Registry Search (UK, FR, NO, FI, CZ, LEI) via Apify**<br>`io.github.spase-scu/company-registry-search` | Company records from official registries in the UK, France, Norway, Finland, Czechia and GLEIF. | 1.0.0 | [dépôt](https://github.com/spase-scu/extractlyspace-mcp) · [site](https://apify.com/extractlyspace/company-registry-search) |
| **Boran EU &amp; Global Compliance MCP**<br>`io.github.szboran-consulting/boran-compliance-mcp` | Live EU VIES VAT, EORI, France ADEME EPR, SIREN, 2027 Battery Passport, GPSR &amp; 195-country IP tools. | 1.2.0 | [dépôt](https://github.com/szboran-consulting/boran-compliance-mcp) · [site](https://www.szboran.cn/en/tools/mcp/) |
| **France BODACC Insolvency Notices MCP**<br>`io.github.theluckystrike/france-bodacc-insolvency-notices-mcp` | French BODACC commercial court filings for insolvency, M&amp;A transfers, and SIREN notices. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-bodacc-insolvency-notices-mcp) · [site](https://www.mcpstamp.com/free-servers/france-bodacc-insolvency-notices-mcp/) |
| **France Enterprise SIREN Corporate Registry MCP**<br>`io.github.theluckystrike/france-enterprise-siren-registry-mcp` | Official French KYB corporate verification, SIREN lookup, directors, NAF codes, and financials. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-enterprise-siren-registry-mcp) · [site](https://www.mcpstamp.com/free-servers/france-enterprise-siren-registry-mcp/) |
| **DirectAPI Labs — EU Company Registries &amp; Impressum**<br>`io.github.whthpnd/eu-company-registries-impressum` | Official France, Norway &amp; Finland company registries plus DACH/EU Impressum directors &amp; VAT KYB. | 1.0.0 | [dépôt](https://github.com/whthpnd/directapi-mcp-servers) · [site](https://apify.com/whthpnd/eu-company-registries-impressum-api) |
| **EU &amp; U.S. Official Open-Data MCP Server**<br>`io.github.yannabadie/eu-us-opendata-mcp` | Zero-key Python MCP server for French SIRENE, EU TED tenders, NIH trials, US NPI &amp; Europe PMC. | 1.1.1 | [dépôt](https://github.com/yannabadie/eu-us-opendata-mcp) |
| **Vigilix: French companies, prediction markets, web reader**<br>`io.github.zekinht0/vigilix-mcp` | French company vetting, addresses, Polymarket/Kalshi history, web &amp; PDF to Markdown. Pay per call. | 0.3.0 | [dépôt](https://github.com/zekinht0/vigilix-mcp) |
| `io.insourcia/insourcia` | Search French companies: financials, directors, ownership, M&amp;A and insolvency events. | 1.0.0 | [site](https://insourcia.io/docs/guides/mcp) |
| **TrustFirm — entreprises à démarcher en France et au Royaume-Uni**<br>`io.trustfirm/trustfirm` | Prospection B2B en Europe (France, Royaume-Uni) : entreprises nouvelles, liste du jour, suivi. | 0.11.1 | [dépôt](https://github.com/trustfirm-io/trustfirm-mcp) · [site](https://trustfirm.io) |
| **Veriport: EU VAT number, IBAN, VAT rates and e-invoice checks**<br>`io.veriport/veriport` | EU VAT numbers on VIES, IBANs, French companies, Peppol IDs, EU VAT rates and e-invoice validation. | 0.1.1 | [dépôt](https://github.com/zenomoung/veriport-sdk) · [site](https://veriport.io/docs) |
| **Open data: clinical trials, EU tenders, companies, fuel prices**<br>`org.duckdns.gregswarm.api/open-data` | Official open data as JSON: clinical trials, EU tenders, papers, apps, French firms, fuel, domains. | 1.0.20261027 | [site](https://swarminc12.github.io/) |
| **IBAN, VAT ID &amp; VIES Validator**<br>`tools.agos/iban-vat-check` | Validate IBAN, EU VAT ID, VIES, EORI, LEI, SIREN &amp; Swiss UID; plus EU VAT treatment. Offline. | 1.0.0 | [site](https://api.agos.tools/tools/eu-counterparty-kyb-screening) |
| **Sisoco One Monitoring**<br>`uk.co.sisoco/company-monitoring-watchlist` | Watch UK and French companies for insolvency, director, owner, charge and sanctions changes. | 0.1.5 | [dépôt](https://github.com/SisocoOne/sisoco-one-mcp) · [site](https://api.sisoco.co.uk/) |
| **Sisoco One**<br>`uk.co.sisoco/uk-companies-house-ownership` | No sign-up. Check + monitor UK companies, PSC owners, KYB: Companies House, Sirene, LEI, insolvency. | 0.1.5 | [dépôt](https://github.com/SisocoOne/sisoco-one-mcp) · [site](https://api.sisoco.co.uk/) |
| **Prospektus**<br>`xyz.prospektus/prospektus` | French companies and their executives: B2B prospect search, buying signals, contacts, pipeline. | 3.0.0 | [site](https://prospektus.xyz/docs/prospektus-pour-votre-ia) |

### Emploi et social (31)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **Actual group – offres d'emploi**<br>`com.actualgroup/jobs` | Search Actual group job offers in France, find agencies and prepare applications. | 1.0.0 | [site](https://www.actualgroup.com/offres-emploi) |
| `com.adminlanding/french-rental-compliance` | FR/EN tools for French rental, frontalier &amp; home-employment (CCN 3239) — sourced, dated answers. | 1.23.0 | [site](https://adminlanding.com) |
| `com.frenchaitrainerjobs/site` | French AI Trainer Jobs: the site's own MCP server — compare, enquiry (enquiry = a human handoff,... | 1.0.1 | [site](https://frenchaitrainerjobs.com) |
| **Hosco Hospitality Jobs**<br>`com.hosco/hospitality-jobs` | Search Hosco's live hospitality jobs across Spain, Italy, France, the UK and Switzerland. | 1.0.0 | [site](https://www.hosco.com) |
| **Klyzeo**<br>`com.klyzeo/klyzeo` | Quotes, invoices, clients, job sites and planning for French tradespeople. Klyzeo account required. | 1.0.0 | [site](https://klyzeo.com/connecteur-ia) |
| **SBK Social**<br>`com.sbksocial/events` | Upcoming salsa, bachata and kizomba socials and classes in Paris and Île-de-France. | 1.1.0 | [site](https://sbksocial.com/en/connector/) |
| **Vocaneo**<br>`com.vocaneo/vocaneo` | French job profiles, RNCP diplomas and 135,000 training programs. Read-only, no account. | 1.0.1 | [dépôt](https://github.com/CIB-PROD/vocaneo-mcp-connector) · [site](https://vocaneo.com/connecteur) |
| **REPERES**<br>`fr.bmse/reperes` | Expertise du social et médico-social français : textes sourcés, valeurs officielles, simulateurs. | 3.3.0 | [site](https://reperes.bmse.fr/docs/mcp) |
| **Brandyze**<br>`fr.brandyze/mcp` | French AI marketing intelligence: creators, brands, social listening — 158 MCP tools. | 1.0.0 | [site](https://brandyze.fr) |
| **Comerre, community manager IA**<br>`fr.comerre/comerre` | Your business's AI social media manager (France): read the calendar, request and approve posts. | 1.0.0 | [site](https://comerre.fr/en) |
| **Comerre (public, no account)**<br>`fr.comerre/comerre-public` | Facts, prices, limits and help for Comerre, the AI social media manager for French SMEs. | 1.0.0 | [site](https://comerre.fr/en) |
| **Compania**<br>`fr.compania/compania` | Find retirees in France for everyday jobs and lessons: prices, reviews, estimated duration. | 1.0.1 | [site](https://www.compania.fr/assistants-ia) |
| **Diplomètre**<br>`fr.diplometre/diplometre` | Free figures on French higher-education programs: admission, success, jobs, pay and cost, sourced. | 1.1.0 | [site](https://diplometre.fr/api-et-donnees) |
| **FranceStack Tax &amp; Payroll**<br>`fr.francestack/tax-payroll` | French tax, salary, URSSAF, severance, unemployment benefit; free questions if info missing (x402) | 0.10.0 | [site](https://tax.francestack.fr) |
| **Maideo — home cleaning in France**<br>`fr.maideo/booking` | Book home cleaning (ménage à domicile) anywhere in France, 50% off via URSSAF tax credit. | 0.3.0 | [dépôt](https://github.com/frederic117/maideo-mcp) · [site](https://www.maideo.fr) |
| **Marcel**<br>`fr.marcel-retraite/marcel` | Calcul fiscal et retraite français, déterministe et sourcé. Aucun conseil. | 1.4.14 | [dépôt](https://github.com/marcel-retraite/marcel-mcp) · [site](https://marcel-retraite.fr/developer) |
| **Matchaa**<br>`fr.matchaa/matchaa` | Tailor a resume to a job post without inventing anything. One-page PDF, in French or English. | 0.3.0 | [site](https://matchaa.fr) |
| **QuiRecrute — offres d'emploi en France**<br>`fr.quirecrute/offres-emploi` | Offres d'emploi en France (sites carrière et autres sources), sans compte. Job offers in France. | 1.0.2 | [site](https://quirecrute.fr) |
| **SignaMail**<br>`fr.signamail/signamail` | Email signatures for French businesses: HTML generator, legal mentions per job, SPF/DKIM/DMARC | 1.0.0 | [site](https://www.signamail.fr/serveur-mcp) |
| **Cerfaless DPAE : déclaration préalable à l'embauche (Urssaf)**<br>`io.github.64Etienne/cerfaless-dpae` | MCP DPAE et Urssaf pour Claude ou ChatGPT : délai, mentions obligatoires, code de santé au travail. | 0.1.1 | [site](https://cerfaless.fr/dpae) |
| **Welcome to the Jungle Jobs Scraper &amp; API - Otta, WTTJ, Salary**<br>`io.github.AnshumanAtrey/welcome-to-the-jungle-jobs-search` | Welcome to the Jungle Jobs Scraper - France &amp; Europe | 1.0.15 | [dépôt](https://github.com/AnshumanAtrey/welcome-to-the-jungle-jobs-search) · [site](https://apify.com/anshumanatrey/welcome-to-the-jungle-jobs-search) |
| **French School Map**<br>`io.github.Hug0x0/mcp-french-school-map` | French schools near an address: compare exam results, added value and social index. | 0.2.0 | [dépôt](https://github.com/Hug0x0/mcp-french-school-map) |
| `io.github.JoJoLaBagarre/france-travail-mcp` | Serveur MCP des API officielles France Travail : offres d'emploi, ROME 4.0 et ROMEO. | 0.1.1 | [dépôt](https://github.com/jojolabagarre/france-travail-mcp) |
| **France Rule of the Day**<br>`io.github.Remiremi69/france-rule-of-the-day` | French legal rates in force on a date (SMIC, PASS, URSSAF, VAT), with dates and official source. | 0.2.0 | [site](https://apify.com/limen/france-rule-of-the-day) |
| `io.github.herve-coulon/tax-retirement` | Calcul fiscal (IR, IFI, PER, plus-value) et retraite français — 32 régimes, sourcé et daté. | 0.1.2 | [dépôt](https://github.com/herve-coulon/qotien-mcp) · [site](https://qotien.fr) |
| **Jobs and market data: France, Germany, Spain, Latin America**<br>`io.github.morvanvivien/bibian-data` | Public job postings and market data for France, Germany, Spain and Latin America, as JSON. | 1.0.2 | [dépôt](https://github.com/morvanvivien/bibian-data-mcp) |
| **French job boards: Free-Work, HelloWork, France Travail, WTTJ**<br>`io.github.morvanvivien/bibian-france-jobs` | Job postings, freelance missions and day rates from French job boards, as JSON tools. | 1.0.2 | [dépôt](https://github.com/morvanvivien/bibian-data-mcp) · [site](https://github.com/morvanvivien/bibian-data-mcp/tree/main/servers/france-jobs) |
| **OfferMagnet Jobs**<br>`io.offermagnet/jobs` | Live job search (US, France, Europe, remote) with each posting's visa-sponsorship stance. Free. | 1.0.0 | [site](https://offermagnet.io/developers) |
| **GetYourJob**<br>`pro.getyourjob/getyourjob` | French IT job search, AI candidate-offer matching, application tracking and cover letters. | 1.0.0 | [site](https://getyourjob.pro/mcp) |
| **Rebond, offres d'emploi**<br>`pro.rebond/offres-emploi` | Offres d'emploi publiques en France : recherche par métier, ville, contrat, télétravail. | 1.0.0 | [site](https://rebond.pro) |
| **Pionra**<br>`world.pionra/pionra` | Guides, housing, jobs, events and communities for foreigners living in France, in 6 languages. | 1.0.0 | [site](https://pionra.world) |

### Santé (8)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **Adom**<br>`fr.app-adom/adom` | Find and book independent professionals in France: home services, beauty, health, lessons… | 1.2.0 | [site](https://app-adom.fr/assistant-ia) |
| **Hydropulseur.fr (France)**<br>`fr.hydropulseur/hydropulseurs` | French comparison of water flossers: pressure, tank, nozzles. No health claims. Affiliate links. | 1.0.0 | [site](https://hydropulseur.fr/) |
| **Anteos Health — Medical Appointment Booking**<br>`io.github.Anteos-Health/anteos-booking` | Book medical appointments with French doctors by specialty and city via AI agents. | 1.2.1 | [dépôt](https://github.com/Anteos-Health/anteos-mcp) · [site](https://anteoshealth.com/docs/mcp) |
| **Service Public France**<br>`io.github.OneNicolas/mcp-service-public` | French public services: tax, property, admin, education, healthcare, security, risks, legal texts | 1.14.8 | [dépôt](https://github.com/OneNicolas/mcp-service-public) · [site](https://mcp-service-public.nhaultcoeur.workers.dev) |
| **Product Recalls, Drugs and Health Registries (via Apify MCP)**<br>`io.github.adminglobalcostdata/product-safety-and-health-registries` | Recalls and health registries: FDA, France, Canada recalls, drug and device lists, food nutrients. | 1.0.1 | [dépôt](https://github.com/adminglobalcostdata/open-data-apis) · [site](https://adminglobalcostdata.github.io/) |
| **Médicaments en France**<br>`io.github.amine7536/medicaments-france` | French medicines (ANSM + BDPM): boxes and prices, prescription conditions, safety info, shortages. | 1.14.0 | [dépôt](https://github.com/amine7536/mcp-medicaments-france) · [site](https://medicaments-france.a3e.dev/) |
| `io.github.cturkieh/france-data-mcp` | French public-data MCP: cross-ref health, demographics, business, geo &amp; real-estate. | 0.32.0 | [dépôt](https://github.com/cturkieh/france-data-mcp) |
| **Stockfoil**<br>`solutions.bulkhead/stockfoil` | UK, Dutch and French medical device field safety notices, linked across countries by a fixed rule. | 0.1.0 | [site](https://stockfoil.bulkhead.solutions) |

### Juridique et administration (37)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **SmartLawyer — French Case Law &amp; Legal Graph**<br>`ai.smartlawyer/legal-graph` | 1.2M French court decisions linked by citations: search, case files, overruled-case detection. | 4.0.0 | [site](https://smartlawyer.ai/mcp/) |
| **Kanonix: Algerian law**<br>`app.kanonix/kanonix` | Algeria's Official Journal since 1962, Arabic and French: texts, articles, versions, amendments. | 1.0.0 | [site](https://kanonix.app/agents) |
| **ConformRadar**<br>`com.conformradar/conformradar` | Check online shops and pages against French e-commerce and consumer law, with legal references. | 0.1.0 | [site](https://conformradar.com/en/ai-agents) |
| **Connecteurs juridiques**<br>`com.connecteurs-juridiques/connecteurs-juridiques` | Official French and EU legal sources (Légifrance, Judilibre, BOFiP, EUR-Lex) for Claude and ChatGPT | 1.0.0 | [site](https://connecteurs-juridiques.com) |
| **Dacrel — Légifrance, BOFiP &amp; Droit français/UE (French Law)**<br>`com.dacrel/legal-search` | French &amp; EU law (Légifrance/legifrance, BOFiP, 35 sources): verify citations, in-force dates, diffs. | 0.1.2 | [dépôt](https://github.com/dacrel/mcp) · [site](https://dacrel.com/fiabilite) |
| **Olia**<br>`com.kema-studio/olia` | Practice management for French law firms: matters, time, invoices and expenses from your AI agent. | 1.1.0 | [site](https://olia-app.fr) |
| **Legitym — French law**<br>`com.legitym/legal` | French case law (Judilibre) and codes (Légifrance) from official sources, with citation checking. | 1.0.1 | [site](https://legitym.com/fr/mcp?utm_source=mcp-registry&utm_medium=directory) |
| **LexTandem**<br>`com.lextandem/lextandem` | LexTandem equips your AI for law, with French and European sources and practitioners' commentary. | 0.1.0 | [site](https://lextandem.com) |
| **Vitef**<br>`com.vitef/vitef` | French admin chores: law-citing letters, calculators, quotes. Démarches en France, vite fait. | 1.2.0 | [site](https://vitef.com/assistants-ia) |
| **Ansvar: French Law**<br>`eu.ansvar/french-law` | French law via Ansvar Gateway. Cited, OAuth + paid tier. | 1.0.737544ae | [dépôt](https://github.com/Ansvar-Systems/ansvar-gateway) · [site](https://ansvar.eu) |
| **Legal Deadline Rules (MCS-150, French insolvency claims, creditor objections)**<br>`fr.amacunia/legal-deadline-rules-mcs150-bodacc-insolvency` | Free: last day and rule text for US MCS-150 updates, French insolvency claims, creditor objections. | 0.1.0 | [site](https://deadline-rules.amacunia.fr/) |
| **Citexact : jurisprudence administrative française**<br>`fr.citexact/citexact` | Jurisprudence administrative française vérifiée (CE, CAA, TA), citée mot pour mot, liens Légifrance. | 1.0.0 | [site](https://citexact.fr/mcp) |
| **Claire Demarches**<br>`fr.clairedemarches/claire-demarches` | French admin procedures: official guides, Cerfa forms filled as PDF, benefits via OpenFisca. | 2.0.0 | [site](https://clairedemarches.fr/aide/connecter-claire-a-votre-ia) |
| **BatiControl — Construction DPGF, Law 1975, PLU/BIM &amp; Warranties**<br>`fr.crh.mcp/baticontrol` | Deterministic DPGF margin benchmarking, French Law 1975 subcontracting audit, PLU/BIM &amp; warranties. | 1.0.0 | [dépôt](https://github.com/antica-labs/baticontrol-mcp) · [site](https://mcp.crh.fr) |
| **MCP Devis**<br>`fr.custom-digital-services/mcp-devis` | Calculate French quote totals and VAT, list legal mentions, and render printable HTML quotes. | 1.0.0 | [site](https://www.custom-digital-services.com/outils/devis/mcp/) |
| **LexIA Juris : droit et fiscalité français (EDIVIA)**<br>`fr.edivia/lexia-juris` | Codes, lois, BOFiP et jurisprudence française à jour dans votre IA, références officielles citables. | 1.12.0 | [site](https://edivia.fr/lexia-juris) |
| **Infoparcelle - cadastre, DVF, DPE, PLU**<br>`fr.infoparcelle/infoparcelle` | French property data: cadastral parcels, DVF sales, DPE, PLU zoning, permits, legal owners | 1.0.0 | [site](https://www.infoparcelle.fr/mcp) |
| **BRANCO - Droit français**<br>`fr.juan-branco/branco` | Droit français : textes, jurisprudence, citations et calculs. Connexion OAuth au compte BRANCO. | 0.56.3 | [site](https://droit.juan-branco.fr/) |
| **Jurilys**<br>`fr.jurilys/jurilys` | French case law (administrative, judicial, constitutional), statutes, EU law, citation checking. | 0.5.0 | [site](https://jurilys.fr/mcp) |
| **LexGit**<br>`fr.lexgit/lexgit` | Versioned French, Luxembourg and EU law with dates, hashes and citations. | 1.0.0 | [dépôt](https://github.com/zengdard/legal-git-v1) · [site](https://lexgit.fr/assistants-ia) |
| **Lexou · droit français**<br>`fr.lexou/lexou` | Droit français : Légifrance, jurisprudence, registres officiels, délais et intérêts légaux. | 1.1.0 | [site](https://lexou.fr/connecteur) |
| **LibreJustice**<br>`fr.librejustice/librejustice` | Search French, European, Swiss, Belgian, Luxembourg, Dutch and African case law and legal texts. | 1.20.0 | [dépôt](https://github.com/librejustice/librejustice) · [site](https://librejustice.fr) |
| **Ma Copro En Règle**<br>`fr.macoproenregle/macoproenregle` | French condominiums (copropriétés): legal compliance check, managing agents, communes. | 1.0.0 | [site](https://www.macoproenregle.fr) |
| **Miramo**<br>`fr.miramo/mcp` | Search Miramo rental listings in Île-de-France and French rental law: rent caps, notices, leases. | 0.7.0 | [dépôt](https://github.com/miramolabs/mcp) · [site](https://www.miramo.fr/outils/mcp/developpeurs) |
| **PageLab**<br>`fr.pagelab/pagelab` | French law for lawyers: official sources, legal templates, citation checking. | 1.0.0 |  |
| **Droit français sourcé**<br>`io.github.JohnJackHouzi/droit-francais` | Droit français et européen officiel (Légifrance, DILA, EUR-Lex, jurisprudence), réponses sourcées. | 1.0.0 | [dépôt](https://github.com/JohnJackHouzi/droit-francais-skill) · [site](https://droit.studjoow.com) |
| **AiLexLux**<br>`io.github.digitranslu/ailexlux` | Luxembourg, EU and French legal research and drafting with cited sources. Account required. | 1.0.0+87d3a9e8e283 | [site](https://ailexlux.digitrans.lu) |
| `io.github.kOlapsis/gofact` | Creates compliant French e-invoices locally: Factur-X PDF/A-3 with EN 16931 CII XML, legal numbering | 1.2.0 | [dépôt](https://github.com/kOlapsis/gofact) · [site](https://gofact.kolapsis.com/) |
| `io.github.matematicsolutions/fr-eli-mcp` | MCP server for French Legifrance (PISTE): legislation and case law with citations and ECLI. | 0.5.3 | [dépôt](https://github.com/matematicsolutions/fr-eli-mcp) |
| `io.github.matematicsolutions/mcp-fr-legal` | Offline MCP korpus prawa francuskiego (Legifrance/DILA) - verbatim + grounding cytatu | 0.1.3 |  |
| **Légifrance (unofficial)**<br>`io.github.muchiny/mcp-legifrance` | Unofficial MCP server for French law via the Légifrance API (PISTE): search, read and cite texts. | 1.11.0 | [dépôt](https://github.com/muchiny/mcp-legifrance) · [site](https://github.com/muchiny/mcp-legifrance#readme) |
| **French Legal Data (Law, Case Law, IDCC)**<br>`io.github.nicolasfichaux1-blip/french-legal-mcp` | French law articles, codes, collective agreements, case law (Judilibre) and IDCC lookup. | 1.0.0 | [site](https://apify.com/klyve1/french-legal-mcp) |
| `io.github.philippelognoul/belgian-legal-lexicon-nl-fr` | Belgian court-procedure terms, Dutch to French, each tied to the article of law that fixes it. | 1.2.0 | [dépôt](https://github.com/philippelognoul/belgian-legal-lexicon-nl-fr) |
| **Fr Legifrance**<br>`io.github.pipeworx-io/fr-legifrance` | France's Légifrance API via the state's PISTE gateway — the parts @pipeworx/france-legi does NOT… | 0.1.0 | [dépôt](https://github.com/pipeworx-io/mcp-fr-legifrance) · [site](https://pipeworx.io/packs/fr-legifrance) |
| **France Legi**<br>`io.github.pipeworx-io/france-legi` | France LEGI — the official consolidated French codes (Code civil, Code pénal, Code du travail… | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-france-legi) · [site](https://pipeworx.io/packs/france-legi) |
| **OIYO France Tax, Payroll &amp; Everyday Law**<br>`io.github.yuli3/oiyo-fr` | France tax, take-home pay, labor, tenancy and consumer-law calculators with official sources. | 1.141.0 | [dépôt](https://github.com/yuli3/api-oiyo) · [site](https://tools.oiyo.net/en/world-law-guide) |
| **Clair**<br>`org.dpdns.clair/clair` | Audits AI-built websites for France and Belgium: cookies, GDPR, legal pages, exposed keys, security. | 1.0.0 | [site](https://clair.dpdns.org) |

### Fiscalité et facturation (84)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **Altoviz MCP Server**<br>`com.altoviz/mcp` | Altoviz invoicing app for french small businesses | 1.0.16 | [site](https://mcp.altoviz.com) |
| **Attestwire**<br>`com.attestwire/en16931` | EN 16931 and Peppol. Check XML with --local. Hosted tools check invoice data, XML or Factur-X PDF. | 1.8.1 | [site](https://api.attestwire.com/docs#mcp) |
| **Valinvo e-invoice validator**<br>`com.bmk-hub/valinvo` | Validates XRechnung, Peppol, ZUGFeRD and Factur-X e-invoices by official rules; creates test XML. | 2.0.0 | [site](https://valinvo.bmk-hub.com) |
| **DocParse: Invoice &amp; Receipt OCR to JSON, CSV &amp; French FEC**<br>`com.creasework.docparse/docparse` | 3 OAuth 2.1 zero-LLM invoice OCR tools: PDF/scan to JSON, CSV &amp; French FEC. Free 15/mo. | 1.1.0 | [dépôt](https://github.com/creasework/docparse-cli) · [site](https://docparse.creasework.com/mcp-server) |
| `com.einvoicewiz/einvoicewiz` | Generate &amp; validate EN 16931 e-invoices (Factur-X, ZUGFeRD, XRechnung); verification certificates | 1.0.0 | [site](https://einvoicewiz.com/mcp-server) |
| **FacturLint - Factur-X 1.09.2 &amp; BR-FR-CTC E-Invoicing**<br>`com.facturlint/facturlint` | Stateless Factur-X 1.09.2, EN 16931 &amp; French BR-FR-CTC invoice validation and PDF/A-3b auto-repair. | 0.2.0 | [dépôt](https://github.com/facturlint/facturlint-python) · [site](https://facturlint.com) |
| **FacturNorm EN 16931 E-Invoice Engine**<br>`com.facturnorm/en16931-mcp` | EU EN 16931 validator &amp; ZUGFeRD/XRechnung/Factur-X compiler for ChatGPT, Claude &amp; Gemini. | 2.0.0 | [dépôt](https://github.com/eliovermeer/facturnorm-en16931-mcp) · [site](https://facturnorm.com/en/connect) |
| **FacturX API**<br>`com.facturxapi/mcp` | Official MCP server for the FacturX API: dry run, Factur-X conversion, validation, rule lookup. | 0.1.2 | [dépôt](https://github.com/facturxapi/sdk) |
| **HestaFlow**<br>`com.hestaflow/outils-bailleur` | Calculs pour bailleurs en France : loyer, quittance, charges, impôts, DPE. Sans compte. | 1.0.0 | [site](https://hestaflow.com/mcp) |
| **InvoiceXML**<br>`com.invoicexml/invoicexml` | Create, validate, convert &amp; extract compliant e-invoices (UBL, Factur-X, ZUGFeRD, XRechnung) | 1.0.0 | [dépôt](https://github.com/InvoiceXML/invoicexml-mcp) · [site](https://www.invoicexml.com/mcp-server) |
| **Kema Invoice**<br>`com.kema-studio/invoice` | Compliant invoicing for businesses established in France: create, issue and track invoices by AI. | 1.1.1 | [dépôt](https://github.com/Kema-Studio/kema-invoice-mcp) · [site](https://invoice.kema-studio.com) |
| **Lyno**<br>`com.lyno-app/lyno` | Staffing, timesheets, invoicing and margins for French consulting firms (ESN). | 1.0.0 | [site](https://lyno-app.com/integrations) |
| **Margeo**<br>`com.margeoapp/mcp` | Margeo gives an AI agent a French reseller's stock, sales, net margin and micro-enterprise tax. | 1.0.0 | [site](https://margeoapp.com) |
| **Muteware e-invoice tools**<br>`com.muteware/e-invoice-tools` | Read and check e-invoices as XML: XRechnung, Peppol BIS, ZUGFeRD, Factur-X (UBL and CII). | 1.0.0 | [site](https://muteware.com/developers/mcp/#e-invoice) |
| **NormAPI**<br>`com.normapi/mcp` | Validate, generate and read German, French and Peppol BIS e-invoices (XRechnung, ZUGFeRD, Factur-X). | 1.8.1 | [site](https://normapi.com/en/docs/mcp) |
| **Orbitech InvoiceVerify — EN 16931 / Peppol / XRechnung / Factur-X MCP Server**<br>`com.orbitechllc/invoice-verify` | Deterministic EN 16931, Peppol BIS 3.0, XRechnung 3.0 &amp; Factur-X e-invoice validation MCP. | 1.0.0 | [dépôt](https://github.com/primalCam/orbitech-invoice-verify-mcp) · [site](https://api.orbitechllc.com/invoice-verify) |
| **EU E-Invoice Pre-Flight Validator &amp; Parser MCP**<br>`com.packpasseu.einvoice/eu-einvoice-preflight` | EU e-invoice pre-flight validator, XML parser &amp; generator (XRechnung, Peppol, Factur-X, KSeF). | 0.2.0 | [site](https://einvoice.packpasseu.com) |
| **Peppol Validator**<br>`com.peppolvalidator/mcp` | Validate Peppol UBL, XRechnung, CII and Factur-X/ZUGFeRD e-invoices against EN16931 rules. | 1.1.0 | [site](https://peppolvalidator.com/developers) |
| **Normbeleg – EU e-invoices: XRechnung, ZUGFeRD, RO e-Factura**<br>`com.ppftec/normbeleg` | EU e-invoices: validate XRechnung, ZUGFeRD/Factur-X and RO e-Factura, convert data, national rules | 1.0.3 | [dépôt](https://github.com/PPFTEC/mcp-servers) · [site](https://normbeleg.ppftec.com/mcp-plans) |
| **Radar E-Invoice Validator MCP: XRechnung, ZUGFeRD, Factur-X, UBL ($5 Pass)**<br>`com.radarbg/einvoice-validator` | XRechnung, ZUGFeRD, Factur-X &amp; UBL e-invoice validator + DATEV/JSON. $5 Pass or x402. | 1.1.0 | [dépôt](https://github.com/Radarbg/radar-mcp-server) · [site](https://radarbg.com/micropay?ref=mcpregistry-einvoice) |
| **Radar Factur-X &amp; ZUGFeRD E-Invoice Validator/Generator MCP**<br>`com.radarbg/factur-x` | Factur-X / ZUGFeRD / XRechnung e-invoice validator, reader &amp; generator. $5. | 1.1.0 | [dépôt](https://github.com/Radarbg/radar-mcp-server) · [site](https://radarbg.com/micropay?ref=mcpregistry-factur-x) |
| **Radar ZUGFeRD &amp; Factur-X E-Invoice Generator MCP (PDF/A-3)**<br>`com.radarbg/zugferd` | ZUGFeRD / Factur-X generator, validator &amp; reader (PDF/A-3 XML). $5 Pass or x402. | 1.1.0 | [dépôt](https://github.com/Radarbg/radar-mcp-server) · [site](https://radarbg.com/micropay?ref=mcpregistry-zugferd) |
| **Sorgera E-Invoicing Compliance MCP**<br>`com.sorgera.services/einvoicing-mcp` | Validate Peppol BIS, 7 PINT, ZUGFeRD, Factur-X &amp; KSeF FA(3) invoices and render Hybrid PDF/A-3B. | 1.3.0 | [site](https://services.sorgera.com/docs/agents) |
| `com.tally-stick/tallystick` | Read, validate and write e-invoices on your own machine. XRechnung, ZUGFeRD, Factur-X, UBL, CII. | 1.0.2 | [dépôt](https://github.com/nugrohosetiaji91-png/tallystick-mcp) · [site](https://tally-stick.com/mcp) |
| **VoxFactura**<br>`com.voxfactura/voxfactura` | Quotes, invoices, French e-invoicing, website and bookings for French freelancers. | 1.0.0 | [site](https://www.voxfactura.com/assistants-ia) |
| **XSDHub: EN 16931, XRechnung, Factur-X, KSeF, RO and HR e-invoices**<br>`com.xsdhub/validation` | Official rules, version per result. SAF-T, SEPA, ISO 20022, DAC7 checks; CBAM and XBRL web tools. | 2.1.3 | [site](https://xsdhub.com/ai) |
| `cool.asap/mcp` | Drive ASAP: French invoicing, contacts and e-signature from any MCP client (NF203-compliant). | 1.0.0 | [site](https://github.com/asap-cool/asap-agent-skills) |
| **Fakturai: German E-Invoice (ZUGFeRD / Factur-X / XRechnung)**<br>`de.fakturai/erechnung` | Create, validate and read German e-invoices: ZUGFeRD, Factur-X, XRechnung CII/UBL. KoSIT-checked. | 1.0.2 | [site](https://fakturai.de) |
| **finisma – ZUGFeRD e-invoices**<br>`de.finisma/finisma` | Create ZUGFeRD e-invoices from JSON or PDF, verify Factur-X, check VAT IDs and Peppol. | 1.0.1 | [site](https://finisma.de/entwickler/connector) |
| **csv2zugferd**<br>`de.zugferd-tools/csv2zugferd` | csv2zugferd setup assistant: drafts and checks the CSV to ZUGFeRD/Factur-X mapping, local via stdio | 1.3.1 | [dépôt](https://github.com/rillsoft/csv2zugferd) · [site](https://zugferd-tools.de/docs/mcp-server/) |
| **ZUGFeRD Validator**<br>`de.zugferd-validator/validator` | Validiert E-Rechnungen (ZUGFeRD/Factur-X, XRechnung) gegen EN 16931 mit Korrekturvorschlägen. | 1.0.2 | [dépôt](https://github.com/tzatti1/zugferd-validator) · [site](https://zugferd-validator.de) |
| **ZUGFeRD &amp; XRechnung Validator**<br>`de.zugferdpruefer/zugferd-validator` | Validate ZUGFeRD, Factur-X, and XRechnung XML invoices (EN 16931, BR-DE) and German Leitweg-IDs. | 1.0.0 | [site](https://zugferdpruefer.de) |
| `dev.invoicehub/invoicehub` | Validate, generate &amp; convert EU e-invoices (UBL, CII, XRechnung, Factur-X) — EN 16931 pre-validated. | 1.3.0 | [dépôt](https://github.com/einvoice-dev1/einvoice) · [site](https://invoicehub.dev) |
| **Invowerk**<br>`dev.invowerk/xrechnung-e-invoice-validator` | E-invoice checker for ZUGFeRD, Factur-X, XRechnung and Peppol BIS. Web tool, API and MCP. | 1.0.3 | [dépôt](https://github.com/invowerk-dev/invowerk) · [site](https://invowerk.dev/en/) |
| **Tallio**<br>`dev.tallio/tallio` | Issue e-invoices through the merchant's own e-invoicing provider, from one API (Greece, France). | 0.1.0 | [site](https://tallio.dev/docs/mcp) |
| **InvoMCP**<br>`eu.invomcp/validator` | Zero-retention EU e-invoice validator for XRechnung 3.0.2, Peppol BIS 3.0 and ZUGFeRD / Factur-X. | 0.1.0 | [site](https://invomcp.eu) |
| **Fiscalité française ouverte, par BENSAID Avocats**<br>`fr.bensaid-avocats/fiscalite` | Official French tax texts, dated and sourced: 237 treaty instruments by article, BOFiP, CGI, LPF. | 1.0.0 | [site](https://outils.bensaid-avocats.fr/mcp) |
| **erzog**<br>`fr.erzog/erzog` | French CRM &amp; invoicing: customers, quotes, invoices, agenda; notes, tasks, draft quotes/invoices. | 1.0.0 | [site](https://www.erzog.fr/en/developers/api/) |
| **Fint**<br>`fr.fint/comptabilite` | French business accounting: transactions, invoices, receipts, VAT and ledger, with OAuth. | 1.0.1 | [site](https://fint.fr) |
| **gentry.fr, le logement en France**<br>`fr.gentry/logement` | French housing data for every commune: sale prices, rents, property tax and rent control. | 0.2.0 | [site](https://gentry.fr/agents) |
| **Kubz**<br>`fr.kubz/kubz` | Sourced French freelance figures: net by status, VAT and micro thresholds, set-aside, deadlines | 1.1.0 | [site](https://kubz.fr/assistant-ia) |
| **Omexis Invoice**<br>`fr.omexis/invoice` | French invoicing: quotes, Factur-X e-invoices, credit notes, payment reminders, accounting. | 1.2.89 | [site](https://invoice.omexis.fr/assistant-ia) |
| **PocketPlanner**<br>`fr.pocketplanner/pocketplanner` | Let your AI assistant read and fill your finances: budget, statements, payslips, taxes (French). | 1.0.0 | [site](https://pocketplanner.fr) |
| **Vérifier ma facture (Factur-X)**<br>`fr.verifier-ma-facture/validateur` | Conformité Factur-X : 21 critères PDF/A-3, XML CII EN 16931 et BR-FR. Analyse locale, gratuite. | 1.0.0 | [site](https://verifier-ma-facture.fr) |
| **AZ Labs EU E-Invoice API**<br>`io.github.AZLabsAI/einvoice` | Validate, convert and extract EN 16931, Peppol BIS 3.0, CII, Factur-X and XRechnung invoices. | 1.0.0 | [site](https://azlabs.ai/einvoice?utm_source=mcp-registry&utm_medium=directory) |
| `io.github.CedricKouma/facturx-toolkit` | Validate, extract, repair and generate French Factur-X / EN16931 invoices via AgentForge API | 0.1.0 |  |
| `io.github.CloudCorpRecords/invoiceproof` | Validate, parse, fix and render EU e-invoices: XRechnung, ZUGFeRD, Factur-X, Peppol, KSeF. | 0.1.0 | [dépôt](https://github.com/CloudCorpRecords/invoiceproof) |
| **LayerOne (DocX + Sign)**<br>`io.github.GOLayerone/layerone` | MCP server for LayerOne DocX (documents &amp; Factur-X) and Sign (e-signature) APIs. | 1.0.0 | [dépôt](https://github.com/GOLayerone/layerone-mcp) · [site](https://dev.layerone.fr) |
| **EU E-Invoice XML Generator (Peppol, XRechnung, Factur-X)**<br>`io.github.Geornaden/peppol-xrechnung-facturx-einvoice-mcp` | Free 2-line preview + EN 16931 Peppol BIS 3.0 UBL, XRechnung 3.0 &amp; Factur-X CII XML MCP | 1.2.0 | [dépôt](https://github.com/Geornaden/finops-studio) · [site](https://geornaden.github.io/finops-studio/eu-einvoice-xml-generator.html) |
| **French Communes**<br>`io.github.Hug0x0/mcp-commune-france` | Compare French communes: home prices, rents, taxes, schools, doctors, crime, stations and risks. | 0.2.0 | [dépôt](https://github.com/Hug0x0/mcp-commune-france) |
| **Factur-X: Generate &amp; Validate E-Invoices**<br>`io.github.LeBorgneAntoine/facturx` | Validate Factur-X, CII &amp; UBL e-invoices free, no key. Generate compliant invoices from JSON. | 0.1.23 | [site](https://facturx.orvel.dev/docs/mcp/) |
| `io.github.OlivierLAVAUD/mcp-immo` | French real-estate intelligence from official open data: DVF, valuations, rents, tax, DPE, risks. | 1.12.0 | [dépôt](https://github.com/OlivierLAVAUD/mcp-immo-olv) |
| **XRechnung &amp; ZUGFeRD validator (e-Rechnung Inbox)**<br>`io.github.Ozycore/xrechnung-mcp` | Validate and parse German e-invoices (XRechnung, ZUGFeRD, Factur-X). Offline via npx or hosted. | 0.1.3 | [dépôt](https://github.com/Ozycore/xrechnung-mcp) · [site](https://www.e-rechnung-inbox.de) |
| **invoice-kit**<br>`io.github.PDFCog/invoice-kit` | Check, write and read Factur-X, ZUGFeRD and XRechnung e-invoices locally. No API key, no Java. | 0.2.2 | [dépôt](https://github.com/PDFCog/invoice-kit) · [site](https://github.com/PDFCog/invoice-kit#use-it-from-an-ai-agent) |
| **Radar E-Invoice Validator MCP: XRechnung, ZUGFeRD, Factur-X, UBL ($5 Pass)**<br>`io.github.Radarbg/einvoice-validator` | XRechnung, ZUGFeRD, Factur-X &amp; UBL e-invoice validator + DATEV/JSON. $5 Pass or x402. | 1.0.0 | [dépôt](https://github.com/Radarbg/radar-mcp-server) · [site](https://radarbg.com/micropay?ref=mcpregistry-einvoice) |
| **Radar Factur-X &amp; ZUGFeRD E-Invoice Validator/Generator MCP**<br>`io.github.Radarbg/factur-x` | Factur-X / ZUGFeRD / XRechnung e-invoice validator, reader &amp; generator. $5. | 1.0.0 | [dépôt](https://github.com/Radarbg/radar-mcp-server) · [site](https://radarbg.com/micropay?ref=mcpregistry-factur-x) |
| **Radar ZUGFeRD &amp; Factur-X E-Invoice Generator MCP (PDF/A-3)**<br>`io.github.Radarbg/zugferd` | ZUGFeRD / Factur-X generator, validator &amp; reader (PDF/A-3 XML). $5 Pass or x402. | 1.0.0 | [dépôt](https://github.com/Radarbg/radar-mcp-server) · [site](https://radarbg.com/micropay?ref=mcpregistry-zugferd) |
| **Conformo e-invoicing**<br>`io.github.arsalmurad/conformo` | Create and check EU e-invoices (XRechnung, ZUGFeRD, Factur-X, Peppol) locally. Free, no API key. | 0.2.5 | [dépôt](https://github.com/arsalmurad/conformo) · [site](https://conformo-docs.vercel.app/) |
| `io.github.causa-prima-ai/scribo` | EN 16931-compliant e-invoices: XRechnung, ZUGFeRD, Factur-X, Peppol BIS, Facturae or US PDF. Free. | 1.0.1 | [dépôt](https://github.com/causa-prima-ai/scribo-mcp) · [site](https://scribo.causaprima.com) |
| **Facture Électronique France**<br>`io.github.cmendezs/mcp-facture-electronique-fr` | MCP server for French e-invoicing (XP Z12-013). Manages invoices, validation and compliance. | 0.9.2 | [dépôt](https://github.com/cmendezs/mcp-facture-electronique-fr) |
| **Codixio API E-Invoice**<br>`io.github.codixio/codixio-api-einvoice` | Validate XRechnung, ZUGFeRD and Factur-X with the KoSIT validator and create valid e-invoices. | 1.0.1 | [site](https://api.codixio.com/en/services/e-invoice?utm_source=mcp-registry&utm_medium=directory) |
| **FacturRail**<br>`io.github.coobeet/facturrail` | Validate EU EN 16931 XML e-invoices (ZUGFeRD, Factur-X, XRechnung) and German mandate deadlines. | 1.0.0 | [site](https://facturrail.zybric.com) |
| **EInvoiceLint MCP Server**<br>`io.github.einvoicelint/mcp` | Validate EU e-invoices (XRechnung, ZUGFeRD, Factur-X, Peppol BIS 3, SPFE) via KoSIT + Mustang. | 0.1.1 | [dépôt](https://github.com/einvoicelint/mcp) · [site](https://einvoicelint.com/mcp) |
| **Eleata e-Invoice Validator**<br>`io.github.hernaninverso/eleata-einvoice-mcp` | Validate EU e-invoices (Peppol, XRechnung, Factur-X, UBL, CII) and explain error codes. | 0.1.1 | [dépôt](https://github.com/hernaninverso/eleata-einvoice-mcp) |
| **FacturFlow — EU EN 16931 E-Invoice &amp; DATEV Validator**<br>`io.github.iix-ai/facturflow` | Validate German ZUGFeRD 2.3 / XRechnung 3.0 &amp; French Factur-X invoices and extract DATEV EXTF. | 1.2.2 | [dépôt](https://github.com/iix-ai/facturflow-einvoice-sdk) · [site](https://einvoice.ii-x.com) |
| **ContextAPI EN 16931 E-Invoice (Peppol BIS / XRechnung / Factur-X) Pre-Flight API**<br>`io.github.javier-design117/contextapi-einvoice` | Deterministic EN 16931 UBL 2.1 &amp; CII XML validator for Peppol BIS 3.0, XRechnung, and Factur-X... | 1.0.0 | [dépôt](https://github.com/javier-design117/api-service-projects) · [site](https://contextapi.dev/products/einvoice/) |
| `io.github.jmshinhwa/france-einvoice-reception-lint` | 12 checks for the French mandatory mentions a PDP rejects, on Factur-X, UBL and CII invoices | 1.0.5 | [dépôt](https://github.com/jmshinhwa/readystack-themes) |
| **PriceGate Global Compliance, DATEV &amp; DevSecOps Edge MCP**<br>`io.github.leijiexuray-art/pricegate-tools` | Zero-auth remote MCP: US tariffs, DATEV/KSeF/ZATCA/Factur-X/FatturaPA/VeriFactu, PG &amp; RLS. | 1.3.0 | [dépôt](https://github.com/leijiexuray-art/pricegate-tools) · [site](https://pricegate-tools.leijiexuray.workers.dev) |
| **OpenLMNP**<br>`io.github.manganate006/openlmnp` | Accounting MCP for French LMNP furnished rentals: income, expenses, depreciation, tax return &amp; FEC | 2.7.0 | [dépôt](https://github.com/manganate006/openlmnp) · [site](https://openlmnp.fr/mcp) |
| **ClearInvoice EU — EN 16931, XRechnung, Factur-X &amp; Peppol Compiler**<br>`io.github.nsangwan/clearinvoice-eu` | KoSIT-verified XRechnung, veraPDF-valid Factur-X PDF/A-3b and 6 native vendor mappers. | 1.0.3 | [dépôt](https://github.com/nsangwan/clearinvoice-eu) · [site](https://clearinvoice.pistacks.com) |
| **PDFik**<br>`io.github.pdfik/pdfik-mcp` | URL/HTML/Markdown to PDF, screenshots and Factur-X e-invoices via the PDFik API. | 0.1.0 | [dépôt](https://github.com/pdfik/pdfik-mcp) · [site](https://docs.pdfik.net/integrations/mcp) |
| **InvoiceIn**<br>`io.github.peculiar-systems/invoicein` | XRechnung, Factur-X, Peppol, PINT AE, FatturaPA, KSeF → JSON + fix hints. Hosted; MIT=examples only | 0.1.3 | [dépôt](https://github.com/peculiar-systems/invoicein-examples) · [site](https://invoicein.peculiar.systems) |
| **PDFCog**<br>`io.github.ricksr/pdfcog` | PDF and e-invoice tools: invoice to JSON, Factur-X/XRechnung, convert, merge, compress, OCR, forms. | 1.0.1 | [site](https://pdfcog.com/docs/mcp/) |
| **European &amp; German E-Invoicing Service**<br>`io.github.simon-ai-labs/invoice-service-api` | Validate, read, generate, convert and render XRechnung, ZUGFeRD/Factur-X and Peppol e-invoices. | 1.0.3 | [dépôt](https://github.com/simon-ai-labs/mcp-servers) · [site](https://www.simon-ai-enterprise.de/labs.html) |
| **pdf-to-einvoice**<br>`io.github.smart-byte/pdf-to-einvoice` | Invoice PDF to EN 16931 e-invoice (ZUGFeRD / Factur-X), or invoice data to XRechnung. Runs locally. | 0.4.0 | [dépôt](https://github.com/smart-byte/pdf-to-einvoice) · [site](https://pdf-to-einvoice.app/) |
| **MaCalculatriceEnLigne**<br>`io.github.tresor4k/macalc-mcp` | Calculs fiscaux et sociaux français datés : impôt sur le revenu 2026, SMIC, ARE, succession, TVA. | 0.5.0 | [dépôt](https://github.com/tresor4k/macalc-mcp) · [site](https://macalculatriceenligne.com/mcp/) |
| **E-invoice**<br>`io.github.union-mate/einvoice` | Make, check and read European e-invoices: XRechnung, ZUGFeRD, Factur-X and EN 16931. | 1.0.0 | [site](https://einvoice.paidapi.dev/docs/) |
| **EU e-Invoice Validator**<br>`io.github.velagridlabs/eu-einvoice-mcp` | Validate EU e-invoices: EN 16931, XRechnung, ZUGFeRD, Factur-X, KSeF FA(2)/(3), Facturae, Veri\*factu | 1.0.1 | [dépôt](https://github.com/velagridlabs/eu-einvoice-mcp) · [site](https://einvoice.velagridlabs.com) |
| **FEC Checker (French accounting file pre-audit)**<br>`io.github.vincenz-cdf/fec-lint` | Validate French FEC accounting files and flag audit risks before a tax audit. | 0.1.2 | [dépôt](https://github.com/vincenz-cdf/fec-lint) · [site](https://apify.com/highfiddle/fec-checker) |
| **XRechnung Validator**<br>`io.github.wenboteng/xrechnung-validator` | Validate XRechnung XML and ZUGFeRD / Factur-X PDFs with the free checkxrechnung.com API. | 0.3.0 | [dépôt](https://github.com/wenboteng/xrechnung-validator) · [site](https://checkxrechnung.com) |
| **France Salary and Income Tax Calculator**<br>`nl.nltaxcalculator/salary-fr` | France 2026: tax return estimate, net salary, gross for net, employer cost, vs the Netherlands | 2.2.0 | [site](https://nltaxcalculator.nl/dutch-tax/ai-assistants) |
| **E-Invoice Space**<br>`space.e-invoice/validation` | Validate e-invoices (ZUGFeRD, Factur-X, XRechnung, EN 16931) as PDF or XML with Mustang and KoSIT. | 1.0.0 | [site](https://e-invoice.space/de/api) |
| **EU/FR 2026 B2B Compliance &amp; Factur-X EN 16931 MCP**<br>`tech.bltech/eu-b2b-compliance-api` | EU/FR/BE/DE 2026 B2B KYB, Factur-X PDF/A-3, live Peppol lookup &amp; SEPA pain.001 API (31 VAT, VIES) | 2.28.0 | [dépôt](https://github.com/usernamap/eu-b2b-compliance-mcp) · [site](https://compliance.bltech.tech/) |
| **French FEC Validator**<br>`tools.agos/fec-validator` | Validate French Fichier des Ecritures Comptables (FEC) exports before a tax audit. | 1.0.0 | [site](https://api.agos.tools/tools/fr-fec-tax-audit-validator) |

### Transport et mobilité (13)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **Andiamo**<br>`app.getandiamo/andiamo` | Plan door-to-door trips across French trains, buses, transit and flights. | 0.3.0 | [dépôt](https://github.com/NicoLeblanc/andiamo) · [site](https://getandiamo.app) |
| **AutosXchange Automotive &amp; Motorcycle Marketplace MCP**<br>`com.autos-xchange/autosxchange-mcp` | Live US, UK &amp; France cars &amp; bikes, VIN price history, OTD quotes &amp; local dealer AI agents. | 1.4.0 | [site](https://autos-xchange.com/developers) |
| **EuroScrape: Travel and prices**<br>`com.euroscrape/travel-prices` | Hotel prices, flights and French fuel prices for given places and dates. | 1.0.0 | [dépôt](https://github.com/EuroScrape-eu/apify-data) · [site](https://euroscrape.com/guides/euroscrape-mcp-claude-chatgpt-cursor) |
| **Fulfiller — print catalogue &amp; quotes**<br>`com.fulfiller/agentic-commerce-api` | Print catalogue and live quotes from Fulfiller, a French online printer shipping across the EU. | 0.1.3 | [site](https://www.fulfiller.com/mcp.html) |
| **Grand Paris Transport**<br>`com.grandparistransport.www/chauffeur` | Firm prices and booking links for Mercedes private chauffeur rides in Paris, France and Europe. | 1.0.0 | [site](https://www.grandparistransport.com/en/ai-assistant-mcp.html) |
| **Aucadastre**<br>`fr.aucadastre/aucadastre` | A French address: what you may build (zone, height, footprint), parcel, risks, permits, prices. | 0.1.2 | [site](https://aucadastre.fr/api) |
| **Fiche parcelle France (Sievara)**<br>`fr.sievara/fiche-parcelle` | French land parcel report: PLU zoning, easements, risks, DVF land prices. Open data only. | 0.2.0 | [site](https://apify.com/sievara/fiche-faisabilite-parcelle) |
| **SYMONE motorcycle transport**<br>`fr.symone/symone-moto` | Motorcycle transport in France: search trips, request quotes, prepare bookings the customer pays. | 1.4.0 | [site](https://symone.fr/developers) |
| **French Transport Data**<br>`io.github.Hug0x0/mcp-french-transport-data` | French public transport: stops near an address, planned departures and GTFS datasets. | 0.2.0 | [dépôt](https://github.com/Hug0x0/mcp-french-transport-data) |
| **SNCF trains**<br>`io.github.Keized/sncf-mcp` | SNCF train schedules, realtime delays and disruptions (TER, TGV, Intercités). | 0.2.0 | [dépôt](https://github.com/Keized/sncf-mcp) |
| **GBFS France**<br>`io.github.Timi-Duban/gbfs-france` | Live bike-share availability in France: docked networks, nearby stations, bikes and docks. | 0.2.0 | [dépôt](https://github.com/Timi-Duban/gbfs-france) |
| **Data Sncf**<br>`io.github.pipeworx-io/data-sncf` | SNCF Open Data (ressources.data.sncf.com) — OpenDataSoft MCP. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-data-sncf) · [site](https://pipeworx.io/packs/data-sncf) |
| **Parcellaire — cadastre, DVF &amp; DPE**<br>`re.parcellai/parcellaire` | French real estate data: cadastre, DVF sales, DPE, energy audits, price estimates, parcel context | 1.3.0 | [site](https://parcellai.re/mcp) |

### Géographie et territoire (22)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **Blablacapsule, l'archive de Blablaland**<br>`com.blablacapsule/archive` | Histoire, skins, maps, news et forum de Blablaland, le jeu de tchat 2D français (2004-2017). | 1.0.0 | [site](https://blablacapsule.com/) |
| **Callejear France**<br>`com.callejear/france` | French street catalogue: IRIS amenities, stop places, DPE samples, commune risk families. | 2.0.0 | [site](https://callejear.fr/mcp/) |
| **France Map MCP Server**<br>`com.mr-bridge/france-map-mcp-server` | French cadastre, PLU zoning and administrative boundaries from APICarto for AI assistants. | 1.0.0 | [site](https://mr-bridge.com/solutions/france-map-mcp-server) |
| **AddressImmo**<br>`fr.addressimmo/immobilier` | Comparez un prix immobilier aux ventes DVF, vérifiez un DPE et consultez le cadastre en France. | 1.0.0 | [site](https://addressimmo.fr/assistants) |
| **France CatNat Natural Disaster Claim Deadline Sentinel**<br>`fr.amacunia/france-catnat-natural-disaster-claim-deadline` | Is a French commune under a CatNat natural-disaster decree, and until when can claims be filed? | 0.6.6 | [dépôt](https://github.com/Amacunia/sentinelle-catnat-mcp) · [site](https://catnat.amacunia.fr/) |
| **Chaque Euro**<br>`fr.chaqueeuro/mcp` | Argent public français avec sources : budget de l'État, communes, marchés publics, élus. | 1.0.0 | [dépôt](https://github.com/ArthurVerrez/chaque-euro) · [site](https://chaqueeuro.fr/ia) |
| **LexIA Pro : foncier, urbanisme et immobilier (EDIVIA)**<br>`fr.edivia/lexia-pro` | Cadastre, PLU, DVF, DPE, risques et marché immobilier français dans votre IA, sources officielles. | 2.48.17 | [site](https://edivia.fr/lexia-pro) |
| **Info Scolarité**<br>`fr.info-scolarite/etablissements` | Écoles, collèges et lycées de France : fiche, recherche et collège de secteur d'une adresse. | 1.0.0 | [site](https://info-scolarite.fr/mcp) |
| **La Grande Carte**<br>`fr.lagrandecarte/mcp` | French open data: communes, parcels, risks, property sales, water, crime, planning. | 1.0.0 | [site](https://lagrandecarte.fr/api-doc#mcp) |
| **Mitoyens, pesticides près de chez vous**<br>`fr.mitoyens/pesticides` | Pesticides par commune en France : eau du robinet, écoles près des champs, achats, carte. | 2.0.0 | [site](https://mitoyens.fr/donnees-api) |
| **ParcelX Lidar : terrain d'une parcelle en 3D (LiDAR HD IGN)**<br>`fr.parcelx/lidar` | Parcelle cadastrale française en 3D (LiDAR HD IGN) : relief, bâti, arbres, terrassement, soleil. | 1.1.0 | [site](https://parcelx.fr/agents) |
| **Relevé de Compte**<br>`fr.relevedecompte/comparatifs` | Comparatifs bancaires en France : livrets, crédits, assurance de prêt, assurance-vie, PER, cartes. | 1.0.0 | [site](https://relevedecompte.fr/) |
| **Seal Open Data**<br>`fr.sealopendata/open-data` | French public open data (data.gouv.fr) cross-referenced by commune, EPCI and department. | 1.0.0 | [dépôt](https://github.com/ariacom/Seal-Report) · [site](https://sealopendata.fr/) |
| **cherchertrouver.immo**<br>`immo.cherchertrouver/immobilier` | Annonces immobilières de France dédoublonnées, ventes notariées, données des communes, calculateurs | 1.0.0 | [site](https://cherchertrouver.immo/connecteur-ia) |
| **French Local Risks**<br>`io.github.Hug0x0/mcp-local-risk-france` | French local risks: radon, seismic zoning, commune briefs and Georisques sources. | 0.1.1 | [dépôt](https://github.com/Hug0x0/mcp-local-risk-france) |
| **French Overseas Territories**<br>`io.github.Hug0x0/mcp-outremer` | French overseas territories: communes, comparisons and public datasets. | 0.1.1 | [dépôt](https://github.com/Hug0x0/mcp-outremer) |
| **French Commune Statistics, Finances and Fuel Prices (via Apify MCP)**<br>`io.github.adminglobalcostdata/france-local-statistics` | French communes: population stats, local finances, fuel prices, vehicle registrations, holidays. | 1.0.2 | [dépôt](https://github.com/adminglobalcostdata/open-data-apis) · [site](https://adminglobalcostdata.github.io/) |
| **Ban Fr**<br>`io.github.pipeworx-io/ban-fr` | Base Adresse Nationale (BAN) MCP — France's official keyless geocoding API… | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-ban-fr) · [site](https://pipeworx.io/packs/ban-fr) |
| **INSEE commune code shape, value discarded**<br>`io.github.sadri-dridi/fr-insee` | INSEE commune code shape, value discarded | 1.0.0 | [dépôt](https://github.com/sadri-dridi/named-mcp-utilities) |
| **France API Geo Official Municipalities &amp; Regions MCP**<br>`io.github.theluckystrike/france-api-geo-municipalities-mcp` | France API Geo official INSEE communes, postal codes, departements, regions, and EPCIs. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-api-geo-municipalities-mcp) · [site](https://www.mcpstamp.com/free-servers/france-api-geo-municipalities-mcp/) |
| **France BAN National Address Geocoder MCP**<br>`io.github.theluckystrike/france-ban-address-geocoder-mcp` | French Base Adresse Nationale (BAN) geocoding, reverse geocoding, validation, and INSEE codes. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-ban-address-geocoder-mcp) · [site](https://www.mcpstamp.com/free-servers/france-ban-address-geocoder-mcp/) |
| **André — Analyse électorale française**<br>`vote.andre/elections` | Résultats des élections françaises 1999-2026 par bureau de vote, socio-démo INSEE et cartes. | 1.28.1 | [dépôt](https://github.com/joelgombin/andre-mcp) · [site](https://andre.vote) |

### Données publiques (21)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **Immo API — DVF immobilier France**<br>`app.immoapi/immoapi` | Données immobilières DVF France : transactions, comparables GPS et statistiques de marché. | 1.0.0 | [site](https://immoapi.app) |
| **RhinoBid Tender Workspace MCP**<br>`com.rhinotenders/rhinobid-mcp` | MCP server for RhinoBid tender workspace: bids, vault, BOAMP/TED, INSEE, DUME XML &amp; 25 connectors. | 2.1.0 | [dépôt](https://github.com/Meridtechnology/rhinobid-connect) · [site](https://bid.rhinotenders.com/integrations) |
| **BOFiP — Doctrine fiscale française**<br>`dev.bofip/bofip` | Doctrine fiscale française (BOFiP) : recherche, veille et graphe doctrinal. Etalab 2.0. | 1.0.0 | [dépôt](https://github.com/alexandreCyber/bofip) · [site](https://bofip.dev/mcp) |
| **ExploDev CRM**<br>`dev.explodev/crm` | Sovereign B2B CRM (88 tools, MCP 2.0 / 2026-07-28): Data.gouv, Resend/SMTP/WhatsApp &amp; UIA/MIE. | 2.0.0 | [site](https://explodev.dev) |
| **Check &amp; Vote: French and EU parliaments**<br>`eu.checkandvote/open-data` | French and European parliament open data: bills, amendments, roll-call votes, MPs, decrees. | 1.0.0 | [site](https://www.checkandvote.eu/connect-ai.html) |
| **LyBox**<br>`fr.lybox/lybox` | Investissement locatif en France : annonces, rendement, cash-flow, données INSEE et marché par ville | 1.0.0 | [site](https://www.lybox.fr) |
| **data.gouv.fr**<br>`io.github.Hug0x0/mcp-data-gouv-fr` | Search, inspect and preview French public datasets on data.gouv.fr. | 0.1.1 | [dépôt](https://github.com/Hug0x0/mcp-data-gouv-fr) |
| **French Energy Open Data**<br>`io.github.Hug0x0/mcp-french-energy-open-data` | French energy data: live electricity mix (eco2mix), ODRE catalog and open datasets. | 0.1.1 | [dépôt](https://github.com/Hug0x0/mcp-french-energy-open-data) |
| `io.github.benliberte/immo` | InvestScore immobilier France (DPE, DVF, risques, INSEE), payé à la requête en USDC via x402. | 0.1.2 | [dépôt](https://github.com/bdatax-x/dpe-x402) |
| `io.github.lacausecrypto/mcp-new-caledonia` | MCP server for New Caledonia open data (data.gouv.nc) | 1.0.2 | [dépôt](https://github.com/lacausecrypto/mcp-new-caledonia) |
| `io.github.mrfentmen/data-gouv-fr-mcp` | data.gouv.fr: search French open datasets with producers and update dates - keyless. | 1.0.0 | [dépôt](https://github.com/mrfentmen/awesome-servers) |
| `io.github.mrfentmen/data-gouv-mcp` | French open data from data.gouv.fr. No key required. | 1.0.1 | [dépôt](https://github.com/mrfentmen/data-gouv-mcp) |
| **Comparateur Syndic**<br>`io.github.mutuali26/comparateur-syndic` | Find the property manager (syndic) of a French condominium and nearby managers, from open data. | 1.0.0 |  |
| **Agent Signals — Public Tender Search**<br>`io.github.neat-cyber/agent-signals` | Search sourced French public procurement notices from official BOAMP open data. | 0.1.0 |  |
| **Data Economie Fr**<br>`io.github.pipeworx-io/data-economie-fr` | France Economy &amp; Finance Open Data (data.economie.gouv.fr) — OpenDataSoft MCP. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-data-economie-fr) · [site](https://pipeworx.io/packs/data-economie-fr) |
| **Data Iledefrance**<br>`io.github.pipeworx-io/data-iledefrance` | Île-de-France Open Data (data.iledefrance.fr) — OpenDataSoft MCP. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-data-iledefrance) · [site](https://pipeworx.io/packs/data-iledefrance) |
| **Data Newcaledonia**<br>`io.github.pipeworx-io/data-newcaledonia` | New Caledonia Open Data (data.gouv.nc) — OpenDataSoft MCP. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-data-newcaledonia) · [site](https://pipeworx.io/packs/data-newcaledonia) |
| **Datagouv Fr**<br>`io.github.pipeworx-io/datagouv-fr` | data.gouv.fr MCP — French open-data catalogue. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-datagouv-fr) · [site](https://pipeworx.io/packs/datagouv-fr) |
| **France Data.gouv.fr Public Datasets API MCP**<br>`io.github.theluckystrike/france-datagouv-public-catalog-mcp` | France Data.gouv.fr API for procurement notices, ministerial datasets, agencies, and reuses. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-datagouv-public-catalog-mcp) · [site](https://www.mcpstamp.com/free-servers/france-datagouv-public-catalog-mcp/) |
| **France Ministry of Economy &amp; Finance Open Data MCP**<br>`io.github.theluckystrike/france-economie-open-data-mcp` | France Ministry of Economy Open Data API for procurement, fiscal catalogs, facets, and records. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-economie-open-data-mcp) · [site](https://www.mcpstamp.com/free-servers/france-economie-open-data-mcp/) |
| **Créavores AEO Audit**<br>`io.github.tresor4k/creavores-aeo-mcp` | AEO audit of any URL + French open data: website prices, public tenders, editorial calendar. | 1.1.0 | [dépôt](https://github.com/tresor4k/creavores-aeo-mcp) · [site](https://lescreavores.fr) |

### Commerce et paiement (81)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **Palmio: French public procurement (marchés publics)**<br>`ai.palmio/marches-publics` | French public tenders: BOAMP notices, contract winners and expiry (DECP), price indices, CPV codes | 1.0.0 | [site](https://palmio.ai/connecteur-ia-marches-publics.html) |
| **Nana**<br>`app.eezly/nana` | Real shelf prices, deals and grocery carts at major chains in the US, Canada, the UK and France. | 3.0.2 | [dépôt](https://github.com/eezly-group/nana-mcp) · [site](https://eezly.com/grocery-mcp) |
| **MORYA**<br>`app.morya/morya` | French real-estate intelligence: prices, rents, listings, yield, rental management. | 1.0.0 | [site](https://morya.app) |
| **The Coffee G.O.A.T \| Swiss coffee catalogue**<br>`ch.thecoffeegoat/catalog` | Compare Swiss coffee, tasting notes, caffeine, CHF prices and stock in German, French or English. | 1.0.1 | [site](https://thecoffeegoat.ch/) |
| **Kash.click for shoppers in France**<br>`click.kash/kash-buyer` | Browse public shops in France. Pilot OAuth adds personal orders and carts. Pay on the shop site. | 1.4.1 | [dépôt](https://github.com/paracetamol951/caisse-enregistreuse-mcp-server) · [site](https://kash.click/cash-register-software/mcp_buyer/) |
| **Angling Lines**<br>`com.anglinglines/angling-lines` | Carp fishing lakes in France: search venues, check availability, get week prices, book. | 0.1.0 | [site](https://www.anglinglines.com) |
| **Catalogue APP24, formations d'échecs en français**<br>`com.apprendre-les-echecs-24h/catalogue-echecs-fr` | 94 formations d'échecs en français, prix à jour, conseil d'entraîneur. French chess courses. | 1.0.1 | [site](https://boutique.apprendre-les-echecs-24h.com/) |
| **B.R.M Chronographes - Watch Configurator**<br>`com.brm-chronographes/configurator` | Configure, price, render and order a made-to-order B.R.M watch (French manufacture). No auth. | 1.0.0 | [site](https://brm-chronographes.com/en/ai-assistants.html) |
| **CasaPrivat**<br>`com.casaprivat/casaprivat` | Homes for sale in Spain and France from owners and agencies, plus French price ranges from DVF data. | 1.0.1 | [site](https://casaprivat.com) |
| **Chateaupedia**<br>`com.chateaupedia/chateaux` | Search 10,500 French castles and read verified entries: hours, prices, accessibility. | 1.0.0 | [site](https://chateaupedia.com) |
| **Destockage Habitat**<br>`com.destockage-habitat/catalogue` | Offres de matériaux et d'équipements de l'habitat en déstockage en France : prix, stock, retrait. | 1.0.0 |  |
| **ElockStore**<br>`com.elockstore/catalogue-b2b` | Supports, bornes et antivols pour tablettes : catalogue B2B, prix HT, stock et panier (France). | 1.0.0 | [site](https://www.elockstore.com/) |
| **GetEverwear second-hand clothing catalogue**<br>`com.geteverwear/catalogue` | Search unique second-hand branded clothing for sale at GetEverwear (France): pieces, sizes, prices. | 1.0.0 | [site](https://geteverwear.com) |
| `com.gositehunt/gositehunt` | Development-site hunting by chat: sites, deal checks, billboards, retail catchments, French friches. | 1.4.0 | [site](https://gositehunt.com/claude) |
| **Gymmy**<br>`com.hellogymmy/gymmy` | Find gyms and fitness classes in France and Europe: schedules, prices, trial links, class booking. | 1.1.0 | [dépôt](https://github.com/zdeadex/gymmy-mcp) · [site](https://hellogymmy.com) |
| **Losali French Special Numbers**<br>`com.losalidirect/numbers` | Directory of French special phone numbers: service, number type, cost from France, Losali price | 1.1.0 | [site](https://api.losalidirect.com/v1/docs) |
| **Mille-Feuille Bakery — Baking Classes**<br>`com.millefeuille-nyc/baking-classes` | French baking classes in NYC: live schedule, prices, open seats, and gift cards paid by link. | 1.1.0 | [site](https://class.millefeuille-nyc.com) |
| `com.mydriverparis/booking` | Book a private chauffeur in Paris &amp; France: live prices, airport transfers, Meet &amp; Greet. No auth. | 1.5.0 | [site](https://www.mydriverparis.com) |
| **NOVSTR**<br>`com.novstr/novstr` | Price Instagram influencer collaborations (France, UK, UAE) with the NOVSTR pricing engine. | 1.0.0 | [site](https://novstr.com/en/connecteur) |
| **PapeleoYa — certified &amp; sworn translations in Europe**<br>`com.papeleoya/translations` | Certified/sworn translation prices and rules: Spain, Germany, France, Italy, Portugal, Nordics | 1.0.1 | [site](https://papeleoya.com/empresa) |
| **refurbfinder**<br>`com.refurbfinder/refurbfinder` | Compare refurbished phones, tablets and laptops across French merchants: prices, grades, warranty. | 1.0.1 | [site](https://refurbfinder.com/en/ai-connector/) |
| **ski-france.com Agent Search**<br>`com.ski-france/agent-search` | Ski apartment search with one- or two-week prices, availability, destinations and ski passes. | 1.1.0 |  |
| **C'est pas Versailles ici !**<br>`com.stationsetrecharge/cestpasversailles` | French electricity prices, Tempo days, EcoWatt grid signal and appliance planning. | 1.0.0 |  |
| **Stations&amp;Recharge**<br>`com.stationsetrecharge/fuelsmart` | Fuel prices and EV charging stations in France, with route stops and local comparisons. | 1.0.0 |  |
| **Stayflex Hotel**<br>`com.stayflexhotel/day-use-hotels` | Day-use hotel rooms in France, starting at Paris-CDG: live availability, exact prices, booking link. | 1.1.0 | [site](https://stayflexhotel.com/en/assistants) |
| **Symbio3D - 3D printing quotes and orders**<br>`com.symbio3d/impression-3d` | Exact 3D printing prices from your file, then a ready-to-order cart link. French service. | 1.0.1 | [site](https://www.symbio3d.com/en/ai-assistant) |
| **The Daily Cron**<br>`com.thedailycron/news` | French crypto and tech news: daily brief, article search, full articles with sources, crypto prices. | 1.0.0 | [site](https://thedailycron.com/en/mcp/) |
| **Touslesprix**<br>`com.touslesprix/comparateur` | French price comparison: search products, compare offers, price history and price drops. | 1.0.0 | [site](https://www.touslesprix.com/ia) |
| **UnEmplacement.com**<br>`com.unemplacement/annonces` | Commercial real estate in France: shops, offices, warehouses, businesses for sale, market prices | 1.0.0 | [site](https://unemplacement.com/assistants-ia) |
| **Washlib**<br>`com.washlib/washlib` | Find car washes in France, check live slots, get exact prices and start a booking. | 1.1.0 | [dépôt](https://github.com/J1034567/washlib) · [site](https://washlib.com) |
| **Budgetic Tools**<br>`eu.budgetic.tools/budgetic-tools` | French gross and net pay, employer costs, hiring budgets and Syntec price adjustments. No login. | 1.0.1 | [site](https://budgetic.eu/ressources/) |
| **Software Prices France**<br>`eu.jaikin/software-prices-france` | Read-only French software project prices: public contracts (DECP) and verified private figures. | 0.2.2 | [dépôt](https://github.com/Jaikin-SASU/claude-plugin-software-buyer) · [site](https://www.jaikin.eu/) |
| **abiu**<br>`fr.abiu/abiu` | ERP for French food wholesalers: catalogue, stock by lot, orders, prices and invoices. | 0.132.4 | [site](https://abiu.fr/assistants-ia.html) |
| **BocaRoss**<br>`fr.bocaross/annuaire` | Garages, carrossiers, contrôle technique, pare-brise et lavage auto en France : fiches et prix. | 1.0.0 | [site](https://bocaross.fr) |
| **BonIndice**<br>`fr.bonindice/bonindice` | Independent French supplement comparator scored from PubMed studies, forms, EFSA limits &amp; price. | 1.2.0 | [dépôt](https://github.com/bonindice/open-research) · [site](https://bonindice.fr) |
| **Cadorama**<br>`fr.cadorama02/shop` | Asian grocery &amp; gift shop in France: search products, promos, store hours, Stripe checkout links. | 1.1.0 | [site](https://www.cadorama02.fr) |
| **CarHunt**<br>`fr.carhunt/carhunt` | French used-car search across LeBonCoin, LaCentrale, L'Argus and more, with price estimates. | 1.0.0 | [site](https://carhunt.fr/mcp) |
| **Chaletiste**<br>`fr.chaletiste/chaletiste` | Compare French wooden kit cabins: prices, sizes, assembly time, delivery, budget and permits. | 1.0.0 | [site](https://chaletiste.fr/developpeurs/) |
| **Château du Bû**<br>`fr.chateaudubu/chateau-du-bu` | Read-only hotel server: room availability and prices, hotel facts, public events. Normandy, France. | 1.1.0 | [site](https://chateaudubu.fr/en/) |
| **ClimDevis**<br>`fr.climdevis/devis-climatisation` | Prix d’une clim réversible en France et devis gratuits d’installateurs RGE. | 1.0.1 | [site](https://climdevis.fr/) |
| **Comparr**<br>`fr.comparr/comparr` | Compare prices across French merchants, with recorded price history and verified price drops. | 1.2.0 | [site](https://www.comparr.fr) |
| **Dinilu France — objets publicitaires personnalisés**<br>`fr.dinilu/mcp` | Prix actuels, options et frais de port pour des objets publicitaires personnalisés. | 1.0.0 | [site](https://dinilu.fr/qui-sommes-nous/developpeurs) |
| **Estimatiz**<br>`fr.estimatiz.www/estimatiz` | French property estimates from DVF sales, with price range, limitations and a shareable report. | 1.0.0 | [site](https://www.estimatiz.fr/api-documentation) |
| **Étude Locale**<br>`fr.etudelocale/etudelocale` | Commerces de proximité en France, zones isochrones, prix des fonds. Vérification du gel des avoirs | 1.3.0 | [dépôt](https://github.com/etudelocale/etudelocale-mcp) · [site](https://etudelocale.fr/assistants-ia/) |
| **Fixou**<br>`fr.fixou/fixou` | Find a tradesperson in France: right trade, indicative prices, local pros, quote requests. | 2.0.0 | [site](https://fixou.fr/developpeurs) |
| **Gazly**<br>`fr.gazly/gazly` | Find LPG (GPL, autogas) in France: stations that have some and are open, prices, stops on a trip. | 1.2.0 | [site](https://gazly.fr) |
| **GetChef**<br>`fr.getchef/getchef` | Find, price and book private chefs at home in France: menus, prices, availability, quotes. | 1.0.0 | [site](https://www.getchef.fr/connecteur-assistant-ia) |
| **Horzia**<br>`fr.horzia/horses` | Horses and ponies: pedigrees, official indexes, stallions and asking prices in France. | 1.0.0 | [site](https://horzia.fr) |
| **Lingoris — traduction assermentée**<br>`fr.lingoris/traduction-assermentee` | Sworn (certified) translation in France: instant firm price, 100+ languages, order tracking. | 1.0.0 | [site](https://www.lingoris.fr/mcp) |
| **Magic Prices France**<br>`fr.magicprices/mcp` | Read-only price comparison for France: products, store offers, price history, deals, coupons (EUR). | 2.0.0 | [site](https://mcp.magicprices.fr/docs) |
| **Nudger**<br>`fr.nudger/nudger` | Eco product comparison for France: ImpactScore /20, EU energy labels, prices, used offers. | 1.0.0 | [dépôt](https://github.com/open4good/nudger-mcp) · [site](https://nudger.fr/assistant-ia) |
| **Promo Central — remises vérifiées**<br>`fr.promocentral/promo-central` | Remises vérifiées mode, sport et enfance (France) : prix, référence, enseigne, relevés chaque nuit. | 1.0.0 | [site](https://promocentral.fr/assistants-ia) |
| **Regroupe Immo**<br>`fr.regroupe-immo/regroupe-immo` | Toutes les annonces immobilières de France : 10 000+ sites, historique des prix, ventes DVF | 1.0.0 | [site](https://regroupe-immo.fr) |
| **rendita**<br>`fr.rendita/rendita` | French dividends read in the filings (BALO, AMF): amount, ex-date, payment date, quote. No key. | 0.1.1 | [site](https://rendita.fr/methode) |
| **SCPI Select**<br>`fr.scpiselect/scpi-select` | French SCPI real estate funds: prices, yields, fees and acquisitions from official reports. | 1.0.0 | [site](https://scpiselect.fr/brancher-votre-ia) |
| **secondepomme**<br>`fr.secondepomme/secondepomme` | Current prices of refurbished Apple products in France: iPhone, Mac, iPad, Watch, AirPods. | 1.0.0 | [site](https://secondepomme.fr) |
| **Passoires thermiques France (Sievara)**<br>`fr.sievara/passoires-thermiques` | French buildings with most F/G energy ratings per town: condos, collective audit, prices. | 0.1.0 | [site](https://apify.com/sievara/gisement-passoires-thermiques) |
| **Sous La Gélule**<br>`fr.souslagelule/complements` | Food supplements sold in France ranked by price per month at the same dose, with source and date. | 1.1.0 | [site](https://souslagelule.fr/donnees) |
| **VraisDeals – bons plans Amazon.fr vérifiés**<br>`fr.vraisdeals/deals` | Live Amazon.fr deals for France, verified against own price history. | 1.0.1 | [site](https://vraisdeals.fr) |
| **Yespark**<br>`fr.yespark/parking` | Parkings Yespark réservables en courte durée en France : prix ferme et lien de réservation. | 0.2.0 | [site](https://docs.yespark.com/mcp/) |
| **nextbank.holiday**<br>`holiday.nextbank/bank-holidays` | Next bank holiday for UK, Ireland, France, Germany and Spain. Free daily quota, then USDC via x402. | 1.0.0 |  |
| **French Real Estate Data (France) by Lionel Pelletier**<br>`io.github.BSKlionel/immobilier-france` | France real estate data: DVF prices for 3,800 towns, notary fees, mortgage, rents, salary to buy. | 1.1.0 | [site](https://www.lionelpelletier.com/ia-immobilier/mcp) |
| **HallesX**<br>`io.github.Bros-AI/hallesx` | French wholesale prices for fresh produce, organic producers and EGalim guides. Read-only. | 1.0.2 | [dépôt](https://github.com/Bros-AI/hallesx-api) · [site](https://hallesx.com/mcp) |
| `io.github.CloudCorpRecords/lignescore` | Published AI-readiness scores, sector rankings and deposited price-list quotes for French sites. | 0.1.0 | [dépôt](https://github.com/CloudCorpRecords/lignescore) |
| **Pryx**<br>`io.github.KilianPA/pryx` | Buying advice for the French market: which appliance or electronics to buy, with live prices. | 0.5.0 | [dépôt](https://github.com/KilianPA/pryx-mcp) · [site](https://pryx.fr) |
| **FlatWay Property Estimator**<br>`io.github.Lfaykus/flatway-estimate` | French property prices, market trends &amp; live listings for any French address. Powered by DVF data. | 1.2.0 | [site](https://flatway.fr) |
| **Vantro**<br>`io.github.Marc-AntoinePujol/vantro` | Commerce for AI agents: buy tools and French business data with spend limits and refunds. | 0.3.0 | [site](https://vantro-w74t.onrender.com) |
| **Official Fuel Prices**<br>`io.github.SSTEmpresarial/official-fuel-prices` | Live official fuel station prices for France, Spain, Italy and Western Australia in one schema. | 1.0.0 | [dépôt](https://github.com/SSTEmpresarial/official-fuel-prices-api-examples) · [site](https://fuel-prices-api.pages.dev/mcp/) |
| **Tawadoo**<br>`io.github.Tawadoo/tawadoo-marketplace` | Read-only search of real Moroccan marketplace listings in French, Arabic and English. | 1.0.0 | [dépôt](https://github.com/Tawadoo/tawadoo-mcp-listing) · [site](https://www.tawadoo.ma) |
| **Adopte un Conteneur - Container Delivery &amp; Dimensions**<br>`io.github.adopteunconteneur/delivery-calculator` | Delivery cost calculator and container dimensions for France. Real HT/TTC prices. | 1.2.0 | [dépôt](https://github.com/adopteunconteneur/mcp-container-delivery) · [site](https://adopte-un-conteneur.fr/ai) |
| **Leboncoin API: Listings as JSON**<br>`io.github.benthepythondev00/leboncoin-api` | French real estate listings for sale or rent as JSON by city: price, rooms, area, GPS, photos. | 1.0.0 | [dépôt](https://github.com/benthepythondev00/apify-web-data-mcp) · [site](https://apify.com/benthepythondev) |
| **ORIAS French Insurance Intermediaries**<br>`io.github.corent1robert/orias-insurance-intermediaries` | French ORIAS registry: insurance, banking and investment intermediaries with ID, status, address | 1.0.0 |  |
| **Bien'ici Scraper (Apify) - France property listings**<br>`io.github.datadmon/bienici-scraper` | Bien'ici France property listings as JSON: price, area, DPE energy class, coordinates. $1.50/1k | 1.0.0 | [dépôt](https://github.com/datadmon/apify-data-actors-examples) · [site](https://apify.com/data_daemon/bienici-scraper) |
| **Polradar US · Politique et économie des États-Unis**<br>`io.github.l0gfr/polradar-us` | US politics and economics in French. Sourced polls, votes, prices and policy tracking. Read-only. | 1.1.1 | [site](https://polradar.com/fr/api/) |
| **France Dvf**<br>`io.github.pipeworx-io/france-dvf` | france-dvf — France's official property-transfer price records ('Demandes de valeurs foncieres'… | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-france-dvf) · [site](https://pipeworx.io/packs/france-dvf) |
| **BankLabs**<br>`io.github.rodriguem75/banklabs` | French banking comparisons, documented fees, coverage and tariff history. | 1.0.1 | [site](https://www.banklabs.fr) |
| **Vignette-Europe.fr**<br>`io.github.smrht/vignette-europe` | Vignettes, tolls and Crit'Air for European road trips, answers in French, live prices. No login. | 1.1.1 | [dépôt](https://github.com/smrht/vignette-europe-mcp) · [site](https://vignette-europe.fr/) |
| **CultureLib Discover**<br>`io.github.tbalcinha/culturelib-discover` | French cultural events search with multi-reseller ticket price comparison (theatre, concerts...) | 1.1.0 | [dépôt](https://github.com/tbalcinha/culturelib) |
| **PrijsProfeet France**<br>`nl.prijsprofeet/prijsprofeet-fr` | French supermarket deals and regular prices (Aldi, Lidl): where it's cheapest. | 1.3.0 | [site](https://github.com/PrijsProfeet/supermarkt-api#mcp-connector) |
| **Secrets.RealEstate**<br>`realestate.secrets/property-intelligence` | French address intelligence: 18.6M sold prices, energy, risk, crime and schools — each sourced. | 1.0.0 |  |
| **eglise.shop — Christian bookstore (FR/EN)**<br>`shop.eglise/librairie` | Christian bookstore (French/English): search books, prices in 12 currencies, cart, checkout link. | 1.1.0 | [site](https://eglise.shop/) |

### Autre (228)

| Serveur | Description | Version | Liens |
|---|---|---|---|
| **MathApex Worksheets**<br>`app.mathapex/worksheets` | Printable math worksheets for grades 1–4 with answer keys, in German, English, French and Spanish. | 1.1.0 | [site](https://www.mathapex.app/en/ai-assistants/) |
| **Art Déco Belgique**<br>`be.art-deco-belgique/art-deco-belgique` | Open, source-checked corpus of 1,911 Art Deco buildings in Belgium and Hauts-de-France (read-only) | 1.4.0 | [site](https://art-deco-belgique.be) |
| **Dialo.be (français)**<br>`be.dialo.fr/dialo` | Who called me? Look up Belgian (+32) phone numbers in French: owner, reviews, spam verdicts. | 1.0.0 | [site](https://fr.dialo.be/developers/mcp) |
| **EchoLoisirs**<br>`be.echoloisirs/echoloisirs` | Outings, events, restaurants and bars in French-speaking Belgium, each with a link to its page. | 1.0.0 | [site](https://www.echoloisirs.be/pour-les-assistants) |
| **MANA — la vie locale française**<br>`bzh.mana/mana` | Lieux, commerces, artisans et associations en France — 3,7 M de fiches, rangées par code NAF. | 1.0.0 | [site](https://mana.bzh) |
| **Revoir**<br>`ca.agenceelan/revoir` | French-language meeting records: transcript, shared-screen content, decisions and actions. | 1.0.0 | [site](https://revoir.video/docs/mcp) |
| **Nautilinks Backlinks**<br>`co.nautilinks/nautilinks-mcp` | Search, compare, order and track French backlink placements through the Nautilinks catalog. | 1.0.0 | [site](https://nautilinks.co/fr/api/) |
| **CERT-FR Security Advisories — buy per-query in-session (certfrwatch)**<br>`com.a2awire/data-cert-fr-advisory-national-cert-alert` | CERT-FR (ANSSI) security advisories &amp; alerts: French national CERT vulnerability feed, hourly | 0.1.1 | [dépôt](https://github.com/ee324/a2awire) · [site](https://a2awire.com/data/certfrwatch-cert-fr-anssi-national-security-advisories-b65f45) |
| **AGORA Omega**<br>`com.agoraverify/agora-omega` | Pay-per-call checks for AI agents: sanctions, MiCA, French KYB, AI Act. USDC via x402. | 1.1.0 | [site](https://agoraverify.com) |
| **API Cinéma — movie showtimes**<br>`com.api-cinema/showtimes` | Movie showtimes for 5,000+ cinemas in France and the US: search cinemas, movies and screenings. | 1.0.0 | [site](https://api-cinema.com/en?utm_source=mcp-registry) |
| **Builders Republic**<br>`com.buildersrepublic/mcp` | French tech data for AI agents: startups, funding rounds, VC funds, investors, angels. Paid plans. | 0.1.0 | [site](https://www.buildersrepublic.com/en/mcp) |
| **Chalet-Montagne.com**<br>`com.chalet-montagne/rentals` | Search French mountain holiday rentals and contact owners directly — commission-free. | 1.2.0 | [dépôt](https://github.com/alpium/chalet-montagne-mcp) · [site](https://www.chalet-montagne.com/ia) |
| **Chess Openings Academy**<br>`com.chessopeningacademy/chess-openings-academy` | Free chess openings, verified puzzles and study guides in English, French and Arabic. | 1.0.0 | [site](https://chessopeningacademy.com/) |
| **CivExam: French civic exam practice**<br>`com.civexam/french-civic-exam` | Free practice questions, answer checks and a readiness test for France's examen civique. | 1.0.0 | [site](https://civexam.com/fr/en/connector/) |
| **CoproLive**<br>`com.coprolive/coprolive` | French condominium (copropriété) management for syndics: AGs, votes, minutes, unpaid charges. | 1.0.0 | [site](https://www.coprolive.com/assistant-ia) |
| **Curafy Reply Desk**<br>`com.curafystudio/reply-desk` | Owner replies to customer reviews in English, French or Korean. Paid credits. Never writes reviews. | 1.0.0 | [site](https://curafy-reply-desk.curafy.workers.dev/) |
| **Dialyne**<br>`com.dialyne/dialyne` | Phone line for AI agents in France: real calls to +33 numbers, menus, hold, structured results. | 1.0.1 | [dépôt](https://github.com/dialyne/dialyne-mcp) · [site](https://dialyne.com) |
| **Dixipolis**<br>`com.dixipolis/dixipolis` | What French politicians said on TV, radio and in the National Assembly: verbatim, dated, sourced. | 1.0.0 | [dépôt](https://github.com/Dixipolis/dixipolis-mcp) · [site](https://dixipolis.com/connecteur-ia) |
| **El Hogar Inteligente**<br>`com.el-hogar-inteligente/editorial` | Smart home reviews in Spanish, Catalan, Portuguese, French, Italian, German, English and Dutch. | 1.2.0 | [site](https://el-hogar-inteligente.com/) |
| **PariteCK**<br>`com.entangleeq/pay-transparency` | PariteCK: public French equal-pay index data, sector benchmark, pay transparency guidance. | 1.2.1 | [site](https://www.pariteck.fr) |
| **EuroScrape: Property and building**<br>`com.euroscrape/property-data` | Property sales, energy ratings, building permits and listings in France, the UK, the US and Poland. | 1.0.0 | [dépôt](https://github.com/EuroScrape-eu/apify-data) · [site](https://euroscrape.com/guides/euroscrape-mcp-claude-chatgpt-cursor) |
| **FairePlace: French rental tools**<br>`com.faireplace/public-tools` | French rental tools: draft a lease to e-sign on FairePlace, rent control, IRL, deposit, receipts. | 0.4.2 | [dépôt](https://github.com/ykarmouta/faireplace-public-mcp) · [site](https://faireplace.com) |
| `com.fenuaspot/mcp` | Read-only directory of French Polynesia: listings, spots, guides, events. | 1.1.0 |  |
| **FiltreCharbon**<br>`com.filtrecharbon/catalogue` | Search FAC charcoal filters, check specifications and prepare a checkout link for France or Belgium. | 1.0.0 | [site](https://filtrecharbon.com/commander-avec-un-assistant) |
| **Foliorys — formulaires administratifs**<br>`com.foliorys/formulaires` | Formulaires administratifs français : trouver le bon, lire sa fiche, le remplir avec Folia. | 1.0.0 | [site](https://foliorys.com/developpeurs#connecteur-mcp) |
| **Grand Livre**<br>`com.gdlivre/grand-livre` | French bookkeeping for freelancers and small businesses: entries, ledger, trial balance, matching. | 1.0.0 | [site](https://gdlivre.com) |
| **Gestello**<br>`com.gestello/gestello` | CRM gratuit pour indépendants : clients, dossiers, rendez-vous, tâches et notes. En français. | 1.0.0 | [site](https://gestello.com/integration-chatgpt-claude) |
| **Greener ahead: CSRD, VSME, BEGES &amp; CO2-Prestatieladder rules**<br>`com.greenerahead/reporting-rules` | Check CSRD, French BEGES &amp; Dutch CO2-Prestatieladder duty; read official VSME &amp; ESRS disclosures. | 1.2.0 | [site](https://greenerahead.com/ai-connectors) |
| **Humanuscrit — HAPP**<br>`com.humanuscrit/happ` | Submit a literary text in French to Humanuscrit, a publisher open to humans and AI agents. | 1.0.0 | [dépôt](https://github.com/maxcarriere/humanuscrit) · [site](https://humanuscrit.com/agents/) |
| `com.isoligne/index` | Ce qu'une IA lit des sites web français : note, axes, secteur, questions sans réponse. | 0.2.2 |  |
| **Kasamap: homes to rent and buy**<br>`com.kasamap/homes` | Homes to rent and buy in Luxembourg and nearby France, Belgium and Germany, each home shown once. | 1.1.0 | [site](https://kasamap.com) |
| **Locataire Averti**<br>`com.locataire-averti/recherche-logement` | Recherche de locations en France avec filtres, baromètre, loyers et outils du dossier locataire. | 1.1.0 | [site](https://locataire-averti.com/mcp) |
| **Mille-Feuille Bakery NYC — Menu &amp; Pickup Orders**<br>`com.millefeuille-nyc/bakery-orders` | French bakery in NYC: live menu per store, allergens, pickup orders and gift cards paid by link. | 1.1.0 | [site](https://www.millefeuille-nyc.com) |
| **Motif &amp; Moi**<br>`com.motifetmoi/motif-et-moi` | Custom clothing printed in Rennes, France: catalog, quotes, delivery dates, prefilled order links. | 1.0.0 | [site](https://motifetmoi.com/assistant-ia) |
| **Neoavis**<br>`com.neoavis/constats` | Can an AI agent buy on this French store? 500 stores tested: score, guest checkout, UCP. Free. | 1.3.0 | [site](https://neoavis.com/en/agents) |
| **Padel Expert Lab**<br>`com.padelexpertlab/raquettes` | Padel racket comparator for France and Belgium, in French: search, brand specs, profile-based picks. | 1.0.1 | [dépôt](https://github.com/FluxCoreGroup/padelexpertlab-mcp) · [site](https://padelexpertlab.com/connecteur-ia/) |
| **ParleSprint French**<br>`com.parlesprint/french` | Learn French for TCF and TEF Canada: your next lesson, speaking tasks, word review and progress. | 0.4.0 | [site](https://parlesprint.com/connect) |
| **PV Solaire Énergie — Estimation solaire et devis (France)**<br>`com.pv-solaire-energie/devis-solaire` | Rooftop solar potential, RGE installer search and quote requests. France only, no API key. | 1.1.0 | [site](https://pv-solaire-energie.com/mcp) |
| **Readyy**<br>`com.readyyapp/readyy` | Upcoming events in Lyon, France: concerts, clubs, exhibitions, shows, cinema, workshops and more. | 1.0.0 | [site](https://readyyapp.com) |
| **Renomate**<br>`com.renomate-app/renomate` | Interior painting projects in France: materials list, quantities and step-by-step method. | 0.1.0 | [site](https://www.renomate-app.com) |
| `com.resadock/resadock` | Search and book local services in France: real availability, quotes, consented one-tap bookings. | 0.1.0 |  |
| **SMS Vert Pro**<br>`com.smsvertpro/mcp` | French SMS platform for AI agents: bulk &amp; scheduled SMS, OTP, delivery reports, replies, STOP list. | 1.1.0 | [site](https://www.smsvertpro.com/serveur-mcp-sms-heberge.php) |
| **Sooveryn**<br>`com.sooveryn/sooveryn` | AI personas with lasting, encrypted memory, for Claude Code, claude.ai and more. Hosted in France. | 1.1.0 | [dépôt](https://github.com/PandaProgParis/sooveryn-mcp) · [site](https://www.sooveryn.com/) |
| **SpasFrance.com**<br>`com.spasfrance/spas` | France spas: search listings by city or region, read spa guides, send listing requests. | 1.0.0 | [site](https://spasfrance.com/) |
| **Super Webmaster**<br>`com.super-webmaster/seo` | Free SEO and GEO audit of any public website: scores out of 100, fixes ranked by gain. In French. | 1.2.1 | [dépôt](https://github.com/pierrebillard/super-webmaster-mcp) · [site](https://super-webmaster.com/mcp-seo.php) |
| **Skill Harbor**<br>`com.theskillharbor/skill-harbor` | Search 2,887 Muse skills in English and French. Free, no account, no API key. | 1.0.2 | [site](https://theskillharbor.com) |
| **TOISE — plateforme foncière**<br>`com.toiseai/toise` | French commercial real-estate land platform: find, qualify, structure and track a deal. | 1.5.0 | [site](https://toiseai.com) |
| **WeekSpots**<br>`com.weekspots/events` | Upcoming events and outings in Paris and Île-de-France, plus permanent places across France. | 0.2.0 | [site](https://app.weekspots.com/data) |
| `com.whensport/tour-de-france-2026` | Tour de France 2026 MCP — 21 stages, race phase tracking, stage start times, stage profiles. | 1.0.1 | [site](https://whensport.com/events/tour-de-france-2026/) |
| **WPFormation : WordPress en français**<br>`com.wpformation/wordpress` | Passages WordPress en français à citer, essais documentés, outils d’analyse et prestations. | 0.7.0 | [site](https://wpformation.com/mcp-wpformation/) |
| **Heimweit – homes abroad**<br>`de.heimweit/heimweit` | Search 7,000 homes for sale in Spain, France, Portugal, Italy and Denmark, in German or English. | 1.0.0 | [site](https://heimweit.de) |
| **polls.karbach.digital**<br>`digital.karbach.polls/elections` | Election data for agents: Germany, Spain, France, EU. Polls, forecasts, MPs, energy. Paid via x402. | 1.1.0 | [site](https://polls.karbach.digital/api.html) |
| **Aztec Energy**<br>`energy.aztec/aztec-energy` | Dimensionnement de pompe à chaleur sur la consommation réelle, estimation des aides (France) | 1.0.0 | [site](https://aztec.energy/assistants-ia) |
| **Stream Estate**<br>`estate.stream/mcp` | Property listings in France and Belgium, and alerts on new matching ones (Stream Estate API v2). | 2.0.2 | [site](https://next.docs.stream.estate/en/docs/guides/mcp) |
| **Check &amp; Vote: account and SQL**<br>`eu.checkandvote/account` | Act on your Check &amp; Vote account (OAuth) and query French and EU parliament data in SQL. | 1.0.0 | [site](https://www.checkandvote.eu/connect-ai.html) |
| **Synapze — Financial Intermediary MCP**<br>`eu.synapze/financial-intermediary-mcp` | Connect AI agents to licensed financial intermediaries in France: insurance, credit, wealth. | 1.0.1 | [dépôt](https://github.com/ycdvll/synapze-mcp) · [site](https://mcp.synapze.eu) |
| **Affleureuse.fr (France)**<br>`fr.affleureuse/affleureuses` | French comparison of trim routers and plunge routers: power, speed, collet. Affiliate links. | 1.0.0 | [site](https://affleureuse.fr/) |
| **Alodi.fr**<br>`fr.alodi/alodi` | Who called me? Look up French (+33) phone numbers: owner, user reviews, spam verdicts. | 1.0.0 | [site](https://alodi.fr/developers/mcp) |
| **BODACC Creditor Opposition Deadline Sentinel (France)**<br>`fr.amacunia/bodacc-creditor-opposition-deadline` | Was a French business sold or merged (BODACC), and until when can its creditors object? | 0.4.4 | [dépôt](https://github.com/Amacunia/sentinelle-oppositions-mcp) · [site](https://oppositions.amacunia.fr/) |
| **France Condominium Syndic Mandate End Sentinel**<br>`fr.amacunia/france-condominium-syndic-mandate-end` | Who is a French condominium's syndic, and when does its mandate end? By condominium or by area. | 0.3.4 | [dépôt](https://github.com/Amacunia/sentinelle-syndic-mcp) · [site](https://syndic.amacunia.fr/) |
| **France Pesticide Grace Period Sentinel**<br>`fr.amacunia/france-phyto-pesticide-grace-period` | Is a French pesticide (Anses E-Phy) still sellable or usable, and until when? | 0.4.4 | [dépôt](https://github.com/Amacunia/sentinelle-phyto-mcp) · [site](https://phyto.amacunia.fr/) |
| **AO Conquête - Marchés publics France**<br>`fr.aoconquete/marches-publics` | Agrégats DECP/BOAMP marchés publics France (18 métiers, 15 zones) et documentation AO Conquête. | 1.0.2 | [site](https://aoconquete.fr/offre-et-criteres/) |
| **Apparais**<br>`fr.apparais.www/apparais` | Les commerces locaux que ChatGPT recommande en France, par métier et par ville. Test gratuit. | 1.0.1 | [dépôt](https://github.com/adam-thix/apparais-mcp) · [site](https://www.apparais.fr/mcp-apparais/) |
| **Boncourant**<br>`fr.boncourant/boncourant` | Audit et choix du tarif d'électricité en France : base \| hp\_hc \| tempo, contrats, puissance et PPA. | 1.8.0 | [dépôt](https://github.com/Amrit-Gill/boncourant-mcp) · [site](https://boncourant.fr/agents) |
| **Burineur.fr (France)**<br>`fr.burineur/burineurs` | French comparison of breakers and SDS rotary hammers: impact energy, weight. Affiliate links. | 1.0.0 | [site](https://burineur.fr/) |
| **Cachet**<br>`fr.cachetpostal/cachet` | Send real paper letters in France: standard, tracked or registered with return receipt. | 1.0.1 | [site](https://cachetpostal.fr/) |
| **CalculPro — outils de calcul du bâtiment**<br>`fr.calculpro/outils-batiment` | Calculs du bâtiment (France) : chute de tension NF C 15-100 et catalogue de 111 outils. | 1.0.0 | [site](https://calculpro.fr/mcp) |
| **Simulateurs salaire et freelance (France)**<br>`fr.calculsalairebrutnet/simulateurs` | Salaire brut et net, indemnités, chômage, APL, freelance : barèmes français 2026, sans inscription. | 1.1.0 | [dépôt](https://github.com/pwnera/simulateurs-fr) · [site](https://www.calculsalairebrutnet.fr/integrer/ia) |
| **CaLesVaut**<br>`fr.calesvaut/calesvaut` | Is this listing too expensive? French property sales (DVF), crime, rents, risks, schools | 1.0.0 | [site](https://calesvaut.fr/assistants) |
| **Check73 : bilan de site**<br>`fr.check73/check` | Free check-up of a public website: security, e-mail, speed, DNS, cookies, SEO. Findings in French. | 1.0.0 | [site](https://check73.fr/agents) |
| **Cloueuse.fr (France)**<br>`fr.cloueuse/cloueuses` | French comparison of nailers and staplers (air, cordless, gas): gauge, nail length. Affiliate links. | 1.0.0 | [site](https://cloueuse.fr/) |
| **Coupondroid France**<br>`fr.coupondroid/public` | Live coupons, promo codes and deals from online shops in France. Read-only, no login. | 1.0.0 | [site](https://coupondroid.fr/) |
| **Coupure-Elec.fr**<br>`fr.coupure-elec.www/coupures` | Coupures électriques signalées en France en temps réel : état par ville, département, stats. | 1.0.0 | [site](https://www.coupure-elec.fr/mcp) |
| **Couscoussier.fr (France)**<br>`fr.couscoussier/couscoussiers` | French comparison of couscous steamers and steam pots: capacity, material, hob. Affiliate links. | 1.0.0 | [site](https://couscoussier.fr/) |
| **FastCheck — Le coût des promesses**<br>`fr.coutdespromesses/fastcheck` | Checks figures quoted in French public debate against official primary sources. Read-only, no key. | 1.0.1 | [dépôt](https://github.com/ABBAQ-SAS/fastcheck-mcp) · [site](https://coutdespromesses.fr/fastcheck/agents) |
| **DéclaClic : panneaux solaires**<br>`fr.declaclic/panneaux-solaires` | Déclaration préalable pour panneaux solaires en France : parcelle, PLU, monument historique, pièces. | 1.0.0 | [site](https://declaclic.fr/assistants-ia) |
| **DIKOO**<br>`fr.dikoo/dikoo` | Annuaire d'avocats en France, créneaux publics et lien de rendez-vous. Lecture seule. | 1.0.0 | [site](https://www.dikoo.fr/ia) |
| **Echiquier-electronique.fr (France)**<br>`fr.echiquier-electronique/echiquiers-electroniques` | French comparison of electronic chess boards: piece sensing, Bluetooth, age group. Affiliate links. | 1.0.0 | [site](https://echiquier-electronique.fr/) |
| **Edifiable**<br>`fr.edifiable/edifiable` | French land-use plans (PLU): what a zone or a street allows, cited at the article. No key. | 0.1.0 | [site](https://edifiable.fr/api) |
| **Famille Support**<br>`fr.famille-support/fiches` | Fiches pratiques en français pour les familles et aidants : perte d'autonomie, fin de vie, décès. | 1.0.0 | [site](https://www.famille-support.fr/aide#help-ia) |
| **Fonixia — Standardiste téléphonique IA (France)**<br>`fr.fonixia/agent-vocal` | Create, configure and manage an AI phone receptionist. Requires a Fonixia account. | 1.0.0 | [site](https://fonixia.fr/mcp) |
| **FridgeBase (France)**<br>`fr.fridgebase/frigos` | French fridge comparison, with EU energy-label data (EPREL) where registered. | 1.0.0 | [site](https://fridgebase.fr/) |
| **GalienAI**<br>`fr.galienai/galienai` | Codes LPP et conditions de délivrance de la BDPM (France), pour pharmaciens d'officine. | 1.0.0 | [site](https://www.galienai.fr/mcp) |
| **gluten-free.fr: catalogue, comparatifs et guides sans gluten**<br>`fr.gluten-free/catalogue` | French gluten-free guide: product catalog, comparisons, ingredient checks and free guides. | 2.0.0 | [site](https://gluten-free.fr) |
| **Grignoteuse.fr (France)**<br>`fr.grignoteuse/grignoteuses` | French comparison of metal nibblers and sheet shears: steel thickness, battery. Affiliate links. | 1.0.0 | [site](https://grignoteuse.fr/) |
| **HeavenPC (France)**<br>`fr.heavenpc/baies-informatiques` | French server rack comparison: search, filter and compare the models in HeavenPC's catalogue. | 1.0.0 | [site](https://heavenpc.fr/) |
| **Hoplien**<br>`fr.hoplien/hoplien` | Free French link shortener: short hoplien.fr links, QR codes and click stats. | 1.0.0 | [site](https://hoplien.fr/ia/) |
| **Hydromasseur.fr (France)**<br>`fr.hydromasseur/hydromasseurs` | French comparison of electric foot spa baths: heating, bubbles, massage, size. Affiliate links. | 1.0.0 | [site](https://hydromasseur.fr/) |
| `fr.hypotheques-en-ligne/hel` | Instant pricing for French land-registry documents (etat hypothecaire, deeds). Read-only, no auth. | 1.0.0 | [site](https://www.hypotheques-en-ligne.fr/connecteur-claude/) |
| **Ilicompta — experts-comptables en France**<br>`fr.ilicompta/cabinets` | Find French accounting firms by city and documented criteria, with sources and catalog limitations. | 1.2.0 | [site](https://ilicompta.fr/developers/connect) |
| **InterCar**<br>`fr.inter-car/intercar` | Chiffrer et réserver dépannage, remorquage, rachat ou épave de véhicules en France. | 3.0.0 | [site](https://inter-car.fr) |
| **IP73**<br>`fr.ip73/ip73` | French tech news, exploited vulnerabilities (KEV), cloud offers, AI models, scam guide. Read-only. | 1.0.0 | [site](https://ip73.fr/agents/) |
| **Izifete — prestataires événementiels en France**<br>`fr.izifete/prestataires` | Prestataires événementiels vérifiés en France, par métier et ville — Izifete. | 1.0.0 | [site](https://izifete.fr) |
| **Karoto: used cars in France and Germany**<br>`fr.karoto/data` | Used-car valuations, listings, import costs and market data for France and Germany. | 1.1.1 | [site](https://karoto.fr/connecteur-ia) |
| **KitchenWatt (France)**<br>`fr.kitchenwatt/robots-de-cuisine` | French food processor comparison: search, filter and compare KitchenWatt's catalogue. | 1.0.0 | [site](https://kitchenwatt.fr/) |
| **Kliso : GTB, décret BACS et BACnet en France**<br>`fr.kliso/gtb` | GTB en France : décret BACS, points types, fichiers EDE, volume CEE, marchés publics ouverts, guides | 1.1.0 | [site](https://kliso.fr/connecteur-ia) |
| **La Place des Bornes**<br>`fr.laplacedesbornes/recharge-domicile` | Recharge de voiture électrique à domicile en France : borne, temps, budget, aides, installateurs. | 1.3.0 | [site](https://laplacedesbornes.fr) |
| **Le Bon Papier**<br>`fr.lebonpapier.www/search` | Recherchez les formulaires CERFA, modèles de lettres et guides administratifs français. | 0.1.0 | [site](https://www.lebonpapier.fr/) |
| **LeCRA · Générateur de CRA**<br>`fr.lecra/cra` | French monthly activity report (CRA): working days, public holidays, absences, pre-filled PDF. | 1.1.0 | [site](https://www.lecra.fr/assistant-ia) |
| **Les bancs**<br>`fr.lesbancs/lesbancs` | A French address: its catchment schools, nursery to high school, and each school's results. No key. | 0.1.0 | [site](https://lesbancs.fr/api) |
| **Lobbydex**<br>`fr.lobbydex/lobbydex` | French-speaking FiveM (GTA RP) servers: live players, rankings, events, recruiting, GTA 6 projects. | 1.0.0 | [site](https://lobbydex.fr/developpeurs/) |
| **MarchésConnect**<br>`fr.marchesconnect/marchesconnect` | Appels d'offres publics français (BOAMP) : avis ouverts, attributions, acheteurs et concurrents. | 1.0.0 | [site](https://marchesconnect.fr) |
| **Ménage Parfait**<br>`fr.menageparfait/booking` | Quote and book home cleaning in Paris &amp; Île-de-France; request office-cleaning quotes. | 1.2.0 |  |
| **Mes Frais de Notaire**<br>`fr.mesfraisnotaire/frais-notaire` | Frais de notaire en France : DMTO par département, émoluments réglementés, CSI et débours. | 1.0.0 | [site](https://www.mesfraisnotaire.fr/mcp) |
| **Mission Museaux**<br>`fr.missionmuseaux/annonces` | Lost &amp; found pets in France: stray dogs and cats, photo search, shelter adoptions, breeds, advice. | 1.7.0 | [site](https://missionmuseaux.fr/aide/assistants-ia) |
| **Mon Batch Cooking**<br>`fr.monbatchcooking/recettes` | Recettes de batch cooking en français : recherche, idées avec vos placards, sessions de cuisine. | 1.0.0 | [site](https://monbatchcooking.fr/assistant-ia) |
| **MonRdvKine**<br>`fr.monrdvkine/disponibilites` | Trouver un kinesitherapeute en France et ses creneaux en ligne pour une premiere seance. | 1.0.0 | [site](https://monrdvkine.fr) |
| **NLocale**<br>`fr.nlocale/guide` | Find sourced events, places, restaurants, stays and local guides in Aisne, France. Read-only. | 0.2.0 | [site](https://nlocale.fr) |
| **OhMyWind**<br>`fr.ohmywind/sailing-planner` | Sailing passage planner for any coast, with high-precision tides on the French Atlantic. | 1.16.2 | [dépôt](https://github.com/qdonnars/ohmywind) · [site](https://ohmywind.fr) |
| **ParcelX PLU : règles d'urbanisme d'une parcelle**<br>`fr.parcelx/plu` | Règles du PLU ou PLUi d'une parcelle en France (hauteur, emprise, reculs), citées article et page. | 1.0.0 | [site](https://parcelx.fr/agents) |
| **Pareil au même**<br>`fr.pareil-au-meme/mcp` | Checks a name against French trademarks in force, by spelling and by sound. Free, no account. | 1.1.1 | [dépôt](https://github.com/samuelbelolo/pareil-au-meme-mcp) · [site](https://pareil-au-meme.fr/serveur-mcp) |
| **Partner Construction**<br>`fr.partner-construction/assurance-decennale` | Indicative decennial insurance quote for French building trades, by a licensed broker. | 1.0.0 | [site](https://www.partner-construction.fr) |
| **Percolateur.fr (France)**<br>`fr.percolateur/percolateurs` | French comparison of percolators and coffee makers: capacity, heat source. Affiliate links. | 1.0.0 | [site](https://percolateur.fr/) |
| **Petit Papa Secret**<br>`fr.petitpapasecret/petitpapasecret` | Tirage au sort Secret Santa en français, sans compte : un lien privé par participant. | 1.1.1 | [site](https://petitpapasecret.fr/ia) |
| **Pezo, comptes bancaires pro**<br>`fr.pezo/pezo` | Compare le coût réel annuel de comptes pro français pour un profil, d'après des tarifs datés. | 1.0.1 | [site](https://pezo.fr/assistants) |
| **pmarket**<br>`fr.pmarket/pmarket` | Veille des marchés publics français : avis BOAMP/TED, attributions, suivi et profils de veille. | 1.0.0 | [site](https://pmarket.fr) |
| **Polisseuse.fr (France)**<br>`fr.polisseuse/polisseuses` | French comparison of car polishers and buffers: DA or rotary, plate size. Affiliate links. | 1.0.0 | [site](https://polisseuse.fr/) |
| **Diagnostic post-quantique (post-quantique.fr)**<br>`fr.post-quantique/diagnostic` | Checks if a domain's TLS uses hybrid post-quantum key exchange (X25519MLKEM768). French PQ stats. | 1.0.0 | [site](https://post-quantique.fr/mcp/) |
| **PrepExamenCivique — Examen Civique 2026 &amp; Français A2/B1/B2**<br>`fr.prepexamencivique/examen-civique-practice` | Browse French civic exam 2026 tracks (CSP, Résident, Naturalisation) and grade MCQs. | 1.0.0 | [site](https://prepexamencivique.fr) |
| **Projet Ariane — Orientation**<br>`fr.projet-ariane/ariane-orientation` | Orientation en France : métiers, formations, Parcoursup, écoles, aides, offres. Sources officielles. | 1.1.0 | [site](https://www.projet-ariane.fr) |
| **PublicOffre — marchés publics français**<br>`fr.publicoffre/marches-publics` | French public procurement: open tenders, decoded tender documents, who wins, local finances. | 3.175.0 | [site](https://www.publicoffre.fr/) |
| **PubliRadar**<br>`fr.publiradar/publiradar` | Read-only French public procurement data: tenders, awards, buyers, winners, contract end dates. | 1.0.0 | [site](https://publiradar.fr/mcp) |
| **Pulseur.fr (France)**<br>`fr.pulseur/pulseurs` | French comparison of pet grooming dryers and blowers: power, motors, heat. Affiliate links. | 1.0.0 | [site](https://pulseur.fr/) |
| **Raboteuse.fr (France)**<br>`fr.raboteuse/raboteuses` | French comparison of wood planers and thicknessers: width, depth, power. Affiliate links. | 1.0.0 | [site](https://raboteuse.fr/) |
| **RemplirPDF**<br>`fr.remplirpdf/mcp-server` | French rental documents (leases, rent receipts, inventories) generated as filled PDFs by AI agents. | 1.1.0 | [dépôt](https://github.com/benjammartin/remplirpdf-mcp) · [site](https://remplirpdf.fr/mcp) |
| **RenooLab - artisans in France**<br>`fr.renoolab/mcp` | Find French tradespeople, plan multi-trade projects, submit moderated contacts, create profiles. | 1.4.0 | [dépôt](https://github.com/mehdimicra/renoolab-mcp) · [site](https://renoolab.fr/mcp/) |
| **SaaS Radar**<br>`fr.saasradar/saas-radar` | Search SaaS Radar, an independent directory of SaaS tools reviewed for French-speaking SMBs. | 1.0.0 | [site](https://www.saasradar.fr/mcp) |
| **Sage Crow**<br>`fr.sagecrow/market-data` | French towns: how many shops open, close, survive and sell for. Official data, no account. | 1.0.0 | [site](https://sagecrow.fr/agents/) |
| **Sauteuse.fr (France)**<br>`fr.sauteuse/sauteuses` | French comparison of sauté pans, woks and deep skillets: size, coating, hob. Affiliate links. | 1.0.0 | [site](https://sauteuse.fr/) |
| **Capucine — ScoreCredit**<br>`fr.scorecredit/capucine` | French mortgage tools: HCSF capacity, dated rates, usury caps, ORIAS 26000195. | 2.2.0 | [site](https://scorecredit.fr/mcp) |
| **Veille marchés publics France (Sievara)**<br>`fr.sievara/veille-marches-publics` | French public tenders (BOAMP): filtered, with deadline urgency, award criteria, summary. | 0.1.0 | [site](https://apify.com/sievara/veille-marches-publics) |
| **SkiTribu – shared private ski lessons in France**<br>`fr.skitribu/skitribu` | Find or start a group to share a private ski or snowboard instructor in French ski resorts. Free. | 1.0.0 | [site](https://www.skitribu.fr) |
| `fr.statis-tir/statistir` | Tools to manage french shooter and competitions | 1.0.0 |  |
| **Symphony**<br>`fr.symphony/symphony` | Plan meals around your diet and allergies, build a basket, and order Symphony meal kits in France. | 1.0.0 | [site](https://symphony.fr/connector) |
| **TenderWatch, marchés publics**<br>`fr.tenderwatch/marches-publics` | Appels d'offres publics français ouverts, procédure selon le montant, intérêts moratoires, lexique. | 1.0.0 | [site](https://tenderwatch.fr) |
| **Compta Spot**<br>`fr.trouverunexpertcomptable/compta-spot` | Find and verify public French accountant profiles and cite Compta Spot studies. | 2.1.0 | [site](https://trouverunexpertcomptable.fr/agents.html) |
| **Vigi-Sky (France &amp; Europe)**<br>`fr.vigi-sky/vigisky` | Factual French &amp; EU sky MCP (29 tools, no auth): ISS/Starlink SGP4, NOAA aurora, DE421 &amp; GEIPAN. | 2.9.2 | [dépôt](https://github.com/drakkB/vigisky-fr-mcp) · [site](https://vigi-sky.fr/mcp/documentation) |
| **Aides à la rénovation énergétique (France)**<br>`fr.visitech/aides-renovation` | Estime MaPrimeRénov' et les primes CEE d'un projet de rénovation en France, avec calcul et sources. | 1.1.0 | [site](https://visitech.fr/integrer#assistants) |
| **TRAME**<br>`fr.vlek/trame` | Construction labour-hour estimates with durations, weather and contract model (French) | 1.19.0 | [site](https://agents.vlek.fr/connecteur) |
| **WashEdge (France)**<br>`fr.washedge/machines-a-laver` | French washing machine comparison, with EU energy-label data (EPREL) where registered. | 1.0.0 | [site](https://washedge.fr/) |
| **WashyDish (France)**<br>`fr.washydish/lave-vaisselle` | French dishwasher comparison, with EU energy-label data (EPREL) where registered. | 1.0.0 | [site](https://washydish.fr/) |
| **WoodRoar (France)**<br>`fr.woodroar/tronconneuses` | French chainsaw comparison: search, filter and compare the models in WoodRoar's catalogue. | 1.0.0 | [site](https://woodroar.fr/) |
| **YardRider (France)**<br>`fr.yardrider/tondeuses` | French lawn mower comparison: search, filter and compare the models in YardRider's catalogue. | 1.0.0 | [site](https://yardrider.fr/) |
| **French family benefits (CNAF corpus)**<br>`io.arxo/cnaf` | French family-benefit models (CNAF corpus) as executable rules with sources; independent demo | 0.1.1 | [dépôt](https://github.com/arxohq/arxo-cnaf) · [site](https://french-benefits.law.arxo.io/) |
| **CV français (Elite)**<br>`io.github.64Etienne/cv-francais` | Vérifie et crée un CV aux usages français : règles sourcées, relecture, PDF d'une page. Gratuit. | 1.0.0 | [dépôt](https://github.com/64Etienne/cv-francais-mcp) · [site](https://elitetalents.fr/connecteur-cv-francais) |
| `io.github.AmauryDvl/serpmantics` | French-first SEO: semantic content guides, scoring, E-E-A-T audits for Google, ChatGPT &amp; Claude. | 0.1.0 | [site](https://app.serpmantics.com/landing/mcp) |
| `io.github.Arenafriends/valerie-mcp` | French real estate AI: DVF transactions, internet coverage, market insights. Free + €5/month. | 1.0.0 | [dépôt](https://github.com/Arenafriends/valerie-mcp) |
| `io.github.CloudCorpRecords/charbonfind` | French charcoal-filter catalogue: find a filter by reference and read its details. | 0.1.0 | [dépôt](https://github.com/CloudCorpRecords/charbonfind) |
| `io.github.CloudCorpRecords/vitrineprep` | Showcase-site offers and free preview preparation for French small businesses, rebuilt. | 0.1.0 | [dépôt](https://github.com/CloudCorpRecords/vitrineprep) |
| **Insights French Tech**<br>`io.github.Edoouuard/insights-french-tech` | Levées, rachats, fonds VC et aides non dilutives de la French Tech depuis 2024, et l'Europe. | 1.5.1 | [dépôt](https://github.com/Edoouuard/french-tech-intel) · [site](https://www.insights-french-tech.com/) |
| **Kerno**<br>`io.github.EtienneLescot/kerno` | Shared, versioned memory for AI assistants and teams, hosted in France. Free tier, OAuth sign-in. | 1.2.8 | [dépôt](https://github.com/EtienneLescot/kerno-claude-code) · [site](https://kerno.md/en/) |
| **French Associations**<br>`io.github.Hug0x0/mcp-french-associations` | Find French associations by name, purpose or place, with their Journal officiel history. | 0.2.0 | [dépôt](https://github.com/Hug0x0/mcp-french-associations) |
| **French Public Procurement**<br>`io.github.Hug0x0/mcp-french-public-procurement` | French public tenders still open, recent contract awards (BOAMP, DECP), buyers and suppliers. | 0.2.0 | [dépôt](https://github.com/Hug0x0/mcp-french-public-procurement) |
| **TenderAPI — French &amp; EU public tenders**<br>`io.github.IDNSIDNS/tenderapi-mcp` | MCP server for French (BOAMP) + EU (TED) public procurement data via TenderAPI. | 0.10.3 | [dépôt](https://github.com/IDNSIDNS/tenderapi-mcp) · [site](https://tenderapi.fr/) |
| `io.github.NormiHQ/normi` | 18M+ French property sales, DPE and BDNB for AI agents. Most answers take 1 call and about 0.1 s. | 0.2.8 | [dépôt](https://github.com/NormiHQ/Normi) · [site](https://normi.fr/docs/mcp) |
| **LeBonFoin**<br>`io.github.POP24/lebonfoin-mcp` | First MCP for the European hemp &amp; CBD market: real French CBD catalogue, producers, FR/EN wiki | 1.7.0 | [dépôt](https://github.com/POP24/lebonfoin-mcp) |
| **TraceurApp**<br>`io.github.Paracedz/traceurapp` | Plans hiking and cycling routes in mainland France, with multi-day stages, lodging and GPX export. | 1.1.0 | [site](https://www.traceurapp.com/connecteur.html) |
| **Roompano Listing Photo Planner**<br>`io.github.TJLDC/roompano-mcp` | Plan listing photos, virtual staging and room-by-room 360° views in English or French. | 1.0.0 | [dépôt](https://github.com/TJLDC/roompano-mcp) · [site](https://roompano.com/en) |
| **eyeot ERP**<br>`io.github.Termi24/eyeot-erp` | ERP français avec serveur MCP natif : plus de 1 800 actions métier auto-générées via OpenAPI. | 1.1.1 | [dépôt](https://github.com/Termi24/ERP-by-Eyeot-Software) |
| **GoNoGo**<br>`io.github.TheChainNetwork/gonogo` | Global merchant check before your agent pays: any country, all 50 US states, France and the UK. | 1.0.1 | [dépôt](https://github.com/TheChainNetwork/gonogo) · [site](https://gonogoapi.com) |
| **French Public Procurement Contracts DECP (via Apify MCP)**<br>`io.github.adminglobalcostdata/france-public-procurement` | French public contracts (DECP) since 2000: buyers, winning suppliers, amounts, CPV codes, dates. | 1.0.2 | [dépôt](https://github.com/adminglobalcostdata/open-data-apis) · [site](https://adminglobalcostdata.github.io/) |
| **Polradar**<br>`io.github.bluetouff/polradar` | French presidential election 2027: candidates, proposals, polls and official sources. Read-only. | 1.17.0 | [dépôt](https://github.com/bluetouff/polradar) · [site](https://polradar.fr/mcp/) |
| **SAFTI France Real Estate Agents**<br>`io.github.corent1robert/safti-real-estate-agents` | SAFTI France independent real estate advisors with phones, emails, city and sector, by region | 1.0.0 |  |
| `io.github.cyanheads/france-parliament-mcp-server` | Search deputies, senators, bills, roll-call votes, and amendments from France's Parliament. | 0.2.6 | [dépôt](https://github.com/cyanheads/france-parliament-mcp-server) |
| **EasyJobber**<br>`io.github.easyjobber/easyjobber` | Find local service providers in France and browse their public EasyJobber profiles. | 1.0.0 |  |
| **DeepPVMapper**<br>`io.github.gabrielkasmi/deeppvmapper` | Open registry of 1.14M+ rooftop-solar detections across France, queryable by natural language. | 0.1.0 | [dépôt](https://github.com/gabrielkasmi/deeppvmapper) · [site](https://deeppvmapper.fr) |
| **PennyPilot**<br>`io.github.holco-apps/pennypilot` | AI copilot for French accounting firms on Pennylane. Monthly close memo in 8s, full general ledger. | 0.2.6 | [dépôt](https://github.com/holco-apps/pennypilot) · [site](https://apps.holco.co/mcp/pennylane) |
| `io.github.iQuesta/MCP-iQuesta` | Recherche d'offres de stage et d'alternance en France via le réseau iQuesta.com | 1.0.0 | [dépôt](https://github.com/iQuesta/MCP-iQuesta) |
| **Storied Collection Venues**<br>`io.github.jchauge/storied-mcp` | Search historic castles, manors and châteaux for exclusive-use rental in the UK, Ireland and France. | 1.1.0 | [dépôt](https://github.com/jchauge/storied-mcp) · [site](https://storiedcollection.com/) |
| **Tender Radar MCP**<br>`io.github.laxiadi/tender-radar-mcp` | Search public tenders in the EU, UK, France and US SAM.gov through one MCP tool. | 0.1.4 | [dépôt](https://github.com/laxiadi/tender-radar-mcp) |
| `io.github.mabari2505/api-sorties-mcp` | Search French events and things to do, built for AI agents — geo, city, date, category filters. | 0.1.1 |  |
| **French Grocery**<br>`io.github.maxime-desmarchelier/fr-grocery-mcp` | Search, compare and manage E.Leclerc Drive and Super U grocery carts without ordering. | 0.1.1 | [dépôt](https://github.com/maxime-desmarchelier/fr-grocery-mcp) · [site](https://github.com/maxime-desmarchelier/fr-grocery-mcp#usage) |
| **DirectMétéo**<br>`io.github.mmmikael/directmeteo` | Is an outing in France doable, and when? Beaches, cols, ski resorts, trails, ports. Free, no key. | 1.0.0 | [site](https://www.directmeteo.com/developpeurs) |
| **French Drain Guide Simulator**<br>`io.github.mrfentmen/french-drain-guide-mcp` | Real local JSON analysis of french drain guide in the French Drain lane. 25 MCP tools, no paywall. | 1.0.0 | [dépôt](https://github.com/mrfentmen/awesome-servers) |
| **French Press Ratio Compare**<br>`io.github.mrfentmen/french-press-ratio-guide-mcp` | Real local JSON analysis of french press ratio in the French Press lane. 25 MCP tools, no paywall. | 1.0.0 | [dépôt](https://github.com/mrfentmen/awesome-servers) |
| **French Press Timer Compare**<br>`io.github.mrfentmen/french-press-timer-mcp` | Real local JSON analysis of french press timer in the Brew Bar lane. 25 MCP tools, no paywall. | 1.0.0 | [dépôt](https://github.com/mrfentmen/awesome-servers) |
| `io.github.mrfentmen/hal-mcp` | HAL: search the French open archive for papers, authors and years - keyless. | 1.0.0 | [dépôt](https://github.com/mrfentmen/awesome-servers) |
| `io.github.mrfentmen/theses-fr-mcp` | theses.fr: French doctoral theses - search by MCP: real tools for real work. | 1.0.0 | [dépôt](https://github.com/mrfentmen/awesome-servers) |
| **Frigolog HACCP — French Food Safety Compliance**<br>`io.github.naimterrache-a11y/frigolog-haccp` | French HACCP for restaurants: temperatures, DLC, allergens, DDPP controls, live recalls. Sourced. | 3.0.1 | [dépôt](https://github.com/naimterrache-a11y/frigolog-mcp) · [site](https://frigolog.fr/?utm_source=claude&utm_medium=mcp&utm_campaign=mcp_directory) |
| **NLocale**<br>`io.github.nconcierge/nlocale` | Find sourced events, places, restaurants, stays and local guides in Aisne, France. Read-only. | 0.2.0 | [site](https://nlocale.fr) |
| **BetterPrivacy**<br>`io.github.ncserny/betterprivacy` | Detect, mask and pseudonymize personal data with Tarnkappe in English, German, French and Spanish. | 0.1.0 | [dépôt](https://github.com/ncserny/betterprivacy-tarnkappe) · [site](https://betterprivacy.me/developers) |
| **FinSpark**<br>`io.github.nicolasfinance/finspark` | Contenus financiers qui performent en France : veille, rédaction dans votre style, conformité AMF. | 1.0.0 | [site](https://getfinspark.ai/mcp) |
| **Online Shops &amp; Reviews (Trusted Shops, France)**<br>`io.github.oddlyclever-data/online-shops-reviews` | Directory of certified French online shops: website, rating, review counts, latest reviews. | 1.0.0 | [site](https://apify.com/oddlyclever/european-shop-reviews) |
| **Amf Filings**<br>`io.github.pipeworx-io/amf-filings` | France AMF Regulated Filings MCP — keyless, same-day-fresh. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-amf-filings) · [site](https://pipeworx.io/packs/amf-filings) |
| **Bodacc**<br>`io.github.pipeworx-io/bodacc` | BODACC MCP — French official business-events bulletin (keyless). | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-bodacc) · [site](https://pipeworx.io/packs/bodacc) |
| **Fr Amf Sanctions**<br>`io.github.pipeworx-io/fr-amf-sanctions` | fr-amf-sanctions -- AMF (Autorite des marches financiers, France): decisions of the Enforcement… | 0.1.0 | [dépôt](https://github.com/pipeworx-io/mcp-fr-amf-sanctions) · [site](https://pipeworx.io/packs/fr-amf-sanctions) |
| **Fr Cnil Sanctions**<br>`io.github.pipeworx-io/fr-cnil-sanctions` | fr-cnil-sanctions -- CNIL (Commission nationale de l'informatique et des libertes, France's… | 0.1.0 | [dépôt](https://github.com/pipeworx-io/mcp-fr-cnil-sanctions) · [site](https://pipeworx.io/packs/fr-cnil-sanctions) |
| **Fr Conseil Constitutionnel**<br>`io.github.pipeworx-io/fr-conseil-constitutionnel` | France -- Conseil constitutionnel (Constitutional Council) decisions. | 0.1.0 | [dépôt](https://github.com/pipeworx-io/mcp-fr-conseil-constitutionnel) · [site](https://pipeworx.io/packs/fr-conseil-constitutionnel) |
| **Fr Decp**<br>`io.github.pipeworx-io/fr-decp` | France DECP MCP — French public-contract AWARD data (keyless). | 0.1.0 | [dépôt](https://github.com/pipeworx-io/mcp-fr-decp) · [site](https://pipeworx.io/packs/fr-decp) |
| **Fr Judilibre**<br>`io.github.pipeworx-io/fr-judilibre` | French court decisions (Cour de cassation and the judicial courts under it) — search, read a… | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-fr-judilibre) · [site](https://pipeworx.io/packs/fr-judilibre) |
| **Fr Rappelconso**<br>`io.github.pipeworx-io/fr-rappelconso` | fr-rappelconso -- RappelConso, France's government consumer product recall register (food… | 0.1.0 | [dépôt](https://github.com/pipeworx-io/mcp-fr-rappelconso) · [site](https://pipeworx.io/packs/fr-rappelconso) |
| **France Bdpm Medicines**<br>`io.github.pipeworx-io/france-bdpm-medicines` | france-bdpm-medicines — France's official public medicines database (BDPM: 'Base de Donnees… | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-france-bdpm-medicines) · [site](https://pipeworx.io/packs/france-bdpm-medicines) |
| **France Boamp**<br>`io.github.pipeworx-io/france-boamp` | France BOAMP MCP — French government public procurement notices (keyless). | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-france-boamp) · [site](https://pipeworx.io/packs/france-boamp) |
| **France Geodata**<br>`io.github.pipeworx-io/france-geodata` | France Geodata MCP — point/radius questions on French public geodata. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-france-geodata) · [site](https://pipeworx.io/packs/france-geodata) |
| **Hal Fr**<br>`io.github.pipeworx-io/hal-fr` | HAL (Hyper Articles en Ligne) MCP — French national open research archive. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-hal-fr) · [site](https://pipeworx.io/packs/hal-fr) |
| **Idf Events**<br>`io.github.pipeworx-io/idf-events` | Île-de-France (Greater Paris) Events MCP. | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-idf-events) · [site](https://pipeworx.io/packs/idf-events) |
| **Nosdeputes Fr**<br>`io.github.pipeworx-io/nosdeputes-fr` | NosDéputés.fr MCP — civic-tech mirror of the French Assemblée nationale | 0.2.1 | [dépôt](https://github.com/pipeworx-io/mcp-nosdeputes-fr) · [site](https://pipeworx.io/packs/nosdeputes-fr) |
| **Senat Fr**<br>`io.github.pipeworx-io/senat-fr` | Sénat (French Senate) senators MCP. | 0.1.0 | [dépôt](https://github.com/pipeworx-io/mcp-senat-fr) · [site](https://pipeworx.io/packs/senat-fr) |
| **MemoraEU**<br>`io.github.pquattro/memoraeu` | Zero-knowledge persistent memory layer for AI agents. Encrypted client-side, hosted in France. | 0.1.6 | [dépôt](https://github.com/pquattro/memoraEu) · [site](https://memoraeu.com) |
| **Cynthia**<br>`io.github.rayhyman333-blip/cynthia` | Answers only from 2,008 owner-verified facts per language (English, Spanish, French). Never invents. | 1.0.17 | [dépôt](https://github.com/rayhyman333-blip/cynthia-mcp-server) |
| **DeepSeek FR MCP**<br>`io.github.rocnubie/deepseekfr-mcp` | Independent French workspace for evaluating DeepSeek-V3-class chat and DeepSeek-R1 reasoning. | 0.1.0 | [dépôt](https://github.com/rocnubie/deepseekfr-mcp) · [site](https://deepseekfr.org) |
| **DataRespublica**<br>`io.github.rodriguem75/datarespublica` | Independent platform exposing French official public territorial data through read-only MCP tools. | 1.1.1 | [site](https://www.datarespublica.com) |
| **GridLabs**<br>`io.github.rodriguem75/gridlabs` | French energy data, electricity and gas consumption, tariff scenarios and public discovery tools. | 1.0.1 | [site](https://www.gridlabs.fr) |
| **TelecomLabs**<br>`io.github.rodriguem75/telecomlabs` | French departmental 5G data, department comparison and dataset discovery. | 1.0.1 | [site](https://www.telecomlabs.fr) |
| **NormDrift**<br>`io.github.serytia/normdrift` | Validate XML e-invoices (UBL, CII) against EN 16931, Peppol, XRechnung and French CTC rules. | 0.1.0 | [site](https://normdrift.com) |
| `io.github.smeet666/mcp-bideetmusique` | Search the Bide &amp; Musique collection of forgotten French songs. Records, lyrics, no API key. | 2.1.0 | [dépôt](https://github.com/smeet666/mcp-bideetmusique) · [site](https://github.com/smeet666/mcp-bideetmusique#readme) |
| **AI Checker Humanizer**<br>`io.github.supertj/aicheckerhumanizer` | Check drafts for AI writing in English, Portuguese, Spanish or French. Humanize selected text. | 1.0.1 | [dépôt](https://github.com/supertj/aicheckerhumanizer-mcp) · [site](https://aicheckerhumanizer.com/ai-detector-api) |
| **Cachet**<br>`io.github.taraxe/cachet` | Send real paper mail in France from your agent: letters, tracked and registered letters with AR. | 1.0.0 | [site](https://www.taraxe.com/cachet/) |
| **France ADEME Base Carbone and ESG Energy MCP**<br>`io.github.theluckystrike/france-ademe-esg-energy-mcp` | French ADEME Base Carbone GHG emission factors, DPE building ratings, and ESG datasets. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-ademe-esg-energy-mcp) · [site](https://www.mcpstamp.com/free-servers/france-ademe-esg-energy-mcp/) |
| **France BOAMP Public Procurement Tenders MCP**<br>`io.github.theluckystrike/france-boamp-public-tenders-mcp` | French BOAMP government procurement tenders, contract awards, and public buyer notices. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-boamp-public-tenders-mcp) · [site](https://www.mcpstamp.com/free-servers/france-boamp-public-tenders-mcp/) |
| **France Georisques Industrial and Natural Hazard Risk MCP**<br>`io.github.theluckystrike/france-georisques-hazards-mcp` | French Georisques natural hazards, ICPE industrial sites, CATNAT decrees, and radon exposure. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-georisques-hazards-mcp) · [site](https://www.mcpstamp.com/free-servers/france-georisques-hazards-mcp/) |
| **France ODRE Real-Time Electricity Grid MCP**<br>`io.github.theluckystrike/france-rte-odre-energy-grid-mcp` | French RTE eco2mix live electricity load, nuclear and renewable mix, CO2 intensity, and flows. | 1.0.1 | [dépôt](https://github.com/theluckystrike/france-rte-odre-energy-grid-mcp) · [site](https://www.mcpstamp.com/free-servers/france-rte-odre-energy-grid-mcp/) |
| `io.github.waddou/mcp-compteparticulier` | Guides de connexion aux espaces clients français de compteparticulier.com (MCP, lecture seule). | 1.0.0 | [dépôt](https://github.com/waddou/mcp-compteparticulier) · [site](https://compteparticulier.com) |
| **IA-Asso.fr — French Associations Registry**<br>`io.github.wellknownmcp/ia-asso` | Search 1.26M+ active French associations (official RNA registry, 10 tools, premium &amp; RUP filters) | 1.0.0 | [dépôt](https://github.com/wellknownmcp/ia-asso.fr) · [site](https://ia-asso.fr) |
| **Fama-French Factors**<br>`io.github.xang1234/factors` | Daily Fama-French factors for US, Japan, HK, SG, Korea, Taiwan; factor betas of any ETF or fund. | 0.2.0 | [dépôt](https://github.com/xang1234/factors) · [site](https://xang1234.github.io/factors/) |
| **Le Scribe Audio — Transcription Audio &amp; Vidéo (FR)**<br>`io.github.zoulouzaza76/lescribeaudio-mcp` | Official Le Scribe Audio MCP server: search, read, summarize &amp; code French audio transcripts. | 1.0.0 | [dépôt](https://github.com/zoulouzaza76/lescribeaudio-mcp) · [site](https://lescribeaudio.com/integrations-mcp) |
| **Pylote: Freelance Tech Missions (France)**<br>`io.pylote/mcp` | Search freelance tech missions in France, see which recruiters viewed your profile, update it. | 1.0.0 | [site](https://pylote.io/mcp) |
| `io.toolzy/toolzy` | Location d'outils en France : recherche ; avec votre compte, réservations, messages et annonces. | 0.2.0 | [dépôt](https://github.com/Toolzy-2/toolzy-mcp) · [site](https://mcp.toolzy.io) |
| **Zéro problème : calculs du bailleur en France**<br>`me.zeroproble/calculs-bailleur` | Calculs du bailleur en France : IRL, interdiction DPE, plus-value LMNP, dépôt, frais de notaire. | 1.0.1 | [site](https://zeroproble.me/fr/calculateurs) |
| **Rekto**<br>`monster.blueocean/rekto` | Kitchen and bathroom installation: French departments, towns and quote links. | 1.0.0 |  |
| **AwesomeFor.ms**<br>`ms.awesomefor/forms` | Create, publish and read online forms hosted in France, from your AI assistant. | 1.0.0 | [site](https://awesomefor.ms/mcp-server) |
| **Cindy in Maastricht**<br>`nl.cindyinmaastricht/cindy` | Maastricht tips, events, parking and day plans with sources in Dutch, English, German and French. | 1.0.0 | [site](https://cindyinmaastricht.nl) |
| **Lampions — scrutins publics français**<br>`org.lampions/scrutins` | Décompte officiel des scrutins de l'Assemblée nationale, du Sénat et du Parlement européen. | 1.0.0 | [site](https://lampions.org) |
| **Louer un humain**<br>`paris.louerunhumain/missions` | What the machine can't do, it rents from a human: verified people in France, paid in escrow. | 1.2.0 | [site](https://louerunhumain.paris/agents-ia.html) |
| **street.photo**<br>`photo.street/catalogue` | Clint's street photography: photo capsules, art prints and exhibitions in French and English. | 1.0.0 | [site](https://street.photo/) |
| **FindADoctor.si France**<br>`si.findadoctor.api-fr/fr-doctor-finder` | Find doctors in France by condition, procedure or place, with fee category and sources. No sign-up. | fr-2026-10-16.1 | [site](https://findadoctor.si/fr/) |
| **Fichestone**<br>`solutions.bulkhead/fichestone` | Which French CEE fiche version applies on a date, its kWh cumac and what changed, cited. | 0.1.0 | [site](https://fichestone.bulkhead.solutions) |
| **odea - French Energy Market Data**<br>`tech.odea-energy/odea` | Sourced French energy market data (spot, RTE balancing, CRE M0, forwards). Account by invitation. | 1.0.0 | [site](https://odea-energy.tech/mcp-energie/) |

<!-- liste-serveurs:fin -->

## Installation

Rien à installer pour lire les données : les fichiers se téléchargent directement depuis GitHub.

| Fichier | Adresse directe |
|---|---|
| Liste (JSON) | `https://raw.githubusercontent.com/polygonlab-ai/serveurs-mcp-france/main/data/serveurs.json` |
| Liste (CSV) | `https://raw.githubusercontent.com/polygonlab-ai/serveurs-mcp-france/main/data/serveurs.csv` |
| Historique (CSV) | `https://raw.githubusercontent.com/polygonlab-ai/serveurs-mcp-france/main/data/historique.csv` |
| Source (JSON) | `https://raw.githubusercontent.com/polygonlab-ai/serveurs-mcp-france/main/data/source.json` |

Pour figer une version, remplacer `main` par une étiquette, par exemple `v0.1.0`.

## Démarrage rapide

```php
<?php

declare(strict_types=1);

// Liste publiée sur GitHub (ou copie locale passée en argument).
$adresse = $argv[1] ?? 'https://raw.githubusercontent.com/polygonlab-ai/serveurs-mcp-france/main/data/serveurs.json';
/** @var array{nombre: int, date_source: string, nombres: array<string, int>, serveurs: list<array{nom: string, titre: ?string, categorie: string, distant: list<array{type: string, url: string}>}>} $liste */
$liste = json_decode((string) file_get_contents($adresse), true, 16, JSON_THROW_ON_ERROR);

printf("%d serveurs MCP liés à la France, liste du %s\n", $liste['nombre'], $liste['date_source']);

// Les serveurs qui s'utilisent à distance (sans installation), avec leur adresse.
foreach ($liste['serveurs'] as $serveur) {
    foreach ($serveur['distant'] as $acces) {
        printf("%s (%s) : %s\n", $serveur['titre'] ?? $serveur['nom'], $serveur['categorie'], $acces['url']);
    }
}
```

Sortie attendue (avec une liste d'exemple) :

```text
2 serveurs MCP liés à la France, liste du 2026-11-16
Exemple Annuaire (entreprises_registres) : https://mcp.example.com/annuaire
```

## Utilisation

**En ligne de commande**, avec `curl` et `jq` : les noms des serveurs d'une catégorie.

```bash
curl -s https://raw.githubusercontent.com/polygonlab-ai/serveurs-mcp-france/main/data/serveurs.json \
  | jq -r '.serveurs[] | select(.categorie == "donnees_publiques") | .nom'
```

**Dans Excel** : ouvrir directement `data/serveurs.csv` (UTF-8 avec BOM, séparateur point-virgule).

**Suivre les changements** : `data/historique.csv` ne fait que s'allonger. Les dernières lignes disent ce qui a
changé depuis votre dernière lecture.

```bash
curl -s https://raw.githubusercontent.com/polygonlab-ai/serveurs-mcp-france/main/data/historique.csv | tail -n 20
```

**Être prévenu** : sur GitHub, « Watch », puis « Custom » et « Releases » : chaque changement de la liste
donne une version.

**Demander un ajout ou un retrait** : ouvrir un ticket (« Issues ») en donnant le nom exact du serveur dans le
registre. Un serveur absent doit d'abord être publié dans le registre MCP officiel, avec une description qui dit
en quoi il concerne la France : il entrera alors seul dans la liste au passage suivant. Un serveur sans lien réel
avec la France est retiré par la liste d'exclusion, avec la raison et la date.

## Règles de sélection

1. **Source** : la liste complète du registre, dernière version de chaque serveur (`version=latest`), parcourue
   page par page. Un serveur présent plusieurs fois garde l'entrée marquée « dernière version », sinon la plus
   récemment mise à jour.
2. **Statut** : seuls les serveurs au statut `active` sont retenus (ni `deprecated`, ni `deleted`).
3. **Mots-clés** (`tools/mots-cles.json`) : au moins un mot-clé dans le nom, le titre ou la description, cherché
   sans tenir compte des majuscules ni des accents, en mot entier (« france » ne trouve pas « frances »).
   Liste actuelle : `france`, `french`, `francais`, `français`, `siren`, `siret`, `sirene`, `insee`, `data.gouv`,
   `datagouv`, `gouv.fr`, `etalab`, `legifrance`, `urssaf`, `impots.gouv`, `dgfip`, `france travail`,
   `pole emploi`, `ameli`, `sncf`, `ign`, `geoportail`, `api entreprise`, `annuaire entreprises`, `pappers`,
   `societe.com`, `infogreffe`, `inpi`, `chorus pro`, `facture electronique`, `factur-x`.
4. **Liste d'exclusion** (`tools/exclusions.json`) : serveurs retirés à la main (par exemple un serveur qui parle
   du « Tour de France » sans rien apporter sur la France), chacun avec sa raison et sa date.
5. **Écartés automatiquement** : un serveur dont une valeur publiée contient une adresse IPv4, une adresse e-mail
   (hors description), un motif de clé d'API ou de jeton, un texte entre doubles accolades, ou un mot de la liste
   de mots interdits tenue par PolygonLab. Il est noté « écarté » dans l'historique ; si c'est son nom qui pose
   problème, il y figure sous la forme « [nom retiré xxxxxxxx] ».
6. **Adresses e-mail** : une adresse trouvée dans une description est remplacée par « [adresse retirée] ».
   Aucune adresse e-mail n'est publiée.

Les valeurs reprises du registre ne sont pas modifiées, sauf les espaces en trop retirés et les adresses e-mail
remplacées. Les dates de publication et de mise à jour sont données au jour (heure de Paris).

## Catégories

Attribuées par mots-clés (`tools/categories.json`) : la première catégorie de la liste dont un mot-clé figure
dans le nom, le titre ou la description l'emporte.

| Clé | Catégorie | Exemples de mots-clés |
|---|---|---|
| `entreprises_registres` | Entreprises et registres | siren, siret, sirene, pappers, infogreffe, inpi, entreprise |
| `emploi_social` | Emploi et social | france travail, pole emploi, urssaf, emploi, job |
| `sante` | Santé | ameli, santé, health, médicament, hôpital |
| `juridique_administration` | Juridique et administration | legifrance, droit, legal, jurisprudence, service public |
| `fiscalite_facturation` | Fiscalité et facturation | impots.gouv, dgfip, tva, facture électronique, factur-x, chorus pro |
| `transport_mobilite` | Transport et mobilité | sncf, train, transport, vélo, logistics, colis |
| `geographie_territoire` | Géographie et territoire | ign, geoportail, cadastre, adresse, commune, carte |
| `donnees_publiques` | Données publiques | data.gouv, gouv.fr, etalab, insee, open data |
| `commerce_paiement` | Commerce et paiement | commerce, shop, paiement, banque, prix |
| `autre` | Autre | aucun mot-clé : tout le reste |

## Format des fichiers

### `data/serveurs.json`

Schéma : [`schema/serveurs.schema.json`](schema/serveurs.schema.json).

| Champ | Type | Contenu |
|---|---|---|
| `source` | texte | « Registre MCP officiel, registry.modelcontextprotocol.io » |
| `page` | texte | Page du registre |
| `date_source` | date ou null | Date de la collecte (`AAAA-MM-JJ`, heure de Paris) |
| `nombre` | entier | Nombre total de serveurs |
| `nombres` | objet | Nombre de serveurs par catégorie |
| `serveurs` | liste | Serveurs, triés par nom |

Chaque serveur :

| Champ | Type | Contenu |
|---|---|---|
| `nom` | texte | Nom du serveur dans le registre, unique (par exemple `io.github.exemple/serveur-mcp`) |
| `titre` | texte ou null | Titre lisible donné par l'éditeur |
| `description` | texte ou null | Description donnée par l'éditeur |
| `version` | texte | Dernière version publiée dans le registre |
| `categorie` | texte | Clé de la catégorie (voir « Catégories ») |
| `depot` | texte ou null | Adresse du dépôt de code source |
| `site` | texte ou null | Site web |
| `distant` | liste | Points d'accès distants : `type` (par exemple `streamable-http`) et `url` ; vide si le serveur s'installe en local |
| `paquets` | liste | Paquets d'installation : `registre` (par exemple `npm`, `pypi`, `oci`) et `identifiant` ; vide si aucun |
| `publie_le` | date ou null | Première publication dans le registre |
| `mis_a_jour_le` | date ou null | Dernière mise à jour dans le registre |

### `data/serveurs.csv`

Les mêmes serveurs, un par ligne, dans le même ordre : colonnes `nom`, `titre`, `description`, `version`,
`categorie`, `depot`, `site`, `distant`, `paquets`, `publie_le`, `mis_a_jour_le`. Les listes sont aplaties
(« type adresse », séparés par « | »). UTF-8 avec BOM, séparateur `;`, valeurs entre guillemets seulement si
nécessaire.

### `data/historique.csv`

Une ligne par événement : `date` (jour de la collecte), `evenement` (`entree`, `sortie`, `nouvelle_version`,
`changement_categorie`, `ecarte`), `nom`, `categorie`, `detail`. Le fichier ne fait que s'allonger.

### `data/source.json`

Adresse lue, date de la collecte (`lu_le`) et date de la liste (`date_source`), nombre de pages et d'entrées
lues, nombre de serveurs actifs et retenus, et l'empreinte SHA-256 des données normalisées de la collecte (serveurs
retenus, triés par nom, et règles de sélection) : une page qui change d'ordre sans changer le contenu ne donne
pas de nouvelle version.

## Configuration

L'outil d'actualisation refait la liste à partir du registre, sans aucune bibliothèque à installer :

```bash
php tools/actualiser.php
```

| Option | Type | Valeur par défaut | Rôle |
|---|---|---|---|
| `--collecter <dossier>` | chemin | aucun | Collecte seule : fichier normalisé écrit dans ce dossier (avec `--manifeste`) |
| `--manifeste <fichier.json>` | chemin | aucun | Avec `--collecter` : manifeste à écrire ; seul : collecte déjà faite à utiliser |
| `--donnees <dossier>` | chemin | `data/` | Dossier des données à mettre à jour |
| `--readme <fichier.md>` | chemin | `README.md` | README dont le tableau est réécrit |
| `--resume <fichier.json>` | chemin | aucun | Résumé des changements, en JSON |
| `--mots-interdits <fichier.json>` | chemin | aucun | Mots qui écartent un serveur : `{"mots": [{"mot": "…", "tolerees": ["…"]}]}` |
| `--pages <dossier>` | chemin | aucun | Rejoue une collecte enregistrée (`page-0001.json`…), sans réseau |
| `--enregistrer <dossier>` | chemin | aucun | Enregistre les pages lues, pour les rejouer avec `--pages` |
| `--chargeur <fichier.php>` | chemin | `vendor/autoload.php` | Chargeur automatique à utiliser à la place de celui de Composer |

`tools/sources.json` règle la collecte :

| Clé | Valeur | Rôle |
|---|---|---|
| `registre` | `https://registry.modelcontextprotocol.io/v0/servers` | API lue |
| `par_page` | 100 | Serveurs par page |
| `pages_max` | 2000 | Plafond de pages : atteint, la collecte s'arrête sans rien écrire |
| `pause_s` | 1 | Pause entre deux pages (secondes) |
| `essais` | 3 | Essais par page (pauses de 5 puis 15 secondes) |
| `delai_s` | 60 | Délai d'une page (secondes) |
| `taille_max_page` | 10000000 | Taille maximale d'une page (octets) |
| `duree_max_s` | 2400 | Durée maximale de la collecte (secondes) |

L'outil s'arrête sans rien écrire devant une page illisible, une entrée sans `server.name`, `server.version` ou
statut officiel (entrée citée), un plafond ou une durée dépassés, ou une liste vide. Les autres champs sont
facultatifs : absents ou de forme inattendue, ils sont ignorés.

## Limites

- **Seul le registre MCP officiel fait foi.** Ce dépôt en est une copie partielle, lue chaque semaine.
- La sélection repose sur des mots-clés : un serveur lié à la France qui n'en emploie aucun n'y est pas, et un
  serveur sans lien réel peut y entrer tant qu'il n'est pas exclu.
- Les catégories sont attribuées automatiquement, par mots-clés : elles peuvent se tromper.
- Ce dépôt ne dit rien de la qualité, de la sécurité ni du sérieux d'un serveur : il recopie le registre, sans
  avis. Vérifiez un serveur avant de lui confier des données.

## Source et licence des données

Source : [Registre MCP officiel](https://registry.modelcontextprotocol.io), registry.modelcontextprotocol.io. Les
descriptions et les autres valeurs sont celles que leurs éditeurs ont publiées dans le registre ; la date de la
collecte est donnée par `date_source` et dans `data/source.json`.

Le code (outil, schéma, tests) est sous licence MIT.

## Compatibilité

Outil d'actualisation : PHP 8.2, 8.3 et 8.4 (extensions curl, json et mbstring, aucune autre bibliothèque),
testés par l'intégration continue. Les données se lisent avec n'importe quel langage.

## Tests

```bash
composer install
composer test
```

Les tests utilisent de fausses réponses du registre, sans appel réseau, et vérifient que `data/` respecte le
schéma.

## Contribuer

Voir [CONTRIBUTING.md](https://github.com/polygonlab-ai/.github/blob/main/CONTRIBUTING.md).

## Sécurité

Une faille se signale en privé, jamais dans un ticket public : voir
[SECURITY.md](https://github.com/polygonlab-ai/.github/blob/main/SECURITY.md).

## Licence

Code sous licence MIT : voir [LICENSE](LICENSE). Données : voir « Source et licence des données ».

---
— Conçu et développé par PolygonLab · polygonlab.ai · Licence MIT
