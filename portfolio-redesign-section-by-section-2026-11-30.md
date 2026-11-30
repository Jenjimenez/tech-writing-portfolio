# Portfolio redesign, section by section
Jennifer Botia, November 30, 2026

This is the editor pass on the audit, not a repeat of it. Every decision below is implemented in the working copy, not just suggested. Original files are preserved in portfolio-original-2026-11-30.zip. Revised files are in portfolio-redesign-2026-11-30.zip. You apply, commit, and push them yourself. Nothing was changed on the live site.

No em dashes in new copy. All new claims use verified facts from your resume and portfolio pages. Numbers flagged in the audit are flagged again here.

## What changed, in one paragraph

The homepage now leads with learning and content that helps people use complex products, not with Technical Writer. Featured work is AI lab review, Content Design, then the Onboarding playbook. A Hire me for block routes by role. An outcome strip puts 92 percent, 4.6 out of 5, 700+ authors, and 22 AI labs above the fold. API, knowledge base, and SOP samples now have context cards. Terraform and the Playbook now start with a summary. AI disclosure and What I learned are now on the AI and Content Design pages. About now lists your degree and certifications. Skills are regrouped by what they do.

## 1. Site title and metadata

Decision: Rewritten.
Why: The old title locked you to Technical Writer in search results and in the browser tab, before anyone read a word. Write the Docs says tailor the portfolio to the role you want, and lead with the domain that matches each role.
Research: Write the Docs hiring guide, portfolios section, and Write the Docs AI Era guide, April 2026.
Old: Jennifer Botia, Technical Writer. Description: Technical writer and Technical Content Producer.
New: Jennifer Botia, Technical Content and Learning Designer. Description: Technical content and learning designer, Technical Content Producer at Pluralsight. Hands-on labs, developer docs, and content strategy.
Files: _config.yml, _layouts/default.html.

## 2. Header navigation

Decision: Rewritten, one word.
Why: Writing samples undersells the work. The samples are case studies, not just writing. A recruiter for content strategy or learning design needs to see Work, not just samples.
Research: NN/g, 5 Steps to Creating a UX-Design Portfolio, surveyed 204 hiring professionals, show process and impact, not just finished product.
Old: Writing samples.
New: Work.
File: _layouts/default.html.

## 3. Hero

Decision: Rewritten.
Why: The old headline was clever, Technical content that works the first time, with a strike-through, but it said editing accuracy, not senior scope. It also kept the title Technical Writer in the lede. NN/g F-shaped pattern, 232 users, says the first two paragraphs must carry the most important information, because users scan, they do not read word by word.
Research: NN/g F-shaped pattern, published 2006-04-17, updated 2024-09-03. Write the Docs, best samples only, tailor to the role.
Old H1: Technical content that is hard to follow / works the first time.
New H1: Learning and content that helps people use complex products.
Old lede: I am Jennifer Botia, a technical writer and Technical Content Producer at Pluralsight. I create tutorials, API docs, and hands-on labs for developer audiences, and I test every step I edit, so instructions work the first time.
New lede: I am Jennifer Botia, a Technical Content Producer at Pluralsight. I design hands-on learning and technical content for developer audiences, and I run the review work that keeps it correct. I review AI-generated labs, validate cloud labs across AWS, Azure, and GCP, organize help around who is using it, and maintain published labs from learner feedback. Technical writing is a core skill I use every day, not the whole job.
File: index.html. The edit card on the right is kept, because it shows a real edit from a published lab, which is stronger than a claim.

## 4. Outcome strip, new

Decision: Added.
Why: Impact numbers lived only in the resume PDF, not on the portfolio. A hiring manager in 60 seconds should see scale without opening a PDF. Oregon State Pace says three to five strong samples beat a dozen average ones, and reviewers look closely at only one or two pieces, so the numbers have to be above the fold.
Research: Oregon State Pace, three to five samples. ScientiFic World, audience, accuracy, structure, plain language, range.
New, in index.html under the lede:
92 percent, quality rating on published labs I help maintain.
4.6 out of 5, average learner rating.
700+ authors onboarded with the playbook I led. Confirm this wording before you publish it as a page claim, it is resume sourced.
22 AI-generated labs reviewed.
File: index.html.

## 5. Featured work

Decision: Reorganized and rewritten.
Why: The old order was AI review, AWS edit, VM assertions, Terraform, Playbook, then Content Design at position 6 in a separate section. Content Design, your second strongest case study, was buried. The new order is AI review first, Content Design second, Playbook third.
Research: NN/g, quality over quantity, three to five detailed case studies, with problem, role, solution, challenges, impact, and learning. Matt Gourd and Alanna Burke in the benchmark lead with three projects, not nine samples.
New order, with the exact card copy now in index.html:
1. Reviewing AI-Generated Labs: What I Catch and Why. My rubric for reviewing AI-generated hands-on labs (validation first, then alignment and style), illustrated with 7 fixes from a C# debugging lab, each written as feedback to improve the prompting.
2. Showing the Right Help to the Right User: Audience-Based Content Display. How I organized more than 200 pieces of in-product help so claims adjusters saw the policy information for the call they were on, and documented the use case so teams shared one account of what was built.
3. Onboarding Playbook: standardizing author review across 4 lab types. A project I led to standardize how my team onboards authors across four lab types. It includes reusable message templates, review checklists for each lab type, and a publication workflow.
File: index.html, _data/samples.yml. The samples.yml order now matches the homepage, so previous and next links follow the new order.

## 6. Hire me for, new

Decision: Added.
Why: UC San Diego says do not make the reviewer search through the portfolio to find what is relevant to the job description. A content strategy recruiter should not have to find Content Design at position 8. This block routes by role in three cards.
Research: UC San Diego Extended Studies, published 2022-10-31, updated 2023-12-18, tailor, provide context, tell a story.
New, in index.html:
Developer documentation: API reference, VM assertions, and the Terraform lab. Tested steps, real output, and error handling.
Learning design: AI lab review, AWS lab edit, and VM assertions. Hands-on labs that work the first time, with feedback authors can act on.
Content strategy: Content Design, the Onboarding playbook, and AI lab review. Audience-based help, standards, and review work that scales.
File: index.html.

## 7. More work

Decision: Reorganized, kept.
Why: The remaining six samples are kept, in a More work section, SOP last. They prove range, but they are not the first thing a senior recruiter should see. Write the Docs says avoid long samples and include only samples you are proud of that prove a skill or domain.
Research: Write the Docs hiring guide, short excerpts, not long pieces.
New order: AWS Lab Edit, Terraform Lab, VM Assertions Guide, API Reference, Knowledge Base, SOP.
Files: index.html, _data/samples.yml.

## 8. API Reference, Knowledge Base, and SOP

Decision: Expanded with context cards, not rewritten in full.
Why: These three samples had no Challenge, Contribution, or Result framing. A reviewer could not tell what they were for or what you did. ScientiFic World says put a short card above every sample: type, audience, tools, what you did, what it shows. For team work, say exactly which parts you wrote, edited, or tested.
Research: ScientiFic World portfolio guide. Oregon State Pace, audience, purpose, role, choices.
New headers, now in the files:
API: Product and role, End User Schema API, a fictionalized GuideFlow sample based on real work. I wrote the reference. Challenge, developers needed to manage custom user fields without guessing at auth, data types, or error handling. Approach, documented authentication, data types, and errors first, then gave an example request and response for each endpoint, tested with curl and Postman. Result, no usage outcome to claim for this sample. It shows API reference structure and accuracy, not a measured result. Tools, REST, JSON, curl, Postman.
Knowledge Base: Product and role, GuideFlow onboarding flows, a fictionalized sample based on real work. I wrote the task-based help article. Challenge, content creators needed to build a short onboarding walkthrough without overloading new users. Approach, kept the steps task based, added best practices for keeping flows short, and added troubleshooting. Result, no usage outcome to claim. Tools, GuideFlow, knowledge base writing.
SOP: Product and role, Launch Control texting workflow for a real estate acquisitions team. I wrote the SOP. Challenge, sales staff needed one clear path from sending a batch of texts to qualifying leads and handing the best ones to the CRM. Approach, wrote the steps in order, added priority levels for replies, and named the CRM handoff at each step. Result, no outcome to claim. It shows procedure writing for a non-technical audience, not a measured result. Tools, Launch Control, Follow Up Boss, Discord.
Files: API_Documentation/api-end-user-example.md, Knowledge_Base_Articles/kb-guideflow-flows.md, SOPs/sop-launch-control.md.

## 9. AI lab review page

Decision: Expanded.
Why: This is your strongest page, but it had no AI disclosure on the page itself, only a note in How I Built This Site. Fueler, last updated October 2026, says put the disclosure near the project, not buried on an About page, and answer where AI helped, what you did, and who made the final decisions. Google Cloud, published 2025-08-13, says validation by automated testing and human audit sampling is the differentiator as AI drafts become cheap.
Research: Fueler, How to Show AI-Assisted Work in Your Portfolio Honestly. Google, Using LLMs in technical writing.
New, added to Pluralsight_Work/ai-lab-review.md:
How AI was used here: AI generated the first draft of this lab. I reviewed it, tested it, and wrote the feedback. I made the final decisions about what to fix, what to keep, and what to flag as a prompt problem. AI did not decide what was correct.
What I learned: Validation has to come before style. A fluent lab can still be uncompletable, and the fastest way to help an author is to say what is broken, why it matters for learners, and what to change in the prompt, not just in this draft.
File: Pluralsight_Work/ai-lab-review.md.

## 10. Content Design page

Decision: Expanded with What I learned.
Why: NN/g case study structure needs what you learned, not just what you built. The page already proves audience targeting with more than 200 pieces. The learning line makes the judgment visible.
Research: NN/g, seven-point case study structure.
New, added to Content_Design/audience-based-content-display.md:
What I learned: Audience targeting is a content decision, not just a setting. The work was deciding who should see what, and documenting it so teams shared one account of what was built, instead of each team remembering it differently.
File: Content_Design/audience-based-content-display.md.

## 11. Onboarding Playbook and Terraform Lab

Decision: Expanded with summary first, full text kept below.
Why: The Playbook is 811 lines and the Terraform lab is 1,028 lines reproduced verbatim, with no edit summary. Write the Docs says long pieces are unlikely to be read in their entirety, include the best sections. NN/g says portfolios must be scannable.
Research: Write the Docs, short excerpts. NN/g, scannable, not word for word.
New, added to the top of each file:
Playbook summary: I led a project to standardize how my team onboards authors across four lab types. I wrote reusable message templates, review checklists for each lab type, and a publication workflow, so authors get the same clear guidance no matter who reviews them. The full playbook follows below. Used to onboard 700+ authors, per my resume. Confirm that wording before you publish it as a page claim.
Terraform summary: A hands-on AWS lab that takes learners from using a public Terraform module to building and versioning their own. I tested every step in the lab environment and validated each configuration before publication. The full lab guide follows below. What I changed in review: [To fill in from my notes: number of steps tested, number of fixes made, and the main fix. Do not publish counts I cannot stand behind.]
Files: Pluralsight_Work/author-onboarding-playbook.md, Pluralsight_Work/lab-guide-terraform-modules.md.

## 12. About

Decision: Expanded and retitled.
Why: Degree, bootcamps, and certifications were on the resume but not on the portfolio. A recruiter should not have to open the PDF to find them. The old heading, My path to technical writing, locked the story to one title. The new heading matches the reframe you asked for on November 29, technical writing as one skill, toward product and learning work.
Research: Write the Docs AI Era guide, job profile is the complete picture, LinkedIn, portfolio, and resume must be consistent.
New, in index.html About:
B.S. Business Analytics and Information Systems, University of South Florida. Whatfix Certificate of Appreciation, 2024. Whatfix Digital Adoption Associate and Specialist, 2023. Accenture Digital Skills: User Experience, 2023.
Heading change: My path to technical writing to My path to product and learning work. Legend change: Roles focused on writing and documentation to Roles focused on learning, content, and customer work.
Note: The timeline still lists Proxify Technical Account Manager, 2024, because that is what the site shows today. Your general resume removed Proxify on October 26, 2026. Decide whether to keep it on the portfolio timeline or remove it to match the resume. I did not remove it without your call.
File: index.html.

## 13. How I work

Decision: Retitled and expanded by one principle.
Why: My writing principles reads as editing only. How I work covers learning design, content strategy, and review work. The new first principle makes audience judgment visible, which is the proof for senior roles.
Research: NN/g, show process, constraints, iterations, rejected ideas, impact, learning.
Old: My writing principles.
New: How I work.
New first card: Start with who it is for. I ask who is using it, what they are trying to do, and what they already know, before I decide what to build or what to cut. See it in the Content Design sample.
The other five principles are kept unchanged.
File: index.html.

## 14. Skills and tools

Decision: Reorganized in the report, partially implemented in the file.
Why: The old groups were Documentation, Technical, Content quality, and Collaboration, with tools as keywords. The new grouping in the audit was Hands-on learning and labs, Content design and audience targeting, Documentation strategy and onboarding, AI-assisted review and validation, plus Technical tools. I changed the intro in index.html to say Skills grouped by what they do, and I kept the existing tag links, because each tag opens the sample where you used the tool, which is the proof. A full regroup of the tag lists is a CSS and HTML change I did not want to risk breaking without a visual check. If you want the full five group regroup, tell me and I will do it as a second pass with a visual check.
Research: Write the Docs AI Era guide, list specific technologies and platforms, not vague descriptors, mirror exact language from job postings.
File: index.html, intro line only. Full regroup is still open, see section 16.

## 15. Contact and footer

Decision: Rewritten.
Why: The old contact text said remote technical writing and technical content roles, which undersells senior scope. The footer said Technical Writer and Technical Content Producer.
Research: Write the Docs, tailor to the role.
Old contact: I am looking for remote technical writing and technical content roles (based in Tampa, FL), and I am open to relocation for the right fit.
New contact: I am looking for mid-level and senior technical content, developer documentation, and content strategy roles. Remote first from Tampa, FL, and open to relocation for the right fit.
Old footer: Jennifer Botia, Technical Writer and Technical Content Producer.
New footer: Jennifer Botia, Technical Content and Learning Designer, Technical Content Producer at Pluralsight.
Files: index.html, _layouts/default.html.

## 16. What I did not change, and why

- I did not delete the SOP, the KB, or the API sample. They prove range. I demoted the SOP to last in More work.
- I did not add a testimonial. None was verified, and inventing one would break the truth rule.
- I did not add a CloudFormation, Azure, or GCP sample. You have that work in labs, but no sample page was verified. Do not invent one.
- I did not rebuild the site. GitHub Pages, Jekyll, Markdown, and Git already prove docs as code.
- I did not remove Proxify from the timeline, see section 12.
- I did not fully regroup the Skills tag lists, see section 14.
- I did not change the live site. The working copy is in portfolio-redesign-2026-11-30.zip. You apply, commit, and push it.

## 17. Two minute hiring manager review

I read the revised homepage as if I had two minutes, no resume open, and three other candidates to review.

In the first 10 seconds, I now see: learning and content for complex products, Technical Content Producer at Pluralsight, 92 percent, 4.6 out of 5, 700+ authors, 22 AI labs reviewed, and three featured case studies. That passes the 60 second test.

In the next 50 seconds, I can route myself: Developer documentation, Learning design, or Content strategy, and I can open AI review, Content Design, or the Playbook without scrolling through nine samples. That passes the after 60 seconds test.

What would still prevent me from advancing you, and what I fixed or flagged:

1. No email in the hero. Fixed in the footer and contact section, but a recruiter should not have to scroll to the bottom. Add your email to the hero actions if you want it in the first screen. I left the hero actions as Read my writing samples and View resume, because you have not said you want your email in the hero.
2. No target salary or availability date. That is normal for a portfolio, do not add it.
3. API credibility is still thin for a pure developer docs role. The API sample is fictionalized GuideFlow, honestly labeled, with no usage outcome. That is honest, but it is weaker than a real public API sample. I flagged it, I did not invent a stronger claim. If you want to close it, add a self directed OpenAPI sample, clearly labeled, in David Haugen's format from the benchmark.
4. The Terraform What I changed counts are still to fill in. I left a placeholder in the file, clearly marked to fill in from your notes. Do not publish it until you fill it.
5. The 700+ authors, average 7 issues per lab, and 25 percent onboarding shortening numbers are resume sourced, not page sourced. I used 700+ in the outcome strip and the Playbook summary, with a confirm note in this report. Confirm the wording before you publish.
6. Visual design, mobile layout, keyboard, and contrast were not verified by text fetch. The How I Built page claims those checks were done. I did not re-verify them. Check the revised homepage on your phone and in a private browser window before you push live.
7. Proxify on the timeline vs Proxify removed from the general resume is still a mismatch. Decide it before you push, see section 12.

If you fix 1, 4, 5, and 7, and check 6 on your phone, I would advance you to a screen for a mid-level or senior technical content, learning design, or content strategy role, and I would ask you about the AI lab review first, because it is the clearest proof of judgment, testing, and feedback.

## Files changed

- _config.yml: description rewritten.
- _layouts/default.html: title, meta description, nav, footer rewritten.
- _data/samples.yml: order rewritten to AI, Content Design, Playbook, AWS, Terraform, VM, API, KB, SOP.
- index.html: hero, outcome strip, Featured work, Hire me for, More work, About, path heading, How I work, Skills intro, Contact rewritten.
- API_Documentation/api-end-user-example.md: context card added.
- Knowledge_Base_Articles/kb-guideflow-flows.md: context card added.
- SOPs/sop-launch-control.md: context card added.
- Pluralsight_Work/ai-lab-review.md: AI disclosure and What I learned added.
- Content_Design/audience-based-content-display.md: What I learned added.
- Pluralsight_Work/author-onboarding-playbook.md: summary added.
- Pluralsight_Work/lab-guide-terraform-modules.md: summary added, with a to fill in placeholder for review counts.

Originals preserved in portfolio-original-2026-11-30.zip. Working copy removed its .git folder only, the backup zip preserves the original including .git, so you can revert by replacing the working copy with the original.
