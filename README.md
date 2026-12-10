# PMA Global policy approval

Step-by-step approval site for the five-policy wording review (Code of Business Ethics and Conduct, CSR and Sustainability, Business Continuity and Disaster Recovery, Sustainability and Environmental, HSE Procurement and Supplier Requirements).

The whole site is `index.html`: one file, no build step, no backend.

## How it works

1. The reviewer opens the site, keeps or edits the wording for each of the 50 changed sections, reads the full final set and approves.
2. Every change saves to Supabase as they go. They can continue on another device with the link on the start page.
3. Open the site, choose **Responses** at the bottom of the start page, enter the passcode, and open a response. Export **Final wording (.json)** to build the policies from the templates.

## Saving

`config.js` holds the Supabase Project URL and publishable key. The database setup (table and three functions) is in the setup SQL kept outside this repo, because it contains the responses passcode.

With `config.js` left empty, the site saves in the reviewer's browser only, and they send back a downloaded report instead.

## Hosting

Served with GitHub Pages from `main` at the repository root: https://formalitygroup.github.io/policy-approval/


