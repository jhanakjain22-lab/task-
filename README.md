Community Care Connect — Mini Healthcare Support Web App (Concept-Level)
Assignment

Create a simple web app or prototype with:

A basic form (patient support / volunteer registration / contact form)
Add one AI or automation idea, such as:
Chatbot concept for FAQs
Auto-response or data summary

This project satisfies both requirements in a single self-contained HTML file.

What's included

1. Intake form (two modes) A toggle between two forms:

Request support — patients pick a need (transportation, medication pickup, meals, companionship, general question), set an urgency level, and add details.
Sign up to volunteer — volunteers list their skills, weekly availability, and any extra notes.

2. FAQ Chatbot (automation idea #1) A rule-based assistant in the side panel that matches keywords in a user's question against a small FAQ set (hours, transportation, volunteering, medication pickup, cost, privacy). It also recognizes emergency-related language and responds by directing the user to call emergency services rather than answering in-app — standing in for where a real deployment would plug in an actual LLM-powered assistant.

3. Auto-generated summary (automation idea #2) After a form is submitted, the app generates a short "triage note" — a structured summary of the request (requester, need, urgency, suggested next step) plus a plain-language keyword scan that flags language suggesting urgency. This simulates how a coordinator's dashboard might auto-triage incoming requests before a human reviews them.

Design notes
Visual identity built around a calm clinical palette (sage/teal, warm amber, soft paper background) and an animated EKG-style divider as the page's signature element — a nod to the healthcare setting without leaning on clichéd icons (crosses, stethoscopes).
Fully responsive: the two-column layout (form + chatbot) stacks to a single column on mobile.
Accessible focus states on all interactive elements.
Important disclaimer

This is a design/concept prototype, not a real medical or emergency service:

No data is stored or transmitted anywhere — everything runs client-side in the browser.
The chatbot is rule-based (simple keyword matching), not a real AI model.
The "triage" logic is illustrative only and must never be used for real medical decisions.
A production version would need: a real backend, authentication, a clinically-reviewed triage process, a privacy policy compliant with healthcare data regulations (e.g. HIPAA), and a real conversational AI service behind the chatbot.
Files
community-care-connect.html — the complete prototype (open directly in a browser, no build step required)
Possible next steps
Swap the rule-based chatbot for a real LLM (e.g. via the Anthropic API) so it can handle open-ended questions, not just keyword matches.
Persist submissions (e.g. to a database or window.storage in an artifact context) so a coordinator can see a running list of requests instead of just the latest one.
Add a coordinator-facing dashboard view showing all requests sorted by urgency.
Replace the keyword-based urgency flagging with a properly validated, clinically-reviewed triage model.
