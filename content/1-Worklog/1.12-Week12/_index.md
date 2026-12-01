---
title: "Week 12 Worklog"
date: 2026-09-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Submit the Workshop by the 30/11 deadline: all personal parts (Self-Assessment, Sharing and Feedback), the site diagram matching the submitted file, each member submits the link on the FCAJ Portal.
* Release the final `v1.1.0` (admin product management, image upload, New arrivals) to prod since graders look at prod; keep the submitted diagram matching prod.
* Fix the "Frequently bought together" issue (#571) for the next release.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
|-----|------|------------|-----------------|--------------------|
| 2 | - Worked at the office <br> - Replaced the diagram image on the Proposal and 5.1 with the team's hand-drawn one <br> - **Released `v1.1.0` to prod:** <br>&emsp; + Cut `release/v1.1.0`, staging green <br>&emsp; + PR #584, tag, deploy (Hoàng approved) <br>&emsp; + Checked prod <br> - Merged 3 Dependabot PRs <br> - Self-Assessment, Feedback and phone number on the site <br> - Checked Nhân's diagram with the image bucket, replaced the submission file and site images <br> - **Submitted the Workshop on the FCAJ Portal** <br> - Resubmitted the FCAJ Submission (attempt 2 of 3) with the new diagram | 30/11/2026 | 30/11/2026 | [Amazon S3 presigned POST](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-HTTPPOSTConstructPolicy.html) <br> [GitHub deployment environments](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment) |
| 3 | - Renamed the project to Black Magic across the report (Hoàng's suggestion) <br> - Added the class FCAJ - FPT - Season 4 and a profile photo to the first page | 01/12/2026 | 01/12/2026 | [Hugo content organization](https://gohugo.io/content-management/organization/) |

### Work details:

#### Monday (30/11/2026)

* **Worked at the office.**
* **Checked the site against the Workshop submission notice:** Proposal, Blogs, Events, Workshop and Worklog weeks 1–11 were complete; Self-Assessment and Feedback still said "updating", the phone number was missing from the first page, and week 12 was empty. The diagram image on the Proposal and 5.1 was still the AI version of 23/11: replaced it with Nhân's hand-drawn version of 28/11 (rendered from the `.drawio` file with the diagrams.net viewer, content unchanged), changed the caption to "drawn by the team in draw.io, checked against the CDK code", and split steps 9–11 in 5.1 to match the diagram numbers.
* **Event proof on the Portal:** of the dates offered, only 26/09 matches a recorded event (FCAJ Buildrathon 2026 Kickoff); 29/09 and 02/10 are not Saturdays so they are not listed; chose 26/09 with a link to event 1.
* **Final build to prod:** Hoàng asked about pushing dev to prod; the first suggestion was to keep `v1.0.1` because prod must match the submitted diagram, but graders look at the final build on prod, so An decided to release `v1.1.0` today.
  * Cut `release/v1.1.0` from `develop` and merged `main`; staging deploy green (smoke 6/6, E2E 51/51); staging returned 200 for the new pages and 401 for the admin API without a token.
  * PR #584 into `main` (approved and merged by Hoàng, `ce0933b`), tag `v1.1.0`, Hoàng approved the `production` environment; deploy green, smoke 6/6.
  * Prod checks: the web matches the staging build; `/new-arrivals`, `/image-credits`, `/admin/products` and product images return 200; admin API without a token 401; WAF 403; the Logitech mouse still has 39 in stock with the same price (the seed did not overwrite real data).
  * Before the approval, merged 3 Dependabot PRs (#581, #582, #583) into `develop`, dev deploy green; the release branch was not touched.
* **The diagram must match the new prod:** `v1.1.0` adds an S3 image bucket, a CloudFront `/product-images/*` behavior and the admin product Lambda, which the submitted diagram does not have. No AI drawing on the main diagram (FCAJ rules, mentor feedback; cells inserted by code keep IDs unlike draw.io's); sent Nhân 6 steps to add them by hand in draw.io, then the `.xml` is resubmitted (attempt 2 of 3).
* **Personal parts of the report:** prepared a Self-Assessment form following the template layout on Hoàng's site (12 criteria marked Good, Fair, Average, and Areas for Improvement) with evidence hints; An marked and wrote it himself, Claude only fixed spelling, translated it to English and published it. Published An's Sharing and Feedback and added the phone number to the first page.
* **Diagram with the image bucket (drawn by Nhân by hand):** checked the new file: 238/240 cells have draw.io-generated IDs (the other 2 are the root cells `0`, `1`); it has the second S3 icon "Product images, OAC", the CloudFront arrow `/product-images/*, OAC`, the `catalog-admin` box linked to the bucket with "Presigned POST", the browser arrow "Upload image (presigned POST)", and the extra sentence at the end of step 2 (no renumbering); a fresh render shows nothing overlapping. Replaced `black-magic-architecture.xml` (the 28/11 version archived) and the diagram image on the Proposal and 5.1; the summary and 5.1 now describe the image upload in step 2, `catalog-admin` in step 5, `v1.1.0` under releases, and no longer say "released after grading" under future work. Asked Hoàng and Nhân to copy the Proposal and 5.1 again.
* **Submitted the Workshop on the FCAJ Portal:** name "Black Magic: Serverless e-commerce with AI product recommendations on AWS", report site link, prod link, repo, Event Proof dated 26/09; period 14/09–14/12/2026; Category "Certification Prep" because this term is FPT University's OJT, which needs the certificate. Status Pending Review.
* **Resubmitted the FCAJ Submission (attempt 2 of 3):** `black-magic-summary.md` and `black-magic-architecture.xml` of 30/11, the diagram with the image bucket, matching prod `v1.1.0`; 1 spare attempt left.

#### Tuesday (01/12/2026)

* **Renamed the project to Black Magic across the report** (Hoàng's suggestion; the team name on the Portal is Black Magic): wrote a script that changes only prose and leaves code blocks, `code`, URLs and link targets, file names, and places that name the repo ("repo shop-ai") untouched; 68 changes in 35 files (Worklog, Proposal, Blogs, Events, Workshop 5.1–5.7, Self-Assessment). Fixed 2 duplicates created by the rename ("Black Magic (Black Magic)"). Kept `shop-ai` in repo links, commands such as `cd shop-ai/data`, stack names and image file names, since changing them would break links or commands. Asked Hoàng to copy the team parts again.
* **First page:** added the line "Class: FCAJ - FPT - Season 4" under Major and a profile photo (resized to 360×479, 20 KB) under the Student Information heading; checked on GitHub Pages that it shows. The photo is personal, so Hoàng and Nhân do not copy it.

### Week 12 Achievements:

* **`v1.1.0` on prod on 30/11:** admin product management, image upload, demo product images, New arrivals page, new logo.
* The report has all 7 template parts; the site diagram is the team's hand-drawn version.
* **Workshop submitted on the FCAJ Portal on 30/11**; the diagram now has the image bucket and matches prod `v1.1.0`.
* **FCAJ Submission resubmitted (attempt 2 of 3)** with the diagram and summary matching prod `v1.1.0`.
* Remaining: Hoàng and Nhân copy the team parts and submit their links, fix #571.
