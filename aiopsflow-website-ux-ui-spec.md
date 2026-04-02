# AIOpsFlow — Single-Page Website UX/UI Spec

**Project:** `/home/darwin/.openclaw/projects/aiopsflow`  
**Document type:** UX/UI specification only  
**Implementation status:** Ready for Atlas handoff  
**Important:** This spec intentionally avoids fabricating business facts, assets, or proof points.

---

## 1) Scope and guardrails

### Confirmed facts
These are the only business facts that should be treated as confirmed unless the client provides more:

- **Brand / handle:** AIOpsFlow / `aiopsflow`
- **Confirmed Facebook URL:** `https://www.facebook.com/aiopsflow/`
- **Confirmed service categories:**
  1. **IT & Network Infrastructure** — WiFi setup, structured cabling, POS systems
  2. **Web Development** — business websites, landing pages, online stores
  3. **AI Automation** — chatbots, workflow automation, time-saving tech solutions
  4. **General IT Support** — computer repair, maintenance, troubleshooting
- **Business model context:** solo/freelance IT service brand with modern tech positioning

### Placeholders requiring client input
These must stay visibly marked as placeholders until supplied by the client:

- **Primary phone / WhatsApp:** `[PHONE / WHATSAPP]`
- **Email:** `[EMAIL ADDRESS]`
- **Location / service area:** `[CITY / REGION / SERVICE AREA]`
- **Business owner / operator name:** `[OWNER NAME]`
- **Logo file:** `[LOGO ASSET]`
- **Tagline:** `[OPTIONAL TAGLINE]`
- **Business hours:** `[BUSINESS HOURS]`
- **Quote form endpoint / inbox destination:** `[FORM DESTINATION]`
- **Calendar booking URL:** `[BOOKING URL]`
- **Portfolio samples / project screenshots:** `[PORTFOLIO ITEMS]`
- **Testimonials / client logos:** `[TESTIMONIALS / CLIENT LOGOS]`
- **Pricing / starting price:** `[PRICING DETAILS]`

### Inferred but optional structure suggestions
These are design assumptions, not business facts. Use them as a working direction only.

- Likely audience: small businesses and local operators who need practical IT help, web presence, and automation support
- Best website format: **single-page landing page** focused on service clarity + contact conversion
- Best positioning angle: **practical, modern, no-jargon tech help** rather than fake-enterprise “digital transformation” language
- Best tone: direct, helpful, trustworthy, technically capable, not overly salesy
- Best imagery direction: abstract network/system visuals, clean product/service icons, or real work photos if provided; avoid generic corporate handshake imagery

---

## 2) Page goal

### Primary goal
Get a potential client to take one of these actions:

1. **Send an inquiry / request a quote**
2. **Message AIOpsFlow directly**
3. **Book a call**

### Secondary goals

- Quickly explain what AIOpsFlow does in under 10 seconds
- Show that the business covers both **hands-on IT services** and **modern digital services**
- Reduce hesitation by making the offer feel practical and approachable
- Create enough trust to generate a first conversation even without testimonials or case studies yet

---

## 3) Target audience

### Working audience assumption (inferred, not confirmed)
Primary visitors are likely:

- Small business owners
- Shop / office operators
- Founders or freelancers who need reliable tech help
- People who need one provider for setup, support, web work, and simple automation

### User mindset
They are likely not looking for buzzwords. They want answers to:

- Can you solve this problem?
- Do you handle the kind of tech work I need?
- How do I contact you fast?
- Are you practical and easy to deal with?

### Core user jobs to support

- “I need my business tech set up correctly.”
- “I need a website or landing page.”
- “I want to automate repetitive work.”
- “I need someone to fix or maintain my systems.”

---

## 4) Positioning strategy

### Recommended positioning
Present AIOpsFlow as a **practical technology partner for growing businesses**.

Not as:
- a big MSP
- a fake-corporate AI consultancy
- a generic computer repair page

Instead as:
- hands-on and modern
- capable across physical IT setup and digital systems
- someone who can help businesses move from “things are messy” to “things work”

### Tone of voice

- Clear
- Direct
- Helpful
- Competent
- Low-jargon
- Modern without sounding inflated

### Messaging principles

- Lead with outcomes and service clarity
- Keep sentences short
- Avoid unverified claims like “#1,” “trusted by 100+ clients,” or “24/7 support”
- Avoid corporate filler like “innovative synergy solutions”

---

## 5) Visual direction

### Overall style
**Clean, modern, trustworthy tech-services landing page** with a practical local-business feel.

### Visual mood
- Dark-on-light or soft-dark hybrid
- Spacious layout
- Simple geometric/icon-based visuals
- Minimal visual noise
- Strong hierarchy with one primary action color

### Recommended design direction (optional, inferred)

**Color approach:**
- Base neutrals: white / off-white / charcoal / slate
- Primary accent: electric blue or blue-cyan
- Secondary accent: teal or subtle violet only if needed
- Use accent color mainly for primary CTA, key icons, links, and focus states

**Typography approach:**
- Sans-serif with strong readability
- Example direction: Inter, Manrope, or similar clean modern UI type
- Body text should stay highly legible, not stylized

**Imagery approach:**
- Use subtle tech patterns, network diagrams, device illustrations, or real project photos if client provides them
- If no brand assets exist, use service icons and layout rhythm instead of trying to “fake” a big brand
- Avoid stock photos of large office teams or server rooms unless the client explicitly approves them

### UX principle for visuals
The page should feel like:
- “This person can help me”
not
- “This is a startup pitch deck pretending to be a service business.”

---

## 6) Conversion strategy and CTA hierarchy

### Primary CTA
**Get a Quote**
- Use as the dominant filled button style
- Links to `#contact` or opens the quote form section

### Secondary CTA
**Message Now**
- Use confirmed Facebook URL: `https://www.facebook.com/aiopsflow/`
- Style as outline or ghost button

### Tertiary CTA
**Book a Call**
- Uses placeholder booking URL: `[BOOKING URL]`
- If no booking link exists yet, keep visible but route to `#contact` with note “Booking link coming soon” or hide until the link is provided

### Conversion notes
- There should be **one visually dominant CTA color** on the entire page
- The hero can contain 2–3 CTA options, but only **Get a Quote** should read as primary
- Repeat the primary CTA after major sections and near the page end
- On mobile, use a sticky bottom CTA bar for high-intent actions

---

## 7) Recommended page structure

1. Sticky header
2. Hero
3. Services overview
4. Why AIOpsFlow
5. How it works
6. Optional “Who this is for” / use cases
7. FAQ
8. Contact / quote section
9. Footer

### Optional sections only if client later supplies content
- Portfolio / past work
- Testimonials
- Service area map
- Client logos
- Pricing teaser

Do **not** include these as if they are real today unless actual content is supplied.

---

## 8) Section-by-section spec

---

### 8.1 Sticky header

#### Purpose
Help users quickly understand the brand and jump to key sections.

#### Content
- Left: wordmark text `AIOpsFlow` until logo exists
- Right nav links:
  - Services
  - How It Works
  - FAQ
  - Contact
- Primary header CTA: **Get a Quote**

#### Draft copy
- Brand text: **AIOpsFlow**
- CTA: **Get a Quote**

#### Layout / component notes
- Sticky at top after initial scroll
- Desktop: full nav + CTA button
- Mobile: compact top bar with brand + hamburger + CTA icon/button if space allows
- Header should remain lightweight, not tall

#### Interaction notes
- Smooth-scroll to section anchors
- Active section indicator optional but helpful on desktop

---

### 8.2 Hero section

#### Purpose
Answer within 5 seconds:
1. What is this?
2. What does AIOpsFlow do?
3. What should I do next?

#### Content structure
- Eyebrow / label
- Main headline
- Supporting paragraph
- Primary CTA + secondary CTA + tertiary CTA
- Quick service chips or mini-list
- Optional visual panel showing service categories / abstract network illustration

#### Draft copy
**Eyebrow:**  
Practical IT, web, and automation support

**Headline:**  
Tech setup, websites, and automation that help your business run better.

**Supporting paragraph:**  
AIOpsFlow offers hands-on IT infrastructure, web development, AI automation, and day-to-day tech support for businesses that need practical solutions—not unnecessary complexity.

**Primary CTA:**  
Get a Quote

**Secondary CTA:**  
Message Now

**Tertiary CTA:**  
Book a Call

**Service chips:**
- WiFi & Network Setup
- Websites & Online Stores
- Chatbots & Automation
- IT Repair & Support

**Microcopy under CTAs:**  
Prefer to message directly? Reach out on Facebook or send your project details below.

#### Layout / component notes
- Mobile first: stack everything vertically, left-aligned
- Headline should fit in 3–5 lines max on small screens
- CTA buttons stack on mobile; inline on desktop
- Service chips can wrap into 2 rows on mobile
- Right-side visual on desktop can be:
  - abstract diagram
  - service card cluster
  - subtle pattern panel
- Do not rely on a missing hero photo

#### Visual notes
- Keep the hero visually sharp but not crowded
- Use strong contrast and spacing
- One primary CTA button color only

---

### 8.3 Services overview section

#### Purpose
Make the 4 confirmed service categories immediately scannable.

#### Section heading draft
**What AIOpsFlow can help with**

#### Intro copy draft
From physical setup to digital systems, AIOpsFlow covers the core tech work many small businesses need to launch, run, and improve operations.

#### Card 1 — IT & Network Infrastructure
**Title:**  
IT & Network Infrastructure

**Body copy:**  
WiFi setup, structured cabling, and POS-related setup for businesses that need stable, organized infrastructure.

**Suggested bullets:**
- WiFi setup
- Structured cabling
- POS system setup

#### Card 2 — Web Development
**Title:**  
Web Development

**Body copy:**  
Business websites, landing pages, and online stores built to help people find you, understand your offer, and take action.

**Suggested bullets:**
- Business websites
- Landing pages
- Online stores

#### Card 3 — AI Automation
**Title:**  
AI Automation

**Body copy:**  
Chatbots and workflow automation designed to reduce repetitive work and make everyday tasks faster to manage.

**Suggested bullets:**
- Chatbots
- Workflow automation
- Time-saving tools

#### Card 4 — General IT Support
**Title:**  
General IT Support

**Body copy:**  
Troubleshooting, repair, and maintenance support for businesses that need fast, practical help when tech gets in the way.

**Suggested bullets:**
- Computer repair
- Maintenance
- Troubleshooting

#### Layout / component notes
- Mobile: 1 column
- Tablet: 2 columns
- Desktop: 2x2 grid preferred
- Each card should include:
  - icon
  - title
  - short description
  - 2–3 bullet points
- Equal card heights on desktop if practical

#### CTA behavior
After the grid, place a centered CTA row:
- Primary: **Get a Quote**
- Secondary: **Message Now**

---

### 8.4 Why AIOpsFlow section

#### Purpose
Build trust without fake social proof.

#### Important note
Because there are no confirmed testimonials, review counts, project counts, or years in business, this section should focus on **clarity of approach**, not invented credibility.

#### Section heading draft
**A practical approach to business tech**

#### Intro copy draft
AIOpsFlow is positioned for businesses that want clear solutions, useful systems, and straightforward support across both on-site tech needs and digital tools.

#### Recommended value points

**1. One contact for multiple tech needs**  
Instead of juggling separate providers for setup, support, websites, and automation, visitors should feel that AIOpsFlow can handle connected parts of the job.

**2. Built around practical outcomes**  
The messaging should focus on getting systems working, saving time, and reducing friction—not selling trend-heavy jargon.

**3. Clear next steps**  
The section should signal a simple path: explain the need, get scoped, move forward.

#### Layout / component notes
- Use 3 feature blocks or cards
- Each block can have simple line icon + heading + 2-line description
- Keep copy concise; this section should not become a paragraph wall

#### Do not include
- fake stats
- fake client logos
- fake response times
- invented guarantees

---

### 8.5 How it works section

#### Purpose
Reduce friction by making engagement feel simple.

#### Section heading draft
**How it works**

#### Intro copy draft
Getting started should feel straightforward: share what you need, get a clear next step, and move the work forward without unnecessary back-and-forth.

#### Step copy draft

**Step 1 — Tell us what you need**  
Share the problem, project, or setup you need help with.

**Step 2 — Review the scope**  
AIOpsFlow reviews the request and defines the next step, solution path, or quote details.

**Step 3 — Build, fix, or set up**  
The work moves into implementation, troubleshooting, or delivery depending on the service.

**Step 4 — Ongoing support if needed**  
If the project needs updates, fixes, or follow-up support, continue from there.

#### Layout / component notes
- Mobile: vertical step stack with connector line
- Desktop: 4-step row or 2x2 layout depending on available width
- Each step should have number, short title, 1–2 lines of body copy
- Avoid overly elaborate timeline graphics

#### CTA after section
- Primary: **Get a Quote**
- Inline helper text: `Or message AIOpsFlow directly on Facebook.`

---

### 8.6 Optional use cases / “Who this is for” section

#### Status
**Optional / inferred section** — include if the page feels too abstract and needs more concrete visitor self-identification.

#### Purpose
Help visitors quickly see themselves in the offer.

#### Section heading draft
**Built for businesses that need tech to just work**

#### Draft use-case blocks

**Need stable business setup**  
For shops, offices, and teams that need reliable WiFi, structured cabling, or POS-related setup.

**Need a stronger online presence**  
For businesses that need a website, landing page, or online store that clearly presents the offer.

**Need to save time on repetitive work**  
For teams exploring chatbots or workflow automation to simplify routine tasks.

**Need help when tech breaks**  
For day-to-day troubleshooting, maintenance, and general IT support.

#### Layout / component notes
- Mobile: stacked cards
- Desktop: 2x2 grid
- This section should stay short; it is supporting, not primary

---

### 8.7 FAQ section

#### Purpose
Handle common hesitation and missing clarity before contact.

#### Section heading draft
**Frequently asked questions**

#### FAQ draft

**What services does AIOpsFlow offer?**  
AIOpsFlow offers IT and network infrastructure support, web development, AI automation, and general IT support.

**Can AIOpsFlow help with both physical IT setup and websites?**  
Yes. The service offer includes both business tech setup and web development work.

**Do you offer automation for small businesses?**  
AIOpsFlow includes chatbot and workflow automation services intended to help save time and reduce repetitive work.

**How do I request a quote?**  
Use the quote form on this page, send a direct message through Facebook, or use the booking link when available.

**Where do you operate?**  
`[SERVICE AREA / LOCATION PLACEHOLDER]`

**How can I contact you directly?**  
Facebook: `https://www.facebook.com/aiopsflow/`  
Phone / WhatsApp: `[PHONE / WHATSAPP]`  
Email: `[EMAIL ADDRESS]`

#### Layout / component notes
- Use accessible accordion or stacked Q&A blocks
- Default can be collapsed on mobile, optionally first item open
- Keep answers short and factual

---

### 8.8 Contact / quote section

#### Purpose
Convert intent into action.

#### Section heading draft
**Tell us what you need**

#### Supporting copy draft
Need help with setup, support, a website, or automation? Send the details and AIOpsFlow can review the request and respond with the next step.

#### Contact options

**Option A — Quote form**
Fields:
- Name
- Business / Organization
- Best contact method
- Service needed
- Project details / problem description

Optional field:
- Budget or timeline

**Submit button:**  
Get a Quote

**Form helper text:**  
Or message AIOpsFlow directly on Facebook if you prefer a faster conversation.

**Form integration placeholder:**  
`[FORM DESTINATION]`

**Option B — Direct contact card**
- Facebook: `https://www.facebook.com/aiopsflow/`
- Phone / WhatsApp: `[PHONE / WHATSAPP]`
- Email: `[EMAIL ADDRESS]`
- Booking link: `[BOOKING URL]`

#### Layout / component notes
- Mobile: form first, direct contact card second
- Desktop: 2-column layout
  - left = form
  - right = direct contact card / quick actions
- The form should be visually simple and low-friction
- Labels must be above fields, never placeholder-only

#### UX notes
- Keep required fields minimal
- If no working form backend exists yet, keep the form UI but route submit to a placeholder state Atlas can wire later
- Facebook should remain the only fully confirmed direct-contact method

---

### 8.9 Footer

#### Purpose
Close the page cleanly and repeat core paths.

#### Content
- Text wordmark: AIOpsFlow
- Short footer line
- Nav links
- Facebook link
- Placeholder email / phone / location
- Copyright line

#### Draft footer copy
**AIOpsFlow**  
IT infrastructure, websites, automation, and support for practical business needs.

**Footer contact placeholders:**
- Facebook: `https://www.facebook.com/aiopsflow/`
- Email: `[EMAIL ADDRESS]`
- Phone / WhatsApp: `[PHONE / WHATSAPP]`
- Service area: `[CITY / REGION / SERVICE AREA]`

#### Layout / component notes
- Keep footer compact
- Desktop: multi-column or split layout
- Mobile: simple stacked layout

---

## 9) Layout and component notes

### Page width and spacing
- Max content width: around **1120–1200px**
- Use generous vertical spacing between sections
- Use an 8px spacing system or equivalent

### Grid behavior
- Mobile: 1 column
- Tablet: 2-column where appropriate
- Desktop: 12-column grid or equivalent layout system

### Buttons
Create 3 button styles:
1. **Primary** — filled accent color
2. **Secondary** — outlined
3. **Tertiary / text** — low emphasis

### Card pattern
Use a consistent service / value / use-case card style:
- icon
- title
- 1 short paragraph
- optional bullet list

### Icons
- Simple line icons only
- Consistent stroke style
- Do not mix multiple icon families

### Form design
- Labels above inputs
- Clear input borders and focus states
- Helpful placeholder examples only where useful
- Validation should not wipe input values

### Visual density
- Keep copy blocks short
- Prefer short paragraphs + bullets over long dense sections
- Use whitespace to create trust and readability

---

## 10) Mobile behavior notes

### Mobile priorities
The mobile experience matters most because service-business traffic often comes from social links and direct messaging.

### Mobile requirements
- Hero content stacks cleanly
- Primary CTA visible without excessive scrolling
- Service cards stack vertically with readable spacing
- FAQ uses compact accordion behavior
- Contact section remains simple and fast to complete

### Sticky mobile CTA bar
Recommended at bottom of viewport after first scroll:
- **Primary:** Get a Quote
- **Secondary:** Message Now

If a third action is needed, place **Book a Call** inside the contact section rather than crowding the sticky bar.

### Touch targets
- Buttons and links should be easy to tap
- Avoid tiny icon-only targets for critical actions

### Mobile content constraints
- Do not allow hero headline to become oversized and wrap awkwardly
- Avoid 4-column icon rows or tiny cards
- Keep paragraphs short and readable at narrow widths

---

## 11) Accessibility and usability baseline

Even though this is not a full accessibility audit, Atlas should treat these as required implementation standards:

- Adequate text/background contrast
- Semantic heading order
- Buttons and links clearly distinguishable
- Form labels present and visible
- Keyboard-focus styling for interactive elements
- Touch-friendly controls on mobile
- Accordion and nav interactions should be accessible
- No meaning communicated by color alone

---

## 12) Content rules for implementation

### Must include
- AIOpsFlow brand name
- Confirmed Facebook link
- All 4 confirmed service categories
- Clear CTA path to quote / message / call
- Visible placeholders for missing business details

### Must not include without client approval/input
- Logo variations not supplied by client
- Fake testimonials
- Fake project counts or client numbers
- Fake business history or years in operation
- Fake pricing
- Fake office location
- Fake service area claims
- Fake certifications or partner badges

### Placeholder styling rule
All placeholder content should be visibly identifiable in the build, for example:
- bracketed text like `[EMAIL ADDRESS]`
- muted placeholder badge style
- or a clearly documented content token system

Do not hide missing information behind polished-looking filler.

---

## 13) Acceptance criteria

The page is ready when all of the following are true:

### Content and structure
- [ ] The site is a single-page landing page
- [ ] The 4 confirmed services are clearly visible above the fold or soon after
- [ ] The confirmed Facebook URL is used as a real CTA/contact path
- [ ] Missing business details are shown as placeholders, not invented
- [ ] No fake proof elements are present

### UX
- [ ] A visitor can understand the offer within 5–10 seconds
- [ ] The primary CTA is visually obvious
- [ ] The page has a clear flow from offer → services → trust → process → contact
- [ ] Contact options are repeated near the end of the page
- [ ] Mobile CTA access is strong and easy

### UI
- [ ] Visual style feels modern, clean, and trustworthy
- [ ] Primary CTA uses one distinct accent treatment
- [ ] Section spacing and card design are consistent
- [ ] No section feels like generic filler

### Mobile and accessibility
- [ ] Mobile layout reads cleanly at small widths
- [ ] Tap targets are comfortable
- [ ] Form labels are visible
- [ ] Basic accessibility standards are respected

### Implementation integrity
- [ ] Atlas can build the page without making content assumptions
- [ ] Any optional section is clearly marked optional
- [ ] Any unresolved content dependency is documented in placeholders

---

## 14) Explicit handoff instructions for Atlas

### Build intent
Implement this as a **responsive single-page marketing site** for a solo tech-services business.

### Non-negotiables
1. **Do not invent missing business data.** If it is unknown, keep the placeholder visible.
2. **Use the confirmed Facebook URL as the live “Message Now” path.**
3. **Keep one primary CTA style** across the page.
4. **Do not add testimonial, portfolio, pricing, location, or “trusted by” sections** unless the client supplies real content.
5. **Keep the page feeling practical and credible**, not startup-hype or enterprise-corporate.

### Recommended implementation decisions
- Use a text wordmark for now: `AIOpsFlow`
- Use icons + clean layout instead of relying on missing photos/assets
- Keep animations subtle if any are used
- Prefer anchor navigation for speed and simplicity
- If the booking URL is missing, route **Book a Call** to `#contact` or hide it until supplied
- If the form backend is missing, keep the form UI ready and use a documented placeholder action

### Content handling
Treat all bracketed content as unresolved client input:
- `[PHONE / WHATSAPP]`
- `[EMAIL ADDRESS]`
- `[CITY / REGION / SERVICE AREA]`
- `[BOOKING URL]`
- `[FORM DESTINATION]`
- etc.

### Optional enhancement path once client provides assets
If real materials arrive later, add in this order:
1. logo
2. owner name + location
3. direct phone/email
4. booking link
5. portfolio screenshots
6. testimonials

That order improves trust without forcing fabricated filler into v1.

---

## 15) Recommended final section order summary

1. Header
2. Hero
3. Services grid
4. Why AIOpsFlow
5. How it works
6. Optional use cases
7. FAQ
8. Contact / Quote
9. Footer

This order keeps the page conversion-focused, clear on mobile, and realistic for the amount of confirmed information currently available.
