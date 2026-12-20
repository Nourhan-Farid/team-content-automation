# Content Validation – Error Handler

## Overview
This workflow handles n8n execution failures and sends Telegram notifications to help the team monitor and troubleshoot automation errors.

## Workflow Components

### 1. Error Trigger
Captures workflow execution failures.

### 2. Send a Text Message
Sends a Telegram notification containing:
- Failed workflow name
- Execution ID
- Error message

## Requirements
- A configured Telegram API credential in n8n.
- A valid Telegram chat ID.
- The workflow must be activated and assigned as the error workflow in the relevant n8n workflows.

## Purpose
Provides centralized failure notifications, improves error visibility, and helps the team investigate workflow execution problems.
