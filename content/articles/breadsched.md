+++
date = '2026-09-08T15:32:15-04:00'
lastmod = '2026-12-30T01:49:16-05:00'
title = 'BreadSched'
description = 'A household cash-flow, budgeting, and projection tool, written in Python, that can import GnuCash data and track FSA claims.'
categories = ['tech']
tags = ['finance', 'software']
+++

*Updated for BreadSched 2026.12.30.0. If you have read this before, skip to
[what is new since the end of November](#whats-new).*

## GnuCash is Great for Many Things

For a long while I have used [GnuCash](https://www.gnucash.org/) and some
spreadsheets to manage my finances. GnuCash has excellent features for
tracking income, expenses, assets, liabilities as well as business
accounting features (invoices, receivables, and so on) that would be useful
for an LLC but that I do not need for my household. It is not especially
helpful, though, for projecting cash flow or making long-term projections. So I
kept spreadsheets for that, plus a dashboard-style spreadsheet to track my
overall current financial picture.

## BreadSched is Born

{{< staticfig src="images/BreadSched.webp" title="BreadSched Logo" width="256px" float="right" >}}
Now that I no longer have a demanding day job, and AI-assisted coding has
become good enough to be useful, I am building an application designed for
my specific desires in a financial application. My initial requirements were:
- Written in [Python](https://www.python.org/), the language I am most
  comfortable with.
- Both a [GTK](https://www.gtk.org/) interface and a web interface, so it works
  locally on Linux but can also be self-hosted, which will, I hope, eventually
  let me easily add transactions from a phone.
- Budgets and long-term projections that can be saved and altered to test
  different assumptions.
- Budgeting and projections driven by known scheduled transactions as well as
  scheduled estimates.
- Import of a GnuCash data file, since I have a lot of history in that data.

## What It Does Now

BreadSched has grown well past those first requirements, but I have tried to
keep it layered so that you can use only as much of it as you want. You can
start by answering a few questions in the setup guide, or by keeping your bank
and credit card accounts straight and importing the history you already have. Then you can see the cash you will have each day
ahead, based on the scheduled transactions you know are coming. Then budget
with jars, learn where the money goes from charted reports, and finally plan
years ahead with mortgages, savings goals, and retirement projections.

- **One book (the data), multiple interfaces.** GTK4 is the desktop interface
  (Linux and Windows). A browser interface, which works on a phone, can use the
  same book. A small command line is able to start both and does the work that
  needs no window, such as backup and import. A book server lets the desktop
  and the browser share one book, ideally behind a TLS reverse proxy. Family
  members can each sign in with their own role.
- **Cash flow and projections.** Scheduled transactions and scheduled
  estimates drive day-by-day cash projections, and saved scenarios allow
  changing projection assumptions and comparing the results. The Dashboard
  starts with how much of today's cash is free to spend.
- **Savings goals.** Money can be set aside for something specific, such as a
  roof, and then spent from that goal when the bill comes.
- **GnuCash, in both directions.** A GnuCash book can be imported again whenever
  you like, changes can be written back to it after a preview, and a whole book
  can be exported as a new GnuCash book if you decide to leave.
- **Flexible spending accounts.** This allows tracking medical expenses through
  EOB and FSA reimbursement. This is an important feature that usually
  winds up tracked in hard-to-maintain spreadsheets (more below).
- **Plain old safety.** Books are SQLite files. A verified backup is made
  before any upgrade changes a book, and Verify, Backup and Restore are in the
  application.

{{< staticfig framed="true" src="images/breadsched-dashboard.webp" title="The Dashboard in the browser, showing the made-up sample book." alt="The BreadSched Dashboard: a bar showing how much cash is free to spend, cards for net worth, emergency target, monthly needs and months covered, and a line chart of cash over the next 30 days with pay, rent and groceries marked" >}}

### FSA Claims

A flexible spending account is a complicated thing to model. The money sits in
a custodial account, but what you can actually spend depends on the plan year,
the election, the run-out period, and which of your healthcare bills have been
claimed and paid. A bank-style balance answers none of those questions, so
BreadSched keeps the benefit separate from the ledger balance.

- **Funding years.** Each FSA has funding years with election and run-out
  dates. A year can also record the plan's carryover limit, its grace period,
  or both, and BreadSched applies them in the order the plan does. A
  dependent care FSA follows its own rules, where only what has been
  contributed so far is available.
- **Claims.** A claim ties together the healthcare payment, any reimbursements,
  provider refunds and credits, and the allocations against the FSA, and it
  tracks the EOB (explanation of benefits) so that a claim stays open while
  you still owe a bill. Any register transaction can be tracked as a claim,
  with the provider, payment account and funding year filled in from the
  transaction.
- **Messy reality.** One payment can cover several claims, a refund can be
  shared between them, and a rejected attempt can be recorded.
- **The FSA Dashboard.** It shows each year's election, what was carried in and
  carried over, and the claims that still need attention, and it proposes links
  between claims and statement lines. It also lists FSA money that was used but
  is not on any claim, and flags a claim where the provider was paid more than
  the EOB says you owe, so you can ask for the refund.

## What's New Since the End of November {#whats-new}

There have been ten beta releases since I last updated this article, ending with
2026.12.30.0. These are the changes I think matter most. The
[changelog](https://github.com/hdholm/BreadSched/blob/main/CHANGELOG.md) has
the rest.

**New in 2026.12.30.0:**

- **What is free to spend.** The Dashboard now opens with one bar that divides
  today's cash into what is free, what is needed soon, what is kept for goals,
  and the reserve. The cash-flow chart under it names the largest bills and the
  next pay.
- **Estimates spread over the months they cover.** An estimate of $300 every
  three months now shows in the Plan as $100 a month, instead of $300 in one
  month and nothing in the next two. A new "Expected" view shows what has been
  spent plus what is still to come. The Plan also has a chart of your cash.
- **Spending from a savings goal.** Matching a payment to a goal takes it out of
  that goal's jar, so the same purchase is not counted twice.
- **Things that lose value.** A car or household goods can be given a yearly
  percentage to lose, and net worth and the projections use what is left. The
  register still shows what you paid.
- **Projections that explain themselves.** The Projection marks what changes your
  course, such as a loan being paid off or an account running out, and the net
  worth history shows why it moved.

**From the other December releases:**

- **A setup guide.** It asks about your home, household, work, and banks, then
  proposes accounts and a beginning plan. Nothing is written until you approve
  it, and one Undo takes it all back. Its paycheck withholding is built around US
  taxes for now.
- **Find and replace.** It works across one register or all of them, and lists
  every change before making any.
- **A way out.** The export to a new GnuCash book carries everything GnuCash has
  a place for, and lists what it does not.
- **Reconciling investments.** A fund now reconciles by its shares, as the
  brokerage statement lists them, and not by what they cost.

### If You Are Upgrading

2026.12.30.0 changes the book format. The first time it opens a book for writing,
it makes a verified backup beside the book and then upgrades it. Earlier versions
cannot open the upgraded book, so if you use a book from more than one computer,
upgrade all of them.

Some figures will also look different, because they were wrong or incomplete before:

- **Months covered** and the **emergency target** now count estimates and
  spending on cards you pay in full. Expect fewer months than before.
- **Cash after a loan is paid off** is higher, because the Plan and Projection
  used to keep taking the payment.
- **The Plan's lowest and ending cash** now start from today's cash, not from the
  first day of the plan.

## Current State

BreadSched is now about 128,000 lines of Python, about 9,800 lines of JavaScript,
and roughly 89,000 lines of tests (over 3,400 test functions). It is still in
"beta" but should be generally useful. I use it routinely, in parallel with
GnuCash for the moment. I expect soon I won't feel the need for GnuCash as
a fallback. BreadSched is still new, so it's important to keep independent
backups and read each release's notes. A book written by one release should
open in later ones, and the changelog will say when an older book needs an
intermediate release first.

Releases are published on the [GitHub repo](https://github.com/hdholm/BreadSched/)
as a Python wheel and source archive, a per-user Windows installer, a Linux
Flatpak, Debian/Ubuntu and Fedora packages, and checksums for all of them.
The Windows installer is not code-signed yet (that is on the roadmap), so read
the release notes and
[check your download](https://github.com/hdholm/BreadSched/blob/main/src/breadsched/USER_GUIDE.md#check-a-download)
before installing. I would
still recommend it mostly to people with a little bit of technical skill, but
feedback at this point is very much welcome.

- [BreadSched website](https://hdholm.github.io/BreadSched/)
- [BreadSched project overview](https://github.com/hdholm/BreadSched/blob/main/README.md)
- [BreadSched user guide](https://github.com/hdholm/BreadSched/blob/main/src/breadsched/USER_GUIDE.md)
- [BreadSched roadmap](https://github.com/hdholm/BreadSched/blob/main/ROADMAP.md)
