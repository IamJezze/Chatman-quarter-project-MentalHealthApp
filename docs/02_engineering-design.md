# Engineering Design Document (EDD)

## 1. Overview
The application is a modular terminal-based Python wellness check-in tool that administers a revamped 9-item PHQ-9 questionnaire, validates user ratings (`0–3`), evaluates total score and safety flags, and prints a structured summary report with tailored actions and support resources.

### Major Components & Interactions
1. **CLI Session Controller (`run_session`, `main` in `main.py`):** Prints the header and non-clinical disclaimer, iterates through `CUSTOM_QUESTIONS`, gathers an optional location filter, calls `evaluate_checkin()`, prints `format_summary()`, and catches `KeyboardInterrupt`.
2. **Domain & Configuration Data (`CustomQuestion`, `Facility`, `SCALE_LABELS`, `CUSTOM_QUESTIONS`, `SEVERITY_ACTIONS`, `DOMAIN_ACTIONS`, `DEFAULT_FACILITIES`):** Holds immutable question metadata (`qid`, `prompt`, `domain`, `is_safety_item`), facility records, scale labels, severity tier recommendations, domain-specific tips, and default support options.
3. **Validation & Evaluation Engine (`prompt_rating`, `get_severity_band`, `evaluate_checkin`):** Enforces integer `0–3` ratings, validates list length alignment, computes total score (`0–27`), maps severity tiers, appends domain tips for items scoring `>= 2`, and prepends urgent safety instructions when `is_safety_item and score > 0`.
4. **Resource Filter & Report Formatter (`filter_facilities`, `format_summary`):** Filters facilities via case-insensitive substring matching on `location` (with full-list fallback) and formats the final terminal summary.

### High-Level Data Flow
1. User runs `main.py` -> `main()` invokes `run_session()`.
2. `run_session()` prints the title and non-clinical disclaimer.
3. For each question in `CUSTOM_QUESTIONS`, `prompt_rating()` reads raw string input, parses an integer, checks `0 <= value <= 3`, and appends the validated `int` to `scores: list[int]`.
4. `run_session()` prompts for an optional location filter (`str`).
5. `evaluate_checkin()` calculates `total`, `severity`, `safety_triggered`, `actions`, and `facilities`.
6. `format_summary()` builds and prints the summary report.

## 2. System Diagrams

### Block Diagram (Modules, Functions & Standard Library)
```text
+-------------------------------------------------------------------+
|                        Python Standard Library                    |
|               dataclasses | typing (Callable, Optional)           |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                             main.py                               |
|                                                                   |
|  [Data] CustomQuestion, Facility, SCALE_LABELS, CUSTOM_QUESTIONS, |
|         SEVERITY_ACTIONS, DOMAIN_ACTIONS, DEFAULT_FACILITIES      |
|                                                                   |
|  main() --> run_session()                                         |
|               |-- prompt_rating() --------> list[int] (9 scores)  |
|               |-- evaluate_checkin() -----> evaluation dict       |
|               |     |-- get_severity_band()                       |
|               |     +-- filter_facilities()                       |
|               +-- format_summary() -------> terminal report string  |
+---------------------------------+---------------------------------+
                                  | tested by
                                  v
+-------------------------------------------------------------------+
|                      tests/test_checkin.py                        |
|        unittest: boundaries, safety override, input retries       |
+-------------------------------------------------------------------+