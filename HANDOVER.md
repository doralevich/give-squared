# Give Squared — Website Handover Guide

This guide walks you through taking full ownership of the givesquared.org
website: the files, the hosting, the domain, and email. No coding
experience needed — each piece is a one-time account setup plus a transfer
that Designs By Dave O. initiates.

## What you're taking over

| Piece | What it is | Where it lives today |
| --- | --- | --- |
| Website files | This repository (one page: `index.html` + `logo.png`) | GitHub, under Designs By Dave O.'s account |
| Hosting | Serves the site at givesquared.org; redeploys automatically on every edit | Vercel (free tier covers this site) |
| Domain | The givesquared.org name itself | Current registrar account |
| Email | The `info@givesquared.org` address the site's Contact buttons use | To be set up (see step 4) |

## Step 1 — Create your two accounts (15 minutes, both free)

1. **GitHub** (stores the website files): sign up at github.com — ideally
   as an organization account named `givesquared` so it isn't tied to one
   person.
2. **Vercel** (hosting): sign up at vercel.com using **"Continue with
   GitHub"** with the account from step 1. The free Hobby plan is more
   than enough for this site.

Send your GitHub username to Designs By Dave O. once both exist.

## Step 2 — Receive the website files (GitHub transfer)

Designs By Dave O. transfers the repository to you:
*GitHub → this repo → Settings → Danger Zone → Transfer ownership →
enter your GitHub username/organization.* You'll get an email to accept.

After this, the files are yours; nobody else can change them.

## Step 3 — Receive the hosting (Vercel)

Simplest path — import fresh under your own account (5 minutes):

1. In **your** Vercel account: *Add New → Project → Import* the
   `give-squared` repository (visible after step 2). No build settings —
   just click Deploy.
2. In the new project: *Settings → Domains* → add `givesquared.org` and
   `www.givesquared.org`.
3. Designs By Dave O. removes those two domains from the old Vercel
   project at the same time, and the site flips to your account with no
   downtime (DNS already points at Vercel).

From then on, hosting bills (currently $0) and controls are entirely yours.

## Step 4 — The domain and email

- **Domain**: whoever manages the registrar account for givesquared.org
  should move it into Give Squared's own registrar account (every
  registrar has a transfer or account-change flow). The DNS records
  pointing at Vercel stay exactly as they are — the website is unaffected.
- **Email**: as a 501(c)(3) you qualify for **Google for Nonprofits**
  (google.com/nonprofits), which includes Google Workspace free — that
  gives you a real `info@givesquared.org` inbox in Gmail. During setup,
  Google will ask you to add MX records at your DNS host; this doesn't
  touch the website records. (Zoho Mail's free tier is a lighter
  alternative.) The site's Contact Us buttons already point at
  `info@givesquared.org`, so they start working the moment the mailbox
  exists.

## Making updates afterward

The site is one file. To change text:

1. On github.com, open your `give-squared` repository → click
   `index.html` → click the pencil icon (Edit).
2. Change the text, then **Commit changes**.
3. Vercel redeploys automatically — the live site updates in about a
   minute.

No software to install, nothing else to do. For bigger changes (new
sections, new pages, a redesign), Designs By Dave O. is happy to help —
daveo@designsbydaveo.com.
