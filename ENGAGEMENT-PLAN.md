# Flegers MVP: engagement plan (proposal)

This document sets out what the Flegers MVP includes, and how it is priced, scheduled, accepted, and changed. It is a proposal. Every number, date, and term in it is proposed and open for discussion until both sides sign.

The **Flegers App Blueprint mockups** (four sections: customer app, driver app, admin dashboard, and website) show the **full product**. This document defines the **MVP**: the smaller first version that the fixed price and the date below cover. Features in the mockups that are not in the MVP are listed for later phases. `PLAN.md` describes how the MVP is built (platform, infrastructure, and build order). Where `PLAN.md` says "the mockups are the screen list," this document controls: the mockups are the full product, and sections 3 and 4 define the MVP.

**The short version**

- **Scope:** the MVP defined in section 3, a deliberate subset of the full mockups. Features left for later phases are listed in section 4.
- **Price:** $80,000 fixed for that MVP, with the default rules in section 6 included.
- **Paid in three parts:** $32,000 to start, $32,000 when the live trip is accepted on staging, $16,000 at handoff.
- **Timeline:** 36 working days of build. Start Monday, January 11, 2027: handoff Wednesday, March 3, 2027. Start Monday, January 4, 2027: handoff Wednesday, February 24, 2027. Store review comes after handoff and is Apple's and Google's wait.
- **After handoff:** an ongoing product partnership at $5,000 per week, starting at handoff, including the first 30 days. Later-phase features can be built during this partnership.
- **Missing business rules** are covered by written defaults. A different rule is a change order with its own price and timeline.

## 1. Why this plan exists

The mockups show the full product, including features that are not needed for the first real trips or that depend on outside approvals. Building all of them before launch would put the price and the mid-March date at risk. This plan therefore fixes which part of the full product is the MVP.

Several business rules are also not decided yet, such as what happens when a customer cancels late, when no driver is found, or when a card is declined. The MVP can still be priced now, because every open rule gets a written default. The default is what the $80,000 includes. If Flegers wants something different, that is a change, priced and scheduled on its own. This way the fixed price and the date hold even though some rules are still open.

## 2. Definitions

- **Full product:** everything shown in the Flegers App Blueprint mockups, across all four sections.
- **MVP:** the first version defined in section 3. It is what the $80,000 and the 36 working days cover.
- **Later phase:** a feature from the full product that is not in the MVP (section 4). Later phases are not part of the MVP price or timeline. The data foundations for later phases (section 4a) are part of the MVP.
- **Scope baseline:** the MVP definition in section 3, the later-phases list in section 4, the data foundations in section 4a, the "Left out of this MVP" list in section 7, and the defaults in section 6. Together these are the agreed spec. The mockups are the design reference for the screens the MVP includes.
- **Checkpoint:** the end of a build phase, where the client reviews the work against that phase's checklist.
- **Handoff:** the date when the "Done when" checklist (section 8) and the smoke test (section 9) have passed on staging, and both apps have been submitted to Apple and Google for review. Handoff is completion of the build. It does not depend on store approval.
- **Launch period:** the time from handoff onward, including store review and the first weeks in the stores. Fixing bugs does not pause it, and open bugs do not delay the start of the ongoing partnership.
- **Bug:** the product does not do what the agreed spec says. A request to do something the agreed spec does not say is a change, not a bug.
- **Change order:** a written description of a change, its price, and its effect on the timeline, approved in writing by the client before the work starts.
- **Business day:** Monday to Friday, not counting the holidays listed in section 11.

## 3. MVP definition

The MVP lets a customer book a driver now for their own car, a driver apply and be approved by a person in admin, and a trip run from request to charge and weekly payout. It covers every screen in the mockups, but some screens are simpler than the mockup. Where the MVP differs from the mockup, the MVP version is described below.

### Customer app (iPhone and Android)

| Screen | In the MVP | Not in the MVP (see section 4) |
|---|---|---|
| 1. Welcome | The welcome screen in the mockup design, with "See price & book" and "Log in". The "background-checked driver" wording is shown. | Nothing from this screen. |
| 2. Book | Pickup address, **Now** or **Later**, with a start time up to the book-ahead limit set in admin (starting value 48 hours), the trip lengths set in admin (starting values 2 / 3 / 4 / 6 hours), optional note, estimated price. A pickup outside the service areas set in admin is refused. No account needed to see the price. "Book" leads to sign-up or Confirm and pay. | The "Full day" option is not a separate feature: admin can add any length, including a full day. |
| 3. Sign up | Continue with Gmail (and Sign in with Apple on iPhone), first and last name, phone number for contact, one car, one card. | Email codes, mobile text codes, SMS consent, Apple Pay, and Google Pay. |
| 4. Confirm & pay | Pickup, When (Now, or the chosen later time), hours booked, car, price breakdown (driver time, booking fee, estimated total), the card on file, and "Request driver". Stripe holds the estimate. Cancel is free during the free-cancel window set in admin (starting value 2 minutes) after a driver accepts. | Apple Pay, and the note about a tip after the trip. |
| 5. Driver on the way | Live map, "Arriving in N min", driver first name, the driver's star rating and trip count, "Background checked" when admin has marked that driver's background check as passed, and the four boxes for the 4-digit code. Cancel request. | Driver photo, and the Call and Text buttons, which are not planned (section 7). |
| 6. On trip | Clock of time used. The trip ends when the customer or driver taps End, or when booked time runs out. "Need more time?" lets the customer request extra time from the choices set in admin (starting values +30 min and +1 hr), and shows pending, approved, or declined. "Message driver" opens in-app messages between the customer and the driver. "Share trip with friends or family" creates a link the customer can send, which shows the live trip to anyone who opens it, without an account. "Safety & Emergency · Call 911" places a normal phone call. | Nothing from this screen. |
| 7. Trip complete | The amount Stripe charged, the trip summary, "How was [driver]?" with 1 to 5 stars, and "Submit & done" back to Book. | Comment, private feedback, and tip. |
| 8. Account | Name, the one car, the one card on file, recent trips with what each charged, Help & support (a link to a contact email or phone number the client provides), and Log out. | More than one car, several payment methods, and trip history with receipts. |

### Driver app (iPhone and Android)

| Screen | In the MVP | Not in the MVP (see section 4) |
|---|---|---|
| 1. Apply | After Gmail sign-in (Sign in with Apple on iPhone). Basic info: name, mobile number for contact, city or area, date of birth (minimum driver age set in admin, starting value 25). Driver's license photo, front and back, taken on this screen. One agreements checkbox linking to the client-provided terms. | The 4-step application (ID and background check, set up pay), email and mobile codes, selfie, the two scooter photos, availability choices, and state, ZIP, and country. |
| 1b. Selfie camera | Not in the MVP. | The selfie screen. |
| 2. Application status | Waiting, approved, or rejected. An app alert tells the driver the result. If the Flegers team asks for more info, the request is shown here (for example "Please upload a clearer photo of your license back.") with "Upload photo", and the new photo goes to the application. If rejected, the reason is shown. The Video interview step is shown, without the Zoom link. The Zoom link is kept in admin's Prices and settings, and the Flegers team sends it to the driver. The Background check step shows its status, which admin sets by hand. When approved, the driver sets up pay here with Stripe (bank account). | The ID and selfie check step, the automatic Checkr result, and text updates. |
| 3. Home | Go online or offline. Today's earnings and trips. Upcoming "Later" bookings the driver accepted, with their start times. The driver's rating. | Nothing from this screen. |
| 4. New request | Full-screen alert with sound, countdown set in admin (starting value 20 seconds), pickup area, hours booked, estimated earnings, the customer's rating, Accept or Decline. | The tip shown on the request. |
| 5. Pickup & start | Navigate (opens Google Maps or Apple Maps), "I've arrived", the 4-digit code the customer enters, and "Customer not available" (default 4 in section 6). "Photos of the car (before driving)": Front, Back, Left, and Right. The trip starts when the code matches and all 4 photos are taken. | The Call and Text buttons, which are not planned (section 7). |
| 6. On trip | Time left, trip details, the 911 button, and End trip. An extra-time request from the customer, with the new end time and the extra driver pay, and Approve or Decline. When the driver taps End trip, the driver takes a photo of where the car was parked. "Message" opens in-app messages with the customer. "Share location" creates a link the driver can send, which shows the live trip. | Report to Flegers. |
| 7. Earnings | Today, this week, totals, and the trips. Weekly payout to the driver's bank through Stripe. | Tips. |

### Admin website

| Screen | In the MVP | Not in the MVP (see section 4) |
|---|---|---|
| Live overview | Drivers online, trips happening, requests waiting, completed today, upcoming Later bookings, and the map. From a trip, admin can open its 4 car photos and parking photo, for damage or insurance questions. After the no-driver alert time set in admin (starting value 2 minutes) with no driver, assign an online approved driver. | Alerts about expiring driver documents. |
| Driver applications | List with Pending, Approved, and Rejected. Open an application to see the basic info and the license photos, and the internal note. Approve driver, Ask for more info (with a message to the driver), or Reject with a reason. A Background check step that admin sets by hand to not started, passed, or failed, after Flegers runs the check outside the app. The driver gets the result or the request as an app alert. | Stripe Identity (ID and selfie match), the automatic Checkr connection, and texts to the driver. |
| Prices and settings | Hourly rate, booking fee, and driver pay per hour. Service areas, trip lengths, and the operating values listed in section 6a, all editable by admin without a developer. | Other settings. |
| Trips | Not in the MVP. | Trip search, filters, trip detail with photos, and refund or adjust. |
| Customers | Customer list with the total and new-this-week counts, search, and a customer detail: name, phone, email, customer since, trips, total spent, average rating given, the rating drivers gave the customer, cars on file, recent trips, internal notes, and "Block customer". Moved into the MVP on Dec 23. | Nothing from this screen. |
| Analytics | Not in the MVP. | Charts and export. |

### Website

| Page | In the MVP | Not in the MVP (see section 4) |
|---|---|---|
| flegers.com home | One page in the mockup design: what Flegers is, how it works, the price from admin's Prices, links to download the two apps, the "Drive with us" links to the recruiting page, the "background-checked driver" wording, the "Checked drivers" section, and the "Live tracking" section with "share your trip with family". In place of the "Book a driver now" box, a "Download the app" button that sends visitors to the customer app in the App Store or Google Play. Booking stays in the customer app. | Web booking. |
| flegers.com/drive | The "Drive with us" recruiting page in the mockup design: the hiring pitch, pay, schedule, weekly pay, what you need, and how to start, including the video interview step. "Apply now", "Apply in 5 minutes", and "Start application" open the driver app, where drivers apply. Driver pay per hour, minimum driver age, and service areas on the page come from admin's Prices and settings. | The web application form. The selfie and scooter steps under "How to start". The "100% of your tips" line. |

### Admin control instead of fixed values

No business value is fixed in the code. Every business value in the MVP (service areas, trip lengths, prices, time limits, minimum driver age, and the other values in section 6a) is a setting that admin can change. The values named in this document are starting values only. Changing a setting in admin is normal use of the product, not a change order.

### Backend and delivery

- **Backend and infrastructure.** AWS, as described in `PLAN.md`, including Gmail sign-in (and Sign in with Apple on iPhone), app alerts, live maps, and Stripe hold, charge, and weekly driver payout. Private photo storage holds the driver license photos. The data is stored so later-phase features can be added without rebuilding it (section 4a).
- **Delivery.** Staging and production, smoke test, and submission of both apps to Apple and Google.

### Design

The mockups set the look for the MVP screens: layout, colors, and branding. Where an MVP screen is simpler than the mockup, as described above, the elements listed as not in the MVP are left off, and the rest of the screen follows the mockup. The client provides the logo and brand colors.

## 4. Later phases

These features are in the full product mockups but not in the MVP. The phase column is a proposed order. Phase 2 is the next set of features after launch. "Later" means after phase 2, or whenever Flegers chooses. Later-phase work is done during the ongoing partnership after handoff (section 12), or quoted as a change order. It is not part of the $80,000 or the 36 working days.

| Area | Feature in the mockups | Proposed phase | Why not in the MVP |
|---|---|---|---|
| Driver approval | Automatic background check and driving record (Checkr) | Phase 2 | Needs a Checkr account and approval. In the MVP, admin sets the same background check step by hand. |
| Driver approval | Selfie, Stripe Identity ID and selfie match | Phase 2 | Part of the automated ID check that goes with the background check. Needs a Stripe Identity setup. |
| Driver approval | Scooter photos, availability choices | Phase 2 | Not needed to approve a driver from basic info and a license. |
| Messaging | SMS: mobile text codes, approval texts, texts at each application step, SMS consent, 10DLC | Phase 2 | Needs 10DLC registration, which takes time and is outside the developer's control. App alerts cover the MVP. |
| Sign-up | Email codes (Resend) | Phase 2 | Gmail sign-in and Sign in with Apple already verify the account. |
| Sign-up | Apple Pay and Google Pay | Phase 2 | A saved card is enough to book and pay. Wallets add payment setup and testing on both platforms. |
| Booking | "Full day" length | Not a separate feature | Admin can add any trip length, including a full day, in Prices and settings. A full day priced differently from the hourly rate is left out (section 7). |
| After trip | Tips, comments, private feedback | Phase 2 | Not needed to complete and charge a trip. Tips add a second charge and payout rules. Star ratings were moved into the MVP on Dec 23. |
| Account | More than one car, several payment methods, trip history with receipts | Phase 2 | One car and one card are enough to book. |
| Admin | Trips screen (search, filters, detail, refund or adjust) | Phase 2 | Live overview covers running trips. Refunds are done in the Stripe dashboard. |
| Admin | Customers screen (search, notes, block) | Moved into the MVP (phase one), Dec 23 | Joel moved it into phase one on Dec 23. |
| Admin | Analytics (charts, export) | Phase 2 | Moved from later than phase 2 to phase 2 on Dec 23. Stripe and the database hold the records. |
| Admin | Expiring driver document alerts | Phase 2 | Moved from later than phase 2 to phase 2 on Dec 23. The expiry date on each document is stored in the MVP. |
| Website | Web booking on flegers.com | Later | A second booking flow with its own sign-in and payment screens. The customer app is the booking channel at launch. On Dec 23, Joel said website visitors should be directed to the app, so the MVP puts a "Download the app" button where the booking box is. |
| Website | Web application form on flegers.com/drive | Later | The recruiting page is in the MVP. Its buttons open the driver app, where drivers apply. |

## 4a. Data foundations for later phases

A later-phase feature stays out of the MVP, but the way the data is stored should not have to be rebuilt when that feature is added. Each later-phase feature in section 4, and each likely future feature in section 7, was checked against the mockups with one question: **does what the mockup shows change how the records relate to each other?**

- If it only changes a screen, or only adds information that can stay empty until the feature exists, it can wait.
- If the mockup shows a change in how records relate, for example one car per customer becoming several saved cars, or one charge per trip becoming a charge plus a tip and a refund, the MVP builds that structure now. The MVP stores its own data in it and uses only the MVP features. The later feature itself, with its screens and rules, is still built in its later phase.

The "Shown in the mockups" column names the screen and the element that each foundation is based on.

### Foundations included in the MVP build

| # | Foundation built in the MVP | MVP use | Makes room for | Shown in the mockups |
|---|---|---|---|---|
| 1 | **Settings, service areas, and trip lengths as their own records.** Settings are stored by name instead of in one prices row. Each service area and each trip length is its own record. | The admin settings in section 6a. | New settings later, and different prices per trip length or per service area. Already part of the MVP. | Admin menu "Settings & prices" on the admin screens. Book shows the trip lengths 2 hr, 3 hr, 4 hr, 6 hr, and Full day as separate choices. (Service areas and admin control come from section 6a.) |
| 2 | **Cars as a list per customer, with one marked default, and each trip records the car used.** | One car per customer. | More than one car per customer, choosing the car when booking, and trip history that shows which car was driven. | Account: "My cars", "+ Add car", two saved cars, one marked "Default". Confirm & pay: "Car · Toyota Camry · ABC-1234 · Change". Account "Recent trips" names the car on each trip ("Marcus R. · Camry", "Alicia G. · Odyssey"). Admin Customers: "Cars on file" with two cars. |
| 3 | **Payment methods as a list per customer, each with its type (card, Apple Pay, Google Pay).** | One card on file. | Several payment methods, and Apple Pay and Google Pay. | Account: "Payment methods" (plural). Confirm & pay: "Visa ending 4242 · Change payment method". Sign up: "+ Add card or Apple Pay". |
| 4 | **Money records as a list per trip.** Each hold, charge, tip, refund, or adjustment is its own record, linked to its Stripe payment, with its type, amount, status, and dates. Driver payouts add up these records. | The hold, the final charge or late-cancel/no-show charge, and released holds. | Tips, in-app refunds and adjustments, and receipts that list each amount. | Trip complete: breakdown with "Tip (15%)" and "Charged to Visa 4242". Confirm & pay: "Tip is added after the trip." Driver Earnings: "Tips", and "1 hr 48 min · tip included". Admin Trips, trip detail: "Refund / adjust charge". |
| 5 | **Extra-time requests as records on a trip.** Each request has the extra time asked for, its status (pending, approved, declined), and dates. The trip's booked time is the original booked length plus the approved extra time. | Extra-time requests, approved or declined by the driver. Extra time was moved into the MVP on Dec 23. | Already used by the MVP. | Customer On trip: "+ 30 min", "+ 1 hour", "Pending driver's approval", "Approved". Driver On trip: "Dana wants 1 more hour", Approve, Decline. Admin Trips, trip detail: "Extra-time requests" (plural). |
| 6 | **Files as a list attached to a record.** Each file has a type (license front, license back, later selfie, scooter, car photos, parking photo), the record it belongs to, and an optional expiry date. | License front and back on the driver application, and the four car photos and parking photo on each trip. The car and parking photos were moved into the MVP on Dec 23. | Selfie, scooter photos, re-uploading a clearer photo when asked, and alerts for expiring driver documents. | Driver Apply: photos for selfie, license front, license back, scooter side, scooter other side. Admin Driver applications: license front, license back, selfie, and "Expires 08/2029". Driver Application status: "Please upload a clearer photo of your license back", "Upload photo". Driver Pickup & start: "Photos of the car" Front, Back, Left, Right. Admin Trips, trip detail: "4 car photos + parking photo". |
| 7 | **Driver approval as a list of steps, plus a history of review actions.** Each step has a type (manual review, background check set by admin, video interview; later ID and selfie check, automatic background check), a status and result, and dates. Each review action (submitted, approved, rejected, "more info requested") is kept with its note and who did it. | One manual review step, ending in approved or rejected, with "Ask for more info" and reject with a reason, the video interview step as a Zoom link, and a background check step that admin sets by hand. | Stripe Identity and the automatic Checkr connection. | Driver Application status: steps "Application submitted" (with date), "ID & selfie verified · Matched automatically", "Background check · In progress", "Video interview", "Set up pay & start driving", and the request for a clearer photo. Admin Driver applications: tabs New, In review, Approved, Rejected; badges "Check running", "Ready", "ID mismatch"; "ID & selfie match (Stripe Identity) · Passed"; "Background & driving record (Checkr) · In progress"; "Internal note"; Approve driver, Ask for more info, Reject. Driver Apply: "4 steps to become a Flegers driver". |
| 8 | **A trip records when it is for.** Each trip stores its scheduled start time. | Now and Later bookings. Later bookings were moved into the MVP on Dec 23. | Already used by the MVP. | Book: "Now" and "Later · up to 48 hrs ahead". Confirm & pay: "When · Now". |
| 9 | **Trip events with times.** Each step of a trip (requested, accepted, arrived, started, ended) is recorded with its time. | Used by the MVP timers, Live overview, and trip records. | The trip timeline in the admin Trips screen, and Analytics (average wait for a driver, requests accepted). | Admin Trips, trip detail: "Timeline: requested → accepted → arrived → started → ended". Driver Pickup & start: "I've arrived". Admin Analytics: "Avg wait for driver", "Requests accepted". |

The MVP does not build the later-phase screens, outside connections (Checkr, Stripe Identity, SMS), or rules for these foundations. It only stores its own data in them.

### Audit of later-phase and left-out features

| Later item | Where it is listed | Shown in the mockups | Decision | Reason |
|---|---|---|---|---|
| Automatic background check and driving record (Checkr) | Section 4, phase 2 | Driver Application status: "Background check · In progress". Admin Driver applications: "Background & driving record (Checkr) · In progress", "Check running". | Groundwork in the MVP | A check with its own status, so approval becomes several steps. Foundation 7. |
| Selfie and Stripe Identity ID check | Section 4, phase 2 | Driver Apply and Selfie camera: selfie. Driver Application status: "ID & selfie verified". Admin Driver applications: selfie, "ID & selfie match (Stripe Identity) · Passed", "ID mismatch". | Groundwork in the MVP | Another approval step with its own result, plus a selfie file. Foundations 6 and 7. |
| Video interview step | Moved into the MVP (phase one) as a Zoom link, Dec 23 | Driver Apply: step 3 "Video interview". Driver Application status: "Video interview". | In the MVP | Another approval step. Foundation 7. |
| "Background checked" and "Checked drivers" wording | Moved into the MVP (phase one), Dec 23 | Driver on the way: "Background checked". Website home: "Checked drivers". | In the MVP | Wording only. Shown for a driver once admin marks that driver's background check as passed. |
| Scooter photos | Section 4, phase 2 | Driver Apply: "Scooter · side", "Scooter · other side". | Groundwork in the MVP | More files on the application, covered by the files list (foundation 6). |
| Availability choices | Section 4, phase 2 | Driver Apply: Availability Weekdays, Weekends, Mornings, Evenings, Late nights. | Can wait | Choices stored on the application, empty until used. |
| "Ask for more info", reject with reason | Moved into the MVP (phase one), Dec 23 | Admin Driver applications: "Ask for more info", "Internal note". Driver Application status: request for a clearer photo, "Upload photo". | In the MVP | Adds a review state and requests between submitted and approved or rejected. Foundations 6 and 7. |
| SMS: text codes, approval texts, consent | Section 4, phase 2 | Sign up and Driver Apply: "Send code", "Text code", text message consent. | Can wait | Mobile numbers are stored in the MVP. Codes and consent can be added later. |
| Email codes | Section 4, phase 2 | Sign up and Driver Apply: email "Send code". | Can wait | Temporary codes that do not change existing records. |
| Apple Pay and Google Pay | Section 4, phase 2 | Sign up: "+ Add card or Apple Pay". | Groundwork in the MVP | Another type of payment method on the customer. Foundation 3. |
| Book for later, up to 48 hours ahead | Moved into the MVP (phase one), Dec 23 | Book: "Later · up to 48 hrs ahead". Confirm & pay: "When · Now". | In the MVP | The trip gets a future start time. Foundation 8. |
| Extra time during a trip, with driver approval | Moved into the MVP (phase one), Dec 23 | Customer On trip: "+ 30 min", "+ 1 hour", pending and approved states. Driver On trip: "Dana wants 1 more hour". Admin Trips: "Extra-time requests". | In the MVP | Several requests per trip, each approved or declined, changing the booked time. Foundation 5. |
| Four car photos at pickup, parking photo at the end | Moved into the MVP (phase one), Dec 23 | Driver Pickup & start: Front, Back, Left, Right. Admin Trips: "4 car photos + parking photo". | In the MVP | Several files per trip. Foundation 6. |
| Call and Text buttons | Not planned, Dec 23 | Driver on the way and Pickup: Call, Text. | Not planned | The customer and driver always communicate with in-app messages, and phone numbers are not shown. |
| In-app messages between customer and driver | Moved into the MVP (phase one), Dec 23 | Customer On trip: "Message driver". Driver On trip: "Message". | In the MVP | Messages are new records linked to a trip. Built in the MVP so the customer and driver can communicate without showing phone numbers. |
| Share trip with friends or family | Moved into the MVP (phase one), Dec 23 | Customer On trip: "Share trip with friends or family". Driver On trip: "Share location". Website home: "Live tracking · See your driver coming and share your trip with family." | In the MVP | Share links are new records linked to a trip. Built in the MVP. |
| Tips | Section 4, phase 2 | Trip complete: "Add a tip", "Tip (15%)". Driver Earnings: "Tips", "tip included". | Groundwork in the MVP | A second amount on the trip that is paid to the driver. Foundation 4. |
| Stars and driver rating | Moved into the MVP (phase one), Dec 23 | Trip complete: stars, comment, feedback for the Flegers team. Driver Home: "Rating". Driver on the way: "★ 4.9 · 212 trips". Admin Trips: "Rating & public comment", "Private feedback". | In the MVP | One rating per trip, stored as a new record; averages are calculated from it. Comments and private feedback stay phase two. Note: Driver New request shows "Dana L. · ★ 4.8" and Admin Customers shows "Drivers rate her", so drivers also rate customers. That is still one rating record per trip and side. |
| More than one car | Section 4, phase 2 | Account: "My cars", two cars, "+ Add car". Admin Customers: "Cars on file". | Groundwork in the MVP | One car per customer becomes several. Foundation 2. |
| Several payment methods | Section 4, phase 2 | Account: "Payment methods". Confirm & pay: "Change payment method". | Groundwork in the MVP | One card per customer becomes several. Foundation 3. |
| Trip history with receipts | Section 4, phase 2 | Account: "Recent trips" with the car and amount. Bottom menu: "Trips". Trip complete: breakdown with tip. | Groundwork in the MVP | A receipt lists each amount on the trip, and history shows the car. Foundations 2 and 4. |
| Admin Trips screen: refunds or adjustments | Section 4, phase 2 | Admin Trips: trip list, and detail with timeline, photos, rating, extra-time requests, "Refund / adjust charge". | Groundwork in the MVP | A refund or adjustment is another money record on the trip, and the detail shows the timeline. Foundations 4, 5, 6, and 9. |
| Admin Customers screen: notes, block | Moved into the MVP (phase one), Dec 23 | Admin Customers: "Internal notes", "Block customer". | In the MVP | Notes are new records, and a blocked customer is marked with a flag. |
| Admin Analytics | Section 4, phase 2 (moved from later, Dec 23) | Admin Analytics: trips, revenue, average wait for driver, requests accepted, average driver rating. | Can wait, uses foundation 9 | Reports on existing data, using the trip times in foundation 9. |
| Expiring driver document alerts | Section 4, phase 2 (moved from later, Dec 23) | Admin Driver applications: "Expires 08/2029". | Groundwork in the MVP | Needs an expiry date on each document. Foundation 6. |
| Booking on the website | Section 4, later; MVP shows a "Download the app" button in its place (Dec 23) | Website home: "Book a driver now" box with pickup, hours, When "Now". | Can wait | The same booking, made from the website. |
| Web application form on the recruiting page | Section 4, later | Website /drive: "Same application as the driver app." | Can wait | The same application, made from the website. The recruiting page itself is in the MVP. |
| In-app refunds or chargeback handling | Section 7 | Admin Trips: "Refund / adjust charge". Chargebacks are not shown. | Groundwork in the MVP | A refund or adjustment is another money record on the trip. Foundation 4. |
| Driver reapplying after rejection, suspending or removing a driver | Section 7 | Not shown in the mockups. | Can wait | Not part of the mockup concept. Separate application records or a driver status can be added later if Flegers asks for it. |
| Promo codes, discounts, surge or time-of-day pricing, different prices per trip length or per service area | Section 7 | Not shown in the mockups. | Can wait | Not part of the mockup concept. Foundations 1 and 4 leave room for them if asked. |
| Automatic retries or collection of failed charges; reports, exports, accounting, tax; admin email alerts and admin phone app | Section 7 | Not shown, except "Export to spreadsheet" on Admin Trips and "Export" on Analytics. | Can wait | More payment attempts, reports, or delivery, added later without changing existing records. |

## 5. Scope baseline

The MVP is the product defined in section 3:

- **Customer app.** iPhone and Android. Screens: Welcome, Book, Sign up, Confirm and pay, Driver on the way, On trip, Trip complete, Account.
- **Driver app.** A separate app for iPhone and Android. Screens: Apply, Application status, Home, New request, Pickup and start, On trip, Earnings.
- **Admin website.** Screens: Live overview, Driver applications, and Prices and settings (including service areas, trip lengths, and the operating values in section 6a).
- **Public site.** The home page (what Flegers is, the price, and links to the two apps) and the driver recruiting page (flegers.com/drive).
- **Backend and infrastructure.** AWS, as described in `PLAN.md`, with the data foundations for later phases in section 4a.
- **Delivery.** Staging and production, smoke test, and submission of both apps to Apple and Google.

**Mockups.** The Flegers App Blueprint mockups are the full product and the design reference. They are attached to this plan as part of the scope baseline for design only. A feature shown in the mockups is in the MVP only if section 3 says it is. Adding a later-phase feature to the MVP is a change order.

**Relation to `PLAN.md`.** The MVP in section 3 matches `PLAN.md`'s MVP, with small additions taken from the mockups: the back of the license, the agreements checkbox, "I've arrived", and a Help & support contact link. It also differs where `PLAN.md` fixes a business value: the Phoenix and Scottsdale service area and the 2, 3, 4, and 6 hour trip lengths become admin settings, along with the other values in section 6a. `PLAN.md`'s build description (platform, infrastructure, build order) still applies. Where `PLAN.md` differs from this plan on scope or ongoing fees, this plan controls.

## 6. Open business rules and the defaults included in the price

Each row is a rule that neither `PLAN.md` nor the mockups fully decide for the MVP. The "Default included" column is what the $80,000 covers. If Flegers chooses a different rule, the change is handled under section 10.

| # | Open question | Default included in the fixed price |
|---|---|---|
| 1 | Service area | Admin manages the service areas in Prices and settings: add, edit, turn on or off, and remove named areas drawn on the map. A pickup address outside every active area is refused. At launch, Phoenix and Scottsdale are loaded as the starting areas, and Flegers can change them at any time. |
| 2 | Cancel before a driver accepts | Free. The hold is released. |
| 3 | Cancel after a driver accepts | Free during the free-cancel window set in admin (starting value 2 minutes) after the driver accepts. After that and before the trip starts, the customer can cancel and is charged the booking fee only. |
| 4 | Customer does not show or does not enter the start code | The driver taps "I've arrived", then can mark "Customer not available" after the no-show wait set in admin (starting value 10 minutes). The trip is cancelled and the customer is charged the booking fee only. |
| 5 | Driver cancels after accepting | The trip is cancelled at no charge to the customer, and the request is offered again to other drivers. |
| 6 | No driver found | After the no-driver alert time set in admin (starting value 2 minutes) with no driver, admin sees the alert and can assign any approved driver who is online, as in `PLAN.md`. If no driver is found or assigned within the no-driver cancel time set in admin (starting value 10 minutes) of the request, the request is cancelled automatically, the hold is released, and the customer is told no driver was available. |
| 7 | Card declined when the hold is placed | The booking does not start. The customer is asked to use another card. |
| 8 | The final charge fails | The trip is still completed. The payment is marked failed and shown in the Stripe dashboard, where Flegers follows up. No automatic retries or in-app payment collection beyond this. |
| 9 | Refunds | Done by Flegers in the Stripe dashboard, as in `PLAN.md`. The app and admin have no refund screen. |
| 10 | Chargebacks | Handled by Flegers in the Stripe dashboard. |
| 11 | Trip ends early | Charged for the hours booked, because the charge is never for less than the hours booked (`PLAN.md`). |
| 12 | Booked time runs out | The trip ends automatically when the booked time runs out, as in `PLAN.md`. The customer is charged for the hours booked. The customer can ask for extra time, which extends the trip only if the driver approves (default 24). |
| 13 | Driver pay per hour | Driver pay = driver pay per hour × the hours booked. It does not depend on minutes actually used, matching the customer's minimum charge. |
| 14 | Driver approval | A person in admin reviews the basic info and the license photos and approves or rejects. No automated ID check or background check in the MVP. |
| 15 | Rejected driver applies again | Not in the MVP. A rejected application stays rejected. |
| 16 | Driver requirements | Minimum age set in admin (starting value 25). Other requirements shown on the mockup recruiting page (scooter, clean driving record, and so on) are checked by Flegers outside the app. |
| 17 | Prices, fees, and trip lengths | Admin sets one hourly rate, one booking fee, and one driver pay per hour, the same for every trip length. Admin also sets the trip lengths offered: add, edit, turn on or off, and remove any length in hours, with no fixed list and no fixed maximum. The starting lengths are 2, 3, 4, and 6 hours. |
| 18 | Contact between customer and driver | Phone numbers are stored for Flegers' use and are not shown to the other person. During a trip, the customer and driver send each other text messages inside the apps, from "Message driver" and "Message" on the On trip screens. A new message shows as an app alert. Messages are kept with the trip. The Call and Text buttons are not planned in any phase, because the customer and driver always communicate in the app (section 7). Flegers handles other contact questions through its support contact. |
| 19 | Look and branding | The mockups, as described under "Design" in section 3. The client provides the logo and brand colors. |
| 20 | Public page, privacy policy, and terms | The client provides the text for the public page, the privacy policy, the terms of service, and the driver agreements. The developer places them on the site and links them from the apps. The background-check wording from the mockups is used, and "Background checked" shows for a driver only after admin marks that driver's background check as passed. |
| 21 | Revision rounds | One round of written feedback per checkpoint, sent within the review window. |
| 22 | Languages and accessibility | English only. Standard platform text sizing. No separate accessibility audit. |
| 23 | Book for later | The customer picks Now or Later and, for Later, a start time up to the book-ahead limit set in admin (starting value 48 hours). A Later booking is offered to drivers when it is made, the same way as a Now booking, and a driver who accepts sees it in upcoming Later bookings. The card hold is placed when the booking is made. The no-driver alert and no-driver cancel times (default 6) count from when the booking is made. Cancel rules (defaults 2 and 3) are the same as for a Now booking. Reminders before a Later booking are not in the MVP. |
| 24 | Extra time during a trip | During a trip, the customer can request extra time from the choices set in admin (starting values +30 min and +1 hour). The driver approves or declines. If approved, the booked time grows by that amount, Stripe increases the hold by the hourly rate for the extra time, and the final charge and driver pay use the new booked time. If the extra hold fails, the extra time is not added and the customer is told. If the driver declines, or does not answer before the booked time runs out, the trip ends at the booked time. The customer can ask again after a request is answered. |
| 25 | Car and parking photos | Before the trip starts, the driver takes 4 photos of the customer's car (Front, Back, Left, Right), as in the mockup, and the trip cannot start until all 4 are taken. When the driver taps End trip, the driver takes 1 photo of where the car was parked before the trip ends. Photos are stored privately, like license photos. Admin can open a trip's photos from Live overview. The customer does not see the photos in the app in the MVP. Insurance coverage, whether a leased car may be driven by a Flegers driver, and who is responsible after an accident are decided by Flegers and written into the terms Flegers provides; the MVP does not decide them. |
| 26 | Share trip | The customer or the driver taps share and gets a link to send however they like, such as by text or another app. Anyone with the link can open a web page, without an account, that shows the live location of the trip and whether it is on the way or on the trip. The link stops working when the trip ends or is cancelled. The shared page does not show phone numbers. |
| 27 | Star ratings | After a trip, the customer rates the driver from 1 to 5 stars on Trip complete. The driver's average rating shows on Driver on the way, with the trip count, and on the driver's Home. The customer's average rating, as given by drivers, shows on the driver's New request. Where the mockups show drivers rating customers, the MVP stores a place for that rating, but the MVP has no screen where a driver rates a customer, because the mockups do not show one. A driver or customer with no ratings yet shows no stars. Comments and private feedback stay phase two. |
| 28 | Admin Customers screen | Admin can search customers and open a customer to see their details, cars on file, and recent trips. Internal notes are saved on the customer and only admin sees them. "Block customer" stops that customer from booking a new trip, and admin can unblock the customer from the same screen. A trip already booked or underway is not cancelled by blocking. The rating drivers gave the customer shows only once drivers can rate customers; until then it shows no stars. |
| 29 | Website booking box | The mockups show no customer web portal, only the home page and the recruiting page. In the MVP, the home page shows a "Download the app" button in place of the "Book a driver now" box. It opens the customer app listing in the App Store on iPhone and in Google Play on Android; on a computer it shows both. The "Log in" link on the home page also leads to the app download links. |

### 6a. Values admin controls

Each value below is a setting in admin's Prices and settings screen. The starting value is what is loaded at launch. Flegers can change any of them in admin at any time, without a developer and without a change order.

| Setting | Starting value | What it controls |
|---|---|---|
| Service areas | Phoenix and Scottsdale | Where a pickup can be booked (default 1). |
| Trip lengths | 2, 3, 4, and 6 hours | The lengths offered on Book (default 17). |
| Hourly rate, booking fee, driver pay per hour | Set by Flegers before launch | Prices shown and charged, and driver pay. |
| Free-cancel window | 2 minutes after a driver accepts | How long a cancel after acceptance is free (default 3). |
| No-show wait | 10 minutes after "I've arrived" | When the driver can mark "Customer not available" (default 4). |
| No-driver alert time | 2 minutes | When admin is alerted to assign a driver (default 6). |
| No-driver cancel time | 10 minutes | When a request with no driver is cancelled automatically (default 6). |
| Driver request countdown | 20 seconds | How long a driver has to accept a request. |
| Minimum driver age | 25 | The youngest driver who can apply (default 16). |
| Late cancel and no-show charge | The booking fee | What the customer pays for a late cancel or no-show (defaults 3 and 4). |
| Help & support contact | Provided by Flegers | The email or phone number behind Help & support. |
| Extra-time choices | +30 min and +1 hour | The extra time a customer can request during a trip (default 24). |
| Book-ahead limit | 48 hours | How far ahead a customer can book a Later start time (default 23). |
| Driver interview Zoom link | Provided by Flegers | The Zoom link the Flegers team sends to drivers for the video interview. It is not shown in the driver app. |

Values that are part of how the system works, not business choices, stay fixed: the 4-digit start code, how often the driver phone sends its location, and the infrastructure. The payout stays weekly.

The defaults are proposals. Flegers can change any of them before signing at no extra cost, as long as the change does not add work beyond the default. After signing, a different rule is a change order.

## 7. Left out of this MVP

The later-phase features in section 4 are left out of the MVP. Their data foundations in section 4a are included.

These are also left out. Each one is either undefined or would add work that is hard to estimate:

- Cancellation fees or no-show fees other than the defaults in section 6.
- Automatic retries, dunning, or in-app collection of failed charges.
- In-app refunds or chargeback handling.
- Driver reapplying after rejection, or suspending or removing an approved driver.
- Promo codes, discounts, surge or time-of-day pricing, and different prices per trip length or per service area.
- Reports, exports, accounting integration, and tax handling.
- Admin phone app and admin notifications by email.
- Languages other than English.
- Data migration from any existing system.
- Writing the privacy policy, terms, driver agreements, or public page text, and legal review of any of them.
- Marketing, app store listing copy and screenshots beyond what the stores require, and launch campaigns.
- The Call and Text buttons between customer and driver, masked or direct. The customer and driver always communicate with in-app messages, and phone numbers are not shown.
- Anything not named in section 3 or section 6.

Anything left out can be quoted later as a change order or as part of the ongoing partnership.

## 8. Done when

Carried over from `PLAN.md` and matched to the MVP in section 3:

The staging and production stacks exist in AWS. A customer on iPhone or Android can sign in with Gmail and book now or for later. A driver on iPhone or Android can sign in with Gmail, apply with basic info and license photos, be approved in admin, see the approval alert, add a bank account, and get the 20-second push. Both maps move over the live connection. The trip starts only after the code matches. Stripe charges the time used and pays the driver weekly. An address outside the active service areas set in admin cannot be booked. Admin can change the service areas, the trip lengths, and the other settings in section 6a. The one-page public site is live. The smoke test has passed on both kinds of phone. No SMS is sent, and no later-phase feature from section 4 is required.

In addition, the defaults in section 6 behave as written there, unless a change order replaced them.

## 9. Smoke test

Carried over from `PLAN.md`. Run on an iPhone and again on an Android phone, with admin open on a computer.

1. A driver signs in with Gmail, applies with basic info and license photos, and admin approves them. The driver app shows the approval alert.
2. A customer signs in with Gmail, books, and Stripe holds the card.
3. The driver phone wakes with the request, and the driver accepts.
4. The customer map and the admin map both show the driver moving.
5. The code starts the trip, and End finishes it.
6. The customer sees the charge, and the driver sees the pay.

If a step fails, fix it and run the six again.

The smoke test is run together with the client at Checkpoint 3, on staging, using test accounts and Stripe test mode.

## 10. Change control

1. Either side can ask for a change. The developer writes a change order: what changes, the price, and the effect on the timeline.
2. No change work starts until the client approves the change order in writing, by email or by signing.
3. A change order is billed as stated in it. Unless it says otherwise, it is paid half when approved and half when delivered.
4. Until a change order is approved, the work continues on the agreed spec.
5. A client decision that differs from a default in section 6 is a change if it adds work. If it does not add work, it is made at no extra cost.
6. Moving a later-phase feature from section 4 into the MVP is a change order, with its own price and effect on the timeline.
7. Small fixes that do not add work, such as wording on a screen, are not change orders.

## 11. Timeline

The build is 36 working days, as estimated in `PLAN.md` for this MVP. Weekends are not counted. These holidays are not counted: New Year's Day (Friday, January 1, 2027), Martin Luther King Jr. Day (Monday, January 18, 2027), and Presidents Day (Monday, February 15, 2027).

| Start | Checkpoint 1 (day 12) | Checkpoint 2 (day 27) | Handoff (day 36) | Store approval, about |
|---|---|---|---|---|
| Monday, January 4, 2027 | Wednesday, January 20 | Wednesday, February 10 | Wednesday, February 24 | March 3 to March 10 |
| Monday, January 11, 2027 | Wednesday, January 27 | Thursday, February 18 | Wednesday, March 3 | March 10 to March 17 |

- **Target:** handoff by Wednesday, March 3, 2027, which needs a start no later than Monday, January 11, 2027.
- **Store review** is Apple's and Google's wait after handoff, usually 1 to 2 weeks for a first submission. It is outside the developer's control. A store rejection is fixed and resubmitted at no extra cost if the rejection is about the agreed spec. A rejection caused by missing client items, such as the privacy policy or store account details, is handled once those items arrive, and the wait is not counted against the developer.
- **Store setup** (Apple Developer, Google Play, D-U-N-S, company verification) starts on day 1 and runs alongside the build. It depends on the client, see section 14.

**The clock pauses** when the build is waiting on the client. This includes waiting for a client input past its deadline (section 14), for feedback past the review window (section 13), for a change order decision, or for a late payment. Each paused business day moves handoff and every later date by one business day. The developer tells the client in writing when a pause starts and ends.

## 12. Price and payment

**Build the MVP: $80,000 fixed (proposed).** This covers the MVP in section 3, including the data foundations in section 4a and the defaults in section 6. It does not cover the later phases in section 4.

| Payment | Amount | Due |
|---|---|---|
| To start | $32,000 | On signing. The build starts when this is paid. |
| Checkpoint 2 | $32,000 | When the live trip is accepted on staging. |
| Handoff | $16,000 | When the smoke test has passed and both apps are submitted. |

- Invoices are due within 5 business days. Work pauses if a payment is more than 5 business days late.
- The final payment is due at handoff, not at store approval.
- **After handoff:** bug fixes, store review follow-up, and launch support are part of the ongoing partnership below, which starts at handoff. They are not included in the $80,000 build price.
- **Pass-through costs** stay on the client's accounts, at cost, as listed in `PLAN.md`: AWS, Apple Developer, Google Play, Expo, the domain, and Stripe fees. Later-phase services such as Checkr, Stripe Identity, or SMS are also on the client's accounts, at cost.

**After handoff (proposed).** Once the build is handed off, the product needs ongoing maintenance and improvement, starting with store review and launch. This is an ongoing product partnership at **$5,000 per week**.

It covers up to 30 hours per week of ongoing work: monitoring, bug fixes, iOS, Android, and store updates, and new features and improvements chosen by Flegers each week, including later-phase features from section 4. Unused hours do not carry over.

- It starts at handoff, including the first 30 days after handoff. It does not wait for store approval or for the first customer booking.
- It has a minimum term of 3 months (proposed). After that, either side can end it with 2 weeks' written notice.

## 13. Phases and acceptance

The build is split into three build phases. Each ends with a checkpoint that the client reviews. These build phases are not the later product phases in section 4.

| Build phase | Working days | What is shown | Payment |
|---|---|---|---|
| 1. Foundations and driver onboarding | 1 to 12 | Store setup started. Staging running. Gmail sign-in. Driver applies with license photos, admin approves or rejects, driver gets the result alert. MVP screens follow the mockup design, without later-phase elements. | (start payment already made) |
| 2. Booking and live trip | 13 to 27 | Customer books and the card is held. Driver gets the 20-second request and accepts. Both maps move live. The code starts the trip and End finishes it. | $32,000 |
| 3. Payments, website, handoff | 28 to 36 | Final charge, Earnings, weekly payout. Public site: home page and the driver recruiting page. Smoke test passed on iPhone and Android. Both apps submitted. | $16,000 |

**Acceptance rules**

- At each checkpoint the developer sends the client a link or build to review, with the phase checklist.
- The client has **5 business days** to accept in writing or to send one written list of problems. Each problem must say which part of the agreed spec is not met.
- If the client does not reply within 5 business days, the checkpoint is accepted.
- The developer fixes listed problems that are bugs against the agreed spec, and the client has 3 business days to check the fixes.
- Requests that are not bugs against the agreed spec, including later-phase features from the mockups, are change orders.
- The build keeps going during a review, unless the next work depends on a decision the client has not made.
- A checkpoint payment is due when that checkpoint is accepted.

## 14. What the client provides

The dates assume a Monday, January 11, 2027 start. For another start date, shift them by the same number of days.

| Item | Needed by |
|---|---|
| Signed scope baseline: this document, including the MVP definition, `PLAN.md`, and the mockups as the design reference | Before start |
| One person who can approve checkpoints and change orders | Before start |
| AWS account access, and the domain | Day 1 (Monday, January 11) |
| Apple Developer and Google Play accounts, with D-U-N-S and company verification started | Day 1 |
| Stripe account with Connect enabled | Working day 9 (Friday, January 22) |
| Logo and brand colors | Checkpoint 1 (Wednesday, January 27) |
| Hourly rate, booking fee, and driver pay per hour, plus any starting values in section 6a that Flegers wants different from the ones listed | Checkpoint 2 (Thursday, February 18) |
| Admin Gmail accounts | Checkpoint 2 |
| Test drivers and test phones for the smoke test, if the client wants to take part | Start of build phase 3 (Friday, February 19) |
| Public page text, privacy policy, terms of service, driver agreements text, and the Help & support contact | Working day 32 (Thursday, February 25) |
| Store listing details and reviewer test accounts | Handoff (Wednesday, March 3) |

If an item arrives late, the clock pauses as described in section 11, and a date that depends on it moves.

## 15. Ownership

Proposed: the client owns the code, the AWS, Apple, Google, Expo, and Stripe accounts, and the data, once the full build price is paid. All accounts are opened in the client's name from the start. Until full payment, the developer keeps ownership of the code.

## 16. Sign-off

By signing, both sides agree to this engagement plan, including the MVP definition in section 3, the later phases in section 4, and the data foundations in section 4a, to `PLAN.md` as the build description, to the mockups as the full product and design reference, and to the defaults in section 6.

| | Name | Signature | Date |
|---|---|---|---|
| Flegers | | | |
| Developer | | | |
