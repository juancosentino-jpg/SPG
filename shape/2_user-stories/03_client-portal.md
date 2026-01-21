# User Story: Password-Based Authentication

**As an** authenticated client  
**I want** to log in to my client portal with email and password  
**So that** I can securely access my dashboard and account information

## Context
Secure access control is essential for the client portal. Traditional email/password authentication with secure first-login flow ensures credentials are never transmitted insecurely.

## Scenarios

### Happy Path - First Login
1. Client receives login credentials email from advisor
2. Client clicks login link or navigates to login page
3. Client enters email address
4. System recognizes first login and prompts for password creation
5. Client creates password meeting security requirements
6. Client is logged in and redirected to dashboard

### Happy Path - Subsequent Logins
1. Client navigates to login page
2. Client enters email and password
3. System authenticates credentials
4. Client is logged in and redirected to dashboard

### Happy Path - Password Reset
1. Client clicks "Forgot password?" on login page
2. Client enters email address
3. System sends password reset email with secure link
4. Client clicks link and creates new password
5. Client is logged in

### Edge Cases
- What happens if credentials are incorrect? (Show generic error message)
- What happens if account doesn't exist? (Show generic error message)
- What happens if password reset link expires? (Show error, allow new request)
- What happens if user is already logged in? (Redirect to dashboard)

## Acceptance Criteria
- [ ] Login page accepts email and password
- [ ] First-login flow requires password creation (password never transmitted)
- [ ] Password meets security requirements (to be defined)
- [ ] Password reset functionality is available
- [ ] Password reset links expire after set period (to be defined)
- [ ] Authentication errors are generic (don't reveal if email exists)
- [ ] Successful login redirects to dashboard
- [ ] Session management is secure (appropriate timeout, secure cookies)

## Key Screens
- Login page
- First-login password creation page
- Password reset request page
- Password reset page

## Questions
- [ ] What are the password requirements? (length, complexity, expiration)
- [ ] How long should password reset links be valid?
- [ ] Should there be account lockout after failed attempts?
- [ ] What is the session timeout duration?

---

# User Story: Multi-Factor Authentication (2FA)

**As an** authenticated client  
**I want** to enable multi-factor authentication  
**So that** my account has an additional layer of security protecting my financial information

## Context
2FA provides additional security for client accounts, protecting sensitive financial information and account access from unauthorized users.

## Scenarios

### Happy Path - Enable 2FA
1. Client logs into dashboard
2. Client navigates to account settings
3. Client enables 2FA
4. Client scans QR code or enters setup key
5. Client enters verification code from authenticator app
6. System verifies code and enables 2FA
7. Client sees confirmation

### Happy Path - Login with 2FA
1. Client enters email and password
2. System prompts for 2FA code
3. Client enters code from authenticator app
4. System verifies code
5. Client is logged in

### Edge Cases
- What happens if client loses access to authenticator? (Recovery codes, support contact)
- What happens if 2FA code is incorrect? (Show error, allow retry)
- What happens if client doesn't have 2FA enabled? (Standard login)

## Acceptance Criteria
- [ ] 2FA can be enabled in account settings
- [ ] 2FA setup uses TOTP (Time-based One-Time Password) standard
- [ ] QR code and setup key are provided for authenticator apps
- [ ] 2FA is optional (not required for all users)
- [ ] Login flow prompts for 2FA code when enabled
- [ ] Recovery codes are generated and provided
- [ ] 2FA can be disabled (with appropriate security verification)

## Key Screens
- Account settings page
- 2FA setup page
- Login page (with 2FA prompt)

## Questions
- [ ] Should 2FA be required for Prosperity Circle clients?
- [ ] What recovery options should be available?
- [ ] Should SMS be an option in addition to authenticator apps?

---

# User Story: Dynamic Prosperity Circle Avatar Component

**As an** authenticated Prosperity Circle client  
**I want** to see my Prosperity Circle avatar on my dashboard  
**So that** I feel recognized as a premium client tier

## Context
Visual recognition for premium client tier enhances perceived value and client satisfaction. The avatar should be visually appealing and clearly indicate Prosperity Circle status.

## Scenarios

### Happy Path - Prosperity Circle Client
1. Client logs into dashboard
2. System retrieves client data from Wealthbox
3. System checks "Prosperity Circle" custom field
4. System determines client is Prosperity Circle member
5. System displays Prosperity Circle avatar in dashboard
6. Avatar is visually appealing, earth/eco/optimism themed with "PC" or "Prosperity Circle" designation

### Happy Path - Regular Client
1. Client logs into dashboard
2. System retrieves client data from Wealthbox
3. System checks "Prosperity Circle" custom field
4. System determines client is not Prosperity Circle member
5. System does not display avatar

### Edge Cases
- What happens if Wealthbox API fails to retrieve custom field? (Don't show avatar, log error)
- What happens if custom field value is unclear? (Default to not showing avatar)

## Acceptance Criteria
- [ ] System retrieves "Prosperity Circle" custom field from Wealthbox Contact resource
- [ ] Avatar is displayed if client is Prosperity Circle member
- [ ] Avatar is not displayed if client is not Prosperity Circle member
- [ ] Avatar is visually appealing and earth/eco/optimism themed
- [ ] Avatar includes "PC" or "Prosperity Circle" designation
- [ ] Avatar is appropriately sized and positioned on dashboard

## Key Screens
- Client dashboard (with conditional avatar display)

## Questions
- [ ] What specific design should the avatar have?
- [ ] Where should the avatar be positioned on the dashboard?
- [ ] Should the avatar be clickable/interactive?

---

# User Story: Portfolio Section with Altruist Deep Links

**As an** authenticated client  
**I want** to access my portfolio management functions through deep links to Altruist  
**So that** I can manage my investments seamlessly without leaving the SPG dashboard

## Context
Primary value proposition - enables clients to manage their investments through integrated custodian platform. Deep links provide seamless experience while maintaining security and proper authentication.

## Scenarios

### Happy Path
1. Client logs into dashboard
2. Client views "My Portfolio" section
3. Client sees list of portfolio management options:
   - Check Portfolio Balances
   - Add/Withdraw Funds
   - Update Beneficiaries
   - Check Performance
   - Statements & Tax Documents
   - Update Contact Information
4. Client clicks on desired option
5. System opens deep link to Altruist (in new tab or embedded)
6. Client completes action in Altruist
7. Client returns to SPG dashboard

### Edge Cases
- What happens if Altruist deep link is broken? (Show error, log issue, contact support)
- What happens if Altruist requires additional authentication? (Altruist handles this)
- What happens if client doesn't have Altruist account yet? (Show appropriate message)

## Acceptance Criteria
- [ ] Dashboard displays "My Portfolio" section with all specified options
- [ ] Each option has functional deep link to Altruist
- [ ] All deep links are tested for functionality
- [ ] Deep links follow predictable and repeatable URL structure
- [ ] Deep links maintain proper authentication/authorization
- [ ] Links open appropriately (new tab, embedded, or same window based on UX)
- [ ] Error handling for broken links is implemented

## Key Screens
- Client dashboard (My Portfolio section)
- Altruist pages (via deep links)

## Questions
- [ ] What is the exact Altruist deep link URL structure?
- [ ] Should links open in new tabs or embedded iframes?
- [ ] How should we handle Altruist authentication requirements?

---

# User Story: Uplift Statistics Section

**As an** authenticated client  
**I want** to see firm-wide charitable giving impact and compare my preferences  
**So that** I can understand the collective impact of SPG's charitable model and see how my values align with other clients

## Context
Core differentiator - shows tangible impact of SPG's charitable giving model and allows clients to see how their preferences compare to firm-wide trends. This reinforces SPG's mission and client engagement.

## Scenarios

### Happy Path
1. Client logs into dashboard
2. Client views "Firm Uplift Statistics" section
3. Client sees "What has SPG given?" with cumulative giving by category
4. Client sees "What do SPG clients currently prefer?" bar chart showing:
   - Firm aggregate giving preferences
   - Client's own preference bars for comparison
5. Client sees "Nonprofits We're Supporting" with logos/avatars of current 501(c)(3) recipients
6. Client sees "Big Boost Month" banner with countdown to next recipient reveal and last recipient information
7. Content is current and updated monthly

### Edge Cases
- What happens if Wealthbox API fails to retrieve client preferences? (Show firm stats only, log error)
- What happens if WordPress content update fails? (Show cached/last known data, log error)
- What happens if no nonprofits are currently being supported? (Show appropriate message)

## Acceptance Criteria
- [ ] Dashboard displays "Firm Uplift Statistics" section
- [ ] "What has SPG given?" shows cumulative giving by category (WordPress managed, updated monthly)
- [ ] "What do SPG clients currently prefer?" shows bar chart with:
  - Firm aggregate giving preferences (calculated from all clients)
  - Client's personal preferences for comparison (retrieved from Wealthbox API)
- [ ] "Nonprofits We're Supporting" displays logos/avatars of current recipients (WordPress managed, updated monthly)
- [ ] "Big Boost Month" banner shows countdown and last recipient information
- [ ] Personal preferences are retrieved programmatically from Wealthbox API
- [ ] Firm statistics are updated monthly via WordPress content management
- [ ] Charts and visualizations are clear and easy to understand

## Key Screens
- Client dashboard (Uplift Statistics section)

## Questions
- [ ] What charting library should be used for bar charts?
- [ ] How should aggregate preferences be calculated? (weighted by account size, simple average?)
- [ ] What is the exact update schedule and process for WordPress content?

---

# User Story: Educational and Supporting Content

**As an** authenticated client  
**I want** to access educational resources and marketing materials  
**So that** I can learn more about investing and SPG's services at my own pace

## Context
Supports client education and reduces support burden while demonstrating SPG's expertise and value. Self-service learning resources enhance client engagement.

## Scenarios

### Happy Path
1. Client logs into dashboard
2. Client navigates to "Education Hub" section
3. Client sees embedded YouTube playlists
4. Client can browse and watch educational videos
5. Client sees PDF marketing/educational pieces library
6. Client can view or download PDFs
7. Client learns about investing topics and SPG services

### Edge Cases
- What happens if YouTube embed fails? (Show error, provide direct link)
- What happens if PDF is unavailable? (Show error, log issue)
- What happens if content is outdated? (Content management process handles this)

## Acceptance Criteria
- [ ] Dashboard includes "Education Hub" section
- [ ] YouTube playlists are embedded and functional
- [ ] PDF library is accessible with view/download functionality
- [ ] Content is organized and easy to navigate
- [ ] Content is kept current and relevant
- [ ] All embedded content loads properly

## Key Screens
- Client dashboard (Education Hub section)
- PDF viewer/download

## Questions
- [ ] What specific YouTube playlists should be embedded?
- [ ] What PDFs should be included in the initial library?
- [ ] Should there be categories or search functionality for educational content?

---

# User Story: Update Risk Profile & Portfolio Model

**As an** authenticated client  
**I want** to update my risk profile and portfolio model  
**So that** I can adjust my investment approach as my circumstances or preferences change

## Context
Allows clients to adjust their investment approach as circumstances change, maintaining engagement and satisfaction. Updates require appropriate validations and disclosures.

## Scenarios

### Happy Path - Update Risk Profile
1. Client logs into dashboard
2. Client navigates to "Update Risk Profile & Portfolio Model" section
3. Client views current risk profile
4. Client completes updated risk profile questionnaire
5. Client submits updated profile
6. System validates all questions are answered
7. System stores updated profile in Wealthbox
8. Client sees confirmation

### Happy Path - Update Portfolio Model
1. Client logs into dashboard
2. Client navigates to "Update Risk Profile & Portfolio Model" section
3. Client views current model selection
4. Client selects new model (or keeps current)
5. If self-selecting, client acknowledges understanding
6. Client submits update
7. System stores updated model in Wealthbox
8. System may trigger advisor review workflow
9. Client sees confirmation

### Edge Cases
- What happens if client requests multiple model changes in short time? (Show disclosure, may require advisor contact)
- What happens if Wealthbox API fails? (Show error, allow retry)
- What happens if client doesn't complete all required fields? (Show validation errors)

## Acceptance Criteria
- [ ] Dashboard includes "Update Risk Profile & Portfolio Model" section
- [ ] Clients can view current risk profile and model
- [ ] Clients can complete updated risk profile questionnaire (same as onboarding)
- [ ] Clients can select updated portfolio model
- [ ] Self-selection requires acknowledgment (if applicable)
- [ ] Appropriate disclosures are shown about model change restrictions
- [ ] Updates are stored in Wealthbox custom fields
- [ ] System may trigger advisor review workflow for model changes
- [ ] Confirmation is shown after successful update

## Key Screens
- Client dashboard (Update Risk Profile & Portfolio Model section)
- Risk profile questionnaire form
- Model selection form

## Questions
- [ ] Should model changes require advisor approval before implementation?
- [ ] What is the threshold for "multiple changes in short time"?
- [ ] Should there be a cooldown period between model changes?

---

# User Story: Update Giving Survey

**As an** authenticated client  
**I want** to update my charitable giving preferences  
**So that** my preferences stay aligned with my evolving values

## Context
Enables clients to evolve their charitable priorities over time, maintaining alignment with their values. Validation ensures percentages total 100% using whole numbers.

## Scenarios

### Happy Path
1. Client logs into dashboard
2. Client navigates to "Update Giving Survey" section
3. Client views current giving preferences
4. Client updates percentages for one or more categories
5. System calculates total as client enters values
6. Client ensures total equals 100%
7. Client reads disclosure about SPG's donation process
8. Client checks "I understand and agree" checkbox
9. Client submits update
10. System validates total equals 100%
11. System stores updated preferences in Wealthbox
12. Client sees confirmation

### Edge Cases
- What happens if total doesn't equal 100%? (Show validation error, prevent submission)
- What happens if client enters decimals? (Show validation error, require whole numbers)
- What happens if Wealthbox API fails? (Show error, allow retry)

## Acceptance Criteria
- [ ] Dashboard includes "Update Giving Survey" section
- [ ] Clients can view current giving preferences
- [ ] Clients can update percentages for all 6 categories
- [ ] System validates total equals exactly 100%
- [ ] System validates all values are whole numbers (no decimals)
- [ ] Disclosure is displayed about SPG's donation process
- [ ] "I understand and agree" checkbox is required
- [ ] Updated preferences are stored in Wealthbox custom fields
- [ ] Confirmation is shown after successful update

## Key Screens
- Client dashboard (Update Giving Survey section)
- Giving preferences update form

## Questions
- [ ] Should there be a limit on how frequently clients can update preferences?
- [ ] Should updates trigger any notifications to advisors?

---

# User Story: News & Announcements Section

**As an** authenticated client  
**I want** to see SPG news and announcements  
**So that** I stay informed about firm updates and important information

## Context
Maintains communication and engagement with clients between advisor interactions. Keeps clients informed about firm news, market updates, and other relevant information.

## Scenarios

### Happy Path
1. Client logs into dashboard
2. Client views right sidebar
3. Client sees "News & Announcements" section
4. Client reads current news items
5. Client clicks on announcement for more details (if applicable)
6. Client stays informed about SPG updates

### Edge Cases
- What happens if there are no current announcements? (Show "No announcements at this time" or hide section)
- What happens if announcement content is very long? (Show preview with "read more" option)

## Acceptance Criteria
- [ ] Dashboard right sidebar includes "News & Announcements" section
- [ ] Announcements are displayed in readable format
- [ ] Announcements are kept current and relevant
- [ ] Section handles empty state gracefully
- [ ] Content is manageable through WordPress or similar CMS

## Key Screens
- Client dashboard (right sidebar with News & Announcements)

## Questions
- [ ] How should announcements be managed? (WordPress, separate CMS, manual updates?)
- [ ] Should there be categories or filtering for announcements?
- [ ] Should clients be able to mark announcements as read?

---

# User Story: Support Contact Information

**As an** authenticated client  
**I want** to easily access support contact information  
**So that** I can quickly reach out when I need assistance

## Context
Easy access to support channels reduces friction when clients need assistance. Different contact information for Prosperity Circle clients provides appropriate tiered support.

## Scenarios

### Happy Path - Regular Client
1. Client logs into dashboard
2. Client views right sidebar
3. Client sees "Need Help?" section with:
   - Phone: 503-343-9909
   - Client Support: clients@sharedprosperitygroup.com
4. Client can click to call or email

### Happy Path - Prosperity Circle Client
1. Prosperity Circle client logs into dashboard
2. Client views right sidebar
3. Client sees "Need Help?" section with:
   - Phone: 503-343-9909
   - Client Support: clients@sharedprosperitygroup.com
   - Financial Planning Support: pc@sharedprosperitygroup.com
4. Client can click to call or email

### Edge Cases
- What happens if contact information needs to be updated? (Content management handles this)

## Acceptance Criteria
- [ ] Dashboard right sidebar includes "Need Help?" section
- [ ] Section displays phone number: 503-343-9909
- [ ] Section displays Client Support email: clients@sharedprosperitygroup.com
- [ ] Section conditionally displays Financial Planning Support email: pc@sharedprosperitygroup.com for Prosperity Circle clients
- [ ] Contact information is clickable (phone links, email mailto links)
- [ ] Contact information is kept current

## Key Screens
- Client dashboard (right sidebar with Need Help section)

## Questions
- [ ] Should there be specific support hours displayed?
- [ ] Should there be a contact form in addition to direct contact methods?

---

# User Story: Personalized Greeting

**As an** authenticated client  
**I want** to see a personalized greeting on my dashboard  
**So that** I feel valued and recognized as an individual

## Context
Personalization enhances user experience and makes clients feel valued. Simple personalization like using the client's nickname creates a more welcoming experience.

## Scenarios

### Happy Path
1. Client logs into dashboard
2. System retrieves client data from Wealthbox
3. System extracts nickname (preferred name) from Contact resource
4. System displays "Hi [Nickname]," in dashboard header
5. Client sees personalized greeting

### Edge Cases
- What happens if nickname is not available? (Use first name or "Hi there,")
- What happens if Wealthbox API fails? (Show generic greeting, log error)

## Acceptance Criteria
- [ ] Dashboard header displays personalized greeting
- [ ] Greeting uses nickname (preferred name) from Wealthbox Contact resource
- [ ] Greeting format: "Hi [Nickname],"
- [ ] System handles missing nickname gracefully (fallback to first name or generic)
- [ ] Greeting is retrieved from Wealthbox API on each dashboard load

## Key Screens
- Client dashboard (header with personalized greeting)

## Questions
- [ ] What should the fallback greeting be if nickname is unavailable?
- [ ] Should the greeting be cached or retrieved fresh each time?

---

# User Story: Behind-the-Scenes Dashboard Data Updates

**As an** SPG administrator  
**I want** dashboard content to update automatically  
**So that** clients always see current, accurate information about SPG's charitable impact

## Context
Ensures dashboard displays current, accurate information about SPG's charitable impact and client preferences. Updates may be triggered by WordPress content changes or scheduled processes.

## Scenarios

### Happy Path - WordPress Content Update
1. Administrator updates giving statistics in WordPress
2. System detects content change
3. System updates dashboard data (cumulative giving, past month giving, aggregate preferences, charity logos)
4. Clients see updated information on next dashboard load

### Happy Path - Scheduled Update
1. Scheduled process runs (e.g., monthly)
2. System calculates aggregate giving preferences from all clients via Wealthbox API
3. System updates dashboard data
4. Clients see updated information

### Edge Cases
- What happens if update process fails? (Log error, alert administrators, use cached data)
- What happens if Wealthbox API is unavailable during update? (Retry with exponential backoff, use cached data)

## Acceptance Criteria
- [ ] System updates cumulative giving statistics (WordPress managed or calculated)
- [ ] System updates past month giving statistics
- [ ] System calculates and updates aggregate percentage interest across all clients
- [ ] System updates charity logos and identification
- [ ] Updates are triggered by WordPress content changes or scheduled processes
- [ ] Update failures are logged and administrators are alerted
- [ ] System gracefully handles update failures (uses cached data when appropriate)

## Key Screens
- Behind-the-scenes (no user-facing screens, but affects dashboard display)

## Questions
- [ ] What is the exact update schedule? (real-time, hourly, daily, monthly?)
- [ ] How should aggregate preferences be calculated? (weighted, simple average?)
- [ ] What is the caching strategy for dashboard data?
