# Flegers MVP build plan

This is the full first-version plan. The mockups are the screen list. Infrastructure, app alerts, and the apps are all in this plan. Dates come after the work. The build estimate is **36 working days**.

Flegers sends a driver to the customer’s own car, in Phoenix and Scottsdale, for a trip that starts now. The customer books 2, 3, 4, or 6 hours. People sign in with Gmail. Alerts are inside the apps. SMS is phase 2. Checkr is not used. A driver applies with basic info and a driver’s license photo. A person in admin approves or rejects that application.

## What gets built

- **Customer app.** React Native with Expo. One app for iPhone and Android. Screens: Welcome, Book, Sign up, Confirm and pay, Driver on the way, On trip, Trip complete, Account.
- **Driver app.** React Native with Expo. A separate app for iPhone and Android. Screens: Apply, Application status, Home, New request, Pickup and start, On trip, Earnings. The license photo is taken on Apply. There is no separate selfie screen in this version.
- **Admin.** A website, not a phone app. Next.js. Screens: Driver applications, Live overview, and Prices.
- **Public site.** One page: what Flegers is, the price, and links to the two apps. Booking stays in the customer app. Driver apply stays in the driver app.
- **Backend and infrastructure.** AWS in us-west-2, declared and deployed with SST. The two apps and the two websites all talk to this one backend.

## Platform

- **Phones:** React Native with Expo. Shared code for maps, camera, location, Gmail sign-in, and push. Two store listings, customer and driver. Builds go through Expo EAS, because Gmail sign-in needs a real app build.
- **Admin and the public page:** Next.js, deployed with SST `Nextjs` onto AWS.
- **Cloud:** AWS, region us-west-2, closest AWS region to Phoenix. One SST app. Stages: `dev`, `staging`, `production`.
- **Language:** TypeScript across the apps, the websites, the API, and the SST config.
- **Repo:** one repo. `apps/customer`, `apps/driver`, `apps/web`, `packages/api`, `sst.config.ts`.

## Infrastructure, all of it

Everything below is created by SST. Production keeps data if a stack is removed. Staging can be rebuilt.

### Network and stages

- VPC with two availability zones, public and private subnets.
- Aurora and the Lambdas that talk to it sit in private subnets.
- NAT so those Lambdas can reach Stripe, Google, and Apple or Google push. Staging uses the cheaper EC2 NAT. Production uses managed NAT.
- Bastion with Session Manager, so a person can reach the database without opening it to the internet.
- `dev` is local SST plus a local Postgres when useful. `staging` is the dress rehearsal. `production` is the live system.
- Domains: `flegers.com` for the public page, `admin.flegers.com` for admin, `api.flegers.com` for the HTTP API, `live.flegers.com` for WebSockets, `auth.flegers.com` for Cognito sign-in. Certificates from ACM. DNS on Route 53.

### Compute and API

- HTTP API: SST `ApiGatewayV2` in front of Lambda. Customer app, driver app, and admin call the same JSON API.
- Cognito JWT authorizer on every private route. Public routes are only health, the public price, and the Stripe webhook.
- Stripe webhook is its own route. The signature is checked before any trip or payment row changes.
- WAF on the public web router: rate limit per IP, core rule set, known bad inputs, SQL injection.
- One Lambda family for the API, one for WebSockets, one for jobs. IAM is least privilege per function.

### Database

- Aurora PostgreSQL Serverless v2 in the VPC, with RDS Proxy so Lambda does not exhaust connections.
- Production minimum stays above pause, so the first request of the day does not wait 15 seconds.
- PostGIS for “nearest online approved driver.”
- Automated backups. Production deletion protection.
- Tables: users, cars, driver applications, trips, offers, latest driver location, payments, payouts, device push tokens, and one prices row.
- Schema changes go through migrations. The API is the only writer.

### Photos and files

- Private S3 bucket. Public access blocked. Encryption on.
- Driver license photo only in this version.
- The phone uploads with a short-lived signed URL. Admin views with a short-lived signed URL. No photo has a public link.

### Sign-in and roles

- Cognito user pool. Google is the identity provider. The person taps Continue with Gmail.
- Three app clients: customer app, driver app, admin website.
- Groups: `customer`, `driver`, `admin`.
- After Gmail sign-in succeeds, the API creates or loads the profile in Aurora. The Gmail address is the account email.
- iPhone also offers Sign in with Apple. Apple requires an equivalent private login when an app offers Google sign-in. Android and the websites use Gmail.
- Admin accounts are Gmail accounts placed in the admin group. There is no public admin sign-up.
- A driver cannot go online until admin has approved them and Stripe can pay their bank.
- Customers and drivers are different accounts even if the same Gmail is tried on both apps.

### Alerts and live updates

MVP messaging is app alerts only. No text messages.

- **Push.** Each phone stores its device token in Aurora. The backend sends through Amazon SNS platform apps: Apple Push for iPhone, Firebase Cloud Messaging for Android.
- **Driver alerts.** New request, request expired, application approved, application rejected. The 20-second request is a high-priority push that wakes the driver phone and plays a sound. If the app is already open, the same alert appears on screen.
- **Customer alerts.** Driver accepted, driver is close, trip started, trip ended, receipt ready. If the app is open, the screen updates live. If the app is in the background, a push arrives.
- **Admin alerts.** Live overview updates on the open website: new application, request waiting, 2 minutes with no driver. No admin phone app in this version.
- **Live screens.** API Gateway WebSocket. The phone or admin opens a socket with the Cognito token. Connection ids live in DynamoDB with a TTL. The server pushes: new offer, offer expired, driver location, trip started, trip ended, and the admin “needs a driver” alert.
- **Internal jobs.** EventBridge Scheduler writes to SQS. A worker Lambda does the work. Failed jobs go to a dead-letter queue. Jobs: expire a 20-second offer, raise the 2-minute no-driver alert, end a trip when booked time runs out, run the weekly payout.
- **Payments messages.** Stripe webhooks tell the API that a hold, charge, refund, or payout succeeded or failed. The phone never decides the charged amount.
- **Phase 2, not now.** SMS login codes, approval texts, 10DLC, and text consent.

### Maps and live location

- Amazon Location, created in SST with the AWS provider: place search for the pickup address, map tiles, route calculator for minutes away, tracker for the driver position, geofence for Phoenix and Scottsdale.
- An address outside that geofence is refused.
- While online, the driver app writes location every few seconds to the tracker and to Aurora. The WebSocket then moves the dot on the customer map and the admin map.
- Navigate on the driver phone opens Apple Maps or Google Maps. Amazon Location does not turn-by-turn the scooter ride.

### Payments

- Stripe. Card on file. PaymentIntent with manual capture: hold the estimate at Request driver, capture actual minutes plus the booking fee at the end, void the hold on a free cancel inside 2 minutes.
- The charge is never for less than the hours booked.
- Stripe Connect Express is the driver’s bank-account setup. Once a week, Stripe sends each approved driver’s share.
- Stripe keys and the webhook secret live in SST secrets, not in the apps.

### Security, logs, and alarms

- Secrets: Stripe, Google sign-in, Apple sign-in, Expo, Apple push key, Firebase key, database. SST secrets, encrypted.
- License photos, phone numbers, and Gmail addresses stay off public URLs and out of client logs.
- CloudWatch logs on every Lambda. Alarms for API 5xx, dead-letter queue depth, payout failure, Stripe webhook failure, and push send failure.
- Production removal policy is retain for Aurora, S3, and Cognito.

```mermaid
flowchart TB
  customerApp[Customer Expo app]
  driverApp[Driver Expo app]
  web[Next.js admin and site]
  httpApi[HTTP API]
  liveApi[WebSocket API]
  jobs[Scheduler and SQS]
  lambda[Lambda]
  db[(Aurora Postgres)]
  sockets[(DynamoDB connections)]
  photos[Private S3]
  push[SNS push]
  maps[Amazon Location]
  stripe[Stripe]
  google[Gmail sign-in]
  customerApp --> httpApi
  driverApp --> httpApi
  web --> httpApi
  customerApp --> liveApi
  driverApp --> liveApi
  web --> liveApi
  customerApp --> google
  driverApp --> google
  web --> google
  httpApi --> lambda
  liveApi --> lambda
  jobs --> lambda
  lambda --> db
  lambda --> sockets
  lambda --> photos
  lambda --> push
  lambda --> maps
  lambda --> stripe
```

## Accounts that must exist before production

- AWS account, SST, and the domain.
- Apple Developer and Google Play, plus Expo for the two store apps.
- Google Cloud OAuth clients for Gmail sign-in on the customer app, the driver app, and the websites.
- Apple sign-in for the two iPhone apps.
- Stripe, with Connect turned on for driver payouts.
- Apple push key and Firebase project for the two apps.
- Amazon Location enabled in us-west-2.

## When approval happens

There are two different approvals.

- **Store setup starts on day 1.** Open the Apple Developer and Google Play accounts, create the four app records, set signing, and turn on TestFlight and Play internal testing. A company account needs a D-U-N-S number, which can take up to 5 business days. Apple organization enrollment can then take days to a few weeks. Google Play verification is usually a few hours to several days. This wait sits at the start and overlaps the build.
- **Store review happens after the apps are built.** Apple and Google review a finished build. That submission comes after the smoke test, at the end of the 36 working days. For a first submission, plan **1 to 2 weeks**. Apple first review is often 2 to 7 days, and Google Play first review is often 1 to 7 days. A rejection starts that wait again. A new personal Google Play account also needs 12 testers for 14 days before the first public release.
- **Driver approval is part of the product.** During the build, admin approves each driver from the basic info and the license photo. That is not store approval.

## Accounts and prices

- Customer, driver, and admin sign in with Gmail. iPhone also offers Sign in with Apple.
- Admin sets the hourly rate, the booking fee, and driver pay per hour.
- The Book screen reads those prices. Until they are set, no one can book.
- An address outside Phoenix and Scottsdale is refused.

## Driver side

- Apply after Gmail sign-in. Basic info: name, phone number for contact, Phoenix-area city, age 25 or older.
- Driver’s license photo, uploaded to private S3.
- No selfie, no Checkr, no video interview in this version.
- Application status shows waiting, approved, or rejected. An app alert tells the driver the result.
- Admin opens Driver applications, sees the basic info and the license photo, and approves or rejects.
- An approved driver adds a bank account in Stripe.
- Go online is blocked until the driver is approved and the bank account is ready.
- While online, the phone sends location every few seconds.
- New request: high-priority push, full-screen alert, sound, 20 seconds, accept or decline. No answer offers the next driver.
- Pickup: Navigate, then show the 4-digit code. The trip starts when the customer enters that code.
- On trip: time left, and End trip.
- Earnings: today, this week, and the trips. Stripe pays the bank once a week.

## Customer side

- Welcome, then Book with no account required to see the price.
- Book: pickup address, Now, 2 / 3 / 4 / 6 hours, optional note, estimated price.
- Sign up after Book: Continue with Gmail, name, phone number for contact, one car, one card.
- Confirm and pay: Stripe holds the estimate. Cancel is free for 2 minutes after a driver accepts.
- Driver on the way: live map, minutes away, driver name, four boxes for the code. An app alert when the driver accepts.
- On trip: clock of time used. End, or the trip ends when booked time runs out. The 911 button places a normal phone call.
- Trip complete: the amount Stripe charged. No tip and no stars in this version.
- Account: the car and the card on file, and the last trips with what each one charged.

## Admin side

- Sign in with Gmail. Only accounts in the admin group can open it.
- Driver applications: list, open, see basic info and the license photo, approve or reject.
- Live overview: drivers online, trips happening, requests waiting, and the map. At 2 minutes with no driver, assign a driver.
- Prices: hourly rate, booking fee, driver pay.
- Refunds in this version are done on Stripe’s own website.

## Money

- Stripe holds the estimate when the customer requests a driver.
- At the end, Stripe charges the hourly rate for minutes used, plus the booking fee. The charge is never for less than the hours booked.
- Once a week, Stripe sends each approved driver’s share to their bank.
- A driver who is not approved, or who has no bank account Stripe can pay, is never offered a trip.

## Left out of this MVP

- SMS, phone login codes, approval texts, and 10DLC. Those are phase 2.
- Checkr, the selfie, the video interview, and the words “Background checked.”
- Booking for later.
- Extra time during a trip.
- Tips, stars, and comments.
- Car photos and the parking photo.
- Apple Pay and Google Pay.
- More than one car.
- Masked calls, in-app messages, and a family tracking link.
- Charts, customer search, and booking on the website.

## Order of the work

1. Start store setup on day 1: Apple Developer, Google Play, app records, signing, TestFlight, Play internal testing.
2. Repo, SST stages, VPC, Aurora, Cognito with Gmail sign-in, S3, HTTP API, secrets, domains, price settings.
3. App alerts: push, WebSockets, SQS jobs, alarms.
4. Driver apply with basic info and license, admin approve or reject, Stripe bank account.
5. Customer book, Gmail sign-up, card, Stripe hold, cancel.
6. Go online, 20-second offer, both live maps, start code, end trip.
7. Final charge, Earnings, weekly payout.
8. One-page website.
9. Smoke test on iPhone and on Android, with admin open.
10. Submit both finished apps to Apple and Google for store review.

## Smoke test

Run on an iPhone and again on an Android phone, with admin open on a computer.

1. A driver signs in with Gmail, applies with basic info and a license photo, and admin approves them. The driver app shows the approval alert.
2. A customer signs in with Gmail, books, and Stripe holds the card.
3. The driver phone wakes with the request, and the driver accepts.
4. The customer map and the admin map both show the driver moving.
5. The code starts the trip, and End finishes it.
6. The customer sees the charge, and the driver sees the pay.

If a step fails, fix it and run the six again.

## Dates

This is how long I would take to build it. **36 working days.** A working day is one build day. Weekends are not counted. Thirty-six working days is seven calendar weeks and one extra weekday. SMS is out of this version, so there is no 10DLC wait.

- **Working days 1 to 5.** Start Apple and Google store setup. Repo, SST, VPC, Aurora, Gmail sign-in, S3, API, secrets, domains, prices.
- **Working days 6 to 8.** Push alerts, WebSockets, job queues, alarms.
- **Working days 9 to 12.** Driver apply, license photo, admin approval, Stripe bank account.
- **Working days 13 to 17.** Customer Welcome, Book, Gmail sign-up, Confirm and pay, card hold.
- **Working days 18 to 27.** Live trip: Home, New request, both maps, code, On trip. This is the long stretch.
- **Working days 28 to 32.** Charge, Earnings, weekly payout.
- **Working days 33 to 36.** Walk the screens on iPhone and Android, smoke test, one-page website.

Developer-account approval starts on day 1 and overlaps the build. Store review of the finished apps is Apple and Google’s wait after the smoke test. Plan **1 to 2 weeks** for that first review. Store review is not inside the 36 working days. If the build finishes on February 9, 2027, store approval is planned for about February 16 to February 23, 2027.

## What to charge

These are the fees for building and then keeping Flegers running. Customer trip prices are a separate business decision.

- **Build the MVP: $80,000 fixed.** The client is buying the finished MVP: two phone apps, admin, the public page, AWS infrastructure, Gmail sign-in, app alerts, live maps, Stripe hold and payout, smoke test, and store submission. The price follows that deliverable and the experience required to ship it.
- **Payment split:** $32,000 to start, $32,000 when the live trip works on staging, $16,000 when both apps are submitted to Apple and Google.
- **First 30 days after go-live:** included in the build price. Bug fixes from launch are covered in that month.
- **After that, monthly care: $2,500 per month for the first 6 months, then $1,800 per month.** This covers monitoring, bug fixes, iOS and Android updates, store resubmissions, and small fixes. New features such as SMS, Checkr, extra time, or tips are quoted separately.
- **Pass-through costs stay on the client’s accounts, at cost:** AWS about $300 to $500 per month at launch, Apple Developer $99 per year, Google Play $25 once, Expo, the domain, and Stripe fees. Stripe is 2.9% + 30¢ per card charge, plus $2 per active driver per month and 0.25% + 25¢ per payout.

$80,000 sits at the low end of a US agency quote for this kind of two-app marketplace with payments and admin, which is often $80,000 to $150,000. The quote should name the locked MVP scope, the timeline, the 30 days after go-live, and the monthly care fee.

## Done when

The staging and production stacks exist in AWS. A customer on iPhone or Android can sign in with Gmail and book now. A driver on iPhone or Android can sign in with Gmail, apply with basic info and a license photo, be approved in admin, see the approval alert, add a bank account, and get the 20-second push. Both maps move over the live connection. The trip starts only after the code matches. Stripe charges the time used and pays the driver weekly. An address outside Phoenix and Scottsdale cannot be booked. The smoke test has passed on both kinds of phone. No SMS is sent.
