# Product Requirements Document - Shared Prosperity Group Website & Client Portal

## Brief Product Overview
Shared Prosperity Group (SPG) requires two complementary digital experiences to support their financial advisory business: (1) a public-facing marketing website with integrated client onboarding application flow, and (2) a secure authenticated client portal providing dashboards, educational content, and account management. The solution enables SPG to communicate their mission and value proposition, streamline client onboarding through secure Wealthbox integration, and provide ongoing client engagement through personalized dashboards showing portfolio performance and charitable giving impact. The platform must prioritize security, scalability, and user experience while supporting fast-to-market launch needs and future growth.

## Objectives
1. **Launch Modern Marketing Website**: Deliver a high-performing, responsive marketing website that clearly communicates SPG's mission, value proposition, and offerings, with flexible CMS capabilities for content management and evolution.
2. **Enable Secure Client Onboarding**: Provide a user-friendly, secure onboarding experience that gathers application and giving preference information, validates prospects, and seamlessly integrates with Wealthbox to trigger internal workflows for reviews and approvals.
3. **Deliver Authenticated Client Portal**: Build a secure client portal that provides authenticated users with access to personalized dashboards, portfolio management deep links, giving impact statistics, educational content, and account-related functionality.
4. **Establish Scalable Technical Foundation**: Create a scalable technical architecture aligned with SPG's long-term product vision, supporting future growth and iteration while maintaining security and performance standards.
5. **Integrate with Wealthbox**: Seamlessly integrate with Wealthbox API to streamline onboarding, client data capture, client dashboards, and workflow automation without storing sensitive data in WordPress or other systems.

## End Users
- **Primary User Persona - Prospective Clients**: Individuals seeking financial advisory services who discover SPG through marketing channels. They need to understand SPG's value proposition, complete a secure onboarding application, and potentially schedule a consultation. They may have varying levels of financial knowledge and require clear guidance through the application process.
- **Secondary User Persona - Authenticated Clients**: Existing SPG clients who need secure access to their portfolio information, giving impact statistics, educational resources, and account management tools. They require personalized dashboards showing their investment performance, charitable giving preferences, and comparison to firm-wide statistics.
- **Tertiary User Persona - SPG Administrators**: Internal SPG staff who need to manage website content through a flexible CMS, review client applications, and ensure the platform operates securely and efficiently.

## Approach Overview
The solution consists of two integrated but distinct systems: (1) a WordPress-based marketing website hosted on WPEngine (or similar) with component-based CMS capabilities, and (2) a secure client portal application hosted on Heroku (or similar PaaS) that handles authentication, dashboards, and Wealthbox API integration. The onboarding flow is embedded within the marketing website but securely transmits data directly to Wealthbox via HTTPS/TLS without storing sensitive information in WordPress. The client portal authenticates users via email/password (with optional passwordless future consideration), retrieves client data from Wealthbox, and provides personalized dashboards with deep links to Altruist for portfolio management. All systems use Cloudflare for DNS and CDN, implement HTTPS/TLS encryption, and follow security best practices including CAPTCHA protection, secure credential management, and defensive measures against misuse.

## Feature List

### Marketing Website Features

1. **Responsive Website Pages**
   - Description: Design and build responsive website pages within WordPress CMS including Home, About, Contact, Uplift, Blog Index, Blog Show, and Privacy Policy pages. Includes up to 2 rounds of design revisions prior to development.
   - Priority: High
   - Why it matters: Core marketing presence that communicates SPG's brand, mission, and value proposition to prospective clients.

2. **Reusable Website Components & Flexible Templates**
   - Description: Build reusable website components and flexible templates in WordPress CMS to enable content management and future evolution without developer intervention.
   - Priority: High
   - Why it matters: Enables SPG to manage and evolve website content independently, reducing ongoing maintenance costs and supporting agile content strategy.

3. **SEO, Accessibility, and Performance Optimizations**
   - Description: Implement SEO best practices, WCAG accessibility standards, and performance optimizations (image optimization, lazy loading, caching, etc.) to ensure the website ranks well, is accessible to all users, and loads quickly.
   - Priority: High
   - Why it matters: Critical for discoverability, user experience, and meeting legal accessibility requirements while supporting fast page loads that reduce bounce rates.

4. **Analytics Integration and Basic Configuration**
   - Description: Integrate analytics platform (e.g., Google Analytics) with basic configuration for tracking page views, user behavior, and conversion events.
   - Priority: Medium
   - Why it matters: Enables data-driven decision making about content strategy, user experience improvements, and marketing effectiveness.

5. **Branding and Design Direction Artifacts**
   - Description: Deliver design guidelines, visual direction (colors, typography), and brand assets that establish the visual language for both website and portal.
   - Priority: High
   - Why it matters: Ensures consistent brand experience across all digital touchpoints and provides foundation for future design work.

### Client Onboarding Features

6. **Contact Information Gathering Forms**
   - Description: Multi-step form collecting legal name, preferred name, email (with de-duplication logic), phone number, and residential address. Includes email lookup validation and contact creation/update logic based on Wealthbox Contact Type (Prospect, Denied Prospect, Client).
   - Priority: High
   - Why it matters: Captures essential client information and prevents duplicate or unauthorized submissions through intelligent de-duplication and validation.

7. **Financial Information Gathering Fields**
   - Description: Form section collecting date of birth, occupation, adjusted gross income, liquid net worth, net worth, and current tax filing status. Includes client notices about SPG services, custodian vs. investment manager distinction, minimum account requirements ($25,000 per account, $50,000 household total), and transfer information.
   - Priority: High
   - Why it matters: Required information for compliance, risk assessment, and account setup. Client notices set proper expectations and reduce support inquiries.

8. **Funding Sources Section**
   - Description: Dynamic table allowing prospects to add multiple accounts for transfer, including custodian name, account type (dropdown with 20+ options), account number, account value (minimum $25,000), and partial/full transfer selection. Validates total household value ≥ $50,000. Stores summary and total in Wealthbox custom fields.
   - Priority: High
   - Why it matters: Enables SPG to understand client's existing assets and plan account transfers. Minimum validation ensures prospects meet SPG's requirements before proceeding.

9. **Risk Profile Selection Fields**
   - Description: Risk assessment questionnaire with 6 questions covering financial knowledge, investment goals, time horizon, risk tolerance, and impact of losses. Stores completed questionnaire in Wealthbox custom field.
   - Priority: High
   - Why it matters: Required for regulatory compliance and appropriate model assignment. Ensures clients receive suitable investment recommendations.

10. **Model Preferences Selection and Dynamic Disclosures**
    - Description: Dropdown allowing selection of Conservative, Moderate, Aggressive, or Recommended model. Includes checkbox for self-selection acknowledgment (if not Recommended) and mini-disclosure about model change restrictions. Stores selection in Wealthbox custom field.
    - Priority: High
    - Why it matters: Captures client investment model preference with appropriate disclosures. Recommended option allows advisor discretion while self-selection requires acknowledgment.

11. **Portfolio Restrictions Field**
    - Description: Optional text field (2,000 character limit) for clients to specify companies or tickers SPG should avoid purchasing. Stores in Wealthbox custom field.
    - Priority: Medium
    - Why it matters: Allows clients to express ethical or personal investment restrictions, though may impact portfolio performance.

12. **Giving Preferences Selection and Disclosures**
    - Description: Survey with 6 charitable giving categories (Human Well-Being & Health, Environmental Sustainability & Animal Welfare, Education Knowledge & Culture, Economic Opportunity & Equity, Justice Rights & Governance, Humanitarian Response & Peacebuilding) requiring percentage allocation totaling 100% using whole numbers only. Includes disclosure about SPG's donation process and tax implications. Stores each category percentage in Wealthbox custom fields.
    - Priority: High
    - Why it matters: Core differentiator for SPG - enables personalized charitable giving aligned with client values. Required for dashboard giving impact features.

13. **Form Security and Validation**
    - Description: HTTPS/TLS encryption, comprehensive form field validations, error handling, CAPTCHA or similar defensive measures against misuse, and secure transmission directly to Wealthbox without storing sensitive data in WordPress, email, analytics, or logs.
    - Priority: High
    - Why it matters: Critical for protecting client PII and financial information, meeting regulatory requirements, and preventing fraud or abuse.

14. **Privacy Policy Mandatory Checkbox**
    - Description: Mandatory checkbox requiring users to read, understand, and agree with SPG's privacy policy and agree to electronic submission of data. Must be checked before form submission. Includes link to privacy policy.
    - Priority: High
    - Why it matters: Legal requirement for data collection and electronic signatures. Ensures informed consent before processing sensitive information.

15. **Dual Onboarding Paths**
    - Description: Two entry points - "I want to talk to someone first" (schedules Calendly meeting) and "I'm ready to get started" (full application). Both paths include contact information collection and de-duplication logic.
    - Priority: High
    - Why it matters: Accommodates different prospect preferences - some want human interaction first, others prefer self-service. Both paths feed into same Wealthbox workflow.

16. **Wealthbox Integration and Workflow Trigger**
    - Description: API-based integration that upserts contact data into Wealthbox, sets Contact Type to "Prospect", populates all custom fields, and triggers "Client Onboarding" workflow for review and approval. Uses personal API access token authentication.
    - Priority: High
    - Why it matters: Automates client data capture and internal workflow, reducing manual data entry and ensuring consistent process.

17. **Wealthbox Account Creation and Login Provisioning**
    - Description: Silently creates sharedprosperitygroup.com dashboard login credentials (user ID = email) upon successful application submission. Implements secure first-login password creation flow. Credentials emailed by advisor after transfers initiated.
    - Priority: High
    - Why it matters: Enables seamless transition from prospect to authenticated client. Secure first-login flow ensures password is never transmitted insecurely.

18. **Application Submission Metadata**
    - Description: Captures "How did you find us?" dropdown and optional "Anything else you'd like us to know?" text field (2,000 character limit) for marketing attribution and additional context.
    - Priority: Medium
    - Why it matters: Enables marketing effectiveness analysis and captures additional prospect context that may be useful during review.

### Client Portal Features

19. **Password-Based Authentication**
    - Description: Traditional email and password authentication with secure password creation on first login. Optionality to consider passwordless flows in future. Includes password reset functionality.
    - Priority: High
    - Why it matters: Secure access control for authenticated client portal. First-login flow ensures credentials are never transmitted insecurely.

20. **Multi-Factor Authentication (2FA)**
    - Description: Support for multi-factor authentication to enhance security for client accounts.
    - Priority: Medium
    - Why it matters: Additional security layer protecting client financial information and account access.

21. **Dynamic Prosperity Circle Avatar Component**
    - Description: Conditional display of Prosperity Circle avatar for higher net worth clients (based on Wealthbox custom field). Avatar should be visually appealing, earth/eco/optimism themed with "PC" or "Prosperity Circle" designation.
    - Priority: Medium
    - Why it matters: Visual recognition for premium client tier, enhancing perceived value and client satisfaction.

22. **Portfolio Section with Altruist Deep Links**
    - Description: Dashboard section providing deep links to Altruist for portfolio management: Check Portfolio Balances, Add/Withdraw Funds, Update Beneficiaries, Check Performance, Statements & Tax Documents, Update Contact Information. All links must be tested for functionality.
    - Priority: High
    - Why it matters: Primary value proposition - enables clients to manage their investments through integrated custodian platform. Deep links provide seamless experience.

23. **Uplift Statistics Section**
    - Description: Dashboard section showing firm-wide charitable giving impact: cumulative giving by category, current firm aggregate giving preferences (bar chart), client's personal preferences for comparison, list of nonprofit organizations SPG is supporting with logos/avatars, and "Big Boost Month" banner with countdown to next recipient reveal. Content managed in WordPress and updated monthly. Personal preferences retrieved programmatically from Wealthbox API.
    - Priority: High
    - Why it matters: Core differentiator - shows tangible impact of SPG's charitable giving model and allows clients to see how their preferences compare to firm-wide trends.

24. **Educational and Supporting Content**
    - Description: Education Hub section embedding YouTube playlists and PDF marketing/educational pieces library for client self-service learning.
    - Priority: Medium
    - Why it matters: Supports client education and reduces support burden while demonstrating SPG's expertise and value.

25. **Update Risk Profile & Portfolio Model**
    - Description: Client-initiated functionality to update their risk profile questionnaire and portfolio model selection, with appropriate validations and disclosures.
    - Priority: Medium
    - Why it matters: Allows clients to adjust their investment approach as circumstances change, maintaining engagement and satisfaction.

26. **Update Giving Survey**
    - Description: Client-initiated functionality to update their charitable giving preferences, with validation ensuring percentages total 100% using whole numbers.
    - Priority: Medium
    - Why it matters: Enables clients to evolve their charitable priorities over time, maintaining alignment with their values.

27. **News & Announcements Section**
    - Description: Right sidebar section displaying SPG news and announcements to keep clients informed.
    - Priority: Low
    - Why it matters: Maintains communication and engagement with clients between advisor interactions.

28. **Support Contact Information**
    - Description: Right sidebar displaying support contact information: phone number, client support email, and conditional Financial Planning Support email for Prosperity Circle clients.
    - Priority: Medium
    - Why it matters: Easy access to support channels reduces friction when clients need assistance.

29. **Personalized Greeting**
    - Description: Dashboard header greeting client by nickname (retrieved from Wealthbox Contact resource).
    - Priority: Low
    - Why it matters: Personalization enhances user experience and makes clients feel valued.

30. **Behind-the-Scenes Dashboard Data Updates**
    - Description: Automated or manual updates to dashboard content including cumulative giving, past month giving, aggregate percentage interest across all clients, and charity logos/identification. Updates triggered by WordPress content changes or scheduled processes.
    - Priority: Medium
    - Why it matters: Ensures dashboard displays current, accurate information about SPG's charitable impact and client preferences.

### Technical Infrastructure Features

31. **Wealthbox API Integration**
    - Description: Comprehensive integration with Wealthbox API for contact management, custom field updates, workflow triggers, and data retrieval. Uses personal API access token authentication with secure credential storage.
    - Priority: High
    - Why it matters: Core integration enabling automated onboarding, data synchronization, and dashboard personalization.

32. **Secure Data Transmission and Storage**
    - Description: All sensitive data transmitted via HTTPS/TLS. No storage of form submissions or sensitive fields in WordPress, email, analytics, error tracking, logs, databases, ticketing systems, or screenshots (except for troubleshooting with written approval). Secure credential management with least-privilege access.
    - Priority: High
    - Why it matters: Critical for regulatory compliance, client trust, and data security. Prevents data breaches and ensures sensitive information is handled appropriately.

33. **Production Deployment and Launch Support**
    - Description: Production deployment of marketing website, onboarding flow, and client portal with comprehensive launch support and documentation.
    - Priority: High
    - Why it matters: Enables go-to-market launch and ensures smooth transition from development to production.

34. **Post-Launch Hypercare Period**
    - Description: Two-week post-launch hypercare period focused on stabilization, minor refinements, and issue resolution.
    - Priority: High
    - Why it matters: Ensures platform stability during critical early adoption period and addresses any issues before full handoff.

35. **Code and Configuration Transfer**
    - Description: Upon project completion, transfer all code, configurations, and documentation to SPG-controlled accounts/repos. Return or delete all SPG data and credentials. Confirm deletion in writing.
    - Priority: High
    - Why it matters: Ensures SPG has full control and ownership of the platform, and protects against credential misuse after project completion.

## Tech Stack
- **Marketing Website**: WordPress CMS (hosted on WPEngine or similar)
- **Client Portal**: Custom application (hosted on Heroku or similar PaaS)
- **DNS & CDN**: Cloudflare
- **Security**: HTTPS/TLS encryption, CAPTCHA protection, secure credential management
- **Integration**: Wealthbox API (personal API access token authentication)
- **External Services**: Altruist (deep links for portfolio management), Calendly (scheduling integration)
- **Authentication**: Password-based with optional passwordless future consideration, 2FA support
- **Data Storage**: No sensitive data stored in WordPress; all sensitive data transmitted directly to Wealthbox via API
- **Development Standards**: Multi-factor authentication for admin access, secure credential storage (not hard-coded), least-privilege access, fake/test data only during development
