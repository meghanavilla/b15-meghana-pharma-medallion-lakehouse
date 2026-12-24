# BioVanguard Pharma: Commercial Rx & HCP Lakehouse

An end-to-end Medallion Architecture on Databricks that turns raw pharma CSV feeds into governed, analytics-ready data for prescription sales, prescriber engagement and data quality.

**Databricks Free Edition · Unity Catalog · Delta Lake · PySpark · AI/BI Dashboard · Genie**

## Business problem

Prescriber, drug and prescription feeds arrive as disconnected files containing duplicates, mixed date formats, invalid emails, currency symbols, returns and unidentified prescribers. This leads to unreliable revenue reporting, missed follow-ups and no audit trail. This project provides a single, traceable source for commercial reporting.

## Architecture

```mermaid
flowchart LR
  A[CSV files<br/>source_data.raw] --> B[Bronze<br/>raw, as received]
  B --> C[Silver<br/>cleansed and deduplicated]
  C --> D[Gold<br/>star schema and view]
  D --> E[Dashboard]
  D --> F[Genie]
```

| Layer | Objects | Purpose |
|---|---|---|
| Bronze | `brz_hcp_master`, `brz_drug_catalog`, `brz_rx_transactions` | Raw text values with source file and ingestion time |
| Silver | `slv_hcp_master`, `slv_drug_catalog`, `slv_rx_transactions`, `slv_rx_quarantine` | Typed, standardised and deduplicated data; returns isolated |
| Gold | `gld_dim_hcp`, `gld_dim_drug`, `gld_fact_rx_sales`, `vw_commercial_rx_analytics` | Reporting model |
| Audit | `etl_control_table`, `etl_run_log` | Watermarks and run history |

## Data model

```mermaid
erDiagram
  gld_dim_hcp ||--o{ gld_fact_rx_sales : hcp_sk
  gld_dim_drug ||--o{ gld_fact_rx_sales : drug_id
```

## Repository structure

```
biovanguard_pharma/
├── 1_setup/                       setup_catalog, 99_reset_optional
├── 2_medallion_processing_dim/    01_bronze_ingestion, 02_silver_cleansing, 03_gold_modeling
├── 3_medallion_processing_fact/   01_bronze_ingestion, 02_silver_cleansing, 03_gold_modeling
└── 4_analytics_evidence/          04_dashboard_genie_queries, 05_evidence_incremental_scd2
```

## Getting started

1. Import the folders into a Databricks workspace, keeping the folder names.
2. Run `1_setup/setup_catalog`.
3. Upload the five source CSV files to `/Volumes/biovanguard_pharma/source_data/raw`.
4. **Initial load:** with `load_day` = `1`, run the dimension notebooks (01 to 03), then the fact notebooks (01 to 03).
5. **Incremental load:** set `load_day` = `2` and repeat in the same order. If the widget is not visible, set `LOAD_DAY = "2"` in `setup_catalog`.
6. Run the notebooks in `4_analytics_evidence` to validate the results.

`99_reset_optional` drops the Bronze, Silver and Gold schemas. Use it only to restart from the beginning. Source data is not included in this repository.

## Key design decisions

- **Incremental processing:** high-watermarks are committed only after a successful write, so reruns are safe.
- **History:** SCD Type 2 tracks territory, tier, specialty and city. Each sale is attributed to the prescriber record valid on its date.
- **Returns:** negative quantities are quarantined, not converted to positive sales. Reported figures exclude returns and do not net them off.
- **Unidentified prescribers:** mapped to an `UNKNOWN` record, with the original ID retained for remediation.
- **Deduplication:** prescriptions keep the latest modified version of each `rx_id`.
- **Dates:** four source formats are supported.
- **Lineage:** `_metadata.file_path` records the source file, as Unity Catalog does not support `input_file_name()`.

## Business metrics

| Metric | Definition |
|---|---|
| Gross sales | TRx × unit WAC price |
| Net sales | Gross sales − discount |
| Expected rebate | Gross sales × rebate %, reported separately |
| NRx share | Total NRx ÷ total TRx × 100 |

## Results

Figures after both loads (1 to 9 December 2026):

| Gross sales | Discounts | Net sales | TRx | NRx | NRx share |
|---|---|---|---|---|---|
| $887,494.00 | $90,205.87 | $797,288.13 | 1,387 | 454 | 32.73% |

- Oncology is the largest therapeutic area, at about 28% of net sales.
- Three transactions from unidentified prescribers account for $49,680.00.

## Analytics

- **Dashboard:** KPIs, brand sales and rebates, territory and tier performance, channel and payer mix, daily trend, and a data quality exception list.
- **Genie:** plain-English questions on territory performance, prescriber NRx share and unidentified prescribers.

## Author

**Meghana** · Data Engineering, Agilisium Batch 15
