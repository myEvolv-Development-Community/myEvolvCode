### What You Want to Do:
The built-in view `test_details_answers_expanded_view` can be slow
and does not identify the most recent assessment for each client.

I wanted to create a reusable, efficient data source for building
virtual views that would allow staff to filter assessments by date,
program, facility, or most recent assessment.

The goal was to retain historical assessment data while providing
the flexibility to report on current assessments without requiring
separate queries.

I also wanted to accommodate newly configured assessments without
having to modify the underlying SQL each time a new assessment
is introduced.

### View Definition
```sql
/*
===============================================================================
    myEvolv - Universal Assessment Data Extraction
===============================================================================

    PURPOSE
    -------
    Provides a reusable data source for historical and current assessment
    reporting across programs and facilities.

    Designed to reduce the need for assessment-specific extraction queries
    and accommodate newly configured assessments without requiring SQL changes,
    provided they meet the inclusion criteria and use supported question types.

    DESIGN
    ------
    - Dynamically includes events categorized as Test/Assessments for People.
    - Maintains explicit exclusions for assessments outside the reporting scope.
    - Includes electronically signed, non-deleted events.
    - Retains historical assessment responses.
    - Identifies the most recent assessment per client and event definition.
    - Standardizes supported question and response types.
    - Preserves individual checked multiselect responses.
    - Calculates client age as of the assessment date.
    - Retains the program and facility associated with the assessment event.
    - Preserves question configuration status and effective dates.

    REPORTING CONSIDERATIONS
    ------------------------
    - Data is returned at the question/response level.
    - Multiselect questions may produce multiple rows per question.
    - Unanswered multiselect questions are excluded.
    - Most recent status is determined across all programs, facilities,
      enrollments, and reporting date ranges.
    - Most recent status does not indicate clinical validity or expiration.
    - Inactive or expired questions are retained for historical reporting.
    - Unsupported question types require further validation.
    - Assessments containing multiple linked tests require further validation.
    - Events without matching program or facility records are excluded.

    PERFORMANCE
    -----------
    Designed for myEvolv virtual view execution constraints.

    Observed initial myEvolv validation time: 168 ms (December 2, 2026).
    Initial validation does not represent full dataset retrieval.

    DEPLOYMENT
    ----------
    Date filtering and sorting are handled by myEvolv.
    Enable the optional testing statements only when developing in SSMS.

===============================================================================
*/

-- Optional SSMS performance diagnostics
--SET STATISTICS IO ON;
--SET STATISTICS TIME ON;


SELECT
    client.agency_id_no
    ,assessment.*

    -- Calculate age as of the assessment date, accounting for whether
    -- the client's birthday has occurred.
    -- For February 29 birthdays, February 28 is treated as the
    -- anniversary in non-leap years.

    ,CASE
        WHEN DATEADD(
            YEAR
            ,DATEDIFF(YEAR, client.dob, assessment.actual_date)
            ,client.dob
        ) > assessment.actual_date
            THEN DATEDIFF(YEAR, client.dob, assessment.actual_date) - 1
        ELSE DATEDIFF(YEAR, client.dob, assessment.actual_date)
    END AS age_at_test

    -- Question identification and display order

    ,question_setup.test_setup_details_caption AS question_caption
    ,question_setup.output_code AS question_code
    ,question_setup.test_setup_details_order

    -- Question configuration and effective dating.
    -- Retained to support historical reporting when assessment
    -- questions are revised, retired, or replaced.
    -- Do not exclude inactive or expired questions, as they
    -- may contain valid historical assessment responses.

    ,question_setup.is_active
    ,question_setup.from_date
    ,question_setup.to_date

    -- Native response values

    ,response.numeric_value
    ,response.picklist_value

    -- Optional standalone narrative and remarks fields.
    -- Excluded from the base extraction to reduce data retrieval.
    -- Narrative responses remain available through answer_value.

    --,response.remarks
    --,response.narrative

    ,question.test_header_id

    --,question.test_details_remarks AS question_remarks

    ,question_setup.test_setup_details_id

    -- Configured answer caption and scoring value

    ,answer_setup.test_setup_answers_caption AS answer_caption
    ,answer_setup.test_setup_answers_value AS answer_score

    -- Standardize supported response types into a single text column.
    -- Preserve numeric and date values separately for reporting.
    -- Missing or unsupported responses default to 'no response'.

    ,COALESCE(
        CASE
            WHEN question_type.sc_code = 'NUMERIC_SCORE'
                THEN CONVERT(varchar(MAX), response.numeric_value)

            WHEN question_type.sc_code = 'DATE_ENTRY'
                THEN CONVERT(varchar(MAX), response.date_value, 23)

            WHEN question_type.sc_code = 'NARRATIVE'
                THEN NULLIF(LTRIM(RTRIM(response.narrative)), '')

            WHEN question_type.sc_code = 'SINGLELIST'
                THEN answer_setup.test_setup_answers_caption

            WHEN question_type.sc_code = 'PICKLIST'
                THEN response.lut_description

            WHEN question_type.sc_code = 'MULTILIST'
                THEN answer_setup.test_setup_answers_caption
        END
        ,'no response'
    ) AS answer_value

    -- Response identification and additional reporting attributes

    ,response.is_checked
    ,question.test_details_id
    ,response.test_details_answers_id
    ,answer_setup.test_setup_details_answers_id
    ,answer_setup.test_setup_answers_order
    ,answer_setup.output_code AS answer_code
    ,response.date_value
    ,response.lut_description


FROM test_details question

-- Establish the eligible assessment population and event-level attributes
-- before joining to individual questions and responses.

JOIN
    (
        SELECT
             event_log.event_log_id
            ,event_definition.event_name
            ,program.program_name
            ,facility.facility
            ,event_log.people_id
            ,event_log.event_definition_id
            ,event_log.actual_date
            ,event_log.staff_id
            ,event_log.program_enrollment_event_id

            -- Identify the most recent signed, non-deleted assessment
            -- per client and event definition without ranking the
            -- entire assessment population.
            --
            -- If no newer eligible event exists, flag the assessment
            -- as most recent.
            --
            -- event_log_id provides a deterministic tie-breaker when
            -- multiple assessments have identical actual dates.
            -- GUID order does not necessarily represent creation order.
            --
            -- Historical assessments remain available for reporting.

            ,CASE
                WHEN NOT EXISTS
                (
                    SELECT 1
                    FROM event_log newer
                    WHERE newer.people_id = event_log.people_id
                    AND newer.event_definition_id = event_log.event_definition_id
                    AND newer.is_e_signed = 1
                    AND newer.is_deleted = 0
                    AND
                    (
                        newer.actual_date > event_log.actual_date
                        OR
                        (
                            newer.actual_date = event_log.actual_date
                            AND newer.event_log_id > event_log.event_log_id
                        )
                    )
                )
                THEN 1
                ELSE 0
            END AS is_most_recent

        FROM event_log

        -- Dynamically include assessments based on event category.
        -- Newly configured assessments meeting this criterion
        -- do not require individual inclusion in the SQL.

        JOIN event_definition ON
            event_log.event_definition_id = event_definition.event_definition_id
            AND event_definition.event_category_id = '28B9300B-7F95-4DF1-BED3-2C4A1A20FD89'
                -- Test/Assessments for People

        -- Retrieve program and facility associated with the event,
        -- rather than the client's current enrollment.

        JOIN program_info program ON
            event_log.program_providing_service = program.program_info_id

        JOIN
            (
                SELECT
                    group_profile_id
                    ,profile_name AS facility
                FROM group_profile
            ) facility ON
                event_log.site_providing_service = facility.group_profile_id

        -- Assessment eligibility

        WHERE event_log.is_e_signed = 1
        AND event_log.is_deleted = 0

        -- Agency-specific exclusions.
        -- Maintain exceptions by event_definition_id rather than
        -- event name to accommodate future naming changes.

        AND event_log.event_definition_id NOT IN
        (
            '3F4BFC6E-7829-4F48-A281-12F96B4F3E90' -- Injection Psych Medication with Education/Monitor
            ,'C53F0D15-BBE7-4145-92F2-B3659F63E6BF' -- Health Review (WJCS)
            ,'5B23A680-A94D-4379-9820-05FBEEBF6400' -- Lifestyle Screen (WJCS)
        )

    ) assessment ON
        question.test_header_id = assessment.event_log_id


-- Client demographic information

JOIN people client ON
    assessment.people_id = client.people_id


-- Question configuration

JOIN test_setup_details question_setup ON
    question.test_setup_details_id = question_setup.test_setup_details_id


-- Question type determines how the response is stored and retrieved.

JOIN test_setup_details_type question_type ON
    question_setup.test_setup_details_type_id = question_type.test_setup_details_type_id


-- Preserve questions without response records.
-- An INNER JOIN would restrict the extraction to answered questions.

LEFT OUTER JOIN test_details_answers response ON
    question.test_details_id = response.test_details_id


-- Retrieve configured answer captions, scores, codes, and display order.

LEFT OUTER JOIN test_setup_details_answers answer_setup ON
    response.test_setup_details_answers_id = answer_setup.test_setup_details_answers_id


-- Question and response exclusions

WHERE question_setup.test_setup_details_id != 'DD038821-95DD-4FF9-9E04-63CEEB85E115'
    -- Hide variable (for now)

-- For multiselect questions, retain only checked responses.
-- Other supported question types are not restricted by is_checked.
-- Unanswered multiselect questions are therefore excluded.

AND
(
    question_type.sc_code <> 'MULTILIST'
    OR response.is_checked = 1
)


-- ============================================================================
-- OPTIONAL SSMS DEVELOPMENT FILTERS
-- Leave commented out when deploying as a myEvolv virtual view.
-- ============================================================================

-- Filter by assessment name
--AND assessment.event_name = 'Social Drivers of Health (SDOH)'

-- Filter by question output code
--AND question_setup.output_code = 'HRSN_05'

-- Filter to most recent assessments
--AND assessment.is_most_recent = 1

-- Filter by assessment date
--AND assessment.actual_date BETWEEN '2025-09-30' AND '2026-11-01'

-- Development sorting
--ORDER BY
--    assessment.event_log_id
--    ,assessment.actual_date
--    ,question_setup.test_setup_details_order
--    ,answer_setup.test_setup_answers_order


-- Optional SSMS performance diagnostics
--SET STATISTICS IO OFF;
--SET STATISTICS TIME OFF;

```

### Other Details

#### Configuration Requirements
- Assessments must be categorized under `Test/Assessments for People`.
- Only electronically signed, non-deleted events are included.
- Review the event definition exclusions and hidden question exclusion,
  as these are agency-specific.
- Assessments must have an associated program and facility.

#### Recommended Virtual View Filters
No hardcoded parameters are required. Suggested filters include:

- Assessment Name
- Assessment Date Range
- Program
- Facility
- Agency ID Number
- Age at Assessment
- Most Recent Assessment (1 = Yes, 0 = No)
- Question Caption or Question Code

#### Supported Question Types
- NUMERIC_SCORE
- DATE_ENTRY
- NARRATIVE
- SINGLELIST
- PICKLIST
- MULTILIST

#### Reporting Considerations
- Historical assessment data is retained.
- Most recent status is determined per client and event definition,
  regardless of program, facility, or selected reporting date range.
- Multiselect questions return one row per checked response.
- Unanswered multiselect questions are excluded.
- Inactive and expired question configurations are retained to
  support historical reporting and effective-dated assessment changes.
- Age is calculated as of the assessment date.
- Unsupported question types and assessments containing multiple
  linked tests require further validation.

#### Performance and Deployment
- Designed for use within myEvolv virtual views.
- Initial virtual view validation completed in 168 ms.
- Full dataset retrieval times will vary based on data volume,
  filtering, and server resources.
- Date filtering and sorting should be configured within myEvolv
  rather than hardcoded into the production SQL.
- No database modifications or indexing changes are required.

### Example Output

Internal GUIDs and additional configuration fields have been omitted
from this example for readability.

| agency_id_no | event_name | program_name | facility | actual_date | is_most_recent | age_at_test | question_caption | question_code | answer_value | answer_score |
|---|---|---|---|---|---|---|---|---|---|---|
| 10001 | PHQ 9 | A31 | Yonkers | 2026-10-15 | 1 | 32 | Little interest or pleasure in doing things | PHQ_01 | Several days | 1 |
| 10001 | PHQ 9 | A31 | Yonkers | 2026-10-15 | 1 | 32 | Feeling down, depressed, or hopeless | PHQ_02 | Not at all | 0 |
| 10001 | PHQ 9 | A31 | Yonkers | 2026-07-15 | 0 | 31 | Little interest or pleasure in doing things | PHQ_01 | Nearly every day | 3 |
| 10001 | PHQ 9 | A31 | Yonkers | 2026-07-15 | 0 | 31 | Feeling down, depressed, or hopeless | PHQ_02 | More than half the days | 2 |
| 10002 | GAD 7 | A31 | Hartsdale | 2026-09-20 | 1 | 45 | Feeling nervous, anxious, or on edge | GAD_01 | Several days | 1 |
| 10002 | GAD 7 | A31 | Hartsdale | 2026-09-20 | 1 | 45 | Not being able to stop or control worrying | GAD_02 | Several days | 1 |
