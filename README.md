# VirtuBox Infotech - Client Success Assessment Response

This repository contains my completed assessment submission for the **Trainee - Client Success** role at **VirtuBox Infotech Private Limited**.

- **Name:** Mohanariprasath J
- **Institute:** KIT - Kalaignarkarunanidhi Institute of Technology, Coimbatore (B.E. CSE, 2027)
- **Email:** `kit27.cse31@gmail.com`
- **Date:** December 1, 2026
- **GitHub Repository:** https://github.com/Mohanariprasath/Client-Success-Manager.
- **Google Drive Folder:** https://drive.google.com/drive/folders/1dPcPvhHFcClUjNECH_Z5ypzrgk1qoEj3?usp=drive_link

## Files in this Repository
- [`Client-Success-Assessment-Response.pdf`](./Client-Success-Assessment-Response.pdf) - Clean PDF version of my answers to Questions 1-10.
- [`Assessment-Test-(Client-Success)-v1.pdf`](./Assessment-Test-(Client-Success)-v1.pdf) - Original assessment case study and questions.
- [`README.md`](./README.md) - Full response in Markdown format.

---

## Assumptions

Since the 15-outlet restaurant chain already has the hardware delivered and the software ready, I am working with a few practical assumptions:
- Each outlet has 2 to 3 self-ordering kiosks connected to the restaurant's billing counter (POS), kitchen printer, and UPI/card payment machine.
- One person from the client's head office coordinates the chain-wide rollout, while individual outlet managers handle daily floor operations.
- Each outlet has working power sockets and stable internet (ideally Wi-Fi or LAN with a 4G dongle as backup) before its kiosks are switched on for customers.
- Any outage during lunch or dinner rush is treated as top priority because it directly stops orders and sales.

---

## Question 1: Onboarding the 15-Outlet Restaurant Chain

### Key steps from kickoff to go-live
1. Get a proper handover from the sales team first so I know what was promised, the outlet list, which billing system and payment gateway they use, and any concerns the client raised early on.
2. Hold a kickoff call with the client's head office lead to agree on the 30-day schedule, decide who approves menu changes and site readiness on their side, and set up a shared WhatsApp group and weekly check-in call.
3. Collect all menu items, prices, add-ons, GST details, and payment credentials, and ask each outlet manager to send quick photos confirming power points, kiosk placement, and Wi-Fi speed.
4. Set up the software and test it properly at 2 pilot outlets first by placing real test orders (ordering, paying via UPI/card, printing the kitchen slip, and testing a refund).
5. Train managers and counter staff during quiet afternoon hours on the actual kiosks, using simple printed guides rather than technical manuals.
6. Roll out the remaining 13 outlets in two batches instead of all at once, watching order volume and error logs closely during lunch and dinner rushes.
7. Run a Day-30 review with the client to confirm all 15 outlets are steady, collect formal sign-off and feedback, and move into regular monthly check-ins.

### What I would do in Week 1
- **Day 1:** Finish the internal handover, confirm that hardware has physically reached all 15 outlets without damage, and build a simple master tracker listing all 15 outlets and their status.
- **Day 2:** Run the kickoff call with the client coordinator, finalize the 2 pilot outlets and batch dates, and send a short recap email listing who owes what and by when.
- **Days 3 and 4:** Send an easy-to-fill menu sheet and a one-page photo checklist for outlet readiness, then do quick 10-minute calls with outlet managers to collect their details and site photos.
- **Day 5:** Confirm the 2 pilot outlets are fully ready, book next week's testing and staff training slots, and send the head office lead a clear Week 1 update showing which outlets are ready and what is pending.

### What success looks like after onboarding
By Day 30, all 15 outlets are live on time with minimal downtime and fewer than 2% failed orders. Outlet staff know how to switch kiosks on, change receipt paper rolls, mark sold-out items out of stock, and restart a frozen screen without needing to call support. Customers are actively using the kiosks (around 25% to 35% of daily orders), the client signs off happily, and our regular review schedule is in place.

---

## Question 2: 30-Day Rollout Project Plan

### Main phases of the project

| Phase & Timeline | Outlets | Main Work | Completion Check |
| :--- | :--- | :--- | :--- |
| **1. Setup & Checks** (Days 1 to 5) | All 15 | Kickoff call, confirm hardware delivery, collect menus and payment details, check outlet power and Wi-Fi. | Tracker ready, 2 pilot outlets confirmed and checked. |
| **2. Testing & Pilot** (Days 6 to 12) | 2 Pilot outlets | Load menus, connect POS and payment gateway, run ₹1 to ₹10 live test orders, train pilot staff, monitor for 3 days. | Clean kitchen printing and payments, training notes refined. |
| **3. Batch Rollout** (Days 13 to 24) | 6 outlets (Days 13-18)<br>7 outlets (Days 19-24) | Copy verified setup to remaining outlets, train staff during off-peak hours, watch lunch and dinner rush closely. | All 15 outlets live and taking customer orders by Day 24. |
| **4. Stabilization & Sign-off** (Days 25 to 30) | All 15 | Fix leftover edge cases, clean up small menu issues, verify uptime and failed-order rate, complete Day-30 handover. | Client sign-off and smooth transition to regular reviews. |

### Risks I foresee and how to handle them
- **Outlet internet or power isn't ready on launch day:** Ask for photos and a speed check in Week 1, and recommend keeping a 4G dongle as backup so a Wi-Fi drop does not shut down the kiosks.
- **Menu prices or tax details arrive late:** Give the client one standard spreadsheet on Day 3 and agree on a rule that menu edits lock 3 days before each batch goes live.
- **Non-technical staff switch kiosks off when busy:** Train during quiet afternoon hours, pick one confident staff member at each outlet to help teammates, and show them how kiosks reduce billing counter stress.
- **Payment or kitchen printer sync glitches:** Never skip live ₹1 to ₹10 test orders before opening to diners, and make sure staff know how to switch back to the billing counter in under a minute if anything fails.
- **Launching all 15 outlets on one day overwhelms support:** Rolling out in batches (2, then 6, then 7) ensures any early bug is caught during the pilot instead of affecting 15 outlets at once.

### How I would make sure timelines are met
I would track every outlet on one shared sheet and check readiness 48 hours before each batch launches. If a Batch 1 outlet still lacks Wi-Fi or menu approval, I would swap it with a ready outlet from Batch 2 instead of holding up the whole schedule. I would also run quick 15-minute internal catch-ups with our tech team daily, check in with the client twice a week, and keep Days 25 to 28 free as buffer time.

---

## Question 3: Demos and Training for Non-Technical Staff

### How I would conduct demos and training
- Run short 30 to 40 minute sessions between 3:00 PM and 5:00 PM when the restaurant is quiet, standing right in front of the live kiosk rather than presenting long slide decks.
- Use plain language instead of tech terms (saying "kitchen slip" or "restart the screen" instead of "KOT sync" or "reboot client"). I follow a simple loop: I show it once, they do it with their own hands, and then they explain it back to me.
- Split the focus slightly by role. Outlet managers need to know morning startup, marking items out of stock, checking daily totals, basic restarts, and sending a clear photo if they need support. Floor staff need to know how to invite diners to use the kiosk, help with add-ons or UPI payments, change receipt paper rolls, and move customers to the counter if a kiosk stops working.
- Pick one willing person per outlet as the go-to kiosk helper so new shift staff have someone nearby to ask, and do a quick 5-minute rush-hour practice where they help a customer and change a paper roll under mild time pressure.

### Materials I would prepare
- A laminated one-page visual cheat sheet kept behind the billing counter with numbered pictures for turning kiosks on, hiding out-of-stock items, changing paper rolls, and contacting support.
- Short 60-second screen/phone videos sent on WhatsApp (in English and the local language), one video per task, so staff can replay them anytime.
- A simple "If this happens, do this" troubleshooting card (for example: blank screen -> check plug -> switch off and on -> call support with outlet name).
- A small standee next to the kiosk and a simple one-line prompt for staff to tell guests: *"No waiting in line, you can order and pay right here in 30 seconds."*

### How I would check if training was effective
Before wrapping up any session, I would ask each staff member to complete three tasks on their own: place an order with customizations, mark an item out of stock, and reload receipt paper. After launch, I would watch the first two weeks of support tickets. If basic "how-to" calls drop quickly and operator-caused errors stay low, the training worked; if one outlet keeps calling for basic steps, I would schedule a quick 15-minute refresher call with them.

---

## Question 4: Peak-Hour Outage (3 Kiosks Stop Accepting Orders)

### Immediate response (first 0 to 10 minutes)
My first priority during a lunch or dinner rush is protecting the restaurant's sales, not troubleshooting while customers walk out. I would call the outlet manager within 5 minutes, own the issue, and ask them to immediately take orders at the regular billing counter while putting a neat "Please order at the counter" note on the 3 kiosks. At the same time, I would spend two minutes gathering basics: did all 3 kiosks freeze together, is there an error on screen (ask for a WhatsApp photo), and is the counter POS and Wi-Fi still working?

### Coordinating with the technical team
I would immediately log it as a critical outage and call or message our support and engineering lead directly instead of waiting in a ticket queue. To save engineers time, I would pass everything in one clean message: outlet name, the 3 kiosk IDs, exact time it started, the screen photo, whether the counter POS and other outlets are unaffected, and whether any menu update just ran. While the tech team checks logs, payment gateway status, or remote restarts, I shield them from repeated client calls and check back with them every 15 minutes. If it turns out to be hardware failure, I would arrange a spare unit swap or technician visit right away.

### Communicating with the client
I would message or call the client within 5 to 10 minutes, and never go silent while the team investigates, sending updates every 15 to 20 minutes in plain, honest language without blaming their Wi-Fi before we have proof. For example:

> "Hi [Name], we've flagged the 3 kiosks at [Outlet Name] as top priority and our tech team is checking them right now. To make sure you don't lose any orders during rush hour, please route guests to the billing counter for now. I'm staying on this and will update you again by [time in 15 mins]."

Once fixed and verified with a test order, I would send a short follow-up note within 24 to 48 hours explaining what caused it, how long it lasted, and what we changed so it does not happen again.

---

## Question 5: Month-2 Recovery (Low Usage, Unhappy Client, High Churn Risk)

### Identifying the root cause
- **Check the numbers by outlet:** Look at usage across all 15 outlets separately. Are all 15 low, or are 4 or 5 outlets dragging the average down? Also check where customers drop off on screen and whether failed orders or uptime issues are scaring people away.
- **Read past support tickets:** Review every complaint from the last 60 days to see if recurring bugs or slow support responses broke their trust.
- **Visit outlets during rush hour:** Drop into two low-usage outlets and one high-usage outlet to see what happens in person. Often kiosks are placed in dark corners, switched off by staff, or stuck with cluttered menus.
- **Have honest 1-on-1 conversations:** Speak separately with the head office sponsor (to understand what results they expected vs. saw) and a few outlet managers (to hear what annoys staff on the floor).

### Steps to rebuild trust
I would set up an honest reset call with the client where I listen first and own where we fell short without getting defensive. I would share the exact findings from the outlet audit and agree on a focused 30-day recovery list with 3 to 5 clear actions and dates, for instance: fixing the top recurring bugs, simplifying cluttered menu screens, moving poorly placed kiosks closer to the entrance with clear signage, and running quick 20-minute staff refreshers at lagging outlets. Delivering visible fixes in the first 7 to 10 days and sending a simple weekly progress update rebuilds confidence fast.

### Reducing churn long-term
- Show value in terms the restaurant cares about, such as shorter billing queues during weekend rushes and higher average bills when customers see add-on photos on the kiosk.
- Account for restaurant staff turnover by doing quick refresher check-ins every quarter and keeping WhatsApp training videos handy for new hires.
- Watch weekly usage trends so if any outlet drops sharply or sees rising order failures, I reach out proactively before the client gets frustrated again.

---

## Question 6: Product Feedback ("Order customization is confusing for customers.")

### Documenting and validating the feedback
First, I would log the exact feedback with outlet names, dates, and which menu items cause trouble. Then I would check the data to see how many customers start customizing an item and abandon their cart before paying, and how long they spend on that screen. Next, I would watch 10 to 15 real customers order at an outlet to see where they actually get stuck (for example, too many mandatory pop-ups, unclear "optional vs. required" labels, or a hard-to-find "Add to Cart" button). I would also check if other restaurant clients face this to tell whether it is a menu setup issue or a product UI issue.

### Communicating this to the Product team
Instead of forwarding a vague complaint, I would send Product a crisp summary containing: what is happening with screenshots or a 30-second phone video of a user getting stuck, how many outlets and orders are affected (including the drop-off rate), what I can simplify right away in the client's menu settings, and what UI improvement would solve it permanently (such as cleaner option grouping or clearer step indicators).

### Following up with the client
I would thank the client within 24 to 48 hours and immediately tidy up any overly complicated menu options we can fix on the configuration side right away. For the larger UI update, I would share an honest status update from Product without promising unconfirmed release dates. When Product builds the improvement, I would invite the client to try it first at 1 or 2 outlets and share before-and-after completion numbers to close the loop.

---

## Question 7: Client Success Metrics and Reporting Cadence

| Type | Metric | Why Track It | Reporting Cadence |
| :--- | :--- | :--- | :--- |
| Usage 1 | **Kiosk Adoption Rate (%)**<br>`(Kiosk Orders / Total Orders) * 100` | Shows whether diners are actually choosing kiosks over the counter across outlets. | Weekly (first 60 days), then Monthly |
| Usage 2 | **Order Completion Rate (%)**<br>`(Completed / Started Orders) * 100` | Catches confusing menus, payment timeouts, or POS sync errors hurting sales. | Checked daily internally; Weekly to Client Ops |
| Usage 3 | **Kiosk Uptime & Daily Orders/Kiosk**<br>`(Online Hrs / Open Hrs) * 100` | Confirms kiosks stay powered on and actively earning (paired with average order value). | Daily uptime alerts; Weekly/Monthly summary |
| Satisfaction 1 | **Customer Satisfaction (CSAT)**<br>1 to 5 rating after onboarding or tickets | Measures how happy staff and managers are with training and support quality. | After Day-30 launch & monthly ticket roll-up |
| Satisfaction 2 | **Net Promoter Score (NPS)**<br>0 to 10 ("Likely to recommend?") | Tracks overall leadership sentiment and renewal/expansion health. | Quarterly (before QBR) & Day-60 check-in |

**Reporting summary:** Internally, I would keep an eye on downtime and failed orders every day. With the client, I would share a short weekly report during the first 60 days while outlets settle in, then move to a monthly executive summary and a bigger quarterly review covering overall ROI, satisfaction scores, and upcoming product updates.

---

## Question 8: Updating a Client FAQ Page (Web & SEO Basics)

### How HTML, CSS, and JavaScript help
- **HTML** gives the page its content and clear structure using proper headings (`<h1>`, `<h2>`), numbered steps, links, and screenshots so both readers and search engines understand it.
- **CSS** handles layout, colors, spacing, and mobile responsiveness. That matters because an outlet manager checking an issue during dinner rush will almost always open the FAQ on a phone, not a desktop.
- **JavaScript** adds interactivity without reloading the page, such as filtering topics, opening and closing answer boxes, or letting users search in real time.

### One example of how JavaScript improves client experience
**Live search that auto-expands matching answers:** If a manager types `"paper jam"` or `"UPI failed"` into a search bar at the top of the FAQ, JavaScript can filter out unrelated questions as they type and automatically open the matching troubleshooting steps. Instead of scrolling through 30 questions during a rush, they find the exact fix in under 5 seconds.

### Why basic SEO matters for support documentation
Non-technical staff often type an error message straight into Google (for example, `"VirtuBox kiosk printer blinking red"`) instead of logging into a help portal. Clear page titles, meta descriptions, clean URLs, and descriptive headings help the official answer show up at the top. When clients can find fixes themselves in seconds, routine support tickets drop and our team stays free for urgent issues.

---

## Question 9: Outlet Performance Data Analysis

| Metric | Value |
| :--- | :--- |
| Daily Orders | 120 |
| Orders via Kiosk | 45 |
| Failed Orders | 5 |
| Avg Order Value | ₹320 |

**Assumption:** Assuming "Orders via Kiosk" (45) represents total orders attempted on the kiosk (which includes the 5 failed orders), the number of successful, paid kiosk orders is `45 - 5 = 40`.

1. **Kiosk adoption percentage:**
   `(45 / 120) * 100 = 37.5%` *(or `40 / 120 * 100 = 33.33%` counting only completed orders)*

2. **Daily revenue from kiosks:**
   Successful kiosk orders = `45 - 5 = 40 orders`
   Daily kiosk revenue = `40 * ₹320 = ₹12,800`
   *(Note: If 45 already excluded the 5 failed attempts out of 50 total attempts, kiosk revenue would be `45 * ₹320 = ₹14,400` with a 10.0% failure rate. Either way, 5 failed orders equal ₹1,600/day in lost sales.)*

### One insight I would share with the client
Customer adoption is already solid at **37.5%**, which proves diners are comfortable ordering on the kiosks. However, **5 out of 45 kiosk orders (11.1%) are failing**, which is far too high (a healthy target is under 2%). At ₹320 per order, those 5 failures cost this single outlet **₹1,600 per day (~₹48,000 per month)** in lost revenue and leave guests frustrated. Before trying to push more diners to the kiosks, I would recommend auditing the failure logs together right away (checking payment gateway timeouts, Wi-Fi drops, or POS sync errors) to bring failures below 2% and recover that lost revenue.

---

## Question 10: Handling Feedback ("Your product is good, but your support is slow.")

### How I would respond verbally in the moment
I would stay calm, thank them for being direct, take ownership without making excuses or blaming the support team, ask for one or two specific examples, and commit to a clear follow-up time:

> "Thank you for telling me honestly. I'm glad the product is working well for you, and I completely understand why slow support is frustrating when every minute matters during a meal rush. I take ownership of this. Could you tell me one or two recent tickets where you felt stuck waiting? I'll look into them right after this call and get back to you by [specific time tomorrow] with what caused the delay and what we're changing."

### Internal steps I would take after the call
- Pull the client's last 30 to 60 days of support tickets the same day to check real first-response times, resolution times, and where tickets got stuck between teams.
- Review those delays with our Support Lead to find out whether urgent rush-hour issues were marked as low priority, lacked context at intake, or hit shift gaps.
- Flag the account so urgent tickets get routed properly, and call or email the client back within 24 to 48 hours with clear findings and concrete fixes.

### How I would prevent this feedback in the future
First, set clear response-time targets based on urgency (such as 15 minutes for rush-hour outages) with alerts before a ticket runs late. Second, never leave a client waiting in silence while engineers investigate; send short updates at fixed intervals so they know someone is actively on it. Third, align support coverage with restaurant rush hours (lunch, dinner, and weekends), keep simple visual troubleshooting guides handy for routine fixes, and track support satisfaction ratings every month.
