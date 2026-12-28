Lead Intake Automation

Automations fail silently, and urgent leads get lost. This flow takes every form submission, saves the raw message first, then uses Gemini to classify it as a lead, support or spam, with an urgency score. If any step fails, it emails me right away.

I tested that on purpose. I swapped in a model that couldn't answer, and the flow logged one clean row for review and sent me exactly one alert. Nothing was lost.

How it works. Every submission is saved raw first, so nothing is lost if a later step fails. Gemini then returns a category (lead, support or spam), an urgency (low, medium or high), a confidence level, and a one-line reason.

Urgency tiers. High means a cancel request, a billing problem, or a big purchase with a deadline. High leads get the evening reminder if they're still unhandled. Low and medium are logged to the sheet and listed in the morning digest, with no extra alerts.

Anything the AI is unsure about goes to a separate needs-review tab, never forced into a tier.

limits: how-it-works
                                                        flowchart TD
    A[Form submission] --> B[Webhook with API key]
    B --> C[Save raw row to raw inbox]
    C --> D[Return 200 response]
    D --> E[Gemini classifies: category, urgency, confidence, reason]
    E --> F{Router}
    F -->|Urgency not high, confidence ok| G[Classified leads sheet, status New]
    F -->|Urgency high| H[Classified leads sheet, status New]
    F -->|Confidence low| I[Needs review tab]
    H --> J[Instant Gmail alert]
    E -. Gemini fails .-> K[Needs review row: AI failed]
    K --> L[Gmail failure alert]
    G --> M[Morning digest 10 AM weekdays]
    H --> N[Evening urgent reminder 5 PM weekdays]

Known limits.

Instant alerts: urgent leads trigger an email the moment they arrive, but there's no chat or sound alert yet. Only email is built.

Free plan: Make's free plan can't poll every few minutes, so there's no timed escalation. Instead, a morning digest and an evening reminder run on weekdays.

Weekends: urgent leads that arrive over the weekend wait until Monday morning.

Intake: only the web form is supported. Email intake is a possible next step.

Error handling: the failure alert was tested once, using a model that couldn't answer. It produced one review row and one email.

Fallback model: if Gemini is unavailable, switching to another model takes a few minutes. Groq is a possible future fallback, but it's not built.


How to Set it  up:


You'll need a free Make account, a Google account for Sheets and Gmail, and a Gemini API key.

One: create a Google Sheet with three tabs: raw inbox, classified leads, and needs review. In classified leads, add the status dropdown with New, In Progress and Replied, plus an owner column. Spam shows up there as a category.

Two: in Make, create the scenario with a custom webhook protected by an API key header named x-make-apikey.

Three: add the modules in order: save the raw row, return a 200 response, call Gemini with the classification prompt, then the router with normal, urgent and needs review routes.

Four: add the Gmail alert on the urgent route, plus the error handler on the Gemini step.

Five: create the two digest scenarios, morning at 10 and evening at 5, on weekdays.

Never commit your API key to the repo.
