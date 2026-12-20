# Content Ideation Workflow

## 1. Purpose

The Content Ideation Workflow automatically generates campaign ideas by combining filtered trends with user expertise, audience information, and content strategy preferences.

It validates the generated ideas before storing them and submitting them for human review through Telegram.

## 2. Workflow Architecture

The workflow follows these stages:

1. Receive user profile and filtered trend data.
2. Generate campaign ideas using an AI model.
3. Parse and validate the AI-generated output.
4. Check whether each idea already exists.
5. Store valid ideas in the Campaign Ideas Data Table.
6. Send the ideas to Telegram for human review.
7. Notify the user if validation fails.

## 3. AI Idea Generation

The AI generates three campaign ideas containing:

- Campaign title
- Idea type
- Campaign concept
- Target audience
- Trend connection
- Expertise connection
- Rationale
- References
- Suggested content format
- Review status

Each idea must include references to the supplied trends.

## 4. Automated Validation

The Parse and Validate Idea Cards node checks:

- Required campaign information.
- Valid idea types.
- Supported content formats.
- Non-empty target audiences.
- Valid trend references.
- Matching source URLs.
- PENDING review status.

Supported idea types:

- Educational
- Advertising
- News
- Thought Leadership
- How-to

Supported content formats:

- Carousel
- Video
- Blog Post
- Text Post
- Infographic

Invalid ideas receive a FAIL validation status and are routed to the validation failure notification branch.

## 5. Data Storage

Valid ideas are stored in the Campaign Ideas Data Table.

The workflow generates unique idea IDs based on the execution ID and idea number.

The table preserves campaign information and review-related fields, including:

- Review status
- Reviewer notes
- Revised idea
- Original campaign concept
- Review timestamp

## 6. Human Review

Valid ideas are sent to Telegram with review options.

Review decisions include:

- APPROVE
- REVISE
- REJECT

The Content Ideation – Human Review workflow processes these decisions and updates the stored campaign idea.

Revision requests allow the reviewer to provide notes and a revised campaign concept.

## 7. Error Handling

If automated validation fails:

- The idea is not sent for human review.
- The invalid idea is not inserted into the Campaign Ideas table.
- A Telegram notification explains the validation errors.

## 8. Technologies

- n8n
- AI / NVIDIA Nemotron
- Telegram Bot API
- n8n Data Tables

## 9. Testing

The workflow was tested with both valid and invalid suggested formats.

Successful tests confirmed:

- Valid ideas pass automated validation.
- Unsupported formats are rejected.
- Invalid ideas reach the failure notification branch.
- Telegram sends the failure notification.
- Valid ideas are stored and submitted for human review.
