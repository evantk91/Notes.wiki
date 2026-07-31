1. **Walk me through your Android experience**

* For most of my time at Iterable I owned the Android SDK — a Kotlin and Java library that external engineering teams dropped into their own apps to power messaging and engagement. 

* Owning an SDK meant I lived in the parts of the Android platform you can't get wrong: activity and application lifecycle, threading and background work, push via FCM, and staying backward-compatible across a wide range of Android versions and host apps I didn't control. 

* On top of that I led the embedded messaging channel end to end, which was actual client-side work — rendering native in-app experiences driven by eligibility criteria, and wiring up the event pipeline behind them. 

* So I've worked both sides: the low-level platform correctness an SDK demands, and the client-side rendering and event handling that looks more like feature development.

2. **This role wants solid iOS/Swift alongside Android. Walk me through your iOS experience.**

* My primary ownership was Android, but I contributed to the iOS SDKs in Swift as part of keeping our mobile SDKs at feature parity — when we shipped something like the European Data Center routing or a new capability, it had to land across Android, iOS, and React Native together, so I worked in the Swift codebase and Xcode regularly rather than in isolation. 

* I also built our React Native SDK in TypeScript, which sits on top of both native layers, so I'm comfortable moving between the platforms and reasoning about both. I'd describe myself as Android-primary with genuine hands-on iOS contribution, and someone who ramps fast on the iOS side because I already know the native concepts — I just apply them in Swift and UIKit/SwiftUI instead.

* I also built out alot of the functionality for embedded messaging on iOS and made alot of engineering decisions along the way

3. **Why did you leave Iterable / why contract work?**

* My role was eliminated in May as part of a restructuring, not due to performance

* It was a strong five years and I am proud of what I contributed

* It gave me room to be intentional about what I want next rather than jumping at the nearest thing

* I'm drawn to this because it's a focused, hands-on native mobile role with a clear scope and timeline, and I like that it's Android-first with cross-platform work — which is exactly where I'm strongest. 

* The contract structure works well for me right now, and the fact that it runs through end of 2026 with potential to extend is appealing.

4. **Can you tell me about a difficult work situation and how you overcame it?**

* Yes, my team was deep into the embedded messaging project with pressing deadlines. 

* I was one of two SDK engineers doing a lot of the implementation of the feature on the native SDKs. My coworker was out of the country for a period of a month and I had to hold down the fort while he was away. 

* There was a miscommunication with product on a key feature which created a significant amount of additional work to be done. I was able to calmly meet with the stakeholders and implement the requirements to deliver on time under a great deal of stress and pressure.

5. **Do you have healthcare experience? How do you think about handling sensitive data?**

* I haven't worked in healthcare directly, but I've spent years handling sensitive user data under real compliance constraints. 

* Delivering the European Data Center integration was fundamentally a data-governance problem — making sure user data was routed and stored in the right region to meet residency requirements like GDPR. So concepts like data minimization, encryption in transit and at rest, controlling exactly where data lives and who can touch it, and building those guarantees into an SDK other teams depend on — that's been core to my work. 

* Applying that mindset to PHI and HIPAA is a shift in the specific rules, not the discipline. And on a customer engagement platform, PII handling was never optional.

6. **Tell me about a time you were handed a high-level architecture or concept. How do you manage the hands-on technical execution and implementation of a complex feature, like an embedded messaging channel, across multiple platforms?**
------------------------------------------------------------------------------------------------------------------------------------------
* One example I can point to was the architecture of the embedded messaging channel on the React Native SDK. 

* I implemented a lot of the feature on the native SDKs (Android SDK and iOS SDK). 

* I laid out the blueprint and technical execution details for the embedded messaging channel on the React Native SDK. 

* The work was broken down into milestones which allowed features to built in parallel, which allowed for parts of the broader feature could be released to customers as they were completed. 

* The implementation of the channel was handed off to a coworker after I had been transitioned into a backend role. 

* I got the feedback from my more senior coworker that the architectural groundwork I had laid was instrumental in the successful implementation on the React Native SDK on the new architecture of React Native."

7. **Tell me about a hard bug or a tough technical problem.**
----------------------------------------------------------------------------------------------------------------------------------

* Implementing the Embedded Messaging out-of-the-box views with am strong developer experience mindset



8. **Tell me about working with cross-functional teams**
----------------------------------------------------------------------------------------------------------------------------------

* At Iterable I worked in an agile/Kanban environment partnering constantly with Product, QA, and other platform teams.
 
* Owning an SDK actually forces good cross-functional habits — my "users" were external engineering teams, so I had to design clear API contracts, own release engineering and versioning, and communicate changes carefully because a breaking change would ripple into other companies' apps. 

* That made me disciplined about specs, documentation, and thinking about the consumer of my work.

9. **What is one of your greatest weaknesses?**

----------------------------------------------------------------------------------------------------------------------------------

* One of my weaknesses is researching a solution too much before action.
 
* I tend to carefully research an area of the code base and map out a plan of action before acting. This has lead to some instances of adding unnecessary pressure on past projects. 

* I am working on having more bias to action and reaching out to senior coworkers for guidance more often to improve this behavior

10. What is one of your greatest strengths?

----------------------------------------------------------------------------------------------------------------------------------
* I would say I have a strong growth mindset.
 
* During my time at Iterable, I started as an SDK engineer and owned our various SDKs.
 
* Later in my tenure, I was put into a backend role where I had to learn the backend architecture with limited time to scale up. I was able to deliver several small impactful projects fairly quickly.

10. **You lead heavily with AI-native / agentic development. Tell me about that.**
----------------------------------------------------------------------------------------------------------------------------------

I use Cursor and Claude Code as primary development environments — agent-driven implementation, refactoring, and test generation across production code, not just chat. It's a natural extension of the spec-driven mindset I already had from designing public SDK APIs: I define the contract clearly and have agents implement against it, then I review rigorously. It makes me faster and lets me spend more of my judgment on design and correctness.

----------------------------------------------------------------------------------------------------------------------------------

**Handling the two gaps (quick reference)**

SDK author vs. full-app builder: Don't hide it — reframe it. "Owning an SDK means I know the platform more deeply than a lot of app developers, because I couldn't rely on a single app's assumptions — my code ran inside many apps across many Android versions. Building screens and navigation on top of that foundation is the part I'm most comfortable ramping into." Then point to the embedded-messaging client-side rendering as your closest app-level work.

Swift depth / years: Covered above — Android-primary, credible iOS contributor, fast ramp, honest about the split. You're at ~5 years total which sits right at the low edge of their 5–7 band; if tenure comes up, note that your prior mechanical-engineering career and bootcamp pivot mean you bring more overall engineering maturity than the software-years number alone suggests.

**Follow up questions:**

* What does the mobile stack look like today — Kotlin + Compose, or older XML/Java? Is there an existing iOS app in Swift, or greenfield?
Is this role primarily Android with some iOS support, or a true even split? (Clarifies the Swift expectation early — better to surface it than have it surface you.)
* What are the specific features on the roadmap for this contract? What does success look like by end of 2026?
* How is the team structured — where would I sit relative to Product, QA, and backend?
* What does the data-handling / compliance environment look like day to day for a mobile developer here? (Shows you're already thinking about PHI.)
* What's the onsite cadence really like — is the 2nd-week Tues/Wed/Thurs firm, and is the rest fully remote?
* What are the next rounds, and who would I meet?