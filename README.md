![Josepia Tobias · Systems Architect](assets/banner.png)

I design and build systems that run a business without being watched: lead follow-ups, payments, bookings, reminders and AI workflows that check their own work. Every one is tested on the cases that break things (duplicates, double clicks, outages, bad input) before it goes live.

### Running in production

| System | What it does | Live |
| --- | --- | --- |
| Tobias Tutorial Center LMS | Learning platform for 60+ students: lessons, adaptive quizzes, story books, an AI content engine that checks its own answer keys, parent updates | [tobiastutorialcenterlms.com](https://tobiastutorialcenterlms.com) |
| TTC Worksheets | 755 printable topics with answer keys, game makers, e-books, verified PayPal and e-wallet payments, renewal and onboarding emails | [worksheets.tobiastutorialcenterlms.com](https://worksheets.tobiastutorialcenterlms.com) |
| Tobias Tutorial Center website | Bookings with one-click confirmation, reminders, reviews, a lead funnel and parent guides | [welcome.tobiastutorialcenterlms.com](https://welcome.tobiastutorialcenterlms.com) |
| Sunnytail Pet Salon (client) | Booking system for grooming and pet hotel | [sunnytailpetsalon.com](https://sunnytailpetsalon.com) |

### Code from those systems

| Repository | Proves | Tests |
| --- | --- | --- |
| [ai-verified-quiz-pipeline](https://github.com/piatobias2002/ai-verified-quiz-pipeline) | AI output checked by a second model; wrong keys fixed only when a judge is sure, the rest sent to a person | 10 |
| [paypal-order-verifier](https://github.com/piatobias2002/paypal-order-verifier) | Payments confirmed with PayPal itself: exact amount, used once, safe under double clicks and outages | 10 |
| [lead-nurture-sequence](https://github.com/piatobias2002/lead-nurture-sequence) | Follow-ups that stop the moment a lead books; one alert per failure, never a silent stop | 9 |
| [resilient-contact-form](https://github.com/piatobias2002/resilient-contact-form) | A form that never loses a message: Firestore, then Apps Script, then a ready-written email | 8 |
| [signed-action-links](https://github.com/piatobias2002/signed-action-links) | One-click Approve buttons in email that scanners cannot trigger and nobody can forge | 9 |
| [indexnow-sitemap-ping](https://github.com/piatobias2002/indexnow-sitemap-ping) | Every sitemap page announced to Bing weekly, safely batched and filtered | 8 |
| [apps-script-firestore](https://github.com/piatobias2002/apps-script-firestore) | The tested data layer behind all of the automations above | 10 |

Each repository runs its tests with one command, `node test/run.js`, with no accounts or keys. A green check means they passed on the latest change.

### How I work

- **Written-first and async.** A short written plan before building; a status note when something ships (done, next, blockers).
- **The edge cases are the job.** Duplicates, retries, limits, failures and bad input are handled and tested, not left for later.
- **No silent failures.** Every automation logs what it did and tells the owner, once, when something breaks.
- **Owners can run it.** Plain-English setup steps and admin screens, so the team does not need me for daily work.

**Stack:** Google Apps Script · Firebase / Firestore · JavaScript · HTML and CSS · LLM APIs · webhooks · PayPal · Netlify

### Contact

- Portfolio, live systems and walkthrough videos: [josepiatobias.com](https://josepiatobias.com)
- Kawit, Cavite, Philippines (UTC+8) · async, written-first
