# 2π Expressions

These projects grew out of tools I’ve made and used over the years, both personally and at work. When I decided
to share them, I wanted a name and a domain that would feel like a common home to anyone who might contribute.

AI gave me a chance to revisit work I was already doing and see how much I could make useful to other people in
the time I had. It also made it easier to produce more code and prose than I could review line by line. Combating
slop took deliberate effort. For the projects that ship code, that meant writing documentation people could follow,
exercising what they would actually run, and putting repeatable checks in the build. The projects describe how
they were built and what you can verify for yourself, whether you want to use them with AI or on their own.

I use these tools myself and expect to keep working on them as I need them. I’ll share more of this work when it’s
ready and I have the time. I’d be grateful for feedback and contributions.

- [DiagLog][diaglog] keeps the diagnostic context needed to investigate a failure when it first happens and records
  scope timings for performance investigation.
- [Code Humanizer][humanizer] explains the approach to formatting code for people who read and maintain it.
  [Code Humanizer for Java][humanizer-java] puts that approach to work in Java.
- [Gradle Build Identity][identity] derives a build version and traceable identity from the source revision.
- [Gradle Strict Dependencies][strict] checks that Java code compiles against the dependencies its build explicitly
  declares or that a dependency chooses to pass on.
- [Gradle Java Conventions][conventions] configures shared Java build checks.
  [Java Quality Gates][gates] supplies the profiles and verification those checks use.

[diaglog]: https://github.com/2pi-expressions/diaglog
[humanizer]: https://github.com/2pi-expressions/code-humanizer
[humanizer-java]: https://github.com/2pi-expressions/code-humanizer-java
[identity]: https://github.com/2pi-expressions/gradle-build-identity
[strict]: https://github.com/2pi-expressions/gradle-strict-dependencies
[conventions]: https://github.com/2pi-expressions/gradle-java-conventions
[gates]: https://github.com/2pi-expressions/java-quality-gates
