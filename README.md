# Islamia College alumni portal (proposal)

A proposal by the Web Developers Society (WDS) at Islamia College Peshawar: a website where graduates of the college sign in, say what they are doing now, and find each other. Only verified alumni can see the directory.

**Status:** research and approval. Nothing is built yet. The portal will hold real people's data, so **no real alumni data goes anywhere until the college approves the plan** and the security review is done.

## How other universities do it (research, December 2026)

- **Who owns the data:** the university's alumni office. Students and societies build and help, but the college must own and approve the data. Islamia College has a Senior Alumni Association with an executive committee and chapters, but we found no online portal for it.
- **Directory data comes from the alumni themselves.** The University of Michigan allows alumni directories only with the alum's written consent, and the data must be given by the alum, not copied from student records. Other universities (Buffalo, Northeastern) list alumni unless they opt out, fully or field by field. We choose opt-in.
- **Checking that someone really graduated:** universities match the sign-up against their records. Montclair State asks for last name, class year and an alumni ID. Swarthmore and Maryland check by hand, in 2 to 3 working days. Virginia approves automatically when the email address matches the one on file.
- **Features of ready-made platforms** (Graduway, Hivebrite, PeopleGrove, Almabase): directory and profiles, groups and chapters, events, jobs, mentoring, news, fundraising. They are paid products.
- **Pakistan:** LUMS runs an alumni portal and a separate degree verification site. HEC asks universities to report their graduates' employment status, and names alumni offices and graduate surveys as ways to collect it. A portal with counts by batch can help the college with that.
- **Law:** Pakistan's Personal Data Protection Bill was still not enacted in late 2026; the Prevention of Electronic Crimes Act 2016 applies. We follow good practice anyway: consent, only the data we need, people can see, change and delete their data.

Sources: [Michigan](https://teamdynamix.umich.edu/TDClient/111/Portal/KB/ArticleDet?ID=7248), [Buffalo](https://www.buffalo.edu/alumni/about-us/privacy-policy.html), [Northeastern](https://alumni.northeastern.edu/en/privacy), [Montclair](https://inside.montclair.edu/alumni/montclairconnect), [Swarthmore](https://www.swarthmore.edu/alumni-resources-events/how-to-access-online-community), [Maryland](https://alumni.umd.edu/networks/alumni-directory), [Virginia](https://alumni.virginia.edu/?p=28769), [LUMS alumni](https://alumni.lums.edu.pk), [LUMS verification](https://verification.lums.edu.pk/), [HEC graduate employment FAQ](https://www.hec.gov.pk/english/universities/hes/Pages/empgrad_faqs.aspx), [platform comparison (vendor blog)](https://gravyty.com/blog/graduway-vs-almabase-vs-hivebrite-alumni-platforms/), [Islamia College alumni association (The News)](https://thenews.com.pk/print/1206724-islamia-college-alumni-to-hold-general-body-meeting-in-nov), [data protection in Pakistan (Chambers 2026)](https://practiceguides.chambers.com/practice-guides/data-protection-privacy-2026/pakistan).

## First version

1. Sign up and ask to be verified. A verifier checks the request against college records.
2. A profile: degree, department, batch, and what you do now (work or study, city, field).
3. Privacy settings for every field. Nothing is public. By default, only verified alumni see a profile.
4. Search the directory by batch, department, city and field.
5. Delete your account, or download your data, at any time.
6. Counts for the college (for example: how many graduates of a batch are working), never names.

Later: mentoring, jobs, events.

## How the work is organised

- **Tasks** are the [issues](https://github.com/wds-icp/alumni-portal/issues). Each has a role label and a milestone. Each says which tasks must be finished first ("Needs first").
- **Milestones**, in order: 1. Research and approval, 2. Rules and data, 3. Design, 4. Foundations, 5. First version, 6. Security and pilot, 7. Launch and run, Later.
- **Project board:** https://github.com/users/wds-icp/projects/4
- **To take a task**, comment "I'll take this" on the issue. A lead assigns you.

## Rules

- **No real alumni data** in this repository, in issues, in screenshots or in test data. Use made-up people.
- **Opt-in only.** Every field has a visibility setting. Nothing is public by default.
- **Collect as little as possible.** Never CNIC numbers. A roll or registration number is used only to verify and is deleted after the decision.
- **Do not write your own login or password code.** Use a well-known library.
- **The college owns the data.** The society builds the software.
