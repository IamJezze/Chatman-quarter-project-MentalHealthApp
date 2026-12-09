### Section 2: Product Requirements Document (`PRD.md`)

```markdown
# Product Requirements Document (PRD)

## 1. Problem
People completing a quick mental health self-check often encounter rigid clinical phrasing, raw numerical scores with little practical context, and friction when trying to find immediate support or relevant next steps during stressful moments. Completing a standard questionnaire alone leaves users with a score rather than clear guidance or crisis routing.

## 2. Desired Outcome
Users complete a structured wellness check-in using nine revamped PHQ-9-style questions scored on a `0–3` frequency scale and immediately receive:
- A transparent total score (`0–27`) and plain-language severity band.
- Actionable next steps aligned with their overall severity tier and elevated symptom domains.
- Prominent crisis support (`988` / `911`) and care resource options when safety flags or higher severity tiers occur.

## 3. Scope & Target Users
- **Users:** Individuals conducting personal wellness check-ins, as well as instructors and peers reviewing the application and design documentation.
- **In-Scope Use Cases:**
  - Completing all 9 custom items using validated `0–3` frequency ratings.
  - Computing total score (`0–27`), mapping to severity bands, and detecting any positive response (`> 0`) on the self-harm/safety item (`q9`).
  - Prepending urgent safety guidance when `q9 > 0` or severity is elevated.
  - Filtering default support/care resources by optional location text.
- **In-Scope Features:** Custom question definitions, input validation loop, score and severity evaluator, domain- and tier-based action rules, safety alert override, and formatted terminal summary.

## 4. Out of Scope
- Clinical diagnosis, therapy, or medical treatment recommendations.
- Multi-user accounts, authentication, cloud storage, or social sharing.
- Replacing `988`, `911`, or emergency medical services.

## 5. Assumptions & Constraints
- Runs locally in a standard interactive command-line terminal using Python 3.11+ and the Python standard library.
- Designed primarily around U.S. crisis resources (`988` Suicide & Crisis Lifeline and `911`) and default sample/local resource entries.
- Session state is in-memory only and is not persisted unless optional export features are added later.

## 6. Requirements

### The Product Must (Testable Functional & Non-Functional Requirements)
- **M1 (Questionnaire & Input Validation):** Present all 9 custom items with explicit `0–3` labels (`0=Not at all`, `1=Several days`, `2=More than half the days`, `3=Nearly every day`) and re-prompt without crashing on non-integer or out-of-range inputs (`< 0` or `> 3`).
- **M2 (Scoring & Severity Boundaries):** Sum valid ratings into a `0–27` total and map exact thresholds: `0–4` (`Minimal`), `5–9` (`Mild`), `10–14` (`Moderate`), `15–19` (`Moderately Severe`), and `20–27` (`Severe`).
- **M3 (Safety Flag Detection):** Detect `score > 0` on any item marked `is_safety_item=True` (`q9`) and place urgent `988` / `911` / emergency room guidance at the top of `actions`.
- **M4 (Action & Resource Output):** Display severity-based actions, domain-specific tips for items scoring `>= 2` (when mapped), and matched support/care entries (falling back to all default entries when the filter is blank or yields no substring match).
- **M5 (Graceful Interruption):** Handle `KeyboardInterrupt` (`Ctrl+C`) cleanly with a brief exit message and `988` reminder.

### The Product Should
- **S1 (Modular Data Separation):** Keep questions, scale labels, severity actions, domain actions, and default facilities in structured Python collections/dataclasses for easy maintenance.
- **S2 (Startup Disclaimer):** Display a clear non-clinical disclaimer before collecting responses.
- **S3 (Unit Test Coverage):** Include automated `unittest` tests covering severity boundaries, safety flag behavior, and invalid input retry loops.

### The Product Could
- **C1 (External Data Loading):** Load custom questions or care facility records from JSON/CSV files with safe fallback to built-in defaults if missing or malformed.
- **C2 (Report Export):** Offer an opt-in export of the session summary to a local `.txt` or `.md` file.
- **C3 (Multi-Facet Filtering):** Filter support facilities by service type, telehealth availability, or distance/ZIP in addition to location text.