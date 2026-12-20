# Team Content Automation

An n8n-based automation project designed to streamline content ideation, validation, correction, and human review.

## Workflows

### 1. Content Validation and Correction
Validates generated content, evaluates quality and risk using AI, performs automatic corrections when appropriate, and routes content for human review or blocks publication when necessary.

### 2. Content Ideation
Generates campaign ideas based on user expertise and filtered trends, validates the generated ideas, stores approved-for-review ideas, and sends them to Telegram for human review.

### 3. Content Ideation – Human Review
Processes human decisions on campaign ideas, including approval, rejection, and revision requests.

### 4. Content Validation – Human Approval Receiver
Receives Telegram callbacks and routes human decisions to the appropriate review workflow.

### 5. Content Validation – Error Handler
Captures workflow execution failures and sends Telegram notifications with the workflow name, execution ID, and error details.

## Project Structure

```text
team-content-automation/
├── workflows/
│   ├── content-validation-correction.json
│   ├── content-ideation.json
│   ├── content-ideation-human-review.json
│   ├── content-validation-human-approval-receiver.json
│   └── content-validation-error-handler.json
│
├── documentation/
│   ├── README.md
│   ├── content-validation-correction.md
│   └── content-ideation.md
│
└── README.md
```

## Technologies

- n8n
- AI / Large Language Models
- Groq
- NVIDIA Nemotron
- Telegram Bot API
- n8n Data Tables

## Human Review

Telegram is used to support human approval, rejection, and revision decisions.

## Setup Notes

- Import the required JSON workflows into n8n.
- Reconfigure credentials after importing.
- Configure Telegram bot credentials and chat IDs.
- Reconfigure workflow references and Data Table connections for your n8n environment.
- Review environment-specific settings before activation.
- Assign the Error Handler to relevant workflows in n8n.

## Important

These workflows are designed for a team automation environment. Review credentials, configuration, and connected services before running them in production.
