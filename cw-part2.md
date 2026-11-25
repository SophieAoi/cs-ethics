# TuJu Ethical Review – Part 2

**COMP3041 Professional Ethics – Group O**

| Name | StudentID |
| --- | --- |
| Sophie Tejasukmana Onuki | 20718618 |
| Xin Nie Yew | 20615031 |
| Zhi Jian Tsen | 20703544 |
| Shajalal Mosharof | 20573337 |
| Raihan Harris Mohammad | 20590948 |

---

## 1. Introduction

TuJu is a highway navigation app launched in November 2025 by the Malaysian Highway Authority (Lembaga Lebuhraya Malaysia, LLM) with Prosignal Consortium Sdn Bhd (Carz Automedia, 2025). It combines navigation built on Google mapping data with live toll and traffic information, images from LLM's 33 highway CCTV cameras and an SOS assistance screen (Carz Automedia, 2025; Bernama, 2026). Its Privacy Policy also describes e-wallet toll payments (TuJu, 2023a). The app is free on both the App Store and Google Play, and serves Malaysian highways only. TuJu's intended audience is anyone who drives on Malaysia's highways, from daily commuters to people travelling home for festivals. The government has actively promoted it to this audience: during Aidilfitri 2026, a deputy minister urged highway users to use TuJu to avoid congestion (Bernama, 2026). Its users therefore include many people who would not normally seek out a new app, and who may trust it because it carries official backing.

TuJu matters beyond its size because it is a public-private system. It is run jointly by a government agency and a private consortium (TuJu, 2026), and it turns public infrastructure, such as highway cameras, into features of a consumer app. It also collects the same kinds of data as commercial apps, including precise location, identity-linked details and data used for advertising and analytics. This makes it a useful case for asking who is responsible when a state-endorsed app handles personal data, and what software engineers owe users when key decisions are made by their employers and public authorities. In Part 1, we identified four ethical issues: the public CCTV feed, bundled consent for secondary data uses, data minimisation and retention, and barriers to account deletion. This report builds on those findings. We first identify the stakeholders affected by each issue, including road users who never use the app. We then assess where TuJu aligns with, partly meets or diverges from specific clauses of the SE Code of Ethics, and explain where the Code cannot resolve a dilemma. We apply utilitarianism and Kantian deontology to that dilemma and compare their conclusions. Finally, we reflect on where the two approaches conflict and make recommendations grounded in that analysis.

## 2. Involved Stakeholders
TuJu's ethical implications extend beyond its registered users, involving public authorities, private operators, software professionals, third party service providers and individuals who may never interact with the application. These stakeholders have different interests, responsibilities and levels of influence over the four issues identified in Part 1: public CCTV access, informed consent, data minimisation and retention, and account deletion. Understanding these differences is essential because the benefits of TuJu's services and the risks arising from its data practices are not necessarily experienced by the same individuals.

### 2.1 Direct Users

TuJu's direct users include daily commuters, occasional highway travellers and drivers accessing its navigation, traffic monitoring and emergency assistance features. Their primary interests are receiving reliable information, travelling safely and maintaining control over their personal data.

The reliability of traffic information directly affects these users (Issue 1). During the Part 1 investigation, a CCTV feed continued displaying the timestamp 26 October 2026, 05:42:57 after investigators navigated away and returned. Although this does not establish that the feed was consistently outdated, it demonstrates that users could encounter potentially stale information without an accompanying warning. Drivers relying on such imagery might consequently misinterpret current road conditions, undermining the feature's intended benefit.

Users also face concerns regarding informed consent and data minimisation (Issues 2 and 3). The observed tracking permission screen listed multiple categories of personal information but provided only a Continue button. Furthermore, email registration required personal details that were not consistently requested through Apple sign in. These observations raise questions about whether all requested information is necessary and whether users can meaningfully distinguish essential processing from secondary purposes such as analytics and advertising.

The deletion process introduces a further concern (Issue 4). During the Part 1 investigation, an account accessed through Google sign in was presented with a deletion form requiring a password and password confirmation, with no alternative verification method apparent during testing. This could create a barrier for users who had not established a separate TuJu password.

The central conflict for direct users is therefore between the convenience of a government endorsed navigation service and the limited control offered over information collected through its use.

### 2.2 Operating Organisations

The Malaysian Highway Authority (LLM) and Prosignal Consortium Sdn. Bhd. are the principal organisations associated with TuJu's operation. Their interests include improving highway management, maintaining service reliability and sustaining public confidence in the application. However, the public-private arrangement also creates questions about how responsibility for technical and data governance decisions is allocated.

Making highway CCTV imagery accessible through TuJu may improve traffic awareness, but it also broadens access to surveillance information about road users (Issue 1). During the Part 1 investigation, a CCTV feed continued displaying an unchanged timestamp after investigators navigated away from the feature and returned. This raises a reliability concern for the organisations presenting this information, particularly because users were not shown a warning that the footage might be outdated. Meanwhile, TuJu's Privacy Policy describes the collection and sharing of location, transaction and usage information for navigation, operational and analytical purposes (TuJu, 2023a). These practices create potential benefits for service improvement while requiring appropriate safeguards for users' privacy (Issues 2 and 3).

The allocation of responsibility becomes particularly important when users seek deletion (Issue 4). Although TuJu's Deletion Policy promises permanent deletion following a 30 day soft deletion period, the examined public documentation does not clearly explain which organisation oversees deletion across external service providers (TuJu, 2023b). This is a transparency concern rather than evidence that deletion requests are improperly handled.

The organisations' interests may therefore conflict with those of users: broader information collection and sharing can support service development, while users benefit from minimisation, transparency and effective control. The investigation cannot determine the organisations' internal division of duties, but it identifies the need for clear accountability over these decisions.

### 2.3 Software Developers and Maintenance Personnel

Software developers, interface designers, testers and maintenance personnel influence how TuJu's functionality and privacy protections are implemented. Their interests include delivering reliable software, satisfying organisational requirements and maintaining professional standards.

The unchanged CCTV timestamp observed during the Part 1 investigation raises questions about the detection and communication of outdated information (Issue 1). However, the investigation cannot determine whether the underlying cause involved the camera infrastructure, network connectivity or application software. The concern relevant to software professionals is therefore the absence of a visible indication that the displayed information might be stale, rather than an established failure by an individual developer.

Interface decisions also influence users' privacy choices. The tracking permission screen, which presented multiple categories of personal information but offered only a Continue button, and the password based deletion form encountered following Google sign in demonstrate how interface and authentication design can restrict users' practical control over information (Issues 2 and 4). Registration requirements and data handling mechanisms similarly affect minimisation and retention (Issue 3).

Nevertheless, technical involvement should not be confused with complete decision making authority. The module's discussion of accountability and responsibility distinguishes involvement in an outcome from responsibility for the decisions producing it. Developers may implement requirements established by management or public authorities, limiting their freedom to determine collection purposes or retention policies. Their professional responsibility therefore includes identifying foreseeable risks, communicating concerns and implementing appropriate safeguards within their authority, while organisational decision makers remain responsible for the requirements they approve.

This distinction is important because attributing every observed problem solely to developers would overlook the organisational decisions shaping the system.


## 3. Analysis using the SE Code of Ethics

We used the ACM/IEEE-CS Software Engineering Code of Ethics and Professional Practice to assess four choices we encountered in TuJu. Our walkthrough mainly covered TuJu version 1.5.5 on iOS. It lets us judge what a driver could see and do. Questions about who accessed journey records or how the operators tested the app need other evidence. [Part 1, investigation methods](cw-part1.md#2-preliminary-investigation) · [ACM/IEEE-CS Code, version 5.2](https://www.computer.org/education/code-of-ethics)

### 3.1 Public CCTV feed

When we reopened one Traffic Cam feed, the timestamp still read 26 October 2026, 05:42:57. A driver could check the time in the image, but TuJu gave no warning that the picture might be stale. That matters to someone checking whether a queue has cleared. Under clause 1.03, an engineer approving the feed needs grounds for trusting it to convey road conditions safely. The timestamp partly addresses that duty. Under clause 3.10, one useful test would be to interrupt the camera connection and reopen the feed. Could a driver tell at a glance that the last image was all TuJu had? We saw the problem on one feed and have no record of the team's internal tests. [Part 1, Figure 1](cw-part1.md#31-issue-1-privacy-and-security-of-the-real-time-traffic-cctv-feed)

A motorist in that queue may never open TuJu, yet anyone viewing Traffic Cam can save the image. The possibility that a number plate could be read matters under the privacy requirement in clause 1.03. We saw vehicles in the footage. We did not establish that anyone could identify a particular driver. Clause 1.04 asks engineers who recognise a danger to tell someone able to act on it. An engineer who found a readable plate, for example, could show the highway operator which camera angle exposed it. The public documents we reviewed gave no account of this risk. Whether engineers raised it internally remains unclear.

### 3.2 Consent and secondary data uses

After Apple sign-in, we reached a screen that listed fifteen categories of data and said information might be shared with a Malaysian government body for road-user analysis. Its only button was “Continue”. Elsewhere, the App Store label declared identity-linked data uses including advertising. The store's link for managing privacy choices took us to the deletion policy. Under clause 1.06, a link should describe fairly what a user will find. Someone following this one to switch off advertising would instead learn how to close their account. [Part 1, Table 2](cw-part1.md#32-issue-2-informed-consent-and-meaningful-choice-over-secondary-data-uses)

The iOS location prompt did offer a refusal. A driver could also grant access once. What we could not find on the tracking screen was a comparable choice about *why* TuJu could use the data. A driver might want directions and still object to advertising. This falls short of clause 3.12 and makes the design difficult to approve under clause 1.03. Clause 1.02 asks engineers to consider what other road users might gain from traffic analysis. Finding where queues form is a plausible public benefit. It gives us little reason to link a driver's identity to advertising. The label tells us what the operator declared. We did not observe a transfer to an advertiser. [Part 1, location prompt](images/fig7.png)

### 3.3 Data minimisation and retention

We reached the map using Apple's Hide My Email option without supplying a phone number. When we tried email registration, TuJu required a full name and a number with a Malaysian prefix. The Apple route shows that the map can work with less personal information. Under clause 3.12, that puts the burden on the operator to explain why someone choosing email must disclose more. Clause 1.07 also asks engineers to consider barriers to access. A visitor driving on the same highways with a foreign number could get stuck at the email form. [Part 1, Table 3](cw-part1.md#33-issue-3-data-minimisation-and-retention)

The location prompt said TuJu keeps location information for analytics. Neither the prompt nor the privacy policy gave a routine retention period. The policy says location data shared with mapping providers for navigation is anonymised and aggregated. It gives no equivalent assurance for journey records kept for analytics. Clause 3.13 asks whether that later use was properly authorised. A tap on “Allow Once” tells us when the driver allowed the app to obtain a location. It tells us little about how long they understood TuJu would keep it. Under clause 2.05, an engineer who can see confidential journey records has a duty to protect them. Repeated trips could reveal a person's home or workplace. We could assess what TuJu tells that person, but our walkthrough gave us no access to its retention schedules or staff permissions. [TuJu Privacy Policy, sections 1–4](https://www.tuju.my/policy/privacy)

### 3.4 Account deletion

TuJu makes the “Delete account” option visible. Its policy makes giving a reason optional and allows 30 days to reverse the decision. Both choices give users some control under clause 3.12. The difficulty came one screen later. After Google sign-in, we reached a form asking for a password and confirmation, although we had never set a TuJu password through that route. Identity checks protect an account against someone else deleting it. An engineer assessing this form under clauses 1.03 and 3.12 should test whether someone who joined with Google can confirm deletion through Google. On the route we tested, the form offered no such option. The policy also lists a web route and a support contact. We did not test either. [Part 1, Table 4](cw-part1.md#34-issue-4-user-control-and-the-right-to-deletion) · [TuJu Deletion Policy, sections 1–3](https://www.tuju.my/policy/deletion)

During the 30 days, the policy says the user loses access and can ask to recover the account. This gives engineers a specific reason to keep a recoverable copy. Clause 3.13 still requires a justification for any further use, and clause 2.05 still applies to staff who handle confidential records. TuJu promises permanent deletion from its own system. It leaves open what a driver can expect if a service provider also holds a copy. [TuJu Deletion Policy, sections 3–5](https://www.tuju.my/policy/deletion)

One question carries over to Section 4. Suppose a driver wants directions but would decline to contribute a journey to traffic planning if offered the choice. Clause 1.02 asks us to consider the people who might benefit from shorter queues. Clause 3.12 also covers the privacy of the driver who supplied the journey. LLM and Prosignal could ask whether counts by road segment would answer the planners' question. If planners still wanted identifiable journeys, the Code offers no threshold for deciding how much extra benefit could justify including that driver's identifiable journey without a separate opt-in. This is where the two ethical theories can help us reach a judgement.

## 4. Application of Ethics Theories
### Issue 1: Public CCTV Feed
SE Clauses: 1.03, 1.04, 3.10

The SE codes identified outlined the software engineer’s duties regarding safety and testing. However, it does not mention the boundary between public surveillance (highway monitoring) and individual privacy rights in public space. Besides, it also provides no framework to determine whether exposing road users via live camera feeds crosses the line from public utility into invasive surveillance tool.

Utilitarianism (Mill, 1863) suggests that we have to evaluate the collective benefits of traffic monitoring against the privacy cost to individual road users. Traffic monitoring indeed brings a bunch of benefits to the user. Firstly, users are able to identify the real-time condition of the road. With that, they can plan their route to avoid the bottlenecks brought by accidents, lane closure or heavy congestion. Some navigation apps show red lines for congested traffic but users are unable to estimate the traffic whether it is a minor slowdown or serious congestion. For example, multi-car pileups can cause serious congestion and users might want to detour and avoid that road. With real time camera feed, drivers can visually check the road condition and plan their trip accordingly. On the other hand, public feed’s cameras are usually angled wide or purposely kept at a moderate resolution so that users can only see the traffic flow without exposing personal details like plate numbers or driver faces. Therefore, benefits of traffic monitoring easily outweigh the privacy cost of the individual road users.

Kantian deontology (Kant, 1785/1998) argues that simply exposing road users on public camera feeds without their consent is unethical. This treats individual road users merely as a means to public monitoring ends. This feature itself violated the civil liberties of the road users regardless of the aggregate utility. Therefore, Tuju should find an alternative way to express the traffic conditions.


### Issue 2: Informed Consent and Meaningful Choice over Secondary Data Uses ###
SE Clauses: 1.02, 1.03, 1.06, 3.12

Clause 1.02 (serving the public good via government traffic analysis) and clause 3.12 (respect the user privacy through consent) are conflicting with each other. The two clauses pull in opposite directions yet the code provides no hierarchical weighting mechanism to decide which duty takes priority. However, data sharing with government bodies (Lembaga Lebuhraya Malaysia,LLM) or advertisers are mandated by operators and legal frameworks. The decision sits outside the engineer’s control.

Kantian deontology (Kant, 1785/1998) establishes that a valid consent requires a real option to refuse. In Tuju, the onboarding screen shows only the “Continue” button to progress which forces the user to corporate and accept those permission otherwise they will have to be stuck on that screen. (Information Commissioner’s Office, 2023) states that If a user cannot deny or withdraw consent without losing access to the app or facing a penalty when the data isn't strictly necessary for the service, the consent is not freely given. Besides, Malaysia’s Personal Data Protection Act (PDPA) and General Data Protection Regulation (GDPR) also state that forced or passive consent makes data sharing unlawful. Therefore, Tuju is being seen as unethical in the way of requiring consent of data sharing.

Utilitarianism (Mill, 1863) stands on weighing social benefits against individual harms. However, it is hard to justify data being used on commercial advertising. And also, the benefits brought by data sharing is accrued solely to the operators compared to users. Users gain access by agreeing the terms and conditions and give up the rights to their digital footprints, location pings and behavioral data. On the other side, operators own the application or system and capture user data by providing “free” access services. Advertisers usually pay operators to target this data. In the meanwhile, the operator takes the financial return while the advertiser gets the data and the user merely receives targeted ads. Therefore, utilitarianism complements Kantian deontology on weighing the social benefits and individual harms.


## 5. Critical Reflection
Applying the SE Code first helped us point to specific duties that TuJu fails to meet. For example, clause 3.12 allowed us to describe the Continue-only consent screen as a failure to respect users’ privacy, and clause 1.04 let us name the undisclosed risks of the Traffic Cam feature. However, the Code does not tell engineers which principle should take priority. Clauses 1.02 and 3.12 point in opposite directions on government data sharing: one supports sharing information in the public interest, while the other emphasises privacy. The Code also does not address users’ right to delete their accounts or personal data, and it draws no line between public surveillance and privacy. This showed us that the Code tells engineers what to care about, but not what to do when those duties collide. 

The ethical theories helped where the Code could not. In Part 1, we expected that utilitarianism might partly support TuJu’s data sharing, since road-user data could help traffic analysis that benefits the public. However, when we looked at who gains from TuJu’s advertising and analytics uses, most of the benefit goes to the operators and advertisers, while users only receive targeted ads and give up their location and personal data. As a result, utilitarianism agreed with Kantian deontology that TuJu’s consent and data minimisation practices are wrong. Because two theories that reason in different ways reached the same answer, we are more confident in these findings than in issues where only one theory objects, such as the CCTV feed. 

At first, we thought we had to choose between the benefits of CCTV and people's privacy. Utilitarianism supports the feed because it helps drivers, while Kantian deontology questions whether it is right to show people without their consent. However, our walkthrough revealed that number plates might be identifiable and one feed froze without warning, so the harm may be greater and the benefit smaller than utilitarianism assumes. We also realised that removing the feed entirely would lose information that congestion lines alone cannot show, such as how serious an incident is. We therefore believe a better solution is to blur faces and number plates, so drivers can still benefit without unnecessarily exposing people's identities, a less intrusive design that Woods (2017) and Golann et al. (2026) point towards. This showed us that good design can sometimes resolve a conflict between theories. A similar disagreement occurs with account deletion: keeping data for 30 days might help TuJu handle disputes and accidental deletions, but it also prevents users from having immediate control over their personal information. 

Although major decisions about TuJu's data sharing and privacy are made by LLM and Prosignal (TuJu, 2026) rather than individual engineers, we believe engineers still have ethical responsibilities. As we argued in Part 1, an engineer who builds a Continue-only consent screen still contributes to the problem, even if the decision came from management. Furthermore, because TuJu involves both public and private organisations, responsibility can become unclear, so engineers cannot assume someone else will take it. Engineers should therefore take responsibility for what they can control, such as recommending privacy-protecting designs and disclosing potential risks under SE Code clause 1.04, even when they cannot make the final decision. 

Finally, our conclusions are limited by the evidence available to us. We observed what TuJu presents to users, but could not verify how their data is handled on its servers. This limited our ability to apply utilitarianism confidently, as we lacked sufficient evidence to assess the likelihood and severity of potential harms against the benefits. As anticipated in Part 1, we therefore relied on Kantian deontology to establish ethical boundaries based on individual’s rights, rather than consequences we could not fully verify.


## 6. Recommendations for Improving Ethical Standing
Our recommendations follow from the ethical concerns identified above and the theories we applied to them. We distinguish between actions that TuJu's engineers can implement through technical changes and policy decisions that require the involvement of LLM and Prosignal. 

**Issue 1: Public CCTV feed.**

For the CCTV feed, we recommend that TuJu's engineers implement automatic blurring of vehicle registration plates and faces before CCTV images are displayed in the application. This would reduce the risk of identifying individuals through publicly accessible footage. They should also introduce an automatic warning when a CCTV feed stops updating, clearly informing users that the displayed footage may be outdated rather than relying on drivers to check the timestamp themselves (clauses 1.03, 3.10). The operators should also state the feature's privacy risks in the Privacy Policy (clause 1.04). As discussed in Section 5, blurring preserves the utilitarian benefit of allowing drivers to assess traffic conditions and incidents, while reducing the privacy intrusion that concerns Kantian deontology (Woods, 2017; Golann et al., 2026). 

**Issue 2: Consent and secondary data uses.**

LLM and Prosignal should separate consent option for navigation, advertising, analytics and government data sharing. Users should be able to accept or decline each optional data use without being forced to agree all of them to access navigation. Engineers should also ensure that the Privacy Policy and Terms are presented before registration so users understand how their information will be collected and used (clause 3.12). Additionally, the App Store's "manage your privacy choice" link should direct users to the actual privacy settings rather than the Deletion Policy (clause 1.06). For government traffic planning, TuJu should share aggregated road-segment traffic counts instead of identifiable individual journeys, as this provides useful traffic information without unnecessarily exposing users' travel histories (clause 1.02). These recommendations are supported by both ethical theories,  Kantian deontology emphasises users' right to refuse optional data collection, while utilitarianism finds little benefit for users when identity-linked advertising mainly benefits operators and advertisers. 


<!-- OUTLINE (draft)
- Issue 1 CCTV: blur plates/faces or lower the resolution; show "last updated" time and a warning when a feed is frozen; state privacy risks in the Privacy Policy (1.03, 1.04, 3.10)
  (theory: compromise, since it keeps the utilitarian traffic benefit and meets Kant's objection)
- Issue 2 Consent: separate switches for navigation vs ads/analytics/government sharing; add a "Decline" option; show Privacy Policy & Terms BEFORE sign-up; make "manage privacy choices" open real settings (1.02, 1.06, 3.12)
  (theory: both agree, Kant = real choice; utilitarianism = the benefit currently goes only to operators)
- Issue 3 Minimisation: make name & phone optional; allow non-Malaysian numbers; publish retention periods (PDPA s.10); explain "anonymised" (1.07, 2.05, 3.12, 3.13)
  (theory: both agree, rule utilitarianism = less data, less breach harm; Kant = use data only for its stated purpose)
- Issue 4 Deletion: keep the 30-day soft delete but say why; let Google/Apple users verify via their provider or an email code; rename "Data Security" to "Delete account"; let users delete saved data immediately (1.03, 2.05, 3.12, 3.13)
  (theory: partial conflict, utilitarianism justifies the soft delete; Kant requires easy control)
-->
