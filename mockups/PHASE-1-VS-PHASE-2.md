Flegers: phase one and phase two

The mockups show the full Flegers product. Phase one is the first version we launch. Phase two adds the rest. In the marked-up mockups, anything in gray is not in phase one. A screen that is partly gray keeps its phase one parts in full color.

Phase one (launch)

Customer app
- Welcome screen, with the "background-checked driver" wording.
- Book a driver now, or for later with a start time up to the book-ahead limit Flegers sets in admin (starting with 48 hours). The trip lengths are set by Flegers in admin (starting with 2, 3, 4 and 6 hours), so a full day can be offered by adding it as a length.
- Pickup only inside the service areas Flegers sets in admin (starting with Phoenix and Scottsdale).
- Sign up with Gmail, or Sign in with Apple on iPhone. Name, phone number, one car, one card.
- Confirm and pay by card. Stripe holds the estimated price.
- Driver on the way: live map, arrival time, driver name, the driver's star rating and trip count, "Background checked" once admin has marked that driver as passed, and the 4-digit start code. Cancel request.
- On trip: trip clock, End, a 911 button, "Need more time?" to request extra time, which the driver approves or declines, and "Message driver" for in-app messages with the driver, and "Share trip with friends or family", a link that shows the live trip.
- Trip complete: the amount charged, a trip summary, and 1 to 5 stars to rate the driver.
- Account: name, one car, one card, recent trips, Help & support, Log out.

Driver app
- Apply with Gmail or Sign in with Apple: basic info, license photo front and back, and an agreements checkbox.
- Application status: waiting, approved, or rejected, with an app alert. If the team asks for more info, the request and an "Upload photo" button show here. If rejected, the reason shows here. The Background check step shows the status admin sets by hand. The Video interview step is shown. The Zoom link is kept in admin, and the Flegers team sends it to the driver; it is not shown in the app. Once approved, the driver sets up bank payouts with Stripe.
- Home: go online or offline, today's earnings and trips, upcoming Later bookings the driver accepted, and the driver's rating.
- New request: full-screen alert with a countdown, the customer's rating, Accept or Decline.
- Pickup: Navigate, "I've arrived", the 4-digit code, "Customer not available", and 4 photos of the customer's car (front, back, left, right) before the trip starts.
- On trip: time left, trip details, 911, End trip, approving or declining the customer's extra-time request, a photo of where the car was parked when the trip ends, and "Message" for in-app messages with the customer, and "Share location". Phone numbers stay hidden.
- Earnings: today, this week, totals, trips, and weekly payout to the bank.

Admin dashboard
- Live overview: drivers online, trips, waiting requests, upcoming Later bookings, map, assigning a driver when none accepts, and opening a trip's car and parking photos.
- Driver applications: a person reviews the basic info and license photos, then approves, asks the driver for more info, or rejects with a reason. Admin also sets a background check step by hand to not started, passed, or failed, after Flegers runs the check outside the app.
- Customers: customer list, search, and a customer detail with trips, total spent, ratings, cars on file, recent trips, internal notes, and blocking or unblocking the customer.
- Prices and settings: hourly rate, booking fee, driver pay per hour, service areas, trip lengths, time limits, minimum driver age, and the support contact. Flegers changes these itself, without a developer.

Website
- One home page: what Flegers is, how it works, the price, links to download the two apps, the "background-checked driver" and "Checked drivers" wording, and "Live tracking" with "share your trip with family". In place of the "Book a driver now" box, a "Download the app" button that sends visitors to the customer app.
- The driver recruiting page (flegers.com/drive): the hiring pitch, pay, what you need, and how to start. Its apply buttons open the driver app, where drivers apply.

Phase two

Driver approval
- Automatic background check and driving record (Checkr). In phase one, admin sets the background check step by hand.
- Selfie and Stripe Identity ID check.
- Scooter photos and availability choices on the application.

Sign-up and messages
- Mobile text codes and other SMS messages (needs carrier registration).
- Email codes.

Payments
- Apple Pay and Google Pay.

Booking and trips

After the trip
- Tips, comments, and private feedback. Star ratings are in phase one.

Account
- More than one car, several payment methods, and trip history with receipts.

Admin
- Trips screen: search, filters, trip details, refunds or adjustments.
- Analytics: charts and export. Moved here from later than phase two on Dec 23.
- Alerts for expiring driver documents. Moved here from later than phase two on Dec 23.

Later than phase two
- Booking on the website.
- The web application form on the driver recruiting page.

Not planned
- The Call and Text buttons between customer and driver. They always communicate with in-app messages, which are in phase one, and phone numbers are not shown.
