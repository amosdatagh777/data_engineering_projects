\# Unified Customer 360 Data Platform (Microsoft Fabric \& PySpark)



!\[Microsoft Fabric]

!\[Azure]

!\[PySpark]

!\[Power BI]



\*\*An end-to-end cloud data engineering pipeline in Microsoft Fabric that ingests fragmented e-commerce datasets from Azure Data Lake Storage (ADLS Gen2), processes them across a Medallion Architecture (Bronze, Silver, Gold) using PySpark, and powers a unified Customer 360 Power BI dashboard.\*\*



\---



\## 1. Business Problem



\* \*\*Context:\*\* A multi-channel e-commerce company (operating across Web, Android, and iOS platforms) generates customer data across five disconnected operational systems: Customer Profiles, Order Management, Payment Gateways, Customer Support Ticketing, and Web/Mobile Clickstream Logs.

\* \*\*Pain Point:\*\* Because customer records are siloed in separate systems with inconsistent formatting and duplicate entries, leadership lacks a unified view of the customer lifecycle. Marketing cannot target high-value segments, and support teams cannot proactively identify churn risks.

\* \*\*Objective:\*\* Build an automated, single-source-of-truth Customer 360 dataset and executive Power BI dashboard to track customer lifetime behavior, support friction, and platform engagement.



\---



\## 2. System Architecture



\### Medallion Pipeline Workflow



1\. \*\*Ingestion (Fabric Data Factory -> Bronze Layer):\*\*

&#x20;  \* Orchestrates parallel \*\*Copy Data\*\* activities to ingest raw CSV extracts from \*\*Azure Data Lake Storage Gen2 (ADLS)\*\* into the Microsoft Fabric Lakehouse `Files/` section (`Bronze` zone) stored in optimized \*\*Parquet\*\* format.



&#x20;  \* Preserves raw source fidelity for auditability and replayability.

2\. \*\*Cleansing \& Standardization (PySpark -> Silver Layer):\*\*

&#x20;  \* Executes PySpark notebooks (`01\_bronze\_to\_silver\_cleaning.ipynb`) to standardize timestamps, enforce strict schema types, handle missing values, normalize categorical fields (e.g., payment modes, device types), and deduplicate records.



&#x20;  \* Writes clean, query-ready Delta tables into the Lakehouse `Tables/` section (`Silver` zone).

3\. \*\*Business Modeling \& Unification (PySpark -> Gold Layer):\*\*

&#x20;  \* Joins cleaned customer, order, payment, support, and web/app activity tables (`02\_silver\_to\_gold\_customer360.ipynb`) on canonical customer keys to construct a unified \*\*Customer 360 Gold Delta Table\*\*.

&#x20;  \* Pre-aggregates core behavioral features (total spend, order frequency, open ticket count, preferred device, and churn risk flags).



4\. \*\*Analytics \& BI Serving (Direct Lake -> Power BI):\*\*

&#x20;  \* Connects Power BI directly to the Gold Delta table via Microsoft Fabric's \*\*Direct Lake\*\* mode, eliminating data duplication while delivering near-real-time dashboard performance.



\---



\## 3. Data Sources \& Unified Model



| Source Dataset | Raw Format | Key Attributes | Ingestion Layer |

| :--- | :--- | :--- | :--- |

| \*\*Customers\*\* | `CSV` (ADLS) | `customer\_id`, demographics, signup date, loyalty tier | Bronze Parquet -> `silver\_customers` |

| \*\*Orders\*\* | `CSV` (ADLS) | `order\_id`, `customer\_id`, order date, items, order status | Bronze Parquet -> `silver\_orders` |

| \*\*Payments\*\* | `CSV` (ADLS) | `payment\_id`, `order\_id`, amount, `payment\_mode`, status | Bronze Parquet -> `silver\_payments` |

| \*\*Customer Support\*\* | `CSV` (ADLS) | `ticket\_id`, `customer\_id`, issue category, `ticket\_status` | Bronze Parquet -> `silver\_support` |

| \*\*Web \& App Activity\*\* | `CSV` (ADLS) | `session\_id`, `customer\_id`, `device\_type` (Web/iOS/Android), page views | Bronze Parquet -> `silver\_web\_activity` |



\### Gold Layer Output (`gold\_customer\_360`)

Consolidates all five entities into a single analytical table (`1 row per unique customer`) enriched with behavioral KPIs, supported by dimensional lookup tables for slice-and-dice filtering in Power BI. \*(See `docs/data\_model\_erd.png` for the full schema diagram.)\*



\---



\## 4. Key Business KPIs Delivered



The Power BI executive report tracks the exact metrics requested by business stakeholders:

\* \*\*Total Active Customers:\*\* Unique unified customer count across all channels.

\* \*\*Average Order Value (AOV):\*\* Mean revenue per completed transaction.

\* \*\*Repeat Customer Rate:\*\* Percentage of customers with greater than 1 completed order.

\* \*\*Open Support Tickets:\*\* Unresolved customer complaints segmented by priority and category.

\* \*\*Churn Risk Segmentation:\*\* Rule-based risk scoring combining recency of purchase, drop in app/web sessions, and unresolved support tickets.

\* \*\*Payment Mode Distribution:\*\* Breakdown of UPI, Credit/Debit Card, Wallet, and COD preferences.

\* \*\*Device Preference (Web vs. Mobile):\*\* Session and conversion share across Web, Android, and iOS platforms.



\---



\## 5. Technology Stack



| Layer | Technologies |

| :--- | :--- |

| \*\*Cloud Storage\*\* | Azure Data Lake Storage Gen2 (ADLS) |

| \*\*Data Platform\*\* | Microsoft Fabric (OneLake, Lakehouse) |

| \*\*Ingestion \& Orchestration\*\* | Microsoft Fabric Data Factory (Data Pipelines) |

| \*\*Big Data Processing\*\* | Apache Spark (PySpark), Delta Lake |

| \*\*Query \& Analytics\*\* | Fabric SQL Analytics Endpoint, T-SQL |

| \*\*Business Intelligence\*\* | Power BI (Direct Lake Mode, DAX) |

| \*\*Version Control \& CI\*\* | GitHub, GitHub Actions, Pytest |



\---



\## 6. Data Quality \& Testing



Automated validation checks run at the end of the Silver and Gold stages (`03\_data\_quality\_checks.ipynb` and `tests/test\_transformations.py`):

\* \*\*Schema \& Type Enforcement:\*\* Verifies monetary columns are cast to `Decimal(18,2)` and timestamps to UTC `TimestampType`.

\* \*\*Primary Key Uniqueness:\*\* Asserts zero duplicate `customer\_id` records in `gold\_customer\_360`.

\* \*\*Referential Integrity:\*\* Flags orphan orders or payment records without a matching customer profile.

\* \*\*Business Rule Assertions:\*\* Ensures `AOV >= 0` and valid categorical values for `payment\_mode` and `device\_type`.



\---



\## 7. Screenshots \& Pipeline Previews



| Fabric Data Factory Pipeline | Medallion Lakehouse Tables |

| :---: | :---: |

| !\[Fabric Pipeline](docs/screenshots/fabric\_pipeline.png) | !\[Lakehouse Medallion](docs/screenshots/lakehouse\_medallion.png) |



\### Customer 360 Executive Dashboard

!\[Power BI Dashboard](docs/screenshots/powerbi\_customer\_360.png)



