# Youchen Liu

Side projects: two iPhone apps on the App Store, and a tool for choosing and
testing AI customer-service agents. The code for all three is private. I'm
happy to walk through it or give read access on request.

## Devil's Chariot: your flight history, mapped

[App Store](https://apps.apple.com/us/app/devils-chariot/id6804920803) ·
iPhone and iPad · version 1.2

<p>
  <img src="images/devils-chariot-globe.png" width="220" alt="Devil's Chariot dashboard: routes on a globe with totals for flights, miles, airports, and airlines">
  <img src="images/devils-chariot-upgrade-rate.png" width="220" alt="Cabin class charts and a 64% complimentary upgrade rate">
</p>

Import a flight log exported from Flighty, a flight-tracking app, and
Devil's Chariot draws every route on a globe. It also works out figures a
flight tracker doesn't show. It rebuilds whole journeys from connecting
flights, shows which airline alliances you flew year by year, and works out
how often your airline status got you a free upgrade. The upgrade figure follows each airline's own
rules, with the date each rule took effect. The app has no account and makes
no network connections.

**Built with** React Native and Expo in TypeScript, SQLite on the device, and
a dependency-free calculation engine shared by the app and its tests.

## 帮我记: a voice memory aid for older Mandarin speakers

[App Store](https://apps.apple.com/us/app/%E5%B8%AE%E6%88%91%E8%AE%B0/id6787314301) ·
iPhone · Simplified Chinese · version 1.1

<p>
  <img src="images/bangwoji-home.png" width="220" alt="帮我记 home screen with three large buttons">
  <img src="images/bangwoji-browse.png" width="220" alt="帮我记 item list: keys by the front door, a blue umbrella in the living room">
</p>

You say where you just put something; later you ask where it is and the
phone says the answer aloud. One button handles both: the app works out from
the sentence whether you're telling it something or asking. It still finds an
item said differently from how it was saved, whether the words mean the same,
sound the same, or sound alike in a regional accent.

**Built with** Swift, SwiftUI, and Apple's on-device Mandarin speech
recognition. Items match by meaning through Apple's sentence embeddings, and
by sound through pinyin, the romanized spelling of Chinese. The match
thresholds were measured on a real iPhone. Core Data with CloudKit handles
family sharing. It uses no language model, no server, and no third-party
packages.

## Snowpit: Performance accountability for customer-facing AI agents

[Walkthrough deck (PDF)](snowpit/snowpit-walkthrough.pdf) · Python

A customer-service manager asked to bring in an AI chat agent has two
questions before anything goes live. **Where do I start?** Hundreds of AI
models are on offer at different prices, and the team's policy handbook was
written for people, not for an AI agent. **How do I justify my decision** to
the board, upper management, and customers?

Snowpit is built for that manager, not for engineers:

- **From handbook to testable rules.** Paste the policy as it stands. An AI
  model turns each rule it can into a test and lists each rule it can't test,
  with the reason. The manager approves every test before anything runs.
- **Proof is in the testing.** Snowpit runs each candidate setup through the
  same simulated customers and holds it to the pass mark the manager sets. A
  setup is a choice of AI model, how much of the conversation the agent
  remembers, and how its rules reach it. Every failure opens to the
  transcript, with the rule it broke and the grader's reasoning.
- **Graded independently.** The grading model comes from a different AI
  company than every model being tested, so no company grades its own models.
- **Costs from the real bill.** Each cost is what the AI provider charged for
  that call, not an estimate. A first run on the starting settings cost $3.37.

Existing test kits such as promptfoo and LangSmith are built for engineers,
who write the tests, the grading, and the cost sums themselves.

**Built with** Python, a local web dashboard, and OpenRouter, a single API for
models from many AI companies. More than 10,000 automated tests cover the
code.
