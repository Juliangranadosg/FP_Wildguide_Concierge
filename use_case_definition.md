# Use Case Definition Document

## Project Name

**WildGuide Concierge: AI Visitor Assistant for Responsible Protected-Area Tourism**

## Example Case

**Client:** EcoLodge Costa Vicentina  
**Protected area:** Southwest Alentejo and Vicentine Coast Natural Park, Portugal  
**Primary user journey:** A guest scans a QR code at the hotel reception or in their room and receives a personalized, responsible nature itinerary for the day.

---

## 1. Business Problem Statement

EcoLodge Costa Vicentina receives many guests who want to explore the surrounding protected area, but they often do not know which activities are suitable for their available time, interests, fitness level, transport options, weather conditions, or group type. Guests also want to understand what makes the protected area special, what biodiversity they may encounter, and how to behave responsibly.

At the moment, this knowledge is scattered across staff experience, printed materials, official park websites, PDFs, trail pages, biodiversity documents, weather forecasts, and local guide recommendations. Hotel staff repeatedly answer similar questions at reception, while visitors may still rely on generic internet searches or outdated tourism blogs.

This creates three problems:

1. **Guest experience problem:** visitors do not always receive personalized, high-quality recommendations.
2. **Operational problem:** hotel staff spend time answering repetitive questions instead of focusing on higher-value hospitality tasks.
3. **Conservation communication problem:** visitors may miss important responsible-behavior guidance, biodiversity context, or sensitive habitat rules.

WildGuide Concierge solves this by turning approved protected-area knowledge, structured activity data, biodiversity information, and live weather data into personalized, responsible visitor recommendations.

---

## 2. Company Profile

### Company

EcoLodge Costa Vicentina is a fictional sustainable boutique accommodation provider located near the Southwest Alentejo and Vicentine Coast Natural Park in Portugal.

### Industry

Sustainable tourism / eco-lodging / nature-based hospitality.

### Company Size

Small to medium-sized enterprise: approximately 15–25 staff members and 15–25 rooms.

### Current Operational State

The lodge currently provides visitor recommendations through:

- reception conversations,
- printed welcome materials,
- informal staff knowledge,
- local guide contacts,
- website information,
- links to external trail or tourism pages.

However, the process is not automated or personalized. Staff must manually adjust recommendations depending on weather, guest profile, time available, and local knowledge. Biodiversity and conservation information is not consistently included in the guest experience.

The company has basic digital infrastructure, including a website, email system, QR-code materials, and a simple CRM or spreadsheet-based guest management process. It does not have an advanced AI or data team. Yet, they have heard that AI is everywhere and they want to understand if an AI-Solution can free staff to do other stuff and increase the satisfaction of their customers.

---

## 3. Proposed AI Solution

WildGuide Concierge is an AI visitor assistant that helps guests plan responsible nature experiences in and around protected areas.

The assistant can be accessed in two main ways:

1. **QR-code visitor planner:** The guest scans a QR code at reception, in the room, in a welcome email, or in a retreat welcome pack. 
2. **Website add-on:** The guest clicks a button on the hotel website, such as “Plan a nature experience with us.”

The visitor enters simple preferences:

- available time,
- interests,
- fitness level,
- group type,
- transport availability,
- preferred language,
- optional email address.

The system then combines:

- structured activity data,
- approved biodiversity highlights,
- protected-area rules,
- safety notes,
- RAG-retrieved protected-area context,
- weather data,
- optional GBIF-informed species context,
- partner-specific call-to-action.

It generates a personalized visitor output, including:

- recommended activity,
- alternative option,
- explanation of why the recommendation fits,
- biodiversity or ecology story that describes the ecological relevance of the are,
- responsible visitor guidance,
- safety and weather note,
- packing list,
- route or information link,
- optional guide or hotel CTA,
- optional email version.

### Type of AI System

WildGuide Concierge combines several AI capabilities:

| AI Capability | Role in the Solution |
|---|---|
| **Generation** | Generates personalized itineraries, biodiversity explanations, visitor guidance, and email-ready summaries. |
| **Recommendation** | Recommends suitable activities based on visitor profile, weather, activity constraints, and rules. |
| **Retrieval-Augmented Generation** | Retrieves relevant protected-area knowledge from official documents, biodiversity guides, and approved sources. |
| **Automation** | Automates the workflow from QR/form submission to itinerary generation, email delivery, and logging. |
| **Translation / multilingual output** | Produces the final visitor-facing answer in the visitor’s preferred language, while keeping the source logic primarily in English for the MVP. |

The system is not intended to replace official park authorities, emergency services, local signage, or human staff judgment. It is an informational and recommendation-support assistant.

---

## 4. How the Concierge Will Be Used: Example Visitor Journey

### Scenario

A German family arrives at EcoLodge Costa Vicentina for a three-night stay. They want to spend the afternoon in nature, but they only have three hours, are traveling with two children, do not want a difficult hike, and the weather is windy.

### Step-by-Step Use

1. The family sees a QR code in the hotel room that says:  
   **“Plan your responsible nature experience today.”**

2. They scan the QR code with a phone.

3. A mobile-friendly form opens.

4. They enter:
   - time available: 3 hours,
   - interest: coastal landscapes, animals, photography,
   - fitness level: easy to moderate,
   - group type: family with children,
   - transport: car available,
   - language: German,
   - email: optional.

5. The n8n workflow receives the form submission.

6. The system checks the current weather forecast for the protected-area coordinates.

7. The system filters the approved activity table and avoids activities marked as unsuitable for strong wind or exposed coastal conditions.

8. The system retrieves relevant biodiversity and responsible visitor information from the approved knowledge base.

9. The AI generates a personalized recommendation.

10. The family receives an output such as:

> **Recommended experience:** Sheltered coastal viewpoint and short biodiversity walk  
> **Why this fits:** You have three hours, are traveling with children, prefer an easy-to-moderate activity, and today is windy. This option gives you a meaningful protected-area experience without committing to a long exposed hike.  
> **Biodiversity highlight:** The coastal vegetation may look small, but it plays an important role in stabilizing dunes and protecting fragile habitats.  
> **Responsible visitor note:** Please stay on marked paths and avoid walking across dune vegetation.  
> **Packlist:** Water, wind layer, sun protection, comfortable shoes, binoculars if available.  
> **Route/info link:** Approved route or local information link.  
> **Want more support?** Ask reception about guided nature walks with local partners.

11. If the family entered an email address and gave consent, the itinerary is sent to their inbox.

12. The request and generated output are logged for quality monitoring and future improvement.

---

## 5. Key Stakeholders

| Stakeholder | Role / Interest |
|---|---|
| **Hotel guests / visitors** | Use the assistant to receive personalized, responsible nature recommendations. |
| **Hotel owner / general manager** | Decides whether to buy and deploy the white-label assistant. Interested in guest satisfaction, differentiation, and ROI. |
| **Reception and guest experience staff** | Benefit from fewer repetitive questions and better structured visitor guidance. May help guests access the QR code. |
| **Local guides and activity partners** | May receive qualified leads through approved CTAs and visitor recommendations. |
| **Protected-area authority / conservation partners** | Interested in responsible visitor behavior, accurate rules, and protection of sensitive biodiversity. May provide or approve official information. |
| **AI consultant / system operator** | Builds, configures, monitors, and improves the POC and future production system. |
| **Legal / compliance reviewer** | Ensures GDPR compliance, AI transparency, source documentation, and appropriate risk classification. |
| **IT / operations provider** | Supports hosting, integrations, workflow maintenance, data storage, and security. |

---

## 6. Success Criteria

Success will be measured through both technical and business outcomes.

### Measurable Outcome 1: Reduction in Repetitive Staff Questions

**Target:** During a pilot, reduce repetitive visitor-planning questions at reception by at least **30%**.

**Measurement method:** Staff track the number of common visitor questions before and after QR-code deployment, or estimate time spent on nature-planning questions per week.

### Measurable Outcome 2: Visitor Use and Satisfaction

**Target:** At least **50 visitor uses** during the first pilot month, with at least **70% positive feedback** from users who complete a short feedback question.

**Measurement method:** Count QR/form submissions and include a simple feedback field such as “Was this recommendation useful?” with options Yes / Partly / No.

### Measurable Outcome 3: Itinerary Generation Quality

**Target:** At least **90% of generated itineraries** should include all required output sections:

- recommended activity,
- reason for recommendation,
- biodiversity or ecology note,
- responsible visitor note,
- safety/weather note,
- packing list,
- route or information link.

**Measurement method:** Manual review of a sample of logged outputs.

### Measurable Outcome 4: Responsible AI and Conservation Safeguards

**Target:** Zero critical incidents where the assistant reveals exact locations of sensitive species or invents unapproved trails.

**Measurement method:** Manual review of logged outputs and specific test cases for sensitive biodiversity prompts.

### Measurable Outcome 5: Email Capture for Requested Itineraries

**Target:** At least **20% of users** choose to receive their itinerary by email during the pilot.

**Measurement method:** Compare total visitor requests with email-consented requests.

---

## 7. Out-of-Scope Boundaries

WildGuide Concierge will explicitly not do the following:

1. **It will not replace official park authorities.**  
   The assistant provides informational recommendations only. Official signs, rules, closures, emergency instructions, and park authority guidance always prevail.

2. **It will not make legal or access decisions.**  
   The system will not decide whether a visitor is allowed to enter an area, whether an area should be closed, or how visitor flows should be enforced.

3. **It will not provide emergency, medical, or survival advice.**  
   In emergency-related situations, it will direct visitors to local emergency services, hotel staff, official signage, or visitor centers.

4. **It will not invent trails, routes, or rules.**  
   Recommendations must be based on approved structured activity data and trusted sources. If information is unavailable, the system must use a fallback response.

5. **It will not disclose exact locations of sensitive species or fragile habitats.**  
   Rare species, nesting sites, breeding areas, roosts, dens, and fragile habitats are protected through sensitivity tags and generalized conservation messaging.

6. **It will not automatically publish generated marketing content.**  
   Biodiversity content for Instagram, newsletters, or visitor education must be reviewed by a human before publication.

7. **It will not use real personal data in the lab POC.**  
   The POC will use synthetic or mock visitor data. Any production version would require a full data protection review, vendor checks, retention policy, and consent workflow.

8. **It will not operate as a fully autonomous web research agent in the MVP.**  
   Online sources will be controlled and approved. Extracted facts must go through a human review layer before becoming available to visitors.

9. **It will not maintain separate duplicated logic for QR and chat.**  
   Both QR form and chat assistant must call the same shared itinerary-generation workflow to avoid inconsistent recommendations.

---

## 8. Final Use Case Statement

WildGuide Concierge is a limited-risk AI visitor assistant that helps eco-lodges and protected-area tourism providers offer personalized, responsible nature recommendations to guests. In the example case, EcoLodge Costa Vicentina uses a QR-code and website-based concierge to help visitors choose suitable nature activities based on their time, interests, fitness level, group type, transport options, weather conditions, and approved protected-area knowledge.

The system combines structured activity data, RAG-based protected-area information, biodiversity highlights, visitor rules, safety notes, live weather data, and AI-generated explanations to produce a useful itinerary. It improves guest experience, reduces repetitive staff workload, supports responsible tourism, and creates a scalable white-label product for nature-based hospitality providers.
