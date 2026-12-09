+++
date = '2026-11-30T20:20:00-05:00'
title = 'Dayfinder: Picking a Day of the Week for a Group'
description = 'A deliberately simple Python CGI script and SQLite database that lets a small group vote on which days of the week work. Stand it up, use it for a few days, delete it.'
categories = ['tech']
tags = ['software', 'python', 'web']
+++
A while ago a small group I belong to needed to pick a day of the week to meet.
Nobody wanted a back-and-forth e-mail or group texts, and the general-purpose
scheduling sites want specific dates and ask a lot of people who just want to
say "Tuesdays are bad". I wanted something much simpler: each person marks each
day of the week as good, workable, or impossible, and everyone can see the
totals. So I wrote it, as a very small Python CGI script with a SQLite database.

It is meant to be stood up, used for a few days, and thrown away. Once the group
has picked a day, you delete the script and its database and nothing is left
behind. That shapes everything below. There are no long-term accounts 
and no attempt to be anything more than a sign-up sheet that does
the arithmetic. It is explicitly NOT a robust scheduling tool, just a
quick-and-dirty sign-up sheet.

The code lives in its own repository,
[hdholm/dayfinder](https://github.com/hdholm/dayfinder), along with a README
and a test suite. This article is the longer story.

## What it does

Each person creates an account with a nickname (a first name is fine) and a
password. The password is there so that nobody votes twice and so that you can
come back later to change your answer. When you first arrive, the page offers
exactly two buttons, Login and Create User.

{{< staticfig framed="true" src="images/dayfinder-login.webp" title="The page when you first arrive. Create User is how a new person starts." alt="The Dayfinder login page with a nickname field, a password field, and Login and Create User buttons" >}}

Once you are in, the page shows a bar for each day of the week, divided into
green for "Good", yellow for "Possible", and red for "Can't", with the counts
beside it. The shape of the chart is the answer. A bar that is mostly green with
no red is the day to meet. Below it are your own choices for each day, and a
list of who has voted. The only buttons for the account at that point are
Change Password and Log Out / Switch User.

{{< staticfig framed="true" src="images/dayfinder-vote.webp" title="After logging in. Here five people have voted, and Wednesday is the obvious winner." alt="The Dayfinder voting page with a stacked bar chart per weekday, radio buttons for the signed-in person, and a list of who has voted" >}}

There are no dates, no time slots, no e-mail and no mailing list. Anything more
elaborate is better handled by one of the many scheduling tools that exist.

## Standing it up

You need a web server that can run CGI scripts, a reasonably recent Python 3
(I tested on 3.11, and nothing the script imports has been removed from 3.13),
and a directory the server's user can write to.

1. Get `dayfinder.py` from the
   [Dayfinder repository](https://github.com/hdholm/dayfinder) and put the script
   wherever your web server runs CGI scripts. It has to be executable
   by the user the server runs it as. I used mode 700. Where a server runs
   scripts as their owner (suEXEC), ownership and permissions are checked, and a
   script writable by others is simply refused.
2. Tell it where to keep its database. Either edit the `DB_PATH` line near the
   top of the script, or set the `DAYFINDER_DB` environment variable. Keep the
   database, and the error log that sits beside it, outside the directory the
   server publishes. The script creates the tables the first time it runs.
3. Decide about HTTPS, which is the next section. This one matters.
4. Send the group the link.

### HTTP or HTTPS?

When you log in, the script gives your browser a cookie so that you stay logged
in. By default that cookie is marked `Secure`, which tells the browser to send
it only over HTTPS. That is the right default, because passwords and logins are
exactly what you do not want crossing a network in the clear.

The catch is that a browser will not even *keep* a `Secure` cookie that arrives
over plain HTTP. If the server you are using does not do HTTPS, nobody will be
able to log in. They will get the page back with no error, and then be asked to
log in again with every click. The script detects this and puts a yellow notice
on the login page that says so, but it cannot fix it for you.

Whether it is worth setting up certificates for a page that will exist for a few
days is a fair question. If the server you are using already supports HTTPS,
use it and ignore the rest of this section. If it does not, and you would rather
not stand up a certificate system for something this small, you can tell the
script to allow plain HTTP. There are two ways. Set the environment variable
`DAYFINDER_ALLOW_HTTP` to `1`. How you do that depends on the server. Apache's
`SetEnv DAYFINDER_ALLOW_HTTP 1` is typical, when your configuration lets you use
it. Or, more simply, change this line near the top of the script:

```python
ALLOW_HTTP = os.environ.get("DAYFINDER_ALLOW_HTTP") == "1"
```

so that it reads `ALLOW_HTTP = True`. With that on, the cookie works over plain
HTTP, and the login page shows a different notice: "This connection is not
encrypted... Choose a password you use nowhere else."

That is the trade-off. Over plain HTTP, anyone on the same network
as one of your users, such as the coffee shop or hotel Wi-Fi, could read the
nickname, the password and the login cookie. For a group choosing a weekday,
and with everyone told to pick a throwaway password, that is a reasonable risk
to take for a few days. It would not be a reasonable risk for anything else. If
the server *is* using HTTPS, even when you have allowed HTTP, the cookie stays
`Secure`. The setting only matters when the connection really is plain HTTP.

### Taking it down

When the group has chosen a day, delete the script, the database file and the
error log. That is the whole cleanup. Do not leave it running afterward: it is
an open login page for as long as it exists. Logins last a week at most in any
case, and everything is in the one database file.

## The database

All of the state is in a SQLite file, in three small tables, which the script
creates for itself:

```sql
CREATE TABLE users (
  nickname TEXT PRIMARY KEY,
  phash TEXT NOT NULL
);
CREATE TABLE preference (
  nickname TEXT PRIMARY KEY REFERENCES users(nickname),
  monday    INTEGER NOT NULL DEFAULT 1 CHECK (monday    BETWEEN 0 AND 2),
  tuesday   INTEGER NOT NULL DEFAULT 1 CHECK (tuesday   BETWEEN 0 AND 2),
  wednesday INTEGER NOT NULL DEFAULT 1 CHECK (wednesday BETWEEN 0 AND 2),
  thursday  INTEGER NOT NULL DEFAULT 1 CHECK (thursday  BETWEEN 0 AND 2),
  friday    INTEGER NOT NULL DEFAULT 1 CHECK (friday    BETWEEN 0 AND 2),
  saturday  INTEGER NOT NULL DEFAULT 1 CHECK (saturday  BETWEEN 0 AND 2),
  sunday    INTEGER NOT NULL DEFAULT 1 CHECK (sunday    BETWEEN 0 AND 2)
);
CREATE TABLE sessions (
  token_hash TEXT PRIMARY KEY,
  nickname TEXT NOT NULL,
  expires INTEGER NOT NULL
);
```

A vote for each day is a number: 0 for "Can't", 1 for "Possible" and 2 for
"Good". A new account starts with every day set to 1, "Possible", so that someone
who signs up and never votes does not count against any day.

Because it is SQLite, you can check the tally from the command line, which is
also how I tested the first version:

```sql
SELECT count(*) FROM preference WHERE monday = 0;     -- how many can't do Monday
SELECT count(*) FROM preference WHERE wednesday = 2;  -- how many say Wednesday is good
```

## How the script works

The whole thing is one script of about 400 lines, which does five things.

1. **Works out who you are.** If your browser sends the session cookie, the
   script looks it up. Otherwise it shows the login form, which also handles
   creating an account.
2. **Handles a password change.** Type the new password twice.
3. **Saves your votes.** Each day's choice is checked and saved.
4. **Draws the page.** It prints the HTML directly, using
   [Bootstrap](https://getbootstrap.com/) 6, which is still an alpha, from a CDN
   so that I did not have to write any CSS. The script pins one exact version
   and checks the file against a hash, so it can't change underneath you.
5. **Gets out of the way.** There is no framework and no process left running
   between requests.

## The bar chart

The first version drew the tally as a table with one colored cell per vote. It
worked, but it looked like what it was. This version draws one stacked bar per
day, as a tiny inline [SVG](https://developer.mozilla.org/en-US/docs/Web/SVG),
with a rectangle for each color and the counts written beside it. It needs no
JavaScript and no image files, and it works in any browser. Each vote is one
unit wide and every bar is as wide as the number of people who have voted, so
the bars line up and Wednesday's solid green is visible at a glance.

SVG also fits the next problem. The script now sends a Content-Security-Policy
header that forbids inline `style` attributes, which rules out the usual trick
of setting a percentage width on a Bootstrap progress bar. The SVG rectangles
take their widths as ordinary attributes, so the policy has nothing to object
to.

I later moved the page from Bootstrap 5 to the Bootstrap 6 alpha, and it broke
the bars at first. Bootstrap 6 renamed several of the color and alert classes,
and its tables are no longer full width, which collapsed my SVG to nothing.
Its responsive classes are spelled differently too, with the breakpoint in front
(`md:col` where Bootstrap 5 had `col-md`), so I took the chance to drop the old
three-column layout. The page is now a single stacked column: the totals, then
your own answers, then who has voted. That needs no breakpoint classes at all and
reads better on a phone anyway, which is probably where a lot of people will vote.

## Replacing the cgi module

The first version would not run on current Python, and the reason is sillier
than it sounds. Python 3.13 removed two standard-library modules, `cgi` and
`cgitb` ([PEP 594](https://peps.python.org/pep-0594/) explains why). The CGI
*protocol*, in which the web server runs your program and passes the request in
environment variables and standard input, is unchanged, and web servers still
speak it.

For a form with no file uploads, the standard library already has everything
needed. The script reads `CONTENT_LENGTH` bytes from standard input and parses
them with `urllib.parse.parse_qs`, uses `html.escape` where it used
`cgi.escape`, and writes tracebacks to a log file where `cgitb` used to
format them. Nothing else changed about how it is deployed. If you needed file
uploads you would add the third-party `multipart` package. If you wanted to grow
this into something larger, the sensible step is a small WSGI framework such as
Flask or Bottle, which can still be run under CGI through the standard
`wsgiref.handlers.CGIHandler`. For this script, that would have been more
machinery for no real benefit.

## Security

Although this is a quick-and-dirty little script, it is still internet facing
and so there are some things to consider.

- **SQL injection.** Every query value
  goes through a `?` placeholder. The only things formatted into SQL are
  the day names, which come from a fixed list in the script and never from the
  request.
- **Script injection.** Everything that comes from the database or the request
  is escaped on output, and new nicknames are limited to letters, digits,
  spaces, dots, dashes and underscores.
- **Password storage.** Passwords are hashed with
  scrypt, which is in Python's standard library, using a random salt for each
  person. The minimum password length is eight characters. This is probably
  overkill but since people tend to reuse passwords even though they're told
  not to, this helps protect against a stolen database being cracked.
- **Cookies.** Logins are random tokens
  that expire after a week, only a hash of each token is stored, and the cookie
  is `HttpOnly` and `SameSite=Lax`, and `Secure` as described above. Logging
  out, or changing your password, ends the session. Users must have a browser
  that accepts cookies to be able to use the site since that is all that ties
  requests to the login.
- **Forged requests.** Anything that changes data needs a token that a
  forged form on another site cannot know.
- **Guessing.** A failed login takes a second, and an unknown nickname gets the
  same answer, in about the same time, as a wrong password. That is a speed
  bump, not a real defense. For a page that lives for a few days it is
  enough. For anything longer-lived, you would want to rate-limit logins.

I tested all of this by running the script as a real CGI process against scratch
databases, including hostile nicknames, forged and missing form tokens, expired
sessions, and the plain-HTTP and HTTPS cases above. That is a long way from a
security audit, and I would still not put it anywhere that matters. For a dozen
friends choosing a day, it is plenty.

## Why publish it

Mostly because the *shape* of the thing was useful to me. A form, a table, and
a database you can query by hand will take you a long way, and most of the work
in a tool like this is building the machinery around a simple question. Setting
up the script mechanics, logins, cookies, DB, etc. just to ask what day works.
If you have a similar small problem, you now have a starting point. If it is
for people beyond your own group, or has to last, You should probably start with
a real framework, and not write login code at all.

The script, its README, and its tests are on
[GitHub](https://github.com/hdholm/dayfinder). Corrections and suggestions are
welcome there.
