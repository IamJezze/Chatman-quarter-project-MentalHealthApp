# Revamped PHQ-9 Wellness Check-In

## Project Description
A terminal-based Python wellness check-in application built on the PHQ-9 framework and revamped with custom reflection questions, severity tiers, domain-specific actions, and safety/care resource routing. It helps users reflect on recent mood, energy, sleep, focus, and safety in plain language without acting as a clinical diagnosis.

## Author
Jesse James Chatman Jr. (`@jchatmanjr`)

## How to use
-Read the non-clinical disclaimer displayed at startup.

Answer all 9 check-in prompts by entering a whole number from 0 to 3:

0 = Not at all

1 = Several days

2 = More than half the days

3 = Nearly every day

Optionally enter a city, state, or ZIP keyword to filter support resources (or press Enter to view all default resources).

Review your total score (0–27), severity band, recommended actions, and support options. Press Ctrl+C at any time to exit cleanly.

## Repository & Branch Workflow
- Repository template: `lastname-cpw102-quarter-project`
- Documentation branch: `planning`
- Deliverable: Unmerged Pull Request from `planning` containing `README.md`, PRD, and EDD updates.

## Environment Setup
Requires **Python 3.11+**.

### Create and Activate a Virtual Environment
- **macOS / Linux:**
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate