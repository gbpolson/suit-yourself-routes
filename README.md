# Suit Yourself Routes

[← Back to all projects](https://github.com/gbpolson)

**Routes, customers and billing in one place, for businesses that go to the customer.**
Made by Suit Yourself Solutions (Blake Polson).

### [▶ Open the live demo](https://presence-center.vercel.app/demo/roxjuwvEd3mQy3g6xzemh_Cz)

No sign-in. Press **Open the demo** to look around as the office of a made-up company. Visitors share it, and it starts fresh each day.

![The office dashboard: revenue, who owes, driver notes, missed stops and new leads](screenshots/dashboard.png)

> Everything shown here is made up: the company, customers, addresses and invoices.
> The source code is private because this is a product in development. I'm happy to walk through it.

## The problem

My family runs a portable restroom business. It ran on an Excel master list and ten separate route sheets. The same toilet was typed in several places, so the sheets disagreed. Drivers' notes had to make it back to the office, and checking that every unit on the road had been billed meant comparing lists by hand.

## What I built

A web app where the office and the drivers work from the same records. Change something in one place and it changes everywhere.

### Routes

Each driver's stops, in order, with one button per stop. Deliveries and pickups go to the top of the day.

![A driver's route for the day, with a delivery and a pickup at the top](screenshots/routes.png)

### On the driver's phone

<img src="screenshots/driver-phone.png" alt="The driver's view on a phone, with one large Delivered button" width="300">

What a driver marks done is saved on the device when there's no signal and sent later. Drivers are never sent prices or billing notes.

### Billing check

Compares what was out on the road with what QuickBooks billed, and lists what doesn't match. This sample month has $550 that may never have been billed.

![Billing check listing three customers whose bills do not match their routes](screenshots/billing-check.png)

### Route planner

Suggests which driver goes where, on which day and in what order. Nothing changes until someone approves it.

![Suggested routes for three drivers on a map, with the weekly miles before and after](screenshots/route-planner.png)

### Also in it

- A different dashboard for each role
- Customer import from Excel or CSV, with undo
- Website leads through an API or webhook
- Two-way updates with Google Sheets, so an office can move over gradually
- Separate companies, each with its own logins, logo and color

## How I built it

I'm an operations person, not a career developer. I decided what it should do from how the office and drivers really work, and built it with Claude, Anthropic's AI model. My part was the problem, the rules, the priorities and the testing.

A few of those decisions:

- **One record per toilet.** The master list and the routes are the same data, so they can't disagree.
- **QuickBooks is read-only.** The app points out billing problems. A person fixes them.
- **A person approves the big changes.** The planner suggests; it never moves a stop by itself.

**Built with:** Next.js, React, TypeScript, Postgres, Vercel, and the QuickBooks Online API.

## Where it stands

Working and deployed. The next step is moving the family business over from its spreadsheets.

---

© 2026 Blake Polson. All rights reserved.
