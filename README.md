<div align="center">

# 🏦 Neuro-Symbolic Financial Crime & AML Knowledge Graph
### **FIBO · GLEIF (ISO 17442) · ISO 20022 · Ontop R2RML · OWL 2 RL · SHACL**

[![Ontology](https://img.shields.io/badge/Ontology-OWL%202%20RL-8A2BE2?style=for-the-badge&logo=semanticweb&logoColor=white)](ontology/fibo-aml-kg.ttl)
[![Domain Standards](https://img.shields.io/badge/Standards-FIBO%20%7C%20GLEIF%20%7C%20ISO%2020022-0052CC?style=for-the-badge)](ontology/fibo-aml-kg.ttl)
[![Data Guardrails](https://img.shields.io/badge/Guardrails-SHACL%20ISO%2017442-DC143C?style=for-the-badge)](shapes/fibo-aml-shapes.ttl)
[![Virtualization](https://img.shields.io/badge/VKG-Ontop%20W3C%20R2RML-2E8B57?style=for-the-badge)](mappings/fibo-aml-r2rml.ttl)
[![Graph Engine](https://img.shields.io/badge/Engine-GraphDB%2011.5%20%26%20Prot%C3%A9g%C3%A9%205.6-FF6F00?style=for-the-badge)](https://graphdb.ontotext.com/)
[![Database](https://img.shields.io/badge/Core%20Banking-SQLite%203-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](data/aml_core_banking.db)

*An end-to-end neuro-symbolic Anti-Money Laundering (AML) and Bank Secrecy Act (BSA) compliance architecture that virtualizes relational core banking tables into RDF without ETL duplication, resolves fragmented KYC records through deductive OWL 2 RL reasoning, uncovers Ultimate Beneficial Owners (UBOs) across 8 corporate layers, detects circular cross-border payment loops, and blocks non-compliant LEI/ISO 20022 transactions at commit time.*

</div>

---

## 🖼️ Knowledge Graph Visualization (GraphDB Visual Graph)

> **Deductive Network Expansion (`fibo-aml-rl`):** Full visual topology showing inferred `owl:sameAs` identity resolution between fragmented CRM profiles (`PERSON_101` ↔ `PERSON_205`), transitive Ultimate Beneficial Ownership (`aml:hasDirectOrIndirectOwner`) spanning 9 international legal entities, multi-currency financial accounts, and closed-loop ISO 20022 `pacs.008` wire transfers (`CH → EE → RS → CH`).

![FIBO AML Knowledge Graph Visualization](docs/fibo-aml-visual-graph.png)

---

## 🎯 Executive Summary & Compliance Challenges Addressed

Conventional SQL-driven Anti-Money Laundering pipelines face three structural limitations when investigating complex cross-border financial crime:

1. **Fragmented KYC & CRM Silos:** Regional banking branches ingest inconsistent customer records (`Viktor Kovacevic` vs. `V. Kovacevic`) that evade exact-string joins despite sharing identical government tax identifiers.
2. **Deep Offshore Ownership Layering:** Corporate shell structures frequently span 7 to 10 jurisdictions (Switzerland, Austria, Cyprus, Estonia, Sweden, Cayman Islands, Liechtenstein, Serbia), making recursive SQL joins fragile and opaque to compliance auditors.
3. **Unvalidated Regulatory Identifiers:** Malformed Legal Entity Identifiers (LEIs) or incomplete ISO 20022 settlement payloads corrupt downstream graph analytics if not intercepted prior to persistence.

This project demonstrates how **W3C Semantic Web Standards** solve all three challenges through formal logic, declarative relational virtualization, and transactional shape validation.

---

## 🏗️ End-to-End Neuro-Symbolic Architecture

```mermaid
flowchart LR
    subgraph Relational["1. Core Banking Storage (SQLite 3)"]
        DB[(aml_core_banking.db\n5 Normalized Tables\nNOT NULL Primary Keys)]
    end

    subgraph Virtual["2. Virtualization Layer (W3C R2RML)"]
        R2RML[fibo-aml-r2rml.ttl\n7 TriplesMaps\nOntop VKG Engine]
    end

    subgraph TBox["3. Formal Semantics (OWL 2 RL + OntoClean)"]
        ONT[fibo-aml-kg.ttl\nFIBO · GLEIF · ISO 20022\nowl:hasKey · Transitive UBO\nowl:propertyChainAxiom]
    end

    subgraph Engine["4. GraphDB 11.5 Reasoning & Guardrails"]
        RL((OWL 2 RL\nReasoner))
        SHACL{SHACL\nGatekeeper}
    end

    DB -->|JDBC Virtual Query| R2RML
    R2RML -->|Zero-Copy RDF Projection| RL
    ONT -->|TBox Axioms| RL
    SHACL -->|Commit-Time Validation| RL
    RL -->|SPARQL 1.1 Alerts| OUT[AML Investigation & UBO Graph]
```

### Architectural Layers
* **Tier 1 — Relational Core Banking (`data/aml_core_banking.db`):** A normalized SQLite 3 database with strict `NOT NULL` primary keys storing customers, legal entities, equity ownership links, IBAN bank accounts, and ISO 20022 payment messages.
* **Tier 2 — Virtual Knowledge Graph (`mappings/fibo-aml-r2rml.ttl`):** W3C R2RML mappings executed by **Ontop** (tested in both **Protégé Ontop Plugin** and **GraphDB 11.5 Ontop Virtual Repository**) to translate relational rows into RDF triples on the fly.
* **Tier 3 — Deductive TBox Ontology (`ontology/fibo-aml-kg.ttl`):** Grounded in **FIBO**, **GLEIF**, **ISO 20022**, and **OntoClean** ontological principles under the polynomial-time **OWL 2 RL** profile.
* **Tier 4 — Transactional Validation (`shapes/fibo-aml-shapes.ttl`):** W3C **SHACL** shapes loaded into GraphDB's `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph` to enforce ISO 17442 LEI regex patterns and ISO 20022 settlement constraints on every write operation.

---

## 🧠 Ontological Engineering (OntoClean & OWL 2 RL)

The domain model (base IRI: `http://neurozeljko.org/ontologies/fibo-aml#`, prefix `aml:`) applies **OntoClean** rigidity analysis to separate enduring real-world agents from temporary market roles, avoiding taxonomic anti-patterns:

### Core Classes & OntoClean Meta-Properties

| OWL Class | External Standard | OntoClean Profile | Semantic Scope & Compliance Role |
| :--- | :--- | :---: | :--- |
| **`aml:AutonomousAgent`** | FIBO `Agent` | **Rigid (`+R`, `+I`)** | Abstract superclass for entities capable of bearing legal rights and obligations. |
| **`aml:LegalEntity`** | FIBO / GLEIF | **Rigid (`+R`, `+I`)** | Incorporated companies, SPVs, funds, and foundations identified by an ISO 17442 LEI. |
| **`aml:NaturalPerson`** | FIBO `Person` | **Rigid (`+R`, `+I`)** | Human individuals tracked via national Tax ID and Politically Exposed Person (`PEP`) status. |
| **`aml:ContextualMarketRole`** | FIBO `PartyInRole` | **Anti-Rigid (`~R`, `-I`)** | Contextual roles (*Debtor*, *Creditor*, *Beneficial Owner*) decoupled from agent identity. |
| **`aml:FinancialAccount`** | FIBO `Account` | **Rigid (`+R`, `+I`)** | Custodial bank accounts identified by IBAN and linked to a holding `LegalEntity`. |
| **`aml:OwnershipControlLink`** | FIBO `Control` | Reified Relation | Reified equity relationship capturing exact `ownershipPercentage` (`xsd:decimal`). |
| **`aml:ISO20022PaymentMessage`** | ISO 20022 `pacs.008` | Financial Event | Cross-border customer credit transfer record with amount, ISO 4217 currency, and timestamp. |

### Deductive OWL 2 RL Axioms (`ontology/fibo-aml-kg.ttl`)

```turtle
@prefix aml:  [http://neurozeljko.org/ontologies/fibo-aml#](http://neurozeljko.org/ontologies/fibo-aml#) .
@prefix owl:  [http://www.w3.org/2002/07/owl#](http://www.w3.org/2002/07/owl#) .
@prefix rdfs: [http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema#) .

# 1. Automated KYC Entity Resolution via Inverse-Functional Key
aml:NaturalPerson owl:hasKey ( aml:taxIdentificationNumber ) .

# 2. Multi-Tier Ultimate Beneficial Owner (UBO) Discovery
aml:hasControllingParent rdfs:subPropertyOf aml:hasDirectOrIndirectOwner .
aml:hasDirectOrIndirectOwner a owl:TransitiveProperty .

# 3. Inverse Account & Payment Role Alignment
aml:holdsAccount owl:inverseOf aml:isHeldByEntity .
aml:isDebtorAccountOf owl:inverseOf aml:hasDebtorAccount .

# 4. End-to-End Inter-Company Fund Flow Derivation
aml:sendsFundsTo owl:propertyChainAxiom (
    aml:holdsAccount
    aml:isDebtorAccountOf
    aml:hasCreditorAccount
    aml:isHeldByEntity
) .
```

---

## 🕸️ Simulated Multi-Jurisdictional Corporate & Money Laundering Topology

To benchmark deductive reasoning across deep corporate hierarchies, `data/aml_core_banking.db` models an **8-tier ownership pyramid** controlled by a single Politically Exposed Person (**Viktor Kovacevic**, Tax ID `CHE-109.842.311`), split across two fragmented CRM entries (`PERSON_101` and `PERSON_205`):

```mermaid
graph TD
    P101["👤 PERSON_101\nViktor Kovacevic\nTax ID: CHE-109.842.311 (PEP)"]
    P205["👤 PERSON_205\nV. Kovacevic\nTax ID: CHE-109.842.311 (PEP)"]

    P101 <==>|"owl:sameAs (Inferred via owl:hasKey)"| P205

    P101 -->|100%| LE07["🏛️ LE_07: Alpine Family Foundation (LI)"]
    LE07 -->|100%| LE06["🏝️ LE_06: Cayman Star SPV Ltd (KY)"]
    LE06 -->|85%| LE05["📈 LE_05: Nordic Capital Partners AB (SE)"]
    LE05 -->|60%| LE04["🌲 LE_04: Baltic Timber OU (EE)"]
    LE04 -->|100%| LE03["⚓ LE_03: Aegean Maritime Holdings Ltd (CY)"]
    LE03 -->|75%| LE02["🚛 LE_02: Danube Logistics GmbH (AT)"]
    LE02 -->|80%| LE01["🇨🇭 LE_01: Helvetia Trade AG (CH)"]

    P205 -->|100%| LE09["🏢 LE_09: Nicosia Alpha Holdings Ltd (CY)"]
    LE09 -->|90%| LE08["🇷🇸 LE_08: Adriatic Real Estate d.o.o. (RS)"]

    LE01 -.->|"TX_2026_001: €1,450,000 (pacs.008)"| LE04
    LE04 -.->|"TX_2026_002: €1,420,000 (pacs.008)"| LE08
    LE08 -.->|"TX_2026_003: €1,390,000 (pacs.008)"| LE01
```

### Complete Benchmark Dataset Inventory

| ID | Entity / Record Name | GLEIF LEI / Tax ID / IBAN | Country | Category / Role | Direct Controlling Parent |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **`PERSON_101`** | Viktor Kovacevic | `CHE-109.842.311` | `CH` | Natural Person (`PEP = true`) | — *(Ultimate Owner)* |
| **`PERSON_205`** | V. Kovacevic | `CHE-109.842.311` | `CH` | Natural Person (`PEP = true`) | — *(Duplicate KYC Record)* |
| **`LE_07`** | Alpine Family Foundation | `52990099887766554433` | `LI` | Private Foundation | `PERSON_101` (`100%`) |
| **`LE_06`** | Cayman Star SPV Ltd | `5493001KJTIIGC8Y1R12` | `KY` | Offshore SPV | `LE_07` (`100%`) |
| **`LE_05`** | Nordic Capital Partners AB | `54930089432109876543` | `SE` | Investment Fund | `LE_06` (`85%`) |
| **`LE_04`** | Baltic Timber OU | `5493006MHB84DD0ZWV18` | `EE` | Operating Company | `LE_05` (`60%`) |
| **`LE_03`** | Aegean Maritime Holdings Ltd | `213800WAVVOPS85N2205` | `CY` | Offshore Intermediate | `LE_04` (`100%`) |
| **`LE_02`** | Danube Logistics GmbH | `529900HNOAA1KXQJUQ27` | `AT` | Holding Company | `LE_03` (`75%`) |
| **`LE_01`** | Helvetia Trade AG | `529900T8BM49AURSDO55` | `CH` | Operating Company | `LE_02` (`80%`) |
| **`LE_09`** | Nicosia Alpha Holdings Ltd | `21380011223344556677` | `CY` | Offshore Intermediate | `PERSON_205` (`100%`) |
| **`LE_08`** | Adriatic Real Estate d.o.o. | `54930033445566778899` | `RS` | Operating Company | `LE_09` (`90%`) |
| **`ACC_CH_01`** | Swiss Operating Account | `CH9300762011623852957` | `CH` | EUR Account | Held by `LE_01` |
| **`ACC_EE_04`** | Estonian Operating Account | `EE382200221020145685` | `EE` | EUR Account | Held by `LE_04` |
| **`ACC_RS_08`** | Serbian Operating Account | `RS35260005601001611375` | `RS` | EUR Account | Held by `LE_08` |

---

## 🗄️ Relational-to-RDF Virtualization (W3C R2RML)

Using `mappings/fibo-aml-r2rml.ttl` and `drivers/sqlite-jdbc.jar`, **Ontop** exposes SQLite tables as a virtual RDF graph without materializing duplicate records. In accordance with Ontop's relational integrity rules, every SQLite table defines explicit `TEXT PRIMARY KEY NOT NULL` constraints.

| SQLite Source Table | R2RML TriplesMap | Target OWL Class | Transformation & BSA Filtering Logic |
| :--- | :--- | :--- | :--- |
| `natural_persons` | `TriplesMap_NaturalPersons` | `aml:NaturalPerson` | Converts integer `is_pep` (`1`/`0`) via SQL `CASE` into `xsd:boolean`. |
| `legal_entities` | `TriplesMap_LegalEntities` | `aml:LegalEntity` | Projects 20-character `lei_code` and ISO 3166 `jurisdictionCode`. |
| `ownership_links` | `TriplesMap_OwnershipLinks` | `aml:OwnershipControlLink` | Reifies equity links with `xsd:decimal` percentages. |
| `ownership_links` *(filtered)* | `TriplesMap_ControllingParents` | `aml:LegalEntity` | Maps `aml:hasControllingParent` only where `ownership_pct >= 25.0`. |
| `ownership_links` *(filtered)* | `TriplesMap_DirectPersonOwners` | `aml:LegalEntity` | Seeds `aml:hasDirectOrIndirectOwner` for natural persons (`>= 25.0%`). |
| `bank_accounts` | `TriplesMap_BankAccounts` | `aml:FinancialAccount` | Links IBAN accounts to `aml:LegalEntity` via `aml:isHeldByEntity`. |
| `iso20022_transactions` | `TriplesMap_ISO20022Messages` | `aml:ISO20022PaymentMessage` | Maps `pacs.008` settlements (`xsd:dateTime`, `xsd:decimal`, debtor/creditor IRIs). |

---

## 🔍 Live SPARQL 1.1 Investigation Queries & Results

### 1. Virtual Knowledge Graph Query (Zero-Copy SQLite Inspection)
Executed directly against the **Ontop Virtual Repository** (`fibo-aml-vkg` in GraphDB / Ontop SPARQL in Protégé):

```sparql
PREFIX aml: [http://neurozeljko.org/ontologies/fibo-aml#](http://neurozeljko.org/ontologies/fibo-aml#)

SELECT ?entity ?name ?lei ?jurisdiction
WHERE {
    ?entity a aml:LegalEntity ;
            aml:legalName ?name ;
            aml:leiCode ?lei ;
            aml:jurisdictionCode ?jurisdiction .
}
ORDER BY ?entity
```

---

### 2. Deductive Entity Resolution (`owl:hasKey` $\rightarrow$ `owl:sameAs`)
Executed against `fibo-aml-rl` with **OWL 2 RL** inference enabled:

```sparql
PREFIX aml: [http://neurozeljko.org/ontologies/fibo-aml#](http://neurozeljko.org/ontologies/fibo-aml#)
PREFIX owl: [http://www.w3.org/2002/07/owl#](http://www.w3.org/2002/07/owl#)

SELECT ?person1 ?name1 ?person2 ?name2 ?taxId
WHERE {
    ?person1 a aml:NaturalPerson ;
             aml:fullName ?name1 ;
             aml:taxIdentificationNumber ?taxId ;
             owl:sameAs ?person2 .
    ?person2 aml:fullName ?name2 .
    FILTER(?person1 != ?person2)
}
```
> **Observed Result (`0.1s`):** Automatically infers `aml:person/PERSON_101` (*"Viktor Kovacevic"*) `owl:sameAs` `aml:person/PERSON_205` (*"V. Kovacevic"*) based on Tax ID `CHE-109.842.311`.

---

### 3. Multi-Tier UBO Discovery Across All 9 Legal Entities
Combines `owl:TransitiveProperty` (`aml:hasDirectOrIndirectOwner`) with `owl:sameAs` merging to attribute every entity in the network—including 8th-tier `LE_01` (`CH`) and `LE_08` (`RS`)—to Viktor Kovacevic:

```sparql
PREFIX aml: [http://neurozeljko.org/ontologies/fibo-aml#](http://neurozeljko.org/ontologies/fibo-aml#)

SELECT DISTINCT ?company ?companyName ?jurisdiction ?ubo ?uboName ?isPep
WHERE {
    ?company a aml:LegalEntity ;
             aml:legalName ?companyName ;
             aml:jurisdictionCode ?jurisdiction ;
             aml:hasDirectOrIndirectOwner ?ubo .
    ?ubo a aml:NaturalPerson ;
         aml:fullName ?uboName ;
         aml:isPoliticallyExposedPerson ?isPep .
}
ORDER BY ?company ?ubo
```

---

### 4. Circular Money Laundering Detection (`CH → EE → RS → CH`)
Combines `aml:sendsFundsTo` (`owl:propertyChainAxiom`), transitive UBO traversal, and PEP screening to flag circular cross-border transfers between entities controlled by the same individual:

```sparql
PREFIX aml: [http://neurozeljko.org/ontologies/fibo-aml#](http://neurozeljko.org/ontologies/fibo-aml#)

SELECT DISTINCT ?senderName ?senderCountry ?receiverName ?receiverCountry ?sharedUboName ?isPep
WHERE {
    ?sender a aml:LegalEntity ;
            aml:legalName ?senderName ;
            aml:jurisdictionCode ?senderCountry ;
            aml:sendsFundsTo ?receiver ;
            aml:hasDirectOrIndirectOwner ?ubo .
    ?receiver a aml:LegalEntity ;
              aml:legalName ?receiverName ;
              aml:jurisdictionCode ?receiverCountry ;
              aml:hasDirectOrIndirectOwner ?ubo .
    ?ubo a aml:NaturalPerson ;
         aml:fullName ?sharedUboName ;
         aml:isPoliticallyExposedPerson ?isPep .
    FILTER(?sender != ?receiver && ?sharedUboName = "Viktor Kovacevic")
}
ORDER BY ?senderCountry
```

| Sender Entity | Jurisdiction | Receiver Entity | Jurisdiction | Shared UBO (Inferred) | PEP Status |
| :--- | :---: | :--- | :---: | :--- | :---: |
| **Helvetia Trade AG** | `CH` | **Baltic Timber OU** | `EE` | `Viktor Kovacevic` | `true` |
| **Baltic Timber OU** | `EE` | **Adriatic Real Estate d.o.o.** | `RS` | `Viktor Kovacevic` | `true` |
| **Adriatic Real Estate d.o.o.** | `RS` | **Helvetia Trade AG** | `CH` | `Viktor Kovacevic` | `true` |

---

## 🛡️ SHACL Data Guardrails & Live "Kill-Shot" Validation

To enforce regulatory data hygiene at write time, `shapes/fibo-aml-shapes.ttl` defines **W3C SHACL** `NodeShape` constraints inside GraphDB's `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph`:

```turtle
@prefix sh:  [http://www.w3.org/ns/shacl#](http://www.w3.org/ns/shacl#) .
@prefix aml: [http://neurozeljko.org/ontologies/fibo-aml#](http://neurozeljko.org/ontologies/fibo-aml#) .
@prefix xsd: [http://www.w3.org/2001/XMLSchema#](http://www.w3.org/2001/XMLSchema#) .

aml:GLEIFLegalEntityShape
    a sh:NodeShape ;
    sh:targetClass aml:LegalEntity ;
    sh:property [
        sh:path aml:legalName ;
        sh:minCount 1 ;
        sh:datatype xsd:string ;
        sh:message "SHACL GRESKA: Pravna osoba mora imati naziv (aml:legalName)."
    ] ;
    sh:property [
        sh:path aml:leiCode ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
        sh:pattern "^[0-9A-Z]{18}[0-9]{2}$" ;
        sh:message "SHACL GRESKA (ISO 17442): LEI kod mora sadrzavati tocno 20 znakova (18 velikih alfanumerickih znakova + 2 kontrolne znamenke)."
    ] .

aml:ISO20022PaymentShape
    a sh:NodeShape ;
    sh:targetClass aml:ISO20022PaymentMessage ;
    sh:property [
        sh:path aml:transactionAmount ;
        sh:minCount 1 ;
        sh:minExclusive 0 ;
        sh:message "SHACL GRESKA (ISO 20022): Iznos transakcije mora biti strogo veci od 0."
    ] ;
    sh:property [
        sh:path aml:transactionCurrency ;
        sh:minCount 1 ;
        sh:pattern "^[A-Z]{3}$" ;
        sh:message "SHACL GRESKA (ISO 4217): Valuta mora biti troslovni kod (npr. EUR, CHF, USD)."
    ] ;
    sh:property [
        sh:path aml:hasDebtorAccount ;
        sh:minCount 1 ;
        sh:message "SHACL GRESKA (ISO 20022): Platna poruka mora imati racun platitelja."
    ] ;
    sh:property [
        sh:path aml:hasCreditorAccount ;
        sh:minCount 1 ;
        sh:message "SHACL GRESKA (ISO 20022): Platna poruka mora imati racun primatelja."
    ] .
```

### Live Guardrail Benchmarks

1. **Valid Transaction Commit (`TX_2026_003` — Accepted):**
   Inserting `TX_2026_003` (`1,390,000.00 EUR` from `ACC_RS_08` to `ACC_CH_01`) satisfies all ISO 20022 and ISO 4217 constraints (`Added 8 statements` in `0.4s`), closing the `CH → EE → RS → CH` money-laundering cycle.
2. **Malformed LEI Injection (`LE_10` — Rejected):**
   Attempting to insert a shell company with an invalid LEI (`"INVALID-LEI-123"`) triggers an immediate **`500 SHACL Validation Error`** and rolls back the transaction:

```sparql
PREFIX aml: [http://neurozeljko.org/ontologies/fibo-aml#](http://neurozeljko.org/ontologies/fibo-aml#)
PREFIX xsd: [http://www.w3.org/2001/XMLSchema#](http://www.w3.org/2001/XMLSchema#)

INSERT DATA {
    [http://neurozeljko.org/ontologies/fibo-aml#entity/LE_10](http://neurozeljko.org/ontologies/fibo-aml#entity/LE_10) a aml:LegalEntity ;
        aml:legalName "Cayman Phantom Shell Ltd"^^xsd:string ;
        aml:leiCode "INVALID-LEI-123"^^xsd:string ;
        aml:jurisdictionCode "KY"^^xsd:string .
}
```

---

## 📂 Repository Structure

```text
04-fibo-aml-financial-kg/
├── 📁 data/
│   ├── aml_core_banking.db          # Normalized SQLite 3 relational core banking database
│   └── fibo-aml-data.ttl            # Materialized RDF ABox dataset for GraphDB OWL 2 RL inference
├── 📁 docs/
│   └── fibo-aml-visual-graph.png    # GraphDB Visual Graph expansion of the inferred AML network
├── 📁 drivers/
│   └── sqlite-jdbc.jar              # SQLite JDBC driver for Protégé Ontop & GraphDB VKG
├── 📁 mappings/
│   └── fibo-aml-r2rml.ttl           # W3C R2RML mappings (7 TriplesMaps) for Ontop Virtualization
├── 📁 ontology/
│   └── fibo-aml-kg.ttl              # OWL 2 RL TBox ontology (OntoClean, owl:hasKey, property chains)
├── 📁 shapes/
│   └── fibo-aml-shapes.ttl          # W3C SHACL NodeShapes for GLEIF ISO 17442 & ISO 20022 checks
└── 📄 README.md                     # Architectural documentation & reproduction guide
```

---

## 🚀 Step-by-Step Reproduction Guide

1. **Configure JDBC Driver (`sqlite-jdbc.jar`):**
   * **Protégé 5.6:** Open **Preferences → JDBC Drivers**, register `org.sqlite.JDBC` pointing to `drivers/sqlite-jdbc.jar`, open `ontology/fibo-aml-kg.ttl`, and connect via `jdbc:sqlite:/path/to/data/aml_core_banking.db`.
   * **GraphDB 11.5:** Copy `drivers/sqlite-jdbc.jar` into GraphDB's `lib/jdbc` directory and restart GraphDB Desktop.
2. **Spin Up the Virtual Knowledge Graph (`fibo-aml-vkg`):**
   * In GraphDB Workbench (`http://localhost:7200`), go to **Setup → Repositories → + Create new repository → Ontop Virtual**.
   * Set Driver class to `org.sqlite.JDBC`, JDBC URL to `jdbc:sqlite:/path/to/data/aml_core_banking.db`, upload `mappings/fibo-aml-r2rml.ttl` and `ontology/fibo-aml-kg.ttl`, and click **Create**.
3. **Spin Up the OWL 2 RL + SHACL Repository (`fibo-aml-rl`):**
   * Create a standard **GraphDB** repository named `fibo-aml-rl` with **Ruleset:** `OWL2-RL (Optimized)` and **Enable SHACL validation** checked.
   * Import `ontology/fibo-aml-kg.ttl` and `data/fibo-aml-data.ttl` into the default graph.
   * Import `shapes/fibo-aml-shapes.ttl` into named graph `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph`.
   * Open **SPARQL**, enable **Include inferred data (`>>`)**, and run the investigation queries above.

---

<div align="center">

**Part of the Neuro-Symbolic Knowledge Graph Engineering Portfolio by [@neurozeljko](https://github.com/neurozeljko)**

</div>
