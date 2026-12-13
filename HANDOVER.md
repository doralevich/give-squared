# Give Squared — Website Handover Runbook

Goal: Give Squared owns everything (files, hosting, domain, email) behind
**one email login**, with zero technical work on their end. Designs By
Dave O. performs all steps below, then hands the client the filled-in
credentials sheet at the bottom. The client never edits code — text
changes go through DBDO (or anyone they choose later).

Running cost after handover: **$0/month** (domain renewal ~$12/yr at the
registrar is the only recurring cost).

## Steps (DBDO performs all of these)

### 1. Create the organization's master email login
Create a Google account in the org's name (e.g. `givesquared.site@gmail.com`),
or use an email address the client already has if they prefer. This one
login is the recovery address and username for everything below. Choose a
strong password; it goes on the credentials sheet.

### 2. Create the org's GitHub account
Sign up at github.com with the master email (username e.g. `givesquared`).
This account will hold the website files.

### 3. Transfer the repository
From the current repo: *Settings → Danger Zone → Transfer ownership →*
`givesquared`. Accept the transfer email from the org's GitHub account.

### 4. Create the org's Vercel account and deploy
At vercel.com, sign up with **"Continue with GitHub"** as the org's GitHub
account (no separate password to track — Vercel login *is* the GitHub
login). Then *Add New → Project → Import* `give-squared` → Deploy.

### 5. Move the domains
- In the **new** Vercel project: *Settings → Domains* → add
  `givesquared.org` and `www.givesquared.org`.
- In the **old** DBDO Vercel project: remove both domains.
- DNS already points at Vercel, so the site flips with no downtime.
- At the registrar, move the givesquared.org registration into an account
  under the master email (or update the account's email/owner details).

### 6. Set up the contact email (forwarding — simplest)
At the registrar (or DNS host), turn on **email forwarding**:
`info@givesquared.org` → the inbox the client actually reads. Most
registrars include this free. The site's Contact buttons already point at
`info@givesquared.org`, so they start working immediately.
*(Optional upgrade later: Google for Nonprofits gives a 501(c)(3) free
Google Workspace — a real info@ inbox — but forwarding is the right
starting point for this client.)*

### 7. Fill in the credentials sheet and hand it over
Print or hand it over privately — don't email passwords.

---

## Credentials sheet (fill in and deliver)

**GIVE SQUARED — YOUR WEBSITE KEYS**

Your website givesquared.org runs itself and costs nothing per month.
You don't need to log in to anything for it to keep working. Keep this
sheet somewhere safe — it's the ownership paperwork for your website.

| What | Where | Login |
| --- | --- | --- |
| Master email (owns everything) | google.com | email: ______________ / password: ______________ |
| Website files | github.com | username: ______________ / password: ______________ |
| Website hosting | vercel.com | click "Continue with GitHub" — same login as above |
| Domain name (renews ~$12/yr) | ______________ (registrar) | username: ______________ / password: ______________ |
| Contact email | info@givesquared.org forwards to: ______________ | managed at the registrar above |

**Want to change something on the site?** Email the new wording to
daveo@designsbydaveo.com and it'll be live usually the same day. Any web
person you ever hire can also make changes with the logins above — that's
what owning it means.
