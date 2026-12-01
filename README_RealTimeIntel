# PhoenixFlix Taxi — Microsoft Fabric Real-Time Intelligence

**PhoenixFlix Taxi** (`PhoenixFlix_RealTime_Intel`) is an end-to-end **Microsoft Fabric Real-Time Intelligence** solution delivering live streaming ingestion, Bronze–Silver–Gold Medallion processing, event-driven operational alerting, geospatial analytics, and zero-copy access through OneLake shortcuts—engineered entirely inside a free **Fabric Trial (FTL4)** capacity with zero Azure subscriptions, external cloud services, or pre-provisioned enterprise sandboxes.

> **From Streaming Telemetry to Automated Human Action**
>
> PhoenixFlix Taxi goes beyond passive real-time visualization by implementing a complete **detect-to-notify operational workflow** (`Live Yellow Taxi Stream → Eventstream → Eventhouse/KQL → Fabric Activator → Rule Evaluation → Microsoft Teams → User Notification`). Live taxi telemetry is ingested through Microsoft Fabric Eventstream, processed and enriched in Eventhouse/KQL, evaluated against targeted operational conditions by Fabric Activator, and automatically delivered to users in Microsoft Teams. High-value fares and unusually long trips surface immediately without requiring an operator to watch a dashboard continuously. The implementation also demonstrates production-minded alert engineering: after an overly broad initial rule produced approximately **90,143 activations** and triggered recipient throttling, the alerting strategy was redesigned around selective business thresholds (`trip_distance > 20` miles and `total_amount > $100`), validated with contextual Teams notifications, and paused between demonstrations to protect the constrained FTL4 trial capacity.

---

## Visual Evidence Storyboard: Observe → Detect → Act → Operate

### 1. Observe — Real-Time Operational Command Center

![Real-Time Operational Command Center](/images/RTI_Demo5_LiveActivityByZone.png)

*Real-Time Operational Command Center: The PhoenixFlix Taxi dashboard unifies live trip volume (**119,598 trips** in the active rolling window), NYC geospatial pickup activity across Manhattan and Queens airports (JFK and LaGuardia), steady 5-minute rolling throughput (\~10k trips per bucket), vendor distribution (**69.8% Vendor 2 vs. 30.2% Vendor 1**), and micro-batch fare anomaly highlighting (`$75.72` and `$55.90`) inside a single Microsoft Fabric Real-Time Intelligence experience.*

### 2. Detect — Event-Driven Rule Evaluation in Fabric Activator

![Event-Driven Rule Evaluation in Fabric Activator](/images/RTI_Demo4_Alert_Activators.png)

*Event-Driven Detection: Fabric Activator continuously evaluates streaming taxi events against the **Ben Tran - High Value PhoenixFlix Taxi Trips** business rule (`total_amount > $100`), projecting activations across time and isolating **106 qualifying high-value rows** (including `$117.35`, `$100.80`, `$183.55`, `$107.76`, and `$109.60`) before dispatching dynamic Microsoft Teams alerts with operational context fields (`PULocationID`, `DOLocationID`, `trip_distance`, `fare_amount`, `total_amount`).*

### 3. Act — Automated End-User Notification in Microsoft Teams

![Automated End-User Notification in Microsoft Teams](/images/RTI_Demo4_HiValue_Notifications.png)

*Automatic End-User Notification: Qualifying high-value taxi events route automatically from Microsoft Fabric into Microsoft Teams via the **Fabric Activator** bot, arriving as both a structured chat card and a live desktop notification popup. Validated via Activator's test action, this example delivered complete transaction context for **High-value PhoenixFlix Taxi trip - Vendor 2** (`Total Amount: $252.41`, `PULocationID: 132`, `DOLocationID: 265`, `trip_distance: 50.94`, `fare_amount: $208.50`).*

### 4. Operate — FinOps Capacity Recovery & Burndown Telemetry

![FinOps Capacity Recovery & Burndown Telemetry](/images/RTI_CaseStudy_LimitedCapacityWorkbench.png)

*Engineering Resilience & Capacity FinOps: Microsoft Fabric Capacity Metrics tracks the complete FTL4 overload-to-recovery lifecycle (`116.74%` peak utilization tapering to `61.76%` average utilization). The **Overage (Carryforward)** chart captures the exact recovery inflection on Nov 28–29 where green `Add %` overage bars drop to zero and blue `Burndown %` bars pay down the red `Cumulative %` debt curve, alongside 14-day item attribution showing `es_PhoenixFlix_InternetTaxi` frozen at `290,719.36 CU(s)` after surgical removal.*

---

## Technical Achievements, Automation & Engineering Workarounds

### Core Platform Capabilities Demonstrated

| Capability Area | What the Solution Demonstrates | 
| :--- | :--- | 
| **Real-Time Streaming** | Continuous NYC Yellow Taxi telemetry ingestion and routing through Microsoft Fabric Eventstream | 
| **Automated Alerting** | Event-driven business rule evaluation over live KQL streams using Fabric Activator | 
| **User Notification** | Automatic, context-rich operational alerts delivered directly to Microsoft Teams via the Fabric Activator bot | 
| **Geospatial Intelligence** | Official NYC TLC shapefile zones converted to verified WGS84 (`EPSG:4326`) in-polygon representative points | 
| **Medallion Architecture** | Bronze → Silver → Gold streaming data processing via transactional KQL Update Policies and asynchronous Materialized Views | 
| **Zero-Copy Analytics** | Internal Microsoft OneLake shortcuts exposing eligible Eventhouse tables directly in a dedicated Analytics Lakehouse without data duplication | 
| **Operational BI** | Live Real-Time Dashboard combining geospatial pickup mapping, rolling 5-minute throughput, vendor distribution, and tiered fare anomaly highlighting | 
| **Capacity Engineering** | Live FTL4 capacity overload diagnosed and resolved using Timepoint Detail, CU consumption attribution, 24-hour smoothing, and carryforward burndown metrics | 

### Flagship Achievement: Real-Time Detection to Automated User Notification

While dashboards answer **what is happening**, operational intelligence systems must close the loop from **Data → Detect → Decide → Alert → User Action**. Fabric Activator was configured directly on top of the enriched `SilverTaxiMovement` stream so the platform automatically detects business exceptions and notifies end users in Microsoft Teams without manual monitoring.

* **Two Targeted Operational Rules:** Configured distinct business scenarios for **long-distance trip detection** (`trip_distance > 20` miles) and **high-value fare detection** (`total_amount > $100`) using `ingestion_time()` windows to handle historical sample event dates in real time.
* **Context-Rich Alert Payloads:** Dynamic alert templates inject live transaction attributes—`VendorID`, `PULocationID`, `DOLocationID`, `trip_distance`, `fare_amount`, and `total_amount`—into both the Teams card headline/body and the structured detail payload for immediate operational triage.
* **End-to-End Delivery Verification:** Verified both rule evaluation against live streaming records (surfacing qualifying high-value trips exceeding `$100`) and end-user delivery via the **Fabric Activator bot in Microsoft Teams**, including live desktop toast notifications.
* **Alert Lifecycle & Throttling Governance:** Replaced an initial unbounded **On every value** rule (\~90,143 activations causing Teams recipient throttling) with selective KQL thresholds, validated delivery, and stopped rules post-validation to preserve FTL4 compute headroom.

### End-to-End Architecture & Completion Scorecard

| Project Phase | Core Fabric Artifacts | Key Deliverables & Verified Outcomes | Status | 
| :--- | :--- | :--- | :--- | 
| **Phase 1: Ingestion, Reference Layer & Pipelines** | `es_PhoenixFlix_TaxiMovement`, `eh_PhoenixFlix_RTI`, `lh_PhoenixFlix_TaxiReference`, `dp_TaxiVendors` | Ingested live NYC Yellow Taxi telemetry into `Bronze/TaxiMovement`; created Spark SQL Delta reference tables in `lh_PhoenixFlix_TaxiReference`; created a KQL shortcut (`taxizonesexternal`) to Lakehouse data and queried it via `external_table()` to materialize `TaxiZonesDimension` with `.set-or-replace`; loaded `TaxiVendorDimension` via Copy Data Pipeline; built a direct Power BI treemap report | Complete | 
| **Phase 2: Silver Enrichment & Operational Alerting** | `SilverTaxiMovement`, `SilverTaxiZones`, Fabric Activator, Microsoft Teams | Provisioned Silver schemas using `.create table SilverTaxiMovement based-on TaxiMovement` and `.create table SilverTaxiZones based-on TaxiZonesDimension`; executed idempotent historical backfills; enabled transactional KQL Update Policies (`IsTransactional = true`); validated two targeted Teams alert rules for long trips and high-value fares | Complete | 
| **Phase 3: Gold Layer & Real-Time Dashboard** | `GoldTaxiTrips`, `TaxiZoneCoords`, `PhoenixFlix_Demo5_KQLWorkbench`, `PhoenixFlix_PhoenixFlix_Taxi_Dashboard` | Created asynchronous Gold Materialized View (`backfill = true`); deployed live dashboard tiles including NYC pickup activity map, 5-minute rolling volume, vendor pie split, branded Markdown header, and tiered fare anomaly highlighting | Complete | 
| **Bonus Extension: Vendor-by-Zone Analytics** | `Vendor Activity by Taxi Zone` (Bar chart) | Extended the existing dashboard and workbench with a categorical breakdown comparing Vendor 1 (Purple) vs. Vendor 2 (Green/Teal) across the 20 selected NYC taxi zones | Complete | 
| **Phase 4: Zero-Copy Access via Analytics Lakehouse** | `lh_PhoenixFlix_TaxiAnalytics` (OneLake Shortcuts) | Created a dedicated Analytics Lakehouse (Lakehouse schemas disabled) providing zero-copy access to `TaxiMovement`, `SilverTaxiMovement`, and `SilverTaxiZones` from `eh_PhoenixFlix_RTI` through internal Microsoft OneLake shortcuts, while keeping `GoldTaxiTrips` in Eventhouse | Complete | 

### Creative Engineering Workarounds

| Platform / Resource Constraint | Custom Fabric-Only Workaround | Technical Competency Demonstrated | 
| :--- | :--- | :--- | 
| **No Azure Event Hubs or Azure SQL DB** | Substituted Fabric's built-in **Yellow Taxi** sample stream and a native Fabric Lakehouse (`lh_PhoenixFlix_TaxiReference`) holding Spark SQL Delta tables | Configuring native Eventstream ingestion, building OneLake shortcuts to separate external reference storage from KQL, querying external tables via `external_table()` for `.set-or-replace` materialization, and loading dimensions via Copy Data Pipelines without external infrastructure | 
| **Missing GPS Coordinates** *(Post-2016 NYC TLC records omit lat/lon)* | Downloaded the official 263-zone NYC TLC shapefile (`EPSG:2263`), calculated in-polygon representative points (`representative_point()`) for the 20 selected NYC taxi zones, reprojected them to **WGS84 (`EPSG:4326`)**, bypassed `.xlsx` upload wizard limits via KQL `.create table` and `.ingest inline` into `TaxiZoneCoords`, and validated bounding ranges | Geospatial data integrity (never fabricating coordinates), KQL inline DDL/DML ingestion, and explicit join-key type casting (`toint(PULocationID)`) | 
| **Single-Color Map Visual** *(No Series or Color-by field on Map bubbles)* | Retained the clean blue-bubble Map for total geographic volume (`TripCount`), documented a `countif()` multi-vendor map experiment, and added a **Vendor Activity by Taxi Zone** Bar chart casting `VendorID = tostring(VendorID)` so Fabric renders Vendor 1 and Vendor 2 as distinct categorical series | Pragmatic BI/UX design—solving visualization tool limits cleanly without rebuilding or cluttering existing tiles | 
| **Historical 2022 Sample Timestamps** (`tpep_pickup_datetime`) | Filtered real-time dashboard tiles and Activator windows via `ingestion_time() >= ago(...)` while retaining pickup timestamps for Gold-layer historical aggregations | Clear architectural distinction between **event time** and **ingestion time** in streaming analytics | 
| **Identical Micro-Batch Ingestion Timestamps** (`ingestion_time()` ties) | Chained `top 25 by TripTimestamp desc` into `sort by TotalAmount desc` with tiered conditional formatting highlighting elevated fares | Understanding micro-batch ingestion behavior and surfacing high-value fare anomalies immediately | 
| **Multi-Query Context & KS142 Parameter Errors** | Maintained a single master KQL workbench (`PhoenixFlix_Demo5_KQLWorkbench`) with explicit section markers alongside a clean staging tab to isolate dashboard-only `_startTime` and `_endTime` parameters, and replaced a failing external logo tile with a native Markdown tile | Disciplined engineering documentation, clean separation of exploratory vs. dashboard queries, and rapid KQL/UI debugging | 
| **Lakehouse Role Separation & Shortcut Eligibility** | Created `lh_PhoenixFlix_TaxiAnalytics` (keeping `lh_PhoenixFlix_TaxiReference` for reference tables), used internal Microsoft OneLake browsing to exclude leftover workshop tables, and provided zero-copy access through OneLake shortcuts for eligible Bronze/Silver tables while leaving the KQL Materialized View in Eventhouse | Clean Lakehouse separation of duties, zero-copy OneLake access design, and awareness of KQL Materialized View shortcut constraints | 

---

## Key Metrics & Cloud FinOps Case Study

### Key Project Metrics & Benchmark Highlights

* **Zero External Cloud Spend:** Engineered 100% on a free Microsoft Fabric FTL4 trial (4 CUs / 120 CU-seconds per 30-second timepoint) with zero Azure Event Hubs, Azure SQL Databases, Azure Logic Apps, or Azure Portal capacity controls.
* **Live Streaming Scale:** Verified continuous Bronze stream growth from `1,677,400` to `2,038,800` rows against a validated `2,030,300`-row Silver historical backfill, feeding a rolling 60-minute dashboard volume of \~**120,000 trips** (`119,598` in the captured live view; \~10,000 trips per 5-minute bucket) with a \~**70% Vendor 2 vs. 30% Vendor 1** split.
* **Geospatial Precision (20-Zone Subset):** Matched the 20 selected NYC taxi zones against the official 263-zone NYC TLC shapefile (`taxi_zones.shp`, `EPSG:2263`), calculated in-polygon representative points via Shapely's `representative_point()`, and reprojected them to WGS84 (`EPSG:4326`; latitude `40.642605` to `40.791766`, longitude `-73.999940` to `-73.778264`) with **0 nulls** and **0 duplicate LocationIDs**.
* **Alert Noise Reduction:** Eliminated an initial Activator notification storm of **\~90,143 triggers** (which caused Teams recipient throttling) by introducing selective KQL threshold rules (`trip_distance > 20` miles and `total_amount > $100`) and pausing rules post-validation.
* **Tiered Anomaly Surfacing:** Configured conditional formatting on the **Most Recent 25 Trips** micro-batch table (sorting highest-to-lowest `TotalAmount` within the latest 25 ingested records) to surface elevated fares immediately.
* **Zero-Copy Analytics Access:** Exposed **3 eligible Medallion tables** (`TaxiMovement`, `SilverTaxiMovement`, `SilverTaxiZones`) inside `lh_PhoenixFlix_TaxiAnalytics` via internal OneLake shortcuts (confirming 1,000-row previews with zero data duplication), while preserving `GoldTaxiTrips` inside `eh_PhoenixFlix_RTI`.

### Cloud FinOps Case Study: Overcoming FTL4 Capacity Throttling

Resolving a live capacity overload without Azure Portal controls (no Pause/Resume or SKU scale-up) and without losing workspace data demonstrates practical capacity forensics and recovery engineering:

* **The Incident:** Continuous Eventstream ingestion, Eventhouse compute load, and the initial Activator alert storm pushed the FTL4 trial capacity to **116.74% peak utilization**, **115.79% 1-hour average**, and **266.57% P95 interactive rejection**. Fabric blocked interactive KQL execution (`CapacityLimitExceeded`) and locked the Eventstream editor (`Deactivate all` greyed out).
* **Root-Cause Forensics (Nov 28 Incident Snapshot at 13:42):** Inspected **Timepoint Detail** (30-second windows against the `120 CU(s)` base) and **Overages (Carryforward)** rather than guessing:
  * Obsolete `es_PhoenixFlix_InternetTaxi` stream: **290,719.19 CU(s)** (`44.7%` of visible 14-day total at incident / `44.22%` per 30s timepoint).
  * `eh_PhoenixFlix_RTI` (KustoEventHouse): **280,817.67 CU(s)** (`43.2%` of total at incident / `~46.64%` per 30s timepoint, driven primarily by EventHouse uptime baseline engine compute alongside inbound Eventstream ingestion/indexing, KQL Update Policies, and outbound OneLake availability Delta/Parquet export).
  * Deleted Activator rule tail (`Ben Tran Reseller Notifications`): **23,687.60 CU(s)** (`6.64%` per 30s timepoint).
  * Active `es_PhoenixFlix_TaxiMovement` stream: only **36,447.44 CU(s)** (`5.6%` of total at incident / `6.40%` per 30s timepoint).
* **Data-Driven Triage:** The 30-second breakdown proved that deleting `es_PhoenixFlix_TaxiMovement` would only drop utilization from **114.28% to 107.88%**—still above 100%—while destroying active pipeline mappings. Instead, the locked editor was bypassed by surgically deleting only the obsolete `es_PhoenixFlix_InternetTaxi` from the workspace menu (moving it to the Recycle Bin while preserving `eh_PhoenixFlix_RTI` and all KQL tables).
* **Smoothing & Burndown Recovery:** Monitored Fabric's **24-hour background smoothing** and carryforward burndown ratio (`200%` cumulative overage equals `1` nominal minute of idle burndown; **22,922.90%** peak debt equaled **114.61 nominal minutes**):
  * Between `13:47` and `15:40`, utilization stepped down from **114.28% → 112.82%** as `es_PhoenixFlix_InternetTaxi`'s 24-hour smoothed tail decayed (`-2.29 CU(s)/hr`) ahead of the `16:46` Activator slice expiration.
  * By `23:42`, utilization crossed below 100% to **90.04%** (`108.05 / 120 CU(s)`), green `Add %` dropped to **0.00%**, and blue `Burndown %` (`-9.84%` per 30s) cleared all remaining debt overnight—bringing 14-day average utilization down to **61.76%** and unlocking full interactive KQL execution to complete Phases 3 and 4.
* **Live Demonstration Runbook:** To keep the workspace ready for live walkthroughs while protecting trial capacity, leave both Activator rules **Stopped** and `es_PhoenixFlix_TaxiMovement` paused (`Deactivate all`) between sessions; activate the Eventstream for **2 to 3 minutes** immediately before presenting so the rolling 60-minute tiles, pickup activity map, and Most Recent 25 Trips table refresh with live telemetry, then pause it again to remain safely below 100% utilization.

---

## Supporting Architecture Visuals (Technical Appendix)

### Live Eventstream Routing

![Live Eventstream Routing](/images/RTI_Demo2_RTI_PhoenixFlix_EventStream.png)

*No-code streaming ingestion from `sample-yellowtaxi` through conditional stream operators into Eventhouse destinations with live JSON schema preview.*

### Direct KQL-to-Power BI Exploration

![Direct KQL-to-Power BI Exploration](/images/RTI_Demo3_CreateVirtualSources_PowerBI.png)

*Native Power BI report creation directly from a KQL Queryset result (`eh_PhoenixFlix_RTI`), rendering an interactive zone-by-trip-count treemap.*

---

## 🛠️ Technical Stack

* **Microsoft Fabric Real-Time Intelligence** — End-to-end streaming analytics platform (FTL4 Trial Capacity)
* **Microsoft Fabric Eventstream** — Live NYC Yellow Taxi telemetry ingestion, stream operators, and routing
* **Microsoft Fabric Eventhouse & KQL Database** — Bronze–Silver–Gold Medallion storage, KQL Querysets, transactional Update Policies, and asynchronous Materialized Views
* **Microsoft Fabric Activator** — Event-driven anomaly detection, rule evaluation, and throttling governance
* **Microsoft Teams** — Automated, context-rich operational alert delivery via the Fabric Activator bot
* **Microsoft Fabric Real-Time Dashboards & Power BI** — Live operational KPIs, geospatial pickup mapping, 5-minute rolling throughput, conditional formatting, and direct KQL-to-Power BI visuals
* **Microsoft Fabric Lakehouse & OneLake Shortcuts** — Spark SQL Delta reference storage (`lh_PhoenixFlix_TaxiReference`) and zero-copy analytics access (`lh_PhoenixFlix_TaxiAnalytics`)
* **Microsoft Fabric Data Pipelines** — Dimension table ingestion (`dp_TaxiVendors`)
* **Microsoft Fabric Capacity Metrics** — Cloud FinOps monitoring, Timepoint Detail forensics, 24-hour smoothing, and carryforward burndown analysis
* **Geospatial Engineering (NYC TLC Shapefile / Python / Shapely)** — `EPSG:2263` to `WGS84 (EPSG:4326)` coordinate reprojection and `representative_point()` calculation
* **KQL Operators & Management Commands:** `ingestion_time()`, `ago()`, `bin()`, `summarize`, `join kind=inner`, `top`, `sort`, `countif()`, `toint()`, `tostring()`, `external_table()`, `.create table ... based-on`, `.set-or-replace`, `.set-or-append`, `.ingest inline`, `.alter table ... policy update`, `.create async materialized-view`

---

## 📋 ATS-Friendly Summary

> Designed and deployed an end-to-end Microsoft Fabric Real-Time Intelligence solution (`PhoenixFlix Taxi`) processing live NYC Yellow Taxi streaming telemetry across a Bronze–Silver–Gold Medallion architecture within a constrained FTL4 capacity. Engineered real-time ingestion pipelines using Fabric Eventstream, transactional KQL Update Policies, and asynchronous Gold Materialized Views in Eventhouse, handling ~120,000 rolling hourly trips. Built event-driven operational alerting with Fabric Activator integrated with Microsoft Teams to automatically detect and notify users of high-value fares (`>$100`) and long-distance trips (`>20 miles`), eliminating an initial ~90,143-activation alert storm through selective KQL thresholds. Developed a live Real-Time Dashboard featuring geospatial pickup mapping (backed by verified WGS84 NYC TLC shapefile representative points), 5-minute throughput monitoring, vendor segmentation, and tiered fare anomaly highlighting. Implemented zero-copy analytics access from Eventhouse to a dedicated Analytics Lakehouse using internal Microsoft OneLake shortcuts, and resolved a live 116.74% capacity overload through Fabric Capacity Metrics forensics, surgical workload triage, and carryforward burndown monitoring with zero data loss.

---

> **© 2026 PhoenixFlix** Real Time Intelligent Analysis.
* 🌐 **PhoenixFlix:** [PhoenixFlix.Vercel.App](https://PhoenixFlix.Vercel.App)
* 💻 **GitHub:** [PhoenixWeaver](https://github.com/PhoenixWeaver)

Special thanks to Microsoft and Microsoft Partner: Premier, iLink, Koenig