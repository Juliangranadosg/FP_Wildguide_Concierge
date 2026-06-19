# GDPR Documentation: WildGuide Concierge

## GDPR Positioning and Scope

WildGuide Concierge processes a limited amount of visitor data to generate personalized protected-area recommendations. The system collects visitor preferences through a QR form or website assistant, combines these preferences with approved protected-area information, weather data, structured activity tables, biodiversity context, and AI-generated itinerary logic, then returns a responsible nature itinerary to the visitor.

For the lab POC, the system should use **synthetic or mock visitor data only**. If deployed with real visitors, the hotel or partner organization must complete a production GDPR review, sign Data Processing Agreements with relevant vendors, configure retention periods, and provide a visitor-facing privacy notice before collecting live personal data.

### Likely GDPR Roles

| Actor | Likely GDPR Role | Explanation |
|---|---|---|
| EcoLodge Costa Vicentina | Controller | Determines why visitor data is collected: to provide personalized itinerary support and optional email delivery. |
| WildGuide Concierge operator / AI consultant | Processor or joint controller depending on contract | If operating the tool on behalf of the hotel, it acts as a processor. If independently determining purposes, role may shift toward joint controller. |
| n8n hosting provider | Processor / sub-processor | Hosts workflows and processes submitted form/chat data. |
| LLM provider, e.g. OpenAI API | Processor / sub-processor | Processes prompt inputs and generates itinerary text. |
| Database provider, e.g. Google Sheets / Airtable / Supabase | Processor / sub-processor | Stores visitor requests, consent records, logs, approved content, and system records. |
| Email provider, e.g. Gmail / SendGrid / SMTP service | Processor / sub-processor | Sends the itinerary email where the visitor has provided an email address. |
| Open-Meteo | External API; normally no personal data recipient if configured correctly | Receives protected-area coordinates, not visitor identity or precise visitor location. |
| GBIF | External API; normally no personal data recipient if configured correctly | Receives species or area queries, not visitor identity or preferences. |

###Data Protection Design Principles

The system follows these GDPR-oriented design principles:

- collect only the data necessary to generate the itinerary;
- make email optional;
- separate itinerary delivery consent from marketing/newsletter consent;
- avoid collecting precise visitor location;
- avoid collecting health data or sensitive personal data;
- avoid free-text fields where possible;
- minimize logs;
- apply short retention periods;
- document third-party processors;
- use EU-hosted tools where possible;
- avoid sending unnecessary personal data to third-party APIs;
- provide a clear privacy notice and AI disclosure;
- support access, deletion, rectification, portability, and objection requests.

---



# Personal Data Inventory

The system is intentionally designed to collect **low-risk, low-volume visitor data**.

| Data Type | Example | Sensitivity | Required or Optional | Notes |
|---|---|---|---|---|
| Preferred language | English, German, Portuguese | Low | Required | Used to generate or translate final output. |
| Time available | 2 hours, half day, full day | Low | Required | Used for itinerary matching. |
| Interests | birdwatching, family walk, photography, hiking | Low | Required | Used for recommendation personalization. |
| Fitness level | easy, moderate, high | Medium if interpreted as health-related | Required, but broad categories only | Avoid collecting medical details or disability information. |
| Group type | solo, couple, family with children, group | Low to medium | Required | Used for suitability filtering. Do not collect children’s names or ages unless necessary. |
| Transport availability | car, no car, bike, walking only | Low | Required | Used for feasibility of activity. |
| Email address | visitor@example.com | Personal data | Optional | Only collected if the visitor wants the itinerary by email. |
| Consent status | itinerary email consent, marketing consent | Personal data | Required if email is used | Marketing consent must be separate. |
| Generated itinerary | Recommendation text | Personal data if linked to visitor/email | System generated | May reflect visitor preferences. |
| Logs | request ID, timestamp, channel, output, error/fallback flags | Personal data if linkable | Required for operation | Retention should be limited. |
| IP address / technical metadata | server logs | Personal data | Depends on hosting setup | Avoid storing unless needed for security. |

---

# Processing Activities Register

## Visitor Itinerary Generation

| Field | Description |
|---|---|
| Data processed | Visitor preferences: language, time available, interests, fitness level category, group type, transport availability, protected_area_id, source channel. |
| Purpose | Generate a personalized responsible nature itinerary. |
| Legal basis | Legitimate interest or performance of a requested service. For production, the selected legal basis should be confirmed by the controller. |
| Necessity | Preferences are necessary to tailor recommendations to time, fitness, group type, transport, and interests. |
| Retention | 30 days for identifiable logs in production; shorter if feasible. For lab POC, use synthetic data only. |
| Third-party recipients | n8n hosting provider, LLM provider, database provider. |
| Safeguards | Data minimization, no precise location, no health details, structured fields rather than open text, short retention. |

## Optional Email Delivery of Itinerary

| Field | Description |
|---|---|
| Data processed | Email address, generated itinerary, consent status, timestamp. |
| Purpose | Send the visitor a copy of the generated itinerary. |
| Legal basis | Consent or performance of a visitor-requested service. Consent is recommended for the POC documentation because email is optional. |
| Necessity | Email is only necessary if the visitor requests a copy. The service must still work without email. |
| Retention | Email address retained for 90 days maximum unless newsletter consent is separately given. Deletion earlier upon request. |
| Third-party recipients | Email provider, n8n, database provider. |
| Safeguards | Optional field, consent checkbox, separate marketing consent, privacy note in form and email. |


## Data Subject Rights Handling

| Field | Description |
|---|---|
| Data processed | Email address or request ID submitted by visitor, identity verification data if needed, rights request record. |
| Purpose | Respond to access, deletion, correction, portability, or objection requests. |
| Legal basis | Legal obligation. |
| Necessity | Required to comply with GDPR rights. |
| Retention | Rights request record retained for 12–24 months as compliance evidence. |
| Third-party recipients | Controller, processor/admin, database provider. |
| Safeguards | Minimal verification, secure admin access, audit log of completion. |

---

# Data Protection Impact Assessment \(DPIA\)

## DPIA Scope

Risks to Data Subjects

| Risk | Likelihood | Impact | Risk Level | Explanation |
|---|---:|---:|---:|---|
| Email address retained longer than necessary | 3 | 4 | 12 | Optional email collection creates a risk of unnecessary retention. |
| Marketing messages sent without valid consent | 2 | 5 | 10 | Itinerary delivery and marketing could be confused if consent is not separated. |
| Visitor preferences sent unnecessarily to third-party APIs | 2 | 4 | 8 | Weather and biodiversity APIs should not receive visitor data. |
| LLM provider receives identifiable personal data | 3 | 4 | 12 | If email or free-text personal details are included in prompts, data exposure increases. |
| Logs reveal personal preferences or travel behavior | 3 | 3 | 9 | Logs may contain itinerary choices and interests. |
| Visitor misunderstands recommendation as official or guaranteed | 3 | 3 | 9 | Could indirectly affect safety or autonomy, though not a GDPR-only risk. |
| Fitness level is interpreted as health data | 2 | 4 | 8 | Broad fitness categories should not become medical profiling. |
| Data subject requests cannot be fulfilled | 2 | 4 | 8 | Poorly indexed logs could make deletion/access difficult. |
| Cross-border transfer safeguards are incomplete | 2 | 5 | 10 | Some providers may process data outside the EU/EEA. |
| Unauthorized staff access to logs | 2 | 4 | 8 | Visitor logs should not be widely accessible. |

## Mitigation Measures

| Risk Area | Mitigation |
|---|---|
| Data minimization | Use structured fields; avoid names, precise GPS, medical details, children’s details, and unnecessary free text. |
| Email privacy | Email optional; itinerary works without email; separate consent for itinerary email and marketing. |
| LLM prompt hygiene | Do not send email address to the LLM; send only necessary preference categories and approved context. |
| Third-party APIs | Send only protected-area coordinates to Open-Meteo and only species/area queries to GBIF. Do not send visitor identity or preferences. |
| Retention | 30-day default for identifiable logs; 90-day maximum for itinerary email records unless separate marketing consent exists. |
| Access control | Restrict database/log access to authorized staff or system operators. |
| Transparency | Add privacy notice at form entry and in email footer. Add AI disclosure. |
| Rights handling | Maintain searchable request ID/email index so access/deletion requests can be fulfilled. |
| International transfers | Prefer EU-hosted providers; sign DPAs; use Standard Contractual Clauses where needed. |
| Security | Use HTTPS, strong admin passwords, role-based access, least-privilege API keys, and regular access review. |
| Sensitive categories | Do not collect disability/health details; use broad route suitability categories instead. |


### DPIA Conclusion

The processing is acceptable for a lab POC using synthetic data. For live deployment, the system should proceed only after the controller has implemented the mitigation measures above, published a privacy notice, signed processor agreements, configured retention/deletion workflows, and reviewed third-party transfers.

---

# Data Subject Rights

The system must support GDPR data subject rights in a practical, documented way.

## Right of Access

Visitors can request a copy of the personal data stored about them.

Implementation:

- Search by email address or request ID.
- Export stored request data, generated itinerary, consent status, and log metadata.
- Provide response in a clear format within the legally required timeframe.

## Right to Rectification

Visitors can request correction of inaccurate data.

Implementation:

- Correct email address, consent status, or other stored personal data where relevant.
- For one-time itinerary preferences, rectification may be less relevant because the itinerary has already been generated.
- If marketing consent data is inaccurate, update immediately.

## Right to Erasure

Visitors can request deletion of their personal data.

Implementation:

- Delete email address, request record, generated itinerary linked to the visitor, and identifiable logs unless retention is legally required.
- Anonymize analytics records where deletion of aggregated data is not possible.
- Confirm completion to the visitor.

## Right to Data Portability

Visitors can request their provided data in a structured, commonly used format.

Implementation:

- Export visitor-submitted data and generated itinerary as CSV or JSON.
- Applies mainly where processing is based on consent or contract and is automated.

## Right to Object

Visitors can object to processing based on legitimate interest, such as operational logging or analytics.

Implementation:

- Stop non-essential processing where possible.
- Delete or anonymize identifiable logs unless overriding legitimate grounds exist.
- Marketing emails must stop immediately if consent is withdrawn.

## Right to Withdraw Consent

Where processing is based on consent, visitors can withdraw consent at any time.

Implementation:

- Add unsubscribe or contact link in email.
- Maintain a consent status field.
- Stop itinerary-email retention or marketing processing when consent is withdrawn.

## Manual Rights Workflow for the POC

For the lab POC, rights handling can be documented as a manual process:

1. Visitor contacts hotel/operator using the privacy contact email.
2. Admin searches by email or request ID.
3. Admin exports, corrects, deletes, or anonymizes the record.
4. Admin records completion in a rights request log.
5. Admin confirms completion to the visitor.

---

# Third-Party Data Transfers and External Services

## External Service Register

| Service | Purpose | Data Sent | Personal Data? | Likely Storage / Processing Location | Legal Mechanism / Requirement | Privacy Safeguards |
|---|---|---|---|---|---|---|
| n8n Cloud or self-hosted n8n | Workflow automation, form/chat trigger, orchestration | Visitor preferences, consent status, request metadata, generated output | Yes | Depends on hosting region; EU hosting preferred | DPA with provider; if outside EU/EEA, SCCs or other valid transfer mechanism | EU hosting, access control, retention policy, minimize logs |
| OpenAI API or other LLM provider | Itinerary generation, summarization, translation | Visitor preference categories, approved activity/context data, language preference; no email address should be sent | Yes, if preferences are linkable; no email should be included | Depends on provider configuration and contract | DPA; review provider data-processing terms; SCCs if third-country transfer applies | Prompt minimization, remove email, avoid sensitive data, disable training on API data where applicable |
| Google Sheets / Google Workspace or Airtable | Store tables, logs, consent records, content outputs | Visitor request logs, optional email, consent status, generated itinerary | Yes | Depends on provider and account configuration | DPA; SCCs if applicable; admin access controls | Restricted access, retention schedule, deletion workflow |
| Email provider, e.g. Gmail SMTP, SendGrid, Mailgun | Send itinerary email | Email address, itinerary content, unsubscribe/privacy footer | Yes | Depends on provider and configuration | DPA; SCCs if applicable; marketing consent controls if used | Optional email, consent record, unsubscribe if marketing, avoid unnecessary tracking |
| Open-Meteo | Weather forecast | Protected-area coordinates, weather parameters | No, if visitor location and identity are not sent | External API; no personal data intended | Not a personal data transfer if configured correctly | Send only park coordinates, not visitor-specific location |
| GBIF API | Biodiversity context / occurrence data | Species or protected-area query | No, if visitor data is not sent | External API; no personal data intended | Not a personal data transfer if configured correctly | Send only biodiversity or area query, not visitor preferences |
| Vector database / RAG store, e.g. Supabase, Pinecone, Qdrant, local n8n store | Store document chunks and embeddings | Protected-area documents, source metadata, possibly no visitor data | Usually no visitor data | Depends on provider | DPA if cloud provider; SCCs if outside EU/EEA | Store approved source docs only; do not store visitor profiles in vector DB |
| Analytics / observability provider, if later added | Usage monitoring and error tracing | Request metadata, error logs, maybe generated outputs | Potentially yes | Depends on provider | DPA; SCCs if needed | Anonymize/pseudonymize; avoid storing prompts with personal data |

## Transfer Principle

No personal data should be sent to external services unless it is necessary for the stated purpose. For production deployment, the controller must:

- identify all processors and sub-processors;
- sign Data Processing Agreements;
- prefer EU/EEA hosting where possible;
- document international transfers;
- use Standard Contractual Clauses or other valid mechanisms where data is transferred outside the EU/EEA;
- configure providers to avoid training models on customer data where applicable;
- avoid sending email addresses or unnecessary personal data to the LLM.

---


Minimum production safeguards:

- HTTPS for all visitor forms and website pages;
- password-protected admin access;
- least-privilege access to Google Sheets/Airtable/database;
- separate admin and visitor interfaces;
- API keys stored securely, not exposed in frontend;
- role-based access for hotel staff and system operator;
- regular review of access rights;
- retention/deletion schedule;
- incident response contact;
- basic backup and restore process;
- no sensitive biodiversity coordinates in visitor-facing outputs;
- no personal data in public demos or screenshots.

---

# Retention Schedule

| Data Category | Recommended Retention | Reason |
|---|---:|---|
| Anonymous form submissions for lab testing | Until project submission | Synthetic/mock data only. |
| Visitor request without email | 30 days | Debugging and quality monitoring. |
| Visitor request with email | 90 days | Allows itinerary support and deletion/access handling. |
| Marketing consent record | Until consent withdrawn or 24 months inactivity | Evidence of consent and marketing compliance. |
| Operational logs | 30–90 days | Troubleshooting and security. |
| Aggregated usage analytics | 24 months or longer if fully anonymized | Business reporting without identifying visitors. |
| Rights request records | 12–24 months | Compliance evidence. |
| Approved source/knowledge records | While relevant, reviewed quarterly | Not normally personal data. |
| Content outputs | Until replaced or deleted | Business/content records, usually no visitor data. |

---

The lab POC can document these controls, but a real deployment must complete them operationally.

| Gap | Required Action Before Production |
|---|---|
| No final controller/processor contract | Define roles between hotel, AI operator, and vendors. |
| Vendor DPAs not yet signed | Sign DPAs with n8n, LLM provider, database provider, email provider, and hosting provider. |
| International transfers not fully assessed | Prefer EU-hosted services; use SCCs where needed. |
| Retention not automated | Configure automatic deletion or scheduled manual deletion process. |
| Visitor privacy notice not published | Add privacy notice to QR form, website assistant, and email footer. |
| Rights process manual only | Create admin checklist and request log; automate later if volume grows. |
| Prompt minimization not tested | Confirm email addresses and unnecessary personal data are not sent to LLM. |
| Free-text risk if chat is enabled | Limit free-text collection or add warning not to enter sensitive personal data. |
| Security review not completed | Review access controls, API keys, admin permissions, and backups. |

---

# Final GDPR Assessment

WildGuide Concierge can be designed as a relatively low-risk GDPR system if it remains focused on structured visitor preferences, optional email delivery, short retention, and source-grounded AI recommendations.

The main GDPR risks are not the protected-area content itself, but the handling of optional visitor email addresses, logs, LLM prompts, consent records, and third-party processors. The system should therefore avoid unnecessary personal data, separate service emails from marketing consent, remove email addresses from LLM prompts, use short retention periods, and provide a clear rights-handling process.

For the lab, using mock visitor data is sufficient and appropriate. For production, the project should not go live until privacy notices, DPAs, retention controls, transfer safeguards, and access controls are implemented.


- GDPR Article 5: Principles relating to processing of personal data  
- GDPR Article 6: Lawfulness of processing  
- GDPR Article 12–23: Data subject rights and transparency obligations  
- GDPR Article 28: Processor obligations  
- GDPR Article 30: Records of processing activities  
- GDPR Article 32: Security of processing  
- GDPR Article 35: Data Protection Impact Assessment  
- GDPR Chapter V / Articles 44–49: Transfers of personal data to third countries or international organisations  
- European Commission guidance on Standard Contractual Clauses for international data transfers
