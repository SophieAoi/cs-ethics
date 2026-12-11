<div align="center">

# TuJu Ethical Review – Part 2

**COMP3041 Professional Ethics – Group O**

| Name | StudentID |
| --- | --- |
| Sophie Tejasukmana Onuki | 20718618 |
| Xin Nie Yew | 20615031 |
| Zhi Jian Tsen | 20703544 |
| Shajalal Mosharof | 20573337 |
| Raihan Haris Mohammad | 20590948 |

</div>

---

## Contents

- [1. Introduction](#1-introduction)
- [2. Involved Stakeholders](#2-involved-stakeholders)
  - [2.1 Registered Drivers](#21-registered-drivers)
  - [2.2 Civil Servants](#22-civil-servants)
  - [2.3 The State: Promoter, Operator and Data Recipient](#23-the-state-promoter-operator-and-data-recipient)
  - [2.4 Prosignal Consortium and Developers](#24-prosignal-consortium-and-developers)
  - [2.5 Business Partners and Third Parties](#25-business-partners-and-third-parties)
  - [2.6 Indirect Stakeholders](#26-indirect-stakeholders)
  - [2.7 Stakeholder Conflicts](#27-stakeholder-conflicts)
- [3. Analysis Using the SE Code of Ethics](#3-analysis-using-the-se-code-of-ethics)
  - [3.1 Public CCTV Feed](#31-public-cctv-feed)
  - [3.2 Consent and Secondary Data Uses](#32-consent-and-secondary-data-uses)
  - [3.3 Data Minimisation and Retention](#33-data-minimisation-and-retention)
  - [3.4 Account Deletion](#34-account-deletion)
- [4. Application of Ethical Theories](#4-application-of-ethical-theories)
  - [4.1 Public CCTV Feed](#41-public-cctv-feed)
  - [4.2 Consent and Secondary Data Uses](#42-consent-and-secondary-data-uses)
  - [4.3 Data Minimisation and Retention](#43-data-minimisation-and-retention)
  - [4.4 Account Deletion](#44-account-deletion)
  - [4.5 The Section 3.4 Dilemma: Identifiable Journeys versus Road-Segment Counts](#45-the-section-34-dilemma-identifiable-journeys-versus-road-segment-counts)
  - [4.6 Summary](#46-summary)
- [5. Critical Reflection](#5-critical-reflection)
- [6. Recommendations for Improving Ethical Standing](#6-recommendations-for-improving-ethical-standing)
  - [6.1 Public CCTV Feed](#61-public-cctv-feed)
  - [6.2 Consent and Secondary Data Uses](#62-consent-and-secondary-data-uses)
  - [6.3 Data Minimisation and Retention](#63-data-minimisation-and-retention)
  - [6.4 Account Deletion](#64-account-deletion)
- [References](#references)
- [Appendix A: Screenshot Evidence](#appendix-a-screenshot-evidence)
  - [A.1 Figure Index](#a1-figure-index)
  - [A.2 Additional Screenshots](#a2-additional-screenshots)

## 1. Introduction

TuJu is a highway navigation app launched in November 2025 by the Malaysian Highway Authority (Lembaga Lebuhraya Malaysia, LLM) with Prosignal Consortium Sdn Bhd (Carz Automedia, 2025). It combines navigation built on Google mapping data with live toll and traffic information, images from LLM’s 33 highway CCTV cameras and an SOS assistance screen (Carz Automedia, 2025; Bernama, 2026a). Its Privacy Policy also describes e-wallet toll payments (TuJu, 2023a). The app is free on both the App Store and Google Play, and serves Malaysian highways only. TuJu’s intended audience is anyone who drives on Malaysia’s highways, from daily commuters to people travelling home for festivals. The government has actively promoted it to this audience: during Aidilfitri 2026, a deputy minister urged highway users to use TuJu to avoid congestion (Bernama, 2026a). Its users therefore include many people who would not normally seek out a new app, and who may trust it because it carries official backing. In October 2026 that backing became national: the Prime Minister urged all Malaysians to switch from Waze to TuJu, and the app passed 700,000 downloads (Bernama, 2026b; The Sun, 2026).

TuJu matters beyond its size because it is a public-private system. It is run jointly by a government agency and a private consortium (TuJu, 2026), and it turns public infrastructure, such as highway cameras, into features of a consumer app. It also collects the same kinds of data as commercial apps, including precise location, identity-linked details and data used for advertising and analytics. This makes it a useful case for asking who is responsible when a state-endorsed app handles personal data, and what software engineers owe users when key decisions are made by their employers and public authorities. In Part 1, we identified four ethical issues: the public CCTV feed, bundled consent for secondary data uses, data minimisation and retention, and barriers to account deletion. This report builds on those findings. We first identify the stakeholders affected by each issue, including road users who never use the app. We then assess where TuJu aligns with, partly meets or diverges from specific clauses of the SE Code of Ethics, and explain where the Code cannot resolve a dilemma. We apply utilitarianism and Kantian deontology to that dilemma and compare their conclusions. Finally, we reflect on where the two approaches conflict and make recommendations grounded in that analysis.

[↑ Back to contents](#contents)

## 2. Involved Stakeholders

TuJu affects far more people than its registered users. Following feedback on Part 1, we examined the events of October 2026. On October 20th, the Prime Minister urged Malaysians to switch from Waze to TuJu, citing data security and personal data protection (Bernama, 2026b), and civil servants were barred from using Waze (Bernama, 2026c). TuJu became a nationally endorsed app with more than 700,000 downloads (The Sun, 2026), so state promotion and user autonomy are central to this section. Table 1 summarises each stakeholder. Our evidence describes observed behaviour and declared practice, not the operators’ internal decisions.

**Table 1. TuJu’s stakeholders**

| Stakeholder | Type | Issues | Effect | Evidence | Stated justification |
|---|---|---|---|---|---|
| Registered drivers | Direct | 2, 3 | Must accept bundled secondary uses; location kept with no stated period | Figs 1–4 | Service improvement and analytics (Privacy Policy) |
| Social sign-in users | Direct (subgroup) | 4 | Deletion requires a password they never set (iOS: no route; Android: set one by email first) | Fig 5; Section 3.4 | None stated |
| Non-Malaysian drivers | Direct (subgroup) | 3 | Email registration fixed to “MY” prefix | Fig 3 | None stated |
| Civil servants | Direct (state-steered) | 2 | Waze banned under threat of disciplinary action; TuJu named as the alternative | Bernama (2026c, 2026d) | Data security against foreign misuse |
| PM, NSC, Cabinet | Promoter | 2 | Pushed adoption at national scale | Bernama (2026b) | Data security and personal data protection |
| LLM | Operator and data recipient | 1–4 | Owns the CCTV; may receive users’ data; accountable for failures | Fig 1; Malay Mail (2026) | Highway safety; “not a navigation application like Waze” |
| Prosignal Consortium | Operator (private) | 2, 3 | Possible commercial interest in advertising data | Fig 2 | Not publicly stated |
| Developers | Workers | All | Built consent and deletion flows under time pressure | Figs 1, 5, 6; Bernama (2026e) | Recovery and improvement work |
| Google; ad, analytics and payment partners | Business partners | 2, 4 | Receive data; deletion reach unclear | Fig 2; Chee (2026) | Service provision |
| Road users on CCTV | **Indirect** | 1 | Shown publicly without consent | Figs 6–7 | Traffic awareness |
| Potential misusers | **Indirect** | 1 | Could track vehicles; could be misled by stale feeds | Fig 6 | n/a |
| PDP Commissioner | **Indirect** (regulator) | 2–4 | Limited reach over government data use (PDPA s.3) | PDPA | n/a |

### 2.1 Registered Drivers

Drivers want reliable information and control over their data. The consent screen offers only Continue (Figure 1), so a driver who only wants traffic updates must also accept advertising, analytics and government analysis, all linked to their identity (Figure 2; Issue 2). Their location history, which can reveal where they live and work, is kept with no stated period (Figure 3; Issue 3). Two subgroups fare worse. Social sign-in users can join with one tap but may be unable to leave on iOS, since the deletion form asks for a password they never created (Figure 4; Issue 4). Android adds a detour through a password-reset email (Section 3.4). Non-Malaysian drivers may be unable to register by email because of the fixed “MY” prefix (Figure 5), which pushes them towards social sign-in and the same deletion barrier.

### 2.2 Civil Servants

Civil servants who use Waze on official duty now face disciplinary action (Bernama, 2026c). They are not formally required to use TuJu, and the communications minister encouraged people to consider other local and foreign apps (Bernama, 2026d), but TuJu is the alternative the Prime Minister named. Their choice is therefore shaped by their employer under threat of discipline, and TuJu’s consent screen states that their data may be shared with a government body (Figure 1). Their employer thus sits on both sides: it influences which app they use and may receive the data that app collects.

### 2.3 The State: Promoter, Operator and Data Recipient

The state promotes TuJu through the Prime Minister and the National Security Council, operates it through LLM, which owns the CCTV network (Issue 1), and may receive its data (Figure 1; Issue 2). Its stated justification is data protection (Bernama, 2026b), but the PDPA does not apply to the Federal and State Governments (s.3). A driver who switches to TuJu for privacy reasons may therefore move their data from a private company that the PDPA covers to a government recipient that it does not. Experts likewise argued that local ownership alone does not guarantee digital sovereignty (Kamal, 2026). Because the same state asks for consent, endorses the app and receives the data, users have no independent party to rely on.

The state’s account is also inconsistent. While ministers presented TuJu as a Waze replacement, LLM’s chairman said it “is not a navigation application like Waze” but a supplementary tool for toll-road users and stranded motorists (Malay Mail, 2026). When the app failed, the Prime Minister apologised (The Vibes, 2026) and the government asked LLM and Prosignal to explain (Bernama, 2026d). With one arm promoting, another operating and a private partner sharing the blame, this is the problem of many hands (Birsch, 2004, p. 235).

### 2.4 Prosignal Consortium and Developers

Prosignal developed TuJu under a 2022 memorandum of understanding with LLM (Bernama, 2026d). Its interests are delivering a working product, meeting its obligations to LLM and possibly earning a return. The App Store label declares third-party advertising (Figure 2), yet LLM’s chairman could not say whether TuJu earns income (Malay Mail, 2026), so drivers cannot tell whether their data serves road management or private revenue.

Developers built the Continue-only consent screen and the password-only deletion form. Birsch (2004, p. 235) sets out three criteria for moral responsibility: a faulty causal contribution to the harm, intent or negligence, and knowing, being able to know or deliberately ignoring the consequences. Developers plausibly meet all three for the deletion barrier, which basic testing would reveal. However, Birsch also argues that a larger causal role in decision-making brings greater responsibility (p. 238). Decisions about data collection, sharing and national promotion sat with the operators and the government, so developers bear less responsibility for Issues 2 and 3.

The October events also affected the development team. The surge in users after 20 October was followed by an outage, with recovery work targeted for completion by 6 November (Bernama, 2026e). The frozen feed in Figure 6, timestamped 26 October, falls within this period. That pressure may explain the fault, but users were shown no warning that the image might be outdated.

### 2.5 Business Partners and Third Parties

By early November 2026, TuJu’s Navigation button opened Google Maps on both Android and iOS (Chee, 2026), a change made after our Part 1 tests on version 1.5.5 and confirmed in our Android test (Figure 8). The state promoted TuJu to keep movement data away from Waze, a Google subsidiary, yet TuJu now hands drivers’ navigation to Google directly. Its advertising, analytics and payment partners are unnamed (Figure 2; TuJu, 2023a), and the Deletion Policy does not say whether their copies are deleted (TuJu, 2023b; Issue 4).

### 2.6 Indirect Stakeholders

Road users on monitored highways never see TuJu’s consent screen, yet their vehicles are shown to anyone with the app (Figures 6–7; Issue 1). Nissenbaum (2010) treats this move from traffic management to a public audience as a privacy harm in itself. CCTV viewing even stayed available while navigation was down (New Straits Times, 2026), so non-users’ exposure continued when users’ main benefit did not.

The feature also enables potential misusers. Anyone can view live feeds without giving a reason, so someone who knows a person’s route could watch for their vehicle, and a stale feed shown without warning could mislead drivers about incidents ahead. We observed neither, but both follow from features we tested.

Finally, the Personal Data Protection Commissioner is affected as the regulator. Because the PDPA does not apply to the Federal and State Governments (Malaysia, 2010, s.3), the Commissioner’s oversight of data shared with government bodies is limited. A state-endorsed app that sends data to government recipients therefore sits partly outside the regulator’s reach.

### 2.7 Stakeholder Conflicts

Those who decide how TuJu works gain its benefits: the state gains traffic data and support for its Waze policy, and Prosignal may gain advertising value. The costs fall on those with the least say: drivers without real choice, civil servants steered by their employer, and road users on camera. State promotion widens this gap by drawing more people into these practices. Because many of these decisions lie outside developers’ control, Section 3 examines where the SE Code applies and where it cannot reach.

[↑ Back to contents](#contents)

## 3. Analysis Using the SE Code of Ethics

We applied the ACM/IEEE-CS Software Engineering Code of Ethics and Professional Practice (ACM/IEEE-CS Joint Task Force, 1999) to four decisions that affect people using Malaysia’s highways. Our Part 1 walkthrough covered TuJu version 1.5.5 on iOS, and on 8 December 2026 we repeated the key steps on TuJu version 2.0.4 for Android. We did not analyse app store reviews, as the October 2026 events provided more significant new evidence.

> [!NOTE]
> **Scope of the evidence.** The verdicts below concern the screens we used and the policies we read. Some duties, including how engineers report risks or handle confidential records, are only partly visible from outside the project.

### 3.1 Public CCTV Feed

When we left one Traffic Cam feed and reopened it, the timestamp still read 26 October 2026, 05:42:57 (Figure 6). The timestamp lets a driver check the age of an image, but someone looking to see whether a queue has cleared could easily miss it. TuJu gave no warning that the picture might be stale. Under clause 1.03, an engineer approving the feed needs grounds for believing drivers can rely on it safely. Under clause 3.10, we would test what happens when a camera connection drops. On reopening the feed, could a driver tell that the last image was all TuJu had? On Android in December, the feeds we opened were current, but one labelled “LIVE” showed a still image rather than video (Figure 9).

A motorist caught on camera may never use the app, yet anyone viewing the feed can save the image. We could see vehicles. Whether a viewer could identify a particular driver remains uncertain. Under clause 1.04, an engineer who spots a readable plate should alert someone able to change the camera angle or mask the plate. The public documents we reviewed gave road users no indication of this risk. We could not verify what engineers reported to the operator.

| <img src="images/fig1.png" alt="Figure 6: iOS Traffic Cam feed frozen at 26/10/2026 05:42:57" width="300"> | <img src="images/android-livecam.png" alt="Figure 9: Android Live Cam feed labelled “LIVE” but showing a still image" width="200"> |
| :---: | :---: |
| *Figure 6: iOS Traffic Cam feed frozen at 26/10/2026 05:42:57* | *Figure 9: Android Live Cam feed labelled “LIVE” but showing a still image* |

### 3.2 Consent and Secondary Data Uses

After Apple sign-in, TuJu listed fifteen data categories and said information might be shared with a Malaysian government body for road-user analysis. The screen offered one button, “Continue” (Figure 1). The same screen appeared after Google sign-in on Android, before the map. The App Store label declared identity-linked uses including advertising (Figure 2). Its link for managing privacy choices opened the deletion policy. A driver following that link to switch off advertising would learn how to close the account instead. That mismatch is the clearest departure from clause 1.06 on fair communication. Android’s first screen does link to the Privacy Policy, but only as “By continuing, you agree” (Figure 10), so it informs without offering a choice.

The iOS location prompt allowed us to refuse access or grant it once (Figure 3). On Android, TuJu did not prompt us at all, while Android’s permission page showed the store declaration that it may share location data with third parties (Figure 11). Neither answer lets a driver say, “Use my location for directions, but leave it out of advertising.” That missing choice matters under clauses 1.03 and 3.12. Clause 1.02 also asks engineers to weigh the public benefit. Knowing where queues form could help other road users, but that benefit gives little reason to link advertising to a driver’s identity. The store label records the operator’s declaration. Our walkthrough did not establish which transfers took place.

| <img src="images/fig4.png" alt="Figure 1: iOS “User Tracking Permission” screen listing fifteen data categories, with only a Continue button" width="200"> | <img src="images/android-login.png" alt="Figure 10: Android first screen, with the Privacy Policy linked only as “By continuing, you agree”" width="200"> | <img src="images/android-location.png" alt="Figure 11: Android location permission page declaring that TuJu may share location data with third parties" width="200"> |
| :---: | :---: | :---: |
| *Figure 1: iOS “User Tracking Permission” screen listing fifteen data categories, with only a Continue button* | *Figure 10: Android first screen, with the Privacy Policy linked only as “By continuing, you agree”* | *Figure 11: Android location permission page declaring that TuJu may share location data with third parties* |

### 3.3 Data Minimisation and Retention

We reached the map using Apple’s Hide My Email without giving TuJu a phone number. Email registration required a full name and a number with a Malaysian prefix (Figure 5). After Google sign-in on Android, our account page listed the phone number as “Not set”. TuJu’s own sign-in routes show that access to the map is possible with fewer details. The form gives no reason for requiring more. That makes the email route harder to justify under clause 3.12. It also creates a barrier under clause 1.07 for a visitor who relies on email registration and uses a foreign number.

TuJu’s location notice says it retains location data for analytics (Figure 3). Neither the notice nor the privacy policy gives a routine retention period. The policy’s assurance about anonymisation and aggregation covers information sent to mapping providers for navigation (TuJu, 2023a). A driver who taps “Allow Once” still has little basis for knowing how long TuJu will keep a journey for analysis. That weakens the case for authorisation under clause 3.13. Repeated journeys can reveal a home or workplace. The policy commits TuJu to safeguards against unauthorised access, consistent with clause 2.05. We could assess that commitment, but staff access records lay outside our walkthrough.

<img src="images/fig6.png" alt="Figure 5: iOS email registration form with mandatory name and phone number, and a fixed “MY” prefix" width="200">

*Figure 5: iOS email registration form with mandatory name and phone number, and a fixed “MY” prefix*

### 3.4 Account Deletion

TuJu makes “Delete account” visible, gives users 30 days to reconsider and makes the reason for leaving optional (TuJu, 2023b). The difficulty came after Google sign-in. The deletion form asked us to confirm a TuJu password we had never set (Figure 4). Verifying identity protects the account owner, but the form offered no way to confirm through Google. Under clauses 1.03 and 3.12, the owner needs a route they can actually complete. The policy also lists a web route and a support contact, which we did not test. Android adds a route: a Google user is emailed a link to set a password, then returns to finish (Figure 12). We completed deletion this way, and the final screen stated the recovery deadline clearly (Figure 13). However, the link arrived as an automated “Forgot Password” email saying TuJu had received a request to reset the password, with no mention of deletion (Figure 14). Under clause 1.06, a user could mistake it for an unrequested reset and ignore it. Figure 15 compares the two routes.

| <img src="images/fig10.png" alt="Figure 4: iOS deletion form asking for a password after Google sign-in" width="200"> | <img src="images/android-delete-confirm.png" alt="Figure 12: Android deletion screen asking Google sign-in users to set a password by email first" width="200"> | <img src="images/android-reset-email.png" alt="Figure 14: The Android deletion link, sent as an automated “Forgot Password” email" width="200"> |
| :---: | :---: | :---: |
| *Figure 4: iOS deletion form asking for a password after Google sign-in* | *Figure 12: Android deletion screen asking Google sign-in users to set a password by email first* | *Figure 14: The Android deletion link, sent as an automated “Forgot Password” email* |

```mermaid
flowchart TB
    subgraph IOS["iOS 1.5.5"]
        direction TB
        A1["Delete account"] --> A2["Asked to confirm a TuJu password"]
        A2 --> A3["No password set, no Google option:<br>cannot finish in the app"]
    end
    subgraph AND["Android 2.0.4"]
        direction TB
        B1["Delete account"] --> B2["Asked to set a password first"]
        B2 --> B3["“Forgot Password” email<br>with no mention of deletion"]
        B3 --> B4["Set password and return to app"]
        B4 --> B5["Account deleted<br>(30-day recovery)"]
    end
    classDef warn fill:#fde2e1,stroke:#d1242f,color:#000
    classDef ok fill:#dafbe1,stroke:#1a7f37,color:#000
    class A3,B3 warn
    class B5 ok
```

<div align="center"><em>Figure 15: Account deletion routes for Google sign-in users on iOS and Android</em></div>

The recovery period gives TuJu a reason to retain a copy for 30 days. Any other use would need its own authorisation under clause 3.13. TuJu promises permanent deletion from its own system, leaving the fate of service-provider copies unclear (TuJu, 2023b).

One question carries over to Section 4. Suppose traffic planners want identifiable journeys and a driver would decline if asked. Could counts by road segment answer the planners’ question? If identifiable records really would improve planning, clauses 1.02 and 3.12 give engineers reasons to consider both the benefit to other drivers and the privacy of this one. The Code gives no threshold for deciding when that extra benefit could justify proceeding without a separate opt-in.

**Table 2. Clause verdicts for the four issues reviewed**

| Clause and duty | Verdict | Basis and scope |
| --- | --- | --- |
| 1.02 · Weigh interests against the public good | 🟡 **Partly meets** | Traffic analysis has a plausible public benefit. The tracking screen gives drivers no separate choice about secondary uses. |
| 1.03 · Approve software on sound safety and privacy grounds | 🟡 **Partly meets** | The camera timestamp helps drivers judge freshness. A stale image without a warning and the password barrier weaken the case for approval. Android’s email route removes the barrier but adds steps. |
| 1.04 · Disclose potential dangers to appropriate recipients | 🔴 **Diverges** | In user-facing disclosures, the feed gave no stale-image warning and the reviewed documents gave no notice of the privacy risk to motorists. Internal reporting remains unverified. |
| 1.06 · Communicate fairly about software | 🔴 **Diverges** | The privacy-choices link takes users to account-deletion instructions, and Android’s deletion route arrives disguised as a “Forgot Password” email. |
| 1.07 · Consider barriers to access | 🟡 **Partly meets** | Apple sign-in offers a route without a phone number. Email registration can exclude drivers with foreign numbers. |
| 2.05 · Protect confidential information obtained at work (policy commitment) | 🟢 **Aligns** | In its privacy policy, TuJu commits to safeguarding data against unauthorised access. Staff handling of individual journey records remains unverified. |
| 3.10 · Test, debug and review adequately (observed feed behaviour) | 🟡 **Partly meets** | On the freshness check in Figure 6, the timestamp remained visible but a stale-image warning was absent. This verdict concerns the observed behaviour. Test coverage is unknown. |
| 3.12 · Respect the privacy of everyone affected | 🟡 **Partly meets** | Hide My Email and the iOS location choices give users some control. The bundled tracking screen and the password requirement for deletion, a barrier on iOS and an extra step on Android, limit it. |
| 3.13 · Use data only as properly authorised | 🟡 **Partly meets** | The notices explain navigation, analytics and the recovery period. They leave the scope of permission for retaining journey histories unclear. Actual downstream use remains unverified. |

[↑ Back to contents](#contents)

## 4. Application of Ethical Theories

### 4.1 Public CCTV Feed

*SE Code clauses: 1.03, 1.04, 3.10*

The identified SE Code clauses outline the software engineer’s duties regarding safety and testing. However, the Code does not mention the boundary between public surveillance (highway monitoring) and individual privacy rights in public space, nor does it determine when live feeds become intrusive surveillance.

Utilitarianism (Mill, 1863) weighs the collective benefits of real-time traffic visibility against individual privacy harms. Live CCTV feeds help drivers judge how severe congestion is more accurately than congestion lines on a map. However, live feeds can expose identifiable details such as number plates, so the benefits for safety and routing do not automatically outweigh the privacy risk unless identifiers are blurred. Kantian deontology (Kant, 1785/1998) holds that exposing road users on public camera feeds without their consent violates their dignity, regardless of aggregate utility. However, Kant prohibits treating road users merely as a means to public monitoring, not using traffic data as such. Blurring faces and number plates removes personal information and respects road users’ dignity.

Both theories support blurring the feed, although for different reasons: utilitarianism uses blurring to shift the balance of benefit towards public safety, while Kantian deontology uses it to protect individual autonomy.

### 4.2 Consent and Secondary Data Uses

*SE Code clauses: 1.02, 1.03, 1.06, 3.12*

Clause 1.02 (serving the public good through government traffic analysis) and clause 3.12 (respecting user privacy through consent) conflict with each other. The two clauses pull in opposite directions, yet the Code provides no way of deciding which takes priority, especially when secondary sharing is set by the operators.

Kantian deontology (Kant, 1785/1998) holds that valid consent requires a rational and autonomous choice. Consent that cannot be refused without losing access to the service is forced rather than freely given. In TuJu, route navigation and secondary data sharing are bundled behind a single “Continue” button, which forces users to cooperate and treats them merely as data sources. Utilitarianism (Mill, 1863) weighs social benefits against individual harms. Although aggregated traffic insights support public road management, sharing data for commercial advertising concentrates the financial returns with operators and advertisers while transferring the risks of profiling and privacy loss to users.

Both theories reject TuJu’s bundled consent. For Kant, forced agreement ignores users’ rational agency and freedom; for utilitarianism, commercial tracking creates unequal harms that outweigh the benefits to users.

### 4.3 Data Minimisation and Retention

*SE Code clauses: 1.07, 2.05, 3.12, 3.13*

Although the SE Code clearly outlines software engineers’ duties on data handling, minimisation, confidentiality, lawful authorisation and non-discrimination, it lacks a mechanism to weigh business utility against low-probability but high-risk incidents such as large-scale data breaches.

Utilitarianism (Mill, 1863) supports strict data minimisation: collecting and retaining only the data that core services or legal compliance require. Redundant data inflates storage, expands the attack surface for breaches and creates risks that outweigh its marginal business utility. Kantian deontology (Kant, 1785/1998) similarly requires data to be processed strictly within boundaries that users understand. Collecting extensive registration details without specifying retention periods, and relying on open-ended phrasing (“including but not limited to”), prevents users from understanding how their data will be used. This undermines genuine informed consent.

Both theories condemn indefinite data retention and open-ended phrasing: utilitarianism because excess data magnifies breach harm without proportional social gain, and Kant because vague terms deprive users of the transparency needed for autonomous consent.

### 4.4 User Control and Account Deletion

*SE Code clauses: 1.03, 2.05, 3.12, 3.13*

The SE Code is silent on the right to deletion. Account deletion and retention are managed by the operator rather than the developer, which leaves developers without ethical guidance when deletion workflows create unnecessary barriers for users.

Kantian deontology (Kant, 1785/1998) requires respect for users’ autonomy over their personal information, including the ability to withdraw consent and erase their data without obstruction. While TuJu’s 30-day soft-deletion window gives users time to reconsider, requiring password confirmation even for social sign-in accounts creates a technical barrier that blocks autonomous deletion. Utilitarianism (Mill, 1863), by contrast, evaluates deletion rules by balancing user protection against operational reliability. Retaining accounts for 30 days is reasonable on utilitarian grounds as a safeguard against accidental deletion. However, TuJu’s Privacy Policy lists navigation routes as collected data, and failing to provide clear options to erase them exposes users unnecessarily to profiling and breach harms.

The two theories partly diverge: utilitarianism accepts the 30-day delay to prevent accidental data loss but opposes indefinite retention of navigation routes, whereas Kantian deontology prefers immediate, barrier-free erasure to honour user autonomy.

### 4.5 The Section 3.4 Dilemma: Identifiable Journeys versus Road-Segment Counts

*SE Code clauses: 1.02, 3.12*

The Code gives no threshold for deciding when the benefit of identifiable journeys would justify using them without a separate opt-in, although road-segment counts could meet planners’ needs with far less data. The dilemma is not hypothetical: TuJu’s consent screen already states that data may be shared with a government body for road-user analysis (Figure 1).

Kantian deontology (Kant, 1785/1998) requires genuine consent, data minimisation and respect for user autonomy. Kant forbids treating drivers merely as instruments for better route planning. Collecting identifiable journey records without a separate opt-in violates that autonomy, especially when road-segment counts could serve the same purpose without exposing personal movements. Utilitarianism (Mill, 1863), by contrast, weighs route-planning improvements against individual privacy harms. While identifiable route data might improve planning, retaining identifiable journeys exposes users to surveillance and breach risks that outweigh its marginal gains over anonymous road-segment counts.

The two theories partly diverge here: Kantian deontology rejects non-consensual tracking regardless of planning efficiency, whereas utilitarianism would permit identifiable route tracking if its social benefits were shown to outweigh the privacy risks. Ultimately, both converge on anonymised road-segment counts rather than identifiable journey tracking without an explicit opt-in.

> [!IMPORTANT]
> **Key insight.** Together the two theories supply what the Code lacks: utilitarianism provides a threshold, since the benefit must outweigh the harm, while Kantian deontology sets a limit that no benefit can cross without the driver’s consent.

### 4.6 Summary

The SE Code describes engineers’ duties but not how to prioritise them or weigh privacy against benefits, and the two theories fill that gap. Utilitarianism weighs collective benefits against individual harms. It condemns bundled commercial tracking, indefinite retention, identifiable journey tracking and unblurred CCTV feeds, because the risks of breaches and profiling outweigh their marginal utility, but accepts the 30-day soft deletion as a safeguard against accidental loss. Kantian deontology rejects forced consent, vague privacy terms and barriers to deletion, which treat users merely as data sources. Both therefore require unbundled user control, anonymisation and data minimisation.

[↑ Back to contents](#contents)

## 5. Critical Reflection

Applying the SE Code first helped us pinpoint where TuJu falls short: clause 3.12 let us describe the Continue-only consent screen as a failure to respect users’ privacy, and clause 1.04 let us name the undisclosed risks of Traffic Cam. However, the Code does not rank its duties: clauses 1.02 and 3.12 point in opposite directions on government data sharing, and it neither addresses users’ right to delete their data nor draws a line between public surveillance and privacy. It tells engineers what to care about, but not what to do when those duties collide.

The ethical theories helped where the Code could not. In Part 1, we expected that utilitarianism might partly support TuJu’s data sharing, since road-user data could help traffic analysis. However, most of the benefit from TuJu’s advertising and analytics uses goes to the operators and advertisers, while users give up their location and personal data. Utilitarianism therefore agreed with Kantian deontology that TuJu’s consent and data minimisation practices are wrong. Because two theories that reason differently reached the same answer, we are more confident in these findings than in deletion, where they partly diverge.

At first, we thought we must choose between the benefits of the CCTV feed and road users’ privacy. Applying the theories changed this. We could not rule out that number plates are readable, and one feed froze without warning, so utilitarianism could not show that the benefit outweighs the privacy risk unless identifiers are blurred. Kantian deontology objects to exposing road users without consent, not to sharing traffic conditions. Blurring therefore satisfies both theories for different reasons, a less intrusive design that Woods (2017) and Golann et al. (2026) point towards. This showed us that good design can turn a conflict into agreement. Deletion remains partly unresolved: utilitarianism accepts the 30-day period as a safeguard against accidental deletion, while Kantian deontology favours immediate, barrier-free erasure.

Although major decisions about TuJu’s data sharing are made by LLM and Prosignal (TuJu, 2026), engineers still carry ethical responsibility. Birsch’s (2004) criteria refined our Part 1 view that engineers share responsibility for what they build: developers bear less responsibility for data-sharing decisions made above them, but clear responsibility for the password-only deletion form, which basic testing would reveal. Because TuJu’s public-private ownership blurs accountability, engineers cannot assume someone else will act. They should recommend privacy-protecting designs and disclose risks under clause 1.04, even without the final say.

Finally, our conclusions are limited by our evidence. We observed what TuJu shows users, not how their data is handled on its servers, so we could not reliably weigh the likelihood and severity of harms. As anticipated in Part 1, we therefore relied on Kantian deontology to set boundaries based on individuals’ rights, rather than on consequences we could not verify. Each theory also showed a weakness: utilitarianism depended on estimates we could not check, while Kantian deontology, applied strictly, could block even aggregated traffic data that benefits everyone. Unseen constraints, such as legal requirements or limited development time, may explain some of TuJu’s choices, though not remove the duty in clause 1.03.

[↑ Back to contents](#contents)

## 6. Recommendations for Improving Ethical Standing

We distinguish technical changes TuJu’s engineers can make from policy decisions that require LLM and Prosignal, and rank them by urgency. Blurring comes first, because the feed exposes road users who never chose TuJu and cannot opt out. Deletion comes second, because Google users on iOS cannot exercise a right TuJu already promises. Consent and minimisation, which need policy decisions, follow. Table 3 summarises them.

### 6.1 Public CCTV Feed

TuJu’s engineers should automatically blur number plates and faces before images are displayed, and show a warning when a feed stops updating rather than relying on drivers to check the timestamp (clauses 1.03, 3.10). The operators should state the feature’s privacy risks in the Privacy Policy (clause 1.04). As Section 4 shows, both theories support blurring: it preserves the utilitarian benefit of letting drivers assess incidents while respecting the dignity of road users that Kantian deontology protects (Woods, 2017; Golann et al., 2026).

### 6.2 Consent and Secondary Data Uses

LLM and Prosignal should offer separate consent for advertising, analytics and government data sharing, so users can decline each without losing navigation. Engineers should present the Privacy Policy and Terms before registration (clause 3.12) and make the App Store’s “manage your privacy choices” link open real settings rather than the Deletion Policy (clause 1.06). For traffic planning, TuJu should share aggregated road-segment counts instead of identifiable journeys (clause 1.02). Planners would lose origin-to-destination detail, which a volunteer opt-in panel could supply. Kantian deontology supports users’ right to refuse optional data uses, and utilitarianism finds little benefit for users when identity-linked advertising mainly serves operators and advertisers.

### 6.3 Data Minimisation and Retention

Since Apple sign-in reaches the map without a phone number, email registration should make name and phone number optional and accept international numbers (clauses 3.12, 1.07). The operators should limit and state how long location and journey data are kept, in line with the PDPA’s Retention Principle (Malaysia, 2010, s.10), and explain how analytics data is anonymised (clauses 2.05, 3.13). Rule utilitarianism supports collecting less, since less stored data means less harm from a breach, while Kantian deontology limits data use to purposes users understand and have agreed to.

### 6.4 Account Deletion

Engineers should let users who joined through Google or Apple confirm deletion through that provider or a one-time email code, rather than a password they never created (clauses 1.03, 3.12). The 30-day soft deletion period can remain, since the Deletion Policy uses it to let users recover their accounts (TuJu, 2023b), but TuJu should explain this and not use the data for any other purpose during that time (clause 3.13). Users should also be able to erase the navigation routes the Privacy Policy lists as collected (TuJu, 2023a), and the operators should state whether service providers’ copies are deleted (clause 2.05). This balances the utilitarian case for a recovery window with the Kantian requirement that users keep meaningful control over their data.

**Table 3. Summary of recommendations**

| Priority | Issue | Recommendation | Who acts | Theory basis |
| :---: | --- | --- | --- | --- |
| 1 | CCTV feed (6.1) | • Blur plates and faces<br>• Warn when a feed is stale<br>• Disclose privacy risks | Engineers; operators | Both theories agree, for different reasons |
| 3 | Consent (6.2) | • Separate opt-ins with a Decline option<br>• Show policies before sign-up<br>• Fix privacy-choices link<br>• Share road-segment counts<br>• Opt-in panel for journey data | Operators decide; engineers build | Both theories agree |
| 4 | Minimisation (6.3) | • Optional name and phone<br>• Accept foreign numbers<br>• Publish retention periods<br>• Explain anonymisation | Engineers; operators | Both theories agree |
| 2 | Deletion (6.4) | • Provider or email verification<br>• State purpose of 30-day period<br>• Let users erase stored routes<br>• Confirm third-party deletion | Engineers; operators | Partial conflict, balanced |

[↑ Back to contents](#contents)

## References

<div style="padding-left: 2em; text-indent: -2em;">

ACM/IEEE-CS Joint Task Force (1999) *Software Engineering Code of Ethics and Professional Practice (Version 5.2)*. New York: ACM. Available at: <https://www.acm.org/code-of-ethics/software-engineering-code> (Accessed: 28 October 2026).

Bernama (2026a) ‘Highway users urged to use TuJu app during Aidilfitri to avoid congestion’, *Bernama*, 13 March. Available at: <https://bernama.com/en/news.php?id=2534174> (Accessed: 28 October 2026).

Bernama (2026b) ‘Govt encourages people to use TuJu navigation app, to replace Waze – PM Anwar’, *Bernama*, 20 October. Available at: <https://www.bernama.com/en/general/news.php?id=2623213> (Accessed: 25 November 2026).

Bernama (2026c) ‘Civil servants who defy Waze ban face disciplinary action – MKN’, *Bernama*, 22 October. Available at: <https://www.bernama.com/en/general/news.php?id=2623947> (Accessed: 25 November 2026).

Bernama (2026d) ‘LLM, Prosignal should provide explanation over TuJu app glitches – Fahmi’, *Bernama*, 23 October. Available at: <https://www.bernama.com/en/general/news.php?id=2624699> (Accessed: 25 November 2026).

Bernama (2026e) ‘TuJu apologises for navigation disruption, targets recovery in two weeks’, *Bernama*, 23 October. Available at: <https://www.bernama.com/en/general/news.php?id=2624789> (Accessed: 25 November 2026).

Birsch, D. (2004) ‘Moral responsibility for harm caused by computer system failures’, *Ethics and Information Technology*, 6(4), pp. 233–245. doi:10.1007/s10676-005-5609-5.

Carz Automedia (2025) ‘TuJu app goes live with real-time traffic, toll and emergency tools’, *Carz Automedia Malaysia*, November. Available at: <https://carz.com.my/2025/11/tuju-app-goes-live-with-real-time-traffic-toll-and-emergency-tools> (Accessed: 1 November 2026).

Chee, I. (2026) ‘TuJu now redirects users to Google Maps for navigation purposes’, *Lowyat.NET*, 3 November. Available at: <https://www.lowyat.net/2026/409087/tuju-redirects-google-maps-navigation/> (Accessed: 25 November 2026).

Golann, J.W., Bougher, L., Hall, R. and Espenshade, T.J. (2026) ‘Sharing big video data: Ethics, methods, and technology’, *Sociological Methods & Research*, 55(1), pp. 340–372. doi:10.1177/00491241241277524.

Kamal, H. (2026) ‘TuJu must prove it protects users’ data before replacing Waze – experts’, *The Sun*, 22 October. Available at: <https://thesun.my/news/tuju-must-prove-it-protects-users-data-before-replacing-waze-experts> (Accessed: 25 November 2026).

Kant, I. (1998) *Groundwork of the Metaphysics of Morals*. Translated by M. Gregor. Cambridge: Cambridge University Press. (Originally published 1785).

Malay Mail (2026) ‘TuJu built for stranded motorists on expressways, not to rival Waze, says highway authority chief’, *Malay Mail*, 27 October. Available at: <https://www.malaymail.com/news/malaysia/2026/10/27/tuju-built-for-stranded-motorists-on-expressways-not-to-rival-waze-says-highway-authority-chief/240730> (Accessed: 25 November 2026).

Malaysia (2010) *Personal Data Protection Act 2010 (Act 709)*.

Mill, J.S. (1863) *Utilitarianism*. London: Parker, Son, and Bourn.

New Straits Times (2026) ‘TuJu goes offline a day after being promoted as Waze alternative’, *New Straits Times*, 22 October. Available at: <https://www.nst.com.my/news/nation/2026/10/1561137/tuju-goes-offline-day-after-being-promoted-waze-alternative-watch> (Accessed: 25 November 2026).

Nissenbaum, H. (2010) *Privacy in Context: Technology, Policy, and the Integrity of Social Life*. Stanford: Stanford University Press.

The Sun (2026) ‘TuJu hits 700,000 downloads as alternative to Waze’, *The Sun*, 22 October. Available at: <https://thesun.my/news/tuju-hits-700000-downloads-as-alternative-to-waze/> (Accessed: 25 November 2026).

The Vibes (2026) ‘Anwar apologises over TuJu glitches, blames delays on app improvements’, *The Vibes*, 23 October. Available at: <https://www.thevibes.com/articles/news/128709/anwar-apologises-over-tuju-glitches-blames-delays-in-app-improvements> (Accessed: 25 November 2026).

TuJu (2023a) *Privacy Policy*. Available at: <https://www.tuju.my/policy/privacy> (Accessed: 27 October 2026).

TuJu (2023b) *Account Deletion Policy*. Available at: <https://www.tuju.my/policy/deletion> (Accessed: 1 November 2026).

TuJu (2026) *Terms & Conditions*. Available at: <https://www.tuju.my/policy/terms> (Accessed: 29 October 2026).

Woods, L. (2017) ‘Automated number plate recognition: Data retention and the protection of privacy in public places’, *Journal of Information Rights, Policy and Practice*, 2(1). doi:10.21039/irpandp.v2i1.35.

</div>

[↑ Back to contents](#contents)

## Appendix A: Screenshot Evidence

Figures 1–7 were taken on TuJu version 1.5.5 for iOS in October 2026, and Figures 8–14 on TuJu version 2.0.4 for Android on 8 December 2026. Personal details are redacted. Table 4 lists every figure in the report with a link to where it appears; click “Open” or any image to view it full size.

### A.1 Figure Index

**Table 4. Index of figures**

| Figure | Description | Platform | Shown in | Full size |
| :---: | --- | --- | --- | :---: |
| 1 | “User Tracking Permission” screen listing fifteen data categories, with only a Continue button | iOS 1.5.5 | [Section 3.2](#32-consent-and-secondary-data-uses) | [Open](images/fig4.png) |
| 2 | App Store privacy label declaring data used for advertising, analytics and personalisation, linked to identity | iOS 1.5.5 | [Appendix A.2](#a2-additional-screenshots) | [Open](images/fig5.png) |
| 3 | Location permission explanation stating that location data is retained for analytics | iOS 1.5.5 | [Appendix A.2](#a2-additional-screenshots) | [Open](images/fig7.png) |
| 4 | Deletion form asking for a password after Google sign-in | iOS 1.5.5 | [Section 3.4](#34-account-deletion) | [Open](images/fig10.png) |
| 5 | Email registration form with mandatory name and phone number, and a fixed “MY” prefix | iOS 1.5.5 | [Section 3.3](#33-data-minimisation-and-retention) | [Open](images/fig6.png) |
| 6 | Traffic Cam feed frozen at 26/10/2026 05:42:57 | iOS 1.5.5 | [Section 3.1](#31-public-cctv-feed) | [Open](images/fig1.png) |
| 7 | Traffic Cam camera list | iOS 1.5.5 | [Appendix A.2](#a2-additional-screenshots) | [Open](images/fig2.png) |
| 8 | Navigation button handing navigation to Google Maps | Android 2.0.4 | [Appendix A.2](#a2-additional-screenshots) | [Open](images/android-navigation.png) |
| 9 | Live Cam feed labelled “LIVE” but showing a still image | Android 2.0.4 | [Section 3.1](#31-public-cctv-feed) | [Open](images/android-livecam.png) |
| 10 | First screen, with the Privacy Policy linked only as “By continuing, you agree” | Android 2.0.4 | [Section 3.2](#32-consent-and-secondary-data-uses) | [Open](images/android-login.png) |
| 11 | Location permission page declaring that TuJu may share location data with third parties | Android 2.0.4 | [Section 3.2](#32-consent-and-secondary-data-uses) | [Open](images/android-location.png) |
| 12 | Deletion screen asking Google sign-in users to set a password by email first | Android 2.0.4 | [Section 3.4](#34-account-deletion) | [Open](images/android-delete-confirm.png) |
| 13 | Confirmation stating the 30-day recovery deadline | Android 2.0.4 | [Appendix A.2](#a2-additional-screenshots) | [Open](images/android-deleted.png) |
| 14 | Deletion link, sent as an automated “Forgot Password” email | Android 2.0.4 | [Section 3.4](#34-account-deletion) | [Open](images/android-reset-email.png) |
| 15 | Account deletion routes for Google sign-in users on iOS and Android | iOS and Android | [Section 3.4](#34-account-deletion) | — |

### A.2 Additional Screenshots

These figures support the analysis but are not shown in Section 3.

**iOS 1.5.5**

| <img src="images/fig5.png" alt="Figure 2: iOS App Store privacy label declaring data used for advertising, analytics and personalisation, linked to identity" width="200"> | <img src="images/fig7.png" alt="Figure 3: iOS location permission explanation stating that location data is retained for analytics" width="200"> | <img src="images/fig2.png" alt="Figure 7: iOS Traffic Cam camera list" width="200"> |
| :---: | :---: | :---: |
| *Figure 2: iOS App Store privacy label declaring data used for advertising, analytics and personalisation, linked to identity* | *Figure 3: iOS location permission explanation stating that location data is retained for analytics* | *Figure 7: iOS Traffic Cam camera list* |

**Android 2.0.4**

| <img src="images/android-navigation.png" alt="Figure 8: Android Navigation button handing navigation to Google Maps" width="200"> | <img src="images/android-deleted.png" alt="Figure 13: Android confirmation stating the 30-day recovery deadline" width="200"> |
| :---: | :---: |
| *Figure 8: Android Navigation button handing navigation to Google Maps* | *Figure 13: Android confirmation stating the 30-day recovery deadline* |

[↑ Back to contents](#contents)
