# synthetic_agricultural_commodity_contracts_corpus
Synthetic agricultural commodity derivatives contracts corpus

**Overview**

This repository contains a synthetic dataset of 94 agricultural commodity derivative contracts, created for research in contract intelligence, legal NLP, and compliance-aware AI systems.

The dataset is designed to simulate real-world contractual structures and regulatory scenarios in agricultural derivatives across:

India (regulated by SEBI)
United States (regulated by CFTC)

The contracts are aligned conceptually with ISDA documentation standards and reflect domain-specific characteristics such as delivery terms, quality specifications, and settlement mechanisms.

**Dataset Composition**

The dataset consists of 94 contracts, distributed as follows:

56 Agri OTC Forward Contracts (Compliant scenarios)
20 Agri OTC Forward Contracts (Non-compliant / negative scenarios)
6 Agri Futures Contracts
6 Agri Options Contracts
6 Agri Swap Contracts

**Commodity Coverage**

The dataset is limited to the following agricultural commodities:
Corn
Wheat
Soybean
Rice

These commodities are selected due to their relevance in global agricultural derivatives markets.

**Jurisdictional Scope**

The contracts simulate regulatory environments from:

India – aligned with SEBI commodity derivatives regulations
United States – aligned with CFTC requirements

No other jurisdictions are included.

**Dataset Characteristics**
Synthetic (no real contracts or confidential data)
Unlabelled corpus (no pre-annotated labels provided)
Designed to support:
Contract classification
Clause analysis
Compliance validation
Retrieval-based analysis

**Research Context**

This dataset is used as the primary input corpus for developing and evaluating a hybrid contract intelligence framework, which includes:

Transformer-based models (e.g., LegalBERT, Longformer)
Ontology-based entity extraction
Rule-based compliance validation
Retrieval-augmented contract analysis (RAG)

All labeling and annotations used in experiments are generated manually, programmatically or through rule-based logic outside this dataset.
