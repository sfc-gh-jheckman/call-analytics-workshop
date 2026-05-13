# Lab 1: Transcript Ingestion & Data Pipeline Setup

---

## Source JSON Schema

Each transcript file is a single JSON document with this structure:

```
conversation[]                — turn-by-turn segments (turn, speaker, start, end, text)
speaker_text{}                — concatenated text per speaker (System, Agent, Customer)
call_analytics{}              — total_call_duration_sec, per-speaker metrics (duration, words, WPM), dead_air events
llm_prompt_text               — token-friendly concatenation of full conversation
speaker_assignment_metadata{} — method, confidence, validation_flags
```

## Prerequisites

- Snowsight worksheet open
- `POC_NLP` database already exists
- `POC_NLP_WH` warehouse available
- Sample transcript JSON files ready for upload

---

## Step 1: Create Schemas

```sql
CREATE SCHEMA IF NOT EXISTS POC_NLP.BRONZE;
CREATE SCHEMA IF NOT EXISTS POC_NLP.SILVER;
CREATE SCHEMA IF NOT EXISTS POC_NLP.GOLD;
USE DATABASE POC_NLP;
```

---

## Step 2: Create Bronze Table

Each JSON file is loaded as a single VARIANT row.

```sql
USE SCHEMA BRONZE;

CREATE OR REPLACE TABLE RAW_TRANSCRIPTS (
    RAW_DATA            VARIANT         NOT NULL,
    SOURCE_FILE         VARCHAR(512),
    LOADED_AT           TIMESTAMP_NTZ   DEFAULT CURRENT_TIMESTAMP()
);
```

---

## Step 3: Create Compliance Rules Table

```sql
CREATE OR REPLACE TABLE COMPLIANCE_RULES (
    RULE_ID             VARCHAR(32)         NOT NULL,
    RULE_NAME           VARCHAR(256)        NOT NULL,
    RULE_CATEGORY       VARCHAR(64),
    RULE_DESCRIPTION    VARCHAR(4096),
    REQUIRED_PHRASES    VARIANT,
    PROHIBITED_PHRASES  VARIANT,
    PRODUCT_LINE        VARCHAR(64),
    IS_ACTIVE           BOOLEAN             DEFAULT TRUE,
    CREATED_AT          TIMESTAMP_NTZ       DEFAULT CURRENT_TIMESTAMP()
);
```

Seed with 8 compliance rules (see SQL file for full INSERT).

---

## Step 4: Upload & Load Data

```sql
CREATE OR REPLACE STAGE BRONZE.CALL_ANALYTICS_STAGE;

CREATE OR REPLACE FILE FORMAT BRONZE.JSON_RAW
    TYPE = 'JSON'
    STRIP_OUTER_ARRAY = FALSE;

COPY INTO BRONZE.RAW_TRANSCRIPTS (RAW_DATA, SOURCE_FILE)
FROM (
    SELECT $1, METADATA$FILENAME
    FROM @BRONZE.CALL_ANALYTICS_STAGE/transcripts/
)
FILE_FORMAT = BRONZE.JSON_RAW
ON_ERROR = CONTINUE;
```

Upload files via Snowsight UI or `PUT` command before running COPY.

---

## Step 5: Create Silver Dynamic Table

Extracts structured fields from nested JSON, applies PII regex redaction to the `llm_prompt_text`, and computes call-level analytics.

```sql
CREATE OR REPLACE DYNAMIC TABLE POC_NLP.SILVER.CLEANED_TRANSCRIPTS
    TARGET_LAG = '1 hour'
    WAREHOUSE = POC_NLP_WH
    INITIALIZE = ON_CREATE
AS
SELECT
    MD5(rt.SOURCE_FILE)                                           AS CALL_ID,
    rt.SOURCE_FILE,
    TRY_TO_DATE(REGEXP_SUBSTR(rt.SOURCE_FILE, '\\d{4}-\\d{2}-\\d{2}'), 'YYYY-MM-DD') AS CALL_DATE,
    rt.RAW_DATA:speaker_text.Agent::VARCHAR                       AS AGENT_TEXT,
    rt.RAW_DATA:speaker_text.Customer::VARCHAR                    AS CUSTOMER_TEXT,
    rt.RAW_DATA:speaker_text.System::VARCHAR                      AS SYSTEM_TEXT,
    REGEXP_REPLACE(REGEXP_REPLACE(REGEXP_REPLACE(
        rt.RAW_DATA:llm_prompt_text::VARCHAR,
        '\\b\\d{3}-\\d{2}-\\d{4}\\b', '[SSN_REDACTED]'),
        '\\b\\d{3}[-.]?\\d{3}[-.]?\\d{4}\\b', '[PHONE_REDACTED]'),
        '\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Z|a-z]{2,}\\b', '[EMAIL_REDACTED]'
    )                                                             AS TRANSCRIPT_CLEANED,
    rt.RAW_DATA:call_analytics.total_call_duration_sec::FLOAT     AS CALL_DURATION_SEC,
    rt.RAW_DATA:call_analytics.Agent.total_words::INTEGER         AS AGENT_WORD_COUNT,
    rt.RAW_DATA:call_analytics.Agent.wpm::FLOAT                   AS AGENT_WPM,
    rt.RAW_DATA:call_analytics.Customer.total_words::INTEGER      AS CUSTOMER_WORD_COUNT,
    rt.RAW_DATA:call_analytics.Customer.wpm::FLOAT                AS CUSTOMER_WPM,
    ARRAY_SIZE(rt.RAW_DATA:call_analytics.technical_issues.dead_air) AS DEAD_AIR_COUNT,
    ARRAY_SIZE(rt.RAW_DATA:conversation)                          AS TOTAL_TURNS,
    LENGTH(rt.RAW_DATA:llm_prompt_text::VARCHAR)                  AS TRANSCRIPT_CHAR_COUNT,
    ROUND(LENGTH(rt.RAW_DATA:llm_prompt_text::VARCHAR) / 4.0, 0) AS ESTIMATED_TOKENS,
    rt.RAW_DATA:speaker_assignment_metadata.confidence::VARCHAR   AS SPEAKER_ASSIGNMENT_CONFIDENCE,
    rt.LOADED_AT
FROM POC_NLP.BRONZE.RAW_TRANSCRIPTS rt
QUALIFY ROW_NUMBER() OVER (PARTITION BY rt.SOURCE_FILE ORDER BY rt.LOADED_AT DESC) = 1;
```

**Key points:**
- `CALL_ID` = MD5 hash of the source filename (unique per file)
- `CALL_DATE` = extracted from the filename pattern `call_YYYY-MM-DD_...json` using `REGEXP_SUBSTR` + `TRY_TO_DATE`
- `TRANSCRIPT_CLEANED` = PII-redacted version of `llm_prompt_text`
- Call analytics (duration, WPM, dead air, turns) extracted from the JSON
- `QUALIFY ROW_NUMBER()` deduplicates by keeping the latest load per file

---

## Step 6: Validate

```sql
SELECT 'Raw' AS layer, COUNT(*) AS "ROWS", COUNT(DISTINCT SOURCE_FILE) AS files FROM BRONZE.RAW_TRANSCRIPTS
UNION ALL
SELECT 'Silver', COUNT(*), COUNT(DISTINCT CALL_ID) FROM SILVER.CLEANED_TRANSCRIPTS; 
```

---

## Success Criteria

| Checkpoint | Expected Result |
|---|---|
| Bronze `RAW_TRANSCRIPTS` populated | Row count = number of uploaded JSON files |
| Silver `CLEANED_TRANSCRIPTS` auto-populated | Row count = unique files |
| PII redaction working | `[SSN_REDACTED]`, `[PHONE_REDACTED]`, `[EMAIL_REDACTED]` tokens present |
| Call analytics extracted | `CALL_DURATION_SEC`, `AGENT_WPM`, `DEAD_AIR_COUNT` populated |
| Dynamic Table active | `SCHEDULING_STATE` = `ACTIVE` |
