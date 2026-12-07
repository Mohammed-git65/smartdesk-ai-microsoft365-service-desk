
# SmartDesk AI – Solution Architecture

## 1. Architecture Overview

SmartDesk AI uses Microsoft 365 services to provide an AI-powered IT support experience.

The architecture consists of five main components:

1. Microsoft Copilot Studio – Provides the conversational interface and manages employee interactions.
2. SharePoint Online – Stores approved IT troubleshooting articles and support documentation.
3. Power Automate – Automates the creation of support tickets.
4. Microsoft Lists – Stores and tracks submitted support tickets.
5. Microsoft Teams or Email – Provides notifications to IT support personnel.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[Employee] --> B[Copilot Studio Agent]
    B --> C[SharePoint Knowledge Base]
    C --> B
    B --> D{Issue Resolved?}
    D -->|Yes| E[Provide Troubleshooting Guidance]
    D -->|No| F[Collect Support Details]
    F --> G[Power Automate]
    G --> H[Microsoft Lists]
    G --> I[IT Support Notification]
    I --> J[Human IT Technician]
```

## 3. Component Responsibilities

### Microsoft Copilot Studio

- Accepts employee questions.
- Identifies the type of support issue.
- Provides conversational troubleshooting.
- Retrieves relevant knowledge.
- Collects details for unresolved issues.

### SharePoint Online

- Stores approved troubleshooting articles.
- Organises knowledge by Microsoft 365 service.
- Provides information for the Copilot Studio agent.

### Power Automate

- Receives support information from the agent.
- Creates new support records.
- Sends notifications to the IT support team.
- Handles the ticket creation workflow.

### Microsoft Lists

Stores information such as:

- Ticket ID.
- Employee name.
- Employee email.
- Issue category.
- Issue description.
- Priority.
- Ticket status.
- Date submitted.

### Microsoft Teams or Email

- Notifies IT support when a new ticket is submitted.
- Helps technicians identify unresolved issues.
- Supports human follow-up.

## 4. Data Flow

1. An employee opens SmartDesk AI and describes an IT issue.
2. Copilot Studio interprets the request.
3. The agent retrieves relevant troubleshooting information from SharePoint.
4. The agent presents guidance to the employee.
5. If the issue remains unresolved, the agent collects the necessary support details.
6. Power Automate processes the submitted information.
7. A new ticket is created in Microsoft Lists.
8. IT support receives a notification.
9. A human technician reviews and handles the issue.

## 5. Security Architecture

The solution will follow these principles:

- Least-privilege access.
- Approved knowledge sources.
- Restricted access to support records.
- Secure handling of employee information.
- Human approval for privileged administrative actions.
- No collection or storage of passwords or MFA codes.

## 6. Architecture Scope

The initial implementation will use standard Microsoft 365 capabilities available in the development environment.

Any premium connectors, additional licensing requirements or environment-specific limitations will be identified and documented during implementation.

## 7. Project Status

Initial solution architecture documented. Component configuration and integration will be completed and tested during implementation.
```
