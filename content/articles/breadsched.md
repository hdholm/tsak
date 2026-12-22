+++
date = '2026-09-08T15:32:15-04:00'
lastmod = '2026-11-30T08:22:08-04:00'
title = 'BreadSched'
description = 'A household cash-flow, budgeting, and projection tool, written in Python, that can import GnuCash data and track FSA claims.'
categories = ['tech']
tags = ['finance', 'software']
+++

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
start by keeping your bank and credit card accounts straight, importing the
history you already have. Then you can see the cash you will have each day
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
  changing projection assumptions and comparing the results.
- **Flexible spending accounts.** This allows tracking medical expenses through
  EOB and FSA reimbursement. This is an important feature that usually
  winds up tracked in hard-to-maintain spreadsheets (more below).
- **Plain old safety.** Books are SQLite files. A verified backup is made
  before any upgrade changes a book, and Verify, Backup and Restore are in the
  application.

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
  between claims and statement lines.

## Current State

BreadSched is now about 117,000 lines of Python, about 8,700 lines of JavaScript,
and roughly 81,000 lines of tests (over 3,000 test functions). It is now in
"beta" and should be generally useful. I use it routinely, in parallel with
GnuCash for the moment. I expect soon I won't feel the need for GnuCash as
a fallback. BreadSched is still new, so it's important to keep independent
backups and read each release's notes. A book written by one release should
open in later ones, and the changelog will say when an older book needs an
intermediate release first.

Releases are published on the [GitHub repo](https://github.com/hdholm/BreadSched/)
as a Python wheel and source archive, a per-user Windows installer, a Linux
Flatpak, Debian/Ubuntu and Fedora packages, and checksums for all of them.
The Windows installer is not code-signed yet (that is on the roadmap), so read
the release notes and check the checksums before installing. I would
still recommend it mostly to people with a little bit of technical skill, but
feedback at this point is very much welcome.

- [BreadSched website](https://hdholm.github.io/BreadSched/)
- [BreadSched project overview](https://github.com/hdholm/BreadSched/blob/main/README.md)
- [BreadSched user guide](https://github.com/hdholm/BreadSched/blob/main/src/breadsched/USER_GUIDE.md)
- [BreadSched roadmap](https://github.com/hdholm/BreadSched/blob/main/ROADMAP.md)
