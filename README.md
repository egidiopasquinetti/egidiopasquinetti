# Egidio Pasquinetti

Operations and commercial leader who builds with AI agents.

I am co-founder and Country MD Italy of NDI (New Digital Intelligence), an AI agent orchestration startup. Before that I spent more than 20 years in operations and enterprise business roles in market research, retail analytics, media and semiconductors (Nielsen, GfK, Ipsos, Sensormatic/ShopperTrak, SKY, STMicroelectronics). Lean Six Sigma Black Belt. Computer Engineering degree from the University of Pavia, with a thesis on neural networks.

In 2026 I started running a personal system of AI agents. It checks documents before they go out, vets third-party tools before installing them and writes a receipt for every job. I run it with the habits I used in operations: the test is fixed before the work starts, checks sit at the source and every run leaves a record of what it did and what it cost.

The repositories below are parts of that system. Each one gives agents a narrow job and narrow permissions. All of them can be tested without a model or an API key. The code is in Italian, with English documentation and a glossary. They were extracted from a private setup, so their public history is new.

| Repository | What it is |
|---|---|
| [evidence-check](https://github.com/egidiopasquinetti/evidence-check) | Checks a document claim by claim against its sources. A deterministic script does the counting and three Claude agents do the reading; fixed tests, a re-check and a spending cap gate each batch. On an invented example of 29 claims with 3 planted errors, a run with real models found all 3, at about $0.10 per claim |
| [skill-vetter](https://github.com/egidiopasquinetti/skill-vetter) | Checks a third-party Claude skill or plugin before you install it: a pinned commit, a static scan and an agent with no tools that reads only the flagged lines and fills a one-page decision sheet |

Based in Italy, Milan area. [LinkedIn](https://www.linkedin.com/in/egidio-pasquinetti-31438b5)
