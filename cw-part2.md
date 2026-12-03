# TuJu Ethical Review – Part 2

**COMP3041 Professional Ethics – Group O**

| Name | StudentID |
| --- | --- |
| Sophie Tejasukmana Onuki | 20718618 |
| Xin Nie Yew | 20615031 |
| Zhi Jian Tsen | 20703544 |
| Shajalal Mosharof | 20573337 |
| Raihan Haris Mohammad | 20590948 |

---

## 1. Introduction

TuJu is a highway navigation app launched in November 2025 by the Malaysian Highway Authority (Lembaga Lebuhraya Malaysia, LLM) with Prosignal Consortium Sdn Bhd (Carz Automedia, 2025). It combines navigation built on Google mapping data with live toll and traffic information, images from LLM's 33 highway CCTV cameras and an SOS assistance screen (Carz Automedia, 2025; Bernama, 2026a). Its Privacy Policy also describes e-wallet toll payments (TuJu, 2023a). The app is free on both the App Store and Google Play, and serves Malaysian highways only. TuJu's intended audience is anyone who drives on Malaysia's highways, from daily commuters to people travelling home for festivals. The government has actively promoted it to this audience: during Aidilfitri 2026, a deputy minister urged highway users to use TuJu to avoid congestion (Bernama, 2026a). Its users therefore include many people who would not normally seek out a new app, and who may trust it because it carries official backing.

TuJu matters beyond its size because it is a public-private system. It is run jointly by a government agency and a private consortium (TuJu, 2026), and it turns public infrastructure, such as highway cameras, into features of a consumer app. It also collects the same kinds of data as commercial apps, including precise location, identity-linked details and data used for advertising and analytics. This makes it a useful case for asking who is responsible when a state-endorsed app handles personal data, and what software engineers owe users when key decisions are made by their employers and public authorities. In Part 1, we identified four ethical issues: the public CCTV feed, bundled consent for secondary data uses, data minimisation and retention, and barriers to account deletion. This report builds on those findings. We first identify the stakeholders affected by each issue, including road users who never use the app. We then assess where TuJu aligns with, partly meets or diverges from specific clauses of the SE Code of Ethics, and explain where the Code cannot resolve a dilemma. We apply utilitarianism and Kantian deontology to that dilemma and compare their conclusions. Finally, we reflect on where the two approaches conflict and make recommendations grounded in that analysis.

## 2. Involved Stakeholders

TuJu affects far more people than its registered users. Following feedback on Part 1, we examined the events of October 2026. On 20 October the Prime Minister urged Malaysians to switch from Waze to TuJu, citing data security and personal data protection (Bernama, 2026b), and civil servants were barred from using Waze (Bernama, 2026c). TuJu became a nationally endorsed app with more than 700,000 downloads (The Sun, 2026), so state promotion and user autonomy are central to this section. Table 1 summarises each stakeholder. Our evidence describes observed behaviour and declared practice, not the operators' internal decisions.

**Table 1. TuJu's stakeholders**

| Stakeholder | Type | Issues | Effect | Evidence | Stated justification |
|---|---|---|---|---|---|
| Registered drivers | Direct | 2, 3 | Must accept bundled secondary uses; location kept with no stated period | Figs 1–4 | Service improvement and analytics (Privacy Policy) |
| Social sign-in users | Direct (subgroup) | 4 | Deletion form asks for a password they never set | Fig 5 | None stated |
| Non-Malaysian drivers | Direct (subgroup) | 3 | Email registration fixed to "MY" prefix | Fig 3 | None stated |
| Civil servants | Direct (state-steered) | 2 | Waze banned under threat of disciplinary action; TuJu named as the alternative | Bernama (2026c, 2026d) | Data security against foreign misuse |
| PM, NSC, Cabinet | Promoter | 2 | Pushed adoption at national scale | Bernama (2026b) | Data security and personal data protection |
| LLM | Operator and data recipient | 1–4 | Owns the CCTV; may receive users' data; accountable for failures | Fig 1; Malay Mail (2026) | Highway safety; "not a navigation application like Waze" |
| Prosignal Consortium | Operator (private) | 2, 3 | Possible commercial interest in advertising data | Fig 2 | Not publicly stated |
| Developers | Workers | All | Built consent and deletion flows under time pressure | Figs 1, 5, 6; Bernama (2026e) | Recovery and improvement work |
| Google; ad, analytics and payment partners | Business partners | 2, 4 | Receive data; deletion reach unclear | Fig 2; Chee (2026) | Service provision |
| Road users on CCTV | **Indirect** | 1 | Shown publicly without consent | Figs 6–7 | Traffic awareness |
| Potential misusers | **Indirect** | 1 | Could track vehicles; could be misled by stale feeds | Fig 6 | n/a |
| PDP Commissioner | **Indirect** (regulator) | 2–4 | Limited reach over government data use (PDPA s.3) | PDPA | n/a |

### 2.1 Registered Drivers

Drivers want reliable information and control over their data. The consent screen offers only Continue (Figure 1), so a driver who only wants traffic updates must also accept advertising, analytics and government analysis, all linked to their identity (Figure 2; Issue 2). Their location history, which can reveal where they live and work, is kept with no stated period (Figure 4; Issue 3). Two subgroups fare worse. Social sign-in users can join with one tap but may be unable to leave, since the deletion form asks for a password they never created (Figure 5; Issue 4). Non-Malaysian drivers may be unable to register by email because of the fixed "MY" prefix (Figure 3), which pushes them towards social sign-in and the same deletion barrier.

### 2.2 Civil Servants

Civil servants who use Waze on official duty now face disciplinary action (Bernama, 2026c). They are not formally required to use TuJu, and the communications minister encouraged people to consider other local and foreign apps (Bernama, 2026d), but TuJu is the alternative the Prime Minister named. Their choice is therefore shaped by their employer under threat of discipline, and TuJu's consent screen states that their data may be shared with a government body (Figure 1). Their employer thus sits on both sides: it influences which app they use and may receive the data that app collects.

### 2.3 The State: Promoter, Operator and Data Recipient

The state promotes TuJu through the Prime Minister and the National Security Council, operates it through LLM, which owns the CCTV network (Issue 1), and may receive its data (Figure 1; Issue 2). Its stated justification is data protection (Bernama, 2026b), but the PDPA does not apply to the Federal and State Governments (s.3). A driver who switches to TuJu for privacy reasons may therefore move their data from a private company that the PDPA covers to a government recipient that it does not. Experts likewise argued that local ownership alone does not guarantee digital sovereignty (Kamal, 2026). Because the same state asks for consent, endorses the app and receives the data, users have no independent party to rely on.

The state's account is also inconsistent. While ministers presented TuJu as a Waze replacement, LLM's chairman said it "is not a navigation application like Waze" but a supplementary tool for toll-road users and stranded motorists (Malay Mail, 2026). When the app failed, the Prime Minister apologised (The Vibes, 2026) and the government asked LLM and Prosignal to explain (Bernama, 2026d). With one arm promoting, another operating and a private partner sharing the blame, this is the problem of many hands (Birsch, 2004, p. 235).

### 2.4 Prosignal Consortium and Developers

Prosignal developed TuJu under a 2022 memorandum of understanding with LLM (Bernama, 2026d). The App Store label declares third-party advertising (Figure 2), yet LLM's chairman could not say whether TuJu earns income (Malay Mail, 2026), so drivers cannot tell whether their data serves road management or private revenue.

Developers built the Continue-only consent screen and the password-only deletion form. Birsch (2004, p. 235) sets out three criteria for moral responsibility: a faulty causal contribution to the harm, intent or negligence, and knowledge of the likely consequences. Developers plausibly meet all three for the deletion barrier, which basic testing would reveal. However, Birsch also argues that a larger causal role in decision-making brings greater responsibility (p. 238). Decisions about data collection, sharing and national promotion sat with the operators and the government, so developers bear less responsibility for Issues 2 and 3.

The frozen feed in Figure 6, timestamped 26 October, falls within the post-surge recovery period (Bernama, 2026e), yet users saw no warning.

### 2.5 Business Partners and Third Parties

By early November 2026, TuJu's Navigation button opened Google Maps on both Android and iOS (Chee, 2026), a change made after our Part 1 tests on version 1.5.5. The state promoted TuJu to keep movement data away from Waze, a Google subsidiary, yet TuJu now hands drivers' navigation to Google directly. Its advertising, analytics and payment partners are unnamed (Figure 2; TuJu, 2023a), and the Deletion Policy does not say whether their copies are deleted (TuJu, 2023b; Issue 4).

### 2.6 Indirect Stakeholders

Road users on monitored highways never see TuJu's consent screen, yet their vehicles are shown to anyone with the app (Figures 6–7; Issue 1). Nissenbaum (2010) treats this move from traffic management to a public audience as a privacy harm in itself. CCTV viewing even stayed available while navigation was down (New Straits Times, 2026), so non-users' exposure continued when users' main benefit did not.

The feature also enables potential misusers. Anyone can view live feeds without giving a reason, so someone who knows a person's route could watch for their vehicle, and a stale feed shown without warning could mislead drivers about incidents ahead. We observed neither, but both follow from features we tested.

### 2.7 Stakeholder Conflicts

Those who decide how TuJu works gain its benefits: the state gains traffic data and support for its Waze policy, and Prosignal may gain advertising value. The costs fall on those with the least say: drivers without real choice, civil servants steered by their employer, and road users on camera. State promotion widens this gap by drawing more people into these practices. Because many of these decisions lie outside developers' control, Section 3 examines where the SE Code applies and where it cannot reach.

## 3. Analysis using the SE Code of Ethics

We applied the ACM/IEEE-CS Software Engineering Code of Ethics and Professional Practice (ACM/IEEE-CS Joint Task Force, 1999) to four decisions that affect people using Malaysia’s highways. Our Part 1 walkthrough mainly covered TuJu version 1.5.5 on iOS. The verdicts below concern the screens we used and the policies we read. Some duties, including how engineers report risks or handle confidential records, are only partly visible from outside the project.

### 3.1 Public CCTV feed

When we left one Traffic Cam feed and reopened it, the timestamp still read 26 October 2026, 05:42:57 (Figure 6). The timestamp lets a driver check the age of an image, but someone looking to see whether a queue has cleared could easily miss it. TuJu gave no warning that the picture might be stale. Under clause 1.03, an engineer approving the feed needs grounds for believing drivers can rely on it safely. Under clause 3.10, we would test what happens when a camera connection drops. On reopening the feed, could a driver tell that the last image was all TuJu had?

A motorist caught on camera may never use the app, yet anyone viewing the feed can save the image. We could see vehicles. Whether a viewer could identify a particular driver remains uncertain. Under clause 1.04, an engineer who spots a readable plate should alert someone able to change the camera angle or mask the plate. The public documents we reviewed gave road users no indication of this risk. We could not verify what engineers reported to the operator.

### 3.2 Consent and secondary data uses

After Apple sign-in, TuJu listed fifteen data categories and said information might be shared with a Malaysian government body for road-user analysis. The screen offered one button, “Continue” (Figure 1). The App Store label declared identity-linked uses including advertising (Figure 2). Its link for managing privacy choices opened the deletion policy. A driver following that link to switch off advertising would learn how to close the account instead. That mismatch is the clearest departure from clause 1.06 on fair communication.

The iOS location prompt allowed us to refuse access or grant it once (Figure 4). Neither answer lets a driver say, “Use my location for directions, but leave it out of advertising.” That missing choice matters under clauses 1.03 and 3.12. Clause 1.02 also asks engineers to weigh the public benefit. Knowing where queues form could help other road users, but that benefit gives little reason to link advertising to a driver’s identity. The store label records the operator’s declaration. Our walkthrough did not establish which transfers took place.

### 3.3 Data minimisation and retention

We reached the map using Apple’s Hide My Email without giving TuJu a phone number. Email registration required a full name and a number with a Malaysian prefix (Figure 3). TuJu’s own sign-in routes show that access to the map is possible with fewer details. The form gives no reason for requiring more. That makes the email route harder to justify under clause 3.12. It also creates a barrier under clause 1.07 for a visitor who relies on email registration and uses a foreign number.

TuJu’s location notice says it retains location data for analytics (Figure 4). Neither the notice nor the privacy policy gives a routine retention period. The policy’s assurance about anonymisation and aggregation covers information sent to mapping providers for navigation (TuJu, 2023a). A driver who taps “Allow Once” still has little basis for knowing how long TuJu will keep a journey for analysis. That weakens the case for authorisation under clause 3.13. Repeated journeys can reveal a home or workplace. The policy commits TuJu to safeguards against unauthorised access, consistent with clause 2.05. We could assess that commitment, but staff access records lay outside our walkthrough.

### 3.4 Account deletion

TuJu makes “Delete account” visible, gives users 30 days to reconsider and makes the reason for leaving optional (TuJu, 2023b). The difficulty came after Google sign-in. The deletion form asked us to confirm a TuJu password we had never set (Figure 5). Verifying identity protects the account owner, but the form offered no way to confirm through Google. Under clauses 1.03 and 3.12, the owner needs a route they can actually complete. The policy lists a web route and a support contact. We tested only the in-app route.

The recovery period gives TuJu a reason to retain a copy for 30 days. Any other use would need its own authorisation under clause 3.13. TuJu promises permanent deletion from its own system, leaving the fate of service-provider copies unclear (TuJu, 2023b).

One question carries over to Section 4. Suppose traffic planners want identifiable journeys and a driver would decline if asked. Could counts by road segment answer the planners’ question? If identifiable records really would improve planning, clauses 1.02 and 3.12 give engineers reasons to consider both the benefit to other drivers and the privacy of this one. The Code gives no threshold for deciding when that extra benefit could justify proceeding without a separate opt-in.

**Clause verdicts for the four issues reviewed**

| Clause and duty | Verdict | Basis and scope |
| --- | --- | --- |
| 1.02 · Weigh interests against the public good | partly meets | Traffic analysis has a plausible public benefit. The tracking screen gives drivers no separate choice about secondary uses. |
| 1.03 · Approve software on sound safety and privacy grounds | partly meets | The camera timestamp helps drivers judge freshness. A stale image without a warning and the password barrier weaken the case for approval. |
| 1.04 · Disclose potential dangers to appropriate recipients | diverges | In user-facing disclosures, the feed gave no stale-image warning and the reviewed documents gave no notice of the privacy risk to motorists. Internal reporting remains unverified. |
| 1.06 · Communicate fairly about software | diverges | The privacy-choices link takes users to account-deletion instructions. |
| 1.07 · Consider barriers to access | partly meets | Apple sign-in offers a route without a phone number. Email registration can exclude drivers with foreign numbers. |
| 2.05 · Protect confidential information obtained at work (policy commitment) | aligns | In its privacy policy, TuJu commits to safeguarding data against unauthorised access. Staff handling of individual journey records remains unverified. |
| 3.10 · Test, debug and review adequately (observed feed behaviour) | partly meets | On the freshness check in Figure 6, the timestamp remained visible but a stale-image warning was absent. This verdict concerns the observed behaviour. Test coverage is unknown. |
| 3.12 · Respect the privacy of everyone affected | partly meets | Hide My Email and the iOS location choices give users some control. The bundled tracking screen and password-only deletion form limit it. |
| 3.13 · Use data only as properly authorised | partly meets | The notices explain navigation, analytics and the recovery period. They leave the scope of permission for retaining journey histories unclear. Actual downstream use remains unverified. |

## 4. Application of Ethical Theories
### Issue 1: Public CCTV Feed
SE Clauses: 1.03, 1.04, 3.10

The identified SE Code clauses outline the software engineer’s duties regarding safety and testing. However, the Code does not mention the boundary between public surveillance (highway monitoring) and individual privacy rights in public space, nor do they determine when live feeds become intrusive surveillance.

Utilitarianism (Mill, 1863) suggests to weight the collective benefits of real-time traffic visibility against individual privacy harms. Live CCTV feeds help drivers assess congestion severity more accurately than static traffic expression. However, live feeding can expose identifiable details such as license plates, safety and routing do not automatically outweigh privacy risk unless identifiers are blurred. Kantian deontology (Kant, 1785/1998) holds that simply exposing road users on public camera feeds without their consents violates their dignity regardless of aggregate utility. Yet Kant prohibits treating individual road users merely as a means to public monitoring, not using traffic data. Blurring faces and license plates remove personal information and respects road user dignity.

Both theories suggested on blurring live feeding, although for different reasons where Utilitarianism uses blurring to shift the benefit balance toward public safety while Kantian deontology uses blurring to maintain individual autonomy.


### Issue 2: Informed Consent and Meaningful Choice over Secondary Data Uses
SE Clauses: 1.02, 1.03, 1.06, 3.12

Clause 1.02 (serving the public good via government traffic analysis) and clause 3.12 (respect the user privacy through consent) are conflicting with each other. The two clauses pull in opposite directions yet the code provides no hierarchical weighting mechanism to resolve the conflict especially when secondary sharing is set by operators.

Kantian deontology (Kant, 1785/1998) establishes that a valid consent requires a rational and autonomous choice. Consent that cannot be refused without losing access to the service is forced rather than freely given. In TuJu, route navigation and secondary data sharing are bundled with a “Continue” button to force users to cooperate and treats them merely as data sources. Utilitarianism (Mill, 1863) stands on weighing social benefits against individual harms. Although aggregated traffic insights support public road management but sharing data for commercial advertising concentrates on financial returns with operators and advertisers while transferring the risk of profiling and privacy costs to user.

Both theories disagreed with TuJu’s bundled consent. For Kant, forced agreement ignored rational and freedom, while commercial and tracking give some asymmetric harms that outweighs user benefits.

### Issue 3: Data Minimisation and Retention
SE Clauses: 1.07, 2.05, 3.12, 3.13

Although SE clauses clearly outline the duties of software engineer on data handling, minimisation, confidentiality, lawful authorisation, and non-discrimination. It lacks a mechanism to weigh on business utility against low probability but high risk incidents such as large-scale data breaches.

Utilitarianism (Mill, 1863) supports strict data minimisation while collecting and retaining only essential data for core services or legal compliance. Redundant data indeed inflates storage, expand attack surface for breaches and creates risks that outweigh marginal business utility. Kantian deontology (Kant, 1785/1998) similarly requires processing data strictly within boundaries understood by users. Collecting extensive registration details without specifying retention periods and relying on open-ended phrasing (“including but not limited to”) preventing users from understanding how their data will be used. This is invalidating the genuine informed consent.

Both theories condemn indefinite data retention and open-ended phrasing. Utilitarianism because excess data magnifies breach harm without proportional social gain while Kant because vague terms deprive users of the transparency needed for autonomous consent.

### Issue 4: User Control and the Right to Deletion
SE Clauses: 1.03, 2.05, 3.12, 3.13

The SE clauses are silent on the right deletion issue. Certainly, account deletion and retention are managed by the operator rather than the developer. This leaves developers no ethical guidance when deletion workflows create unnecessary barriers for users.

Kantian deontology (Kant, 1785/1998) stands on respecting user’s autonomy over their personal information, including ability to withdraw consent and erase data without any obligation. While TuJu’s 30-day soft-deletion window gives users time to reconsider, but requiring password confirmation even for social sign-in accounts certainly creates a technical barrier that blocks autonomous deletion. Conversely,Utilitarianism (Mill, 1863) focuses on evaluating deletion rules on balancing user protection against operational reliability. Retaining accounts for 30 days is reasonable on utilitarian grounds as a safeguard against accidental account deletion. However, TuJu’s Privacy Policy stated navigation routes as collected data, but failing to provide clear erasure options causes unnecessary exposure to profiling and breach harms.

Two theories are partially diverge where Utilitarianism accepts the 30-day delay to prevent accidental data loss but opposing indefinite retention of navigation routes, whereas Kantian deontology prefer immediate, barrier-free erasure to honour user autonomy.

### Summary
Software Code of Ethics describe only the ethical duties as a Software Engineer and applying Utilitarianism and Kantian deontology help to cover the ethical gaps left. While the SE Code lacks framework to resolve priority of the duties or evaluate privacy trade-offs with benefits, ethical framework comes in to support. Both theory stands for stricter privacy safeguards in the end, although driven by distinct principles. Utilitarianism continuously evaluates Tuju practices by weighing the collective benefits against individual harm. Utilitarian condemns on bundled commercial tracking, indefinite data retention, and blurred CCTV feeds because the risk of data breaches and profiling outweigh the marginal utility. Meanwhile, Utilitarian agreed on the 30-day soft-deletion window because of the utility on accidental account deletion. Conversely, Kantian deontology frame its analysis on human dignity and rational autonomy. Thus, Kant rejects on forced consent, vague privacy terms, and barriers to data deletion which treat user merely as a data sources. In short, two theories demonstrate that Tuju's software design requires transparent, unbundled user control, technical anonymization and data minimization.


## 5. Critical Reflection
Applying the SE Code first helped us point to specific duties that TuJu fails to meet. For example, clause 3.12 allowed us to describe the Continue-only consent screen as a failure to respect users’ privacy, and clause 1.04 let us name the undisclosed risks of the Traffic Cam feature. However, the Code does not tell engineers which principle should take priority. Clauses 1.02 and 3.12 point in opposite directions on government data sharing: one supports sharing information in the public interest, while the other emphasises privacy. The Code also does not address users’ right to delete their accounts or personal data, and it draws no line between public surveillance and privacy. This showed us that the Code tells engineers what to care about, but not what to do when those duties collide.

The ethical theories helped where the Code could not. In Part 1, we expected that utilitarianism might partly support TuJu’s data sharing, since road-user data could help traffic analysis that benefits the public. However, when we looked at who gains from TuJu’s advertising and analytics uses, most of the benefit goes to the operators and advertisers, while users only receive targeted ads and give up their location and personal data. As a result, utilitarianism agreed with Kantian deontology that TuJu’s consent and data minimisation practices are wrong. Because two theories that reason in different ways reached the same answer, we are more confident in these findings than in issues where only one theory objects, such as the CCTV feed.

At first, we thought we had to choose between the benefits of CCTV and people's privacy. Utilitarianism supports the feed because it helps drivers, while Kantian deontology questions whether it is right to show people without their consent. However, our walkthrough revealed that number plates might be identifiable and one feed froze without warning, so the harm may be greater and the benefit smaller than utilitarianism assumes. We also realised that removing the feed entirely would lose information that congestion lines alone cannot show, such as how serious an incident is. We therefore believe a better solution is to blur faces and number plates, so drivers can still benefit without unnecessarily exposing people's identities, a less intrusive design that Woods (2017) and Golann et al. (2026) point towards. This showed us that good design can sometimes resolve a conflict between theories. A similar disagreement occurs with account deletion: keeping data for 30 days might help TuJu handle disputes and accidental deletions, but it also prevents users from having immediate control over their personal information.

Although major decisions about TuJu's data sharing and privacy are made by LLM and Prosignal (TuJu, 2026) rather than individual engineers, we believe engineers still have ethical responsibilities. As we argued in Part 1, an engineer who builds a Continue-only consent screen still contributes to the problem, even if the decision came from management. Furthermore, because TuJu involves both public and private organisations, responsibility can become unclear, so engineers cannot assume someone else will take it. Engineers should therefore take responsibility for what they can control, such as recommending privacy-protecting designs and disclosing potential risks under SE Code clause 1.04, even when they cannot make the final decision.

Finally, our conclusions are limited by the evidence available to us. We observed what TuJu presents to users, but could not verify how their data is handled on its servers. This limited our ability to apply utilitarianism confidently, as we lacked sufficient evidence to assess the likelihood and severity of potential harms against the benefits. As anticipated in Part 1, we therefore relied on Kantian deontology to establish ethical boundaries based on individual’s rights, rather than consequences we could not fully verify.


## 6. Recommendations for Improving Ethical Standing
Our recommendations follow from the ethical concerns identified above and the theories we applied to them. We distinguish between actions that TuJu's engineers can implement through technical changes and policy decisions that require the involvement of LLM and Prosignal.

**Issue 1: Public CCTV feed.**<br>
For the CCTV feed, we recommend that TuJu's engineers implement automatic blurring of vehicle registration plates and faces before CCTV images are displayed in the application. This would reduce the risk of identifying individuals through publicly accessible footage. They should also introduce an automatic warning when a CCTV feed stops updating, clearly informing users that the displayed footage may be outdated rather than relying on drivers to check the timestamp themselves (clauses 1.03, 3.10). The operators should also state the feature's privacy risks in the Privacy Policy (clause 1.04). As discussed in Section 5, blurring preserves the utilitarian benefit of allowing drivers to assess traffic conditions and incidents, while reducing the privacy intrusion that concerns Kantian deontology (Woods, 2017; Golann et al., 2026).

**Issue 2: Consent and secondary data uses.**<br>
LLM and Prosignal should separate consent options for navigation, advertising, analytics and government data sharing. Users should be able to accept or decline each optional data use without being forced to agree to all of them to access navigation. Engineers should also ensure that the Privacy Policy and Terms are presented before registration so users understand how their information will be collected and used (clause 3.12). Additionally, the App Store's "manage your privacy choice" link should direct users to the actual privacy settings rather than the Deletion Policy (clause 1.06). For government traffic planning, TuJu should share aggregated road-segment traffic counts instead of identifiable individual journeys, as this provides useful traffic information without unnecessarily exposing users' travel histories (clause 1.02). These recommendations are supported by both ethical theories. Kantian deontology emphasises users' right to refuse optional data collection, while utilitarianism finds little benefit for users when identity-linked advertising mainly benefits operators and advertisers.

**Issue 3: Data minimisation and retention.**<br>
TuJu should collect only the personal information necessary for its services. Since users who sign in through Apple can access the map without providing a phone number, email registration should also make names and phone numbers optional. The application should additionally accept international phone numbers to avoid excluding visitors from other countries (clauses 3.12, 1.07). Furthermore, the operators should limit and clearly state how long users' location and journey data are stored, in line with the PDPA's Retention Principle, which forbids keeping data longer than its purpose requires (Malaysia, 2010, s.10). They should also explain how analytics data is anonymised to help users understand how their personal information is protected (clause 3.13). These recommendations are supported by both ethical theories. Rule utilitarianism encourages collecting less personal information because reducing the amount of stored data also reduces potential harm in the event of a data breach. Meanwhile, Kantian deontology emphasises that users' personal information should only be collected and used for purposes they understand and have agreed to.

**Issue 4: Account Deletion.**<br>
TuJu's engineers should provide alternative methods for verifying account deletion requests, such as confirmation through Google or Apple, or a one-time verification code sent by email. This would avoid requiring users to enter a password they never created when registering through a third-party account (clauses 1.03, 3.12). The existing 30-day soft deletion period may be retained to allow users to recover their accounts and enable the operators to address potentially false incident reports. However, TuJu should clearly explain why this retention period is necessary and ensure that users' data is not used for any other purpose during this time (clause 3.13). The operators should also clarify whether data stored by third-party service providers is included in the deletion process (clause 2.05). These measures balance the utilitarian justification for retaining data temporarily with the Kantian principle that users should have meaningful control over their personal information.

**Table 2. Summary of recommendations**

| Issue | Recommendation | Who acts | Theory basis |
| --- | --- | --- | --- |
| 1. CCTV feed | - Blur plates and faces<br>- Warn when a feed is stale<br>- Disclose privacy risks | Engineers; operators | Compromise between utilitarianism and Kant |
| 2. Consent | - Separate opt-ins with a Decline option<br>- Show policies before sign-up<br>- Fix privacy-choices link<br>- Share road-segment counts | Operators decide; engineers build | Both theories agree |
| 3. Minimisation | - Optional name and phone<br>- Accept foreign numbers<br>- Publish retention periods<br>- Explain anonymisation | Engineers; operators | Both theories agree |
| 4. Deletion | - Provider or email verification<br>- State purpose of 30-day period<br>- Confirm third-party deletion | Engineers; operators | Partial conflict, balanced |

## References

<div style="padding-left: 2em; text-indent: -2em;">

ACM/IEEE-CS Joint Task Force (1999) *Software Engineering Code of Ethics and Professional Practice (Version 5.2)*. New York: ACM. Available at: <https://www.acm.org/code-of-ethics/software-engineering-code> (Accessed: 28 October 2026).

Bernama (2026a) 'Highway users urged to use TuJu app during Aidilfitri to avoid congestion', *Bernama*, 13 March. Available at: <https://bernama.com/en/news.php?id=2534174> (Accessed: 28 October 2026).

Bernama (2026b) 'Govt encourages people to use TuJu navigation app, to replace Waze – PM Anwar', *Bernama*, 20 October. Available at: <https://www.bernama.com/en/general/news.php?id=2623213> (Accessed: 25 November 2026).

Bernama (2026c) 'Civil servants who defy Waze ban face disciplinary action – MKN', *Bernama*, 22 October. Available at: <https://www.bernama.com/en/general/news.php?id=2623947> (Accessed: 25 November 2026).

Bernama (2026d) 'LLM, Prosignal should provide explanation over TuJu app glitches – Fahmi', *Bernama*, 23 October. Available at: <https://www.bernama.com/en/general/news.php?id=2624699> (Accessed: 25 November 2026).

Bernama (2026e) 'TuJu apologises for navigation disruption, targets recovery in two weeks', *Bernama*, 23 October. Available at: <https://www.bernama.com/en/general/news.php?id=2624789> (Accessed: 25 November 2026).

Birsch, D. (2004) 'Moral responsibility for harm caused by computer system failures', *Ethics and Information Technology*, 6(4), pp. 233–245. doi:10.1007/s10676-005-5609-5.

Carz Automedia (2025) 'TuJu app goes live with real-time traffic, toll and emergency tools', *Carz Automedia Malaysia*, November. Available at: <https://carz.com.my/2025/11/tuju-app-goes-live-with-real-time-traffic-toll-and-emergency-tools> (Accessed: 1 November 2026).

Chee, I. (2026) 'TuJu now redirects users to Google Maps for navigation purposes', *Lowyat.NET*, 3 November. Available at: <https://www.lowyat.net/2026/409087/tuju-redirects-google-maps-navigation/> (Accessed: 25 November 2026).

Golann, J.W., Bougher, L., Hall, R. and Espenshade, T.J. (2026) 'Sharing big video data: Ethics, methods, and technology', *Sociological Methods & Research*, 55(1), pp. 340–372. doi:10.1177/00491241241277524.

Information Commissioner's Office (2023) *What is valid consent?* Available at: <https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/consent/what-is-valid-consent/> (Accessed: 25 November 2026).

Kamal, H. (2026) 'TuJu must prove it protects users' data before replacing Waze – experts', *The Sun*, 22 October. Available at: <https://thesun.my/news/tuju-must-prove-it-protects-users-data-before-replacing-waze-experts> (Accessed: 25 November 2026).

Kant, I. (1998) *Groundwork of the Metaphysics of Morals*. Translated by M. Gregor. Cambridge: Cambridge University Press. (Originally published 1785).

Malay Mail (2026) 'TuJu built for stranded motorists on expressways, not to rival Waze, says highway authority chief', *Malay Mail*, 27 October. Available at: <https://www.malaymail.com/news/malaysia/2026/10/27/tuju-built-for-stranded-motorists-on-expressways-not-to-rival-waze-says-highway-authority-chief/240730> (Accessed: 25 November 2026).

Malaysia (2010) *Personal Data Protection Act 2010 (Act 709)*.

Mill, J.S. (1863) *Utilitarianism*. London: Parker, Son, and Bourn.

New Straits Times (2026) 'TuJu goes offline a day after being promoted as Waze alternative', *New Straits Times*, 22 October. Available at: <https://www.nst.com.my/news/nation/2026/10/1561137/tuju-goes-offline-day-after-being-promoted-waze-alternative-watch> (Accessed: 25 November 2026).

Nissenbaum, H. (2010) *Privacy in Context: Technology, Policy, and the Integrity of Social Life*. Stanford: Stanford University Press.

The Sun (2026) 'TuJu hits 700,000 downloads as alternative to Waze', *The Sun*, 22 October. Available at: <https://thesun.my/news/tuju-hits-700000-downloads-as-alternative-to-waze/> (Accessed: 25 November 2026).

The Vibes (2026) 'Anwar apologises over TuJu glitches, blames delays on app improvements', *The Vibes*, 23 October. Available at: <https://www.thevibes.com/articles/news/128709/anwar-apologises-over-tuju-glitches-blames-delays-in-app-improvements> (Accessed: 25 November 2026).

TuJu (2023a) *Privacy Policy*. Available at: <https://www.tuju.my/policy/privacy> (Accessed: 27 October 2026).

TuJu (2023b) *Account Deletion Policy*. Available at: <https://www.tuju.my/policy/deletion> (Accessed: 1 November 2026).

TuJu (2026) *Terms & Conditions*. Available at: <https://www.tuju.my/policy/terms> (Accessed: 29 October 2026).

Woods, L. (2017) 'Automated number plate recognition: Data retention and the protection of privacy in public places', *Journal of Information Rights, Policy and Practice*, 2(1). doi:10.21039/irpandp.v2i1.35.

</div>

## Appendix A: Screenshot Evidence

All screenshots were taken on TuJu version 1.5.5 for iOS. Personal details are redacted.

<img src="images/fig4.png" alt="Figure 1: User Tracking Permission screen with only a Continue button" width="250">

*Figure 1: "User Tracking Permission" screen listing fifteen data categories, with only a Continue button*

<img src="images/fig5.png" alt="Figure 2: App Store privacy label" width="250">

*Figure 2: App Store privacy label declaring data used for advertising, analytics and personalisation, linked to identity*

<img src="images/fig6.png" alt="Figure 3: Email registration form" width="250">

*Figure 3: Email registration form with mandatory name and phone number, and a fixed "MY" prefix*

<img src="images/fig7.png" alt="Figure 4: Location permission explanation" width="250">

*Figure 4: Location permission explanation stating that location data is retained for analytics*

<img src="images/fig10.png" alt="Figure 5: Password-only deletion form" width="250">

*Figure 5: Deletion form asking for a password after Google sign-in*

<img src="images/fig1.png" alt="Figure 6: Traffic Cam feed frozen at 26/10/2026 05:42:57" width="450">

*Figure 6: Traffic Cam feed frozen at 26/10/2026 05:42:57*

<img src="images/fig2.png" alt="Figure 7: Traffic Cam camera list" width="250">

*Figure 7: Traffic Cam camera list*
