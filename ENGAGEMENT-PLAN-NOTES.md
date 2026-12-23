# Notes for Joel and reviewers (not for the client)

These notes explain the choices in `ENGAGEMENT-PLAN.md`. Nothing here is meant to be sent to Flegers.

## The goal

Joel's point: we need to price the work even though business requirements are missing in a lot of areas. The plan is therefore a plan for the engagement, not a new build plan. The technique is a defaults table (now section 6): every open business rule gets a written default that the $80,000 includes. Anything beyond a default, or a later client decision that differs from it and adds work, becomes a change order with its own price and timeline. That lets Joel quote a fixed price now without waiting for the client to decide every rule, and it is the main protection against another 6-month estimate turning into 1.5 years.

Now added: the mockups ("Flegers App Blueprint", four sections) are the full product, and defining the MVP from them is our job. Joel: "the mockups is a full plan, we should define the mvp, thats our job", and "for example background check is for phase 2".

## MVP decisions (new)

**Approach.** `PLAN.md` is Joel's earlier MVP cut, and it turned out to match the mockups well: it already left out SMS, Checkr, the selfie, the video interview, "Background checked", booking for later, extra time, tips, stars and comments, car and parking photos, Apple Pay and Google Pay, more than one car, masked calls, in-app messages, family tracking, charts, customer search, and website booking. So the MVP in the engagement plan is `PLAN.md`'s MVP, restated screen by screen against the mockups, so the client can see exactly which mockup elements are in and which are later.

**In the MVP, simpler than the mockup:**
- Welcome and website: no background-check claim (it goes with the phase 2 background check). Client provides wording; the plan suggests neutral wording.
- Book: Now only, 2/3/4/6 hours. No Later, no Full day.
- Sign up: Gmail (and Sign in with Apple on iPhone), not email or SMS codes. Apple/Google sign-up buttons in the mockup correspond to this.
- Card only, no Apple Pay.
- Driver on the way: name and code; no rating, trip count, "Background checked", or masked Call/Text.
- On trip: clock, End, 911. No extra time, share trip, or messages.
- Trip complete: charge only. Account: one car, one card, recent trips, help contact.
- Driver Apply: basic info plus license front and back. No selfie, scooter photos, codes, 4-step flow, or availability.
- Driver Application status: waiting/approved/rejected plus Stripe bank setup.
- Admin: Live overview, Driver applications (manual review), Prices.
- Website: one page with app links. No web booking, no /drive page.

**Small additions from the mockups that `PLAN.md` did not name** (kept in the MVP, judged small enough not to change the 36 days):
- License back photo (mockup asks for front and back; `PLAN.md` says "a driver's license photo").
- One agreements checkbox on Apply, linking to client-provided terms.
- "I've arrived" on Pickup. The defaults table already counts the no-show timer from arrival, so this button is needed anyway.
- Help & support in Account as a link to a contact the client provides.
- Driver "Customer not available" button for the no-show default.

**Later phases** are listed in section 4 with a proposed phase and a reason. Background check (Checkr), selfie/Stripe Identity, video interview, and the "Background checked" wording are phase 2, per Joel. SMS is phase 2 as in `PLAN.md`. Most other deferred features are also proposed as phase 2, meaning candidates for the weekly partnership right after launch. Analytics, web booking, the /drive page, and expiring-document alerts are marked "Later" because they are less needed early or are bigger separate builds. The phase labels are proposals for Joel to adjust.

**Judgment calls Joel should check:**
1. **Full day** is deferred because the mockups don't define its length or price. If Flegers sees it as just another fixed length with the same hourly rate, it is small and could be pulled into the MVP.
2. **Scooter photos** (two) are deferred with the other driver-approval extras. If Flegers needs proof of a scooter before approving drivers, they are a small upload addition.
3. **Masked Call/Text** are deferred. The MVP stores phone numbers but has no call buttons. If Flegers wants the customer and driver to be able to reach each other at launch, a plain tap-to-call using real numbers is cheap, but it exposes phone numbers. Default 18 says Flegers handles contact through support.
4. **Car and parking photos** are deferred, as in `PLAN.md`. They matter for damage disputes, so Flegers may push to have them at launch.
5. **License front and back** in the MVP: a tiny addition; say if you'd rather keep `PLAN.md`'s single photo.
6. **Admin Trips screen**: deferred. Stripe's dashboard and the database can answer trip questions at launch, but Flegers may want at least a simple trip list.
7. **Phase labels** for later features (phase 2 vs Later) are proposals.

**Price and timeline.** The MVP defined here is not materially bigger than `PLAN.md`'s MVP, so the $80,000 fixed price, the 32/32/16 split, and the 36 working days are unchanged. The small additions above are offset by nothing being pulled in from the later phases. If Flegers insists on mockup features at launch, section 10 item 6 makes that a change order.

**Mockups and precedence.** The earlier draft said no mockups were attached; that is replaced. The mockups are attached as the design reference only, and a mockup feature is in the MVP only if section 3 lists it. The plan now says it controls where `PLAN.md` differs (for example `PLAN.md`'s "the mockups are the screen list", the included first 30 days, and the monthly care fee). `PLAN.md` itself is unchanged.

## Pricing

- **$80,000 fixed kept.** It matches both `PLAN.md` and what Joel said on the call, and `PLAN.md` puts it at the low end of a US agency quote for this kind of marketplace ($80,000 to $150,000). Raising it now would undercut Joel's own pitch; lowering it would pay for risk the defaults table already controls.
- **32 / 32 / 16 kept**, but tied to written acceptance checkpoints with a 5-business-day review window and deemed acceptance. That keeps cash coming in during the build and makes each stage formally closed.
- **Final payment at submission, not approval.** Store review is outside Joel's control, so it should not hold up the last $16,000.

## Ongoing fee

- The ongoing fee is **$5,000/week**, as Joel said on the call. Joel confirmed the monthly care figure in `PLAN.md` is not relevant, so it was removed from the client-facing plan.
- The partnership is capped at **30 hours per week** so "someone on top of it" has a defined size and cannot turn into unlimited demand. It includes new features. The plan now says later-phase features from the mockups can be built in those hours.
- **Minimum term of 3 months and 2 weeks' notice** are proposals. They give the weekly arrangement some stability without locking the client in for a long time.

## Start of the weekly fee

Joel said the first 30 days are also charged at $5,000/week and he can't go without it. So the $5,000/week partnership now starts at handoff (smoke test passed and both apps submitted), not 30 days later and not at the first real booking. The earlier "first 30 days included in the build price" line is removed, and bug fixes, store review follow-up, and launch support after handoff are covered by the weekly fee. This also removes the earlier worry about an unpaid gap between handoff and the first real user, and bugs can't be used to delay the weekly fee.

## Timeline

- 36 working days plus 1 to 2 weeks of store review, as in `PLAN.md`. Holidays excluded: Jan 1, MLK Day Jan 18, Presidents Day Feb 15, 2027.
- Start Mon Jan 4: handoff Wed Feb 24, approval about Mar 3 to 10.
- Start Mon Jan 11: handoff Wed Mar 3, approval about Mar 10 to 17.
- So mid-March handoff needs a start by Jan 11. Store approval by mid-March is realistic from a Jan 4 start and tight from Jan 11.
- The client's "about a month" is about half of the 36-working-day estimate. The draft does not argue with that directly; it shows the dated plan and defines completion as handoff, so store review is visibly separate.
- The clock pauses for late client inputs, late feedback, pending change orders, and late payments. This is the protection against client-side delay stretching the project.

## Left-outs

The later-phase features from the mockups (section 4) are left out of the MVP. The separate left-out list (section 7) keeps the earlier additions: cancellation or no-show fees beyond the defaults, failed-charge recovery, in-app refunds and chargebacks, driver reapplication and suspension, promos and variable pricing, reports and tax, admin app or email alerts, other languages, data migration, legal and policy writing, marketing, and a catch-all for anything not named. "More than the three admin screens" was removed from that list because section 4 now covers the other admin screens.

## Defaults worth a second look

- **Service area:** city limits of Phoenix and Scottsdale from public boundary maps. Easy to verify and explain.
- **Late cancel and no-show:** charge the booking fee only. Simple, and avoids inventing a penalty amount.
- **No driver in 10 minutes:** auto-cancel and release the hold, so a request cannot hang forever.
- **Driver pay = hourly driver pay × hours booked.** Matches the customer's minimum charge and is easy to compute. If Flegers intends driver pay by actual minutes, that is a change to check early.
- **Rejected drivers cannot reapply.** Keeps admin simple.
- **Driver approval by a person** and **driver requirements checked outside the app** are new defaults that match background checks being phase 2.
- **Contact between customer and driver:** no call buttons in the MVP (see judgment call 3).
- **Ownership after full payment** is a proposal; Joel may want different terms.

## Admin control instead of hardcoded values (new)

Joel (Dec 23): "the point is not to hardcode cities, not hour cap, we need to have this control in admin", and "whenever you notice a hardcode consider it a part of the engagement plan".

The engagement plan now says no business value is fixed in code. New section 6a lists every such value as an admin setting with a starting value. Found and moved to admin:
- Service area (was Phoenix and Scottsdale city limits, `PLAN.md` geofence). Admin draws and manages areas on the map.
- Trip lengths (was fixed 2/3/4/6). Admin adds, edits, turns off, or removes any length, with no fixed maximum. This also covers "Full day" as just another length, so that row in section 4 now says it is not a separate feature.
- Free-cancel window (2 min), no-show wait (10 min), no-driver alert (2 min), no-driver auto-cancel (10 min), driver request countdown (20 s), minimum driver age (25), late cancel/no-show charge (booking fee), Help & support contact.
- Prices were already admin settings.

Left fixed on purpose, as system mechanics rather than business choices: 4-digit code, location update frequency, weekly payout, infrastructure.

Judgment calls:
1. Service areas are drawn on a map (polygons), which is more flexible than picking cities but a bit more admin work to build.
2. Late cancel/no-show charge is an admin amount that starts as the booking fee. Different fee rules (for example a percentage) are still left out.
3. Price and timeline: admin settings add some work (settings storage, admin screen, apps reading settings). I kept $80,000 and 36 working days. Say if you want to revisit either.
4. `PLAN.md` still says the Phoenix/Scottsdale geofence and fixed hours. The engagement plan now says it controls where it differs.

## Not changed

`PLAN.md` is untouched. Nothing was committed or pushed.

## Data foundations for later phases (new, section 4a)

Joel on the call: "whenever you decide to do something for phase two, analyze it. If it changes the data structure, then we should incorporate it now." Agreed filter: UI-only changes, or fields that can sit empty, can wait; changes to how records relate get groundwork in the MVP. Later on the call: "It has to match what the mockups say... it should match the mockup concept." So every audit row and every foundation is tied to a mockup screen and element, and section 4a cites them. Nothing was committed or pushed; PLAN.md unchanged.

**Result.** New client-facing section 4a after section 4: the rule, a table of 9 foundations (with MVP use, what it makes room for, and the mockup screen), and an audit table of every section 4 item and the plausible future features in section 7. Cross-references added in sections 2 (definitions, scope baseline), 3 (backend), 5, 7, 12, and 16. Numbering unchanged.

**Foundations in the MVP, and the screen behind each:**
1. Settings, service areas, trip lengths as records: already in the MVP from section 6a. Admin menu "Settings & prices"; Book shows lengths as separate choices.
2. Cars as a list per customer with a default; trip records the car. Account "My cars", "+ Add car", two cars, "Default"; Confirm & pay "Car ... Change"; Account recent trips name the car; admin Customers "Cars on file".
3. Payment methods as a list with type. Account "Payment methods"; Confirm & pay "Change payment method"; Sign up "+ Add card or Apple Pay".
4. Money records as a list per trip (hold, charge, tip, refund, adjustment). Trip complete "Tip (15%)" line; Confirm & pay "Tip is added after the trip"; Earnings "Tips", "tip included"; admin Trips "Refund / adjust charge".
5. Extra-time requests per trip with pending/approved/declined; booked time = original + approved. Customer On trip "+30 min / +1 hour", pending, approved; driver On trip "Dana wants 1 more hour"; admin Trips "Extra-time requests".
6. Files as a list with type and optional expiry. Apply (selfie, license front/back, two scooter photos); admin Driver applications (three photos, "Expires 08/2029"); Application status "Upload photo"; Pickup "Photos of the car" x4; admin Trips "4 car photos + parking photo".
7. Driver approval steps plus review-action history. Application status step list; admin Driver applications tabs New/In review/Approved/Rejected, badges, Stripe Identity and Checkr results, internal note, Ask for more info; Apply "4 steps".
8. Trip scheduled start time, empty for now. Book "Later · up to 48 hrs ahead"; Confirm & pay "When · Now".
9. Trip events with times. Admin Trips "Timeline: requested → accepted → arrived → started → ended"; Pickup "I've arrived"; Analytics "Avg wait for driver", "Requests accepted".

**Can wait:** background-check wording, availability choices, SMS, email codes, masked calls/messages, share trip, ratings/comments/feedback, admin Customers notes/block, Analytics (uses foundation 9), website booking, /drive page, and the section 7 items not shown in the mockups (driver reapplication/suspension, promos and variable pricing, retries, reports/tax, admin alerts).

**Changes from my first draft after the mockup instruction:**
- Dropped a foundation for driver reapplication and suspension. Neither is shown in the mockups; they come only from section 7. Now "can wait, not part of the mockup concept".
- Dropped a "booking channel" field for website booking. The mockups don't show anything that needs it. Website booking is now "can wait".
- Dropped "one active trip as an app rule" wording; not a mockup point.
- Added extra-time requests as its own foundation, because the mockups show several requests per trip with approval states.
- Strictly, a scheduled start time is a field that can sit empty, which the filter lets wait. I kept it as a small foundation because scheduled bookings were named as an example of groundwork and the cost is one field. Easy to drop if you prefer the strict reading.

**Judgment calls for Joel:**
1. **Ratings.** By the strict filter, ratings can wait (new record later). But the mockups show ratings in both directions: customers rate drivers (Trip complete, driver Home), and drivers rate customers (New request "Dana L. · ★ 4.8", admin Customers "Drivers rate her"). Section 4 only mentions customer ratings. Worth confirming with the client that driver-to-customer ratings are part of the concept. I did not add a foundation.
2. **Charge wording.** The mockups say the customer pays only for the time used: Welcome "Pay only for the time you use", Confirm & pay "charge only for the time you actually use", website "Pay only for the time you use", and Trip complete shows "Driver · 1 hr 48 min". PLAN.md and default 11 say the charge is never less than the hours booked. The mockup concept differs; I did not change the default. Your call.
3. **Customer "Trips" tab.** The customer bottom menu shows Book, Trips, Account, which matches phase 2 trip history. No data impact beyond foundations 2 and 4.
4. **Admin "Drivers" menu item.** Still in the admin menu with no screen; not audited as a feature.

**Price and timeline.** Kept $80,000 and 36 working days. The foundations are mostly schema choices made when the database is first built (separate tables instead of columns, a steps table, a files table), plus storing trip event times, which the MVP timers largely need anyway. Together they are small, maybe 1 to 2 working days, and the admin settings work was already absorbed.

## Not changed (data foundations update)

PLAN.md is untouched. Nothing was committed or pushed.


## Driver recruiting page restored (Dec 23, 1:02 PM)

Joel said on the call: "Okay, then we need it." and "We need it. I didn't say delete it. I said we need it." The flegers.com/drive page is back as later than phase two in the engagement plan and the phase description. Open: whether "we need it" means it should move into phase one.


## Driver recruiting page moved into phase one (Dec 23, 1:30 PM)

Joel said on the call: "We need this, we need it, then, leave it at stage, stage one." The flegers.com/drive recruiting page is now in the MVP (phase one) in the engagement plan, the phase description, and the gray mockups. Assumption, stated to Joel: the web application form on that page stays later, and the page's apply buttons open the driver app. Phase-two items on the page (background check, selfie, scooter, checks, video interview, tips line) are gray. Price and timeline unchanged.


## Ask for more info and reject with a reason moved into phase one (Dec 23, 1:33 PM)

Joel said on the call: "I would take that, bake that into phase one." Both are now in the MVP in the engagement plan, the phase description, and the gray mockups. The driver is told by app alert, since SMS is phase two. Price and timeline unchanged.


## Video interview moved into phase one as a Zoom link (Dec 23, 1:37 PM)

Joel said: "I would incorporate a Zoom link instead of in-app video interview." Then: "That will be the for phase one." The video interview step is now in the MVP: the driver's Application status shows a Zoom link set in admin (new setting in 6a). Assumption: one Zoom link for all applicants, set by admin, shown in the app (not texted, since SMS is phase two). Asked Joel whether the app shows the link or the team sends it; not answered yet. Price and timeline unchanged.


## Manual background check status and background-checked wording moved into phase one (Dec 23, 1:40 PM)

Joel said: "we need to have some kind of a check passed. Somehow the admin should be able to change that status or something. And it feels like as if there was a background automated check." I proposed a background check step in phase one that admin sets by hand (not started, passed, failed), using foundation 7, with Checkr filling the same step in phase two; and showing the background-checked wording once admin marks the driver passed. Joel: "Okay, perfect." Took that as yes to both. Also un-grayed "Pass a background check" and "We run your checks" on the recruiting page, since the manual check exists in phase one. Price and timeline unchanged.


## Zoom link kept in admin, not shown in the driver app (Dec 23, 1:43 PM)

Joel said on the call: "Soon should be the admin itself. It doesn't have to display on the, um, app." ("Soon" read as "Zoom".) The Zoom link stays an admin setting; the team sends it to the driver. The driver app shows the Video interview step without the link.


## Book for later moved into phase one (Dec 23, 1:48 PM)

Asked whether "Book for later, up to 48 hours ahead" stays in phase two. Joel said: "We must have it because book now, what does it mean now? Now also means in a hour. It's always some kind of a schedule. It's a smaller window, a bigger window. It's all the same." Moved Later bookings into phase one: Book offers Now or Later, Confirm & pay shows the chosen time, driver Home shows upcoming Later bookings the driver accepted, and admin Live overview lists upcoming Later bookings. New default 23 describes how Later bookings are offered, held, and cancelled. The 48-hour limit is a new admin setting, "Book-ahead limit" (starting value 48 hours). Price and timeline unchanged.


## Extra time moved into phase one (Dec 23, 1:50 PM)

Asked whether extra time during a trip stays in phase two. Joel said: "Yeah, so it doesn't make sense to keep different phases." Then: "Next." Moved extra time into phase one: customer On trip "Need more time?" (+30 min / +1 hr), driver On trip approve or decline. New default 24 covers approval, the extra hold, charge, and driver pay. The extra-time choices are a new admin setting (starting values +30 min and +1 hour). The Admin Trips screen, which lists extra-time requests, stays phase two. Price and timeline unchanged.


## Car and parking photos moved into phase one (Dec 23, 1:51 PM)

Joel said: "Car photos, I think is very important. Um, I think we didn't deal with insurance here because every, every, uh, driver that, for example, someone who has a leased car and they wanna, um, are they allowed to use a driver? Whose fault is it if they do accident?" Took "very important" as moving the 4 car photos at pickup and the parking photo at the end into phase one. Admin can open a trip's photos from Live overview, since the Admin Trips screen stays phase two. New default 25. Insurance coverage, leased cars, and fault after an accident are left to Flegers and its terms; noted as an open client question. Price and timeline unchanged.


## In-app messages moved into phase one (Dec 23, 1:55 PM)

On masked calls and texts, Joel asked where "masked" came from. It is in PLAN.md ("Masked calls, in-app messages, and a family tracking link"); the mockups only show Call, Text, and Message buttons. Joel said: "For now, direct number, doesn't matter. So there is nothing to build here." Asked for clarification. Joel then said: "We need to communicate. So I would say in a, in, in-app message is very important. So we hide the phone number." Moved in-app messages between customer and driver into phase one. Phone numbers stay hidden. The Call and Text buttons stay phase two. Default 18 updated. Price and timeline unchanged.


## Call and Text buttons dropped (Dec 23, 1:57 PM)

Joel said: "No, we don't need phone numbers displayed. We don't have to text. We always are going to communicate on the in-app." Asked whether to drop the Call and Text buttons completely. Joel: "Yes, because we don't communicate directly with the customer." The Call and Text buttons are removed from phase two and listed as not planned (section 7). In-app messages stay in phase one. Price and timeline unchanged.


## Trip sharing moved into phase one (Dec 23, 1:58 PM)

Asked whether sharing the trip with friends or family stays in phase two. After an unclear "Live class" and an unclear "Yes", Joel said: "Keep it, keep it to phase one. Put it in phase one." Moved "Share trip with friends or family" and driver "Share location" into phase one, and un-grayed the website "share your trip with family" wording. New default 26: a link that shows the live trip without an account and stops working when the trip ends. "Report to Flegers" stays phase two. Price and timeline unchanged.


## Star ratings moved into phase one (Dec 23, 2:00 PM)

On tips, star ratings, comments, and private feedback, Joel said: "Ratings is very important." Took that as moving star ratings into phase one: customer rates the driver 1 to 5 stars on Trip complete, the driver's rating shows on Driver on the way and driver Home, and the customer's rating shows on the driver's New request. Tips, comments, and private feedback stay phase two unless Joel says otherwise. New default 27. Price and timeline unchanged.


## Tips moved into phase one (Dec 23, 2:01 PM)

After ratings moved into phase one, Joel said: "Tips also." Then, about comments and private feedback: "No, that can wait." Then: "Next." Moved tips into phase one: Add a tip on Trip complete, the tip note on Confirm & pay, tips on driver Earnings, and the tips wording on the website home and recruiting pages. Comments and private feedback stay phase two. New default 28, and tip choices are a new admin setting (starting values 10%, 15%, 20%). Price and timeline unchanged.

## Tips kept in phase two (Dec 23, 2:02 PM)

After the tips move above, Joel said: "No, let, let, okay, tips is phase two. Fine." Then "Yeah." Reverted the tips move. Tips, comments, and private feedback are phase two again; star ratings stay in phase one. Default 28 and the tip choices setting were removed. The engagement plan, phase list, and gray mockups are back to the state before the tips move.

## Account extras stay in phase two (Dec 23, 2:03 PM)

Asked whether more than one car, several payment methods, and trip history with receipts stay in phase two. Joel said: "Yes, put it to phase two." No change: these were already phase two. Tips also remain phase two.

## Multiple-car and payment screens, and admin Trips screen, stay in phase two (Dec 23, 2:05 PM)

At 2:04 PM Joel said the data should handle multiple from the beginning rather than one first and multiple later. Asked whether he meant the screens for adding more than one car and several payment methods, and whether the admin Trips screen stays in phase two. At 2:05 PM he said: "Um, okay. Yes, they stay in phase two." No change. The data for multiple cars and payment methods is already groundwork in phase one (foundations 2 and 3); the screens stay phase two. Admin Trips screen stays phase two.

## Admin Customers screen stays in phase two (Dec 23, 2:05 PM)

Asked whether the admin Customers screen (search, notes, block) stays in phase two. Joel said: "Perfect." No change; it stays phase two.

## Admin Analytics moved to phase two (Dec 23, 2:05 PM)

At 2:05 PM, after admin Analytics was presented as later than phase two, Joel said "Phase one. Phase one." Asked whether he meant Analytics or the admin Customers screen. He answered: "No, analytics go to phase two." Moved admin Analytics from later than phase two to phase two. It is still not in the MVP, so price and timeline are unchanged. Whether "Phase one" referred to the admin Customers screen is not settled.

## Admin Customers screen moved into phase one (Dec 23, 2:07 PM)

Asked whether the earlier "Phase one. Phase one." meant the admin Customers screen should move into phase one. Joel said: "Yes." Moved the admin Customers screen (list, search, customer detail, internal notes, block customer) into phase one. New default 28 covers notes, blocking, and the rating drivers gave the customer. Price and timeline unchanged.

## Walk stopped (Dec 23, 2:07 PM)

After the admin Customers screen moved into phase one, the next item presented was alerts for expiring driver documents (later than phase two). Joel said: "That's it." Not treated as a decision on that item. Still not reviewed on the call: expiring driver document alerts, booking on the website, and the web application form on the recruiting page, all marked later than phase two.

## Expiring driver document alerts moved to phase two (Dec 23, 2:08 PM)

Joel asked to go through the three items marked later than phase two. Asked about alerts for expiring driver documents. He said: "Uh, phase two." Moved them from later than phase two to phase two. Still outside the MVP; the expiry date on each document stays stored in phase one. Price and timeline unchanged.

## Website booking box replaced by a download button (Dec 23, 2:10 to 2:12 PM)

Asked about booking on the website. Joel asked: "Do we have a full-fledged web portal for the customer?" Answered that the mockups show only the home page and the recruiting page, with a "Log in" link and the "Book a driver now" box, and no screens after that on the web. Joel said: "So then, then we need to direct them to the app." Asked whether to leave the box out or put a download button in its place in phase one. He said: "Download the app." The MVP home page now shows a "Download the app" button where the booking box is. New default 29. Web booking itself stays listed as later than phase two. The gray mockup still shows the booking box grayed as later, because the download button is not in the mockup design. Price and timeline unchanged.

## Web application form parked for a meeting (Dec 23, 2:16 PM)

Joel was unsure what a web application form means without a web portal: "It need, it need to make sense. A web forum without a portal, what is it doing? So I think we should discuss this on a meeting." No change. The web application form stays marked later than phase two, and in phase one the recruiting page buttons open the driver app. Open question for the meeting with Flegers: whether drivers should ever apply on the website.
