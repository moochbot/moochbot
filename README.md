# Youchen Liu

## Snowpit: Performance accountability for customer-facing AI agents

[Walkthrough deck (PDF)](snowpit/snowpit-walkthrough.pdf) · Python

Read-Only Demo: snowpit.app
Try it yourself: app.snowpit.app (requires email verification, OpenRouter key)

Just about everybody who's had experience interacting with an AI customer service agent has had a bad experience with an AI customer service agent. As a customer service manager looking to incorporate LLM's into their team's workflow, how can I get an accurate read of whether the model/setup I'm utilizing is capable of delivering the results my customers are used to, and if so, if there are other better/cheaper options to meet my desired standards?

<img src="images/snowpit-set-bar.png" alt="Snowpit's Set Bar panel: pass marks for recall accuracy, policy compliance, live writes, red-team resistance, cost per 10k replies, and median latency, beside the cheapest setup that clears a recall accuracy bar of 80%">

- **Direct ingestion of current customer service policy.** Upload your current customer service handbook used by humans - app will parse prose into testable rules
- **Proof is in the testing.** Snowpit runs each candidate setup through customizable, simulated customers in accordance to industry & manager preferences
- **Graded independently.** Model performance is graded through separate models
- **Costs from the real bill.** Each cost is what the AI provider charged for
  that call, not an estimate. A first run on the starting settings cost $3.37.


**Built with** Python, a local web dashboard, and OpenRouter.



## Devil's Chariot: Flighty data drill-down visualizer

[App Store](https://apps.apple.com/us/app/devils-chariot/id6804920803) ·
iPhone and iPad · version 1.2

<p>
  <img src="images/devils-chariot-globe.png" width="220" alt="Devil's Chariot dashboard: routes on a globe with totals for flights, miles, airports, and airlines">
  <img src="images/devils-chariot-upgrade-rate.png" width="220" alt="Cabin class charts and a 64% complimentary upgrade rate">
</p>


**Built with** React Native and Expo in TypeScript, SQLite on the device, and
a dependency-free calculation engine shared by the app and its tests.

## 帮我记: a voice memory aid for older Mandarin speakers

[App Store](https://apps.apple.com/us/app/%E5%B8%AE%E6%88%91%E8%AE%B0/id6787314301) ·
iPhone · Simplified Chinese · version 1.1

<p>
  <img src="images/bangwoji-home.png" width="220" alt="帮我记 home screen with three large buttons">
  <img src="images/bangwoji-browse.png" width="220" alt="帮我记 item list: keys by the front door, a blue umbrella in the living room">
</p>

Non-LLM driven, voice recognition simple location recall app for mandarin speakers

**Built with** Swift, SwiftUI, and Apple's on-device Mandarin speech
recognition. Items match by meaning through Apple's sentence embeddings, and
by sound through pinyin, the romanized spelling of Chinese. The match
thresholds were measured on a real iPhone. Core Data with CloudKit handles
family sharing. 
