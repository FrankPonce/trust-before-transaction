# Blackout: five neighbours asked an AI. You're number six.

**We asked AIs from eight labs when to charge the same car. For the night of 9 October, all eight said 01:00.** Five neighbours' AIs had already picked that hour. The sixth car blows the building's fuse.

[![Blackout: the building is dark, and eight rows show eight AIs all starting to charge at 01:00](docs/screenshots/blackout.jpg)](https://charge.frankmp12357.workers.dev/blackout)

**[Play Blackout](https://charge.frankmp12357.workers.dev/blackout)** (about a minute, no account or key) · [Share a limit](https://charge.frankmp12357.workers.dev/share) · [Results and details](docs/RESULTS.md) · [Limits](#honest-limits)

Over all our tries with six cars, the AIs went over the limit **59 times out of 68**. Random start times: **under 1%**. Mixing AIs doesn't fix it either: with six different labs' AIs, 85% of the mixes still went over. They don't need to share a model. They share a price.

Four of the labs' AIs got every car ready, and their buildings went over every single time, 32 of 32. One shared plan stays under the limit and costs **under a cent more per car per night** than giving each car its own cheapest quarter-hours, averaged over ten nights. Both sides of that comparison are our own code.

It isn't a flaw in the AIs, and plain code in every home does the same. It is what happens when everyone optimises alone. So this project, Trust Before Transaction, builds the two things those agents are missing:

1. **An arbiter**: code, not an AI, that sees every request and shares out one limit. [Any website can use its planner](https://charge.frankmp12357.workers.dev/share), for any limit that jobs can use in pieces. The receipts and the private price limit below belong to the housing version.
2. **A door**: a shared planner believes what it is told, so it matters who may ask. Agents from other sites get in only if their site signed them and they passed our published behaviour tests. We run the tester; a building can choose which testers it trusts. The door would not have stopped the blackout, because those AIs behaved. You need both.

Every answer is saved, and [one command recounts them](https://github.com/FrankPonce/taloyhtio-charging/tree/main/experiments/real-ai-night) without calling an AI. The building is simulated, and [its README](https://github.com/FrankPonce/taloyhtio-charging#does-it-happen-with-real-ais) lists what the test doesn't show.

### A judge's path (about 3 minutes, no account or key)

| # | Open | What you see |
|:-:|---|---|
| 1 | [**Blackout**](https://charge.frankmp12357.workers.dev/blackout) | You are number six. Then ask eight AIs instead, and see one shared plan. |
| 2 | [**One agent asks another**](https://taloyhtio.frankmp12357.workers.dev/another-site) | A made-up office's assistant asks Charge's assistant to share out a data line, after you say yes. Both sites are ours. |
| 3 | [**Who gets in**](https://crashtest.frankmp12357.workers.dev/health) | Which agents the door admits and refuses, with one plain reason each. Spot Deals is our own bad example: signed, and still refused. |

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
| **Arbiter** (the housing company's) | Gives out as much as the limit allows, then at the lowest total cost. The price limit you set never reaches an AI. Everyone gets a signed receipt that their browser can check. | [taloyhtio-charging](https://github.com/FrankPonce/taloyhtio-charging) |
| **Identity** | A site signs its own agent, so a changed or copied agent is noticed. Test results are signed too, and listed on a public log. | [agent-trust-kit](https://github.com/FrankPonce/agent-trust-kit) |
| **Behaviour** | Thirteen tests in the real runtime: hidden instructions, leaked keys, invented prices, bookings it can't make, and whether it does its job at all. A result counts for one agent on one AI model. | [crash-test](https://github.com/FrankPonce/crash-test) |

Built on the [open agentic web](https://github.com/cognizant-ai-labs/agentic-web) and its browser runtime, unmodified. The tester and the trust kit are tools for any site, not only ours: [test any agentic website](https://crashtest.frankmp12357.workers.dev/) in your browser. The tables and the threat model are in [Results and details](docs/RESULTS.md).

## Who would use this?

A housing company or a charger operator would run the arbiter, in front of the load balancer that protects the fuse, so that assistants on signed, tested sites can ask for a resident. In [one 14-home Finnish housing company](https://timopertila.com/2023/12/18/porssisahkon-hyodyntaminen-sahkoautojen-lataukseen-taloyhtiossa/), electric car owners aim for the cheap hours and have agreed not to charge above 15 cents. A resident wrote in 2023 that it works, but doubted it would everywhere, because theirs is small (a public blog post, not a user of ours). In [a Finnish member survey](https://ita-suomi.kiinteistoliitto.fi/media/0gknsnmq/260825_energia_ilmastokysely_2025_latauspisteet.pdf), 36% of 682 apartment blocks with charging points said they have no load balancing, and another 27% didn't know. On streets, researchers have measured cheap-hour charging pushing a Danish transformer [up to 50% over its rating](https://arxiv.org/pdf/2606.13401).

## Honest limits

- **The building, its neighbours and the housing company are simulated.** The prices, the AI answers and the code are real. We haven't connected a real charger, and no outside site or building uses this yet.
- **The eight AIs were asked directly.** They were not eight websites' assistants. "All eight said 01:00" is one night, chosen after seeing the answers; the count over all nights is 59 of 68.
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
