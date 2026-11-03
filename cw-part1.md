# TuJu Ethical Review – Part 1 

**COMP3041 Professional Ethics – Group O**

| Name | StudentID |
| --- | --- |
| Sophie Tejasukmana Onuki | 20718618 |
| Xin Nie Yew | 20615031 |
| Zhi Jian Tsen | 20703544 |
| Shajalal Mosharof | 20573337 |
| Raihan Harris Mohammad | 20590948 |

---

## 1. System Selection and Novelty

Our group will review **TuJu**, a highway navigation app launched in November 2025 by the Malaysian Highway Authority (Lembaga Lebuhraya Malaysia, LLM) with Prosignal Consortium Sdn Bhd. TuJu provides navigation built on Google mapping data, live toll and traffic information, images from LLM's 33 highway CCTV cameras and an SOS assistance screen (Carz Automedia, 2025; Bernama, 2026). Its Privacy Policy also describes e-wallet toll payments (TuJu, 2023a).

We shortlisted eleven Malaysian apps. We set aside UNM’s attendance app, Instatt, because we expected many groups to choose it, then ranked the rest based on ethical relevance, hands-on access and novelty. TuJu meets all three conditions in the coursework brief. It is real and usable, being free on both app stores, and every member used it hands-on. It is also small and local: it serves Malaysian highways only, is under a year old, and our Google Scholar searches found no academic studies of it, while the module convenor agreed it is an interesting case. Finally, it is ethically relevant, as it collects precise location and identity-linked data, shows CCTV images of road users and describes sharing data with a government body.

Our personal reason for choosing TuJu is that it sits where government endorsement meets immature software. A deputy minister encouraged highway users to use it during festive travel (Bernama, 2026), yet our walkthrough found frozen camera feeds and unclear privacy controls. Its public-private ownership also blurs who is accountable, which we expect to test the limits of the SE Code.

## 2. Preliminary Investigation

We combined five methods so that each issue rests on first-hand evidence rather than literature alone (Table 1). Testing was carried out primarily on TuJu version 1.5.5 for iOS, starting from a fresh install with no existing account.

**Table 1. Investigation methods**

| Method | What we did | Issues informed |
| --- | --- | --- |
| Hands-on walkthrough | Registration and sign-in routes, Traffic Cam, Traffic Info, SOS assistance, account settings | 1–4 |
| Permission audit | Checked iOS location and tracking settings; refused location access and observed the response | 2, 3 |
| Policy analysis | Privacy Policy, Terms & Conditions, Account Deletion Policy, official website | 1–4 |
| Store declaration review | App Store privacy label and its "manage your privacy choices" link | 2, 3 |
| Dark-pattern check | Consent screen, privacy-choice routes and deletion flow, checked against Gray et al.'s (2018) taxonomy | 2, 4 |

We did not inspect source code, network traffic or backend systems, so our findings describe observed behaviour and declared practices, not proven misuse. All screenshots are redacted. The investigation also found good practice: Apple sign-in lets users hide their email, refusing location access is clearly explained, and the Deletion Policy states a timeline with an optional reason for leaving.

## 3. Ethical Issues and Literature Review

Each issue is linked to a feature we observed, followed by a thematic review of research on comparable systems, since we found no papers on TuJu itself.

### 3.1 Issue 1: Privacy and Security of the Real-Time Traffic CCTV Feed

TuJu's Traffic Cam feature shows images from LLM's highway CCTV cameras to anyone using the app. These images show vehicles and potentially identifiable number plates or occupants, none of whom have agreed to appear in a public app. Users can capture the feed with their phone's built-in screenshot or screen-recording tools, and nothing in the app prevents or discourages this. During testing, one feed stayed frozen at the same timestamp (26 October 2026, 05:42:57) after we navigated away and returned, with no warning that it might be outdated (Figures 1 and 2). We found no statement of the feature's privacy risks in TuJu's Privacy Policy, Terms & Conditions or official website.

<img src="images/fig1.png" alt="Figure 1: Traffic Cam feed frozen at 26/10/2026 05:42:57" width="450">

*Figure 1: Traffic Cam feed frozen at 26/10/2026 05:42:57*

<img src="images/fig2.png" alt="Figure 2: Traffic Cam camera list or selection screen" width="250">

*Figure 2: Traffic Cam camera list or selection screen*

A common defence of road cameras is that drivers on a public highway have no expectation of privacy. Woods (2017) rejects this. Analysing number-plate recognition cameras, she argues that people keep a right to privacy in public spaces because their movements reveal where they go, and that such systems need a clear legal basis and safeguards to be proportionate. Nissenbaum's (2010) contextual integrity framework explains why TuJu goes further than ordinary CCTV: footage collected for traffic management now flows to any member of the public, a context with very different norms.

Studies of identifiable video raise similar concerns. Golann et al. (2026) study social-science video rather than surveillance, but face the same problem: footage reveals identities and unexpected personal behaviour. They warn against assuming that public availability removes ethical concerns, and recommend restricted access, such as viewing remotely without downloading. Where Woods sets out legal principles, Golann et al. give concrete safeguards, none of which TuJu applies. Both point towards a less intrusive design: alerting users to heavy traffic instead of showing camera images.

### 3.2 Issue 2: Informed Consent and Meaningful Choice over Secondary Data Uses

TuJu bundles consent for essential navigation with consent for secondary uses such as advertising, analytics and government analysis. Its first-launch screen offers Google, Apple and email sign-in, with no guest option and no visible link to the Privacy Policy or Terms. After Apple sign-in, a &quot;User Tracking Permission&quot; screen listed fifteen data categories, including precise location, financial information and advertising data, and said data may be shared with a Malaysian government body for road-user analysis. Its only control was a **Continue** button. The App Store label declares data used for third-party advertising, marketing, analytics and personalisation, all "linked to identity", and its "manage your privacy choices" link opens the Deletion Policy rather than any preferences. The consent mechanism therefore offers acknowledgement rather than choice (Table 2).

**Table 2. Screenshot evidence for Issue 2**

| Screenshot | Description |
| --- | --- |
| <img src="images/fig3.png" alt="First-launch screen" width="200"> | First-launch screen offering Google, Apple and email sign-in, with no guest option and no link to the Privacy Policy or Terms. |
| <img src="images/fig4.png" alt="User Tracking Permission screen" width="200"> | "User Tracking Permission" screen listing fifteen data categories, with only a Continue button and no way to refuse. |
| <img src="images/fig5.png" alt="App Store privacy label" width="200"> | App Store privacy label declaring data used for advertising, analytics and personalisation, all linked to identity. |

This problem runs deeper than one app. Solove (2013) argues that "privacy self-management" fails because people cannot realistically judge the downstream consequences of agreeing to data collection. McDonald and Cranor (2008) support this, estimating that reading every privacy policy a person encounters would take about 200 hours a year. TuJu adds to that burden by hiding its policies until after registration.

Where Solove sees a structural problem, HCI research shows that design makes it measurably worse. Utz et al. (2019) found that the placement and framing of consent notices strongly affected acceptance. Nouwens et al. (2020) found that removing a "reject all" option from the first screen raised consent by over 20 percentage points, and Gray et al. (2018) classify such designs as dark patterns. Kollnig et al. (2022) add that iOS privacy labels do not always match apps' actual behaviour, so TuJu's declarations cannot be taken at face value. Most of this research studies the EU's GDPR. Malaysia's Personal Data Protection Act 2010, or PDPA (Malaysia, 2010), has a comparable Notice and Choice Principle (s.7) but does not apply to the Federal and State Governments (s.3), which complicates protection for data shared with a government body.

### 3.3 Issue 3: Data Minimisation and Retention

TuJu collects personal and location data beyond what navigation evidently requires, without stating how long it keeps it. Email registration makes full name, email, phone number and password mandatory, with the phone field fixed to a Malaysian prefix and no reason given for collecting the name or phone number. Apple sign-in with Hide My Email reached the map without asking for a phone number, which suggests it is not technically necessary. Precise Location was on by default, and TuJu's location explanation says location data is retained for analytics without stating a period. The Privacy Policy describes collecting navigation routes, claims shared location data is "anonymised and aggregated" without explaining how, and gives no routine retention periods (Table 3; Figure 3).

**Table 3. Screenshot evidence for Issue 3**

| Screenshot | Description |
| --- | --- |
| <img src="images/fig6.png" alt="Email registration form" width="200"> | Email registration form making full name, email, phone number and password mandatory, with the phone field fixed to the "MY" prefix. |
| <img src="images/fig7.png" alt="Location permission explanation" width="200"> | Location permission explanation stating that location data is retained for analytics, with no retention period given. |
| <img src="images/fig13.png" alt="Privacy Policy sections 1 and 2" width="200"> | Privacy Policy sections 1–2, listing navigation routes as collected usage data and open-ended purposes "including but not limited to" personalisation and behaviour analysis, with no retention period. |
| <img src="images/fig14.png" alt="Privacy Policy section 2: How We Use Your Information" width="200"> | Privacy Policy section 2, "How We Use Your Information", listing open-ended purposes "including but not limited to" personalisation and behaviour analysis. |

<img src="images/fig8.png" alt="Figure 3: Privacy Policy sections on data collection and sharing" width="450">

*Figure 3: Privacy Policy sections on data collection and sharing*

Location data is especially revealing. De Montjoye et al. (2013) showed that four spatio-temporal points were enough to uniquely identify 95% of individuals in a mobility dataset of 1.5 million people. Golle and Partridge (2009) found that home and work locations alone identify many people, and Ohm (2010) argues that anonymisation repeatedly fails to deliver the protection it promises. Route histories contain exactly these patterns, which contradicts the assumption in TuJu's policy, common across the industry, that anonymised and aggregated location data is safe.

Retention makes this risk grow over time. Solove's (2006) taxonomy of privacy treats aggregation, the combining of harmless data points into a revealing profile, as a harm in itself. Accumulated routes can reveal routines, workplaces and places of worship, and the profile grows the longer data is kept, so retention and harm are directly linked. The PDPA reflects this in its Retention Principle (s.10), which forbids keeping data longer than its purpose requires. The literature explains why this norm exists; the law shows it is widely accepted rather than aspirational.

### 3.4 Issue 4: User Control and the Right to Deletion

TuJu offers a "Delete account" button and a published Deletion Policy describing a 30-day "soft deletion" period followed by permanent deletion (TuJu, 2023b). However, users who sign in with Google or Apple never create a TuJu password, yet the deletion form asks for a password and password confirmation, with no alternative verification method or explanation. The deletion guidance is also reached through a Settings item labelled "Data Security", which does not signal what it opens. The policy does not say whether copies held by third-party service providers are deleted too (Table 4).

**Table 4. Screenshot evidence for Issue 4**

| Screenshot | Description |
| --- | --- |
| <img src="images/fig9.png" alt="Account page with Delete account option" width="200"> | Account page showing the Delete account option (personal details redacted). |
| <img src="images/fig10.png" alt="Password-only deletion form" width="200"> | Deletion form asking for a password after Google sign-in, although social sign-in users never create one. |
| <img src="images/fig11.png" alt="Deletion Policy" width="200"> | Deletion Policy describing the 30-day soft deletion period before permanent deletion. |

In European law, Article 17 of the GDPR (European Union, 2016) makes erasure an individual right. Ausloos (2020) argues that this right gives consent its meaning, since consent that can never be withdrawn is not a real choice. Mayer-Schönberger (2009) adds that digital memory removes the natural "forgetting" that once protected people from their past, and location history is a clear example. Malaysia's PDPA is weaker: it grants rights of access (s.30) and correction (s.34), and its 2024 amendments (Malaysia, 2024) added data portability, but there is no general right to erasure. TuJu therefore sits in a gap where deletion depends on its operators' voluntary policy, which is exactly where engineers' choices matter most.

Even where deletion rights exist, they often fail in practice. Habib et al. (2019) audited 150 websites and found deletion options were often missing, buried in policies or available only by email. Their follow-up user study described finding them as a "scavenger hunt", and many participants gave up (Habib et al., 2020). This extends Solove's (2013) critique of privacy self-management to the end of the data lifecycle. Others argue the friction is deliberate: Gray et al. (2018) classify "obstruction" as a dark pattern, and Mathur et al. (2019) found dark patterns across 11,000 shopping sites. The two strands disagree on intent, neglect versus design. Comparing how easy it is to sign up with how easy it is to delete will help us judge which applies to TuJu.

## 4. Ethical Framework Proposal

Together, the four issues share one root: users have little say over their data, whether over who can see them (Issue 1), what they agreed to (Issue 2), how much is kept (Issue 3) or whether they can take it back (Issue 4). Because a government body and a private consortium run TuJu jointly, responsibility for each is unclear, which shapes the framework below.

### 4.1 SE Code clauses

Table 5 maps each issue to the SE Code clauses it engages.

**Table 5. SE Code clauses applied to each issue (ACM/IEEE-CS Joint Task Force, 1999)**

| Issue | Clauses | Why they apply |
| --- | --- | --- |
| 1. CCTV feed | 1.03, 1.04, 3.10 | The feature diminishes road users' privacy (1.03); its risks are not disclosed in any public document (1.04); stale footage shown without warning suggests inadequate testing (3.10). |
| 2. Consent | 3.12, 1.03, 1.06, 1.02 | Bundled consent removes users' ability to protect their privacy (3.12, 1.03); a "privacy choices" link that leads only to deletion guidance misrepresents the control available (1.06); government analysis and individual privacy must be balanced (1.02). |
| 3. Minimisation | 3.12, 3.13, 2.05, 1.07 | Unexplained mandatory data and open-ended retention (3.12); analytics retention stretches the authorisation given for navigation (3.13); longer retention enlarges the impact of any breach (2.05); the fixed &quot;MY&quot; prefix may exclude foreign users (1.07). |
| 4. Deletion | 1.03, 3.12, 3.13, 2.05 | A deletion barrier for social sign-in users diminishes privacy (1.03, 3.12); data kept after a user tries to leave is used beyond its authorisation (3.13); undeleted third-party copies weaken confidentiality (2.05). |

### 4.2 Ethical theories

We will use two theories, chosen because TuJu's issues take two different forms.

**Utilitarianism** (Mill, 1863) suits TuJu because it is public infrastructure: its benefits, such as smoother traffic and faster emergency response, are collective, while its privacy costs are spread across many people. It lets us weigh these against low-probability, high-impact harms such as a breach exposing millions of journeys, and rule utilitarianism supports data minimisation (Issue 3) as a general rule. However, utilitarian reasoning becomes unreliable when harms are hard to quantify or fall on vulnerable groups, so it needs rights-based limits.

**Kantian deontology** (Kant, 1785/1998) provides those limits. It suits the issues about consent and autonomy, which cannot be traded for aggregate gain. A Continue-only consent screen (Issue 2), a deletion route some users cannot easily complete (Issue 4) and CCTV images of road users who never agreed to appear (Issue 1) all risk treating people merely as means to the operators' ends.

The theories may disagree, which is useful for analysis. On Issue 1, a utilitarian may accept limited privacy loss for better traffic management, whereas a deontologist objects to exposing road users without consent. On Issue 2, utilitarianism may justify anonymised traffic analysis but not identity-linked advertising, which mainly benefits the operators.

### 4.3 Where the SE Code is insufficient

We expect the Code to be insufficient for Issue 2. TuJu's Terms name LLM and Prosignal Consortium as joint operators (TuJu, 2026; Figure 4), so decisions about sharing data with government bodies or advertisers lie largely outside the engineers' control. Clauses 1.02 and 3.12 also pull in opposite directions: road-user analysis may serve the public good while weakening individual privacy, and the Code names both duties without ranking them.

<img src="images/fig12.png" alt="Figure 4: TuJu Terms and Conditions naming LLM and Prosignal Consortium as joint operators" width="450">

Figure 4: TuJu Terms & Conditions naming LLM and Prosignal Consortium as joint operators
**Issues 1 and 4** show similar gaps: the Code sets no boundary between public security and privacy, and it is silent on deletion rights, which the operators' policy decides. Here too, the theories are needed to reach a judgement.

## 5. Conclusion

TuJu is a government-endorsed app released while still at an early stage, and our investigation shows that its ethical problems go beyond visible bugs. Road users appear in public camera feeds without consent, users accept bundled data uses with no real choice, personal and location data is collected and kept without clear limits, and some users cannot easily delete their accounts. These four issues share one root: users have little control over their data, and TuJu's public-private ownership leaves it unclear who is responsible.

The process also changed how we see our own future roles. As computer science students, we had treated defaults, consent screens and deletion forms as interface details. TuJu showed us that these small design choices decide how much control users have, and that an engineer who builds a Continue-only screen shares responsibility for it, even if the decision came from above. We also became aware of the limits of our own evidence: we can observe what TuJu shows users, but not what happens to their data afterwards. This makes us cautious about our conclusions, and it is why Part 2 must test our findings more systematically.

In Part 2, we will strengthen this evidence by repeating our tests across days and devices, comparing Android with iOS and analysing app store reviews. We will then identify the stakeholders affected by each issue, including road users who never use the app, assess where TuJu meets, partly meets or breaks each SE Code clause, apply both theories to the same dilemma, and propose recommendations grounded in that analysis.

## References

<div style="padding-left: 2em; text-indent: -2em;">

ACM/IEEE-CS Joint Task Force (1999) *Software Engineering Code of Ethics and Professional Practice (Version 5.2)*. New York: ACM. Available at: <https://www.acm.org/code-of-ethics/software-engineering-code> (Accessed: 28 October 2026).

Ausloos, J. (2020) *The Right to Erasure in EU Data Protection Law: From Individual Rights to Effective Protection*. Oxford: Oxford University Press.

Bernama (2026) 'Highway users urged to use TuJu app during Aidilfitri to avoid congestion', *Bernama*, 13 March. Available at: <https://bernama.com/en/news.php?id=2534174> (Accessed: 28 October 2026).

Carz Automedia (2025) 'TuJu app goes live with real-time traffic, toll and emergency tools', *Carz Automedia Malaysia*, November. Available at: <https://carz.com.my/2025/11/tuju-app-goes-live-with-real-time-traffic-toll-and-emergency-tools> (Accessed: 1 November 2026).

de Montjoye, Y.-A., Hidalgo, C.A., Verleysen, M. and Blondel, V.D. (2013) 'Unique in the crowd: The privacy bounds of human mobility', *Scientific Reports*, 3, 1376.

European Union (2016) *Regulation (EU) 2016/679 (General Data Protection Regulation)*, Article 17.

Golann, J.W., Bougher, L., Hall, R. and Espenshade, T.J. (2026) 'Sharing big video data: Ethics, methods, and technology', *Sociological Methods & Research*, 55(1), pp. 340–372. doi:10.1177/00491241241277524.

Golle, P. and Partridge, K. (2009) 'On the anonymity of home/work location pairs', in *Pervasive Computing: Pervasive 2009*. Lecture Notes in Computer Science, 5538. Berlin: Springer, pp. 390–397.

Gray, C.M., Kou, Y., Battles, B., Hoggatt, J. and Toombs, A.L. (2018) 'The dark (patterns) side of UX design', in *Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems*. New York: ACM, Paper 534, pp. 1–14. doi:10.1145/3173574.3174108.

Habib, H. et al. (2019) 'An empirical analysis of data deletion and opt-out choices on 150 websites', in *Fifteenth Symposium on Usable Privacy and Security (SOUPS 2019)*. Santa Clara, CA: USENIX, pp. 387–406.

Habib, H. et al. (2020) '"It's a scavenger hunt": Usability of websites' opt-out and data deletion choices', in *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems*. New York: ACM, pp. 1–12. doi:10.1145/3313831.3376511.

Kant, I. (1998) *Groundwork of the Metaphysics of Morals*. Translated by M. Gregor. Cambridge: Cambridge University Press. (Originally published 1785).

Kollnig, K., Shuba, A., Van Kleek, M., Binns, R. and Shadbolt, N. (2022) 'Goodbye tracking? Impact of iOS App Tracking Transparency and privacy labels', in *Proceedings of the 2022 ACM Conference on Fairness, Accountability, and Transparency (FAccT)*. New York: ACM, pp. 508–520. doi:10.1145/3531146.3533116.

Malaysia (2010) *Personal Data Protection Act 2010 (Act 709)*.

Malaysia (2024) *Personal Data Protection (Amendment) Act 2024 (Act A1727)*.

Mathur, A. et al. (2019) 'Dark patterns at scale: Findings from a crawl of 11K shopping websites', *Proceedings of the ACM on Human-Computer Interaction*, 3(CSCW), Article 81, pp. 1–32. doi:10.1145/3359183.

Mayer-Schönberger, V. (2009) *Delete: The Virtue of Forgetting in the Digital Age*. Princeton: Princeton University Press.

McDonald, A.M. and Cranor, L.F. (2008) 'The cost of reading privacy policies', *I/S: A Journal of Law and Policy for the Information Society*, 4(3), pp. 543–568.

Mill, J.S. (1863) *Utilitarianism*. London: Parker, Son, and Bourn.

Nissenbaum, H. (2010) *Privacy in Context: Technology, Policy, and the Integrity of Social Life*. Stanford: Stanford University Press.

Nouwens, M., Liccardi, I., Veale, M., Karger, D. and Kagal, L. (2020) 'Dark patterns after the GDPR: Scraping consent pop-ups and demonstrating their influence', in *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems*. New York: ACM, Paper 194. doi:10.1145/3313831.3376321.

Ohm, P. (2010) 'Broken promises of privacy: Responding to the surprising failure of anonymization', *UCLA Law Review*, 57, pp. 1701–1777.

Solove, D.J. (2006) 'A taxonomy of privacy', *University of Pennsylvania Law Review*, 154(3), pp. 477–564.

Solove, D.J. (2013) 'Privacy self-management and the consent dilemma', *Harvard Law Review*, 126(7), pp. 1880–1903.

TuJu (2023a) *Privacy Policy*. Available at: <https://www.tuju.my/policy/privacy> (Accessed: 27 October 2026).

TuJu (2023b) *Account Deletion Policy*. Available at: https://www.tuju.my/policy/deletion (Accessed: 1 November 2026).

TuJu (2026) *Terms & Conditions*. Available at: <https://www.tuju.my/policy/terms> (Accessed: 29 October 2026).

Utz, C., Degeling, M., Fahl, S., Schaub, F. and Holz, T. (2019) '(Un)informed consent: Studying GDPR consent notices in the field', in *Proceedings of the 2019 ACM SIGSAC Conference on Computer and Communications Security (CCS)*. New York: ACM, pp. 973–990.

Woods, L. (2017) 'Automated number plate recognition: Data retention and the protection of privacy in public places', *Journal of Information Rights, Policy and Practice*, 2(1). doi:10.21039/irpandp.v2i1.35.

</div>
