# Use Cases - Data Collection Team
## Algorithmic Trading & ML Forecasting System

---

## Use Case UC1: Extract Stock Price Data from APIs

**Scope:** Data Collection Subsystem

**Level:** User Goal

**Primary Actor:** Data Collection Scheduler / Automated System

**Stakeholders and Interests:**

- **Data Collection Team:** Wants reliable, automated extraction of stock data without manual intervention. Needs clear error reporting and recovery procedures.
- **Data Warehouse Team:** Wants consistently formatted, complete data ready to load into staging tables. Needs accurate timestamps and complete OHLCV data.
- **BI/Analytics Team:** Wants 30 years of historical stock price data to train ML models. Needs no gaps in time series data.
- **System Administrator:** Wants configurable data sources, error logs, and ability to pause/resume extraction processes.
- **Project Stakeholders:** Want cost-effective API usage and reliable data pipeline.

**Preconditions:**

- External financial APIs (for stock prices) are operational and accessible.
- API credentials/keys have been configured in the system.
- Staging database tables exist to receive extracted data.
- System has network connectivity to external APIs.
- Data collection schedule has been configured.

**Success Guarantee (Postconditions):**

- Stock price data is extracted from specified APIs.
- Data is validated for completeness and correctness.
- Valid records are loaded into staging tables (e.g., AAPL, AMD, AMZN staging tables).
- Failed or invalid records are logged with clear error messages.
- Extraction metrics are recorded (records extracted, failed, duration).
- Data can be retrieved by the Data Warehouse team for transformation.

---

### Main Success Scenario

1. Scheduler triggers the stock price extraction process for configured symbols (AAPL, AMD, AMZN, etc.).
2. System retrieves API credentials for the selected data source from secure storage.
3. System constructs API requests with appropriate date ranges and parameters for each symbol.
4. System calls external API endpoints to fetch historical stock price data (OHLCV: Open, High, Low, Close, Volume).
5. API returns stock price data in JSON format with timestamps.
6. System parses and validates returned data:
   - Checks for required fields (open, high, low, close, volume, timestamp).
   - Validates data types and value ranges (prices > 0, volume >= 0).
   - Verifies timestamps are in expected format and chronologically ordered.
7. System maps API response fields to staging table schema.
8. System loads valid records into appropriate stock price staging table.
9. System logs extraction summary (total records: 1,000, validated: 980, rejected: 20, duration: 2.3 minutes).
10. System records metrics in monitoring dashboard for Data Collection Team review.
11. Data Warehouse Team retrieves data from staging tables for transformation.

---

### Extensions (Alternative Flows)

**1a. API returns partial data (incomplete date range):**
1. System detects missing dates in the returned data.
2. System logs a warning indicating which date ranges are missing.
   - **1a. Missing data is critical (last 30 days):**
     1. System raises an alert to the Data Collection Team.
     2. Team reviews API response and investigates why data is incomplete.
     3. Team may attempt retry or contact API provider.
   - **1b. Missing data is historical (more than 6 months old):**
     1. System logs warning but continues with available data.
     2. System marks in staging table which symbols have gaps.

**2a. API authentication fails:**
1. System detects authentication error (401, invalid credentials).
2. System logs error and halts extraction for that data source.
3. System sends alert to System Administrator.
4. Administrator verifies API credentials and updates configuration.
   - **2a. Credentials are expired or invalid:**
     1. Administrator updates API key in secure configuration.
     2. System retries extraction after credentials are updated.
   - **2b. API provider has revoked access:**
     1. System logs error with explanation.
     2. Administrator may switch to alternative API provider.

**3a. API returns malformed or unexpected data format:**
1. System attempts to parse JSON response.
2. System detects parsing error or unexpected schema.
3. System logs the raw response for investigation.
4. System skips that batch and moves to next symbol.
   - **1a. Data format is completely invalid:**
     1. System raises critical alert to team.
     2. Team investigates API provider's recent changes.
     3. Team updates data parsing logic if API schema changed.

**4a. Data validation fails - invalid values detected:**
1. System validates record against rules (price > 0, volume >= 0, etc.).
2. System detects invalid record (e.g., negative closing price, invalid timestamp).
3. System rejects invalid record and logs details (symbol, date, field, value).
4. System continues processing remaining records.
   - **1a. Majority of records fail validation:**
     1. System raises alert to Data Collection Team.
     2. Team reviews sample of failed records.
     3. Team investigates root cause (API change, data corruption, parsing bug).

**5a. Database connection lost during load:**
1. System detects connection error to staging database.
2. System logs the error and halts loading.
3. System stores unloaded records in a temporary buffer or file.
4. System notifies System Administrator of connection issue.
   - **1a. Connection is temporarily unavailable:**
     1. System waits and retries connection (exponential backoff).
     2. Once reconnected, system resumes loading buffered records.
   - **1b. Connection remains unavailable:**
     1. System logs failed extraction and prevents data loss.
     2. System alerts Data Collection Team to investigate database.
     3. Team restarts database or resolves connectivity issue.
     4. Team manually triggers retry.

**6a. Duplicate records detected:**
1. During load, system detects record with same symbol, date, and timestamp already exists.
2. System logs duplicate detection.
   - **1a. Duplicate data is identical (same OHLCV values):**
     1. System skips duplicate and continues.
     2. System counts as "duplicate skipped" in metrics.
   - **1b. Duplicate data differs (API provided updated values):**
     1. System logs discrepancy for review.
     2. System updates existing record with newer data (if configured).
     3. Or system rejects and logs for manual resolution.

**7a. Extraction interrupted or process crashes:**
1. System encounters unexpected error (network timeout, out of memory, etc.).
2. System logs full error stack trace and context.
3. System stops extraction process.
4. System records which symbols were successfully extracted.
5. System stores state to enable resume.
   - **1a. Process can be resumed:**
     1. System identifies partially processed symbols.
     2. Scheduler/operator manually triggers resume operation.
     3. System continues from last successful checkpoint.
   - **1b. Must restart entire process:**
     1. System logs warning.
     2. System clears staging table for affected symbols.
     3. Scheduler triggers full re-extraction.

**8a. API rate limit exceeded:**
1. System receives rate limit error from API (429 Too Many Requests).
2. System detects retry-after header and extracts wait duration.
3. System pauses extraction and waits for specified duration.
4. System resumes extraction after waiting.
   - **1a. Rate limit is very restrictive:**
     1. System logs warning that extraction will take longer.
     2. System adjusts scheduling to spread requests over longer period.
     3. Data Collection Team may need to adjust frequency or data sources.

**9a. Symbol list needs to be updated:**
1. Data Warehouse Team requests extraction of new stock symbols.
2. System Administrator adds new symbols to configuration.
3. System includes new symbols in next scheduled extraction.

---

### Special Requirements

- **Performance:** Extract 30 years of historical data for multiple symbols within reasonable time (may require batching and backoff).
- **Reliability:** Must handle transient failures gracefully with retry logic and state recovery.
- **Data Completeness:** Must detect and log any missing data periods for Data Warehouse Team investigation.
- **Security:** API credentials must be stored securely (encrypted, not in code or logs).
- **Auditability:** All extraction activities logged with timestamp, user/process, success/failure, record counts.
- **Monitoring:** Real-time visibility into extraction progress and health metrics.
- **Configuration:** Ability to add/remove/modify stock symbols without code changes.
- **Error Recovery:** Failed extractions should not cause data loss; records should be retryable.

---

### Technology and Data Variations List

- **3a. API endpoints vary by provider:** Yahoo Finance, Alpha Vantage, IEX Cloud, etc. Each has different schema and rate limits.
- **4a. Data format variations:** 
  - JSON (most common): Parse using standard JSON libraries.
  - CSV: Parse and split by delimiters.
  - XML: Parse using XML parsers.
- **7a. Load destination variations:**
  - PostgreSQL staging tables.
  - Oracle staging tables.
  - Temporary CSV files for manual review.
- **10a. Monitoring/alerting variations:**
  - Email alerts to team distribution list.
  - Slack/Teams notifications.
  - Dashboard updates in monitoring system.

---

### Frequency of Occurrence

- **Initial bulk load:** Once (30 years of historical data) - may take days/weeks.
- **Ongoing updates:** Daily or multiple times per day (new trading data after market close).
- **Ad-hoc extractions:** On-demand when new symbols are added or data issues discovered.

---

### Open Issues

- What is the acceptable time window to complete 30-year historical backfill? (impacts batch size and retry strategy)
- How should API rate limits be managed across multiple data sources?
- What is the tolerance for missing data? (1 day, 1 week, 1 month?)
- How should the system prioritize recent data vs. historical data?
- Should extraction happen in parallel for multiple symbols or serially?
- How long should retry buffers be retained before data is discarded?

---

---

## Use Case UC2: Extract Index Data from Multiple Sources

**Scope:** Data Collection Subsystem

**Level:** User Goal

**Primary Actor:** Data Collection Scheduler / Automated System

**Stakeholders and Interests:**

- **Data Collection Team:** Wants to efficiently extract index data (Dow Jones, NASDAQ, S&P 500) as market baseline comparisons.
- **Data Warehouse Team:** Wants index data aligned with stock prices for correlation analysis.
- **ML Team:** Wants index data as features for forecasting models.
- **System Administrator:** Wants consolidated management of multiple index data sources.

**Preconditions:**

- Index data APIs are configured and accessible.
- Staging tables for index data exist in database.
- Data collection process is operational.

**Success Guarantee (Postconditions):**

- Index data (Dow Jones, NASDAQ, S&P 500) extracted and loaded into staging tables.
- Index data timestamps aligned with stock price timestamps where applicable.
- Extraction metrics recorded.

---

### Main Success Scenario

1. Scheduler triggers index data extraction process.
2. System retrieves API credentials for index data sources.
3. For each configured index (^DJI, ^IXIC, ^GSPC):
   - System constructs API request with date range parameters.
   - System calls external API to fetch index data.
   - System validates returned data.
   - System maps to staging table schema.
   - System loads valid records.
4. System logs summary metrics per index.
5. Data successfully available in staging tables for Data Warehouse Team.

---

### Extensions

**2a. Different APIs provide different index data:**
1. Yahoo Finance provides Dow Jones data.
2. Alternative provider supplies NASDAQ data.
3. System manages multiple API calls in sequence or parallel.

**3a. Index data unavailable for specific dates:**
1. System detects gaps (e.g., weekends, market holidays).
2. System logs gaps but does not fail.
3. System aligns with stock price calendar.

---

### Frequency of Occurrence

- Daily, synchronized with stock price extraction.

---

---

## Use Case UC3: Extract Commodity Data (Crude Oil, Gold)

**Scope:** Data Collection Subsystem

**Level:** User Goal

**Primary Actor:** Data Collection Scheduler / Automated System

**Stakeholders and Interests:**

- **Data Collection Team:** Wants to collect commodity prices (crude oil, gold) as features for ML models.
- **ML Team:** Wants commodity prices as additional predictive features.

**Preconditions:**

- Commodity data APIs (e.g., for crude oil, gold prices) are configured.
- Staging tables for commodity data exist.

**Success Guarantee (Postconditions):**

- Commodity price data loaded into staging tables (CRU for crude oil, GOLD for gold).
- Data timestamps recorded.

---

### Main Success Scenario

1. Scheduler triggers commodity data extraction.
2. System fetches crude oil prices from configured commodity API.
3. System validates and loads into CRU staging table.
4. System fetches gold prices from configured commodity API.
5. System validates and loads into GOLD staging table.
6. Extraction metrics recorded.

---

### Extensions

**2a. Commodity prices are provided with different time intervals:**
1. Crude oil: daily data.
2. Gold: hourly or daily data.
3. System handles different interval frequencies.

---

### Frequency of Occurrence

- Daily or multiple times per day (commodity markets operate continuously).

---

---

## Use Case UC4: Extract Bond Data (Treasury Securities)

**Scope:** Data Collection Subsystem

**Level:** User Goal

**Primary Actor:** Data Collection Scheduler / Automated System

**Stakeholders and Interests:**

- **Data Collection Team:** Wants to collect U.S. Treasury bond yields.
- **ML Team:** Wants bond yields as risk-free rate features and market indicators.

**Preconditions:**

- Treasury data APIs configured (e.g., U.S. Fed, FRED API).
- Staging tables for bond data exist.

**Success Guarantee (Postconditions):**

- Bond yield data for 13-Week, 5-Year, and 10-Year Treasury loaded into staging tables.
- Data properly timestamped.

---

### Main Success Scenario

1. Scheduler triggers Treasury bond data extraction.
2. For each Treasury term (13-Week, 5-Year, 10-Year):
   - System calls Treasury/FRED API.
   - System validates yield data.
   - System loads into appropriate staging table.
3. Extraction metrics recorded.

---

### Extensions

**2a. Treasury data updated on different schedules:**
1. 13-Week Treasury: weekly updates.
2. 5-Year and 10-Year: daily updates.
3. System manages different update frequencies per bond term.

---

### Frequency of Occurrence

- Multiple times weekly or daily, depending on Treasury data availability.

---

---

## Use Case UC5: Configure and Manage Data Source Settings

**Scope:** Data Collection Subsystem

**Level:** User Goal

**Primary Actor:** System Administrator

**Stakeholders and Interests:**

- **System Administrator:** Wants to easily configure API endpoints, credentials, and data symbols without code changes.
- **Data Collection Team:** Wants ability to enable/disable data sources and adjust parameters.
- **Security Officer:** Wants API credentials stored securely with access controls.

**Preconditions:**

- Configuration management system is operational.
- Administrator has appropriate access credentials.

**Success Guarantee (Postconditions):**

- Data source settings configured and validated.
- Configuration changes take effect in next scheduled extraction.
- API credentials stored securely.

---

### Main Success Scenario

1. System Administrator accesses configuration management interface.
2. Administrator selects "Data Sources" section.
3. Administrator reviews currently configured sources:
   - Stock price APIs (Yahoo Finance, Alpha Vantage).
   - Index data sources.
   - Commodity data sources.
   - Treasury data sources.
4. Administrator decides to add new data source (e.g., new commodity API).
5. Administrator enters source details:
   - Source name and description.
   - API endpoint URL.
   - Authentication method (API key, OAuth, basic auth).
   - API credentials (securely entered).
   - Data symbols/parameters (e.g., stock tickers, commodity types).
   - Update frequency/schedule.
6. Administrator tests connection to new data source.
7. System verifies connectivity and data format compatibility.
8. Administrator reviews test results and confirms configuration.
9. Configuration is saved and encrypted.
10. New data source is available for next scheduled extraction.

---

### Extensions

**5a. Data source requires OAuth authentication:**
1. Administrator selects OAuth authentication type.
2. System provides OAuth flow instructions.
3. Administrator completes OAuth authorization.
4. System stores tokens securely.

**6a. Connection test fails:**
1. System displays error message (network issue, authentication failure, endpoint not found).
   - **1a. Authentication issue:**
     1. Administrator corrects credentials and retries.
   - **1b. Endpoint not available:**
     1. Administrator verifies endpoint URL.
     2. Administrator may retry or contact API provider.

**7a. Administrator wants to disable existing data source:**
1. Administrator selects source and chooses "Disable".
2. System marks source as disabled.
3. Source is skipped in future extraction runs.
4. Data already in staging tables is not deleted.

**8a. Administrator wants to update API credentials:**
1. Administrator selects source and chooses "Edit Credentials".
2. Administrator enters new API key/token.
3. Administrator tests connection with new credentials.
4. System updates stored credentials.

**9a. Administrator wants to add new stock symbols to extraction:**
1. Administrator selects stock price data source.
2. Administrator adds new symbols to configuration (e.g., add TSLA, NVDA).
3. Changes take effect in next scheduled extraction.
4. New symbols are extracted alongside existing ones.

---

### Special Requirements

- **Security:** API credentials must be encrypted at rest and in transit. No credentials logged in plaintext.
- **Usability:** Configuration interface must be intuitive; no direct file editing required.
- **Validation:** System must validate all inputs before saving (URL format, required fields, connectivity).
- **Auditability:** All configuration changes must be logged with timestamp, administrator, and change details.
- **Fault Tolerance:** Invalid configuration should not crash the system; extraction process should fail gracefully with clear error messages.

---

### Technology and Data Variations List

- **5a. API credential types:**
  - API Key (header, query parameter).
  - OAuth 2.0 tokens.
  - Basic authentication (username/password).
  - JWT tokens.
- **6a. Connection testing methods:**
  - Ping endpoint.
  - Fetch small sample data.
  - Validate response schema.

---

### Frequency of Occurrence

- Infrequent (new data sources or credentials updated quarterly/annually).
- On-demand when new symbols needed or API provider changes.

---

---

## Use Case UC6: Schedule and Monitor ELT Extraction Processes

**Scope:** Data Collection Subsystem

**Level:** User Goal

**Primary Actor:** System Administrator / Automated Scheduler

**Stakeholders and Interests:**

- **Data Collection Team:** Wants visibility into extraction status and any failures.
- **System Administrator:** Wants to schedule extractions at optimal times (after market close, low-traffic periods).
- **Data Warehouse Team:** Wants data extraction completed before their transformation jobs start.

**Preconditions:**

- Scheduler system is operational.
- Data sources are configured.
- Staging database is accessible.

**Success Guarantee (Postconditions):**

- Extraction jobs scheduled and executed at specified times.
- Execution results recorded (success, failure, metrics).
- Data Warehouse Team has data available for transformation.

---

### Main Success Scenario

1. System Administrator accesses scheduling interface.
2. Administrator reviews current extraction schedule:
   - Stock price extraction: Daily at 5:00 PM ET (after market close).
   - Index data extraction: Daily at 5:15 PM ET.
   - Commodity extraction: Daily at 5:30 PM ET.
   - Bond data extraction: 3x weekly at 6:00 PM ET.
3. Administrator views historical execution metrics:
   - Last stock extraction: Success, 1,523 records, 2 minutes 34 seconds.
   - Last index extraction: Success, 45 records, 0 minutes 12 seconds.
   - Last commodity extraction: Success, 12 records, 0 minutes 8 seconds.
4. Administrator decides to add new daily extraction (Sector data):
   - New job: "Sector Data Extraction".
   - Schedule: Daily at 5:45 PM ET.
   - Data sources: Yahoo Finance Sector API.
5. Administrator saves schedule.
6. Scheduler confirms new job will run at specified time.
7. At 5:00 PM ET, scheduler automatically triggers stock price extraction.
8. Extraction process runs and completes (success or failure logged).
9. At 5:15 PM ET, index extraction runs.
10. At 5:30 PM ET, commodity extraction runs.
11. At 5:45 PM ET, new sector extraction runs.
12. All execution results recorded in monitoring dashboard.
13. Data Warehouse Team checks dashboard before starting transformation jobs.

---

### Extensions

**4a. Administrator wants to manually trigger extraction:**
1. Administrator selects extraction job and chooses "Run Now".
2. System immediately executes extraction (outside normal schedule).
3. Results recorded and available in dashboard.

**6a. Scheduled extraction fails:**
1. Scheduler attempts to trigger extraction at specified time.
2. Extraction fails (API error, database connection issue, etc.).
3. System logs failure with error details.
4. System sends alert to Data Collection Team.
   - **1a. Failure is transient (temporary network issue):**
     1. System automatically retries after delay (1 minute, 5 minutes, 30 minutes).
     2. If retry succeeds, alert is cleared.
     3. Data Warehouse Team is notified of successful retry.
   - **1b. Failure persists (API down, database offline):**
     1. System escalates alert after 3 failed retries.
     2. System Administrator is notified.
     3. Team investigates root cause.

**7a. Data Warehouse Team requests early extraction:**
1. Team contacts Data Collection Team requesting extraction before normal schedule.
2. Administrator manually triggers extraction on-demand.
3. Data made available earlier than scheduled time.

**8a. Extraction takes longer than expected:**
1. Scheduler triggers extraction at scheduled time.
2. Extraction runs but takes significantly longer than normal (e.g., 10 minutes instead of typical 3).
3. System logs warning about performance degradation.
4. System continues to completion.
   - **1a. Extraction is still running when next job is scheduled:**
     1. System queues next job and runs it after first completes.
     2. Or administrator manually adjusts schedule spacing.

**9a. Administrator wants to temporarily disable a job:**
1. Administrator selects extraction job and chooses "Disable".
2. Job is marked as disabled.
3. Scheduler skips this job in future runs.
4. Administrator can re-enable later.

---

### Special Requirements

- **Reliability:** Scheduled jobs must run reliably; system should have redundancy/failover.
- **Alerting:** Failures must trigger immediate notifications to appropriate team members.
- **Monitoring:** Dashboard must show real-time status, historical metrics, and health indicators.
- **Flexibility:** Schedule must support various frequencies (daily, weekly, multiple times per day).
- **Fault Tolerance:** Failed jobs should not block subsequent jobs; each should be independent.
- **Performance:** Extraction and scheduling overhead should not significantly impact system performance.

---

### Technology and Data Variations List

- **1a. Scheduling mechanisms:**
  - Cron jobs (Linux/Unix).
  - Windows Task Scheduler.
  - Application-level scheduler (Celery, APScheduler, Airflow).
  - Cloud-native scheduling (AWS Lambda, Azure Functions).
- **4a. Extraction triggering:**
  - Scheduled time-based.
  - Event-driven (e.g., market open/close).
  - Manual on-demand.
  - API-triggered (external systems request data).

---

### Frequency of Occurrence

- Configuration: Infrequent (monthly/quarterly).
- Monitoring: Continuous (daily checks by team).
- Execution: Multiple times daily for active extractions.

---

---

## Use Case UC7: Validate and Handle Data Quality Issues

**Scope:** Data Collection Subsystem

**Level:** User Goal

**Primary Actor:** Automated Validation System / Data Collection Team

**Stakeholders and Interests:**

- **Data Collection Team:** Wants to identify data quality issues before they reach Data Warehouse Team.
- **Data Warehouse Team:** Wants clean, validated data to avoid transformation issues.
- **ML Team:** Wants high-quality data to train accurate models.

**Preconditions:**

- Validation rules defined for each data type (stock prices, indices, commodities, bonds).
- Staging tables contain extracted data.
- Validation system operational.

**Success Guarantee (Postconditions):**

- Data validated against defined rules.
- Valid records flagged as "ready for transformation".
- Invalid records logged with specific error details.
- Quality metrics recorded and available in dashboard.
- Data Warehouse Team can confidently proceed with transformation.

---

### Main Success Scenario

1. After extraction completes, validation process automatically begins.
2. System defines validation rules for each data type:
   - **Stock prices:** Price > 0, Volume >= 0, Open/High/Low/Close logically related, timestamp valid.
   - **Indices:** Value > 0, timestamp valid.
   - **Commodities:** Price > 0, timestamp valid.
   - **Bonds:** Yield value within range, timestamp valid.
3. For each extracted record:
   - System checks if all required fields present (no nulls).
   - System validates field data types (price is numeric, date is valid date).
   - System checks value ranges (prices and volumes positive).
   - System validates timestamp format and logical ordering.
   - System checks for duplicates (same symbol, date, timestamp).
4. Valid records are marked "validated" in staging table.
5. Invalid records are marked "rejected" with error reason.
6. System generates validation report:
   - Total records processed: 5,432.
   - Valid records: 5,410 (99.6%).
   - Rejected records: 22 (0.4%).
   - Rejection reasons:
     - Negative stock price: 8 records.
     - Invalid timestamp: 10 records.
     - Duplicate record: 4 records.
7. Report is available in monitoring dashboard.
8. Data Warehouse Team reviews report and confirms data quality acceptable.
9. Team proceeds with transformation of validated records.

---

### Extensions

**3a. Validation rules need to be updated:**
1. Data Collection Team identifies new validation requirement (e.g., price doesn't exceed threshold).
2. System Administrator updates validation rules configuration.
3. Next validation run applies updated rules.

**5a. Large number of records fail validation:**
1. System detects > 5% rejection rate.
2. System raises alert to Data Collection Team.
3. Team investigates root cause:
   - **1a. API changed response format:**
     1. Team updates data parsing logic.
     2. Team re-extracts data.
   - **1b. Data quality degradation from API provider:**
     1. Team contacts API provider.
     2. Team may switch to alternative provider.
   - **1c. Validation rules are too strict:**
     1. Team reviews and adjusts rules.

**6a. Specific symbol has consistently failed validation:**
1. System flags symbol in report as problematic.
2. Data Collection Team reviews historical validation results for that symbol.
3. Team determines if issue is data source quality or validation rule.
4. Team may exclude symbol from extraction or update rule.

**7a. Data Warehouse Team finds issue with validated data:**
1. During transformation, team discovers validated data has quality issue (e.g., logical inconsistency).
2. Team reports issue back to Data Collection Team.
3. Team updates validation rules to catch this issue in future.
4. Team may need to correct existing data in staging tables.

---

### Special Requirements

- **Accuracy:** Validation rules must be precise and aligned with Data Warehouse Team requirements.
- **Completeness:** All known data quality issues should be caught by validation rules.
- **Performance:** Validation should not create bottleneck; must handle large datasets efficiently.
- **Auditability:** All validation decisions must be logged and auditable.
- **Configurability:** Validation rules should be adjustable without code changes.
- **Feedback:** Clear error messages that help team understand and fix issues.

---

### Technology and Data Variations List

- **2a. Validation rule types:**
  - Range checks (value between min/max).
  - Format validation (date format, email format).
  - Null checks (required fields not empty).
  - Type validation (string, numeric, date).
  - Referential integrity (symbol must exist in reference table).
  - Statistical anomaly detection (price spike detection).
- **4a. Validation frameworks:**
  - Python: Great Expectations, Pandera.
  - SQL: Check constraints, triggers, stored procedures.
  - Custom validation code in ETL tool.

---

### Frequency of Occurrence

- Every extraction (daily or multiple times daily).
- On-demand when new validation rules added or data issues discovered.

---

---

## Use Case Diagram

```mermaid
graph TB
    subgraph DataCollection["Data Collection Subsystem"]
        UC1["UC1: Extract Stock Price Data"]
        UC2["UC2: Extract Index Data"]
        UC3["UC3: Extract Commodity Data"]
        UC4["UC4: Extract Bond Data"]
        UC5["UC5: Configure Data Sources"]
        UC6["UC6: Schedule & Monitor Extraction"]
        UC7["UC7: Validate Data Quality"]
    end
    
    Scheduler["Scheduler/Cron"]
    Admin["System Administrator"]
    DataWH["Data Warehouse Team"]
    APIs["External APIs<br/>Yahoo Finance<br/>Alpha Vantage<br/>FRED<br/>Commodity APIs"]
    StagingDB["Staging Database<br/>AAPL, AMD, AMZN<br/>Index Tables<br/>Commodity Tables<br/>Bond Tables"]
    Monitor["Monitoring Dashboard"]
    
    Scheduler -->|triggers| UC1
    Scheduler -->|triggers| UC2
    Scheduler -->|triggers| UC3
    Scheduler -->|triggers| UC4
    
    Admin -->|configures| UC5
    UC5 -->|enables| UC1
    UC5 -->|enables| UC2
    UC5 -->|enables| UC3
    UC5 -->|enables| UC4
    
    Admin -->|configures schedule| UC6
    UC6 -->|manages| UC1
    UC6 -->|manages| UC2
    UC6 -->|manages| UC3
    UC6 -->|manages| UC4
    
    UC1 -->|fetches data| APIs
    UC2 -->|fetches data| APIs
    UC3 -->|fetches data| APIs
    UC4 -->|fetches data| APIs
    
    UC1 -->|loads into| StagingDB
    UC2 -->|loads into| StagingDB
    UC3 -->|loads into| StagingDB
    UC4 -->|loads into| StagingDB
    
    StagingDB -->|validates| UC7
    UC7 -->|marks valid/invalid| StagingDB
    
    UC1 -->|reports metrics| Monitor
    UC2 -->|reports metrics| Monitor
    UC3 -->|reports metrics| Monitor
    UC4 -->|reports metrics| Monitor
    UC6 -->|reports status| Monitor
    UC7 -->|reports quality| Monitor
    
    Monitor -->|reviewed by| Admin
    
    StagingDB -->|provides data| DataWH
    DataWH -->|provides specs| UC5
```

---

## Use Case Summary Table

| Use Case | Primary Actor | Trigger | Key Outcome |
|----------|---------------|---------|-------------|
| UC1 | Scheduler | Scheduled time / Manual trigger | Stock price data loaded to staging |
| UC2 | Scheduler | Scheduled time / Manual trigger | Index data loaded to staging |
| UC3 | Scheduler | Scheduled time / Manual trigger | Commodity data loaded to staging |
| UC4 | Scheduler | Scheduled time / Manual trigger | Bond data loaded to staging |
| UC5 | Administrator | Manual configuration request | Data source settings saved & validated |
| UC6 | Administrator | Configuration request / Manual trigger | Extraction jobs scheduled & executed |
| UC7 | Automated System | Extraction completion | Data quality validated & reported |

---

## Data Collection Team Responsibilities Matrix

| Activity | Owner | Input | Output | Tools/Technology |
|----------|-------|-------|--------|------------------|
| Data Source Configuration | Admin | API details, credentials | Validated data source config | Web UI, secure storage |
| Extraction Logic | Developers | API specifications | Working extraction code | Python, Bash, API libraries |
| Scheduling | Admin | Frequency requirements | Scheduled jobs | Cron/Scheduler |
| Extraction Execution | Automated System | Scheduled trigger | Data in staging tables | Scheduler, API clients, DB driver |
| Data Validation | Automated System | Validation rules | Quality metrics, flagged records | Validation rules, SQL checks |
| Monitoring & Alerts | Admin/Team | System status | Dashboard, notifications | Monitoring tool, alerting service |
| Troubleshooting | Dev Team | Error logs | Root cause analysis, fixes | Logs, API documentation |
| Handoff to DW Team | Admin | Validated data | Staging tables ready | Documentation, data catalog |

## References

This document was initially generated using GitHub Copilot based on a use case template, the project description, and previous team projects and context (16, 01, 2026).
