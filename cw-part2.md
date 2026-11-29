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
TuJu affects far more people than its registered users. Its stakeholders include the state bodies that promote it, operate it and receive its data, the private consortium that built it, its developers and technology partners, and people who never installed it but appear in its camera feeds. Following feedback on Part 1, we also examined the events of October 2026, which Part 1 did not cover and which changed who uses TuJu and why. On 20 October 2026 the Prime Minister urged Malaysians to switch from Waze to TuJu, citing data security and personal data protection (Bernama, 2026b), and civil servants were barred from using Waze (Bernama, 2026c). TuJu was no longer an optional highway tool used by a few motorists but a nationally endorsed alternative, and LLM reported more than 700,000 downloads (The Sun, 2026). The relationship between state promotion and user autonomy is therefore central to this section. Table 1 summarises each stakeholder, and the subsections below explain how the features identified in Part 1 affect them and what evidence shows it. Our evidence describes observed behaviour and declared practice, not the operators' internal decisions.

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

Drivers use TuJu for highway traffic updates, CCTV views and SOS assistance. Their interests are reliable information, safe travel and control over their personal data. Our evidence shows that the second and third interests are both weakened.

The clearest effect is on consent (Issue 2). Every user must pass a "User Tracking Permission" screen listing fifteen data categories, including precise location and financial information, and stating that data may be shared with a government body. Its only control is Continue (Figure 1). A driver who only wants to check traffic on the North–South Expressway therefore cannot separate that purpose from advertising, analytics or government analysis. Either they accept everything or they cannot use the app. The App Store label confirms that the data is used for third-party advertising and is linked to identity (Figure 2), so the secondary uses are tied to the individual driver rather than to anonymous traffic patterns.

Drivers are also affected by how much data is collected and how long it is kept (Issue 3). Email registrants must give a full name and a Malaysian phone number, yet Apple sign-in reached the map without asking for a phone number (Figure 3). This suggests the phone number is not technically necessary for the service. Location data is retained for analytics with no stated period (Figure 4). For a highway app, that data includes regular commutes, which over time can reveal where a driver lives and works.

Two subgroups carry extra burdens. Google and Apple sign-in users never create a TuJu password, yet the deletion form asks for one and offers no alternative (Figure 5; Issue 4). These users can join with one tap but may be unable to leave, so the people who chose the most convenient sign-in route are the ones with the least control over their data. Non Malaysian drivers, such as Singaporean commuters or tourists, may be unable to register by email because the phone field is fixed to the "MY" prefix (Figure 3). For them, the only route into the app may be through a Google or Apple account, which then leads to the deletion barrier above.

### 2.2 Civil Servants

Civil servants became a distinct stakeholder group in October 2026. Those who use Waze while on official duty now face disciplinary action under public-service conduct rules (Bernama, 2026c). They are not formally required to use TuJu: the communications minister said that what mattered was avoiding Waze, and encouraged people to consider other local and foreign navigation apps (Bernama, 2026d). However, TuJu is the alternative that the Prime Minister and the National Security Council named.

This makes civil servants' position different from that of ordinary drivers. Their choice of navigation app is now shaped by their employer, backed by the threat of discipline, rather than made freely. An employee told by the government which app to avoid, and which one it recommends, is unlikely to see TuJu as one neutral option among many. Once they install it, they meet the same Continue-only consent screen as everyone else, which states that their data may be shared with a government body (Figure 1). A civil servant steered towards TuJu by the state may therefore end up sharing their movements with the state. Their employer sits on both sides of the relationship: it influences which app they use and may receive the data that app collects.

### 2.3 The State: Promoter, Operator and Data Recipient

The state plays three roles in TuJu, and these roles explain why it is not simply another app operator. First, it promotes TuJu: the Prime Minister, the National Security Council and ministers urged the public to adopt it (Bernama, 2026b, 2026c). Second, it operates TuJu through LLM, which owns the highway CCTV network that the Traffic Cam feature displays (Issue 1). Third, it may receive users' data, since the consent screen says data may be shared with a government body for road-user analysis (Figure 1; Issue 2).

The state's stated justification for promoting TuJu is data protection: Malaysians' movement data would be safer with a local app than with Waze (Bernama, 2026b). Our evidence complicates this claim. The PDPA does not apply to the Federal and State Governments (s.3), so data passed to them falls outside the law's main safeguards, such as the Notice and Choice and Retention Principles. A driver who switches to TuJu for privacy reasons may therefore move their data from a private company that the PDPA covers to a government recipient that it does not. Experts made a similar point, arguing that local ownership alone does not guarantee digital sovereignty (Kamal, 2026). When the body asking users to consent, the body endorsing the app and the body receiving the data are all part of the same state, users have no independent party to rely on.

The state's account of TuJu is also inconsistent. While ministers presented it as a Waze replacement, LLM's chairman said it "is not a navigation application like Waze". He described it as a supplementary tool for toll-road users and stranded motorists (Malay Mail, 2026). When users reported failures, the Prime Minister apologised (The Vibes, 2026) and the government asked both LLM and Prosignal to explain the problems (Bernama, 2026d). One arm of the state promoted the app, another operated it, and responsibility was then shared with a private partner. This is the problem of many hands in practice.

### 2.4 Prosignal Consortium and Developers

Prosignal Consortium developed TuJu under a memorandum of understanding signed with LLM in 2022 (Bernama, 2026d), and is listed as the contact on the app store pages. Its interests are delivering a working product, meeting its obligations to LLM and possibly earning a return. The App Store label declares that data is used for third-party advertising and marketing (Figure 2), which suggests a commercial interest in users' data. Yet when asked whether TuJu earns income for LLM, its chairman said he would need to check (Malay Mail, 2026). Who profits from users' data, and on what terms, is therefore not publicly known. This matters for drivers, because they cannot judge whether the advertising uses they accept serve public road management or a private company's revenue.

Developers, designers and testers built the features we examined. They implemented the Continue-only consent screen and the password-only deletion form, so they contributed directly to Issues 2 and 4. Birsch's (2004) criteria for moral accountability (causation, knowledge, intent, capacity and freedom) help separate their share of responsibility from that of the organisations above them. On causation and knowledge, developers are clearly involved, since the deletion flaw would be visible in basic testing with a social sign in account. On capacity and freedom, however, their position is weaker. Decisions about which data to collect, who receives it and whether to promote the app nationally sat with the operators and the government, not with individual engineers.

The October events also show how operating conditions affected the development team. The sudden surge in users after 20 October was followed by an outage and recovery work targeted for completion by 6 November (Bernama, 2026e). This is the kind of time pressure that commonly leads to inadequate testing. The frozen feed in Figure 6, timestamped 26 October, falls within this period. That may explain the fault, but users were not shown any warning that the image might be outdated.

### 2.5 Business Partners and Third Parties

TuJu relies on several external organisations, and drivers' data reaches them in ways users cannot easily see. TuJu is built on Google mapping data, and by early November 2026 its Navigation button opened Google Maps instead of TuJu's own navigation on both Android and iOS (Chee, 2026). This change came after our Part 1 tests on version 1.5.5. This creates a contradiction. The state promoted TuJu to keep Malaysians' movement data away from Waze, which is owned by Google, yet TuJu now hands drivers' navigation to Google directly. Drivers who switched apps for data security reasons may therefore be sharing their journeys with the same parent company they were told to avoid.

The App Store label also declares sharing with advertising and analytics providers (Figure 2), and the Privacy Policy describes payment and service partners for features such as e-wallet toll payments (TuJu, 2023a). None of these recipients is named, so drivers cannot check the privacy practices of the organisations receiving their data. Deletion is also affected (Issue 4). The Deletion Policy promises permanent deletion after 30 days but does not say whether copies held by these partners are deleted too (TuJu, 2023b). A driver who deletes their account cannot know whether their data has actually left every system.

### 2.6 Indirect Stakeholders

Road users captured on CCTV are TuJu's most important indirect stakeholders. Drivers, passengers and motorcyclists on monitored highways never see TuJu's consent screen, yet their vehicles are shown to anyone with the app (Figures 6–7; Issue 1). They cannot opt out, and no public document tells them the footage is shared in this way. Footage collected for traffic management now reaches a public audience. Nissenbaum (2010) argues that such a change of context is a privacy harm in itself, even when the original recording was lawful. The CCTV feature also remained available while navigation was down in October (New Straits Times, 2026), so exposing non users continued even when the app's main benefit to users did not.

The CCTV feature also creates a group of potential misusers, which answers the question of whether anyone could take advantage of TuJu's weaknesses. Anyone can view live highway feeds without giving a reason or proving a need, so someone who knows a person's usual route and time could watch for their vehicle. Unreliability creates a second risk: a stale feed shown without warning could mislead drivers about accidents or congestion ahead, leading them into the problems the app is meant to help them avoid. We have not observed misuse, but both risks follow from features we tested.

Finally, the Personal Data Protection Commissioner is affected as the regulator. Because the PDPA does not apply to the Federal and State Governments (s.3), its oversight of data shared with government bodies is limited. A state endorsed app that sends data to government recipients therefore sits partly outside the regulator's reach.

### 2.7 Stakeholder Conflicts

Across all four issues, a consistent pattern emerges: those who decide how TuJu works gain its benefits, while its costs fall on those with the least say. The state gains traffic data and support for its policy of moving people away from Waze. Prosignal may gain commercial value from advertising data. Drivers, by contrast, cannot refuse secondary data uses (Issue 2), cannot limit how long their data is kept (Issue 3) and, if they used social sign-in, may be unable to delete their account (Issue 4). Civil servants have their choice of app shaped by their employer. Road users on CCTV bear a privacy cost without receiving any benefit from the app (Issue 1).

State promotion widens this gap. Official endorsement encourages people to trust TuJu and moves them towards an app whose consent screen offers no real choice. The more successful the promotion, the more people are exposed to these practices. Since many of the key decisions lie with the government and the operators rather than with developers, Section 3 examines where the SE Code applies to TuJu and where it cannot reach.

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

**Table 2. Summary of recommendations**

| Issue | Recommendation | Who acts | Theory basis |
| --- | --- | --- | --- |
| 1. CCTV feed | - Blur plates and faces<br>• Warn when a feed is stale<br>- Disclose privacy risks | Engineers; operators | Compromise between utilitarianism and Kant |
| 2. Consent | - Separate opt-ins with a Decline option<br>- Show policies before sign-up<br>- Fix privacy-choices link<br>- Share road-segment counts | Operators decide; engineers build | Both theories agree |
| 3. Minimisation | - Optional name and phone<br>- Accept foreign numbers<br>- Publish retention periods<br>- Explain anonymisation | Engineers; operators | Both theories agree |
| 4. Deletion | - Provider or email verification<br>- State purpose of 30-day period<br>- Confirm third-party deletion | Engineers; operators | Partial conflict, balanced |

## References

<div style="padding-left: 2em; text-indent: -2em;">

ACM/IEEE-CS Joint Task Force (1999) *Software Engineering Code of Ethics and Professional Practice (Version 5.2)*. New York: ACM. Available at: <https://www.acm.org/code-of-ethics/software-engineering-code> (Accessed: 28 October 2026).

Bernama (2026a) 'Highway users urged to use TuJu app during Aidilfitri to avoid congestion', *Bernama*, 13 March. Available at: <https://bernama.com/en/news.php?id=2534174> (Accessed: 28 October 2026).

Bernama (2026b) 'Govt encourages people to use TuJu navigation app, to replace Waze – PM Anwar', *Bernama*, 20 October. Available at: <https://bernama.com/en/news.php?id=2623213> (Accessed: 29 November 2026).

Bernama (2026c) 'Civil servants who defy Waze ban face disciplinary action – MKN', *Bernama*, 22 October. Available at: <https://www.bernama.com/en/general/news.php?id=2623947> (Accessed: 29 November 2026).

Bernama (2026d) 'LLM, Prosignal should provide explanation over TuJu app glitches – Fahmi', *Bernama*, 23 October. Available at: <https://www.bernama.com/en/general/news.php?id=2624699> (Accessed: 29 November 2026).

Bernama (2026e) 'TuJu apologises for navigation disruption, targets recovery in two weeks', *Bernama*, 23 October. Available at: <https://www.bernama.com/en/general/news.php?id=2624789> (Accessed: 29 November 2026).

Birsch, D. (2004) 'Moral responsibility for harm caused by computer system failures', *Ethics and Information Technology*, 6(4), pp. 233–245. doi:10.1007/s10676-005-5609-5.

Carz Automedia (2025) 'TuJu app goes live with real-time traffic, toll and emergency tools', *Carz Automedia Malaysia*, November. Available at: <https://carz.com.my/2025/11/tuju-app-goes-live-with-real-time-traffic-toll-and-emergency-tools> (Accessed: 1 November 2026).

Chee, I. (2026) 'TuJu now redirects users to Google Maps for navigation purposes', *Lowyat.NET*, 3 November. Available at: <https://www.lowyat.net/2026/409087/tuju-redirects-google-maps-navigation/> (Accessed: 29 November 2026).

Golann, J.W., Bougher, L., Hall, R. and Espenshade, T.J. (2026) 'Sharing big video data: Ethics, methods, and technology', *Sociological Methods & Research*, 55(1), pp. 340–372. doi:10.1177/00491241241277524.

Information Commissioner's Office (2023) *What is valid consent?* Available at: <https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/consent/what-is-valid-consent/> (Accessed: 29 November 2026).

Kamal, H. (2026) 'TuJu must prove it protects users' data before replacing Waze – experts', *The Sun*, 22 October. Available at: <https://thesun.my/news/tuju-must-prove-it-protects-users-data-before-replacing-waze-experts> (Accessed: 29 November 2026).

Kant, I. (1998) *Groundwork of the Metaphysics of Morals*. Translated by M. Gregor. Cambridge: Cambridge University Press. (Originally published 1785).

Malay Mail (2026) 'TuJu built for stranded motorists on expressways, not to rival Waze, says highway authority chief', *Malay Mail*, 27 October. Available at: <https://www.malaymail.com/news/malaysia/2026/10/27/tuju-built-for-stranded-motorists-on-expressways-not-to-rival-waze-says-highway-authority-chief/240730> (Accessed: 29 November 2026).

Malaysia (2010) *Personal Data Protection Act 2010 (Act 709)*.

Mill, J.S. (1863) *Utilitarianism*. London: Parker, Son, and Bourn.

New Straits Times (2026) 'TuJu goes offline a day after being promoted as Waze alternative', *New Straits Times*, 22 October. Available at: <https://www.nst.com.my/news/nation/2026/10/1561137/tuju-goes-offline-day-after-being-promoted-waze-alternative-watch> (Accessed: 29 November 2026).

Nissenbaum, H. (2010) *Privacy in Context: Technology, Policy, and the Integrity of Social Life*. Stanford: Stanford University Press.

The Sun (2026) 'TuJu hits 700,000 downloads as alternative to Waze', *The Sun*, 22 October. Available at: <https://thesun.my/news/tuju-hits-700000-downloads-as-alternative-to-waze/> (Accessed: 29 November 2026).

The Vibes (2026) 'Anwar apologises over TuJu glitches, blames delays on app improvements', *The Vibes*, 23 October. Available at: <https://www.thevibes.com/articles/news/128709/anwar-apologises-over-tuju-glitches-blames-delays-in-app-improvements> (Accessed: 29 November 2026).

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
