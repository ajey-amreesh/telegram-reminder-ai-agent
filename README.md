
# ⏰ Telegram Reminder AI Agent

An intelligent, conversational reminder management system built using n8n and Telegram Bot API. It allows users to create, manage, modify, and track reminders through natural-language conversations, with contextual clarification, date and time validation, and safe action handling.

## 📌 Project Overview

The goal was to build more than a basic reminder bot that simply schedules notifications.

The system understands what users want to do with their reminders and manages the complete reminder lifecycle through conversational interactions.

Users can create reminders, view upcoming tasks, update existing reminders, delete them, snooze them, and mark them as completed — all through Telegram.

A key part of the system is its ability to handle incomplete requests, resolve ambiguities, maintain pending conversations, and validate date and time information before executing actions.

## ✨ Key Capabilities

- **Create Reminders:** Create reminders using natural-language requests, with automatically prepared titles, descriptions, categories, and priorities.
- **List & Search Reminders:** Retrieve upcoming, completed, or deleted reminders using relevant search criteria and date filters.
- **Update Reminders:** Modify existing reminder details, including titles, dates, times, categories, and priorities.
- **Delete Reminders:** Identify and remove the intended reminder without acting on ambiguous requests.
- **Snooze Reminders:** Temporarily postpone existing reminders without permanently changing their scheduled details.
- **Complete Reminders:** Mark reminders as completed when the user finishes a task.
- **Contextual Clarification:** Recognise missing information and maintain pending actions until the user provides the required details.
- **Ambiguity Resolution:** Handle multiple matching reminders by asking the user to identify the correct one before proceeding.
- **Natural-Language Date & Time Processing:** Interpret expressions such as today, tomorrow, next Monday, and after two hours using live runtime context.
- **Time Validation:** Enforce supported reminder time slots and offer valid alternatives when an invalid time is provided.
- **Duplicate & Past-Date Prevention:** Prevent unintended duplicate reminders and reject past-date scheduling unless explicitly requested.
- **Reliable Action Confirmation:** Confirm successful operations only when the corresponding tool execution reports success.

## 🧠 Intelligent Conversation & Clarification Handling

One of the central design features is the pending-action mechanism.

Instead of treating every incoming Telegram message as an independent request, the agent checks whether an earlier interaction is waiting for clarification.

For example:

**Initial request:**

"Remind me to call Suresh next week."

The agent recognises that the exact date and time are missing and asks the user for clarification.

**User response:**

"Next Tuesday at 4:30 PM."

The agent retrieves the original request, combines it with the clarification, validates the date and time, and continues the original reminder creation process.

This allows incomplete requests to be resolved across multiple conversational turns without losing their original context.

## 🏗️ Core System Design

### 1. Conversational Request Processing

Incoming Telegram messages are interpreted to identify the requested reminder operation.

The agent determines the appropriate action, extracts relevant information, and prepares the required inputs for the connected reminder tools.

### 2. Pending Action Management

Every incoming message first goes through a pending-action check.

If an unresolved action exists, the agent processes the user's response against the original request before starting a new operation.

This supports:
- Missing date and time clarification.
- Invalid time selection.
- Fixed-choice and free-text responses.
- Multiple matching reminder resolution.
- Continuation of previously interrupted requests.

### 3. Reminder Lifecycle Management

The system supports six primary reminder operations:

| Operation | Function |
|---|---|
| Create | Create a new reminder |
| List | View and search reminders |
| Update | Modify existing reminders |
| Delete | Remove existing reminders |
| Snooze | Temporarily postpone reminders |
| Complete | Mark reminders as finished |

### 4. Date & Time Intelligence

The agent uses live runtime date and time context rather than relying on stored conversational memory.

Key rules include:

- Default timezone: Asia/Kolkata.
- Natural-language date interpretation.
- ISO datetime preparation with the +05:30 offset.
- Supported reminder times ending in :00 or :30.
- Past-date validation before creation or rescheduling.
- Clarification when date or time information is ambiguous.

### 5. Safe Tool Execution & Result Handling

Reminder operations are executed through dedicated tools.

The agent does not assume that an action succeeded merely because it requested the operation.

It checks the returned result and handles successful actions, multiple matches, missing records, and execution errors appropriately.

This prevents false confirmations and unintended modifications.

## 🛡️ Reliability & Safety

The system incorporates safeguards to protect reminder accuracy and user intent.

- Checks for pending actions before processing new requests.
- Requires sufficient information before modifying existing reminders.
- Avoids unintended duplicate reminder creation.
- Prevents accidental deletion or modification based on vague requests.
- Validates reminder dates and supported time slots.
- Uses tool-confirmed results for success messages.
- Preserves the original user request during clarification and follow-up handling.

## 🛠️ Technology Stack

- **Workflow Automation:** n8n
- **Conversational Interface:** Telegram Bot API
- **AI Integration:** LLM-based agent and structured tool interactions
- **Date & Time Processing:** Runtime context, timezone-aware datetime handling
- **Data Exchange:** JSON, structured inputs and outputs
- **Automation Architecture:** Modular workflows and connected reminder tools

## 📂 Workflow Architecture

The automation is organised into dedicated workflow components for reminder operations, pending-action management, and supporting processes.

**[📁 Explore Workflow Architecture Screenshots](./Screenshots/workflow_screenshots/)**

Screenshots document the individual workflows, their connections, and important implementation logic.

## 📄 Complete Project Documentation

The project documentation provides a detailed explanation of the agent's purpose, reminder operations, conversational behaviour, clarification handling, date and time validation, and safety mechanisms.

**[📖 View Complete Technical Documentation (PDF)](./pdf_documentation/reminder_ai_agent_project_summary.pdf)**

## 📸 Application Screenshots

Telegram interaction screenshots demonstrate reminder creation, clarification conversations, reminder management, and response handling.

**[🖼️ Browse Telegram Output Screenshots](./Screenshots/telegram_output_screenshots/)**

## 🔒 Complete Workflow Implementation

The complete n8n workflow exports and supporting implementation files are maintained in a separate private repository.

The implementation is kept under restricted access to protect the underlying workflow architecture, reusable automation logic, and development assets from unrestricted distribution.

While this public repository showcases the project's capabilities, architecture, documentation, and demonstrations, the private repository maintains the complete technical implementation.

**Private Workflow Repository:**

[🔐 Telegram Reminder AI Agent — Complete n8n Workflows](https://github.com/ajey-amreesh/telegram-reminder-ai-agent-workflows/tree/main/json_workflows)

Access to the complete implementation can be provided to authorised technical reviewers during interviews or professional evaluations.

## 🎯 Project Outcome

The result is a conversational reminder assistant that goes beyond basic scheduling automation.

It combines natural-language understanding, contextual follow-up handling, structured reminder operations, date and time validation, and controlled tool execution into a unified Telegram experience.

The focus is on making reminder management conversational, reliable, and safe — allowing users to manage their tasks through ordinary messages rather than rigid commands or manual data entry.
