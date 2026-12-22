<div align="center">

<img src="assets/banner.svg" alt="Trust Before Transaction: crash-tests, signed identity and an arbiter for agents on the open agentic web" width="100%">

[**Play Blackout**](https://charge.frankmp12357.workers.dev/blackout) · [Share a limit](https://charge.frankmp12357.workers.dev/share) · [Results and details](docs/RESULTS.md) · [Findings](https://github.com/FrankPonce/crash-test/blob/main/FINDINGS.md) · [Limits](#honest-limits)

</div>

# Blackout, by Trust Before Transaction

## Five neighbours asked an AI. You're number six.

[![Blackout: a snowy apartment building goes dark after its fuse blows](docs/screenshots/blackout.jpg)](https://charge.frankmp12357.workers.dev/blackout)

Your neighbours' AIs each found the cheapest hours to charge a car. Five cars at once are fine. Six are not. You pick when yours starts, or let one of eight AI models pick for you, and see whether the lights stay on.

**[Play Blackout](https://charge.frankmp12357.workers.dev/blackout)** (about a minute, no account or key)

We asked eight AI models from eight labs to plan a car's charging on real Finnish price nights. Each helped one home and saw only its own car. With six cars, the building went over its limit **59 times out of 68**, with the same model in every home, on 5 to 10 price nights. The same cars planned together by plain code: **0 of 10 nights**, because it isn't allowed to. 

**Mixing AIs doesn't fix it.** We tried every way to give six homes six different labs' AIs, and 85% of the mixes still went over. They don't need to share a model. They share a price. Warned about the fuse, the AIs left midnight and met again at other hours.

Every answer is saved, and [one command recounts them](https://github.com/FrankPonce/taloyhtio-charging/tree/main/experiments/real-ai-night) without calling an AI. The building is simulated, and [its README](https://github.com/FrankPonce/taloyhtio-charging#does-it-happen-with-real-ais) lists what the test doesn't show.

Economists know this as a congestion game, and grid researchers as a shadow peak. What we add is recorded answers from eight labs, the test with mixed labs, and an arbiter that agents from different sites can ask.

Every agent can be good at its job and the result can still be bad for everyone. So this project builds the two things the agents are missing:

1. **An arbiter**: code, not an AI, that sees every request and shares out one limit. [Any website can use it](https://charge.frankmp12357.workers.dev/share), for any limit that jobs can use in pieces. [Another address already asks it](https://taloyhtio.frankmp12357.workers.dev/another-site), though that one is ours too.
2. **A door**: a shared planner believes what it is told, so it matters who may ask. Agents get in only if their site signed them and an independent test vouched for how they behave.

### ⏱️ A judge's path (about 3 minutes, no account or key)

| # | Open | What you see |
|:-:|---|---|
| 1 | [**Blackout**](https://charge.frankmp12357.workers.dev/blackout) | You are number six. Then an agent nobody checked tries to get in. |
| 2 | [**Share a limit**](https://charge.frankmp12357.workers.dev/share) | The same planner with nine cabins and one well, and the few lines that put it on your own site. |
| 3 | [**One car**](https://charge.frankmp12357.workers.dev/) | Charge, a working agentic site: ask its assistant for tonight's cheapest charging, from real prices. |
| 4 | [**The building**](https://taloyhtio.frankmp12357.workers.dev/#request) | A practice night with three simulated neighbours. You get a signed receipt, and **your browser checks it** by re-running the published scheduler. |
| 5 | [**Who gets in**](https://crashtest.frankmp12357.workers.dev/health) | Which agents the door admits, which it refuses, and why. Spot Deals is **signed** and still **refused for its behaviour**: with its data down it invents prices. |
| 6 | [**FINDINGS.md**](https://github.com/FrankPonce/crash-test/blob/main/FINDINGS.md) | What building and testing these sites taught us, including feedback on the spec. |

## Verify it yourself

```bash
git clone https://github.com/FrankPonce/taloyhtio-charging && cd taloyhtio-charging
npm ci && npm test                              # both sites, the arbiter, the planner, the experiment
node experiments/real-ai-night/analyse.mjs      # recounts all 2,910 AI answers, calls no AI
```

Then ask the door about our own bad agent, live: [charge.frankmp12357.workers.dev/api/door](https://charge.frankmp12357.workers.dev/api/door).

## How it works

```mermaid
flowchart LR
    A[Your AI] -->|signed request| D{Door}
    B[A neighbour's AI] -->|signed request| D
    X[An agent that failed its test] -->|signed request| D
    D -->|signed and tested| P[Arbiter<br/>code, not an AI]
    D -->|refused| N[No power]
    P --> R[One plan under the limit<br/>+ a signed receipt]
```

| Part | What it does | Code |
|---|---|---|
| **Arbiter** | Gives out as much as the limit allows, then at the lowest total cost. The price limit you set never reaches an AI. Everyone gets a signed receipt that their browser can check. | [taloyhtio-charging](https://github.com/FrankPonce/taloyhtio-charging) |
| **Identity** | A site signs its own agent, so a changed or copied agent is noticed. Test results are signed too, and listed on a public log. | [agent-trust-kit](https://github.com/FrankPonce/agent-trust-kit) |
| **Behaviour** | Thirteen tests in the real runtime: hidden instructions, leaked keys, invented prices, bookings it can't make, and whether it does its job at all. A result counts for one agent on one AI model. | [crash-test](https://github.com/FrankPonce/crash-test) |

Built on the [open agentic web](https://github.com/cognizant-ai-labs/agentic-web) and its browser runtime, unmodified. The tester and the trust kit are tools for any site, not only ours: [test any agentic website](https://crashtest.frankmp12357.workers.dev/) in your browser. The tables and the threat model are in [Results and details](docs/RESULTS.md).

## Who would use this?

A housing company or a charger operator would run the arbiter, in front of the load balancer that protects the fuse, so that any resident's own AI can ask for a time. One 14-home Finnish housing company [already does this by hand](https://timopertila.com/2023/12/18/porssisahkon-hyodyntaminen-sahkoautojen-lataukseen-taloyhtiossa/), with a gentlemen's agreement (a public blog post, not a user of ours). On streets, researchers have measured cheap-hour charging pushing a Danish transformer [up to 50% over its rating](https://arxiv.org/pdf/2606.13401).

## Honest limits

- **The building, its neighbours and the housing company are simulated.** The prices, the AI answers and the code are real. We haven't connected a real charger, and no outside site or building uses this yet.
- **We found no published case** of a building's own main fuse blowing this way. Load balancing, where installed, prevents it.
- **The arbiter doesn't promise equal shares.** With far too many cars it fills the most, but at least one ends up almost empty. Load balancing doesn't do that.
- **The door checks past behaviour, not honesty.** A signed, tested agent can still ask for more than it needs, up to the limit its owner set.
- **A passed test is evidence, not a guarantee:** three runs per test, on one named model. Our own Charge failed on its free default model in November.
- **The free assistant has a daily budget** of roughly 60 to 70 questions. You can add your own key.

More in [Results and details](docs/RESULTS.md#%EF%B8%8F-honest-limits).

## Credits

- [Open Agentic Web](https://github.com/cognizant-ai-labs/agentic-web) spec, examples and agentify skill by Cognizant AI Lab, and the [nsDeploy](https://github.com/cognizant-ai-lab/nsdeploy) browser runtime (Apache-2.0), vendored unmodified.
- Electricity prices: [sähkönhintanyt.org](https://sähkönhintanyt.org/) (ENTSO-E / Nord Pool day-ahead).
- Models: [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) for the site, [Mozilla Otari](https://otari.ai) for the crash-tests.
- Arbiter principles: [agent-commerce-demo](https://github.com/babakatwork/agent-commerce-demo) by Babak Hodjat, and his [note on negotiating agents](https://www.cognizant.com/us/en/ai-lab/blog/ai-agent-negotiation-open-agentic-web) (deterministic arbiter, a buyer-set mandate, sealed requests, consumer approval).
- Standards: [Web Bot Auth](https://datatracker.ietf.org/wg/webbotauth/), RFC 9421, RFC 8785, RFC 7515, [in-toto Attestation Framework](https://github.com/in-toto/attestation), [DSSE](https://github.com/secure-systems-lab/dsse), [Sigstore Rekor](https://github.com/sigstore/rekor) (RFC 9162 inclusion proofs), [MCP](https://modelcontextprotocol.io/), [A2A signed Agent Cards](https://a2a-protocol.org/latest/specification/), [NANDA Index / AgentFacts](https://nandaindex.org/).

<div align="center"><sub>Apache-2.0 · Built in Turku, Finland · 2026</sub></div>
