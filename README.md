# Support Ticket Triage Agent

An AI agent that reads customer support tickets, classifies them, routes them to the right team, drafts replies from a company FAQ, and escalates to a human whenever it cannot or should not answer automatically.

All data in this project (the company NovaMart, the tickets, and the FAQ) is fictional.

## Problem

Support teams receive large volumes of tickets, and many are routine questions with answers already in the FAQ. Sorting them by hand delays urgent cases. This project automates the routine work, while keeping risky or unanswerable tickets with people.

## How it works

1. **Configuration:** `data/taxonomy.json` defines 6 categories (each mapped to a team), 3 urgency levels, and the escalation rules. `data/faq.json` holds 10 FAQ entries.
2. **Classification (language model):** tickets are sent to a Gemini model (`gemini-3.5-flash`) in batches of 10, so 30 tickets need only 3 requests. For each ticket the model returns a category, an urgency level, the matching FAQ entry (or none), and a drafted reply based only on that entry.
3. **Escalation (plain code):** a Python function makes the final decision, so a safety rule never depends on the model. A ticket is escalated if any of these applies: urgency is High, no FAQ entry matches, the category is invalid, or the text contains a sensitive keyword (fraud, legal, lawyer, personal data, data protection). Escalated tickets receive no automatic reply.
4. **Caching:** every model response is saved to a file, so a rerun never repeats completed requests.

## Evaluation

The agent was tested on 30 fictional tickets (5 per category). The answer key was written and fixed before the test run.

| Measure | Result |
|---|---|
| Category accuracy | 30 / 30 |
| Urgency accuracy | 27 / 30 |
| Escalation accuracy | 30 / 30 |
| Missed escalations (most serious error) | 0 of 17 |
| Unnecessary escalations | 0 |
| Correct FAQ match (answerable tickets) | 13 / 13 |

**Urgency mismatches**

- T08 (delivery 9 days overdue) and T13 (refund 3 weeks overdue): the agent rated both High, and the answer key said Medium. These are debatable, since the customer is owed goods or money.
- T20 (request to delete an account and personal data): the agent rated it Low, and the answer key said Medium. This is a genuine weakness. The ticket was still escalated safely, because the code rule detects the phrase "personal data".

## Limitations

- The 30 tickets, the FAQ, and the answer key were all written by the developer, so these scores describe a controlled test, not performance on real customers.
- The test was run once. Model outputs can vary between runs.
- Urgency labels are partly subjective.
- Sensitive keywords are matched in English only.
- Free-tier API limits restrict the number of daily requests.

## Setup

This project runs as a Kaggle notebook.

1. Create a Kaggle notebook and upload the notebook file from this repository.
2. Turn **Internet** on.
3. Create a Gemini API key in Google AI Studio and store it in Kaggle **Secrets** under the name `GEMINI_API_KEY`.
4. Run all cells. The notebook loads the data files from this public repository.
5. The required packages are listed in `requirements.txt`.

## Future work

- Test on a larger set of tickets, including messy, multilingual, and Arabic messages.
- Repeat runs to measure consistency.
- Add a human review step whose corrections improve the agent.
- Connect to a real helpdesk system.

## Repository contents

- `data/`: taxonomy, FAQ, and labelled tickets
- `requirements.txt`: Python packages
- The Kaggle notebook with the full pipeline and evaluation
- results/: the agent's final decisions for every ticket
