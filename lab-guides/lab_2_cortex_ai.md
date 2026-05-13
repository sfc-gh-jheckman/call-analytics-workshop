# Lab 2: Cortex AI — Compliance Intelligence & Business Reporting

---

## Objective

Build five Gold-layer Dynamic Tables powered by Cortex AI (sentiment, compliance, scoring, summarization, insights), then create a Cortex Search service for semantic transcript search.

## Prerequisites

- Lab 1 completed (Silver `CLEANED_TRANSCRIPTS` populated)
- `POC_NLP_WH` warehouse available

---

## Step 1: Sentiment Analysis

Scores every transcript using `CORTEX.SENTIMENT()`. Labels: POSITIVE (>= 0.3), NEGATIVE (<= -0.3), NEUTRAL.

```sql
USE DATABASE POC_NLP;
USE SCHEMA GOLD;

CREATE OR REPLACE DYNAMIC TABLE GOLD.TRANSCRIPT_SENTIMENT
    TARGET_LAG = '1 hour'
    WAREHOUSE = POC_NLP_WH
    INITIALIZE = ON_CREATE
AS
SELECT
    CALL_ID,
    SOURCE_FILE,
    CALL_DATE,
    CALL_DURATION_SEC,
    SNOWFLAKE.CORTEX.SENTIMENT(TRANSCRIPT_CLEANED)    AS SENTIMENT_SCORE,
    CASE
        WHEN SNOWFLAKE.CORTEX.SENTIMENT(TRANSCRIPT_CLEANED) >= 0.3  THEN 'POSITIVE'
        WHEN SNOWFLAKE.CORTEX.SENTIMENT(TRANSCRIPT_CLEANED) <= -0.3 THEN 'NEGATIVE'
        ELSE 'NEUTRAL'
    END                                                AS SENTIMENT_LABEL
FROM POC_NLP.SILVER.CLEANED_TRANSCRIPTS;
```

---

## Step 2: Compliance Tagging

Uses `CORTEX.COMPLETE('mistral-large2', ...)` with a structured prompt to evaluate each call against 7 compliance checks (greeting, recording disclosure, license, HIPAA, needs assessment, no-guarantee, closing). Returns a 0-100 compliance score.

```sql
CREATE OR REPLACE DYNAMIC TABLE GOLD.COMPLIANCE_TAGS
    TARGET_LAG = '1 hour'
    WAREHOUSE = POC_NLP_WH
    INITIALIZE = ON_CREATE
AS
SELECT
    CALL_ID,
    SOURCE_FILE,
    CALL_DATE,
    CALL_DURATION_SEC,
    TRY_PARSE_JSON(
        SNOWFLAKE.CORTEX.COMPLETE(
            'mistral-large2',
            CONCAT(
                'You are a compliance auditor for an insurance call center. ',
                'Evaluate this call transcript against the compliance checklist. ',
                'Return ONLY valid JSON (no markdown, no code fences):\n',
                '{"proper_greeting": true/false, ',
                '"recording_disclosure": true/false, ',
                '"license_disclosure": true/false, ',
                '"hipaa_disclosure": true/false, ',
                '"needs_assessment": true/false, ',
                '"no_guarantee_violation": true/false, ',
                '"proper_closing": true/false, ',
                '"compliance_score": <0-100>, ',
                '"violations": ["list of specific violations found"], ',
                '"compliance_summary": "<one sentence summary>"}\n\n',
                'Transcript:\n', LEFT(TRANSCRIPT_CLEANED, 12000)
            )
        )
    ) AS COMPLIANCE_RESULT,
    COMPLIANCE_RESULT:proper_greeting::BOOLEAN          AS PROPER_GREETING,
    COMPLIANCE_RESULT:recording_disclosure::BOOLEAN     AS RECORDING_DISCLOSURE,
    COMPLIANCE_RESULT:license_disclosure::BOOLEAN       AS LICENSE_DISCLOSURE,
    COMPLIANCE_RESULT:hipaa_disclosure::BOOLEAN         AS HIPAA_DISCLOSURE,
    COMPLIANCE_RESULT:needs_assessment::BOOLEAN         AS NEEDS_ASSESSMENT,
    COMPLIANCE_RESULT:no_guarantee_violation::BOOLEAN   AS NO_GUARANTEE_VIOLATION,
    COMPLIANCE_RESULT:proper_closing::BOOLEAN           AS PROPER_CLOSING,
    COMPLIANCE_RESULT:compliance_score::INTEGER         AS COMPLIANCE_SCORE,
    COMPLIANCE_RESULT:violations::VARCHAR               AS VIOLATIONS,
    COMPLIANCE_RESULT:compliance_summary::VARCHAR       AS COMPLIANCE_SUMMARY
FROM POC_NLP.SILVER.CLEANED_TRANSCRIPTS;
```

---

## Step 3: Agent Scoring

Scores each call 1-10 across 6 criteria: greeting, product knowledge, objection handling, disclosure compliance, closing, empathy.

```sql
CREATE OR REPLACE DYNAMIC TABLE GOLD.AGENT_SCORES
    TARGET_LAG = '1 hour'
    WAREHOUSE = POC_NLP_WH
    INITIALIZE = ON_CREATE
AS
SELECT
    CALL_ID,
    SOURCE_FILE,
    CALL_DATE,
    CALL_DURATION_SEC,
    TRY_PARSE_JSON(
        SNOWFLAKE.CORTEX.COMPLETE(
            'mistral-large2',
            CONCAT(
                'You are a QA manager scoring insurance call center agents. ',
                'Score this call on a 1-10 scale for each criterion. ',
                'Return ONLY valid JSON (no markdown, no code fences):\n',
                '{"greeting_score": <1-10>, ',
                '"product_knowledge_score": <1-10>, ',
                '"objection_handling_score": <1-10>, ',
                '"disclosure_compliance_score": <1-10>, ',
                '"closing_score": <1-10>, ',
                '"empathy_score": <1-10>, ',
                '"overall_score": <1-10>, ',
                '"strengths": ["top 2 strengths"], ',
                '"improvements": ["top 2 areas for improvement"], ',
                '"score_rationale": "<one sentence explaining the overall score>"}\n\n',
                'Transcript:\n', LEFT(TRANSCRIPT_CLEANED, 12000)
            )
        )
    ) AS SCORE_RESULT,
    SCORE_RESULT:greeting_score::FLOAT                  AS GREETING_SCORE,
    SCORE_RESULT:product_knowledge_score::FLOAT         AS PRODUCT_KNOWLEDGE_SCORE,
    SCORE_RESULT:objection_handling_score::FLOAT        AS OBJECTION_HANDLING_SCORE,
    SCORE_RESULT:disclosure_compliance_score::FLOAT     AS DISCLOSURE_COMPLIANCE_SCORE,
    SCORE_RESULT:closing_score::FLOAT                   AS CLOSING_SCORE,
    SCORE_RESULT:empathy_score::FLOAT                   AS EMPATHY_SCORE,
    SCORE_RESULT:overall_score::FLOAT                   AS OVERALL_SCORE,
    SCORE_RESULT:strengths::VARCHAR                     AS STRENGTHS,
    SCORE_RESULT:improvements::VARCHAR                  AS IMPROVEMENTS,
    SCORE_RESULT:score_rationale::VARCHAR               AS SCORE_RATIONALE
FROM POC_NLP.SILVER.CLEANED_TRANSCRIPTS;
```

---

## Step 4: Call Summarization

Generates 3-5 sentence summaries per call.

```sql
CREATE OR REPLACE DYNAMIC TABLE GOLD.TRANSCRIPT_SUMMARIES
    TARGET_LAG = '1 hour'
    WAREHOUSE = POC_NLP_WH
    INITIALIZE = ON_CREATE
AS
SELECT
    CALL_ID,
    SOURCE_FILE,
    CALL_DATE,
    CALL_DURATION_SEC,
    SNOWFLAKE.CORTEX.COMPLETE(
        'mistral-large2',
        CONCAT(
            'Summarize this insurance call transcript in 3-5 sentences. ',
            'Include: reason for call, key topics discussed, outcome, and any follow-up actions.\n\n',
            'Transcript:\n', LEFT(TRANSCRIPT_CLEANED, 12000)
        )
    ) AS CALL_SUMMARY
FROM POC_NLP.SILVER.CLEANED_TRANSCRIPTS;
```

---

## Step 5: Business Insights Extraction

Extracts: primary topic, customer intent, objections, engagement level, customer emotion, resolution status, follow-up required, key phrases. Also carries through call analytics from Silver (word counts, WPM, dead air, turns).

```sql
CREATE OR REPLACE DYNAMIC TABLE GOLD.CALL_INSIGHTS
    TARGET_LAG = '1 hour'
    WAREHOUSE = POC_NLP_WH
    INITIALIZE = ON_CREATE
AS
SELECT
    CALL_ID,
    SOURCE_FILE,
    CALL_DATE,
    CALL_DURATION_SEC,
    AGENT_WORD_COUNT,
    CUSTOMER_WORD_COUNT,
    AGENT_WPM,
    CUSTOMER_WPM,
    DEAD_AIR_COUNT,
    TOTAL_TURNS,
    TRY_PARSE_JSON(
        SNOWFLAKE.CORTEX.COMPLETE(
            'mistral-large2',
            CONCAT(
                'You are a call analytics engine for an insurance company. ',
                'Extract structured insights from this call transcript. ',
                'Return ONLY valid JSON (no markdown, no code fences):\n',
                '{"primary_topic": "<main topic discussed>", ',
                '"secondary_topics": ["list of other topics"], ',
                '"customer_intent": "<NEW_POLICY|RENEWAL|CLAIM|INQUIRY|COMPLAINT|CANCELLATION>", ',
                '"objections_raised": ["list of customer objections"], ',
                '"engagement_level": "<HIGH|MEDIUM|LOW>", ',
                '"customer_emotion": "<SATISFIED|NEUTRAL|FRUSTRATED|ANGRY>", ',
                '"resolution_status": "<RESOLVED|PENDING|ESCALATED|UNRESOLVED>", ',
                '"follow_up_required": true/false, ',
                '"key_phrases": ["3-5 notable phrases from the call"]}\n\n',
                'Transcript:\n', LEFT(TRANSCRIPT_CLEANED, 12000)
            )
        )
    ) AS INSIGHT_RESULT,
    INSIGHT_RESULT:primary_topic::VARCHAR                AS PRIMARY_TOPIC,
    INSIGHT_RESULT:customer_intent::VARCHAR              AS CUSTOMER_INTENT,
    INSIGHT_RESULT:engagement_level::VARCHAR             AS ENGAGEMENT_LEVEL,
    INSIGHT_RESULT:customer_emotion::VARCHAR             AS CUSTOMER_EMOTION,
    INSIGHT_RESULT:resolution_status::VARCHAR            AS RESOLUTION_STATUS,
    INSIGHT_RESULT:follow_up_required::BOOLEAN           AS FOLLOW_UP_REQUIRED,
    INSIGHT_RESULT:objections_raised::VARCHAR            AS OBJECTIONS_RAISED,
    INSIGHT_RESULT:key_phrases::VARCHAR                  AS KEY_PHRASES
FROM POC_NLP.SILVER.CLEANED_TRANSCRIPTS;
```

---

## Step 6: Cortex Search

Creates a hybrid vector + keyword search service. **`CALL_DATE` as an attribute** enables date-range filtering — use `@gte`/`@lte` to restrict searches to recent calls before the semantic search runs. The date is extracted from the filename pattern `call_YYYY-MM-DD_...json` in the Silver DT.

```sql
CREATE OR REPLACE CORTEX SEARCH SERVICE GOLD.TRANSCRIPT_SEARCH
    ON TRANSCRIPT_CLEANED
    PRIMARY KEY (CALL_ID)
    ATTRIBUTES CALL_DATE
    WAREHOUSE = POC_NLP_WH
    TARGET_LAG = '2 hours'
    EMBEDDING_MODEL = 'snowflake-arctic-embed-l-v2.0'
AS (
    SELECT
        ct.CALL_ID,
        ct.SOURCE_FILE,
        ct.CALL_DURATION_SEC,
        ct.TOTAL_TURNS,
        ct.CALL_DATE,
        ct.TRANSCRIPT_CLEANED
    FROM POC_NLP.SILVER.CLEANED_TRANSCRIPTS ct
    WHERE ct.TRANSCRIPT_CLEANED IS NOT NULL
);
```

---

## Step 7: Test Search

Basic search (all transcripts):

```sql
SELECT PARSE_JSON(
    SNOWFLAKE.CORTEX.SEARCH_PREVIEW(
        'POC_NLP.GOLD.TRANSCRIPT_SEARCH',
        '{
            "query": "customer complained about wait time",
            "columns": ["CALL_ID", "SOURCE_FILE", "CALL_DURATION_SEC"],
            "limit": 5
        }'
    )
)['results'] AS RESULTS;
```

Filtered search (last 2 weeks only):

```sql
SELECT PARSE_JSON(
    SNOWFLAKE.CORTEX.SEARCH_PREVIEW(
        'POC_NLP.GOLD.TRANSCRIPT_SEARCH',
        '{
            "query": "customer complained about wait time",
            "columns": ["CALL_ID", "SOURCE_FILE", "CALL_DATE"],
            "filter": {"@gte": {"CALL_DATE": "2026-04-29"}},
            "limit": 5
        }'
    )
)['results'] AS RESULTS;
```

---

## Step 8: Reporting Queries

### 8a: Compliance Overview

```sql
SELECT
    COUNT(*)                                AS TOTAL_CALLS,
    ROUND(AVG(ct.COMPLIANCE_SCORE), 1)      AS AVG_COMPLIANCE_SCORE,
    COUNT_IF(ct.COMPLIANCE_SCORE >= 80)     AS COMPLIANT_CALLS,
    COUNT_IF(ct.COMPLIANCE_SCORE < 80)      AS NON_COMPLIANT_CALLS,
    ROUND(COUNT_IF(ct.COMPLIANCE_SCORE >= 80) * 100.0 / COUNT(*), 1) AS COMPLIANCE_RATE_PCT
FROM GOLD.COMPLIANCE_TAGS ct;
```

### 8b: Score Distribution

```sql
SELECT
    ROUND(AVG(a.OVERALL_SCORE), 2)              AS AVG_OVERALL_SCORE,
    ROUND(AVG(a.EMPATHY_SCORE), 2)              AS AVG_EMPATHY,
    ROUND(AVG(a.PRODUCT_KNOWLEDGE_SCORE), 2)    AS AVG_PRODUCT_KNOWLEDGE,
    ROUND(AVG(a.DISCLOSURE_COMPLIANCE_SCORE), 2) AS AVG_DISCLOSURE,
    ROUND(AVG(s.SENTIMENT_SCORE), 3)            AS AVG_CUSTOMER_SENTIMENT,
    COUNT(*)                                    AS CALLS_SCORED
FROM GOLD.AGENT_SCORES a
LEFT JOIN GOLD.TRANSCRIPT_SENTIMENT s ON a.CALL_ID = s.CALL_ID;
```

### 8c: Topic Distribution

```sql
SELECT
    ci.PRIMARY_TOPIC,
    ci.CUSTOMER_INTENT,
    COUNT(*)                            AS CALL_COUNT,
    ROUND(AVG(s.SENTIMENT_SCORE), 3)   AS AVG_SENTIMENT
FROM GOLD.CALL_INSIGHTS ci
LEFT JOIN GOLD.TRANSCRIPT_SENTIMENT s ON ci.CALL_ID = s.CALL_ID
GROUP BY 1, 2
ORDER BY CALL_COUNT DESC
LIMIT 20;
```

### 8d: Objection Analysis

```sql
SELECT
    f.VALUE::VARCHAR                AS OBJECTION,
    COUNT(*)                        AS FREQUENCY
FROM GOLD.CALL_INSIGHTS ci,
    LATERAL FLATTEN(INPUT => TRY_PARSE_JSON(ci.OBJECTIONS_RAISED)) f
GROUP BY 1
ORDER BY FREQUENCY DESC
LIMIT 15;
```

### 8e: Call Analytics

```sql
SELECT
    ROUND(AVG(ci.CALL_DURATION_SEC), 0)      AS AVG_CALL_DURATION,
    ROUND(AVG(ci.AGENT_WORD_COUNT), 0)       AS AVG_AGENT_WORDS,
    ROUND(AVG(ci.CUSTOMER_WORD_COUNT), 0)    AS AVG_CUSTOMER_WORDS,
    ROUND(AVG(ci.AGENT_WPM), 1)              AS AVG_AGENT_WPM,
    ROUND(AVG(ci.CUSTOMER_WPM), 1)           AS AVG_CUSTOMER_WPM,
    ROUND(AVG(ci.DEAD_AIR_COUNT), 1)         AS AVG_DEAD_AIR_EVENTS,
    ROUND(AVG(ci.TOTAL_TURNS), 0)            AS AVG_TURNS
FROM GOLD.CALL_INSIGHTS ci;
```

---

## Step 9: Cost Tracking

```sql
SELECT
    FUNCTION_NAME,
    MODEL_NAME,
    COUNT(*)                            AS TOTAL_CALLS,
    SUM(TOKENS)                         AS TOTAL_TOKENS,
    ROUND(SUM(TOKEN_CREDITS), 4)        AS TOTAL_CREDITS,
    ROUND(SUM(TOKEN_CREDITS) / NULLIF(COUNT(*), 0) * 100000, 2) AS CREDITS_PER_100K_CALLS
FROM SNOWFLAKE.ACCOUNT_USAGE.CORTEX_FUNCTIONS_USAGE_HISTORY
WHERE START_TIME >= DATEADD('day', -7, CURRENT_TIMESTAMP())
GROUP BY 1, 2
ORDER BY TOTAL_CREDITS DESC;
```

---

## Success Criteria

| Checkpoint | Expected Result |
|---|---|
| All 5 Gold Dynamic Tables populated | Every call has sentiment, compliance, scores, summary, insights |
| Cortex Search returns results | Natural language queries find relevant transcripts |
| Date filter works | `@gte` on `CALL_DATE` restricts search results |
| Cost tracking runs | Credits and cost-per-100k visible |
