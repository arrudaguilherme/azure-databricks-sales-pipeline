# ADB Sales Pipeline Documentation

## Project Overview

This repository implements a multi-layer sales ETL pipeline using Databricks, Delta Lake, and PostgreSQL-style cataloged tables. The pipeline moves data from a raw landing zone into Bronze, Silver, and Gold layers through reusable notebooks and metadata-driven configuration.

## Architecture

The pipeline has three main stages:

1. Bronze
   - Ingest raw parquet files from the landing zone.
   - Use Databricks Auto Loader for incremental file ingestion.
   - Write Delta tables into the Bronze schema.
   - Add metadata columns such as `__file` and `__ingestion_date`.

2. Silver
   - Read Bronze tables and perform curated transformations.
   - Use incremental loads and merge logic to keep Silver tables up to date.
   - Apply table-specific change tracking patterns:
      - `cidades`, `estados`: SCD1
      - `clientes`, `concessionarias`, `veiculos`, `vendedores`: SCD2
      - `vendas`: append-only
   - Store cleaned and deduplicated data in the Silver schema.

3. Gold
   - Build analytical models from Silver tables.
   - Create dimensional tables, a fact table, and business views.
   - Final Gold layer is optimized for reporting and analytics.

## Architecture Diagram

The project diagram is available in the `assets` folder:

![ADB Sales Pipeline Diagram](assets/databricks_pipeline_diagram.png)

## Key Files and Folders

- `src/config/bronze_config.yaml`
  - Defines the Bronze catalog and schema.
  - Lists landing paths, checkpoint paths, and supported tables.
  - Includes primary key and incremental column definitions for each Bronze table.

- `src/config/silver_config.yaml`
  - Defines the Silver catalog and schema.
  - Maps each Silver table to its Bronze source.
  - Includes primary key and incremental column metadata for Silver tables.

- `src/pipeline/bronze/bronze_ingestion.ipynb`
  - Reusable notebook for Bronze ingestion.
  - Reads source files using Auto Loader with `cloudFiles`.
  - Writes the Bronze Delta table using checkpointing and append mode.

- `src/pipeline/silver/*.ipynb`
  - One notebook per Silver table.
  - Creates Silver Delta tables if they do not exist.
  - Uses `MERGE` statements to apply incremental updates from Bronze.

- `src/pipeline/gold/*.ipynb`
  - Builds Gold tables and views.
  - Includes dimension tables, the fact table, and reporting views.

## Supported Tables

### Bronze & Silver Source Tables

- `cidades`
- `clientes`
- `concessionarias`
- `estados`
- `veiculos`
- `vendedores`
- `vendas`

### Gold Tables and Views

- Dimensions:
  - `dim_cliente`
  - `dim_concessionarias`
  - `dim_location`
  - `dim_veiculos`
  - `dim_vendedores`
- Fact:
  - `fact_vendas`
- Business Views:
  - `vw_monthly_revenue`
  - `vw_sales_by_state`
  - `vw_sales_by_vehicle`
  - `vw_sales_summary`
  - `vw_top_sellers`

## Bronze Ingestion Details

The Bronze notebook is metadata-driven and uses a single `table_name` parameter to process multiple sources.

- Input path: `/Volumes/postgres_sales_lakehouse/postgres_landing/landing/{table_name}`
- Output table: `postgres_sales_lakehouse.postgres_bronze.{table_name}`
- Checkpoint path: configured per table in `bronze_config.yaml`
- Adds metadata columns:
  - `__file`
  - `__ingestion_date`

## Silver Transformation Details

Silver notebooks read from Bronze Delta tables and populate Silver Delta tables with business-ready data.

Common patterns:
- `CREATE TABLE IF NOT EXISTS` for Silver targets.
- Deduplication using window functions and partitioning by primary key.
- `MERGE` statements to update changed rows and insert new rows.

Examples:
- `cidades`: SCD1-style merge and dedup from `postgres_sales_lakehouse.postgres_bronze.cidades`.
- `clientes`: SCD2-style logic with `is_active`, `start_date`, `end_date`, and row hash comparison.
- `concessionarias`: SCD2-style active-row management and merge logic.
- `veiculos`: SCD2-style active-row management and merge logic.
- `vendedores`: SCD2-style active-row management and merge logic.
- `vendas`: append-only load from Bronze without soft-deletes.

## Gold Model Details

Gold notebooks build analytical data structures from Silver data.

Example transformations:
- `fact_vendas`: selects sales measures from `postgres_sales_lakehouse.postgres_silver.vendas`.
- `dim_localizacao`: joins Silver `cidades` and `estados` into a location dimension.
- `vw_sales_by_state`: aggregates sales by state using Gold fact and dimension tables.

## How to Use

1. Run `src/pipeline/bronze/bronze_ingestion.ipynb` for each Bronze table using `table_name`.
2. Execute Silver notebooks in order, one per table, to build Silver tables.
3. Execute Gold notebooks to build dimensions, fact tables, and views.

## Notes

- The pipeline is designed for Databricks and Delta Lake.
- The `bronze_ingestion` notebook is reusable across all Bronze tables.
- Silver transformations are table-specific and support incremental updates.
- Gold assets are analytical and ready for reporting.

## Contact

For more details, inspect the notebooks in `src/pipeline/bronze`, `src/pipeline/silver`, and `src/pipeline/gold`.
