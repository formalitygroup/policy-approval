# PMA Global policy approval

Step-by-step approval site for the five-policy wording review (Code of Business Ethics and Conduct, CSR and Sustainability, Business Continuity and Disaster Recovery, Sustainability and Environmental, HSE Procurement and Supplier Requirements).

The whole site is `index.html`: one file, no build step, no backend.

## How it works

1. The reviewer opens the site, keeps or edits the wording for each of the 50 changed sections, and reads the full final set.
2. They approve, download the approval report (`.html`) and email it back.
3. Open the site, choose **Open a returned approval** on the start page, and load the report file. Export **Final wording (.json)** to build the policies from the templates.

Progress saves in the reviewer's browser, so they should finish on the same device.

## Hosting

Served with GitHub Pages from `main` at the repository root: https://formalitygroup.github.io/policy-approval/


