# Lab 3: Cortex NLP

---

## Objective

Configure Snowflake Intelligence with both the Semantic View (for structured analytics queries) and the Cortex Search service (for unstructured transcript search), then query call data in plain English.

## Prerequisites

- Labs 1-2 completed (all Gold Dynamic Tables + Cortex Search service populated)

---

## Step 1: Create the Semantic View

```sql
USE DATABASE POC_NLP;

CREATE OR REPLACE SEMANTIC VIEW POC_NLP.GOLD.CALL_ANALYTICS_SV

TABLES (
    scores  AS POC_NLP.GOLD.AGENT_SCORES          PRIMARY KEY (CALL_ID),
    comp    AS POC_NLP.GOLD.COMPLIANCE_TAGS        PRIMARY KEY (CALL_ID),
    sent    AS POC_NLP.GOLD.TRANSCRIPT_SENTIMENT   PRIMARY KEY (CALL_ID),
    insight AS POC_NLP.GOLD.CALL_INSIGHTS          PRIMARY KEY (CALL_ID),
    summ    AS POC_NLP.GOLD.TRANSCRIPT_SUMMARIES   PRIMARY KEY (CALL_ID),
    ct      AS POC_NLP.SILVER.CLEANED_TRANSCRIPTS  PRIMARY KEY (CALL_ID)
)

RELATIONSHIPS (
    comp_to_ct    AS comp    (CALL_ID) REFERENCES ct,
    scores_to_ct  AS scores  (CALL_ID) REFERENCES ct,
    sent_to_ct    AS sent    (CALL_ID) REFERENCES ct,
    insight_to_ct AS insight (CALL_ID) REFERENCES ct,
    summ_to_ct    AS summ    (CALL_ID) REFERENCES ct
)

DIMENSIONS (
    ct.call_date               AS ct.CALL_DATE               COMMENT = 'Date of the call, extracted from the source filename (YYYY-MM-DD)',
    comp.proper_greeting       AS comp.PROPER_GREETING       COMMENT = 'Did the agent give a proper greeting: TRUE or FALSE',
    comp.recording_disclosure  AS comp.RECORDING_DISCLOSURE  COMMENT = 'Did the agent disclose call recording: TRUE or FALSE',
    comp.hipaa_disclosure      AS comp.HIPAA_DISCLOSURE      COMMENT = 'Did the agent provide HIPAA disclosure: TRUE or FALSE',
    insight.primary_topic      AS insight.PRIMARY_TOPIC      COMMENT = 'Main topic discussed on the call',
    insight.customer_intent    AS insight.CUSTOMER_INTENT    COMMENT = 'Customer intent: NEW_POLICY, RENEWAL, CLAIM, INQUIRY, COMPLAINT, CANCELLATION',
    insight.engagement_level   AS insight.ENGAGEMENT_LEVEL   COMMENT = 'Customer engagement level: HIGH, MEDIUM, LOW',
    insight.customer_emotion   AS insight.CUSTOMER_EMOTION   COMMENT = 'Customer emotional state: SATISFIED, NEUTRAL, FRUSTRATED, ANGRY',
    insight.resolution_status  AS insight.RESOLUTION_STATUS  COMMENT = 'Call resolution: RESOLVED, PENDING, ESCALATED, UNRESOLVED',
    sent.sentiment_label       AS sent.SENTIMENT_LABEL       COMMENT = 'Overall call sentiment: POSITIVE, NEUTRAL, NEGATIVE',
    ct.speaker_assignment_confidence AS ct.SPEAKER_ASSIGNMENT_CONFIDENCE COMMENT = 'Speaker diarization confidence: high, medium, low'
)

METRICS (
    comp.total_calls                AS COUNT(*)                                    COMMENT = 'Total number of calls analyzed',
    comp.avg_compliance_score       AS AVG(comp.COMPLIANCE_SCORE)                  COMMENT = 'Average compliance score (0-100)',
    comp.compliance_rate            AS AVG(CASE WHEN comp.COMPLIANCE_SCORE >= 80 THEN 1.0 ELSE 0.0 END) COMMENT = 'Percentage of calls scoring 80+ on compliance',
    comp.proper_greeting_rate       AS AVG(CASE WHEN comp.PROPER_GREETING THEN 1.0 ELSE 0.0 END) COMMENT = 'Rate of calls with proper greeting',
    comp.recording_disclosure_rate  AS AVG(CASE WHEN comp.RECORDING_DISCLOSURE THEN 1.0 ELSE 0.0 END) COMMENT = 'Rate of calls with recording disclosure',
    scores.avg_agent_score          AS AVG(scores.OVERALL_SCORE)                   COMMENT = 'Average overall agent score (1-10)',
    scores.avg_empathy              AS AVG(scores.EMPATHY_SCORE)                   COMMENT = 'Average empathy score (1-10)',
    scores.avg_product_knowledge    AS AVG(scores.PRODUCT_KNOWLEDGE_SCORE)         COMMENT = 'Average product knowledge score (1-10)',
    sent.avg_sentiment              AS AVG(sent.SENTIMENT_SCORE)                   COMMENT = 'Average sentiment score (-1 to 1)',
    sent.positive_call_rate         AS AVG(CASE WHEN sent.SENTIMENT_LABEL = 'POSITIVE' THEN 1.0 ELSE 0.0 END) COMMENT = 'Percentage of calls with positive sentiment',
    ct.avg_call_duration            AS AVG(ct.CALL_DURATION_SEC)                   COMMENT = 'Average call duration in seconds',
    ct.avg_agent_wpm                AS AVG(ct.AGENT_WPM)                           COMMENT = 'Average agent words per minute',
    ct.avg_customer_wpm             AS AVG(ct.CUSTOMER_WPM)                        COMMENT = 'Average customer words per minute',
    ct.avg_dead_air                 AS AVG(ct.DEAD_AIR_COUNT)                      COMMENT = 'Average dead air events per call',
    ct.avg_turns                    AS AVG(ct.TOTAL_TURNS)                         COMMENT = 'Average conversation turns per call',
    insight.follow_up_rate          AS AVG(CASE WHEN insight.FOLLOW_UP_REQUIRED THEN 1.0 ELSE 0.0 END) COMMENT = 'Rate of calls requiring follow-up'
);
```

---

## Step 2: Configure Snowflake Intelligence

1. Navigate to **AI & ML > Snowflake Intelligence**
2. Create a new Snowflake Intelligence instance
3. Add the **Semantic View**: `POC_NLP.GOLD.CALL_ANALYTICS_SV`
4. Add the **Cortex Search service**: `POC_NLP.GOLD.TRANSCRIPT_SEARCH`

This gives the Intelligence agent two tools:
- **Analyst** — answers structured questions (aggregations, counts, averages, trends) by generating SQL against the Semantic View
- **Search** — answers unstructured questions (find specific calls, locate transcript content) by querying Cortex Search

---

## Step 3: Try Structured Analytics Questions (Analyst)

These generate SQL against the Semantic View:

| # | Question |
|---|---|
| 1 | What percentage of calls had proper recording disclosure? |
| 2 | What is the average compliance score? |
| 3 | How many calls had negative sentiment and were unresolved? |
| 4 | What are the most common customer intents? |
| 5 | What is the average agent words per minute? |
| 6 | Which calls have the most dead air events? |
| 7 | Show me the distribution of customer emotions |
| 8 | What is the average empathy score? |
| 9 | Which calls need empathy coaching? (empathy < 5) |
| 10 | What is the follow-up rate by customer intent? |

---

## Step 4: Try Unstructured Search Questions (Search)

These search the transcript corpus via Cortex Search:

| # | Question |
|---|---|
| 1 | Find calls where customers complained about long wait times |
| 2 | Show me calls where the agent failed to disclose recording |
| 3 | Find transcripts where customers compared rates with competitors |
| 4 | Which calls mention Medicare enrollment deadline confusion? |
| 5 | Find calls where the customer was frustrated with the claim process |
| 6 | Show me calls where an agent guaranteed a specific rate |
| 7 | Find transcripts where customers asked about bundling discounts |
| 8 | Which calls are missing HIPAA disclosure? |
| 9 | Find calls where customers threatened to cancel |
| 10 | Show me calls where the agent did not assess customer needs |

---

## Part C: Agent Evaluation

Use the Cortex Agent Evaluations framework to systematically test how well the Intelligence agent answers questions against known ground truth.

### Step 5: Create the Evaluation Dataset

Create a table with input queries and expected ground truth answers:

```sql
CREATE OR REPLACE TABLE POC_NLP.GOLD.AGENT_EVAL_DATA (
    INPUT_QUERY VARCHAR,
    GROUND_TRUTH VARIANT
);

INSERT INTO POC_NLP.GOLD.AGENT_EVAL_DATA
SELECT column1, PARSE_JSON(column2) FROM VALUES
    ('What is the average compliance score?',
     '{"ground_truth_output": "The average compliance score across all calls is approximately 65 out of 100."}'),
    ('What percentage of calls had proper recording disclosure?',
     '{"ground_truth_output": "The recording disclosure rate should be reported as a percentage of total calls where recording_disclosure is TRUE."}'),
    ('How many calls had negative sentiment?',
     '{"ground_truth_output": "The count of calls where sentiment_label is NEGATIVE."}'),
    ('What is the average empathy score?',
     '{"ground_truth_output": "The average empathy score across all calls on a 1-10 scale."}'),
    ('What are the most common customer intents?',
     '{"ground_truth_output": "A breakdown of customer_intent values (NEW_POLICY, RENEWAL, CLAIM, INQUIRY, COMPLAINT, CANCELLATION) with counts, ordered by frequency."}'),
    ('Find calls where customers complained about wait times',
     '{"ground_truth_output": "Transcript excerpts from calls where customers express frustration about being on hold or waiting."}'),
    ('Show me calls where the agent guaranteed a rate',
     '{"ground_truth_output": "Calls where the agent used guarantee language such as I can guarantee or promise you a specific rate."}'),
    ('What is the average call duration?',
     '{"ground_truth_output": "The average call_duration_sec across all calls, reported in seconds."}'),
    ('Which calls have the most dead air events?',
     '{"ground_truth_output": "A list of calls ordered by dead_air_count descending, showing the calls with the highest number of dead air gaps."}'),
    ('What is the follow-up rate by customer intent?',
     '{"ground_truth_output": "The percentage of calls requiring follow-up grouped by customer_intent category."}');
```

### Step 6: Create the Evaluation Configuration

Create the YAML configuration for the evaluation run and upload it to a stage:

```sql
CREATE OR REPLACE STAGE POC_NLP.GOLD.EVAL_CONFIG
    FILE_FORMAT = (TYPE = 'CSV' FIELD_DELIMITER = NONE RECORD_DELIMITER = '\n'
                   SKIP_HEADER = 0 FIELD_OPTIONALLY_ENCLOSED_BY = NONE
                   ESCAPE_UNENCLOSED_FIELD = NONE);
```

Upload this YAML as `agent_eval_config.yaml`:

```yaml
dataset:
  dataset_type: "CORTEX AGENT"
  table_name: "POC_NLP.GOLD.AGENT_EVAL_DATA"
  dataset_name: "CALL_ANALYTICS_EVAL_DATASET"
  column_mapping:
    query_text: "INPUT_QUERY"
    ground_truth: "GROUND_TRUTH"

evaluation:
  agent_params:
    agent_name: "<YOUR_AGENT_NAME>"
    agent_type: "CORTEX AGENT"
  run_params:
    label: "Call Analytics Workshop Evaluation"
  source_metadata:
    type: "dataset"
    dataset_name: "CALL_ANALYTICS_EVAL_DATASET"

metrics:
  - "answer_correctness"
  - "logical_consistency"
  - name: "compliance_relevance"
    score_ranges:
      min_score: [1, 3]
      median_score: [4, 6]
      max_score: [7, 10]
    prompt: |
      Evaluate how well the agent's response addresses the compliance and call analytics domain.
      Rate from 1-10 where:
      1 = Response is completely irrelevant to call analytics
      4 = Response partially addresses the question but misses key details
      7 = Response is accurate and relevant
      10 = Response is comprehensive, accurate, and actionable

      Compare the {{output}} with the {{ground_truth}}.

      Consider:
      - Does the response use the correct metrics and dimensions?
      - Are numeric values reasonable for a call center context?
      - Does the response cite specific data rather than generalities?
```

### Step 7: Run the Evaluation

```sql
CALL EXECUTE_AI_EVALUATION(
    'START',
    OBJECT_CONSTRUCT('run_name', 'workshop-eval-1'),
    '@POC_NLP.GOLD.EVAL_CONFIG/agent_eval_config.yaml'
);
```

Check status:

```sql
CALL EXECUTE_AI_EVALUATION(
    'STATUS',
    OBJECT_CONSTRUCT('run_name', 'workshop-eval-1'),
    '@POC_NLP.GOLD.EVAL_CONFIG/agent_eval_config.yaml'
);
```

### Step 8: Inspect Results

```sql
SELECT * FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA(
    'POC_NLP',
    'GOLD',
    '<YOUR_AGENT_NAME>',
    'CORTEX AGENT',
    'workshop-eval-1')
);
```

---

## Success Criteria

| Checkpoint | Expected Result |
|---|---|
| Semantic View created | `GOLD.CALL_ANALYTICS_SV` exists |
| Snowflake Intelligence configured | Both Semantic View and Cortex Search attached |
| Analyst questions return data | Structured queries generate SQL and return aggregations |
| Search questions find transcripts | Unstructured queries return relevant call transcripts |
| Combined experience works | Can ask both "what is the average compliance score?" and "find calls where agents guaranteed rates" in the same session |
| Evaluation dataset created | `GOLD.AGENT_EVAL_DATA` has 10 test cases |
| Evaluation completes | `answer_correctness` and `logical_consistency` scores returned |
| Custom metric scores | `compliance_relevance` scores in 1-10 range |
