1. **Walk me through your Android experience**

For most of my time at Iterable I owned the Android SDK — a Kotlin and Java library that external engineering teams dropped into their own apps to power messaging and engagement. Owning an SDK meant I lived in the parts of the Android platform you can't get wrong: activity and application lifecycle, threading and background work, push via FCM, and staying backward-compatible across a wide range of Android versions and host apps I didn't control. On top of that I led the embedded messaging channel end to end, which was actual client-side work — rendering native in-app experiences driven by eligibility criteria, and wiring up the event pipeline behind them. So I've worked both sides: the low-level platform correctness an SDK demands, and the client-side rendering and event handling that looks more like feature development.

2. **This role wants solid iOS/Swift alongside Android. Walk me through your iOS experience.**

My primary ownership was Android, but I contributed to the iOS SDKs in Swift as part of keeping our mobile SDKs at feature parity — when we shipped something like the European Data Center routing or a new capability, it had to land across Android, iOS, and React Native together, so I worked in the Swift codebase and Xcode regularly rather than in isolation. I also built our React Native SDK in TypeScript, which sits on top of both native layers, so I'm comfortable moving between the platforms and reasoning about both. I'd describe myself as Android-primary with genuine hands-on iOS contribution, and someone who ramps fast on the iOS side because I already know the native concepts — I just apply them in Swift and UIKit/SwiftUI instead.

3. **Why did you leave Iterable / why contract work?**

I had a strong five-year run at Iterable and owned meaningful surface area. [Fill in your real reason — role wound down, ready for something new, etc.] I'm drawn to this because it's a focused, hands-on native mobile role with a clear scope and timeline, and I like that it's Android-first with cross-platform work — which is exactly where I'm strongest. The contract structure works well for me right now, and the fact that it runs through end of 2026 with potential to extend is appealing.

4. **Do you have healthcare experience? How do you think about handling sensitive data?**

I haven't worked in healthcare directly, but I've spent years handling sensitive user data under real compliance constraints. Delivering the European Data Center integration was fundamentally a data-governance problem — making sure user data was routed and stored in the right region to meet residency requirements like GDPR. So concepts like data minimization, encryption in transit and at rest, controlling exactly where data lives and who can touch it, and building those guarantees into an SDK other teams depend on — that's been core to my work. Applying that mindset to PHI and HIPAA is a shift in the specific rules, not the discipline. And on a customer engagement platform, PII handling was never optional.

4. **Tell me about a hard bug or a tough technical problem.**

5. **Tell me about working with cross-functional teams**

At Iterable I worked in an agile/Kanban environment partnering constantly with Product, QA, and other platform teams. Owning an SDK actually forces good cross-functional habits — my "users" were external engineering teams, so I had to design clear API contracts, own release engineering and versioning, and communicate changes carefully because a breaking change would ripple into other companies' apps. That made me disciplined about specs, documentation, and thinking about the consumer of my work.

6. **You lead heavily with AI-native / agentic development. Tell me about that.**

I use Cursor and Claude Code as primary development environments — agent-driven implementation, refactoring, and test generation across production code, not just chat. It's a natural extension of the spec-driven mindset I already had from designing public SDK APIs: I define the contract clearly and have agents implement against it, then I review rigorously. It makes me faster and lets me spend more of my judgment on design and correctness.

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