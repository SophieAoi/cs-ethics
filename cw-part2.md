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

TuJu is a highway navigation app launched in November 2025 by the Malaysian Highway Authority (Lembaga Lebuhraya Malaysia, LLM) with Prosignal Consortium Sdn Bhd (Carz Automedia, 2025). It combines navigation built on Google mapping data with live toll and traffic information, images from LLM's 33 highway CCTV cameras and an SOS assistance screen (Carz Automedia, 2025; Bernama, 2026). Its Privacy Policy also describes e-wallet toll payments (TuJu, 2023a). The app is free on both the App Store and Google Play, and serves Malaysian highways only. TuJu's intended audience is anyone who drives on Malaysia's highways, from daily commuters to people travelling home for festivals. The government has actively promoted it to this audience: during Aidilfitri 2026, a deputy minister urged highway users to use TuJu to avoid congestion (Bernama, 2026). Its users therefore include many people who would not normally seek out a new app, and who may trust it because it carries official backing.

TuJu matters beyond its size because it is a public-private system. It is run jointly by a government agency and a private consortium (TuJu, 2026), and it turns public infrastructure, such as highway cameras, into features of a consumer app. It also collects the same kinds of data as commercial apps, including precise location, identity-linked details and data used for advertising and analytics. This makes it a useful case for asking who is responsible when a state-endorsed app handles personal data, and what software engineers owe users when key decisions are made by their employers and public authorities. In Part 1, we identified four ethical issues: the public CCTV feed, bundled consent for secondary data uses, data minimisation and retention, and barriers to account deletion. This report builds on those findings. We first identify the stakeholders affected by each issue, including road users who never use the app. We then assess where TuJu aligns with, partly meets or diverges from specific clauses of the SE Code of Ethics, and explain where the Code cannot resolve a dilemma. We apply utilitarianism and Kantian deontology to that dilemma and compare their conclusions. Finally, we reflect on where the two approaches conflict and make recommendations grounded in that analysis.

## 2. Involved Stakeholders
TuJu affects far more people than its registered users. Its stakeholders include the state bodies that promote it, operate it and receive its data, the private consortium that built it, its developers and technology partners, and people who never install it but appear in its camera feeds. Events since Part 1 have also changed who uses TuJu and why. On 20 October 2026 the Prime Minister urged Malaysians to switch from Waze to TuJu, citing data security and personal data protection, and civil servants were barred from using Waze (Bernama, 2026b). The relationship between state promotion and user autonomy is therefore central to this section. Table 3 summarises each stakeholder, and the subsections below explain the most significant effects. Our evidence describes observed behaviour and declared practice, not the operators' internal decisions.

**Table 3. TuJu's stakeholders**

| Stakeholder | Type | Issues | Effect | Evidence | Stated justification |
|---|---|---|---|---|---|
| Registered drivers | Direct | 2, 3 | Must accept bundled secondary uses; location kept with no stated period | Figs 4–7 | Service improvement and analytics (Privacy Policy) |
| Social sign-in users | Direct (subgroup) | 4 | Deletion form asks for a password they never set | Fig 10 | None stated |
| Non-Malaysian drivers | Direct (subgroup) | 3 | Email registration fixed to "MY" prefix | Fig 6 | None stated |
| Civil servants | Direct (state-steered) | 2 | Waze banned under threat of disciplinary action; TuJu named as the alternative | Bernama (2026c, 2026d) | Data security against foreign misuse |
| PM, NSC, Cabinet | Promoter | 2 | Pushed adoption at national scale | Bernama (2026b) | Data security and personal data protection |
| LLM | Operator and data recipient | 1–4 | Owns the CCTV; may receive users' data; accountable for failures | Fig 4; Malay Mail (2026) | Highway safety; "not a navigation application like Waze" |
| Prosignal Consortium | Operator (private) | 2, 3 | Possible commercial interest in advertising data | Fig 5 | Not publicly stated |
| Developers | Workers | All | Built consent and deletion flows under time pressure | Figs 1, 4, 10; Bernama (2026e) | Recovery and improvement work |
| Google; ad, analytics and payment partners | Business partners | 2, 4 | Receive data; deletion reach unclear | Fig 5; Chee (2026) | Service provision |
| Road users on CCTV | **Indirect** | 1 | Shown publicly without consent | Figs 1–2 | Traffic awareness |
| Potential misusers | **Indirect** | 1 | Could track vehicles; could be misled by stale feeds | Fig 1 | n/a |
| PDP Commissioner | **Indirect** (regulator) | 2–4 | Limited reach over government data use (PDPA s.3) | PDPA | n/a |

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

### 2.4 Business Partners and Third-Party Service Providers

TuJu's Privacy Policy identifies several categories of external organisations involved in its services, including mapping providers, toll operators, payment processors and cloud service providers (TuJu, 2023a). Their interests include delivering contracted services, processing necessary information and maintaining reliable integration with the application.

Mapping services may require location information to provide navigation, while payment related organisations may process transaction information for toll services. However, the Privacy Policy also describes sharing information for operational purposes, raising questions about whether recipients and uses are sufficiently transparent to users (Issues 2 and 3). The policy states that navigation information shared with mapping providers is anonymised and aggregated, but the examined statements do not explain how those protections are implemented. Consequently, the investigation cannot independently establish the effectiveness of the stated safeguards.

Third party involvement also complicates account deletion (Issue 4). Although the published Deletion Policy describes permanent deletion after 30 days, it does not explicitly clarify whether previously shared information is erased from every external provider's systems (TuJu, 2023b). This does not demonstrate that third parties retain information improperly; rather, it leaves users unable to verify the scope of the promised deletion.

A potential conflict therefore exists between the operational benefits of exchanging information across services and users' expectations that personal information remains limited to necessary purposes. Importantly, the investigation establishes categories of declared recipients, not the identity or actual processing behaviour of every external organisation.

### 2.5 Indirect Stakeholders: Non Users and the Wider Public

TuJu also affects individuals who have never registered for or used the application. These include highway drivers, passengers and other road users whose vehicles or activities may appear in the CCTV imagery made accessible through its Traffic Cam feature.

Unlike registered users, these individuals do not interact with TuJu's consent screens or account settings. Nevertheless, footage originally collected for highway monitoring becomes accessible to application users (Issue 1). Depending on camera positioning and image quality, this may expose identifiable vehicles or occupants to a wider audience. The investigation did not establish that particular individuals were identifiable, but the broader distribution of surveillance imagery creates a foreseeable privacy concern.

This distinction is consistent with Nissenbaum's (2010) contextual integrity framework, which considers whether information flows are appropriate to their original context. Highway surveillance intended for traffic management and the distribution of camera imagery through a consumer application involve different audiences and expectations. Even when footage originates in a public environment, expanding access may alter the privacy implications for those recorded.

The competing interests are particularly evident here. App users benefit from viewing traffic conditions, while non users may experience privacy risks without receiving a direct opportunity to influence how the footage is distributed. The wider public may also benefit indirectly from improved traffic awareness, but these collective advantages do not eliminate the need to consider individuals who have limited control over their exposure.

### 2.6 Stakeholder Conflicts and Distribution of Responsibility

Across the four issues, a recurring imbalance emerges between stakeholders who can influence TuJu's operation and those who experience its consequences. Operating organisations can potentially determine service priorities and data governance requirements, while developers implement and maintain technical mechanisms within their authority. Registered users exercise control mainly through the interfaces provided, whereas non users appearing in CCTV imagery have no equivalent opportunity.

The conflicts are not identical. CCTV access creates a tension between collective traffic awareness and individual privacy (Issue 1). Consent and retention practices involve competing interests in service improvement, information processing and personal autonomy (Issues 2 and 3). Account deletion creates a further tension between maintaining organisational records and respecting users' decisions to discontinue participation (Issue 4).

These relationships demonstrate why responsibility cannot be assessed solely by identifying who developed the application. Organisational authority, technical implementation and third-party processing may all contribute to an outcome, although their precise responsibilities cannot be established without further evidence. The stakeholder analysis therefore provides a foundation for examining how the Software Engineering Code of Ethics applies when public benefit, organisational priorities and individual rights come into conflict.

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

### Issue 3: Data Minimisation and Retention
SE Clauses: 1.07, 2.05, 3.12, 3.13

SE clauses clearly outline the duties of software engineer as a profession. In this case, data handling, minimisation, confidentiality, lawful authorisation, and non discrimination were clearly defined. It indeed covers all criteria in the aspects of data hygiene and professional responsibility. However, it lacks a mechanism to weigh on business utility against low probability but high risk incidents. For instance, user-data breaches which can cause deadly consequences.

Utilitarianism (Mill, 1863) supports data minimisation and retention instead of business utility such as marketing analytics and AI training. Particularly, data minimisation as the universal rule that only collect and retain the data as long as it is crucial for certain purposes or having some legal obligations. Conversely, applications that keep redundant, obsolete, or trivial data will create digital litter that inflate extra storage costs and leave chances for cybercriminals. In this case, the risk of a possible catastrophic incident outweighs the business utility.

Unsurprisingly, Kantian deontology (Kant, 1785/1998) has the same thought as application operators have the duty to use data only for certain purposes and is understood by users. In this case, Tuju collects full personal details such as full name, email, password and phone number just for the authorised purpose during sign-in. In fact, only email and password are being used for log-in purposes.  Besides, they never mention the retention period of those collected data and used “including but not limited to” wording to confuse users. This is considered unethical by the theory.

### Issue 4: User Control and the Right to Deletion 
SE Clauses: 1.03, 2.05, 3.12, 3.13

The SE clauses are insufficient on here as they are silent to the right deletion or data erasure issue. Certainly, account deletion and retention are managed by the operator and the data structure rather than developer choice. SE Code cannot judge whether deletion barriers in the application cause unethical obstruction.

Kantian deontology (Kant, 1785/1998) says users should have full autonomy (frictionless) on managing their personal data. In Tuju, users are given a 30-days soft deletion period which is good for users that might consider reverting the deletion. However, users cannot revoke the data immediately which means they are forced to wait for complete deletion only when the 30-day soft deletion period has ended. Besides, users are being required to enter the password confirmation form for deletion even for social sign-in users. This is a design mistake and should be refined for those specific cases. 

Contrary to that, Utilitarianism (Mill, 1863) focuses on whether full autonomy deletion impacts the system’s operations or legal obstruction. For example, hard-deleting accounts that are being investigated on reporting false incidents (flood, crash). In that case, users can easily get away from legal sanctions once they hard-deleted the account. Besides, users should be able to delete their navigation history or saved home/work locations to minimise the risk of being profiled or cybercriminal impersonation. In Tuju, they do not allow users to hard-delete their account using 30-days soft deletion. Apart from this, they neither save the user's navigation history or save location as the application feature but we have no clue whether the data is stored at the server-side. Therefore, users should be restricted on certain deletion considered on the legal obstructions and system’s operations.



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
LLM and Prosignal should separate consent option for navigation, advertising, analytics and government data sharing. Users should be able to accept or decline each optional data use without being forced to agree all of them to access navigation. Engineers should also ensure that the Privacy Policy and Terms are presented before registration so users understand how their information will be collected and used (clause 3.12). Additionally, the App Store's "manage your privacy choice" link should direct users to the actual privacy settings rather than the Deletion Policy (clause 1.06). For government traffic planning, TuJu should share aggregated road-segment traffic counts instead of identifiable individual journeys, as this provides useful traffic information without unnecessarily exposing users' travel histories (clause 1.02). These recommendations are supported by both ethical theories,  Kantian deontology emphasises users' right to refuse optional data collection, while utilitarianism finds little benefit for users when identity-linked advertising mainly benefits operators and advertisers. 

**Issue 3: Data minimisation and retention.**<br>
TuJu should collect only the personal information necessary for its services. Since users who sign in through Apple can access the map without providing a phone number, email registration should also make names and phone numbers optional. The application should additionally accept international phone numbers to avoid excluding visitors from other countries (clauses 3.12, 1.07). Furthermore, the operators should limit and clearly state how long users' location and journey data are stored, in line with the PDPA's Retention Principle, which forbids keeping data longer than its purpose requires (Malaysia, 2010, s.10). They should also explain how analytics data is anonymised to help users understand how their personal information is protected (clause 3.13). These recommendations are supported by both ethical theories. Rule utilitarianism encourages collecting less personal information because reducing the amount of stored data also reduces potential harm in the event of a data breach. Meanwhile, Kantian deontology emphasises that users' personal information should only be collected and used for purposes they understand and have agreed to.

**Issue 4: Account Deletion.**<br>
TuJu's engineers should provide alternative methods for verifying account deletion requests, such as confirmation through Google or Apple, or a one-time verification code sent by email. This would avoid requiring users to enter a password they never created when registering through a third-party account (clauses 1.03, 3.12). The existing 30-day soft deletion period may be retained to allow users to recover their accounts and enable the operators to address potentially false incident reports. However, TuJu should clearly explain why this retention period is necessary and ensure that users' data is not used for any other purpose during this time (clause 3.13). The operators should also clarify whether data stored by third-party service providers is included in the deletion process (clause 2.05). These measures balance the utilitarian justification for retaining data temporarily with the Kantian principle that users should have meaningful control over their personal information. 

**Table 1. Summary of recommendations**

| Issue | Recommendation | Who acts | Theory basis |
| --- | --- | --- | --- |
| 1. CCTV feed | - Blur plates and faces<br>• Warn when a feed is stale<br>- Disclose privacy risks | Engineers; operators | Compromise between utilitarianism and Kant |
| 2. Consent | - Separate opt-ins with a Decline option<br>- Show policies before sign-up<br>- Fix privacy-choices link<br>- Share road-segment counts | Operators decide; engineers build | Both theories agree |
| 3. Minimisation | - Optional name and phone<br>- Accept foreign numbers<br>- Publish retention periods<br>- Explain anonymisation | Engineers; operators | Both theories agree |
| 4. Deletion | - Provider or email verification<br>- State purpose of 30-day period<br>- Confirm third-party deletion | Engineers; operators | Partial conflict, balanced |

