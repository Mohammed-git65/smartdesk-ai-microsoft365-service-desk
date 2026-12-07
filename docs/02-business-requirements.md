
# SmartDesk AI – Business Requirements Document

## 1. Purpose

This document defines the business requirements for SmartDesk AI, an AI-powered Microsoft 365 IT Service Desk Assistant.

The solution is intended to help employees access basic IT support, find troubleshooting guidance and submit support requests when they cannot resolve an issue independently.

## 2. Business Objectives

The project aims to:

- Reduce repetitive IT support requests handled manually.
- Provide employees with faster access to troubleshooting guidance.
- Improve the consistency of Microsoft 365 support.
- Automate the recording of IT support requests.
- Escalate complex issues to human IT technicians.

## 3. Target Users

**Employees:** Use the assistant to ask questions and receive troubleshooting guidance.

**IT Support Technicians:** Review submitted support requests and handle issues requiring human intervention.

**IT Administrators:** Maintain the knowledge base, monitor the solution and manage authorised configurations.

## 4. Functional Requirements

The solution should be able to:

1. Understand common employee IT support questions.
2. Provide guidance for Microsoft 365 issues.
3. Retrieve relevant information from an approved SharePoint knowledge base.
4. Ask follow-up questions when more information is needed.
5. Collect relevant details when an issue cannot be resolved.
6. Create a support ticket using Power Automate.
7. Store submitted tickets in Microsoft Lists.
8. Notify or direct IT support personnel to unresolved issues.
9. Provide appropriate responses when the requested information is unavailable.

## 5. Non-Functional Requirements

The solution should:

- Be easy for employees to use.
- Provide clear and understandable responses.
- Protect sensitive information.
- Use authorised Microsoft 365 resources.
- Follow least-privilege access principles.
- Provide reliable and consistent support.
- Allow future improvements and expansion.

## 6. Initial Support Scenarios

The first version will focus on:

- Microsoft 365 sign-in problems.
- Outlook email issues.
- Microsoft Teams problems.
- OneDrive synchronisation issues.
- SharePoint access issues.
- Microsoft Authenticator and MFA problems.

## 7. Security and Governance Requirements

- Use fictional demonstration data during development and testing.
- Do not expose passwords, authentication codes or confidential information.
- Restrict access to administrative functions.
- Use approved knowledge sources.
- Escalate sensitive or privileged administrative requests to authorised IT personnel.
- Apply appropriate permissions to connected Microsoft 365 services.

## 8. Project Scope

**Included in the initial version:**

- Copilot Studio conversational agent.
- SharePoint troubleshooting knowledge base.
- Power Automate ticket creation workflow.
- Microsoft Lists ticket register.
- Basic testing and documentation.

**Outside the initial scope:**

- Automatic password resets.
- Unauthorised account or permission changes.
- Automatic execution of privileged administrative actions.
- Replacement of human IT support technicians.

## 9. Success Criteria

The project will be considered successful when:

- The assistant can respond to the initial set of Microsoft 365 support scenarios.
- It can retrieve relevant troubleshooting information.
- It can collect information for unresolved issues.
- It can create and record support tickets successfully.
- It can direct unresolved issues to human IT support.
- Testing demonstrates that the solution behaves reliably and respects its security requirements.

## 10. Project Status

Business requirements documented. Implementation and validation will follow in subsequent project stages.
