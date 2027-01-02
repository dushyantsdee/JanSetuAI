# JanSetuAI — AI and Automation Plan

**Developer:** Vadaanya Bansal
**Module:** AI and Automation
**Status:** Initial Technical Plan

## 1. Module Overview

The AI and Automation module aims to assist citizens in identifying, preparing, and reporting civic issues to appropriate government authorities.

The proposed module will analyze complaint descriptions, location information, and uploaded photographs to identify visible issues and classify complaints.

It will recommend verified government authorities and portals, generate formal complaint drafts, and identify missing information.

Browser automation will reduce repetitive manual work through permitted form-filling operations.

Citizens must review and approve their complaint before submission. The module will prioritize privacy, accuracy, security, and responsible automation.

This document represents an initial technical plan rather than finalized system architecture or API contracts.

## 2. Complaint Input Requirements

The AI and Automation module will require the following primary inputs from citizens:

### 2.1 Complaint Description

The citizen must provide a written description of the issue, including relevant details about the problem and its impact.

### 2.2 Location Information

The citizen must provide the location of the reported issue. Accurate location information is essential for identifying the appropriate government authority and supporting complaint resolution.

### 2.3 Photographic Evidence

Each complaint must include a minimum of one and a maximum of five photographs.

Multiple photographs can provide different viewing angles and improve issue analysis. Clear photographs may also provide useful visual evidence when other uploaded images are blurry.

The photograph limit will help manage storage requirements, processing time, and AI usage costs.

### 2.4 Input Validation

The proposed system should:

- Check for missing descriptions and location information.
- Enforce the minimum and maximum photograph limits.
- Validate supported image formats and file sizes.
- Support image compression while preserving useful visual details.
- Detect blurry, unclear, or potentially unrelated photographs.
- Request clearer photographs or additional information when necessary.

Unclear or insufficient visual evidence should not automatically classify a complaint as false or invalid.

Exact file size limits, supported image formats, and validation methods will be determined during system design and implementation.

## 3. Multiple-Image Analysis

The proposed module will use multimodal AI to analyze complaint descriptions and multiple photographs collectively.

### 3.1 Visual Information Extraction

The system should analyze relevant photographs to identify visible civic issues, surrounding conditions, and useful visual details.

Information extracted from different photographs should be combined to produce a consolidated analysis of the reported issue.

### 3.2 Image Quality Handling

The system should identify blurry or unclear photographs.

If the remaining clear photographs provide sufficient information, the analysis may continue while notifying the citizen about image quality issues.

If the available visual evidence is insufficient, the system should request clearer photographs or additional information.

### 3.3 Text-Image Consistency

The system should compare the complaint description with the uploaded photographs to identify potential inconsistencies.

When a mismatch is detected, the citizen should be asked to clarify the description or upload relevant photographs.

Original photographic evidence must not be misleadingly altered.

### 3.4 Duplicate Image Detection

The system should detect identical and potentially duplicate photographs to reduce unnecessary processing.

Identical photographs should not be treated as independent evidence.

Relevant photographs captured from different angles should be considered when they provide additional useful information.

### 3.5 Uncertainty Handling

If the AI cannot reliably identify the reported issue, the system should communicate its limitations and request additional information or human review.

The system must not generate unsupported conclusions or treat uncertain results as verified facts.

The specific AI model, image analysis techniques, and duplicate detection methods will be evaluated during implementation.

## 4. Intelligent Issue Classification

The proposed module will classify civic complaints using citizen-provided descriptions and findings from uploaded photographs.

### 4.1 Proposed Complaint Categories

Initial complaint categories may include:

- Road and Infrastructure
- Waste Management
- Water Supply
- Drainage and Sewage
- Electricity
- Street Lighting
- Other / Unclassified

### 4.2 Multi-Label Classification

The system should support the identification of multiple civic issues within a single complaint.

When multiple issues are detected, the AI should suggest all relevant categories rather than restricting the complaint to a single category.

The system should determine whether separate complaints may be required based on the responsible authorities and official portal requirements.

### 4.3 Category Suggestions and Explanations

The AI should provide a short and understandable explanation for its suggested categories.

If the citizen-selected category differs from the AI suggestion, the system should explain the difference and request confirmation.

Explanations should be accessible to citizens with varying levels of technical knowledge.

### 4.4 Unclassified Complaints

If a complaint does not match an existing category, the system should provide an Other / Unclassified option.

The citizen should be allowed to provide additional details about the reported issue.

The AI must not force an unsupported classification.

### 4.5 Human Review and Category Correction

Citizens should be allowed to review, confirm, and manually correct AI-suggested categories.

The system should recognize that citizens may have relevant local knowledge that is unavailable to the AI.

AI-generated classifications should be treated as recommendations rather than unquestionable decisions.

The final category structure, classification methods, and confidence thresholds will be determined during system design and testing

## 5. Verified Government Authority and Portal Routing

The proposed module will assist citizens in identifying the appropriate government authorities and verified official portals for their complaints.

### 5.1 Jurisdiction-Based Routing

The system should consider the complaint category, geographical location, jurisdiction, and administrative responsibilities when identifying the appropriate government authority.

Similar civic issues reported in different locations may require different government authorities.

### 5.2 Verified Portal Registry

The system should maintain a verified collection of government authorities and official complaint portals.

Portal recommendations should be based on reliable and verified government information.

The AI must not generate fabricated portal URLs, unsupported authority details, or misleading submission instructions.

### 5.3 Unavailable or Unverified Portals

If a verified official portal cannot be identified, the system should clearly communicate this limitation and request additional information or manual assistance.

If an official portal is temporarily unavailable, the system should inform the citizen and suggest retrying later.

Complaint drafts should be preserved to prevent unnecessary loss of citizen effort.

Alternative portals should only be recommended after verification.

### 5.4 Multi-Authority Routing

When a complaint contains multiple issues handled by different government authorities, the system should identify the relevant authority for each issue.

Where separate submissions are required, the system should guide the citizen through each complaint individually and sequentially.

Unnecessary duplicate complaints should be avoided.

### 5.5 Citizen Guidance and Confirmation

The system should provide understandable explanations for recommended authorities and portals.

Citizens should receive step-by-step instructions for accessing verified official portals.

Citizen information must not be transferred to external portals without appropriate consent.

The portal registry structure, verification methods, and routing logic will be evaluated during system design and implementation.

## 6. Formal Complaint and Application Generation

The proposed module will generate formal complaint and application drafts using citizen-provided information and relevant AI analysis.

### 6.1 Complaint Draft Generation

The system should convert informal citizen descriptions into clear, professional, and structured complaints.

Generated complaints may include:

- Relevant subject line.
- Appropriate government authority.
- Description and location of the issue.
- Reported impact of the problem.
- Reference to supporting photographic evidence.
- Request for appropriate action.

### 6.2 Accuracy and Factual Integrity

The AI must preserve the original meaning of the citizen's complaint.

The system must not invent incidents, dates, personal details, damages, or unsupported allegations.

Missing information should be requested rather than fabricated.

### 6.3 Language and Portal Requirements

Complaint drafts should support Hindi and English and follow verified official formatting requirements where available.

### 6.4 Citizen Review and Editing

Citizens should be allowed to review, edit, and approve generated complaints before submission.

Generated drafts must not be treated as successfully submitted complaints.

The final complaint templates and generation methods will be evaluated during implementation.

## 7. Missing Information and Document Detection

The proposed module will identify missing information and documents required for complaint preparation and submission.

### 7.1 Requirement Identification

The system should identify mandatory and optional requirements based on the complaint category and verified official portal requirements.

### 7.2 Missing Information Detection

The system should check for:

- Missing required citizen information.
- Incomplete complaint descriptions.
- Missing or insufficient location details.
- Missing photographic evidence.
- Missing mandatory supporting documents.

### 7.3 Citizen Assistance

The system should provide a clear checklist of missing requirements and explain how citizens can complete them.

Missing information must not be fabricated by the AI.

### 7.4 Document Validation and Privacy

The system should perform basic document format, completeness, and readability checks where applicable.

Only necessary information and documents should be requested.

The system must not collect or store Aadhaar numbers or OTPs.

AI-based document checks must not be treated as official document authentication.

### 7.5 Submission Readiness

The system should notify citizens when mandatory requirements remain incomplete and prevent automated submission until those requirements are satisfied.

The final requirement validation rules will be determined using verified official portal requirements during implementation.

## 8. Responsible Browser Automation

The proposed module will use Python-based browser automation to reduce repetitive manual form-filling operations where explicitly permitted.

### 8.1 Proposed Automation Tool

Playwright is proposed for browser interaction and permitted form-filling operations.

### 8.2 Automated Form Filling

The system should:

- Access verified official portals.
- Identify supported complaint form fields.
- Obtain citizen consent before transferring information.
- Populate permitted fields using approved citizen information.
- Upload supporting documents where permitted.
- Allow citizens to review and correct populated information.

### 8.3 Human Verification

The system must require explicit citizen approval before complaint submission.

CAPTCHA, OTP verification, and government authentication must be completed manually by the citizen.

The system must not bypass security mechanisms or collect or store OTPs or Aadhaar numbers.

### 8.4 Automation Restrictions

Browser automation must respect official portal policies and applicable restrictions.

If automation is prohibited, unsupported, or unavailable, the system should provide official portal redirection and step-by-step manual instructions.

### 8.5 Submission and Acknowledgement

The system should record actual acknowledgement numbers and submission responses only when available.

The system must not fabricate acknowledgement numbers or report unsuccessful submissions as successful.

Uncertain submission outcomes should be verified before retrying to prevent duplicate complaints.

### 8.6 Safe Automation Testing

Initial automation development and testing should use clearly labelled demonstration portals and synthetic citizen data.

Real government portal automation should only be considered after verifying explicit permission and applicable requirements.

The final automation architecture and portal compatibility will be evaluated during implementation.

## 9. Hindi and English Language Support

The proposed module will support Hindi and English to improve accessibility for citizens.

### 9.1 Bilingual Interaction

The system should allow citizens to:

- Select their preferred language.
- Describe complaints in Hindi or English.
- Receive AI-generated explanations in their preferred language.
- Understand validation messages and submission instructions.

### 9.2 Complaint Translation

The system should support translation and formal complaint generation according to verified official portal language requirements.

Translations must preserve the original meaning, location details, and factual information provided by the citizen.

### 9.3 Accessible Communication

The system should use simple and understandable language.

Technical terminology should be explained whenever necessary.

### 9.4 Translation Review

Citizens should be allowed to review and correct translated complaints before submission.

The system should request clarification when the meaning of the original complaint is uncertain.

The final language processing and translation methods will be evaluated during implementation.

## 10. Security, Privacy, Consent and Human Verification

The proposed module will prioritize citizen safety, data protection, and responsible AI usage.

### 10.1 Data Security

- Store citizen information and photographs securely.
- Prevent unauthorized access to complaint records.
- Remove unnecessary image metadata.
- Protect API keys, passwords, and application credentials.
- Keep sensitive information out of public repositories and application logs.

### 10.2 Citizen Privacy

The system should collect only information necessary for complaint processing.

Citizen photographs and personal documents must not be publicly accessible.

The system must not collect or store Aadhaar numbers or OTPs.

### 10.3 Informed Consent

The system must obtain explicit citizen consent before sharing personal information with external AI services or government portals.

Citizens should be informed about the purpose of data sharing.

### 10.4 Human Verification

Citizens must review and approve generated complaints and populated form fields before submission.

Sensitive authentication and verification operations must remain under citizen control.

### 10.5 Responsible AI Usage

AI-generated findings should be treated as assistance rather than officially verified conclusions.

The system must not fabricate evidence, expose sensitive information, or perform unauthorized actions.

### 10.6 Data Retention

Citizen information should be retained only as necessary for legitimate application functionality.

Data retention and deletion policies will be defined during system design.

The final security mechanisms and privacy controls will be evaluated during implementation.

## 11. Error Handling and Uncertain AI Results

The proposed module should handle failures gracefully and provide understandable guidance to citizens.

### 11.1 AI Service Failures

The system should handle AI service unavailability, request timeouts, API usage limits, and unexpected responses.

Citizens should receive clear error messages and appropriate retry options.

### 11.2 Uncertain AI Results

When the AI cannot reliably identify or classify an issue, the system should:

- Clearly communicate uncertainty.
- Request additional information or clearer photographs.
- Allow manual category selection.
- Recommend human review when necessary.

The system must not present uncertain predictions as verified facts.

### 11.3 Portal and Automation Failures

The system should handle unavailable portals, unexpected form changes, network failures, and unsupported automation operations.

Manual instructions should be provided when automated operations cannot continue safely.

### 11.4 Recovery and Data Preservation

Complaint drafts should be preserved securely during recoverable failures.

Retry operations must avoid duplicate complaint submissions.

Uncertain submission outcomes must be verified before retrying.

### 11.5 Error Logging

The system should maintain appropriate technical error logs for debugging and maintenance.

Error logs must not expose credentials, personal citizen information, or sensitive documents.

The final error handling mechanisms, retry policies, and uncertainty evaluation methods will be determined during implementation.

## 12. Testing Strategy

The proposed module will follow a structured testing strategy to evaluate functionality, reliability, accuracy, and security.

### 12.1 Unit Testing

Pytest is proposed for testing individual Python functions and module components.

### 12.2 AI Functionality Testing

AI testing should evaluate:

- Multiple-image analysis.
- Blurry and duplicate image detection.
- Complaint classification accuracy.
- Government authority and portal recommendations.
- Complaint generation accuracy.
- Missing requirement detection.
- Hindi and English language support.
- Uncertain and unsupported AI responses.

### 12.3 Browser Automation Testing

Playwright should be used to test:

- Browser navigation.
- Permitted form-filling operations.
- Field validation.
- Human verification checkpoints.
- Automation failure handling.
- Duplicate submission prevention.

Automation tests must initially use demonstration portals and synthetic citizen data.

### 12.4 Integration Testing

The AI and Automation module should be tested with the core backend after shared integration requirements and API contracts are approved.

### 12.5 Security and Privacy Testing

Testing should verify consent requirements, sensitive data protection, unauthorized access prevention, and responsible automation restrictions.

### 12.6 Error and Edge Case Testing

The system should be tested against invalid inputs, missing information, network failures, unavailable services, and unexpected responses.

### 12.7 Test Documentation

Test cases, expected results, actual results, and identified defects should be documented.

The final testing tools, datasets, evaluation metrics, and acceptance criteria will be determined during implementation.

## 13. Proposed Future Integration with the Core Backend

The AI and Automation module will be designed for future integration with the JanSetuAI core platform.

### 13.1 Proposed Backend Inputs

The module may receive:

- Authorized citizen profile information.
- Complaint descriptions.
- Location information.
- Secure references to uploaded photographs.
- Preferred language.
- Relevant citizen consent information.

### 13.2 Proposed Module Outputs

The module may provide:

- Consolidated image analysis results.
- Suggested complaint categories.
- Verified authority and portal recommendations.
- Generated complaint drafts.
- Missing information and document checklists.
- Automation status and error information.
- Verified submission acknowledgements when available.

### 13.3 Module Independence

The AI and Automation module should maintain clear responsibilities and minimize unnecessary dependencies on backend implementation details.

### 13.4 Secure Data Exchange

Communication between modules must follow approved authentication, authorization, privacy, and consent requirements.

Only necessary information should be exchanged.

### 13.5 Shared API Contracts

Both developers will collaboratively define API contracts before implementing module integration.

Request formats, response formats, validation rules, and error handling conventions must be mutually agreed upon.

### 13.6 Future Development

The proposed module will be implemented incrementally, tested independently, and integrated with the core platform after appropriate verification.

This document represents an initial technical plan. Final architecture, API contracts, implementation methods, and integration decisions will be established collaboratively through Master Planning.