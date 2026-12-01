# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** Fleet dispatcher coordinating drivers and route changes. The driver is a related persona; colleagues' concepts are consolidated in the [driver journey](driver-journey-map.html).
- **Goal, what is this user ultimately trying to achieve?:** Keep deliveries on track by coordinating route changes and knowing which stops have actually been completed.
- **Friction, the main barrier (moment of misery) stopping them:** A route reassignment may reach the driver 8–15 minutes late, while delivery status may lag 20–60 minutes on the dashboard. The dispatcher cannot confidently tell whether a driver has the latest assignment or whether a stop is complete.
- **External tools the user is forced to use:** Texts, WhatsApp and phone calls are potential ways to coordinate outside RouteLogic; the synthesis reports messages and other manual workarounds, but does not establish which channel this dispatcher uses for every reassignment.
- **The process, the 3–5 manual steps they take:** Draft sequence to validate: (1) notice a change or inconsistent status; (2) check the dashboard and try to reassign the route; (3) contact the driver outside the product; (4) confirm the current assignment or delivery status; (5) reconcile the information with RouteLogic as updates arrive.
- **Core frustration, where the process feels most "broken":** After sending a reassignment, the dispatcher cannot rely on the driver seeing it promptly; delayed status updates also make the dashboard an uncertain source of truth.
- **The evidence, a quote or behavior from the research:** Reassignments take 8–15 minutes to reach drivers, with no route-change notification (BUG-2044; UXR-02). Driver status updates can lag 20–60 minutes on the dispatcher dashboard (BUG-2072; UXR-09). The synthesis also reports texts, WhatsApp and other manual backups; it does not document the exact five-step sequence above.
- **Journey map, a shareable link or the map file you committed:** [Interactive dispatcher and driver journey](https://perwaldo.github.io/productschool/02-discovery/interactive-persona-journeys.html) — working draft; select a persona to explore its stages.

The link opens the interactive journey on GitHub Pages; use your browser's open-in-new-tab action to keep this document open. The separate [dispatcher journey](journey-map.html) and [consolidated driver journey](driver-journey-map.html) remain available. Their shared handoffs—route-change delivery, driver acknowledgment, outcome updates and offline recovery—are proposals to validate with both roles.

## Opportunity gap

The current workaround may let dispatchers reach drivers directly, but it leaves route changes and delivery status split between messages and a delayed dashboard. The opportunity is to make the latest assignment and its delivery, acknowledgment and status visible in one dependable workflow—while making delays or failures explicit rather than implying confirmation.

This is a proposed advantage to validate with dispatchers and drivers, not a proven competitive result. Test how dispatchers currently confirm changes, which external channels they use, and what they do when a driver is offline or does not respond.

## Source and strategy

- [Problem hook and value proposition](../01-product-thinking/problem-hook.md)
- [AI synthesis and supporting research](ai-synthesis.md)
- RouteLogic's exercise strategy: strip away legacy noise and accelerate everyday work, without losing the enterprise capabilities users need.
