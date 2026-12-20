# Content Validation and Correction Workflow

## 1. Purpose

This workflow acts as an automated quality gate for AI-generated content.

It checks input completeness, evaluates content quality and risk using AI, performs automatic correction when appropriate, and determines whether content can proceed, requires human review, or must be blocked from publication.

## 2. Workflow Architecture

The workflow follows these stages:

1. Receive content and validation context from another workflow.
2. Check required input fields.
3. Reject incomplete input.
4. Perform automated content validation.
5. Submit valid input to the AI Content Reviewer.
6. Evaluate quality, risk, and diagnosis confidence.
7. Correct content when a retry is appropriate.
8. Store content versions.
9. Route content for automatic approval, human review, or publication blocking.

## 3. Input Validation

The workflow checks required fields, including:

- Generated content
- User preferences
- Tone preference

Incomplete input is rejected before AI review.

The workflow returns useful validation errors so the upstream content generator can correct missing information.

## 4. AI Content Review

The AI Content Reviewer evaluates:

- Content quality
- Quality score
- Risk severity
- Diagnosis confidence
- Critical issues
- Suggested corrections
- Human review requirements

The reviewer produces a structured decision to guide the next workflow stage.

## 5. Decision Rules

The workflow uses the AI review results to determine the next action.

- PROCEED: Content meets the required quality and risk criteria.
- HUMAN_REVIEW: Content requires human assessment.
- RETRY: Content needs correction.
- BLOCK_PUBLICATION: Critical issues prevent publication.

Low confidence, high risk, or borderline quality results can trigger human review.

## 6. Automatic Correction

The workflow supports a maximum of two correction attempts.

After correction, the content is prepared for another AI review.

If critical issues remain unresolved after the permitted attempts, publication is blocked.

## 7. Content Versioning

The workflow preserves content history in the Content Versions table.

The expected versions include:

- ORIGINAL
- AUTO_CORRECTED

This allows the team to compare the original generated content with its corrected version.

## 8. Human Review

Content requiring human assessment is submitted through Telegram.

Reviewers can approve or reject the content.

Their decisions are recorded in the Content Reviews table, together with reviewer notes and the final status.

## 9. Publication Blocking

Content with unresolved critical issues is blocked from publication.

The workflow records the blocking decision and relevant diagnostic information.

## 10. Technologies

- n8n
- Groq AI
- OpenAI GPT-OSS 120B model
- Telegram Bot API
- n8n Data Tables

## 11. Testing

The workflow was tested with:

- Valid and incomplete input.
- AI content review.
- Automatic correction.
- Content version storage.
- Automatic approval.
- Human approval and rejection.
- Critical issue blocking.

The tests confirmed that content decisions are recorded and that unresolved critical issues cannot proceed to publication.
