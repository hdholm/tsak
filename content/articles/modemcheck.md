+++
date = '2026-11-30T20:30:00-05:00'
draft = true
title = 'ModemCheck: Scraping a Cable Modem, and Why I Stopped'
description = 'A small Python tool that watched a Netgear cable modem for signal and error trends, now abandoned, and what the way it was built is still good for.'
categories = ['tech']
tags = ['software', 'python', 'networking']
+++
Some projects end because you finish them, and some because you lose interest.
This one ended because the hardware went away. I moved to a different home in
a different US state and my Internet is now provided by
an ISP that requires its own modem and does not allow access into that modem's
interface. [ModemCheck](https://github.com/hdholm/modemcheck), the Python
tool I wrote to monitor my own cable modem, has nothing left to monitor. The
last commit was in March 2023 and the sample output page it feeds is frozen
where it was left. It is, for practical purposes, abandonware.

I am leaving the code up, under the MIT license, for two reasons. The first is
that if you happen to own a Netgear CM1150V it may still be useful. The second
is the one I care more about. The way I built it is, I think, a good model for
how to learn about a device nobody gave you documentation for, and then build
something useful around it. The README tells that story at length. This is the
short version.

## What it did

ModemCheck polls a Netgear CM1150V cable modem every five minutes, reads the
cable signal statistics off the modem's own web page, and keeps a record of how
they change. A second script turns the record into an interactive
[plotly](https://plotly.com/python/) chart that I published from a cron job. It
ran as a systemd service with a logrotate rule, and the whole thing was a
couple of Python files.

I wrote it because my cable service had been bumpy, and the modem only reports
its error counts as totals since it last booted. That is not much help when you
want to tell a service tech that the problem happens on one frequency, at
night, in bursts. A graph of error *changes* over time is helpfull. The README
has the full backstory, which involves a known firmware bug, more than a year of
waiting for a fix that existed but had not been pushed to my modem, and an
argument with a tier 1 support technician about who is allowed to update a
cable modem's firmware. (It is the cable company, under the DOCSIS standard,
and not you.) You would think cable modems would have a user facing SNMP
interface for basic information like this, but I have yet to encounter a cable
modem that provides it.

## How it got built

I teach, from time to time, an introductory Python class aimed at people who
want to write useful scripts for themselves. This project turned out to be an
excellent example of how that actually goes, because nothing about it went
the way I first expected.

I started by pointing a browser at the modem.

{{< staticfig src="images/modemcheck-modem-page.webp" title="The CM1150V home page. The status page I wanted is behind Cable Connection." alt="The Netgear CM1150V web interface home page" >}}

The page I wanted was a set of tables of signal levels and error counts,
under "Cable Connection".

{{< staticfig src="images/modemcheck-status-page.webp" title="The cable status page. The interesting columns are SNR, Correctables and Uncorrectables, which are totals since the modem last booted." alt="The cable connection status page showing downstream and upstream channel tables" >}}

Tables of data in a web page look like an easy job for a scraper: fetch the
page, parse the HTML, done. It was not that easy. This is what Chrome's
view-source shows for the frame that holds the data, with the interesting
line highlighted.

{{< staticfig src="images/modemcheck-view-source.webp" title="View-source on DocsisStatus.htm. The highlighted line is the downstream channel data." alt="The page source with a long string of channel data highlighted" >}}

1. **The page is a frame inside a page, so look at the right one.** The data
   lives in `DocsisStatus.htm`, the source of one frame, not in the page you
   see in the address bar.
2. **The data is not in the HTML.** It is in the JavaScript, as long strings
   separated by `|` characters, which the JavaScript then pulls apart to fill in
   the tables. That is the sort of thing that makes you think you will have to
   reverse engineer the JavaScript, until you notice that the strings are
   static text in the page and you do not need to run anything at all. You just
   need to find them.
3. **Logging in takes two things.** The modem asks for HTTP Basic authentication,
   which the `requests` module handles, but it also hands out a cross-site
   request forgery cookie that has to come back with the request. Fetch the
   front page first, keep the cookie, then ask for the status page with both.
4. **A regular expression does the rest.** The Netgear developers gave all the
   strings the same variable name in different functions, with commented-out
   examples nearby that look like the real thing. So the pattern has to anchor on
   the function names around the string, rather than on the string.
5. **Time is the hard part.** I wanted to know when the modem last restarted,
   because the error counters reset to zero then and the differences stop
   making sense. The page gives the current time, with no time zone, and the
   uptime as text ("21 days 14:21:28"). A small module called `pytimeparse` turns
   the text back into a number of seconds, and subtracting gives the boot time.
   The modem's clock is also set by the cable company, with no way for you to
   change the time zone, so around a daylight saving change the answer is
   ambiguous.
6. **Store the differences.** Keeping every poll would be an enormous pile of data
   that is hard to read. Keeping only what *changed* since the last poll is
   small, and it is exactly what I wanted to chart.
7. **Make it boring to run.** A systemd service restarts the script if it dies,
   logrotate keeps the log from growing, and a cron job runs the
   display script every couple of hours and copies the result to a web server.

Each of those was a surprise, and each took a bit of trial and error. That is
how it goes in practice, and it is the thing I most wanted a class to see:
useful scripts rarely work the first way you try them.

## What it taught me

- **Look at what is really there before choosing the tool.** I assumed HTML
  scraping, and the right tool turned out to be a regular expression and an
  understanding of how the page was built. Five minutes of reading the page
  source saved a lot of wrong effort.
- **The clever route is not always the simple one.** I worked out the modem's
  boot time from its own clock and uptime, because it seemed useful to know,
  and that took a surprising amount of effort. In retrospect, reading the time
  on the machine running the script would have been much simpler.
- **A dull, restartable service beats a clever one.** Most of the useful
  engineering in the project is the systemd unit, the five-second restart, and
  the rotated log, none of which is interesting and all of which is why it
  kept working for years.
- **Devices you do not control can change under you, or go away.** The modem
  was "customer owned" but completely controlled by the cable company, and in
  the end I changed ISPs and lost access to the interface altogether. If
  something you depend on is someone else's equipment, assume it is temporary.

## Where it is now

The [repository](https://github.com/hdholm/modemcheck) has the code, the
README (which has the installation steps, a systemd unit and the cron line
for the display script), and the screenshots. The [sample
output](https://hdholm.github.io/ModemCheck/example/ModemData.html) is a chart
produced by just such a cron job. I am unlikely to do more with it unless my
ISP changes, but if you have a modem that shows its statistics the same way,
the approach should carry over. Feel free to submit changes or even take over
maintainership if it's useful to you.
