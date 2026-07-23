# Crypto Investigation Platform

An investigator-first platform for tracing cryptocurrency transactions, organising evidence and producing clear, defensible fraud investigation reports.

> This is a medium-term learning and development project combining cryptocurrency investigations, Python, graph analysis, artificial intelligence and digital evidence management.

## Project Status

**Current stage:** Planning and early development

The project is being developed incrementally alongside formal training in Python, GitHub, mathematics for deep learning and introductory deep learning.

The first prototype will focus on a single blockchain and a controlled set of investigation features rather than attempting to reproduce the full data coverage of commercial blockchain intelligence platforms.

## The Problem

Cryptocurrency investigators often work across several disconnected tools:

* blockchain explorers;
* transaction spreadsheets;
* graph-analysis platforms;
* OSINT tools;
* screenshots and evidence folders;
* loss calculations;
* investigation notes;
* legal reports.

Existing blockchain analytics products can provide powerful tracing and attribution capabilities, but they do not always provide a complete, accessible and enjoyable case-management workflow for fraud investigators.

This project explores a more investigator-centred approach.

## Project Vision

The long-term goal is to create a platform that allows an investigator to:

1. Create and manage a cryptocurrency fraud case.
2. Enter a wallet address or transaction hash.
3. Retrieve public blockchain transaction data.
4. Visualise the movement of funds.
5. Label wallets, entities and transactions.
6. Record attribution sources and confidence levels.
7. Attach notes and supporting evidence.
8. Calculate victim losses.
9. Build a chronological funds-flow narrative.
10. Generate a structured investigation report.

## Initial Scope

The first working version will focus on:

* one supported blockchain;
* transaction lookup;
* wallet and transaction validation;
* transaction tables;
* basic graph visualisation;
* investigator labels and notes;
* attribution confidence levels;
* evidence references;
* loss calculations;
* case summaries.

XRP is being considered as the first supported network because of its clear transaction structure, destination-tag use and relevance to exchange tracing.

## Proposed Features

### Case Management

* Create and update investigation cases
* Record case references and investigation status
* Store investigator notes
* Maintain a clear case chronology

### Blockchain Analysis

* Validate wallet addresses and transaction hashes
* Retrieve transaction data from public sources
* Follow transactions across selected hops
* Display transaction direction, amount and timestamp
* Identify interactions with known entities where supported

### Graph Visualisation

* Display wallets as nodes
* Display transactions as connections
* Expand selected transaction paths
* Apply investigator-created labels
* Highlight victims, suspects, intermediaries and services

### Evidence Management

* Link findings to supporting sources
* Record attribution confidence
* Separate confirmed facts from assumptions
* Preserve explorer links and evidence references
* Maintain an auditable investigation history

### Reporting

* Generate transaction schedules
* Produce wallet and entity tables
* Create a chronological funds-flow narrative
* Calculate losses
* Draft an investigation summary
* Export structured case reports

### AI Assistance

Potential future AI features include:

* summarising selected transaction activity;
* drafting investigation chronologies;
* identifying missing evidence;
* suggesting investigative next steps;
* translating technical findings into plain English;
* recognising common transaction patterns.

AI-generated findings must always remain reviewable by a human investigator and linked to the underlying evidence.

## Proposed Technology

The project is expected to explore:

* **Python** for blockchain data processing and investigation logic
* **FastAPI** for the backend application interface
* **PostgreSQL** for case and transaction data
* **Pydantic** for data validation
* **Pandas** for transaction analysis and loss schedules
* **NetworkX** for early graph analysis
* **Cytoscape.js or Sigma.js** for interactive graph visualisation
* **Pytest** for automated testing
* **GitHub** for version control, documentation and project management

These technologies may change as the project develops.

## Planned Development Phases

### Phase 1 — Research and Design

* Define the investigator workflow
* Design the case data model
* Research blockchain data sources
* Document legal, privacy and evidential considerations
* Create fictional sample cases

### Phase 2 — Python Foundations

* Build a wallet-address validator
* Build a transaction-hash validator
* Retrieve public blockchain transaction data
* Convert transaction data into a consistent format
* Export transaction results to JSON and CSV

### Phase 3 — Case Prototype

* Create cases
* Add wallets and transactions
* Add investigator labels
* Record notes and attribution sources
* Store investigation data locally

### Phase 4 — Visual Investigation

* Build a basic transaction graph
* Expand selected addresses
* Filter transactions
* Highlight important transaction paths
* Connect graph items to evidence records

### Phase 5 — Reporting

* Generate transaction schedules
* Calculate losses
* Produce wallet summaries
* Build chronological narratives
* Export investigation reports

### Phase 6 — AI-Assisted Investigation

* Summarise transaction paths
* Draft evidence-linked narratives
* identify missing case information
* Suggest potential investigative actions
* Test explainable transaction-pattern classification

## Learning Objectives

This project supports the development of skills in:

* Python programming
* Python libraries
* Git and GitHub
* API integration
* structured data modelling
* graph theory
* data visualisation
* blockchain analysis
* test-driven development
* machine learning
* responsible AI
* technical documentation

## Repository Structure

The planned structure is:

```text
crypto-investigation-platform/
├── README.md
├── .gitignore
├── docs/
│   ├── VISION.md
│   ├── ROADMAP.md
│   ├── INVESTIGATION-WORKFLOW.md
│   ├── DATA-MODEL.md
│   └── SECURITY.md
├── src/
│   └── crypto_investigator/
├── tests/
├── sample-data/
└── requirements.txt
```

Directories and application files will be added gradually as development begins.

## Data and Privacy

This repository must not contain:

* confidential client information;
* victim names or contact details;
* private investigation notes;
* privileged legal material;
* API keys or passwords;
* unpublished wallet attribution data;
* personal data taken from live cases.

Development and demonstrations will use fictional, anonymised or appropriately sourced public data.

## Disclaimer

This project is currently an educational prototype.

It is not a replacement for professional blockchain intelligence software, legal advice, financial advice or independently verified evidence. Blockchain attributions and AI-generated observations must be reviewed and supported by reliable evidence before professional use.

## Author

**Ben Roberts**

AI Trainer, Data Annotator and Blockchain Intelligence Specialist based in the United Kingdom.

Areas of interest include:

* cryptocurrency fraud investigation;
* blockchain analytics;
* OSINT;
* artificial intelligence;
* data analysis;
* evidence-led reporting;
* investigator-focused software design.

