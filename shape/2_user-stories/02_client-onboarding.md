# User Story: Contact Information Gathering Forms

**As a** prospective client  
**I want** to provide my contact information through a secure form  
**So that** SPG can reach me and begin the onboarding process

## Context
The onboarding process begins with collecting essential contact information. The system must intelligently handle existing contacts to prevent duplicates and unauthorized submissions while providing a smooth user experience.

## Scenarios

### Happy Path
1. User navigates to onboarding form
2. User selects "I want to talk to someone first" or "I'm ready to get started"
3. User enters legal first, middle, and last name
4. User enters preferred name (optional)
5. User enters email address
6. System checks if email exists in Wealthbox
7. If email doesn't exist, system creates new Prospect contact
8. If email exists as Prospect, system allows form to continue
9. User enters phone number
10. User enters residential address
11. User proceeds to next step

### Edge Cases
- What happens if email exists and Contact Type is "Denied Prospect"? (Show error: "We appear to already know you! Please contact sales@sharedprosperitygroup.com for assistance.")
- What happens if email exists and Contact Type is "Client"? (Show error: "We appear to already know you! Please contact sales@sharedprosperitygroup.com for assistance.")
- What happens if email format is invalid? (Show validation error)
- What happens if required fields are missing? (Show validation errors)

## Acceptance Criteria
- [ ] Form collects legal first, middle, and last name
- [ ] Form collects preferred name (optional)
- [ ] Form validates email format
- [ ] System performs email lookup in Wealthbox before any other API activity
- [ ] System creates new Prospect contact if email doesn't exist
- [ ] System allows form continuation if email exists as Prospect
- [ ] System blocks form and shows error if email exists as Denied Prospect or Client
- [ ] Form collects phone number
- [ ] Form collects residential (physical) address
- [ ] All required fields must be completed before proceeding
- [ ] Form data is transmitted securely via HTTPS/TLS to Wealthbox

## Key Screens
- Onboarding form introduction page
- Contact information form step
- Error messages for denied/existing clients

## Questions
- [ ] Should phone number have specific format validation?
- [ ] Should address have address autocomplete/validation?

---

# User Story: Financial Information Gathering Fields

**As a** prospective client  
**I want** to provide my financial information  
**So that** SPG can assess my eligibility and recommend appropriate investment strategies

## Context
Financial information is required for compliance, risk assessment, and account setup. Client notices set proper expectations and reduce support inquiries.

## Scenarios

### Happy Path
1. User completes contact information step
2. User proceeds to financial information step
3. User reads client notices about SPG services, minimums, and transfer process
4. User enters date of birth
5. User enters occupation
6. User enters adjusted gross income
7. User enters liquid net worth
8. User enters net worth
9. User selects current tax filing status (Single, Married Filing Jointly, etc.)
10. User clicks "Next" to proceed
11. System validates all required fields are completed

### Edge Cases
- What happens if user enters invalid date format? (Show validation error)
- What happens if financial values are negative or invalid? (Show validation error)
- What happens if user doesn't read notices? (Notices are prominently displayed)

## Acceptance Criteria
- [ ] Form collects date of birth
- [ ] Form collects occupation
- [ ] Form collects adjusted gross income
- [ ] Form collects liquid net worth
- [ ] Form collects net worth
- [ ] Form collects current tax filing status (dropdown: Single, Married Filing Jointly, Married Filing Separately, Head of Household, Qualifying Surviving Spouse)
- [ ] Client notices are prominently displayed:
  - What SPG Does
  - Custodian vs. Investment Manager
  - Minimum requirements ($25,000 per account, $50,000 household)
  - ACAT vs ACH
  - Like-to-Like Transfers
  - Transfer Timing
- [ ] All required fields must be completed before proceeding
- [ ] Form validates data formats appropriately

## Key Screens
- Financial information form step
- Client notices section

## Questions
- [ ] Should financial fields have minimum/maximum value constraints?
- [ ] Should date of birth have age validation (e.g., must be 18+)?

---

# User Story: Funding Sources Section

**As a** prospective client  
**I want** to specify which accounts I want to transfer to SPG  
**So that** SPG can understand my existing assets and plan the account transfer process

## Context
SPG needs to understand a prospect's existing investment accounts to plan transfers and ensure they meet minimum requirements ($25,000 per account, $50,000 household total).

## Scenarios

### Happy Path
1. User completes financial information step
2. User proceeds to funding sources step
3. User reads client notices about funding requirements
4. User enters first account: custodian name, account type, account number, account value (≥ $25,000), partial/full transfer
5. User clicks "Add Account" to add another row
6. User enters additional accounts
7. System calculates total account value
8. User clicks "Next"
9. System validates total ≥ $50,000
10. System stores funding summary and total in Wealthbox custom fields

### Edge Cases
- What happens if total account value < $50,000? (Show error, prevent proceeding)
- What happens if any individual account value < $25,000? (Show error for that account)
- What happens if user tries to submit without any accounts? (Show validation error)
- What happens if user adds many accounts? (Form remains usable)

## Acceptance Criteria
- [ ] Form displays dynamic table for accounts to transfer
- [ ] Each account row collects: custodian name (alphanumeric), account type (dropdown with 20+ options), account number (alphanumeric), account value (numeric, ≥ $25,000), partial/full transfer (dropdown)
- [ ] "Add Account" button adds new row to table
- [ ] System validates each account value is ≥ $25,000
- [ ] System calculates total of all account values
- [ ] System validates total household value is ≥ $50,000
- [ ] System stores complete funding summary in Wealthbox custom field "Onboarding Funding Summary" (text area, comprehensible format)
- [ ] System stores total in Wealthbox custom field "Onboarding Funding Total" (text field)
- [ ] User cannot proceed if validation fails
- [ ] All required fields must be completed before proceeding

## Key Screens
- Funding sources form step
- Dynamic account table
- Validation error messages

## Questions
- [ ] Should there be a maximum number of accounts that can be added?
- [ ] Should account numbers be masked/partially hidden for security?

---

# User Story: Risk Profile Selection Fields

**As a** prospective client  
**I want** to complete a risk assessment questionnaire  
**So that** SPG can recommend an appropriate investment model that matches my risk tolerance

## Context
Risk assessment is required for regulatory compliance and ensures clients receive suitable investment recommendations. The questionnaire helps SPG understand a client's financial knowledge, goals, and risk tolerance.

## Scenarios

### Happy Path
1. User completes funding sources step
2. User proceeds to risk profile step
3. User answers 6 risk assessment questions:
   - Financial knowledge level (Low/Medium/High)
   - Primary investment goal (Preserve capital/Grow steadily/Maximize growth)
   - Time horizon (Less than 3 years/3-10 years/10+ years)
   - Reaction to 15% drop (Sell/Stay invested uncomfortable/Stay invested or invest more)
   - Preferred scenario (Lower returns with small chance of loss/Moderate returns with occasional losses/Higher returns with frequent large losses)
   - Impact of 30% recession drop (Major impact/Moderate impact/Minimal impact)
4. User clicks "Next"
5. System stores completed questionnaire in Wealthbox custom field

### Edge Cases
- What happens if user doesn't answer all questions? (Show validation error)
- What happens if user selects inconsistent answers? (All answers are valid, no consistency check needed)

## Acceptance Criteria
- [ ] Form displays 6-question risk assessment questionnaire
- [ ] All questions are required and must be answered
- [ ] Questionnaire responses are stored in Wealthbox custom field "Risk Profile Questionnaire" (text area)
- [ ] Stored format is comprehensible and usable for advisor review
- [ ] User cannot proceed until all questions are answered
- [ ] Form includes "Previous" and "Next" buttons

## Key Screens
- Risk profile questionnaire form step

## Questions
- [ ] Should the questionnaire provide any guidance or explanations for each question?
- [ ] Should there be a "Save and continue later" option?

---

# User Story: Model Preferences Selection and Dynamic Disclosures

**As a** prospective client  
**I want** to select my investment model preference  
**So that** SPG can assign the appropriate investment strategy for my account

## Context
Clients can choose their investment model or let SPG recommend one. Self-selection requires acknowledgment that they understand they're choosing their own model, which may differ from SPG's recommendation.

## Scenarios

### Happy Path - Recommended Model
1. User completes risk profile step
2. User proceeds to model selection step
3. User reads model descriptions (Conservative, Moderate, Aggressive, Recommended)
4. User selects "Recommended" from dropdown
5. User clicks "Next"
6. System stores selection in Wealthbox

### Happy Path - Self-Selection
1. User completes risk profile step
2. User proceeds to model selection step
3. User reads model descriptions
4. User selects "Conservative", "Moderate", or "Aggressive" from dropdown
5. System displays checkbox: "I understand I am choosing my own investment model..."
6. User checks the acknowledgment checkbox
7. System displays mini-disclosure about model change restrictions
8. User checks "I understand and agree" checkbox
9. User clicks "Next"
10. System stores selection in Wealthbox

### Edge Cases
- What happens if user selects self-selection but doesn't check acknowledgment? (Show validation error)
- What happens if user doesn't check the mini-disclosure agreement? (Show validation error)

## Acceptance Criteria
- [ ] Form displays model descriptions for Conservative, Moderate, Aggressive, and Recommended
- [ ] Form includes dropdown to select one model
- [ ] If "Recommended" is selected, no additional checkboxes are required
- [ ] If self-selection is made, acknowledgment checkbox is displayed and required
- [ ] Mini-disclosure about model change restrictions is displayed for self-selection
- [ ] "I understand and agree" checkbox is required for self-selection
- [ ] Selection is stored in Wealthbox custom field "Onboarding Model Selection"
- [ ] User cannot proceed until all required fields/checkboxes are completed

## Key Screens
- Model selection form step
- Model descriptions
- Acknowledgment checkboxes (conditional)

## Questions
- [ ] Should the form show which model SPG would recommend based on risk profile?
- [ ] What specific language should be in the mini-disclosure?

---

# User Story: Portfolio Restrictions Field

**As a** prospective client  
**I want** to specify any companies SPG should avoid in my portfolio  
**So that** my investments align with my ethical or personal preferences

## Context
Some clients have ethical or personal reasons to avoid certain companies. While restrictions may impact portfolio performance, SPG accommodates these preferences.

## Scenarios

### Happy Path - With Restrictions
1. User completes model selection step
2. User proceeds to restrictions step
3. User enters company names and/or tickers in text field
4. User clicks "Next"
5. System stores restrictions in Wealthbox custom field

### Happy Path - No Restrictions
1. User completes model selection step
2. User proceeds to restrictions step
3. User leaves field blank (optional)
4. User clicks "Next"
5. System proceeds without storing restrictions

### Edge Cases
- What happens if user enters more than 2,000 characters? (Show validation error, prevent submission)
- What happens if user enters invalid ticker format? (No validation, stored as-is for advisor review)

## Acceptance Criteria
- [ ] Form displays optional text field for portfolio restrictions
- [ ] Field has 2,000 character limit
- [ ] Field accepts company names and/or tickers
- [ ] Restrictions are stored in Wealthbox custom field "Portfolio Restrictions"
- [ ] Field is optional - user can proceed without entering restrictions
- [ ] Form includes "Previous" and "Next" buttons

## Key Screens
- Portfolio restrictions form step

## Questions
- [ ] Should there be any format guidance or examples for entering restrictions?
- [ ] Should the system validate ticker symbols against a database?

---

# User Story: Giving Preferences Selection and Disclosures

**As a** prospective client  
**I want** to specify my charitable giving preferences  
**So that** SPG can align their donations with my values when giving from their revenue

## Context
Charitable giving aligned with client values is a core differentiator for SPG. Clients allocate percentages across 6 categories, which guides (but doesn't control) SPG's donation choices.

## Scenarios

### Happy Path
1. User completes restrictions step
2. User proceeds to giving preferences step
3. User reads 6 charitable giving categories with descriptions
4. User allocates percentages to each category using whole numbers
5. System calculates total as user enters values
6. User ensures total equals 100%
7. User reads disclosure about SPG's donation process and tax implications
8. User checks "I understand and agree" checkbox
9. User clicks "Next"
10. System validates total equals 100%
11. System stores each category percentage in Wealthbox custom fields

### Edge Cases
- What happens if total doesn't equal 100%? (Show validation error, prevent proceeding)
- What happens if user enters decimals? (Show validation error, require whole numbers)
- What happens if user enters negative numbers? (Show validation error)
- What happens if user doesn't check disclosure agreement? (Show validation error)

## Acceptance Criteria
- [ ] Form displays 6 charitable giving categories:
  - Human Well-Being & Health
  - Environmental Sustainability & Animal Welfare
  - Education, Knowledge & Culture
  - Economic Opportunity & Equity
  - Justice, Rights & Governance
  - Humanitarian Response & Peacebuilding
- [ ] Each category has input field for percentage (whole numbers only)
- [ ] System validates total equals exactly 100%
- [ ] System validates all values are whole numbers (no decimals)
- [ ] Disclosure is displayed about SPG's donation process and tax implications
- [ ] "I understand and agree" checkbox is required
- [ ] Each category percentage is stored in corresponding Wealthbox custom field
- [ ] User cannot proceed until total equals 100% and disclosure is acknowledged

## Key Screens
- Giving preferences form step
- Category percentage inputs
- Disclosure and agreement checkbox

## Questions
- [ ] Should the form show a visual representation (pie chart, bar chart) of the allocation?
- [ ] Should there be suggested/default allocations?

---

# User Story: Form Security and Validation

**As a** prospective client  
**I want** my sensitive information to be transmitted securely  
**So that** my personal and financial data is protected from unauthorized access

## Context
Protecting client PII and financial information is critical for regulatory compliance, client trust, and preventing fraud or abuse. All form data must be transmitted securely and never stored in WordPress or other systems.

## Scenarios

### Happy Path
1. User accesses onboarding form via HTTPS
2. User fills out form with sensitive information
3. User submits form
4. System validates all fields
5. System passes CAPTCHA verification
6. System transmits data securely via HTTPS/TLS directly to Wealthbox
7. No sensitive data is stored in WordPress, email, analytics, or logs

### Edge Cases
- What happens if user fails CAPTCHA? (Show error, require retry)
- What happens if form submission fails? (Show error, allow retry without data loss)
- What happens if network connection is lost? (Handle gracefully, preserve form data if possible)
- What happens if malicious input is detected? (Block submission, log security event)

## Acceptance Criteria
- [ ] All form pages are served over HTTPS/TLS
- [ ] All form submissions are transmitted via HTTPS/TLS
- [ ] CAPTCHA or similar defensive measure is implemented and required
- [ ] Comprehensive form field validations are implemented (format, required fields, business rules)
- [ ] Error handling provides clear, user-friendly messages
- [ ] No sensitive data is stored in WordPress database
- [ ] No sensitive data is sent via email
- [ ] No sensitive data is logged in analytics or error tracking
- [ ] No sensitive data is stored in screenshots or ticketing systems (except troubleshooting with written approval)
- [ ] Form includes defensive measures against misuse (rate limiting, CAPTCHA, input sanitization)

## Key Screens
- All onboarding form steps (HTTPS)
- CAPTCHA verification
- Error messages

## Questions
- [ ] Which CAPTCHA solution should be used? (reCAPTCHA, hCaptcha, etc.)
- [ ] What rate limiting thresholds should be implemented?

---

# User Story: Privacy Policy Mandatory Checkbox

**As a** prospective client  
**I want** to acknowledge SPG's privacy policy  
**So that** I understand how my data will be used and provide informed consent

## Context
Legal requirement for data collection and electronic signatures. Users must provide informed consent before SPG processes sensitive information.

## Scenarios

### Happy Path
1. User reaches form introduction page
2. User sees "I want to talk to someone first" and "I'm ready to get started" options
3. User sees mandatory privacy policy checkbox below options
4. User reads privacy policy via link
5. User checks "I have read, understand, and agree with SPG's privacy policy and agree to electronic submission of data" checkbox
6. User selects onboarding path and proceeds

### Edge Cases
- What happens if user tries to proceed without checking box? (Disable form submission, show message)
- What happens if user unchecks box after checking it? (Disable form submission)

## Acceptance Criteria
- [ ] Mandatory privacy policy checkbox is displayed on form introduction page
- [ ] Checkbox text: "I have read, understand, and agree with SPG's privacy policy and agree to electronic submission of data"
- [ ] Checkbox includes link to privacy policy page
- [ ] Form submission is disabled until checkbox is checked
- [ ] Checkbox must remain checked to proceed through entire form
- [ ] Privacy policy page is accessible and clearly explains data usage

## Key Screens
- Form introduction page
- Privacy policy page

## Questions
- [ ] Should the checkbox be required again on final submission, or is once sufficient?
- [ ] Should there be a way to save/download the privacy policy?

---

# User Story: Dual Onboarding Paths

**As a** prospective client  
**I want** to choose how I want to engage with SPG  
**So that** I can either talk to someone first or start the application immediately

## Context
Different prospects have different preferences - some want human interaction before committing, others prefer self-service. Both paths feed into the same Wealthbox workflow.

## Scenarios

### Happy Path - Talk to Someone First
1. User navigates to onboarding form
2. User sees two options: "I want to talk to someone first" and "I'm ready to get started"
3. User selects "I want to talk to someone first"
4. User completes contact information (name, preferred name, email, phone)
5. System performs email de-duplication check
6. User enters "What would you like to find out?" in custom field
7. User passes CAPTCHA
8. User clicks "Submit & Schedule a Meeting"
9. System creates/updates Prospect in Wealthbox
10. User is redirected to Calendly scheduling URL (pre-filled with form data)
11. User receives email with Calendly link

### Happy Path - Ready to Get Started
1. User navigates to onboarding form
2. User selects "I'm ready to get started"
3. User proceeds through full multi-step application form
4. User completes all steps and submits application
5. System creates/updates Prospect in Wealthbox and triggers workflow

### Edge Cases
- What happens if user selects one path but changes mind? (Can navigate back to introduction)
- What happens if email de-duplication blocks user in "talk first" path? (Show same error as full application)

## Acceptance Criteria
- [ ] Form introduction displays two clear options
- [ ] "I want to talk to someone first" path collects: name, preferred name, email, phone, "What would you like to find out?" field
- [ ] "I want to talk to someone first" path includes CAPTCHA and redirects to Calendly
- [ ] "I'm ready to get started" path leads to full multi-step application
- [ ] Both paths perform email de-duplication with same rules
- [ ] Both paths create/update Prospect in Wealthbox
- [ ] Calendly link is pre-filled with form data
- [ ] Calendly link is emailed to user (from Calendly or no-reply@sharedprosperitygroup.com)

## Key Screens
- Form introduction page
- "Talk first" simplified form
- Full application form flow

## Questions
- [ ] What specific Calendly URL structure should be used?
- [ ] Should "talk first" users be able to complete full application later?

---

# User Story: Wealthbox Integration and Workflow Trigger

**As an** SPG administrator  
**I want** onboarding form submissions to automatically create contacts and trigger workflows in Wealthbox  
**So that** client data is captured efficiently and internal review processes begin automatically

## Context
Automating client data capture and workflow triggers reduces manual data entry, ensures consistency, and enables SPG's internal team to review applications promptly.

## Scenarios

### Happy Path
1. User completes and submits onboarding form
2. System validates all form data
3. System authenticates with Wealthbox using personal API access token
4. System performs email lookup in Wealthbox
5. If email doesn't exist, system creates new Contact with Contact Type = "Prospect"
6. If email exists as Prospect, system updates existing Contact
7. System upserts all form data to Wealthbox Contact resource and custom fields
8. System triggers "Client Onboarding" workflow in Wealthbox
9. System assigns workflow to appropriate team member
10. System confirms successful submission to user

### Edge Cases
- What happens if Wealthbox API is unavailable? (Show error, queue for retry, don't lose data)
- What happens if API authentication fails? (Log error, alert administrators, show generic error to user)
- What happens if custom field doesn't exist in Wealthbox? (Handle gracefully, log warning)
- What happens if workflow trigger fails? (Log error, alert administrators, contact may still be created)

## Acceptance Criteria
- [ ] System integrates with Wealthbox API using personal API access token
- [ ] API credentials are stored securely (not hard-coded, least-privilege access)
- [ ] System performs email lookup before creating/updating contact
- [ ] System creates new Contact with Contact Type = "Prospect" if email doesn't exist
- [ ] System updates existing Contact if email exists as Prospect
- [ ] System upserts all form data to appropriate Wealthbox fields (standard and custom)
- [ ] System triggers "Client Onboarding" workflow upon successful submission
- [ ] System handles API errors gracefully with appropriate user messaging
- [ ] All API calls are logged for troubleshooting (without sensitive data)
- [ ] System retries failed API calls with exponential backoff

## Key Screens
- Form submission confirmation
- Error messages (if API fails)

## Questions
- [ ] What is the exact Wealthbox API endpoint structure for contacts and workflows?
- [ ] Should there be a manual retry mechanism for failed submissions?
- [ ] What is the workflow assignment logic?

---

# User Story: Wealthbox Account Creation and Login Provisioning

**As a** prospective client  
**I want** my dashboard login credentials to be created automatically  
**So that** I can access my client portal once my account is approved and transfers are initiated

## Context
Seamless transition from prospect to authenticated client requires automatic credential creation. Secure first-login flow ensures password is never transmitted insecurely.

## Scenarios

### Happy Path
1. User successfully submits onboarding application
2. System creates Contact in Wealthbox
3. System silently creates dashboard login credentials (user ID = email)
4. System implements secure first-login password creation flow
5. Advisor reviews and approves application
6. Transfers are initiated
7. Advisor emails client with login information
8. Client receives email with login instructions
9. Client clicks login link and is prompted to create password
10. Client creates password and gains access to dashboard

### Edge Cases
- What happens if credential creation fails? (Log error, alert administrators, allow manual creation)
- What happens if user tries to login before receiving email? (Show appropriate message)
- What happens if first-login link expires? (Generate new link, send new email)
- What happens if email delivery fails? (Retry, alert administrators)

## Acceptance Criteria
- [ ] System creates dashboard login credentials upon successful application submission
- [ ] User ID is set to client's email address
- [ ] Secure first-login password creation flow is implemented (password never transmitted)
- [ ] Credentials are stored securely with appropriate encryption
- [ ] First-login link/token is generated with expiration
- [ ] Advisor can retrieve and email login information to client
- [ ] Email includes clear instructions for first login
- [ ] First-login flow requires password creation before access
- [ ] Password meets security requirements (length, complexity)

## Key Screens
- First-login password creation page
- Login page
- Email template for login information

## Questions
- [ ] What should the password requirements be? (length, complexity)
- [ ] How long should first-login links be valid?
- [ ] Should there be a way for clients to request new login information?

---

# User Story: Application Submission Metadata

**As an** SPG administrator  
**I want** to capture marketing attribution and additional context from prospects  
**So that** I can analyze marketing effectiveness and understand prospect needs better

## Context
Understanding how prospects discover SPG and capturing additional context helps optimize marketing spend and provides valuable information during application review.

## Scenarios

### Happy Path
1. User completes all onboarding form steps
2. User reaches final submission step
3. User selects "How did you find us?" from dropdown (Word of Mouth, Our Website, YouTube, LinkedIn, Instagram, Reddit, Google, ChatGPT or Similar, Email Newsletter, TV Commercial, Radio, Other)
4. User optionally enters "Anything else you'd like us to know?" (up to 2,000 characters)
5. User clicks "Submit Application"
6. System stores both fields in Wealthbox
7. System shows submission confirmation

### Edge Cases
- What happens if user doesn't select "How did you find us?" (Required field, show validation)
- What happens if "Anything else" exceeds 2,000 characters? (Show validation error, prevent submission)

## Acceptance Criteria
- [ ] Form includes "How did you find us?" dropdown with all specified options
- [ ] "How did you find us?" is a required field
- [ ] Form includes optional "Anything else you'd like us to know?" text field
- [ ] "Anything else" field has 2,000 character limit
- [ ] Both fields are stored in Wealthbox (standard field and custom field "Miscellaneous Onboarding Info")
- [ ] User cannot submit without selecting "How did you find us?"

## Key Screens
- Final submission step of onboarding form

## Questions
- [ ] Should "Other" option have a follow-up text field for specification?
- [ ] Should marketing attribution data be aggregated in a dashboard?
